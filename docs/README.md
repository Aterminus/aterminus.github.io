<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# SkylineSystem 文档

这里是 68 篇 [SkylineSystem](../README.md) 文档的入口：架构笔记、设计台账、实测报告和调试记录。每条结论都对着 `kernel/`、`boot/`、`tools/` 下的源码核过，不是照着 changelog 写的——注释里写着 `v3 FIX` 的地方，是真的坏过两次。

**从这里开始读：**[文档地图](skylinesystem/README.md) ·
[架构与启动流程](skylinesystem/architecture.md) ·
[目标状态与验收台账](skylinesystem/goal-status.md)

![Task View 悬停程序鸟瞰图](skylinesystem/taskview-02-hover.png)

想读内核内部，按这个顺序比较顺：`architecture` → `kernel-components` → `kernel-modules` → `scheduler` → `memory`。全部文档都用中文写。

安全机制、已知边界和漏洞上报流程单独放在 [安全状态与漏洞上报](SECURITY.md)。

## 入门（5）

| 文档 | 内容 |
|---|---|
| [文档地图](skylinesystem/README.md) | 每篇文档写什么、对应哪棵源码树。 |
| [架构与启动流程](skylinesystem/architecture.md) | 分层、目录结构，以及从 SkylineBoot 到第一个用户态 ELF 的启动路径。 |
| [SkylineBoot 引导器](skylinesystem/skylineboot.md) | BIOS/UEFI 两套引导链路、SBP v1 协议、`/boot/skyboot.cfg`、ISO/HDD 镜像布局与已知边界。 |
| [内核组件构建说明](skylinesystem/kernel-build.md) | 三条构建流水线：Tier 0 核心、40 个 component `.ko`、`modules.saf` 打包，以及新增组件的步骤。 |
| [CMake 构建入口与 menuconfig](skylinesystem/build-cmake-menuconfig.md) | 顶层 CMake 聚合目标、配置文件查找优先级、menuconfig schema 项与生成头文件链路、自测门禁与已知边界。 |

## 内核结构与模块（10）

| 文档 | 内容 |
|---|---|
| [内核组件化重构](skylinesystem/kernel-components.md) | 组件模型与契约清单：宏内核如何拆成可按拓扑装载的组件，迁移走到哪一步。 |
| [内核模块机制（kmod）](skylinesystem/kernel-modules.md) | 私有契约型模块 ABI：manifest、ET_REL 装载、能力治理、事务化加载与热替换。 |
| [统一 DynModule 动态链接层](skylinesystem/kernel-dynlink.md) | Tier 1/2 合并为 kdll + `modules.saf`：注入、弹出、符号解析与可信组件路径。 |
| [实现文件迁入 .ko](skylinesystem/module-implementation-migration.md) | 把组件实现从内核镜像搬进独立 `.ko`：符号表、4K 对齐、驱动矩阵与验证。 |
| [SSFL：内核之外的 Linux 系统调用兼容层](skylinesystem/ssfl-linux.md) | 独立仓库里的纯模块兼容层：在内核二维全局系统调用表的 eco=1 行整行注册 374 项入口，VFS 自动识别 ext4/FAT、真实文件元数据、管道、套接字环回、SysV IPC 与 POSIX 消息队列，355 个有效入口（完整 271、受限 44、简化 40），19 个废弃调用返回 `-ENOSYS`；清单审计与 140 处静态探针调用点通过，访客内核 QEMU 探针回归实跑 123 条断言全部通过（`PROBE_SUMMARY passed=123`、`PROBE_FAILED=0`、`PROBE_PASS`）。 |
| [动态链接（共享 lib）实施方案](skylinesystem/dynamic-linking-plan.md) | 共享库动态链接的实施方案与进度：加载器、重定位、符号可见性、分阶段落地。 |
| [客户端动态链接：当前卡点与下一步](skylinesystem/dynamic-clients-plan.md) | 为什么客户端不能用 `-pie`，以及把动态链接推进到用户态程序的下一步。 |
| [跨生态虚拟权限系统（vperm）](skylinesystem/vperm.md) | 48 位权限位布局、eco=0/eco=1 行策略、分派强制点、管理槽 34、预定义域掩码（`NATIVE_USER` 已剥离凭据变更位）与审计计数、统一安全审计环联动。 |
| [凭据（uid/gid）与文件权限](skylinesystem/uid-gid-vperm.md) | `kernel.cred.v1` 契约导入与回退、进程身份镜像、102..123 凭据调用规则、属主/属组/其他位 R/W/X 矩阵、chown 清 suid/sgid、与 vperm 的分工及已知边界。 |
| [多用户与安全模型增强](skylinesystem/multiuser-security.md) | exec 的 setuid/setgid 生效与 securebits、用户库加盐 SHA-256 与登录锁定、SkyExt4/SkyFAT 属主与权限强制执行、`sky_cap` 能力模型、`sec_audit` 审计环、`sys_kill` 跨 uid 校验、SSFL 同步、桌面登录/账户页与验证记录。 |

