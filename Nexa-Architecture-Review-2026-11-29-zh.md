# Nexa 架构评审（2026-11-29）

> English version: [Nexa Architecture Review 2026-11-29](Nexa-Architecture-Review-2026-11-29-en)

**范围**：`randcoo/ai-all` 的 Nexa 后端与前端。只读探索，未改动仓库文件。加权近期变更：review queue、provider execution、prompt/skill/model profile registries、settings、github app、PostgreSQL baseline，以及进行中的 `review-synthesis` 变更。

**方法与词汇**：module（接口 + 实现）/ interface（调用方必须知道的一切：类型、不变式、顺序约束、错误模式）/ seam（不改动调用方即可替换行为的位置）/ adapter / deep vs shallow（deep = 小 interface 背后大量行为）/ locality（变更与缺陷集中一处）/ leverage（调用方以小 interface 换大能力）。领域词汇沿用仓库 `CONTEXT.md`（Review Job、Review Task、Task Finding、Synthesis Run、Audit Event 等）。ADR 0001–0003 视为既定决策，以下候选均不与其冲突。

图例：实线框 = module；虚线 = seam；红色/⚠ = leakage、drift；深色 = deep module。

## 当前形状

```mermaid
flowchart TB
    subgraph LEGACY["Legacy SQLite 栈（main.py lifespan 已接线）"]
        WK[worker.py] --> DB[("db.py · 24 个公开函数")]
        PL[polling.py] --> DB
        PB[publication.py] --> DB
        RT[router.py] --> DB
        TK[tasks.py] --> DB
    end
    subgraph PG["PostgreSQL 栈（仅 HTTP 可达）"]
        RQ[ReviewQueueService]
        PE[ProviderExecutionService]
    end
    subgraph REG["Registries（同一套脚手架 ×3）"]
        MP[model_profiles]
        PT[prompt_templates]
        SB[skill_bundles]
    end
    RF["8 个 router factory"] -. 每个请求新建 engine .-> PGDB[("PostgreSQL")]
```

后端实际是「两条平行栈 + 一个 registry 货架」：

1. **Legacy SQLite 栈**——`main.py` lifespan 已接线；worker / poller / publication / router 全部直连 `db.py` 的 24 个公开函数，`worker.py:27` 仍通过 `claim_next_job()` claim SQLite。
2. **PostgreSQL 栈**——`ReviewQueueService`（claim/heartbeat/complete/fail/retry/reap，`FOR UPDATE SKIP LOCKED`）+ `ProviderExecutionService`；仓库内没有任何进程内 caller，claim 与 reap 只能走 HTTP。
3. **三个 registry**（model profiles / prompt templates / skill bundles）各自复制同一套脚手架：workspace 校验、audit、ETag/if-match、draft→publish→archive。
4. 这些模块之间不共享 interface，只共享表：8 个 service 都直接对 `app.db.schema` 的表做 `select/insert`，表的归属只靠约定。

---

## 候选 1 · 运行时装配：8 个 per-request factory 收进一个 composition module

**强度**：Strong ｜ **类别**：in-process

**涉及文件**：`review_queue_router.py:65-73`、`provider_execution_router.py:34-75`、`model_profile_router.py:32-40`、`skill_bundle_router.py:39-48`、`prompt_template_router.py:33-41`、`settings/router.py:35-43`、`provider_credentials/router.py:24-40`、`github_app/router.py:59-68`

**问题** · 8 个 router 各自复制同一段 factory：每个 HTTP 请求新建并 dispose 一个 SQLAlchemy engine，「当前是哪个 runtime」这条知识无处安放。

**方案** · lifespan 建一个 engine；新 runtime module 暴露 `engine() / actor() / 每服务一个 factory`，router 只写 `Depends`。

**Before**

