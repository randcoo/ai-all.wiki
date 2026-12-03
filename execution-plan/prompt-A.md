# 会话 A — Epic #3 Provider Execution（前置）

> 粘给 Codex 的提示词（从 `### 提示词` 之后整段复制）。

### 提示词

```
这是 Nexa（PR 审查平台）项目。先按顺序只读：
1) 本仓库 PLAN（协调文件）→ 会话 A 一节
2) CONTEXT.md（领域词表：provider execution、claim/lease、complete/fail 等词）
3) AGENTS.md（项目宪法，重点 §3/§5/§7/§9/§10）
4) 下方【只读清单】

【只读清单】
- backend/app/modules/agent_runner/provider_execution.py   （esp. 449-455 的 allowlist env）
- backend/app/modules/agent_runner/router.py               （执行相关路由）
- openspec/changes/ 下 provider-execution 相关 change      （未归档的在途 spec）
- docs/adr/ 中与 provider execution 相关的 ADR
- 先跑：git status 与 git diff，看清未提交面

【目标】
把当前工作树里"未提交的 provider-execution 改动"收尾并成稳定面：
补齐执行完成态（claim → provider → complete/fail），让它成为后续
worker/鉴权（E2）可依赖的稳定面。不要引入新外部服务或队列（§3）。

【可写面】（只改这些）
- backend/app/modules/agent_runner/provider_execution.py
- 其执行路由（router.py 相关部分）
- 对应测试 + openspec change

【验证】
- 第一步 git status/diff 确认未提交面，别误提交无关文件
- python -m pytest -q 全绿；新增 fail-before/fix-after
- 若动了 API → 前端 AgentRunnerApi 双客户端同步（§5）
- §9：命令/行为变化 → 同步 README/RUNBOOK/ADR

【进度账本】完成后回填 PLAN 第 4 节"会话 A"行（状态 + 验证证据 + 日期）。
不要自动关 issue。
```
