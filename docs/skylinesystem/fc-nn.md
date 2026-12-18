<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# FC-NN：文件缓存的自适应策略网络

> 状态：已落地，QEMU 实机跑过。`fc_nn_bench` failures=0；`fc_test` 的 chaos 组 failures=0（infer=10062，在线对账 fb=806/1346）。
> 代码：`kernel/include/kmod/contracts/fc_nn.h`（推理核与整数归一化）、`kernel/modules/common/fs/fc.cpp`（频率头、自检、淘汰判据）、`kernel/modules/common/fs/fc_idle.cpp`（预算头、维护遍、护栏）、`tools/gen_fc_nn.c`（训练与权重导出）、`tests/fc/nn/fc_nn_bench.c`（宿主测试）。

## 1. 它是干什么的

旧的文件缓存淘汰看 `avg_freq_cache` / `avg_io_cache` 这种全核均值，所有条目被同一把尺子量。FC-NN 换掉这两个判据：

- **频率头**预测「这个条目下一周期还会被访问多少次」，按几何分桶出 8 个档位（0 / 1 / 2-3 / 4-7 / 8-15 / 16-31 / 32-63 / 64+）。档位直接决定两件事：淘汰保护（`>= HIGH` 不淘汰）和配额份额（档位越高，在预算里拿走的份额越大，Q10 八档和 = 1024）。
- **预算头**预测「这一周期本核的文件缓存该给多少字节」，输出 8 个乘数档（x0.25～x3.00，Q8 基准 256）。

档位 7 叫 `HFT`：量化交易那种「极少数 key 极高频 + 长尾极冷」的分布，漏一次热 key 的代价和留一个冷条目完全不对称，所以高频端分得更细（64+ 单独一档），配额份额也随档位单调涨。

推理核本身是 `fc_nn.h` 里的一组 `static inline` 纯函数：只做 int8×int8→int32 乘加、逐层重量化、argmax；不做 I/O、不分配、不碰锁、不读写全局状态。三处（内核策略路径、宿主基准、训练模拟器）共用这一份实现，不存在两套代码各写各的再对不齐的问题。

## 2. 两个头

| 模型 | 结构 | MAC | 输出 |
|---|---|---|---|
| 频率头 Gate | 16 → 16 → 8 | 384 | 8 档 logits |
| 频率头 Full | 48 → 64 → 32 → 8 | 5376 | 8 档 logits |
| 预算头 | 16 → 32 → 16 → 8 | 1152 | 8 档 logits |

频率头走级联：先跑 Gate，`margin = top1 - top2`；`margin < gate_tau` 才升级跑 Full（48 维 = 16 维当前特征 + 8 个历史槽 × 4 维）。预算头没有级联，`escalated` 恒 0。

### 档位与查表常量

| 档位 | 含义 | 配额份额 Q10 | 预算乘数 Q8 |
|---|---|---|---|
| 0 `DEAD` | 0 次 | 16 | 64（x0.25） |
| 1 `TRACE` | 1 次 | 40 | 128（x0.50） |
| 2 `LOW` | 2-3 次 | 72 | 192（x0.75） |
| 3 `MID` | 4-7 次 | 112 | 256（x1.00） |
| 4 `HIGH` | 8-15 次 | 160 | 320（x1.25） |
| 5 `HOT` | 16-31 次 | 192 | 384（x1.50） |
| 6 `ULTRA` | 32-63 次 | 208 | 512（x2.00） |
| 7 `HFT` | 64+ 次 | 224 | 768（x3.00） |

配额份额是写死的常量（`fcn_share_q10`），跟训练无关——改它不用重训。乘数表来自预算头输出（`fcn_size_mul_q8`）。

## 3. 数值契约

训练侧和内核侧必须逐位一致，靠的是一组整数约定（`fc_nn.h` 顶部）：

