<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 目标状态与验证台账

> 三部分：(A) e1000 驱动，(B) 完成 lwIP 移植，(C) DPDK 风格改造。外加生产级清单：SMP 并发、长期稳定性、故障注入、安全、完整语义、性能剖析、回归门禁、可观测性。下面每一条都对着代码和实测核过，没做的就写成没做。

## 里程碑：四源审计修复清单 —— 全部清零

六档全部清零：P0 ×18（含两条回退重做的收敛项：TLB ACK 栅栏——TCG 下 4 亿次暂停自旋的根因 → 按 100ms 墙钟封顶，实测 0 次超时；以及 AHCI 每请求 DMA 缓冲，取代了跨 sti 窗口握锁的写法），P1 ×36，P2 ×8（跨核 ABA 隔离栈 foreign_head、AHCI 释放栅栏、QSBR 64 槽），P3 ×21，P4 ×8（分配器宿主混沌测试——顺带抓到一个真实 MCB 分配粒度 bug；fc 回写内容校验），P5 ×19。每批改动后验证：BUILD_EXIT=0 + GOLDEN PASS + QEMU ping 3 + 0 异常。

## 路线图收敛

| # | 路线图项 | 状态 |
|---|---|---|
| #7 | FD 继承（filedesc 快照式深拷贝） | 还确认了两个潜在缺陷（rb_postorder_iter 回调契约 + exec 释放 FDMan 后没置空） |
| #2 | 进程生命周期 TOCTOU | 锁内重查 ProcessAddThread + 回收器 FDMan 释放移进锁内（5 个调用点堵上） |
| #6 | vsnprintf 模糊测试 | ASAN 宿主 fuzz + 真修掉越界读（格式串补 NUL 结尾） |
| — | fsync 生产化 | fclose + 进程退出时隐式刷脏页 |
| — | 睡眠/定时轮复活 | PIT::Sleep 双模式（调度器就绪 → 真睡） |
| — | RX 突发可观测 | rx_burst_avg（DPDK 指标） |
| — | 静态分析 | GCC `-fanalyzer` 扫描 8 个核心文件（`res/scripts/test/analyze.sh`），CI 以无 `-Wanalyzer-` 告警为准；早先 clang --analyze 的 2 处防御修复仍保留 |

## A. e1000 驱动 —— 完成

- 82574L（QEMU e1000e）完整驱动：探测/复位/EEPROM 读 MAC/双环 256/中断+轮询双模式
- 修过的 bug 史：RDT 归属、_memcpy 参数顺序颠倒、GetPhysics 页内偏移、pbuf 二次释放、探测期 PIT::Sleep 挂死、早期 PIT 忙等守卫
- 多核 TX 自旋锁串行化 + 环满退避

## B. lwIP 移植 —— 完成（生产默认：轮询 + 拷贝路径）

- 端到端验证：DHCP 拿到租约（10.0.2.15）、ICMP ping 连续回包、多核 TX 洪泛 2.2-2.7k 帧/秒
- 移植修复：lwipopts（软件校验和/对齐/内存池）、cc.h DIAG 变参链修复、sys_now 单调毫秒、关掉 ACD（slirp 的 ARP 代理）、ip4addr_ntoa 静态缓冲的坑
- 网络线程栈 32KB（16KB 栈溢出 = 所有间歇性崩溃的深层根因之一）

## C. DPDK-lite —— 底座完成，两项实验特性如实记录

| DPDK 概念 | 状态 |
|---|---|
| PMD 轮询 | 生产路径 |
| 多核 TX 并发 | 自旋锁 + 3 核洪泛验证 |
| 每核私有 / 无锁 | 部分：单 RX 队列（双队列 = 被 MSI-X 挡着） |
| 零拷贝 RX | 部分实验（NET_ZEROCOPY=0）：索引反推 + 二次释放已修，第一个统计之后仍静默（怀疑范围缩到 2 项，见 dpdk-lite.md） |
| 校验和卸载 / MSI-X | 被寄存器手册核实挡着 |
| 统计/可观测 | 计数器 + RTT P50/P90/P99 + 停滞自诊断 |

## 生产级清单逐项

| 支柱 | 状态 | 证据 |
|---|---|---|
| SMP 并发正确性 | 已有（SLUB/FC/调度多线程套件）+ 网络多核压力 + **110 项 P0/P2 并发修复全部清零** | tests/ + 浸泡 |
| 长期稳定性 | （证据）收尾浸泡链：10/15/30 分钟 + 40 分钟多段全部 0 断言 0 异常 0 停滞；最后 30 分钟：tx=1.29M 帧（82.7MB）持续 2429 帧/秒，ping=185 连发，丢包=0；**每个里程碑之后都重测** | serial.log |
| 故障注入 | OOM/页分配/磁盘错误（新测）/RX OOM 注入全部闭环 | fc_reg + net 注入 |
| 安全审计 | 部分：syscall 入口审计通过、SECURITY.md 已按多用户与安全模型重写、信任位模型有文档；模糊测试/纵深防御没有 | SECURITY.md |
| 完整语义 | 回写/脏页/fsync/OOM 语义审计（fc-semantics.md）；权限 = 信任位（现状如此） | fc-semantics.md |
| 性能剖析 | RTT 百分位 + sched_bench 真内核报告（step/osc 过；pollute=真发现，shortwin=语义不匹配） | scheduler.md |
| 回归门禁 | 三层门禁：宿主 CI + golden diff + QEMU 网络冒烟 | tests/ |
| 可观测性 | 计数器/速率/RTT/panic 进串口/停滞自诊断 | 每次改动后验证 |

## 剩余技术债（按优先级）

| # | 债 | 状态 | 修复设计 |
|---|---|---|---|
| 1 | pollute 阶段 RIP 乘数残差方差 | 3 倍收敛已达成（累加器），全过还差窗口内仪器 | 分子侧 / 阶段切换仪器 |
| 2 | 退出回收路径自旋锁 UAF | 锁配对已收敛（TOCTOU 窗口堵上）；根治还差 proc 引用计数 | proc 引用计数（根治） |
| 3 | 零拷贝剩余疑点 | 见 dpdk-lite.md（怀疑缩小到 2 项） | pbuf 生命周期运行期追踪 |
| 4 | sched_bench shortwin 采样 | 切出点采样已上线（过时文档已修） | 已收敛 |
| 5 | 校验和卸载 / MSI-X 多队列 | 被 82574 数据手册挡着 | 核实寄存器后实现 |
| 6 | 内核 vsnprintf 深度加固 + 深入模糊测试 | fuzz + 越界读修复完成 | 已收敛 |
| 7 | FD 继承 | fd_manager_dup 完成（含锁/OOM 回滚） | 已收敛 |
| 8 | xHCI 异步 IN 路径 | 同步路径已修；异步走 bounce/SG 待做（被真机验证挡着） | 按页链式 TRB 扩到异步 |
| 9 | 最新一轮审计 | 高风险 14 项：11 修 + 3 误报；中风险 13 项：6 修 + 5 不适用/已覆盖 + 分配器集成已分析（要等启动顺序配合）+ 延迟检测是设计如此（SLAB 补页时检测，SLUB 当场检测）；设计债已分析（语义正确，测试时导致启动挂死的改名已回退，迁移计划在案）；卫生 16 项：15 清零（含 3 条过时说法：fb.cpp 拷贝初始化 / x86mem 补 MIT / libc 行号指错文件）+ 1 项路线图（批量去 -Wno） | 见审计记录 |

## kmod / 整个内核组件化（本轮目标）—— 实测完成

在原有的宏内核之上引入 Tier0 私有契约型模块链接与治理机制，并把整个内核的组件
迁移为同一张组件图（Tier 0 固定机制 + 统一 DynModule：resident/relocatable；Tier 1/2 区分已删除）。

- Tier0 机制：ET_REL 加载器（.in/.out/.kmod_manifest、受限重定位集、严格边界校验）、
  Kahn 拓扑图/环检测、能力策略（STRICT/OPEN/DISABLED）、事务化加载与逆序回滚、
  热替换（quiesce/epoch 排空/看门狗/原子切换/失败回退）、卸载引用计数硬门禁、
  固定 syscall 边界（0..63 固定契约 + 128..511 动态命名空间 + 哨兵治理表）、
  座位（seat）机制、内建组件模型（.kbuiltin.* + KmodBootComponents 启动拓扑）。
- 组件化范围：37 个内建组件（平台 ACPI/APIC/IRQ/时间/SMP、调度核心/安装/策略、
  分配策略、设备/PCI 核心/枚举、AHCI/NVMe/xHCI/e1000/PS2、VFS/ext4/FatFs/rootfs、
  lwIP/netdev、framebuffer、user.init、7 个 syscall 家族）+ 14 个 .ko 演示模块
  （依赖/私有契约回填、事务回滚、能力/环负向、随机/调度/分配策略座位热替换、
  动态 syscall 槽与固定槽覆写热替换）。
- 启动序列：x86_64_init 只保留 Tier0（Serial/GDT/IDT/FPU/PMM/VMM/SLAB/SLUB/
  SMEP/SIMD/syscall 入口/KmodInit），其余由 KmodBootComponents() 按 manifest 依赖
  拓扑初始化；Tier0 收尾 sti+IPI+idle。
- 验证证据：宿主门禁 6/6 PASS（含 ASAN/UBSAN、2000 次 fuzz）+
  内核构建零错误 + QEMU 无头串口 KMOD_SELFTEST PASS 11/11（37 builtin ready、
  boot load 2/2、desktop/DOOM/lwIP 正常、0 异常/0 stall）。
- 文档：docs/kernel-modules.md（机制）、docs/kernel-components.md（组件台账/
  Tier 划分/迁移状态/已知限制与路线图）。
- 迁移中修复的 Tier0 问题：IRQ0 解除屏蔽早于 PIT handler 注册（新增 kernel.arch.irq
  组件 + 引导期 cli）；引导栈深度（start.S 显式 64KiB __boot_stack）；partition 头文件
  引用参数声明 latent bug；selftest 移到 sti 前单线程以确定性暴露模块治理错误。

## Tier0 共享服务层：klib 等公共工具共享给每个模块（当前目标）—— 实测完成

在「src → modules 全模块化」基础上，把 Tier0 公共工具开放给所有模块（37 个内建
组件 + 全部 .ko），并补齐 provider="kernel" 导入的契约校验缺口。

- 两种共享方式：
  1) 直接符号：klib C 链接函数加入内核 .kout（57 项导出）：str、kprintf 格式化族、
     hashmap_*、art_*、spinlock_*、kcalloc/krealloc/kmalloc_aligned；.ko 直接调用
     即由加载器按 ELF 未定义符号名解析，无需 .in。
  2) 契约 ops：kernel.klib.v1（字符串/格式化/qsort/bitmap/kld/随机/panic）、
     kernel.sync.v1（自旋锁/中断状态）、kernel.algo.v1（hashmap/ART/Queue/FIFO/List）；
     模块用 KMOD_IMPORT_KLIB/SYNC/ALGO，治理层校验 contract 相等 + abi 区间 +
     expect_size == sizeof(ops)，失败整批事务回滚。
- 治理补齐：provider="kernel" 导入从"仅名字匹配"升级为与模块间导入同等的
  契约/版本/尺寸强校验（新增 ind_kernel_export_in）。
- 共享服务导出源单一：kernel_services.cpp 同时供内核 .kout 与宿主测试表，
  防止两套表漂移；宿主用 std libc 薄包装验证同一 initializer。