```mermaid
flowchart TB
    R1[review_queue_router] --> F1["factory: getenv → create_engine"]
    R2[provider_execution_router] --> F2["factory: getenv → create_engine"]
    R3[settings router] --> F3["factory: getenv → create_engine"]
    R4[github_app router] --> F4["factory: getenv → create_engine"]
    R5["其余 4 个 router"] --> F5["factory: 同上 ×4"]
    F1 -. 每请求 create/dispose .-> PGDB[("PostgreSQL")]
    F2 -.-> PGDB
    F3 -.-> PGDB
    F4 -.-> PGDB
    F5 -.-> PGDB
```

**After**

```mermaid
flowchart TB
    R["8 个 router（只写 Depends）"] --> RT
    subgraph RT["runtime module（deep）"]
        E["interface: engine() · actor() · 每服务一个 factory"]
        H["URL 校验 · 连接池 · 503 映射 · 服务对象图（KEK / adapters / validators）"]
    end
    RT --> PGDB[("PostgreSQL")]
```

**收益**

- locality：运行时决策集中一处
- leverage：一个 interface，8 个 router 复用
- 每个请求不再新建 engine
- 测试只需替换一个 fixture seam
- review-synthesis 新服务即插即用

> 不引入 runtime switch，ADR 0001 不受影响；它只是把已存在的 PostgreSQL runtime 集中到一处。

---

## 候选 2 · Reviewer runtime 缺失：Review Task queue 只有一个 HTTP caller

**强度**：Strong ｜ **类别**：ports & adapters

**涉及文件**：`worker.py:22-40`（仍在 claim SQLite）、`review_queue.py:289-329, 493-509`、`provider_execution.py:413-433`、`review_queue_router.py:153-211`、`main.py:29-44`、`settings/definitions.py:114-117`

**问题** · ADR 0003 的两个固定 Reviewer Pod、15s 心跳、60s reaper 在仓库里没有任何进程内实现：queue 的 claim/heartbeat/complete/fail 只有 HTTP 一个 adapter，reap 只是手动 admin 端点；Settings 里的 `reviewer_replicas / heartbeat_interval_seconds / lease_ttl_seconds` 没有代码读取，服务里硬编码 `LEASE_SECONDS = 60`。

**方案** · 一个 reviewer runtime module，interface 只有 start/stop（形状与 legacy `worker.py` 相同），内部串起 claim → execute → fail 与 reaper loop，间隔读 Settings。

**Before**

```mermaid
flowchart LR
    WP["外部 Reviewer Pod（不在本仓库）"] -->|HTTP + X-Worker-ID| API["API 进程"]
    API --> RQS["ReviewQueueService.claim / heartbeat / complete / fail"]
    API -->|手动 POST /admin/review-queue/reap| REAP["reap"]
    LW["legacy worker.py"] -->|claim_next_job| SQ[("SQLite")]
```

**After**

```mermaid
flowchart TB
    subgraph RR["reviewer runtime（interface: start / stop）"]
        C["claim → execute → heartbeat"]
        RP["reaper_loop：按 Settings 间隔回收过期 lease"]
    end
    RR --> RQS[ReviewQueueService]
    RR --> PES[ProviderExecutionService]
    S["Settings：reviewer_replicas · heartbeat_interval_seconds · lease_ttl_seconds"] --> RR
```

**收益**

- interface：start / stop 两个方法
- claim→execute 全链路进程内可测
- lease / 间隔不再硬编码
- 实现而非绕开 ADR 0003

---

## 候选 3 · Audit Event：8 份手写 `_audit` 收敛为一个 module

**强度**：Strong ｜ **类别**：in-process

**涉及文件**：`review_queue.py:53-59`、`skill_bundles.py:200-206`、`prompt_templates.py:150-156`、`model_profiles.py:100-106`、`settings/service.py:392-410`、`github_app/service.py:41-47`、`provider_credentials/service.py:90-96`、`provider_execution.py:379-411`

