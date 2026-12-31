# 测试 10 · 先写 17 再写 32，LANE_ID 应该读回多少？

2026-12-31 · `simt-warp-lane` · [回到进度](PROGRESS.md)

## 我的问题

写 `LANE_ID` 时想用 `if` 判断 `val` 是否在 0–31 内，越界该做什么？开源实现考虑过这种情况吗？

### 我的解答

想在 0–31 范围内才写入。越界时的处理待定。

## 手册和测试各规定了什么

[硬件手册 §10.1](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/#101) 规定主机能读写 BAR0 偏移 `0x1024`，Lane 号为 0–31，未规定超出范围时的行为。[§8.2](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/#82) 对某些非法 `DISPATCH` 明确要求忽略并置 `INVALID_CMD`，这条规则不能直接套用到 `LANE_ID`。

[第 10 项 QTest](../tests/qtest/gpgpu-test.c#L418-L426) 先写 Warp 3 并读回，再写 Lane 17 并读回。[写回调](../hw/gpgpu/gpgpu.c#L206)收到的 `val` 是无符号的 `uint64_t`，[保存字段](../hw/gpgpu/gpgpu.h#L224)是 `uint32_t`。两种类型都装得下 32。初版直接读回，第二版在[读回调](../hw/gpgpu/gpgpu.c#L123)中取低 5 位。

## 开源代码对照

假设 Warp 宽度为 32，先写 17，再写 32。下表是按源码推演的结果。

| 参考 | 第二次写入的效果 | 读回值 |
| --- | --- | --- |
| [同题 silicalet](https://github.com/qemu-camp/qemu-camp-2026-exper-silicalet/blob/4c77ba5a00e082432cf3e3a380013fc566a067e3/hw/gpgpu/gpgpu.c#L297-L299) | 保留低 5 位，32 映射到 Lane 0 | 0 |
| [同题 xiaoerlang0359-debug](https://github.com/qemu-camp/qemu-camp-2026-exper-xiaoerlang0359-debug/blob/f5e535d572d51a2fbded0f7a2a24121edf9b4464/hw/gpgpu/gpgpu.c#L337-L345) | 检查越界并置错误位，判断结束后仍执行赋值 | 32 |
| 借鉴 QEMU Virtio PCI 的[队列索引写入](https://github.com/qemu/qemu/blob/v10.2.0/hw/virtio/virtio-pci.c#L1695-L1699)与[读回](https://github.com/qemu/qemu/blob/v10.2.0/hw/virtio/virtio-pci.c#L1589-L1591) | 将“超范围不更新”用于本题，保留原来的 Lane | 17 |

GPU 线程一侧又有不同的输入来源。[NVIDIA PTX 的 %laneid](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html#special-registers-laneid) 只读。[GPGPU-Sim](https://github.com/gpgpu-sim/gpgpu-sim_distribution/blob/c3eeb6d19016960ab66789efdd8a3200cc30222a/src/cuda-sim/ptx_sim.cc#L259-L260) 用线程编号对 Warp 宽度取余求出它在 Warp 中的位置。本题的主机传入的已经是 Lane 号。

## 本地实测

在仓库根目录执行下面的命令。

```bash
make -f Makefile.camp build
QTEST_TRACE='memory_region_ops_*' QTEST_QEMU_BINARY=./build/qemu-system-riscv64 \
  ./build/tests/qtest/qos-test -p /riscv64/virt/generic-pcihost/pci-bus-generic/pci-bus/gpgpu/gpgpu-tests/simt-warp-lane --tap -k
```

设备源码 `16bf584` 的直接赋值版本通过原测试，trace 中 Warp 和 Lane 的写入与读回分别为 `0x3` 和 `0x11`，宽度均为 4 字节。

独立复核时按[进度页的 QTest 步骤](PROGRESS.md#独立复核-32-mib-与-4-gib)映射 BAR0，省略 `vram_size` 参数使用默认容量。在同一设备上先向 `0x40001020` 写 3，然后逐次写入并读回 `0x40001024`。每轮都读回 Warp、ERROR_STATUS 和 IRQ_STATUS。

| 按顺序写入 | 0 | 31 | 17 | 32 | `0xffffffff` | 0 |
| --- | --- | --- | --- | --- | --- | --- |
| 实际读回 | 0 | 31 | 17 | 32 | `0xffffffff` | 0 |
| 若越界保留旧值，预期读回 | 0 | 31 | 17 | 17 | 17 | 0 |

实测 Warp 一直为 3，两个状态寄存器一直为 0。

## 初版陪练提示

按“只有合法值才写入”的目标，建议越界保留旧值，先不加错误位或中断。`val` 无须检查负数，可参考[执行核心的固定宽度](../hw/gpgpu/gpgpu_core.h#L27)。检查两条路径是否都会结束这个 `case`。先写 17 再写 32 能区分拒绝、截断和直接保存，单从初值 0 开始写 32 区分不了前两种。

## 真实 GPU 上谁来写 Lane 编号？

### 我的追问

工业界会写 `LANE_ID` 吗？我以为和 `0x1F` 做按位与后，超出范围都会变成 0。我倾向于让错误位反映非法写入。

### 线程编号和 Lane 编号

在常规 CUDA 启动流程里，主机用 [cuLaunchKernel](https://docs.nvidia.com/cuda/cuda-driver-api/cuda_driver_api/group__CUDA__EXEC.html) 指定 Grid 和 Block 的尺寸。[GPU 按连续线程编号划分 Warp](https://docs.nvidia.com/cuda/archive/12.8.1/cuda-c-programming-guide/index.html#simt-architecture)。一维 Block 有 64 个线程时，线程 1 和 33 分属两个 Warp，在各自的 Warp 中都是 Lane 1。[AMD 的 Lane 编号](https://rocm.docs.amd.com/projects/llvm-project/en/docs-6.4.3/LLVM/llvm/html/AMDGPUUsage.html#lane-identifier)也表示线程在 wavefront 中的位置。

实验中有两种容易混淆的输入。

- [示例 kernel](../tests/qtest/gpgpu-test.c#L516-L530) 读到的 `mhartid` 同时编码了 Block、Warp 和 Lane。[按格式](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/#123-mhartid)取低 5 位时，33 代表 Block 0、Warp 1、Lane 1。
- 测试 10 的主机直接向 BAR0 的 `LANE_ID` 写 33。这个寄存器只表示 Warp 内的位置，33 已经超出范围。读回 1 会让主机无法区分原来写的是 1 还是 33。

### 第二版实测

设备源码 `5d0f5ff`。按上面的命令重新构建并复测，原测试仍通过。独立 QTest 进程中，Warp 始终为 3，错误和中断状态均为 0。

| 写入值 | 17 | 32 | 33 | 63 | 64 | `0xffffffff` |
| --- | --- | --- | --- | --- | --- | --- |
| BAR0 读回 | 17 | 0 | 1 | 31 | 0 | 31 |

低 5 位全为 0 的数是 32 的整数倍。用 GDB 在 `gpgpu_ctrl_read` 入口设置条件断点 `addr == 0x1024`，在同一设备上先写 17、再写 33，随后读一次。用 `p/d ((GPGPUState *)opaque)->simt.lane_id` 看到 33，执行 `finish` 看到返回值 1。掩码只影响读回，内部字段仍可能越界。

### 如果要让驱动发现错误

陪练建议保留之前的合法 Lane，并在写入时记录错误。这样驱动既能知道写入被拒绝，也能继续使用上一次的值。扩展现有 `INVALID_CMD` 的适用范围是一种选择，手册没有要求这么做。[错误寄存器的第 4–31 位](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/#64-error_status-offset-0x0108)保留，新增专用位需要改规格。

还要验证驱动能否清错。[现有写回调](../hw/gpgpu/gpgpu.c#L146-L148)直接覆盖错误状态。从 0 开始，向 BAR0 偏移 `0x0108` 依次写 1、1、0，实测读回 1、1、0。按写 1 清除的规则，初值为 0 时这三次都应读回 0。若采用上述扩展，可先写 Lane 17，再写 33，检查 Lane 保持 17 且错误置位，随后只清该位，验证其他错误仍然保留。

## 写 1 清除，清的是哪个寄存器？

### 我的追问

我看到现在直接给 `gpu->error_status` 赋值。驱动写 1 时，究竟清除了什么？

### 陪练解释

地址选择寄存器，写入值选择要清除的位。设备发现错误时把标志位置 1。驱动读完后，向同一个 [ERROR_STATUS](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/#64-error_status-offset-0x0108)（BAR0 + `0x0108`）写入清除请求。写入值中为 1 的位清零，为 0 的位保留。这个动作不会改动 `LANE_ID`。

假设旧值为 `1001`，表示 bit 3 的 DMA 错误与 bit 0 的无效命令同时挂起。下表每行都从这个旧值出发，只显示低四位。

| 写入值 | 应读回 | 清除的标志 |
| --- | --- | --- |
| `0000` | `1001` | 无 |
| `0001` | `1000` | 仅 INVALID_CMD |
| `1000` | `0001` | 仅 DMA_FAULT |
| `1001` | `0000` | 两个都清除 |

### 双错误复测

设备源码 `58394bc` 已将 Lane 掩码移到写回调。在独立 QTest 进程中写 Lane 17。用 GDB 设置 `break gpgpu_ctrl_read if addr == 0x108`，第一次命中时执行 `set ((GPGPUState *)opaque)->error_status = 9` 模拟两个错误。首次读回 9，随后向同一地址写 1，读回 1，Lane 仍为 17。[直接赋值](../hw/gpgpu/gpgpu.c#L146-L148)使 bit 0 仍为 1，bit 3 反而丢失。按手册应读回 8。这里手工设置了错误初值，未触发实际设备故障。