- `x`、`w` 是 int8，`acc` 是 int32 精确累加（`|acc| <= 64*127*127 < 2^21`，不会溢出）。
- 重量化：`y = clamp((acc * mul + (1 << (shift-1))) >> shift)`，`shift = 15`；`mul = round(s_x * s_w / s_a * 2^15)`，每层一个（per-tensor）。bias 先折算进 acc 域：`b_q = round(b / (s_x * s_w))`。
- 末层 `fcn_layer_final()` 直接吐 raw acc，不重量化（argmax 对正比例不变）。
- ReLU 在重量化之后、int8 饱和之前（`fcn_sat8`），跟训练侧一个顺序。
- 中间层用 4 路独立累加器。单累加器时 `acc += w*x` 是 imul(3c)+add(1c) 的依赖链，实测 3.2 cycles/MAC；4 路并联后约 1.1 cycles/MAC，上限变成 imul 吞吐（见 `tests/fc/nn/fc_nn_bench.c`）。

归一化也全在 `fc_nn.h` 里，整数实现、可逐位复现：

- `fcn_log2_q7(v, div)`：`floor(log2 v)` 的 Q4 近似 + 4 bit 尾数，再除 `div` 映射到 [-127,127]。小数位取的是尾数的线性 4 bit（不是 log2(尾数)），最多偏 1 个 Q4 单位；两边共用同一函数，所以不构成训练/推理错配。
- `fcn_ratio_q7(num, den)` 把 `num/den` 钳 [0,1] 映射到 [0,127]；`fcn_sratio_q7` 处理 [-1,1]；`fcn_bool_q7` 输出 0/127。

> 踩过的坑：`fcn_log2_q7` 里 `(m >> 59)` 取到的是前导 1 加 4 bit 尾数（值域 16..31），最早漏了 `& 15`，导致所有 log 特征系统性 +1.0，`v == 1` 映射到 16 而不是 0，饱和点提前一档。修完掩码后权重重训了一遍，`fc_nn_bench` 的 `check_norm` 期望值也跟着更正。

## 4. 特征

频率头 16 维当前特征（全部取自 `file_cache_entry_t` / `file_cache_cpu_t`，没有「以后再补」的占位）：

| # | 名称 | 来源 | 归一化 |
|---|---|---|---|
| 0 | log_freq | `access_freq` | log2/8 |
| 1 | log_io | `total_io_len` | log2/16 |
| 2 | recency | `clock - last_access_tick` | log2/8 |
| 3 | age | `clock - create_tick` | log2/10 |
| 4 | iat | `iat_ewma`（到达间隔 EWMA） | log2/8 |
| 5 | burst | `burst_ewma`（连续密集访问计数） | log2/6 |
| 6 | io_density | `total_io_len / (access_freq * data_len)` | 钳 1.0 |
| 7 | log_fsize | `file_size` | log2/20 |
| 8 | coverage | `data_len / file_size` | 钳 1.0 |
| 9 | log_osc | `osc_count` | log2/6 |
| 10 | is_dirty | `is_dirty` | 0/127 |
| 11 | is_readahead | `access_freq == 0` | 0/127 |
| 12 | pinned | `pin_count > 0` | 0/127 |
| 13 | rel_freq | `access_freq / total_cache_freq` | 钳 1.0 |
| 14 | cpu_hit_rate | `hits / (hits + misses)` | 钳 1.0 |
| 15 | mem_pressure | `1 - FreePages / pmm_bitmap_pages` | 钳 1.0 |

历史槽（仅 Full 用）：8 槽 × 4 维 `{iat, burst, io_len, io_density}`，槽 0 最新。每次推理右移一格（`fc_nn_push_hist`），不额外采样。

预算头 16 维，取自 `file_cache_cpu_t` 和 PMM：`free_ratio`、`free_delta`、`cache_fill`、`hit_rate`、`hit_delta`、`evict_rate`、`ra_waste`、`dirty_ratio`、`congestion`、`log_entries`、`log_avg_io`、`log_avg_freq`、`burst_index`、`hft_ratio`、`osc_pressure`、`log_wb_fail`。

`cache_fill` 的分母必须是 `nn_base_soft`（x1.0 基准预算），不是当前 `soft_limit`。拿会跟着 NN 变的 `soft_limit` 当分母，缩到 base/4 时比值恒饱和、涨到 3x 时永远偏小，训练/推理特征对不上。

