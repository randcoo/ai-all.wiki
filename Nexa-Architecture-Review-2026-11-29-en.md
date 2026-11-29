# Nexa Architecture Review (2026-11-29)

> 中文版：[Nexa 架构评审 2026-11-29](Nexa-Architecture-Review-2026-11-29-zh)

**Scope**: the Nexa backend and frontend in `randcoo/ai-all`. Read-only exploration; no repository files were modified. Recent change pressure weighted: review queue, provider execution, prompt/skill/model profile registries, settings, github app, the PostgreSQL baseline, and the in-flight `review-synthesis` change.

**Method and vocabulary**: module (interface + implementation) / interface (everything a caller must know: types, invariants, ordering constraints, error modes) / seam (a place where behaviour can vary without editing callers) / adapter / deep vs shallow (deep = lots of behaviour behind a small interface) / locality (change and bugs concentrate in one place) / leverage (callers get much capability per unit of interface). Domain vocabulary follows the repo's `CONTEXT.md` (Review Job, Review Task, Task Finding, Synthesis Run, Audit Event, etc.). ADRs 0001–0003 are treated as settled decisions; no candidate below conflicts with them.

Legend: solid box = module; dashed = seam; red/⚠ = leakage, drift; dark = deep module.

## Current shape

```mermaid
flowchart TB
    subgraph LEGACY["Legacy SQLite stack (wired in main.py lifespan)"]
        WK[worker.py] --> DB[("db.py · 24 public functions")]
        PL[polling.py] --> DB
        PB[publication.py] --> DB
        RT[router.py] --> DB
        TK[tasks.py] --> DB
    end
    subgraph PG["PostgreSQL stack (reachable only via HTTP)"]
        RQ[ReviewQueueService]
        PE[ProviderExecutionService]
    end
    subgraph REG["Registries (same scaffolding ×3)"]
        MP[model_profiles]
        PT[prompt_templates]
        SB[skill_bundles]
    end
    RF["8 router factories"] -. new engine per request .-> PGDB[("PostgreSQL")]
```

The backend is really "two parallel stacks plus a registry shelf":

1. **Legacy SQLite stack** — fully wired in the `main.py` lifespan; worker / poller / publication / router all import `db.py`'s 24 public functions directly, and `worker.py:27` still claims via `claim_next_job()` (SQLite).
2. **PostgreSQL stack** — `ReviewQueueService` (claim/heartbeat/complete/fail/retry/reap, `FOR UPDATE SKIP LOCKED`) + `ProviderExecutionService`; no in-repo caller exists, claim and reap are reachable only over HTTP.
3. **Three registries** (model profiles / prompt templates / skill bundles) each duplicate the same scaffolding: workspace checks, audit, ETag/if-match, draft→publish→archive.
4. These modules share no interfaces — only tables: all 8 services do raw `select/insert` on `app.db.schema` tables; table ownership is by convention only.

---

## Candidate 1 · Runtime wiring: consolidate 8 per-request factories into one composition module

**Strength**: Strong ｜ **Category**: in-process

**Files**: `review_queue_router.py:65-73`, `provider_execution_router.py:34-75`, `model_profile_router.py:32-40`, `skill_bundle_router.py:39-48`, `prompt_template_router.py:33-41`, `settings/router.py:35-43`, `provider_credentials/router.py:24-40`, `github_app/router.py:59-68`

**Problem** · 8 routers each carry a copy of the same factory: every HTTP request creates and disposes a fresh SQLAlchemy engine, and the knowledge "which runtime am I on" has no home.

**Solution** · Build one engine in the lifespan; a new runtime module exposes `engine() / actor() / one factory per service`; routers only declare `Depends`.

**Before**

```mermaid
flowchart TB
    R1[review_queue_router] --> F1["factory: getenv → create_engine"]
    R2[provider_execution_router] --> F2["factory: getenv → create_engine"]
    R3[settings router] --> F3["factory: getenv → create_engine"]
    R4[github_app router] --> F4["factory: getenv → create_engine"]
    R5["4 more routers"] --> F5["factory: same ×4"]
    F1 -. create/dispose per request .-> PGDB[("PostgreSQL")]
    F2 -.-> PGDB
    F3 -.-> PGDB
    F4 -.-> PGDB
    F5 -.-> PGDB
```

**After**

```mermaid
flowchart TB
    R["8 routers (Depends only)"] --> RT
    subgraph RT["runtime module (deep)"]
        E["interface: engine() · actor() · one factory per service"]
        H["URL validation · pooling · 503 mapping · service graph (KEK / adapters / validators)"]
    end
    RT --> PGDB[("PostgreSQL")]
```