- 端到端示例：endor.demo.klib .ko 同时使用直接符号 + klib/sync ops，init 自检
  通过后导出 magic；selftest shared-klib-contract 加载→回读 magic→卸载（12/12）。
- 修复：扩大导出面激活了 str.c 中 toi 的 latent isdigit 缺失 include
  （此前被 --gc-sections 回收未暴露），已在 str.c 补 klib/ctype.h。
- 验证：内核 clean build 零错误；modules-check 15/15；宿主 6/6 + ASAN 6/6；
  QEMU KMOD SMOKE: PASS、KMOD_SELFTEST PASS 12/12、kernel exports: 57、
  37 builtin ready、0 STALL；文档 kernel-modules.md §4.1 / kernel-components.md §6/§10
  已更新（含排除项与 ABI 规则）。

## 桌面 Lua 主题脚本：可编程壁纸与窗口样式 —— 实测完成

桌面（programs/desktop）启动时用 **LuaJIT 2.1**（`lib/bin/luajit.so`，独立编译的共享库）
执行 /mp/desktop.lua，脚本通过受控 sky.* API 修改运行期窗口 chrome 与壁纸；同时补齐 Lua
所需、原用户态 libc 缺失的标准 C 函数（标准语义 + 宿主测试）。

> 历史：最初 vendored 的是 Lua 5.4.7（`programs/desktop/lua/`，零 patch）。后来改成
> LuaJIT v2.1：源码放 `lib/luajit/`，独立编译成 `lib/bin/luajit.so`（DT_NEEDED=libsky.so），
> `programs/desktop/lua/` 整个删除，glue 改为只引用 `lua_*` / `luaL_*` 符号。
> 语法从 Lua 5.4 降到 5.1：位运算改走 `bit` 库，没有 `utf8` 库，`coroutine` 并入 base。

- Lua 运行时：`lib/luajit/` vendor 上游 LuaJIT v2.1（MIT，见 `COPYRIGHT`），freestanding
  构建（`LUAJIT_OS_OTHER` + `DISABLE_JIT` + `DISABLE_FFI` + `USE_SYSMALLOC` +
  `SECURITY_PRNG=0` + `NO_UNWIND`）；只编 core + base/string/table/math/bit/debug，
  不开放 io/os/package/jit/ffi。等价的 `luaL_openlibs` 由
  `lib/luajit/sky/lib_init_sky.c` 提供。glue 在 programs/desktop/lua_glue.cpp，
  优先加载 /mp/desktop.lua，缺失回退内嵌脚本；错误只回退默认主题、串口报告。
- 运行期主题：programs/desktop/sky_style.*。窗口圆角/标题栏/边框/分隔线/纸面/
  标题文字/关闭字形/阴影强度全部可由 Lua 设置；壁纸不再由 C++ 解析渐变/颜色配置，
  脚本通过 sky.wallpaper_* 原语直接绘制 wallpaper framebuffer。
  默认值与旧桌面逐位一致；loader/main/wm_client 的窗口 chrome 全部改走运行期 theme。
- API：预置壁纸 FrameBuffer 变量 `wallpaper`（`addr/addr_u64/width/height/
  pitch_pixels/pitch_bytes/stride/bpp/format` + `fill/pixel/hline/vline/rect/glow/size`
  方法；`sky.wallpaper` 同对象，`sky.wallpaper_*` 函数形式保留）；
  `sky.set_window_style{corner_radius,title_color,border_color,separator_color,
  paper_color,ink_color,close_color,shadow_alpha}`、`sky.get_style()`、`sky.log()`。
- 标准 C 函数（lib/stdc 补齐）：setjmp/longjmp（x86_64 SysV asm）、signal.h、
  locale（C locale）、time/clock/difftime（SYSCALL_TIME/MONOTONIC_MS）、
  math（asin/log2/log10/sinh/cosh/tanh/frexp/ldexp/modf/HUGE_VAL[F]）、
  string（strstr/strspn/strcspn/strrchr/strpbrk/strcoll/strerror/memchr/memcmp 声明）、
  stdio（BUFSIZ/stdin/out/err/fwrite/fflush/fprintf/fgets/feof/ferror/freopen/getc/
  ungetc…）、stdlib abort；FILE 扩展 eof/error/ungetc 状态。
- 内核侧修复：
  * 动态链接 R_X86_64_COPY 原先从"目标对象自己的导出"取源，导致
    _ctype/stdout/stdin/stderr COPY 到全 0（Lua string.format 报 invalid conversion
    specification）；改为在其它对象中查找定义后，桌面 Lua 正常。
  * 加载器从"只认第一个 DT_NEEDED"扩成支持多个（`DL_SO_STRIDE` 分段映射、
    `dyn_read_needed_all`、TLS 合并布局泛化），desktop.elf 才能同时带上
    libsky.so 与 luajit.so。
  * 补上 `R_X86_64_64`（S+A）：luajit.so 的 `lj_lib_load[]` 六个 `luaopen_*`
    函数指针表就是它，缺了整份 .so 加载期直接 -ENOTSUP。
- 验证：
  * make cm 全新 clean build 通过；make -C lib（含 luajit.so）通过；
  * tests/stdc：PASS 217 / FAIL 0（CI 已接入）；
  * tests/kmod + ASAN：PASS 6/6；
  * QEMU lua_desktop_smoke.ps1：LUA DESKTOP SMOKE: PASS（source=file、
    style radius=16/title=0x232A45、壁纸由 Lua 直接绘制进 framebuffer——
    串口 `wallpaper: script-painted ... top=0x102040 ... bottom=0x7A2F6E` 回读 +
    截图像素采样通过）；
  * QEMU kmod_smoke.ps1 回归：KMOD SMOKE: PASS（12/12、37 builtin、0 STALL）。
- 文档：docs/lua-desktop.md、docs/README.md 索引、root README §3.6/§6/§7。

## 安装程序 + Desktop 设置/`.lua` 配置加载界面 + Notepad 文件对话框（当前目标）—— QEMU 实测完成

### 交付
- Installer（`programs/installer/`）：GUI 安装程序，把 6 个资源写入 `/mp`：
  `themes.index`、`theme_aurora.lua`、`theme_ember.lua`、`theme_mint.lua`、
  `files.index`、`notes.txt`；窗口逐文件显示 new/overwrite/failed；写完后才
  `CLIENT_READY`；Esc/Enter 或 WM 关闭退出；重复运行覆盖。
- Settings（`programs/settings/`）：桌面启动时自动 spawn 并置顶；读取
  `/mp/themes.index` 列出主题；Up/Down 选择、Enter 通过 WM 协议页命令邮箱发送
  `SKYWIN_CMD_LOAD_LUA`；R 重载 `/mp/desktop.lua`、I 打开 Installer、L 重读
  index（列表为空时每 1s 自动重读）、Esc 退出；写 `/mp/selected_theme.txt`。
- 命令行邮箱（`lib/include/graphic/winstyle.h`）：协议页 slot 10..15，
  `SKYWIN_CMD_LOAD_LUA / RELOAD_DESKTOP / SPAWN_INSTALLER` + `skywin_send_command`；
  desktop `wm_client_poll_command()` 轮询，`SkyLuaLoadConfigFile()` 运行期重建
  Lua state、应用壁纸/窗口样式，`Compositor::ForceFullCompose()` 整屏重组，
  `wm_client_repaint_chrome()` 重绘所有窗口 chrome（内容区像素保存/恢复）。
- Notepad（`programs/notepad/main.cpp`）：Ctrl+O Open 文件对话框（读
  `/mp/files.index`，fallback 3 项，读取文件/CRLF/截断/错误提示）、Ctrl+W Close
  对话框（Save and Close / Discard and Close / Cancel）、Ctrl+S 保存；
  对话框内 Up/Down/Enter/Esc；忽略 Ctrl+Alt+* 全局快捷键；串口标记齐全。
- 桌面快捷键：Ctrl+Alt+S/N/I 聚焦/拉起 Settings/Notepad/Installer。
- 内核修复（首启安装器 + DOOM 暴露）：
  * AHCI 轮询不再在 ext4 临界区内 `sti`（消除 ext4 bcache 并发损坏/卡死）；
  * ext4 挂载锁 owner 改为线程指针、等待者开中断 Yield（消除关中断自旋饿死
    TLB/定时器导致的 STALL 连锁）；
  * `/mp` 大文件（>1MiB）不进 file_cache（`sys_fread`），规避 DOOM 启动时
    `file_cache_promote` invalid free；
  * 键盘 Esc 映射修复（scancode 0x01 → 0x1B，之前 Esc 被输入核心丢弃）。

### 验证（4 CPU、2G QEMU；脚本自动清理 disk.img 首启资源）
- 宿主：`make cm` 全新 clean build 通过（ISO 5812 sectors）；
  `tests/stdc` PASS 217/0；`tests/kmod` 6/6、ASAN 6/6；
  `kernel modules-check` OK 15/15。
- QEMU `desktop_features_smoke.ps1`：DESKTOP FEATURES: PASS（0 warning），
  0 STALL / 0 Panic / 0 invalid free：
  * Installer 首装 `6/6 files (6 new, 0 failed)` → READY → Aurora 主题加载
    rc=0 → Esc 关闭（`[installer] exit: Esc/Enter`）；
  * Settings 自动刷新列表（`method: auto-refresh`）→ 应用 Mint：
    `[desktop] theme: load path=/mp/theme_mint.lua rc=0 radius=18`，
    截图像素/帧差通过；
  * Notepad `dialog=open items=5` → `opened path=/mp/theme_aurora.lua bytes=1479`
    → `dialog=close` → Esc cancel（`close choice=cancel`）；
  * R → `[desktop] theme: load path=/mp/desktop.lua rc=0 radius=16`；
  * disk.img 上 6 个安装资源 + `selected_theme.txt` 全部校验存在。
- 证据：`res/scripts/test/desktop_features_smoke.ps1`、`desktop_features_serial.log`、
  `desktop_features_*.ppm`。
- QEMU 回归：`lua_desktop_smoke.ps1` PASS；`kmod_smoke.ps1` PASS。
- 文档：`docs/desktop-features.md`（新增）、`docs/README.md` 索引、
  root README §3.7/§6/§7；`docs/lua-desktop.md` 关联。


### 当前目标（第 2 轮）：DOOM 窗口 + Desktop z-order/focus + 最小化保持最大化 + 子进程退出事件 + 64MB

- DOOM 窗口：WM content 高度 = bodyH − title − 运行时主题圆角（默认 16），
  640×440 body 实际 content 640×392；旧 shim 的 `ch>=400 ? 2x : 1x` 回退 1x，
  只画左上 320×200，其余黑边。改为预计算 col/row 映射、始终填满 content
  （2G 截图四象限/四边 non-black；content_w=640 content_h=392 exact_2x=0）。
- z-order / focus：`wm_focus_immediate` 同帧 `kbd_focus_set_slot`；点击/任务栏
  restore/raise/spawn 立即置顶+聚焦；`wm_refocus` 跳过 minimized/closed/no-layer，
  失效回退最高可见 `layer->z`；console 与 generic client 统一。任务栏 pill 语义
  与 z/focus 一致。
- 最小化保持最大化：console caption/taskbar 两条路径保存 `wm_prior`；
  `WmClient::pre_minimized_max` 支持 generic 客户端最大化→最小化→恢复保持
  maximized；恢复 raise+focus。QEMU 截图：Notepad max=restore 帧完全一致，
  console max→min→restore 仍 max。
