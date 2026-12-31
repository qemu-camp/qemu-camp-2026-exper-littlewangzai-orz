# Mini CUDA 学习进度

**2026-12-31 · 测试 13 `kernel-exec` 进行中，当前草稿编译未通过，上次全组 12/17，70/100** · [执行路径和测试记录](gpgpu-13-kernel-exec.md)

[协作规则](../AGENTS.md) · [阶段与验收](ROADMAP.md) · [架构与数据流](ARCHITECTURE.md) · [决策与提案](DECISIONS.md)

[17 项 QTest 分类](gpgpu-07-irq-regs.md#哪些题只检查寄存器值) · 01–04、06–11 主要看寄存器值，05 看显存，12 看软复位，13–17 看 kernel 输出。

[进阶实验怎么分轮做](ROADMAP.md#如何分轮实现) · [AMD、NVIDIA、Nova、Intel Xe 和 Vortex 的源码入口](DECISIONS.md#真实软件栈对照的阅读入口)

## 当前题 · [为什么 READY 已经是 1，输出却没变？](gpgpu-13-kernel-exec.md)

第 13 项通过 BAR2 上传代码和读取结果。[地址和参数读回](gpgpu-13-kernel-exec.md#地址与参数读回复测)已验证。上一版[同步调用执行入口](gpgpu-13-kernel-exec.md#同步调用时谁在等)后首项输出仍为 `0xDEADBEEF`。当前正在写 [DISPATCH 的启动检查与执行结果处理](gpgpu-13-kernel-exec.md#从-dispatch-到每个-lane-的-pc)，条件表达式尚未填写。

## 已通过 · [测试 12 软复位之后还要恢复 ENABLE 吗？](gpgpu-12-simt-reset.md)

[内核参数清零](gpgpu-12-simt-reset.md#内核参数清零)已验证。软复位后两个地址、Grid 和 Block 各三维及共享内存大小都为零，显存标记保留。

[为什么可以省掉单独判零？](gpgpu-12-simt-reset.md#为什么可以省掉单独判零) 对比写入 0 和 4，观察跳过赋值时旧 ENABLE 的去向。

## 已通过 · [测试 10 先写 17 再写 32，LANE_ID 应该读回多少？](gpgpu-10-simt-warp-lane.md)

原测试只检查 Lane 17。学习者已将掩码移到写回调。当前讨论 [ERROR_STATUS 的写 1 清除](gpgpu-10-simt-warp-lane.md#写-1-清除清的是哪个寄存器)。两个错误同时挂起时，驱动需要能单独清除其中一个。

## 已通过 · [测试 08 线程索引](gpgpu-08-simt-thread-id.md)与测试 09 Block 索引

重新构建后，08 读回 X、Y、Z 分别为 15、7、3，09 读回 63、31、1。08 笔记保留首次定位 Y、Z 对调的记录。

## 已通过 · [测试 07 如何只清除已经确认的中断？](gpgpu-07-irq-regs.md)

2026-12-29 全组 7/17，41/100。

学习者已说明[用按位或保留原来的 Kernel 位](gpgpu-07-irq-regs.md#如何保留已经挂起的-kernel-位)。接着从两项同时挂起的 `011` 出发，推演只确认 Kernel 时的 IRQ_ACK 写入值与 IRQ_STATUS 读回值。

## 已通过 · [测试 06 写地址的一半时如何保留另一半？](gpgpu-06-dma-regs.md#第四版复测)

全组 **6/17，35/100**。SRC 和 DST 的高低位可独立改写。对照[写回调](../hw/gpgpu/gpgpu.c#L134)和[第四版复测](gpgpu-06-dma-regs.md#第四版复测)，复盘旧地址为 `[高 5][低 1]` 时，向 LO 写 2 应该读回什么。

## 已通过 · [测试 05 显存读写](gpgpu-05-vram-access.md#用小端辅助函数替换两个-switch)

设备源码哈希前缀 `501c433` 的构建中，BAR2 通过 `ldn_le_p` 和 `stn_le_p` 访问显存，三处 4 字节写后读回均通过。全组 **5/17，29/100**。独立核对了四种宽度、显存末端及回调内部的范围检查。

访问能否刚好到达显存末端？

学习者已指出起点为 `gpu->vram_ptr + addr`。对照[宽度与范围检查](../hw/gpgpu/gpgpu.c#L133)、[读](../hw/gpgpu/gpgpu.c#L152)和[写](../hw/gpgpu/gpgpu.c#L163)，说明最后剩余 2 字节时能否读 4 字节。

按[交互式断点](gpgpu-05-vram-access.md#交互式断点)在读入口查看显存字节，用 `finish` 和 `p/x $` 查看返回值。手写移位与掩码的过程保留在[早期实现对照](gpgpu-05-vram-access.md#手动移位与-ldn_le_p)。

先对照 [writel 的形参和 sizeof(value)](../tests/qtest/libqos/pci.c#L478)，再看[同一数值的四种请求宽度](gpgpu-05-vram-access.md#写请求的宽度从哪里来)。原测试第二笔写请求 4 字节，设备收到一次 4 字节写。

学习者已说明 BAR2 基址与回调偏移的关系。接下来看[显存指针与读取宽度](gpgpu-05-vram-access.md#显存指针与读取宽度)，区分指针、单字节解引用和按 `size` 读取小端值。

从[第二笔写](../tests/qtest/gpgpu-test.c#L256)出发，对照 [QPCIBar](../tests/qtest/libqos/pci.h#L59) 和 [gpgpu_realize](../hw/gpgpu/gpgpu.c#L215)，再看[地址转换](../system/physmem.c#L373)与[函数指针调用](../system/memory.c#L491)。[双 BAR 实验](gpgpu-05-vram-access.md#同一进程内对照两个-bar)比较同一设备、同一偏移的两笔写入。

## 已通过 · [测试 04 维度寄存器](gpgpu-04-dispatch-regs.md)

Grid 和 Block 六个维度已独立复核。原测试只读回四项。补测了 Block Y/Z、改写后其余五项是否保持不变，以及内部数组的顺序。软复位和窄写仍会影响维度，代码地址寄存器及 DISPATCH 处理尚未接通。

如果 Block Y 写到了 Grid Y，原测试能发现吗？

先在[原测试](../tests/qtest/gpgpu-test.c#L214)标出最后一次读 Grid 的位置。再沿[写分支](../hw/gpgpu/gpgpu.c#L102)、[参数数组](../hw/gpgpu/gpgpu.h#L185)和[读分支](../hw/gpgpu/gpgpu.c#L64)说明复现方法。见[六个互异值的独立复核](gpgpu-04-dispatch-regs.md#独立复现)。

## 已通过 · [测试 03 全局控制](gpgpu-03-global-ctrl.md)

初始 CTRL、STATUS、ERROR_STATUS 读到 0、1、0。学习者已修正写入参数覆盖，CTRL 的 `0 → 1 → 0` 独立复核通过。访问宽度校验、RESET 和写 1 清错尚未完成。

沿[测试第 189–190 行](../tests/qtest/gpgpu-test.c#L189)看读 STATUS 和取 READY 是哪两步。对照 [gpgpu_ctrl_ops](../hw/gpgpu/gpgpu.c#L121) 和 [MemoryRegionOps](../include/system/memory.h#L300)，区分驱动请求宽度、回调处理宽度和所需字段宽度。[独立探针](gpgpu-03-global-ctrl.md#复现)第三轮对比从 DEV_ID 取第二个字节的两种读法。

## 已通过 · [测试 02 从 BAR0 查询显存容量](gpgpu-02-vram-size.md)

驱动分配显存前需要知道这块设备实际有多少字节。本题只接通两个只读寄存器，未改 BAR2、全局控制、DMA、测试和构建系统。

| 阅读顺序 | 要找的证据 |
|---|---|
| [gpgpu_test_vram_size](../tests/qtest/gpgpu-test.c#L153) 第 153–172 行 | 测试只映射 BAR0。找出两次读取的顺序、宽度、拼接前的类型转换和第 169 行断言。 |
| [gpgpu.h](../hw/gpgpu/gpgpu.h#L70) 第 60、74–75、242–258 行 | 分清默认值、寄存器偏移、实例字段 `vram_size` 和后端指针 `vram_ptr`。 |
| [gpgpu_properties](../hw/gpgpu/gpgpu.c#L232) 与 [gpgpu_realize](../hw/gpgpu/gpgpu.c#L145) | 容量属性如何决定分配和 BAR2 大小？`memory_region_init_io` 的第四个实参是谁？ |
| [qpci_io_readl](../tests/qtest/libqos/pci.c#L425) → [gpgpu_ctrl_ops](../hw/gpgpu/gpgpu.c#L67) 与 [gpgpu_ctrl_read](../hw/gpgpu/gpgpu.c#L26) | 分清总线地址和区域内偏移。回调收到 `opaque`、`addr`、`size=4`，每次返回一个寄存器的值，设备状态应保持不变。 |

**实测**　`gpgpu_ctrl_read()` 用 BAR0 内偏移选择位段，从 `opaque` 指向的设备实例读取容量。高位在 64 位无符号数上右移得到，未访问显存内容。

| 配置 | BAR0 + `0x000c` | BAR0 + `0x0010` | 合并后的字节数 |
|---|---|---|---|
| 默认 64 MiB | `0x04000000` | `0x00000000` | 67,108,864 |
| 独立复核 32 MiB | `0x02000000` | `0x00000000` | 33,554,432 |
| 独立复核 4 GiB | `0x00000000` | `0x00000001` | 4,294,967,296 |

**验收**　`vram-size` 和 `device-id` 各执行 1 项并通过。默认容量的两次读取来自同一块 `gpgpu-ctrl` 区域。学习者已说明容量来源和高低位拆分。复盘时可再区分 BAR0 的基址、寄存器偏移和读回的数据。

## 在仓库根目录复现

在 WSL2 Bash 中运行。已有 `build/config-host.mak` 时直接构建，首次配置空目录才需要 `make -f Makefile.camp configure`。

```bash
cd ~/qemu-camp-2026-exper-littlewangzai-orz
make -f Makefile.camp build
export QTEST_QEMU_BINARY=./build/qemu-system-riscv64
prefix=/riscv64/virt/generic-pcihost/pci-bus-generic/pci-bus/gpgpu/gpgpu-tests
./build/tests/qtest/qos-test -l | grep -F "$prefix/"
QTEST_LOG=1 QTEST_TRACE='memory_region_ops_*' ./build/tests/qtest/qos-test -p "$prefix/dispatch-regs" --tap
QTEST_LOG=1 QTEST_TRACE='memory_region_ops_*' ./build/tests/qtest/qos-test -p "$prefix/global-ctrl" --tap
QTEST_LOG=1 QTEST_TRACE='memory_region_ops_*' ./build/tests/qtest/qos-test -p "$prefix/vram-access" --tap -k
QTEST_LOG=1 QTEST_TRACE='memory_region_ops_*' ./build/tests/qtest/qos-test -p "$prefix/dma-regs" --tap -k
QTEST_LOG=1 QTEST_TRACE='memory_region_ops_*' ./build/tests/qtest/qos-test -p "$prefix/irq-regs" --tap -k
./build/tests/qtest/qos-test -p "$prefix/vram-size" --tap
./build/tests/qtest/qos-test -p "$prefix/device-id" --tap
make -f Makefile.camp test-gpgpu
```

- 先确认构建成功。`-l` 这里列出 17 项。只按 `/gpgpu/` 过滤还会多出通用 PCI `nop`。本机列表行带 `# ` 前缀，传给 `-p` 时只用以 `/riscv64/` 开头的路径。
- `1..0` 表示没有执行任何用例。单测应有 `ok 1` 和完整目标名。失败时看原始断言，必要时在单测命令前加 `QTEST_LOG=1`，观察 `read` / `write` 和下一行 `OK` 返回的原始字节序。
- [Makefile.camp 第 124–146 行](../Makefile.camp#L124) 逐项启动进程，隐藏 stderr，统计通过数并向下取整计分。即使单测失败，make 也可能返回 0。`build/gpgpu-result.log` 只存通过数，会被下一轮覆盖。

### 独立复核 32 MiB 与 4 GiB

以下命令在另一个临时 QEMU 进程中直接走 QTest 协议。只适用于这里的 `virt` 机器、`00:04.0` 和无其他设备占用的 MMIO 窗口。不要把这些地址写进驱动。原用例的 64 MiB 断言保持原样。

```bash
./build/qemu-system-riscv64 -M virt,aclint=on,aia=aplic-imsic -nodefaults \
  -display none -accel qtest -qtest stdio -qtest-log /dev/null \
  -device gpgpu,addr=04.0,vram_size=33554432
```

在其标准输入中逐行发送下列 QTest 指令，读完按 Ctrl+C 退出。

```text
readl 0x30020000
writel 0x30020010 0x40000000
writew 0x30020004 0x6
readl 0x40000000
readl 0x4000000c
readl 0x40000010
```

前两次读分别应得 `0x13371234`、`0x47505055`，用来确认 PCI 地址与 BAR0 映射正确。最后两次读才是容量。这里 `readl` 按数值显示，与日志里的字节串 `read` 有区别。再以相反顺序读 `0x40000010`、`0x4000000c`，确认相同寄存器的值保持不变。

高位非零的复核使用另一个进程，将命令行改为 `vram_size=4294967296`。在写 PCI Command 的 `writew` 前额外执行 `writel 0x3002001c 0x4`，将 BAR2 放到高地址以避开 BAR0，随后重复上面的读取。设备复位会清零 4 GiB 显存，宿主需有足够可用内存。两种配置都仅通过 BAR0 查询容量，未验证 BAR2 读写。

## 2026-12-27 · Phase 0 基线

### 仓库与环境

- 本地 `main`，HEAD `1a51d5199a3866d44c0006a3b687c690b96d660f`（2026-06-04，`test01`）。该提交修改设备读回调并加入 [NOTES.md](../hw/gpgpu/NOTES.md)。前一提交 `6121c59` 涉及 PLIC。仅核对本地引用，`origin/main` 与 HEAD 一致，`upstream/main` 指向 `a7733c5`。未同步远程。
- 开始时暂存区为空。`hw/gpgpu/gpgpu.c:151` 的 BAR0 注释已有一个空格差异，`hw/gpgpu/GPGPU_EXPERIMENT_MANUAL_SUMMARY.md` 是已有的未跟踪笔记。两者都保留。已读 Windows 侧 `new-chat-3/outputs/QEMU_GPGPU_Requirements.md`，其中的远端判断以本次实测更新。
- 五份管理文档原先均不存在，本次新增根目录 `AGENTS.md` 及 `docs/` 中四份项目文档。未改核心、测试断言、构建配置和原笔记，未提交或推送。

| 项目 | 本次观察 |
|---|---|
| 宿主 | WSL2，Ubuntu 24.04.4 LTS，x86_64，`6.6.114.1-microsoft-standard-WSL2`，12 个可用逻辑 CPU，约 15 GiB 内存。 |
| 构建 | GCC/G++ 13.3，Make 4.3，Ninja 1.11.1，Python 3.12.3，项目 venv Meson 1.10.0，系统 Meson 1.3.2。Rust/Cargo 1.96.0，bindgen 0.72.1，GDB 和 gdb-multiarch 可用。 |
| 目标 | 复用 `build/`，启用 `riscv64-softmmu`、`riscv64-linux-user`、Rust、`-O0 -g3`，`CONFIG_GPGPU=y`。实际运行本树 QEMU 10.2.50。PATH 上的系统 QEMU 8.2.2 不用于本实验。 |
| 交叉工具 | `riscv64-linux-gnu-gcc` 13.3 成功链接最小 RV64 Linux ELF。`riscv64-unknown-elf-gcc` 13.2 可用，同套汇编器能生成 RV32IF + Zicsr 对象。PATH 未见 `riscv64-linux-gnu-g++`，后续 C++ 可补齐交叉工具或在 Guest 构建。 |
| 真实 GPU | WSL 可见 `/dev/dxg`，`nvidia-smi` 枚举 RTX 5070，驱动 621.24，`nvcc` 13.1.80。本次只检查可见性和版本，未跑 CUDA workload。 |
| 尚未验证 | 没有启动 Linux Guest。仓库中未定位到已配套的实验内核、rootfs 和模块构建目录，尚无 Guest 枚举、KMD 或真实 MSI-X 递送证据。 |

### 原始测试结果

`make -f Makefile.camp build` 成功，重编了设备、执行核心与测试。`make -f Makefile.camp test-gpgpu` 输出 `2/17 tests passed, score 11/100`。逐项带 `QTEST_LOG=1` 重跑，2 项 TAP 通过、15 项断言失败。下表行号指 [gpgpu-test.c](../tests/qtest/gpgpu-test.c) 的基线版本，失败列只记录首次断言，不能据此单独归因后端。

| # | 原用例 | 结果与证据 |
|---|---|---|
| 01 | `device-id` | 通过。第 140、144 行读出 `0x47505055`、`0x00010000`。 |
| 02 | `vram-size` | 失败。第 169 行两半全 1，组合为 `UINT64_MAX`，断言显示 `-1 == 67108864`。 |
| 03 | `global-ctrl` | **假阳性**。第 190、195 行只检查 bit 0，详见下文。 |
| 04 | `dispatch-regs` | 失败。第 221 行 Grid X 为 `0xffffffff`，期望 64。 |
| 05 | `vram-access` | 失败。第 261 行读 0，期望 `0xdeadbeef`。 |
| 06 | `dma-regs` | 失败。第 299 行 SRC_LO 全 1，期望 `0x1000`。 |
| 07 | `irq-regs` | 失败。第 327 行 IRQ_ENABLE 全 1，期望 7。 |
| 08 | `simt-thread-id` | 失败。第 352 行初始 Thread X 全 1，期望 0。 |
| 09 | `simt-block-id` | 失败。第 389 行 Block X 全 1，期望 63。 |
| 10 | `simt-warp-lane` | 失败。第 421 行 Warp ID 全 1，期望 3。 |
| 11 | `simt-thread-mask` | 失败。第 447 行初始 Mask 全 1，期望 0。 |
| 12 | `simt-reset` | 失败。第 487 行复位后 Thread X 全 1，期望 0。 |
| 13 | `kernel-exec` | 失败。第 583 行 `C[1]` 为 0，期望 1。 |
| 14 | `fp-kernel-exec` | 失败。第 661 行首项为 0，期望 1。 |
| 15 | `lp-convert` | 失败。第 753 行读 0，期望 42。 |
| 16 | `lp-convert-e5m2-e2m1` | 失败。第 857 行读 0，期望 4。 |
| 17 | `lp-convert-saturate` | 失败。第 965 行读 0，期望 6。 |

### Review 与独立复核

1. **已证实的误判。** [控制回调](../hw/gpgpu/gpgpu.c#L25) 未命中返回 `~0ULL`，写回调为空。QTest 记录 `BAR0+0x104` 和写 ENABLE 后的 `BAR0+0x100` 都返回全 1。独立进程再读 CTRL 初值、写 1 后、写 0 后，三次仍全 1。第 3 题要另测 `0 → 1 → 0`、初始 READY 且 BUSY/ERROR 清零，保留原断言。
2. **容量故障在 BAR0 回读。** 独立探测 32、64、128 MiB 时 PCI BAR2 尺寸均正确，LO/HI 始终全 1。`-device gpgpu,help` 显示 `vram_size=<uint64>`。本地传 `128M` 会报 `expects integer`，传 `134217728` 成功。
3. **硬件能力范围。** 直接读取 PCI 配置空间得到 `1234:1337`，标准 capability 链含 MSI 和四向量 MSI-X，未见 PCI Express capability（ID `0x10`）。QOM 声明了 PCIe 接口，实际链路能力和 Guest 中断仍需单独验证。更多静态风险见 [架构审查](ARCHITECTURE.md)。
4. **后续卡点。** 第 13–17 项依赖 BAR2 上传代码和读回结果、BAR0 触发执行、执行核心产生输出。三条路径都存在空实现。第 6、7 项即使将来通过，也只覆盖部分寄存器，需补独立 DMA 和 IRQ 验证。

### 收尾复查

按上方 Bash 命令再跑一次，列表匹配 17 项，`vram-size` 在第 169 行失败，`device-id` 为 `ok 1`，总分仍是 11/100。另在终端复跑 32 MiB 探针，PCI 与设备 ID 正确，两次容量读取仍为全 1。检查五份 Markdown 的本地链接、两份用例表和失败行号。对比开始前的校验值，`hw/gpgpu/` 原文件、原测试与 `Makefile.camp` 均未变化。学习者对 MMIO 调用链的理解留待下一次 Review 确认。

## 2026-12-27 · 安装编程陪练

在 `main@1a51d51` 将 `$learn-by-coding` 安装至 WSL2 用户目录 `~/.agents/skills/learn-by-coding/`，并在 `AGENTS.md` 中设为项目默认学习模式。源与目标文件逐字节一致，`quick_validate.py` 和 YAML 校验通过。Codex `skills/list` 强制刷新后，在仓库与用户主目录各发现一个已启用的用户级 Skill。原有改动保留，未修改核心代码或测试，未重跑 QTest。下一题仍为 `vram-size`。

## 2026-12-29 · QTest 的设备对象与陪练状态

`main@08a274e`，开始时工作树与暂存区干净。本次只更新进度，未改实验代码、断言或插件配置。

- **复现**　根目录执行 `make -f Makefile.camp build`，沿用上文的 `QTEST_QEMU_BINARY` 与 `prefix`。执行 `QTEST_LOG=1 ./build/tests/qtest/qos-test -p "$prefix/device-id" --tap`，再换成 `vram-size`。用 `gdb --args ./build/tests/qtest/qos-test -p "$prefix/device-id" --tap`，在 `gpgpu-test.c:144` 停下，检查 `p obj == (void *)gpgpu`、`p pdev == &gpgpu->dev`、`p/x bar0` 和 `p/x gpgpu->bar0`。
- **实测与 Review**　旧二进制读 ID 为 0。重新构建成功后，`device-id` 输出 `ok 1`、`1..1`，ID 为 `0x47505055`，版本为 `0x00010000`。两次指针比较均为真。[QGPGPU](../tests/qtest/gpgpu-test.c#L94) 的首成员 `obj` 与整体同址，内嵌的 [QPCIDevice](../tests/qtest/libqos/pci.h#L64) 在本次构建中偏移 40 字节。局部变量 `bar0.addr` 为 `0x40000000`，成员 `gpgpu->bar0.addr` 仍为 0。偏移和映射基址都不可写死。`vram-size` 在 BAR0 偏移 `0x0c`、`0x10` 均读到 `0xffffffff`，第 169 行失败，与[读回调](../hw/gpgpu/gpgpu.c#L26)未覆盖这两个偏移一致。
- **陪练状态**　Codex `skills/list` 用 `forceReload=true` 复查仓库和用户主目录，两处均未列出 `learn-by-qemu` 或 `learn-by-coding`。上次记录的 `~/.agents/skills/learn-by-coding/SKILL.md` 本次不存在。远端 `codex plugin list --json` 长时间未返回，已停止查询。结论仅限本次会话，依照 [AGENTS.md](../AGENTS.md#L7) 的陪练约定讲解。
- **未验证与下一步**　未重跑全部 17 项，学习者理解待确认。下一步仍是 `vram-size`，先用自己的话解释为什么查询容量只用 BAR0。

## 2026-12-29 · 测试 02 首次尝试与分题笔记

- **范围**　`main@08a274e`，已有本页前一条记录和学习者在 `hw/gpgpu/gpgpu.c` 增加的两个读分支。保留两处改动。新增[测试 02 博客草稿](gpgpu-02-vram-size.md)，在 [AGENTS.md](../AGENTS.md) 记录每题单独维护问题和本人解答的约定。未代写实现或改动测试。
- **复现与实测**　执行本页“在仓库根目录复现”中的构建、列举、两条单测（加 `QTEST_LOG=1`）和 `make -f Makefile.camp test-gpgpu`。构建通过，列出 17 项，`device-id` 为 `ok 1`，`vram-size` 第 169 行断言失败。全组 2/17，11/100。按笔记的 GDB 命令复核，低半部为 `0x0c`，高半部为 `0x10`，拼接得到 68,719,476,748 字节。
- **Review 与下一步**　[读回调的两个分支](../hw/gpgpu/gpgpu.c#L44) 将偏移作为数据返回，默认容量查询失败。此版未测非默认容量，学习者的解释待补充。下一步请学习者对比 64 MiB 与 32 MiB 配置，说明哪些值应变化，记入本题“我的解答”。

## 2026-12-29 · 测试 02 从 QTest 追到设备读回调

- **范围**　`main@08a274e`，保留已有的 `AGENTS.md`、本页、`hw/gpgpu/gpgpu.c` 与未跟踪的[测试 02 笔记](gpgpu-02-vram-size.md)。本次只更新两份文档，记录学习者对读请求的初步理解、两端调用链和调试证据。
- **复现与实测**　沿用上文的环境变量，执行 `QTEST_LOG=1 QTEST_TRACE=memory_region_ops_read ./build/tests/qtest/qos-test -p "$prefix/vram-size" --tap`。分别用 GDB 在测试进程的 `qtest_memread` 和 QEMU 的 `gpgpu_ctrl_read` 查看 `bt`。两笔 4 字节的读请求均命中 `gpgpu-ctrl`。确认回调的 `opaque` 与 `gpgpu_realize` 的 `s` 一致，实例容量为 64 MiB，回调返回 `0x0c` 和 `0x10`，第 169 行失败。
- **Review 与下一步**　BAR0 地址路由和回调绑定已验证，当前草稿尚未按容量取值。本次未重跑全组或非默认配置。下一步请学习者用自己的话解释 `opaque`、`addr` 和返回值各代表什么，补入本题笔记。

## 2026-12-29 · 关闭本工作区 VS Code 内联提示

`main@08a274e`，保留原有协作规则、进度、测试 02 草稿和设备代码改动。仅在本机 `.vscode/settings.json` 关闭内联参数与类型提示、行内自动建议。用 `python3 -m json.tool .vscode/settings.json` 核对配置，`git check-ignore -v .vscode/settings.json` 确认 Git 忽略该文件。未实看编辑器界面，未改设备代码或重跑测试。下一步仍是测试 02。

## 2026-12-29 · 测试 02 修正与验收

- **范围**　`main@08a274e`。保留已有的 `AGENTS.md`、本页、未跟踪的测试 02 笔记和学习者在 `hw/gpgpu/gpgpu.c` 的修正。本次整理三条本人解答，更新进度、架构现状和路线图。未修改实现、测试或评分。
- **复现与实测**　执行上文构建、列举、单测与全组命令，单测加 `QTEST_LOG=1 QTEST_TRACE=memory_region_ops_read`。构建成功，`vram-size` 和 `device-id` 均为 `ok 1`、`1..1`。17 项逐一核对 TAP，3 项通过、14 项失败，17/100。第三项 `global-ctrl` 仍读回全 1。独立探针的 32 MiB 和 4 GiB 容量正序、逆序读数均符合本页表格。
- **Review**　[容量分支](../hw/gpgpu/gpgpu.c#L44)只读本实例的 `uint64_t vram_size`，未发现本题取值错误或新增的状态写入、并发和资源管理问题。低优先级建议是用已有寄存器宏替代两个字面偏移，并统一注释拼写。高位分支的掩码可省。
- **边界与下一步**　仅验证 BAR0 的容量查询，未验证 BAR2 数据访问。学习者已回答三个问题，下一步用自己的话说明 4 GiB 用例能发现什么错误，补完测试 02 复盘。

## 2026-12-29 · 测试 02 高位覆盖与单测启动路径

- **范围**　`main@08a274e`，保留已有的协作规则、架构、路线图、进度、测试 02 笔记和设备实现。学习者已将两个容量分支改为使用寄存器宏。本次只补充本页和[本题笔记](gpgpu-02-vram-size.md)，记录本人解答与手册命令复核。
- **复现**　使用上文的 `prefix`。原命令 `QTEST_QEMU_BINARY=./qemu-system-riscv64 ./build/tests/qtest/qos-test -p "$prefix/vram-size"` 在根目录找不到 QEMU，8 秒后手动设置的超时生效。在 `build/` 内则找不到测试程序。根目录用 `QTEST_QEMU_BINARY=./build/qemu-system-riscv64 ./build/tests/qtest/qos-test -p "$prefix/vram-size"`，已进入 `build/` 时用 `QTEST_QEMU_BINARY=./qemu-system-riscv64 ./tests/qtest/qos-test -p "$prefix/vram-size"`。
- **实测与 Review**　按上文重编，两个目录下的正确命令都执行 1 项并通过。带 trace 的容量和 ID 单测通过，32 MiB 与 4 GiB 独立探针均通过。全组仍为 3/17、17/100。高位读取已被执行，原测试缺少预期高位非零的输入。未改线上手册或原断言。
- **下一步**　本题的容量查询已验收。博客中最初关于 `QGPGPU` 与 `QPCIDevice` 的个人解答仍待学习者补充。

## 2026-12-29 · 测试 02 的 BAR0 映射实验

- **范围**　`main@08a274e`，保留已有协作规则、架构、路线图、进度、设备改动和未跟踪的测试 02 草稿。本次只更新本页和[测试 02 笔记](gpgpu-02-vram-size.md)，记录学习者对 `realize`、PCI 地址分配和 Linux 驱动映射的疑问。未修改源码、测试或构建规则。
- **原用例**　沿用上文变量，运行 `QTEST_LOG=1 QTEST_TRACE='pci_update_mappings*' ./build/tests/qtest/qos-test -p "$prefix/vram-size" --tap`，结果 `ok 1`、`1..1`。原用例先开启 PCI Command，再探测大小并分配基址。最终 BAR0 为 `0x40000000`，大小 `0x100000`，LO 和 HI 分别读回 `0x04000000` 和 0。
- **独立实验与 Review**　按笔记的 15 条 QTest 指令复测，另用 QMP 的 `human-monitor-command` 查看 `info mtree -f`。设备已初始化且能读到 PCI 标识时，单写基址仍未启用内存译码。写 Command 位 1 后，容量随 BAR0 从 `0x4000000c` 移到 `0x4100000c`，trace 命中同一个 `gpgpu-ctrl` 区域。关闭译码后，两处均由主桥返回全 1。这里变化的是响应请求的地址范围，设备状态和寄存器偏移未变。
- **验证边界**　复用上次通过测试 02 的构建。实验期间工作树中的控制回调仍在编辑，未重编这部分新改动。没有启动 Guest Linux、操作实卡或重跑全组。真机流程依据 Linux 内核文档和 AMDGPU 源码对照。
- **理解已确认**　学习者已说明 BAR0 基址改变时寄存器偏移保持不变。已将回答补入[测试 02 笔记](gpgpu-02-vram-size.md#独立验证--改基址寄存器跟着变吗)。本次仅补记复盘，沿用上方实测，未重跑测试。

## 2026-12-29 · 测试 03 的回调宽度与控制位

- **范围**　`main@08a274e`。保留原有的 `AGENTS.md`、架构、进度、路线图、设备修改和未跟踪的测试 02 笔记。新增[测试 03 笔记](gpgpu-03-global-ctrl.md)，更新本页及架构中的 BAR0 现状。未改源码、原测试和评分。未找到本机 `learn-by-coding`，按仓库陪练约定讲解。
- **复现与实测**　执行上方构建、列举、带 trace 的单测和全组命令，另按列出的路径逐项用 `-p "$path" --tap -k` 核对。构建成功，17 项中 01–03 通过，14 项断言失败。03 输出 `ok 1`、`1..1`。读 STATUS、写 CTRL、读 CTRL 的数值依次为 1、1、`0xffffffff`，宽度均为 4。独立进程和 GDB 复核见本题笔记。
- **Review · 高**　[第 71 行](../hw/gpgpu/gpgpu.c#L71)覆盖写入参数。即便写 0，存入 32 位字段后仍是全 1。原断言只检查 bit 0，遗漏清除失败。第 76–81 行也没有处理 RESET 自清和 ERROR_STATUS 的写 1 清除，分别用 CTRL 写 2 和初始无错误时向 ERROR_STATUS 写 1 复现。
- **Review · 中**　[控制区](../hw/gpgpu/gpgpu.c#L86)只配置了 `.impl` 宽度。当前 QTest 的 1、2、4 字节写均能到达回调，`size` 都是 4。需在 `.valid` 层考虑手册 §4.3 的 4 字节对齐访问约束。未发现这几处读写分支新增资源分配或异步操作。
- **边界与下一步**　未验证 Guest CPU 异常、并发与内存顺序、软复位保留显存或实卡。理解待确认。请学习者沿读写调用链解释写 0 为什么失败，亲手修正后用独立探针验证 ENABLE 的 `0 → 1 → 0`。

## 2026-12-29 · 测试 03 修正 ENABLE 与单字节读取复盘

- **范围**　`main@08a274e`。保留已有的协作规则、架构、进度、路线图、两篇未跟踪的实验笔记和学习者对 `hw/gpgpu/gpgpu.c` 的修正。只更新[测试 03 笔记](gpgpu-03-global-ctrl.md)、本页及架构和路线图的相关现状，未代改源码或测试。
- **复现与实测**　按上文构建、列举、带 trace 的 `global-ctrl` 单测及全组命令复测。列出 17 项，单测 `ok 1`、`1..1`，三笔读写的数值均为 1、宽度均为 4，全组 3/17、17/100。按笔记的三轮独立命令复核，ENABLE 可开关。对 DEV_ID 起点和偏移 1 处分别发起 `readb`，回调宽度都是 4，结果为 `0x55` 和 `0xff`。按规范从起点读 32 位再取第二字节，得到 `0x50`。
- **Review**　[写回调](../hw/gpgpu/gpgpu.c#L67)已保留输入，旧版误判已排除。第 75–79 行仍直接保存 RESET 和 ERROR_STATUS，分别写 2、写 1 时未自清、未按位清错。[第 85 行](../hw/gpgpu/gpgpu.c#L85)未显式限制外部请求为 4 字节，窄写仍会改变 CTRL。未验证 Guest CPU 异常、并发或实卡。
- **验证边界**　本轮构建对应 `git hash-object hw/gpgpu/gpgpu.c` 前缀 `3730ef7`。复核期间学习者开始编辑另一个寄存器分支，保留该草稿。以上结果只对应本次重编的版本。
- **理解与下一步**　学习者已说明写入参数的来源，以及就绪但未使能时可读寄存器、不能启动计算。下一步用自己的话解释只取 READY 时发起的读宽度、回调的 `size` 和取位的位置。

## 2026-12-29 · 测试 04 维度寄存器 Review

- **范围**　`main@08a274e`，设备源码 `git hash-object` 前缀 `7ddfdeb`。保留已有协作规则、架构、进度、路线图、未跟踪的测试 02 和 03 笔记、设备实现及测试文件第 582 行的行尾空格变动。新增[测试 04 笔记](gpgpu-04-dispatch-regs.md)，更新本页、路线图和 BAR0 现状。未改源码、原断言或评分。
- **复现与实测**　执行上方构建、列举、带 trace 的 `dispatch-regs` 单测及全组命令，另逐项执行 `./build/tests/qtest/qos-test -p "$path" --tap -k`。共 17 项，01–04 通过，13 项断言失败。04 为 `ok 1`、`1..1`，6 写 4 读均为 4 字节。独立 QTest 逐项改写 18 轮通过，GDB 确认两组三维数组下标正确。
- **Review**　六个维度的对齐读写未发现遗漏。[软复位](../hw/gpgpu/gpgpu.c#L93)留下六项旧值，[窄写](../hw/gpgpu/gpgpu.c#L121)能覆盖整项。另测代码地址两半读回全 1，零维度提交未报 INVALID_CMD。运行 `git diff -- hw/gpgpu/gpgpu.c | ./scripts/checkpatch.pl --no-tree --no-signoff -`，第 91 行有两处格式提示。
- **验证边界与下一步**　未验证有效内核执行、并发提交、Guest CPU 异常或实卡。学习者理解待确认。下一步请沿 Block Y 读写调用链解释原测试漏检跨字段覆盖的原因，并给出能发现它的读写顺序。

## 2026-12-29 · 测试 03 复盘写入起点与宽度

- **范围**　`main@08a274e`。保留已有协作规则、项目文档、设备及测试改动和未跟踪的 02–04 草稿。只补记本页和[测试 03 的字节写入对照](gpgpu-03-global-ctrl.md#追问--第二次写会自动接着上一次的地址吗)。
- **复现与 Review**　按笔记启动已有的 `build/qemu-system-riscv64`，在 Guest RAM 预填 `AA BB CC DD`，依次在同一起点用 `writeb/writew/writel` 写入 `0x12`，读回 `12 BB CC DD`、`12 00 CC DD`、`12 00 00 00`。重填后先写 1 字节，再显式把 2 字节写的起点加 1，读回 `12 12 00 DD`。每次请求独立指定地址。未改代码、重编或测试 BAR2，未重跑评分。
- **理解与下一步**　学习者已指出，若把本例的单字节写扩大到 4 字节，周围的数据也会被写成零。已补入测试 03 笔记，沿用上面的 Guest RAM 读数。下一步用本例说明只检查起始字节为何会漏掉误写。

## 2026-12-29 · 实验提交推送被 GH007 拒绝

- **范围与复核**　`main@c2e8364`。保留本页和测试 03 笔记的未暂存修改，只在本页补记排查结果。`git status -sb` 和 `git log --oneline origin/main..HEAD` 显示本地仅领先 1 条。该提交沿用了全局配置的私人邮箱，父提交 `08a274e` 使用 GitHub `noreply` 地址。
- **Review 与下一步**　推送日志显示 GitHub 因作者邮箱隐私保护拒绝更新分支，仓库迁移是单独的提示。`git commit --dry-run --amend --only --reset-author --no-edit` 预演显示两份笔记的后续修改仍在提交之外。下一步用本人 `noreply` 地址修正这条本地提交再推送。本次未更改 Git 配置、提交或远端，未验证重新推送。

## 2026-12-29 · GitHub Actions 已算出 23 分，上传失败

- **范围**　`main` 与 `origin/main` 均为 `176c54b`，推送已成功。保留本页和测试 03 笔记中已有的未暂存改动。本次只补记排查结果，未改代码、工作流或评分，未重跑 CI。
- **实测**　[第 5 次运行的 GPGPU 日志](https://github.com/qemu-camp/qemu-camp-2026-exper-littlewangzai-orz/actions/runs/52448190261/job/162247503305#step:8:1)显示编译完成，4/17 项通过，得分 23/100。[上传步骤](../.github/workflows/classroom.yml#L226-L243)中的课程 ID、接口地址和令牌均为空。用 `jq -n --argjson courseId "" '{}'` 可离线复现 `invalid JSON text passed to --argjson`，退出码 2。脚本在发送 HTTP 请求前终止。第 4 次运行也在此处失败。
- **Review**　`git rev-parse HEAD:.github/workflows/classroom.yml` 与[课程模板](https://github.com/qemu-camp/gevico-classroom-qemu-camp-2026-exper-qemu-camp-2026-exper/blob/main/.github/workflows/classroom.yml)的文件哈希均以 `0a921afe` 开头。日志只确认本次运行未取得所需 Secrets，无法确认组织权限或课程是否已停止收分。[公开榜单](https://qemu.gevico.online/leaderboards/2026/professional/gpgpu/)的 11 分来自 7 月 9 日快照，7 月 10 日已[暂停定时刷新](https://github.com/qemu-camp/qemu-camp-tutorial/commit/e2b7e182e661c84d7bdca2e516b8d4820fceacf6)。
- **下一步**　请训练营管理员确认是否仍接收成绩及该仓库的 Actions Secrets 访问权限。恢复后可重跑第 5 次运行的失败任务，核对 OpenCamp 返回结果。

## 2026-12-29 · 本地跑完 17 项 GPGPU QTest

- **范围与复现**　`main@176c54b`。保留本页和测试 03 笔记中已有的未暂存修改，补记本页和[测试 04](gpgpu-04-dispatch-regs.md#实测与-review)。在仓库根目录执行 `make -f Makefile.camp build`，用上文的 `QTEST_QEMU_BINARY` 和 `prefix` 列举路径。单独复测 `dispatch-regs` 后，逐项执行 `QTEST_LOG=1 QTEST_TRACE='memory_region_ops_*' ./build/tests/qtest/qos-test -p "$prefix/$t" --tap -k`，最后运行 `make -f Makefile.camp test-gpgpu`。
- **实测与 Review**　构建成功，17 条路径与评分名单逐项一致。01–04 通过，05–17 各触发断言，未跳过。全组 **4/17，23/100**，与第 5 次 CI 一致。首个失败在[第 261 行](../tests/qtest/gpgpu-test.c#L261)，BAR2 偏移 0 写入 `0xdeadbeef` 后读到 0。本地成绩单和逐项日志在 `build/gpgpu-local-176c54b-DGqcdj/`，未纳入版本管理。
- **边界与下一步**　仅跑 GPGPU 原用例，未修改代码、断言或评分，未上传。后续先按本地全组结果跟踪进展，测试 04 的跨字段覆盖问题仍待复盘。

## 2026-12-29 · 测试 05 的 BAR 与回调

- **范围**　`main@176c54b`。保留进度页和测试 03、04 笔记的已有改动及学习者正在编辑的 `hw/gpgpu/gpgpu.c`。本次只新增[测试 05 笔记](gpgpu-05-vram-access.md)和更新本页。
- **复现与实测**　沿用已有构建，按上文的 trace 命令分别跑 `global-ctrl` 和 `vram-access`，均加 `-k`。前者 `ok 1`、`1..1`，后者三次 4 字节写后首次读到 0，期望 `0xdeadbeef`，第 261 行断言失败。再按笔记同时映射 BAR0 和 BAR2，GDB 确认两笔写的 `opaque` 相同、`addr` 均为 `0x100`，进入的写回调不同。
- **Review 与下一步**　已有构建正确选中显存区域，提交版的写回调丢弃数据，读回调返回 0。未验证工作树草稿、其他宽度或边界，未重跑全组。下一步请学习者解释 BAR2 换基址后请求地址与回调偏移的变化，并说明怎样确认写入已到达显存回调。

## 2026-12-29 · 测试 05 的显存指针与读取宽度

- **范围**　`main@176c54b`。保留已有文档修改、未跟踪的测试 05 笔记和学习者的读回调草稿。只补充本页和[测试 05](gpgpu-05-vram-access.md)，记录学习者的地址解答与解引用问题。
- **复现与实测**　按[独立实测](gpgpu-05-vram-access.md#独立实测)在根目录用 `cc` 编译临时 C 实验。运行 `"$probe/bytes"`，解引用得到 `0x78`，从同一起点按 4 字节小端读取得到 `0x12345678`。
- **Review 与下一步**　`vram_ptr` 的元素宽度是 1 字节。读取前要检查完整范围，返回值类型不决定读取宽度。本次未改源码、未重编 QEMU 或重跑 QTest。下一步请学习者推演从 `0x102` 读 2 字节的结果，再决定如何按宽度取值。

## 2026-12-29 · 测试 05 的请求长度与回调宽度

- **范围与复现**　`main@176c54b`。保留测试 03、04 的笔记、进度页已有修改、未跟踪的 05 笔记和学习者的读回调草稿。只补充本页和[本题笔记](gpgpu-05-vram-access.md#写请求的宽度从哪里来)。沿用已有构建，执行上文 `vram-access` 的 trace 单测和笔记中的四种宽度对照。
- **实测与 Review**　原测试三写一读均为 4 字节，第 261 行仍读到 0。独立对照中向相同偏移写 `0x12`，1、2、4 字节请求各触发一次同宽回调，8 字节请求分成两次 4 字节回调。未重编草稿或跑全组，未验证写入后的内容。
- **理解与下一步**　学习者已说明 `sizeof(val)` 得出 4 字节。用 `sed -n '425,437p' tests/qtest/libqos/pci.c` 复核，`qpci_io_readl` 将局部变量 `uint32_t val` 的大小传给 `memread`。本次只补记解答，未重跑测试。下一步回到显存读取，推演偏移 `0x102` 处的 2 字节小端值。

## 2026-12-29 · 测试 05 读取偏移

保留 `main@176c54b` 上已有笔记和读写草稿，仅在[读回调第 137–149 行](../hw/gpgpu/gpgpu.c#L137)的 15 处 `vram_ptr` 后补上 ` + addr`，已逐处核对。执行 `make -f Makefile.camp build` 和上文的 `vram-access` 单测，设备源码 `4f0c466` 构建首次读回 `0xef`，第 261 行断言未通过。写回调同步编辑期间 `make -f Makefile.camp test-gpgpu` 重编中断，使用 `make -f Makefile.camp -o build test-gpgpu` 复用同一构建跑完 17 项，4 项通过。后续编辑未验证，下一步待草稿完成后重编复测。

## 2026-12-29 · 测试 05 写回调的 case 8

`main@176c54b`，保留已有笔记与读写草稿，按要求在写回调中补上 `case 8`。执行 `make -f Makefile.camp build`、上文的 `vram-access` 单测和 `make -f Makefile.camp test-gpgpu`。构建成功，单测第 261 行读到 `0xff`，期望 `0xdeadbeef`，全组 4/17。独立 C 实验核对了 8 个字节及相邻内容，原单测未触发该分支。下一步待学习者继续本题。

## 2026-12-29 · 测试 05 调试输出与断点

- **范围与复现**　`main@176c54b`，保留已有进度、测试 03–05 笔记和设备改动。仅补记本页及[调试步骤](gpgpu-05-vram-access.md#如何调试显存读写回调)。执行 `make -f Makefile.camp build`、带 `QTEST_TRACE` 的 `vram-access` 单测，再用独立 QEMU 和 GDB 重放偏移 0 的读写。
- **实测与 Review**　[评分命令](../Makefile.camp#L140)会过滤标准输出并丢弃标准错误。单测三写一读，第 261 行读到 `0xff`。GDB 确认读入口的字节为 `ef be ad de`，返回值为 `0xff`。示例 `fprintf` 仅在内存中做了编译语法检查，未改设备或重跑全组。下一步单步观察读回调中 `case 4` 计算前后的值。

## 2026-12-29 · 测试 05 交互式打断点

`main@176c54b`，保留原有笔记和正在编辑的读写回调，仅补记本页及[操作步骤](gpgpu-05-vram-access.md#交互式断点)。执行 `make -f Makefile.camp build` 后在终端用 `b gpgpu_vram_read` 和 `b gpgpu.c:144` 分别命中读入口和赋值行。`info args` 显示偏移 0、宽度 4，`x/4bx` 看到 `ef be ad de`。运行时源码有更新，未对最新版返回值下结论，未重跑全组。下一步保存并重编当前版本，用 `n` 后的 `p/x val` 对照显存字节。

## 2026-12-29 · 测试 05 小端拼接与独立对照

- **范围**　`main@176c54b`。保留已有笔记、学习者修正的 `case 4` 和写回调，仅按要求补上读回调中 2、8 字节的移位。更新[测试 05 笔记](gpgpu-05-vram-access.md#手动移位与-ldn_le_p)、进度、路线图和 BAR2 现状。
- **复现与实测**　根目录执行 `make -f Makefile.camp build`、上文的列举和 `vram-access` 单测、`make -f Makefile.camp test-gpgpu`。设备源码 `5a50141` 构建成功，列出 17 项，单测 `ok 1`、`1..1`，全组 5/17，29/100。按笔记对照显存末端及直接回调，2 字节 65,536 组、8 字节 67 组与辅助函数一致。8 字节 QTest 请求拆成两次 4 字节。
- **Review 与下一步**　读 `0xdeadbeef` 时回调返回 `0xffffffffdeadbeef`，单测只看到低 32 位。独立编译加 `-fsanitize=shift` 后提示第 144 行对应的有符号左移超出范围。未验证越界、并发或其他宿主字节序。下一步请学习者确认移位前的类型并对比最高字节为 `0x7f`、`0x80` 的两次读取。

- **掩码复测**　学习者随后为 1、2、4 字节读取加了掩码，设备源码 `5db6466`。重复上述构建、单测、全组与直接回调对照，原单测通过，trace 高位已清零，全组 5/17。独立移位检查仍报告最高字节的有符号左移超出范围。详见[加上掩码后的复测](gpgpu-05-vram-access.md#加上掩码后的复测)。

## 2026-12-29 · 测试 05 的 int 宽度

`main@176c54b`。保留已有设备和文档修改，只补记本页及[整数提升对照](gpgpu-05-vram-access.md#int-有几个字节)。用临时 C 程序和 `cc -m64 -std=gnu11 -O0 -fwrapv` 确认本机 `int` 占 4 字节。最高字节为 `0x80` 时，事后掩码和事先转无符号都读到 `0x80000000`。另用 `-fsanitize=shift` 替换 `-fwrapv`，前者的移位触发诊断。未改源码或重跑 QTest。下一步请学习者解释两个表达式中移位的左操作数类型。

## 2026-12-29 · 测试 05 改用小端辅助函数

- **范围**　`main@176c54b`，保留已有文档改动，将原手写版本收录在[测试 05 笔记](gpgpu-05-vram-access.md#用小端辅助函数替换两个-switch)。按要求替换读写分支，加入共用宽度和范围检查，未改 BAR 配置、测试及评分。
- **复现与实测**　设备源码 `afbe110`。按上文执行 `make -f Makefile.camp build`、列举、带 trace 的单测和 `make -f Makefile.camp test-gpgpu`。列出 17 项，单测 `ok 1`、`1..1`，全组 5/17，29/100。复跑笔记中的显存末端指令和 GDB 读断点，`finish` 返回 `0xdeadbeef`。
- **Review 与下一步**　独立回调测试覆盖 53 组合法访问和 13 组非法访问，ASan、UBSan 无报告。`git diff -- hw/gpgpu/gpgpu.c | ./scripts/checkpatch.pl --no-tree --no-signoff -` 无报错或警告。未验证 Guest 异常、错误寄存器联动、并发和 DMA。下一步请学习者解释剩余字节检查如何避免越界与整数回绕。

## 2026-12-29 · 测试 05 宽度与末端边界

`main@176c54b`，保留已有修改。仅为 `gpgpu_vram_access_valid` 添加[边界注释](../hw/gpgpu/gpgpu.c#L136)，更新本页和[本题笔记](gpgpu-05-vram-access.md#访问能否刚好到达显存末端)。移除注释后的源码哈希与原版一致。执行 `make -f Makefile.camp build`、上文的 `vram-access` 单测和 `make -f Makefile.camp test-gpgpu`，单测通过，全组 5/17。独立检查 16 字节容量下的 7 组输入，包含恰好到达末端和越界两种情况。未验证 Guest 异常。下一步用最后一个字节解释起点和结束位置的不等号。

## 2026-12-29 · 测试 06 的配置、启动和读回

- **范围**　`main@176c54b`。保留架构、进度、路线图、03–04 笔记、设备源码和未跟踪的 05 草稿。只更新本页并新增[测试 06 笔记](gpgpu-06-dma-regs.md)。
- **复现与 Review**　沿用已有构建，按上文列举 17 项，按[本题的复现命令](gpgpu-06-dma-regs.md#实测与-review)对照两次 trace。05 为 `ok 1`、`1..1`。06 的五写一读都命中 BAR0，回调缺少对应分支，首次读回 `0xffffffff`，第 299 行断言失败。未写 START，未访问 BAR4。
- **边界与下一步**　未重编或跑全组，未验证实际 DMA、完成通知或中断。请学习者解释源地址低位的写入和读回，并说明如何检测写高位误清低位。

## 2026-12-29 · 测试 06 首版与无符号整数转换

- **范围**　`main@176c54b`，设备源码 `cdcc7dc`。保留已有文档、03–04 笔记、未跟踪的 05–06 草稿和学习者的设备改动。只更新本页、06 笔记、架构现状及路线图。
- **复现与实测**　根目录执行 `make -f Makefile.camp build`、上文的列举和 `dma-regs` 单测、`make -f Makefile.camp test-gpgpu`。构建成功，列出 17 项，单测 `ok 1`、`1..1`，五写三读均为 4 字节，读回 `0x1000`、`0x2000`、4096。全组 6/17，35/100。按[笔记](gpgpu-06-dma-regs.md#复现高低位改写)分别复测 SRC、DST。用 `cc -std=c11 -O0` 核对截断和补零。
- **Review**　写 LO 清掉旧 HI，重复写 HI 把 1 和 2 合成 3，写 0 也清不掉。读 LO 的掩码多保留 4 位，QEMU 在 trace 后按 4 字节截断。未验证实际 DMA、并发、内存顺序和中断。
- **下一步**　请学习者解释写 HI 时应保留的位，亲手修正地址读写后重跑同一组补测。

## 2026-12-29 · 测试 06 第二版复核

`main@176c54b`，保留上述改动和学习者的新版本 `0507599`，仅同步文档。重复上面的构建、单测和全组命令，五写三读正确，单测通过，全组 6/17。按笔记复核，读 LO 掩码和写 LO 误清 HI 已修正。四个地址寄存器分别写 `1 → 2 → 0`，都读回 `1 → 3 → 3`，直接按位或保留了旧位。未启动 DMA。下一步请学习者先用两个 32 位格子说明改写 LO 前应保留哪些旧位，再修正并复测。

## 2026-12-29 · 测试 06 第三版复核

`main@176c54b`，保留已有文档、未跟踪的 05–06 笔记及学习者的设备修改 `919e2ab`，只同步文档。按上文执行 `make -f Makefile.camp build`、列举、带 trace 的 `dma-regs` 和 `make -f Makefile.camp test-gpgpu`。列出 17 项，单测 `ok 1`、`1..1`，读回 `0x1000`、`0x2000`、4096，全组 6/17。SRC 和 DST 的 HI 改写均通过，LO 写 `1 → 2 → 0` 仍读回 `1 → 3 → 3`。未启动 DMA。下一步修正两个 LO 分支后复测。

## 2026-12-29 · 测试 06 第四版复核

- **范围**　`main@176c54b`，保留已有文档、03–04 笔记、未跟踪的 05–06 笔记及学习者的源码 `7a0a93d`。只同步 06 笔记、进度、路线图和架构现状。
- **复现与实测**　根目录执行 `make -f Makefile.camp build`、上文的列举与带 trace 的 `dma-regs`、`make -f Makefile.camp test-gpgpu`。列出 17 项，单测 `ok 1`、`1..1`，读回 `0x1000`、`0x2000`、4096。全组 6/17，35/100。[四轮独立复测](gpgpu-06-dma-regs.md#第四版复测)共 29 写、150 读，全部符合预期。
- **Review 与下一步**　对齐 4 字节读写未发现剩余问题。未验证实际搬运、并发或中断。下一步请学习者解释为什么低位从 1 改成 2 曾得到 3，以及如何用读回验证修正。

## 2026-12-29 · 测试 07 的一写两读

- **范围与复现**　`main@176c54b`。保留已有文档修改、未跟踪的 05–06 笔记与学习者的设备源码。更新本页、[测试 07 笔记](gpgpu-07-irq-regs.md)、路线图与架构现状。本机未找到 `learn-by-coding`，沿用仓库陪练约定。先复测旧构建，待学习者补齐读分支后，按上文执行 `make -f Makefile.camp build`、列举、带 trace 的 `irq-regs` 单测和 `make -f Makefile.camp test-gpgpu`。
- **实测与 Review**　旧构建读回 `0xffffffff`，第 327 行断言失败。设备源码 `07cfde7` 构建成功，列出 17 条路径，单测一写两读的值依次为 7、7、0，`ok 1`、`1..1`，全组 7/17，41/100。按笔记独立复核使能值改写和清零通过。未验证事件置位、ACK、并发或中断送达。
- **下一步**　请学习者沿 BAR0 回调解释两次读取各取哪个字段，以及怎样从 trace 判断测试有没有执行到第二次读。

## 2026-12-29 · 测试 07 的只读状态

- **范围与复现**　`main@176c54b`，设备源码 `07cfde7`。保留已有源码、文档与未跟踪笔记，只补本页及[测试 07 的追问](gpgpu-07-irq-regs.md#谁给-irq_status-置位)。按笔记在独立 QEMU 进程中映射 BAR0，向 ENABLE 写 2，再试写 STATUS。
- **实测与 Review**　ENABLE 读回 2，STATUS 在试写前后都为 0。完成回调为空，ACK 尚未接通。未触发 DMA、验证中断送达或重跑全组。下一步请学习者解释连续读两次挂起状态与写 ACK 有何区别。

## 2026-12-29 · 测试 07 的双中断与递送顺序

- **范围与复核**　`main@176c54b`，设备源码 `07cfde7`。保留已有源码、文档改动和未跟踪笔记，仅更新本页与[测试 07 笔记](gpgpu-07-irq-regs.md#两个完成事件都用-msi-x谁优先)。用 `sed -n '145,177p' hw/gpgpu/gpgpu.h`、`sed -n '37,45p' hw/pci/msix.c` 和 `sed -n '49,63p' hw/intc/riscv_imsic.c` 核对位定义、消息查表和控制器选择。
- **Review 与下一步**　Kernel 和 DMA 都未确认时，低三位按规格为 `011`。实际递送顺序无法从表项下标推出。未重跑 QTest 或实测双中断。下一步请学习者推演只确认 Kernel 后还剩哪些挂起位。

## 2026-12-29 · 测试 07 的按位置位

`main@176c54b`，设备源码 `07cfde7`。保留已有改动及未跟踪笔记，仅补记本页和[测试 07 解答](gpgpu-07-irq-regs.md#如何保留已经挂起的-kernel-位)。按笔记用 `cc -std=c11 -x c -fsyntax-only -` 核对头文件中的掩码，三条断言通过。按位或能保留旧位，C 中裸写 `010` 会得到八进制的 8。未改设备、重跑 QTest 或验证实际中断。下一步推演只确认 Kernel 时的写入和读回。

## 2026-12-29 · 按断言区分寄存器读写与设备动作

- **范围与复现**　`main@176c54b`，保留已有设备、文档修改及未跟踪的 05–07 笔记。仅更新本页和[测试 07 的分类表](gpgpu-07-irq-regs.md#哪些题只检查寄存器值)。沿用已有构建，按上文列举 17 条路径，用 `rg -n 'qpci_iomap|GPGPU_CTRL_RESET|GPGPU_REG_DISPATCH' tests/qtest/gpgpu-test.c` 对照各题断言。
- **实测与 Review**　按上文带 trace 的命令分别跑 03、05、07，均为 `ok 1`、`1..1`。偏移 `0x100` 在 BAR0 读回 1，在 BAR2 读回 `0x12345678`。07 的三次访问值为 7、7、0。04 仅回读 Grid XYZ 和 Block X，06 仅回读两个地址的低位及长度，12 只检查四项清零。未重编、重跑全组或验证 DMA 搬运、中断递送和 kernel 执行。
- **下一步**　回到 07，从两项挂起的 `011` 推演只确认 Kernel 时的 ACK 写入值与 STATUS 读回值。

## 2026-12-29 · 基础 QTest 与两道进阶题

- **范围与复核**　`main@176c54b`，设备源码 `07cfde7`。保留已有源码、文档修改和未跟踪笔记，仅更新本页和[测试 07 的进阶题对照](gpgpu-07-irq-regs.md#进阶实验和这-17-项有什么关系)。对照手册和路线图，执行 `rg -n 'qpci_io_.*GPGPU_REG_(IRQ_|DMA_|DISPATCH)' tests/qtest/gpgpu-test.c` 和 `sed -n '242,252p' hw/gpgpu/gpgpu.c`。
- **Review 与下一步**　17 项中有 5 处写 DISPATCH，没有写 DMA_CTRL 或 IRQ_ACK。两个完成回调仍为空。仅核对源码，未重跑 QTest 或验证 Guest 驱动。继续 07，推演驱动只确认 Kernel 时怎样保留 DMA 挂起位。

## 2026-12-29 · 对照开源实现规划进阶实验

- **范围**　`main@c918598`，开始时工作树和暂存区均干净。仅更新本页、[测试 07](gpgpu-07-irq-regs.md#从一次中断能知道几次搬运完成吗)、[设计原则](DECISIONS.md#d04--进阶实验按工业实现分层迭代)、[架构提案](ARCHITECTURE.md#从一次拷贝到并发提交提案)与路线图。主线仍是 RISC-V Linux，Vortex 列为可选方向。
- **复核与 Review**　运行 `rg -n 'GPGPU_(IRQ|MSIX)' hw/gpgpu/gpgpu.h`、`rg -n 'qpci_io_.*GPGPU_REG_(IRQ_|DMA_|DISPATCH)' tests/qtest/gpgpu-test.c` 和 `git diff --check`。核对 Nova 的挂起位、AMDGPU 的 Fence 处理和 Vortex 的模拟器接口。本题只读中断初值，多次完成共用一位是为后续队列推演的反例。未重跑 QTest、构建 SimX 或验证 Guest 驱动，未确定新 ABI。
- **提交与推送**　2026-12-29，按学习者要求将这五份文档提交到 `main` 并推送到 GitHub。推送前本地与远端均为 `c918598`，`git diff --check` 通过。推送后可用 `git rev-parse HEAD` 与 `git ls-remote origin refs/heads/main` 核对提交号。
- **下一步**　继续 07。请学习者从 `011` 推演只确认 Kernel 后的状态，并说明如何发现误清 DMA 位的问题。

## 2026-12-31 · 测试 08 的单测路径和读回值

- **范围与复现**　`main@591de36`，保留已有的 `hw/gpgpu/gpgpu.c` 修改（`c97cdb4`），只更新本页和[测试 08 笔记](gpgpu-08-simt-thread-id.md)。用现有构建运行上文的 `-l` 和笔记中的带 trace 单测。
- **实测与 Review**　X 读到 0，写 15 读回 15。Y 写 7 读回 0，原测试在第 362 行终止，未执行 Z 断言。独立读写确认 Y、Z 对调。未重新构建或运行全组。
- **下一步**　核对 Y、Z 的读写下标，修改后重新构建并复测。

## 2026-12-31 · 测试 10 的 Lane 越界写入

- **范围**　`main@591de36`。保留已有的进度修改、未跟踪的 08 笔记和学习者正在编辑的设备源码。只更新本页与[测试 10 笔记](gpgpu-10-simt-warp-lane.md)。
- **复现与实测**　执行 `make -f Makefile.camp build`、列举、带 trace 的单测和 `make -f Makefile.camp test-gpgpu`。设备源码 `201188c` 的 08–10 分别通过。编辑过程中一次构建停在尚未写完的 Thread Mask 读分支，后续构建成功。版本 `16bf584` 列出 17 项，10 的 Warp 3、Lane 17 均写后读回，TAP 为 `ok 1`、`1..1`，全组 11/17，64/100。
- **Review 与下一步**　独立 QTest 进程写 32 和 `0xffffffff` 都原样读回。Warp 保持 3，错误和中断状态保持 0。开源实现仅按源码对照。尚未实现或验证越界保留旧值，下一步由学习者完成判断，按[同一组边界值](gpgpu-10-simt-warp-lane.md#本地实测)复测。

## 2026-12-31 · 实际 Lane 编号与 BAR0 读回掩码

- **范围与复现**　`main@591de36`，保留已有进度、未跟踪的 08 和 10 笔记、学习者的设备修改 `5d0f5ff`，仅更新本页及[测试 10 笔记](gpgpu-10-simt-warp-lane.md#真实-gpu-上谁来写-lane-编号)。执行 `make -f Makefile.camp build`、上文列举、笔记中的单测和 `make -f Makefile.camp test-gpgpu`，另用 QTest 和 GDB 验证边界值。
- **实测与 Review**　列出 17 项，测试 10 通过，全组 11/17，64/100。写 32、33、63 分别读回 0、1、31。GDB 确认写 33 后内部仍为 33。`ERROR_STATUS` 的直接写入不符合写 1 清除规则。
- **下一步**　明确是否扩展 `INVALID_CMD`。越界保留旧值、上报错误和选择性清错均未实现或验证。真实 GPU 行为仅据公开文档核对。

## 2026-12-31 · 测试 10 的错误标志清除

- **范围与复现**　`main@591de36`，保留学习者源码 `58394bc`、已有进度和未跟踪的 08、10 笔记。只更新本页及[测试 10 笔记](gpgpu-10-simt-warp-lane.md#双错误复测)。执行 `make -f Makefile.camp build`、列举、10 单测、独立 GDB 复测和 `make -f Makefile.camp test-gpgpu`。
- **实测与 Review**　列出 17 项，10 通过，全组 11/17。GDB 注入错误状态 9，向 ERROR_STATUS 写 1 后读回 1，预期 8。Lane 仍为 17。未触发真实错误或验证中断。下一步由学习者实现按位清错后复测。

## 2026-12-31 · 测试 12 的软复位请求

- **范围与复核**　`main@591de36`，保留已有进度、未跟踪的 08、10 笔记及学习者的设备改动。仅更新本页和[测试 12 笔记](gpgpu-12-simt-reset.md)。按笔记执行构建，源码 `3f69332` 的条件仍在编辑，改用已有二进制列举 17 项并核对 03 和 12 的输入。
- **实测与 Review**　旧构建 03 通过，12 写 2 后 Thread X 仍为 123。直接调用现有设备复位函数会误清显存。未验证新代码、组合写入、显存保留或全组。下一步由学习者区分软复位和普通使能写入，再复测。

## 2026-12-31 · 测试 12 的 ENABLE 与 READY

- **范围与复现**　`main@591de36`，保留学习者代码和已有文档，仅更新本页和[测试 12 笔记](gpgpu-12-simt-reset.md#首版复测)。对源码 `4ec4b2b` 执行笔记中的构建、单测、独立 QTest 和 GDB 复测，以及 `make -f Makefile.camp test-gpgpu`。
- **实测与 Review**　列出 17 项。03 和 12 通过，全组 12/17，70/100。CTRL 写 0 未禁用，写 5 保留了 bit 2。写 2 或 3 均清 Thread X，未清 Lane、IRQ_ENABLE、Grid X 和 DMA_SIZE。显存标记保留。GDB 注入 BUSY 后未恢复 READY，未运行真实任务。
- **下一步**　先复核普通控制写入，从使能状态写 0，确保控制位清零且上下文保持。

## 2026-12-31 · 测试 12 的内核参数清零

`main@591de36`，保留已有代码和笔记。按要求仅在设备软复位中补齐 `gpu->kernel` 的清零，同步[本题笔记](gpgpu-12-simt-reset.md#内核参数清零)。源码 `5510637` 执行 `make -f Makefile.camp build`、03 和 12 单测、独立 QTest 与 GDB 复核、`make -f Makefile.camp test-gpgpu`。两项单测均通过，全组 12/17。内核参数均已清零，显存标记保留。两个地址和共享内存大小的初值由 GDB 设置，未运行 kernel。

## 2026-12-31 · 测试 12 的普通控制写入

`main@591de36`，保留学习者的设备修改及已有笔记，只补充本页和[测试 12 笔记](gpgpu-12-simt-reset.md#为什么可以省掉单独判零)。源码 `e496c64` 执行 `make -f Makefile.camp build`、03 和 12 单测、独立 QTest 读写及 `make -f Makefile.camp test-gpgpu`。两项通过，全组 12/17。写 0 可禁用，写 2、3 都触发复位。写 4 保留旧值。未改变分支，下一步对照低两位相同的输入推演如何覆盖旧值。

## 2026-12-31 · 测试 12 的掩码推导

`main@591de36`，保留已有改动，只补充本页和[学习者的解答](gpgpu-12-simt-reset.md#为什么可以省掉单独判零)。对照 `sed -n '162,172p' hw/gpgpu/gpgpu.c`，学习者说明了普通写入时提取 ENABLE 位即可同时处理使能和禁用。源码 `e496c64` 仍分开判断，未改代码或重跑测试。下一步在简化后复测连续写 1、0 和复位写 3。

## 2026-12-31 · 测试 13 的 DMA 依赖与执行入口

- **范围与复现**　`main@591de36`，保留学习者的设备改动 `763e768`、进度和未跟踪的 08、10、12 笔记。只更新本页和[测试 13 笔记](gpgpu-13-kernel-exec.md)。执行 `make -f Makefile.camp build`、列举、带 trace 的 13 单测、`make -f Makefile.camp test-gpgpu` 和独立 QTest/GDB 复核。
- **实测与 Review**　列出 17 项，全组 12/17。13 没有启动 DMA。READY 检查通过，第 583 行读到原值。入口改到 `0x200` 后，分发时 `kernel_addr` 仍为 0。尚未执行指令或验证完成通知与错误路径。
- **下一步**　先验证入口地址高低位的保存，再从 DISPATCH 追到首次取指。

## 2026-12-31 · 测试 13 的四个地址寄存器读分支

`main@591de36`，保留已有设备写分支及笔记，补齐 KERNEL_ADDR 和 KERNEL_ARGS 的 LO/HI 读取并更新[测试 13 笔记](gpgpu-13-kernel-exec.md#地址与参数读回复测)。源码 `daa69da` 执行 `make -f Makefile.camp build`、04、12、13 单测、独立 QTest 和 GDB 复测、`make -f Makefile.camp test-gpgpu`。四个寄存器 60 次读回全部正确，04、12 通过，13 仍在第 583 行失败，全组 12/17。下一步接通 DISPATCH 与执行核心。

## 2026-12-31 · 测试 13 的同步调用

`main@591de36`，保留学习者的设备和执行核心改动及已有笔记。只更新本页与[测试 13 笔记](gpgpu-13-kernel-exec.md#同步调用时谁在等)。执行 `make -f Makefile.camp build`、带日志和 trace 的 13 单测及 GDB 复核。写回调直接调用执行入口，返回后测试读一次状态。第 583 行输出断言仍失败。未重跑全组或验证异步执行。下一步跟踪首条指令的读取。

## 2026-12-31 · 测试 13 的返回码与设备状态

`main@591de36`，保留已有设备、执行核心和笔记改动，只更新本页与[测试 13 笔记](gpgpu-13-kernel-exec.md#执行函数的返回值能直接写进-global_status-吗)。设备 `9e8e730`，核心 `dc74340`。执行 `make -f Makefile.camp build` 和上文带 trace 的 13 单测，READY 为 1，第 583 行输出断言失败。GDB 在执行入口用 `return (int)-1` 模拟失败，状态仍为 1，错误详情仍为 0。当前调用忽略返回码，直接赋值也会破坏状态位。未验证真实执行错误，未重跑全组。下一步明确 DISPATCH 在调用前后如何维护 BUSY 和完成状态。

## 2026-12-31 · 测试 13 的同步执行草稿

基于 `main@591de36`，按学习者要求保存已有 SIMT 寄存器、软复位、内核分发草稿及笔记。设备 `a36556b`，核心 `e0b158c`。运行 `make -f Makefile.camp build`，编译器在 `gpgpu.c:250` 的空 `if()` 处报错。本版未运行 QTest。执行前的 INVALID_CMD 与执行中的故障需要分开处理，`ret` 尚未使用。下一步由学习者补齐分发条件，重新构建再复测。见[测试 13 笔记](gpgpu-13-kernel-exec.md#从-dispatch-到每个-lane-的-pc)。

下一条记录沿用日期、分支及改动范围、命令与实测、Review、未验证项、下一项任务的结构。
