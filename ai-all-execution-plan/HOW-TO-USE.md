# HOW-TO-USE — 用 blueprint 升级本协调套件

> 本文件回答：你手搓的 [PLAN.md](PLAN.md)（共享状态 + 6 会话 + 进度账本）怎么**接上现成的 blueprint skill**，省人力且更稳。
> blueprint 原文见 [vendor/blueprint/SKILL.md](vendor/blueprint/SKILL.md)（英文）/ [SKILL.zh.md](vendor/blueprint/SKILL.zh.md)（中文）。

## 一句话定位

- 你的 **PLAN.md = "共享状态 + 新鲜会话"的协调层**（已经够用）。
- **blueprint = 把"一行目标"变成分步计划**的现成生成器，且比你手搓的 PLAN.md **更强**：自动并行检测、模型分级、对抗审查 gate、mutation 协议。
- 两者**不冲突**：PLAN.md 保留做"账本"，blueprint 生成/替换"计划"部分。

## 怎么接（3 条路径，按你的情况选）

### 路径 1 — 手动按 blueprint 跑（纯 pi/Codex，无需装 ECC agent）
blueprint 是纯 Markdown、零运行时。你把下面这段喂给 agent，让它"按 blueprint 5 阶段"生成计划：

```
按 ECC blueprint skill 的 5 阶段（Research→Design→Draft→Review→Register）
为 Nexa 的 30 个开放 issue 生成构建计划。
输入目标：见 PLAN.md 第 1/2 节（依赖 DAG + 6 会话分组）。
输出：一份 plans/nexa-30issues.md，每个 step 自带
  context brief + task list + verification commands + exit criteria + model tier。
遵守 PLAN.md 第 5 节负面清单。critical（#7/#8）step 指派最强模型。
```

它产出的就是 blueprint 的 `plans/*.md`，比你手搓的 PLAN.md 多了：
- 每 step 的 **model tier**（#7/#8 critical → 最强模型；普通 step → 默认）
- **自动并行检测**（无共享文件的 step 自动标 Wave 并行）
- **对抗审查 gate**（强模型子代理按 anti-pattern 目录审你的计划）

### 路径 2 — 用 openspec / matt tickets 先把 30 issue 归成 task graph
你 repo 已有 `openspec/changes/`，matt 有 `to-tickets`/`implement-spec`。
- 先用 **`to-tickets`** 把 30 issue 拆成有 blocking 关系的 tickets（task graph）。
- 再用 **`implement-spec`** 模式跑：**背景 implementer subagent 各自 worktree 并行 + merger subagent 合回 + 上下文指针不复制信息**。
- 这条线**直接把你最初纠结的"30 独立会话 vs 长会话"变成机制化的任务图并发**，比手工开会话稳。

### 路径 3 — 进单个 issue 做时套 orch-*
- 缺陷类（#7 自动批准绕门、#8 pod 全权限、#12 env 泄漏、#14 无界 diff…）→ **`orch-fix-defect`**（先写 fail 测试复现，再修到绿）
- 新功能类（#25 ADR 0003 的 worker/reaper/synthesis）→ **`orch-add-feature`**（research→plan→TDD→review→commit，2 个人类 gate）
- 这正好对齐你 AGENTS.md §7（fail-before/fix-after）+ §10（验收门证据齐全才关）。

## 会话中途盯上下文

用 **`context-budget`**（`/context` 或 Codex `/status`）看剩余余量，决定何时 compact 或换会话——这就是你"避免上下文爆炸"的配套监测工具。

## 模型分级（blueprint 比你手搓多做的关键一点）

| step 类型 | 指派 | 例 |
|---|---|---|
| critical 缺陷 / 安全面 | **最强模型** | #7、#8、#12、#14 |
| interface/架构设计 step | 强模型 | #25 的 worker 接口、#3 的 provider-execution 面 |
| 常规实现 | 默认模型 | #16/#17 前端、#27 文档 |
| 纯文档/计数 | 默认即可 | #27 文档对齐 |

## 落地顺序建议（综合）

1. **保留 PLAN.md 当账本**（已有，够用）。
2. **跑路径 1**（blueprint 生成 `plans/nexa-30issues.md`），把模型分级 + 并行检测 + 对抗审查叠上去。
3. **开会话时按蓝图 step 走**：critical 用最强模型 + `orch-fix-defect`；新功能用 `orch-add-feature`。
4. **要并发 30 个时**切 **路径 2**（tickets + implement-spec 背景 subagent），别手工开 30 个会话。
5. **会话中途** `context-budget` 盯余量。
