# Nexa Deepening 计划（DEEPENING 方法）（2026-11-29）

> 技能：`codebase-design` 的 DEEPENING 方法 ｜ 对[架构评审](Nexa-Architecture-Review-2026-11-29-zh)的 9 个候选逐一应用：依赖分类（in-process / local-substitutable / ports & adapters / mock）、seam 纪律（一个 adapter = 假想 seam，两个 = 真 seam；内部 seam vs 外部 seam）、测试策略（replace, don't layer）。
> Agent report kept verbatim in English.

---

## Deepening analysis (all 9 candidates verified against the code)

**Key evidence found:** 10 audit copies, not 8 (`synthesis_service.py:82`, `final_findings.py:52` extra); symlink checks have drifted between `tasks.py` and `provider_execution.py`; `LEASE_SECONDS=60` hardcoded in `review_queue.py:14` duplicates the unread `lease_ttl_seconds` setting; PG tests (`backend/tests/postgresql/conftest.py`) skip without env URLs — real PostgreSQL is the stand-in, no PGLite equivalent.

### 1. Runtime composition module
- **Category:** In-process composition over local-substitutable storage (engine() wraps SQLite-in-tests / PG-in-integration; env/actor config is pure). No new port — it *is* the composition root.
- **Seam verdict:** Zero adapters today; each of the 8 routers re-derives engine+actor (`review_queue_router.py:67-82`). Not a seam at all — a missing factory. Internal seam only; passes trivially since nothing is injected.
- **Test strategy:** No tests become waste (nothing tests composition today). New test: one factory test asserting `engine()/actor()` resolve from config once, reused across all routers.
- **Risk:** Building it before candidate 3–4 means inventing factory signatures twice. Do it as the container others plug into, not a config module.

### 2. Reviewer runtime
- **Category:** Local-substitutable — queue storage is SQLite (unit tests) / real PostgreSQL (`tests/postgresql/test_review_queue.py:126` concurrent-claim test). Stand-in exists but skips without URLs; SQLite ignores `FOR UPDATE`, so the always-on suite under-tests claim atomicity.
- **Seam verdict:** Fails two-adapter test today: claim/heartbeat/reap have only HTTP callers; `worker.py:27` uses legacy SQLite `claim_next_job`. The loop makes the second adapter (in-process caller). Internal seam (storage), external seam (execute→queue contract).
- **Test strategy:** Interface test: drive `run_until_idle()` against SQLite, asserting claim→heartbeat→complete and lease-expiry reaper behaviour. Keep `test_review_queue.py:126` (PG concurrency) — it tests the adapter, not the loop.
- **Risk:** Wiring `heartbeat_interval_seconds`/`lease_ttl_seconds` but leaving `LEASE_SECONDS=60` hardcoded (`review_queue.py:14`) — two sources of truth for lease TTL.

### 3. platform.audit module
- **Category:** In-process — a write helper over a connection the caller already owns. No I/O boundary of its own.
- **Seam verdict:** Not a seam, a library. 10 copies confirmed (the 8 listed plus `synthesis_service.py:82`, `final_findings.py:52`) with real drift: `auth_method` api_key vs system, `security_class` standard vs security, settings writes before/after, `provider_credentials/service.py:91` omits workspace_id. Interface: `record(connection, action, target, actor=, security_class=, before/after=)`.
- **Test strategy:** One interface test asserting column values per actor/security-class; delete per-router audit assertions once they exist. Mechanical, low-risk.
- **Risk:** "Fixing" drift silently rewrites audit history semantics — `security_class` differences may be intentional; confirm per-caller before unifying.

### 4. provider_runtime module + typed seams
- **Category:** Mixed. Provider CLIs = true external (mock adapter: injected `runner`, already two adapters — subprocess prod + fakes in `test_provider_adapters.py`). Queue/credentials = local-substitutable but currently `Any` (`provider_execution.py:214-216`).
- **Seam verdict:** ProviderAdapter passes two-adapter test. Queue/credentials are hypothetical seams with a violation: `_task()` reads `review_task_attempts` via `self.queue.engine` (`:286-295`), crossing into review_queue's storage. Type them as narrow ports: `queue.get_task/heartbeat`, `credentials.resolve(...)`.
- **Test strategy:** Env-scrub/hook-JSON/symlink tests exist twice (`test_tasks.py`, `test_provider_execution_api.py`) — merge into one provider_runtime suite after extraction. Note the two symlink checks have already drifted (`is_relative_to` vs parents-walk).
- **Risk:** Extracting with the `queue.engine` escape intact just relocates the leak; the attempt lookup must become a queue method first.

### 5. review_workflow service
- **Category:** Local-substitutable — SQLite demo runtime is the test stand-in; PG canonical later via same service.
- **Seam verdict:** External seam is the service interface; `db.py`'s 24 public functions are exposed internals. publication.py is already a thin external seam over them. Two real consumers (API router, worker) justify the deep service.
- **Test strategy:** `test_db.py` state-machine tests and `test_publication.py` largely duplicate each other at two shallow layers; replace with service-level tests: edit→pending+translations-cleared, decision guards, publish-claim exclusivity, aggregate recompute. `recover_interrupted_publications` keeps an integration test.
- **Risk:** Deleting `test_db.py` before read-function coverage (list_jobs, get_job_detail) migrates — those are query APIs, not state machine; move them, don't drop them.

