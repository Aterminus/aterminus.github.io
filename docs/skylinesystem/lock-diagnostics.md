<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 自旋锁诊断（trylock 记录、长持锁告警、AB-BA 环标注）

> 这一页只记 **观测层** 的打点：持锁记录补齐、解锁时刻的长持锁告警、停滞转储里的锁序环标注。所有打点都是只读诊断，不参与加锁/解锁语义，也不改变调度或回滚行为；正确性仍由各子系统自己的锁规则保证。
>
> 源码：`kernel/src/klib/klib.cpp`、`kernel/include/klib/klib.h`、`kernel/src/klib/stallwatch.cpp`、`kernel/include/klib/stallwatch.h`；两个 trylock 调用点在 `kernel/src/arch/x86_64/schedule/sched.cpp`。底层持锁栈与看门狗框架见 [scheduler.md](scheduler.md) 第 2d 节（观察到的间歇性锁停滞），历史卡死案例见 [kernel-pagemap-lock-stall.md](kernel-pagemap-lock-stall.md)。

## 1. trylock 成功路径的持锁记录补齐

`spinlock_lock()` 取到锁后会写 stallwatch 持锁栈（`stall_note_lock_acquired`）并增 `held_lock_depth`；但调度器的 `spin_trylock_irqsave_*` 是内联 CAS，**不走 `spinlock_lock`**。此前 trylock 成功的分支既不写持锁栈，也不增持锁深度，看门狗解析持有者时会把这把锁报成 `untracked`，持锁深度也偏低。

- 新增 `spinlock_note_trylock_acquired(int32_t *l)`（`kernel/src/klib/klib.cpp`，声明在 `kernel/include/klib/klib.h`，C 链接）：取 `__builtin_return_address(0)` 作为取锁点，调 `stall_note_lock_acquired()` 写持锁栈，x86_64 下再 `klib_note_lock_acquired()` 增本核 `held_lock_depth`。
- 解锁仍走 `spinlock_unlock()`，与正常取锁路径对称：`spinlock_unlock` 先退深度再放锁，`stall_note_lock_released` 弹栈。
- 调用点（均在 `kernel/src/arch/x86_64/schedule/sched.cpp`）：
  - `Schedule::Internal::StealThread`：偷任务 trylock 成功后补记 `victim->sched_lock`（100 次重试上限失败即放弃，不记录）；
  - `Schedule::Internal::TryPush`：第二把锁 `lock_b->sched_lock` trylock 成功后补记（第一把 `lock_a` 是阻塞获取，本来就走正常记录路径）。
- 边界：补齐的只是诊断记录；trylock 的 CAS 语义、重试次数和失败放弃行为没有变化。除这两个调度器分支外，其他走内联 CAS 的取锁路径如果仍不经 `spinlock_lock`，看门狗依旧只能报 `untracked`。

## 2. 解锁时刻的长持锁告警

源码 `kernel/src/klib/stallwatch.cpp` 的 `stall_note_long_hold()`，由 `stallwatch.h` 内联的 `stall_note_lock_released()` 在弹栈后回传时长判据。

- **时机**：与看门狗「必须有别的核在等才报」互补——这里在**解锁时**检查，即使当时没有等待者，持锁超过阈值也记一笔。
- **阈值与限流**：
  - `LOCKDBG_HOLD_TSC_LIMIT = 300_000_000`（TSC 周期，约 100 ms @3 GHz；正常临界区/驱动完成轮询都在毫秒级，超过 100 ms 基本是病态长临界区或持锁路径异常）；
  - `LOCKDBG_MAX = 6`：全程最多 6 条，打满即不再上报；
  - `LOCKDBG_DEDUP = 4`：4 个锁地址去重，同一把锁不重复告警。
- **判据**：`age = tsc_age(stall_tsc(), since)`，未来时间戳钳成 0；`age < 阈值` 直接返回；`age_ms = age / 3_000_000`（3 GHz 下每毫秒 300 万周期）。
- **日志**：WARN 级别，安静模式下保留但不计入非探针 KERR：

  ```text
  [lockdbg] CPU %u held lock %p for %llu ms (acquired at %p)
  ```

  字段：本核槽位下标、锁地址、持锁毫秒数、取锁点 RIP。
- 实现要点：`stall_note_lock_released()` 先把待释放这层的 `held_site`/`held_tsc` 记下来，弹栈后再调 `stall_note_long_hold()`；记录路径只取一次 TSC，不分配堆、不持额外锁。

## 3. AB-BA 锁序环标注

源码 `stallwatch.cpp` 的 `dump_one_cpu()`。看门狗转储一个在等锁的核时，先在整机持锁栈里找到持有者 CPU；命中后再做一步环检测：

- 持有者 CPU `o` 自己是否也在等一把被当前核 `i` 持有的锁：读 `o` 的 `wait_lock`，在本核 `i` 的持锁栈 `held_lock[]`（深度 `held_depth`，上限 `STALL_LOCK_DEPTH=4`）里比对。
- 命中即打一条标注（只标注，不做任何强制动作）：

  ```text
  cycle      : POSSIBLE AB-BA LOCK-ORDER CYCLE: CPU %u waits on lock %p held by CPU %d; CPU %d waits on lock %p held here
  ```

- **只检测、不强制**：两个槽位都是刚读到的现场快照，标注的是「可能的锁序环」；内核不会因为这条标注去抢锁、解锁或 panic。真正的 AB-BA 仍要靠调用点的加锁顺序（如调度器按 `cpu.id` 顺序拿 `sched_lock`，见 [scheduler.md](scheduler.md) 第 2d / 5 节）来避免。
- 找不到持有者时维持原口径：`not tracked in any held-lock stack (leaked, or acquired through an untracked path)`。

## 4. 观测边界与不影响正确性

- **纯诊断**：上述打点不改锁的所有者、不改变临界区长度、不参与等待/唤醒判据；长持锁告警在解锁时才看，环检测只在停滞转储时做，热路径上的额外代价限于几条 store 和一次 TSC。
- **不分配堆、不持额外锁**：记录路径可在关中断自旋里调用；没有 `kmalloc/kfree`，也不回头拿自旋锁（避免早先那个慢自旋记录器实验那样自死锁——该实验回退历史见 [scheduler.md](scheduler.md) 第 2d 节）。
- **覆盖不到的路径**：内联 CAS 且未调 `spinlock_note_trylock_acquired` 的取锁、经未跟踪路径获得的锁，看门狗仍只能报 `untracked`；环检测依赖两边槽位都有现场快照，快照之间发生的状态变化不会反映到标注里。
- **告警不是结论**：长持锁阈值是经验值，单条 `[lockdbg]` 只说明这把锁被持了 100 ms 以上；是病态临界区还是正常长操作，要结合取锁点 RIP 与现场栈判断。AB-BA 标注是快照推断，不等于已经发生死锁。
- 启动安静模式对这些行的保留口径（`WARN` 白名单、单飞 flush）见 [boot-speed-2026-12.md](boot-speed-2026-12.md) 第 3 节。
