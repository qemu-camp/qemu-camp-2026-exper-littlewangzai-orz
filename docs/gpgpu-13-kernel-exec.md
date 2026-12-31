# 测试 13 · 为什么 READY 已经是 1，输出却没变？

2026-12-31 · `kernel-exec` · [回到进度](PROGRESS.md)

## 我的问题

我已经能使能设备、读写显存、设置 Grid 和 Block。现在是不是只差 `DISPATCH`？这条测试需要先完成 DMA、中断和错误处理吗？

### 我的判断

测试直接把 kernel 上传到 VRAM。我没看到它启动 DMA，想先把这条执行路径跑通。

## 从测试步骤看设备要做的事

| [QTest](../tests/qtest/gpgpu-test.c#L538-L588) 做的事 | 设备端的工作 | 当前观察 |
| --- | --- | --- |
| 使能并通过 BAR2 上传 7 个指令字 | 保存 ENABLE，把指令写入 VRAM | 在偏移 `0x00` 到 `0x18` 看到 7 次写入 |
| 初始化 8 个输出位置 | 通过同一 BAR2 写入显存 | [注释写了清零](../tests/qtest/gpgpu-test.c#L558-L561)，实际填入 `0xDEADBEEF`。这样连第 0 项有没有被覆盖也能看出来 |
| 写入口地址和维度 | [BAR0 写回调](../hw/gpgpu/gpgpu.c#L166)保存到 [GPGPUKernelParams](../hw/gpgpu/gpgpu.h#L185) | Grid、Block 和入口地址已接通，见[读回复测](#地址与参数读回复测) |
| 写 `DISPATCH` | 触发执行，运行时更新状态 | [分支](../hw/gpgpu/gpgpu.c#L248)正在补启动检查，当前草稿无法编译 |
| 读一次 `GLOBAL_STATUS`，然后逐项比对显存 | 完成时 READY 有效，8 个输出可见 | 上一版 READY 检查通过，首个输出仍是原值 |

[硬件手册 §8.2](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/#82)允许通过 DMA 或直接 MMIO 上传程序。本题走 BAR2，不启动 DMA、不等中断、不读 `ERROR_STATUS`。本题成功路径可以先同步执行。手册仍要求执行期间置 BUSY，完成后清 BUSY、记录 `IRQ_STATUS.KERNEL_DONE`，非法分发要报告 `INVALID_CMD`。记录完成位与向主机递送中断是两件事。

## 谁改变显存里的输出？

[程序](../tests/qtest/gpgpu-test.c#L528-L536)由测试提供，[执行引擎](../hw/gpgpu/gpgpu_core.c#L15-L45)需要设备实现。当前 `gpgpu_core_init_warp` 只清零，`gpgpu_core_exec_kernel` 和 `gpgpu_core_exec_warp` 都直接返回 0。

按[实验手册](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-exper-manual/#test-kernel-exec)，本题用 Grid (1,1,1)、Block (8,1,1)。一个 Warp 有 8 个活跃 Lane。每个 Lane 从同一个入口取指，各自持有 PC、整数寄存器和 `mhartid`。程序提取 Lane 号、计算地址、用 `sw` 写显存，最后用 `ebreak` 结束。以 Lane 3 为例，程序会把 VRAM 偏移 `0x100c` 处的值由 `0xDEADBEEF` 改为 3。

[原测试](../tests/qtest/gpgpu-test.c#L573-L584)写完 DISPATCH 就读取一次 READY，没有轮询或推进虚拟时钟。初始化时设备已处于 READY，单看这一位无法确定指令有没有执行。

## 实测与复现

在仓库根目录运行。

```bash
make -f Makefile.camp build
export QTEST_QEMU_BINARY=./build/qemu-system-riscv64
prefix=/riscv64/virt/generic-pcihost/pci-bus-generic/pci-bus/gpgpu/gpgpu-tests
QTEST_TRACE='memory_region_ops_*' ./build/tests/qtest/qos-test -p "$prefix/kernel-exec" --tap -k
```

设备源码 `763e768`。最后三次访问依次是向 BAR0 + `0x0330` 写 1、从 BAR0 + `0x0104` 读到 1、从 BAR2 + `0x1000` 读到 `0xDEADBEEF`。第 583 行期望 0，测试中止。

### 非零入口检查

原测试写的入口地址恰好等于字段初值 0。独立 QTest 进程将同一段代码上传到 VRAM 偏移 `0x200`，向 `KERNEL_ADDR_LO/HI` 写 `0x200` 和 0。用 GDB 在 `gpgpu_ctrl_write` 的 `addr == 0x330` 处检查 `((GPGPUState *)opaque)->kernel`。显存里的 7 个指令字正确，Grid 和 Block 正确，但 `kernel_addr` 仍为 0。随后读取输出时，8 个位置都未改变。

### 地址与参数读回复测

源码 `daa69da`。学习者已写好[四个写分支](../hw/gpgpu/gpgpu.c#L251-L262)，本次按要求补齐[对应的读分支](../hw/gpgpu/gpgpu.c#L63-L74)。[LO 和 HI 各占 32 位](../hw/gpgpu/gpgpu.h#L88-L91)。LO 用 `0xFFFFFFFF` 取低 32 位，HI 右移 32 位。若只用 `0xFF`，入口 `0x200` 会读成 0。

独立 QTest 进程交错改写 BAR0 的 `0x0300`、`0x0304`、`0x0308`、`0x030c`。每次改写后读回四项，另查初值和软复位，共 13 次寄存器写入、60 次读回，全部符合预期。重复上面的非零入口检查，GDB 确认 DISPATCH 时 `kernel_addr` 已为 `0x200`。第 13 项仍在输出断言处失败。

## 同步调用时谁在等？

**我的问题**　CPU 是不是通过反复读取 GPU 状态来等待执行结束？这和 MMIO 有什么关系？

**调用顺序**　QTest 代替驱动发起 MMIO 写。[测试端](../tests/qtest/libqtest.c#L1439-L1440)发出请求后等待应答。[QEMU](../system/qtest.c#L644-L648)处理完写操作才回复 `OK`。在这次写操作中，[设备回调](../hw/gpgpu/gpgpu.c#L248-L251)直接调用 [gpgpu_core_exec_kernel](../hw/gpgpu/gpgpu_core.c#L41)。函数返回，写回调才继续。随后[测试](../tests/qtest/gpgpu-test.c#L573-L584)只读一次 READY，后面的循环逐项核对输出。

**实测**　设备源码 `9e8e730`，执行核心 `dc74340`。按上文重编，在单测命令中增加 `QTEST_LOG=1`。另起 QTest 进程重放这组访问，用 GDB 在执行入口查看 `bt`，调用者为 `gpgpu_ctrl_write`。在入口用 `finish` 看到函数返回 0，此后才收到写请求的 `OK`。进入执行函数时 READY 就是 1，首项输出仍为 `0xDEADBEEF`。

MMIO 描述如何提交请求。同步调用描述写操作何时能返回。如果将来写回调只登记任务就返回，执行可以异步进行。驱动可选择轮询状态或等待中断。当前测试没有等待异步完成的循环。

## 执行函数的返回值能直接写进 GLOBAL_STATUS 吗？

**我的思路**　我先想在执行函数里检查地址、设置 BUSY 或 ERROR。看到返回类型是 `int`，又考虑在 DISPATCH 里把返回值赋给 `gpu->global_status`。

**陪练提示**　`s` 和 `gpu` 指向同一个设备。执行函数可以通过指针改设备，也可以用[返回码](../hw/gpgpu/gpgpu_core.h#L142-L149)告诉调用者执行结果。若外层直接赋值，赋值发生在函数返回之后，会覆盖函数内更新的[状态位](../hw/gpgpu/gpgpu.h#L134-L143)。成功返回 0 会清掉 READY，失败返回 −1 转成 `uint32_t` 会得到 `0xFFFFFFFF`，连 READY 和保留位都会置位。

一种分工是由 DISPATCH 统一维护状态，执行核心负责跑指令。按[硬件手册 §8.2](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/#82)，入口地址越界时拒绝启动，记录 INVALID_CMD。接受请求后先置 BUSY，再调用核心。用局部变量保存返回码，返回后清 BUSY，成功时恢复 READY 并记录 KERNEL_DONE，失败时标记 ERROR 并保留具体错误原因。单凭 −1 无法区分各类故障。

**复测**　设备源码 `9e8e730`，执行核心 `dc74340`。[当前分支](../hw/gpgpu/gpgpu.c#L248-L251)直接调用并忽略返回码。按上文命令重编并复测，状态读到 1，首项输出仍在[第 583 行](../tests/qtest/gpgpu-test.c#L583)失败。另起进程重放访问，在 GDB 的执行入口用 `set $dev = s`、`return (int)-1` 模拟失败，在 `gpgpu_ctrl_read if addr == 0x104` 处检查 `$dev->global_status` 和 `$dev->error_status`，分别仍为 1 和 0。这只验证调用者如何处理返回码，真实执行故障尚未验证。

## 从 DISPATCH 到每个 Lane 的 PC

**我的思路**　我想先检查代码和参数地址，出错就退出。通过检查再置 BUSY，调用执行核心并检查返回值。入口合法后还会因为什么失败？初始化 Warp 时是不是要分配线程？PC 从内核地址开始后，每步加多少？

**陪练提示**　[手册 §8](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/#82)规定，未使能、已忙、维度含零或代码入口越界都要拒绝分发并记录 INVALID_CMD。KERNEL_ARGS 是预留字段。入口是显存字节偏移，检查时应保留完整 64 位，并确认能取到一整条指令。

按[头文件的接口](../hw/gpgpu/gpgpu_core.h#L117-L149)和[第 13 项的程序](../tests/qtest/gpgpu-test.c#L528-L536)推演，`exec_kernel` 遍历 Block，将线程按最多 32 个一组分给 Warp。本题只有一个 Block、一个 Warp。`init_warp` 设置已有 Lane 的初始状态，Lane 0 到 7 活跃，起始 PC 都为 0，各自的 `mhartid` 不同。`exec_warp` 逐条解释指令。以 Lane 3 为例，PC 从 0 每次前进 4 字节，在 `0x14` 执行 `sw` 将 3 写到 `0x100c`，在 `0x18` 执行 `ebreak` 退出。最后一个活跃位清除后 Warp 完成。

合法入口也可能指向非法指令，或后续访存越界，或循环超过[手册 §12.4](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/#124-warp)的 100,000 周期限额。失败可从 `exec_warp` 逐层返回到分发处，具体原因需另外记录。

**构建记录**　设备 `a36556b`，核心 `e0b158c`。运行 `make -f Makefile.camp build`，在 [DISPATCH 的空条件](../hw/gpgpu/gpgpu.c#L250)处报 `expected expression before ‘)’ token`。本次保留草稿，上文的执行过程是推演，本版未运行单测或全组。
