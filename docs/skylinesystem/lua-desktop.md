<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 桌面 Lua 主题脚本（desktop.lua）：脚本绘制壁纸 + 可编程窗口样式

> 目标：桌面（`programs/desktop`）启动时用 **LuaJIT 2.1**（`/mp/luajit.so`，独立编译的
> 共享库）执行 `/mp/desktop.lua`。壁纸完全由脚本直接画进 wallpaper framebuffer（C++ 只提供
> framebuffer 原语，不解析渐变/颜色等主题参数）；窗口 chrome 通过受控
> `sky.set_window_style` 配置。Lua 运行时不开放 io/os/package 等能力。

## 1. 组成

| 部分 | 位置 | 说明 |
|---|---|---|
| Lua 运行时 | `lib/luajit/`（源码）→ `lib/bin/luajit.so`（产物） | vendored LuaJIT v2.1（上游 MIT，见 `COPYRIGHT`）；freestanding 构建，只编 core + base/string/table/math/bit/debug，不启用 io/os/package/jit/ffi |
| 沙箱开库 | `lib/luajit/sky/lib_init_sky.c` | Skyline 专用 `luaL_openlibs`：只开 base（coroutine 已并入）/table/string/math/bit/debug。上游那份会无条件拉进 io/os/package/jit，而 `luajit.so` 根本没编这四个库 |
| 宿主胶水 | `programs/desktop/lua_glue.cpp` | 创建 `lua_State`、注册 `sky.*`（含 wallpaper framebuffer 绘制原语）、加载脚本、错误回退、串口日志 |
| 运行期窗口主题 | `programs/desktop/sky_style.{h,cpp}` | 窗口 chrome 颜色/圆角/阴影；默认值来自 `lib/include/graphic/winstyle.h`。壁纸不在此配置 |
| 桌面外壳策略 | `programs/desktop/sky_policy.{h,cpp}` | 外壳形态（Windows/macOS）、主栏与程序坞几何、窗口控制键位置与样式、强调色；机制层只读这些数值，不关心当前形态 |
| 壁纸缓冲 | `programs/desktop/main.cpp` 的 `wallBuf` | `SkyLuaInit(wallBuf, w, h)` 把该 framebuffer 暴露给脚本绘制；之后作为合成器 layer 0 |
| 默认脚本 | `programs/desktop/desktop.lua` | 构建时 `e2cp` 到用户盘 `/mp/desktop.lua`；缺失时用 `lua_glue.cpp` 内嵌兜底脚本 |
| 用户态 libc 补充 | `lib/stdc/` | Lua 需要的标准 C API（setjmp/longjmp、locale、time、math、stdio、string 等），宿主测试见 `tests/stdc/` |

`desktop.elf` 的 `DT_NEEDED` 是 `[libsky.so, luajit.so]`，内核加载器（`kernel/src/elf/elf_dyn.cpp`）
在加载期把两个 `.so` 各自映射到 `DL_SO_BASE + k * DL_SO_STRIDE` 并完成重定位。

### 1.1 LuaJIT 构建要点

`lib/luajit/Makefile` 是两阶段构建（LuaJIT 的固有要求）：

1. 宿主工具 `host/minilua`（跑 dynasm + genversion）与 `host/buildvm`（生成 `lj_vm.S` /
   `lj_bcdef.h` / `lj_ffdef.h` / `lj_libdef.h`），用宿主 gcc 编，不进镜像；
2. 生成物 + 上游核心 `.c` 用 Skyline freestanding 标志编成 PIC，链成 `lib/bin/luajit.so`，
   libc 符号全部留给 `libsky.so`（`DT_NEEDED=libsky.so`）。

目标侧配置（与上游 `ps4build.bat` / `ps5build.bat` / `nxbuild.bat` 的 freestanding 组合一致）：

