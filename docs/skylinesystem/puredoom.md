<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# PureDOOM 移植

PureDOOM（github.com/Daivuk/PureDOOM）把整个引擎——渲染器、游戏逻辑、WAD 加载器——装进一个 freestanding 的 C 头文件里。这份移植把它当成一个普通的窗口客户端跑，和控制台、Notepad 并列。

## 组成

| 部件 | 位置 | 干什么 |
|---|---|---|
| 上游头文件 | `programs/PureDOOM/PureDOOM.h` | 随树内置的单头引擎（1.3 MB），GPL-2.0 |
| 移植垫片 | `programs/PureDOOM/skyline/doom_main.c` | 整个移植就这一个文件：6 个钩子、键盘泵、2x 拷贝 |
| 构建 | `programs/PureDOOM/Makefile` | 产出 `programs/bin/doom.elf`（钉死 `-std=gnu17`） |
| 启动 | `programs/desktop/main.cpp` | Notepad 起来之后调一次 `wm_client_spawn()` |
| 帧通知 | `programs/desktop/synthesizer/wm_client.cpp` | `wm_clients_poll_output()`，按客户端 OUT_SEQ |
| 磁盘镜像 | `programs/Makefile` | 拷 `doom.elf`，有 `doom.wad` / `doom1.wad` 时一并拷 |
| 宿主测试 | `programs/PureDOOM/hosttest/` | 在桌面系统上原样跑垫片，不进 OS 构建 |

## 钩子

| PureDOOM 钩子 | 后端 |
|---|---|
| `doom_set_malloc` | libc 的 `malloc`/`free`；12 MB 的 zone 是一次 `sys_mmap` mode-2 映射 |
| `doom_set_file_io` | libc 的 `fopen/fread/fseek/ftell` 加 `fsize` 判 eof。写一律拒绝（没有 `fwrite`），不会生成垃圾文件 |
| `doom_set_gettime` | 以 RTC 为锚的钟：整秒来自 `sys_time`（syscall 17），亚秒来自 TSC，每过一个真实秒就重新量一次 TSC 速率。自校准，无累积漂移 |
| `doom_set_getenv` | `DOOMWADDIR` 和 `HOME` 都返回 `/mp`；`HOME` 要是 NULL，DOOM 会调 `I_Error` |
| `doom_set_exit` | `sys_exit` |
| `doom_set_print` | 经 `sys_dbgsout` 打串口，只做诊断，从不画进窗口 |

输入来自共享键盘环（`dev_mmap(DEV_TYPE_KEYBOARD)`），和 Notepad 一个协议。ASCII 透传，大写折成小写；方向键映射到 DOOM 的 `0xac..0xaf`；Ctrl/Shift/Alt 的边沿从每个事件的修饰键快照合成。默认键位通过 `doom_set_default_int` 改成 WASD + E。

输出：`doom_get_framebuffer(4)` 给出 320x200 RGBA。窗口主体是 640x440，所以 WM 给客户端 640x400 的客户区，垫片最近邻 2 倍放大拷进共享 ARGB surface。每帧结束后客户端把 `SKYWIN_PROTO_OUT_SEQ` 加一，合成器才会实时重画。

## 构建与运行

1. 自己备一份 IWAD（见许可）放到 `programs/PureDOOM/doom.wad`（正式版，约 11 MB）或 `programs/PureDOOM/doom1.wad`（共享版，约 4 MB）。
2. `make cm`。`programs/Makefile` 会把 `doom.elf` 拷进镜像，有 IWAD 就拷到 `/mp/`。
3. 启动。桌面只在 `/mp/doom.wad` 或 `/mp/doom1.wad` 存在时才开 DOOM 窗口，所以缺 WAD 不花任何代价。

## 这份移植揪出的两个内核 bug

DOOM 是第一个会去探文件、还会在文件里来回 seek 的 Skyline 程序，一头撞上两个潜伏的内核 bug。都修了。