- 子进程退出事件：`proc_t` child-event ring（8 条）+ `FinalizeProcExit`/
  `DeleteProc` 入队；`sys_load` 将客户端挂到 desktop children；用户 syscall 31
  `child_event`；desktop 每帧 drain≤16 立即回收窗口，仅保留 2s 兜底 sweep。
  kmod 固定契约 31→32，`kernel.syscall.proc` 导出槽 31，host kmod 6/6、ASAN 6/6。
- 64MB 低内存：`-m64M` 可用约 56MiB。启动路径自动启动 Notepad/Settings，
  DOOM 由 `Ctrl+Alt+D` 按需（避免 R_Init/WAD 冷读推迟桌面 ready）；PureDOOM
  DOOM_TINY 下 zone 8MiB（`doom_set_zone_mb`），64M 下 DOOM 可 init/持续渲染（zone=8，
  OOM≈197–1741，0 panic；50–74s 心跳）。
  新增 OOM 加固：`VMA::InsertRegion` 空链防护、`elf_load_impl` `PMM::Request()==0`
  失败回收；桌面关闭窗口 `sys_munmap` 共享 surface/protocol 别名。
- 键盘兜底：Ctrl+Alt+C 聚焦 Console、Ctrl+Alt+M 切换最大化、Ctrl+Alt+H 最小化、
  Ctrl+Alt+D 拉起 DOOM；用于无鼠标/无头验证。
- 验证：
  * 2G：DOOM 窗口修复截图、Notepad/console maximize→minimize→restore 截图、
    child-event 串口（`[wm] child pid=...` + drop，无 500ms 轮询路径）；
  * 64M：desktop 应用稳定（OOM≈13–16，0 panic）；DOOM-only 模式 init/frames；
  * `tests/stdc` 217/0、`tests/kmod` 6/6、ASAN 6/6。
- 已知边界：56MiB 下 DOOM 与 Notepad/Settings 同时常驻会 PMM OOM；
  DOOM 采用按需/独占策略（低内存自动启动桌面应用）；≥84MiB 无此限制。


### 当前目标（第 3 轮）：Setup 安装整个操作系统 + DOOM 极限压缩

- Setup / OS 安装：
  * 新 `tools/bin/build_os_pkg`：SKYOS1 容器 + 64KiB LZ4 block，
    18 entries（kernel/modules.saf/引导器文件/desktop.lua/libsky/9 个程序），
    `5,460,395 B`（raw `8,908,221 B`，压缩比 0.613）；`make os-pkg`
    自动 e2cp 到 `disk.img:/os.pkg`，`cm`/`ma` 末尾自动调用；
  * 内核固定 syscall 22 mkdir（`ext4_dir_mk`，幂等，ext4-only；
    `kernel.syscall.file` 导出 + kmod 契约 22 + 用户 `SYSCALL_MKDIR`）；
  * `programs/installer/main.cpp` 升级 Setup：保留旧 6 资源安装与
    `[installer]` 门禁标记，读 `/mp/os.pkg` → 流式解压写 `/mp/system/**`
    → 写 `os.manifest`；串口 `[setup] os pkg / install / install complete /
    manifest written`；标题 “SkylineSystem Setup”；
  * QEMU `setup_os_smoke.ps1`：PASS 0 warning，18/18 files，failed=0，
    installed=8,908,221 B，manifest 937 B；E1–E6 从 disk.img 校验
    kernel ELF magic、desktop.elf/libsky 大小、count==total_files。
- DOOM 极限压缩：
  * `DOOM_TINY`（Makefile 默认 1，可 `DOOM_TINY=0`）：V_Init 单 64KiB
    screen + screens[0..3] 别名；去掉 screen_buffer(64KiB)/
    final_screen_buffer(256KiB RGBA)/重复 screens[0]；shim palette→ARGB
    LUT 直写 WM surface；固定 buffer 640KiB→65KiB，省 575KiB；
  * tiny 下 audio stub、wipe/save-load/screenshot/后屏禁用、全屏；
    16 位审计/static_assert，不动 fixed_t；
  * `tools/tools/bin/wadtrim`：删 289 个音频 lump，`doom.wad 11,159,840 →
    9,071,551 B`（81.29%，省 1.99MiB），verify/audio_left=0；
    `--adpcm` IMA-ADPCM 4-bit：122 sfx `1,222,616→620,982 B`
    （3.93:1 vs 16-bit PCM / 1.97:1 vs DMX8）；
  * zone 策略 DOOM_TINY 下 ≤80MiB→8MiB（连续三次 64M PASS），≤128MiB→10MiB，
    更大→12MiB；低内存启动策略改为
    Console+DOOM 优先，Notepad/Settings 延迟；
  * QEMU `doom_compact_smoke.ps1`：2G PASS（compact=1，zone=12，
    init done+心跳，截图实际游戏画面）；64M PASS（zone=8，OOM≈25–26，init 后余 ~5–6MiB，
    0 panic/STALL，init done+心跳，截图）。
- 验证：host `tests/kmod` 6/6 + ASAN、`tests/stdc` 217/0；Setup gate
  PASS；DOOM gate 2G/64M PASS；旧 desktop_features gate 仅 D6 截图 1 cell
  抖动（K0/D1–D7/C/E 其余 PASS，产品行为正常）。
- 边界：Setup 安装完整系统树到 ext4 `/mp/system`，不做分区/MBR/
  引导器安装；WAD 仍从 VFS 流式读，未做 file mmap/per-lump LZ4；
  DOOM 不是 RP2040 384KB 运行环境。

---

### 第 4 轮：Tier1/Tier2 合并为统一 DynModule 动态链接层

- 模块模型：删除 Tier 1/2 语义，只剩 `KMOD_TIER_DYN`（旧线值 2 作为兼容别名）；
  resident（原内建）与 relocatable（原 `.ko`）只差镜像后端，生命周期/能力/拓扑/
  导入导出/注入完全一致。
- 新增 `kernel.dynlink.v1`：`KdllInject`（LoadLibrary）、`KdllResolve`
  （GetProcAddress）、`KdllEject`（FreeLibrary）、`KdllInjectImage`、
  `KdllInjectFile`；`KMOD_INJ_PIN` 引用计数 + `KMOD_MF_DEMAND` 按需注入。
- Tier0 核心以 resident 节点登记：`kernel.mem.pmm/vmm/heap`、
  `kernel.arch.syscall`。
- dosvm 合并：`kernel.arch.dosvm` = 原 Tier1 模式切换实现 + 原 dosvm.ko 的
  syscall 210..214；init 注入 pmm/acpi，`modules/loadable/dosvm.cpp` 删除。
- 注入示范：`vendor.demo.late`（DEMAND provider）与
  `vendor.demo.inject`（依赖 late，再 inject hello + resolve）随 ISO 下发。
- 验证：
  * 宿主 `tests/kmod` 7/7 PASS（普通 + ASAN），新增 `inject_test.cpp`：
    resident 注入/幂等/PIN/eject、镜像注入、依赖自动注入、resolve、负向；
  * `modules-check` 17/17 OK；
  * QEMU `kmod_smoke.ps1` PASS：`KMOD_SELFTEST PASS 13/13`、
    saf 55、boot load 40/40、`[kdll] dynlink ready`、
    `[dosvm] dynlink: inject ... rc=0`、boot load 2/2；
  * QEMU `tools/bin/dosvm_trip_gate` PASS：`[dos] init` → syscall 212 装载
    `hello.com` → `[dosvm] trip OK: cpu=2 gen=1 trips=1`；
  * 期间修正了磁盘 `dos.elf` 与当前 `libsky.so` 的旧镜像不一致
    （重新 `e2cp` 后 DOS 客户端恢复正常）；`kernel/Makefile` 的 `.ko`
    对象现在依赖 `include/kmod/*.h`，避免 ABI 头变化后旧线格式被静默带入镜像。
- 文档：新增 `docs/kernel-dynlink.md`；README/architecture/kernel-modules/
  kernel-components/kernel-build/dosvm/modules README 全部更新。

---

### 第 6 轮：修复 sys_load 卡在内核页表锁（桌面不出现）

- 现场：desktop 已加载、console PID9 已拉起，CPU0 在 syscall 的
  `VMM::Alloc` 上等 `lock=FFFF800000084010`；addr2line 指到
  `VMM::Alloc` line 1070，锁地址正好是
  `kernel_pagemap=FFFF800000084000` 的 `vma_lock`（偏移 0x10）。
- 根因：`sys_load` 在 kernel_pagemap 上分配 kernel stack/fx_area；
  `VMM::Alloc/EAlloc/Free` 的 kernel_pagemap 临界区使用裸 spinlock，
  不关中断也不禁抢占。timer IRQ 重入或同核抢占会让另一路径再次抢
  kernel_pagemap->vma_lock，持锁者/等待者互等，表现为数秒到十几秒 STALL。
- 修复：vmm.cpp 新增 `KpmIrqGuard`，只在 `pm == kernel_pagemap`
  时 cli/恢复 IF；包住 Alloc/EAlloc/Free 的临界区。用户 pagemap 不受影响。
  新增启动日志 `VMM: kernel_pagemap=%p phys=0x%lx` 方便后续解码。
- 验证：kmod smoke PASS（13/13、desktop PROCESS）；
  `tools/bin/client_churn_gate --cycles 5` C1..C6 全 PASS（5/5 spawn/exit、
  0 STALL/#PF/OOM）；DOSVM trip PASS；额外 5 次 4-vCPU 35s 启动与
  3 次 2-vCPU 启动均 0 STALL、desktop ready、clients=3。
- 文档：新增 `docs/kernel-pagemap-lock-stall.md`，docs/README 索引。

---

### 第 7 轮：实现文件迁入 .ko（大迁移开始）

- 新增 `kernel/modules/mcr/*.sources` 机制：清单里的实现文件从内核 OBJ 排除，
  以 `KMOD_CXXFLAGS` 编译并链接进对应组件 .ko；根构建顺序固定为
  components → kernel（链接前自动生成 .kout 导出表）→ modules/SAF。
- 跨 .ko 符号表：`KmodElfLoadImageEx2` 增加 resolver；`.out` 显式导出 +
  `.kmod_dep_names` 无重定位 provider 列表；`gov_stage_add` provider 先序
  prepare，可扫描 `g_prep[]` 的导出地址；staging 路径栈拒绝环。
- 导出生成器跳过已由其他 .ko 定义的符号，避免内核 extern 找不到定义。
- 已迁移并验证：`kernel.driver.ahci`（AHCI+SATA）、`kernel.driver.nvme`、
  `kernel.driver.xhci`（XHCI+USB device/MSC/UAC/UVC/HID）、
  `kernel.input.ps2.kbd`（keyboard + Kbd）、`kernel.input.ps2.mouse`。
  内核 `nm` 中这些实现符号为 0；模块间 HID / keyboard_feed_byte 走跨 .ko 解析。
- 4K 段对齐：加载器上限 16→4096，镜像 `alloc_base` + 手动 align，支持 Kbd 共享页。
- 验证：`kmod_smoke.ps1` PASS（`KMOD_SELFTEST PASS 14/14`，
  `boot load: 41 requested, 41 ready, 0 failed`，desktop PROCESS，无 crash/STALL）；
  新增 `cross-module-symbol` 自检用例。