| 开关 | 原因 |
|---|---|
| `-DLUAJIT_TARGET=LUAJIT_ARCH_X64 -DLUAJIT_OS=LUAJIT_OS_OTHER` | 关掉全部 POSIX 分支（dlopen / pthread / sys/mman / sys/wait / unistd） |
| `-DLUAJIT_DISABLE_JIT` | JIT 的 mcode 需要 `mmap PROT_EXEC`，本系统用户态只有 `SYSCALL_MMAP`，没有 `mprotect` |
| `-DLUAJIT_DISABLE_FFI` | FFI 依赖 dlopen + ctype/ccall/clib 一整套，freestanding 下给不出来 |
| `-DLUAJIT_USE_SYSMALLOC` | 用 libsky 的 malloc/realloc/free 顶掉 `lj_alloc.c` 的 mmap 分配器 |
| `-DLUAJIT_SECURITY_PRNG=0` | 本系统没有熵源，PRNG 退化成固定种子（只影响 `math.random` 与字符串哈希种子） |
| `-DLUAJIT_NO_UNWIND` | 不生成 DWARF 展开表，错误回退走 VM 内部 cframe 机制 |

这套开关必须**同时**传给宿主 `buildvm`：否则 `buildvm` 按宿主默认的 FFI=on 抽出的
`lj_libdef.h` 会带上目标侧根本没编译的条目（`lib_buffer.c` 里 `putcdata`/`reserve`/
`commit`/`ref` 四个 `LJLIB_CF` 被 `#if LJ_HASFFI` 包着）。

生成的公共头 `luajit.h` 落在 `lib/luajit/src/`（与 `lua.h`/`lauxlib.h`/`lualib.h`/`luaconf.h`
并排），所以使用者只需要 `-I lib/luajit/src`。注意 `lua.h` **不会** include `luajit.h`，
要 `LUAJIT_VERSION` 的话得自己 `#include <luajit.h>`。

`lib/Makefile` 的 `all` 会调 `make -C luajit`（顺序排在 `libsky.so` 之后），所以
`make cm` / `make ma` / `make -C lib` 都会自动重建 `luajit.so`；`programs/Makefile`
再把它 `e2cp` 进用户盘 `/mp/luajit.so`。

## 2. 执行时序

```text
desktop main()
  → framebuffer / wallpaper buffer 分配
  → SkyLuaInit(wallBuf, scrW, scrH)
       SkyStyleReset()                       // 编译期默认窗口视觉
       SkyPolicyReset()                      // 默认外壳策略：Windows 任务栏 + 右侧字符控制键
       把 wallBuf 清成黑场，并作为预置变量 `wallpaper`（= `sky.wallpaper`）的绘制目标
       luaL_newstate + luaL_openlibs（受限库）；建立 `wallpaper` FrameBuffer 变量（addr/宽高/pitch/绘制方法）
       尝试 luaL_loadfile("/mp/desktop.lua")，失败 → 内嵌脚本
       执行脚本：
         · 通过 `wallpaper` 变量绘制壁纸（任意内容；C++ 不做渐变解析）
         · sky.set_window_style{...} 设置窗口 chrome
         · sky.set_desktop_policy{...} 设置外壳形态（可选）
       串口打印 source / 窗口样式 / 外壳策略 / 壁纸回读样本
  → 壁纸缓冲作为合成器背景层
  → 创建任务栏或 macOS 顶栏 + 程序坞，console 与其它窗口 chrome 使用运行期 theme 与策略绘制
```

脚本错误（语法/运行时）只回退默认主题并通过串口报告，不阻断桌面启动。

## 3. Lua API

### 3.1 语法是 Lua 5.1，不是 5.4

LuaJIT 2.1 实现的是 Lua 5.1 语义，写主题脚本时要注意：

| 差异 | 怎么办 |
|---|---|
| 没有 `>>` `<<` `&` `\|` `~` 位运算符（5.3+） | 用 `bit` 库：`bit.rshift/band/lshift/bor/bxor/bnot`（32 位） |
| 没有整数子类型（`lua_isinteger`） | 所有数值都是 double；超过 2^53 的整数会丢精度 |
| 没有 `utf8` 库 | 字符串按字节处理（主题脚本不需要 UTF-8 迭代） |
| `coroutine` 并入 `base` | 不用单独 `luaopen_coroutine` |
| 没有 `goto`/`<const>` 等 5.2+ 语法 | 用常规控制流 |
| `math.random` 的种子是固定值（PRNG=0） | 需要随机时用确定性伪随机（见 installer 主题里的星点写法） |

### 3.2 预置变量：`wallpaper`（壁纸 FrameBuffer）

桌面在加载脚本之前就把壁纸 FrameBuffer 作为 Lua 变量建好：

- 全局变量 `wallpaper`；
- 同一 table 也可通过 `sky.wallpaper` 访问（二者指向同一对象）。

