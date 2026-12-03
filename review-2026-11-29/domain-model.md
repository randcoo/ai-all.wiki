# Nexa 领域模型评审（2026-11-29）

> 技能：`domain-modeling` ｜ 对照仓库领域词汇表（`CONTEXT.md`，本仓库的 GLOSSARY 等价物）与代码现实，核对术语矛盾、缺失词、模糊词与 ADR 缺口。
> **仓库零改动**：`CONTEXT.md` 与 ADR 均未被修改；第 5 节给出可直接粘贴的修订建议，待仓库维护者采纳。
> Agent report kept verbatim in English.

---

## Domain-Model Review: CONTEXT.md vs Code

Baseline fact framing everything below: the repo runs **two parallel stacks**. The live runtime is the SQLite stack (`backend/app/modules/agent_runner/db.py`, `worker.py`, `tasks.py`, `publication.py`, `polling.py`, wired in `backend/app/main.py:35-46`, deployed as one Pod in `k8s/k8s.yaml`). The PostgreSQL stack (`backend/app/db/schema.py` + `review_queue.py`, `provider_execution.py`, `synthesis_service.py`, `final_findings.py`, `settings/`, `provider_credentials/`, `github_app/`) is API-only — it has services and HTTP endpoints but no Reviewer process consumes it.

### 1. Term verdict table (significant mismatches only)

| Term | CONTEXT.md (one line) | Code reality | Verdict |
|---|---|---|---|
| Worker | Kubernetes Reviewer process/Pod claiming Review Tasks from PostgreSQL | Live Workers are 1–2 daemon threads inside the FastAPI process claiming SQLite jobs (`worker.py:43-61`, `WORKER_THREADS` cap 2 in `core/config.py:34`); PG `worker_instances` + `/workers/register`/`claim`/`heartbeat` endpoints exist (`review_queue.py:246,289`, `review_queue_router.py:145-163`) but no Reviewer Pod is deployed (`k8s/k8s.yaml` = single `nexa` Deployment) | contradicted (live) / not-yet-implemented (Pod) |
| Review Attempt | One recorded execution attempt of a **Review Job** by a Worker | PG `review_task_attempts` (`schema.py:725`) records attempts of a Review **Task**, not a Job; SQLite keeps only an `attempts` integer (`db.py:244`), no attempt records | contradicted |
| Queue Claim | Atomic assignment of an eligible Review Job **or approved Finding**, creating its Attempt record | PG `claim()` covers Tasks only (`review_queue.py:289`); publication claim exists only on SQLite (`claim_findings_for_publish`, `db.py`) with no attempt table; PG `finding_publication_attempts` (`schema.py:909`) has no writer | contradicted |
| Workspace | Persistent config/membership boundary | Every PG business table carries `workspace_id` (`schema.py:453,627,663,…`); live SQLite stack has zero workspace columns (`db.py:13-88`) — one implicit workspace | aligned (PG) / contradicted (SQLite live) |
| Final Finding | Merged opinion presented for human approval after Synthesis | Implemented in PG, but stored in a table called `findings` (`schema.py:861`, `final_findings.py:44`) — same identifier as the legacy SQLite pre-synthesis `findings` (`db.py:40`) | implemented-but-unnamed |
| Manifest Snapshot | Immutable copy of manifests + resolved variables + adaptation | Built as `prompt_snapshot`/`skill_snapshot` JSON columns (`schema.py:680-684`, assembled in `review_queue.py:200-222` incl. `selected_provider_adaptation`); never named "manifest snapshot" | implemented-but-unnamed |
| Managed Tool Runtime / Tool Installation / User Tool Preference | Managed CLI binary pool, installs, per-user prefs | Tables only (`schema.py:375-433`); no module code reads or writes them | not-yet-implemented |
| CLI Sync Run | Supplemental GitHub CLI synchronization attempt | `github_sync_runs` table (`schema.py:332`) unused; real ingestion is the poller shelling `gh api` (`github.py:59-77`, `polling.py`) with `github_poll_state`/`github_poll_pages` (`schema.py:939-961`) — no glossary term for it | not-yet-implemented |
| Retention Role | DB role allowed to delete expired Audit Events | `AUDIT_RETENTION_DATABASE_URL` declared (`config.py:8`) but referenced nowhere else; Migration Owner / Runtime Role are real (`db/verify.py:87-128`) | not-yet-implemented |
| Worker Profile | Persisted Workspace pool config, *not* a running thread | `worker_profiles` table with `task_concurrency=1` CHECK (`schema.py:567-581`); live runtime sized by unrelated `WORKER_THREADS` env | aligned (PG) / fuzzy |

