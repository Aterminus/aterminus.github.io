# SkylineSystem documentation

This is the entry page for the 37 [SkylineSystem](../README.md) documents: architecture notes, design
ledgers, measurement reports and debugging write-ups. Every claim was checked against the sources under
`kernel/`, not written from the changelog — where a comment says `v3 FIX`, that area really did break
twice before.

**Start here:** [Documentation map](skylinesystem/README.md) ·
[Architecture and boot flow](skylinesystem/architecture.md) ·
[Goal status and verification ledger](skylinesystem/goal-status.md)

The internals read well in this order: `architecture` → `kernel-components` → `kernel-modules` →
`scheduler` → `memory`. Documents are in English and Chinese; titles are kept as written.

## Orientation (3)

| Document | Covers |
|---|---|
| [Documentation map](skylinesystem/README.md) | Every document, what it covers and which source tree it maps to. |
| [Architecture and boot flow](skylinesystem/architecture.md) | Layering, directory layout and the boot path from Limine to the first userspace ELF. |
| [内核组件构建说明（Build Guide）](skylinesystem/kernel-build.md) | 三条构建流水线：Tier 0 核心、40 个 component `.ko`、`modules.saf` 打包，以及新增组件的步骤。 |

## Kernel structure and modules (6)

| Document | Covers |
|---|---|
| [内核组件化重构](skylinesystem/kernel-components.md) | 组件模型与契约清单：宏内核如何拆成可按拓扑装载的组件，迁移走到哪一步。 |
| [内核模块机制（kmod）](skylinesystem/kernel-modules.md) | 私有契约型模块 ABI：manifest、ET_REL 装载、能力治理、事务化加载与热替换。 |
| [统一 DynModule 动态链接层](skylinesystem/kernel-dynlink.md) | Tier 1/2 合并为 kdll + `modules.saf`：注入、弹出、符号解析与可信组件路径。 |
| [实现文件迁入 .ko](skylinesystem/module-implementation-migration.md) | 把组件实现从内核镜像搬进独立 `.ko`：符号表、4K 对齐、驱动矩阵与验证。 |
| [动态链接（共享 lib）实施方案](skylinesystem/dynamic-linking-plan.md) | 共享库动态链接的实施方案与进度：加载器、重定位、符号可见性、分阶段落地。 |
| [客户端动态链接：当前卡点与下一步](skylinesystem/dynamic-clients-plan.md) | 为什么客户端不能用 `-pie`，以及把动态链接推进到用户态程序的下一步。 |

## Core subsystems (6)

| Document | Covers |
|---|---|
| [Scheduler: EEVDF placement](skylinesystem/scheduler.md) | EEVDF placement, AUTO/RIP/PMU progress feedback, wakeup preemption, timer and wakeup latency, stall counters. |
| [Memory subsystem](skylinesystem/memory.md) | Four-level paging and huge pages, CoW, the SLUB heap, per-CPU caches, batched TLB shootdown and W^X. |
| [内存占用优化（64 MiB）](skylinesystem/memory-optimization.md) | 把系统压进 64 MiB 的逐项记录：字体 30 MiB、页缓存、堆与栈的取舍。 |
| [SMP: multi-core boot](skylinesystem/smp.md) | AP bring-up, per-CPU data segments and GS base, XSave, and how SMAP/SMEP are enabled. |
| [System call ABI (not POSIX)](skylinesystem/syscall.md) | Slot layout, the fixed 0..31 contract and the return-value rules of the non-POSIX ABI. |
| [PMU: instructions retired](skylinesystem/pmu.md) | Instructions retired as a scheduler progress signal: CPUID decode, fixed counters, self-test and fallback. |

## Storage, network and devices (7)

