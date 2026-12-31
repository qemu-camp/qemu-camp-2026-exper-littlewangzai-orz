# 测试 08 · 怎么确认线程 ID 寄存器写入后能读回？

2026-12-31 · `simt-thread-id` · [回到进度](PROGRESS.md)

## 我的问题

怎么单独跑第 8 项，看到 GPU 寄存器的读写值？

### 我的解答

待补充。

## 从仓库根目录复现

原命令的 `-p` 路径正确。QEMU 和测试程序都在 `build/` 下。改过源码后先运行 `make -f Makefile.camp build`。

```bash
QTEST_TRACE='memory_region_ops_*' QTEST_QEMU_BINARY=./build/qemu-system-riscv64 \
  ./build/tests/qtest/qos-test -p /riscv64/virt/generic-pcihost/pci-bus-generic/pci-bus/gpgpu/gpgpu-tests/simt-thread-id --tap
```

在输出里找 `name 'gpgpu-ctrl'`。每行给出读或写、地址、值和宽度。通过时应看到 `ok 1` 和完整测试名。

## 代码观察与实测

[原测试](../tests/qtest/gpgpu-test.c#L340)从主机通过 BAR0 访问三个 32 位寄存器。[硬件手册 §10.1](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/)区分了主机可读写的 BAR0 和 GPU 内部只读的 CTRL 窗口。

| BAR0 偏移 | 原测试预期 | 本次结果 |
|---|---|---|
| X `0x1000` | 初值 0，写 15 读回 15 | 两次都通过 |
| Y `0x1004` | 写 7 读回 7 | 读到 0，[断言失败](../tests/qtest/gpgpu-test.c#L362) |
| Z `0x1008` | 写 3 读回 3 | 原测试已中止 |

另起 QTest 进程，向 Y 写 7 后读出 `(Y, Z) = (0, 7)`，再向 Z 写 3 后读出 `(3, 7)`。

## 陪练提示

对照 [读回调](../hw/gpgpu/gpgpu.c#L102)、[写回调](../hw/gpgpu/gpgpu.c#L167)和 [GPGPUSIMTContext](../hw/gpgpu/gpgpu.h#L219)。沿同一个偏移追踪写入和读出，检查两次访问选中的 `thread_id[]` 元素是否一致。
