GPGPU 虚拟加速器实验手册总结

来源：[https://qemu.gevico.online/exercise/2026/stage1/gpu/gpu-exper-manual/](https://qemu.gevico.online/exercise/2026/stage1/gpu/gpu-exper-manual/)

整理日期：2026-07-13

## 1. 实验目标

专业阶段 GPGPU 方向围绕一个虚拟 PCIe 3D/GPGPU 加速器展开。实验要求根据 GPGPU 硬件手册完成 QEMU 设备模型，实现从基础 PCI 设备注册到 SIMT kernel 执行的完整链路。

核心任务包括：

- PCI 设备注册与 BAR 映射。
- BAR0 MMIO 控制寄存器读写。
- BAR2 VRAM 访问。
- DMA 与 IRQ 相关寄存器建模。
- SIMT 上下文寄存器维护。
- RV32I/RV32F 简化指令解释器。
- 低精度浮点转换扩展：BF16、FP8、FP4。

主要修改位置是 `hw/gpgpu/` 下的设备源码，不应修改测题源码来绕过测试。

## 2. 环境搭建

实验基于 QEMU 开发环境，推荐 Ubuntu 24.04。GPGPU 方向使用 QTest，测题在宿主机侧编译运行，不需要 RISC-V 交叉编译工具链。

关键步骤：

```bash
# 安装 QEMU 开发依赖
sudo sed -i 's/^Types: deb$/Types: deb deb-src/' /etc/apt/sources.list.d/ubuntu.sources
sudo apt-get update
sudo apt-get build-dep -y qemu

# 安装 Rust 工具链和 bindgen
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
. "$HOME/.cargo/env"
cargo install bindgen-cli

# 配置并编译实验仓库
make -f Makefile.camp configure
make -f Makefile.camp build
```

仓库需要通过 GitHub Classroom 获取，不支持手动 fork。获取后可添加 upstream 用于同步官方更新。

## 3. 测题与提交流程

全部 GPGPU 测题都在：

```text
tests/qtest/gpgpu-test.c
```

测试框架：

- 使用 QEMU QTest。
- 通过 QOS 图框架启动并控制 QEMU。
- 通过 `qpci_io_readl` / `qpci_io_writel` 直接访问设备 MMIO。
- 不需要编写客户机程序。

建议开发流程：

1. 阅读 `tests/qtest/gpgpu-test.c` 中对应测例。
2. 对照 GPGPU 硬件手册确认寄存器、BAR、状态位和行为。
3. 修改 `hw/gpgpu/` 下设备模型。
4. 本地运行单个测例验证。
5. 通过后提交并 push 到 `main`，触发 CI 评测。

提交示例：

```bash
git add .
git commit -m "feat: implement gpgpu subject"
git push origin main
```

## 4. 本地测评命令

推荐使用评分脚本运行全部 GPGPU 测题：

```bash
make -f Makefile.camp test-gpgpu
```

也可以直接运行 QOS 测试：

```bash
cd build
QTEST_QEMU_BINARY=./qemu-system-riscv64 \
./tests/qtest/qos-test \
-p /riscv64/virt/generic-pcihost/pci-bus-generic/pci-bus/gpgpu
```

运行单个测例时使用 QOS 路径过滤，例如：

```bash
cd build
QTEST_QEMU_BINARY=./qemu-system-riscv64 \
./tests/qtest/qos-test \
-p /riscv64/virt/generic-pcihost/pci-bus-generic/pci-bus/gpgpu/gpgpu-tests/kernel-exec
```

全部基础测例通过时应覆盖 17 个子测试：

- `device-id`
- `vram-size`
- `global-ctrl`
- `dispatch-regs`
- `vram-access`
- `dma-regs`
- `irq-regs`
- `simt-thread-id`
- `simt-block-id`
- `simt-warp-lane`
- `simt-thread-mask`
- `simt-reset`
- `kernel-exec`
- `fp-kernel-exec`
- `lp-convert`
- `lp-convert-e5m2-e2m1`
- `lp-convert-saturate`

## 5. 基础实验拆解

### 实验一：`test-device-id`

目标：验证 GPGPU PCI 设备的基本 MMIO 访问能力。

重点：

- PCI 设备需要能被 QTest 找到并 enable。
- BAR0 必须正确映射到控制寄存器空间。
- `DEV_ID` 读取应返回 `0x47505055`，即 `"GPPU"`。
- `DEV_VERSION` 读取应返回 `0x00010000`，即 v1.0.0。

主要代码位置：

- `hw/gpgpu/gpgpu.c`
- PCI realize 逻辑
- BAR 注册逻辑
- `gpgpu_ctrl_read`

### 实验二：`test-vram-size`

目标：验证 VRAM 大小寄存器。

重点：

- 读取 `VRAM_SIZE_LO` 和 `VRAM_SIZE_HI`。
- 两个 32 位寄存器组合后应等于 64 MiB，即 `0x04000000`。

主要代码位置：

- `gpgpu_ctrl_read`
- `s->vram_size`

### 实验三：`test-global-ctrl`

目标：验证全局控制与状态寄存器。

重点：

- `GLOBAL_STATUS` 初始状态应包含 `READY` 位。
- 写入 `GLOBAL_CTRL = ENABLE` 后，读回应能看到 `ENABLE` 位。
- 后续 reset、dispatch、error 等行为也依赖这里的状态管理。

主要代码位置：

- `gpgpu_ctrl_read`
- `gpgpu_ctrl_write`
- `gpgpu_reset`

### 实验四：`test-dispatch-regs`

目标：验证 kernel 分发配置寄存器读写。

重点：

- Grid 维度：`GRID_DIM_X/Y/Z`。
- Block 维度：`BLOCK_DIM_X/Y/Z`。
- 写入后必须能原样读回。

主要代码位置：

- `gpgpu_ctrl_read`
- `gpgpu_ctrl_write`
- kernel 配置状态结构

### 实验五：`test-vram-access`

目标：验证 BAR2 暴露的 VRAM 区域可读写。

重点：

- BAR2 应映射 VRAM。
- 写入不同偏移的数据后，读回应一致。
- 需要处理访问大小、偏移和边界。

主要代码位置：

- `gpgpu_vram_read`
- `gpgpu_vram_write`
- `s->vram_ptr`

### 实验六：`test-dma-regs` 与 `test-irq-regs`

目标：验证 DMA 与中断寄存器。

DMA 重点：

- 源地址、目标地址、传输大小、控制寄存器可写可读。
- 状态寄存器需要反映合理初始状态。

IRQ 重点：

- `IRQ_ENABLE` 可写可读。
- `IRQ_STATUS` 初始应为 0。
- 后续 kernel 完成或 DMA 完成可能需要更新 IRQ 状态。

主要代码位置：

- `gpgpu_ctrl_read`
- `gpgpu_ctrl_write`
- `s->dma`
- `s->irq_enable`
- `s->irq_status`

### 实验七：SIMT 上下文相关 5 个测例

覆盖测例：

- `simt-thread-id`
- `simt-block-id`
- `simt-warp-lane`
- `simt-thread-mask`
- `simt-reset`

目标：验证 SIMT 上下文寄存器可读写，以及软复位会清空上下文。

重点：

- Thread ID：`THREAD_ID_X/Y/Z`。
- Block ID：`BLOCK_ID_X/Y/Z`。
- Warp/Lane：`WARP_ID`、`LANE_ID`。
- Thread Mask：初始为 0，写入后可读回。
- 触发 `GLOBAL_CTRL.RESET` 后，SIMT 状态应恢复为 0。

主要代码位置：

- `gpgpu_ctrl_read`
- `gpgpu_ctrl_write`
- `gpgpu_reset`
- `s->simt`

### 实验八：`test-kernel-exec`

目标：验证 RV32I 指令解释器和基础 SIMT 执行模型。

测试行为：

- 向 VRAM 上传一个整数 kernel。
- 配置 Grid 为 `1 x 1 x 1`。
- 配置 Block 为 `8 x 1 x 1`。
- 触发 dispatch。
- 每个线程把自己的 lane id 写到输出数组。
- 验证 `C[i] == i`，范围为 `0..7`。

涉及指令：

- `csrrs mhartid`
- `andi`
- `slli`
- `lui`
- `add`
- `sw`
- `ebreak`

主要代码位置：

- `hw/gpgpu/gpgpu_core.c`
- `exec_one_inst`
- `gpgpu_core_exec_warp`
- `gpgpu_core_exec_kernel`
- `gpgpu_dispatch_kernel`

### 实验九：`test-fp-kernel-exec`

目标：验证 RV32F 浮点指令解释。

测试行为：

- 上传浮点 kernel。
- 每个线程计算 `output[tid] = (int)(tid * 2.0 + 1.0)`。
- 验证 8 个输出值分别为 `2 * i + 1`。

涉及指令：

- `fcvt.s.w`
- `fmul.s`
- `fadd.s`
- `fcvt.w.s`

主要代码位置：

- `hw/gpgpu/gpgpu_core.c`
- `exec_one_inst` 中 `OPCODE_OP_FP` 分支
- 浮点寄存器 `fpr`

### 实验十：低精度浮点转换 3 个测例

覆盖测例：

- `lp-convert`
- `lp-convert-e5m2-e2m1`
- `lp-convert-saturate`

目标：验证 BF16、FP8、FP4 之间的低精度浮点转换。

重点：

- BF16 往返转换。
- FP8 E4M3 / E5M2 往返转换。
- FP4 E2M1 往返转换。
- 负数处理。
- 零值处理。
- 溢出饱和处理。
- Inf 饱和处理。

特别注意：

- E2M1 的 `f32 -> e2m1` 转换是手写实现，不是 softfloat 直接提供。
- 需要理解 4-bit E2M1 格式，并用 FP32 位模式实现正确舍入与饱和。

主要代码位置：

- `hw/gpgpu/gpgpu_core.c`
- `FUNCT7_FCVT_BF16`
- `FUNCT7_FCVT_FP8`
- `FUNCT7_FCVT_FP4`
- `float32_to_float4_e2m1`

## 6. 推荐调试方式

单测调试优先级高于全量评分脚本。建议每完成一个子功能，就运行对应 QOS 路径。

如果要调试设备模型，可以：

1. 启动某个 QTest 测例。
2. 在另一个终端找到 QEMU 进程。
3. 用 GDB attach 到 QEMU。
4. 在 `hw/gpgpu/gpgpu.c` 或 `hw/gpgpu/gpgpu_core.c` 设置断点。

常见断点位置：

- `gpgpu_ctrl_read`
- `gpgpu_ctrl_write`
- `gpgpu_vram_read`
- `gpgpu_vram_write`
- `gpgpu_dispatch_kernel`
- `exec_one_inst`
- `gpgpu_core_exec_warp`

## 7. 进阶实验

进阶实验不计入基础 100 分，但会作为评优和推荐参考。

### 进阶实验一：设计类 CUDA 的 GPGPU 软件栈

目标：在基础设备模型之上补齐软件侧，让用户能通过更接近 CUDA 的接口使用虚拟 GPGPU。

建议包含：

- 内核驱动：注册 PCI 设备，管理 BAR、MSI-X、DMA 描述符，对外暴露字符设备或系统调用。
- 用户态运行时库 `libgpgpu`：封装 `gpgpuMalloc`、`gpgpuMemcpy`、`gpgpuLaunchKernel` 等 API。
- 编程模型：定义 kernel 函数风格、grid/block 维度、内置变量。
- Demo：至少跑通 vector add、矩阵乘、ReLU。

评估重点：

- 软件栈层次是否清晰。
- API 是否简洁。
- 是否覆盖基础 17 个 QTest 已建模的能力。

### 进阶实验二：集成 Vortex simx 并适配 AI 软件栈

目标：用 Vortex `simx` 替换当前手写的简化 SIMT cmodel。

建议路径：

- 保留 `hw/gpgpu/gpgpu.c` 作为 PCIe 前端、BAR、寄存器、DMA 层。
- 将 `hw/gpgpu/gpgpu_core.c` 的执行后端替换为 Vortex `simx`。
- 通过 `extern "C"` 做 C/C++ ABI 桥接。
- dispatch 时传入 PC、参数和 VRAM 视图。
- kernel 完成后通过回调触发中断。
- 对接进阶实验一的软件栈，尽量适配 Vortex POCL / OpenCL 运行时。
- 目标 OS 可选 ArceOS 或 rCore。

评估重点：

- 集成完整度。
- 相比手写 cmodel 的指令和架构能力增量。
- cache、barrier、divergence 等真实 GPGPU 行为是否生效。
- 是否能跑通真实 AI workload。

## 8. 实现顺序建议

建议按测试依赖从浅到深推进：

1. 先完成 BAR0 基础寄存器：`device-id`、`vram-size`。
2. 完成全局状态和控制：`global-ctrl`。
3. 完成 kernel 分发参数寄存器：`dispatch-regs`。
4. 完成 BAR2 VRAM 存储访问：`vram-access`。
5. 完成 DMA/IRQ 寄存器：`dma-regs`、`irq-regs`。
6. 完成 SIMT 上下文寄存器和 reset：5 个 SIMT 测例。
7. 完成 RV32I 解释器与 warp 执行循环：`kernel-exec`。
8. 完成 RV32F：`fp-kernel-exec`。
9. 完成 BF16/FP8/FP4 低精度转换：3 个 `lp-convert` 测例。

这个顺序能减少后续测例因为基础寄存器、VRAM 或 reset 行为不完整而连锁失败。
