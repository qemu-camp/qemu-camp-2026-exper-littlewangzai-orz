# Mini CUDA 设计决策

2026-12-27 建立。**已确定**代表学习者给出的边界或已核实的外部约束。**提案**保留可选方案，讨论后才能转成实现决定。本次没有创建软件栈目录、定义正式 ABI 或修改构建系统。

[阶段验收](ROADMAP.md) · [架构](ARCHITECTURE.md) · [当前进度](PROGRESS.md)

## 已确定的边界

### D01 · 分开记录评分、行为和理解

原始 17 项及其断言保持不变，独立补测单独统计。只看总分会把 `global-ctrl` 的全 1 返回当作使能成功。只靠旧笔记又会遗漏这个假阳性。用实测、源码和学习者的调用链复述分别验证三者。

[实验手册](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-exper-manual/) 界定训练营范围，[硬件手册](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/) 说明接口语义，[原测试](../tests/qtest/gpgpu-test.c) 确定实际评分观察点。冲突应先记录再讨论。

| 差异 | 当前处理 |
|---|---|
| 仓库 README 和原总结仍引用 stage1 | 采用本次给出的 stage2 链接，保留原文件。 |
| [本树旧规格](specs/gpgpu.rst#L142) 的设备 ID 为占位值，MSI-X 写作 64 向量 | 硬件手册、[本地头文件](../hw/gpgpu/gpgpu.h#L174) 与配置空间实测一致，按 `1234:1337` 和 4 向量规划。 |
| 手册的 `vram_size=128M` 示例与本地属性解析不同 | [属性类型](../hw/gpgpu/gpgpu.c#L231) 是 uint64。本树实测用整数字节数 `134217728`。 |
| 手册描述的辅助函数在模板中未必存在 | `exec_one_inst`、`gpgpu_dispatch_kernel` 等是设计提示。现有入口以 [gpgpu_core.h](../hw/gpgpu/gpgpu_core.h#L112) 和实际回调为准。 |

### D02 · Linux 路线与真实 DMA

KMD 运行于 QEMU 的 RISC-V Linux Guest。WSL2 运行构建工具和模拟器。进阶一可选的其他操作系统不在当前范围。QTest 先验证设备数据路径，之后 Guest 驱动再验证 DMA API、MSI-X、超时和资源归属。BAR2 直接访问可用于检查显存或原题上传代码，不能代替双向 DMA 证据。

### D03 · 保留设备协议的可观察行为

- 原测试在 DISPATCH 后立即观察 READY 和结果。保持这条路径可同步观察完成。仅依赖未来定时器完成的方案会破坏当前调用方。
- 软件 RESET 按硬件手册第 6.5 节保留显存。现有机器复位回调清显存，未来可提取共用状态清理过程，显存处理按入口区分。
- 基础阶段 BAR4 保留。第 5 阶段单独验证异步提交，区分 submitted、fetched、completed。Stream 表达逻辑顺序，可以复用硬件队列。QEMU 计时仅解释模型行为。

## 等待设计讨论的提案

### P01 · 代码目录与构建边界

**建议**　沿用 QEMU 现有设备与 QTest 位置，将驱动、库、示例放在一个独立子目录。下图仅为候选布局。

```text
hw/gpgpu/                         QEMU 设备前端与 SIMT 核心
tests/qtest/gpgpu-test.c          原始 17 项
tests/qtest/gpgpu-extra-test.c    候选独立 QTest 文件
docs/                             学习、架构与验收记录
gpgpu-stack/                      候选项目根目录
  driver/kmd/                     Guest Linux 外部模块、Kbuild
  driver/umd/                     C/C++ 用户态驱动
  runtime/                        C++ Runtime
  include/uapi/                   KMD 与 UMD 共用的版本化接口
  include/gpgpu/                  应用 API 和 kernel 约定
  kernels/                        RV32 汇编与二进制生成
  examples/                       Guest 中的三个端到端示例
  tests/                          驱动、库与异步语义测试
  benchmarks/                     RTX 5070 对照与测量
```

**理由**　QEMU 的 `include/` 已服务模拟器，Guest UAPI 不宜依赖含 QOM 类型的设备头文件。Kbuild、RV64 Linux 用户程序、RV32 kernel 及本机 CUDA 分别使用不同工具链。独立入口便于各自构建。新增 QTest 若采用独立文件，需在现有 `CONFIG_GPGPU` 条件下接入并另取测试路径，保持评分名单不变。

**备选**　直接在仓库根放 `driver/`、`runtime/` 等，层次较浅，但混合上游与实验目录。另建独立软件栈仓库可以隔离历史，代价是设备与 UAPI 的版本协调。进入 Phase 2 前讨论命名、构建方式和接口同步策略。

### P02 · 先做单个在途请求，明确权限

建议首版单设备、独占会话、一次一个在途请求，KMD 管控 BAR0、DMA 与中断。UMD 在获授权的 VRAM 范围内子分配。ioctl 传版本、句柄、偏移、长度、方向和请求号，mmap 仅暴露经过检查的缓冲区。先写清关闭、超时、映射残留与错误归属，再增加并发。

备选做法是每次分配都由 KMD 管理，便于隔离但系统调用更多。当前 RV32 执行器尚无每 Context 显存隔离，单靠 UMD 句柄无法保护不同应用。开放多进程或直映 Doorbell 前，必须解决设备端地址约束、描述符被改写及任务存活期问题。

### P03 · Kernel ABI 与库组织

建议首版以手写 RV32 汇编、头文件和显式入口描述 kernel。考虑在 VRAM 预留一块约定的参数区，约定小端、字段宽度及对齐，由分配器避开。单请求时容易观察，异步后必须按请求保留参数。硬件手册第 14 节把 KERNEL_ARGS 标为执行引擎未使用，不能假定写寄存器就能传参。

备选是在设备端扩展入口寄存器约定，把每个任务的参数区偏移传给 Lane。需要同时定义能力发现、兼容旧程序和错误处理。Phase 3 装载首个 kernel 前讨论。UMD 和 Runtime 可先在一个 `libgpgpu` 中分层，也可分库。评估标准是职责是否可独立测试、接口是否明确。

### P04 · 异步队列与依赖

建议从 KMD 仲裁的单队列开始。先验证 Descriptor 完整发布、Doorbell、队满和 Fence，再评估受限的用户队列。备选的 UMD 直接提交可减少系统调用，但增加内存隔离、可见性和退出清理的要求。Phase 5 前明确 Ring 放 Guest DMA 内存还是 VRAM、读写指针归属、回绕规则及完成序号。

建议每次 Event Record 生成独立代次，Wait 在提交时保存所等待的代次。备选的执行时查最新记录会使旧 Wait 指向未来任务，可能产生环。用 [Phase 6 的反例](ROADMAP.md) 验收。异步释放可以延迟回收，也可明确返回忙并允许重试，需在 API 定稿前选择。

## 真实软件栈对照的阅读入口

| 设计问题 | 阅读材料 |
|---|---|
| 谁管理 PCI 资源、DMA 映射与清理顺序？ | [Linux PCI](https://docs.kernel.org/PCI/pci.html) 和 [DMA API](https://docs.kernel.org/core-api/dma-api-howto.html)。 |
| Runtime 隐去了哪些 Context 与模块操作？ | [CUDA Driver API](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/driver-api.html) 与 [ROCm Systems](https://github.com/ROCm/rocm-systems) 中的用户态项目。 |
| 什么适合放在队列项，什么属于计算任务描述？ | 对照 NVIDIA 公开的 [GPFIFO 通道与资源](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/main/src/nvidia/src/kernel/rmapi/nv_gpu_ops.c) 和 [QMD 字段](https://github.com/NVIDIA/open-gpu-doc/blob/master/classes/compute/clcdc0qmd.h)，不复制厂商格式。 |
| 用户队列为何仍需要内核参与创建？ | [AMDGPU 文档](https://docs.kernel.org/gpu/amdgpu/index.html) 中的 [User Mode Queues](https://docs.kernel.org/gpu/amdgpu/userq.html)，留意 rptr、wptr、Doorbell 和权限。 |
| Wait 应等待哪次记录？ | [CUDA Event](https://docs.nvidia.com/cuda/cuda-driver-api/group__CUDA__EVENT.html) 和 [Stream](https://docs.nvidia.com/cuda/cuda-driver-api/group__CUDA__STREAM.html) 的公开语义。 |

后续定案时记录日期、讨论结论、采用理由、未选方案、影响的接口与验证方法。若新证据推翻旧决定，保留变更原因。
