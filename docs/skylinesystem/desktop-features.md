<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 桌面安装程序、设置与记事本文件对话框

本文记录桌面可用性增强：安装程序、桌面设置 / Lua 配置加载界面、
记事本通过窗口管理器打开的真实文件对话框，以及由 Lua 切换的 Windows/macOS 桌面外壳策略。
桌面内嵌 Lua 仍然是壁纸、窗口主题和外壳策略的执行入口。

## 1. 组成与入口

| 程序/模块 | 位置 | 入口 |
|---|---|---|
| Installer | `programs/installer/` | 桌面全局快捷键 **Ctrl+Alt+I**；或聚焦 Settings 后按 **I** |
| Settings | `programs/settings/` | 桌面启动时自动 spawn（置顶）；**Ctrl+Alt+S** 重新聚焦 |
| Notepad | `programs/notepad/` | 桌面启动时自动 spawn；**Ctrl+Alt+N** 重新聚焦 |
| Wallpaper / 主题 | `programs/desktop/`（LuaJIT 2.1，`/mp/luajit.so`） | 启动时执行 `/mp/desktop.lua`；Settings 可选择其它 `.lua` |

Settings 的 `I` 与 Ctrl+Alt+I 都会让桌面调用 `wm_client_spawn("/mp/installer.elf")`。
首启（`/mp/themes.index` 不存在）时 Settings 显示
`(no themes installed - press I to run Installer)`，避免安装写盘与启动期大量并发
FS 读叠加。

## 2. Installer（安装程序）

`programs/installer/main.cpp` 是动态链接 WM client，启动时先写资源、最后才
`CLIENT_READY`（因此桌面的 spawn 返回时资源已就绪）。重复运行覆盖旧文件并在
UI/串口标记 overwrite。

安装文件（全部在 `/mp/` 根，无需 mkdir）：

| 文件 | 内容 |
|---|---|
| `/mp/themes.index` | `显示名|/mp/路径` 行；Aurora / Ember / Mint / macOS / Windows |
| `/mp/theme_aurora.lua` | 脚本自绘壁纸（0x102040→0x7A2F6E + 极光带/星点）+ `sky.set_window_style{...}` |
| `/mp/theme_ember.lua` | 0x2A0F14→0x9C3B2E + 余烬/火星，radius=6 |
| `/mp/theme_Mint.lua` | 0x0F2A24→0x2E7A5E + 棋盘/叶脉，radius=18 |
| `/mp/theme_macos.lua` | 0x141B33→0x4A2A5C + 柔光/山脊，`sky.set_desktop_policy{shell="macos"}`，radius=12 |
| `/mp/theme_windows.lua` | 0x0B2A5E→0x2D7BD0 + Fluent 花瓣，`sky.set_desktop_policy{shell="windows"}`，radius=12 |
| `/mp/files.index` | Notepad Open 列表：`desktop.lua` / 3 个原有主题 / `notes.txt` / macOS 与 Windows 主题 |
| `/mp/notes.txt` | 示例笔记（UTF-8） |

主题脚本只使用预置的 `wallpaper` FrameBuffer 变量（`width/height/format` +
`fill/pixel/hline/vline/rect/size`）自己绘制壁纸，调用
`sky.set_window_style{corner_radius,title_color,border_color,separator_color,
paper_color,ink_color,close_color,shadow_alpha}` 设置窗口 chrome，并可按需调用
`sky.set_desktop_policy(...)` 切换外壳形态；C++ 不解析渐变/颜色配置。
安装完成后 Installer 通过命令邮箱请求桌面立即加载 `/mp/theme_aurora.lua`。
外层策略接口的字段与预设见 `lua-desktop.md` 第 3.5 节。

## 3. Settings / `.lua` 配置加载界面

`programs/settings/main.cpp` 是 WM client；内容区显示：

- 当前主题（读 `/mp/selected_theme.txt`，兼容 `显示名|路径` 或只有显示名两种格式）；
- `/mp/themes.index` 中的主题列表（缺失/空时提示去运行 Installer）；
- 选中项路径、底部快捷键与最近一次请求状态。

按键：

| 键 | 行为 |
|---|---|
| Up / Down | 选择（PgUp/PgDn/Home/End 附加滚动） |
| Enter | 写 `/mp/selected_theme.txt`，发送 `SKYWIN_CMD_LOAD_LUA` + 主题路径 |
| R | 发送 `SKYWIN_CMD_RELOAD_DESKTOP`（重载 `/mp/desktop.lua`） |
| I | 发送 `SKYWIN_CMD_SPAWN_INSTALLER` |
| L | 重新读取 `themes.index` / `selected_theme.txt`（列表为空时也会每秒自动重读） |
| Esc | 退出（WM 回收窗口） |

命令通过协议页 client -> WM 命令邮箱传递（`lib/include/graphic/winstyle.h`）：

```
[10] CMD      [11..14] 32-byte arg（/mp/... 路径）      [15] CMD_SEQ
SKYWIN_CMD_LOAD_LUA / SKYWIN_CMD_RELOAD_DESKTOP / SKYWIN_CMD_SPAWN_INSTALLER
skywin_send_command(q, cmd, arg);
```

desktop 在每帧轮询所有 WM client 的 `CMD_SEQ`；收到 `LOAD_LUA` 后：

1. `SkyLuaLoadConfigFile(path)` 关闭旧 `lua_State`、重置窗口样式与外壳策略
   （`SkyStyleReset()` + `SkyPolicyReset()`）、清空壁纸缓冲，重新建立受限库 +
   `wallpaper` 变量并执行新脚本；
2. 用新主题与策略重绘主栏/程序坞、控制台与所有窗口 chrome（内容区像素保存/恢复），
   并调用 `wm_client_apply_policy()` 重算各客户端窗口几何；
3. `Compositor::ForceFullCompose()` 强制下一帧整屏重组（壁纸缓冲指针不变，
   否则增量合成会保留旧壁纸行）。

串口证据：`[desktop] policy: shell=... bar=... bar_h=... dock_h=... controls=... style=... accent=...`、
`[desktop] theme: load path=/mp/theme_xxx.lua rc=0 radius=<n>`，以及重载后的
`[desktop] lua: style ...` / `[desktop] lua: wallpaper: script-painted ...`。

## 4. 记事本打开 / 关闭对话框

`programs/notepad/main.cpp` 不再在自身画布里画浮层，而是通过窗口管理器的对话框协议
请求一个真正独立的顶层窗口（有自己的标题栏、阴影、圆角、关闭键和模态焦点）：

| 快捷键 | 行为 |
|---|---|
| Ctrl+O | 打开对话框：读 `/mp/files.index` 的 `显示名|/mp/路径` 列表（缺失时内置 3 项兜底）+ 取消；Up/Down/Enter/Esc |
| Ctrl+W | 关闭对话框：**保存并关闭 / 放弃并关闭 / 取消**；Up/Down/Enter/Esc |
| Ctrl+S | 直接保存到当前路径（无路径时 `/mp/notes.txt`），状态栏短暂显示 `Saved: ...` |

请求结构 `SkyWinDialogRequest` 写在客户端协议页的载荷区（slot 32 起），再用
`skywin_send_command(q, SKYWIN_CMD_DIALOG_OPEN, 0)` 通知 WM；WM 打开窗口后接管键盘，
关闭时把结果写回 `DLG_RESULT` 并递增 `DLG_RSEQ`。Notepad 在 `sys_yield()` 循环里等
`DLG_RSEQ` 变化（15 秒超时返回 -1），返回后同步自己的键盘游标并丢弃对话框期间堆积的键。
打开时读文件按 `\n` 拆行、处理 CRLF、超长行/超行数截断；失败会带着错误提示重新打开对话框。
关闭对话框里点保存失败也不会退出；放弃直接 `sys_exit(0)`，窗口管理器自动回收窗口。

串口标记（供无头门禁）：
- Notepad：`[notepad] start content=WxH`、`[notepad] dialog=open items=N`、
  `[notepad] opened path=... bytes=...`、`[notepad] dialog=close`、`[notepad] saved ...`、
  `[notepad] close choice=save|discard|cancel`、`[notepad] exit saved=0|1`；
- WM：`[wm] dialog: open owner=Notepad kind=list|choice items=N title=...`、
  `[wm] dialog: close owner=Notepad result=N reason=enter|esc|click|close-button|owner-exit|owner-gone|client-cancel|policy`。

## 5. 构建与集成

- `programs/Makefile` 构建/拷贝：`installer.elf`、`settings.elf`、`notepad.elf`、
  `desktop.elf` 全部经 `e2cp` 进入 `disk.img` 根（`/mp/`）；
- 桌面 `main.cpp`：Settings 在启动时 spawn 并置顶；全局快捷键
  Ctrl+Alt+S / Ctrl+Alt+N / Ctrl+Alt+I 分别聚焦 Settings / Notepad /
  spawn-or-focus Installer；
- 主题重载后调用 `Compositor::ForceFullCompose()`（`synthesizer/window.cpp`）；
- 命令邮箱与对话框协议常量/helper 在 `lib/include/graphic/winstyle.h`（slot 24..26 为
  对话框结果/序号/状态，slot 32 起为请求载荷），`wm_client.cpp` 提供
  `wm_client_poll_command()`、`wm_client_repaint_chrome()` 与 `wm_client_apply_policy()`；
- 外壳策略模块 `programs/desktop/sky_policy.{h,cpp}`：`SkyPolicyReset()`、
  `SkyPolicyApplyPreset()`、工作区几何与 `SkyCtrlRect()`；Lua 接口在 `lua_glue.cpp`。

## 6. 运行验证

```powershell
# 1) 清空已安装资源（触发首启），然后启动 QEMU
#    wsl e2rm disk.img:/themes.index ...（或直接使用预清理的 disk.img）
# 2) Installer：等待桌面 ready，发 Ctrl+Alt+I
#    sendkey ctrl-alt-i
#    串口应出现 [installer] Install complete: 8/8 files ...，
#    以及 [desktop] theme: load path=/mp/theme_aurora.lua rc=0 ...
# 3) Settings：Ctrl+Alt+S，Home/Down×2/Enter 选 Mint
#    串口应出现 [desktop] theme: load path=/mp/theme_Mint.lua rc=0 radius=18
# 4) 外壳策略：Home/Down×3/Enter 选 macOS，Home/Down×4/Enter 选 Windows，再切回 Mint
#    串口应出现 [desktop] policy: shell=macos ... / shell=windows ...
# 5) Notepad：Ctrl+Alt+N，Ctrl+O，Down/Enter；再 Ctrl+W，Esc
#    串口应出现 [wm] dialog: open / close 与 [notepad] dialog=open / opened path=... / close choice=cancel
```

自动验证脚本：`res/scripts/test/desktop_features_smoke.ps1`
（QEMU + HMP `sendkey` + 串口标记 + screendump 像素差异），详见脚本头注释。
脚本会清理 `/mp/theme_macos.lua`、`/mp/theme_windows.lua` 等旧安装产物，
并在结束时核对 themes.index 的 5 个主题、磁盘上的 5 份主题脚本、
`selected_theme.txt` 以及 macOS/Windows 策略切换的串口标记与截图差异。

## 7. 已知限制

- Installer 不随桌面自动启动：首启由 Settings 提示 + `I`/Ctrl+Alt+I 触发，避免与
  启动期并发 FS 负载叠加；重复运行会覆盖安装资源（包括 notepad 保存的 notes.txt）。
- Notepad 的 Open 列表仍读静态 `/mp/files.index`（Notepad 未改用 readdir）；
  Explorer 通过新增 syscall 23 真实枚举目录，见第 11 节。
- 主题脚本只允许 `/mp/` 路径；命令邮箱参数区 32 字节（路径 ≤31 字节）。
- 窗口几何（宽高/标题栏/客户端协议页）保持固定；`set_window_style` 只改视觉参数，
  `set_desktop_policy` 只改外壳布局与控制键形态；脚本启动/重载时执行一次，修改文件后
  需按 R/重新选择主题或重启桌面。
- Notepad 保存把 CRLF 规范化为 LF；Open 列表上限 20 项（受协议载荷区大小限制）。
- `printf_` 不支持 `%a` 等既有 libc 限制仍适用（见 docs/lua-desktop.md）。
- 内核 FS 写路径与 AHCI 轮询的 SMP 兼容修复见下节；安装器假设 `/mp` 可写。

## 8. 关联内核修复

首启安装器写盘 + DOOM 启动暴露了三条 SMP/FS 问题，均已修复并通过 QEMU
（4 CPU，`desktop_features_smoke.ps1`）验证：

1. AHCI 轮询在 ext4 临界区内开中断：`Port::Read/Write` 曾 `sti` 后轮询，
   而 ext4 挂载点锁是 `spin_lock_irqsave` 的 CPU 递归锁；中断开启后线程可能
   被抢占/迁移，owner 判定失效，导致 ext4 bcache 并发访问、`ext4_buf_free`
   invalid free 或 CPU 卡死。修复：轮询期间不再 `sti`
   （`kernel/modules/common/drivers/ahci/ahci.cpp`）。
2. ext4 挂载锁改为线程 owner + 可让出等待：`ext4.cpp` 的递归 owner 从
   “CPU id” 改为 “当前线程指针”，等待者在开着中断的状态下 `Schedule::Yield()`
   而不是关中断自旋；这样即使持锁线程等磁盘 I/O，其他 CPU 的 TLB shootdown /
   定时器/调度也不会被饿死（之前表现为 STALL WATCHDOG 连锁）。
3. 大文件不进 file_cache：`sys_fread` 对 `file_size > 1 MiB` 跳过块级
   `file_cache_promote`（DOOM WAD、字体等）；小文件（程序/配置/主题）仍缓存。
   这规避了实测 DOOM 启动阶段 `file_cache_promote` 的 invalid free（缓存条目
   生命周期竞态），同时显著降低大文件读取的内存/淘汰 churn。
4. 键盘 Esc 映射：`kernel/include/drivers/keyboard/x86/keyboard_map.h` 的
   `kb_map_keys[1]`（scancode 0x01）原为 0，Esc 被输入核心丢弃；改为 `0x1B`
   后 Installer/Settings/Notepad 的 Esc 关闭/取消路径才真实可用
   （kbdshare 注释约定 Esc 携带 ASCII 0x1B）。注意 kernel 构建对头文件依赖
   不完全，改完该头文件后需要 touch `keyboard.cpp` 或 clean build。

