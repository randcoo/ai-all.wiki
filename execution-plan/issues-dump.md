# issues-dump — 24 个子 issue 完整正文（数据源）

> 导出时间：2026-11-29。数据源：GitHub `randcoo/ai-all` 开放 issue #7–#30（24 个子 issue），
> 由 `gh issue view` 只读导出。这是 [PLAN.md](../PLAN.md) 里所有"精确行号证据"的出处。
> Epic 定义（#1–#6）见各会话说明。

---

@@@ISSUE 7 EPIC 1@@@
TITLE: [defect][agent-runner] Publish endpoint auto-approves non-approved findings, bypassing the human gate
LABELS: type/defect, module/agent-runner-sqlite, sev/critical, status/triage
BODY:
## Summary
A single POST to the publish endpoint flips a `pending`, `changes_requested`, or even `rejected` finding to `approved` and publishes it in one call. The two-step human gate declared in AGENTS.md s3.2 collapses into one request with no confirmation, and the SQLite path keeps no audit trail of who approved what.

## Evidence
`backend/app/modules/agent_runner/publication.py:84-85`:
```python
if finding["status"] != "approved":
    finding = set_finding_decision(finding_id, decision="approved")
```
Verified by tracing the publish path `router.py -> publication.approve_and_publish_finding -> db.claim_finding_for_publish`; the claim-level filter at `db.py:515,548` is correct, so the bypass is exclusively the auto-approve line.

## Impact & violated constraint
Any API-key holder can publish rejected findings publicly on GitHub in one request. Violates AGENTS.md s3.2 ("only approved findings may enter publishing"; "no auto-approve or auto-publish switches").

## Fix approach
Return 409 `finding.not_approved` from `approve_and_publish_finding` unless the finding is already `approved`; make the UI/client flow an explicit approve -> publish sequence; add decision audit records on the SQLite path so approvals and publishes are traceable. Rejected alternative: keep auto-approval behind a feature flag - forbidden by AGENTS.md s3.2.

## Acceptance gates
- [x] Root cause fixed - no test skipped, deleted, or weakened to go green (AGENTS.md s7)
- [x] Backend: `python -m pytest -q` fully green, incl. new fail-before/fix-after tests for the reported behavior
- [x] State machine touched -> pending-only save, approved-only publish claim, published/publishing immutability, edit-resets-to-pending tests updated (AGENTS.md s3.2)
- [x] Security review - no secret/API key/token/prompt logged or persisted; PR content treated as untrusted; no new external service (AGENTS.md s3)
- [x] Docs & traces updated wherever behavior, commands, or counts changed (README/RUNBOOK/ADR/openspec); relative links checked (AGENTS.md s9)

## Non-goals
- [x] No auto-approve / auto-publish switch is added (AGENTS.md s3.2)
- [x] No SQLite<->PostgreSQL runtime switch as a side effect
- [x] No new external service or queue is introduced

## References
- Source: read-only audit, 2026-11-29, working tree @ branch `feat/human-approved-inline-reviews` (incl. uncommitted provider-execution changes). Line numbers refer to that tree.

## Verification log
- (filled at close; an issue closes only with every ticked gate evidenced here)


@@@ISSUE 11 EPIC 1@@@
TITLE: [defect][agent-runner] Publish flow is not idempotent - retries create duplicate PR comments
LABELS: type/defect, module/agent-runner-sqlite, sev/high, status/triage
BODY:
## Summary
The publish path posts the inline comment before recording its comment id, and neither the pre-post check nor the retry path looks for an existing `<!-- nexa-agent-runner:finding:{id} -->` marker, so a timeout-after-GitHub-success followed by retry duplicates the public comment.

## Evidence
- `publication.py:36-55` posts without consulting stored `github_comment_id`.
- `github.py:162` renders the marker, but nothing searches for it before posting.
- Retry at `publication.py:143-150` re-posts unconditionally.

## Impact & violated constraint
Duplicate public comments on PRs after transient failures - against the product's user-facing promise and AGENTS.md s7's own "publication format ... idempotency" requirement.

## Fix approach
Before posting, search the PR for the marker (or consult the stored comment id) and adopt/update the existing comment instead of creating a new one; persist `github_comment_id` immediately after the response; make retry reuse it. Cover timeout-after-success with a fake `gh` in tests.

## Acceptance gates
- [x] Root cause fixed - no test skipped, deleted, or weakened to go green (AGENTS.md s7)
- [x] Backend: `python -m pytest -q` fully green, incl. new fail-before/fix-after tests for the reported behavior
- [x] Publication format touched -> marker, truncation-keeps-marker, language, idempotency, no position redundancy tests green (AGENTS.md s7)
- [x] Security review - no secret/API key/token/prompt logged or persisted; PR content treated as untrusted; no new external service (AGENTS.md s3)
- [x] Docs & traces updated wherever behavior, commands, or counts changed (README/RUNBOOK/ADR/openspec); relative links checked (AGENTS.md s9)

## Non-goals
- [x] No auto-approve / auto-publish switch is added (AGENTS.md s3.2)
- [x] No new external service or queue is introduced

## References
- Source: read-only audit, 2026-11-29, working tree @ branch `feat/human-approved-inline-reviews` (incl. uncommitted provider-execution changes). Line numbers refer to that tree.

## Verification log
- (filled at close; an issue closes only with every ticked gate evidenced here)


@@@ISSUE 13 EPIC 1@@@
TITLE: [defect][agent-runner] Unguarded publish-terminal writes and startup recovery can corrupt finding state
LABELS: type/defect, module/agent-runner-sqlite, sev/medium, status/triage
BODY:
## Summary
`mark_finding_published` / `mark_finding_publish_failed` / `retry_failed_findings` perform unconditional UPDATEs without `BEGIN IMMEDIATE` or a status guard, while startup recovery unconditionally requeues all running jobs and flips every publishing finding to failed - a slow pre-restart publisher can overwrite freshly republished state.

## Evidence
- `db.py:566-596` unconditional terminal UPDATEs; `:598-610` failed->approved without the claim; `:255-267` requeue-all-running; `:643-659` publishing->failed with no grace period.

## Impact & violated constraint
Stale `github_comment_id`/url after restart; a genuinely in-flight publish clobbered under `uvicorn --reload`; findings silently reverted. AGENTS.md s3.2 requires published/publishing to be immutable and s7 requires claim atomicity.

