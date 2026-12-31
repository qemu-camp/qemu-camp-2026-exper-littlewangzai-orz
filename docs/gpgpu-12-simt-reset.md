# 测试 12 · 软复位之后还要恢复 ENABLE 吗？

2026-12-31 · `simt-reset` · [回到进度](PROGRESS.md)

## 我的问题

如果设备原来已使能，向 `GLOBAL_CTRL` 写 RESET 后，谁触发复位？复位已经将控制寄存器清零，还要恢复之前的值吗？

### 我的解答

低两位里，ENABLE 是 `01`，RESET 是 `10`。我看到复位函数会清零 `global_ctrl` 和 `error_status`，所以觉得不用再恢复原值，想让写回调判断 `val` 后触发复位。

## 陪练提示

驱动写 BAR0 + `0x0100`，QEMU 把这次写入的数据作为 `val` 传给[写回调](../hw/gpgpu/gpgpu.c#L154)。`val` 是输入，设备保留的控制状态在 `gpu->global_ctrl` 里。写回调负责识别本次请求。之前的 ENABLE 值不影响能否请求复位。

按[控制位定义](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/#62-global_ctrl-offset-0x0100)和[软复位规则](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/#65)推演，下面只看低两位，左边为 RESET，右边为 ENABLE。

| 写入 | 动作 | 操作结束后读回 GLOBAL_CTRL |
| --- | --- | --- |
| `00` | 禁用，保留上下文 | `00` |
| `01` | 使能 | `01` |
| `10` | 软复位 | `00` |
| `11` | RESET 位仍为 1，按复位规则处理 | `00` |

复位后 `GLOBAL_STATUS` 恢复 READY，`GLOBAL_CTRL` 的 ENABLE 和 RESET 都为 0。若驱动想继续运行任务，需要重新使能。复位后再把旧控制值或这次的 `val` 写回去都会破坏复位结果。

### 现成的复位函数能直接用吗？

[gpgpu_reset](../hw/gpgpu/gpgpu.c#L402) 是[注册给 QEMU 的设备复位回调](../hw/gpgpu/gpgpu.c#L458)。它清控制、错误、中断、SIMT、kernel 参数和 DMA 状态，恢复 READY 并取消定时器，最后还会清空 VRAM。按[已有决策 D03](DECISIONS.md#d03--保留设备协议的可观察行为)，两条复位路径可共用状态清理逻辑，软复位要保留显存。

## 如何验证

[测试 12](../tests/qtest/gpgpu-test.c#L476-L496) 直接写 Thread X、Block X、Warp、Mask，然后写 RESET。它没有先写 GPU 的 ENABLE，也没有检查 VRAM。另测时可以先写非零 Thread X 和显存标记，分别写 `00`、`10`、`11`。每轮重新设置初值，检查上下文、控制寄存器、READY 和显存。仅看控制寄存器读回 0 无法区分禁用和复位。

从仓库根目录运行，先确认构建成功。

```bash
make -f Makefile.camp build
export QTEST_QEMU_BINARY=./build/qemu-system-riscv64
prefix=/riscv64/virt/generic-pcihost/pci-bus-generic/pci-bus/gpgpu/gpgpu-tests
QTEST_TRACE='memory_region_ops_*' ./build/tests/qtest/qos-test -p "$prefix/simt-reset" --tap -k
QTEST_TRACE='memory_region_ops_*' ./build/tests/qtest/qos-test -p "$prefix/global-ctrl" --tap -k
```

### 旧构建观察

学习者编辑条件时，源码 `3f69332` 的表达式尚未写完，未生成新二进制。用上次构建核对测试输入，03 写 1 读回 1。12 的 trace 显示向 `0x40000100` 写入 2，接着在 `0x40001000` 读到 123，首个清零断言失败。新实现待复测。

## ENABLE 和 READY 都是 1，该用哪个宏？

### 我的思路

先看有没有软复位请求，有就清除控制寄存器和 SIMT 上下文。写入 1 时使能设备。我在考虑这里是否应该用 READY 宏。

### 陪练提示

查看[两个宏所属的寄存器](../hw/gpgpu/gpgpu.h#L130-L137)。`GLOBAL_CTRL` 的 bit 0 由驱动写入，用 `GPGPU_CTRL_ENABLE` 表示是否允许设备工作。`GLOBAL_STATUS` 的 bit 0 由设备维护，用 `GPGPU_STATUS_READY` 报告是否就绪。[软复位结束](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/#65)时正好可以同时观察到 ENABLE 为 0、READY 为 1。

### 首版复测

源码 `4ec4b2b`。原测试 03 和 12 均通过。独立 QTest 进程映射 BAR0 到 `0x40000000`、BAR2 到 `0x48000000`，显存开头写入 `0x12345678`。每轮先使能，设置 Thread X 为 123、Lane 为 17、IRQ_ENABLE 为 7、Grid X 为 42、DMA_SIZE 为 4096，再向 GLOBAL_CTRL 写入下表的值。

| 写入 | CTRL 读回 | Thread X | Lane | 观察 |
| --- | --- | --- | --- | --- |
| 0 | 1 | 123 | 17 | 两个条件都不成立，旧的 ENABLE 没清除 |
| 1 | 1 | 123 | 17 | 保持使能 |
| 2 或 3 | 0 | 0 | 17 | 复位优先，遗漏 Lane |
| 5 | 5 | 123 | 17 | 整个写入值被保存，包含保留位 |

所有轮次显存标记都保留。IRQ_ENABLE、Grid X 和 DMA_SIZE 在复位后仍为原值。[软复位函数](../hw/gpgpu/gpgpu.c#L134)还遗漏了 Barrier、错误和中断状态，也没有取消定时器。未实测在途任务。

正常启动时 STATUS 已经是 1，复位后读到 1 无法证明恢复了 READY。另起 GDB，在首次读 STATUS 时用 `set ((GPGPUState *)opaque)->global_status = 2` 模拟 BUSY。向 CTRL 写 2，再读 STATUS 仍为 2，预期为 1。没有实际运行 kernel。

### 内核参数清零

按学习者要求，在[软复位函数](../hw/gpgpu/gpgpu.c#L145)中用 `memset` 清零整个 [GPGPUKernelParams](../hw/gpgpu/gpgpu.h#L185)。源码 `5510637` 验证时，通过 BAR0 写入 Grid (2, 3, 4)、Block (5, 6, 7)，通过 BAR2 写入 `0x12345678`。向 GLOBAL_CTRL 写 2，在 GDB 的 `gpgpu_simt_reset` 入口将两个地址和共享内存大小设为非零。复位返回后，六个维度读回均为 0，GDB 确认整个 `gpu->kernel` 为零，显存标记保持原值。

## 为什么可以省掉单独判零？

### 我的追问

我想让低两位决定动作。使能时存入 `GPGPU_CTRL_ENABLE` 就能避免保存高位。低两位是 `00` 时，能省掉单独判零的分支，是因为之前已经清零了吗？

### 我的解答

没有复位请求时，我把 `val` 和 `GPGPU_CTRL_ENABLE` 按位与的结果写到 `global_ctrl`。看低两位，`01 & 01` 得到 `01`，`00 & 01` 得到 `00`。两种结果都直接写入，所以不需要再单独判断零。

### 陪练解释与实测

每次进入[写回调](../hw/gpgpu/gpgpu.c#L162)时，设备仍记着上一次的值。没有复位请求时，取出的 ENABLE 位本身就可能是 0 或 1。每次都把这个结果写入寄存器，才可以省掉单独判零。只删除现有的清零分支会让先前的 1 留下来。

源码 `e496c64` 在同一设备上向 BAR0 偏移 `0x0100` 依次写 1、4、0、4，逐次读回 1、1、0、0。两次写 4 都跳过了赋值，因为 `0100` 虽然低两位是 `00`，整个数却不等于 0。[手册 §4.3](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/#43-mmio) 要求软件向保留位写 0。写 4 用于观察分支行为，正常禁用写 0。
