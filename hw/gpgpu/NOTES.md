# GPGPU Experiment Notes

这个文件用于记录 GPGPU 实验的测试拆解、实现思路和 QEMU 设备模型笔记。

## 测试列表

开发时不要一上来跑完整评分脚本。建议一次只跑一个子测试，过了再进入下一题。

```bash
cd build
QTEST_QEMU_BINARY=./qemu-system-riscv64 \
./tests/qtest/qos-test \
-p /riscv64/virt/generic-pcihost/pci-bus-generic/pci-bus/gpgpu/gpgpu-tests/device-id
```

### 1. device-id

状态：已通过。

测试目标：

- 映射 GPGPU 的 PCI BAR0。
- 从 BAR0 偏移 `GPGPU_REG_DEV_ID` 读取设备标识。
- 从 BAR0 偏移 `GPGPU_REG_DEV_VERSION` 读取设备版本。
- 期望返回：
  - `GPGPU_DEV_ID_VALUE`
  - `GPGPU_DEV_VERSION_VALUE`

测试代码核心逻辑：

```c
qpci_device_enable(pdev);
bar0 = qpci_iomap(pdev, 0, NULL);

dev_id = qpci_io_readl(pdev, bar0, GPGPU_REG_DEV_ID);
g_assert_cmphex(dev_id, ==, GPGPU_DEV_ID_VALUE);

version = qpci_io_readl(pdev, bar0, GPGPU_REG_DEV_VERSION);
g_assert_cmphex(version, ==, GPGPU_DEV_VERSION_VALUE);
```

实现思路：

- `qpci_io_readl()` 是 32-bit MMIO read，所以最终传到设备回调里的 `size` 是 `4`。
- BAR0 在 `gpgpu_realize()` 中绑定到 `s->ctrl_mmio`。
- `s->ctrl_mmio` 的 read 回调是 `gpgpu_ctrl_read()`。
- 因此只需要在 `gpgpu_ctrl_read()` 里根据 `addr` 返回对应常量。

调用链可以理解为：

```text
qos-test
  -> qpci_io_readl(pdev, bar0, offset)
      -> QTest 协议请求 QEMU 做 MMIO read
          -> QEMU 内存系统找到 BAR0 对应的 MemoryRegion
              -> s->ctrl_mmio
                  -> gpgpu_ctrl_ops.read
                      -> gpgpu_ctrl_read(s, offset, 4)
```

关键点：

- 这里测的不是 PCI config space 里的 `GPGPU_DEVICE_ID`。
- 这里测的是 BAR0 MMIO 寄存器 `GPGPU_REG_DEV_ID`。
- 所以即使 `pc->device_id = GPGPU_DEVICE_ID` 已经设置，`device-id` 子测试仍然可能失败。

### 2. vram-size

状态：待实现。

测试目标：

- 读取 BAR0 中的 VRAM size 低 32 位和高 32 位寄存器。

预期实现位置：

- `gpgpu_ctrl_read()`
- 返回 `s->vram_size` 的低/高 32 位。

### 3. global-ctrl

状态：待实现。

测试目标：

- 写入全局控制寄存器。
- 读取全局控制和全局状态寄存器。
- 处理 enable/reset/error 等基础状态。

预期实现位置：

- `gpgpu_ctrl_read()`
- `gpgpu_ctrl_write()`
- 必要时复用或模仿 `gpgpu_reset()` 的状态清理逻辑。

### 4. dispatch-regs

状态：待实现。

测试目标：

- 写入 kernel 地址、kernel 参数地址、grid/block 维度、shared memory size。
- 再读回并检查寄存器值。

预期实现位置：

- `gpgpu_ctrl_read()`
- `gpgpu_ctrl_write()`
- 状态保存到 `s->kernel`。

### 5. vram-access

状态：待实现。

测试目标：

- 通过 BAR2 读写 VRAM。
- 检查写入的数据能否正确读回。

预期实现位置：

- `gpgpu_vram_read()`
- `gpgpu_vram_write()`
- 后端存储是 `s->vram_ptr`。

### 6. dma-regs

状态：待实现。

测试目标：

- DMA 源地址、目标地址、大小、控制、状态寄存器读写。

预期实现位置：

- `gpgpu_ctrl_read()`
- `gpgpu_ctrl_write()`
- 状态保存到 `s->dma`。

### 7. irq-regs

状态：待实现。

测试目标：

- IRQ enable/status/ack 寄存器行为。

预期实现位置：

- `gpgpu_ctrl_read()`
- `gpgpu_ctrl_write()`
- 状态保存到 `s->irq_enable` 和 `s->irq_status`。

### 8. simt-thread-id

状态：待实现。

测试目标：

- 读取当前 thread id 寄存器。

预期实现位置：

- `gpgpu_ctrl_read()`
- 状态来自 `s->simt.thread_id[]`。

### 9. simt-block-id

状态：待实现。

测试目标：

- 读取当前 block id 寄存器。

预期实现位置：

- `gpgpu_ctrl_read()`
- 状态来自 `s->simt.block_id[]`。

### 10. simt-warp-lane

状态：待实现。

测试目标：

- 读取当前 warp id 和 lane id。

预期实现位置：

- `gpgpu_ctrl_read()`
- 状态来自 `s->simt.warp_id` 和 `s->simt.lane_id`。

### 11. simt-thread-mask

状态：待实现。

测试目标：

- 读写 active thread mask。

预期实现位置：

- `gpgpu_ctrl_read()`
- `gpgpu_ctrl_write()`
- 状态保存到 `s->simt.thread_mask`。