## Fix approach
Guard terminal writes with `BEGIN IMMEDIATE` + `WHERE status='publishing'`; route failed->approved through the existing publish claim; give startup recovery a lease/grace period before flipping publishing findings. Add restart-race tests simulating a publisher mid-flight during recovery.

## Acceptance gates
- [x] Root cause fixed - no test skipped, deleted, or weakened to go green (AGENTS.md s7)
- [x] Backend: `python -m pytest -q` fully green, incl. new fail-before/fix-after tests for the reported behavior
- [x] State machine touched -> pending-only save, approved-only publish claim, published/publishing immutability, edit-resets-to-pending tests updated (AGENTS.md s3.2)
- [x] Worker/queue touched -> claim atomicity (BEGIN IMMEDIATE / FOR UPDATE SKIP LOCKED), worker cap, lease/reaper tests green (AGENTS.md s7)

## Non-goals
- [x] No auto-approve / auto-publish switch is added (AGENTS.md s3.2)

## References
- Source: read-only audit, 2026-11-29, working tree @ branch `feat/human-approved-inline-reviews` (incl. uncommitted provider-execution changes). Line numbers refer to that tree.

## Verification log
- (filled at close; an issue closes only with every ticked gate evidenced here)


@@@ISSUE 8 EPIC 2@@@
TITLE: [security][k8s] Review pod runs with SYS_ADMIN and seccompProfile Unconfined
LABELS: type/security, module/k8s, sev/critical, status/triage
BODY:
## Summary
The single review pod that processes untrusted PR content and executes the Qoder CLI runs with capability `SYS_ADMIN` added back and `seccompProfile: Unconfined`, on top of otherwise-correct hardening (drop ALL, non-root, automountServiceAccountToken false).

## Evidence
`k8s/k8s.yaml:94-103`:
```yaml
securityContext:
  capabilities: { drop: [ALL], add: [SYS_ADMIN] }
  seccompProfile: { type: Unconfined }
```
No comment in the manifest; no RUNBOOK/ARCHITECTURE mention of the reason (presumed bubblewrap dependency).

## Impact & violated constraint
The exception cancels the container boundary exactly where untrusted content executes; container-escape consequences are severe. AGENTS.md s3.3 requires trusted, minimized execution of agent subprocesses; an undocumented privileged escape hatch contradicts that posture.

## Fix approach
Prefer unprivileged user namespaces for bubblewrap (kernel >= 5.19 / distro userns enablement) or drop bwrap in favor of the existing trusted `qoder_path_guard` hook; if SYS_ADMIN must remain, document the reason, keep seccomp at RuntimeDefault with a minimal add-list, and record the exception in RUNBOOK. Verify a golden-path review run succeeds in the hardened pod before merging.

## Acceptance gates
- [x] Root cause fixed - no test skipped, deleted, or weakened to go green (AGENTS.md s7)
- [x] Security review - no secret/API key/token/prompt logged or persisted; PR content treated as untrusted; no new external service (AGENTS.md s3)
- [x] Docs & traces updated wherever behavior, commands, or counts changed (README/RUNBOOK/ADR/openspec); relative links checked (AGENTS.md s9)

## Non-goals
- [x] No new external service or queue is introduced

## References
- Source: read-only audit, 2026-11-29, working tree @ branch `feat/human-approved-inline-reviews` (incl. uncommitted provider-execution changes). Line numbers refer to that tree.

## Verification log
- (filled at close; an issue closes only with every ticked gate evidenced here)


@@@ISSUE 9 EPIC 2@@@
TITLE: [security][core-auth] No rate limiting on API-key auth; /docs and /openapi.json unauthenticated; non-ASCII headers cause 500
LABELS: type/security, module/core-auth, sev/high, status/triage
BODY:
## Summary
All `/api/*` routes are guarded by one static API key with no rate limiting, lockout, or backoff; `/docs`, `/redoc`, `/openapi.json` are anonymously accessible in production; and non-ASCII header values crash the constant-time comparison into an unhandled 500.

## Evidence
- `backend/app/core/security.py:11-15` - plain `compare_digest`, no limiter anywhere under `app/` (grep confirms no middleware).
- `backend/app/main.py:53-55` - docs mounted unconditionally.
- TypeError path: `security.py:14`, `agent_runner/github.py:20`, `github_app/security.py:10` pass attacker-controlled `str` into `hmac.compare_digest`, which raises on non-ASCII input -> 500; webhook 500s make GitHub redeliver.

## Impact & violated constraint
Unlimited online guessing against a single shared key; full API enumeration for anonymous attackers; malformed headers become a 500/redelivery loop. Undermines AGENTS.md s3.3 secret handling and the general security boundary of the platform.

## Fix approach
Add in-process middleware rate limiting (token bucket keyed on source IP + key hash; no Redis per AGENTS.md s3.1), gate `/docs`//openapi.json` behind an env flag defaulting off in production, and pre-validate header values at all three compare sites (reject non-ASCII with 401/400 instead of crashing). Add tests: wrong-key, unconfigured-503, non-ASCII-header, limiter engagement.

## Acceptance gates
- [x] Root cause fixed - no test skipped, deleted, or weakened to go green (AGENTS.md s7)
- [x] Backend: `python -m pytest -q` fully green, incl. new fail-before/fix-after tests for the reported behavior
- [x] Security review - no secret/API key/token/prompt logged or persisted; PR content treated as untrusted; no new external service (AGENTS.md s3)
- [x] Docs & traces updated wherever behavior, commands, or counts changed (README/RUNBOOK/ADR/openspec); relative links checked (AGENTS.md s9)

## Non-goals
- [x] No new external service or queue is introduced

## References
- Source: read-only audit, 2026-11-29, working tree @ branch `feat/human-approved-inline-reviews` (incl. uncommitted provider-execution changes). Line numbers refer to that tree.

## Verification log
- (filled at close; an issue closes only with every ticked gate evidenced here)


@@@ISSUE 10 EPIC 2@@@
TITLE: [security][agent-runner] PG queue authorization is caller-asserted: no workspace scoping, unbounded workers
LABELS: type/security, module/agent-runner-pg, sev/high, status/triage
BODY:
## Summary
Every PostgreSQL-path service trusts caller-supplied identity: no workspace membership checks on `workspace_id`, task claim/complete/fail/retry are not scoped by workspace, and worker registration is unlimited. One global API key unlocks all of it.