QEMU 最终验证：`desktop_features_smoke.ps1` PASS, 0 warning, 0 STALL,
0 panic；覆盖 Installer 首装、Esc 关闭、Settings 自动刷新 + Mint 切换、
Notepad Open/Close/Cancel、R 重载。证据：`desktop_features_serial.log` 与
`desktop_features_*.ppm`。

## 9. WM 焦点/z-order、最小化先态与子进程退出事件（2026-11）

### 9.1 z-order / 键盘焦点

- 栈序统一使用 `CompLayer->z`（console 独占 layer，通用客户端各独占 auto layer）。
- 点击任意窗口（caption / 内容 / 缩放带）→ `Compositor::RaiseWindow` + 同帧
  `wm_focus_immediate(pid)`（记录 `press_focus_pid` 并调用
  `kbd_focus_set_slot`，不再等下一帧 `wm_refocus`）。任务栏 restore/raise、
  spawn、设置命令同样立即聚焦。
- `wm_refocus()` 只接受仍可见、未最小化、未关闭的显式焦点；失效时回退到
  console/client 中 `layer->z` 最高的可见窗口，无可见窗口则广播。
- 隐藏窗口不参与命中测试；最小化不改 z 序，恢复时 raise。

### 9.2 最小化保持最大化

- console：caption 最小化按钮与任务栏 pill 两条路径都保存 `wm_prior`
  （NORMAL/MAX）；恢复按 prior 回到最大化/普通，最小化状态下最大化按钮 no-op。
- 通用客户端：`WmClient::pre_minimized_max` 记录最小化前是否最大化；
  `wm_client_restore` 先恢复最大化几何，再 SetVisible + Raise + focus。
- 键盘兜底：`Ctrl+Alt+C` 聚焦/恢复 Console，`Ctrl+Alt+M` 切换焦点窗口最大化，
  `Ctrl+Alt+H` 最小化焦点窗口；用于无鼠标/无头验证。

### 9.3 子进程退出事件（syscall 31）

- `proc_t` 尾部固定 ring（8 条 `{int32 pid; int32 code;}` + head/tail/overflow），
  锁复用 `PROC_LIST_LOCK`；`FinalizeProcExit`（自退出）与 `DeleteProc`（外部
  kill）在摘除 `parent->children` 之前入队；父进程 exiting 时跳过。
- 用户 ABI：`SYSCALL_CHILD_EVENT = 31`，
  `syscall(31, (uint64_t)&ev, 0,0,0,0,0)` → 1=复制一条，0=空，
  -EINVAL/-EFAULT；对应 kmod 固定契约 `child_event`、
  `kernel.syscall.proc` 组件槽 31。
- `sys_load()` 现在把新客户端挂到调用者（desktop）`children` 尾部，使事件可达；
  `sys_load_fail` 摘链，避免失败路径悬空指针。
- desktop 每帧有界 drain（≤16 条），按 pid 立即 `wm_client_reap_pid`/控制台
  卸载；仅在 2s 低频 sweep 保留 `sys_kill(pid,0)` 兜底 ring 溢出，取代旧
  500ms 轮询。

### 9.4 64MB 低内存模式

QEMU `-m 64M` 的可用内存只有约 56MiB（SkylineBoot、内核/模块和固件保留）。实测结论：

| 配置 | 结果 |
|---|---|
| 默认 2G | Notepad/Settings 自动常驻，DOOM 由 Ctrl+Alt+D 按需启动 |
| 64M：Notepad + Settings 自动启动、DOOM 延迟 | 稳定，OOM≈13-16 行，无 panic；桌面应用可用 |
| 64M：DOOM_TINY + trimmed WAD | DOOM 可 init 并持续渲染（zone=8MiB，OOM≈25–26，0 panic/STALL，init 后余 ~5–6MiB） |
| 64M：DOOM + Notepad/Settings 同时 | 56MiB 不足，PMM OOM；DOOM 采用按需/独占 |

策略：DOOM 不在启动路径自动拉起（其 R_Init/WAD 冷读会把桌面 ready 推迟
数十秒并与低内存抢页），统一由 `Ctrl+Alt+D` 按需启动；`<80MiB` 时自动启动
Notepad/Settings，把 RAM 优先给桌面应用。PureDOOM `doom_set_zone_mb()`
按内存分档取 zone（DOOM_TINY 下 ≤80MiB → 8MiB，≤128MiB → 10MiB，更大 → 12MiB），
shim 日志 `[doom] zone_mb=... mem_total_mb=... mem_free_mb=...`。
DOOM 窗口 blit 改为始终填满 WM content（实测 content 640×392，旧 2x/1x
判据会因主题圆角 16 回退 1x 留下大片黑边）。

### 9.5 低内存 OOM 加固

- `VMM::VMA::InsertRegion`：PMM 耗尽/哨兵链不完整时返回 nullptr，避免
  `after->next->prev` 在 0x20 处内核 #PF。
- `elf_load_impl`：`PMM::Request()` 返回 0 时终止加载并走失败回收，避免把
  物理 0 映射后向未映射用户页写 128-bit SSE（64MB spawn DOOM 实测崩溃）。
- 桌面关闭客户端时 `wm_drop`/`release_console_shared` 显式 `sys_munmap`
  桌面侧 surface/protocol 别名，减少低内存下关窗后的物理页滞留。

## 10. Setup：安装整个 SkylineSystem（OS 安装）

2026-11 起 `programs/installer/main.cpp` 不再只是“主题资源安装器”，而是
SkylineSystem Setup：在保留旧 6 个主题/配置资源安装（旧 QEMU 门禁
兼容）的同时，把构建期生成的整个 OS 树解包安装到 `/mp/system`。

### 10.1 OS 包（SKYOS1 + LZ4 block）

构建目标：

```sh
make os-pkg          # 生成 programs/bin/os.pkg；disk.img 存在时再 e2cp 覆盖 /os.pkg
```

`cm` / `ma` 在 kernel 与 programs 构建完成后自动调用 `os-pkg`；该目标先依赖 `boot`
和 `tools`，所以每次打包前都会先把当前 SkylineBoot 产物准备好。包由
`tools/bin/build_os_pkg` 生成，格式：

```
magic "SKYOS1\0\0"
u32 version=1, entry_count, flags, reserved
每条 entry:
  u16 path_len, u16 reserved
  u32 method (0=raw, 1=lz4)
  u32 orig_size, u32 nblocks
  char path[path_len]
  每个 block: u32 orig_len, u32 comp_len, data
```

- LZ4 是标准 block 编码（无 frame 头），每块 ≤64KiB；
- Python 构建器带独立解码器 roundtrip 自检；C 安装器有 ~75 行 LZ4 block
  解码器，按块解压后 `fwrite`，不把整包读入内存。

包里的条目不是写死的：`tools/build_os_pkg.c` 先按固定列表收文件，再补
`PROGRAM_ELFS`，缺哪个源文件就打一行 `skip missing` 跳过，所以条目数和字节数随
构建产物变化，以 `make os-pkg` 最后打印的 `entries=... raw=...` 为准。固定列表和
程序列表当前包含：

```
boot/kernel                      (kernel ELF)
boot/modules.saf                 (58 个 DynModule：40 组件 + 18 demo)
boot/skyboot.cfg                 (SkylineBoot 配置)
boot/skyboot-bios.bin            (BIOS El Torito 引导镜像)
EFI/BOOT/BOOTX64.EFI             (UEFI 引导程序)
lib/libsky.so
lib/luajit.so                    (desktop.elf 的 DT_NEEDED)
config/desktop.lua
programs/{desktop,notepad,settings,installer,doom,explorer,hw,hw2,dos}.elf
dos/{hello.com,filedemo.com}     (存在时)
```

`--with-doom-wad` 可把 IWAD 也打进包（`data/doom.wad`，raw 约 20MB）；默认不打包
专有 IWAD，安装后 DOOM 仍从 `/mp/doom.wad` 读取。

### 10.2 内核 mkdir（syscall 22）

安装器需要建 `/mp/system/boot`、`/mp/system/EFI/BOOT` 等目录树：

- 固定 syscall 槽 22 从 `reserved` 改为 `mkdir`：
  `sys_mkdir(path, mode) -> 0 / -errno`；
- `kernel/modules/x86_64/syscall/fops.cpp::sys_mkdir`：
  校验用户 path、`strncpy_from_user`、`GetMount`，仅 ext4 支持，
  调用 `ext4_dir_mk()`（对已存在目录幂等），其它 FS 返回 `-ENOSYS`；
- `kernel.syscall.file` 组件导出槽 22；kmod 固定契约表 22 改为 `mkdir`；
- 用户头 `lib/include/base/arch/x86_64/syscalln.h`：
  `SYSCALL_MKDIR 22`；host kmod 测试同步（22=mkdir，23 仍 reserved）。

### 10.3 安装流程（Setup/Installer 串口）

1. 旧资源（保持门禁兼容）：
   `/mp/themes.index`、`theme_aurora.lua`、`theme_ember.lua`、
   `theme_Mint.lua`、`files.index`、`notes.txt`，打印
   `[installer] Install complete: 6/6 files (...)`；
2. 读 `/mp/os.pkg`：校验 magic/version/entry_count，先扫描 block 表统计
   raw 总量并回到 header 后，输出
   `[setup] os pkg: N entries, compressed=X B, raw=Y B`；
3. 逐级 `mkdir` `/mp/system/...`，逐 entry/block 流式解压写文件；
   每个文件输出 `[setup] install <path> <bytes> B ok`；
4. 在内存中收集 manifest 文本，所有 package 文件关闭后一次性写
   `/mp/system/os.manifest`（避免 libc FILE 槽复用导致跨多次
   `fopen/fclose` 的 manifest 写丢失）：
   `[setup] manifest written: /mp/system/os.manifest (<字节数> bytes)`；
5. 汇总（`N`、`X`、`Y` 按当前包实际值打印）：
   `[setup] os install complete: N/N files, compressed=X B,
   installed=Y B, failed=0`；
6. 保留 `[installer] READY: window mounted`、Aurora LOAD_LUA 请求、
   Esc/Enter 退出；UI 标题为 “SkylineSystem Setup”，副标题
   “Install entire operating system”。

缺 `/mp/os.pkg` 时：`[setup] no /mp/os.pkg (legacy resource-only install)`，
旧 6 资源安装仍成功，不失败。

### 10.4 Manifest

`/mp/system/os.manifest`（纯文本）：

```
SKYOS1 installed
version=1
boot/kernel=<字节数>
boot/skyboot.cfg=<字节数>
boot/skyboot-bios.bin=<字节数>
boot/modules.saf=<字节数>
EFI/BOOT/BOOTX64.EFI=<字节数>
...
programs/settings.elf=<字节数>
total_files=<包内条目数>
installed_bytes=<解压后总字节数>
```

### 10.5 QEMU 验证

`res/scripts/test/setup_os_smoke.ps1`（2G、4 vCPU、headless HMP）：

- 预处理 disk.img：`e2rm -r /system`，保留 `/mp/os.pkg`；
- 启动 desktop，`Ctrl+Alt+I` 拉起 Setup；
- 断言 `[installer] start`、`[setup] os pkg`、`os install complete ... failed=0`、
  `manifest written`、`READY`、Esc 退出；截图 Setup 窗口；
- 关闭 QEMU 后从 disk.img 读回 `/mp/system` 校验：
  - `os.manifest` 有 SKYOS1/totals；
  - `boot/kernel` >1MiB 且首 4 字节 `7f454c46`（ELF）；
  - `programs/desktop.elf`、`lib/libsky.so` >100KiB；
  - setup 文件计数 == manifest total_files（容差 0）。

2026-11 的首版包在 QEMU 上跑过完整 PASS（当时是 28 项、安装 18 个文件、包 5,460,395 B）。2026-12 SkylineBoot 重写后，包内引导文件换成了 `boot/skyboot.cfg`、`boot/skyboot-bios.bin`、`EFI/BOOT/BOOTX64.EFI`；再加上后续功能轮次塞进来的 `lib/luajit.so`、`dos/*.com`、`explorer`、`dos` 等条目，总条目数已经和首版不同。门禁断言本身没改（`failed=0`、`os.manifest` 有 totals、安装文件数等于 `total_files`），但条目数和字节数要以当前包输出为准，别照抄旧日志；新布局的 Setup 安装还需重跑一次该脚本确认。

### 10.6 边界（重要）

- Setup 安装的是完整 OS 系统树到 ext4 `/mp/system`（`boot/kernel`、`boot/modules.saf`、
  `boot/skyboot.cfg`、`boot/skyboot-bios.bin`、`EFI/BOOT/BOOTX64.EFI`、程序/库/配置），
  不是从零分区、写 MBR 的“裸机装系统”流程；当前内核/用户态没有原始块设备写接口，
  引导器安装仍由构建期 ISO/HDD 镜像负责（BIOS 写 MBR/El Torito，UEFI 放 ESP 里
  的 `EFI/BOOT/BOOTX64.EFI`）。
- 目标盘是 QEMU 的 ext4 `disk.img`；FAT/SAF 目标返回 `-ENOSYS`。
- 默认不复制专有 `doom.wad` 和可选 TTF 字体；需要时用
  `tools/bin/build_os_pkg --with-doom-wad` 或安装后手动 e2cp。
- 重复运行 Setup 会覆盖 `/mp/system` 文件（ext4_dir_mk 幂等，文件 wb 截断）。

## 11. 开始菜单 + Explorer 文件浏览器（2026-11）

本轮给桌面补上"从任务栏启动应用"与"真正浏览文件系统"两条能力。此前
`docs/desktop-features.md` 第 7 节记录的 "没有目录枚举 syscall，新增文件需
更新 files.index" 限制就此解除。

### 11.1 组成与入口

| 模块 | 位置 | 入口 |
|---|---|---|
| 开始菜单 | `programs/desktop/main.cpp`（WM 内嵌 overlay） | 任务栏最左按钮点击 / **Ctrl+Alt+B** |
| Explorer | `programs/explorer/`（动态 WM client） | 菜单首项 / **Ctrl+Alt+E** |
| readdir | 内核固定 syscall **23** | `syscall(23, path, buf, cap, flags)` |

菜单项（7 条，固定顺序）：Explorer、Notepad、Settings、Installer / Setup、
DOOM、Console、About...。启动时不自动拉起 Explorer（与 DOOM 相同的
低内存策略），只在用户点菜单/按快捷键时 spawn。