| 字段/方法 | 说明 |
|---|---|
| `wallpaper.addr` | `lightuserdata`，ARGB 像素首地址 |
| `wallpaper.addr_u64` | 同地址的整数形式（**仅供打印/调试**：LuaJIT 的数值是 double，超过 2^53 的地址会丢精度，绘制一律用 `addr`） |
| `wallpaper.width` / `height` | 像素尺寸 |
| `wallpaper.pitch_pixels` / `pitch_bytes` | 行跨度（tight pitch，像素/字节） |
| `wallpaper.stride` | 行跨度字节数（= `pitch_bytes`） |
| `wallpaper.bpp` / `format` | `4` / `"ARGB8888"` |
| `wallpaper.fill(rgb)` | 整屏填充 |
| `wallpaper.hline(x, y, len, rgb)` | 水平线 |
| `wallpaper.vline(x, y, len, rgb)` | 垂直线 |
| `wallpaper.rect(x, y, w, h, rgb)` | 实心矩形 |
| `wallpaper.pixel(x, y, rgb)` | 单像素 |
| `wallpaper.glow(cx, cy, radius, rgb, strength_pct)` | 径向加色柔光 |
| `wallpaper.size()` | 返回 `width, height` |

同时保留 `sky.wallpaper_size/info/fill/hline/vline/rect/pixel/glow` 函数形式（与上述方法等价）。
所有壁纸像素都由脚本绘制；C++ 不清屏以外的任何主题解析。越界坐标自动裁剪。

示例：直接用 `wallpaper` 变量画渐变（内嵌兜底脚本即如此）：

```lua
local fb = wallpaper
local w, h = fb.width, fb.height
sky.log("wallpaper fb: " .. w .. "x" .. h .. " " .. fb.format ..
        " pitch=" .. fb.pitch_bytes .. " bpp=" .. fb.bpp)

local top, bottom = 0x102040, 0x7A2F6E
local tr, tg, tb = bit.band(bit.rshift(top, 16), 0xFF), bit.band(bit.rshift(top, 8), 0xFF), bit.band(top, 0xFF)
local br, bg, bb = bit.band(bit.rshift(bottom, 16), 0xFF), bit.band(bit.rshift(bottom, 8), 0xFF), bit.band(bottom, 0xFF)
local den = (h > 1) and (h - 1) or 1

for y = 0, h - 1 do
    local t = y / den
    local r = math.floor(tr + (br - tr) * t + 0.5)
    local g = math.floor(tg + (bg - tg) * t + 0.5)
    local b = math.floor(tb + (bb - tb) * t + 0.5)
    fb.hline(0, y, w, bit.bor(bit.lshift(r, 16), bit.lshift(g, 8), b))
end

-- 任意绘制都由脚本负责，例如：
-- fb.rect(0, h - 180, 96, 48, 0x1A2C55)
```

### 3.3 `sky.set_window_style{ ... }`

| 字段 | 范围/类型 | 说明 |
|---|---|---|
| `corner_radius` | 0..20 | 窗口圆角半径（超出 clamp；标题栏高度保持固定，协议不变） |
| `title_color` / `border_color` / `separator_color` | `0xRRGGBB` | 标题栏/外发丝/标题分隔线 |
| `paper_color` | `0xRRGGBB` | 窗口纸面（console 内容区域的 chrome 底色） |
| `ink_color` / `close_color` | `0xRRGGBB` | 标题文字/关闭按钮字形 |
| `shadow_alpha` | 0..100 | 软阴影强度百分比（100 = 原版 0.28） |

### 3.4 `sky.get_style()` / `sky.log(msg)`

- `get_style()` 返回当前窗口样式 table，便于脚本自检；
- `sky.log(msg)` 以 `[lua] ` 前缀写到内核串口（QEMU 无头门禁可见）。

### 3.5 桌面外壳策略：`sky.set_desktop_policy(...)`

外壳代码分成两层：`main.cpp` / `loader.cpp` / `synthesizer/wm_client.cpp` 里的合成、z 序、焦点、拖拽、缩放、窗口回收是**机制**；`sky_policy.{h,cpp}` 里的 `SkyShellPolicy` 是**策略**。机制只读策略数值，不判断当前是 Windows 还是 macOS。Lua 脚本只改策略，所以重载一份脚本就能把整机切到另一种外壳。

