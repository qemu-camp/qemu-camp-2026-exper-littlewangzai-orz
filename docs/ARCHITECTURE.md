# Mini CUDA 架构与代码导读

[当前任务](PROGRESS.md) · [验收路线](ROADMAP.md) · [待讨论方案](DECISIONS.md)

## 三个运行环境

| 位置 | 运行内容 | 观察方式 |
|---|---|---|
| WSL2 Ubuntu，x86_64 | 构建工具、`qos-test`、本树 QEMU 进程。另可运行 RTX 5070 对照程序。 | Git、编译日志、QTest、GDB、CUDA 工具。 |
| QEMU 进程内部 | 模拟 RISC-V 机器、PCI host、Guest RAM、GPGPU 及其 VRAM 后端。 | 设备回调、状态字段、虚拟时钟、QTest 日志。 |
| 模拟的 RISC-V Linux Guest | 未来的 Application、Runtime、UMD、`/dev/gpgpu0`、KMD。 | Guest 内 `lspci`、`dmesg`、`/proc/interrupts`、用户态校验。 |

当前走下面的 QTest 路径，无需启动 Guest OS。目标软件栈走 Guest 路径。图中 DMA、执行引擎、Queue 和 Guest 软件均为建设目标。RTX 5070 是单独的对照平台。

```mermaid
flowchart TB
    subgraph W["WSL2 宿主"]
        T["qos-test / libqos"]
        subgraph Q["qemu-system-riscv64 进程"]
            subgraph G["RISC-V Linux Guest（规划）"]
                A["Application"] --> R["Mini CUDA Runtime"] --> U["UMD"]
                U -->|"ioctl / mmap"| K["Linux PCI KMD"]
                K -->|"分配与映射"| M["Guest RAM 中的 DMA Buffer"]
            end
            subgraph D["Virtual GPGPU"]
                P["PCI 配置空间与 BAR0"] --> Dma["DMA Engine"]
                P -->|"DISPATCH"| C["命令处理"]
                B["BAR4 Doorbell · Phase 5"] --> C
                C --> E["SIMT 执行后端"]
                E <--> V["VRAM"]
                V <--> Dma
                B2["BAR2 窗口"] <--> V
                E -->|"完成或错误"| C
                C --> I["IRQ 状态与 MSI-X"]
                Dma --> I
            end
            K -->|"PCI / MMIO"| P
            K -.->|"队列通知方案待定"| B
            M <-->|"PCI DMA"| Dma
            I -->|"中断"| K
        end
        T -->|"QTest 协议"| P
        T -->|"直接 MMIO 验证"| B2
    end
```

## 从源码定位当前能力