### 11.2 开始菜单（WM 自绘 overlay）

- 任务栏最左侧固定 46px 开始按钮（四格窗口标记，不依赖字体）；
  `TB_LEFT_MARGIN` 已改为 `按钮左 + 按钮宽 + gap`，药丸布局与命中测试共用
  同一个宏，不会出现"画在 A、点在 B"的漂移。
- 菜单是一个 WM 独占的 ARGB 窗口（300×376，`RegisterWindowAuto` → 最高的
  auto layer），没有客户端进程与协议页；surface 由桌面 `malloc`，用
  `BasicDraw` 画 SDF 圆角 + 描边，条目文字用 `console_font()`。
- 打开/关闭：`start_menu_open` / `start_menu_close` 注册/注销窗口、
  重画任务栏高亮、`Compositor::ForceFullCompose()`；关闭菜单时点击外部会被
  本次 press 吞掉，不穿透到下层窗口。
- 键盘焦点黑洞：菜单打开期间 `wm_refocus()` 把 `focus_owner` 钉在 WM
  自己的 reader slot，所有客户端都收不到键；关闭时把其它 reader 的
  `consumer[]` 游标推进到当前 `head`，丢弃菜单期间堆积的事件。否则旧焦点
  窗口会"补读"菜单的 Enter/Esc —— 实测过 Settings 把菜单的 Enter 当成
  "应用主题"、Esc 直接退出，这个坑必须显式处理。
- 导航：Up/Down/Home/End 选择、Enter 启动、Esc 关闭；About 页面 Enter/Esc
  返回列表。菜单项激活先关菜单再 spawn，否则新窗口的焦点会被黑洞吃掉。
- 串口标记：`[wm] start menu: open items=7`、`select=<i> label=...`、
  `launch=<title>`、`close`、`toggle open|close`。

### 11.3 固定 syscall 23 `readdir`

- `kernel/modules/x86_64/syscall/fops.cpp::sys_readdir`：`GetMount()`
  解析挂载点，仅 ext4（其它返回 `-ENOSYS`），用 in-tree lwext4 的
  `ext4_dir_open` / `ext4_dir_entry_next` / `ext4_dir_close` 迭代，不额外持
  挂载点锁。
- 输出是文本行而不是二进制 struct（内核与用户态不需要共享布局）：
  `d|<name>\n` / `f|<name>\n` / `?|<name>\n` + 结尾 NUL；`.` / `..` 与
  `inode==0` 空洞由内核过滤；`cap` 上限 64 KiB，缓冲不足时截断到完整行；
  返回写入字节数（不含 NUL）或负 errno。完整 ABI 见 `docs/syscall.md`。
- 配套改动：`syscall.h` 声明、`kernel.syscall.file` 组件导出槽 23、
  kmod 固定契约表 23 从 `reserved` 改为 `readdir`、
  `tests/kmod/syscall_test.cpp` 契约断言、用户头 `SYSCALL_READDIR 23`。
  固定契约表 0..31 至此没有保留空洞。

### 11.4 Explorer 功能

`programs/explorer/main.cpp` 是与 Settings 同构的 WM client（0x400000 协议页
+ 共享键盘环 + `CLIENT_READY`）：

- `load_dir()` 一次 syscall 拿到目录项，解析后目录优先 + 名称升序排序，
  非根目录在最前插入 `..`；文件大小由用户态 `fopen`+`fsize` 按需查询
  （内核枚举路径不额外 open inode，避开 ext4 临界区）。
- 界面：路径栏、图标色块 + 名称、右列文件大小、选中高亮、滚动窗口、
  底部快捷键与状态行；窄窗口（contentH < 240）退化为单行提示。
- 操作：Up/Down/PgUp/PgDn/Home/End 选择，Enter/Right 进入目录或预览文件，
  Backspace/Left 返回上级，R 重新枚举，Esc 在预览时返回列表、列表时退出。
- 文件预览：读前 2 KiB，按 CR/LF 拆最多 12 行；ELF/含 NUL 的文件显示
  `(binary file - <size>, text preview skipped)`，不做乱码预览。
- 兼容降级：内核较旧（槽 23 仍 reserved，返回 `-ENOSYS`）时自动改读
  `/mp/files.index`，界面仍可用，状态栏标记 `source=index`。
- 串口标记：`[explorer] boot` / `start content=WxH` /
  `readdir: call path=...` / `readdir path=... rc=... entries=N source=...` /
  `enter dir=...` / `up path=...` / `preview path=... bytes=... lines=...` /
  `exit`。

### 11.5 构建与集成

- `programs/Makefile`：`make -C explorer` + `e2cp explorer.elf disk.img:/`；
  `clean` 同时清理 Explorer 产物。
- `tools/bin/build_os_pkg` 的 `PROGRAM_ELFS` 早已包含 `explorer`
  （此前缺程序，Setup 包会跳过该文件），现在 `make os-pkg` 会把它打进
  `/mp/system/programs/explorer.elf`（包从 28 变为 29 个 entry）。
- 镜像拷贝坑（实测）：Explorer 是新增文件，`e2cp` 覆盖一个刚由 `e2cp`
  新建的文件时，第二次写入把 inode 截成 0 字节，内核 `sys_load` 随后
  返回 `-EINVAL`（`FSize < sizeof(Elf64_Ehdr)`），桌面表现为"菜单点了没反应"
  且没有任何窗口日志。`programs/Makefile` 因此对 `explorer.elf` 先
  `e2rm` 再 `e2cp`；`loader.cpp` 也补了各失败点的串口诊断
  （`[wm] spawn: sys_load(...) rc=...`），便于下次一眼定位。
- 开始菜单不需要新程序，改动全部在 `desktop/main.cpp` 与 `loader.cpp`
  （后者补了 spawn 失败诊断日志）。

### 11.6 运行验证

```powershell
tools/bin/start_explorer_smoke --wait 180 --action-wait 35
```

脚本用 headless QEMU + HMP `sendkey` 驱动，断言：桌面 ready → Ctrl+Alt+B
打开菜单（截图差异）→ Enter 启动 Explorer → readdir 真实枚举
（`source=syscall`，rc ≥ 0）→ Enter 进目录 → Backspace 回 `/mp` → Esc 退出
→ 菜单可重开/Esc 关闭 → 无 panic/STALL/#PF。截图：
`start_explorer_{base,menu,explorer,enter}.ppm`，串口：
`start_explorer_serial.log`。

实测（2026-11-13，最终构建）：

```
START MENU / EXPLORER SMOKE: PASS (0 warning(s))
A1..A8 / E1..E2 全部 PASS；E1 diff cells=2662，E2 diff cells=6774
[explorer] readdir path=/mp rc=<bytes> entries=... source=syscall
[explorer] enter dir=/mp/lost+found / up path=/mp / exit
0 panic、0 STALL WATCHDOG、0 #PF
```

宿主契约测试 `make -C tests -B kmod && ./tests/bin/kmod_test`：
`KMOD-TEST RESULT PASS 6/6`（固定契约表 23=`readdir` 通过）。

> 运行前建议：`wsl e2fsck -fn disk.img` 应显示文件系统干净。调试期间
> 反复 `e2cp` 覆盖/删除曾把 ext4 元数据写坏（未连接 inode / 文件内容
> md5 不一致），内核会报 `LOAD FILE NOT ELF!` 甚至触发 STALL WATCHDOG；
> 用 `e2fsck -fy disk.img` 修复后重新灌入两个 ELF 即恢复。绝不要在 QEMU
> 正在使用 disk.img 时执行 e2cp/e2rm/e2fsck。

### 11.7 已知限制

- `readdir` 只支持 ext4 挂载；`/mp` 之外的 FAT/SAF 目标返回 `-ENOSYS`。
- 一次调用最多 64 KiB 文本输出；极端大目录会被截断到完整行（Explorer 上限
  96 项，超出部分不显示）。
- 文件名按字节序排序（不做 Unicode 规整），路径拼接只做 `/` 归一化，
  没有 realpath / 符号链接解析；`..` 不会越过 `/mp` 挂载点。
- 预览只读前 2 KiB，不支持编辑/另存；打开文件到其它应用（如 Notepad）仍需
  走各自的静态文件对话框，Explorer 目前不发送"打开方式"命令。
- 开始菜单项表是编译期常量；新增应用要同时改 `kStartItems[]` 与
  `SKY_START_ITEMS`（二者由 `static_assert` 之外的代码约定保持一致）。



## 12. 输入延迟：量化 + 局部重绘（P0-2，2026-11）

### 12.1 量化手段

`lib/include/base/prof.h`（纯 header，static inline，不新增 libsky 导出）：

* `sky_rdtsc()` —— 用户态直接读 TSC（与桌面主循环同一时基）；
* `sky_tsc_per_ms()` —— 优先取内核用 HPET 校准过的值
  （`SysInfo.reserved[0]`，与 `programs/desktop/main.cpp` 的 probe 一致），
  取不到时用 `SYSCALL_MONOTONIC_MS` 现标 50 ms 窗口；
* `SkyLat` —— 32 样本环形缓冲，满了算 p50/p99 再清零。

`notepad` / `explorer` 在事件循环里记录两项（每 32 个"按键批次"打一行到串口）：

```
[notepad]  input_lat  n=32 p50=<us> p99=<us>   # 事件取出 -> 渲染完成
[notepad]  render_lat n=32 p50=<us> p99=<us>   # 纯绘制耗时
[explorer] input_lat / render_lat ...
```

> p99 说明：32 个样本的 99 分位就是窗口最大值，读作"最差一批"，不要当成
> 真正的 1/100 分位。
>
> 为什么用 TSC 而不是 `SYSCALL_MONOTONIC_MS`：实测后者刻度与真实时间不
> 一致（同一次点击序列里它报 3735 ms，真实约 0.37 s），拿它做时间窗判断会
> 直接判错（Explorer 的双击窗口就踩过）。

探针：`tools/bin/input_latency_probe`。它 Ctrl+Alt+N 聚焦 Notepad →
铺 10 行文本 → 注入字母键；再 Ctrl+Alt+B → Enter 拉起 Explorer → 注入 40 个
方向键，然后从串口日志里取最后一组 p50/p99。

### 12.2 优化前的开销来自哪里

* 每个按键批次都整页重绘：Notepad 560×380 内容区一次 ~850 KB 填充 +
  每个非空行一次 `TTF_DrawText`；Explorer 还多一列右对齐文件大小（每行一次
  `TTF_GetTextSize`）。
* 更贵的是字形栅格化：字体是 `TTF_ReadFontGlyfLazy()` 按需加载 glyf，
  一个字形在 TCG 下约 0.2~2 ms（冷/热缓存差 10 倍）。所以"画了多少字形"
  才是真正的成本函数，而不是"填了多少像素"。

### 12.3 改法

* Notepad：`render_band(y0, y1)` 按像素行带重绘 —— 只清掉变化的行、
  只重画与行带相交的行 + 光标 + 状态条。损伤行带由"旧光标行 ∪ 新光标行"
  决定；行数变化（Enter/行首退格/Delete 合并行）时才重画到文本区末尾；
  弹窗（Ctrl+O / Ctrl+W）是模态覆盖层，仍走整页重绘。
* Explorer：把"布局 + 滚动收敛"抽成 `exp_layout()`，绘制按行带裁剪；
  选中移动只重画"旧选中行 + 新选中行"两条带 + 页脚带；滚动位置变化时重画
  整个列表区（否则会留下整体位移的残影）；换目录/预览/重载走整页重绘。
  不要用 `min(old,new)..max(old,new)` 把中间行一起重画 —— 一批按键可能
  一次移动好几行，而中间行的内容没变，重画它们等于白栅格化几十个字形
  （实测 p50 会因此翻 2~3 倍）。
* 两个程序都保留了 `SKY_FULL_REDRAW` 编译期开关（0/1），用同一份源码编出
  "优化前/优化后"两个二进制跑同一个探针，A/B 数据才可比。

### 12.4 实测（QEMU TCG，`-smp 4 -m 2048M`，40 键批次，Notepad 铺 10 行文本）

| 客户 | 指标 | 优化前 | 优化后 |
|---|---|---|---|
| Notepad | render p50 | 15.2 / 20.9 / 27.2 ms（中位 20.9） | 15.5 / 17.0 ms（中位 ~16）；热缓存批次可到 **0.17 ms** |
| Notepad | render p99 | 51 / 55 / 67 ms | 49 / 73 ms |
| Explorer | render p50 | 298 / 305 / 363 / 529 ms（中位 ~334） | 113 / 117 / 139 / 184 / 248 ms（中位 ~139） |
| Explorer | render p99 | 497 / 663 / 708 ms | 323 / 346 / 472 / 580 ms |

* `input_lat` 与 `render_lat` 基本重合（差值 < 1%），说明这段延迟几乎全部
  是绘制本身，不是调度/队列。
* Explorer 约 2.4 倍（中位 334 ms → 139 ms）；Notepad 的收益强依赖
  "文档里有多少非空行"和字形缓存是否热：单行文档下两条路径要画的字形数量
  一样，所以看不出差别；多行文档 + 热缓存时可到亚毫秒。
* 方差很大（同二进制 run-to-run 可差 3 倍），主因是 TCG 下的字形栅格化
  成本 + 宿主负载，所以上表给的是多次运行的中位/区间，不是单次数字。

### 12.5 已知限制 / 下一步

* Explorer 滚动时仍然重画整个列表区（15 行 ≈ 375 个字形）；把列表改成
  "行缓存位图 + 位移拷贝"可以再降一个数量级。
* 真正的杠杆是字形缓存（按 (font,size,codepoint) 缓存已栅格化的位图），
  现在每次绘制都要重新走 glyf 解析；这条属于渲染层重构，未在本次范围内。
* 客户端是轮询 `sys_yield()` 的事件循环，按键批量大小取决于当时负载；
  延迟指标应理解为"这一批按键从被取出到画完"的时间，不含内核中断到入环的
  时间（`KbdEvent` 没有时间戳）。

## 13. Explorer / 开始菜单的鼠标操作（P1，2026-11）

### 13.1 协议：WM -> 客户端 鼠标投递

`lib/include/graphic/winstyle.h` 的客户端协议页从 16 槽扩到 21 槽，新增
WM 写 / 客户端读的鼠标事件区（与 [10..15] 的命令邮箱方向相反）：

