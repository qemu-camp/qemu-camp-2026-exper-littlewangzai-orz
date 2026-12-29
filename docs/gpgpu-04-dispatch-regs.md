# 测试 04 · 写了六个维度，原测试读回几个？

2026-12-29 · QEMU Camp 2026 · `dispatch-regs` · [回到进度](PROGRESS.md)

## 我的问题

实验 4 已经通过了，还有没有遗漏？

### 我的解答

待补充。

## 代码中的尝试

在 [gpgpu.h](../hw/gpgpu/gpgpu.h#L92) 找到六个偏移，再对照 [GPGPUKernelParams](../hw/gpgpu/gpgpu.h#L185)。本次实现用两组独立的 `uint32_t[3]` 保存维度，X、Y、Z 依次对应下标 0、1、2。六组读写分支均已配对。

| BAR0 偏移 | 实例字段 | [原测试](../tests/qtest/gpgpu-test.c#L214)写入 | 原测试实际读回 |
|---|---|---|---|
| `0x310 / 0x314 / 0x318` | `kernel.grid_dim` | 64、32、1 | X、Y、Z，写 Block 之前读取 |
| `0x31c / 0x320 / 0x324` | `kernel.block_dim` | 256、1、1 | 仅 X |

[实验手册](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-exper-manual/#test-dispatch-regs)列出两组维度的读回验证。[第 228–234 行](../tests/qtest/gpgpu-test.c#L228)写完 Block 后只断言 X。假如 Block Y 误写到了 Grid Y，先前的 Grid 断言已经结束，Block X 又仍是 256，原测试就会漏掉这个错误。

### 陪练讲解 · 跟一笔 Block Y 写入

1. [qpci_io_writel](../tests/qtest/libqos/pci.c#L478) 把 4 编成小端的四个字节，写到映射基址加 `0x320`。本次总线地址为 `0x40000320`。
2. [gpgpu_realize](../hw/gpgpu/gpgpu.c#L214) 注册 BAR0 时把设备实例传给控制回调。[写分支](../hw/gpgpu/gpgpu.c#L102)收到区域内偏移 `0x320`，只改变 `kernel.block_dim[1]`。
3. [qpci_io_readl](../tests/qtest/libqos/pci.c#L425) 经[读分支](../hw/gpgpu/gpgpu.c#L64)取回 4。配置维度期间，CTRL、STATUS、ERROR_STATUS 保持 0、1、0。启动计算另有 [DISPATCH](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/#82) 写操作。

Grid 表示各方向的 Block 数，Block 表示每个 Block 各方向的线程数。[NVIDIA cuLaunchKernel](https://docs.nvidia.com/cuda/cuda-driver-api/cuda_driver_api/group__CUDA__EXEC.html) 和 [AMD hipModuleLaunchKernel](https://rocm.docs.amd.com/projects/HIP/en/latest/reference/hip_runtime_api/modules/execution_control.html) 也区分这两组三维参数。这里可以类比参数含义，BAR0 偏移和触发方式只适用于本实验设备。

## 实测与 Review

**本地复测**　`176c54b` 上重跑原用例，Grid 读回 `(64, 32, 1)`，Block X 读回 `256`，10 次访问均为 4 字节。下文的六维独立探针和 GDB 检查沿用此前记录。

**六个维度的对齐 32 位读写通过。** 原单测为 `ok 1`、`1..1`，trace 显示 6 写 4 读。独立进程启动时六项均为零，写原样例后读到 `(64,32,1)` 和 `(256,1,1)`。再用互异值 `(7,5,3)` 和 `(8,4,2)`，逐个字段写入带最高位的值、零、原值。每写一次都正序和逆序读完六项，18 轮均通过。此处只测寄存器存取，没有用大维度启动计算。

若读写两边同时交换 Y/Z，下标错误也可能逃过回读检查。用 GDB 在 `gpgpu_ctrl_read` 的 `addr == 0x310` 处停下，查看 `p ((GPGPUState *)opaque)->kernel`，确认内部 `grid_dim = {7, 5, 3}`、`block_dim = {8, 4, 2}`。

| 优先级与位置 | 触发条件和影响 | 复核目标 |
|---|---|---|
| 高 · [GLOBAL_CTRL 写分支](../hw/gpgpu/gpgpu.c#L93) | 写 2 请求软复位，CTRL 仍为 2，六个维度全保留。新任务可能沿用旧配置。 | [§6.5](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/#65) 要求 CTRL 和内核参数清零、VRAM 保留。QMP `system_reset` 后重新映射，六项确实清零，但[整机复位](../hw/gpgpu/gpgpu.c#L275)还会清 VRAM。 |
| 中 · [BAR0 访问宽度](../hw/gpgpu/gpgpu.c#L121) | Grid X 先写 `0x1234`，再从同一地址写单字节 `0x56`，整项变为 `0x56`。trace 中两次回调的 `size` 都是 4。 | 按 [§4.3](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/#43-mmio) 限制对齐 4 字节请求。对照 [MemoryRegionOps](../include/system/memory.h#L325) 中的 `.valid` 和 `.impl`，复测窄写后原值应保留。 |
| 低 · [写回调格式](../hw/gpgpu/gpgpu.c#L91) | `checkpatch.pl` 报告关键字后缺空格、左花括号另起一行。 | QEMU 风格为 `switch (addr) {`。 |

**路线图的额外检查。** [§8.1](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/#81) 还定义了代码地址。当前读写回调未处理 `KERNEL_ADDR_LO/HI`。写入 `0x1000`、1 后，两半仍读回 `0xffffffff`，GDB 看到 `kernel_addr` 仍为 0。高半写 1 仅检查存储。另将 Block Z 设为零，其余维度设为 1。使能后写 DISPATCH，`ERROR_STATUS` 仍为 0，缺少 [§8.2](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/#82) 要求的 `INVALID_CMD`。零维度应在尝试启动时判错，配置阶段可以读写零。这两项都超出实验四原测例。

这六个写分支只更新实例字段，读分支无副作用。未新增分配、定时器、锁或循环。未验证并发提交时的写入顺序、有效内核执行、Guest CPU 异常或真机行为。

## 独立复现

先运行[根目录构建和单测命令](PROGRESS.md#在仓库根目录复现)。另启动临时进程，按下方顺序输入 QTest 命令。地址只适用于本次 `virt`、`00:04.0` 和空闲的 MMIO 窗口。用 Ctrl+C 结束。

```bash
./build/qemu-system-riscv64 -M virt,aclint=on,aia=aplic-imsic -nodefaults \
  -display none -accel qtest -qtest stdio -qtest-log /dev/null \
  -device gpgpu,addr=04.0 -trace 'memory_region_ops_*'
```

前两次读应得到 `0x13371234` 和 `0x47505055`。再看六个维度的读数。

```text
readl 0x30020000
writel 0x30020010 0x40000000
writew 0x30020004 0x6
readl 0x40000000
writel 0x40000310 7
writel 0x40000314 5
writel 0x40000318 3
writel 0x4000031c 8
writel 0x40000320 4
writel 0x40000324 2
readl 0x40000310
readl 0x40000314
readl 0x40000318
readl 0x4000031c
readl 0x40000320
readl 0x40000324
```

在同一进程中，先检查地址两半，再请求软复位并重读 CTRL、Grid X 和 Block Y，最后单独比较宽写和窄写。

```text
writel 0x40000300 0x1000
writel 0x40000304 1
readl 0x40000300
readl 0x40000304
writel 0x40000100 2
readl 0x40000100
readl 0x40000310
readl 0x40000320
writel 0x40000310 0x1234
writeb 0x40000310 0x56
readl 0x40000310
```

另起进程，只重复第一组的前四行映射操作，再检查零维度提交前后的 ERROR_STATUS。

```text
writel 0x40000310 1
writel 0x40000314 1
writel 0x40000318 1
writel 0x4000031c 1
writel 0x40000320 1
writel 0x40000324 0
writel 0x40000100 1
readl 0x40000108
writel 0x40000330 1
readl 0x40000108
```

## 陪练追问

请沿 Block Y 的写入和读回路径解释，如果它误写到 Grid Y，原测试为什么仍能通过？你会怎样安排写入值和读取顺序来抓住它？