两种写法等价：

```lua
sky.set_desktop_policy("windows")           -- 预设：底部任务栏 + 右侧字符控制键
sky.set_desktop_policy("macos")             -- 预设：顶部菜单栏 + 底部程序坞 + 左侧红绿灯
sky.set_desktop_policy{ shell = "macos" }   -- table 写法，可在预设上继续覆盖字段
```

名称不区分 `mac` / `macOS` / `win` / `Windows` 等常见写法；无法识别的名字只打一条 `[desktop] lua: policy: unknown shell ...` 日志，保留当前策略。

预设值：

| 字段 | Windows | macOS | 说明 |
|---|---|---|---|
| `shell` | `windows` | `macos` | 外壳形态 |
| `bar_position` | `bottom` | `top` | 主栏位置（任务栏 / 菜单栏） |
| `bar_height` | `44` | `28` | 主栏高度，可覆盖，限制在 20..64 |
| `dock_height` | `0` | `84` | 底部程序坞占用带高，可覆盖，限制在 0..160 |
| `control_side` | `right` | `left` | 窗口控制键在标题栏的哪一侧 |
| `control_style` | `glyphs` | `traffic_lights` | 字符控制键 / 红黄绿三色圆点 |
| `accent_color` | `0x60CDFF` | `0x0A84FF` | 强调色，`0xRRGGBB` |

table 写法的可选覆盖字段：`bar_position`（`"top"` / `"bottom"`）、`bar_height`、`dock_height`、`control_side`（`"left"` / `"right"`）、`control_style`（`"glyphs"` / `"traffic_lights"`）、`accent_color`。注意 table 里的 `shell` 会先套用整套预设，再按同表中的覆盖字段逐项修改。

策略改变后，机制层随之调整的地方：

- `main.cpp` 的工作区上下内缩（`SkyPolicyWorkTop/WorkBottom`）与两条动态行带（`Window::SetDynamicRows2`）：Windows 留出底部任务栏，macOS 留出顶部菜单栏与底部程序坞；
- 外壳绘制：Windows 任务栏（亚克力底、开始按钮、窗口按钮、右侧时钟）与 macOS 顶栏（菜单文字 + 右上时钟）+ 底部 Dock（悬浮胶囊）按策略分发；
- `loader.cpp` 的标题栏与窗口 chrome：macOS 把三色圆点画在左侧并居中标题，Windows 在右侧画字符控制键；最大化窗口与对话框 chrome 也走同一策略；
- 命中测试与控制键矩形统一用 `SkyCtrlRect`，绘制和点击不会因为换边而错位；
- `synthesizer/wm_client.cpp` 的 `wm_client_apply_policy()` 在策略切换后重算所有客户端窗口的最大化/贴靠几何与 chrome 缓冲。

每次执行 Lua 主题（包括 Settings 里重新加载）都会先调用 `SkyPolicyReset()`，再运行脚本。因此没写 `set_desktop_policy` 的旧主题会自动回到默认 Windows 形态；`theme_macos.lua`、`theme_windows.lua` 分别显式切到对应预设。当前默认脚本 `programs/desktop/desktop.lua` 显式调用 `sky.set_desktop_policy{ shell = "windows", bar_position = "bottom" }`：Windows 形态在脚本层明确钉在底部任务栏，不依赖预设默认值；顶部菜单栏只在 macOS 主题脚本里切换。

用户手动拖拽底栏得到的布局由持久化覆盖层保存（主路径 `/mp/desktop_shell.cfg`，兜底 `/tmp/desktop_shell.cfg`）：`bar_pos=top|bottom` 与 `entry_order=console,Notepad,...`。主题脚本仍可写 `entry_order = { ... }` 作为预设顺序，但每次脚本执行结束后 `SkyPolicyApplyPersistOverrides()` 会把用户保存的 `bar_pos` 回写覆盖；条目显示顺序由 `SkyPolicyOrderMap()` 在收集窗口时按保存顺序重排，仍存在的条目保序、新窗口追加末尾、已关闭窗口的键丢弃，因此切换 Windows/macOS/其它主题不会丢失用户拖拽布局。保存格式损坏或文件缺失时自动回退主题预设，不阻断桌面启动。

### 3.6 `sky.get_desktop_policy()`

