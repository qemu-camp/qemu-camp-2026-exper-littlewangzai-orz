# 测试 03 · 写了 1，读回全 1，为什么测试还能通过？

2026-12-29 · QEMU Camp 2026 · `global-ctrl` · [回到进度](PROGRESS.md)

第一版通过了[原测试](../tests/qtest/gpgpu-test.c#L178)，写 0 后 `ENABLE` 却仍然是 1。修正写入参数后，独立测试已经读到 `0 → 1 → 0`。另一个问题是，驱动只想取 1 字节时，为什么回调每次都处理 4 字节？

## 我的问题

- `read` 和 `write` 里的 `size` 是不是表示要读写几个字节？这次没有用到它，实现会有问题吗？
- 真实 GPU 上有什么东西对应 `GLOBAL_CTRL`？

### 我的解答

我把 `size` 理解为每次读取的数据大小。寄存器是 32 位，占 4 字节，我想到了 1、2、4 字节这几种读法。`val` 表示写入或读出的数据。写回调里的 `val` 已经由外部传入，我又给它赋了一次值。GPU 就绪但还没使能时，CPU 可以读寄存器，不能启动计算任务。

我还没想通的是，驱动应该有读出 1 字节的能力，为什么这里要读 4 字节再取低字节？BAR0 回调为什么用不到 `size`？

## 陪练讲解 · 写 1 为什么是 4 字节？

看[第 193 行](../tests/qtest/gpgpu-test.c#L193)。`qpci_io_writel` 要把数值 1 写进 32 位寄存器。虽然只有一个置位的 bit，小端传输的四个字节仍然是 `01 00 00 00`。

| 到达 [gpgpu_ctrl_write](../hw/gpgpu/gpgpu.c#L67) 时 | 这次的含义 |
|---|---|
| `opaque` | [注册控制区](../hw/gpgpu/gpgpu.c#L178)时传入的设备实例，读写共用同一份 [GPGPUState](../hw/gpgpu/gpgpu.h#L260) |
| `addr = 0x100` | BAR0 内的字节偏移，选择 `GLOBAL_CTRL` |
| `size = 4` | 本次回调处理 4 字节 |
| `val = 1` | 调用方要写的数据，bit 0 对应 `ENABLE` |

[libqos](../tests/qtest/libqos/pci.c#L478) 按 `sizeof(uint32_t)` 发起写入。QEMU 找到控制区后，[检查访问是否合法](../system/memory.c#L1529)，再[按实现支持的宽度调用回调](../system/memory.c#L558)。读方向由 [qpci_io_readl](../tests/qtest/libqos/pci.c#L425) 发起，回调返回寄存器值。回调接口用 `uint64_t` 容纳不同宽度的数据。BAR0 的 64 位地址能力、寄存器的 32 位宽度和 `ENABLE` 的 1 位含义各自独立。

### 实测 · 同一地址换四种读法

[硬件手册 §4.3](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/) 规定 BAR0 寄存器按 4 字节对齐访问。固定从 `DEV_ID` 起点读，故意改变请求宽度，观察当前模型怎样处理。只有第三行符合规定的单次访问宽度。

| QTest 请求 | `gpgpu-ctrl` 回调收到的偏移和宽度 | QTest 读回的数值 |
|---|---|---|
| `readb`，1 字节 | `0x00`，4 字节 | `0x55` |
| `readw`，2 字节 | `0x00`，4 字节 | `0x5055` |
| `readl`，4 字节 | `0x00`，4 字节 | `0x47505055` |
| `readq`，8 字节 | `0x00` 和 `0x04`，各 4 字节 | `0x0001000047505055`，高半来自版本寄存器 |

[MemoryRegionOps](../include/system/memory.h#L300) 分两层描述宽度，详见 [QEMU Memory API](https://www.qemu.org/docs/master/devel/memory.html)。

- `.valid` 描述设备接受的访问。[本树的校验](../system/memory.c#L1416)先看对齐，未设 `valid.max_access_size` 时不会再按宽度拒绝。这是检查 BAR0 是否只接受对齐 4 字节访问时应看的地方。
- `.impl` 描述回调能处理的宽度。[当前控制区](../hw/gpgpu/gpgpu.c#L85)把上下限都设为 4，所以从寄存器起点发出的窄读会扩大到 4 字节，再由调用路径取走所需部分。这里的 8 字节请求在 [QTest 使用的地址空间路径](../system/physmem.c#L3169)就会分成两笔。不能据此推断所有 CPU 指令都会按相同方式拆分。

对 `GLOBAL_CTRL` 分别用 `writeb`、`writew`、`writel` 写入 1，三次 trace 均为 `value 0x1 size 4`。第一笔窄写已经改变了设备状态。在回调里检查 `size != 4` 无法识别它。`(void)size` 只表示有意忽略参数。若回调本身支持多种宽度，例如 [BAR2 的接口](../hw/gpgpu/gpgpu.c#L114)，就要用 `size` 确定应访问哪些字节。

### 陪练补充 · 想拿到一个字节，设备就得支持单字节读吗？

[Linux 驱动接口](https://docs.kernel.org/driver-api/device-io.html)提供 `readb` 和 `readl`。具体寄存器允许发哪一种请求，由设备手册规定。比如只想知道 READY 这 **1 位**，驱动仍按规定读 32 位 STATUS，再用掩码提取 bit 0。提取字段是 CPU 对读回值做的计算，不再访问设备。取 8 位字段也是同理。

**独立实测**　用只读的 `DEV_ID` 做对照。小端数值 `0x47505055` 从低地址到高地址依次是 `55 50 50 47`。

| 操作 | 回调实际收到的 `(addr, size)` | 结果 |
|---|---|---|
| `readl(BAR0 + 0)`，从返回值取 bits 15–8 | `(0, 4)` | `(0x47505055 >> 8) & 0xff` 得到 `0x50` |
| `readb(BAR0 + 0)` | `(0, 4)` | 命中 DEV_ID，返回给请求方的是 `0x55` |
| `readb(BAR0 + 1)` | `(1, 4)` | 没有匹配的寄存器，返回给请求方的是 `0xff` |

后两笔故意超出手册规定的访问宽度。[QTest](../system/qtest.c#L553)请求 1 字节，[宽度调整](../system/memory.c#L558)把回调宽度变成 4，起始偏移仍然是原值。[读回调](../hw/gpgpu/gpgpu.c#L30)只在偏移 0 命中 DEV_ID。偏移 1 走默认值 `~0ULL`，[QEMU 再按请求长度写入缓冲区](../system/physmem.c#L3363)。这解释了当前读到的 `0xff`，手册没有承诺这种越出规格的读法会返回任何特定值。

## 代码观察与实测 · 第一版的数据在哪里变成了全 1？

[实验三](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-exper-manual/)只检查初始 READY 和写入后的 ENABLE。[两条断言](../tests/qtest/gpgpu-test.c#L188)都只看 bit 0。写后即使读回 `0xffffffff`，它和 1 做按位与仍是 1。

| 独立操作 | 按[手册 §6](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/)应观察的已定义位 | 第一版读数 |
|---|---|---|
| 初始读 CTRL、STATUS、ERROR_STATUS | 未使能、就绪、无错误 | `0`、`1`、`0` |
| CTRL 写 1 后读 CTRL | ENABLE 为 1，RESET 为 0 | `0xffffffff` |
| CTRL 写 0 后读 CTRL | ENABLE 和 RESET 都为 0 | `0xffffffff` |
| 无错误时向 ERROR_STATUS 写 1 | 写 1 清除目标错误位，仍无错误 | `0xffffffff` |
| CTRL 写 2 请求软复位 | CTRL 清零、STATUS 就绪、错误清零 | `0xffffffff`、`1`、`0xffffffff` |

保留位的读数由实现定义。仅凭 ENABLE 清不掉、RESET 读回 1 就能判错。

**第一版 GDB 观察**　在当时第 71 行的 `val = ~0ULL` 执行前，两次写入的 `val` 分别是 1 和 0。到第 74 行，两次都是 `0xffffffffffffffff`。第 77 行存入 32 位字段后，[第 56 行](../hw/gpgpu/gpgpu.c#L56)读到的字段都是 `0xffffffff`。这次已经命中读分支，和早期没有命中分支时返回默认值的原因不同。

**修正与复测**　学习者删掉了[写回调](../hw/gpgpu/gpgpu.c#L67)中覆盖输入的赋值。重编后，初始 CTRL、STATUS、ERROR_STATUS 读到 0、1、0。依次写 1 和 0，CTRL 分别读回 1 和 0。原用例仍通过，独立验证也确认了 ENABLE 可以关闭。

**其余边界**　从无错误状态向 ERROR_STATUS 写 1 后读回 1，随后向 CTRL 写 2，读回 CTRL、STATUS、ERROR_STATUS 为 2、1、1。当前直接赋值还没有实现写 1 清错和 RESET 自清。[整机复位](../hw/gpgpu/gpgpu.c#L230)会清显存，软件复位要求保留显存。

## 陪练讲解 · 真实 GPU 中谁在控制谁？

Linux 驱动可以用 [readl 和 writel](https://docs.kernel.org/driver-api/device-io.html) 访问映射好的设备寄存器。硬件根据地址选择寄存器，控制逻辑根据写入的位改变引擎状态。这里 QEMU 用 `switch (addr)` 模拟地址选择，用实例字段保存需要记住的状态。

1. [PCI Command 的 Memory 位](../tests/qtest/libqos/pci.c#L221)允许设备响应已映射的 BAR。现在就可以读状态。
2. `GLOBAL_STATUS.READY` 由设备报告。启动时设备就绪，同时 `GLOBAL_CTRL.ENABLE` 仍为 0，这两个读数可以同时成立。
3. 驱动写 ENABLE 允许后续执行任务。按[手册 §8.2](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/)，真正的执行请求由写 DISPATCH 触发。未使能时该请求应被忽略并记录 INVALID_CMD。此处只解释协议，尚未验证分发行为。

[NVIDIA 的 GK104/GK106 文档](https://github.com/NVIDIA/open-gpu-doc/blob/master/gk104-disable-graphics-power-gating/gk104-disable-graphics-power-gating.txt)描述了控制图形引擎的 `NV_PMC_ENABLE.PGRAPH` 位。[Linux AMDGPU 的 GFX9 驱动](https://codebrowser.dev/linux/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c.html#3457)通过 `CP_MEC_CNTL` 控制计算命令处理器，使能时写 0 解除停机等控制。两例都体现了驱动通过寄存器控制引擎，位值和作用范围各有定义。实验把控制简化成了全局接口，不能套用到 RTX 5070 的地址或位号。

## 复现

先按[进度中的根目录命令](PROGRESS.md#在仓库根目录复现)构建和运行原测例。独立复核时在根目录启动一个临时进程。以下地址仅适用于这里的 `virt` 机器、设备 `00:04.0` 和空闲的 MMIO 窗口。

```bash
./build/qemu-system-riscv64 -M virt,aclint=on,aia=aplic-imsic -nodefaults \
  -display none -accel qtest -qtest stdio -qtest-log /dev/null \
  -device gpgpu,addr=04.0 -trace 'memory_region_ops_*'
```

每次启动先输入这四行。两次读取应分别得到 `0x13371234` 和 `0x47505055`。

```text
readl 0x30020000
writel 0x30020010 0x40000000
writew 0x30020004 0x6
readl 0x40000000
```

第一轮测控制寄存器。看 `OK` 后的数值，并与 trace 中 `gpgpu-ctrl` 的 `value` 和 `size` 对照。

```text
readl 0x40000100
readl 0x40000104
readl 0x40000108
writel 0x40000100 1
readl 0x40000100
writel 0x40000100 0
readl 0x40000100
writel 0x40000108 1
readl 0x40000108
writel 0x40000100 2
readl 0x40000100
readl 0x40000104
readl 0x40000108
```

第二轮用 Ctrl+C 退出后重启并重做四行初始化，再测宽度。

```text
readb 0x40000000
readw 0x40000000
readl 0x40000000
readq 0x40000000
readl 0x40000100
writeb 0x40000100 1
readl 0x40000100
writew 0x40000100 1
writel 0x40000100 1
```

第三轮重启并重做四行初始化，对照同一寄存器起点和偏移 1 处的读数。

```text
readl 0x40000000
readb 0x40000000
readb 0x40000001
readl 0x40000000
```

## 追问 · 第二次写会自动接着上一次的地址吗？

### 我的解答

两次写的影响不同。`writeb` 会把 `0x12` 写到 `0x100`。我猜第二次写两个字节时，`0x101` 会是 `0x12`，`0x102` 会是 `0x00`。

### 陪练补充与独立实测

[QTest 每条写命令](../system/qtest.c#L510)都单独指定起点。`writew` 写 2 字节，原问题中的 `writel` 写 4 字节。小端下，低有效字节放在本次指定的最低地址。写 2 字节的 `0x0012` 时，高字节的零也会覆盖旧值。

用本树 QEMU 的普通 Guest RAM 做对照，地址按 RAM 起点 `0x80000000` 的相对偏移列出。下表按顺序操作，每次写入数值都是 `0x12`。

| 操作 | `0x100` | `0x101` | `0x102` | `0x103` |
|---|---|---|---|---|
| 初值 | AA | BB | CC | DD |
| `writeb` 从 `0x100` 写 | 12 | BB | CC | DD |
| `writew` 从 `0x100` 写 | 12 | 00 | CC | DD |
| `writel` 从 `0x100` 写 | 12 | 00 | 00 | 00 |

重新填入初值，从 `0x100` 写 1 字节，再明确从 `0x101` 写 2 字节，才得到猜想中的 `12 12 00 DD`。这是普通 RAM 的 QTest 字节布局演示，未验证 BAR2，也不能推断设备允许非对齐访问。

在根目录运行 `./build/qemu-system-riscv64 -M virt -nodefaults -display none -accel qtest -qtest stdio -qtest-log /dev/null` 后输入以下命令。`read` 按地址递增顺序显示字节。

```text
write 0x80000100 4 0xaabbccdd
read 0x80000100 4
writeb 0x80000100 0x12
read 0x80000100 4
writew 0x80000100 0x12
read 0x80000100 4
writel 0x80000100 0x12
read 0x80000100 4
write 0x80000100 4 0xaabbccdd
writeb 0x80000100 0x12
writew 0x80000101 0x12
read 0x80000100 4
```

### 追问 · 如果把这次 `writeb` 错当作 4 字节写，会发生什么？

**我的解答**　周围的数据也会被写成 `00`。

**陪练补充**　这里写入的数值是 `0x12`。从 `0x100` 开始按小端写入 `0x00000012`，会把后面 `0x101` 到 `0x103` 的 `BB CC DD` 一起覆盖成 `00 00 00`。两种写法在 `0x100` 都能读回 `12`。验证单字节写时还要检查相邻字节是否保持原值。

### 留给我的追问

如果只要 `GLOBAL_STATUS.READY` 这一位，驱动应请求几个字节？回调看到的 `size` 是多少？哪一步提取 bit 0？