## 核心子系统（7）

| 文档 | 内容 |
|---|---|
| [调度器：EEVDF 放置、进度反馈与定时器/唤醒延迟](skylinesystem/scheduler.md) | EEVDF 放置、AUTO/RIP/PMU 三种进度反馈、唤醒抢占、定时器与唤醒延迟、停滞计数器。 |
| [内存子系统](skylinesystem/memory.md) | 四级分页与大页、CoW、SLUB 堆、per-CPU 缓存、批量 TLB shootdown 与 W^X。 |
| [自旋锁诊断](skylinesystem/lock-diagnostics.md) | trylock 成功路径持锁记录补齐、解锁时刻长持锁告警（约 100 ms、最多 6 条）、停滞转储的 AB-BA 锁序环标注；纯观测诊断，不改变锁语义。 |
| [内存占用优化（64 MiB）](skylinesystem/memory-optimization.md) | 把系统压进 64 MiB 的逐项记录：字体 30 MiB、页缓存、堆与栈的取舍。 |
| [SMP：多核启动与 per-CPU 状态](skylinesystem/smp.md) | AP 拉起、per-CPU 数据段与 GS 基址、XSave，以及 SMAP/SMEP 如何打开。 |
| [系统调用 ABI（不是 POSIX）](skylinesystem/syscall.md) | 槽位布局、固定 0..31 契约、生态切换槽 33 与权限管理槽 34，以及这套非 POSIX ABI 的返回值规则。 |
| [PMU：退休指令数](skylinesystem/pmu.md) | 把退休指令数当作调度器的进度信号：CPUID 解码、固定计数器、自检与回退。 |

## 架构移植（1）

| 文档 | 内容 |
|---|---|
| [aarch64 bring-up](skylinesystem/aarch64.md) | aarch64 通道的落地边界：PL011 串口与 framebuffer 探测、WSL 交叉编译与 QEMU 串口冒烟、ELF 直启启动链、地址布局、与 x86_64 的差异，以及未完成项清单。 |

## 存储、网络与设备（8）

| 文档 | 内容 |
|---|---|
| [文件系统栈](skylinesystem/filesystems.md) | VFS、SAF、原创 SkyExt4 与 SkyFAT，以及 per-CPU 文件缓存所在的位置。 |
| [文件缓存语义](skylinesystem/fc-semantics.md) | 逐项核对文件缓存实际实现了什么：回写、脏页、fsync、OOM 回收和权限。 |
| [文件缓存块级缓存设计](skylinesystem/fc-block-cache-design.md) | 块级缓存的设计说明与实现记录（审计债 #5）。 |
| [FC-NN：文件缓存的自适应策略网络](skylinesystem/fc-nn.md) | 频率头与预算头、Q7 定点推理、在线 logits 偏置学习，以及空闲页护栏。 |
| [网络：e1000 82574L + lwIP](skylinesystem/network.md) | e1000 驱动与 lwIP 移植：DHCP、ping、多核发送、统计信息和已知边界。 |
| [DPDK-lite 数据面](skylinesystem/dpdk-lite.md) | 把 lwIP 数据面往轮询、零拷贝、多队列推，以及最后没做的部分。 |
| [xHCI 枚举深度](skylinesystem/xhci-roadmap.md) | 集线器、HID 描述符与 EP0 最大包长（审计 C12）。 |
| [输入链路修复](skylinesystem/input-fixes.md) | 鼠标第 9 位符号位与 PS/2 键盘丢键：两个真实 bug 的定位与修复。 |

