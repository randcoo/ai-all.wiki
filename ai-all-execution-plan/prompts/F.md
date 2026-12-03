# 会话 F — Epic #6 架构 & 文档（下游，跟随 E2/E3）

> 粘给 Codex 的提示词（从 `### 提示词` 之后整段复制）。
> 建议拆两个子会话：**F1 = #27 文档对齐**（纯文档、低风险、可先做），**F2 = #25 ADR 0003 实现**（大 feature，单独）。

### 提示词 F1（#27 文档对齐，可先做）

```
这是 Nexa（PR 审查平台）项目。先按顺序只读：
1) PLAN（协调文件）→ 会话 F 一节（F1 范围）
2) CONTEXT.md
3) AGENTS.md（重点 §9 文档、§10）
4) 下方【只读清单】（行号证据见 PLAN references/issues-dump.md 的 #27）

【只读清单】
- docs/PRD.md s2/s3（非目标：禁外部 DB / GitHub App / webhook）
  vs  backend/app/modules/github_app/ + docs/adr/0001 + 0003（代码已违反非目标）
- k8s/k8s.yaml、.env.example（缺 DATABASE_URL / NEXA_KEK_* / skill-bundle 变量 → 部署 503）
- README.md:211（测试计数：写 106，实际 189）
- README / RUNBOOK（只描述 SQLite 架构）

【目标】
#27：让文档与代码一致，并让部署不再 503——
补齐 .env.example / k8s.yaml 的 PG/KEK/skill-bundle 变量；修正 README 测试计数；
在 PRD 里把"已被代码违反的非目标"要么改回目标、要么显式标注为待移除。
**纯文档 + env 补齐，不动运行时行为。**

【可写面】
- docs/PRD.md、README.md、docs/ARCHITECTURE.md、RUNBOOK、.env.example、k8s/k8s.yaml（仅 env 补齐）

【验证】
- 检查相对链接有效；测试计数与 `python -m pytest --collect-only` 实际数对齐
- 不引入 SQLite↔PG 运行时切换；不动代码行为

【进度账本】完成后回填 PLAN 第 4 节"会话 F1"行。不要自动关 issue。
```

### 提示词 F2（#25 ADR 0003 实现，大 feature 单独）

```
这是 Nexa（PR 审查平台）项目。先按顺序只读：
1) PLAN（协调文件）→ 会话 F 一节（F2 范围）
2) CONTEXT.md（reviewer pod、task lease、reaper、synthesis 等词）
3) AGENTS.md（重点 §3、§5、§7、§9、§10；PG schema 纪律）
4) 下方【只读清单】（行号证据见 PLAN references/issues-dump.md 的 #25）

【只读清单】
- docs/adr/0003-fixed-reviewer-pods-with-task-leases.md（Status: Accepted，但未实现）
- review_queue_router.py:211（reap 只有手动 HTTP 端点，无自动 reaper）
- db/schema.py:760,794（synthesis 表 + agent_runner.synthesis.enabled 标志无实现）
- 现状：无 reviewer worker、无自动 reaper、无 synthesis、无 k8s 双 pod 清单

【目标】
#25：落实 ADR 0003 —— reviewer worker 循环 + 自动 reaper + synthesis + k8s 双 pod 清单。
claim 用 FOR UPDATE SKIP LOCKED 原子性；lease/reaper 可测。
**保留 SQLite legacy 路径不动，不做 SQLite↔PG 运行时切换。**

【可写面】
- reviewer worker / reaper / synthesis 实现 + k8s 双 pod 清单 + 新 Alembic revision + 测试
- §9：ADR/RUNBOOK 同步

【验证】
- python -m pytest -q 全绿
- PG schema 变更 → 新 Alembic revision + app.db.verify + 约束/角色权限测试
- claim 原子性（FOR UPDATE SKIP LOCKED）+ lease/reaper 测试
- 每个验收门有证据（§10）

【进度账本】完成后回填 PLAN 第 4 节"会话 F2"行。不要自动关 issue。
```