Aligned (verified): Temporary Provider Home (`isolation.py:10`, used at `provider_execution.py:479`), Credential Envelope as `EncryptedEnvelope` (`crypto.py:11`), Credential Key Registry, Setting/Setting Definition/Effective Setting (`settings/service.py:172-179` returns `effective_value`), Review Plan/Plan Item, Prompt/Skill Bundle manifests with Provider Adaptation validation (`skill_bundles.py:115-121`), Synthesis Run, Conflict Cluster (`synthesis_service.py:417-423`), Synthesis Decision, Finding Source, GitHub Installation/Binding/Service Account Connection/Webhook Delivery (`github_app/service.py`), Feature Flag, Audit Event, Migration Run/Schema Baseline.

### 2. Missing terms (code names absent from CONTEXT.md)

- **KEK / KekProvider** — `LocalKekProvider`, `NEXA_KEK_REF/VERSION/FILE/HEX`, 32-byte key with `0o077` check (`provider_credentials/kek.py:12-43`). The Registry and Envelope are defined; the key itself and its provider abstraction are not. ADR 0001's "master key" is also unmapped.
- **Provider Adapter / adapter map** — `ProviderAdapter` protocol, `QoderAdapter`, `CodexAdapter`, `adapters: dict[str, ProviderAdapter]` (`provider_execution.py:63,106,160,222`). Distinct from glossary "Provider" (the external engine); this is the in-process plugin contract.
- **Task Lease / Worker heartbeat / Reaper** — all named in ADR 0003 and implemented (`lease_expires_at`, `LEASE_SECONDS=60` at `review_queue.py:24`, `heartbeat` at :331, `reap()` at :493), but none is a glossary term.
- **Worker Instance** — the `worker_instances` row (registered Pod identity with heartbeat) is neither the glossary "Worker" nor "Worker Profile".
- **Poller / Poll Run** — the only live GitHub ingestion path has no term (see CLI Sync Run row).
- **ResolvedCredential** — decrypted per-task credential view consumed by `temporary_provider_home`; distinct from Credential Version.

### 3. Fuzzy / overloaded terms

- **job / task / work**: legacy stack has only "jobs" (`/admin/jobs`, `run_review(job_id)`); PG stack splits Review Job → Review Tasks with `review_tasks.job_id`. Same product concept, two identifiers; CONTEXT's "avoid: task" on Review Job fights the PG code.
- **"findings" means three things**: SQLite `findings` (legacy publishable opinions), PG `review_task_findings` (Task Finding), PG `findings` (Final Finding). One identifier, two domain concepts across stacks.
- **"Worker"**: four referents — Pod (glossary), `worker_profiles` config, `worker_instances` registration, `review-worker-N` threads (`worker.py:16`).
- **"Review"**: `review_status` enum is the human-approval state machine (awaiting_review→published), while `run_review`/`/reviews` mean execution — state vs activity share a name.
- **GitHub Connection**: overlaps GitHub Installation, Workspace GitHub Binding, and Service Account Connection; code has no distinct entity — one `github_connection_status` enum is shared by two tables.
- **"snapshot"**: CONTEXT's Manifest Snapshot covers prompt/skill only; `config_snapshot` (model params, provider, tool policy, `review_queue.py:208-212`) and `input_snapshot` (synthesis) are unnamed sibling concepts.

### 4. ADR gaps (three criteria checked: hard to reverse + surprising without context + real trade-off)