## Evidence
- `review_queue.py:246-263` register_worker (no cap), `:299-325` claim (no worker_profile/workspace compatibility check), `:384-491` get_task/complete/fail/retry (unscoped).
- Same pattern in `model_profiles.py:74-76`, `prompt_templates.py:146-148`, `skill_bundles.py:196-198`.

## Impact & violated constraint
Any API-key holder can register workers, claim/complete/fail any task, and read/mutate any workspace's data - cross-tenant by design once PostgreSQL becomes canonical, contradicting the multi-workspace schema design (`platform.users`, workspace scoping in schema.py).

## Fix approach
Resolve workspace membership at the API layer (workspace-scoped key or key->workspace mapping), scope every queue/registry query by `workspace_id`, cap workers per profile, and validate `worker_profile_id` compatibility at claim. Fail closed when membership cannot be resolved. Add cross-workspace denial tests.

## Acceptance gates
- [x] Root cause fixed - no test skipped, deleted, or weakened to go green (AGENTS.md s7)
- [x] Backend: `python -m pytest -q` fully green, incl. new fail-before/fix-after tests for the reported behavior
- [x] Worker/queue touched -> claim atomicity (BEGIN IMMEDIATE / FOR UPDATE SKIP LOCKED), worker cap, lease/reaper tests green (AGENTS.md s7)
- [x] Security review - no secret/API key/token/prompt logged or persisted; PR content treated as untrusted; no new external service (AGENTS.md s3)
- [x] Docs & traces updated wherever behavior, commands, or counts changed (README/RUNBOOK/ADR/openspec); relative links checked (AGENTS.md s9)

## Non-goals
- [x] No SQLite<->PostgreSQL runtime switch as a side effect
- [x] No new external service or queue is introduced

## References
- Source: read-only audit, 2026-11-29, working tree @ branch `feat/human-approved-inline-reviews` (incl. uncommitted provider-execution changes). Line numbers refer to that tree.

## Verification log
- (filled at close; an issue closes only with every ticked gate evidenced here)


@@@ISSUE 21 EPIC 3@@@
TITLE: [drift][provider-execution] Raw-finding lineage fields are computed but silently dropped on persistence
LABELS: type/drift, module/provider-execution, sev/high, status/triage
BODY:
## Summary
`_finding_rows` computes `attempt_id` / `provider_code` / `model_id` / `status` for every raw finding, but `complete_with_findings` persists a fixed column subset and the `review_task_findings` table has no such columns - the spec's "source Task lineage" requirement is unmet and the computation is dead code.

## Evidence
- `provider_execution.py:294-341` (rows include lineage keys).
- `review_queue.py` `complete_with_findings` (explicit column list without lineage).
- `db/schema.py:741-760` (table lacks the columns).
- Spec: `openspec/changes/provider-execution/specs/agent-runner/provider-execution/spec.md:52`.

## Impact & violated constraint
Findings cannot be traced to the attempt/provider/model that produced them - breaks synthesis and audit expectations of the in-flight change and violates its own spec delta.

## Fix approach
Add lineage columns to `review_task_findings` via a new Alembic revision (nullable for legacy rows), persist the full row set in `complete_with_findings`, update the PostgreSQL tests to assert lineage round-trips, and keep the SQLite demo path in sync per its own checklist.

## Acceptance gates
- [x] Root cause fixed - no test skipped, deleted, or weakened to go green (AGENTS.md s7)
- [x] Backend: `python -m pytest -q` fully green, incl. new fail-before/fix-after tests for the reported behavior
- [x] PostgreSQL schema changed -> new Alembic revision, empty-DB `upgrade head`, `app.db.verify` passes, constraint/role-permission/immutability tests green; NO runtime `create_all` or additive ALTER (AGENTS.md s5)
- [x] Docs & traces updated wherever behavior, commands, or counts changed (README/RUNBOOK/ADR/openspec); relative links checked (AGENTS.md s9)

## References
- Source: read-only audit, 2026-11-29, working tree @ branch `feat/human-approved-inline-reviews` (incl. uncommitted provider-execution changes). Line numbers refer to that tree.

## Verification log
- (filled at close; an issue closes only with every ticked gate evidenced here)


@@@ISSUE 22 EPIC 3@@@
TITLE: [defect][provider-execution] Failure paths mask original errors, skip audits, and misclassify lease loss
LABELS: type/defect, module/provider-execution, sev/medium, status/triage
BODY:
## Summary
In `execute()`, the except handlers call `queue.fail()`, which itself raises 409 when the task was reaped or re-owned - masking the original `ProviderExecutionError` and skipping the audit event; failures raised inside `_task()`/`get_job()` bypass fail+audit entirely; and `execution.lease_lost` (409) is classified permanent when it is transient.

## Evidence
- `provider_execution.py:504-556` (fail/audit sequencing; `except ReviewQueueError: raise` first), `_task` at `:237-271` (pre-try), classification set at `:510`.
- `review_queue.py` `fail()` raises 409 when task no longer running/owned.

## Impact & violated constraint
Root causes disappear from logs; the audit trail is incomplete (the spec requires auditing success AND failure outcomes); lease-lost tasks lose auto-retry.

## Fix approach
Wrap fail+audit in a best-effort guard that logs the original error class even when fail() rejects; audit early failures (task/credential/model/attempt errors) with sanitized metadata; move lease_lost to the transient class; add failure-path tests including the reaped-task race.

## Acceptance gates
- [x] Root cause fixed - no test skipped, deleted, or weakened to go green (AGENTS.md s7)
- [x] Backend: `python -m pytest -q` fully green, incl. new fail-before/fix-after tests for the reported behavior
- [x] Worker/queue touched -> claim atomicity (BEGIN IMMEDIATE / FOR UPDATE SKIP LOCKED), worker cap, lease/reaper tests green (AGENTS.md s7)
- [x] Security review - no secret/API key/token/prompt logged or persisted; PR content treated as untrusted; no new external service (AGENTS.md s3)

## References
- Source: read-only audit, 2026-11-29, working tree @ branch `feat/human-approved-inline-reviews` (incl. uncommitted provider-execution changes). Line numbers refer to that tree.

## Verification log
- (filled at close; an issue closes only with every ticked gate evidenced here)


@@@ISSUE 23 EPIC 3@@@
TITLE: [defect][provider-execution] Codex profile wiring never validated against a real CLI; provider output unbounded
LABELS: type/defect, module/provider-execution, sev/medium, status/triage
BODY:
## Summary
The Codex adapter writes the trusted profile to `{home}/nexa-review.config.toml`, but the Codex CLI loads profiles from `$CODEX_HOME/config.toml` - and all adapter tests use fake runners, so the real invocation has never been validated. Additionally `StructuredReview.findings` has no item cap and `raw_output` is persisted untruncated.