| 槽 | 名称 | 含义 |
|---|---|---|
| [16] | `SKYWIN_PROTO_MOUSE_SEQ` | 每投递一个事件 +1（客户端据此判断有新事件） |
| [17] | `SKYWIN_PROTO_MOUSE_X` | content-local X |
| [18] | `SKYWIN_PROTO_MOUSE_Y` | content-local Y |
| [19] | `SKYWIN_PROTO_MOUSE_BTN` | 按下位图：bit0 左键、bit1 右键、bit2 中键 |
| [20] | `SKYWIN_PROTO_MOUSE_WHEEL` | 累积滚轮档数（当前恒 0，见限制） |

语义：
* 只投给指针所在的那个客户端（`wm_client_push_mouse()`），不做全局广播；
* 只在指针位于内容区（body 去掉标题栏与圆角行）时投递，标题栏/边框/窗口
  外的点击不投递（那些是 WM 自己的交互）；
* 坐标用 `WmClient.bodyX/bodyY/bodyW/bodyH` 现算，所以拖动/缩放/最大化后
  坐标自动跟随几何；`seq` 最后自增（release 语义），客户端看到变化时其余
  四个槽一定已写好；
* 30 Hz 重活循环里只在"位置或按键变化"时投递，纯移动日志最多 2 Hz。

串口打点：`[wm] mouse->client pid=<pid> x=<x> y=<y> btn=<n>`（按键沿必打）。

### 13.2 Explorer 的鼠标行为

* 左键单击：选中该行（`[explorer] mouse click idx=N name=... dt=<ms>`）。
* 双击（700 ms 内同一行）：打开该条目 —— 目录进入、文件预览
  （`[explorer] mouse open idx=N name=... dt=<ms>`）。
  窗口取 700 ms 而不是常见的 500 ms：WM 以 30 Hz 采样鼠标，press/release 各
  占一个采样点，加上门禁 HMP 注入的间隔，500 ms 在 TCG 下太紧。
* 键盘完全保留：Up/Down/PgUp/PgDn/Home/End/Enter/Backspace/R/Esc 全部
  仍然可用，且与鼠标共用 `g_sel`/`g_scroll`。
* 开始菜单支持鼠标 hover 高亮（指针停在哪个条目就把 `g_startSel` 移过去，
  与键盘 Up/Down 共用同一状态）。

### 13.3 门禁

`tools/bin/start_explorer_smoke` 在原 A1..A8 / E1..E2 之外新增
鼠标阶段（用 HMP `mouse_move` + `mouse_button` 注入真实 PS/2 事件）：

```
PASS M0)  Start menu reopened for mouse phase
PASS M0b) Explorer relaunched
PASS M0c) Explorer mounted again
PASS M1)  click delivered to the client        click idx=1, [wm] mouse->client seen
PASS M2)  double click opens the entry         open idx=1 (same as click: True)
PASS M3)  keyboard Esc still exits Explorer    [explorer] exit x2
PASS M4)  no panic / STALL / #PF after mouse input
START MENU / EXPLORER SMOKE: PASS (0 warning(s))
```

注入细节：HMP 的 `mouse_move dx dy` 对 PS/2 是相对增量，所以脚本先把指针
用几次 `-200,-200` 顶到 (0,0)，再以 ≤120 px 的步长走到目标；两次点击之间不能
插截图（一次 `screendump` 要 1.5 s，会超出双击窗口）。

E1（"菜单帧与基准帧不同"）也从"固定等 1.5 s 后截一次"改成轮询直到帧变化
（≤12 s）：菜单由 30 Hz 重活循环合成，启动阶段还要摆放 Notepad/Settings 两个
窗口，固定等待会在快机器上偶发拍到"菜单还没上屏"的那一帧。

### 13.4 已知限制

* 滚轮没做：本内核 PS/2 鼠标报文只解出左/中/右三键
  （`lib/include/graphic/mouseshare.h` 的 `ps2_mouse_state_t` 没有 wheel 字段），
  协议槽 [20] 已预留但恒为 0。要支持滚轮需要先在内核鼠标驱动里解第 4 字节。
* 客户端只在事件循环里轮询 `mouse_seq`，最坏延迟 = 一次渲染时间（见第 12 节）。
* 只有 Explorer 实现了鼠标交互（选中/双击/滚动列表）；Notepad 的"点击定位
  光标"、标题栏双击最大化等还没接。
* 开始菜单 hover 只改选中项，不做 hover 动画/背景高亮渐变。

## 14. 偶发内核页错误（VMA 哨兵页 UAF，2026-11 复核发现）

### 14.1 现象与复现率

QA 复跑 `tools/bin/start_explorer_smoke` 16 次，1 次整机 halt（~6%）。崩点固定出现在
鼠标阶段的第二次 Explorer 启动（PID 14，第一次启动 + A1..A8 都正常）：

```
[explorer] start content=640x412 cwd=/mp
KERR Segfault: unmapped (addr=0000000000000008 rip=FFFFFFFF8002E2F3)
KERR Kernel exception caught: Page fault.  CR3=... CR2=0x8  On thread 14
KERR SYSTEM HALTED (hcf)
```

`addr2line` 定位到 `rb_insert_raw()`（`kernel/include/klib/algorithm/rbtree.h`），
调用链 `VMM::Alloc() → VMA::InternalAlloc() → rb_insert()`。

### 14.2 根因：`CleanPM()` 把 VMA 节点池的一整页还给了 PMM

VMA 节点不是 `kmalloc` 出来的，而是 `vma.cpp` 自带的按页切分池：

```c
// vma_alloc_node()
void *pg = PMM::Request();              // 一整页 4 KiB
base = HIGHER_HALF(pg);
n = PAGE_SIZE / sizeof(vma_region_t);   // ≈ 50 个节点
for (i = 1; i + 1 < n; i++) base[i].next = &base[i + 1];
g_node_free_list = &base[1];            // 除 base[0] 外全部进**全局**空闲链表
return &base[0];
```

也就是说：同一页里的 50 个节点会被分给 50 个不同的 pagemap。而 pagemap 的
哨兵 (`vma_head`) 正是通过 `vma_alloc_node()` 拿到的一个节点，于是
`CleanPM()` 里那行

```c
PMM::Free(PHYSICAL(pm->vma_head));   /* ← 整页还给 PMM */
```

等于把这个进程和别的 pagemap 共用的那一页整个释放掉。进程退出（Explorer
按 Esc）后，该页很快被重新分配成页表页/用户页/别的 VMA 节点，于是别的
pagemap 正在用的 VMA 节点的 `parent/left/right/color` 被写成任意值；下一次
`rb_insert` 的修复循环读到"parent 是红色、parent->parent 是 NULL"，
解引用 `grandparent->left` 就在 CR2=0x8 上内核 #PF → `SYSTEM HALTED`。

为什么是"偶发"：需要 (a) 有进程退出、(b) 它释放的那一页恰好被立刻重用、
(c) 受影响的是正在插入节点的 pagemap。门禁里"Esc 关掉第一个 Explorer →
立刻拉起第二个"正好是这个窗口，所以 1/16 命中。

### 14.3 修复

1. `vma.cpp` 新增 `VMA::ReleaseSentinel(pagemap)`：只把哨兵节点还给池
   （`vma_free_node`），不再整页 `PMM::Free`。池页永不单独归还 PMM，池的大小
   由峰值 VMA 数量决定（有界）。
   `CleanPM()` 相应改为 `VMM::VMA::ReleaseSentinel(pm)`。
2. `sys_sysinfo()` 补锁：它是唯一"改 VMA 树却不持 `pm->vma_lock`"的 syscall
   路径（`InternalAlloc` + `AddRegion` + `RemoveRegion`）。而 VMA 树的 rb 内部锁
   在本内核里是空操作（`rb_root_init` 传的 lock/unlock 回调全是 `nullptr`），
   唯一同步手段就是 `pagemap->vma_lock`。现在映射/释放两条路径都在锁内完成
   VMA 操作，且不把 `vma_region_t*` 带出临界区（松手后可能已被摘链/合并），
   释放路径改成"先拆 PTE → shootdown → 再在锁内重新查一次并摘链"
   （`ShootdownFull` 要等其他 CPU 的 ACK，绝不能在持锁时调用）。
3. `rb_insert_raw()` 加防御：`grandparent == NULL` 时把 parent 涂黑后收敛，
   不再解引用空指针——一棵坏树不应该打死整机。正常情况下永远走不到这里；
   走到说明某处仍然在写别人的节点（这就是本次的哨兵页 UAF）。
4. 顺手修掉一个确定的泄漏（P2）：`SpawnWindowedApp()` 成功路径从不
   `sys_munmap`，只有失败回滚才有；于是每开关一次窗口，桌面 pagemap 就永久
   多出 2 个 VMA + 一整块共享页引用（640×460 ≈ 1.2 MB）。
   - `wm_client.cpp::wm_drop()` 里新增 `wm_unmap_shared()`（surface 按
     `w*h*4` 对齐到页 + 协议页 1 页），并在 `RegisterWindowAuto` 失败路径也回滚；
   - 控制台窗口销毁时用 `main.cpp::wm_console_release()` 做同样的事，并把
     `place.desk_surf/proto` 清 0（主循环后面还会轮询 `place.proto` 与
     `place.desk_surf`，因此 4 处用到这两个别名的地方都补了判空）。

### 14.4 验证

| 门禁 | 结果 |
|---|---|
| `tools/bin/start_explorer_smoke`（含 A1..A8 / E1..E2 / M0..M4 鼠标阶段）| **7 次连跑全 PASS**（0 warning）|
| `tools/bin/client_churn_gate --cycles 10` / `--cycles 15`（同一 boot 内反复开关窗口）| **PASS**（10/10、15/15 全部 spawn→exit→reap，0 panic/STALL/#PF）|
| `tools/bin/boot_stability_5x` | **PASS 5/5** |

`tools/bin/client_churn_gate` 是为这个 bug 新增的放大器：单次启动只采样一次
"进程退出"窗口，而它在一个 boot 里做 N 次 spawn→exit，把 UAF 的命中概率放大
N 倍，同时也覆盖新加的 munmap 路径。

### 14.5 遗留

* `kernel/src/arch/aarch64/vmm/init.cpp` 里还有同样的 `PMM::Free(PHYSICAL(pagemap->vma_head))`
  （非 x86_64 路径，本次未验证、未改）。
* 门禁脚本的双击相位也修了 flaky：两次点击之间不再夹"等串口标记/截图"
  （一次 screendump 就 1.5 s，远超 700 ms 双击窗），先连点两下再一起等标记。

### 14.6 补充：控制台窗口关闭路径也验证了

`wm_console_release()` 只在 hw2 进程退出时才走到，门禁里的 Explorer 客户端走的是
`wm_client.cpp` 的 `wm_unmap_shared()`，所以另做了一次真实鼠标验证：

1. HMP 注入鼠标点任务栏的 "Skyline Console" pill → 控制台置顶；
2. 点控制台标题栏关闭按钮 (body 左上 (330,200) + 关闭键中心 ≈ (927,216))；
3. 断言：`[wm] child pid=` 出现 1 次（hw2 被杀并回收）、桌面仍响应
   （随后 Ctrl+Alt+B 能正常打开开始菜单 = 1 次）、串口里
   `kernel panic|stall watchdog|#PF|kernel fault|SYSTEM HALTED|Segfault: unmapped`
   0 命中；截图对照：控制台窗口消失、任务栏 pill 少一个、时钟与壁纸完好、
   没有残留黑块。

另外把 munmap 也加到了「点关闭按钮」分支（原来只等 child-exit 事件），
`wm_console_release()` 幂等（别名清 0 后再调是 no-op），所以两条路径都安全。

## 15. 打字"看得见"的延迟：客户端帧提交 OUT_SEQ（2026-11 复核）

### 15.1 现象（与第 12 章的区别）

第 12 章量的是客户端把字符画进自己共享 surface 的耗时；用户实际抱怨的是
"按下去到 Notepad 上看见字"的延迟。两者不是一回事：修复后客户端内部
`input_lat` 已经到微秒级，但屏幕仍然几百毫秒才变。

新增 `tools/bin/display_latency_probe`：HMP 注入一个键，轮询真实
`screendump` 直到 Notepad 文本行出现新墨迹，测的是端到端上屏延迟。
初版探针（下称旧探针）以"窗口区域像素 hash 变化"为判据，修复前实测
（6 样本）：p50 413.8 ms / p99 447.6 ms。

> 数值适用范围（QA 复核后补充）：413.8/447.6 ms 与早期记录的
> "修复后 115–179 ms" 都出自同一支旧探针，只能作同探针的相对对比。
> 旧探针缺 `screendump` 完成同步、含固定 +20 ms settle、没有逐键基线，
> 绝对数值不能当作可信的上屏时间。15.4 给出修正探针重采的绝对值，
> 15.6 列出整改项。

### 15.2 根因

* `lib/include/graphic/winstyle.h` 的 `SKYWIN_PROTO_OUT_SEQ`（槽 9）是
  "客户端产出新帧" 的唯一通知。`wm_clients_poll_output()`
  (`programs/desktop/synthesizer/wm_client.cpp`) 与控制台镜像路径
  (`programs/desktop/main.cpp` 的 `last_mirror_seq` / `last_client_seq`)
  都只在它变化时才搬运 surface 并置 `wmDirty`。
* 但 `programs/` 下 没有任何客户端递增过 OUT_SEQ：Notepad 源码注释甚至写着
  "OUT_SEQ stays 0"。Explorer / Settings 同样。
* 结果：客户端画完没人通知 WM，只能等 `clock_gap = 500ms` 的 2 Hz 任务栏
  时钟重绘顺带整屏合成 —— 这就是几百毫秒，与实测 414 ms 吻合。

### 15.3 修复

1. `programs/notepad/main.cpp` 的 `render_band()`、`programs/explorer/main.cpp`
   的 `render_band()`、`programs/settings/main.cpp` 的 `render()` 末尾各加一次
   `__atomic_add_fetch(&q[SKYWIN_PROTO_OUT_SEQ], 1, __ATOMIC_RELEASE)`；
   release 语义保证像素写入先于序号对 WM 可见。
   P2 补修（QA 复核发现）：Notepad 的 `render_full()` 原来是
   `render_band(0, contentH)`（内部会递增 OUT_SEQ）→ 再 `note_draw_dialog()`
   画模态层，WM 有可能在弹窗像素写完之前就合成一帧（Ctrl+O/W/S 弹窗晚一帧），
   所以早期"所有绘制路径的最后一步都是帧提交"并不成立。现把帧提交抽成
   独立的 `commit_frame()`，`render_band(y0, y1, commit)` 显式带参；
   `render_full()` 用 `commit=false` 画文本带 → 画模态层 → 最后
   `commit_frame()`。三个 `render_band()` 调用点全部显式传参（2 处 `true`、
   `render_full()` 内 1 处 `false`），打字主路径行为不变。
