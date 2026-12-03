# 会话 C — Epic #2 执行 & 鉴权安全（含 CRITICAL #8，依赖 E3）

> 粘给 Codex 的提示词（从 `### 提示词` 之后整段复制）。**critical #8 单独窄会话。**

### 提示词

```
这是 Nexa（PR 审查平台）项目。先按顺序只读：
1) PLAN（协调文件）→ 会话 C 一节 + "两个 CRITICAL"表
2) CONTEXT.md（provider execution、worker lease、auth 等词）
3) AGENTS.md（重点 §3 安全、§7、§9 文档、§10）
4) 下方【只读清单】

【前置】本会话依赖 E3（会话 A）的 provider-execution 面已稳定。
若 A 未完成，先做 A；#8 本身（k8s 权限）可先独立修。

【只读清单】（行号证据见 PLAN references/issues-dump.md 的 #8/#9/#10）
- k8s/k8s.yaml                                            （#8：securityContext 的 SYS_ADMIN / privileged / 宿主路径挂载）
- backend/app/modules/agent_runner/provider_execution.py:449-455   （正确的 allowlist env 范例）
- worker/鉴权相关路由 + backend/main.py（鉴权接线）

【目标】
#8：pod 全权限 + 挂宿主路径 → 收敛到最小权限（去 SYS_ADMIN/privileged、
去掉不必要的宿主路径挂载）。#9/#10：worker 鉴权收紧。

【可写面】（只改这些）
- k8s/k8s.yaml
- worker 鉴权相关后端文件 + 对应测试

【验证】
- python -m pytest -q 全绿；#8 fail-before/fix-after（旧配置可写宿主/提权 vs 新配置不可）
- §3 安全门：无 secret 进 env/log/DB
- §9：k8s 改动 → 同步 RUNBOOK/README
- 不要"顺手"改 SQLite legacy 路径或引入新外部服务

【进度账本】完成后回填 PLAN 第 4 节"会话 C"行。不要自动关 issue。
```