[设备 Kconfig](../hw/gpgpu/Kconfig) 与 [Meson](../hw/gpgpu/meson.build) 控制 `gpgpu.c`、`gpgpu_core.c` 是否编进系统模拟器。[QTest 构建](../tests/qtest/meson.build#L333) 在 `CONFIG_GPGPU` 启用时加入 [gpgpu-test.c](../tests/qtest/gpgpu-test.c#L972)。QOS 生成 PCI 图节点，为本组实例指定 `00:04.0`。

| 入口 | 已有行为 | 仍需补齐 |
|---|---|---|
| [类型与类初始化](../hw/gpgpu/gpgpu.c#L365) | `type_init` 注册类型，父类为 `PCIDevice`。`gpgpu_class_init` 绑定生命周期、属性和 PCI 元数据。 | 核对 PCIe capability 与驱动实际需求。 |
| [gpgpu_realize](../hw/gpgpu/gpgpu.c#L254) | 按实例分配显存，注册 3 个 BAR、MSI-X、MSI 和两个虚拟定时器，写入内部 READY。 | 属性校验、初始化失败回滚、让寄存器反映内部状态。 |
| [BAR0](../hw/gpgpu/gpgpu.c#L28) | 1 MiB，64 位地址，小端。可读 ID、版本、显存容量和全局控制组初值。[控制回调](../hw/gpgpu/gpgpu.c#L162)每次处理 4 字节。[测试 03](gpgpu-03-global-ctrl.md)已验证 ENABLE 开关，[测试 04](gpgpu-04-dispatch-regs.md)已验证 Grid 和 Block 各三维独立读写。[测试 06](gpgpu-06-dma-regs.md#第四版复测)已验证 DMA 源地址、目标地址的高低位独立改写和长度读回。[测试 07](gpgpu-07-irq-regs.md)已验证 IRQ_ENABLE 改写和 IRQ_STATUS 初始值。 | 待处理 DMA 启动与状态、访问宽度校验、RESET、写 1 清错、DEV_CAPS、IRQ 置位与 ACK、KERNEL_ADDR、DISPATCH、SIMT 与 Mask。 |
| [BAR2](../hw/gpgpu/gpgpu.c#L172) | 64 位地址、可预取，默认 64 MiB。回调在宽度和范围检查后用 `ldn_le_p`、`stn_le_p` 访问 `vram_ptr + addr`。[测试 05](gpgpu-05-vram-access.md#用小端辅助函数替换两个-switch)通过，当前 QTest 路径把 8 字节请求拆成两次 4 字节访问。 | DMA 与执行器仍需共享同一份存储，并独立验证访问范围与错误报告。 |
| [BAR4](../hw/gpgpu/gpgpu.c#L215) | 32 位地址、64 KiB，读零，写无效。 | 基础阶段保留。Phase 5 再设计通知协议、队列及命令提取。 |
| [完成回调](../hw/gpgpu/gpgpu.c#L243) | 仅创建 `dma_timer`、`kernel_timer`，回调空。 | 启动、完成、故障、中断与复位取消的状态转换。 |
| [执行核心](../hw/gpgpu/gpgpu_core.c#L15) | 初始化只清空 Warp，`exec_warp` 和 `exec_kernel` 返回 0。 | 需接通 DISPATCH、初始化、译码、执行和错误传播。返回 0 不能证明产生过输出。 |
| [reset 与 exit](../hw/gpgpu/gpgpu.c#L310) | 整机复位清状态、取消定时器、清 VRAM。退出释放计时器、显存和中断能力。 | 软件 RESET 要保留 VRAM，防止过期回调写回状态。 |

### 今天追踪的一次读取

1. [qpci_device_init](../tests/qtest/libqos/pci.c#L93) 检查 PCI 配置空间的 `1234:1337`。`qpci_device_enable` 设置 PCI Command 的 IO、Memory、Bus Master，`qpci_iomap` 配置 BAR0。后续 `GLOBAL_CTRL.ENABLE` 属于设备协议，独立于 PCI Command。
2. [gpgpu_test_vram_size](../tests/qtest/gpgpu-test.c#L153) 调用两次 [qpci_io_readl](../tests/qtest/libqos/pci.c#L425)。本次映射基址是 `0x40000000`，总线读地址是 `0x4000000c`、`0x40000010`。其他拓扑中的基址可以不同。
3. QEMU 地址空间定位 `ctrl_mmio`，回调看到区域内偏移 `0x0c`、`0x10`，访问宽度 4。`opaque` 来自 [memory_region_init_io 的实参](../hw/gpgpu/gpgpu.c#L269)，对应同一个 `GPGPUState`。64 位 BAR 描述地址能力，设备信息寄存器按 32 位访问。
4. [读回调](../hw/gpgpu/gpgpu.c#L46)分别返回实例字段 `vram_size` 的低、高 32 位，无需解引用 `vram_ptr`。`qpci_io_readl` 将小端数值转换为本机整数。测试将 HI 提升到 64 位后左移再拼入 LO。详见[测试 02 的调用链与复测](gpgpu-02-vram-size.md)。

## 未来的地址和资源边界

下文的 Host 指相对于虚拟 GPU 的 Guest CPU 和 Guest RAM。Linux 驱动应遵循 [DMA API 地址模型](https://docs.kernel.org/core-api/dma-api-howto.html) 与 [PCI 资源管理](https://docs.kernel.org/PCI/pci.html)。

| 名称 | 谁使用 | 约束 |
|---|---|---|
| Guest CPU Virtual Address | Guest 用户进程或内核 CPU | 分属不同地址空间。内核映射寄存器后通过 `__iomem` 和 `readl/writel` 访问。 |
| Guest CPU Physical Address | Guest CPU 的物理地址空间 | 包括 RAM 和 MMIO 资源，不能假定与设备总线地址相同。 |
| DMA Address / IOVA | 设备访问 Guest RAM | KMD 从 DMA API 获取 `dma_addr_t`，IOMMU 可参与转换。映射随请求保活。 |
| GPU VRAM Offset | DMA 的显存端、kernel 入口及数据 | 从显存起点算字节偏移，检查所属分配、长度和加法溢出。BAR2 基址只用于 CPU 访问窗口。 |
| QEMU Host Virtual Address | 模拟器内部 C 代码 | `s->vram_ptr` 指向宿主进程内存，只在模型内部用于合法偏移。不得作为设备地址传给 Guest。 |

## 目标控制流与数据流

| 层次 | 负责 | 边界 |
|---|---|---|
| Runtime | 应用 API、默认设备与上下文策略、同步、Stream / Event 和错误转换 | 应用不直接编码寄存器。 |
| UMD | Device、Context、授权区域的 VRAM 子分配、代码加载、参数打包、Command Buffer、请求跟踪 | 本地元数据操作可在用户态完成。通过 ioctl 申请内核资源与提交，通过 mmap 访问限界共享区。 |
| KMD | PCI 资源与权限、文件和映射生命周期、DMA、参数与归属校验、提交仲裁、ISR、超时与回收 | 内核控制 DMA 地址和敏感寄存器。用户态传句柄与偏移，不接受任意设备可写的物理地址。 |
| 虚拟设备 | 消费寄存器或未来队列，访问 Guest RAM 与 VRAM，执行 RV32，写状态并通知 | 对所有入口执行设备端校验。区分错误、忙、完成和复位。 |

### 一次 H2D DMA 的目标时序

```mermaid
sequenceDiagram
    participant U as Guest UMD
    participant K as Guest KMD
    participant D as QEMU GPGPU
    participant M as Guest RAM
    U->>K: 提交缓冲区句柄、VRAM 偏移、长度和方向
    K->>K: 校验、保持引用、建立 DMA 映射和等待状态
    K->>D: BAR0 配置 SRC、DST、SIZE、IRQ，最后 START
    D->>D: 校验范围与忙状态
    D->>M: pci_dma_read 读取设备可见地址
    M-->>D: 数据进入 VRAM
    D->>D: 虚拟定时器到期，更新完成状态和 IRQ_STATUS
    D-->>K: 已启用时发送 DMA_DONE 向量 1
    K->>D: ISR 读取原因并写 IRQ_ACK
    K->>K: 唤醒等待者，按映射类型同步或解除映射
    K-->>U: 返回本次请求的结果
```

按 [硬件手册第 7、9 节](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/)，数据同步搬运，完成通知延后 1 ms **虚拟时间**。D2H 时源为 VRAM 偏移，目标为 Guest DMA 地址，模型调用 [pci_dma_write](../include/hw/pci/pci_device.h#L280)。两方向都检查 `MemTxResult`。若提交前范围校验失败，应停止传输并报告错误。超时后先确认设备停止访问，再解除映射。已发送的通知还可能迟到。

[EDU 示例](../hw/misc/edu.c#L155) 可学习 `dma_rw` 的忙时保护和 PCI 读写方向。EDU 在 100 ms 后的回调中才搬运，`edu_check_range` 只记录错误，使用 MSI 或 INTx。GPGPU 需自行实现范围拒绝、完成时序与 MSI-X。

### 从一次拷贝到并发提交（提案）

用同一笔上传请求比较三个阶段。应用一直能调用同步拷贝，等数据可用后再继续。内部可以先把“提出请求”和“等待结果”分开，首版在一次调用内完成两步。具体 ioctl 数量、数据结构和队列格式待讨论。

| 阶段 | 怎样找到这次操作的结果 | 反例与验收 |
|---|---|---|
| 进阶一，单个请求 | 驱动在写 START 前登记当前请求并持有缓冲区。收到通知后，检查原因和 DMA 状态，确认对应中断，再唤醒等待者。 | 故意延迟完成通知。等待超时后先停止设备访问、处理旧通知，再复用资源，避免把旧中断算到下一次拷贝上。 |
| 单队列，多条命令 | 设备按序完成时，可用队列内的完成序号标出已结束的连续区间，另记各项错误。中断提示驱动来查进度。 | 让两次拷贝在驱动处理前完成，合并通知，核对两份数据、两个结果。若允许乱序完成，单个最大序号不足以说明前面都已完成。 |
| Stream / Event | 每条 Stream 保留自己的提交顺序。记录 Event 时关联具体工作，Wait 捕获调用时已记录的那一次。 | 两条 Stream 复用一个队列也应遵守依赖。重录 Event 后，先前提交的 Wait 仍等原来的工作。 |

设备仍按手册维护 IRQ_STATUS 和 IRQ_ACK。多请求的完成记录属于后续扩展。第 07 题的[中断位与完成次数](gpgpu-07-irq-regs.md#从一次中断能知道几次搬运完成吗)解释了为什么需要它。

### 从 kernel 到异步队列

- **同步入口**。UMD 装载代码与参数，KMD 写入口和 Grid/Block 后触发 BAR0 `DISPATCH`。设备检查 ENABLE、BUSY、维度与地址，非法请求报告 INVALID_CMD。合法请求置忙，按 Grid → Block → Warp → Lane 执行，结果写入 VRAM 后更新 READY 与 KERNEL_DONE。原测试 [第 574–584 行](../tests/qtest/gpgpu-test.c#L574) 紧接着检查结果，不能依赖测试额外推进时间。
- **SIMT 模型**。[GPGPUWarp 与 GPGPULane](../hw/gpgpu/gpgpu_core.h#L47) 定义活跃掩码、整数/浮点寄存器、PC、FCSR 和 mhartid。每 Warp 最多 32 Lane。低 5 位只是 Lane，跨 Warp 或 Block 需结合更高位和维度。GPU 核心的只读 CTRL 窗口从 `0x80000000` 开始，与 CPU 的 BAR0 偏移布局不同。基础模型串行处理 Warp，先用一维线程，不依赖跨 Warp Barrier。
- **队列扩展**。生产者写完 Descriptor → 发布写指针 → 通知 Doorbell。消费者观察写指针后取走命令、更新读指针，执行结束才发布结果及 Fence。读指针推进只说明命令槽能否复用，数据和参数仍要等执行完成。分别检查 CPU 线程间顺序、DMA 共享内存可见性与 MMIO 顺序。coherent 分配本身不能保证发布顺序。
- **Stream / Event**。Stream 保存逻辑次序和依赖，调度器可复用一条硬件队列。每个 Wait 按提交时的记录代次保存依赖，资源由尚未结束的任务持有。比较 [CUDA Event Record 语义](https://docs.nvidia.com/cuda/cuda-driver-api/group__CUDA__EVENT.html)。

### 进阶二的可选后端（提案）

[Vortex](https://vortexgpgpu.github.io/) 是开源 RISC-V GPU 项目，包含硬件设计、工具链和运行时。[SimX](https://github.com/vortexgpgpu/vortex/blob/c39cd87e4cd26d7f1f63a180145df7bbda79dc03/docs/designs/simx_simulator_architecture.md) 是其中按周期近似建模的 C++ 模拟器，可以研究 Warp 调度、分支分歧、屏障和缓存。它模拟的是 Vortex 架构，周期数不能换算成 RTX 5070 的性能。

在上图中，候选替换点是 **SIMT 执行后端**。保留 QEMU 的 PCI、BAR、DMA、状态和中断处理。先用[本地执行入口](../hw/gpgpu/gpgpu_core.h#L149)完成基础题，等真有第二个后端再抽取共用接口。接入前要核实三件事。

1. **程序和参数**。核对指令扩展、线程编号、入口及参数布局。同一个算法允许分别编译，不能假定第 13 题的机器码能直接在 SimX 跑。
2. **显存和时间**。BAR2、DMA 和计算应看到一致的数据。参考 Vortex 的 [gem5 C 接口](https://github.com/vortexgpgpu/vortex/blob/c39cd87e4cd26d7f1f63a180145df7bbda79dc03/sim/simx/gem5/vortex_gpgpu.h#L43-L112)区分模型推进与显存访问。该[示例的内存路径](https://github.com/vortexgpgpu/vortex/blob/c39cd87e4cd26d7f1f63a180145df7bbda79dc03/docs/designs/vortex_gem5_integration.md)使用进程内存，未走 gem5 的 DMA 端口。本项目仍由设备访问 Guest RAM。
3. **完成和复位**。后端报告完成或故障，由设备端统一更新状态和中断。用同一组输入验证两种后端的结果，补测中途复位和迟到通知。原 17 项仍在基础后端独立回归。

## Phase 0 静态审查 · 按后续影响排序

| 风险 | 依据与后续动作 |
|---|---|
| 全 1 掩盖错误 | 已实测。控制回调的默认值能同时满足 READY 和 ENABLE 位测试。对已定义寄存器逐项建模，另测位从 0 到 1 再回 0。已有 ID 分支使用字面偏移，后续维护可统一寄存器宏。 |
| 软复位误清显存 | [整机 reset](../hw/gpgpu/gpgpu.c#L337) 当前执行 `memset`。软件 RESET 写路径尚未实现，直接复用会违反手册第 6.5 节。 |
| MSI-X 消息未接通 | [msix_notify](../hw/pci/msix.c#L540) 会忽略未标记使用的向量。需检查 `msix_vector_use`、mask/PBA、IRQ_ENABLE、ACK 和复位生命周期。向量 0/1/2 分属 kernel、DMA、错误，3 保留。参考 [RISC-V IOMMU](../hw/riscv/riscv-iommu-pci.c#L103)。 |
| Guest 中断路由 | [QOS virt 配置](../tests/qtest/libqos/riscv-virt-machine.c#L131) 使用 `aclint=on,aia=aplic-imsic`。[virt 设备树](../hw/riscv/virt.c#L894) 在该 AIA 模式设置 PCI `msi-parent`。Phase 2 要核对固件、内核、向量分配和 ISR 实测。 |
| 属性与访问约束 | [pci_register_bar](../hw/pci/pci.c#L1509) 断言大小为 2 的幂。设备尚未检查容量和可配 `warp_size` 与固定数组是否一致。[MemoryRegionOps](../include/system/memory.h#L325) 的 `.impl` 描述回调宽度，Guest 接受范围由 `.valid` 描述。 |
| 初始化与迁移 | [msi_init 返回值](../hw/gpgpu/gpgpu.c#L301) 未检查，需审查 [realize 失败回滚](../hw/pci/pci.c#L2309)。[VMState](../hw/gpgpu/gpgpu.c#L352) 未覆盖 VRAM、在途 DMA、SIMT 和定时器，当前不宣称支持完整迁移。此两项为静态风险，未做故障注入或迁移实验。 |
