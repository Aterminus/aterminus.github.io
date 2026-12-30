<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# SkylineSystem 桌面主线只读性能审计报告

- 审计日期：2026-12-30
- 审计对象：`C:\ZSY\SkylineSystem\programs\desktop\`（main.cpp / synthesizer/wm_client.cpp / synthesizer/window.cpp / synthesizer/linux_gui.cpp / include/synthesizer/window.h）
- 证据日志：`test-results/desktop_shell_rework/serial.log`（主样本）、`test-results/desktop_shell_rework/quick_serial.log`（同机早期对照样本）
- 环境：QEMU q35、`-cpu max -m 2G -smp 4`（TCG 4 vCPU）、帧缓冲 1024×768、PS/2 鼠标。
- 约束：**只读审计**。未修改仓库内任何源码/脚本，未运行 QEMU，未 git commit；本文件是本次唯一写入物。
- 置信度标注：
  - **【高置信】**：代码路径直接可见，且与日志数字相互印证；或代码路径直接可见、机制明确。
  - **【中置信】**：代码路径可见，但单次调用成本未被打点直接测量，幅度为推断。
  - **【推测】**：依赖日志间接信号，缺少分阶段计时，需补打点后才能定论。

---

## 1. 实测证据摘要

### 1.1 主样本（serial.log，23 条 `[perf]`，覆盖约 46 s 稳态窗口）

| 指标 | 区间 | 均值/累计 | 说明 |
|---|---|---|---|
| 主循环速率 `loops/s` | 0 ~ 18/s | 均值 8.4/s | 主线程被重活/让出占满，鼠标采样饥饿 |
| 全屏 Compose `comp avg_us` | 30.5 ~ 146.9 ms | 均值 82.0 ms | 仅统计全屏 `Compose()`（见 1.3 口径） |
| 全屏 Compose 次数 `comp` | 1 ~ 15 / 2 s | 累计 129 次 ≈ 2.8 次/s | 与 2 Hz 时钟兜底 + 客户端连续帧 + 交互帧叠加 |
| 局部+全屏混合 `[desktop] compose` | `n=256 local=192 avg=75ms rows=332` | 局部占比 75% | `avg` 同时含 `ComposeRows` 与 `Compose`；`rows=332` 为该批局部带高度 |
| 光标带 `cur avg_us` | 0 ~ 10 ms | — | 光标 16×16 行带重绘成本 |
| 光标迟滞 `cursor=count/max` | max 2.905 s | 与 `csleep max 2.905 s` 同步 | 2.9 s 峰值是**睡眠唤醒延迟**，不是光标渲染耗时（见 1.4） |
| 慢事件 `slow=slow20/slow50` | slow20 累计 436；slow50 累计 178 | 后半段持续爬升 | >20 ms / >50 ms 的光标节拍事件数 |
| 扫描出锁失败 `lockfail` | 0 → 20 | 从第 18 个样本起出现 | 负载升高后光标线程抢锁竞争加剧 |
| 调度 `tgap avg/max` | avg 237~379 µs；max 37.6 ms / 558 ms | — | 线程间隔峰值与长停顿对应 |
| `sslow` | max 21624 | — | 慢速路径累计计数 |
| 并行结构 | `[comp] strips=3 workers=2` | 无 `parallel barrier timeout` 降级日志 | 并行路径全程存活，未退化为单线程 |
| IPI/TLB 信号 | 4 次 `[KERR] TLB shootdown: ACK timeout ... degrading to async` | — | TCG 下跨核 IPI 延迟偏高的间接信号 |

### 1.2 对照样本（quick_serial.log，同机早期快照，打开窗口更少）

| 指标 | 区间 | 对照主样本 |
|---|---|---|
| `loops/s` | 60 ~ 461/s | 主样本 0~18/s，差约 20× |
| 全屏 Compose `avg_us` | 15.1 ~ 31.8 ms | 主样本 30.5~146.9 ms，退化约 4~5× |
| `[desktop] compose` | `local=246/256 avg=16~17ms rows=332` | 主样本 `local=192/256 avg=75ms` |

对照结论【高置信】：两份日志同一 `rows=332` 局部带高度，差别主要在**窗口数量**（审计轮任务视图 `n=9 → 8 → 10`，约 9~10 个在册窗口）与局部快路命中率（96% → 75%）。合成成本随在册窗口数近似线性放大，放大点在“逐行遍历图层/窗口链表”这一层（见 B2）。

### 1.3 打点口径（避免误读）

- `[perf] comp avg_us` 取自 `g_pf_compose_cyc/cnt`，仅在全屏 `Compose()` / `ComposeSingleThreaded()` 中累加（`window.cpp:1289、1382`）；**`ComposeRows` 局部带耗时不计入该列**。
- `[desktop] compose avg` 在 `main.cpp:4814-4815` 同时包住 `ComposeRows` 与 `Compose`，是混合均值。
- `[perf] cur` 取自光标行带计数 `g_pf_band_cyc/cnt`（`window.cpp:992、1007、1024`）。
- 因此“全屏 Compose 82 ms”和“混合 75 ms”不能直接相减比较；局部带的真实单列耗时当前**没有**独立打点（见 B8 建议补的第一项）。

### 1.4 关键判断

1. **稳态瓶颈是合成成本，不是鼠标投递或轮询的单点 syscall**【高置信】：全屏合成 30~147 ms 量级，单轮重活注释自评“合成 10~19 ms + 交互/轮询 ~17 ms”（`main.cpp:3604-3607`），实测合成已远超旧自评值。
2. **2.9 s 光标峰值是睡眠唤醒延迟，不是渲染卡顿**【高置信】：`cursor max` 与 `csleep max` 两条曲线同值同走势（2658/2905280 vs 2605/2905278），说明光标线程被调度延迟拖住，光标行带渲染本身 avg ≤10 ms。
3. **局部快路命中率下降是主样本变慢的直接表现**【高置信】：`local 192/256` 说明每 4 次合成有 1 次退化为全屏；退化为全屏的触发条件见 B3、B4。
4. 启动段 `desktop ready in 24302ms` 含引导/ Lua/字体/子进程拉起，**不纳入**稳态瓶颈结论。

---

## 2. 瓶颈清单（按 收益 / 风险 / 改动量 排序）

> 排序原则：先给“收益明确、风险低、改动小”的快路径；再给“收益中、需小心回归”的结构性项；最后是“需补数据再动手”的推测项。每条给出：位置、根因、修改建议（含草案，**未落地**）、预期收益、风险、置信度。

### B1. 拖动期间每个鼠标 moved 事件无条件全屏 Compose
【高置信｜收益 高｜风险 低-中｜改动量 小-中】

- **位置**：`main.cpp:4842-4844`（拖动收尾的第二遍合成）；拖动几何更新在 `main.cpp:4041-4052`（console 标题栏 `MoveWindow`）、`main.cpp:4068`（`wm_client_drag_all`）；拖拽判定 `wm_client_any_drag()` 在 `wm_client.cpp:801-805`。
- **根因**：主分发段（`main.cpp:4814-4815`）本轮若已合成，末尾这段仍在 `moved && 任意拖拽中` 时**再无条件跑一次全屏 `comp.Compose()`**。caption 拖动只更新窗口坐标，旧位置与新位置两条损伤带本可以局部重绘；现在每个 PS/2 指针事件（数十至上百 Hz）都可能触发一次 80 ms 量级全屏合成。`wm_client_any_drag()` 每次 moved 还要扫 16 个客户端槽位。
- **现状草案（仅描述，未改）**：
  ```cpp
  // main.cpp:4842-4844
  if (dragging || resizing || g_dlg.dragging || wm_client_any_drag()) {
      comp.Compose();          // 每 moved 全屏，不区分本轮是否已合成
      last_scene = now;
  }
  ```
- **修改建议**：
  1. 节流：参照缩放路径 `main.cpp:4097-4107` 的 `chrome_gap`（16 ms）节奏，拖动 repaint 不再逐事件全屏；
  2. 损伤带：记录窗口上一帧矩形，把“旧位置矩形 ∪ 新位置矩形”并入 `dmg_y0/dmg_y1`，优先走 `ComposeRows`；仅当损伤带超过半屏（复用 `main.cpp:4805-4815` 的判据）才退回全屏 `Compose()`；
  3. 若本轮分发段已经合成过，拖动段直接跳过重合。
  草案：
  ```cpp
  static uint64_t last_drag_compose = 0;
  bool anyDrag = dragging || resizing || g_dlg.dragging || wm_client_any_drag();
  if (moved) {
      prev_x = mx; prev_y = my;
      if (anyDrag && now - last_drag_compose >= chrome_gap) {
          last_drag_compose = now;
          if (bandH <= fb_height / 2) comp.ComposeRows(dmg_y0, dmg_y1);
          else                         comp.Compose();
      }
  }
  ```
- **预期收益**：交互段全屏合成次数从“每指针事件 1 次”降到 ≤60 Hz 或局部带；拖动/悬停窗口移动时主线程饥饿缓解，`loops/s` 回升。这是交互手感最直接的杠杆。
- **风险**：低-中。必须保证旧位置窗口带被覆盖（残影）；跨屏拖动时损伤带并集要算准。
- **与主控在途改动的边界**：主控正在做的是光标 16×16 快照快路径（光标线程），本条是窗口拖动的场景合成，两者不重叠。

### B2. 合成器每行两遍遍历全部 layer / window 链表
【高置信｜收益 中-高｜风险 中｜改动量 中】

- **位置**：`window.cpp:654-667`（第一趟：找 `top` / `content`）与 `window.cpp:707-734`（第二趟：逐窗叠加）。
- **根因**：每个目标行都先自底向上走一遍图层链+窗口链确定“最上层覆盖窗/是否有内容窗”，随后再走同样一遍做像素叠加。两遍都是链表指针追逐；TCG 下缓存/指针追逐代价高。在册窗口 9~10 个、768 行，两遍遍历成本随窗口数 × 行数放大（与 1.2 对照中“窗口越多越慢”的现象吻合）。
- **修改建议**：单趟收集。第一趟遍历当下就把覆盖本行的窗口指针压入一个小栈（数组上限取 `WM_MAX_CLIENTS` 量级，如 16），同时记录 `top`/`content`；第二趟直接从栈数组叠加，不再碰链表。保留现有语义：背景窗跳过（`window.cpp:714`）、z 序自底向上、可见性判据。
- **预期收益**：链表遍历成本约减半；全屏合成与 `ComposeRows` 局部带同时受益；窗口数越多收益越大。
- **风险**：中。必须严格保持 z 序与背景窗跳过等价；小栈要做溢出兜底（超出退回原两遍路径）。
- **改动量**：中，集中在 `ComposeRangeToBack` 内部。

### B3. 2 Hz 时钟刷新把“结构性脏”置位，局部快路被关闭，被迫全屏 Compose
【高置信｜收益 中｜风险 中｜改动量 小-中】

- **位置**：`main.cpp:4531-4539`（时钟 `shell_redraw` + `wmDirty=true`）；快照点 `main.cpp:4635`（`dirty_pre_polls = wmDirty`）；分发判据 `main.cpp:4805-4815`（`local = !dirty_pre_polls && bandH>0 && bandH<=H/2`）。
- **根因**：时钟条带刷新在 `dirty_pre_polls` 快照之前就把 `wmDirty` 置真，而局部合成判据要求“轮询前没有结构性脏”。于是一次纯时钟更新（只动外壳条带，损伤带已在 `main.cpp:4535-4537` 算出）也被当成结构变化，退回全屏 `Compose()`。任务描述里预期的“时钟走 `ComposeRows` 局部带”在当前代码路径上**没有成立**。
- **修改建议**：把脏标记拆成两档：
  - `structuralDirty`：按下/释放、窗口增删/移动/缩放、模式切换、菜单/对话框/任务视图开合；
  - `shellDirty`：时钟、任务栏高亮态、外壳条带重绘。
  时钟/任务栏刷新只置 `shellDirty`；`dirty_pre_polls` 只取 `structuralDirty`。纯外壳变化允许按已算好的条带走 `ComposeRows`。
  草案：
  ```cpp
  const bool dirty_pre_polls = structuralDirty;   // 不再含 shellDirty
  // 时钟分支：shell_redraw(...) 后只置 shellDirty，不置 structuralDirty
  ```
- **预期收益**：每秒 2 次兜底全屏合成降为窄条带合成；空闲态全屏 Compose 次数下降，局部命中率回升向对照样本的 96% 靠拢。
- **风险**：中。需确认被 acrylic 就地改写的壁纸条带在局部合成下不残留旧时钟；动态行带（`SetDynamicRows/2`）标记不能因拆分而漏发。
- **改动量**：小-中，主要是标志位分流与判据调整。

### B4. 对话框 / 任务视图 hover：整窗重绘 + ForceFullCompose 全屏
【高置信｜收益 中｜风险 中｜改动量 中】

- **位置**：对话框 hover `main.cpp:3702-3707`（`dlg_paint()` + `comp.ForceFullCompose()`）；任务视图 hover `main.cpp:3123-3127`（`tv_paint()` + `ForceFullCompose()`）；`dlg_paint` 实现 `main.cpp:1772-1871`。
- **根因**：hover 高亮只是改一个条目/卡片的视觉态，但当前：① 整面对话框表面 `memset 560×480`（`main.cpp:1782`）后逐行重栅格 TTF 文本；② 再 `ForceFullCompose()` 触发整屏合成。指针在列表/卡片上滑动时，悬停目标连续变化，全屏 80 ms 合成被反复触发。
- **修改建议**：
  1. 表面重绘只刷变化的旧条目行与新条目行（hover 前后两张高亮行），不要 memset 整面；
  2. 合成用 `ComposeRows(对话框/卡片行带)` 替代 `ForceFullCompose()`；卡片阴影/圆角所在行并入损伤带；
  3. 任务视图卡片缩略图同理，仅重绘进出 hover 的卡片。
- **预期收益**：对话框/任务视图打开期间，悬停滑动不再每次触发全屏合成；与 B3 叠加后，模态界面的交互帧成本显著下降。
- **风险**：中。卡片阴影、圆角、选中态与 hover 态叠加处容易漏画残留，需要截图回归；TV 卡片行带几何要随卡片布局算准。
- **与主控在途改动的边界**：本条面向对话框/TV 卡片表面，不涉及光标线程快照。

### B5. `ComposeRows` 局部带关闭了 `allow_skip` 快路
【高置信｜收益 中｜风险 低｜改动量 小】

- **位置**：`window.cpp:839`（`ComposeRangeToBack(..., false)`）；快路判据 `window.cpp:678-680`。
- **根因**：局部带入口把 `allow_skip=false`，带内即使某一行没有内容窗、无光标、非动态行、也不在覆盖跨度内，仍要两遍遍历 + 背景整行 memcpy。全屏 `Compose()` 走的是 `true`（`window.cpp:800、802`），局部带反而没有同款快路。
- **修改建议**：`ComposeRows` 复用同一套 skip 判据（`content / cur_row / dyn_row / cov_y0_..cov_y1_`），把传入参数改为 `true`；仅当该行确有覆盖时才落地合成。
  草案：
  ```cpp
  // window.cpp:839
  ComposeRangeToBack((uint32_t)y0, (uint32_t)y1, stage_[0], true);
  ```
- **预期收益**：局部带内空行省掉背景搬移与链表遍历；与 B2 叠加生效。
- **风险**：低。判据已在全屏路径长期验证；需注意局部带是“别人申报的损伤”，skip 时不能把申报方窗口所在行跳掉（判据里的 `content` 已覆盖这一点）。
- **改动量**：小，一处布尔参数 + 必要的边界核对。

### B6. 每轮多趟 O(16) 客户端扫描与重复的 new_frame 探测
【中置信｜收益 低-中｜风险 低｜改动量 中】

- **位置**：
  - 新帧探测：`main.cpp:3662`、`main.cpp:4794`（`wm_clients_new_frame()`，`wm_client.cpp:832-845`，每趟扫 16 槽）；
  - 输出轮询：`main.cpp:4653`（`wm_clients_poll_output()`，`wm_client.cpp:847-898`）；
  - 命令邮箱：`main.cpp:4669`（`wm_client_poll_command()`，`wm_client.cpp:937-946`）；
  - Linux GUI 枚举：`main.cpp:4656`（`linuxgui_tick()`，`linux_gui.cpp:123-179`，每重活轮一次 `SKYGUI_BRIDGE_ENUM` 桥 syscall）；
  - 任务视图枚举：`main.cpp:4659`（`tv_poll()`，`main.cpp:3132-3157`）。
- **根因**：空闲 30 Hz 节奏下，同一批客户端槽位被多趟重复扫描，每趟读共享页 `volatile`/原子字段；命令邮箱即使无新命令也每轮扫全槽。单次成本不大，但叠加在主线程饥饿窗口里会累积。
- **修改建议**：
  1. 单遍聚合：一轮内遍历一次客户端，同时汇总 OUT_SEQ、命令 SEQ、几何变化，去掉 `wm_clients_new_frame()` 的第二次调用；
  2. 命令邮箱：仅当该槽 `cmd_seq` 与上轮不同才读载荷（现实现已逐槽比 `cmd_seq`，可把“无变化槽”的载荷读取整体跳过）；
  3. Linux GUI 枚举：桥侧回传“在册窗口数/脏帧计数”，WM 侧据此降频 ENUM；无 Linux 窗口时跳过桥调用。
- **预期收益**：单轮轮询段开销下降；缓解主线程饥饿，单项幅度有限，属“攒起来有用”的清理项。
- **风险**：低。注意保持 `dirty_seq` 连续性语义（`wm_client.cpp:870`，跳帧必须退回整窗带）。
- **改动量**：中，涉及多个轮询函数的合并。

### B7. alpha 混合在阴影边距上按整窗宽逐像素走
【中置信｜收益 中｜风险 中-高｜改动量 中-大】

- **位置**：`window.cpp:729-730`（`blend_row_argb` 调用）、`window.cpp:125-141`（混合器）；窗口表面几何 `winstyle.h:62`（`SKYWIN_SHADOW=26`）；表面尺寸 `wm_client.cpp:467-468、657-658`（`body + 2·SHADOW`）。
- **根因**：带 alpha 的窗口表面比 body 宽/高各 52 px。阴影顶/底 26 行按整窗宽混合，透明像素 `a==0` 目前逐像素 `++i` 跳过（`window.cpp:134-135`）；圆角边缘左右 26 列同理。软阴影行大部分像素透明，却仍逐像素走分支。
- **修改建议**：
  1. 混合只覆盖 body 矩形列，阴影边距行/列用预烘焙的 alpha 行段或不透明段表；
  2. 或先在 `blend_row_argb` 内把“连续全透明段”批量跳过（当前逐像素单步）；
  3. 长期可把软阴影预烘焙进窗口表面静态层，运行期只叠 body 内容。
- **预期收益**：带软阴影窗口的叠加行成本下降；在册窗口越多越明显。
- **风险**：中-高。阴影/圆角渐变是视觉敏感区，容易出现锯齿、漏边、光晕残留，必须逐窗口截图回归。
- **改动量**：中-大，建议排在 B1~B5 之后。

### B8. 合成屏障等待 / worker 同步预算（需先补打点再定论）
【推测｜收益 不确定｜风险 高｜改动量 小（打点）/ 中（调参）】

- **位置**：spin/yield 预算 `window.cpp:75-105`；帧屏障等待 `window.cpp:1178-1225`；worker 条目 `window.cpp:1070-1105`。
- **根因**：主线程等 2 个 worker 的条带完成。TCG 下跨核 IPI 延迟偏高（日志 4 次 TLB shootdown ACK timeout 退异步），屏障 ack 可能被拖长。当前 `comp avg_us` 把“渲染 + 屏障等待”混在一起，无法判断 82 ms 里等待占多少。
- **修改建议（先测量，后调参）**：
  1. 先在 `Compose()` 内拆分两段计时：提交帧到屏障前的渲染段、屏障自旋/让出等待段，分别打点；
  2. 若等待占比高：评估条带 3→2（1 worker）、调整 `COMP_SPIN_BUDGET`(2048) / `COMP_FRAME_YIELD_BUDGET`(512)；
  3. **不要**在无分阶段数据前削减或增加 worker（历史教训见下）。
- **预期收益**：取决于等待占比；若等待为主，减同步开销可能比砍渲染更直接。
- **风险**：高。并行/降级路径此前多次修过卡死（任务栏点击硬冻结、worker 迟到 ack 满足错帧等），调参易回归。
- **改动量**：打点小；调参中。

### B9. 2 Hz 任务栏整栏重绘：acrylic 逐像素 + 每药丸 TTF 重栅格
【高置信（代码）｜收益 低-中｜风险 低-中｜改动量 中】

- **位置**：`main.cpp:774-812`（`wm_draw_windows_taskbar`）；调用点 `main.cpp:4531`（2 Hz 时钟）。
- **根因**：每次外壳重绘：① `memcpy` 恢复 `cleanBar` 条带（1024×44×4 ≈ 180 KB）；② `wm_acrylic_pixel` 遍历整条带逐像素混合（`main.cpp:776`）；③ 每个药丸 `TTF_DrawText` 重栅格（`main.cpp:810`），药丸标题并未变化。
- **修改建议**：
  1. 药丸位图按“标题 + 状态（空闲/激活/拖拽）”缓存，状态/标题变化才重栅格；
  2. 时钟单独局部重绘，不必整栏 acrylic；
  3. acrylic 结果按条带缓存，壁纸未变时直接复用。
- **预期收益**：2 Hz 外壳重绘成本下降；受频次限制，绝对收益低于 B1~B5。
- **风险**：低-中。药丸高亮态、拖拽插入指示线（`main.cpp:815-823`）的缓存失效时机要覆盖。
- **改动量**：中。

### B10. `wm_refocus` 每轮无条件写焦点槽位
【中置信｜收益 极低｜风险 低｜改动量 小】

- **位置**：`main.cpp:4787`（每轮 `wm_refocus()`）；无条件原子写 `kbdshare.h:99-101`；槽位查找 `kbdshare.h:110-115`。
- **根因**：每轮焦点路由解析后，`kbd_focus_set_slot` 无条件 `__atomic_store`，即使焦点槽位未变；解析过程还会扫客户端槽位与 reader 表。
- **修改建议**：缓存当前焦点槽位，解析结果与缓存一致时跳过 store；仅变化时写入。
- **预期收益**：极低（每轮一次原子写 + 少量比较）。
- **风险**：低。
- **改动量**：小。列为可选清理，不建议优先投入。

---

## 3. 不建议改动的项与原因

### N1. 控制台/客户端镜像 memcpy —— 已做序号/几何门控，不再动
【高置信】
- 位置：`main.cpp:4489-4524`；镜像拷贝 `wm_mirror_content` `main.cpp:1219-1238`。
- 现状：仅在 `OUT_SEQ` 变化或模式/尺寸变化时搬运；旧版“每轮无条件 620×~350×4 ≈ 0.9 MB”已修。继续优化的边际收益低，误判空指针/尺寸门控反而风险高。

### N2. `scene_gap` 33 ms 与 clientFrame 16 ms 冷却 —— 先降合成成本，再回调阈值
【高置信】
- 位置：`main.cpp:2509`（`scene_gap=33ms`）、`main.cpp:3669-3682`（16 ms 帧冷却 + 限速）。
- 理由：这套节流是为防止重活占满 CPU、拖死鼠标采样（注释 `main.cpp:3604-3615、3673-3680`）。当前 `loops/s` 低是合成太慢的结果，不是节流过松；若先放大重活频率，鼠标采样会更饿。应在 B1~B5 把单帧成本降下来后，再评估放宽阈值。

### N3. 限速空转用 `sys_yield` 而非 Sleep —— 保持现状
【高置信】
- 位置：`main.cpp:3679、4851`。
- 理由：注释与实测均表明本内核短睡眠（1~2 ms）不能按时唤醒，桌面主循环会整体睡死且不触发 STALL WATCHDOG；`sys_yield` 空转是“绝不丢唤醒”的兜底。不要换成 `SYSCALL_SLEEP_MS`。

### N4. 光标线程 2 ms 节拍与 TryLock→阻塞降级 —— 不在本审计重复改动
【高置信】
- 位置：`main.cpp:1338-1372`；`window.cpp:1032-1038`。
- 理由：丢帧兜底（连续 4 次抢锁失败转阻塞 `CursorMoveTo`）是针对主线程长合成的保护；主控正在另行落地光标 16×16 快照快路径，本条不重复建议。

### N5. worker 上限 2 / 条带 3 —— 等待 B8 拆分数据，不扩 worker
【高置信】
- 位置：`window.cpp:1170`（`n > 3u` 截断）。
- 理由：历史记录显示“3 worker + 自旋等待”曾把 DOOM `R_InitData` 从 +8.6 s 拖到 +18.2 s（`window.cpp:1162-1166` 注释）。在屏障等待占比被打点量化之前，不要增加 worker 数；也不要在 TCG 上假设并行一定优于串行。

### N6. 窗口注册 / 置顶 / 回收路径 —— 事件驱动，不在稳态热路径
【高置信】
- 位置：`wm_client.cpp:353-509、769-826` 等。
- 理由：仅在 spawn/close/raise/reap 时执行，稳态循环不重复遍历；当前日志无对应慢事件信号。

### N7. Linux GUI ENUM 描述符本体拷贝 —— 不必单独优化
【中置信】
- 位置：`linux_gui.cpp:142-144`；描述符 88 B × 8 窗 ≈ 704 B/次。
- 理由：单轮数据量很小，成本主要在桥 syscall 往返；纳入 B6 聚合降频即可，不值得为拷贝本身单独做结构改造。

---

## 4. 建议落地与验证顺序

1. **补打点（先做）**：全屏 `Compose()` 内拆分“渲染段 / 屏障等待段”；为 `ComposeRows` 单列独立计时与计数（当前混在 `[desktop]` 均值里，见 1.3）。
2. **低风险快路径**：B1（拖动节流/损伤带）→ B5（ComposeRows 快路）→ B3（时钟脏标记分流）。同一 QEMU 脚本复跑，对比 `loops/s`、`comp avg_us`、`local` 占比三项。
3. **结构性项**：B2（单趟收集窗口）→ B4（hover 局部重绘），每步附窗口截图回归阴影/圆角/卡片。
4. **视测量数据再定**：B7（alpha 阴影段）、B8（屏障/worker 调参）；B9、B10 作为收尾清理。
5. 复跑判据建议：局部命中率回到 ≥95%（对照样本 246/256）、全屏 Compose 均值向 15~32 ms 区间靠拢、`slow50` 不再持续爬升。

---

## 附：审计中核对过的关键源码位置索引

| 主题 | 文件:行号 |
|---|---|
| 重活限速 / 16 ms 冷却 | `main.cpp:3655-3684` |
| 鼠标投递（限速前） | `main.cpp:3617-3650` |
| 对话框 hover 全屏合成 | `main.cpp:3699-3707` |
| 任务视图 hover 全屏合成 | `main.cpp:3117-3127` |
| 控制台标题栏拖动 | `main.cpp:4041-4052` |
| 客户端拖动统一路径 | `wm_client.cpp:769-799`；调用 `main.cpp:4068` |
| 客户端缩放拖动 | `main.cpp:4072-4076`；`wm_client.cpp:655-694` |
| 控制台缩放 chrome 节流 | `main.cpp:4097-4107` |
| 2 Hz 时钟外壳重绘 | `main.cpp:4529-4539` |
| 输出轮询 / Linux 桥 / TV 轮询 / 命令邮箱 | `main.cpp:4653-4669` |
| 焦点每轮路由 | `main.cpp:4787`；`main.cpp:2603-2635` |
| 合成分发（局部 vs 全屏） | `main.cpp:4805-4815` |
| 拖动收尾第二遍全屏 | `main.cpp:4842-4844` |
| 合成器两遍遍历 | `window.cpp:654-667、707-734` |
| 局部带快路关闭 | `window.cpp:832-841` |
| 背景 memcpy / 不透明直出快路 | `window.cpp:685-703、719-733、758-759` |
| 屏障与 worker 预算 | `window.cpp:75-105、1170-1225` |
| 任务栏绘制 | `main.cpp:759-819` |
| 客户端表扫描上限 | `wm_client.cpp:164`（`WM_MAX_CLIENTS=16`） |
