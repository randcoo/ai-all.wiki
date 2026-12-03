# 评审菜单 · Nexa（2026-11-29）

matt 工程技能对 Nexa（PR Review 平台）的全套评审，**仓库零改动、结果只进 wiki**。

## 二级菜单 / Sub-menu

| # | 页面 | 一句话 |
|---|------|--------|
| 1 | [技能总索引 / Skill Index](skill-index) | 已执行/需用户参与/前提缺失 的适用性裁定（**先读这页**） |
| 2 | [架构评审 · 中 / Architecture (ZH)](architecture-zh) | 9 个 deepening 候选（双验证代理 + 逐行证据） |
| 3 | [架构评审 · 英 / Architecture (EN)](architecture-en) | 同上英文版 |
| 4 | [代码评审 / Code Review](code-review) | Standards + Spec 双轴并行（固定点 `main`） |
| 5 | [领域模型 / Domain Model](domain-model) | CONTEXT.md 术语 × 代码现实核对、缺失词、ADR 缺口 |
| 6 | [深化计划 / Deepening Plan](deepening) | 9 候选的依赖分类、seam 判定、测试策略、顺序 |
| 7 | [会话回顾 / Retro](retro) | 7 项环境改进建议，按严重度排序 |

## 跨页结论 / Cross-page takeaways

1. **最重单项**（Spec 轴）：`settings/router.py` 硬编码 actor，角色边界经 HTTP 不可达。
2. **最重结构**（架构/深化）：两条平行栈 + 10 份 audit 拷贝 + per-request engine factory → 先做候选 1+3。
3. **最重流程**（Retro）：前端零 CI，demo/live 漂移正是从这道缺口漏进去的。

> 回到一级菜单：[wiki 首页](../Home)