返回当前策略 table，字段与上表一致：`shell`、`bar_position`、`bar_height`、`dock_height`、`control_side`、`control_style`、`accent_color`，以及当前持久化顺序快照 `entry_order`（空表表示尚未手动排序）。桌面每次执行脚本后还会向串口打印一行当前策略，格式固定：

```text
[desktop] policy: shell=macos bar=top bar_h=28 dock_h=84 controls=left style=traffic_lights accent=0x0A84FF
```

无头门禁直接用这行日志与 `[desktop] theme: load path=/mp/theme_macos.lua` 判断切换是否生效。

### 3.7 对话框皮肤：`sky.set_dialog_style{ ... }` / `sky.get_dialog_style()`

WM 的 `Open File`、`Close Document` 对话框使用一套独立的 Win11/Fluent 浅色皮肤，和普通窗口的 `sky.set_window_style` 分开。每次执行主题脚本时，`SkyStyleReset()` 会先把窗口皮肤和对话框皮肤都恢复成默认值，脚本再按需覆盖；所以旧主题不写这一段也能直接得到浅色 Mica 标题栏、纯白面板和蓝色强调按钮。

`sky.set_dialog_style` 只接受 table，可改字段如下：

| 字段 | 默认值 | 作用 |
|---|---|---|
| `corner_radius`（或 `radius`） | `10` | 对话框外圆角，范围 0..20 |
| `title_color` | `0xF3F3F3` | 标题栏与按钮区底色 |
| `panel_color` | `0xFFFFFF` | 列表内容区底色 |
| `border_color` | `0xD4D4D4` | 1 像素外描边 |
| `separator_color` | `0xE5E5E5` | 标题栏下方分隔线 |
| `text_color` | `0x1B1B1B` | 主文字 |
| `muted_color` | `0x616161` | 次要提示文字 |
| `accent_color` | `0x0067C0` | 强调色，选择按钮填充与列表选中边条 |
| `hover_color` | `0xF0F0F0` | 列表悬停底色 |
| `selected_color` | `0xE5F1FB` | 列表选中底色 |
| `close_hover_color` | `0xC42B1C` | 关闭按钮悬停底色 |
| `close_press_color` | `0xB3261A` | 关闭按钮按下底色 |
| `close_color` | `0x1B1B1B` | 关闭叉号常态颜色 |
| `close_hover_text_color` | `0xFFFFFF` | 关闭叉号悬停颜色 |
| `shadow_alpha` | `55` | 阴影强度百分比，范围 0..100 |

颜色只写低 24 位 `0xRRGGBB`，透明度由绘制路径补齐。`sky.get_dialog_style()` 回读同一组字段（圆角键名固定为 `corner_radius`）。主题重载时串口会打印一行实际生效值：

```text
[desktop] dialog_style: radius=10 title=0xF3F3F3 panel=0xFFFFFF border=0xD4D4D4 accent=0x0067C0 selected=0xE5F1FB shadow=55
```

`programs/desktop/desktop.lua` 和 Installer 的 `theme_windows.lua` 都显式设置这套浅色 Mica 配色；想换成深色对话框，只需在主题脚本里补一段：

```lua
sky.set_dialog_style{
    radius = 12,
    title_color = 0x202020,
    panel_color = 0x1C1C1C,
    border_color = 0x3A3A3A,
    text_color = 0xF2F2F2,
    muted_color = 0xB0B0B0,
    accent_color = 0x60CDFF,
    selected_color = 0x2A4A66,
}
```

对话框几何、协议页和命中区域不归脚本管；脚本只能改颜色、圆角与阴影。Win11 浅色皮肤的按钮布局和鼠标交互见 `desktop-features.md` 第 16 章。

## 4. 修改与验证

1. 修改 `programs/desktop/desktop.lua`（或镜像里的 `/mp/desktop.lua`）；
2. `make cm` / `make -C programs` 会把 `desktop.lua` 重新 e2cp 进 `disk.img`；
3. 重启 QEMU 后，桌面启动日志会输出 `source=file`、窗口样式、外壳策略与壁纸回读样本：
   `[desktop] policy: shell=windows bar=bottom ...`、
   `[desktop] lua: wallpaper: script-painted fb=... WxH top=0x... mid=0x... bottom=0x...`
4. 无头验证：