1. **Two-parallel-runtimes coexistence (SQLite live + PostgreSQL API-only)** — Hard to reverse: yes (lifespan wiring, k8s deployment, frontend Demo, publication semantics all live on SQLite). Surprising: yes (two queue state machines, `jobs` vs `review_jobs`/`review_tasks`, in one codebase; ADR 0001 said "no runtime switch" but never said both stacks run simultaneously). Real trade-off: yes (shipping Demo value now vs blocking on the Pod migration). **No ADR.**
2. **Hidden-marker idempotency for GitHub comments** — Hard to reverse: yes (existing comment bodies embed `<!-- nexa-agent-runner:finding:{id} -->`; format change breaks dedupe). Surprising: yes (exact-match HTML-comment lookup to fake an idempotency key). Trade-off: yes (GitHub offers no comment idempotency key; DB-first and list-then-match were rejected). It is currently **stranded in Superseded ADR 0002**; ADR 0003 does not carry it forward. **Needs rescuing.**
3. **Encryption envelope / KEK design** — Hard to reverse: yes (AAD binds credential/user/provider/kek_material_id, `crypto.py:20-32`; format_version pins ciphertext layout). Surprising: yes (per-credential random DEK wrapped by a static local KEK — why envelope at all). Trade-off: yes (enables KEK rotation and future external KMS without re-encrypting rows). **No ADR.**
4. **Per-request engine factory** — `create_engine()` per request + `dispose()` in every router dependency (`settings/router.py:35-43`, `provider_credentials/router.py:24-39`, `provider_execution_router.py`, `synthesis_router.py`). Surprising: strongly (engine pooling forfeited; connection handshake per request). Hard to reverse: moderate (all module DI signatures depend on it). Trade-off: yes (isolated, leak-free request scopes vs pooled connections). Borderline — ADR or an explicit convention note.
5. **ADR 0002 supersession is not reflected where it matters**: `docs/ARCHITECTURE.md` documents the threads-inside-API SQLite runtime with zero ADR references, and neither ARCHITECTURE.md nor RUNBOOK mentions the PostgreSQL stack's API-only status — a reader cannot tell which queue design is operative.

### 5. Three highest-impact CONTEXT.md sharpenings (ready to paste)

**Edit 1 — split Worker and add Worker Instance** (replace the Worker entry):

```markdown
**Worker**:
A Kubernetes Reviewer process or Pod that claims Review Tasks from PostgreSQL and executes them one at a time. A Worker is a deployment concept, never a configuration record or a thread: pool configuration is a Worker Profile and one registered running Worker is a Worker Instance.
_Avoid_: Reviewer, agent instance, thread profile, worker thread

**Worker Instance**:
One registered, running Worker identified by Pod name and kept current by heartbeats; it holds at most one claimed Review Task.
_Avoid_: Worker, pod, reviewer session
```

**Edit 2 — re-scope Review Attempt to the Task** (replace the Review Attempt entry):

```markdown
**Review Attempt**:
One recorded execution attempt of a Review Task by a Worker, including its outcome, Error Class, and Worker Instance. A Review Job's execution history is derived from its Tasks' attempts and is never recorded at the Job level.
_Avoid_: Retry, run, worker session, job attempt
```

**Edit 3 — make "Finding" unambiguous** (replace the Final Finding entry):

```markdown
**Final Finding**:
A merged, accepted, rewritten, or new review opinion presented for human approval after Synthesis. In the server model, unqualified "Finding" always means a Final Finding; a Task Finding is its raw per-Task predecessor, retained for lineage, and is never approved or published directly.
_Avoid_: Aggregate finding, published comment, task finding, raw finding
```

---

## 摘要（中文）

- **4 个术语与代码现实矛盾**（Worker、Review Attempt、Queue Claim、Workspace-在-live-栈），2 个「已实现但未命名」（Final Finding 落在 `findings` 表、Manifest Snapshot 落在 `*_snapshot` 列），4 组仅建表未实现，2 个代码概念无词汇（KEK、Provider Adapter）。
- **最危险的一处**：未限定的 "findings" 在两个栈里指两个不同的领域概念——SQLite 的 `findings` 是可发布意见，PG 的 `findings` 是 Synthesis 后的 Final Finding。
- **3 个 ADR 缺口**值得补：双栈并存（当前无任何 ADR 描述它）、GitHub 隐藏 marker 幂等（被卡在已 Superseded 的 ADR 0002 里，无人继承）、加密 envelope/KEK 设计。
- 第 5 节的三条 CONTEXT.md 修订可直接粘贴采纳。