**问题** · 8 处手写 `insert(audit_events)`，`auth_method` / `security_class` 各说各话，只有 settings 记 before/after；AGENTS.md §5 的脱敏要求没有单点强制点；`provider_execution` 的 `_audit` 还自开事务、游离在 caller 事务之外。

**方案** · 一个 audit module：语义参数进、redaction 与默认值藏在 implementation（CONTEXT.md 已把 Audit Event 定义为领域词）。

**Before**

```mermaid
flowchart TB
    A1["review_queue._audit"] --> AE[("audit_events")]
    A2["skill_bundles._audit"] --> AE
    A3["prompt_templates._audit"] --> AE
    A4["model_profiles._audit"] --> AE
    A5["settings._audit（唯一带 before/after）"] --> AE
    A6["github_app._audit"] --> AE
    A7["provider_credentials._audit"] --> AE
    A8["provider_execution._audit（自开事务）"] --> AE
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
    subgraph AUD["platform.audit（deep）"]
        I["record(conn, *, action, target, actor,<br/>security_class, before, after, metadata)"]
        HD["脱敏 · request_id 默认 · 字段形状"]
    end
    AUD --> AE[("audit_events")]
```

**收益**

- locality：审计形状只改一处
- 脱敏规则单点强制
- 删除 8 份 `_audit` 拷贝
- `provider_execution` 事务归位

---

## 候选 4 · Provider runtime：安全不变式只留一份，seam 类型化

**强度**：Worth exploring ｜ **类别**：ports & adapters

**涉及文件**：`tasks.py:25-122, 168-184` ↔ `provider_execution.py:68-103, 237-265`、`github.py:24-34`、`provider_execution.py:217-234`（`queue/credentials: Any`）、`286-295`（绕过 queue 直查 attempt）、`540-597`（except 级联）

**问题** · env 清洗、Qoder hook JSON、symlink 逃逸检查、subprocess runner 这些 AGENTS.md §3.3 的安全不变式在两个栈各存一份（字节级相同，必然漂移）；`provider_execution` 本是全仓最深的 module，却用 `Any` 依赖稀释了 interface，还通过 `self.queue.engine` 直查 `review_task_attempts`，queue 的聚合知识外泄到兄弟 service。

**方案** · 一个小 provider_runtime module 承载安全不变式；`provider_execution` 依赖收紧为 `TaskQueue` / `CredentialResolver` Protocol，attempt 查询移回 `ReviewQueueService`；错误分类从 5 分支 except 级联变成 code → error_class 表。

**Before**

```mermaid
flowchart LR
    subgraph LG["legacy：tasks.py / github.py"]
        E1["env 清洗清单 ×3 处"]
        H1["Qoder hook JSON"]
        S1["symlink 逃逸检查"]
        P1["_run_command"]
    end
    subgraph PGS["PostgreSQL：provider_execution.py"]
        E2["env 清洗（私有拷贝）"]
        H2["同一份 hook JSON（字节级相同）"]
        S2["_validate_repository"]
        P2["subprocess_runner"]
    end
    LG -. 各自漂移风险 .- PGS
```

**After**

```mermaid
flowchart LR
    TK["legacy tasks.py"] --> PRT
    subgraph PRT["provider_runtime（deep）"]
        CORE["subprocess_runner · env 清洗 · hook 设置 · 仓库校验"]
    end
    PE["provider_execution（interface: execute）"] --> PRT
    PE -->|"TaskQueue Protocol"| Q["ReviewQueueService（attempt 查询移回）"]
    PE -->|"CredentialResolver Protocol"| CR["CredentialService"]
```

**收益**

- 安全不变式单份实现
- `Any` → Protocol，测试 fake 变小
- queue 聚合知识停止外泄
- Synthesis 第二调用方直接复用

> ⚠ 进行中的 review-synthesis 变更将成为 provider 执行的第二个调用方——这个 seam 马上从「一个 adapter = 假想 seam」变成「两个 caller = 真 seam」，值得赶在那之前收紧。

---

