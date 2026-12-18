<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 文件缓存语义：实际实现了什么

目标清单对文件缓存提的是「完整语义」：回写、脏页、fsync、OOM 回收、权限。这篇拿代码和覆盖它的测试逐条对一遍。状态含义：`有` = 已实现且有测试，`部分` = 实现了但没有专门测，`无` = 没有。

## 1. 回写、脏页、fsync

| 语义 | 状态 | 证据 |
|---|---|---|
| 脏页跟踪 | 有 | `fc.cpp` 里每条目的 `is_dirty` 加全局 `dirty_cache_bytes` 计数（L576/1048/1086） |
| 后台回写（idle） | 部分 | `fc_idle.cpp` 的 idle_handler 分批刷，批量动态算（总条目/4，钳在 16..64）。机制在，但生产路径没驱动它：idle 刷盘依赖 tick 接通 |
| 回写回调 | 有 | `writeback_cb(key, key_len, data, data_len)` 调 `fd.cpp` 的 `file_cache_writeback_callback`；回调是完整的，`test_flush_writeback_content` 核对写入的字节 |
| fsync | 有 | `file_cache_fsync` 按 file_id 收集脏条目、跑回调、成功清脏位。生产路径：`sys_fclose` 和进程退出（`fd_manager_destroy`）关闭前都刷（file_id 就是 filedesc 指针，和 promote 的 key 同一个） |
| 回写重试/失败状态 | 有 | `writeback_retries` 计数；到 5 次条目转 `FC_STATE_WRITEBACK_FAILED`，重试要等 30 秒冷却 |
| I/O 拥塞自适应 | 有 | io_congestion ≥90 停刷，≥70 批量=1，≥30 批量/4（fc_idle.cpp:159-161）；脏页比例上界跟着拥塞走，上限 80-congestion/2、下限 20（fc.cpp:1103-1105） |
| 淘汰永不动脏页 | 有 | 淘汰只挑 `!is_dirty`（fc_idle.cpp:175/229/284）；回写失败的条目也不碰；广播失效先回写再摘除 |
| ext4 层脏块 | 有 | `ext4_blockdev` 的 dirty_list + `ext4_block_cache_flush`（ext4_blockdev.cpp:469）；jbd 脏超级块回写（ext4_journal.cpp:442） |
| FatFs 脏扇区 | 有 | `FA_DIRTY` 窗口回写（ff.cpp:4025 附近） |

所以脏页、回写回调、fsync 在生产路径上都是活的，走 fclose 和进程退出时的隐式刷盘。只有后台 idle 回写还在等 tick 接线。

两件事没验证：掉电后脏数据能不能保住（这靠 ext4 日志的崩溃恢复路径，没有测试），以及多线程同时对同一文件 fsync 时对不对。

## 2. OOM 回收

| 语义 | 状态 | 证据 |
|---|---|---|
| FC 分配失败路径 | 有 | `FC_CACHE_ENTRY_ALLOC` 失败有计数并在 fc.cpp 的分配点恢复；fc 回归套件注入过 OOM |
| 脏页回收（swap 的对应物） | 无 | 没有匿名页也没有 swap：这个系统不换出用户态页。脏页可以回写，不能回收。这是架构边界，不是缺陷 |
| 淘汰触发 | 有 | 容量配额，加上 io_congestion 驱动的淘汰扫描（fc_idle.cpp） |

## 3. 权限

| 语义 | 状态 | 证据 |
|---|---|---|
| 进程可信位 | 有 | `IsTrusted` 检查：kill（task.cpp:44）、exec（exec.cpp:296）、跨进程 mmap（task.cpp:142）和内核进程守卫（task.cpp:51） |
| uid/gid、文件权限位、chmod、access | 无 | 没实现。单用户系统，没有 POSIX 权限模型。README 和文档应该明说，别让人自己猜 |
| 文件访问隔离 | 部分 | 只有进程级可信位；没有按文件的 ACL |

## 4. ext4 一致性

事务提交（`ext4_trans_*`）、jbd 日志（ext4_journal.cpp 941/1263 的脏块加超级块）和块缓存的脏表都实现了。但崩溃恢复路径从来没做过掉电注入测试；那需要 QEMU 硬断电、再重启、跑 fsck。

## 5. 还开着的口子

1. fsync 并发测试：多线程同刷一个文件，作为 fc 回归套件的延伸。
2. 掉电恢复测试：写一半，硬杀 QEMU，重启，重新挂载，检查结果。
3. 文档写清权限模型：README 里要写明没有 uid/gid，由可信位顶替。
4. 回写失败触发重试在 fd.cpp:260 已经处理了。本审计的初稿把它列成缺失，复核时改正。