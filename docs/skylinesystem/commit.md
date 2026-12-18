<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 提交信息约定

编号规则跟 [release.md](release.md) 里的 tag 一致：`v<year>.<month>.<n>`。

每条提交信息都以类型前缀开头，后面跟一句短描述。`fix/sched` 和 `fix(driver):` 两种写法都行，关键是前缀要在。

| 前缀 | 含义 |
|---|---|
| `fix` | 缺陷修复（正确性、竞态、数据丢失）——写清根因和怎么验证的 |
| `feat` | 新功能、驱动或接口 |
| `perf` | 性能相关——附改前改后的数字和测量环境 |
| `refactor` | 结构调整，不改行为 |
| `docs` | 文档或措辞更正 |
| `test` | 测试与门禁（tests/、golden、CI） |
| `hygiene` | 死代码、命名、拼写、仓库整理 |

以前用过的 `efix`（紧急修复）、`a`（未分类）、`smol`（小改动）三个前缀已经废掉，这类提交现在归到 `fix`、`refactor` 或 `hygiene`。