## 5. 内核里怎么跑

**热路径不推理。** `get` / `record_io` 只顺手维护 `iat_ewma`、`burst_ewma` 这几个统计量（`fc_nn_touch_hit`）。

**推理限流在扫描/衰减路径。** 单个条目距上次推理超过 `FC_NN_STALE_TICK`（500 tick）才会重跑（`fc_nn_infer_entry`）。每轮维护遍 `fc_nn_maintain()`（在 `file_cache_idle_handler` 的 phase 0 临界区里，和统计更新同一把锁）最多推 `FC_NN_INFER_BUDGET`（96）个条目，防止 idle 被吃满。

**档位账本不做增量维护。** 每条 LRU 走一遍，从零重算 `nn_cls_bytes[8]`。条目的插入/释放散在 promote / readahead / 迁移 / 淘汰 / 失效等 6 处，任何一处漏更都会静默漂移，而漂移的账本只会让预算头的 `hft_ratio` 变脏、不报错。整条 LRU 一遍是每条目一次指针追逐（1 万条目约 10us），换来账本永远自洽。

**淘汰保护。** `file_cache_should_evict()` 里：`nn_enabled` 且 `cur->nn_cls >= FCN_CLS_HIGH`（8-15 次及以上）直接返回 `false`，不淘汰。预算超了只从冷档里挑。

**配额分配。** `quota[c] = (budget / 1024) * fcn_share_q10(c)`；`nn_cls` 决定条目进哪个档的账。

**预算头应用（`fc_nn_apply_sizing`）。**

1. 先跑 `fc_nn_size_feedback()` 做上一周期的对账（见 §6）。
2. 填 16 维特征 → `fcn_size_infer` → `fcn_bias_apply(..., nn_size_bias)`。
3. 档位变化要连续 `FC_NN_SIZE_HYST`（2）个周期同方向才生效，避免 argmax 在相邻档来回跳导致 `soft_limit` 每周期抖。
4. `want = base_soft * mul / 256`，钳到 `[nn_min_soft, nn_max_soft]`（base/4 与 base*3，下限再兜 256K），再过空闲页护栏（下）。
5. `soft_limit = want`，`hard_limit = min(want*2, ceil)`。

**空闲页护栏（`fc_nn_mem_ceiling`）。** soft 放开到 base*3 之后，4 核全顶格账面是 soft 3x、hard 6x——2GB 档无所谓，64MB 档光缓存就能把 55MiB 可用内存吃空。所以乘数算出来的 want 还要按实时空闲页过一道闸：

- 保留水位 `reserve = 总物理页 >> 3`（1/8），缓存不许吃到这里以下；
- 本核天花板 `ceil = 当前占用 + (FreePages - reserve) * 4096 / (2 * ncpu)`，可正可负：空闲在线上就是允许涨这么多，在线下按同一比例往回缩；
- soft 和 hard 都不许超过 `ceil`。hard 也得钳，因为机器满载时 idle 跑不到、限位是冻结的，只有把「冻结时全核一起顶到 hard」的最坏情况也算进去，「空闲不跌破保留水位」才成立（各核还能涨的量加起来 ≤ 剩余空闲的一半）。

空闲充裕时天花板远大于 base*3，3 倍预算原样生效；紧的时候自动收。实测：64MB 档 soft 从 5219K 缩到 4800K、3434K 随空闲页走；2GB 档 base 4096K 稳定在 soft=12288K / hard=24576K（3x）；两档都没 PANIC。

## 6. 在线自适应：部署即学习

离线权重只是冷启动先验——真机负载和合成模拟器不可能同分布。把权重改掉代价大、风险高，所以推理侧只留一个 8 维 int16 的 logits 偏置向量，每核各自维护、按真实观测在线学：