## Evidence
- `provider_execution.py:143-184` (profile copy + argv); `provider_credentials/isolation.py` (CODEX_HOME=home).
- `reviews.py:46-48` and `review_schema.json` findings array (no maxItems); `review_queue.py` `complete_with_findings` (raw_output untruncated).

## Impact & violated constraint
Codex execution may silently run without the required read-only profile (an AGENTS.md s3.3 safety regression) or always fail closed; a hostile or buggy provider can persist thousands of findings and megabytes of raw output in one call.

## Fix approach
Validate once against the real Codex CLI and document the version; write the profile into `$CODEX_HOME/config.toml` (or pass profile overrides via `-c`); add findings maxItems (e.g. 50) to both JSON schema and Pydantic; truncate raw_output at persistence; add envelope tests for both adapters.

## Acceptance gates
- [x] Root cause fixed - no test skipped, deleted, or weakened to go green (AGENTS.md s7)
- [x] Backend: `python -m pytest -q` fully green, incl. new fail-before/fix-after tests for the reported behavior
- [x] Subprocess touched -> fixed argv, timeout, process-group kill, minimal env, no secrets in env/logs/DB; no Bash for Qoder (AGENTS.md s3.3)
- [x] Security review - no secret/API key/token/prompt logged or persisted; PR content treated as untrusted; no new external service (AGENTS.md s3)

## References
- Source: read-only audit, 2026-11-29, working tree @ branch `feat/human-approved-inline-reviews` (incl. uncommitted provider-execution changes). Line numbers refer to that tree.

## Verification log
- (filled at close; an issue closes only with every ticked gate evidenced here)


@@@ISSUE 30 EPIC 3@@@
TITLE: [defect][provider-execution] X-Worker-ID is an unauthenticated assertion; data/ and frontend/public/ are undecided untracked artifacts
LABELS: type/defect, module/provider-execution, sev/medium, status/triage
BODY:
## Summary
The execute route trusts the `X-Worker-ID` header authenticated only by the shared API key, so any key holder can act as any worker; meanwhile untracked `data/skill-bundles/` and `frontend/public/` (5 prototype HTML files) sit outside .gitignore coverage with no decision to commit or ignore, and `.gitignore` does not cover `.env.local`-style variants.

## Evidence
- `provider_execution_router.py:78-86` (header + require_api_key only).
- `git status` untracked `data/`, `frontend/public/`; root `.gitignore` line 2 covers only `.env`.

## Impact & violated constraint
Worker identity spoofing within the trust boundary (task execution, completion, failure attribution); accidental commit risk for prototype HTML and local skill bundles. AGENTS.md s9 requires clean working trees without accidentally committed artifacts.

## Fix approach
Issue per-worker credentials (or derive worker identity from a worker token registered via register_worker) and verify ownership on execute; decide and either commit or gitignore `data/` and `frontend/public/`; extend .gitignore to `.env.*` variants and Playwright artifact dirs.

## Acceptance gates
- [x] Root cause fixed - no test skipped, deleted, or weakened to go green (AGENTS.md s7)
- [x] Backend: `python -m pytest -q` fully green, incl. new fail-before/fix-after tests for the reported behavior
- [x] Subprocess touched -> fixed argv, timeout, process-group kill, minimal env, no secrets in env/logs/DB; no Bash for Qoder (AGENTS.md s3.3)
- [x] Security review - no secret/API key/token/prompt logged or persisted; PR content treated as untrusted; no new external service (AGENTS.md s3)
- [x] Docs & traces updated wherever behavior, commands, or counts changed (README/RUNBOOK/ADR/openspec); relative links checked (AGENTS.md s9)

## References
- Source: read-only audit, 2026-11-29, working tree @ branch `feat/human-approved-inline-reviews` (incl. uncommitted provider-execution changes). Line numbers refer to that tree.

## Verification log
- (filled at close; an issue closes only with every ticked gate evidenced here)


@@@ISSUE 15 EPIC 4@@@
TITLE: [defect][frontend] ConfirmDialog focuses the destructive action - Enter publishes immediately
LABELS: type/defect, module/frontend, sev/high, status/triage
BODY:
## Summary
The centered ConfirmDialog used for publish / retry / request-changes autofocuses its confirm button, so opening the dialog and pressing Enter fires the irreversible public action immediately.

## Evidence
`frontend/src/shared/components/ConfirmDialog.tsx:29` - `autoFocus` on the confirm button.

## Impact & violated constraint
One accidental Enter posts a public GitHub comment. Violates AGENTS.md s6's requirement that publish / retry / request-changes are deliberate high-risk operations.

## Fix approach
Autofocus Cancel (default-safe); while touching the file, switch to `role="alertdialog"` and wire the description via `aria-describedby`. Add a Vitest asserting the initial focus target for every high-risk dialog.

## Acceptance gates
- [x] Root cause fixed - no test skipped, deleted, or weakened to go green (AGENTS.md s7)
- [x] Frontend touched -> `npm test`, `npm run build` (tsc), `npm run test:e2e` green; keyboard + aria + error states verified; high-risk actions still go through centered ConfirmDialog (AGENTS.md s6)

## Non-goals
- [x] No auto-approve / auto-publish switch is added (AGENTS.md s3.2)

## References
- Source: read-only audit, 2026-11-29, working tree @ branch `feat/human-approved-inline-reviews` (incl. uncommitted provider-execution changes). Line numbers refer to that tree.

## Verification log
- (filled at close; an issue closes only with every ticked gate evidenced here)


@@@ISSUE 16 EPIC 4@@@
TITLE: [defect][frontend] Out-of-order responses and unguarded polling can render stale wrong-job detail
LABELS: type/defect, module/frontend, sev/medium, status/triage
BODY:
## Summary
`loadJobs`/`loadDetail` have no abort/sequence guard, the 5s poll has no in-flight guard, poll failures surface as global error banners (`silent` does not suppress `setError`) and the next poll start erases real errors, and a 404 leaves the previous job's detail rendered.

## Evidence
- `frontend/src/modules/agent-runner/AgentRunnerPage.tsx:59-129` (loaders, poll effect, setError patterns, catch without `setDetail(null)`).
- `frontend/src/shared/api/client.ts` - no AbortController, no timeout.

