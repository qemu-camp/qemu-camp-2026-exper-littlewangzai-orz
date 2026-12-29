# 测试 06 · 读回 DMA 源地址时，谁在读什么？

2026-12-29 · QEMU Camp 2026 · `dma-regs` · [原题和改写补测均通过](#第四版复测) · [回到进度](PROGRESS.md)

## 我的问题

驱动先发 Doorbell，让 GPU 通过 DMA 去读，CPU 继续做别的事，等 GPU 读完再发中断？第 6 题是在配置 Doorbell 吗？读也要走 Doorbell 吗？

### 我的解答

待补充。

## 陪练讲解

把[第 287 行的写](../tests/qtest/gpgpu-test.c#L287)和[第 298 行的读](../tests/qtest/gpgpu-test.c#L298)并排看。QTest 在这里扮演驱动，只映射 BAR0。

```c
qpci_io_writel(pdev, bar0, GPGPU_REG_DMA_SRC_LO, 0x1000);
val = qpci_io_readl(pdev, bar0, GPGPU_REG_DMA_SRC_LO);
```

两次访问的地点都是 `BAR0 + 0x0400`。写入的 `0x1000` 是源地址的低 32 位。读回时问的是“源地址低 32 位填了多少？”即使改了源缓冲区的内容，寄存器也应该原样读回。

| 对照 | 谁发起访问 | 访问哪里 | 读取的内容 |
|---|---|---|---|
| [第 5 题第 266 行](../tests/qtest/gpgpu-test.c#L266) | QTest | BAR2 + `0x1000` | 该显存偏移处的 4 字节，期望 `0xcafebabe` |
| 第 6 题第 298 行 | QTest | BAR0 + `0x0400` | 寄存器中的 4 字节，期望 `0x1000` |
| 将来启动 Host → VRAM 传输 | GPU 的 DMA 引擎 | 设备能访问的 Guest RAM 缓冲区 | 从源地址开始的 `DMA_SIZE` 字节，写入显存 |

### 第 6 题走到哪一步？

1. [第 284–295 行](../tests/qtest/gpgpu-test.c#L284)用 [qpci_io_writel](../tests/qtest/libqos/pci.c#L478) 连写五次。源地址低、高位为 `0x1000`、0，目标地址低、高位为 `0x2000`、0，长度为 4096。每次 MMIO 写宽度都是 4 字节。
2. [BAR0 的注册](../hw/gpgpu/gpgpu.c#L259)把访问交给 [gpgpu_ctrl_ops](../hw/gpgpu/gpgpu.c#L153)。[gpgpu_ctrl_write](../hw/gpgpu/gpgpu.c#L102) 应按[寄存器偏移](../hw/gpgpu/gpgpu.h#L101)更新当前设备的 [GPGPUDMAState](../hw/gpgpu/gpgpu.h#L198)。想想连续两次 32 位写怎样共同组成一个 64 位地址。
3. [qpci_io_readl](../tests/qtest/libqos/pci.c#L425) 通过同一 BAR 进入 [gpgpu_ctrl_read](../hw/gpgpu/gpgpu.c#L28)。原测试依次核对 `SRC_LO`、`DST_LO`、`SIZE`，没有回读两个高半部，也没有写 `DMA_CTRL` 或查询 `DMA_STATUS`。

[实验手册的实验六](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-exper-manual/)把 `dma-regs` 和 `irq-regs` 放在一起。后者[另测中断使能和初始状态](../tests/qtest/gpgpu-test.c#L324)。两项都没有等待 DMA 中断。

### 真正启动后会发生什么？

按[硬件手册 §4、§9](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/)，以 Guest RAM → VRAM 为例，驱动准备好可访问的缓冲区，填好源 DMA 地址、目标显存偏移和字节数，最后向 BAR0 的 `DMA_CTRL`（`0x0414`）写入方向和 `START=1`。原题里的数值只用来测试寄存器，不能据此认定 `0x1000` 是可用的 Guest RAM。

这时轮到设备发起访问。模型可通过 [pci_dma_read](../include/hw/pci/pci_device.h#L273) 从 Guest RAM 读数据到 VRAM。反向传输时通过 [pci_dma_write](../include/hw/pci/pci_device.h#L292) 写 Guest RAM。CPU 无须通过 BAR2 逐字节搬运。

异步提交时 CPU 可以执行其他工作，提交线程也可以睡眠等待。驱动可以轮询 `DMA_STATUS`，或在启用相应中断后由设备通知。这个教学模型规定数据同步拷贝，完成通知延后 1 ms 虚拟时间。[当前完成回调](../hw/gpgpu/gpgpu.c#L234)仍为空。

[AMDGPU 用户队列](https://docs.kernel.org/gpu/amdgpu/userq.html)提供了 Doorbell 的例子。软件先写队列、更新写指针，再写 Doorbell 通知设备有新命令。这里的 [BAR4](../hw/gpgpu/gpgpu.c#L206) 读回 0、写入无动作。第 6 题的参数全在 BAR0。

## 实测与 Review

在仓库根目录用已有构建分别运行两项，设备源码哈希前缀为 `501c433`。

```bash
export QTEST_QEMU_BINARY=./build/qemu-system-riscv64
prefix=/riscv64/virt/generic-pcihost/pci-bus-generic/pci-bus/gpgpu/gpgpu-tests
QTEST_LOG=1 QTEST_TRACE='memory_region_ops_*' ./build/tests/qtest/qos-test -p "$prefix/vram-access" --tap -k
QTEST_LOG=1 QTEST_TRACE='memory_region_ops_*' ./build/tests/qtest/qos-test -p "$prefix/dma-regs" --tap -k
```

两次单测各自映射了不同的 BAR。以下摘录只保留方向、地址、值、宽度和区域名。

```text
05  read   0x40001000  0xcafebabe          4  gpgpu-vram
06  write  0x40000400  0x1000              4  gpgpu-ctrl
06  write  0x40000404  0x0                 4  gpgpu-ctrl
06  write  0x40000408  0x2000              4  gpgpu-ctrl
06  write  0x4000040c  0x0                 4  gpgpu-ctrl
06  write  0x40000410  0x1000              4  gpgpu-ctrl
06  read   0x40000400  0xffffffffffffffff  4  gpgpu-ctrl
```

**首次失败**　第 5 题通过。第 6 题五次写都到了控制区，但写回调缺少 DMA 分支，读回调也落到默认值 `~0ULL`。QTest 取得低 32 位 `0xffffffff`，[第 299 行](../tests/qtest/gpgpu-test.c#L299)期望 `0x1000`，断言中止。后两次读尚未执行。

**追问**　假设给 `SRC_HI` 写 0 时误把整个源地址清零，第 298 行会读到什么？怎样通过读写顺序区分这个错误和默认返回全 1？

## 64 位赋给 32 位会怎样？

**我的问题**　64 位的值给 32 位变量赋值，是去掉高位，只保留低 32 位吗？

**我的解答**　待补充。

**陪练讲解**　对这里的无符号整数，是的。先看等号左边的变量能装多少位。用本机 `cc -std=c11 -O0` 验证了下面的结果。

```c
uint64_t addr = 0x123456789abcdef0ULL;
uint32_t lo = addr;   /* 0x9abcdef0 */
uint64_t wide = lo;   /* 0x000000009abcdef0 */
```

`addr` 本身没变。把 `lo` 再放回 64 位变量时，高位补零，丢掉的那一半不会回来。

- [第 147 行](../hw/gpgpu/gpgpu.c#L147)的 `gpu->dma.size = val` 属于 64 → 32。长度字段是 `uint32_t`，这行可以保留。
- 首版第 135 行的 `gpu->dma.src_addr = val` 属于 64 → 64。即使本次只写了 4 字节，C 赋值仍会覆盖整个 `src_addr`。
- [第 138 行](../hw/gpgpu/gpgpu.c#L138)的 `val << 32` 本身没问题，`val` 已经是 `uint64_t`。如果换成 32 位变量，要在移位前先转成 `uint64_t`。先用 32 位数左移 32 位再赋给 64 位变量会触发未定义行为。

### 首版代码尝试与独立复测

设备源码 `cdcc7dc` 已加入源地址、目标地址和长度的读写分支。构建成功，原题五写三读，均为 4 字节。依次读回 `0x1000`、`0x2000` 和 4096，TAP 为 `ok 1`、`1..1`。原题先写 LO，再向 HI 写 0，最后只读两个 LO 和长度。以下补测改变了写入顺序和高位的值。

| 按行依次操作 SRC | 期望 HI | 实测 HI | 实测 LO |
|---|---|---|---|
| 写 HI = 1 | 1 | 1 | 0 |
| 写 LO = `0x1000` | 1 | **0** | `0x1000` |
| 写 HI = 1 | 1 | 1 | `0x1000` |
| 写 HI = 2 | 2 | **3** | `0x1000` |
| 写 HI = 0 | 0 | **3** | `0x1000` |

**高 · 地址会写错**　[第 135、141 行](../hw/gpgpu/gpgpu.c#L135)写 LO 时会清掉 HI。[第 138、144 行](../hw/gpgpu/gpgpu.c#L138)把新 HI 与旧 HI 直接按位或，旧的 1 清不掉，因而 `01 | 10 = 11`。DST 换成 `0x2000` 后复现同样的问题。将来若用这个地址启动 DMA，可能访问错误的位置。

**低 · 读回调多返回了 4 位**　[第 82、88 行](../hw/gpgpu/gpgpu.c#L82)的 `0xFFFFFFFFF` 有 9 个 F，保留了 36 位。HI 为 1、LO 为 `0x1000` 时，trace 记录到 `0x100001000`。QEMU [先记录回调返回值](../system/memory.c#L439)，再[按访问宽度取位](../system/memory.c#L380)，所以 4 字节的 QTest 仍读到 `0x1000`。可对照 `uint32_t` 转换或 `UINT32_MAX`。

### 复现高低位改写

在仓库根目录启动独立 QEMU。以下地址只适用于本例的 PCI 槽位和 BAR0 映射。

```bash
./build/qemu-system-riscv64 -M virt,aclint=on,aia=aplic-imsic -nodefaults \
  -display none -accel qtest -qtest stdio -qtest-log /dev/null \
  -device gpgpu,addr=04.0 -trace 'memory_region_ops_*'
```

逐行输入。要得到表中每行的值，可在每次写后分别读 HI 和 LO。

```text
writel 0x30020010 0x40000000
writew 0x30020004 0x6
readl 0x40000000
writel 0x40000404 1
writel 0x40000400 0x1000
readl 0x40000404
writel 0x40000404 1
readl 0x40000400
writel 0x40000404 2
readl 0x40000404
writel 0x40000404 0
readl 0x40000404
```

首个读数应为设备 ID `0x47505055`。复测 DST 时，LO、HI 地址改为 `0x40000408`、`0x4000040c`，低位值换成 `0x2000`。没有启动 DMA。

**陪练提示**　先用纸把地址画成左右两个格子。写其中一格时，旧地址要保留哪一格？在按位或之前，哪一格必须清零？

### 第二版 · 为什么写 2 却读回 3？

**代码尝试**　设备源码 `0507599` 把读 LO 的掩码改成了 8 个 F，写 LO 和 HI 时都用 `|` 合并新值与整个旧地址。

**复测**　重新构建后原题通过，先写 HI 再写 LO 能保留 HI，trace 中也没有超过 32 位的返回值。另起一个进程，按上面的命令映射 BAR0，分别对 `0x40000400`、`0x40000404`、`0x40000408`、`0x4000040c` 做以下操作。四处结果一致。

| 对同一个寄存器依次写入 | 1 | 2 | 0 |
|---|---|---|---|
| 每次紧接着读，期望值 | 1 | 2 | 0 |
| 每次紧接着读，实测值 | 1 | 3 | 3 |

**Review · 高**　[四个地址写分支](../hw/gpgpu/gpgpu.c#L134)都会保留本次应该覆盖的旧位。用两位二进制看，旧值 `01` 和新值 `10` 按位或得到 `11`，再与 `00` 按位或还是 `11`。原题中每一半都从 0 开始且只写一次，所以通过。长度字段用普通赋值，另测 `0x89abcdef` 正确读回。

**追问**　假设旧地址是 `[高 5][低 1]`，现在只想把低位改成 2。与新值合并前，旧地址的两个格子各应留下什么？

### 第三版 · 高位已经可以改写

**代码尝试**　设备源码 `919e2ab` 在[写 SRC_HI 和 DST_HI](../hw/gpgpu/gpgpu.c#L138)时用 `& 0xFFFFFFFF` 取旧地址的低 32 位，再与左移后的新值合并。两个 LO 分支仍与整个旧地址按位或。

**实测**　原题通过。按[独立复现命令](#复现高低位改写)在两个新进程中分别测试 HI 和 LO。先把另一半写成 5，再向待测的一半写 `1 → 2 → 0`，每次都读回两半。SRC 和 DST 结果一致。

| 改写哪一半 | 依次读回该半 | 另一半 |
|---|---|---|
| HI | `1 → 2 → 0` | 一直为 5 |
| LO | `1 → 3 → 3` | 一直为 5 |

**Review · 高**　[第 135 行](../hw/gpgpu/gpgpu.c#L135)和[第 141 行](../hw/gpgpu/gpgpu.c#L141)还会留下旧 LO 的 1。写 LO 时先把旧地址从 `[高 5][低 1]` 变成 `[高 5][低 0]`，再合入新值。要保留高 32 位，掩码的哪一半应填 F？

### 第四版复测

**代码尝试**　设备源码 `7a0a93d` 的[两个 LO 写分支](../hw/gpgpu/gpgpu.c#L134)用 `0xFFFFFFFF00000000` 保留旧地址的高 32 位，再合入新的低 32 位。写 HI 时保留旧 LO。原题五写三读通过。

**陪练提示**　把一个地址画成两个格子，写哪个就替换哪个。用 `[高 5][低 1]` 举例，写 LO = 2 时，先留下 `[高 5][低 0]`，再合入 `[高 0][低 2]`，结果是 `[高 5][低 2]`。写 0 最容易暴露旧位残留。

**独立实测**　按[前面的命令](#复现高低位改写)启动新进程并映射 BAR0。先读四个地址寄存器和 SIZE，初值都为 0。把 SIZE 写成 `0x89abcdef`，再依次测试 SRC_LO、SRC_HI、DST_LO、DST_HI。每轮先把同一地址的另一半写成 5，再向待测寄存器依次写入 `1 → 2 → 0 → 0xffffffff → 0x80000000 → 0`。每写一次就读回全部五个寄存器。

四轮都原样读回，另一半始终是 5，另一个地址和 SIZE 都没变。含初值在内共 29 次写、150 次读，trace 中每次读回调都只返回低 32 位有效的值。

**Review**　对齐的 4 字节参数读写未发现剩余问题。未启动 DMA，未验证并发提交、完成通知和中断。

**复盘**　用自己的话解释写 LO 时为什么要保留旧 HI，以及哪次读能区分第三版和第四版。
