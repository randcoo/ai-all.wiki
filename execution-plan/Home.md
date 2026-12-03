# 执行协调菜单 · Nexa（30 个开放 issue）

把 30 个开放 issue（6 Epic + 24 子 issue）拆成 **6 个可并行的新鲜会话**，配依赖 DAG、行级只读清单、2 个 critical、进度账本。
**共享状态 + 新鲜会话**：每个会话只读自己的清单，不重啃全仓。

## 二级菜单 / Sub-menu

| 页面 | 用途 |
|------|------|
| [主协调 / PLAN](PLAN) | 唯一事实来源：依赖 DAG、分组、进度账本、负面清单 |
| [会话提示词 / Prompts A–F](prompt-A) | 开一个全新会话，粘一份（A 前置 → B → C 主链；D 可并行） |
| [数据源 / Issues dump](issues-dump) | 24 个子 issue 完整正文（#7–#30），PLAN 行号证据的出处 |
| [blueprint / 施工计划器](blueprint) | 现成 skill 原文（community 上游，ECC 自带）：多会话冷启动计划 |
| [blueprint · 中](blueprint-zh) | 中文版 |
| [blueprint 出处 / Provenance](blueprint-provenance) | 上游/commit pin/vendor 说明 |
| [用法 / HOW-TO-USE](HOW-TO-USE) | 怎么用现成 skill（blueprint / openspec / orch-* / context-budget）升级本套件 |

## 开跑顺序 / Run order

1. **A**（前置）→ **B**（critical #7）→ **C**（critical #8，依赖 E3）
2. **D** 可并行；**E** 依赖 E2 的 env 面；**F** 下游

> 每个会话开跑前，先读 [PLAN](PLAN) 第 5 节负面清单 + 进度账本回填。
> 回到一级菜单：[wiki 首页](../Home)