### 6. Demo adapter contract
- **Category:** Local-substitutable — demo.ts is the in-memory stand-in for the live HTTP adapter; the port already exists (AgentRunnerApi interface).
- **Seam verdict:** Passes two-adapter test (demo + live `client.ts`). The defect is no shared contract: demo hand-copies db.py's machine and has drifted — `updateFinding`/`decideFinding` (`demo.ts:343-358`) don't clear translations, publish has no `publishing` transition. External seam = API surface; fix by generating types from OpenAPI and replaying a mutation script against both.
- **Test strategy:** `agent-runner.test.tsx` is entirely demo-mode; once the contract test pins demo≡live semantics, keep the UI tests but stop growing them as state-machine coverage.
- **Risk:** Contract test written from demo's current behaviour enshrines the drift — derive expected outcomes from backend Pydantic models, not from demo.ts.

### 7. Per-module frontend clients + WorkspaceContext
- **Category:** Ports & adapters — backend is remote-but-owned; port = module API interface, adapters = fetch client (live) + demo (in-memory). Already two adapters for the 10 covered methods.
- **Seam verdict:** Real seam; the gap is coverage (one `API_PREFIX` in `client.ts:13` vs ~61 unrouted endpoints) and workspace plumbing. Splitting per-module clients multiplies adapters without new seams — justified only as coverage grows.
- **Test strategy:** `api-client.test.ts` tests one client; after split it becomes per-module contract tests. Don't write tests for uncovered endpoints until a module needs them.
- **Risk:** Creating per-module client skeletons for endpoints no UI uses — ports with one adapter and zero callers; extract WorkspaceContext first, add clients on demand.

### 8. AgentRunnerPage decomposition
- **Category:** In-process — pure React state over the existing API port. No new seam.
- **Seam verdict:** Not a seam question; extraction of `useJobQueue`/`useWorkerStatus`/`useAction(T)` creates internal hooks tested through rendering. The external seam (AgentRunnerApi) is unchanged.
- **Test strategy:** `agent-runner.test.tsx` already tests through the UI and should survive intact — that's the point. Waste risk is the opposite direction: don't add unit tests per hook; the rendering tests are the interface tests.
- **Risk:** Mechanical split that keeps the four hand-copied mutation flows duplicated across hooks — the decomposition must consolidate flows, not distribute them.

### 9. Webhook ingestion module
- **Category:** Mixed. GitHub delivery = true external (mock); signature verification + disposition = in-process over local-substitutable idempotency store (`github_webhook_events` table, PG `on_conflict_do_nothing`, `service.py:285-339`).
- **Seam verdict:** Fails two-adapter test as-is: two signature verifiers (`agent_runner/github.py:10` raising vs `github_app/security.py:6` returning bool) and two entry routes (`agent_runner/router.py:55`, github_app router). `accept_delivery(delivery) -> disposition` unifies them; poller is a third producer, same port.
- **Test strategy:** `test_github.py` signature tests and `test_github_app_security.py` overlap — collapse into one verifier suite; delivery tests feed a scripted delivery list, asserting disposition (accepted/duplicate/rejected) + enqueued job.
- **Risk:** Merging verifiers with different failure contracts (raise vs bool) silently changes one route's 4xx behaviour; pin status codes in the interface test before deleting either.

### Sequencing

Dependency categories say candidates 1+3 build together first: both in-process, no ports, and the composition root is where every later module gets its engine — audit's `record(connection, …)` slots into it immediately. Candidate 5 follows (local-substitutable, SQLite stand-in already in every test), because review_workflow's service interface is what candidates 2 and 4's typed queue port must expose. Then 2+4 together: 4 fixes the `queue.engine` escape that 2's in-process loop will otherwise inherit; their shared interface tests run against SQLite. 9 stands alone (true-external mock). 6–8 are frontend and can proceed in parallel, but 6's contract test should wait until 5's backend state machine is the single source of truth. Test-suite investments that must wait: deleting `test_db.py` until 5 lands; trimming `agent-runner.test.tsx` until 6's contract test passes against both adapters; no per-module client tests until 7 has callers.

---

## 摘要（中文）

- **两-adapter 检验的结果**：真 seam——ProviderAdapter（候选 4）、Demo/Live 客户端（候选 6/7）；假想 seam——queue/credentials 的 `Any` 依赖（候选 4，且已被 `self.queue.engine` 逃逸违反）；两个签名验证器、两条入口路由使候选 9 当前也不过关。
- **新证据**：audit 拷贝实际是 **10 份**（synthesis_service 与 final_findings 又各加一份——架构评审后仍在增殖）；两处 symlink 检查已实际漂移（`is_relative_to` vs parents-walk）；`LEASE_SECONDS=60` 与未读的 `lease_ttl_seconds` setting 形成双事实源。
- **测试策略的关键纪律**：先建 interface 测试再删旧测试——`test_db.py` 等 5 落地再删；契约测试的期望值必须来自后端 Pydantic 模型而不是 demo.ts 现状，否则会把漂移固化成规范。
- **顺序**：1+3 → 5 → 2+4 → 9；前端 6-8 可并行，但 6 的契约测试要等 5 落地。
