# 会话 D — Epic #4 前端（独立并行）

> 粘给 Codex 的提示词（从 `### 提示词` 之后整段复制）。
> 建议拆两个子会话：**D1 = #16+#17+#18**（agent-runner 模块内），**D2 = #26 控制台 UI**（工作量大，单独）。

### 提示词 D1（#16 + #17 + #18）

```
这是 Nexa（PR 审查平台）项目。先按顺序只读：
1) PLAN（协调文件）→ 会话 D 一节（D1 范围）
2) CONTEXT.md（finding、issue_type、agent runner 等词）
3) AGENTS.md（重点 §5 双运行时、§6 前端、§7、§10）
4) 下方【只读清单】（行号证据见 PLAN references/issues-dump.md 的 #16/#17/#18）

【只读清单】
- frontend/src/modules/agent-runner/AgentRunnerPage.tsx:59-129   （#16 loaders/poll effect）
- frontend/src/shared/api/client.ts                               （#16 无 AbortController / 无 timeout）
- frontend/src/modules/agent-runner/FindingCard.tsx:100-128
- frontend/src/modules/agent-runner/AgentRunnerPage.tsx:169-188  （#17 approve/reject 无 ConfirmDialog）
- backend/app/db.py:31-34  vs  frontend/src/modules/agent-runner/types.ts:38-65   （#18 缺字段）
- backend/app/modules/agent_runner/reviews.py:28 + review_schema.json:32  vs  db.py:389-392   （#18 issue_type 被丢）
- frontend/src/modules/agent-runner/types.ts:67-85

【目标】
#16：轮询竞态 / 404 残留 → 加 AbortController + 请求竞态守卫 + 404 收敛。
#17：Approve/Reject 走居中 ConfirmDialog + 备注（禁 window.confirm）。
#18：issue_type 类型漂移 → 进 SQLite/UI（走 §5 全清单）。

【可写面】（只改这些）
- frontend/src/modules/agent-runner/*
- frontend/src/shared/api/client.ts
- frontend/src/modules/agent-runner/types.ts
- 仅当 #18 需要持久化 issue_type：backend/app/db.py 的 _SCHEMA + init_db() 迁移（§5 四步）+ 跨运行时 parity 测试

【验证】
- npm test + npm run build(tsc) + npm run test:e2e 全绿
- §6：键盘 + aria + 错误态；高危操作走居中 ConfirmDialog
- #18 的 issue_type 必须走 §5 全清单（_SCHEMA + init_db() 迁移 + 旧/新 DB 读写回归 + API/前端类型）
- 不要动 PG-only 路径或引入 SQLite↔PG 运行时切换

【进度账本】完成后回填 PLAN 第 4 节"会话 D1"行。不要自动关 issue。
```

### 提示词 D2（#26 控制台 UI，单独会话）

```
这是 Nexa（PR 审查平台）项目。先按顺序只读：
1) PLAN（协调文件）→ 会话 D 一节（D2 范围）
2) CONTEXT.md（console、model profile、prompt template、skill bundle、registry 等词）
3) AGENTS.md（重点 §6 前端、§5、§7、§10）
4) 下方【只读清单】（行号证据见 PLAN references/issues-dump.md 的 #26）

【只读清单】
- frontend/src/modules/（当前只有 agent-runner；控制台 9 组 API 无 UI）
- 控制台相关后端路由（model_profile / prompt_template / skill_bundle / registry 等 router）
- frontend 的 api client + 路由配置

【目标】
#26：为控制台补齐 UI（9 组已有 API 的可视化操作面），对齐 §6（ConfirmDialog/键盘/aria/错误态）。

【可写面】
- 新增 frontend/src/modules/console/*（或等价结构）+ 路由接线
- 复用现有 api client；不重写鉴权

【验证】
- npm test + npm run build(tsc) + npm run test:e2e 全绿
- §6 全过；#26 验收门逐条有证据

【进度账本】完成后回填 PLAN 第 4 节"会话 D2"行。不要自动关 issue。
```