2. 新增 `wm_clients_new_frame()`（只读探测、不更新 `last_seq`，更新留给
   `wm_clients_poll_output()`）。桌面主循环在 30 Hz 重活限速之前检查；
   有新帧时本轮跳过限速直接走完合成。16 ms 冷却把 DOOM 之类连续渲染客户端
   的新帧合成限到 ~60 Hz，避免重活占满 CPU 又把鼠标采样拖涩。
3. 鼠标投递块整体移到重活限速之前：原来 30 Hz 采样会把双击的第二个按下沿
   合并掉（M2 门禁 2/6 假失败）。每轮只做几次整数比较，不变化就不写协议页。
4. 清掉 `wm_client.cpp` spawn 末尾一行 unreachable 的重复日志。
5. `notepad/main.cpp` 在 READY 之前逐字栅格化常用 ASCII 字形：字形缓存是
   进程内的，新窗口冷缓存会让第一个按键才惰性加载 glyf —— 实测首键上屏
   568 ms，而稳态只有 115 ms。预热把冷成本挪到用户开始打字之前（画在
   (4,4) 单字符不越界，随后 `render_full()` 清屏覆盖），首键降到 167 ms。

### 15.4 实测（QEMU TCG -smp4 -m2048M）

两组数据用途不同，不能混用：旧探针只用于同探针 A/B 相对对比；
修正探针给出可信的绝对上界。

| 指标 | 旧探针（相对对比用） | 修正探针（保守上界，绝对值） |
|---|---|---|
| 修复前 p50 / p99 | 413.8 / 447.6 ms | 未重采（需回退二进制重建镜像） |
| 修复后稳态 p50 | 115–179 ms | **52.4 ms / 114.5 ms**（两次独立运行） |
| 修复后稳态 p99 | 212–272 ms | **135.2 ms / 156.0 ms** |
| 冷启动 warmup max | 568 ms → 167 ms（字形预热） | **128.9 ms / 158.3 ms** |
| Notepad 内部 `input_lat`（20 行） | — | p50 5 µs / p99 155 µs |
| 端到端 `e2e_lat`（内核入环→画完，20 行） | — | p50 195 µs / p99 408 µs |
| TTF 字形缓存命中率 | — | 99 %（`glyf fetch=36`） |

修正探针 `tools/bin/display_latency_probe` 的关键改动（对应 15.6 的 B-1..B-6）：

1. 自动定位文本行：先发一个校准键 `'a'`，取整帧 diff 的 bbox 并排除
   底部 60 px 任务栏（2 Hz 时钟）与状态栏，得到紧条带
   `(416,268,692,300)`；支持 `--box` 覆盖。
2. 正向确认：只有条带内出现局部新墨迹簇（`new_ink >= 16` 且
   宽 <= 64 px、高 <= 38 px）才算上屏。实测命中簇恒为 `2×17 px` 的 2 px
   光标条 —— `render_band()` 与字形同一次绘制出来的
   `DrawFillRect(..., 2, ph, CARET)`。这是"本次按键的重绘已上屏"的正向
   证据，不是字符 OCR。
3. 逐键基线：每次 `sendkey` 前重新取一帧完整截图作为基线。
4. 完成同步：PPM 先截为 0，再从 P6 头算出精确完整长度
   `16 + 3*1280*800 = 3,072,016 B`，写满才解码；不信任 HMP 回复
   （上一轮迟到的回复会误"确认"半写文件，第一版修正就因此复现出
   2 ms 的假快样本）。
5. 时间戳：`upper = dump 完成 − 按键发出` 是严格上界（含一次 PPM 写
   与 QEMU HMP 调度延迟）；`lower = 相邻 dump 发出时刻中点` 只是宽松下界。
   两次运行 `lower` p50 从 2.3 ms 跳到 42.5 ms，说明 HMP 调度不可控，
   结论只用 `upper`。
6. 同一次运行并行记录 legacy 判据；两次运行 `legacy − strict` 均为
   +0.0 ms，三种判据在同一帧同时命中（见 15.6）。

判据改为机制判定：`strict upper p50<350 / p99<450 / warmup max<450 ms`，
把"帧提交已接通"与 2 Hz 时钟兜底（~500 ms）分开；不再沿用旧探针标定的
绝对 SLA。两次运行 `RESULT: PASS`，探针轮询开销 86.5–89.8 ms/次。

脚本与镜像：`tools/bin/start_explorer_smoke` / `tools/bin/client_churn_gate` 的随机端口
改为 bind+listen 预检（原来偶发落到 Windows 保留段，QEMU 直接退出、
表现为 rc=1 且无任何断言输出）；串口日志改用截断而非 `os.remove`
（Windows safe-delete 会拦截删除导致旧数据污染断言），并在 `finally` 里
把含 `STALL / #PF / panic` 的串口自动另存为
`*_fatal_<时间戳>_<pid>.log`。`tools/bin/input_latency_probe` 另修三处 bug：
单捕获组被当字符串取 `[0]`（61→6）、`drive_keys` 读到 prefill 旧统计行
提前返回、Ctrl+S 被键盘环淹没后重试。

回归（P2 补修 + 探针整改后重跑，5 次 QEMU 串行、无并发）：
`display_latency_probe --label after-final` PASS；`start_explorer_smoke` ×3
连续全 PASS（M1/M2/M3/M4 全绿、0 warning）；`client_churn_gate --cycles 20`
20/20 PASS（C1..C6 全绿、0 STALL/#PF/OOM）；`e2fsck -fn disk.img` 干净；
`disk.img:/notepad.elf` 与本地 md5 一致，`os.pkg` LZ4 roundtrip self-test OK。
`boot_stability_5x` 5/5 PASS 为此前结果（本轮未改内核，未重跑）。

关于"高负载串跑偶发 STALL"：证据链失效，结论已降级

早期版本在此处写过：串跑 smoke×3 + boot5x 后 churn 第 8 轮出现
`STALL WATCHDOG: CPU 0 waiting on lock=... (acquired at FFFFFFFF80050606)`，
`addr2line` 指向 `file_cache_tick` (`fc_idle.cpp:389`)，其它 CPU 仍打印
`[perf]`，判为单核锁饥饿。QA 复核指出这一段现在无法复核：
`client_churn_serial.log` 已被后续"单独 churn 10 / 0 STALL"那轮按
`open(...,"wb")` 截断覆盖；全仓库 `*.log` 与 `C:/ZSY/qa_verify/` 下
找不到含 `file_cache_tick` 或该锁地址的存档。仓库里确实有 4 份 11-08 的
旧日志含 `STALL WATCHDOG`，但格式是
`CPU N has not run for 3000 ms (reported by CPU M)`，属另一类早期现象，
与本条无关，不能拿来充当证据。

因此本条降级为当时未留证的运行观察：机制归因本身合理
（`fc_idle.cpp:389` 确为 `file_cache_tick()` 里的 `spinlock_lock(&s->lock)`），
但不作为可复核结论；`file_cache` 后台回收锁饥饿仍单独排期。本次回归链
（probe + smoke×3 + churn20 串行）未复现，`*_fatal_*.log` 归档 0 份、
各门禁 fatal 命中 0。今后任何一轮只要出现 fatal，串口会被自动另存，
不会再被下一轮覆盖。

### 15.5 剩余瓶颈（未做，需架构级改动）

* 整屏 `Compositor::Compose()` 在 QEMU TCG 下约 85–100 ms，是剩余 ~100 ms 的
  主体。`ComposeRows()` 是单线程行带路径，对客户端这种覆盖半屏的窗口更慢
  （实测主循环 30~38 it/s → 13~16 it/s，见第 12 章），故未启用。要把上屏压到
  < 50 ms 需要多线程行带合成或客户端 surface 直贴 framebuffer。
* 修正探针每次 `screendump` 的实测开销升到 86.5–89.8 ms（旧探针是
  34.8–45.5 ms）：现在必须等 PPM 写满 3,072,016 B 才解码，不再读半写文件。
  这个开销完全计入 `upper` 上界，所以 15.4 的绝对值是保守的；真实硬件
  （非 TCG）预计显著更低。
* `upper` 与 `lower` 之间仍有约 50–90 ms 的未分离区间，来源是 QEMU HMP
  命令从"发出"到"被主循环处理"的调度延迟（两次运行 `lower` p50 从 2.3 ms
  跳到 42.5 ms 即为此）。TCG 下无法用宿主线程把它扣干净；若要更精确，
  需在 guest 内打时间戳或加 trace 点，而不是继续在 HMP 侧估算。
* `programs/installer/main.cpp` 是静态一次性界面，未加帧提交（无感知需求）。

### 15.6 QA 只读复核（2026-11-14）与整改

独立 QA 对本章做了一次只读复核，结论 `REVIEW: FAIL`：产品代码与文档一致、
未发现代码回归；FAIL 全部落在测量方法学与证据链上。逐项处理：

| # | QA 指出的问题 | 处理 |
|---|---|---|
| A | 5 项产品修复的位置与 release 语义均与文档一致 | PASS，无需改 |
| A-P2 | `render_full()` 的帧提交早于模态层绘制 | 已修，见 15.3-1 |
| B-1 | "任意像素变化"近似**自证循环**：修复后重绘更频繁，判据更早触发，读数被系统性压低 | 改为文本行**局部新墨迹簇**正向确认；同一次运行并行记录 legacy 判据以量化偏差 |
| B-2 | 没有每次按键前重取基线，0.15 s 空闲后的合成会造出假快样本 | 每次 `sendkey` 前重新做一次完整截图并计算基线 |
| B-3 | `shot()` 只 sleep 6 ms 就读 3 MB PPM，可能读到半写文件或上一帧 | 先把 PPM 截为 0，再从 P6 头算出精确完整长度（3,072,016 B），写满才解码；**不信任 HMP 回复**——上一轮迟到的回复会误"确认"半写文件，第一版修正就因此复现出 2 ms 假快样本 |
| B-4 | `t0` 落在含固定 20 ms settle 的 `cmd()` 之前 | `send_key()` 无 settle，`t0` 取 `sendall()` 之后 |
| B-5 | 裁剪框 `(300,200,1100,650)` 硬编码 | 由校准键 `'a'` 的整帧 diff 自动定位文本行（实测 `(416,268,692,300)`，排除任务栏 2 Hz 时钟与状态栏），并支持 `--box` 覆盖 |
| B-6 | 脚本 docstring 写 `p50<150 / p99<250`，代码实际是 `220/320` | 统一为机制判据 `strict upper p50<350 / p99<450 / warmup<450` |
| C | 高负载 STALL 证据链失效：串口日志被后续 PASS 轮覆盖 | 无法恢复，15.4 已降级为"未留证的运行观察"；三个门禁新增 `archive_fatal()` 自动另存 |

一个反直觉的实测结果：QA 预判 B-1 会让"修复后"读数偏低；但补齐
B-2/B-3 后，两次运行的 `legacy − strict` 都是 +0.0 ms —— 三种判据
（固定大框任意像素 / 紧条带任意像素 / 局部新墨迹）在同一帧同时命中。
旧探针 115–179 ms 与修正探针 52–115 ms 的差距主要来自反方向偏差：
半写或过期 PPM 被 `frame_hash()` 的 `except` 静默跳过（多等一轮约 40 ms）
加上固定 +20 ms settle。这不否定 B-1 的风险（修复前后重绘频率不同确实会
破坏 A/B 等 bias），结论是：A/B 的相对方向仍有效，绝对值以 15.4 的
修正探针重采值为准。

## 16. 桌面外壳策略分离、Win11 对话框与 Notepad 滚动（2026-12）

这一章记录两件事：外壳机制与策略拆开，Lua 可以把桌面在 Windows 形态和 macOS 形态
之间切换；Notepad 的 Open/Close 对话框不再画在自己的画布里，而是由 WM 创建真正的
顶层窗口。两件事都改了 `programs/desktop`、`programs/notepad`、`programs/installer`
和 `lib/include/graphic/winstyle.h`。

### 16.1 机制与策略的边界

- **策略层** `programs/desktop/sky_policy.{h,cpp}`：只存一个 `SkyShellPolicy` 结构和
  几个纯函数。`SkyPolicyReset()` 恢复默认 Windows 策略；`SkyPolicyApplyPreset()` 套用
  Windows 或 macOS 预设；`SkyPolicyWorkTop/WorkBottom` 给出工作区上下内缩；
  `SkyPolicyClockBarTop/H` 给时钟定位；`SkyCtrlRect(bodyW, which, &x, &w)` 给出
  最小化/最大化/关闭三个命中矩形。
- **机制层** `main.cpp`、`loader.cpp`、`synthesizer/wm_client.cpp`：合成、z 序、焦点、
  拖拽、缩放、窗口回收、输入路由都不判断 `shell` 的值，只读策略数值。绘制与命中
  共用 `SkyCtrlRect`，所以控制键换到左边时点击区不会漂移。
- **Lua 入口** `sky.set_desktop_policy("macos"|"windows")` 或传 table 覆盖字段；
  `sky.get_desktop_policy()` 回读当前值。字段表和预设见 `lua-desktop.md` 第 3.5 节。

两种形态的具体差异：

| 部位 | Windows 形态 | macOS 形态 |
|---|---|---|
| 主栏 | 底部 44px 任务栏（半透明底、开始按钮、窗口胶囊、右侧时钟） | 顶部 28px 菜单栏（左侧应用名/菜单文字，右上时钟） |
| 程序坞 | 无 | 底部 84px 占用带，带内居中悬浮的 Dock 胶囊 |
| 工作区 | `barH = 44`，`maxTop = 0`，底部内缩 44 | `barH = 28`，`maxTop = 28`，底部内缩 84 |
| 窗口控制键 | 标题栏右侧三个字符按钮 | 标题栏左侧红黄绿圆点，标题居中 |
| 对话框/最大化 chrome | 与普通窗口同一套字符控制键 | 同一个红绿灯绘制路径（`SkyPaintDialogChrome` / `SkyPaintMaximizedChrome` 按策略选样式） |
| 强调色 | `0x60CDFF` | `0x0A84FF` |

