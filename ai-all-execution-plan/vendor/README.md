# vendor/blueprint — 第三方 skill 原文（vendored）

> 这是从 **ECC（Everything Claude Code）** 仓库 vendor 进来的 `blueprint` skill 原文，**非 ECC 原创、非 matt 的**，是 community 上游 skill。
> 放进 wiki 是为了让本协调套件**自包含**：任何人开 wiki 就能读 blueprint 全文，不用装 ECC。

## 出处 / Provenance

| 项 | 值 |
|---|---|
| 上游项目 | `antbotlab/blueprint`（SKILL.md 自述 "Inspired by"） |
| 实际分发源 | `github.com/affaan-m/ECC`（ECC 把它带进来一起装） |
| 英文原文 | `ECC/skills/blueprint/SKILL.md` → 本目录 `SKILL.md` |
| 中文原文 | `ECC/docs/zh-CN/skills/blueprint/SKILL.md` → 本目录 `SKILL.zh.md` |
| **pin 的 ECC commit** | ECC HEAD `4adeee67`（clone 时点）；blueprint 文件最后改动 `0348d7b`（ECC v2.2.3, 2026-10-01） |
| `origin` 标记 | `community`（非 `ECC`，也非 `matt`） |

> ⚠️ 别和 `render-blueprints`（Render 基础设施 IaC）混淆——那是另一个同名撞车 skill，与本套件无关。

## 它管什么 / 不管什么

- **管**：把"一行目标"变成分步构建计划——one-PR-sized step + 自带 context brief（冷启动）+ 依赖图（自动并行检测）+ 模型分级 + 对抗审查 gate + mutation 协议。
- **不管**：30 个 issue 怎么归组（那是你的 Epic 结构）、单个 issue 怎么做（那是 `orch-fix-defect` / `orch-add-feature`）、上下文余量监测（那是 `context-budget`）。

## 配套 ECC 子代理（blueprint 的 5 阶段要 delegate 给它们）

`planner` / `architect` / `code-architect` / `code-explorer` / `code-reviewer` / `gan-planner` —— 都在 `ECC/agents/`。
纯 pi/Codex 环境没装这些 agent 时，**手动按 SKILL.md 跑**（它纯 Markdown、零运行时，不依赖 slash 命令）。