### 12. simt-reset

状态：待实现。

测试目标：

- reset 后 SIMT 上下文恢复到初始状态。

预期实现位置：

- `gpgpu_reset()`
- `gpgpu_ctrl_write()` 中的 reset 处理。

### 13. kernel-exec

状态：待实现。

测试目标：

- 写入 kernel 配置并触发 dispatch。
- 执行简化 kernel。
- 检查执行完成后的状态和结果。

预期实现位置：

- `gpgpu_ctrl_write()` 中处理 `GPGPU_REG_DISPATCH`。
- `gpgpu_kernel_complete()`。
- `gpgpu_core_exec_kernel()`。

### 14. fp-kernel-exec

状态：待实现。

测试目标：

- 执行包含浮点运算的 kernel。

预期实现位置：

- `gpgpu_core_exec_warp()`
- `gpgpu_core_exec_kernel()`。

### 15. lp-convert

状态：待实现。

测试目标：

- 低精度数据转换基础场景。

预期实现位置：

- `gpgpu_core.c`。

### 16. lp-convert-e5m2-e2m1

状态：待实现。

测试目标：

- E5M2 到 E2M1 等低精度格式转换。

预期实现位置：

- `gpgpu_core.c`。

### 17. lp-convert-saturate

状态：待实现。

测试目标：

- 低精度转换中的饱和行为。

预期实现位置：

- `gpgpu_core.c`。

## QEMU OOP Notes

GPGPU 在 QEMU 对象模型中的位置：

```text
Object
  -> DeviceState
      -> PCIDevice
          -> GPGPUState
```

代码里通过结构体第一个字段实现类似继承：

```c
struct GPGPUState {
    PCIDevice parent_obj;
    ...
};
```

类型注册时声明 GPGPU 是 PCI 设备：

```c
static const TypeInfo gpgpu_type_info = {
    .name = TYPE_GPGPU,
    .parent = TYPE_PCI_DEVICE,
    .instance_size = sizeof(GPGPUState),
    .class_init = gpgpu_class_init,
};
```

`gpgpu_class_init()` 类似类初始化函数，用来设置类级别的回调和 PCI 元数据：

```c
pc->realize = gpgpu_realize;
pc->exit = gpgpu_exit;
pc->vendor_id = GPGPU_VENDOR_ID;
pc->device_id = GPGPU_DEVICE_ID;
pc->revision = GPGPU_REVISION;
pc->class_id = GPGPU_CLASS_CODE;
```

## realize Notes

`realize` 是设备从“一个 C 对象”变成“虚拟机里可见设备”的关键阶段。

在 `gpgpu_realize()` 里通常做这些事情：

- 分配设备运行时资源，比如 `s->vram_ptr`。
- 初始化 MMIO `MemoryRegion`。
- 把 `MemoryRegion` 注册到 PCI BAR。
- 初始化 MSI/MSI-X。
- 创建 timer。
- 设置设备初始状态。

对 GPGPU 来说，最关键的是 BAR 注册：

```c
memory_region_init_io(&s->ctrl_mmio, OBJECT(s), &gpgpu_ctrl_ops, s,
                      "gpgpu-ctrl", GPGPU_CTRL_BAR_SIZE);
pci_register_bar(pdev, 0, ..., &s->ctrl_mmio);
```

这两句的含义：

- `memory_region_init_io()` 创建一个由 read/write 回调驱动的 MMIO 区域。
- `gpgpu_ctrl_ops` 里面记录了读写回调。
- `opaque` 参数传的是 `s`，所以回调里可以通过 `GPGPUState *s = opaque;` 拿到设备状态。
- `pci_register_bar()` 把这个 MMIO 区域挂到 PCI BAR0。

## MMIO Read/Write Mapping Notes

BAR0 的 ops：

```c
static const MemoryRegionOps gpgpu_ctrl_ops = {
    .read = gpgpu_ctrl_read,
    .write = gpgpu_ctrl_write,
    .endianness = DEVICE_LITTLE_ENDIAN,
    .impl = {
        .min_access_size = 4,
        .max_access_size = 4,
    },
};
```

含义：

- BAR0 是 little-endian MMIO。
- 读 BAR0 时调用 `gpgpu_ctrl_read()`。
- 写 BAR0 时调用 `gpgpu_ctrl_write()`。
- `.impl.min_access_size = 4` 和 `.impl.max_access_size = 4` 表示当前实现只支持 4 字节访问。

测试里的：

```c
qpci_io_readl(pdev, bar0, GPGPU_REG_DEV_ID);
```

最终会变成：

```c
gpgpu_ctrl_read(s, GPGPU_REG_DEV_ID, 4);
```

测试里的：

```c
qpci_io_writel(pdev, bar0, GPGPU_REG_GLOBAL_CTRL, value);
```

最终会变成：

```c
gpgpu_ctrl_write(s, GPGPU_REG_GLOBAL_CTRL, value, 4);
```

## Daily Workflow

每天只做一个子测试：

```bash
make -f Makefile.camp build
cd build
QTEST_QEMU_BINARY=./qemu-system-riscv64 \
./tests/qtest/qos-test \
-p /riscv64/virt/generic-pcihost/pci-bus-generic/pci-bus/gpgpu/gpgpu-tests/device-id \
--verbose
```

通过后再跑总分：

```bash
cd ..
make -f Makefile.camp test-gpgpu
```

总分脚本会隐藏具体失败输出，所以调试时优先跑单项。