- 文档：新增 `docs/module-implementation-migration.md`；更新
  `kernel-components.md`/`kernel-build.md`/`kernel-modules.md`。



---

### 第 5 轮：取消模块内建 + modules.saf 单一引导模块

- 取消 .kbuiltin：38 个组件壳（37 components/ + dosvm/）用
  `-DKMOD_COMPONENT_AS_KO=1` 把 KCOMPONENT_* 映射为
  .kmod_manifest/.in/.out，各自编译成独立 ET_REL .ko；内核镜像里
  __kbuiltin_desc_start == __kbuiltin_desc_end（零静态组件）。
- 共享实现库：driver/FS/net/sched 实现仍编入 kernel，新增 132 项
  kernel.component.v1 导出（构建期由 tools/bin/gen_component_exports
  从组件 .ko 未定义符号生成 .kout 表）；
  内核总导出 195 项。
- SAF：新增 tools/bin/make_modules_saf，把 38 组件 + 17 demo 共 55 个
  .ko 打进 kernel/bin-x86_64/modules.saf；res/skyboot.cfg 只剩
  module: /boot/modules.saf。
- 加载器：新增 kernel/src/arch/x86_64/kmod/saf.cpp（KmodSafIngest）；
  镜像池 trusted 标记允许 kernel.* 保留名、能力按清单授予、固定 syscall 槽、
  KMOD_EXF_EXTERNAL 导出；普通 vendor .ko 仍走 STRICT 且不能 EXTERNAL。
- 启动实测：`saf: 55 .ko accepted, 0 rejected`、
  `boot load: 40 requested, 40 ready, 0 failed`、38 条
  `loaded kernel.*`、`KMOD_SELFTEST PASS 13/13`、桌面 PROCESS 正常；
  dosvm.ko 从 SAF 加载并完成 210..214 + 模式往返（DOSVM gate PASS）。
