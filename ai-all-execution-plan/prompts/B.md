# 会话 B — Epic #1 人工门 & 发布（含 CRITICAL #7）

> 粘给 Codex 的提示词（从 `### 提示词` 之后整段复制）。**critical，单独窄会话，不要和别的 issue 混。**

### 提示词

```
这是 Nexa（PR 审查平台）项目。先按顺序只读：
1) PLAN（协调文件）→ 会话 B 一节 + "两个 CRITICAL"表
2) CONTEXT.md（deliberate human gate、findings、decision state 等词）
3) AGENTS.md（重点 §3 安全、§7 fail-before/fix-after、§10 完成标准）
4) 下方【只读清单】

【只读清单】（行号证据见 PLAN references/issues-dump.md 的 #7/#11/#13）
- backend/app/modules/agent_runner/publication.py        （#7：自动批准未过审 findings 的根因）
- backend/app/modules/agent_runner/router.py             （发布/批准路由）
- backend/tests/test_publication.py（若存在）

【目标】（最高优先）
#7：堵住"自动批准绕过人工门"——未过审 findings 不得被自动批准；
误点不能直接改 decision state。补 #11/#13（同 Epic 的人工门/发布链路缺口）。
这是产品核心承诺（deliberate human gate）被绕过的 critical。

【可写面】（只改这些）
- backend/app/modules/agent_runner/publication.py
- 相关发布/批准路由 + 对应测试

【验证】
- python -m pytest -q 全绿；自动批准路径必须先红后绿（fail-before/fix-after）
- §3 安全门：PR 内容视为不可信；无新外部服务/队列
- 每个勾选验收门都要有证据（§10）才能关 #7

【进度账本】完成后回填 PLAN 第 4 节"会话 B"行。不要自动关 issue（证据齐全才关）。
```