## 候选 5 · review_workflow：finding 状态机从 db.py 上移到 service

**强度**：Worth exploring ｜ **类别**：in-process

**涉及文件**：`db.py:421-466`（update_finding）、`469-505`、`508-563`（publish claims）、`613-640`（refresh_job_review_status）、`362-418`、`publication.py:95-140`、`router.py:169-259`、`tasks.py:382-387`（enqueue_review，纯转发）

**问题** · AGENTS.md 规定 service 管状态流转、db.py 管事务，但「编辑即重置 pending + 清翻译」「publishing/published 只读」、聚合重算全住在 db.py，24 个公开函数让 caller 必须懂列名和规则；`publication.py` 接近 pass-through；`enqueue_review` 是纯转发（deletion test 直接删）。

**方案** · review_workflow service 用 4 个具名操作承载状态机（`edit_finding / decide / claim_for_publication / record_publication`）；db.py 退回行 I/O。schema 里 `findings + finding_publication_attempts` 已建好但 PG publication 无代码——这个 service 就是它的参考形状。

**Before**

```mermaid
flowchart LR
    CALLERS["router.py · publication.py · tasks.py"] --> DB[("db.py：24 个公开函数<br/>行 I/O + 状态机规则 + 聚合重算")]
```

**After**

```mermaid
flowchart TB
    CALLERS["router.py · publication.py"] --> WF
    subgraph WF["review_workflow service（deep）"]
        I["edit_finding · decide<br/>claim_for_publication · record_publication"]
        IMPL["状态机规则 · 只读守卫 · 聚合重算"]
    end
    WF --> ROWS["db.py = 纯行 I/O"]
    ROWS --> DB[("SQLite")]
```

**收益**

- interface：24 fn → 4 具名操作
- 状态机规则集中一处
- publication 不再是 pass-through
- PG 发布服务有现成形状

---

## 候选 6 · Demo adapter 是分叉实现：领域语义要有单一来源

**强度**：Strong ｜ **类别**：local-substitutable

**涉及文件**：`demo.ts:225-262, 343-351, 360-387` ↔ `db.py:421-466, 613-640`、`types.ts:38-65` ↔ `router.py:144-259`、`agent-runner.test.tsx`、`e2e/nexa.spec.ts:3`

**问题** · demo.ts 手写复刻 db.py 的状态机（`syncJob` ← `refresh_job_review_status`），且已有实际漂移：live 编辑清空 translations、demo 不清；demo 没有 publishing 过渡态、不会发布失败；jobs 表新增的 `request_changes_*` 字段前端类型缺失。行为测试全部跑 demo，live 只有 3 条 fetch mock happy path——被测得最勤的恰恰是被污染的那条路径。

**方案** · 第一步用 contract test 把同一 mutation 序列同时打到 Live 与 Demo 两个 adapter，diff `ReviewJobDetail`（`AgentRunnerApi` interface 已让这一步很便宜）；第二步让后端成为类型来源：admin 端点补 `response_model` → OpenAPI 精确 → `openapi-typescript` 生成 `types.ts`。

**Before**

```mermaid
flowchart LR
    subgraph LIVE["live：db.py"]
        R1["refresh_job_review_status：规则序 failed → partial_failed → published → awaiting_review"]
        T1["编辑清空 translations ✓"]
        P1["publishing 过渡态 ✓"]
        F1["request_changes_* 字段 ✓"]
    end
    subgraph DEMO["demo：demo.ts"]
        R2["syncJob：手写复刻同一规则序"]
        T2["翻译不清 ✗ 陈旧翻译存活"]
        P2["无 publishing 过渡 / 不会失败 ✗"]
        F2["前端类型缺 4 个字段 ✗"]
    end
    LIVE -. 一条状态机两份实现 .- DEMO
```

**After**

