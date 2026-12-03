# Nexa Code Review（2026-11-29）

> 技能：`code-review` ｜ 双轴并行子代理评审，两轴独立呈现、不合并排序。
> English agent reports are kept verbatim; framing in Chinese.

- **固定点**：`main`（a504516，baseline commit）；diff = `git diff main...HEAD`（三点和，约 40 个 commit，308 文件，+36074/−1398）。
- **范围说明**：评审覆盖已提交的 `main...HEAD`；代理同时核对了工作树。评审时点，review-synthesis 的实现文件（`synthesis_service.py`、`final_findings.py`、`synthesis_router.py` 等）**尚未提交**——见 Spec 轴发现 4。
- **Standards 来源**：`AGENTS.md`（主标准）+ `backend/README.md` + `docs/ARCHITECTURE.md`；仓库无 `CODING_STANDARDS.md` / `CONTRIBUTING.md`（本身即为 meta-finding）。
- **Spec 来源**：`openspec/specs/`（能力规范）+ `openspec/changes/archive/2026-11-29-*`（9 个已归档变更提案）+ `docs/PRD.md`。

---

## Standards

**Standards review — nexa `main...HEAD` (9 feat commits)**

**Meta-finding.** The repo has no `CODING_STANDARDS.md` or `CONTRIBUTING.md`; the only documented standard is `AGENTS.md`, which was itself added in this branch (diff: 206 lines). Its §2 repo map still lists only `agent_runner` as a business module, omitting the three new modules (`github_app`, `settings`, `provider_credentials`) — docs drift against §9's "文档、Schema、API 类型和实际行为一致".

**Documented-standard compliance (checked, no hard violations found):**
- §3.1 no external queue: `backend/requirements.txt` adds only SQLAlchemy/Alembic/psycopg/cryptography; SQLite claims use `BEGIN IMMEDIATE` (`agent_runner/db.py:154` and 7 more sites); PG claim uses `with_for_update(skip_locked=True)` (`review_queue.py:305`); no runtime `create_all`; PG DDL only via Alembic with advisory lock (`db/migrations.py:11`).
- §3.2 human gate: provider findings saved as `raw` (non-publishable), final findings reset to `pending` (`final_findings.py:176,265`); no auto-approve path found.
- §3.3/§5: Qoder pinned to `Read,Grep,Glob` (`provider_execution.py:121-122`), trusted hook injected (`:93-103`); subprocesses have fixed timeouts and minimal env (`:68-90`, `synthesis_service.py:109-119`); settings reject secret-named fields (`settings/validation.py:10-48`); only ciphertext columns stored (`db/schema.py:221-223,287`) with `masked_hint` only in metadata.

**Baseline smells (all judgement calls):**
1. **Duplicated Code** — fingerprint logic re-inlined in `provider_execution.py:335-349` although `finding_fingerprint()` exists (`synthesis_contracts.py:209-216`); same shape, drifting risk.
2. **Duplicated Code** — `main.py:71-126` has ten copy-pasted `@app.exception_handler` blocks, and eight modules each define a near-identical `Exception` subclass with `status/code/problem()` (`github_app/errors.py:4-20`, `provider_credentials/errors.py:4-18`, etc.). One base class + one handler would collapse ~100 lines.
3. **Duplicated Code** — `execute()`'s four failure paths each repeat `queue.fail(...)` + `_audit(...)` + raise (`provider_execution.py:540-597`); likewise identical try/except mapping in `QoderAdapter.run` (`:131-150`) vs `CodexAdapter.run` (`:192-211`).
4. **Repeated Switches / Shotgun Surgery** — provider knowledge (`qoder` vs `codex`) is scattered: `isolation.py:19-24` if/elif env mapping, inline ternary in `service.py:134`, two adapter classes; adding a provider touches 3 modules.
5. **Feature Envy** — `ProviderExecutionService._task` reaches through `self.queue.engine` to query `review_task_attempts` directly (`provider_execution.py:286-295`), bypassing the queue's own methods (cf. §5 "避免跨模块直接访问内部表").
6. **Duplicated Code** — symlink-escape walk implemented twice: `provider_execution.py:250-260` and `synthesis_service.py:102-105`, with different error codes.

---

## Spec

**Spec-axis review: 9 feat commits vs openspec**

**Overall**: the nine features are substantively implemented (queue FIFO/SKIP LOCKED/one-Task invariant, retry budget reset to 3 on human retry, AES-256-GCM envelope with AAD binding and 0700 Temporary Provider Home, raw-body HMAC before any webhook row insert, stale-SHA, delivery dedup, Codex fail-closed 503, ETag/If-Match 428/409 across all registries, verify.py + CI Postgres job). All tasks.md boxes reflect real code except the findings below.

**(a) Missing / partial**

1. **Settings role boundary is fake.** Spec "Authorization and availability boundary" (openspec/specs/platform/settings-registry/spec.md): Member mutating Global → 403. `settings/router.py` hardcodes the actor: every mutation passes literal `"owner"` (lines 74, 98, 131), reads pass `"member"`. Any API-key holder can mutate Global settings; the Member-403 scenario is unreachable via HTTP — `_authorize` in service.py is only exercised by tests calling the service directly. Same pattern weakens the trusted-identity requirement.
2. **Settings snapshots are not immutable.** Spec "Immutable configuration snapshots" — "Settings change after snapshot … existing snapshot remains unchanged". `SettingsService.snapshot()` computes values on request and persists nothing: no snapshot identity, no Review-Job linkage, later changes are instantly visible. tasks.md 3.4 checked despite this.
3. **Startup runs DDL.** Ops spec "Explicit migration execution — Application startup: … does not create or alter tables"; persistence spec "No SQLite import or startup schema mutation". Committed `main.py` lifespan unconditionally calls `init_db()` (agent_runner/db.py:105), which runs `executescript(_SCHEMA)` plus additive ALTERs at every startup.
4. **Synthesis spec has no committed code.** Commit 9ad216c adds openspec/changes/review-synthesis, but `synthesis_service.py`, `final_findings.py`, `synthesis_router.py` are untracked working-tree files; committed api/router.py never wires them.
5. **Pipeline not end-to-end**: webhooks only store PR head SHA; nothing creates PostgreSQL Review Jobs from GitHub events, and no worker consumes the PG queue (only the HTTP claim route) — the live review flow still runs the SQLite path (worker.py/polling.py).

**(b) Scope creep**: minimal. `settings/router.py:39` builds a new SQLAlchemy engine per request — unspecified and a connection-pool leak.

**(c) Implemented but questionable**

1. **Lease loss doesn't stop execution**: heartbeat errors are only checked *after* the provider finishes (provider_execution.py:504-512), so a Provider keeps running after the Reaper requeues the Task; ownership checks prevent corruption but the run is wasted.
2. **Failure classification**: 503 `provider.command_unavailable` is classified permanent (line 546) — defensible as configuration, but contradicts the "transport failures as transient" clause.

---

## 汇总（每轴一行，不跨轴合并）

- **Standards**：1 个 meta-finding（无 CODING_STANDARDS.md + AGENTS.md §2 仓库地图漂移）+ 0 个硬违规 + 6 个 judgement-call smell；最重：10 份复制的 `@app.exception_handler` + 8 个近同错误类（~100 行可收敛），且指纹/符号链接检查已出现双实现漂移。
- **Spec**：5 项缺失/部分实现 + 1 项越界 + 2 项存疑；最重：**Settings 角色边界是假的**——`settings/router.py` 硬编码 actor 为 `"owner"`，规范要求的 Member-403 场景经 HTTP 不可达，任何 API Key 持有者都能改 Global 设置。