1. `sys_fopen` 把打开失败报成成功（`fops.cpp`）。文件系统层返回的是正 errno（lwext4：`EOK=0`、`ENOENT=2`），检查写的却是 `err < 0`，于是打开一个不存在的文件拿到一个有效 fd，背后的 `ext4_file` 根本没开。下一步操作撞上 `ext4_assert(file && file->mp)`，内核 panic。现在检查是 `err != 0`，正 errno 归一成负数给 syscall ABI。（`exec.cpp` 和 `task.cpp` 一直用的是 `!= 0`。）
2. 读永远从偏移 0 开始（`fops.cpp`、`fd.h`）。读路径用 `lseek(fd, 0, SEEK_CUR)` 问当前位置，但 lwext4 的 `ext4_fseek()` 返回的是状态码（`EOK=0`）而不是新位置。于是「当前偏移」永远是 0，紧接着的 `lseek(fd, cur_offset, SEEK_SET)` 把文件倒回开头。从 0 开始整文件读一次还是好的，所以加载 31 MB 的 TTF 字体时这个 bug 被盖住了。偏移现在存在 `fd_t::offset` 里，由 `sys_flseek` 设置、`sys_fread`/`sys_fwrite` 推进。

### 客户端必须用的链接脚本

每个窗口客户端都带 `-T ./link/console_x86_64.ld` 链接。这个脚本在 0x400000 保留了可写的 `.prepad` 页，也就是桌面在客户端启动前共享进来的 WM 协议页（`SKYWIN_PROTO_PAGE_VA`）。不带它链接，ELF 的只读头会落在 0x400000，第一次碰 `OUT_SEQ` 就死在 `0x400048` 的 `write to RO` 上。很容易漏，因为 Notepad 从不写 `OUT_SEQ`。

这两个 bug 的定位靠串口日志（`sys_dbgsout`）加 QEMU monitor 的 `screendump`；见 `programs/PureDOOM/hosttest/` 和 `res/scripts/`。

## 大资源按需加载

| 资源 | 以前 | 现在 |
|---|---|---|
| IWAD（`/mp/doom.wad`） | 整份镜像进内存（11.2 MB），绕开坏掉的 VFS seek | 经 VFS 一个 lump 一个 lump 地读；DOOM 的 zone 缓存攥着热 lump，其余交给内核文件缓存。镜像方案还留着（`SKY_WAD_MIRROR_FALLBACK`，编译期开关，默认 0），以防哪天内核又把 seek 搞丢 |
| TTF（`SourceHanSerifTC`） | 一次 `fread` 读整个 30 MB 文件 | `TTF_ReadFontGlyfLazy()` 保留 6 张小表，`glyf` 一次流一个字形。调用方：`lib/stdc/outfb/printf.c`（控制台）和 `programs/notepad` |

### 逐字形 glyf

`glyf` 占 30.13 MB 字体里的 28.94 MB，没法常驻。加载器仍然往字体镜像里写一条 glyf 目录记录，但它指向镜像尾部一个滑动的 512 KB 窗口。

1. `stb_truetype` 每次访问都通过 `stbtt__GetGlyfOffset()` = `data + glyf + loca[gid]` 解析字形，所以只要改 `loca` 就够了，光栅化器一行不用动。
2. 未命中时把字形的字节切片读进窗口，把它的两条 `loca` 条目改成指向窗口。复合字形会把组件一起拉进来，有深度上限。
3. 不在窗口里的字形，它的 `loca` 对清零，stbtt 读作「空字形」（-1），永远不会越界读。
4. 窗口满了就回收；只有一整个复合链都放不下时才扩。

未打补丁的 `loca` 镜像一份（`numGlyphs+1` 个 uint32），打完补丁后还能定位切片。短 loca 字体（glyf 按定义不到 256 KB）和 TTC 集合回退到 `TTF_ReadFontLazy()` / `TTF_ReadFont()`。

|  | 每进程 | 两个进程 |
|---|---|---|
| 整文件加载器 | 30.13 MB | 60.26 MB |
| 逐字形加载器 | 1.47 MB（1.22 MB 镜像 + 0.25 MB loca 镜像） | 2.94 MB |
| 省下 | 28.66 MB（20.5 倍） | 57.33 MB |

`res/scripts/test/ttf_ondemand/` 用三种加载器渲染同一段文字并逐字节比对位图：一段短的混合字符串（3880 B）和 2000 个不同的 CJK 字形（479700 B，足以逼出多次窗口回收）。两者都是零字节差异。2000 字形那轮从 28.94 MB 里只读了 1.28 MB 轮廓。`TTF_GetGlyfStats()` 报窗口容量、常驻字节和取字形次数。

## 已知限制

