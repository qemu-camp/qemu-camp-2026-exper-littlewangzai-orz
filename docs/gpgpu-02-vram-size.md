# 测试 02 · 64 MiB 的显存，为什么读出了 64 GiB 多 12 字节？

2026-12-29 · QEMU Camp 2026 · `vram-size` · 原用例与两组独立配置均已通过

[测试 2](../tests/qtest/gpgpu-test.c#L153) 从 BAR0 读了两次，每次 4 字节。按[硬件手册第 5 节](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/)，默认容量应该是 67,108,864 字节。第一次加上两个读分支后，断言却显示 **68,719,476,748**。这个数恰好比 64 GiB 多 12 字节。

## 读测试时，我先问了什么？

> 请帮我解释 QGPGPU/QPCIDevice 是什么结构体。

对应的是测试开头的两行。

```c
QGPGPU *gpgpu = obj;
QPCIDevice *pdev = &gpgpu->dev;
```

### 我的解答

待补充。

### 陪练补充 · 两个指针各指向哪里？

在 `qos-test` 进程里，[QGPGPU](../tests/qtest/gpgpu-test.c#L94) 表示这块卡的测试对象。它的第一个成员是框架用的 `obj`，第二个成员是通用的 [QPCIDevice](../tests/qtest/libqos/pci.h#L64)。`&gpgpu->dev` 取出这个成员的地址，让 PCI 测试函数能找到总线和设备号。

在第 169 行断下，GDB 显示 `obj` 和 `gpgpu` 同址，`pdev` 指向其后 40 字节处。这个偏移只适用于本次构建。另一个容易看错的地方是局部变量 `bar0.addr` 已经是 `0x40000000`，同名成员 `gpgpu->bar0.addr` 仍是 0。第 162 行把映射结果赋给了局部变量。

显存容量保存在另一个进程里。QEMU 用 [GPGPUState](../hw/gpgpu/gpgpu.h#L242) 保存每块虚拟卡的状态。测试代码只能从设备对外提供的接口观察这份状态。

## MMIO 是谁映射的？插上真卡后，Linux 也要做一次 `realize` 吗？

### 我的初步理解

我把 QTest 理解为 CPU 上的驱动。它读一个地址就能访问 GPU，是否意味着 GPU 把寄存器映射到了 CPU 的全局地址空间？我觉得 `TypeInfo`、`class_init` 和属性是 QEMU 用来造出虚拟设备的机制。但 `gpgpu_realize()` 呢？插上真卡后，Linux 做的内存映射是不是就对应这一步？

### 陪练补充 · 从两个地址区分配置和访问

这台 RISC-V `virt` 机器的 [PCI 主桥](../hw/riscv/virt.c#L1241)在 Guest 物理地址空间中接入了两段不同的窗口。即使还没有为 GPU 分配寄存器地址，系统也能通过第一段找到它。

| 窗口 | 这次访问的地址 | 用途 |
|---|---|---|
| PCI 配置空间 ECAM，从 `0x30000000` 开始 | `0x30020010` | 访问设备 `00:04.0` 的 BAR0 配置寄存器，设置基址 |
| PCI MMIO 低地址窗口，从 `0x40000000` 开始 | `0x4000000c` | 通过已配置的 BAR0 读取 `VRAM_SIZE_LO` |

第一笔地址由 ECAM 起点、设备号及功能号、配置字段偏移决定。设备 4、功能 0 对应 `devfn = 0x20`，每个功能有 4 KiB 配置空间，所以 [配置写入](../tests/qtest/libqos/generic-pcihost.c#L159)落在 `0x30000000 + (0x20 << 12) + 0x10`。第二笔地址才由 BAR0 基址和 GPU 内部寄存器偏移决定。

1. **设备提供什么？**　[设备模型](../hw/gpgpu/gpgpu.c)中的 `TypeInfo` 描述类型，`gpgpu_class_init()` 绑定初始化函数和属性。QEMU 为每块卡[调用](../hw/pci/pci.c#L2309)一次 `gpgpu_realize()`，按属性准备资源，把 1 MiB 控制区和读写回调登记为 BAR0。此时普通 PCI 设备的 BAR [尚未分配地址](../hw/pci/pci.c#L1532)。实卡出厂就具备相应的寄存器和地址译码电路。
2. **哪段地址归它？**　原测试先用 `qpci_device_enable()` 使能 PCI 内存访问。[`qpci_iomap()`](../tests/qtest/libqos/pci.c#L534) 探测 BAR 大小，从测试框架管理的窗口中分配对齐的基址，再写入配置空间。QEMU 的 [`pci_update_mappings()`](../hw/pci/pci.c#L1724) 根据 BAR 和 PCI Command 更新地址映射。此后访问落在这段范围内时，主桥把请求转给相应设备。寄存器始终在设备一侧。
3. **谁在发起读？**　这里 [libqos](../docs/devel/testing/qtest.rst#L29) 在宿主进程扮演了部分 PCI 资源管理和驱动的角色。它用 QTest 协议让 QEMU 直接读 [`first_cpu->as`](../system/qtest.c#L589)，跳过 Guest 页表和 CPU 指令执行。这个平台的 [主桥窗口](../hw/riscv/virt.c#L1249)两侧地址数值相同，换平台时 CPU 物理地址与 PCI 总线地址可能不同。

### 独立验证 · 改基址，寄存器跟着变吗？

在另一个 QEMU 进程里保持同一张卡和同一份 64 MiB 配置。为单独观察 PCI Command 的 Memory Space Enable 位，这次先写基址再开使能，和原测试的顺序不同。

| 操作后 | 读 `0x4000000c` | 读 `0x4100000c` |
|---|---|---|
| 刚完成设备初始化 | `0xffffffff` | `0xffffffff` |
| 写基址 `0x40000000`，仍未使能 | `0xffffffff` | `0xffffffff` |
| 开启内存空间使能 | `0x04000000` | `0xffffffff` |
| 改基址为 `0x41000000` | `0xffffffff` | `0x04000000` |
| 关闭内存空间使能 | `0xffffffff` | `0xffffffff` |

**我的解答**　改的是 BAR0 的基址，寄存器在 BAR0 里的偏移量不变。`VRAM_SIZE_LO` 的 offset 还是 `0x0c`，所以回调里的 `case` 不用改。

`info mtree -f` 显示设备控制区随基址移动。两次有效读取都命中了同一个 `gpgpu-ctrl`，传给回调的偏移一直为 `0x0c`。这里未映射时的全 1 来自 [GPEX 主桥的默认处理](../hw/pci-host/gpex.c#L115)。早期容量分支缺失时，设备回调本身也会返回全 1。要区分两者，可以看 trace 有没有命中 `gpgpu-ctrl`。

<details>
<summary>在测试用 QEMU 里复现基址切换</summary>

在仓库根目录启动独立实例。以下地址只适用于这个临时实验，勿用于配置真实设备。

```bash
./build/qemu-system-riscv64 -M virt,aclint=on,aia=aplic-imsic \
  -nodefaults -display none -accel qtest -qtest stdio -qtest-log /dev/null \
  -trace 'pci_update_mappings*' -trace memory_region_ops_read \
  -device gpgpu,addr=04.0
```

逐行输入以下 QTest 命令。首行确认 PCI 标识，之后每组最后两次读取对应表中一行。用 Ctrl+C 结束。

```text
readl 0x30020000
readl 0x4000000c
readl 0x4100000c
writel 0x30020010 0x40000000
readl 0x4000000c
readl 0x4100000c
writew 0x30020004 0x2
readl 0x4000000c
readl 0x4100000c
writel 0x30020010 0x41000000
readl 0x4000000c
readl 0x4100000c
writew 0x30020004 0
readl 0x4000000c
readl 0x4100000c
```

</details>

### Linux 真机上还有一次映射

固件或 [Linux PCI 子系统](https://docs.kernel.org/PCI/pci.html)枚举设备、分配或沿用 BAR 资源。驱动匹配后，在 `probe()` 中使能设备、申请资源，再通过 [`pci_iomap()` 或 `ioremap()`](https://docs.kernel.org/driver-api/device-io.html) 等接口取得可供内核使用的 `__iomem` 映射。这里通常涉及内核页表。与之相比，QTest 的 `qpci_iomap()` 返回包含基址和类型的 `QPCIBar`，没有建立 Guest 虚拟地址映射。

```text
内核驱动的 MMIO 虚拟地址
    → CPU 页表翻译到物理地址
    → PCI 主桥转成 PCI 总线地址
    → 设备匹配 BAR 范围，按区内偏移选择寄存器
```

[Linux 地址示意图](https://docs.kernel.org/core-api/dma-api-howto.html#cpu-and-dma-addresses)区分了这三种地址。实际例子可看 [Linux 6.12 的 AMDGPU 初始化](https://github.com/torvalds/linux/blob/v6.12/drivers/gpu/drm/amd/amdgpu/amdgpu_device.c#L3884-L3895)，驱动先取 PCI 资源起点和长度，再调用 `ioremap()`。不同型号的寄存器 BAR 编号会变，这里只类比映射流程。

## `qpci_io_readl()` 怎么走到 `gpgpu_ctrl_read()`？

### 我的初步理解

我理解 `qpci_io_readl()` 最后会调用到 `gpgpu_ctrl_read()`，这样 `gpgpu-test` 就能拿到 GPU 真实的 VRAMSize 低位和高位。中间具体经过了哪些函数？

### 陪练补充 · 设备先登记回调，测试再发请求

这里的 `gpgpu-test.c` 是宿主机上的测试代码，扮演驱动访问设备的角色。它和 QEMU 分属两个进程，靠 QTest 套接字传递读请求和返回字节。能否读到配置的容量，还取决于回调返回什么。

**读之前，QEMU 怎么知道该找谁？**　[gpgpu_realize()](../hw/gpgpu/gpgpu.c) 用 `memory_region_init_io()` 初始化 `s->ctrl_mmio`。第三个参数是操作表 `&gpgpu_ctrl_ops`，其中 `.read = gpgpu_ctrl_read`。第四个参数 `s` 是本卡的状态指针。QEMU [保存这两个参数](../system/memory.c#L1562)，再由 `pci_register_bar()` 把这块区域登记为 BAR0。

测试调用 `qpci_device_enable()` 开启 PCI 内存访问，再用 [qpci_iomap()](../tests/qtest/libqos/pci.c#L561) 分配基址并写入 PCI 配置空间。QEMU 的 [pci_update_mappings()](../hw/pci/pci.c#L1724) 据此更新映射。本次基址是 `0x40000000`，来自 [RISC-V virt 的 MMIO 窗口](../tests/qtest/libqos/riscv-virt-machine.c#L48)。

**读的时候，地址怎么变？**　以[第 165 行读取低位](../tests/qtest/gpgpu-test.c#L165)为例。

```text
qos-test 进程
  gpgpu_test_vram_size()
  → qpci_io_readl(pdev, bar0, 0x0c)
  → bus->memread 即 qpci_generic_memread()
  → qtest_memread() 发送 read 0x4000000c 0x4
                       ↓ QTest 套接字
qemu-system-riscv64 进程
  qtest_read() → qtest_process_inbuf() → qtest_process_command()
  → address_space_read() → address_space_read_full()
  → flatview_read() 调用 flatview_translate()，得到 ctrl_mmio 和偏移 0x0c
  → flatview_read_continue() → flatview_read_continue_step()
  → memory_region_dispatch_read() → memory_region_dispatch_read1()
  → access_with_adjusted_size() → memory_region_read_accessor()
  → gpgpu_ctrl_read(s, 0x0c, 4)
```

读这条链时，可以抓住三个位置。

1. [测试端加上基址](../tests/qtest/libqos/pci.c#L434)。BAR0 是 MMIO，`token.is_io` 为假。`bus->memread` [指向通用 PCI 读函数](../tests/qtest/libqos/generic-pcihost.c#L197)，最后由 [qtest_memread()](../tests/qtest/libqtest.c#L1320) 发送地址和长度。请求里没有函数名。
2. [QEMU 解析 read](../system/qtest.c#L574)，再[查地址映射](../system/physmem.c#L3417)。在这次映射里，[区域内偏移](../system/physmem.c#L373)为 `0x4000000c - 0x40000000 = 0x0c`。地址决定访问哪个区域，偏移决定访问区域里的哪个寄存器。
3. [真正调用回调的那一行](../system/memory.c#L439)是 `tmp = mr->ops->read(mr->opaque, addr, size);`。这里的 `mr` 指向 `s->ctrl_mmio`，所以函数指针指向 `gpgpu_ctrl_read`，传入的 `opaque` 就是当初登记的 `s`。

**值怎么回来？**　QEMU 把回调结果的 4 个字节编码为 [QTest 的 OK 响应](../system/qtest.c#L592)。测试端解码到 `val`，由 [le32_to_cpu()](../tests/qtest/libqos/pci.c#L435) 转为本机整数后赋给 `vram_lo`。第 166 行再发一次请求，地址换成 `0x40000010`，结果赋给 `vram_hi`。最后由测试拼成 64 位容量。

### 调试记录 · 设备的配置和读回的数值

分别在两个进程里用 GDB 看调用栈。测试端在 `qtest_memread` 断下，能一路回溯到 `gpgpu_test_vram_size`。设备端在 `gpgpu_ctrl_read` 断下，上一帧就是 `memory_region_read_accessor`。切到上一帧，`p mr->name` 显示 `"gpgpu-ctrl"`，`p mr->ops->read` 显示 `<gpgpu_ctrl_read>`。

在 `gpgpu_realize` 里观察到 `s->vram_size = 0x04000000`。两次回调的 `opaque` 都等于这同一个 `s`，`size` 都是 4。设备实例的容量已经正确，接下来要查的是回调把什么值交给了测试。

## 第一次尝试 · 追踪多出的 12 字节

**第一版代码**　给[读回调](../hw/gpgpu/gpgpu.c#L44)增加两个分支时，偏移 `0x0c` 返回了 `GPGPU_REG_VRAM_SIZE_LO`，偏移 `0x10` 返回了 `GPGPU_REG_VRAM_SIZE_HI`。

**实测**　改动前，两次读取都得到 `0xffffffff`。重新构建后，`device-id` 回归通过，`vram-size` 在第 169 行失败。GDB 在断言前看到下面的值。

| 读取位置 | 测试变量 | 本次读数 | 默认 64 MiB 应读到 |
|---|---|---|---|
| BAR0 + `0x0c` | `vram_lo` | `0x0000000c` | `0x04000000` |
| BAR0 + `0x10` | `vram_hi` | `0x00000010` | `0x00000000` |

**陪练分析**　把结果写成十六进制，两个偏移就显出来了。

```text
                     高 32 位    低 32 位
实际读数            0x00000010  0000000c    64 GiB + 12 字节
默认容量            0x00000000  04000000    64 MiB
```

低半部的 `0x0c` 正好是十进制的 12。高半部的 `0x10` 是 16，放到高 32 位就代表 16 × 2³² 字节，也就是 64 GiB。[这两个宏的定义](../hw/gpgpu/gpgpu.h#L74)给出了寄存器在 BAR0 中的位置。第一版把位置当成了读回的数据。

**陪练追问**　如果把同一块卡的配置从 64 MiB 换成 32 MiB，两个寄存器的位置和读数分别会怎样变化？回调从哪里能拿到这块卡的配置？

## 第二次尝试 · 从设备实例取出容量

### 我的解答

**为什么要恢复 `GPGPUState *gpu = opaque;`？**

因为我需要拿到这块 GPU 的 `vram_size`。

**`GPGPU_REG_VRAM_SIZE_LO` 表示什么？**

它表示寄存器的地址。这个寄存器里放的是 `vram_size` 的低 32 位。

**怎么分开一个 64 位的容量值？**

取低 32 位时，我用一个低 32 位全是 1 的掩码做按位与。取高 32 位时，我先把容量右移 32 位，再取出结果。

### 陪练复核

把“地址”说得更精确些，`GPGPU_REG_VRAM_SIZE_LO` 是相对 BAR0 起点的**字节偏移**。测试端用基址加偏移得到访问地址。设备端根据偏移选择要返回的那一半，直接从 [`gpu->vram_size`](../hw/gpgpu/gpgpu.h#L255) 取值，无需另外存两个寄存器副本。

[修正后的高位分支](../hw/gpgpu/gpgpu.c#L48)在 64 位无符号数上右移 32 位，最高的 32 位会补零。此时再与 `0xFFFFFFFF` 做按位与，结果不变。若先把原值截成 32 位，高半部的信息就已经丢失。

### 复测 · 为什么还要试 4 GiB？

**我的解答**　默认的 64 MiB 用低 32 位就能表示，高 32 位本来就是 0。所以即使高位一直返回 0，我用这个默认容量也看不出问题。

**陪练补充**　[原测试](../tests/qtest/gpgpu-test.c#L165)确实读了高位，也把它拼进了断言。它能发现高位错误地返回非零值，但缺少高位应该非零的输入。64 MiB 等于 2²⁶ 字节，4 GiB 等于 2³² 字节，恰好跨过低 32 位能表示的最大值。

| 配置 | BAR0 + `0x0c` 低位 | BAR0 + `0x10` 高位 | 拼回的容量 |
|---|---|---|---|
| 64 MiB · 原用例 | `0x04000000` | `0x00000000` | 67,108,864 字节 |
| 32 MiB · 独立配置 | `0x02000000` | `0x00000000` | 33,554,432 字节 |
| 4 GiB · 独立配置 | `0x00000000` | `0x00000001` | 4,294,967,296 字节 |

32 MiB 这一组能发现写死默认容量的实现。4 GiB 这一组能发现高位恒为零的实现。两组独立配置再按高位、低位的顺序重读，结果也一致。详见[独立探针的复现步骤](PROGRESS.md#独立复核-32-mib-与-4-gib)。

## 为什么照手册跑单测会找不到程序？

**调试记录**　[实验手册“测评验收”](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-exper-manual/)中，单个子测试的 `device-id` 示例混用了两个工作目录的相对路径。换成 `vram-size` 后，`-p` 指定的用例路径是对的。启动时要先找到两个程序，它们的 `./` 都从当前目录算起。

| 运行前的目录 | `QTEST_QEMU_BINARY` 指定的模拟器 | Shell 启动的测试程序 |
|---|---|---|
| 仓库根目录 | `./build/qemu-system-riscv64` | `./build/tests/qtest/qos-test` |
| 已进入 `build/` | `./qemu-system-riscv64` | `./tests/qtest/qos-test` |

在根目录复现时，`qos-test` 已启动，却在[启动模拟器](../tests/qtest/libqtest.c#L423)时报 `exec: ./qemu-system-riscv64: not found`。在 `build/` 中复现时，Shell 会去找多了一层 `build/` 的测试程序。两种情况都还没执行容量断言。按表修正后，两次均得到 `ok 1`、`1..1`。

## 复现默认容量的读数

在仓库根目录执行，查看最后两笔 4 字节的 `read` 和对应的 `OK`，再核对 `ok 1` 和 `1..1`。

```bash
make -f Makefile.camp build
export QTEST_QEMU_BINARY=./build/qemu-system-riscv64
prefix=/riscv64/virt/generic-pcihost/pci-bus-generic/pci-bus/gpgpu/gpgpu-tests
QTEST_LOG=1 QTEST_TRACE=memory_region_ops_read \
    ./build/tests/qtest/qos-test -p "$prefix/vram-size" --tap
```

在 `memory_region_ops_read` 日志里找 `name 'gpgpu-ctrl'`。这里的 [trace 会把偏移换回绝对地址](../system/memory.c#L443)，因此日志里的 `addr` 是 `0x4000000c`，回调参数 `addr` 则是 `0x0c`。

QTest 的 `OK` 按内存顺序列出四个字节。低位那笔响应从第一版的 `OK 0x0c000000` 变成了 `OK 0x00000004`。按小端解读，后者正是 `0x04000000`。用下面的命令可以直接看测试变量。

```bash
gdb -q -batch -ex 'break gpgpu-test.c:169' -ex run \
    -ex 'p/x vram_lo' -ex 'p/x vram_hi' -ex 'p/x vram_size' \
    --args ./build/tests/qtest/qos-test -p "$prefix/vram-size" --tap
```