策略变化后要改的地方都集中在几个入口：`main.cpp` 重新计算 `barH/maxH/maxTop`，重画
主栏/Dock，调用 `shell_sync_clean()` 更新动态行带（`Window::SetDynamicRows2`，窗口有
`dyn2` 字段两条带），刷新开始菜单和对话框，控制台最大化窗口重新布置，最后对每个
客户端调用 `wm_client_apply_policy()`。`wm_client.cpp` 里新增了 `rzRows` 记录上次
缩放表面用了多少行，避免换策略后复用旧尺寸的局部表面。主题重载回调把这条链路完整
跑一遍；单纯重绘而不重算几何会在切换后留下旧任务栏宽度的残影。

Lua 侧的实现位于 `lua_glue.cpp`：`lua_run_config` 在 `SkyStyleReset()` 后调用
`SkyPolicyReset()`，执行脚本，然后打印一行固定格式的策略日志：

```text
[desktop] policy: shell=windows bar=bottom bar_h=44 dock_h=0 controls=right style=glyphs accent=0x60CDFF
[desktop] policy: shell=macos bar=top bar_h=28 dock_h=84 controls=left style=traffic_lights accent=0x0A84FF
```

Installer 新增两份脚本：`theme_macos.lua` 在壁纸上画 0x141B33→0x4A2A5C 渐变、两处柔光
和底部山脊剪影，调用 `sky.set_desktop_policy{shell="macos"}` 并配深色 chrome；
`theme_windows.lua` 画 0x0B2A5E→0x2D7BD0 渐变和 Fluent 风格花瓣块，调用
`sky.set_desktop_policy{shell="windows"}`。`themes.index` 把两项追加在原有三项之后
（前 3 项下标不变，旧门禁的 Home/Down/Enter 选择 Mint 仍然有效）；`files.index` 也把
两项追加在末尾（第 2 项仍是 Aurora 主题）。`desktop.lua` 顶部写明策略用法，并显式调用
`sky.set_desktop_policy{ shell = "windows", bar_position = "bottom" }`：Windows 形态在脚本层
明确钉在底部任务栏，不依赖预设默认值；用户手动拖拽栏位得到的 `bar_pos` 持久化覆盖层在脚本
执行结束后回写，属于刻意保留的行为。
没写策略调用的旧主题（Aurora/Ember/Mint）重载时会因 `SkyPolicyReset()` 自动回到
Windows 形态——这一点也被门禁的"切回 Mint"步骤覆盖。

### 16.2 WM 对话框协议

协议扩充在 `lib/include/graphic/winstyle.h`，没有改客户端协议页前 24 个槽的含义：

| 槽/常量 | 方向 | 含义 |
|---|---|---|
| `[24] DLG_RESULT` | WM → 客户端 | 关闭结果：`-1` 表示取消（Esc/关闭按钮/外部原因），`>=0` 是选中项下标 |
| `[25] DLG_RSEQ` | WM → 客户端 | 对话框关闭序号，每关闭一次递增 1（release 语义），客户端据此判断结果就绪 |
| `[26] DLG_STATE` | WM → 客户端 | `1` 对话框打开中，`0` 已关闭 |
| `[32..] DLG_PAYLOAD` | 客户端 → WM | 整块按字节拷贝的 `SkyWinDialogRequest`，位于协议页字节偏移 256 |
| `SKYWIN_CMD_DIALOG_OPEN = 4` | 客户端 → WM | 读取载荷并打开对话框 |
| `SKYWIN_CMD_DIALOG_CANCEL = 5` | 客户端 → WM | 取消自己名下的对话框 |

`SkyWinDialogRequest` 固定布局：`kind`（`1` 列表选择 / `2` 分支选择）、`item_count`
（1..20）、`selected`（初始高亮）、`title[48]`、`message[128]`（可选错误提示行）、
`items[20][56]`。客户端用 `skywin_dlg_publish(q, req)` 写载荷，再发
`SKYWIN_CMD_DIALOG_OPEN` 命令。WM 在命令邮箱里按 64 位字逐字节拆回结构体；这里
槽下标是 32，直接按 `q[32 + (bi >> 3)]` 取字，**不能**再乘 8（早先实现多乘了一次 8，
WM 读到的是偏移 2048 处的零页，日志表现为 `items=1 title=`，对话框只能选中第 0 项）。

### 16.3 WM 侧实现：一个真正的顶层窗口

`main.cpp` 里有一个文件级 `WmDialogState g_dlg`，包含独立的 `Window`、`CompLayer*`、
560x480 的 `surface`（`DLG_SURF_W/H`）和自身的几何/滚动/按压状态。对话框 body 宽
460，最多显示 9 行，行高 30。打开流程 `dlg_open()`：

1. 若已有旧对话框先以 `replaced` 关闭；清空状态并拷贝标题、消息和条目；
2. `dlg_layout()` 按屏幕与策略工作区计算居中位置和可见行数，`dlg_visible_sel()` 把
   初始高亮夹进范围；
3. 复用 `g_dlg.surf`（首次 malloc），`dlg_paint()` 画阴影、圆角、标题栏、关闭控件、
   消息行、条目列表、选中高亮与滚动条，列表支持鼠标悬停高亮；
4. 填好 `Window` 字段后 `comp.RegisterWindowAuto()` 注册成独立图层，置
   `DLG_STATE=1`、`ForceFullCompose()`，串口打
   `[wm] dialog: open owner=... kind=list|choice items=N title=...`。

模态输入由三处保证：

- `wm_refocus()` 在 `g_dlg.open` 为真时把键盘焦点钉在 WM 自己的 reader slot，
  客户端读不到对话框期间的任何按键；
- 主循环的键盘处理在 `g_dlg.open` 时对每个按下事件调用 `dlg_handle_key()` 并直接
  `continue`：Up/Down/PgUp/PgDn/Home/End 改选择并重绘，Enter 以 `g_dlg.sel` 关闭，
  Esc 以 `-1` 关闭；
- 鼠标命中优先走 `pressHit=11`：点标题栏可拖动（`dlg_move_to` 受策略工作区边界约束），
  点关闭控件以 `-1` 关闭，点条目按下记录并在抬起时以该条目关闭，点对话框外部吞掉
  不穿透到后面的窗口。

关闭函数 `dlg_close()` 注销图层，写 `DLG_RESULT` 与 `DLG_STATE=0`，再以 release 递增
`DLG_RSEQ`，把 `g_wmKbd` 中除 WM 之外所有 reader 的消费游标推到 head（否则父客户端
会补读 Up/Down/Enter/Esc），最后打印
`[wm] dialog: close owner=... result=... reason=...`。`reason` 区分 `enter`/`esc`/`click`/
`close-button`/`client-cancel`/`owner-exit`/`owner-gone`/`policy`/`replaced`。如果
`owner` 进程退出或窗口消失，主循环先关闭对话框（`owner-exit`/`owner-gone`）；
切换主题策略时也会以 `policy` 关闭，避免对话框停在旧策略的坐标上。`dlg_open()`
失败时 WM 也必须回写 `DLG_RESULT=-1` 并递增 `DLG_RSEQ`，防止客户端死等 15 秒。

### 16.4 Notepad 接入

`programs/notepad/main.cpp` 删掉了旧的 `note_draw_dialog()`、`note_dlg_key()` 和
`g_dialog/g_dlgSel/g_dlgScroll` 状态，改为：

- `note_dlg_run(req)`：读取当前 `DLG_RSEQ` 作为旧值，`skywin_dlg_publish()` 写请求，
  `skywin_send_command(SKYWIN_CMD_DIALOG_OPEN)` 发命令，然后在 `sys_yield()` 循环里
  等 `DLG_RSEQ` 变化；超过 15 秒打 `[notepad] dialog=timeout` 并返回 `-1`；
- `note_open_dialog_flow()` / `note_close_dialog_flow()` 保留原来的文件索引、失败提示
  重开、保存/放弃/取消语义和全部串口标记，只是把"画对话框+本地按键"换成了
  `note_dlg_run()`；
- 返回后置 `g_dlgSync=1`，主循环据此把本地键盘游标同步到 WM 已经推进过的位置并丢弃
  旧快照里剩余的按键；打开新文件后置 `g_needFullRedraw=1` 要求整页重绘。

这样对话框可以画出父窗口边界之外（带独立阴影和遮罩），也能被鼠标拖动/点击，
而 Notepad 自己的内容区不再被浮层遮挡或需要为对话框重排文字。

### 16.5 构建、门禁与实测

编译链没有新增特殊依赖：`desktop` 的 Makefile 自动编入 `sky_policy.cpp`，重编
desktop/notepad/installer 后执行 `make -C programs` 把四个 ELF 和 `desktop.lua`
写进 `disk.img`，顶层 `make` 重建 `SkylineSystem-x86_64.iso`（7263 sectors）。

`res/scripts/test/desktop_features_smoke.ps1` 同步了以下内容：

- 磁盘预处理与清理列表加入 `theme_macos.lua`、`theme_windows.lua`，并核对它们不在
  首启残留里；
- 断言区新增 F1-F4：通过 Settings 选中第 4 项 macOS、第 5 项 Windows，检查
  `[desktop] theme: load path=/mp/theme_macos.lua` / `theme_windows.lua`、策略日志
  `shell=macos ... controls=left style=traffic_lights` 与 `shell=windows ... controls=right style=glyphs`，
  并比较 macOS/Windows 截图差异；随后切回 Mint 验证默认策略恢复；
- 磁盘断言 E1/E6/E7/E8 覆盖 `themes.index` 的 5 个主题、磁盘上的 5 份主题脚本以及
  macOS/Windows 脚本里的 `set_desktop_policy` 调用；
- 对话框断言 D1-D7 保持不变，串口额外核对 `[wm] dialog: open ... title=Open File` 与
  `[wm] dialog: close ... result=1 reason=enter`。

最近一次完整门禁（`desktop_features_smoke.ps1 -RequireNotepadMarkers -WaitSeconds 90
-ActionWaitSeconds 25`）结果 PASS、0 warning，覆盖 K0（无 STALL WATCHDOG）、
A1-A5、B1-B11、D1-D7、F1-F4、C1-C4、E1-E8。证据在 `desktop_features_serial.log`
和 `desktop_features_macos.ppm` / `desktop_features_windows.ppm` 等截图中。

排查过程中有一轮 QEMU 曾在启动几秒后出现 21 次 `STALL WATCHDOG`（CPU0 的锁记账停在
`VMM::CleanPM` 与 `file_cache_idle_handler` 的锁上，CPU2/3 等在同地址，伴随一次
`TLB shootdown: ACK timeout`），门禁无输入响应。该现象在随后重跑同一镜像时未复现，
且失败串口里没有任何本次新增的 WM 对话框或策略日志；当时定位到的是既有内核的
持锁被抢占/TLB ACK 记账窗口，不能归到本轮桌面改动，但说明这个内核问题仍可能偶发，
后续若再出现应优先保留串口现场并按 `kernel/src/arch/x86_64/vmm/vmm.cpp` 的
`WaitAcks()`/`CleanPM()` 调用链复查。

### 16.6 Win11/Fluent 对话框样式与鼠标交互

旧的对话框沿用桌面深色窗口 chrome，只能键盘选。现在 `sky_style.{h,cpp}` 增加一份独立的 `SkyDialogStyle`（默认半径 10、标题栏 `#F3F3F3`、内容区 `#FFFFFF`、描边 `#D4D4D4`、强调色 `#0067C0`、选中底 `#E5F1FB`、阴影 55%），`loader.cpp` 新增 `SkyPaintDialogChromeState`，WM 的 `dlg_paint()` 统一按这份皮肤绘制：

- 标题栏和按钮区是浅灰底，列表内容区是纯白底；标题栏下面有一条细分隔线；外框为 1 像素描边加 10 像素圆角，背后仍有软阴影。
- 右上角关闭按钮在常态下画深色叉号，悬停时底色变 `#C42B1C`、叉号变白，按下时底色变 `#B3261A`。
- 列表对话框（`Open File`）的每一行有 34 像素行高，选中行铺浅蓝底并在左侧画一条蓝色强调边条；鼠标悬停行铺 `#F0F0F0`；列表超过 8 行时可滚动，右侧有滚动条。
- 分支对话框（`Close Document`）在标题栏下方的按钮区排 3 个胶囊按钮，最多 144 像素宽、间距 8 像素、右对齐。主按钮（Save and Close）用强调色填充、白字；其余按钮用浅色面板底、深色字；鼠标悬停时变浅灰，按下有按压反馈。

鼠标路径不再是“只认点击文本”的硬编码：

- 按下时用 `dlg_btn_geom()` / `dlg_item_at()` / `dlg_close_hit()` 判断落在哪个控件，记录 `pressHit` 与按下控件；
- 松开时只在同一个控件内抬起才触发关闭，拖出控件外松开取消点击；
- 标题栏按住可拖动，`dlg_move_to()` 把窗口夹在当前策略的工作区内；
- 点击对话框外部会被吞掉，不会穿透到后面的 Notepad 或桌面；
- 列表既支持鼠标悬停高亮，也支持点击选中；上下键和滚轮都能改当前项。

串口仍保留完整轨迹，方便无头门禁核对：

```text
[wm] dialog: open owner=Notepad kind=list items=8 title=Open File
[wm] dialog: close owner=Notepad result=1 reason=enter
[wm] dialog: open owner=Notepad kind=choice items=3 title=Close Document
[wm] dialog: close owner=Notepad result=-1 reason=esc
```

Lua 可以用 `sky.set_dialog_style{...}` 改这套皮肤的圆角、颜色和阴影，用 `sky.get_dialog_style()` 回读；字段表见 `lua-desktop.md` 第 3.7 节。注意脚本只能改视觉参数，对话框的尺寸、按钮布局和命中矩形保持固定，避免皮肤变化把编辑区和输入路径带偏。重载主题时会先 `SkyDialogStyleReset()` 再执行脚本，因此没写这组接口的旧主题自动回到默认浅色 Win11 皮肤。

实测截图证据：`desktop_features_notepad_open.ppm` 是 Win11 浅色 `Open File` 列表，选中行为 `desktop.lua`；`desktop_features_notepad_close.ppm` 是 `Close Document` 分支对话框，三个按钮 `Save and Close` / `Discard and Close` / `Cancel` 均显示且首个按钮为强调色；`gate_ui_run.log` 显示整轮门禁 PASS、0 warning。

### 16.7 Notepad 内容区垂直滚动

