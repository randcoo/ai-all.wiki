# PLAN — Nexa 待办执行协调层

> **用途**："共享状态 + 新鲜会话"策略的协调文件。每个新 Codex 会话开工前**只读**本文件 + `CONTEXT.md` + 本会话标注的"只读清单"，不要重新啃全仓。会话结束时把进展回填本文件"进度账本"。
>
> **数据源**：[issues-dump.md](references/issues-dump.md)（24 个子 issue 完整正文，2026-11-29 只读审计 @ `feat/human-approved-inline-reviews`）。行号均指向该工作树。
>
> **30 个开放 issue** = 6 个 Epic（#1–#6）+ 24 个子 issue（#7–#13、#15–#30）。

---

## 0. 全局规则（每个会话必须遵守）

来自 `AGENTS.md`（项目宪法，**只读**，不要重述其内容给会话，让它自己去读）：

- **§7 测试**：修 bug 必须 `fail-before/fix-after`；禁止为变绿而删/跳/弱化测试。
- **§5 双运行时**：任何新字段/模型/路由/端点 → `app.models` ↔ `frontend/src/modules/agent-runner/types.ts` 同步；SQLite 字段变更必须补全 4 步清单（`_SCHEMA`+`init_db()` 迁移+旧/新 DB 读写回归+API/前端类型）。
- **§6 前端**：高危操作一律居中 `ConfirmDialog`（禁 `window.confirm`）；键盘+aria+错误态；改前端跑 `npm test`+`npm run build`(tsc)+`npm run test:e2e`。
- **§9 文档**：行为/命令/计数变化 → 同步 README/RUNBOOK/ADR/openspec，检查相对链接。
- **§3.3**：Qoder/子进程调用必须 `固定 argv + 超时 + 进程组 kill + 最小 env`，**不得经 Bash**；PR 内容视为不可信。
- **完成标准（§10）**：只有"每个勾选的验收门都有证据"时 issue 才能关。

**每个会话开工提示词模板**（直接粘给 Codex；已实例化版本见 [prompts/](prompts/A.md)）：

```
这是 Nexa（PR 审查平台）项目。先按顺序只读：
1) PLAN.md（本协调文件）
2) CONTEXT.md（领域词表）
3) AGENTS.md（项目宪法）
4) 下方【只读清单】列出的文件
然后实现【目标】。遵守 AGENTS.md §3/§5/§6/§7/§9/§10。
只改【可写面】内的文件，不要碰其它。完成后：跑对应验证命令，
把"进度账本"对应行回填，不要自动关 issue（验收门证据齐全才关）。
```

---

## 1. 依赖 DAG（决定会话顺序与并行度）

```
        [前置·工作树未提交]  provider-execution 改动收尾/提交
                 │
                 ▼
   ┌─────────────┼───────────────────────────────────┐
   │             │                                   │
 E3 #3          E1 #1(含#7 critical)              E4 #4(前端, 独立并行)
 执行完成        人工门&发布                        前端缺陷+控制台
   │             │                                   │
   ▼             ▼                                   │
 E2 #2(含#8 critical)  ← 依赖 E3(worker 鉴权用 provider-execution)
 执行&鉴权安全
   │
   ▼
 E5 #5(平台/运维)   ← 部分依赖 E2 的 env 隔离
 E6 #6(架构/文档)   ← 下游：把 ADR 0001/0003 落到代码，跟随 E2/E3 的改动
```

**并行建议**：
- **Wave 1（并行 3 会话）**：`E3 #3` + `E4 #4` + `E6 #6`（E6 是文档对齐，可独立跑；E3/E4 互不依赖）
- **Wave 2（并行 2 会话）**：`E1 #1` + `E2 #2`（E2 依赖 E3 已落地 provider-execution 的鉴权面）
- **Wave 3**：`E5 #5`（CI 债务 + K8s 备份，依赖前面的安全/env 收敛）

> 两个 critical（#7 自动批准绕门、#8 pod 全权限）**最高优先**，建议 Wave 1 就插队处理，不要等到 Wave 2。

---

## 2. 会话分组（6 个可并行会话）

