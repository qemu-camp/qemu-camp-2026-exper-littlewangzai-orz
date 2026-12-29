# 从 QEMU GPGPU 到 Mini CUDA

[当前实测与下一题](PROGRESS.md) · [系统架构](ARCHITECTURE.md) · [设计讨论](DECISIONS.md)

[Stage 2 实验手册](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-exper-manual/) 将基础实验分为 10 组、17 项 QTest。Phase 1 覆盖这些用例和本项目补测。Phase 2–4 对应进阶实验一，选择 RISC-V Linux。Phase 5–7 是个人扩展。进阶二的 Vortex 集成列为[可选方向](#可选方向--vortex)，主线可以独立验收。

| 阶段 | 开始所需 | 完成证据 |
|---|---|---|
| 0 调查 | 本地工作树与手册 | **已完成**。构建、逐项复测、误判复核及五份文档。 |
| 1 虚拟硬件 | 可运行本树 QEMU 和 QTest | 原题 17/17，独立 DMA、越界、错误、软复位通过，能解释调用链。 |
| 2 Linux KMD | 设备端 MMIO、DMA 与中断协议可验证 | Guest 枚举、重载、查询、双向 DMA、MSI-X 与故障恢复。 |
| 3 UMD | 可用的 KMD UAPI 和 kernel 提交通路 | 通过用户态接口独立完成分配、传输、装载、执行、跟踪与回收。 |
| 4 Runtime | UMD 和明确的 RV32 kernel ABI | 三个应用只调自己的 Runtime，结果与 CPU 一致。 |
| 5 Command Queue | 同步链路稳定，能关联请求与结果 | 连续提交、回绕、背压、Fence 和独立的完成证据。 |
| 6 Stream / Event | 可跟踪异步请求和资源归属 | 跨流依赖、重录、并发和在途释放测试通过。 |
| 7 RTX 5070 对照 | 正确性基线、相同输入与依赖、CUDA 环境 | 可复现实机测量及与 Mini CUDA 分开的行为对照记录。 |

每次只选一个可验收行为。每个模块结束时保留命令、输入、预期、实际、失败路径和 Review 结论，学习者能独立说明谁读写状态、谁拥有资源、怎样发现错误。表中后续阶段均为计划。

## 如何分轮实现

按[工业实现对照表](DECISIONS.md#真实软件栈对照的阅读入口)选一条相关调用链。下面是迭代建议，具体接口在对应阶段讨论。

| 轮次 | 先做到什么 | 下一轮保留什么 |
|---|---|---|
| 进阶一 · Phase 2–4 | 单设备、一次一个请求，先跑通一次双向 DMA，再跑三个应用。 | 同步 API 的返回语义、缓冲区归属、失败后能回收和重试。 |
| 队列 · Phase 5 | 单个 Ring Buffer，允许多条命令排队，独立验证完成进度。 | 保留 BAR0 提交路径，原应用与原测试仍能运行。 |
| 依赖 · Phase 6–7 | 先验证 Stream 顺序和 Event 依赖，再在 RTX 5070 对照。 | 相同输入与依赖得到相同结果，单独记录实机时间。 |

## Phase 0 · 已建立基线

保留原工作树，复用 `build/`，核对 Git、WSL2、工具链和真实 GPU 可见性。逐项执行并用 QTest 协议复核。详见 [2026-12-27 基线](PROGRESS.md#2026-12-27--phase-0-基线)。

## Phase 1 · 先让设备行为可验证

2026-12-29 已验证 01 和 [02 的容量查询](gpgpu-02-vram-size.md)，含 32 MiB 与 4 GiB 独立复核。[03 的初始 READY 和 ENABLE 开关](gpgpu-03-global-ctrl.md)已复核，访问宽度限制、软复位和写 1 清错仍待补齐。

顺序按依赖安排。先读 [设备模型](../hw/gpgpu/gpgpu.c) 和 [寄存器定义](../hw/gpgpu/gpgpu.h)，做 01–07 后补实际 DMA。随后做 08–12，再接通 [执行核心](../hw/gpgpu/gpgpu_core.c) 和 13–17。具体断言以 [原始 QTest](../tests/qtest/gpgpu-test.c) 为准，行为参照 [硬件手册](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/)。

| # | 用例 | 原测例实际观察的行为 |
|---|---|---|
| 01 | `device-id` | BAR0 ID 与版本匹配。能从 QOM 注册追到 PCI 配置、BAR 和读回调。 |
| 02 | `vram-size` | BAR0 两次 32 位读取组合成默认 64 MiB。另用非默认容量复核。 |
| 03 | `global-ctrl` | 初始 READY 有效，写 ENABLE 后该位为 1。独立实测 CTRL 读回 `0 → 1 → 0`。 |
| 04 | [`dispatch-regs`](gpgpu-04-dispatch-regs.md) | Grid XYZ 与 Block X 回读通过。独立复核 Block Y/Z 和六项互不覆盖通过，代码地址两半仍读回全 1。 |
| 05 | [`vram-access`](gpgpu-05-vram-access.md) | BAR2 三处 32 位写后读回通过。小端辅助函数版本已独立复核 1、2、4、8 字节访问、显存末端及回调内部的范围检查。 |
| 06 | [`dma-regs`](gpgpu-06-dma-regs.md) | 两个地址低位和 4096 字节长度读回通过。独立复核高低位改写、清零及其余字段保持不变。未启动 DMA。 |
| 07 | [`irq-regs`](gpgpu-07-irq-regs.md) | IRQ_ENABLE 读回 7，初始 IRQ_STATUS 为 0。独立复核使能值改写和清零通过。未验证 ACK 或中断送达。 |
| 08 | `simt-thread-id` | 初始 Thread X 为 0，逐项验证 (15, 7, 3)。 |
| 09 | `simt-block-id` | 逐项验证 (63, 31, 1)。 |
| 10 | `simt-warp-lane` | Warp 3、Lane 17。与前两项一起补测全部写完再读，防止字段别名。 |
| 11 | `simt-thread-mask` | 初始零、全 1、低 16 位有效。 |
| 12 | `simt-reset` | 写 RESET 后 Thread X、Block X、Warp、Mask 为零。另验复位前非零与 VRAM 保留。 |
| 13 | `kernel-exec` | 上传 RV32 整数程序并 DISPATCH，8 个线程输出 0–7，立即读到 READY。 |
| 14 | `fp-kernel-exec` | RV32F 转换、乘加运算，输出 1 至 15 的奇数。 |
| 15 | `lp-convert` | 4 个线程分别完成 BF16 和 FP8 E4M3 往返，结果 42、2。 |
| 16 | `lp-convert-e5m2-e2m1` | 覆盖 E5M2、FP4 E2M1 及有符号输入，结果 `[4, 2, -3, -2]`。 |
| 17 | `lp-convert-saturate` | 验零值、过大有限值及正无穷，结果 `[0, 0, 6, 448, 448]`。 |

### 独立补测与 Review

以下项目另行验收，保持原评分分母为 17。

- **控制与属性**。复核 DEV_CAPS、READY/BUSY/ERROR、ENABLE 置位和清除。核对 MMIO 宽度与对齐限制、VRAM 大小合法性、固定 32 Lane 约束以及 realize 失败时的资源回收。
- **DMA 数据**。在可用 Guest RAM 内分配不重叠的 A、B，填入 257 字节变化数据和不同哨兵。通过 BAR0 启动 A → VRAM、VRAM → B，每步等完成。检查数据同步可见与 1 ms 虚拟时间后完成通知的顺序，主动推进 QTest 时钟。比较全部字节与边界，换数据再跑。验证 BUSY、COMPLETE、DMA_DONE、IRQ_EN、屏蔽和 IRQ_ACK 写 1 清除。禁止 BAR2 直接拷贝替代。
- **越界与错误**。用离 VRAM 末尾 8 字节的偏移请求 16 字节 DMA。验证拒绝、错误可见、目标和哨兵不变、按位清错后合法请求可恢复。再测未使能、零维度和非法入口的 DISPATCH。BAR2 窗口外地址可能无法路由至设备，设备内范围校验另走 DMA 或 kernel 访存覆盖。
- **软复位**。先写非零上下文并读回，留 VRAM 哨兵，在有待通知任务时触发 RESET。控制、错误、中断、参数和上下文回初值，READY 有效，显存保留，推进时间后没有旧请求的完成通知。
- **执行模型**。从取指、译码、寄存器写回追到 VRAM，检查 x0、每 Lane 的 PC、mhartid、活跃掩码、最后一个不足 32 线程的 Warp 和多 Block。覆盖非法指令、越界、每 Warp 100,000 周期上限、舍入与饱和边界。记录 RV32I、RV32F 与低精度扩展的实际支持范围，按手册补齐，避免把五个小 kernel 当作完整 ISA 验收。

## Phase 2 · RISC-V Linux Guest 的 PCI 驱动

1. **启动与枚举**。记录内核、rootfs、固件、模块构建树和完整启动参数。用本树 `qemu-system-riscv64`、`virt`、`-device gpgpu`。核对 PCI、MSI、IMSIC 支持和 Guest 内 `lspci -nn -d 1234:1337`、`lspci -vv`。
2. **最小驱动**。注册 `pci_driver`，完成匹配、`probe/remove`、设备使能、资源申请、BAR 映射、`readl/writel`。通过 `/dev/gpgpu0` 和信息查询 ioctl 返回 ID、版本、容量。多次装卸、重载再查询，核对失败回滚和内核日志。
3. **实际搬运**。设置 Bus Master 与 DMA mask，分别理解 coherent 分配和 streaming 映射的生命周期。使用 Linux DMA API 返回的设备地址，管理请求描述符，配置 MSI-X 和 ISR。校验长度 1、257、4096 的 Guest RAM → VRAM → Guest RAM，统计完成向量、请求号、字节和数据差异。
4. **故障与回收**。测越界、无效句柄、传输前故障、屏蔽中断引起的超时、关闭和卸载。禁用 CPU 拷贝回退。停止设备访问并处理迟到中断后再回收 DMA 映射、缓冲区和 IRQ。失败后重试成功。
5. **用户接口**。约定有版本的 ioctl、限定对象和范围的 mmap、提交与等待语义。至少通过一个用户程序用已验证的 RV32 kernel 完成提交和结果读取，再向 UMD 提供稳定接口。

## Phase 3 · C/C++ UMD

- 实现设备发现、打开与关闭、Context、VRAM 分配与释放。先说明 KMD 授权的显存范围、UMD 的子分配策略和句柄归属。测对齐、互不覆盖、容量不足、重复释放和 Context 销毁。
- 装载 RV32 代码，按约定打包参数，构造 Command Buffer，提交并关联请求号、完成状态、超时和错误。验证越界、无效维度、跨 Context 误用及中途失败的资源回滚。
- 画出一次传输和一次 launch 的系统调用，区分本地状态操作、共享缓冲区访问和必须由内核仲裁的动作。统计 ioctl 与主动等待次数，在有证据后再消除冗余同步。

## Phase 4 · C++ Mini CUDA Runtime

- 建议 API 为 `gpgpuInit`、`gpgpuGetDeviceCount`、`gpgpuGetDeviceProperties`、`gpgpuMalloc`、`gpgpuFree`、`gpgpuMemcpy`、`gpgpuLaunchKernel`、`gpgpuDeviceSynchronize`。对应用呈现 `libgpgpu`，内部分清 Runtime 策略与 UMD 机制。
- 固化 kernel ABI，写明二进制格式、入口、参数顺序、对齐、字节序、设备指针表示、Grid/Block、全局索引、尾部检查及结束与完成协议。首版可用手写 RV32 汇编配头文件。
- 应用只能通过自己的库走完整驱动链路。预填输出哨兵，独立计算 CPU Reference，逐项核对。建议 Vector Add 测 1、33、257 个元素，MatMul 测 `2×3 · 3×4` 和 `4×4 · 4×4`，ReLU 混合负、零、正数。换输入重复运行，浮点说明误差阈值。
- 留下构建、启动、运行说明和一份从输入 DMA 到结果校验、释放的日志。到这里单独验收进阶实验一。

## Phase 5 · Command Queue 与异步提交

- 先设计单个 Ring Buffer，写明 Producer、Consumer、Descriptor、读写指针、序号、Doorbell、命令提取、完成通知与 Fence。保留原 BAR0 路径。讨论队列内存归属、谁有权敲门、如何限制地址和复位请求。
- 以容量 4 连续提交 20 个可区分任务。暂停消费制造队满，验证明确的背压及恢复、多次回绕、顺序、无丢失和无重复。推迟某条完成通知，证明槽位已取走与结果可用是两个时点。
- 逐步解释描述符可见、发布写指针、MMIO 通知、取走、结果写回和 Fence 可见的先后关系，并按共享内存类型选择屏障。对照公开的 NVIDIA GPFIFO、QMD 和 AMD User Mode Queue。

## Phase 6 · Stream 与 Event

- 建议 API 为 `gpgpuStreamCreate`、`gpgpuStreamDestroy`、`gpgpuStreamSynchronize`、`gpgpuMemcpyAsync`、`gpgpuEventCreate`、`gpgpuEventRecord`、`gpgpuEventQuery`、`gpgpuEventSynchronize`、`gpgpuStreamWaitEvent`。同时定义 Event 的释放方式。
- 每条 Stream 内有序，独立 Stream 在无依赖时能够推进。可先用一个可单步运行的软件调度器复用硬件队列，不预设一一映射。测跨流依赖、查询未完成与完成、超时和多线程并发提交。
- **重录反例**。先暂停调度。A 写 `x=1`、记录 E₁。B 等 E₁、执行 `y=x`、记录 F。A 等 F、在同一个 E 上记录 E₂。恢复后要求有限时间内两流都结束且 `y=1`。旧 Wait 若追随 E₂ 会形成环。日志保留 Stream、序号、代次与依赖边。
- 在途任务使用的 Buffer、Event 和 Context 在完成前不得被回收或复用。测并发释放、销毁与错误唤醒。构造环时应给出可定位的错误或超时诊断。

## Phase 7 · RTX 5070 实机对照

使用 [CUDA Driver API](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/driver-api.html) 单独编译 NVIDIA 对照程序。先用同一组输入和依赖检查输出、错误、同步与 Event 语义。可沿用先前清单的 7 种长度 `1/127/128/129/257/4095/65537`，各 10 组。两端分别留日志。

实机研究 Kernel Launch Latency、CPU Submission Overhead、Queue Depth、Stream 同步、Event、内存分配和 CUDA Graph 实例化与重放。分离 CPU 调用耗时、排队与设备执行区间，记录驱动/Toolkit、预热、批量、同步点和分位数。说明推断队深的局限。QEMU 用于验证功能和状态顺序，不据其用时推导 RTX 性能。

## 可选方向 · Vortex

若选择[进阶二](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-exper-manual/#vortex-simx-qemu-ai)，先独立跑一个 Vortex 原生例子，再按[后端提案](ARCHITECTURE.md#进阶二的可选后端提案)验证相同输入的结果、完成通知和复位。完整题目还涉及 OpenCL 软件栈及 ArceOS、rCore 的适配验证，需单独规划。当前不增加构建依赖，Linux 进阶一的范围保持不变。