- 没有音频。内核没有声卡驱动，所以 `doom_get_sound_buffer()` 和 `doom_tick_midi()` 从不被调，声音/音乐菜单项用 `DOOM_FLAG_HIDE_SOUND_OPTIONS | DOOM_FLAG_HIDE_MUSIC_OPTIONS` 藏起来。
- 鼠标：只能转视角和开火。客户端在自己窗口有焦点时映射共享 PS/2 页（`graphic/mouseshare.h`），喂 `doom_mouse_move()` / `doom_button_*()`。拖动和缩放用的指针仍归桌面管，所以没有捕获；移出窗口就停止转视角。
- 改窗口大小只给更多空间，不缩放。客户区 surface 在启动时按当时尺寸分配一次，WM 把 640x400 位图 1:1 映进呈现 surface：缩小是裁掉，放大或最大化会留白边。真缩放要让客户区 surface 按新尺寸重新共享，这是还没人做的协议工作。
- 固定 320x200。`doom_set_resolution()` 在上游就是空操作；更高分辨率得让引擎的 `SCREENWIDTH/HEIGHT` 不再是常量。
- 没在目标环境跑过基准。宿主测试证明了逻辑；QEMU TCG 下 guest 帧率没量过。钟每秒重新锚定，所以哪怕虚拟化的 TSC 再怪，节奏也被 RTC 拽着。

## 宿主验证

`programs/PureDOOM/hosttest/` 伪造协议页、键盘环和各个 syscall，在桌面系统上原样跑 `skyline/doom_main.c`。用真的正式版 IWAD（`doom.wad`，11.16 MB），Windows 宿主，`gcc -O2`：

- 启动走到 `ST_Init`，IWAD（28.8 MB）经文件钩子加载完；
- 脚本化的 ENTER 经键盘环协议走完 菜单 → New Game → 难度 → E1M1；
- 游戏稳在 35 tics/s，DOOM 的固定速率；
- 导出的帧（`frame_menu.png`、`frame_game.png`）能看到难度菜单和带完整 HUD 的第一人称 E1M1，正确地 2 倍放大进 WM 共享的 ARGB 布局。

更早用 freedoom 跑过一次，它的青绿色是素材本身的配色，不是通道 bug。

宿主测试还抓到了目前唯一的真 bug：一次性 TSC 校准在没有 invariant TSC 的机器上把游戏跑到了约 228 tics/s（6.5 倍）。上面那个每秒重新锚定的钟就是修法。

## 许可

`PureDOOM.h` 带 id Software 的 DOOM 源码许可；仓库 LICENSE 是 GPL-2.0。垫片链接这个头，因此是 GPL-2.0-only，和 `programs/` 里其他 MIT 的东西不同。把 MIT 的 libc 链进 GPL-2.0 程序没问题；产出的 `doom.elf` 是 GPL-2.0。

WAD 不受源码许可覆盖。IWAD 是 id Software 的游戏数据，不能进版本库；`programs/PureDOOM/.gitignore` 排除了 `*.wad`。

## 2026-11：DOOM_TINY 压缩模式

`DOOM_TINY`（`programs/PureDOOM/Makefile` 里默认 1）的细节在 [doom-extreme.md](doom-extreme.md)。摘要：

- 帧缓冲别名：`screens[0..3]` 共享 1×64KiB；清屏动画、存读档和后备屏全关。
- `screen_buffer`（64KiB）和 `final_screen_buffer`（256KiB RGBA）没了；垫片每帧用调色板→ARGB LUT 直接写 WM surface。
- 固定缓冲从 640KiB 降到 65KiB，省 575KiB。
- 音频整个剥掉（tiny 音频桩），`tools/wadtrim.c` 删掉 289 个音频 lump：`doom.wad 11,159,840 → 9,071,551 B`（81.29%）。
- `--adpcm` 的 IMA-ADPCM 4 位路径：122 个 DMX 音效 `1,222,616 → 620,982 B`（对 16 位 PCM 是 3.93:1，对 DMX8 是 1.97:1）。
- DOOM_TINY 下的 zone 策略：≤80MiB → 8MiB，≤128MiB → 10MiB，>192MiB → 12MiB。
- QEMU 2G 和 64M 两个门禁都 PASS（`res/scripts/test/doom_compact_smoke.ps1`）；64M 下跑 zone=8，走到 `init done`，心跳不断，零 panic。

值得写明的边界：WAD 仍然从 ext4 的 `/mp/doom.wad` 流式读；fixed_t 和关卡数据没做有损压缩；这不是 RP2040 的 384KB 环境。