## 桌面与应用（8）

| 文档 | 内容 |
|---|---|
| [GUI 栈与合成器](skylinesystem/gui.md) | CPU 并行软件合成器（N-1 个工作线程）、窗口与光标图层、SDF 圆角与阴影、已知缺陷。 |
| [桌面安装程序、Settings 与 Notepad](skylinesystem/desktop-features.md) | 安装器、Settings / Lua 主题、Notepad 文件对话框，以及 64 MiB 低内存策略。 |
| [桌面 Lua 主题脚本](skylinesystem/lua-desktop.md) | 用 LuaJIT 画壁纸、改窗口样式：`wallpaper` framebuffer 变量、绘制方法与 Lua 5.1 语法坑。 |
| [PureDOOM 移植](skylinesystem/puredoom.md) | 把 PureDOOM 做成窗口客户端：malloc/文件/时钟钩子、2x 缩放拷贝，不做音频和鼠标。 |
| [DOOM 极限压缩（DOOM_TINY）](skylinesystem/doom-extreme.md) | 帧缓冲别名、去掉 RGBA 副本、WAD 裁剪与 IMA-ADPCM，全部跑在 64 MiB 内。 |
| [DOS 虚拟机](skylinesystem/dosvm.md) | 单核可逆退出 IA-32e，在桌面窗口里跑 16 位程序。 |
| [Linux 图形程序桌面窗口（skygui）](skylinesystem/skygui-linux-apps.md) | eco=1 Linux 程序经调用号 335 与原生桥槽 403 把 ARGB8888 内容挂进桌面 WM：协议、事件环、演示程序打包与冒烟门禁。 |
| [X11 / Wayland 协议兼容层](skylinesystem/x11-wayland.md) | 标准 AF_UNIX 套接字上的真实 X11 Core / Wayland wire 子集：服务端经 335 建窗合成，槽 402 tool_id 2..5 拉起两套栈，SCM_RIGHTS 共享 memfd 与已知边界。 |

## 稳定性与调试（8）

| 文档 | 内容 |
|---|---|
| [启动与性能：2026-12 提速轮次](skylinesystem/boot-speed-2026-12.md) | 启动耗时 24.8 s→约 2.3 s（中位 desktop_ready 2.266 s / total 2.288 s，guest 745–880 ms）、启动安静模式 `g_log_boot_quiet` 与 `klog_keep_sub` 白名单（含 Welcome 与门禁行）、串口日志 108 行/5.7 KB、ELF 只读镜像缓存、aarch64 CI 白名单修复与同轮改动导航。 |
| [稳定性与性能实测](skylinesystem/stability-report.md) | 30 分钟长跑与压力测试的实测数据、产生方式，以及这些数字不能证明什么。 |
| [稳定性报告复核](skylinesystem/stability-audit.md) | 逐条复核稳定性报告：哪些结论站得住，哪些要重测。 |
| [目标与验收台账](skylinesystem/goal-status.md) | 目标台账：三段式目标、生产清单与六项遗留债务。 |
| [卡死问题调试报告（2026-10-11）](skylinesystem/debug-hang-2026-10-11.md) | WSL + QEMU 下整机卡死的完整调试报告：现象、定位过程与根因。 |
| [kernel_pagemap vma_lock 停滞](skylinesystem/kernel-pagemap-lock-stall.md) | CPU 0 卡在 `sys_load` 的 `vma_lock`：地址解码、IRQ/抢占根因与 KpmIrqGuard 修复。 |
| [PMM OOM 与 TLB 超时](skylinesystem/oom-and-tlb-fix.md) | PMM OOM 和 TLB shootdown 超时，看着像两个问题，实为同一个根因。 |
| [启动卡死在 VMM 初始化](skylinesystem/pmm-boot-fix.md) | 启动卡死在 VMM 初始化：根因分析与修复。 |

