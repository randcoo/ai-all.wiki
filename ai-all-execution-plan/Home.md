# 执行协调套件 / Execution coordination suite（Nexa）

> 这是 30 个开放 issue（6 Epic + 24 子 issue）的**"共享状态 + 新鲜会话"执行协调层**。
> 数据源：2026-11-29 只读审计 @ `feat/human-approved-inline-reviews`。

## 文件 / Files

| 文件 | 用途 |
|------|------|
| [PLAN.md](PLAN.md) | **主协调文件**：全局规则、依赖 DAG、6 会话分组（精确到行号的只读清单）、两个 critical、进度账本、负面清单 |
| [references/issues-dump.md](references/issues-dump.md) | 24 个子 issue 完整正文（#7–#30），PLAN 里行号证据的出处 |
| [HOW-TO-USE.md](HOW-TO-USE.md) | 怎么用现成 skill（blueprint / openspec / orch-* / context-budget）升级本套件 |
| [vendor/blueprint/](vendor/blueprint) | blueprint skill 原文（en+zh）+ 出处/pin，vendor 进来使 wiki 自包含 |

## 现成 skill 速查 / Ready-made skills

你这套需求里"有现成方案"的部分（详见 [HOW-TO-USE.md](HOW-TO-USE.md)）：

| 需求 | 现成 skill | 来源 |
|---|---|---|
| 多会话冷启动计划（升级 PLAN.md） | **`blueprint`** | community 上游，ECC 自带（见 [vendor](vendor/blueprint)） |
| 多 issue 任务图 + 并发实现 + 合并 | **`implement-spec`**（matt） | task graph + 背景 subagent |
| 单 issue 进做（缺陷/新功能） | `orch-fix-defect` / `orch-add-feature` | ECC |
| 会话中途盯上下文余量 | `context-budget` | ECC |
| spec 生成/发布 | `to-spec` / `to-tickets` | matt（openspec 线） |
| [prompts/A.md](prompts/A.md) … [prompts/F.md](prompts/F.md) | 6 个会话的**可直接粘给 Codex 的实例化提示词**（已填好只读清单 + 目标 + 边界） |

## 怎么用 / How to use

1. 读 [PLAN.md](PLAN.md) 第 1 节（依赖 DAG）和第 2 节（会话分组），决定这个会话做哪个。
2. 复制对应 `prompts/X.md` 的提示词，粘给 Codex（它会自己读 PLAN/CONTEXT/AGENTS/只读清单）。
3. 会话结束 → 回填 [PLAN.md](PLAN.md) 第 4 节"进度账本"。

**会话顺序 / Session order**
- **插队 critical**：#7（自动批准绕门）→ [prompts/B.md](prompts/B.md)；#8（pod 全权限）→ [prompts/C.md](prompts/C.md)
- Wave 1（并行）：[A](prompts/A.md) provider-execution 前置 + [D](prompts/D.md) 前端 + [F1](prompts/F.md) 文档对齐（#27）
- Wave 2：[B](prompts/B.md) 人工门 + [C](prompts/C.md) 执行&鉴权安全
- Wave 3：[E](prompts/E.md) 平台/运维 + [F2](prompts/F.md) ADR 0003 实现（#25）