Notepad 以前只能显示一屏文本，向下翻页要靠移动光标把内容顶上去，没有滚动条，也看不到当前位置。这一轮把内容区改成真正的视口模型：

- `g_scrollRow` 记录当前视口顶部对应的文档行号，`g_viewRows` 由内容区高度减去底部状态条后按行高算出，`note_max_scroll()` 返回最大滚动行，`note_clamp_scroll()` 夹住上下界。
- 绘制只遍历 `g_scrollRow .. g_scrollRow + g_viewRows - 1` 的文档行，底部状态条固定在内容区最下方，不随文本滚动；文本超过一屏时右侧出现细滚动条，滑块高度按“可见行数 / 总行数”计算，位置按 `scrollRow / maxScroll` 映射。
- 光标移出视口时 `note_ensure_cursor_visible()` 自动把视口带过去；`PageUp`/`PageDown` 一次翻一屏，`Ctrl+Home`/`Ctrl+End` 跳到文首/文末，文件重新打开时 `scrollRow` 归零。
- 鼠标事件从协议页 `[16..20]` 读取：滚轮一次滚 3 行，按住右侧滚动条滑块或轨道可拖动定位；拖动与滚轮都走同一个 `scroll_set()`，并立即触发整页重绘。
- 任何滚动都会写一行串口日志：`[notepad] scroll row=N max=M lines=K view=V`，门禁据此判断视口确实动了。滚动整页重绘只发生在滚动事件上；普通打字仍走原来的脏行带局部重绘。

实测截图证据：`desktop_features_notepad_opened.ppm` 中 Notepad 打开了 1588 字节的 `theme_aurora.lua`，右侧出现细滚动条，底部状态条显示 `Opened: /mp/theme_aurora.lua`；串口里能看到打开日志 `[notepad] opened path=/mp/theme_aurora.lua bytes=1588`。

### 16.8 文件系统重写：SkyExt4 与 SkyFAT

原先的 `lwext4` 与 `fatfs` 目录整体删除，替换成原创实现，内核里不再保留这两份第三方源码。本轮把两套核心按现代语义补齐，同时保持核心层不依赖内核服务、宿主测试直接拿普通文件当块设备。

- **SkyExt4**（`kernel/modules/common/fs/skyext4/`、`kernel/include/fs/skyext4*.h`）：超级块与块组描述符按 32/64 位字段解析，格式化器写 64 字节组描述符和完整功能位，支持多块组及每组备份。extent 树做到深度 2，连续写合并 extent，测试里 300 个连续块只占 300 个数据块，1361 个不连续 extent 形成 8 个叶块加 1 个索引块；经典直接/间接块仍可读和释放。新增 `skyext4_stat`、`truncate`、`unlink`、`rmdir`、`rename`、`link`、`symlink`、`readlink`、`chmod`、`chown`、`utimens`、`set_clock`，支持稀疏写和洞读、64 位时间戳、硬链接、快慢符号链接和内联目录操作；`skyext4_stats` 和 `ext4_mount_point_stats` 增加 `desc_size`、三个功能位字段和只读状态。`ext4_api.cpp` 挂载前注入 `RTC::ToUnixTime()` 时钟，所有新操作走 `SkyFsLock` 并转成负 errno 返回。校验方面默认启用 `metadata_csum` 和 `CSUM_SEED`：CRC32C 用 `0x82F63B78` 位运算、无最终异或，覆盖超级块、组描述符、块/inode 位图、完整 inode、目录尾和外部 extent 节点尾，挂载时逐项核对，写入、截断和分配/回收路径重算校验和，损坏返回 I/O 错误；只写低 16 位校验和的 e2tools inode 和不带 `metadata_csum` 的旧卷也能挂载。extent 树元数据块计入 `i_blocks`，格式化器默认写 `metadata_csum`，总块数要求是 8 的倍数。日志重放仍不在核心范围内。
- **SkyFAT**（`kernel/modules/common/fs/skyfat/`、`kernel/include/fs/skyfat*.h`）：在原来的 FAT12/16/32 BPB、簇链和基础读写上补齐 VFAT 长名写入、UTF-8 与 UTF-16LE 双向转换（含代理对和最多 20 个 LFN 槽位）、LFN 校验和与序号、精确 8.3 名称的 NT 大小写标志、`PREFIX~N.EXT` 唯一短名别名和跨簇目录槽位分配。新增 `skyfat_stat`、`statfs`、`truncate`、`unlink`、`rmdir`、`rename`、`set_attr`、`utime`、`check`，文件支持越过末尾定位、稀疏写补零、任意截断、只读属性拦截、DOS 时间戳与 Unix 秒互转；`rename` 支持跨目录移动、覆盖目标文件或空目录、更新 `..` 和阻断目录移入自身子树。FAT32 格式化写备份引导扇区（第 6 扇区）、FSInfo（第 1 扇区）和备份 FSInfo（第 7 扇区），分配和释放同步空闲计数与下一空闲提示；`skyfat_format` 在根目录写与引导扇区一致的卷标项，遍历时隐藏卷标项，根目录直属目录的 `..` 簇号写 0。`skyfat_check` 检查链交叉/循环、孤儿簇、坏簇、大小越界、空闲计数和 FSInfo 并支持修复。`fat_api.cpp` 为全部新 API 加了 `fatfs_*` 锁封装和 RTC 时钟注入；当前名称上限 255 个 UTF-8 字节，`SKY_FAT_CHK_LFN` 位预留但检查器暂未使用。

多核下的挂载与文件读写继续使用 `SkyFsLock`（`kernel/include/fs/skyfslock.h`）：记录持有线程、递归深度与关中断标志，争用时先开中断再做调度让步。早期版本直接用裸自旋锁，QEMU 里出现过 `STALL WATCHDOG` 和 `Yield under spinlock`；换成这套锁之后，`qemu_smoke.sh --wait 180 --disk disk.img` 以 249 个内核导出全绿通过。

扩展后的宿主测试在 `tests/fs/ext4_test.cpp` 和 `tests/fs/fat_test.cpp`：前者包含 2048 块与 33000 块两种临时卷、深度 2 extent 树、双块组、稀疏写、截断回收、权限/属主/时间戳、硬链接、符号链接和重命名，新增 `metadata_csum` 专项测试，逐类篡改超级块、组描述符、位图、inode、目录尾和 extent 尾确认拒绝，并在完整负载、深度 2 树和部分截断后调用 `e2fsck -fn`；后者对三种 FAT 卷各跑现代路径，覆盖 UTF-8 长名、emoji 代理对、短名别名冲突、只读属性、时间戳、文件与目录重命名、跨簇长目录、重挂载持久化、FSInfo/备份引导同步、损坏注入修复和只读挂载，共输出 `SKYEXT4 HOST TEST PASS`、`SKYFAT HOST TEST PASS`。另用 `e2fsck -fn` 和 `fsck.vfat -n -v` 从外部校验格式化器生成的三类 FAT 镜像和 SkyExt4 镜像，退出码均为 0；把 SkyExt4 格式化的 256 MiB `metadata_csum` 镜像用 e2tools 灌入程序后再跑 `e2fsck -fn` 同样干净，QEMU 能挂载该盘并进桌面。CI 的 `host-suites` 作业安装 `e2fsprogs`，运行 `make -B skyfs && ./bin/skyext4_test && ./bin/skyfat_test`，随后用 `mkfs.ext4 -O metadata_csum` 创建 64 MiB 真实镜像，带 `SKYEXT4_REAL_IMAGE` 重跑 `skyext4_test` 并在前后各做一次 `e2fsck -fn`；`kernel-build` 作业的 `disk.img` 也由 `mkfs.ext4 -q -F -O metadata_csum` 创建，后续程序灌盘、模块门禁和 QEMU 冒烟都覆盖带校验和的卷。

### 16.9 本轮验收摘要

- 桌面门禁：`desktop_features_smoke.ps1 -RequireNotepadMarkers -WaitSeconds 90 -ActionWaitSeconds 25` 通过，0 warning；K0、A1-A5、B1-B11、D1-D7、F1-F4、C1-C4、E1-E8 全部覆盖，日志与截图已刷新。
- 文件系统：`SKYEXT4 HOST TEST PASS`、`SKYFAT HOST TEST PASS`；`e2fsck -fn` 与三份 FAT 镜像的 `fsck.vfat -n -v` 退出码 0；`make kernel -j4`、用户库与程序盘、`SkylineSystem-x86_64.iso` 构建通过；`modules-check` 全 `[OK]`；使用 256 MiB `metadata_csum` 镜像的 `qemu-smoke: PASS`（43/44 个启动模块就绪、249 个内核导出、桌面就绪）。
- SPDX/REUSE：`tools/bin/check_spdx` 报 1495/1495 文件全覆盖，PASS。
- 构建门禁：`sky_style.cpp` 编入 desktop，`desktop.lua` 与 `theme_windows.lua` 都设置对话框皮肤；文档仓库同步更新桌面、Lua 主题和文件系统说明，并补全 SkyExt4/SkyFAT 现代语义、外部校验结果与已知边界。

## 17. 列表窗口的搜索框与滚动条（2026-12）

上一轮把 `Open File` 对话框换成了 Win11 浅色皮肤并支持鼠标，这一轮把同样的交互补到 Settings、Explorer 和 WM 的 `Open File` 列表上：每个列表窗口现在都有圆角搜索框、实时过滤、清空按钮和右侧滚动条，键盘和鼠标都能用。三处实现各自独立，没有把文件系统或窗口逻辑抽成共享库，原因是 Settings 是单进程主题列表、Explorer 是目录视图、`Open File` 是 WM 顶层对话框，三者的重绘和事件循环边界不同；共用一套代码反而要多绕一层窗口协议。

### 17.1 Settings 主题列表

- 布局：`SetLayout` 和 `set_layout()` 在标题、当前主题行下面插入 32 像素高的搜索框，列表区域在搜索框和底部快捷键提示之间。窗口默认高度从 430 收到 360，这样默认的 5 个主题一屏放 4 行，第 5 行自然溢出并显示滚动条；原先 430 高时 5 行刚好塞满，滚动条永远不出现，反而看不出滚动条是否工作。
- 搜索：`g_query[40]` 保存查询串，`g_filt[]` 保存过滤后的原始主题下标，`set_filter_rebuild()` 按主题名和 Lua 路径做大小写不敏感子串匹配。列表标题在有查询时显示 `Themes (1 / 5)` 这类计数，没有匹配时显示 `(no matching themes)`。
- 键盘：可打印字符追加到查询，Backspace 和 Delete 删字符或清空；`Esc` 在查询非空时先清查询，再按一次才退出 Settings；上下、翻页、Home/End 按过滤后的下标移动；Enter 仍用原始主题下标应用主题。查询为空且没有处于输入状态时，`r`、`i`、`l` 继续保留原来的“重载桌面脚本 / 拉起安装器 / 重载列表”快捷键。带 Ctrl 或 Alt 的按键不进搜索框，避免 `Ctrl+Alt+S` 这类桌面热键漏成字母 `s`。
- 鼠标：点击搜索框进入输入状态；点右侧 `x` 清空查询；按住滚动条滑块拖动、点击轨道翻页；单击行选中，700 毫秒内双击同一行等同于 Enter 应用主题；滚轮一次滚 3 行。滚动和搜索变化会置整页重绘，普通选行仍可以走局部重绘。
- 日志：搜索写 `[settings] search query=... matches=N/M`，滚动写 `[settings] scroll row=... max=... count=... rows=...`，鼠标点击/双击写 `[settings] mouse click ...` / `[settings] mouse open ...`，门禁只读串口就能确认过滤和滚动真的发生了。

### 17.2 Explorer 目录列表

- 视图映射：新增 `g_view[]`、`g_viewCount` 和 `exp_rebuild_view()`。`g_entries[]` 仍然保存目录的原始条目，绘制、命中测试、键盘选择和进入目录预览都先拿视图下标，再经 `exp_view_orig()` 回到原始条目。这样过滤后按回车不会打开错误文件，返回上级、重载、预览都保持原来的语义。
- 搜索与布局：`ExpLayout` 在路径栏和列表之间加 32 像素搜索框，路径栏、标题栏和页脚位置相应下移；标题右侧在有查询时显示 `7 / 27 items`。搜索框用深色圆角填充、放大镜图标、查询串光标和右侧 `x` 清空按钮，颜色跟当前 Mint 主题的深色面板走。
- 按键：查询为空时 `Backspace`/`Left` 返回上级、`R` 重载、`Esc` 退出这些原有快捷键不变；输入查询字符后 Backspace 先删查询字符，Esc 先清查询再退出，上下/Home/End/翻页按过滤结果移动，Enter 打开当前过滤条目。带 Ctrl/Alt 的按键同样不进查询。
- 滚动：滚动条几何由 `exp_scrollbar_geom()` 计算，只有过滤后条目数超过可见行数时才画；拖动走 `exp_drag_scroll()`，滚轮一次 3 行；日志为 `[explorer] search query=... matches=N/M cwd=...` 和 `[explorer] scroll row=... max=... count=... rows=... cwd=...`。鼠标双击的上一次点击下标也改为视图下标，日志里的 `idx` 和 `name` 则输出原始条目，方便对照 `/mp` 真实文件。

### 17.3 WM `Open File` 对话框

- `DLG_MAX_ROWS` 从 8 改成 6，列表最多显示 6 行；`DLG_SEARCH_H=32`、`DLG_SEARCH_GAP=10` 的搜索框放在标题栏和列表标题之间，现有 8 项（7 个文件加 `Cancel`）在一屏放不下，右侧始终有滚动条。搜索框配色沿用 Win11 浅色对话框皮肤：白底、灰色圆角边框、放大镜图标、右侧 `x` 清空按钮，聚焦或有查询时边框改用强调蓝。
- 过滤映射：`filter[]` 保存每个视图行对应的原始条目下标，`dlg_rebuild_filter()` 按条目显示名做大小写不敏感匹配；列表绘制、滚动、选中和鼠标命中都走 `filter_count` 与视图下标。`dlg_result_for_view()` 在关闭时把视图下标换回原始条目下标再回传给 Notepad，因此过滤后按 Enter 打开的一定是对应文件，不会把过滤序号当文件序号。
- 按键：可打印字符追加到 `query[48]`，Backspace/Delete 编辑，Esc 有查询时先清查询、再按一次才关闭对话框；上下/Home/End/Enter 与原先一致。带 Ctrl/Alt 的按键不进搜索框，避免 `Ctrl+O`、`Ctrl+W` 这类组合键污染查询。鼠标点清空按钮、点行、拖动滚动条和滚轮滚动都在 `dlg_press`/`dlg_release` 里处理。
- 日志：每次查询变化写 `[wm] dialog: search owner=Notepad query=... matches=5/8`；清空后写 `query=(empty) matches=8/8`，门禁据此区分“清搜索”和“关对话框”。

