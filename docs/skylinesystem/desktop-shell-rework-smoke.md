<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 桌面外壳改造冒烟门禁（desktop_shell_rework_smoke.ps1）

面向桌面外壳改造主线的无头（headless）PowerShell + QEMU HMP 门禁。纯 PowerShell，不依赖 Python。覆盖三条并行特性工作流：

- **A** — 图标标签：未注册程序在任务栏 / Dock 胶囊槽位上显示 `short_label(title)`：先套用既有 `first_word` 规则（整标题别名、路径剥离、分隔符 + camelCase 切分、品牌前缀剥离），再取首词的前 3 个 ASCII 字母数字字符（保留大小写）；≤3 字符原样保留；非 ASCII / 无效字符回退为 `?`。覆盖范围：Notepad、Settings、Explorer、Console、X11、Wayland。示例：Notepad→Not，Settings→Set，Explorer→Exp，Installer→Ins，`Installer / Setup`→Set，DOS→DOS，GCC Toolchain→GCC，X11 client→X11，Wayland - wayland_demo→Way，Linux GUI Demo→Lin，Skyline Console→Con。
- **B** — 任务栏 / 底栏胶囊：鼠标拖拽排序，栏位可上下移动，普通点击不会误触，拖拽顺序持久化，兼容主题。
- **C** — Win11 风格任务视图（Task View）：任务栏按钮 + 快捷键打开，缩略图网格带标题 / 关闭按钮 / 焦点，Esc 或按钮点击关闭，窗口增删时网格刷新。产品侧另已支持悬停按钮临时打开、移开收起、点击固定（pin），但本门禁脚本的流程与断言未随该交互改动。

## 运行

```powershell
powershell -File res/scripts/test/desktop_shell_rework_smoke.ps1 `
    -OutDir test-results/desktop_shell_rework