**Wins**

- locality: runtime decisions concentrate in one place
- leverage: one interface reused by 8 routers
- no engine created per request
- tests override a single fixture seam
- review-synthesis services plug straight in

> No runtime switch is introduced; ADR 0001 is untouched — this only centralizes the PostgreSQL runtime that already exists.

---

## Candidate 2 · Missing Reviewer runtime: the Review Task queue has exactly one HTTP caller

**Strength**: Strong ｜ **Category**: ports & adapters

**Files**: `worker.py:22-40` (still claims SQLite), `review_queue.py:289-329, 493-509`, `provider_execution.py:413-433`, `review_queue_router.py:153-211`, `main.py:29-44`, `settings/definitions.py:114-117`

**Problem** · ADR 0003's two fixed Reviewer Pods, 15s heartbeat, and 60s reaper have no in-process implementation anywhere in the repo: the queue's claim/heartbeat/complete/fail has only an HTTP adapter, reap is a manual admin endpoint, and the Settings values `reviewer_replicas / heartbeat_interval_seconds / lease_ttl_seconds` are read by no code while services hardcode `LEASE_SECONDS = 60`.

**Solution** · A reviewer runtime module whose interface is just start/stop (same shape as the legacy `worker.py`), internally chaining claim → execute → fail plus a reaper loop, with intervals read from Settings.

**Before**

```mermaid
flowchart LR
    WP["External Reviewer Pod (not in this repo)"] -->|HTTP + X-Worker-ID| API["API process"]
    API --> RQS["ReviewQueueService.claim / heartbeat / complete / fail"]
    API -->|manual POST /admin/review-queue/reap| REAP["reap"]
    LW["legacy worker.py"] -->|claim_next_job| SQ[("SQLite")]
```

**After**

```mermaid
flowchart TB
    subgraph RR["reviewer runtime (interface: start / stop)"]
        C["claim → execute → heartbeat"]
        RP["reaper_loop: reclaim expired leases on the Settings interval"]
    end
    RR --> RQS[ReviewQueueService]
    RR --> PES[ProviderExecutionService]
    S["Settings: reviewer_replicas · heartbeat_interval_seconds · lease_ttl_seconds"] --> RR
```

**Wins**

- interface: two methods, start / stop
- claim→execute testable in one process
- lease / intervals stop being hardcoded
- implements ADR 0003 instead of routing around it

---

## Candidate 3 · Audit Event: converge 8 hand-written `_audit` copies into one module

**Strength**: Strong ｜ **Category**: in-process

**Files**: `review_queue.py:53-59`, `skill_bundles.py:200-206`, `prompt_templates.py:150-156`, `model_profiles.py:100-106`, `settings/service.py:392-410`, `github_app/service.py:41-47`, `provider_credentials/service.py:90-96`, `provider_execution.py:379-411`

**Problem** · 8 hand-rolled `insert(audit_events)` calls with drifting fields — `auth_method` / `security_class` disagree across services, only settings records before/after, the AGENTS.md §5 redaction requirement has no single enforcement point, and `provider_execution`'s `_audit` even opens its own transaction outside the caller's.

**Solution** · One audit module: semantic args in, redaction and defaults hidden in the implementation (CONTEXT.md already defines Audit Event as a domain term).

**Before**

```mermaid
flowchart TB
    A1["review_queue._audit"] --> AE[("audit_events")]
    A2["skill_bundles._audit"] --> AE
    A3["prompt_templates._audit"] --> AE
    A4["model_profiles._audit"] --> AE
    A5["settings._audit (only one with before/after)"] --> AE
    A6["github_app._audit"] --> AE
    A7["provider_credentials._audit"] --> AE
    A8["provider_execution._audit (own transaction)"] --> AE
```

**After**

```mermaid
flowchart TB
    C1[review_queue] --> AUD
    C2[skill_bundles] --> AUD
    C3[prompt_templates] --> AUD
    C4[model_profiles] --> AUD
    C5[settings] --> AUD
    C6[github_app] --> AUD
    C7[provider_credentials] --> AUD
    C8[provider_execution] --> AUD
    subgraph AUD["platform.audit (deep)"]
        I["record(conn, *, action, target, actor,<br/>security_class, before, after, metadata)"]
        HD["redaction · request_id defaults · field shape"]
    end
    AUD --> AE[("audit_events")]
```

**Wins**

- locality: audit shape changes in one place
- redaction enforced at a single point
- deletes 8 `_audit` copies
- `provider_execution` transactions reined back in

---

## Candidate 4 · Provider runtime: one copy of the security invariants, typed seams