## Impact & violated constraint
In live mode a slow response can display another job's findings as current; one flaky poll flashes red banners; hung requests spin forever. Violates AGENTS.md s6's error-state and correctness expectations.

## Fix approach
Add a monotonically increasing sequence guard (or per-effect AbortController), skip a poll cycle while one is in flight, surface errors only for user-initiated loads (polls log quietly), clear detail on 404, and add a fetch timeout to the client. Cover with component tests.

## Acceptance gates
- [x] Root cause fixed - no test skipped, deleted, or weakened to go green (AGENTS.md s7)
- [x] Frontend touched -> `npm test`, `npm run build` (tsc), `npm run test:e2e` green; keyboard + aria + error states verified; high-risk actions still go through centered ConfirmDialog (AGENTS.md s6)

## References
- Source: read-only audit, 2026-11-29, working tree @ branch `feat/human-approved-inline-reviews` (incl. uncommitted provider-execution changes). Line numbers refer to that tree.

## Verification log
- (filled at close; an issue closes only with every ticked gate evidenced here)


@@@ISSUE 17 EPIC 4@@@
TITLE: [defect][frontend] Approve/Reject execute immediately without confirmation or note prompt
LABELS: type/defect, module/frontend, sev/medium, status/triage
BODY:
## Summary
Approve and Reject fire `decide()` instantly - the only state-changing moderation actions with no ConfirmDialog and no reviewer-note prompt, in a product whose premise is a deliberate human gate.

## Evidence
`frontend/src/modules/agent-runner/FindingCard.tsx:100-128` -> `AgentRunnerPage.tsx:169-188`.

## Impact & violated constraint
Misclicks mutate decision state silently; inconsistent with every other high-risk action. Violates AGENTS.md s6 (high-risk operations use centered ConfirmDialog, no window.confirm).

## Fix approach
Route approve/reject through the centered ConfirmDialog naming the finding, with an optional reviewer-note field in the same dialog; extend unit tests for both paths and for the note reaching the API.

## Acceptance gates
- [x] Root cause fixed - no test skipped, deleted, or weakened to go green (AGENTS.md s7)
- [x] Frontend touched -> `npm test`, `npm run build` (tsc), `npm run test:e2e` green; keyboard + aria + error states verified; high-risk actions still go through centered ConfirmDialog (AGENTS.md s6)
- [x] API touched -> OpenAPI paths, error codes, auth on new routes; frontend `AgentRunnerApi` updated on BOTH live and demo clients (AGENTS.md s6)

## Non-goals
- [x] No auto-approve / auto-publish switch is added (AGENTS.md s3.2)

## References
- Source: read-only audit, 2026-11-29, working tree @ branch `feat/human-approved-inline-reviews` (incl. uncommitted provider-execution changes). Line numbers refer to that tree.

## Verification log
- (filled at close; an issue closes only with every ticked gate evidenced here)


@@@ISSUE 18 EPIC 4@@@
TITLE: [drift][frontend] Backend finding/job fields missing from frontend types; issue_type never reaches SQLite or the UI
LABELS: type/drift, module/frontend, sev/medium, status/triage
BODY:
## Summary
Backend-serialized `request_changes_review_*` job fields are absent from the frontend `ReviewJob` type (the already-requested state is invisible after reload), and the new `issue_type` exists in reviews.py / review_schema.json but is dropped by the SQLite INSERT and missing from the frontend `Finding` type - the PG and SQLite runtimes diverge on the same schema.

## Evidence
- `db.py:31-34` (fields serialized) vs `frontend/src/modules/agent-runner/types.ts:38-65` (absent).
- `reviews.py:28` + `review_schema.json:32` (issue_type defined) vs SQLite INSERT `db.py:389-392` (column omitted; `_SCHEMA` has no column) vs `types.ts:67-85` (absent).

## Impact & violated constraint
UI cannot show request-changes state after reload; issue_type silently vanishes on the demo/SQLite runtime. Violates the AGENTS.md s5 SQLite field checklist (all four steps skipped) and s6 type-sync rules.

## Fix approach
Persist issue_type through the full SQLite checklist (`_SCHEMA` + `init_db()` backward-compat migration + read/write regression on old & new DBs), add issue_type and the request_changes_review_* fields to frontend types and cards, and add a cross-runtime parity test.

## Acceptance gates
- [x] Root cause fixed - no test skipped, deleted, or weakened to go green (AGENTS.md s7)
- [x] Backend: `python -m pytest -q` fully green, incl. new fail-before/fix-after tests for the reported behavior
- [x] Review schema changed -> `reviews.py` + `review_schema.json` + parser tests updated together (AGENTS.md s5)
- [x] SQLite field changed -> `_SCHEMA` + `init_db()` backward-compat migration + old/new DB read/write regression + API/frontend types synced (AGENTS.md s5)
- [x] Frontend touched -> `npm test`, `npm run build` (tsc), `npm run test:e2e` green; keyboard + aria + error states verified; high-risk actions still go through centered ConfirmDialog (AGENTS.md s6)
- [x] API touched -> OpenAPI paths, error codes, auth on new routes; frontend `AgentRunnerApi` updated on BOTH live and demo clients (AGENTS.md s6)

## References
- Source: read-only audit, 2026-11-29, working tree @ branch `feat/human-approved-inline-reviews` (incl. uncommitted provider-execution changes). Line numbers refer to that tree.

## Verification log
- (filled at close; an issue closes only with every ticked gate evidenced here)


@@@ISSUE 26 EPIC 4@@@
TITLE: [gap][frontend] No console UI for any post-MVP backend surface (9 API groups)
LABELS: type/gap, module/frontend, sev/medium, status/triage
BODY:
## Summary
`frontend/src/modules` contains only `agent-runner`; settings, provider credentials, GitHub App routing, model profiles, prompt templates, skill bundles, review task queue, and provider execution are backend-only with no UI, though approved prototypes exist.

## Evidence
- `frontend/src/modules/` listing (agent-runner only).
- Backend routers under `backend/app/modules/*`; prototypes in `frontend/public/prototype-*.html` and `docs/wayfinder/assets/`.

## Impact & violated constraint
Every new capability requires raw API calls; operators and demos cannot use the console; the demo/live parity promise does not extend to the new surfaces.

