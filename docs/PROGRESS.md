# Mini CUDA 学习进度

**2026-12-29 · 测试 04 `dispatch-regs` 通过，Grid 和 Block 六个维度已独立复核** · [本题的问题、Review 与复现](gpgpu-04-dispatch-regs.md)

本树构建成功，原始评分 **4/17，23/100**。原测试只读回四项。补测了 Block Y/Z、改写后其余五项是否保持不变，以及内部数组的顺序。软复位和窄写仍会影响维度，代码地址寄存器及 DISPATCH 处理尚未接通。

[协作规则](../AGENTS.md) · [阶段与验收](ROADMAP.md) · [架构与数据流](ARCHITECTURE.md) · [决策与提案](DECISIONS.md)

## 当前题 · 如果 Block Y 写到了 Grid Y，原测试能发现吗？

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
- **下一步**　请学习者用自己的话说明 `addr` 与 `size` 分别决定哪些字节会被覆盖。

下一条记录沿用日期、分支及改动范围、命令与实测、Review、未验证项、下一项任务的结构。
