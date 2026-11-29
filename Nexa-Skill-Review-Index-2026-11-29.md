# Nexa 技能评审程序总索引（2026-11-29）

> 目标：用 matt 工程技能集中全部「评审类 / 设计类」技能评审本项目，每个技能的结果一页。本页记录执行状态与全部技能的适用性裁定。

## 已执行（结果已入库）

| # | 技能 | 产出 | 结果页 |
|---|------|------|--------|
| 1 | `improve-codebase-architecture` | 9 个 deepening 候选（双验证代理 + 逐行证据） | [中文](Nexa-Architecture-Review-2026-11-29-zh) ｜ [EN](Nexa-Architecture-Review-2026-11-29-en) |
| 2 | `code-review` | 双轴并行评审（Standards / Spec，固定点 `main`） | [结果](Nexa-Code-Review-2026-11-29) |
| 3 | `domain-modeling` | CONTEXT.md 术语 × 代码现实核对、缺失词、ADR 缺口、3 条可粘贴修订 | [结果](Nexa-Domain-Model-Review-2026-11-29) |
| 4 | `codebase-design`（DEEPENING 方法） | 9 候选的依赖分类、seam 判定、replace-don't-layer 测试策略、顺序 | [结果](Nexa-Deepening-Plan-2026-11-29) |
| 5 | `retro`（风格基线 `writing-for-agents`） | 7 项环境改进建议，按严重度排序 | [结果](Nexa-Retro-2026-11-29) |

## 需要用户参与（暂挂）

| 技能 | 为何需要你 | 建议的下一场 |
|------|-----------|-------------|
| `grilling` / `grill-me` / `grill-with-docs` | 本质是面对面拷问，需要你逐题回答 | 对 Deepening 计划的 **候选 1+3（runtime composition + audit）** 开一场 |
| `ask-matt` | 路由型 meta 技能；本次已人工完成路由 | 可选 |

## 前提缺失（未运行）

| 技能 | 缺的前提 |
|------|---------|
| `setup-matt-pocock-skills` | 会修改仓库（tracker 配置等）；本次评审遵守「仓库零改动、结果只进 wiki」，未运行。code-review 的 issue-tracker 依赖因此用 openspec 文件替代 |
| `triage` | 需要已配置的 issue tracker 和待分诊 issue/外部 PR |
| `diagnosing-bugs` | 需要一个已报告的 bug。本次 Spec 轴发现可作为输入：Settings 角色边界失效、Reaper requeue 后 Provider 继续跑——指派其一即可开跑 |

## 非评审技能（本次不适用）

`research`（外部资料调研，非项目评审）· `to-spec` / `to-tickets` / `implement` / `implement-spec` / `tdd` / `pr` / `handoff` / `prototype` / `wait-what` / `teach` / `wizard` / `wayfinder`（生产型工作流）。`archify`（图表生成）非评审技能；架构评审页已内嵌 Mermaid 图，如需独立可视化图表页可另行生成。

## 评审跨页结论（三页报告的共同指向）

1. **最重单项发现**（Spec 轴）：`settings/router.py` 硬编码 actor，规范要求的角色边界经 HTTP 不可达。
2. **最重结构性发现**（架构 / DEEPENING）：两条平行栈 + 10 份 audit 拷贝 + per-request engine factory；先做候选 1+3。
3. **最重流程发现**（Retro）：前端零 CI，demo/live 漂移正是从这道缺口漏进来的。