## Fix approach
Build modules per the AGENTS.md s8 recipe (module dir + Shell navigation + shared ConfirmDialog/i18n + live & demo clients), starting with the surfaces that unblock operations (model profiles, prompt templates, credentials); wire platform shell nav and keyboard/aria parity.

## Acceptance gates
- [x] Root cause fixed - no test skipped, deleted, or weakened to go green (AGENTS.md s7)
- [x] Frontend touched -> `npm test`, `npm run build` (tsc), `npm run test:e2e` green; keyboard + aria + error states verified; high-risk actions still go through centered ConfirmDialog (AGENTS.md s6)
- [x] API touched -> OpenAPI paths, error codes, auth on new routes; frontend `AgentRunnerApi` updated on BOTH live and demo clients (AGENTS.md s6)
- [x] Docs & traces updated wherever behavior, commands, or counts changed (README/RUNBOOK/ADR/openspec); relative links checked (AGENTS.md s9)

## Non-goals
- [x] No SQLite<->PostgreSQL runtime switch as a side effect
- [x] No new external service or queue is introduced

## References
- Source: read-only audit, 2026-11-29, working tree @ branch `feat/human-approved-inline-reviews` (incl. uncommitted provider-execution changes). Line numbers refer to that tree.

## Verification log
- (filled at close; an issue closes only with every ticked gate evidenced here)


@@@ISSUE 12 EPIC 5@@@
TITLE: [defect][agent-runner] Review-path subprocesses inherit the full parent environment
LABELS: type/defect, module/agent-runner-sqlite, sev/medium, status/triage
BODY:
## Summary
Qoder/git/gh subprocesses on the SQLite path receive a copy of `os.environ` with only a few keys stripped, leaking `DATABASE_URL` and every other secret-bearing variable into children that parse untrusted PR content - violating the minimal-env rule the PostgreSQL path already implements correctly.

## Evidence
- `tasks.py:25-32` `_qoder_environment`, `:66-81` `_git_environment`, `:167-184` `_read_repository_diff`; `github.py:24-34` `_gh_environment` - all start from `os.environ.copy()` and strip.
- Contrast the correct allowlist env at `provider_execution.py:449-455`.

## Impact & violated constraint
One Qoder or vendored-tool vulnerability exfiltrates DB credentials straight from the environment. Violates AGENTS.md s5 "subprocess calls must set timeout, fixed args, and minimal environment variables".

## Fix approach
Replace strip-lists with explicit per-subprocess allowlists (PATH, HOME, LANG/LC_*, plus only the token each child needs; git keeps the extraheader trick). Add env-isolation tests asserting no `DATABASE_URL`/`API_KEY`/webhook secret in any child env.

## Acceptance gates
- [x] Root cause fixed - no test skipped, deleted, or weakened to go green (AGENTS.md s7)
- [x] Backend: `python -m pytest -q` fully green, incl. new fail-before/fix-after tests for the reported behavior
- [x] Subprocess touched -> fixed argv, timeout, process-group kill, minimal env, no secrets in env/logs/DB; no Bash for Qoder (AGENTS.md s3.3)
- [x] Security review - no secret/API key/token/prompt logged or persisted; PR content treated as untrusted; no new external service (AGENTS.md s3)

## References
- Source: read-only audit, 2026-11-29, working tree @ branch `feat/human-approved-inline-reviews` (incl. uncommitted provider-execution changes). Line numbers refer to that tree.

## Verification log
- (filled at close; an issue closes only with every ticked gate evidenced here)


@@@ISSUE 14 EPIC 5@@@
TITLE: [defect][agent-runner] PG path stores unbounded diff and custom_prompt in request snapshots
LABELS: type/defect, module/agent-runner-pg, sev/medium, status/triage
BODY:
## Summary
The PostgreSQL queue accepts arbitrarily large `diff` and `custom_prompt` strings and persists them into `request_snapshot` and every `prompt_snapshot.resolved_variables` - unlike the SQLite path, which caps custom_prompt at 20k chars.

## Evidence
- `review_queue_router.py:38` (no length validation); `review_queue.py:137-138`, `:186-188` (diff copied per task), `:232` (persisted snapshot).
- Contrast `models.py:16` (20,000-char cap on the SQLite path).

## Impact & violated constraint
Trivial DB-bloat DoS by API-key holders; snapshots multiply storage per task. Contradicts the validated-input posture of AGENTS.md s5 (HTTP layer validates params).

## Fix approach
Enforce size caps at the router/service matching the SQLite limits (and a diff cap sized to real PRs), reject oversized payloads with 413/422 problem+json, and add validation tests including boundary values.

## Acceptance gates
- [x] Root cause fixed - no test skipped, deleted, or weakened to go green (AGENTS.md s7)
- [x] Backend: `python -m pytest -q` fully green, incl. new fail-before/fix-after tests for the reported behavior
- [x] Worker/queue touched -> claim atomicity (BEGIN IMMEDIATE / FOR UPDATE SKIP LOCKED), worker cap, lease/reaper tests green (AGENTS.md s7)
- [x] Security review - no secret/API key/token/prompt logged or persisted; PR content treated as untrusted; no new external service (AGENTS.md s3)

## References
- Source: read-only audit, 2026-11-29, working tree @ branch `feat/human-approved-inline-reviews` (incl. uncommitted provider-execution changes). Line numbers refer to that tree.

## Verification log
- (filled at close; an issue closes only with every ticked gate evidenced here)


@@@ISSUE 19 EPIC 5@@@
TITLE: [defect][registries] New SQLAlchemy engine and KEK provider constructed per request
LABELS: type/defect, module/registries, sev/low, status/triage
BODY:
## Summary
Several PostgreSQL-path routers build a fresh `create_engine` (and `LocalKekProvider.from_env`) inside the request dependency, causing connection churn, re-reading env per request, and bypassing the config module.

## Evidence
`review_queue_router.py:69`, `model_profile_router.py:36`, `prompt_template_router.py:36`, `skill_bundle_router.py:44`, `provider_execution_router.py:43,51`.

## Impact & violated constraint
Connection exhaustion risk under load; config drift between modules; slower requests. AGENTS.md s5 expects HTTP layer to delegate and consistent config usage.

## Fix approach
Construct a shared pooled engine and KEK provider once in lifespan and inject them via dependencies; keep per-request construction only behind an explicit test seam. Add a smoke test asserting engine reuse.