```powershell
pwsh -File res/scripts/test/lua_desktop_smoke.ps1 `
     -Root C:\ZSY\SkylineSystem -UseDisk -WaitSeconds 90 `
     -ExpectTitleColor 0x232A45 -RequireSource file
```

默认 `desktop.lua` 画的是四段渐变加三团柔光，不再适合写死两端颜色；
不传 `-ExpectWallpaperTop/Bottom` 时脚本只检查壁纸非纯黑、与窗口 chrome 可区分。
若要校验某份主题的具体颜色，再按该脚本实际绘制的像素传这两个参数。

外壳策略的实机验证在 `res/scripts/test/desktop_features_smoke.ps1` 里：门禁依次通过
Settings 选中 `themes.index` 第 4 项（macOS）和第 5 项（Windows），断言
`[desktop] theme: load path=/mp/theme_macos.lua` / `theme_windows.lua` 与对应
`[desktop] policy:` 日志，并对比两张截图确认外壳布局确实变化；随后切回 Mint，
验证不带策略调用的主题会把策略重置回默认 Windows 形态。

> 说明：脚本在桌面启动时执行一次；修改后重启生效。窗口几何（宽度/标题栏高度/客户端
> 协议页）保持固定；`set_window_style` 只改视觉参数，`set_desktop_policy` 改外壳布局与
> 控制键形态，两者都不改客户端协议页，避免客户端与合成器布局漂移。

## 5. 已知限制

- **JIT 关闭**：`LUAJIT_DISABLE_JIT` 让脚本走解释器（`lj_vm.S` 的解释模式）。要开 JIT
  需要用户态先有 `mprotect`（可执行页），目前只有 `SYSCALL_MMAP`。
- `libc` 的 `printf_` 不支持 `%a` 十六进制浮点输出，因此 `string.format("%a")` 与
  `tostring` 的非整数 `%q` 序列化不完整（`%.14g`/`%f`/`%e` 正常）；`strtod` 的十六进制
  浮点输入支持。`string.format` 的 `%d`/`%x` 在 LuaJIT 里走 int64，可以安全格式化
  64 位地址。
- 既有 `math.log()/exp()/pow()` 精度有限（历史实现；新增 `log2/log10` 是独立高精度核）。
- Lua 的 io/os/package 库未被编译/注册；`/mp/desktop.lua` 通过桌面宿主的
  `luaL_loadfile` 读取，而不是 Lua io 库。
- `time.h` 仅提供 `time/clock/difftime`，无 `struct tm/localtime/strftime/mktime`。
- 壁纸 framebuffer 的 raw lightuserdata 在 Lua 中不能直接解引用，只能通过
  `sky.wallpaper_*` 原语访问（避免脚本越界写任意内存）。
- 桌面动态链接的全局数据（`_ctype/stdout/stdin/stderr`）依赖内核动态加载器的
  `R_X86_64_COPY` 重定位；本实现同时修复了 COPY 从"目标对象自身"取源的 bug
  （见 `kernel/src/elf/elf_dyn.cpp`），否则 Lua 的 `string.format` 会因 `_ctype` 全 0
  报 invalid conversion specification。

## 6. 标准 C 依赖与测试

Lua 运行时用到而原用户态 libc 缺失的标准 C 接口已补齐（`lib/stdc/`）：

- 头文件/实现：`setjmp.h`（x86_64 setjmp/longjmp）、`signal.h`（`sig_atomic_t`）、
  `locale.h`（C locale）、`time.h`（`time`/`clock`/`difftime`）；
- `math.h`：`asin/log2/log10/sinh/cosh/tanh/frexp/ldexp/modf/HUGE_VAL(F)`；
- `string.h`：`strstr/strspn/strcspn/strrchr/strpbrk/strcoll/strerror/memchr/memcmp` 等；
- `stdio.h`：`BUFSIZ/stdin/stdout/stderr/fwrite/fflush/fprintf/fgets/feof/ferror/
  freopen/getc` 等；
- `stdlib.h`：`abort`、`exit`（`lj_err.c` 在不可恢复错误时调 `exit(EXIT_FAILURE)`）。

宿主标准符合性测试：`tests/stdc/`（`cd tests && make -B stdc && ./bin/stdc_test`），
并接入 CI；QEMU 集成验证用第 4 节脚本。