- 常量：`FCN_BIAS_STEP = 256`（每步），`FCN_BIAS_MAX = 4096`（上下限，与末层 logits 同域）。
- **频率头对账**（`fc_nn_infer_entry` 开头）：距上次推理这段时间里 `access_freq` 的真实增量归桶就是 truth（`fcn_cls_of_count`，分桶与训练侧 `BK_LO/BK_HI` 一致）；`pred != truth` 时 `fcn_bias_update(nn_freq_bias, pred, truth)`——truth 的偏置抬一步，pred 压一步（多类感知机的偏置版 delta-rule）。推理后 `fcn_bias_apply(&r, nn_freq_bias)` 叠上偏置重算 margin / cls。
- **预算头对账**（`fc_nn_size_feedback`）：`hard*15/16` 顶满还在淘汰 → 偏置往上一档推；用不到 `soft/4` 且一次淘汰都没有 → 往下一档推。另一条：因护栏/硬上限被压得比档位本身还小，不算「预测偏小」（那是内存不够，不是头学错了），不产生反馈。每周期最多一步。
- 权重 `static const` 逐位不变；偏置有界，只在分布漂移时把 argmax 掰回来几档。全整数、无分配、无浮点。

**启动自检（`fc_nn_selftest`）。** 16 条频率 golden + 16 条预算 golden 向量由 `tools/gen_fc_nn.c` 生成，核的是**未加偏置**的原始推理核（零偏置 = 原结果）的 logits / cls / escalated，逐位比对。不一致就把 `nn_enabled` 清 0、整条 NN 路径关掉退回旧启发式——带病上线的缓存行为不可预测，比退回旧策略糟得多。结果缓存（`g_fc_nn_selftest_rc`），每核 init 只查一次。

## 7. 训练与权重

`tools/gen_fc_nn.c` 纯 C 实现，产物是 `kernel/include/fs/fc_nn_weights.h`：

- 权重（int8 + per-tensor Q15 重量化比例 + acc 域 bias）；
- `fcn_freq_model_v1` / `fcn_size_model_v1` 两个模型实例；
- golden 向量。

训练数据是合成的**量化交易风格**访问流：Zipf 热点 + Gamma 簇状突发 + 微秒级到达间隔。随机数用 `tools/skyrng.h`（xoshiro256**），同一 seed 在任何机器上产出同一份权重。

训练侧直接 `#include <kmod/contracts/fc_nn.h>`：归一化和推理全走内核自己的实现，golden 向量就是用内核推理核算出来的，所以启动自检不可能因为「训练侧和内核侧漂移」而失败。MLP 与逐层量化跟 `gen_nn` 共用 `tools/skymlp.h`。

```sh
tools/bin/gen_fc_nn --out kernel/include/fs/fc_nn_weights.h
```

## 8. 遥测

`file_cache_nn_report()` 输出（整数千分比，内核没链软浮点库）：

```text
[fc-nn] cpu=0 en=1 epoch=12 size_cls=3 soft=12288K hard=24576K free=... infer=... esc=... (x.y%) fb=H/S
[fc-nn] cpu=0 cls_bytes(K): 0:... 1:... ... 7:...
```

`fb=hit/seen` 是在线对账的命中率。`file_cache_idle_handler` 调得极频繁，所以打印按 per-CPU 静态表限流：两次至少隔 `FC_NN_REPORT_GAP`（128）次调用，每核一生最多 `FC_NN_REPORT_MAX`（24）条。要看长期趋势就调大常量，别改成无条件打印——无条件打会把串口刷爆。

## 9. 已知边界

- 权重是冷启动先验，不是拿真机 trace 回去重训的终点；换分布靠在线偏置兜。
- `gate_tau` 与 `gate_cover_q10` 来自离线标定；`gate_cover_q10` 只是诊断数字，不参与决策。
- `nn_min_soft` 有 256K 的硬下限，`nn_max_soft` 是 base*3，再往外要靠改常量，不是调参。
- 账本每条 LRU 全量重算是一次刻意的取舍：多花 10us/万条，换不漂移。
- 宿主侧检查在 `tests/fc/nn/fc_nn_bench.c`（含 `[adaptive]` 分桶/零偏置恒等/有界/翻转用例），内核侧在 `fc_test` 的 chaos 组。