> 每个分组的**实例化提示词**在 [prompts/](prompts/A.md)；行号证据出处在 [issues-dump.md](references/issues-dump.md)。

### 会话 A — Epic #3「Provider Execution 完成」（前置，先做）
- **目标**：把工作树上"未提交的 provider-execution 改动"收尾、提交，补齐执行完成态（claim→provider→complete/fail），让它成为后续 worker/鉴权可依赖的稳定面。
- **只读清单**：
  - `backend/app/modules/agent_runner/provider_execution.py`（esp. 449-455 的 allowlist env——E2 要对照）
  - `backend/app/modules/agent_runner/router.py`（执行相关路由）
  - `openspec/changes/` 下 provider-execution 相关 change（未归档的在途 spec）
  - `docs/adr/` 中与 provider execution 相关的 ADR
- **可写面**：`provider_execution.py`、其路由、相关测试、对应 openspec change。
- **验证**：`python -m pytest -q` 全绿 + 新增 fail-before/fix-after；若动了 API → 前端 `AgentRunnerApi` 双客户端同步。
- **注意**：这是**在途未提交**改动，会话第一件事是 `git status`/`git diff` 看清未提交面，别误提交无关文件。

### 会话 B — Epic #1「人工门 & 发布」⚠️ 含 CRITICAL #7
- **目标**：堵住自动批准绕过人工门（#7），并把发布/人工批准链路做完整。
- **只读清单**（精确行号）：
  - `backend/app/modules/agent_runner/publication.py`（#7：自动批准未过审 findings 的根因）
  - #7 对应的发布/批准路由（`router.py`）
  - 相关测试 `backend/tests/test_publication.py`（若有）
- **可写面**：`publication.py`、相关路由、对应测试。
- **验证**：`python -m pytest -q` 全绿 + 新增 fail-before/fix-after（自动批准路径必须先红后绿）；§3 安全门（PR 内容不可信、无新外部服务）。
- **优先级**：**最高**。这是产品核心承诺（deliberate human gate）被绕过的 critical。

### 会话 C — Epic #2「执行 & 鉴权安全」⚠️ 含 CRITICAL #8，依赖 E3
- **目标**：#8 pod 全权限+挂宿主路径 → 最小权限；#9/#10 worker 鉴权收紧。
- **只读清单**（精确行号）：
  - `k8s/k8s.yaml`（#8：securityContext 的 SYS_ADMIN / privileged / 宿主路径挂载）
  - `backend/app/modules/agent_runner/provider_execution.py:449-455`（**正确**的 allowlist env 范例，#12 要照它做）
  - worker/鉴权相关路由与 `main.py` 鉴权接线
- **可写面**：`k8s/k8s.yaml`、worker 鉴权相关后端文件、对应测试。
- **验证**：`python -m pytest -q`；k8s 改动 → 文档同步（RUNBOOK）；§3 安全门（无 secret 入 env/log/DB）。
- **依赖**：E3 的 provider-execution 面稳定后再动 worker 鉴权。

### 会话 D — Epic #4「前端」（独立并行）
- **目标**：#15/#16/#17/#18/#26 前端缺陷 + 控制台缺口。#16（轮询竞态/404 残留）和 #17（Approve/Reject 无确认无备注）是缺陷，#18 是类型漂移（`issue_type` 没进 SQLite/UI），#26 是控制台 UI 缺口。
- **只读清单**（精确行号）：
  - `frontend/src/modules/agent-runner/AgentRunnerPage.tsx:59-129`（#16 loaders/poll effect）
  - `frontend/src/shared/api/client.ts`（#16 无 AbortController/无 timeout）
  - `frontend/src/modules/agent-runner/FindingCard.tsx:100-128` + `AgentRunnerPage.tsx:169-188`（#17 approve/reject 无 ConfirmDialog）
  - `db.py:31-34` vs `frontend/src/modules/agent-runner/types.ts:38-65`（#18 缺字段）；`reviews.py:28`+`review_schema.json:32` vs SQLite INSERT `db.py:389-392`（`issue_type` 被丢）；`types.ts:67-85`
  - `frontend/src/modules/`（#26 只有 agent-runner，控制台 9 组 API 无 UI）