| Document | Covers |
|---|---|
| [Filesystem stack](skylinesystem/filesystems.md) | VFS, SAF, lwext4 and FAT, and where the per-CPU file cache sits. |
| [File-cache semantics](skylinesystem/fc-semantics.md) | The file cache checked item by item: writeback, dirty pages, fsync, OOM reclaim and permissions. |
| [fc block-level cache design](skylinesystem/fc-block-cache-design.md) | Design notes and implementation log for the block-level cache (audit debt #5). |
| [Network: e1000 82574L + lwIP](skylinesystem/network.md) | The e1000 driver and lwIP port: DHCP, ping, multi-core TX, statistics and known boundaries. |
| [DPDK-lite data plane](skylinesystem/dpdk-lite.md) | Pushing the lwIP data plane toward polling, zero-copy and multi-queue, and what was left out. |
| [xHCI enumeration depth](skylinesystem/xhci-roadmap.md) | Hubs, HID descriptors and EP0 max packet size (audit C12). |
| [输入链路修复](skylinesystem/input-fixes.md) | 鼠标第 9 位符号位与 PS/2 键盘丢键：两个真实 bug 的定位与修复。 |

## Desktop and applications (6)

| Document | Covers |
|---|---|
| [GUI stack and the compositor](skylinesystem/gui.md) | CPU-parallel software compositor (N-1 workers), window and cursor layers, SDF corners and shadows, known flaws. |
| [桌面安装程序、Settings 与 Notepad](skylinesystem/desktop-features.md) | Installer、Settings / Lua 主题、Notepad 文件对话框，以及 64 MiB 低内存策略。 |
| [桌面 Lua 主题脚本](skylinesystem/lua-desktop.md) | 用 LuaJIT 画壁纸、改窗口样式：`wallpaper` framebuffer 变量、绘制方法与 Lua 5.1 语法坑。 |
| [PureDOOM port](skylinesystem/puredoom.md) | PureDOOM as a windowed client: malloc/file/clock hooks, the 2x blit, no audio or mouse. |
| [DOOM 极限压缩（DOOM_TINY）](skylinesystem/doom-extreme.md) | 帧缓冲别名、去掉 RGBA 副本、WAD 裁剪与 IMA-ADPCM，全部跑在 64 MiB 内。 |
| [DOS VM](skylinesystem/dosvm.md) | 单核可逆退出 IA-32e，在桌面窗口里运行 16 位程序。 |

## Stability and debugging (7)

| Document | Covers |
|---|---|
| [稳定性与性能实测](skylinesystem/stability-report.md) | 30 分钟长跑与压力测试的实测数据、产生方式，以及这些数字不能证明什么。 |
| [稳定性报告复核](skylinesystem/stability-audit.md) | 逐条复核稳定性报告：哪些结论站得住，哪些需要重测。 |
| [目标与验收台账](skylinesystem/goal-status.md) | 目标台账：三段式目标、生产清单与六项遗留债务。 |
| [卡死问题调试报告（2026-10-11）](skylinesystem/debug-hang-2026-10-11.md) | WSL + QEMU 下整机卡死的完整调试报告：现象、定位过程与根因。 |
| [kernel_pagemap vma_lock stall](skylinesystem/kernel-pagemap-lock-stall.md) | CPU 0 卡在 `sys_load` 的 `vma_lock`：地址解码、IRQ/抢占根因与 KpmIrqGuard 修复。 |
| [PMM OOM 与 TLB 超时](skylinesystem/oom-and-tlb-fix.md) | PMM OOM 与 TLB shootdown 超时，看起来是两个问题，实际是同一个根因。 |
| [启动卡死在 VMM 初始化](skylinesystem/pmm-boot-fix.md) | 启动卡死在 VMM 初始化：根因分析与修复。 |

## Release process (2)

| Document | Covers |
|---|---|
| [Release checklist](skylinesystem/release.md) | 构建 / 主机 / 冒烟 / 长跑门禁矩阵，全绿才打标签。 |
| [Commit message conventions](skylinesystem/commit.md) | 提交信息与版本约定：`v<year>.<month>.<n>`。 |

The [full documentation map](skylinesystem/README.md) adds the code each document maps to. All
documents are MIT licensed.
