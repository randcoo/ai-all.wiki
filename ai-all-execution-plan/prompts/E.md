# 会话 E — Epic #5 平台 / 运维（依赖 E2 的 env 隔离面）

> 粘给 Codex 的提示词（从 `### 提示词` 之后整段复制）。
> 建议拆三个子会话：**E1 = #12+#14+#19**（后端安全/资源收敛），**E2 = #20+#28+#29**（运维/测试债务），**E3 = #24 前端 CI**。

### 提示词 E1（#12 + #14 + #19）

```
这是 Nexa（PR 审查平台）项目。先按顺序只读：
1) PLAN（协调文件）→ 会话 E 一节（E1 范围）
2) CONTEXT.md（task、diff、engine、env allowlist 等词）
3) AGENTS.md（重点 §3.3 子进程、§3 安全、§7、§10）
4) 下方【只读清单】（行号证据见 PLAN references/issues-dump.md 的 #12/#14/#19）

【只读清单】
- #12：backend/.../tasks.py:25-32(qoder env)、:66-81(git env)、:167-184(read_repo_diff)；
       github.py:24-34(gh env) —— 都从 os.environ.copy() 起，只 strip 少数 key
- 对照 provider_execution.py:449-455 的 allowlist env（正确做法）
- #14：review_queue_router.py:38（无长度校验）；review_queue.py:137-138,:186-188,:232
       （diff 逐任务拷贝+持久化）；对照 models.py:16（SQLite 20k cap）
- #19：review_queue_router.py:69、model_profile_router.py:36、prompt_template_router.py:36、
       skill_bundle_router.py:44、provider_execution_router.py:43,51（每请求 create_engine + LocalKekProvider.from_env）

【目标】
#12：子进程 env 泄漏 DB 凭证 → 改成 allowlist（child env 不得含 DATABASE_URL/API_KEY/webhook secret）。
#14：PG 无界 diff → 加长度上限 + 持久化收敛（对齐 SQLite 20k cap 的语义）。
#19：每请求建 engine → 收敛为共享/池化 engine（Kek provider 也别每请求 from_env）。

【可写面】
- 上述 tasks.py / github.py / review_queue(_router).py / models.py / 各 *router.py + 对应测试
- §3.3：Qoder/子进程保持 固定 argv + 超时 + 进程组 kill + 最小 env，不得经 Bash

【验证】
- python -m pytest -q 全绿；env 隔离测试断言 child env 无 DATABASE_URL/API_KEY/webhook secret
- #12/#14/#19 各自 fail-before/fix-after
- §3 安全门；不要引入新外部服务

【进度账本】完成后回填 PLAN 第 4 节"会话 E1"行。不要自动关 issue。
```

### 提示词 E2（#20 + #28 + #29）

```
这是 Nexa（PR 审查平台）项目。先按顺序只读：
1) PLAN（协调文件）→ 会话 E 一节（E2 范围）
2) CONTEXT.md（retention、bootstrap role、recovery、e2e 等词）
3) AGENTS.md（重点 §7、§9 文档、§10；PG schema 纪律）
4) 下方【只读清单】（行号证据见 PLAN references/issues-dump.md 的 #20/#28/#29）

【只读清单】
- #20：backend/db/bootstrap_roles.sql；alembic/versions/0001_baseline.py:146-165,218；
       db/verify.py:87-105（retention role 存在但无执行者）
- #28：k8s/k8s.yaml:118（PUBLIC_BASE_URL 硬编码 localhost）+ 硬编码 GITHUB_POLL_REPOSITORIES
- #29：backend/main.py:33-34（requeue/recover 无直接测试）；tests/test_api.py:47-56
       （auth 只测 missing-key）；frontend/e2e/nexa.spec.ts（单一 demo 路径）；
       playwright.config.ts:12（CHROMIUM_PATH 直传不校验）

【目标】
#20：审计保留无执行者 → 加 retention 执行 runner + Alembic revision（PG schema 变更走新 revision + app.db.verify + 约束/角色权限测试；禁止 runtime create_all/加法 ALTER）。
#28：K8s 备份/监控/PUBLIC_BASE_URL → 去硬编码、补齐可配 + 监控/备份接线，同步 RUNBOOK。
#29：启动恢复/auth/e2e 未测 → 补 requeue/recover 测试、auth 路径测试、e2e 覆盖、CHROMIUM_PATH 校验。

【可写面】
- 上述各文件 + 对应测试；Alembic revision；k8s/k8s.yaml + RUNBOOK；.env.example

【验证】
- python -m pytest -q 全绿（#20 PG schema 变更 → 新 Alembic revision + app.db.verify）
- 各 fail-before/fix-after；§9 文档同步；不引入新外部服务

【进度账本】完成后回填 PLAN 第 4 节"会话 E2"行。不要自动关 issue。
```

### 提示词 E3（#24 前端 CI，单独）

```
这是 Nexa（PR 审查平台）项目。先按顺序只读：
1) PLAN（协调文件）→ 会话 E 一节（E3 范围）
2) AGENTS.md（重点 §6 前端验证命令、§7、§10）
3) .github/workflows/（现状：只有 backend.yml）
4) frontend/package.json + frontend/e2e/ + playwright.config.ts

【目标】
#24：前端无 CI → 新增 .github/workflows/frontend.yml（npm test + npm run build/tsc +
npm run test:e2e），对齐 backend.yml 的触发/缓存/上传模式。

【可写面】
- 新增 .github/workflows/frontend.yml
- 如需最小改动 frontend 配置以满足 CI（如 e2e 浏览器安装）可一并

【验证】
- 本地跑 frontend CI 等价命令全绿；PR 触发通过
- 不要弱化/跳过测试（§7）

【进度账本】完成后回填 PLAN 第 4 节"会话 E3"行。不要自动关 issue。
```
