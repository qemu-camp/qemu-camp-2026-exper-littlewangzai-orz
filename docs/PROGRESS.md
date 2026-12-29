# Mini CUDA 学习进度

**2026-12-27 · Phase 0 调查完成。下一题只做 `vram-size`。** 本机重新编译后，原始评分 **2/17，11/100**。其中 `global-ctrl` 被全 1 读数误判，17 项中仅 `device-id` 的目标行为已经证实。当前没有阻碍下一题的环境问题。

[协作规则](../AGENTS.md) · [阶段与验收](ROADMAP.md) · [架构与数据流](ARCHITECTURE.md) · [决策与提案](DECISIONS.md)

## 下一题 · 从 BAR0 查询显存容量

驱动分配显存前需要知道这块设备实际有多少字节。今天只接通两个只读寄存器，不改 BAR2、全局控制、DMA、测试和构建系统。

| 阅读顺序 | 要找的证据 |
|---|---|
| [gpgpu_test_vram_size](../tests/qtest/gpgpu-test.c#L153) 第 153–172 行 | 测试只映射 BAR0。找出两次读取的顺序、宽度、拼接前的类型转换和第 169 行断言。 |
| [gpgpu.h](../hw/gpgpu/gpgpu.h#L70) 第 60、74–75、242–258 行 | 分清默认值、寄存器偏移、实例字段 `vram_size` 和后端指针 `vram_ptr`。 |
| [gpgpu_properties](../hw/gpgpu/gpgpu.c#L224) 与 [gpgpu_realize](../hw/gpgpu/gpgpu.c#L137) 第 144–166 行 | 容量属性如何决定分配和 BAR2 大小？`memory_region_init_io` 的第四个实参是谁？ |
| [qpci_io_readl](../tests/qtest/libqos/pci.c#L425) → [gpgpu_ctrl_ops 与 gpgpu_ctrl_read](../hw/gpgpu/gpgpu.c#L25) 第 25–67 行 | 分清总线地址和区域内偏移。回调收到 `opaque`、`addr`、`size=4`，每次返回一个寄存器的值，设备状态应保持不变。 |

**先画出两个偏移与位段的对应关系，再亲手写。** 只在 `gpgpu_ctrl_read()` 中按 `GPGPU_REG_VRAM_SIZE_LO` 和 `GPGPU_REG_VRAM_SIZE_HI` 选择这个实例容量的相应部分。不要写死默认值，也不要读显存内容。思考在截断到 32 位后再取高位会丢失什么。

| 配置 | BAR0 + `0x000c` | BAR0 + `0x0010` | 合并后的字节数 |
|---|---|---|---|
| 默认 64 MiB | `0x04000000` | `0x00000000` | 67,108,864 |
| 独立复核 32 MiB | `0x02000000` | `0x00000000` | 33,554,432 |

**验收**　先让 `vram-size` 出现精确的 `ok`，再回归 `device-id`。确认两次读取都来自同一实例，能解释 64 位 BAR 与 32 位寄存器的区别，以及为什么此时 `vram-access` 可以仍然失败。若只改这两项读取且其他行为不变，评分预计为 3/17，仍含第 3 题假阳性。完成后先带 diff 和测试结果做 Review。

## 在仓库根目录复现

在 WSL2 Bash 中运行。已有 `build/config-host.mak` 时直接构建，首次配置空目录才需要 `make -f Makefile.camp configure`。

```bash
cd ~/qemu-camp-2026-exper-littlewangzai-orz
make -f Makefile.camp build
export QTEST_QEMU_BINARY=./build/qemu-system-riscv64
prefix=/riscv64/virt/generic-pcihost/pci-bus-generic/pci-bus/gpgpu/gpgpu-tests
./build/tests/qtest/qos-test -l | grep -F "$prefix/"
./build/tests/qtest/qos-test -p "$prefix/vram-size" --tap
./build/tests/qtest/qos-test -p "$prefix/device-id" --tap
make -f Makefile.camp test-gpgpu
```

- 先确认构建成功。`-l` 这里列出 17 项。只按 `/gpgpu/` 过滤还会多出通用 PCI `nop`。本机列表行带 `# ` 前缀，传给 `-p` 时只用以 `/riscv64/` 开头的路径。
- `1..0` 表示没有执行任何用例。单测应有 `ok 1` 和完整目标名。失败时看原始断言，必要时在单测命令前加 `QTEST_LOG=1`，观察 `read` / `write` 和下一行 `OK` 返回的原始字节序。
- [Makefile.camp 第 124–146 行](../Makefile.camp#L124) 逐项启动进程，隐藏 stderr，统计通过数并向下取整计分。即使单测失败，make 也可能返回 0。`build/gpgpu-result.log` 只存通过数，会被下一轮覆盖。

### 可选复核 · 独立配置 32 MiB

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

前两次读分别应得 `0x13371234`、`0x47505055`，用来确认 PCI 地址与 BAR0 映射正确。最后两次读才是容量。这里 `readl` 按数值显示，与日志里的字节串 `read` 有区别。当前两次都读出 `0xffffffff`。此探针可发现写死 64 MiB 的实现。两个小容量的高位都为 0，仍须在 Review 中核对高位来源，可用纸面值 `0x00000001_23456789` 推演，无需分配超大 VRAM。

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

下一条记录沿用日期、分支及改动范围、命令与实测、Review、未验证项、下一项任务的结构。