- **可写面**：`frontend/src/modules/agent-runner/*`、`frontend/src/shared/api/client.ts`、`types.ts`；**若动 `issue_type` 持久化**，还要碰 SQLite 路径 `db.py` 的 `_SCHEMA`+`init_db()` 迁移（§5 四步）+ 跨运行时 parity 测试。
- **验证**：`npm test`+`npm run build`(tsc)+`npm run test:e2e` 全绿；键盘+aria+错误态；高危操作走居中 ConfirmDialog；#18 的 `issue_type` 必须走 §5 全清单。
- **拆分建议**：#26（控制台 UI）工作量大、可单独一个会话；#16/#17/#18 可合并一个会话（都在 agent-runner 模块内）。

### 会话 E — Epic #5「平台 / 运维」（依赖 E2 的 env 隔离面）
- **目标**：#12（子进程 env 泄漏 DB 凭证）+ #14（PG 无界 diff）+ #19（每请求建 engine）+ #20（审计保留无执行者）+ #24（前端无 CI）+ #28（K8s 备份/监控/PUBLIC_BASE_URL）+ #29（启动恢复/auth/e2e 未测）。
- **只读清单**（精确行号）：
  - #12：`tasks.py:25-32`(qoder env)、`:66-81`(git env)、`:167-184`(read_repo_diff)；`github.py:24-34`(gh env) —— 都从 `os.environ.copy()` 起，只 strip 少数 key；对照 `provider_execution.py:449-455` 的 allowlist。
  - #14：`review_queue_router.py:38`（无长度校验）；`review_queue.py:137-138`、`:186-188`、`:232`（diff 逐任务拷贝+持久化）；对照 `models.py:16`（SQLite 20k cap）。
  - #19：`review_queue_router.py:69`、`model_profile_router.py:36`、`prompt_template_router.py:36`、`skill_bundle_router.py:44`、`provider_execution_router.py:43,51`（每请求 `create_engine`+`LocalKekProvider.from_env`）。
  - #20：`backend/db/bootstrap_roles.sql`；`alembic/versions/0001_baseline.py:146-165,218`；`db/verify.py:87-105`（retention role 存在但无执行者）。
  - #24：`.github/workflows/`（只有 backend.yml）。
  - #28：`k8s/k8s.yaml:118`（PUBLIC_BASE_URL 硬编码 localhost）+ 硬编码 `GITHUB_POLL_REPOSITORIES`。
  - #29：`main.py:33-34`（requeue/recover 无直接测试）；`tests/test_api.py:47-56`（auth 只测 missing-key）；`frontend/e2e/nexa.spec.ts`（单一 demo 路径）；`playwright.config.ts:12`（CHROMIUM_PATH 直传不校验）。
- **可写面**：上述各文件 + 对应测试；#24 新增 `.github/workflows/frontend.yml`；#28 改 `k8s/k8s.yaml`+RUNBOOK；#20 新增 retention runner + Alembic revision。
- **验证**：`python -m pytest -q`；#24 跑 frontend CI 全绿；#20 PG schema 变更 → 新 Alembic revision + `app.db.verify` + 约束/角色权限测试（**禁止 runtime create_all/加法 ALTER**）；env 隔离测试断言 child env 无 `DATABASE_URL`/`API_KEY`/webhook secret。
- **拆分建议**：#12+#14+#19（后端安全/资源收敛）一个会话；#20+#28+#29（运维/CI/测试债务）一个会话；#24 前端 CI 单独。

### 会话 F — Epic #6「架构 & 文档」（下游，跟随 E2/E3）
- **目标**：#25（ADR 0003 已接受但未实现：无 reviewer worker、无自动 reaper、无 synthesis、无 k8s 双 pod 清单）+ #27（PRD 非目标被代码违反；README/RUNBOOK 只描述 SQLite 架构；k8s.yaml/.env.example 缺 DATABASE_URL/NEXA_KEK_* 等，导致部署 503；README 称 106 测试实际 189）。
- **只读清单**（精确行号）：
  - #25：`docs/adr/0003-fixed-reviewer-pods-with-task-leases.md`（Status: Accepted）；`review_queue_router.py:211`（reap 只有手动 HTTP 端点）；`db/schema.py:760,794`（synthesis 表 + `agent_runner.synthesis.enabled` 标志无实现）。
  - #27：`docs/PRD.md` s2/s3（禁外部 DB/GitHub App/webhook）vs `backend/app/modules/github_app/` + ADR 0001/0003；`k8s/k8s.yaml`、`.env.example`（缺 PG/KEK/skill-bundle 变量）；`README.md:211`（测试计数）。
