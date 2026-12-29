# 测试 05 · 同样写偏移 0x100，怎么选中显存回调？

2026-12-29 · QEMU Camp 2026 · `vram-access` · [回到进度](PROGRESS.md)

## 我的问题

`qpci_io_writel` 是怎么根据传入的 BAR 不同，知道应该调用哪个 `MemoryRegionOps` 的？

### 我的解答

发出去的地址是 BAR2 的 base address 加 `0x100`，回调收到的就是 `0x100`。

## 陪练讲解

先看 [QPCIBar](../tests/qtest/libqos/pci.h#L59)。它只有基址 `addr` 和标志 `is_io`。BAR 编号用在配置阶段，写数据时 QEMU 根据访问地址找到当前映射的 `MemoryRegion`，再取该区域的 `ops`。

### 先建立映射

1. [gpgpu_realize](../hw/gpgpu/gpgpu.c#L215) 创建两块区域。[memory_region_init_io](../system/memory.c#L1562) 把 `ops` 和 `opaque` 存进各自的区域。[pci_register_bar](../hw/pci/pci.c#L1516) 把区域指针记在 `pdev->io_regions[编号].memory` 里。
2. [原测试](../tests/qtest/gpgpu-test.c#L251) 通过 [qpci_device_enable](../tests/qtest/libqos/pci.c#L221) 开启 PCI 内存译码，再用 [qpci_iomap(pdev, 2, NULL)](../tests/qtest/libqos/pci.c#L518) 探测大小、分配基址并写入 BAR2 配置寄存器。QEMU [收到配置写](../hw/pci/pci.c#L1820) 后通过 [pci_update_mappings](../hw/pci/pci.c#L1724) 更新地址空间。

| BAR | [设备里的区域](../hw/gpgpu/gpgpu.h#L246) | `mr->ops` | `mr->opaque` | 写偏移 `0x100` 的含义 |
|---|---|---|---|---|
| 0 | `s->ctrl_mmio` | `&gpgpu_ctrl_ops` | `s` | 写 `GLOBAL_CTRL` |
| 2 | `s->vram` | `&gpgpu_vram_ops` | `s` | 从显存第 `0x100` 字节开始写 |

### 再跟一笔写入

看[第二笔写](../tests/qtest/gpgpu-test.c#L256)，偏移为 `0x100`，数值为 `0x12345678`。

1. **测试进程**　两个 BAR 都是 MMIO，`is_io` 都为假。[qpci_io_writel](../tests/qtest/libqos/pci.c#L478) 把值转成小端，向 `token.addr + off` 写 4 字节。这里的 [bus->memwrite](../tests/qtest/libqos/generic-pcihost.c#L103) 进入 [qtest_memwrite](../tests/qtest/libqtest.c#L1423)。本次单测发送了 `write 0x40000100 0x4 0x78563412`，最后一项按字节顺序显示。
2. **QEMU 进程**　[QTest 服务端](../system/qtest.c#L644) 调用 `address_space_write`。[flatview_translate](../system/physmem.c#L3326) 查当前映射，得到目标区域和[区域内偏移](../system/physmem.c#L373)。这次 BAR2 基址为 `0x40000000`，所以回调收到 `addr = 0x100`。
3. **设备回调**　[写分发](../system/physmem.c#L3269) 经 [memory_region_dispatch_write](../system/memory.c#L1546) 进入 [memory_region_write_accessor](../system/memory.c#L491)，执行 `mr->ops->write(mr->opaque, addr, tmp, size)`。这里调用 `gpgpu_vram_write`，参数是设备实例、`0x100`、`0x12345678` 和 4。[读路径](../tests/qtest/libqos/pci.c#L425) 同样按地址查区域，再调用对应的 `.read`。

[硬件手册 §4](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/#41-bar) 约定本设备用 BAR2 访问显存。[NVIDIA 的 BAR1 说明](https://docs.nvidia.com/deploy/nvidia-smi/index.html#bar1-memory-usage) 也提到通过 BAR 映射显存。可类比的是地址窗口，具体编号由设备决定，`MemoryRegionOps` 属于 QEMU 的实现。

## 实测与 Review

本轮用已有的 `build/` 二进制。工作树中的 `gpgpu_vram_read` 正在编辑，未重编这份草稿。

**两次独立单测**　按[进度页的命令](PROGRESS.md#在仓库根目录复现)分别跑 `global-ctrl` 和 `vram-access`。两次都向 `0x40000100` 写过数据。前一次把 BAR0 映射到 `0x40000000`，命中 `gpgpu-ctrl`，单测通过。后一次只调用 `qpci_iomap` 分配 BAR2，拿到同一个基址，命中 `gpgpu-vram`。地址的含义取决于本次运行的映射。

**首次失败**　[实验五](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-exper-manual/#test-vram-access) 的三个偏移 `0`、`0x100`、`0x1000` 都有 4 字节写入记录，值依次是 `0xdeadbeef`、`0x12345678`、`0xcafebabe`。第一次读也命中 `gpgpu-vram`，读到 0，[第 261 行](../tests/qtest/gpgpu-test.c#L261) 断言失败。后两次读尚未执行。`176c54b` 的 VRAM 回调 写入时丢弃数据、读取时返回 0。分发已经到达目标，显存内容的保存和读回还需验证。

### 同一进程内对照两个 BAR

在仓库根目录启动独立进程。下列基址只用于这台 `virt` 机器和 `00:04.0` 的对照实验。

```bash
./build/qemu-system-riscv64 -M virt,aclint=on,aia=aplic-imsic \
  -nodefaults -display none -accel qtest -qtest stdio -qtest-log /dev/null \
  -device gpgpu,addr=04.0 -trace 'pci_update_mappings*' -trace 'memory_region_ops_*'
```

逐行输入以下 QTest 指令。先确认 ID 为 `0x13371234`，再配置两个互不重叠的窗口，开启内存译码，向相同偏移各写 1，读回后按 Ctrl+C 退出。

```text
readl 0x30020000
writel 0x30020010 0x40000000
writel 0x30020018 0x44000000
writew 0x30020004 0x2
write 0x40000100 0x4 0x01000000
write 0x44000100 0x4 0x01000000
readl 0x40000100
readl 0x44000100
```

| trace 中的写地址 | 命中区域 | GDB 中的写回调 | `addr` | `val` | `size` | 读回 |
|---|---|---|---|---|---|---|
| `0x40000100` | `gpgpu-ctrl` | `gpgpu_ctrl_write` | `0x100` | 1 | 4 | 1 |
| `0x44000100` | `gpgpu-vram` | `gpgpu_vram_write` | `0x100` | 1 | 4 | 0 |

用 `gdb --args` 加上面的启动命令，设 `break gpgpu_ctrl_write` 和 `break gpgpu_vram_write` 后 `run`，再输同一组指令。两次停下时用 `info args` 看参数，用 `up` 回到上一层，查看 `p mr->name`、`p mr->ops`、`p mr->ops->write`，用 `continue` 继续。实测两次 `opaque` 相同，`mr` 和 `mr->ops` 不同。[trace 先换算地址](../system/memory.c#L486)，调用回调时仍传区域内偏移。

## 显存指针与读取宽度

**我的追问**　从显存取值时，直接解引用 `vram_ptr` 吗？

### 代码中的尝试

最初的读回调草稿已从 `opaque` 取得设备指针，开始写 `switch (size)`。分支尚未写完。

### 陪练讲解

若 BAR2 基址改为 `0x48000000`，请求地址就是 `0x48000100`。进入回调后，只用偏移 `0x100` 在显存里定位数据。设备的 `vram` 描述地址窗口，实际字节放在 [g_malloc0 分配的缓冲区](../hw/gpgpu/gpgpu.c#L222)里，由 [uint8_t *vram_ptr](../hw/gpgpu/gpgpu.h#L258) 指向首字节。

| 表达式 | 含义 |
|---|---|
| `*gpu->vram_ptr` | 偏移 0 的一个字节 |
| `gpu->vram_ptr + addr` | 指向这次访问起点的指针，还没取值 |
| `gpu->vram_ptr[addr]` | 从这个起点取一个字节，等价于 `*(gpu->vram_ptr + addr)` |

用 `uint64_t` 接收一个字节，读取宽度仍是 1。对于多字节读取，先确认整个范围都在显存内，再从起点按 `size` 取数。[ldn_le_p 的说明](../include/qemu/bswap.h#L211)和[按宽度分支的实现](../include/qemu/bswap.h#L471)对应草稿中的 `switch`，支持 1、2、4、8 字节，无需把字节指针强转成宽指针。这个辅助函数不知道显存容量。

### 独立实测

用本树头文件做了一个独立 C 实验。让 `p` 指向字节序列 `78 56 34 12 EF BE AD DE` 的开头。`uint64_t first = *p` 得到 `0x78`。保持起点不动，`ldn_le_p(p, n)` 在 `n` 为 1、2、4、8 时依次得到 `0x78`、`0x5678`、`0x12345678`、`0xdeadbeef12345678`。这些数据来自临时数组，未验证设备写回调是否已经把字节存进显存。

在本机 x86_64 环境，从已配置好 `build/` 的仓库根目录运行以下命令即可复现。

```bash
probe=$(mktemp -d)
cc -O2 -Ibuild -Iinclude -Ihost/include/x86_64 -Ihost/include/generic \
  $(pkg-config --cflags glib-2.0) -x c - -o "$probe/bytes" $(pkg-config --libs glib-2.0) <<'EOF'
#include "qemu/osdep.h"
#include "qemu/bswap.h"

int main(void)
{
    const uint8_t bytes[] = { 0x78, 0x56, 0x34, 0x12, 0xef, 0xbe, 0xad, 0xde };
    const uint8_t *p = bytes;
    uint64_t first = *p;

    printf("first = 0x%016" PRIx64 "\n", first);
    for (int n = 1; n <= 8; n *= 2) {
        printf("%d bytes = 0x%016" PRIx64 "\n", n, ldn_le_p(p, n));
    }
    return 0;
}
EOF
"$probe/bytes"
```

## 写请求的宽度从哪里来

**我的追问**　调用 `qpci_io_writel()` 时没有传 `size`，设备回调怎么知道要写几个字节？

**陪练讲解**　[这组接口](../tests/qtest/libqos/pci.c#L453)把请求宽度写进了函数名和形参类型。后缀 `b / w / l / q` 对应 `uint8_t / uint16_t / uint32_t / uint64_t`，分别请求 1、2、4、8 字节。即使只写数值 1，`writel` 的形参 `value` 仍是 `uint32_t`。

看 [writel 的 MMIO 分支](../tests/qtest/libqos/pci.c#L486)。`&value` 指向数据，最后一个参数 `sizeof(value)` 给出字节数 4。[总线回调](../tests/qtest/libqos/generic-pcihost.c#L103)把长度传给 [qtest_memwrite](../tests/qtest/libqtest.c#L1439)。[readl](../tests/qtest/libqos/pci.c#L432) 也通过局部变量 `uint32_t val` 的大小请求 4 字节。

**原测试实测**　[第二笔写入](../tests/qtest/gpgpu-test.c#L256)的协议日志是 `write 0x40000100 0x4 0x78563412`。中间的 `0x4` 是请求长度，最后是按地址排列的四个字节。对应的 `gpgpu-vram` trace 显示 `value 0x12345678 size 4`。

**独立对照**　复用上文的独立 QEMU 启动命令，在新进程中输入以下指令。四笔写入的起点和数值都相同，只改变请求宽度。

```text
readl 0x30020000
writel 0x30020018 0x44000000
writew 0x30020004 0x2
write 0x44000100 0x1 0x12
write 0x44000100 0x2 0x1200
write 0x44000100 0x4 0x12000000
write 0x44000100 0x8 0x1200000000000000
```

前三笔分别得到一次 `size = 1、2、4` 的回调。最后一笔在 `0x44000100` 和 `0x44000104` 得到两次 4 字节写，值分别为 `0x12` 和 0。[显存区域](../hw/gpgpu/gpgpu.c#L166)设置了 `.impl.max_access_size = 8`，但未设置 `.valid.max_access_size`。此路径的 [memory_access_size](../system/physmem.c#L3169) 默认每次最多分发 4 字节。因此请求总长度与单次回调宽度要分开看。本次只验证分发，未验证显存内容。

### 追问 · readl 没有传入写入值，怎么确定读几个字节？

**我的解答**　由 `sizeof(val)` 得出，就是 4 个字节。

**陪练补充**　[第 432–434 行](../tests/qtest/libqos/pci.c#L432)的 `val` 是 `qpci_io_readl` 函数内部的 `uint32_t` 局部变量。`&val` 指定读到的数据放在哪里，`sizeof(val)` 指定读多少字节。

## 2026-12-29 的偏移补记

按学习者要求，在 手写版 `gpgpu_vram_read`的 15 处 `vram_ptr` 后分别补上 ` + addr`，保留原表达式。以设备源码哈希前缀 `4f0c466` 构建时，原测试首次读回 `0xef`，第 261 行期望 `0xdeadbeef`。写回调仍在编辑。

## 2026-12-29 的 8 字节写入

学习者写了 1、2、4 字节分支，按要求沿用同一写法补上 手写的 `case 8`。独立 C 实验提取本次写回调，使用预填 `a5` 的 16 字节数组，向偏移 4 写入 `0x0123456789abcdef`，传入 `size = 8`。第 4 至 11 字节依次为 `ef cd ab 89 67 45 23 01`，两侧各 4 字节保持 `a5`。原 `vram-access` 测试只请求 4 字节。

## 如何调试显存读写回调

**我的追问**　在 `gpgpu_vram_read` 和 `gpgpu_vram_write` 里用 `printf`，怎样看到输出？

### 先单跑测试

[评分脚本](../Makefile.camp#L138)把标准错误送到 `/dev/null`，把标准输出交给 `grep -q` 检查通过标记。要看调试输出，在仓库根目录直接运行单测。

```bash
make -f Makefile.camp build &&
QTEST_QEMU_BINARY=./build/qemu-system-riscv64 \
QTEST_TRACE='memory_region_ops_*' \
./build/tests/qtest/qos-test \
  -p /riscv64/virt/generic-pcihost/pci-bus-generic/pci-bus/gpgpu/gpgpu-tests/vram-access --tap
```

找带 `gpgpu-vram` 的行。若只看自己打印的内容，可以省掉 `QTEST_TRACE` 那行。[QTEST_LOG](../tests/qtest/libqtest.c#L474) 单独控制 QTest 协议日志。要看写入参数，可以临时在[调用 stn_le_p 之前](../hw/gpgpu/gpgpu.c#L163)放下面这条语句，然后重编并单跑。

```c
fprintf(stderr, "%s addr=0x%" HWADDR_PRIx " size=%u val=0x%" PRIx64 "\n",
        __func__, addr, size, val);
```

写回调里的 `val` 是输入。新版读回调直接返回 `ldn_le_p` 的结果，可用下文的 `finish` 查看。保留 `printf` 时加上换行，必要时用 `fflush(stdout)` 刷新缓冲。评分脚本过滤输出时，刷新也无法让它显示在终端。

### 用 GDB 比较显存原始字节和返回值

[qos-test 会启动单独的 QEMU 进程](../tests/qtest/libqtest.c#L436)。设备回调在 `qemu-system-riscv64` 里执行。以下命令在独立进程里重放偏移 0 的一写一读，适用于本机 `virt` 和设备地址 `00:04.0`。

```bash
printf '%s\n' 'readl 0x30020000' 'writel 0x30020018 0x40000000' \
  'writew 0x30020004 0x2' 'writel 0x40000000 0xdeadbeef' 'readl 0x40000000' |
gdb -nx --batch -ex 'set debuginfod enabled off' -ex 'set auto-solib-add off' \
  -ex 'set confirm off' -ex 'break gpgpu_vram_write' -ex 'break gpgpu_vram_read' \
  -ex run -ex 'info args' -ex continue -ex 'info args' \
  -ex 'x/4bx ((GPGPUState *)opaque)->vram_ptr + addr' -ex finish -ex 'p/x $' -ex quit \
  --args ./build/qemu-system-riscv64 -M virt,aclint=on,aia=aplic-imsic \
  -nodefaults -display none -accel qtest -qtest stdio -qtest-log /dev/null \
  -device gpgpu,addr=04.0
```

**实测**　设备源码 `89fb667` 的原单测有三次 4 字节写，首次读回 `0xff`，在[第 261 行](../tests/qtest/gpgpu-test.c#L261)停止。独立 GDB 复现中，写参数为 `addr=0`、`size=4`、`val=0xdeadbeef`。读入口用 `x/4bx` 看到 `ef be ad de`，`finish` 后用 `p/x $` 看到返回值 `0xff`。[新版回调](../hw/gpgpu/gpgpu.c#L152)对同一组输入返回 `0xdeadbeef`。

## 交互式断点

**我的追问**　怎么打断点？

**陪练操作**　在 WSL 仓库根目录打开一个终端。这里直接调试 QEMU，用 QTest 指令重放原测试偏移 0 的一笔写入和读取。保存源码后执行下面的命令。

```bash
make -f Makefile.camp build &&
gdb -q -nx -ex 'set debuginfod enabled off' -ex 'set auto-solib-add off' \
  --args ./build/qemu-system-riscv64 -M virt -nodefaults -display none \
  -accel qtest -qtest stdio -qtest-log /dev/null -device gpgpu,addr=04.0
```

出现 `(gdb)` 后输入下面两行。用函数名打断点，增删代码行后仍能停在[读回调](../hw/gpgpu/gpgpu.c#L145)入口。

```gdb
b gpgpu_vram_read
run
```

`run` 后 `(gdb)` 消失，QEMU 在同一终端等待输入，没有新提示符。依次发送以下 QTest 指令。第一行检查设备 ID，接着设置 BAR2 基址并开启内存译码，最后两行向偏移 0 写入再读出。

```text
readl 0x30020000
writel 0x30020018 0x40000000
writew 0x30020004 0x2
writel 0x40000000 0xdeadbeef
readl 0x40000000
```

看到 `hit Breakpoint` 和 `(gdb)` 后逐行输入。用 `n` 执行 `gpu = opaque`，再查看四个原始字节。用 `finish` 跑到读回调返回，`p/x $` 以十六进制显示刚才返回的值。

```gdb
info args
n
x/4bx gpu->vram_ptr + addr
finish
p/x $
```

用 `c` 继续，或在 `(gdb)` 输入 `q` 再按 `y` 退出。要观察写入，可以在 `run` 前加 `b gpgpu_vram_write`。写断点命中时用 `p/x val` 看输入，再用 `c` 继续。

**实测**　分别用函数名和行号命中读回调，参数为 `addr=0`、`size=4`，显存字节为 `ef be ad de`。调试中源码仍在编辑，出现 `Source file is more recent than executable`。此时退出、保存并重新构建后再启动，避免用旧程序的值解释新代码。

## 手动移位与 ldn_le_p

**我的追问**　手动移位再按位或，跟 `ldn_le_p()` 有什么区别？

**我的解答**　我发现错误了，刚才忘记移位了。

**代码中的尝试**　学习者在 手写的 `case 4` 中把偏移 3、2、1 处的字节分别左移 24、16、8 位。按学习者要求，陪练沿用这个思路补上 `case 2` 和 `case 8`，保留原来的四字节分支和写回调。

### 陪练讲解

按地址递增读到 `ef be ad de`。不移位就按位或，四个字节都挤在最低 8 位，结果为 `0xff`。小端数值中，偏移 `i` 的字节从第 `8 * i` 位开始。把每个字节放到对应的位置后，按位或才能保留全部信息。

```text
偏移 3     de 00 00 00
偏移 2     00 ad 00 00
偏移 1     00 00 be 00
偏移 0     00 00 00 ef
按位或     de ad be ef
```

[ldn_le_p](../include/qemu/bswap.h#L471) 也按 1、2、4、8 字节分支。多字节路径通过 [__builtin_memcpy](../include/qemu/bswap.h#L251) 从宿主指针取数，再[根据宿主字节序转换](../include/qemu/bswap.h#L299)。在本机小端环境无需交换，高低字节已经按所需顺序排列。这个写法能处理未对齐的宿主指针，调用者仍要保证访问范围合法。手动逐字节拼接也能跨宿主字节序工作，但每次都要自己处理偏移、移位和类型。

### 对照结果与 Review

用独立数组在同一起点放入 `ef be ad de be ba fe ca`。直接调用设备源码 `5a50141` 的读函数，并对同一段内存调用 `ldn_le_p`，比较完整的 64 位返回值。

| 字节数 | 手动拼接 | `ldn_le_p` |
|---|---|---|
| 1 | `0x00000000000000ef` | `0x00000000000000ef` |
| 2 | `0x000000000000beef` | `0x000000000000beef` |
| 4 | `0xffffffffdeadbeef` | `0x00000000deadbeef` |
| 8 | `0xcafebabedeadbeef` | `0xcafebabedeadbeef` |

**中 · 第 144 行的整数提升。** 本机的 `uint8_t` 参与左移前会提升到 32 位 `int`。当第四个字节为 `0xde`，左移 24 位的数学结果超出有符号 `int` 的范围。本次 GCC 构建中，负的中间结果转为 `uint64_t` 后高 32 位全为 1。用 `-std=gnu11 -O0 -fsanitize=shift` 独立编译对照程序也报告该次左移超出 `int` 表示范围。参见 [C11 草案 §6.5.7](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf#page=112) 和 [GCC 对有符号左移的说明](https://gcc.gnu.org/onlinedocs/gcc/Integers-implementation.html)。

新加的 8 字节分支在移位前先转为 `uint64_t`，因此能左移到第 56 位。仅把赋值左侧的 `val` 声明为 64 位，不能改变右侧移位时的运算类型。QEMU 的 [4 字节辅助函数分支](../include/qemu/bswap.h#L479)则先转成 `uint32_t` 再返回。

**为什么原测试仍通过？** [trace](../system/memory.c#L439) 先打印回调的原始值，之后 QEMU [按请求宽度取有效位](../system/memory.c#L380)。4 字节访问只保留低 32 位。原用例三次读回 `0xdeadbeef`、`0x12345678`、`0xcafebabe`，TAP 为 `ok 1`、`1..1`。

**独立复核**　临时 C 程序从源码提取读函数，使用只有 `vram_ptr` 的最小状态和 16 字节数组。在偏移 14 枚举全部 65,536 个双字节值，在偏移 8 检查 64 个单独置位的值、全零、全一和 `0xdeadbeef12345678`。两组都与 `ldn_le_p` 一致。另用上文的独立 QEMU 验证默认显存末端，按顺序发送以下指令。

```text
readl 0x30020000
writel 0x30020018 0x44000000
writew 0x30020004 0x2
write 0x47fffff8 0x8 0xefbeaddebebafeca
read 0x47fffff8 0x8
read 0x47fffffa 0x2
read 0x47ffffff 0x1
write 0x47fffffe 0x2 0x80ff
read 0x47fffff8 0x8
write 0x47ffffff 0x1 0x45
read 0x47fffff8 0x8
```

最后 8 字节先后读到 `ef be ad de be ba fe ca`、`ef be ad de be ba 80 ff`、`ef be ad de be ba 80 45`。前 6 字节保持不变。trace 显示 8 字节请求拆成两次 4 字节访问，直接调用读函数的独立实验才覆盖 `case 8`。本轮只验证合法范围，未测试越界或并发。

### 加上掩码后的复测

学习者在读分支中为 1、2、4 字节的结果分别加上 `0xff`、`0xffff`、`0xffffffff` 掩码。设备源码 `5db6466` 重编后，三次 trace 值为 `0xdeadbeef`、`0x12345678` 和 `0xcafebabe`。复跑独立对照，表中 4 字节结果变为 `0x00000000deadbeef`，另外三项保持一致。2 和 8 字节两组输入仍全部匹配。

**陪练提示**　`& 0xffffffff` 处理的是拼接结束的值。独立编译的 `-fsanitize=shift` 仍在更早的 `0xde << 24` 这一步报错。可对照[手写版本](#用小端辅助函数替换两个-switch)中 8 字节分支的类型转换位置，区分“移位时使用多少位”和“最终保留多少位”。

## int 有几个字节

**我的追问**　`int` 是两个字节吗？有可能溢出，为什么现在测试能过？

**我的解答**　我理解这里可能溢出。

**陪练讲解**　设备模型由宿主机编译器编译。本机 `uint8_t` 占 1 字节，`uint16_t` 占 2 字节，`int` 占 4 字节，`uint64_t` 占 8 字节。[vram_ptr](../hw/gpgpu/gpgpu.h#L258) 每次解引用取一个字节。移位前它会提升为能容纳 0 到 255 的 `int`。赋值目标 `val` 不参与右侧移位的类型选择。

**独立实测**　令 `b` 为读出的一个 `uint8_t`，其余字节都为 0。用本机 GCC 12.4、`-m64 -std=gnu11 -O0 -fwrapv` 比较以下表达式赋给 `uint64_t` 的结果。

| `b` | `b << 24` | `(b << 24) & 0xffffffff` | `(uint32_t)b << 24` |
|---|---|---|---|
| `0x7f` | `0x000000007f000000` | `0x000000007f000000` | `0x000000007f000000` |
| `0x80` | `0xffffffff80000000` | `0x0000000080000000` | `0x0000000080000000` |
| `0xde` | `0xffffffffde000000` | `0x00000000de000000` | `0x00000000de000000` |

本机 `_Generic` 确认 `b << 24` 的类型为 `int`，`0xffffffff` 为 `unsigned int`。从 `0x80` 开始，数学结果超过 `INT_MAX = 2147483647`。本机 GCC 保留的低 32 位符合预期，与无符号掩码做 `&` 后再转到 64 位时高位补零。独立去掉 `-fwrapv`，改用 `-fsanitize=shift -fno-sanitize-recover=shift` 单测带掩码的表达式，`0x7f` 正常，`0x80`、`0xde` 在移位时报告超出 `int` 表示范围。保留本树的 `-fwrapv` 时本机未报告。详见上方 C11 与 GCC 说明。

## 用小端辅助函数替换两个 switch

**我的追问**　读回调里的 `switch` 可以用一次 `ldn_le_p(ptr, size)` 替代吗？

**我的解答**　`ptr` 应该是 `gpu->vram_ptr + addr`。

**本次实现**　按学习者要求，保留 BAR2 映射和小端配置，将手动拼接与拆分改为 [qemu/bswap.h](../include/qemu/bswap.h#L216) 的辅助函数。传入的 `addr` 已经是区域内字节偏移。`vram_ptr` 指向 `uint8_t`，加一次 `addr` 就指向访问起点。不要先解引用，也不用再乘以宽度。

| 回调 | 通过检查后的操作 |
|---|---|
| [读](../hw/gpgpu/gpgpu.c#L145) | `return ldn_le_p(gpu->vram_ptr + addr, size);` 按小端读出无符号数，返回类型为 `uint64_t`。 |
| [写](../hw/gpgpu/gpgpu.c#L155) | `stn_le_p(gpu->vram_ptr + addr, size, val);` 把 `val` 的低 `size` 个字节按小端写到指定位置。 |

[共用检查](../hw/gpgpu/gpgpu.c#L133)先确认宽度为 1、2、4 或 8 字节，再确认 `addr` 在范围内，并用 `size <= vram_size - addr` 判断剩余容量。这样能避免先做 `addr + size` 造成无符号回绕。检查失败的回调返回全 1 或忽略写入。这里未改变错误寄存器。BAR2 外部请求是否进入回调取决于映射。

**实测与 Review**　设备源码 `afbe110` 构建成功，原单测三处读回正确，全组 5/17。重放上面的显存末端指令，1、2 字节改写没有影响相邻字节，8 字节请求仍分两次处理。GDB 在读入口看到 `ef be ad de`，返回 `0xdeadbeef`。

独立提取检查函数与两个回调，用 `cc -fsanitize=address,undefined -fno-sanitize-recover=all` 编译。对 16 字节数组枚举 1、2、4、8 字节能放下的所有起点，53 组均匹配预期的小端字节和无符号读数。另测 13 组无效宽度、越过末端和接近 `UINT64_MAX` 的偏移，均未改变缓冲区。未验证 Guest 异常、并发或 DMA。

<details>
<summary>替换前的手写读写回调，设备源码 5db6466</summary>

```c
static uint64_t gpgpu_vram_read(void *opaque, hwaddr addr, unsigned size)
{
    GPGPUState* gpu = opaque;
    uint64_t val = ~0ULL;
    switch(size){
    case 1:
        val = *(gpu->vram_ptr + addr) & 0xFF;
        break;
    case 2:
        val = ((*((gpu->vram_ptr + addr) + 1) << 8) | *(gpu->vram_ptr + addr)) & 0xFFFF;
        break;
    case 4:
        val = ((*((gpu->vram_ptr + addr) + 3) << 24) | (*((gpu->vram_ptr + addr) + 2) << 16)|
              (*((gpu->vram_ptr + addr) + 1) << 8) | *(gpu->vram_ptr + addr))
              & 0xFFFFFFFF;
        break;
    case 8:
        val = ((uint64_t)*((gpu->vram_ptr + addr) + 7) << 56) |
              ((uint64_t)*((gpu->vram_ptr + addr) + 6) << 48) |
              ((uint64_t)*((gpu->vram_ptr + addr) + 5) << 40) |
              ((uint64_t)*((gpu->vram_ptr + addr) + 4) << 32) |
              ((uint64_t)*((gpu->vram_ptr + addr) + 3) << 24) |
              ((uint64_t)*((gpu->vram_ptr + addr) + 2) << 16) |
              ((uint64_t)*((gpu->vram_ptr + addr) + 1) << 8) |
              *(gpu->vram_ptr + addr);
        break;
    default:
        break;
    }
    return val;
}

/* TODO: Implement VRAM write */
static void gpgpu_vram_write(void *opaque, hwaddr addr, uint64_t val,
                             unsigned size)
{
    GPGPUState* gpu = opaque;
    switch (size) {
    case 1:
        gpu->vram_ptr[addr] = val & 0xFF;
        break;
    case 2:
        gpu->vram_ptr[addr] = val & 0xFF;
        gpu->vram_ptr[addr + 1] = (val >> 8) & 0xFF;
        break;
    case 4:
        gpu->vram_ptr[addr] = val & 0xFF;
        gpu->vram_ptr[addr + 1] = (val >> 8) & 0xFF;
        gpu->vram_ptr[addr + 2] = (val >> 16) & 0xFF;
        gpu->vram_ptr[addr + 3] = (val >> 24) & 0xFF;
        break;
    case 8:
        gpu->vram_ptr[addr] = val & 0xFF;
        gpu->vram_ptr[addr + 1] = (val >> 8) & 0xFF;
        gpu->vram_ptr[addr + 2] = (val >> 16) & 0xFF;
        gpu->vram_ptr[addr + 3] = (val >> 24) & 0xFF;
        gpu->vram_ptr[addr + 4] = (val >> 32) & 0xFF;
        gpu->vram_ptr[addr + 5] = (val >> 40) & 0xFF;
        gpu->vram_ptr[addr + 6] = (val >> 48) & 0xFF;
        gpu->vram_ptr[addr + 7] = (val >> 56) & 0xFF;
        break;
    }

}
```

</details>

## 访问能否刚好到达显存末端

**我的理解（待核对）**　`size` 是 2 的倍数且不超过 8，偏移不超过显存大小，`addr + size` 还要小于显存大小，对吗？

**陪练补充**　[检查函数](../hw/gpgpu/gpgpu.c#L136)接受不超过 8 的 2 的幂，即 1、2、4、8。1 是 2 的零次幂，6 虽是偶数却不在列表中。起点必须满足 `addr < vram_size`。访问的最后一个字节为 `addr + size - 1`，所以结束位置 `addr + size` 可以等于 `vram_size`。先判断起点，再比较 `size <= vram_size - addr`，避免加法回绕。

**实测**　将容量设为 16 字节，直接调用检查函数。偏移 14 读 2 字节覆盖 14、15，合法。偏移 14 读 4 字节或偏移 16 读 1 字节均越界。

## 留给我的追问

假设偏移 `0x100` 起的四个字节依次是 `78 56 34 12`。从 `0x102` 读 2 字节会得到多少？如果实际读回 0，怎样用 trace 和 GDB 区分访问走错区域、写入没保存和读取出错？