```

空跑（解析路径、打印计划中的 QEMU 参数 + 标记正则，不启动引导）：

```powershell
powershell -File res/scripts/test/desktop_shell_rework_smoke.ps1 -DryRun
```

## 登录门禁（自动登录）

桌面直接进入默认账户：没有登录卡片，也没有提交密码的步骤。在 `desktop ready` 串口标记之后，脚本：

- 等待 `[desktop] autologin user=<name> uid=<uid>`，并据此报告 `login gate: no login screen (autologin)` 的 PASS/FAIL；
- 断言旧的登录提交流程从未输出：串口日志中不得出现 `[desktop] login ok`；
- 取自动登录后的第一帧桌面画面存为 `shots/01_desktop.ppm`。

旧脚本步骤（Tab 到密码输入框、输入 `root`、提交、等待 `[desktop] login ok user=root uid=0`）已移除；不发送任何登录按键序列。

## 参数

| 参数 | 默认值 | 含义 |
|---|---|---|
| `-Root` | 由脚本路径推断的仓库根目录 | 仓库根目录。 |
| `-Qemu` | `SKYLINE_QEMU` 环境变量，否则 `C:\Program Files\qemu\qemu-system-x86_64.exe` | QEMU 可执行文件。 |
| `-Iso` | `<Root>\SkylineSystem-x86_64.iso` | 引导 ISO。 |
| `-DiskImage` | 自动发现 | 既有 ext4 磁盘镜像；绝不执行 `mkfs.ext4`。 |
| `-KernelDir` | 未使用（ISO 引导） | 预留给后续独立内核引导。 |
| `-OutDir` | `<Root>\test-results\desktop_shell_rework` | 串口日志、`shots/` 帧、`work/` 一次性磁盘副本。 |
| `-WaitSeconds` | 90 | 桌面就绪标记的超时时间（秒）。 |
| `-ActionWaitSeconds` | 12 | 每个动作等待特性标记的时长（秒）。 |
| `-MonitorPort` | 0（空闲临时端口） | 固定 HMP telnet 端口。 |
| `-SnapshotFormat` | `ppm` | `ppm` 或 `png`（QEMU `screendump format=`）。 |
| `-ReadOnlyDisk` | 关闭 | 以只读方式挂载原始磁盘，而不是复制一份。 |
| `-DryRun` | 关闭 | 仅校验路径 / 参数；不启动 QEMU。 |
| `-AllowPending` | 关闭 | 缺失新特性标记记为 WARN 而非 FAIL。 |
| `-RequireMarkers` | 关闭 | 标记缺失即硬性失败（默认行为）。 |
| `-TaskViewKey` | `ctrl-alt-tab` | 打开 / 关闭任务视图的 Sendkey；留空则回退为点击任务栏按钮。 |
| `-BarToggleKey` | 无 | 可选的 Sendkey，用于切换栏位上下位置；否则通过拖拽栏位手柄在底部与顶部区间之间移动。 |
| `-MarkerOverrides` | `""` | 替换默认标记正则，以 `;` 分隔的 `name=regex`，例如 `taskview_open=tv open n=(?<n>\d+)`。 |

## 磁盘安全

- 默认：原始磁盘复制到 `work/disk_copy.img`，挂载副本；原始磁盘绝不被写入。
- `-ReadOnlyDisk`：以 `readonly=on` 加 `-snapshot` 挂载原始磁盘。
- 脚本**绝不**运行 `mkfs.ext4`，也不修改产品源码或 CI 配置。

磁盘发现顺序：`-DiskImage`、`SKYLINE_DISK`、`<Root>\disk.img`、`<Root>\build\disk.img`、`<Root>\build-agent1\disk.img`，再之后是存在时的本地参考副本。磁盘缺失时退出 **3（SKIP）**，并给出明确提示。

## 串口标记（默认）

| 名称 | 默认正则 |
|---|---|
| `autologin` | `\[desktop\]\s+autologin\s+user=(?<user>\S+)\s+uid=(?<uid>\d+)` |
| `appicon` | `\[appicon\]\s+label\s+title=(?<title>.+?)\s+word=(?<word>\S+)` |
| `drag_begin` | `\[shell\]\s+drag\s+begin` |
| `reorder` | `\[shell\]\s+reorder\s+id=(?<id>\d+)\s+from=(?<from>\d+)\s+to=(?<to>\d+)` |
| `bar_pos` | `\[shell\]\s+bar_pos=(?<pos>top\|bottom)\s+saved` |
| `taskview_open` | `\[taskview\]\s+open\s+n=(?<n>\d+)` |
| `taskview_focus` | `\[taskview\]\s+focus\s+title=(?<title>.+)` |
| `taskview_close_win` | `\[taskview\]\s+close_window\s+title=(?<title>.+)` |
| `taskview_close` | `\[taskview\]\s+close\s+reason=(?<reason>\S+)` |

若落地实现的报文略有不同，可通过 `-MarkerOverrides` 按名称整体覆盖对应正则；脚本还会交叉校验 `word` 等于 `sky_app_label::short_label(title)`（首词截断到前 3 个 ASCII 字母数字字符，保留大小写）。

`[taskview]` 默认正则覆盖 `open n=`、`focus title=`、`close_window title=`、`close reason=`。当前桌面构建的 open 报文实际为 `[taskview] open reason=<hover|click|toggle> n=<n>`，另有一条 `[taskview] pin reason=click`；默认 `taskview_open` 正则未含 `reason=` 段，需要按新报文匹配时通过 `-MarkerOverrides` 整体覆盖对应正则。`[appicon]` 与 `[shell]`（`drag begin`、`reorder`、`bar_pos ... saved`）报文遵循约定；若宿主接线落地了不同的标签或字段布局，通过 `-MarkerOverrides` 调整匹配正则。

## 坐标基准

客户机指针是 PS2 相对鼠标；HMP `mouse_move <dx> <dy>` 为相对位移。几何分辨率默认 1280x800，并根据第一帧 PPM 头部重新探测。位置以 framebuffer 比例表示：

- 底栏胶囊行 `y = H - barH/2`（`barH` 回退值 36 px）；
- 胶囊 1 中心 `x = W*0.12`，胶囊 2 中心 `x = W*0.24`；
- 任务视图按钮 `x = W-30`，`y = H - barH/2`；
- 卡片 1 中心 `(W*0.22, H*0.42)`，关闭按钮 `卡片中心 + (cardW/2-10, -cardH/2+10)`。

命中框依赖当前运行的主题；未命中表现为缺失串口标记（WARN/FAIL），而不是崩溃。

## 呼出快捷键（既有全局绑定）

`ctrl-alt-n` Notepad，`ctrl-alt-s` Settings，`ctrl-alt-e` Explorer，`ctrl-alt-t` DOS Console，`ctrl-alt-g` Linux GUI（X11），`ctrl-alt-tab` 任务视图。当前构建中 Wayland 没有全局绑定，其图标检查保持 pending 状态。

## 退出码

| 码值 | 含义 |
|---|---|
| 0 | PASS（除非要求标记必达，否则允许存在 WARN） |
| 1 | 断言失败 |
| 2 | 环境 / 准备失败（QEMU / ISO 缺失） |
| 3 | SKIP（无可用磁盘；前置条件尚未落地） |

## 已知阻塞 / 限制

- 仓库中不附带当前构建的 `disk.img`；它由 CI `kernel-build` 作业产出。缺少它时门禁退出 3。
- 任务视图开合与栏位上下位置在最终构建中可能暴露专用快捷键；届时通过 `-TaskViewKey` / `-BarToggleKey` 传入。
- PS2 相对指针意味着点击属于尽力而为；真正的断言依赖串口标记，截图仅作为视觉证据。