**Strength**: Worth exploring ｜ **Category**: ports & adapters

**Files**: `tasks.py:25-122, 168-184` ↔ `provider_execution.py:68-103, 237-265`, `github.py:24-34`, `provider_execution.py:217-234` (`queue/credentials: Any`), `286-295` (reach-around into the queue), `540-597` (except cascade)

**Problem** · The env scrub list, Qoder hook JSON, symlink-escape check, and subprocess runner — the security invariants of AGENTS.md §3.3 — exist twice, byte-identical today and guaranteed to drift; `provider_execution`, the deepest module in the repo, dilutes its interface with `Any` dependencies and reads `review_task_attempts` through `self.queue.engine`, leaking the queue's aggregate knowledge into a sibling service.

**Solution** · A small provider_runtime module owns the security invariants; `provider_execution`'s dependencies tighten to `TaskQueue` / `CredentialResolver` Protocols with the attempt lookup moved back into `ReviewQueueService`; error classification becomes a code → error_class table instead of a 5-branch except cascade.

**Before**

```mermaid
flowchart LR
    subgraph LG["legacy: tasks.py / github.py"]
        E1["env scrub list ×3 sites"]
        H1["Qoder hook JSON"]
        S1["symlink-escape check"]
        P1["_run_command"]
    end
    subgraph PGS["PostgreSQL: provider_execution.py"]
        E2["env scrub (private copy)"]
        H2["same hook JSON (byte-identical)"]
        S2["_validate_repository"]
        P2["subprocess_runner"]
    end
    LG -. drift risk on both sides .- PGS
```

**After**

```mermaid
flowchart LR
    TK["legacy tasks.py"] --> PRT
    subgraph PRT["provider_runtime (deep)"]
        CORE["subprocess_runner · env scrub · hook settings · repo validation"]
    end
    PE["provider_execution (interface: execute)"] --> PRT
    PE -->|"TaskQueue Protocol"| Q["ReviewQueueService (attempt lookup moves back)"]
    PE -->|"CredentialResolver Protocol"| CR["CredentialService"]
```

**Wins**

- one implementation of the security invariants
- `Any` → Protocol, smaller test fakes
- queue aggregate knowledge stops leaking
- Synthesis, the second caller, reuses it directly

> ⚠ The in-flight review-synthesis change becomes the second caller of provider execution — this seam is about to go from "one adapter = hypothetical seam" to "two callers = real seam". Worth tightening before it lands.

---

## Candidate 5 · review_workflow: move the finding state machine from db.py into a service

**Strength**: Worth exploring ｜ **Category**: in-process

**Files**: `db.py:421-466` (update_finding), `469-505`, `508-563` (publish claims), `613-640` (refresh_job_review_status), `362-418`, `publication.py:95-140`, `router.py:169-259`, `tasks.py:382-387` (enqueue_review, a pure pass-through)

**Problem** · AGENTS.md assigns state transitions to services and transactions to db.py, yet "edit resets to pending and clears translations", "publishing/published is read-only", and the aggregate recompute all live in db.py; its 24 public functions force callers to know column names and hidden rules; `publication.py` is near pass-through and `enqueue_review` is a pure forward (the deletion test says inline it).

**Solution** · A review_workflow service carries the state machine in four named operations (`edit_finding / decide / claim_for_publication / record_publication`); db.py returns to row I/O. The schema already has `findings + finding_publication_attempts` with no PG publication code — this service is its reference shape.

**Before**

```mermaid
flowchart LR
    CALLERS["router.py · publication.py · tasks.py"] --> DB[("db.py: 24 public functions<br/>row I/O + state machine rules + aggregate recompute")]
```

**After**

```mermaid
flowchart TB
    CALLERS["router.py · publication.py"] --> WF
    subgraph WF["review_workflow service (deep)"]
        I["edit_finding · decide<br/>claim_for_publication · record_publication"]
        IMPL["state machine rules · read-only guards · aggregate recompute"]
    end
    WF --> ROWS["db.py = pure row I/O"]
    ROWS --> DB[("SQLite")]
```

**Wins**

- interface: 24 fn → 4 named operations
- state machine rules in one place
- publication stops being a pass-through
- the PG publication service gets a ready shape

---

## Candidate 6 · The Demo adapter is a forked implementation: domain semantics need a single source of truth

**Strength**: Strong ｜ **Category**: local-substitutable

**Files**: `demo.ts:225-262, 343-351, 360-387` ↔ `db.py:421-466, 613-640`, `types.ts:38-65` ↔ `router.py:144-259`, `agent-runner.test.tsx`, `e2e/nexa.spec.ts:3`