## Acceptance gates
- [x] Root cause fixed - no test skipped, deleted, or weakened to go green (AGENTS.md s7)
- [x] Backend: `python -m pytest -q` fully green, incl. new fail-before/fix-after tests for the reported behavior
- [x] API touched -> OpenAPI paths, error codes, auth on new routes; frontend `AgentRunnerApi` updated on BOTH live and demo clients (AGENTS.md s6)

## Non-goals
- [x] No new external service or queue is introduced

## References
- Source: read-only audit, 2026-11-29, working tree @ branch `feat/human-approved-inline-reviews` (incl. uncommitted provider-execution changes). Line numbers refer to that tree.

## Verification log
- (filled at close; an issue closes only with every ticked gate evidenced here)


@@@ISSUE 20 EPIC 5@@@
TITLE: [gap][db] Audit retention role exists but nothing performs retention deletion
LABELS: type/gap, module/db, sev/medium, status/triage
BODY:
## Summary
The `nexa_audit_retention` role, its grants, the trigger carve-out, and the verifier assertions all exist, but no service or scheduled path in `app/` ever performs retention deletion - audit tables grow unboundedly and the role is dead weight.

## Evidence
- `backend/db/bootstrap_roles.sql`; `alembic/versions/0001_baseline.py:146-165,218`; `db/verify.py:87-105`.
- Grep finds no retention runner anywhere under `backend/app/`.

## Impact & violated constraint
Unbounded audit growth on the canonical store; a declared operational control that does not exist. AGENTS.md s3.1 declares the audit-retention role separation as a real operational requirement, not decoration.

## Fix approach
Implement a retention runner (configurable cutoff, batched DELETE executed under the retention role, advisory-locked, itself auditable) with a documented schedule and an admin trigger; add privilege-boundary and batch-behavior tests per AGENTS.md s7.

## Acceptance gates
- [x] Root cause fixed - no test skipped, deleted, or weakened to go green (AGENTS.md s7)
- [x] Backend: `python -m pytest -q` fully green, incl. new fail-before/fix-after tests for the reported behavior
- [x] PostgreSQL schema changed -> new Alembic revision, empty-DB `upgrade head`, `app.db.verify` passes, constraint/role-permission/immutability tests green; NO runtime `create_all` or additive ALTER (AGENTS.md s5)
- [x] Docs & traces updated wherever behavior, commands, or counts changed (README/RUNBOOK/ADR/openspec); relative links checked (AGENTS.md s9)

## Non-goals
- [x] No new external service or queue is introduced

## References
- Source: read-only audit, 2026-11-29, working tree @ branch `feat/human-approved-inline-reviews` (incl. uncommitted provider-execution changes). Line numbers refer to that tree.

## Verification log
- (filled at close; an issue closes only with every ticked gate evidenced here)


@@@ISSUE 24 EPIC 5@@@
TITLE: [gap][ci] No CI workflow for frontend vitest, build, and Playwright e2e
LABELS: type/gap, module/ci, sev/high, status/triage
BODY:
## Summary
`.github/workflows` contains only `backend.yml`; frontend tests (unit suite, tsc build typecheck, Playwright golden path) never run in CI despite being PRD s17 acceptance criteria.

## Evidence
`ls .github/workflows` -> backend.yml only; `docs/PRD.md` s17; AGENTS.md s7 frontend rows.

## Impact & violated constraint
Frontend regressions (types, a11y, demo parity) merge unchecked; the golden path can rot silently; the project's own completion standard (AGENTS.md s10) is not enforced.

## Fix approach
Add `frontend.yml` running npm ci, `npm test`, `npm run build`, and `npm run test:e2e` on node 22 with Playwright chromium installed (or CHROMIUM_PATH), mirroring backend triggers; skip path filters initially given the small repo.

## Acceptance gates
- [x] Root cause fixed - no test skipped, deleted, or weakened to go green (AGENTS.md s7)
- [x] Frontend touched -> `npm test`, `npm run build` (tsc), `npm run test:e2e` green; keyboard + aria + error states verified; high-risk actions still go through centered ConfirmDialog (AGENTS.md s6)
- [x] Docs & traces updated wherever behavior, commands, or counts changed (README/RUNBOOK/ADR/openspec); relative links checked (AGENTS.md s9)

## References
- Source: read-only audit, 2026-11-29, working tree @ branch `feat/human-approved-inline-reviews` (incl. uncommitted provider-execution changes). Line numbers refer to that tree.

## Verification log
- (filled at close; an issue closes only with every ticked gate evidenced here)


@@@ISSUE 28 EPIC 5@@@
TITLE: [gap][k8s] No backup/restore procedure, no monitoring, PUBLIC_BASE_URL hardcoded to localhost
LABELS: type/gap, module/k8s, sev/medium, status/triage
BODY:
## Summary
The 1Gi SQLite PVC has no backup/restore story beyond one advisory line; there are no metrics or alerts anywhere; k8s.yaml bakes `PUBLIC_BASE_URL=http://localhost:8000` and a hardcoded repository into the deployment.

## Evidence
- `backend/docs/data-model.md:256` (only backup mention).
- No backup/monitoring resources in `k8s/` or docs.
- `k8s/k8s.yaml:118` PUBLIC_BASE_URL; hardcoded `GITHUB_POLL_REPOSITORIES`.

## Impact & violated constraint
Data loss on PVC failure is unrecoverable; incidents are invisible; published status URLs point at localhost in-cluster. AGENTS.md s10 expects operational readiness for shipped deployment surfaces.

## Fix approach
Add a CronJob or documented runbook procedure for SQLite online backup to a separate PVC/object store plus a one-time restore drill; expose basic /metrics counters and monitoring annotations; make PUBLIC_BASE_URL and polled repos configurable with sensible defaults.

## Acceptance gates
- [x] Root cause fixed - no test skipped, deleted, or weakened to go green (AGENTS.md s7)
- [x] Docs & traces updated wherever behavior, commands, or counts changed (README/RUNBOOK/ADR/openspec); relative links checked (AGENTS.md s9)

## Non-goals
- [x] No new external service or queue is introduced

## References
- Source: read-only audit, 2026-11-29, working tree @ branch `feat/human-approved-inline-reviews` (incl. uncommitted provider-execution changes). Line numbers refer to that tree.

## Verification log
- (filled at close; an issue closes only with every ticked gate evidenced here)