### 17.4 门禁与截图证据

`res/scripts/test/desktop_features_smoke.ps1` 在原有 Settings/Notepad/Explorer 流程上补了三条新路径：

- Settings：发 `Ctrl+Alt+S` 聚焦后输入 `aurora`，等串口出现 `[settings] search query=aurora matches=1/5`，截 `desktop_features_settings_search.ppm`，再发 Esc 清查询；新增断言 B12、B13 检查过滤日志和过滤前后帧差。
- `Open File`：打开对话框后输入 `theme`，等 `[wm] dialog: search owner=Notepad query=theme matches=5/8`，截 `desktop_features_notepad_open_search.ppm`；再发 Esc 等 `query=(empty) matches=8/8` 确认对话框没被关掉，然后才按 Down/Enter 打开第二项；新增断言 D2b、D2c、D2d。
- Explorer：发 `Ctrl+Alt+E` 等 `[explorer] readdir path=/mp` 完成，截 `desktop_features_explorer.ppm`（27 项，右侧滚动条可见，当前 Mint 主题面板）；输入 `theme` 后等日志过滤为 7/27，截 `desktop_features_explorer_search.ppm`；发 Esc 等查询变回 `(empty) matches=27/27`，这次先不退出窗口，避免门禁把时间耗在收尾上；新增断言 F1-F4。

最后一次本地门禁输出 `DESKTOP FEATURES: PASS (0 warning(s))`；`desktop_features_settings.ppm` 里 5 个主题显示 4 行、右侧有滚动条，`desktop_features_notepad_open.ppm` 里 Win11 对话框右侧有滚动条，`desktop_features_explorer.ppm` 里 27 个条目带滚动条，`desktop_features_explorer_search.ppm` 里查询 `theme` 后标题显示 `7 / 27 items [syscall]`。串口里同时能看到 `[settings] search query=aurora matches=1/5`、`[wm] dialog: search owner=Notepad query=theme matches=5/8` 和 `[explorer] search query=theme matches=7/27`。内核侧改动通过 `qemu-smoke: PASS`（249 个内核导出），许可证说明见 `license.md`。

## 18. 桌面外壳三项改造：首词图标、拖拽重排与 Task View（2026-12）

### 18.1 未注册图标的程序：显示程序名第一个英文单词

桌面没有位图图标注册表，此前任务栏药丸画 14×14 通用色块、macOS Dock 画标题首字母。现改为在图标位直接显示程序名第一个英文单词：

- 新增 `programs/desktop/sky_app_label.{h,cpp}`：纯字符串模块，`first_word()` 做路径剥离 → 空格/分隔符切词 → camelCase/PascalCase 边界（`OpenFile` → `Open`、`HTTPClient` → `HTTP`，`X11`/`Wayland` 原样保留）→ 别名（`Skyline Console` → `Console`）→ 品牌前缀剥离（skyline/sky/system/os/app/application）→ 空/非 ASCII 回退 `?`；另提供 `capitalize`、`to_lower`、`truncate_chars`、`truncate_pixels`、`estimated_width`。
- 任务栏药丸不再绘制通用色块，改为直接用首词作为标签（宽度按首词估算并截断，运行中 accent 下划线保留）；macOS Dock 42×42 图标位改用首词、首字母大写并按像素宽度截断（保留省略号）。
- 覆盖 `Notepad`、`Settings`、`Explorer`、`Console`（`Skyline Console`）、`X11`、`Wayland` 等窗口；每个新标题首次绘制时输出串口标记 `[appicon] label title=<完整标题> word=<首词标签>`。
- 宿主单测 `tests/desktop/sky_app_label_test.cpp` 已接入 CTest（`sky_app_label_test`，29 项全部通过）。

### 18.2 底栏/程序坞鼠标拖拽重排与底栏上下吸附

- 新增 `programs/desktop/sky_shell_drag.{h,cpp}` 纯状态机：按下 → PRESSED，位移超过 6px Chebyshev 阈值才进入 ACTIVE；释放返回 `active / was_click / cancelled / from_slot / to_slot / snap`。`to_slot` 是摘出被拖条目后剩余列表中的插入下标；上下吸附以屏幕中线 ±24px 为中性带，中性带回退当前 `bar_pos`。阈值内的按下/释放仍走原有点击（最小化/还原/聚焦）语义，不会误触发拖拽。
- `main.cpp` 接线：任务栏药丸与 Dock 图标按下时启动状态机；拖动过程中绘制 accent 插入位置指示线（任务栏底/顶吸附另画 4px 边缘预览线）；释放时提交重排与吸附，若窗口在中途关闭则取消并输出 `[shell] drag cancel`。
- 持久化策略层扩展 `programs/desktop/sky_policy.{h,cpp}`：新增 `SkyShellPersist` 覆盖层、`SkyPolicyOrderMap/OrderCommitDrag/OrderSet/OrderSnapshot`、`SkyPolicyLoadShellCfg/SaveShellCfg/ApplyPersistOverrides`。配置主路径 `/mp/desktop_shell.cfg`，兜底 `/tmp/desktop_shell.cfg`；`bar_pos=top|bottom` 与 `entry_order=console,Notepad,...` 保存用户拖拽结果。窗口重排只改显示顺序：仍存在的条目保序、新窗口追加末尾、已关闭窗口的键丢弃；`wm_client_by_order` 的 id 语义保持不变。
- 主题兼容：`lua_glue.cpp` 的 `set_desktop_policy` 新增可选 `entry_order` 表预设，`get_desktop_policy` 返回当前顺序快照；主题脚本执行结束后 `SkyPolicyApplyPersistOverrides()` 回写用户保存的 `bar_pos`，因此切换 Windows/macOS/其它主题不丢失手动布局。
- 宿主单测 `tests/desktop/test_shell_drag.cpp` 已接入 CTest（`test_shell_drag`，45 项检查全部通过）。
- 串口标记：`[shell] drag begin`、`[shell] reorder id=<id> from=<a> to=<b>`、`[shell] bar_pos=<top|bottom> saved`、`[shell] drag cancel`。

### 18.3 Win11 风格 Task View / 程序鸟瞰图

- 新增 `programs/desktop/sky_taskview.{h,cpp}`：16:10 卡片网格布局、最近邻缩略图采样、卡片标题省略号截断、`TV_MAX_CARDS=12`；纯几何/采样辅助不依赖 WM 状态。
- `main.cpp` 集成全屏 ARGB overlay（与开始菜单/对话框/登录门禁同一 `RegisterWindowAuto` + `ForceFullCompose` 机制）：
  - 入口：Windows 任务栏开始按钮右侧固定 Task View 按钮（双叠窗图标），全局快捷键 **Ctrl+Alt+Tab**（PS/2 驱动无 F1–F12 keycode，故不用 F3）；macOS 顶栏/Dock 形态暂不放置按钮，但快捷键仍可用。
  - 枚举 Console 主窗口 + 全部 `WmClient`（含最小化窗口）；缩略图源：Console/普通客户端取 `place.desk_surf` 内容区，Linux GUI 窗口取 `linux_surface_va`。
  - 交互：点击卡片恢复最小化窗口、置顶并聚焦，然后关闭鸟瞰图；点击卡片右上关闭按钮走现有 `wm_client_close` / Console 关闭路径且鸟瞰图保持打开并重排；Esc / 点击遮罩空白 / 再点任务栏按钮 / 再次快捷键均可关闭；悬停卡片白边、当前焦点卡片 accent 描边。
  - 输入隔离：打开期间焦点钉在 WM reader slot，底层客户端鼠标与 `linuxgui_keyboard` 转发门控，鼠标事件全部分流到鸟瞰图；关闭时丢弃模态期间堆积按键。主题重载时连同鸟瞰图关闭（`reason=policy`）。
  - 动态更新：每帧轮询窗口数量与 pid 序列，集合变化才重绘并输出 `[taskview] layout n=<count>`。
- 串口标记：`[taskview] open reason=<hover|click|toggle> n=<count>`、`[taskview] close reason=<leave|click|toggle|esc|outside|focus|policy>`、`[taskview] pin reason=click`、`[taskview] focus title=<标题>`、`[taskview] close_window title=<标题>`、`[taskview] layout n=<count>`。

### 18.4 自动化验收脚本

- 新增 `res/scripts/test/desktop_shell_rework_smoke.ps1`（纯 PowerShell 5.1+，无 Python）与说明 [desktop-shell-rework-smoke.md](./desktop-shell-rework-smoke.md)：启动 QEMU → HMP 监控 `sendkey` / 鼠标 / `screendump` → 串口标记断言 → PPM 截图落盘。
- 主要参数：`-Root/-Qemu/-Iso/-DiskImage/-OutDir/-WaitSeconds/-ActionWaitSeconds/-MonitorPort/-SnapshotFormat/-ReadOnlyDisk/-DryRun/-AllowPending/-RequireMarkers/-TaskViewKey`（默认 `ctrl-alt-tab`）/`-BarToggleKey`/`-MarkerOverrides`。默认把原盘复制到 `work\disk_copy.img` 再挂载，`-ReadOnlyDisk` 使用 `readonly=on` + `-snapshot`，全程不格式化原盘；缺盘时退出码 3（SKIP）。
- 默认断言标记即 18.1–18.3 列出的 `[appicon]`、`[shell]`、`[taskview]` 串口行；脚本会交叉校验 `word` 是 `title` 的首个空白分词，并以首帧 PPM 头探测分辨率。PS2 鼠标为相对位移，点击/拖拽命中为按帧缓冲比例估算的坐标，真实断言以串口标记为准、PPM 截图为视觉证据。
- 构建与测试结果：`cmake --build build --target programs` 生成全部程序与 `programs.saf`；`ctest` 22/22 通过（含 `sky_app_label_test` 与 `test_shell_drag`）。

### 18.5 Task View 悬停临时态与点击固定态（2027-01-01）

7335f9ac 给鸟瞰图补了鼠标 hover 开合与点击固定（pin）两条路径，开合状态由 `g_tvOpen` +
`g_tvPinned` 两个布尔位表达（`programs/desktop/main.cpp`）：

- **hover 临时态（未固定）**：无更高优先级模态（对话框 / 开始菜单）时，指针进入任务栏
  Task View 按钮命中区，主循环每轮检查到鸟瞰图未打开即 `tv_open("hover")`，此时
  `g_tvPinned=false`；指针离开按钮、且不在任何卡片或卡片关闭按钮命中区上时，自动
  `tv_close("leave")`。
- **点击固定态**：点击任务栏按钮走独立的 `tv_button_click()`，与快捷键 `tv_toggle()` 分开：
  - 鸟瞰图未打开 → `tv_open("click")` 并置为固定；
  - hover 临时态（未固定）→ 直接转固定，打 `[taskview] pin reason=click`，不重复 open；
  - 已固定 → `tv_close("click")` 关闭。
  固定态下指针移开按钮 / 卡片不会触发 leave 自动收起。
- **快捷键** Ctrl+Alt+Tab 仍走 `tv_toggle()`：打开即固定（`tv_open("toggle")` + pinned），
  再按关闭（`tv_close("toggle")`）。
- 卡片 hover 高亮路由到本轮 hover 检查块内（旧实现错嵌在对话框块内，对话框未开时不会执行）；
  其余关闭路径语义不变：Esc `esc`、点击遮罩外部 `outside`、聚焦到其它窗口 `focus`、
  主题重载 `policy`。

串口 `reason` 取值以 `main.cpp` 实际打点为准：

| 报文 | reason 取值 | 触发路径 |
|---|---|---|
| `[taskview] open reason=<r> n=<count>` | `hover` / `click` / `toggle` | 悬停按钮临时打开 / 点击按钮直接打开 / 快捷键打开 |
| `[taskview] pin reason=click` | `click` | hover 临时态点击按钮转固定 |
| `[taskview] close reason=<r>` | `leave` / `click` / `toggle` / `esc` / `outside` / `focus` / `policy` | 移开收起 / 固定态点击关闭 / 快捷键关闭 / Esc / 点遮罩外部 / 聚焦失焦 / 主题重载 |

本地验证证据（未纳入 Git 跟踪的本地工具线，位于仓库 `build/verify_tv/`，不是仓库内已跟踪脚本）：
`final_run/report.txt` 记录 20 项断言全部 PASS，序列为 hover → `open reason=hover n=6` →
leave → `close reason=leave` → 点击 → `open reason=hover n=6` + `pin reason=click` →
固定态移开不关闭 → 再次点击 → `close reason=click`（随后停在按钮上触发 hover 重开，移开后
`close reason=leave`）；截图 `02_hover` / `03_leave` / `04_pin` / `05_pin_hold` / `06_close`
对应各阶段。报告同时记录墙钟 desktop_ready=2.366s、guest perf=0.754s（≤5s 启动预算）。

### 18.6 运行截图（Task View hover / leave / pin / close）

以下截图来自上述 QEMU 实机验证（1024×768，按操作时序排列；图片位于本目录，相对路径引用）：

| 阶段 | 截图 |
|---|---|
| 01 启动后：底部任务栏可见，右侧为 Task View 按钮 | ![启动后底部任务栏与 Task View 按钮](./taskview-01-boot.png) |
| 02 悬停按钮：弹出 Task View 鸟瞰图，6 张窗口缩略图可见 | ![悬停 Task View 按钮弹出鸟瞰图](./taskview-02-hover.png) |
| 03 移开按钮：鸟瞰图自动收起，恢复桌面 | ![移开后鸟瞰图消失恢复桌面](./taskview-03-leave.png) |
| 04 点击按钮：hover 临时态转为固定态 | ![点击 Task View 按钮固定鸟瞰图](./taskview-04-pin.png) |
| 05 固定后移开：鸟瞰图保持打开，不随鼠标离开收起 | ![固定后移开光标鸟瞰图仍保持](./taskview-05-pin-hold.png) |
| 06 再次点击：关闭鸟瞰图，恢复桌面 | ![再次点击关闭鸟瞰图恢复桌面](./taskview-06-close.png) |