```mermaid
flowchart TB
    CT["contract test：同一 mutation 序列同时打 Live 与 Demo，diff ReviewJobDetail"]
    GEN["response_model → OpenAPI → openapi-typescript 生成 types.ts"]
    CT --> T1["Demo adapter 变薄"]
    CT --> T2["Live adapter 变薄"]
    GEN --> T3["漂移 = CI 失败，而非沉默遗漏"]
```

**收益**

- 状态机只实现一次
- 漂移变成 CI 失败
- live 错误路径首次被测
- 删除 demo 里的规则拷贝

> ✅ 与 AGENTS.md §6「Demo 与 Live 共用状态逻辑，避免两套交互分叉」方向一致——这是把既定规则落实，不是新决定。

---

## 候选 7 · 平台 seam：per-module API client + Workspace 概念单点进入

**强度**：Strong ｜ **类别**：ports & adapters

**涉及文件**：`shared/api/client.ts:12-13, 57-121`、`App.tsx:19-27`、`PlatformShell.tsx:11-21, 40-45`、`backend/app/api/router.py:13-22`（9 个 router）

**问题** · `AgentRunnerApi` 的 Live/Demo 双 adapter 是真 seam（两个 adapter），但 interface 是单一 module 的快照：1 个 `API_PREFIX`、10 个方法；后端另外约 61 个端点（settings 8、provider-credentials 5、github-app 8、review-queue 11、model-profiles 7、prompt-templates 10、skill-bundles 11）在前端零类型、零方法、零页面。新模块还各自换了 URL 前缀且以 `workspaces/{id}` 作用域——前端没有 workspace 概念。而「Settings Console UI」是既定 follow-up，变更压力马上到。

**方案** · transport 收进 `shared/api`（`request<T>` 已通用），每个 module 拥有自己的 `api.ts`；workspace 通过一个 `WorkspaceContext` 进入；`PlatformShell` 用 module registry 映射导航项到懒加载页面。

**Before**

```mermaid
flowchart LR
    C["前端 AgentRunnerApi：10 个方法 · 1 个 API_PREFIX"]
    AR["agent-runner · 10 端点"] <--> C
    S["settings · 8"] -. 零覆盖 .- C
    PC["provider-credentials · 5"] -. 零覆盖 .- C
    GA["github-app · 8"] -. 零覆盖 .- C
    RQ["review-queue · 11"] -. 零覆盖 .- C
    O["model-profiles / prompt-templates / skill-bundles · 28"] -. 零覆盖 .- C
```

**After**

```mermaid
flowchart LR
    T["shared/api transport：request(T) + 每模块前缀/头"] --> A1["agent-runner/api.ts"]
    T --> A2["settings/api.ts"]
    T --> A3["integrations/api.ts"]
    T --> A4["下一个 module…"]
    WC["WorkspaceContext（workspace_id 单一入口）"] --> T
```

**收益**

- leverage：一套 transport，N 个 client
- 61 个端点有落点
- workspace 单一入口
- 导航项从占位符变成真 seam

---

## 候选 8 · AgentRunnerPage 拆解：696 行里的 19 个 useState

**强度**：Worth exploring ｜ **类别**：in-process

**涉及文件**：`AgentRunnerPage.tsx:39-57`（19 useState）、`102-135`（6 useEffect，含两个 5s 轮询）、`169-265`（4 段 mutation 流）、`275-696`（约 420 行 JSX）

**问题** · 全部编排逻辑（轮询节奏、选中持久化、乐观校验、4 段各自手抄的 `setBusy → try/api → setNotice → refreshAll → finally` 样板）挤在一个 696 行组件里，既不能被下一个 module 复用，也不能不渲染就测试。

**方案** · 提取 `useJobQueue / useWorkerStatus / useAction<T>` 三个 hooks 承载编排（页内 `ConfirmationAction` 已是这个 seam 的种子），`StatsGrid / WorkerPanel / JobsPanel / JobDetail` 纯 props 组件承载视图；页面剩约 150 行组装。「Settings Console UI」等后续页面直接复用 hooks。

**Before**

