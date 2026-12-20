<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 发布检查清单

每次发版或大合并之前按顺序跑完。全绿才打标签。

## 1. 构建

```bash
bash _tmp_build.sh          # BUILD_EXIT=0 且错误数 = 0（0 警告是硬要求）
cd kernel && make kaslr-check   # 不残留 32 位绝对重定位
```

## 2. 宿主测试（WSL）

```bash
cd tests && bash ci.sh      # 七个套件全绿
cd tests && bash golden.sh  # GOLDEN: PASS（和 golden.txt 逐行一致）
```

- 如果输出变化是有意的（修复改了预期），先更新 `tests/golden.txt`，并在提交里说明原因。
- 新组件要手动加进 `tests/Makefile` 的显式源码列表。内核 Makefile 会自动 glob 源码，测试不会。

## 3. QEMU 冒烟与长跑稳定性

```powershell
pwsh tests/net_smoke.ps1    # PASS：ping 有回复 + stat ticks + 无异常
# 长跑稳定性，发版前至少跑一次 30 分钟：
#  - 启动参数带 -net nic -net user + disk.img
#  - 判据：0 异常/断言、stat ticks 连续、drops=0、速率无回退
```

## 4. 版本与产物

- 标签格式 `v<year>.<month>.<n>`，和提交信息同一套约定（见 commit.md）。
- 产物：ISO（`SkylineSystem-x86_64.iso`）、`disk.img` 基线、文档树（`docs/` + `SECURITY.md`）。
- 发布说明写清这一轮实际过了什么：构建日志摘要、golden 结果、浸泡时长和关键数字。

## 5. 已知豁免

这些是声明在案的豁免，不算门禁失败。都在 [goal-status.md](goal-status.md) 的债务表里：零拷贝接收（实验性，`NET_ZEROCOPY=0`）、接收端校验和关闭、IRQ/MSI-X 未启用、调度器污染相位的残余抖动，以及退出回收路径里只在密集 bench 退出时出现的 UAF。

## 6. 门禁矩阵

| 门禁 | 命令 | 判据 |
|---|---|---|
| 构建 | `bash _tmp_build.sh` | BUILD_EXIT=0，0 错误 |
| KASLR | `make kaslr-check` 加 QEMU 启动日志 | 无残留 `R_X86_64_32/32S`；日志 `slide=` 非 0 且按 2 MiB 对齐 |
| 宿主七套件 | `bash ci.sh` | 全部 failures=0 |
| Golden | `bash golden.sh` | PASS |
| 网络冒烟 | `net_smoke.ps1` | PASS |
| 长跑稳定性 | 30 分钟 QEMU | 0 异常 + ticks 连续 |