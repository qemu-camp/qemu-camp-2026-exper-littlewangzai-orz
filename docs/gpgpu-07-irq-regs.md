# 测试 07 · 打开中断通知后，为什么状态还是 0？

2026-12-29 · QEMU Camp 2026 · `irq-regs` 通过 · [回到进度](PROGRESS.md)

## 我的问题

第 7 个测试在测什么？

### 我的解答

只打开 DMA 完成通知时，`IRQ_ENABLE` 的低三位是 `010`。我还不清楚产生中断时硬件怎么设置 `IRQ_STATUS`。

## 陪练讲解

第 6 题只填了 DMA 的地址和长度。第 7 题单独配置中断通知。以 DMA 为例，允许设备在搬完后通知 CPU，并不会启动搬运，也不会凭空产生一次完成事件。

[实验手册](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-exper-manual/)把这两项归在实验六。[第 7 个 QTest](../tests/qtest/gpgpu-test.c#L314) 映射 BAR0 后，每次访问 4 字节。

| 顺序 | 操作 | 要核对的行为 |
|---|---|---|
| 1 | 写 `IRQ_ENABLE`（`0x0200`） | `0x7` 的低三位都是 1，依次允许内核完成、DMA 完成和错误通知。 |
| 2 | 读 `IRQ_ENABLE` | 应读回刚才的配置 `0x7`。 |
| 3 | 读 `IRQ_STATUS`（`0x0204`） | 复位后没有事件挂起，应读到 0。 |

[硬件手册 §7](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/)规定 `IRQ_STATUS` 只读。需要确认并清除挂起位时，驱动向 `IRQ_ACK` 的对应位写 1。本题没有写 ACK，也没有检查 CPU 能否收到中断。

## 代码观察与提示

[位定义](../hw/gpgpu/gpgpu.h#L145)和 [GPGPUState](../hw/gpgpu/gpgpu.h#L266) 可以一起读。[设备复位](../hw/gpgpu/gpgpu.c#L328)时，`irq_enable` 和 `irq_status` 都清零。`qpci_io_writel` 经 BAR0 进入 [gpgpu_ctrl_write](../hw/gpgpu/gpgpu.c#L108)，两次 `qpci_io_readl` 都会进入 [gpgpu_ctrl_read](../hw/gpgpu/gpgpu.c#L28)。

草稿 `660a73d` 中已有保存使能值的写分支，随后学习者在[读回调](../hw/gpgpu/gpgpu.c#L96)中分别取两个字段。`07cfde7` 已修正编辑中出现的全角标点。

## 实测与 Review

在仓库根目录先用旧构建执行单测，学习者补齐读分支后再执行以下完整命令。

```bash
make -f Makefile.camp build
export QTEST_QEMU_BINARY=./build/qemu-system-riscv64
prefix=/riscv64/virt/generic-pcihost/pci-bus-generic/pci-bus/gpgpu/gpgpu-tests
QTEST_LOG=1 QTEST_TRACE='memory_region_ops_*' ./build/tests/qtest/qos-test -p "$prefix/irq-regs" --tap -k
make -f Makefile.camp test-gpgpu
```

**旧构建**　trace 显示 `gpgpu-ctrl` 在 `0x40000200` 收到 4 字节写入 `0x7`，随后同地址读回全 1。QTest 在[第 327 行](../tests/qtest/gpgpu-test.c#L327)得到 `0xffffffff`，断言失败。这个值符合读回调未命中时的默认值。没有出现 `0x40000204` 的读请求，不能据此判断状态值。

**设备源码 `07cfde7`**　同一条测试路径出现三次 4 字节访问，向 `0x40000200` 写 7、读回 7，再从 `0x40000204` 读到 0。单测 `ok 1`、`1..1`，全组 7/17，41/100。

**独立复核**　按[进度页的独立进程命令](PROGRESS.md#独立复核-32-mib-与-4-gib)启动 QEMU，省略 `,vram_size=33554432`，执行前四条指令确认设备。先用 `readl 0x40000200` 和 `readl 0x40000204` 读初值，再依次用 `writel 0x40000200 5`、`writel 0x40000200 2`、`writel 0x40000200 0` 改写，每次重复两条读指令。使能值依次为 0、5、2、0，状态始终为 0。由 5 改成 2 可以发现错误地保留旧位的问题。

原题及补测范围内未发现读写问题。事件置位、ACK 清除、并发时序和中断递送尚未验证。

## 谁给 IRQ_STATUS 置位？

**我的问题**　产生中断时，硬件怎么设置 `IRQ_STATUS`？

**陪练讲解**　[硬件手册 §7、§9](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/)中的只读权限约束驱动经 BAR0 发起的访问。设备内部能改变自己的状态。手册 §7.2 的位定义在两个寄存器中共用。看 bit 1 时，`IRQ_ENABLE` 表示允许 DMA 完成通知，`IRQ_STATUS` 表示有 DMA 完成中断尚未确认。C 代码中可用 [GPGPU_IRQ_DMA_DONE](../hw/gpgpu/gpgpu.h#L147) 表达这一位，裸写 `010` 会被 C 当成八进制的 8。

假设只有这一次 DMA，已设置 `DMA_CTRL.IRQ_EN` 并启动传输，没有其他中断。下表按规格推演，只列低三位。

| 动作 | IRQ_ENABLE | IRQ_STATUS |
|---|---|---|
| 驱动仅开启 DMA 完成通知，等待完成 | `010` | `000` |
| 设备产生 DMA 完成中断，将 bit 1 置为 1 | `010` | `010` |
| 驱动读 STATUS 查明原因 | `010` | `010` |
| 驱动处理完，向 ACK 写 `0x2`，设备清掉 bit 1 | `010` | `000` |

**代码观察**　[复位](../hw/gpgpu/gpgpu.c#L329)把状态清零，[读回调](../hw/gpgpu/gpgpu.c#L99)只取出当前值。QEMU 用 [gpgpu_dma_complete](../hw/gpgpu/gpgpu.c#L243) 模拟设备的完成处理。这个函数还是空的，写回调也没有 ACK 分支。第 7 题没启动 DMA，测不到后面三行。

**独立实测**　沿用上面的独立 QEMU 进程启动方式，完成 BAR0 映射后发送以下命令。最后一次写是专门试探只读寄存器的行为。当前构建中，QTest 回复写请求成功，状态值没有改变。

```text
writel 0x40000200 0x2
readl 0x40000200
readl 0x40000204
writel 0x40000204 0x2
readl 0x40000204
readl 0x40000200
```

四次读依次得到 2、0、0、2。未触发 DMA 完成，未验证非零挂起位的清除。

## 陪练追问

假设 DMA 完成中断已经挂起，驱动连续读两次 `IRQ_STATUS`，没有写 ACK，也没有新的事件或复位。第二次应该读到什么？为什么？

## 两个完成事件都用 MSI-X，谁优先？

**我的问题**　Kernel 完成后还没确认，DMA 又完成了。手册写了 `MSI-X > MSI > Legacy INTx`，两个事件好像都用 MSI-X，这时怎么判断？

**陪练讲解**　[硬件手册 §7](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/)把两种信息列在一起。`IRQ_STATUS` 每一位记录一种待确认的原因。递送方式的优先顺序说明设备优先采用哪种方式通知 CPU。启用 MSI-X 时，[Kernel 和 DMA 分别使用表项 0 和 1](../hw/gpgpu/gpgpu.h#L174)。

假设两项通知都开启、两次完成中断都已产生。对照[中断位定义](../hw/gpgpu/gpgpu.h#L145)，按规格推演低三位。

| 动作 | IRQ_STATUS | 尚未确认 |
|---|---|---|
| Kernel 完成 | `001` | Kernel |
| DMA 完成，之前没有 ACK | `011` | Kernel 和 DMA |
| 假设驱动先处理 DMA，向 IRQ_ACK 写 `0x2` | `001` | Kernel |

**如果要判断 CPU 先收到哪一个**　要看消息到达时间和中断路由。[QEMU 的 MSI-X 代码](../hw/pci/msix.c#L37)按表项编号查出消息地址和数据。以[本题机器配置](../tests/qtest/libqos/riscv-virt-machine.c#L131)为例，如果两条消息在同一份 [RISC-V IMSIC 中断文件](https://docs.riscv.org/reference/aia/v1.0/IMSIC.html)中都已挂起、使能且满足阈值，[控制器优先选中断 ID 较小的那一项](../hw/intc/riscv_imsic.c#L49)。仅凭设备的表项编号 0、1 无法推出对应的中断 ID 或处理顺序。

**验证边界**　[两个完成回调](../hw/gpgpu/gpgpu.c#L243)仍为空。[第 7 题](../tests/qtest/gpgpu-test.c#L324)只读初始状态，未触发双中断或验证递送顺序。

**陪练追问**　从 `011` 出发，如果只确认 Kernel，哪一位应留下？能从剩下的位推断两个事件发生的先后吗？

### 如何保留已经挂起的 Kernel 位？

**陪练追问**　原来的状态是二进制 `001`，DMA 完成时怎样保留原来的位并置上 DMA 位？

**我的解答**　或上 `010`。

**陪练补充**　按位或得到 `001 | 010 = 011`（二进制）。第 6 题改写地址时需要替换旧值，这里要保留尚未确认的事件。C 里用 [GPGPU_IRQ_DMA_DONE](../hw/gpgpu/gpgpu.h#L147) 表达 DMA 位。它已是掩码，和 MSI-X 的表项下标 1 用途不同。

**独立复核**　在仓库根目录运行下列检查，三条 C 静态断言均通过。第二条说明同一位重复置位后仍为 1，无法据此统计完成次数。

```bash
{ sed -n '146,147p' hw/gpgpu/gpgpu.h; cat <<'EOF'
_Static_assert((GPGPU_IRQ_KERNEL_DONE | GPGPU_IRQ_DMA_DONE) == 3, "pending");
_Static_assert((3 | GPGPU_IRQ_DMA_DONE) == 3, "repeat");
_Static_assert(010 == 8, "octal");
EOF
} | cc -std=c11 -x c -fsyntax-only -
```

## 哪些题只检查寄存器值？

**我的问题**　17 项里哪些是寄存器读写，哪些有点例外？

**陪练讲解**　先看 `qpci_iomap` 选了哪个 BAR，再看最后的断言检查什么。按[原始 QTest 的注册顺序](../tests/qtest/gpgpu-test.c#L990)编号，[实验手册](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-exper-manual/)中的 10 组实验可以这样分。

| 手册实验 | QTest | 测试实际检查的内容 |
|---|---|---|
| 一、二 | [01–02](../tests/qtest/gpgpu-test.c#L128) | 只读 BAR0。查 ID、版本、显存容量。02 读高低两半，没访问显存里的数据。 |
| 三、四、六 | [03–04](../tests/qtest/gpgpu-test.c#L178)、[06–07](../tests/qtest/gpgpu-test.c#L276) | BAR0 配置和状态。03 查 READY 和 ENABLE，04 配 Grid/Block，06 配 DMA 地址和长度，07 配 IRQ_ENABLE 并读初始 IRQ_STATUS。没有提交 kernel、启动 DMA 或验证中断递送。 |
| 七（前四项） | [08–11](../tests/qtest/gpgpu-test.c#L340) | 通过 BAR0 直接读写 Thread ID、Block ID、Warp/Lane ID 和 Thread Mask。测试自己写入这些值，无需运行线程。 |
| 五 | [05](../tests/qtest/gpgpu-test.c#L243) | BAR2 显存读写。三处偏移都要保留各自的数据。 |
| 七（最后一项） | [12](../tests/qtest/gpgpu-test.c#L476) | 仍只访问 BAR0。向 GLOBAL_CTRL 写 RESET 后，读另四项，检查 Thread X、Block X、Warp ID 和 Mask 是否归零。 |
| 八、九、十 | [13–17](../tests/qtest/gpgpu-test.c#L538) | 通过 BAR2 上传程序，写 BAR0 的 DISPATCH 触发执行，随即查 READY 和 BAR2 输出。13 测整数，14 测浮点，15–17 测低精度转换及饱和。 |

**实测对照**　按[进度页的 trace 命令](PROGRESS.md#在仓库根目录复现)分别跑 03、05、07。两次独立运行中，03 的 `BAR0 + 0x100` 在 `gpgpu-ctrl` 读回 1，05 的 `BAR2 + 0x100` 在 `gpgpu-vram` 读回 `0x12345678`。同样的偏移经[不同的 BAR 映射](../hw/gpgpu/gpgpu.c#L268)进入不同回调。07 在 `gpgpu-ctrl` 写 7、读回 7，再读到 0。

**Review**　[硬件手册 §6.5](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-datasheet/)还要求软复位保留显存，12 没检查这一点。当前 [GLOBAL_CTRL 写分支](../hw/gpgpu/gpgpu.c#L116)只保存数值，[机器复位](../hw/gpgpu/gpgpu.c#L321)则会清显存。03 通过也不能证明 12 的复位行为正确。

## 进阶实验和这 17 项有什么关系？

**我的问题**　我记得还有进阶题，它和现在做的基础实验有什么关系？

**陪练讲解**　[实验手册](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-exper-manual/#_5)列了两道开放题，均不计入基础 100 分。两道题都沿用基础阶段搭建的虚拟 PCI 设备。

- [进阶一](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-exper-manual/#cuda-gpgpu)要让应用通过自己的库和驱动使用这块 GPU。[第 13 题](../tests/qtest/gpgpu-test.c#L550)里 QTest 直接上传程序、配置维度、写 DISPATCH、读结果。按[本仓库的 Linux 路线](ROADMAP.md#phase-2--risc-v-linux-guest-的-pci-驱动)，应用调用 `libgpgpu`，用户态库准备程序和参数，Guest 内核驱动操作 BAR、管理 DMA 和中断。最后用向量加法、矩阵乘法和 ReLU 验证数据往返与计算结果。
- [进阶二](https://qemu.gevico.online/exercise/2026/stage2/gpu/gpu-exper-manual/#vortex-simx-qemu-ai)建议保留 PCI、BAR 和 DMA，用 Vortex `simx` 接替 [gpgpu_core.c](../hw/gpgpu/gpgpu_core.c#L31) 的执行工作，再适配驱动和 OpenCL 软件栈。当前路线选了进阶一。

**以 06、07 为例**　[原测试](../tests/qtest/gpgpu-test.c#L286)只配地址、长度和中断使能，再检查读回值。设想应用通过 `gpgpuMemcpy` 上传向量，驱动还要启动 DMA，设备要把数据从 Guest RAM 搬到 VRAM。启用完成中断时，设备置位、通知驱动，驱动读取原因并写 ACK。若设备只保存配置，回读仍能通过，向量却没有传过去。详见[目标时序](ARCHITECTURE.md#一次-h2d-dma-的目标时序)。当前[完成回调](../hw/gpgpu/gpgpu.c#L243)仍为空，这条链路尚未验证。

## 从一次中断能知道几次搬运完成吗？

**我的问题**　Vortex 是什么？进阶实验第一遍能否先做简单功能，保留 AMD、NVIDIA 或 Nova 等开源实现的设计思路，之后再迭代？

**陪练讲解**　[架构笔记](ARCHITECTURE.md#进阶二的可选后端提案)介绍了 Vortex 的执行模型。这里用第 07 题看驱动如何演进。首版假设驱动一次只允许一笔 DMA 在途，已排除复位前的旧通知。收到中断后，驱动可以核对设备状态和手头这笔请求。

假设以后支持排队，A 和 B 两次 DMA 都在驱动写 ACK 前完成。DMA_DONE 是一位，连续置位两次仍是 1。驱动只读这一位，无法分清只完成了 A，还是两笔都完成了。

- 看 [Linux Nova 的中断处理](https://github.com/torvalds/linux/blob/ec4bfec84a86f7dc056c3d44d7bf27e394e2c2d7/drivers/gpu/nova-core/irq/interrupt_tree.rs#L510-L535)。驱动先拿到挂起位快照，可以选择要清的位。这里借鉴读状态、按位确认的顺序。Nova 操作 GIN 寄存器，本题用独立的 IRQ_STATUS 和 IRQ_ACK。
- 看 [AMDGPU 的队列中断入口](https://github.com/torvalds/linux/blob/ec4bfec84a86f7dc056c3d44d7bf27e394e2c2d7/drivers/gpu/drm/amd/amdgpu/amdgpu_userq.c#L210-L233)，再追到 [Fence 处理](https://github.com/torvalds/linux/blob/ec4bfec84a86f7dc056c3d44d7bf27e394e2c2d7/drivers/gpu/drm/amd/amdgpu/amdgpu_userq_fence.c#L147-L179)。驱动读取队列写回的完成值，逐个比较等待项的序号，一次可以通知多个等待者。这里的 Fence 表示某项工作结束时会触发的同步对象。

**验证边界**　这是为未来队列推演的反例。原测试没有启动 DMA，当前设备也没有上述队列完成记录。[分轮实现建议](ROADMAP.md#如何分轮实现)保留了单请求和多请求各自的验收方法。