**Problem** · demo.ts hand-copies the db.py state machine (`syncJob` ← `refresh_job_review_status`) and has already drifted: live edits clear translations, demo edits don't; demo has no `publishing` transitional status and never fails a publish; the jobs table's new `request_changes_*` fields are missing from the frontend type. All behavioural tests run the demo adapter while live has only three fetch-mocked happy paths — the best-tested path is the polluted one.

**Solution** · Step one: a contract test that replays the same mutation sequence against both the Live and Demo adapters and diffs `ReviewJobDetail` (the `AgentRunnerApi` interface makes this cheap). Step two: make the backend the type source — add `response_model` to admin endpoints → exact OpenAPI → generate `types.ts` with `openapi-typescript`.

**Before**

```mermaid
flowchart LR
    subgraph LIVE["live: db.py"]
        R1["refresh_job_review_status: order failed → partial_failed → published → awaiting_review"]
        T1["edits clear translations ✓"]
        P1["publishing transitional status ✓"]
        F1["request_changes_* fields ✓"]
    end
    subgraph DEMO["demo: demo.ts"]
        R2["syncJob: hand-copied same rule order"]
        T2["translations not cleared ✗ stale translations survive"]
        P2["no publishing transition / never fails ✗"]
        F2["frontend type missing 4 fields ✗"]
    end
    LIVE -. one state machine, two implementations .- DEMO
```

**After**

```mermaid
flowchart TB
    CT["contract test: same mutation sequence against Live and Demo, diff ReviewJobDetail"]
    GEN["response_model → OpenAPI → openapi-typescript generates types.ts"]
    CT --> T1["Demo adapter gets thin"]
    CT --> T2["Live adapter gets thin"]
    GEN --> T3["drift = CI failure, not silent omission"]
```

**Wins**

- the state machine is implemented once
- drift becomes a CI failure
- live error paths get tested for the first time
- deletes the rule copies inside demo

> ✅ Consistent with AGENTS.md §6 "Demo and Live share state logic; avoid two diverging interaction sets" — this lands an existing rule rather than making a new decision.

---

## Candidate 7 · The platform seam: per-module API clients + a single Workspace entry point

**Strength**: Strong ｜ **Category**: ports & adapters

**Files**: `shared/api/client.ts:12-13, 57-121`, `App.tsx:19-27`, `PlatformShell.tsx:11-21, 40-45`, `backend/app/api/router.py:13-22` (9 routers)

**Problem** · The Live/Demo adapter pair is a real seam (two adapters), but the interface is a snapshot of a single module: one `API_PREFIX`, 10 methods; roughly 61 other backend endpoints (settings 8, provider-credentials 5, github-app 8, review-queue 11, model-profiles 7, prompt-templates 10, skill-bundles 11) have zero types, methods, or pages on the frontend. New modules also introduce new URL prefixes and `workspaces/{id}` scoping — the frontend has no workspace concept at all. And "Settings Console UI" is a planned follow-up, so change pressure arrives next.

**Solution** · Keep transport in `shared/api` (`request<T>` is already generic); each module owns its own `api.ts`; workspace enters through a single `WorkspaceContext`; `PlatformShell` maps nav items to lazy-loaded pages via a module registry.

**Before**

```mermaid
flowchart LR
    C["Frontend AgentRunnerApi: 10 methods · 1 API_PREFIX"]
    AR["agent-runner · 10 endpoints"] <--> C
    S["settings · 8"] -. zero coverage .- C
    PC["provider-credentials · 5"] -. zero coverage .- C
    GA["github-app · 8"] -. zero coverage .- C
    RQ["review-queue · 11"] -. zero coverage .- C
    O["model-profiles / prompt-templates / skill-bundles · 28"] -. zero coverage .- C
```

**After**

```mermaid
flowchart LR
    T["shared/api transport: request(T) + per-module prefix/headers"] --> A1["agent-runner/api.ts"]
    T --> A2["settings/api.ts"]
    T --> A3["integrations/api.ts"]
    T --> A4["next module…"]
    WC["WorkspaceContext (single workspace_id entry)"] --> T
```

**Wins**

- leverage: one transport, N clients
- 61 endpoints get a landing place
- workspace enters at a single point
- nav items become a real seam instead of placeholders

---

## Candidate 8 · Decompose AgentRunnerPage: 19 useState inside 696 lines

**Strength**: Worth exploring ｜ **Category**: in-process

**Files**: `AgentRunnerPage.tsx:39-57` (19 useState), `102-135` (6 useEffect incl. two 5s polls), `169-265` (4 mutation flows), `275-696` (~420 lines of JSX)