- **可写面**：`docs/PRD.md`、`README.md`、`docs/ARCHITECTURE.md`、`RUNBOOK`、`.env.example`、`k8s/k8s.yaml`（env 补齐）；#25 的 worker/reaper/synthesis 实现 + 双 pod k8s 清单（**保留 SQLite legacy 路径不动**）。
- **验证**：#25 后端 `python -m pytest -q` + 新 Alembic revision + claim 原子性（FOR UPDATE SKIP LOCKED）+ lease/reaper 测试；#27 纯文档 → 检查相对链接 + 计数对齐。
- **注意**：#25 是大 feature（worker 循环+reaper+synthesis+k8s 双 pod），建议单独一个会话；#27 是文档对齐，可先做（纯文档、低风险、能立刻让部署不 503）。

---

## 3. 两个 CRITICAL（插队处理）

| # | 标题 | 根因 | 为什么 critical | 归属 |
|---|------|------|----------------|------|
| **#7** | 自动批准绕过人工门 | `publication.py` 对未过审 findings 自动批准 | 产品核心承诺（deliberate human gate）被静默绕过；误点即改 decision state | 会话 B |
| **#8** | pod 全权限 + 挂宿主路径 | `k8s.yaml` securityContext SYS_ADMIN/privileged + 宿主挂载 | 容器逃逸面 + 宿主文件系统可写；结合 #12 的 env 泄漏 = 凭证直通 | 会话 C |

**建议**：各开一个**窄会话**只修 #7 和 #8（最小改动 + fail-before/fix-after + 安全门），不要和其它 issue 混在一个大会话里——critical 要单独、可审。

---

## 4. 进度账本（会话结束时回填）

| 会话 | Epic | 处理 issue | 状态 | 验证证据 | 回填日期 |
|------|------|-----------|------|----------|---------|
| A | #3 | 前置 provider-execution 收尾 | ⬜ | | |
| B | #1 | #7(⚠) + #11 + #13 | ⬜ | | |
| C | #2 | #8(⚠) + #9 + #10 | ⬜ | | |
| D1 | #4 | #16 + #17 + #18 | ⬜ | | |
| D2 | #4 | #26 控制台 UI | ⬜ | | |
| E1 | #5 | #12 + #14 + #19 | ⬜ | | |
| E2 | #5 | #20 + #28 + #29 | ⬜ | | |
| E3 | #5 | #24 前端 CI | ⬜ | | |
| F1 | #6 | #27 文档对齐 | ⬜ | | |
| F2 | #6 | #25 ADR 0003 实现 | ⬜ | | |

> 状态标记：⬜ 未开始 / 🔵 进行中 / ✅ 验证通过可关 / ⛔ 阻塞（注明原因）。
> 每关一个 issue，把"验证证据"填进对应 issue 的 **Verification log**（issue 正文里已有该节，只有所有勾选验收门都有证据才关）。

---

## 5. 不要做（负面清单）

- 不要重新向会话解释 AGENTS.md 的 §/规则——让它自己读；你在提示词里只给"文件 + 目标 + 边界"。
- 不要让一个会话跨多个 Epic（域上下文会污染）；critical 单独窄会话。
- 不要动 SQLite legacy 路径去"顺手"统一 PG（#25/#26/#27 都显式标注 No SQLite↔PG runtime switch as a side effect）。
- 不要引入新外部服务/队列（AGENTS.md §3 多处 Non-goals）。
- 不要为变绿删/跳/弱化测试（§7）。
- 不要自动关 issue——验收门证据齐全才关（§10）。
