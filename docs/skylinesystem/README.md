<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# SkylineSystem 文档

项目是什么、怎么编、怎么跑见[项目总览](./overview.md)（原主仓库根 README 全文），抖音发布版长文见[项目简介（抖音发布版）](./douyin-release.md)。这个目录往下钻一层：内部是怎么搭起来的，以及为什么这么搭；目录手册、测试说明与桌面主线审计见[文档索引](../README.md)。

这里的每条结论都对过 `kernel/`、`boot/` 和 `tools/` 下的源码，不是抄来的文案。注释里写着 `v3 FIX` 的地方，是真的坏过一次，修到第三回才对。

最近一轮（2026-12 / 2027-01）的启动提速、安静模式、ELF 只读镜像缓存、自旋锁诊断与桌面 Task View hover 改造见 [boot-speed-2026-12.md](./boot-speed-2026-12.md)、[lock-diagnostics.md](./lock-diagnostics.md) 与 [desktop-features.md](./desktop-features.md) §18.5–18.6。

![Task View 悬停程序鸟瞰图](./taskview-02-hover.png)

## 文档地图

| 文档 | 内容 | 对应源码 |
|---|---|---|
| [architecture.md](./architecture.md) | 分层、目录结构，从 SkylineBoot 到第一个 ELF 的启动顺序 | `boot/`、`kernel/src/arch/x86_64/init.cpp` |
| [boot-speed-2026-12.md](./boot-speed-2026-12.md) | 2026-12 启动提速轮次实测台账：24.8 s→约 2.3 s（中位 desktop_ready 2.266 s / total 2.288 s，guest 745–880 ms）、启动安静模式 `g_log_boot_quiet` 与 `klog_keep_sub` 白名单（含 Welcome 行与门禁行）、串口日志 108 行 / 5.7 KB、ELF 只读镜像缓存、aarch64 CI 白名单修复、运行截图与同轮改动导航 | `kernel/src/klib/kprintf.cpp`、`kernel/src/elf/elf_image.cpp`、`programs/desktop/loader.cpp`、`programs/desktop/main.cpp` |
| [skylineboot.md](./skylineboot.md) | SkylineBoot 引导器：BIOS stage1/stage2 与 UEFI `BOOTX64.EFI`、SBP v1 协议、Multiboot1/2、配置与镜像构建、验证矩阵与已知边界 | `boot/`、`kernel/include/boot/skyboot.h`、`tools/mkfat.c`、`tools/mkbootdisk.c` |
| [kernel-pagemap-lock-stall.md](./kernel-pagemap-lock-stall.md) | **回归修复**：CPU 0 卡在 sys_load 的 kernel_pagemap->vma_lock；地址解码、IRQ/抢占根因、KpmIrqGuard 修复与 churn/smoke/DOSVM 验证 | `kernel/src/arch/x86_64/vmm/vmm.cpp` |
| [module-implementation-migration.md](./module-implementation-migration.md) | **实现文件 → .ko**：MCR manifest、跨 `.ko` 符号表、provider 优先的分级装载、4K 对齐、搬走的驱动/输入矩阵、验证 | `kernel/modules/mcr/`、`kernel/Makefile`、`governance.cpp` |
| [kernel-dynlink.md](./kernel-dynlink.md) | **统一 DynModule + modules.saf**：Tier 1/Tier 2 合并，40 个组件 `.ko` + 18 个 demo `.ko` 打进一个 SAF，DLL 式注入/弹出/解析（`kernel.dynlink.v1`）、可信组件路径、`kernel.component.v1` 导出、dosvm `.ko`、兼容性与验证 | `kernel/include/kmod/kdll.h`、`kernel/src/arch/x86_64/kmod/kdll.cpp`、`saf.cpp`、`kernel/Makefile`（构建期生成 `.kout` 导出表） |
| [kernel-modules.md](./kernel-modules.md) | Tier 0 私有契约模块 ABI（`kmod`）：`.in`/`.out`/manifest、ET_REL 装载器、拓扑图、能力治理、事务化加载与回滚、热替换（quiesce/epoch/watchdog）、syscall 边界、座位（seat）、Tier 0 共享服务（klib/sync/algo 直接符号加版本化 ops 契约） | `kernel/src/arch/x86_64/kmod/`、`kernel/include/kmod/` |
| [kernel-components.md](./kernel-components.md) | 组件化台账：Tier 0 + 组件 `.ko` 模型（`KCOMPONENT_*` → `.kmod_manifest`/`.in`/`.out`）、modules.saf 加载、按拓扑的启动映射、组件与契约清单、迁移状态、剩余路线图 | `kernel/modules/x86_64/components/`、`kernel/include/kmod/kmod_component.h` |
| [ssfl-linux.md](./ssfl-linux.md) | SSFL 纯模块 Linux 系统调用兼容层：二维全局系统调用表（eco=1 整行注册 374 项、512 槽）、固定槽不动、VFS 自动识别 SkyExt4/SkyFAT、真实元数据 `stat`/`statx`、管道、`fork`/`execve`、虚拟文件地址层（`/mp`、`/tmp`、`/dev`、`/proc/self`）、套接字环回、SysV IPC、POSIX 消息队列、355 个有效入口（完整 271/受限 44/简化 40，废弃 19）、清单审计与宿主静态探针通过；访客内核 QEMU 探针回归实跑 123 条断言全部通过（`PROBE_SUMMARY passed=123`、`PROBE_FAILED=0`、`PROBE_PASS`） | `SSFL/`（独立 MIT 仓库） |
| [kernel-build.md](./kernel-build.md) | 构建流水线：Tier 0 + 共享实现库、40 个组件 `.ko`（`KMOD_COMPONENT_AS_KO`）、18 个 demo `.ko`、modules.saf 打包、`kernel.component.v1` 导出、ISO 布局、新增组件步骤、验证门禁 | `Makefile`、`kernel/Makefile`、`tools/make_modules_saf.c`、`kernel/include/kmod/` |
| [build-cmake-menuconfig.md](./build-cmake-menuconfig.md) | CMake 单一构建入口：聚合目标、配置文件查找优先级、menuconfig 工具与 schema 项、生成头文件链路、自测门禁与已知边界 | `CMakeLists.txt`、`cmake/SkyConfig.cmake`、`tools/menuconfig/menuconfig.cpp`、`config/schema.txt` |
| [aarch64.md](./aarch64.md) | aarch64 bring-up：已落地的 PL011 串口与 framebuffer 探测、WSL 交叉编译与 QEMU `-M virt` 串口冒烟、ELF 直启启动链与地址布局、与 x86_64 的差异、未完成项清单 | `kernel/src/arch/aarch64/`、`cmake/toolchain-aarch64.cmake`、`res/scripts/build-aarch64.sh`、`res/scripts/qemu-aarch64-smoke.sh` |
| [uid-gid-vperm.md](./uid-gid-vperm.md) | 凭据与文件权限：`kernel.cred.v1` 契约导入与回退、进程身份镜像、102..123 凭据调用规则、属主/属组/其他位 R/W/X 矩阵、chmod/chown（`-1` 不变与清 suid/sgid）与父目录门禁、userdb/会话口径、真实源码宿主测试（96 项）与已知边界 | `SSFL/module/ssfl_core.cpp`、`ssfl_misc.cpp`、`ssfl_vfs.cpp`、`ssfl_fileops.cpp`、`tests/uidgid/` |
| [multiuser-security.md](./multiuser-security.md) | 多用户与安全模型增强：`SkyCredApplyExec` 与 securebits、用户库加盐 SHA-256 与登录锁定、SkyExt4/SkyFAT 属主与权限强制执行、`sky_cap` 能力模型、`sec_audit` 64 条审计环、vperm 收紧与 `sys_kill` 跨 uid 校验、SSFL 同步、桌面登录/锁屏/账户页与验证记录 | `kernel/src/arch/x86_64/security/`、`kernel/include/security/{sky_cap.h,sec_audit.h}`、`kernel/modules/x86_64/syscall/`、`programs/{desktop,settings}/` |
| [lua-desktop.md](./lua-desktop.md) | LuaJIT 2.1（`lib/bin/luajit.so`）上的桌面 Lua 主题脚本：`wallpaper` framebuffer 变量（addr/width/height/pitch 及绘制方法）、`sky.set_window_style`、`sky.set_dialog_style` 对话框皮肤、`sky.set_desktop_policy` 外壳策略（Windows/macOS 预设、主栏/程序坞/控制键/强调色）、Lua 5.1 语法注意点（`bit.*`）、freestanding 构建参数、libc 增补、QEMU 截图/串口门禁 | `lib/luajit/`、`programs/desktop/lua_glue.cpp`、`programs/desktop/sky_policy.{h,cpp}`、`programs/desktop/sky_style.{h,cpp}`、`programs/desktop/desktop.lua`、`lib/stdc/`、`tests/stdc/` |
| [desktop-features.md](./desktop-features.md) | Setup 安装整套系统（SKYOS1/LZ4 包、mkdir syscall 22、`/mp/system` manifest）、Settings 与 Lua 主题、WM 真实对话框协议与 Notepad 接入、Win11/Fluent 浅色对话框与鼠标交互、Settings/Explorer/Open File 目录搜索框与滚动条、Notepad 内容区垂直滚动、桌面外壳机制/策略分离（Windows/macOS 切换）、WM z 序焦点与最小化保留最大化、子进程退出事件（syscall 31）、64MB 低内存策略、AHCI/ext4 SMP 修复 | `programs/installer/`、`programs/settings/`、`programs/explorer/`、`programs/notepad/`、`programs/desktop/`、`programs/PureDOOM/`、`lib/include/graphic/winstyle.h` |
| [skygui-linux-apps.md](./skygui-linux-apps.md) | Linux 图形程序桌面窗口（skygui）：eco=1 客户端调用号 335、原生桥槽 403、ARGB8888 共享表面与事件环、演示程序打包与冒烟门禁、协议限制 | `lib/include/graphic/skygui_abi.h`、`SSFL/module/ssfl_gui.cpp`、`programs/desktop/synthesizer/linux_gui.cpp`、`SSFL/gui/` |
| [x11-wayland.md](./x11-wayland.md) | X11 / Wayland 协议兼容层：标准 AF_UNIX 套接字上的真实 X11 Core / Wayland wire 子集，服务端经 335 建窗合成，槽 402 tool_id 2..5 拉起 x11_server/wayland_server/x11_demo/wayland_demo，SCM_RIGHTS 共享 memfd，协议子集清单与已知边界 | `SSFL/gui/x11/`、`SSFL/gui/wayland/`、`SSFL/module/ssfl_proc.cpp`、`programs/desktop/synthesizer/linux_gui.cpp` |
| [license.md](./license.md) | 许可证总览：内核源码 `GPL-2.0-only WITH LicenseRef-Skyline-Kernel-Linking-Exception`、链接例外的边界、哪些第三方文件保持原许可、SPDX 检查与构建验证 | `LICENSE`、`LICENSES/`、`README.md`、`tools/check_spdx.c` |
| [scheduler.md](./scheduler.md) | EEVDF 放置（START_DEBIT、±2S lag、加权虚拟截止期、avg-cap 预算）、AUTO/RIP/PMU 进度反馈、唤醒抢占与延迟计数器、定时器重装 + HPET 细粒度时钟、tick 空档/慢 syscall 与停滞诊断、负载均衡 | `kernel/src/arch/x86_64/schedule/` |
| [lock-diagnostics.md](./lock-diagnostics.md) | 自旋锁诊断：trylock 成功路径持锁记录补齐（`spinlock_note_trylock_acquired`）、解锁时长持锁告警（约 100 ms、最多 6 条、4 地址去重）、停滞转储的 AB-BA 锁序环标注（只检测不强制） | `kernel/src/klib/klib.cpp`、`kernel/src/klib/stallwatch.cpp`、`kernel/src/arch/x86_64/schedule/sched.cpp` |
| [pmu.md](./pmu.md) | 架构 PMU：CPUID.0AH 解码、固定计数器编程、per-CPU 延迟初始化、自检/回退、宿主机解码测试 | `kernel/src/arch/x86_64/pmu/`、`tests/pmu/` |
| [memory.md](./memory.md) | 四级页表、大页与 CoW、SLUB 内核堆、per-CPU 缓存、批量 TLB shootdown、W^X | `kernel/src/arch/x86_64/vmm/`、`kernel/src/mem/` |
| [smp.md](./smp.md) | AP 拉起、per-CPU 数据段、GS 基址、XSave、SMAP/SMEP | `kernel/modules/x86_64/smp/smp.cpp` |
| [syscall.md](./syscall.md) | 非 POSIX 系统调用 ABI 参考（基础编号 0-16，固定契约 0..31，保留调试槽 32，生态切换槽 33，权限管理槽 34） | `kernel/include/arch/x86_64/schedule/syscalln.h` |
| [vperm.md](./vperm.md) | 跨 eco 虚拟权限系统：48 位权限位布局、行策略（eco=0 受信原生 / eco=1 Linux 兼容）、分派强制点、管理槽 34、预定义域掩码（`NATIVE_USER` 已剥离凭据变更位）与审计计数、统一安全审计环联动 | `kernel/include/kmod/kmod_perm.h`、`kernel/src/arch/x86_64/kmod/perm.cpp` |
| [gui.md](./gui.md) | CPU 并行软件合成器（N-1 个工作线程）、窗口图层、光标图层、SDF 圆角与阴影、已知缺陷 | `programs/desktop/` |
| [filesystems.md](./filesystems.md) | VFS / SAF / 原创 SkyExt4（ext4，深度 2 extent、多块组、稀疏文件、链接与目录操作、`metadata_csum` 全套校验与 `CSUM_SEED`）/ 原创 SkyFAT（FAT12/16/32，VFAT 长名读写、UTF-8 与 UTF-16LE 转换、目录/重命名/截断、FSInfo、时间戳与一致性检查）、挂载点读写锁、per-CPU 文件缓存 | `kernel/modules/common/fs/` |
| [network.md](./network.md) | e1000 82574L 驱动与 lwIP 移植（DHCP/ping/多核发送/统计）、移植修复历史与已知边界 | `kernel/modules/common/drivers/net/`、`kernel/include/lwip/` |
| [dpdk-lite.md](./dpdk-lite.md) | DPDK-lite 数据面设计（轮询、零拷贝、offload、多队列）与零拷贝审计 | 同上 |
| [fc-semantics.md](./fc-semantics.md) | 文件缓存语义审计（回写、脏页、fsync、OOM、权限） | `kernel/modules/common/fs/fc*.cpp` |
| [fc-block-cache-design.md](./fc-block-cache-design.md) | 块级缓存设计（审计设计债 #5）：16B 复合键、逐块命中与提升、双轨共存 | `kernel/modules/common/fs/fc*.cpp`、`tests/fc/regression.cpp` |
| [fc-nn.md](./fc-nn.md) | FC-NN 自适应策略：频率头与预算头、Q7 定点推理、在线 logits 偏置学习、空闲页护栏 | `kernel/include/kmod/contracts/fc_nn.h`、`kernel/modules/common/fs/fc_idle.cpp`、`tools/gen_fc_nn.c` |
| [goal-status.md](./goal-status.md) | 目标台账（三段式目标、生产清单、六项遗留债务） | — |
| [puredoom.md](./puredoom.md) | PureDOOM 用户态移植：钩子接线（malloc/file/clock/getenv）、2x 拷贝进 WM surface、已知限制（无音频、无鼠标） | `programs/PureDOOM/` |
| [doom-extreme.md](./doom-extreme.md) | DOOM_TINY 压缩：帧缓冲别名、去掉 RGBA 副本（省 575KiB）、裁音频、WAD 从 11.16MB 裁到 9.07MB、IMA-ADPCM 工具 3.93:1、zone=10 下跑在 64MiB 内、RP2040 对比 | `programs/PureDOOM/` |
| [stability-report.md](./stability-report.md) | 带实测数据的长跑稳定性报告（30 分钟浸泡测试等） | — |
| [stability-audit.md](./stability-audit.md) | 稳定性复核：故障注入与恢复路径 | — |
| [release.md](./release.md) | 发布流程：构建/主机/冒烟/长跑门禁矩阵、版本约定 | — |
| [commit.md](./commit.md) | 提交信息约定 | — |
| [debug-hang-2026-10-11.md](./debug-hang-2026-10-11.md) | 整机卡死调试报告（2026-10-11，WSL + QEMU）：现象、定位过程与根因 | — |
| [dosvm.md](./dosvm.md) | DOS 虚拟机：单核可逆退出 IA-32e，在桌面窗口跑 16 位程序，INT 21h/10h/16h 与经宿主 VFS 的文件 I/O | `kernel/modules/x86_64/dosvm/` |
| [dynamic-clients-plan.md](./dynamic-clients-plan.md) | 客户端动态链接的卡点（0x400000 固定协议页与 `-pie` 冲突）与下一步 | `programs/desktop/loader.cpp`、`lib/include/graphic/winstyle.h`、`kernel/src/elf/elf_dyn.cpp` |
| [dynamic-linking-plan.md](./dynamic-linking-plan.md) | 共享库动态链接的实施方案与进度：加载器、重定位、符号可见性、分阶段落地 | `kernel/src/elf/elf_dyn.cpp`、`programs/Makefile` |
| [input-fixes.md](./input-fixes.md) | 输入链路修复：鼠标第 9 位符号位、PS/2 键盘丢键 | `kernel/modules/common/drivers/mouse/x86/`、`kernel/modules/common/drivers/keyboard/x86/` |
| [memory-optimization.md](./memory-optimization.md) | 把系统压进 64 MiB 的逐项记录：字体 30 MiB、页缓存、堆与栈的取舍 | `lib/stdc/allocator/`、`kernel/src/mem/`、`programs/desktop/main.cpp` |
| [oom-and-tlb-fix.md](./oom-and-tlb-fix.md) | PMM OOM 与 TLB shootdown 超时：同一个根因 | `kernel/src/mem/pmm.cpp`、`kernel/src/arch/x86_64/vmm/vmm.cpp` |
| [pmm-boot-fix.md](./pmm-boot-fix.md) | 启动卡死在 VMM 初始化：根因分析与修复 | `kernel/src/mem/pmm.cpp`、`kernel/src/arch/x86_64/vmm/vmm.cpp` |
| [xhci-roadmap.md](./xhci-roadmap.md) | xHCI 枚举深度（审计 C12）：集线器、HID 描述符、EP0 最大包长 | `kernel/modules/common/drivers/usb/xhci.cpp` |
| [overview.md](./overview.md) | 项目总览（原主仓库根 README）：两层内核架构、目录结构、核心特性、快速开始、测试门禁、许可与致谢 | 全仓库 |
| [douyin-release.md](./douyin-release.md) | 项目简介（抖音发布版，2026-11-22 快照）：总体布局、子系统、规模与权衡、演进、限制与上手路径 | 全仓库 |
| [boot.md](./boot.md) | `boot/` 目录说明：SkylineBoot 固件与协议矩阵、文件布局、`/boot/skyboot.cfg`、SBP v1 交接 | `boot/` |
| [kernel-modules-tree.md](./kernel-modules-tree.md) | `kernel/modules/` 模块树：目录结构、组件归属、MCR 编译规则与构建命令 | `kernel/modules/` |
| [stdcpp.md](./stdcpp.md) | freestanding C++ 标准库：真实状态、设计约束与关键语义 | `lib/include/stdcpp/` |
| [programs.md](./programs.md) | 用户态程序目录与各自职责 | `programs/` |
| [menuconfig.md](./menuconfig.md) | 终端配置工具 menuconfig：文件、交互与生成的配置头文件 | `tools/menuconfig/`、`config/schema.txt` |
| [ablib.md](./ablib.md) | ablib 基础库：内核与用户态共用 | `ablib/` |
| [x86mem.md](./x86mem.md) | x86mem 移植副本的许可记录 | `ablib/arch/x86_64/x86mem/` |
| [saf-format.md](./saf-format.md) | SAF 只读归档格式概述与节点规范 | `res/saf/` |
| [ttf-ondemand.md](./ttf-ondemand.md) | TTF 按需加载器宿主验证：三个加载器逐字节对比 | `res/scripts/test/ttf_ondemand/` |
| [ssfl-repo.md](./ssfl-repo.md) | SSFL 独立仓库说明：目录、构建与审计、实现内容、真实 Linux GCC、已知边界与验证 | `SSFL/` |
| [tests.md](./tests.md) | 宿主测试套件总览与门禁入口 | `tests/` |
| [tests-kmod.md](./tests-kmod.md) | kmod 子系统宿主测试门禁（正确性 / 负向 / fuzz / ASAN） | `tests/kmod/` |
| [tests-memops.md](./tests-memops.md) | x86mem 宿主测试与吞吐基准 | `tests/memops/` |
| [tests-stdcpp.md](./tests-stdcpp.md) | STL 独立测试工程 | `tests/stdcpp/` |
| [desktop-shell-rework-smoke.md](./desktop-shell-rework-smoke.md) | 桌面外壳改造冒烟门禁说明：A/B/C 三工作流、登录门禁、参数、串口标记正则、坐标基准、退出码 | `res/scripts/test/desktop_shell_rework_smoke.ps1` |
| [desktop-input-audit.md](./desktop-input-audit.md) | 只读审计：光标线程 / 输入延迟链路的数据流、延迟来源与修改建议 | `programs/desktop/`、`kernel/modules/common/drivers/` |
| [desktop-perf-audit.md](./desktop-perf-audit.md) | 只读性能审计：桌面主线实测证据与瓶颈清单 | `programs/desktop/` |
| [../SECURITY.md](../SECURITY.md) | 安全状态（多用户与权限模型、架构级加固、已知边界与风险）以及怎么上报漏洞 | — |

## 设计取舍

SkylineSystem 不跟 POSIX/Linux ABI 走。接口是按「现代桌面内核需要什么」设计的，由此带来几处反复出现的取舍：

* **先把一个架构做透，再开第二条通道。** x86_64 是已验证主线；aarch64 处于 bring-up 阶段（串口/探测/构建脚本先行，启动里程碑与 SMP、用户态未验证）；RISC-V/LoongArch 只有构建参数。
* **机制在内核，策略在用户态。** 窗口装饰、合成策略和 shell 都在用户态。内核提供共享帧、线程和 sysinfo，到此为止。
* **合成永远不会被转圈等待的客户端卡住。** 用户态一个 `for(;;)` 死循环不会拖住鼠标和屏幕，主要靠光标有自己的图层、合成器也不依赖客户端进度。调度器的执行进度反馈（默认 AUTO：有 PMU 就用 PMU，没有就关掉；RIP 只在显式设置时启用）只改时间片长度，别的什么都不动（`scheduler.md` 里写清了它**不做**什么）。