```mermaid
flowchart TB
    P["AgentRunnerPage.tsx · 696 行"] --> S1["19 useState · 6 useEffect"]
    P --> S2["2 个 5s 轮询"]
    P --> S3["4 段 mutation 手抄样板"]
    P --> S4["~420 行 JSX"]
```

**After**

```mermaid
flowchart TB
    PAGE["AgentRunnerPage · ~150 行组装"] --> H
    PAGE --> V
    subgraph H["hooks（脱离 React 可测）"]
        H1["useJobQueue · useWorkerStatus · useAction(T)"]
    end
    subgraph V["纯 props 组件"]
        V1["StatsGrid · WorkerPanel · JobsPanel · JobDetail"]
    end
```

**收益**

- 轮询 / 动作脱离 React 可测
- 4 段 mutation 样板合一
- 页面缩到约 150 行
- leverage：hooks 跨 module 复用

---

## 候选 9 · Webhook ingestion：三个入口、两套签名、两个幂等存储

**强度**：Speculative ｜ **类别**：ports & adapters

**涉及文件**：`router.py:55-122`（legacy webhook + idempotency 表）、`github_app/service.py:249-345`（github_webhook_events 表）、`github.py:10-21` ↔ `github_app/security.py`（两份签名验证）、`db.py:689-719` ↔ `schema.py:929-939`（两张 PR-head 表）、`polling.py`（第三条路径）

**问题** · GitHub 状态有三条进入路径，签名验证、delivery 幂等、PR-head 追踪各有两份实现；事件路由规则内联在 legacy HTTP handler 里。

**方案** · 一个 ingestion module，interface 是 `accept_delivery(delivery) → disposition`，验证、去重、staleness、installation → workspace → repository 路由全部藏在 implementation。

**Before**

```mermaid
flowchart TB
    GH[GitHub]
    GH --> W1["legacy webhook（router.py 内联签名 + 路由）"]
    GH --> W2["github_app accept_webhook（独立签名 + dedup）"]
    GH --> P["poller（poll_state）"]
    W1 --> I1[("idempotency 表")]
    W2 --> I2[("github_webhook_events 表")]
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
    subgraph IN["ingestion module（deep）"]
        I["accept_delivery(delivery) → disposition"]
        HD["签名验证 · delivery 幂等 · staleness · 路由"]
    end
    IN --> Q["Review Job 入队"]
```

**收益**

- 签名验证只剩一份
- 幂等只剩一个存储
- 路由规则离开 HTTP handler
- ingestion 可独立测试

> ⚠ 与 ADR 0001 的张力：legacy SQLite 队列数据已被判定不迁移。如果 legacy 栈有明确的日落计划，先做这次合并可能是白工——先决定 legacy 栈的命运，再决定要不要动它。

---

## 首选建议

**候选 1（运行时装配）先做。** 进行中的 `review-synthesis` 马上要新增 Synthesis 服务：按现状它会复制出第 9 份 per-request factory（engine + credential snapshot + model profile 对象图）和更多 audit 调用。候选 1 的 interface 最小（`engine() / actor() / 每服务一个 factory`），改动是小时级的，回报却覆盖 8 个现有 router 和之后每一个新模块；它同时就是其他候选缺的 fixture seam——PG 测试现在要逐 factory override 或手种 10 张表。**候选 3（audit module）是同一刀顺手的部分，建议一起做。**

顺序建议：**1 + 3 → 2 → 在 synthesis 落地前做 4 → 6 的 contract test 可随时并行**。

## 证据与核验

- 证据来自两个只读探索 agent 的逐行核对，文件:行号已在各候选标注。
- 关键论断已独立抽查确认：8 处 per-request `create_engine`、8 份 audit 拷贝、`worker.py` 仍 claim SQLite、demo 编辑不清翻译。
- ADR 0001–0003 与 `CONTEXT.md` 词汇表已作为既定决策纳入；无候选与其冲突。