**Problem** · All orchestration lives in one component — polling cadence, selection persistence, optimistic validation, and 4 mutation flows that each hand-copy the same `setBusy → try/api → setNotice → refreshAll → finally` boilerplate; it can be reused by no next module and tested only by rendering.

**Solution** · Extract `useJobQueue / useWorkerStatus / useAction<T>` (the in-file `ConfirmationAction` is already the seed of this seam) plus `StatsGrid / WorkerPanel / JobsPanel / JobDetail` as props-only components; the page drops to ~150 lines of composition. Follow-up pages like the Settings Console reuse the hooks directly.

**Before**

```mermaid
flowchart TB
    P["AgentRunnerPage.tsx · 696 lines"] --> S1["19 useState · 6 useEffect"]
    P --> S2["2 polls at 5s"]
    P --> S3["4 hand-copied mutation flows"]
    P --> S4["~420 lines of JSX"]
```

**After**

```mermaid
flowchart TB
    PAGE["AgentRunnerPage · ~150 lines of composition"] --> H
    PAGE --> V
    subgraph H["hooks (testable without React)"]
        H1["useJobQueue · useWorkerStatus · useAction(T)"]
    end
    subgraph V["props-only components"]
        V1["StatsGrid · WorkerPanel · JobsPanel · JobDetail"]
    end
```

**Wins**

- polling / actions testable without React
- 4 mutation boilerplates become one
- page shrinks to ~150 lines
- leverage: hooks reused across modules

---

## Candidate 9 · Webhook ingestion: three entrances, two signature verifiers, two idempotency stores

**Strength**: Speculative ｜ **Category**: ports & adapters

**Files**: `router.py:55-122` (legacy webhook + idempotency table), `github_app/service.py:249-345` (github_webhook_events table), `github.py:10-21` ↔ `github_app/security.py` (two signature verifiers), `db.py:689-719` ↔ `schema.py:929-939` (two PR-head tables), `polling.py` (a third path)

**Problem** · GitHub state enters through three paths; signature verification, delivery idempotency, and PR-head tracking each exist twice; event routing rules live inline in the legacy HTTP handler.

**Solution** · One ingestion module whose interface is `accept_delivery(delivery) → disposition`; verification, dedup, staleness, and installation → workspace → repository routing hide behind it.

**Before**

```mermaid
flowchart TB
    GH[GitHub]
    GH --> W1["legacy webhook (inline signature + routing in router.py)"]
    GH --> W2["github_app accept_webhook (separate signature + dedup)"]
    GH --> P["poller (poll_state)"]
    W1 --> I1[("idempotency table")]
    W2 --> I2[("github_webhook_events table")]
    W1 --> S1[("pull_request_state")]
    W2 --> S2[("github_pr_state")]
```

**After**

```mermaid
flowchart TB
    GH[GitHub] --> L1["legacy webhook adapter"]
    GH --> L2["github_app adapter"]
    GH --> L3["poller adapter"]
    L1 --> IN
    L2 --> IN
    L3 --> IN
    subgraph IN["ingestion module (deep)"]
        I["accept_delivery(delivery) → disposition"]
        HD["signature verification · delivery idempotency · staleness · routing"]
    end
    IN --> Q["Review Job enqueued"]
```

**Wins**

- one signature verifier
- one idempotency store
- routing rules leave the HTTP handler
- ingestion testable in isolation

> ⚠ Tension with ADR 0001: legacy SQLite queue data has been ruled out of migration. If the legacy stack has a sunset plan, consolidating first may be wasted motion — decide the legacy stack's fate before touching this.

---

## Top recommendation

**Do Candidate 1 (runtime wiring) first.** The in-flight `review-synthesis` change is about to add a Synthesis service: under the current pattern it would copy a 9th per-request factory (engine + credential snapshot + model profile object graph) and more audit calls. Candidate 1 has the smallest interface (`engine() / actor() / one factory per service`), is an hours-scale change, and pays back across all 8 existing routers and every future module; it is also the missing fixture seam every other candidate needs — PG tests currently override factories one by one or hand-seed 10 tables. **Candidate 3 (audit module) is the natural companion cut; do them together.**

Suggested order: **1 + 3 → 2 → 4 before synthesis lands → 6's contract test can run in parallel at any time.**

## Evidence and verification

- Evidence comes from two read-only exploration agents' line-by-line review; file:line references are noted in each candidate.
- Key claims were independently spot-checked: 8 per-request `create_engine` call sites, 8 audit copies, `worker.py` still claiming SQLite, demo edits not clearing translations.
- ADRs 0001–0003 and the `CONTEXT.md` vocabulary were treated as settled; no candidate conflicts with them.