## 发布与许可（3）

| 文档 | 内容 |
|---|---|
| [发布检查清单](skylinesystem/release.md) | 构建 / 主机 / 冒烟 / 长跑门禁矩阵，全绿才打标签。 |
| [提交信息约定](skylinesystem/commit.md) | 提交信息与版本约定：`v<year>.<month>.<n>`。 |
| [许可证总览](skylinesystem/license.md) | 内核链接例外、第三方许可边界、SPDX 检查与构建验证。 |

## 项目总览与目录手册（16）

| 文档 | 内容 |
|---|---|
| [项目总览](skylinesystem/overview.md) | SkylineSystem 项目总览（原主仓库根 README 全文）：两层内核架构、目录结构、核心特性、快速开始、测试门禁、许可与致谢。 |
| [项目简介（抖音发布版）](skylinesystem/douyin-release.md) | 2026-11-22 仓库快照的长文简介：总体布局、各子系统、规模与权衡、演进、限制与上手路径。 |
| [boot/ 目录说明](skylinesystem/boot.md) | SkylineBoot 引导器目录说明：固件与协议矩阵、文件布局、`/boot/skyboot.cfg`、SBP v1 交接。 |
| [kernel/modules 模块树](skylinesystem/kernel-modules-tree.md) | 内核组件模块树：目录结构、组件归属、MCR 编译规则与构建命令。 |
| [freestanding C++ 标准库](skylinesystem/stdcpp.md) | `lib/include/stdcpp/` 的真实状态、设计约束与关键语义实现。 |
| [programs/ 用户态程序](skylinesystem/programs.md) | 用户态程序目录与各自职责。 |
| [menuconfig 配置工具](skylinesystem/menuconfig.md) | 终端配置界面：文件、交互与生成的配置头文件。 |
| [SAF 归档格式与规范](skylinesystem/saf-format.md) | SAF 只读归档格式概述与节点规范。 |
| [ablib 基础库](skylinesystem/ablib.md) | 内核与用户态共用的基础库及其子目录。 |
| [x86mem 移植说明](skylinesystem/x86mem.md) | x86mem 移植副本的许可记录。 |
| [TTF 按需加载器宿主验证](skylinesystem/ttf-ondemand.md) | 三个字体加载器的逐字节对比验证。 |
| [SSFL 仓库说明](skylinesystem/ssfl-repo.md) | SSFL 独立仓库的目录、构建与审计、实现内容、真实 Linux GCC、已知边界与验证。 |
| [tests/ 宿主测试](skylinesystem/tests.md) | 宿主测试套件总览：混沌、压力、回归与门禁入口。 |
| [tests/kmod](skylinesystem/tests-kmod.md) | kmod 子系统宿主测试门禁：正确性、负向、fuzz 与 ASAN。 |
| [tests/memops](skylinesystem/tests-memops.md) | x86mem 宿主测试与吞吐基准。 |
| [tests/stdcpp](skylinesystem/tests-stdcpp.md) | STL 独立测试工程（刻意不接入自动门禁）。 |

## 桌面主线审计与冒烟（3）

| 文档 | 内容 |
|---|---|
| [桌面外壳改造冒烟门禁](skylinesystem/desktop-shell-rework-smoke.md) | `desktop_shell_rework_smoke.ps1` 说明：A/B/C 三条工作流、登录门禁、参数、串口标记正则、坐标基准与退出码。 |
| [光标线程 / 输入延迟链路只读审计](skylinesystem/desktop-input-audit.md) | PS/2 鼠标 → 主线程采样发布 → 光标线程贴图全链路的延迟来源、瓶颈与修改建议。 |
| [桌面主线只读性能审计](skylinesystem/desktop-perf-audit.md) | 桌面主线实测证据、瓶颈清单（收益 / 风险 / 改动量排序）与修改建议。 |

[完整文档地图](skylinesystem/README.md) 还列出了每篇文档对应的源码。所有文档均为 MIT 许可。