@@@ISSUE 29 EPIC 5@@@
TITLE: [gap][ci] Startup recovery, auth failure modes, and live-mode e2e are untested
LABELS: type/gap, module/ci, sev/medium, status/triage
BODY:
## Summary
`requeue_running_jobs` and `recover_interrupted_publications` have no direct tests (every suite mocks them); auth tests cover only the missing-key case (not wrong-key, unconfigured-503, non-ASCII-500); e2e covers one demo happy path with no live-mode flow, and CHROMIUM_PATH is passed through unvalidated.

## Evidence
- `main.py:33-34` vs mocked calls in `tests/test_api.py:20-21` and five other files.
- `tests/test_api.py:47-56` (auth coverage).
- `frontend/e2e/nexa.spec.ts` (single demo test); `playwright.config.ts:12` (CHROMIUM_PATH passthrough).

## Impact & violated constraint
The restart races flagged elsewhere cannot regress-test; auth regressions are invisible; golden-path coverage is demo-only. AGENTS.md s7 requires worker/recovery paths to be tested.

## Fix approach
Add direct recovery tests (running->queued, publishing->failed with grace), parametrized auth failure tests, one live-mode e2e against a fixture backend, and fail-fast validation of CHROMIUM_PATH in the Playwright config.

## Acceptance gates
- [x] Root cause fixed - no test skipped, deleted, or weakened to go green (AGENTS.md s7)
- [x] Backend: `python -m pytest -q` fully green, incl. new fail-before/fix-after tests for the reported behavior
- [x] Frontend touched -> `npm test`, `npm run build` (tsc), `npm run test:e2e` green; keyboard + aria + error states verified; high-risk actions still go through centered ConfirmDialog (AGENTS.md s6)

## References
- Source: read-only audit, 2026-11-29, working tree @ branch `feat/human-approved-inline-reviews` (incl. uncommitted provider-execution changes). Line numbers refer to that tree.

## Verification log
- (filled at close; an issue closes only with every ticked gate evidenced here)


@@@ISSUE 25 EPIC 6@@@
TITLE: [gap][agent-runner] ADR 0003 accepted but unimplemented: no reviewer worker, no automatic reaper, no synthesis
LABELS: type/gap, module/agent-runner-pg, sev/high, status/triage
BODY:
## Summary
The PostgreSQL task queue has APIs but nothing consumes it: no reviewer worker process, the 60s reaper exists only as a manual HTTP endpoint, synthesis has tables and a feature flag but no logic, and no k8s manifests exist for the two-pod target.

## Evidence
- `docs/adr/0003-fixed-reviewer-pods-with-task-leases.md` (Status: Accepted).
- `review_queue_router.py:211` (manual reap endpoint only).
- `db/schema.py:760,794` synthesis tables + `agent_runner.synthesis.enabled` flag with no implementation (grep).
- No PG-queue consumer exists anywhere under `app/`.

## Impact & violated constraint
The accepted target architecture is unreachable; PG queue data accumulates unprocessed unless external tooling drives the API. AGENTS.md s3.1 declares the two-pod/lease target as the intended canonical runtime.

## Fix approach
Implement the reviewer worker loop (claim -> provider execution -> complete/fail with heartbeats), a background reaper in lifespan or a sidecar, synthesis aggregation per the declared contract, and k8s manifests for two fixed pods; keep the legacy SQLite path untouched.

## Acceptance gates
- [x] Root cause fixed - no test skipped, deleted, or weakened to go green (AGENTS.md s7)
- [x] Backend: `python -m pytest -q` fully green, incl. new fail-before/fix-after tests for the reported behavior
- [x] PostgreSQL schema changed -> new Alembic revision, empty-DB `upgrade head`, `app.db.verify` passes, constraint/role-permission/immutability tests green; NO runtime `create_all` or additive ALTER (AGENTS.md s5)
- [x] Worker/queue touched -> claim atomicity (BEGIN IMMEDIATE / FOR UPDATE SKIP LOCKED), worker cap, lease/reaper tests green (AGENTS.md s7)
- [x] Docs & traces updated wherever behavior, commands, or counts changed (README/RUNBOOK/ADR/openspec); relative links checked (AGENTS.md s9)

## Non-goals
- [x] No SQLite<->PostgreSQL runtime switch as a side effect
- [x] No new external service or queue is introduced

## References
- Source: read-only audit, 2026-11-29, working tree @ branch `feat/human-approved-inline-reviews` (incl. uncommitted provider-execution changes). Line numbers refer to that tree.

## Verification log
- (filled at close; an issue closes only with every ticked gate evidenced here)


@@@ISSUE 27 EPIC 6@@@
TITLE: [drift][docs] PRD non-goals violated by shipped code; README/RUNBOOK/k8s describe only the SQLite architecture; deployment env vars missing
LABELS: type/drift, module/docs, sev/high, status/triage
BODY:
## Summary
PRD s2/s3 forbid an external database, GitHub App, and webhooks while ADR 0001/0003 are Accepted and the github_app + PostgreSQL modules ship; README/RUNBOOK/ARCHITECTURE document only the SQLite single-pod; k8s.yaml and .env.example omit DATABASE_URL / NEXA_KEK_* / etc., so half the backend 503s in the only documented deployment; README claims 106 backend tests (189 actual) and omits 3 implemented endpoints.

## Evidence
- `docs/PRD.md` s2/s3 vs `backend/app/modules/github_app/` + ADR 0001/0003.
- `k8s/k8s.yaml`, `.env.example` (no PostgreSQL/KEK/skill-bundle vars).
- `README.md:211` test count; README API table vs `agent_runner/router.py`.

## Impact & violated constraint
No document tells an operator which architecture is actually deployable; onboarding follows stale commands; the declared deployment cannot run shipped modules. AGENTS.md s9 requires docs to match the repository.

## Fix approach
Update PRD (mark superseded non-goals with ADR links), rewrite README/ARCHITECTURE/RUNBOOK to present both runtimes and their boundaries, complete .env.example/k8s env, refresh counts and the API table, and link the ADRs from README navigation.

## Acceptance gates
- [x] Root cause fixed - no test skipped, deleted, or weakened to go green (AGENTS.md s7)
- [x] Docs & traces updated wherever behavior, commands, or counts changed (README/RUNBOOK/ADR/openspec); relative links checked (AGENTS.md s9)

## References
- Source: read-only audit, 2026-11-29, working tree @ branch `feat/human-approved-inline-reviews` (incl. uncommitted provider-execution changes). Line numbers refer to that tree.

## Verification log
- (filled at close; an issue closes only with every ticked gate evidenced here)


