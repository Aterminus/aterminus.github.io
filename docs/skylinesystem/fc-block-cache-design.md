<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 文件缓存块级缓存设计（审计设计债 #5）

> 状态：实现完成。第 1-4 步已落地；第 5 步决定保留整文件 API 作小文件快路径（双轨共存，块级为主）。

## 实现记录

| 步骤 | 内容 | 轮次 |
|---|---|---|
| 1 | Key API 骨架（get/promote/invalidate_block、16B 复合键） | 26 |
| 2 | fops 读路径：非零偏移逐块命中 + 逐块 promote | 27 |
| 3 | fops 写路径：逐块 promote + 命中后按块范围失效（防块条目变旧） | 28 |
| 4 | invalidate_file（整文件块失效：本核显式删除 + 跨核广播；宿主回归抓出了「广播跳过本核」的缺口） | 29-30 |
| 5 | 整文件路径 API 保留作小文件快路径（双轨共存） | 30 |
| 测试 | fc-reg 增加 test_block_cache_basics（promote/get/隔离/invalidate_file） | 30 |

## 1. 目标语义

| 现状 | 目标 |
|---|---|
| Key = 路径（一个文件一条） | Key = (file_id, block#)（每个 4KB 块独立条目） |
| promote 只限 offset==0 的整文件读 | 任意偏移/长度的读都能 promote |
| 大文件一次全读进来 | 只缓存碰过的块（稀疏缓存） |
| 写命中要求 `offset+wcnt <= out_len` | 写命中按块对齐，跨块自动拆 |

## 2. Key 设计

```
key = file_id(8B) + block_no(8B, 4KB 对齐的扇区偏移 >> 3)
key_len = 16
```

- file_id 继续用 `(uint64_t)filedesc`（写穿路径本来就是这么做的）
- ART 索引不用改（本来就支持变长 key）；路径保留作辅助（诊断/失效广播用）
- 兼容 fc 现有 API：`file_cache_get/put/promote/fsync` 加 `offset/block` 重载参数；旧的路径签名留作整文件别名（内部展开成特殊 file_id + block 0 条目，或走兼容 shim）

## 3. 读/写路径

- 读：`sys_read` 先算 [offset, offset+count) 覆盖的块列表 → 逐块 get → 命中内存拷贝，未命中逐块读盘 + promote（≤2KB 的小读仍直读，避免缓存反复换入换出，阈值复用 `FC_TINY_FILE_THRESHOLD`）
- 写：写穿保持现有语义（复核过，fops.cpp:110-144 的流程不变），只是命中判定的键从路径换成 (file_id, block)
- fsync/回写：按 file_id 写穿不变；条目级脏位从整文件粒度降到块粒度

## 4. 一致性

- 跨 CPU 失效：`file_cache_invalidate` 从路径广播改成 (file_id, 块范围) 广播（ART 前缀删除）
- O_TRUNC/删除文件：失效整个 file_id 范围（前缀删除天然支持）
- 并发：逐条目 pin/引用计数和 FC_STATE 状态机沿用；块条目更小，LRU 淘汰粒度更细（不再一淘汰就丢掉整个文件的前缀）

## 5. 迁移步骤（建议顺序）

1. fc.h/fc.cpp 加块键重载 + file_id 解析（兼容层，golden 不破）
2. fops 读路径逐块 promote（fc-reg 宿主回归加跨块读用例）
3. fops 写路径块命中（fc-reg 加跨块回写用例）
4. 失效广播改成范围前缀删除（fc-mt 并发用例扩展）
5. 整文件路径降级为兼容 shim 或删掉

## 6. 验证门禁

- tests/fc/regression.cpp 加：跨块读命中/未命中、跨块回写、块级失效广播、大文件稀疏缓存（内存占用断言）
- 全量 golden + 30 分钟长跑（ping 169 基线）

## 7. 不变量：缓存的块必须是块前缀（2026-10-07 抓到的 bug）

块条目按 `(file_id, block#)` 做键，命中路径再用调用方的**块内偏移**去索引它：

```c
void *bdata = file_cache_get_block(..., first_block + b, ...);   /* bdata = ? */
size_t from = (cur_offset + b * BLOCK_SZ) % BLOCK_SZ;
CopyToUser(buf, bdata + from, chunk);        /* 这里假定 bdata 从块边界开始 */
```

这只有在 promote 的缓冲确实从块边界开始时才成立。最初的 promote 循环把一次硬件读切成逐块的小块，每一块都 promote，包括读从块中间开始时的那第一块——于是块内偏移 2644 处的 54 字节读被缓存成「块 N」，之后任何落在块 N 且 `from < 54` 的读，都会在这 54 字节被放错位置的情况下拿到数据。静默数据损坏，不会崩。

以前没暴露是因为读得少、读得大。逐字形的 TTF 加载器把它翻了出来：字形切片只有约 500 B，一个 4 KB 块里塞约 8 个，相邻两次加载互相污染——轮廓读出来是垃圾，`stbtt` 光栅化出离谱的包围盒，两个 vCPU 都卡在 `stbtt__v_prefilter` 里空转，控制台客户端启动即挂。

修法：

- promote：只有 `(cur_offset + off) % BLOCK_SZ == 0` 的小块才缓存（读路径和写路径——写路径有同样的循环）。
- file_id：块键原来用 `(uint64_t)FD->filedesc`，这是个指针，`kmalloc` 在 close 之后会把它原样分给下一次 `open()`。两个不同的文件因此可能共用块键。`fd_t` 现在带一个单调递增的 `file_uid`（`sys_fopen` 里分配，`fd_manager_dup` 保留），所有缓存调用改用它。
- 用户侧：TTF 加载器从块起点读起再把切片拷出来，所以就算缓存没打补丁它也是对的——而且对齐读本来就是缓存最擅长 promote 的形状。