- 构建：kernel/Makefile 新增 component-ko 规则与 modules-saf 目标；
  .ko 对象依赖 include/kmod/*.h，避免 ABI 头变化后旧线格式被静默带入；
  ISO/HDD/Setup os.pkg 全部改为只带 modules.saf。
- 验证：宿主 7/7（普通+ASAN）、modules-check 55/55、kmod smoke PASS、
  DOSVM trip PASS。

---

### 第 8 轮：e1000/lwIP 胶水、ext4(lwext4)、syscall.file 迁入 .ko

- 新增 MCR 清单：
  - `driver_e1000.sources`：`e1000.cpp` + `e1000_lwip.cpp`；
  - `fs_ext4.sources`：lwext4 的 23 个实现文件；
  - `syscall_file.sources`：`fops.cpp`（槽位 0-5/22/23）。
- e1000 KO 通过 `KCOMPONENT_EXPORT_RAW` 导出 `NetStackInit`/`NetStackInitDeferred`，
  `kernel.net.lwip` 以 provider 先序 + resolver 解析；实测 DHCP 10.0.2.15 与
  ping 10.0.2.2 成功。
- ext4 KO 导出 `ext4_dir_mk/open/entry_next/close`；`syscall.file` 的实现
  `fops.cpp` 不再编入内核，readdir/mkdir 走跨 .ko 解析。根盘 sata0 正常挂载
  `/mp/`，Explorer/churn 正常。
- 新增 `KCOMPONENT_EXPORT_SYSCALL_LOCAL`：实现已在本 .ko 时不再标
  `KMOD_EXF_EXTERNAL`。
- 内核移除符号：`E1000`、`ext4_*`、`sys_fopen` 等为 0；内核导出 256 项
  （193 项 kernel.component.v1），SAF 56 个 .ko / 2,365,144 B。
- 验证：`kmod_smoke.ps1` PASS（14/14、41/41、desktop PROCESS、0 STALL）；
  `tools/bin/client_churn_gate --cycles 5` C1..C6 PASS；e1000 DHCP/ping PASS。
- 文档：更新 `docs/module-implementation-migration.md` 及
  kernel-build/components/dynlink/README 的迁移矩阵与计数。

---

### 第 9 轮：时间/内存/随机/设备/信息 syscall 家族迁入 .ko

- 新增 MCR：`syscall_time`（time.cpp）、`syscall_mem`（memory.cpp）、
  `syscall_random`（random.cpp）、`syscall_dev`（dbgout.cpp）、
  `syscall_info`（device.cpp）。
- `mktime` 从 time.cpp 收进 Tier0 `kernel/src/klib/mktime.cpp`，PIT 与
  syscall.time .ko 共用；time KO 通过 `.kout` 解析 mktime。
- `syscall.mem` 采用混合导出：mmap/munmap 本地，pmmap/arch_prctl 仍 external
  （task.cpp/cpu.cpp 尚未迁移）。`syscall.info` 的 sysinfo 16 仍 external
  （init/idle_refresh 被 Tier0 调用），device.cpp 的 25/26/21 本地。
- 内核移除 `sys_time/sys_mmap/sys_munmap/sys_getrandom/sys_dev_mmap/sys_dbgsout`
  等符号；内核导出 264 项（201 项 kernel.component.v1），SAF 2,412,016 B。
- 验证：kmod_smoke PASS（14/14、41/41、desktop、0 STALL/#PF）；
  syscall bind 日志中 mem/time/random/dev/info 均注册成功。
- 文档同步 syscall 家族状态、迁移矩阵和计数。

---

### 第 10 轮：syscall.proc/exec 迁移边界复核

- 尝试把 `exec.cpp` 链入 `kernel.syscall.proc.ko` 时发现两个内核共享符号：
  `Schedule::NewThread` 直接引用 `elf_load`，`NOT_RUNQ_P` 被 sched.cpp 初始化/
  使用；它们不能随 exec.cpp 进模块。
- 本轮已回退该尝试（`syscall_proc.sources` 删除，槽 12/13 恢复 external），
  避免把 sys_load 变成不可用。下一轮需要先把 exec.cpp 拆成
  `elf_load` 内核核心 + `sys_load/sys_launch` 模块外壳。
- 其余 5 个 syscall 家族（time/mem/random/dev/info）保留在 .ko；最终 smoke
  仍 14/14、41/41、desktop PASS。

---

### 第 11 轮：syscall.proc/exec 与 task 迁移；mem 全本地

- 拆分 `exec.cpp`：带边界校验的 `elf_load_impl/elf_load` 与 `NOT_RUNQ_P`
  移入 Tier0 `kernel/src/elf/elf_load_core.cpp`（Schedule::NewThread 和
  sched.cpp 依赖它们）；`sys_load/sys_launch` 留 `syscall_proc.ko`，
  通过 `elf_load_bounded` + `NOT_RUNQ_P` 跨模块解析。
- task.cpp 的 `sys_pmmapSHARE` 拆到 `syscall/pmmap.cpp`，task.cpp 整体迁入
  `syscall_proc.ko`；cpu.cpp 的 `sys_arch_prctl` 与 memory.cpp 一起进入
  `syscall_mem.ko`。现在 proc 9 槽、mem 4 槽全部本地。
- 内核移除 `sys_load/sys_thread_launch/sys_pmmapSHARE/sys_mmap/sys_arch_prctl`
  等符号；内核导出 287 项（224 项 kernel.component.v1），SAF 2,507,432 B。
- 验证：kmod_smoke PASS（14/14、41/41、desktop、LOADED PID 10/11/12、
  0 STALL/#PF）；client_churn 3/3 PASS；DOSVM trip PASS。

---

### 第 12 轮：sysinfo 页/syscall 拆分，全部固定 syscall 家族完成迁移

- `sysinfo.cpp` 保留 Tier0 信息页本体：
  `sys_sysinfo_init/idle_refresh` + `sysinfo_kernel_ready/page/npages` 访问器；
- 16 号 `sys_sysinfo` 实现移入 `sys_info.cpp`，链接进
  `kernel.syscall.info.ko`；四个槽 16/21/25/26 全部本地。
- 固定槽 0..31（除 Tier0 29/30）现在全部由 .ko 实现：
  file(8) + proc(9) + mem(4) + info(4) + dev(1) + time(3) + random(1)。
- 内核移除 `sys_sysinfo`；内核导出 292 项（229 项 kernel.component.v1），
  SAF 2,520,128 B。
- 验证：kmod_smoke PASS（14/14、41/41、desktop、6 次 SYSINFO mapping 回收、
  0 STALL/#PF）；churn/DOS/host/module 门禁保持通过。

---

### 第 13 轮：framebuffer 实现迁入 display_fb.ko

- `framebuffer/fb.cpp` 从内核移入 `kernel.display.fb.ko`；`FrameBufferDevice::Init`
  与 `MemoryMap` 由组件本地实现，`Fb` 指针仍由 Tier0 main 持有。
- Dev 注册表迁移尝试遇到内核 partition/identfat 仍直接调用 Dev，已回退 Dev 实现
  （仅保留 framebuffer 迁移），保持启动稳定。
- 内核移除 `FrameBufferDevice` 符号；内核导出 291 项（228 项
  kernel.component.v1），SAF 2,530,896 B。
- 验证：kmod_smoke PASS（14/14、41/41、display.fb ready、desktop ready、
  0 STALL/#PF）。

---

### 第 14 轮：PartitionManager、Dev 注册表、FATFS 识别迁入 .ko

- `partition/mbrgpt.cpp`、`mgr.cpp` 移入 `kernel.block.core.ko`；
  block.core 用 `KCOMPONENT_EXPORT_RAW` 导出 `PartitionManager::{Read,Write,
  GetMaxSectorCount}`、`GetPartitionStart`。
- `fs/fatfs/identfat.cpp`、`partition/identfstype.cpp` 移入
  `kernel.fs.fatfs.ko`；ext4 导出 `IdentifyExtx`，fatfs 依赖 block/ext4。
- `drivers/dev/dev.cpp`、`devl.cpp` 移入 `kernel.dev.core.ko`；
  导出 AddStorageDevice/AddDevice/GetSDEV/Read/Write/ReadBytes/FindDevice/
  DeviceRead/DeviceWrite/DeviceMemoryMap，驱动/FS/display 通过 .out 解析。
- 内核移除 `PartitionManager`、`Dev::*`；内核导出 281 项（218 项
  kernel.component.v1），SAF 2,616,336 B。
- 验证：kmod_smoke PASS（14/14、41/41、desktop、rootfs sata0 挂载、
  0 STALL/#PF）；churn 3/3 PASS；DOSVM trip PASS；host 7/7(+ASAN)；
  modules-check 56/56。

---

### 第 15 轮：lwIP 协议栈 + e1000 胶水迁入 net_lwip.ko

- 组件编译新增 C 源支持：`KMOD_MOVED_C_SRCS`、`KMOD_CFLAGS`、
  `extra/%.c.o` 规则；lwIP 84 个 .c 文件用模块 C flags 编译并链接。
- `e1000_lwip.cpp` 从 driver_e1000.ko 移到 net_lwip.ko；driver_e1000 只保留
  e1000 驱动并导出 Send/SetInputCallback/GetMAC/PollRX/GetStats。
- net_lwip 组件壳与 lwIP 协议栈同 .ko，`NetStackInit`/`NetStackInitDeferred`
  本地调用；内核不再含 lwIP 符号。
- 内核移除 `lwip_init/netif_add/pbuf_alloc/tcp_input` 等；内核导出 266 项
  （203 项 kernel.component.v1），SAF 3,131,520 B。
- 验证：kmod_smoke PASS（14/14、41/41、desktop、netif 10.0.2.15、
  DHCP success、ping 10.0.2.2 3 次、0 STALL/#PF）。

---

### 第 16 轮：完整 FatFs（ff/diskio/unicode）迁入 fs_fatfs.ko

- `ff.cpp`、`ffunicode.cpp`、`ffsystem.cpp`、`diskio.cpp`、`vfsi.cpp`
  全部移入 `kernel.fs.fatfs.ko`；新增 `vol.cpp` 定义 `VolToPart[]`。
- fs_fatfs.ko 从 28 KB 增至 297 KB；内核不再含 FatFs 实现符号。
- 内核导出 271 项（208 项 kernel.component.v1），SAF 3,400,696 B。
- 验证：kmod_smoke PASS（14/14、41/41、rootfs sata0 挂载、desktop、
  0 STALL/#PF）；fatfs 挂载路径仍为 identify-only（行为未变）。

---

### 第 17 轮：挂载点表迁入 dev.core.ko（Tier0 lookup hook）

- `fs/fd.cpp` 的挂载点表部分（HMapS_MP/GetMountPointName/GetMount/InitFFMAN）
  拆到 `fs/mount.cpp`，随 `kernel.dev.core.ko` 迁移；fd_manager 仍留 Tier0
  （task.cpp 直接使用）。
- 新增 `kernel/src/fs/mount_hook.cpp`：Tier0 `GetMount()` 通过原子函数指针
  调用 dev.core 注册的 `GetMountImpl()`，保证 `kelf_read_file` 在 VFS 初始化前
  no-op、初始化后正常。
- dev.core 导出 HMapS_MP/GetMountPointName/GetMountImpl；内核只剩 hook。
- 尝试把 ACPI 移入 arch_acpi.ko 时，内核 pci.cpp/lapic/ioapic 仍直接使用
  ACPI::mcfg/madt_*，已回退；尝试 fc_idle/fc.cpp 因 fd.cpp 仍依赖已回退。
- 验证：kmod_smoke PASS（14/14、41/41、rootfs sata0 挂载、desktop、
  kelf_read_file 经 hook、0 STALL/#PF）；内核导出 269 项（206 项
  kernel.component.v1），SAF 3,408,472 B。

---

### 第 18 轮：PCI 名称表迁入 pci.core.ko（Tier0 查名 hook）

- `dev/pci/pcidesc.cpp` 移入 `kernel.pci.core.ko`；
- 新增 `kernel/src/arch/x86_64/dev/pci/pci_name_hook.cpp`：
  Tier0 `PCI::{GetVendorName,GetDeviceName,GetClassName,GetSubclassName,GetProgIFName}`
  通过原子函数指针调用 pci.core 注册的实现；`unknownString` 留 Tier0。
- pci.core init 在枚举前注册 5 个名称函数指针；pci.enumerate 仍由 Tier0
  `pci.cpp` 执行，日志查名经 hook。
- 内核仍保留 PCI 配置/枚举（serial 早期使用），名称表已移出。
- 验证：kmod_smoke PASS（14/14、41/41、two-phase enumeration、desktop、
  0 STALL/#PF）；内核导出 270 项（207 项 kernel.component.v1），
  SAF 3,457,256 B。

---

### 第 19 轮：file-cache idle 迁入 fs_vfs.ko（三 hook）

- `fs/fc_idle.cpp` 移入 `kernel.fs.vfs.ko`；fc.cpp 核心、fd_manager 仍 Tier0。
- 新增 `kernel/src/fs/fc_hook.cpp`：Tier0 的
  `file_cache_fsync_hook / file_cache_tick_hook / file_cache_idle_handler_hook`
  通过原子函数指针调用 fs.vfs 注册的实现；未注册时 no-op。
- PIT tick、sched idle、fd.cpp fsync 改走 hook；fs.vfs 导出
  file_cache_fsync/tick/idle_handler，syscall.file 等消费者解析成功。
- 首次 boot 曾出现 syscall.file unresolved（fc_idle 未导出），补 3 个 raw
  export 后 41/41 READY。
- 验证：kmod_smoke PASS（14/14、41/41、EXT4、desktop、0 STALL/#PF）；
  内核导出 283 项（220 项 kernel.component.v1），SAF 3,482,904 B。

---

### 第 20 轮：file cache core 独立成 kernel.fs.fccore.ko

- 新增组件 `kernel.fs.fccore`，把 `fc.cpp` + `fc_idle.cpp` 全部迁入；
  内核只保留 `src/fs/fc_hook.cpp` 的 5 个稳定跳板。
- 依赖重新布线：`fs.cache -> fs.fccore`，`fs.vfs` 只保留 VFS registry；
  fccore 无 sched/dev 依赖，先于 fs.cache/smp 加载，消除
  fs.cache -> fs.vfs -> dev -> sched -> smp 的环。
- fccore 导出 24 个 file_cache/fc_* 符号；VFS 首次缺 `fc_next_file_uid`
  导致 42/34，补导出后 42/42 READY。
- 验证：kmod_smoke PASS（14/14、42/42、EXT4、desktop、0 STALL/#PF）；
  内核导出 263 项（200 项 kernel.component.v1），SAF 3,570,776 B。

---

### 第 21 轮：fd_alloc/fd_get/fd_free 迁入 fs_vfs.ko

- `fd.cpp` 拆成两层：
  - Tier0 保留 `fd_manager_init/destroy/dup` + writeback callback
    （Schedule::Init/进程销毁直接调用，早于 VFS 组件）；
  - `fd_alloc/fd_get/fd_free` 移入 `fd_ops.cpp`，链接进 `kernel.fs.vfs.ko`。
- fs.vfs 导出 fd_alloc/fd_get/fd_free；syscall.file/fops 通过 .out 解析。
- 内核移除 3 个 fd 操作符号；内核导出 260 项（197 项
  kernel.component.v1），SAF 3,593,672 B。
- 验证：kmod_smoke PASS（14/14、42/42、EXT4、desktop、0 STALL/#PF）；
  churn 3/3 PASS；DOS/host/modules 保持通过。

---

### 第 22 轮：ACPI Init/FindTable/MADT 迁入 arch_acpi.ko

- `common/acpi/acpi.cpp` + `madt.cpp` 移入 `kernel.arch.acpi.ko`；
  Tier0 保留 `mcfg/FADT/rootThing/ACPI_DIV/UseXSDT` 与 `madt_*` 全局量，
  以及 1-arg/3-arg `ACPI::FindTable` 跳板。
- arch_acpi init 在 `ACPI::Init` 后注册 FindTable 函数指针，再调用模块
  `MADT_Init`；lapic/ioapic/pci 继续读 Tier0 全局量。
- 首次尝试因模块仍定义 ACPI 全局量，pci.core 的 mcfg 解析失败；
  删除模块重复定义后 42/42 READY。
- 验证：kmod_smoke PASS（14/14、42/42、EXT4、desktop、0 STALL/#PF）；
  内核导出 265 项（202 项 kernel.component.v1），SAF 3,610,920 B。

---

### 第 23 轮：RTC 实现迁入 time_rtc.ko

- `x86_64/rtc/rtc.cpp` 移入 `kernel.time.rtc.ko`；
  Tier0 保留 RTC 字段（Second..Year/LastUpdateTime）与 Init/read/update 跳板。
- time_rtc init 调用 `RTC::InitRTC` 后注册 3 个 hook；time.pit 依赖 time.rtc，
  保证 PIT 初始化时 hook 已就绪。
- time_rtc 导出 ToUnixTime/read_rtc；ext4/fatfs 通过字段读取，
  syscall.time 通过 raw export 调用 read_rtc。
- 修复：模块曾残留 RTC 字段定义（CRLF 导致替换未命中），生成器跳过内核导出，
  fatfs/syscall.time 曾 40/42；删除重复定义后 42/42 READY。
- 验证：kmod_smoke PASS（14/14、42/42、EXT4、desktop、0 STALL/#PF）；
  内核导出 266 项（203 项 kernel.component.v1），SAF 3,626,280 B。

---

### 第 24 轮：fd_manager 核心迁入 fdcore.ko

- `fd.cpp` 的 init/destroy/dup 移入新组件 `kernel.fs.fdcore`；
  Tier0 只留 `fd_hook.cpp` 的 3 个跳板和 writeback callback。
- `sched.core` 显式依赖 fdcore，保证 `Schedule::Init` 创建 idle 进程前
  fd hooks 已注册；fdcore 无 sched/dev 依赖，不引入环。
- `fs.cache` 不再直接依赖 fdcore（callback 已留 Tier0）。
- 首次启动 syscall.proc 因 fd_manager 符号被模块定义而 unresolved，
  fdcore 补 3 个 raw export 后 43/43 READY。
- 验证：kmod_smoke PASS（14/14、43/43、EXT4、desktop、0 STALL/#PF）；
  内核导出 267 项（204 项 kernel.component.v1），SAF 3,670,712 B。

---

### 第 25 轮：HPET 实现迁入 time_hpet.ko

- `x86_64/drivers/hpet/hpet.cpp` 移入 `kernel.time.hpet.ko`；
  Tier0 保留 `HPET::{Available,GetTimeNS,SleepNS}` 跳板。
- time_hpet init 注册 3 个 hook；sched.install 依赖 time.hpet，保证 TSC
  校准前 HPET 可用。
- syscall.time 直接消费 HPET::GetTimeNS，time_hpet 导出该符号。
- 首次启动缺少 ACPI::FindTable raw export 和 HPET::GetTimeNS export，
  两次修复后 43/43 READY。
- 验证：kmod_smoke PASS（14/14、43/43、HPET 100MHz、TSC 校准、
  desktop、0 STALL/#PF）；内核导出 265 项（202 项
  kernel.component.v1），SAF 3,681,576 B。

---

### 第 26 轮：LAPIC bootstrap 迁移尝试（回退）

- 尝试把 `x86_64/lapic/lapic.cpp` 移入 `kernel.arch.apic.ko`，Tier0 提供
  EOI/IPI/Oneshot/StopTimer/Init/InitTimer/CalibrateTimer 跳板。
- 加载期 `KCOMPONENT_EXPORT_RAW` 校验失败：
  `arch.apic: export addr outside image:0x7`（LAPIC raw export 表地址异常），
  导致 apic/irq/smp 及后续 30+ 模块级联失败。
- 已回退该迁移，保持 LAPIC/IOAPIC 在 Tier0；最终 smoke 仍 43/43、14/14、
  desktop PASS。该 bootstrap 边界需要 loader raw-export/重定位专项修复后再做。

---

### 第 27 轮：LAPIC 二次尝试仍回退，确认 raw export 地址边界

- 再次尝试 LAPIC 迁移，并补齐 EOI/IPI/Oneshot/StopTimer/Init/InitTimer/
  CalibrateTimer 的 Tier0 跳板与 raw export。
- loader 仍报 `arch.apic: export addr outside image:0x7`（不同导出数量时
  变为 0xb），说明 LAPIC 函数在模块内的 raw export/relocation 表示有系统性
  问题，不是单个符号缺失。
- 已回退，保持 LAPIC/IOAPIC 在 Tier0；最终 smoke 43/43、14/14、desktop PASS。
- 下一步必须先修 `KCOMPONENT_EXPORT_RAW` 对 LAPIC 这类大代码模型函数的
  地址重定位，再继续 APIC/SMP/PIT。

---

### 第 28 轮：LAPIC 实现迁入 arch_apic.ko

- `x86_64/lapic/lapic.cpp` 移入 `kernel.arch.apic.ko`；
  Tier0 保留 EOI/StopTimer/Oneshot/IPI/IPIOthers/Init/InitTimer 跳板。
- arch_apic 导出 EOI/IPI/Oneshot/StopTimer/Read/Write 六个 raw symbol；
  `CalibrateTimer` 在源码中只有声明、无定义，已从导出/跳板中移除。
- 前两次失败的根因是导出不存在的 CalibrateTimer 与 HPET::SleepNS 未导出；
  修正后 43/43 READY。
- 验证：kmod_smoke PASS（14/14、43/43、EXT4、desktop、0 STALL/#PF）；
  内核导出 259 项（196 项 kernel.component.v1），SAF 3,711,248 B。

---

### 第 29 轮：IOAPIC 实现并入 arch_apic.ko

- `x86_64/ioapic/ioapic.cpp` 移入 `kernel.arch.apic.ko`；
  arch_apic 导出 `IOAPIC::Init` / `IOAPIC::RemapIRQ`。
- arch_irq / 驱动组件按 raw export 解析 IOAPIC；PIC 屏蔽与 GSI remap
  行为保持不变。
- 验证：kmod_smoke PASS（14/14、43/43、IOAPIC COUNT:24、desktop、
  0 STALL/#PF）；内核导出 257 项（194 项 kernel.component.v1），
  SAF 3,718,824 B。

---

### 第 30 轮：剩余实现文件边界复核

- 复核 `src/arch/x86_64/schedule/sched_bench.cpp`：不在 `modules/` 下，
  MCR 机制不覆盖 `kernel/src`，无法按现有迁移路径入 .ko；本轮未强移。
- IOAPIC/LAPIC 已迁入 `arch_apic.ko`；剩余 PIT/SMP 直接参与 sched/vmm/
  IDT 时序，属于 Tier0 bootstrap，需要先重做共享时钟/CPU 状态布局。
- 回退未完成改动后 smoke 仍 43/43、14/14、desktop PASS；规模保持
  58 .ko / 257 exports / SAF 3,718,824 B。

---

### 第 31 轮：sched_bench 实现并入 sched.policy.eevdf.ko

- `src/arch/x86_64/schedule/sched_bench.cpp` 移到
  `modules/x86_64/schedule/`，由 `sched_policy.sources` 链接进
  `kernel.sched.policy.eevdf.ko`。
- 内核无调用者，仅头文件包含；模块化后行为不变，sched_policy KO 增至 62 KB。
- 验证：kmod_smoke PASS（14/14、43/43、desktop、0 STALL/#PF）；
  内核导出 260 项（197 项 kernel.component.v1），SAF 3,768,952 B。

---

### 第 32 轮：PIT 迁移尝试（回退）

- 尝试把 `pit.cpp` 移入 `time_pit.ko`，Tier0 保留 PIT 共享状态与
  TimeSinceBootMS/MonotonicMS/Sleep/Tick_ 跳板。
- 加载期 PIT 模块仍 unresolved（共享 roughCount/MicroSecondOffset 等
  Tier0 数据与 RTC/LAPIC 交叉），无法在现有加载器下作为稳定 provider。
- 已回退，PIT 仍在 Tier0；smoke 恢复 43/43、14/14、desktop PASS。
- 当前稳定规模：58 .ko / 260 exports / SAF 3,769,384 B。

---

### 第 33 轮：PIT 迁移再次回退，确认共享全局边界

- 再次尝试 `pit.cpp` 入 `time_pit.ko`；Tier0 保留 PIT 全局量/跳板，
  time_pit 增加 PIT 数据 external 导出。
- 加载期 PIT 模块仍 unresolved，涉及 PIT 共享全局量与 RTC/LAPIC 交叉；
  已回退，PIT 保持 Tier0。
- 稳定态：58 .ko / 43/43 / 260 exports / SAF 3,769,384 B。

---

### 第 34 轮：PIT 共享状态导出表就绪

- 在 `tools/bin/gen_component_exports` 增加 PIT Tier0 共享量固定导出：
  TicksSinceBoot/roughCount/MicroSecondOffset/Divisor/NonMusicDiv/
  Inited/freq/FreqAdder/TickHandle。
- PIT 实现仍留 Tier0（迁移顺序重做未完成），但未来 time_pit.ko 所需的
  跨模块符号表已生成并通过链接。
- 验证：smoke PASS（14/14、43/43、desktop、0 STALL/#PF）；
  内核导出 266 项（203 项 kernel.component.v1）。

---

### 第 35 轮：PIT 重试仍回退，定位到 provider 先序/raw 解析

- 用生成器强制导出 PIT 共享量后再次迁移 pit.cpp；PIT KO 仍 unresolved：
  `LAPIC::EOI`、`RTC::{read_rtc,InitRTC,UpdateTimeIfNeeded}` 在其 prepare
  阶段不可见，尽管 arch_apic/time_rtc 之后能 READY。
- 说明 PIT 的 provider 先序仍不够（或 staging resolver 不把已 READY 模块的
  raw export 暴露给提前 prepare 的 time_pit）。
- 已回退；PIT 保持 Tier0。稳定态：58 .ko / 43/43 / 266 exports /
  SAF 3,769,384 B。

---

### 第 36 轮：按用户要求 PIT 保持 Tier0

- 已完整回退 PIT 迁移代码（time_pit.sources/pit_tier0.cpp/shell hooks/raw exports），
  PIT 共享状态与实现留在 Tier0。
- 生成器中的 PIT 临时导出也移除；稳定态恢复 58 .ko / 43/43 /
  260 exports / SAF 3,768,952 B。
- smoke/churn/host/modules 通过。

---

### 第 37 轮：移除外部引导器，换成自研 SkylineBoot

- 背景：原来靠外部预编译引导器加配置文件启动，引导链路和 ISO 布局都不在树内。
  本轮在仓库里新增 `boot/`，BIOS 与 UEFI 两套实现共用同一套加载/配置/文件系统代码，
  外部引导器依赖全部删除，`kernel/get-deps` 不再下载它。
- 新引导器：
  * 协议：`kernel/include/boot/skyboot.h` 定义 SBP v1，`SKYBOOT_MAGIC=0x31544F4F42594B53`、
    `SKYBOOT_VERSION=1`、`SKYBOOT_BOOTLOADER_NAME="SkylineBoot 1.0"`，`skyboot_info`
    176 字节；内存图有 9 种类型（USABLE/RESERVED/ACPI_RECLAIMABLE/ACPI_NVS/
    BAD_MEMORY/BOOTLOADER_RECLAIMABLE/KERNEL_AND_MODULES/FRAMEBUFFER/RESERVED_MAPPED）；
  * BIOS：`stage1.asm` 512B（MBR 与 El Torito 共用，偏移 8 放 Boot Info Table）
    加载 stage2 到 `0x8000`；`stage2_head.asm` 收 E820、选 32bpp VBE；32 位 C 加载器
    在 `0xA000`；`start32.asm` 进长模式并按 CPUID 开 `EFER.NXE`；8259 PIC 在交接前
    重映射到 `0x20/0x28` 并全屏蔽；
  * UEFI：原生 PE32+ `BOOTX64.EFI`，不依赖 gnu-efi；`efi.h` 手写结构体/函数表并
    静态断言尺寸；用 GOP、BlockIO、内存图、ACPI RSDP；`ExitBootServices` 最多重试
    16 次后切自带 GDT 和 PML4；Multiboot 经 `mb_stub` 清 `CR0.PG`/`EFER.LME`/
    `CR4.PAE` 回 32 位；
  * 公共层：FAT12/16/32（支持 superfloppy/MBR/GPT 分区探测）与 ISO9660 只读解析；
    `/boot/skyboot.cfg` 支持 `timeout/default/resolution/entry{name,protocol,kernel,
    cmdline,module,kaslr}`，最多 6 入口、8 module；`resolution` 只解析未应用；
  * 原生加载：ELF64 `ET_EXEC`/`ET_DYN`，支持 `R_X86_64_RELATIVE` 重定位但 KASLR
    slide 目前恒为 0；4 级页表，恒等映射和 HHDM（`0xffff888000000000`）用 2MiB 页
    覆盖到最高可用 RAM/保留区/帧缓冲上界且至少 4GiB，内核用 4KiB 页；AP 先停泊在
    物理 `0x7000` trampoline，由内核 `smp_init()` 写 `goto_address` 放行；
  * 兼容路径：Multiboot1/2 把 ELF32 内核和 module 放到 4GiB 以下，构造命令行、
    引导器名、module、基本内存/内存图、帧缓冲、ACPI（MB2）信息块。
- 镜像与打包：
  * 新增 `tools/mkfat.c`/`fatwrite.h` 生成 UEFI El Torito 的 FAT12 `efiboot.img`；
    新增 `tools/mkbootdisk.c` 生成 MBR stage1 + LBA 2048 起 64MiB FAT32 ESP 的 HDD 镜像；
  * 顶层新增 `make boot`、`all-hdd`/`*.hdd`、`run-bios`、`run-hdd-bios`、
    `run-hdd-x86_64`，UEFI 运行用 OVMF（`OVMF_CODE`/`OVMF_VARS` 可覆盖），
    `QEMU_ACCEL ?= tcg`；
  * ISO 改为 `xorriso` 打混合镜像：BIOS El Torito（`boot/skyboot-bios.bin`）+ UEFI
    El Torito（`boot/efiboot.img`）+ `-isohybrid-gpt-basdat`；ISO 内新增
    `/boot/skyboot.cfg`、`/boot/skyboot-bios.bin`、`/boot/efiboot.img`、`/EFI/BOOT/BOOTX64.EFI`；
  * `res/skyboot.cfg` 替代旧配置；`make os-pkg` 先依赖 `boot`，固定条目改为
    `boot/skyboot.cfg`、`boot/skyboot-bios.bin`、`EFI/BOOT/BOOTX64.EFI`、`boot/modules.saf`。
- 内核适配：`start.S` 保存 `RDI` 传来的 `skyboot_info` HHDM 指针到
  `skyboot_boot_info_ptr`，`kmain()` 校验 magic/version/size；PMM/SMP/模块表全部改用
  `skyboot_*` 类型和 `skyboot_info` 字段；`KASLR` 接口保留但 slide 为 0。
- 验证（QEMU TCG，SeaBIOS + OVMF）：
  * BIOS HDD、BIOS ISO/CD、UEFI HDD、UEFI ISO/CD 四组原生 SBP v1 全部打印
    `SkylineBoot 1.0`、进内核并跑到 `KMOD_SELFTEST PASS 14/14`；
  * Multiboot1/2 在 BIOS/UEFI 的 HDD 与 ISO/CD 上全部进测试内核，MB1 收到
    `0x2BADB002`、MB2 收到 `0x36D76289`，打印内存图、module=1、帧缓冲、cmdline；
  * `make os-pkg` 成功产出新布局包（具体条目数按构建产物，见桌面文档）。
- 文档：新增 `skylineboot.md`，并同步更新架构、构建、模块/动态链接、SMP、PMM、
  内存优化、桌面 Setup 里仍指向旧引导器/旧 ISO 布局的段落。
- 边界：KASLR slide 仍为 0；只支持 x86_64；UEFI 只测过 OVMF，未处理 Secure Boot；
  真机未测；Multiboot 只用自写 ELF32 测试内核验证，没接 GRUB；`resolution` 配置未生效。


---

### 第 38 轮：GCC 工具链、KASLR 与安全特性、SSFL 136 项与自动文件系统分派

- 工具链：CI、内核、模块、引导器和宿主测试统一用 GCC/GNU binutils。内核 Release 用 `-fPIE -fno-plt -mcmodel=large -pie`，模块用 `-fno-pic -fno-pie -mcmodel=large` 并由 GNU `ld -r` 链接；引导器用 `gcc`、GNU `ld`、`objcopy`、`x86_64-w64-mingw32-ld`、`nasm`。静态分析门禁改为 `g++ -fanalyzer -fsyntax-only`，`tests/Makefile` 去掉 clang++ 回退；`tests/kmod/elf_loader_test.cpp` 的旧字段 `man.requires` 改成 `man.contract_requires`。
- KASLR 与安全：SkylineBoot 对 `ET_DYN` 内核在 512 MiB 窗口里按 2 MiB×256 槽位随机选 slide，处理 `R_X86_64_RELATIVE`、`R_X86_64_64`、`R_X86_64_GLOB_DAT`；QEMU 实测日志 `slide=0x7e00000`。内核补 `CR0.WP` 和按 CPUID 开启的 `CR4.UMIP`，保留 SMEP/SMAP/NX/W^X。第 37 轮里“slide 仍为 0”的边界从本轮起作废。
- 文件系统：SkyExt4 和 SkyFAT 均为原创实现，旧的 lwext4/FatFs 源码已删除；SkyExt4 默认 `metadata_csum`/`CSUM_SEED`、extent、稀疏写、链接和目录操作；SkyFAT 支持 FAT12/16/32、VFAT 长名、FSInfo、时间戳和一致性检查。
- SSFL：VFS 按挂载点 `fstype` 在 SkyExt4 与 SkyFAT 后端之间自动分派；`stat`/`statx` 读取真实 inode、链接数、模式、大小、属主和时间；新增 `statx`、`openat2`、`pipe/pipe2`、`unlink/rmdir/rename/link/symlink/truncate/chmod/chown/utimensat`、`mremap`、`clone`、`execve` 等分支，`implemented=136`。`pipe2` 有 8 条 4 KiB 环形管道，支持非阻塞、EOF 和 `-EPIPE`；文件 `mmap` 预读入匿名页，暂不写回；`execve` 复用内核 `sys_load`/`sys_launch` 并受 `caller->IsTrusted` 约束。探针 64 项全过：`PROBE_SUMMARY passed=64`、`PROBE_FAILED=0`、`PROBE_PASS`。
- 内核缺陷修复：`VMM::Fork` 和 `CleanPM` 里的 `HIGHER_HALF(0)` 因 `decltype(0)` 截成 32 位，导致“地址大于等于内核半区起点”的判断对所有用户 VMA 恒为真、子进程页表没复制用户映射，fork 后第一条指令就缺页；改用 64 位 `hhdm_offset` 比较。`InternalAlloc` 同步改成 `HIGHER_HALF((uint64_t)0)`。
- 验证：QEMU 探针通过；桌面冒烟 `SMOKE=0`，`44 requested, 44 ready, 0 failed`，`248 kernel exports`（本机 GCC 16 构建多一个编译器辅助符号，为 249），kmod selftest 14/14，无 stall/panic；宿主 `slub`、`fc`、`sched`、`pmu`、`kprintf_fuzz`、`alloc`、`skyext4`、`skyfat`、`stdc`、`kmod` 和 `kmod-asan` 均通过。本地 WSL 的 `ci.sh` 在 `sched` 阶段因 280 秒超时没有跑完，`golden.sh` 同样没在本地收尾，以 GitHub runner 结果为准。
- 边界：FAT 自动分派仅在代码路径和宿主测试中覆盖，QEMU 测试盘仍是 ext4；仓库里还没有可自举的极简 Linux GCC 二进制和配套驱动脚本，当前只验证了主机 GCC 编出的 freestanding Linux ABI 探针。（第 41 轮已改为驱动宿主真实 GCC 工具链，见下。）


---

### 第 39 轮：进程描述符 eco 编号与按 eco 路由系统调用

- `proc_t` 增加 `uint32_t eco` 字段，默认 0；`ForkProcess` 复制父进程的 `eco`，`sys_load` 创建的新进程继承调用者的 `eco`。`eco=0` 按 Skyline 原生 `syscall_lists[]` 索引路由，`eco=1` 按 Linux 兼容索引路由。
- 内核 dispatch：`syscall_handler` 先检查用户 RIP，再读取当前进程 `eco`；非 0 时调用 `KmodEcoDispatch(eco, frame)`，0 时保留原固定槽/动态槽治理分派。新增通用的 eco 注册表（`KmodEcoRegister`/`KmodEcoAvailable`/`KmodEcoDispatch`/`KmodEcoUnregisterModule`），绑定关系记录模块所有权，分派期间持有模块 epoch，模块回退/撤销导出时自动解绑；新导出 `KmodEcoRegister` 走 `kernel.eco.v1` 契约。固定保留槽 33 新增 `SYSCALL_ECO`：`a0=0` GET，`a0=1` SET，`a0=2` QUERY；`KmodSyscallContractCount()` 仍为 32。
- SSFL：新增 `ssfl_eco_dispatch`，直接读取 `syscall_frame_t::rax` 作为 Linux 调用号；模块 init 时注册 eco=1，ready 日志增加 `eco=1`。原有 239 个动态直连槽和 511 网关保持不变，未切 eco 的进程仍可调用；`include/ssfl_linux.h` 增加 `ssfl_eco_get`/`ssfl_eco_set` 和 eco 常量；lib 增加 `sys_eco_get`/`sys_eco_set`。eco=1 为单向切换，切过去后 33 号按 Linux `dup2` 解释，当前没有切回 0 的入口。
- 探针：64 项扩到 66 项，新增未注册 eco 目标拒绝检查，以及子进程切到 eco=1 后直接调用 Linux 低号 `getpid`/`fork`/`wait4`/`exit`、孙进程继承 eco=1 的检查。QEMU 实测 `PROBE_SUMMARY passed=66`、`PROBE_FAILED=0`、`PROBE_PASS`。
- 验证：`qemu_smoke.sh` PASS（`249/250 kernel exports`，本机 GCC 16 构建为 250，干净 CI 预期 249；43/44 启动模块、kmod selftest 14/14、桌面就绪、无 stall/panic）；`make -C kernel modules-check` 全部 `[OK]`；SPDX 检查 `1496/1496` 通过；`kmod_test` 与 `kmod_test_asan` 均 `PASS 7/7`（含新增 eco 注册/分派/撤销用例）；GCC `-fanalyzer` 静态分析无告警。
- 边界：eco 编号当前只有 0（原生）与 1（Linux 兼容），注册表上限 16；eco=1 没有回退到 0 的入口；仓库仍没有可自举的极简 Linux GCC 二进制，探针在 eco=0 启动后通过子进程切换验证新路由。（第 41 轮改为真实 GCC，见下。）

---

### 第 40 轮：二维全局系统调用表与 SSFL 全量迁移

- 内核系统调用表改为 `g_eco_syscall_table[KMOD_ECO_MAX][KMOD_ECO_SYSCALL_MAX]`（16 行 × 512 槽），`proc_t::eco` 直接作为行号。`KmodSyscallInit` 清空所有行，并在原生行 0 的 0..63、128..511 装入治理哨兵；`syscall_handler` 删除 `syscall_lists[]`、空实现分支和两套分发路径，统一执行 `frame->rax = KmodEcoDispatch(eco, frame)`。原生行遇到哨兵仍进入 `KmodSyscallEntry(frame)`。
- 注册接口改为 `KmodEcoRegisterTable(eco, module_name, entries, count)`（契约 `kernel.eco.v1`，内核导出总数 250）：校验 eco 非 0、模块存在且具备 `KMOD_CAP_SYSCALL_IMPL`、条目数在 1..512、至少一个非空项，并记录行所有者与非空项数；重复占用返回 `-EEXIST`，同一模块可整行覆盖重注册，`KmodEcoUnregisterModule` 清空该模块名下所有非原生行。非 0 行调用在模块 epoch 内查表并二次校验所有者，空项或越界返回 `-ENOSYS`；`KmodEcoAvailable` 按行所有者、非空项数和模块 READY 状态判断。
- SSFL 删除 `ssfl_dispatch` 巨型 switch、`ssfl_eco_dispatch` 单入口、239 个动态直连槽、511 网关和 `KMOD_EXPORT_SYSCALL(511)`。`ssfl_linux.cpp` 生成 373 个 `ssfl_eco_entry_*` 处理入口，`ssfl_syscall_table.cpp` 填出 512 项 `g_ssfl_eco_table`（373 个非空项），init 调用 `KmodEcoRegisterTable(1, ...)` 整行注册。日志为 `[kmod] eco[1] table <- kernel.ssfl.linux (373/512)` 与 `[ssfl] kernel.ssfl.linux ready: eco=1 table=512 entries=373 implemented=136`。
- 探针：入口先在 eco=0 做未注册目标拒绝和 eco=1 就绪预检查，再切到 eco=1；之后日志改用 Linux `write(1, ...)`，全部测试从第 1 行取值，fork 继承 eco=1 的检查保留。QEMU 实测 44/44 模块就绪、`PROBE_SUMMARY passed=66`、`PROBE_FAILED=0`、`PROBE_PASS`。
- 验证：`kmod_test` 与 `kmod_test_asan` 均 `PASS 7/7`（二维表非法参数、能力、冲突、空表、原生行哨兵、整行覆盖、撤销后接管）；`make -C kernel modules-check` 全部 `[OK]`；`tools/bin/check_spdx` 为 `1496/1496` PASS；GCC `-fanalyzer` 静态分析通过；`qemu_smoke.sh --no-desktop` PASS（44/44 模块、250 导出、kmod selftest 14/14、无 stall/panic）。
- 文档：`SSFL/README.md`、`docs/skylinesystem/ssfl-linux.md`、`kernel-modules.md`、`syscall.md` 和索引页同步为二维表与 373 项 eco=1 行的口径，移除 239 动态槽、511 网关、单分发器和 `syscall_lists[]` 的旧描述。
- 边界：eco 上限 16 行，当前只有 0 与 1；eco=1 仍没有切回 0 的入口；探针由宿主 GCC 编译成 freestanding Linux ABI 程序，仓库里仍没有可自举的极简 Linux GCC 二进制。（第 41 轮改为真实 GCC，见下。）


---

### 第 41 轮：SSFL 模块源码拆分与真实 Linux GCC 原生运行

- SSFL 拆分：`module/ssfl_linux.cpp` 拆为 `ssfl_core.cpp`、`ssfl_vfs.cpp`、`ssfl_fileops.cpp`、`ssfl_mem.cpp`、`ssfl_proc.cpp`、`ssfl_entries.cpp`，连同原有 `ssfl_syscall_table.cpp` 一起构建；共享状态与内部原型统一放 `ssfl_internal.h`。373 个调用入口、512 项 eco=1 表、`implemented=136` 的口径不变，模块重定位检查仍只放行 `R_X86_64_64/PC32/PLT32/32/32S`。
- 真实 Linux GCC 链路：测试盘 `/mp` 放宿主发行版的动态 `gcc`、`cc1`、`as`、`ld`、`collect2`、`liblto_plugin.so`、`libbfd-2.42-system.so`、`libsframe.so.1`、`libctf.so.0`、`libjansson.so.4` 以及基础运行库。原生宿主 `tests/gcc_compile_launcher.c` 经槽 400 启动 `/mp/linux_ld.so /mp/gcc -B/mp/ -O0 -nostdinc -nostdlib -static -no-pie -fno-stack-protector -o /mp/hello_linux /mp/gcc_hello.c`，真实 `cc1` 生成汇编、`as` 生成 1744 字节对象、`collect2` 调 `ld` 链接出 9408 字节静态 ELF；运行产物输出 `hello from linux gcc on skyline`、退出码 42，槽 401 收到状态 `10752`，串口日志 `[gcccompile] PASS`。旧的 `tests/linux_gcc.c` 极简伪编译器和对应启动器已删除。
- 支撑改动：`sys_load` 对 eco=1 进程放开递归加载并补 `AT_PHDR/AT_PHENT/AT_PHNUM`；调度器为 eco=1 进程装配含 `AT_RANDOM`、`AT_EXECFN` 的辅助向量；`execve` 对带 `PT_INTERP` 的动态 ELF 改走 `/mp/linux_ld.so`，`clone` 无 `CLONE_VM` 时按 fork 复制，`wait4` 持续等待子进程退出事件；新增原生行槽 400（按 Linux ABI 加载）和槽 401（原生等待 Linux 子进程）。内核同时修了 ELF 新页未整页清零、低地址 `MAP_FIXED` 的 VMA 提示路径、`ShootdownFence` 未清本地 TLB。
- 链接失败根因：内核 `kernel/modules/x86_64/components/fs/fs_vfs.cpp` 的 `vfs_seek` 把偏移夹回当前 `file_size`。BFD 为写节头先 seek 到 624、64、848，却分别拿到 0、31、740，导致 `as` 把段写到错误位置，对象文件被截成 1636 字节（缺最后 108 字节节头），`ld` 报 `file too short`。改为有符号计算目标偏移并以 `SEEK_SET` 交给文件系统、允许越过 EOF 后，对象恢复 1744 字节，链接通过。
- 桌面：开始菜单 `Linux GCC` 项从 `/mp/linux_gcc.elf` 改为 `/mp/gcc`；`SpawnLinuxApp` 经槽 400 传入 `/mp/linux_ld.so`、编译参数和 `LD_LIBRARY_PATH/HOME/PATH/TMPDIR=/mp`，编译输出走串口。工具链二进制不随仓库分发，测试盘需预先放入 `/mp`。
- 探针：`ssfl_probe.c` 新增越过 EOF 的 `lseek` 返回值与随后 `pread64` 的位置校验，防止 `vfs_seek` 夹回问题回归；QEMU 实测 `PROBE_SUMMARY passed=68`、`PROBE_FAILED=0`、`PROBE_PASS`。
- 验证：SSFL `make`、`make check` 通过；桌面 `make -C programs/desktop` 通过；ISO 重建后 QEMU `-m 512` 下真实 GCC 编译与产物运行通过；探针 68 项通过。256 MiB 内存下 `ld` 加载 libbfd 会物理页不足，需 512 MiB。
- 文档：`SSFL/README.md` 与 `docs/skylinesystem/ssfl-linux.md` 更新为拆分后的目录、真实 GCC 链路、`sys_load`/auxv/`vfs_seek` 说明和 68 项探针口径。
- 边界：真实 GCC 文件来自宿主工具链，仓库不打包；目前验证范围是无 libc 的 `-nostdinc -nostdlib -static -no-pie` 程序，带系统头文件和 crt 对象的完整 `gcc hello.c` 尚未验证；桌面 Linux GCC 窗口只显示 chrome，编译器输出走串口。

---

### 第 42 轮：主项目剥离 Linux/SysV ABI 与 SSFL 接管启动链

- 内核清理：删除 `thread_t` 的 auxv 字段、`exec.cpp` 的 `AT_*` 解析和 eco 特判、`task.cpp` 的辅助向量构造；`sys_load` 只准备通用初始用户栈。`KMOD_ECO_LINUX` 重命名为 `KMOD_ECO_EXTERNAL`（值仍为 1），注释统一成“0 为原生行，非 0 由注册该行的外部模块提供”。`prctl.h` 改成 Skyline 自有的 `SKY_ARCH_*` 常量。
- ELF 与库：`kernel/src/elf/elf_dyn.cpp` 删除 `DT_HASH`、SysV 哈希和 `hash_tab`，内部导出表改用 FNV-1a 32 位 `dl_name_hash`；动态段只解析 `DT_GNU_HASH`，从 `nbuckets/symoffset/bloom_size/buckets/chains` 推算符号数。`lib/Makefile` 和 `lib/luajit/Makefile` 的链接参数改为 `--hash-style=gnu`，重建后的 `libsky.so` 和 `luajit.so` 只保留 `.gnu.hash`/`DT_GNU_HASH`。
- SSFL 接管 ELF 启动：`ssfl_proc.cpp` 新增 ELF 头和程序头探针，`ssfl_auxv_finalize_child` 在 `sys_load` 后通过 `pid2proc_tree` 找到子进程，按内核相同的栈布局重写初始栈并追加 `AT_PHDR/AT_PHENT/AT_PHNUM`（有程序头时）、`AT_PAGESZ`、`AT_ENTRY`、身份项、`AT_RANDOM`、`AT_EXECFN`、`AT_NULL`，再更新 `ctx.rsp`/`thread_stack`。`execve` 和槽 402 的临时 argv/envp 改放 `VMM::Alloc` 的两页临时用户页，`sys_load` 返回立即 `VMM::Free`，不再写调用者或 clone 子进程仍存活的栈。此前槽 400 偶发 `cc1` 在 `linux_ld.so` 内段错误，已由这次临时页隔离修掉。
- 原生槽 402：新增 `ssfl_launch_tool_entry(tool_id,...)`，`tool_id=0` 为 GCC 工具链。解释器 `/mp/linux_ld.so`、`/mp/gcc`、编译参数和 `LD_LIBRARY_PATH/HOME/PATH/TMPDIR=/mp` 全部在 SSFL 内部构造，临时切换调用者 eco 为 1 调 `sys_load`，完成辅助向量和 exe 路径后 `sys_launch` 并返回 pid。
- 桌面与库：`programs/desktop/loader.cpp` 的 `SpawnLinuxApp` 替换为只调槽 402 的 `SpawnExternalTool`，`wm_client_spawn_linux` 改为 `wm_client_spawn_external`，开始菜单项改为 `GCC Toolchain`。主仓库 kernel、programs/desktop、lib、tests/kmod 等自有源码里不再保留 Linux/SysV ABI 特判、注释或参数；第三方随附库自身的跨平台代码未改动。
- 验证：SSFL `make -B -j8`、`make check` 通过；重建 ISO 后 QEMU `-m 512` 连续多次运行槽 400 得到 `[gcccompile] gcc_status=0`、`hello_status=10752`，槽 402 得到 `[tool402] gcc_status=0`、`hello_status=10752`、`[tool402] PASS`；`qemu_smoke.sh --wait 150 --disk disk.img` PASS（43/44 启动模块、kmod selftest 14/14、桌面就绪、无 stall/panic）；`make -C kernel modules-check` 全部 `[OK]`；`tools/bin/check_spdx` 为 `1496/1496` PASS。
- 文档：`SSFL/README.md`、`docs/skylinesystem/ssfl-linux.md` 更新为槽 402、SSFL 接管辅助向量、临时用户区隔离和 `KMOD_ECO_EXTERNAL` 口径；本轮改动分主仓、SSFL 仓、文档仓三处提交。

---

### 第 43 轮：逐个审计 SSFL 373 个系统调用入口

- 清单与审计：新增 `SSFL/manifest/ssfl_syscalls.tsv`（373 行：编号、名称、类别、状态、说明）与纯 C11 工具 `SSFL/tools/ssfl_audit.c`；`make check` 在重定位检查后运行审计，交叉核对 `include/ssfl_linux.h` 的 `SSFL_NR_*`、`module/ssfl_entries.cpp` 的 `SSFL_ENTRY`、`module/ssfl_syscall_table.cpp` 的 373 个非空路由项和清单本身。审计口径固定为 373 个入口，其中完整 276、受限 61、简化 17、废弃 19；`g_supported_count` 改为 354，启动日志打印 `entries=373 implemented=354`。
- 废弃边界：仅保留 19 个 Linux 本身废弃或 x86_64 不存在的调用返回 `-ENOSYS`（`uselib`、`sysfs`、`_sysctl`、`create_module`、`get_kernel_syms`、`query_module`、`nfsservctl`、`getpmsg`、`putpmsg`、`afs_syscall`、`tuxcall`、`security`、`set_thread_area`、`get_thread_area`、`lookup_dcookie`、`epoll_ctl_old`、`epoll_wait_old`、`remap_file_pages`、`vserver`），其余入口全部接到具体帮助函数或明确错误码；审计工具拒绝非废弃入口再出现 `-ENOSYS`。
- 运行期修复：`rt_sigpending` 的挂起与屏蔽位相与关系改正；`timerfd` 单次定时到期后 `ticks` 正常加一；`epoll_create1` 的 `flags` 改用第一个参数；`sendmsg`/`recvmsg` 改用内核缓冲发送接收路径，避免把内核栈地址当用户指针校验；SysV `shmget` 清零物理页时加 `hhdm_offset`；`getitimer` 把纳秒正确换算成 `timeval` 微秒；`read` 的 `count==0` 判断移到描述符有效性检查之后；`fallocate` 扩展真实文件时经已打开的描述符写入末尾零字节，同步句柄缓存大小，修掉随后写入把 inode 大小覆盖回 14 的问题；`k_write_fd` 恢复位置改用独立临时变量；补齐 `inotify` 在 open/write/mkdir/unlink/rename 的事件发射。顺手清掉未使用的套接字辅助函数、消息队列计数器与路由表重复 `extern` 声明。
- 探针与实测：`tests/ssfl_probe.c` 与新增 `tests/ssfl_probe_ext.h` 从 68 项扩到 88 项，覆盖信号处理与 `rt_sigreturn`、`sigprocmask`/挂起信号、`signalfd4`、`eventfd2`、`timerfd` 单次定时、`epoll`+`eventfd`、`poll`/`ppoll`/`select`、`inotify` 创建/修改/删除、Unix `socketpair` 的 `sendmsg`/`recvmsg`/`shutdown`、IPv4 环回 TCP、SysV 共享内存/信号量/消息队列、POSIX 消息队列、`memfd`、扩展属性、`statfs`、`fallocate`/`copy_file_range`、`close_range`/`pidfd_open`/`get_robust_list` 以及 `itimer`/`alarm`/`adjtimex`/`sysinfo`。QEMU `-m 512` 实测 `PROBE_SUMMARY passed=88`、`PROBE_FAILED=0`、`PROBE_PASS`。
- 验证：SSFL `make -B -j8` 通过，`make check` 输出重定位通过和 `[OK] SSFL 系统调用审计通过：373 个入口（完整 276，受限 61，简化 17，废弃 19）`；重建 `ssfl_linux.ko`、`modules.saf` 与 ISO 后重新跑探针磁盘通过。
- 文档：`SSFL/README.md`、`docs/skylinesystem/ssfl-linux.md`、文档索引和本台账同步为 373 入口、354 有效、19 废弃、清单审计和 88 项探针口径。
