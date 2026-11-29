# Nexa Retro（会话回顾）（2026-11-29）

> 技能：`retro`（风格基线：`writing-for-agents`）｜ 回顾对象：本次架构评审 + 技能评审会话。目的：改进 agent 在本仓库工作的**环境**，而非评判代码。
> 以下为建议清单，仓库零改动；按严重度排序。

## 1. Automated checks：前端 CI 完全缺失（高）

**现象**：`.github/workflows/` 只有 `backend.yml`（含 PostgreSQL service，质量不错）。前端的 `npm test`（vitest）、`npm run build`（含 `tsc --noEmit`）、`npm run test:e2e`（Playwright）全部**没有 CI 接线**——检查存在但闲置。

**后果已发生**：demo/live 漂移（demo 编辑不清翻译、无 publishing 过渡态）与 `types.ts` 缺字段（`request_changes_*`）正是从这道缺口漏进去的；AGENTS.md §7 要求的前端验证全靠人自觉。

**建议**：加 `frontend.yml`：`npm ci && npm test && npm run build`，e2e 用 `CHROMIUM_PATH=/usr/bin/chromium`（AGENTS.md 已记载该用法）。机械、一次到位。

## 2. Automated checks：机械模式无守卫（高）

**现象**：无 pre-commit hook；CI 仅 pytest。本次评审发现的机械性违规模式，全都可以被确定性检查拦住：

- router 依赖里 per-request `create_engine(`（8 处，还在增殖）；
- `@app.exception_handler` 复制（10 份）+ 各模块近同错误类（8 份）；
- symlink 逃逸检查的第二份实现（已漂移）。

**建议**：按「默认建检查而非写规则」：一个 CI grep-lint（或 ruff 自定义规则）——`create_engine` 只允许出现在指定 composition module；新增 `@app.exception_handler` 需白名单。半天工作量，永久拦住整类问题。

## 3. Navigation：AGENTS.md 仓库地图过期 + CONTEXT.md 无指针（中）

**现象**：AGENTS.md §2 仓库地图仍只列 `agent_runner`，缺 `github_app`、`settings`、`provider_credentials` 三个模块和 `openspec/`、`docs/wayfinder/`；领域词汇表 `CONTEXT.md`（241 行）在 AGENTS.md 与 backend/README.md 里**零指针**——本次探索代理很晚才发现它。

**建议**：§2 补三行模块条目；加一行导航指针：「领域词汇表见 CONTEXT.md（改术语前必读）」。每行都有明确触发条件，符合 context pointer 的写法。

## 4. Global AGENTS.md / 命令缓存重复（中）

**现象**：AGENTS.md §4 的 venv/uvicorn/pytest 命令与 backend/README.md 重复维护（两边各 3 处 uvicorn/pytest）——同一事实两个 source of truth，属 cache 而非环境事实。§5/§6 的规则细节属于 review 时读取的内容，却常驻实现上下文。

**建议**：AGENTS.md 保留目标、不可破坏约束（§3）和导航指针；命令指向 backend/README；§5/§6 的细则未来移入 `CODING_STANDARDS.md`（review 时读，见发现 6）。

## 5. Information access：环境事实未记录（中）

**现象**：本环境 GitHub HTTPS:443 在 TCP 阶段挂起（curl 与 git clone 均超时），SSH:22 正常。AGENTS.md 只记载了「push 用 HTTP/1.1」，没说 HTTPS 可能整体不可用——本次为克隆 wiki 烧了三轮超时诊断。

**建议**：RUNBOOK（或用户全局记忆）加一行：「本环境 HTTPS 到 github.com 可能挂起；clone/push 改用 SSH remote `git@github.com:`」。

## 6. Coding standards：给 reviewer agent 的新规则（低）

本次评审中 reviewer 抓到、但事前检查本可预防的判断类规则：新模块错误类必须继承共享 ProblemError 基类；provider 知识（qoder/codex）不得散落 3 个模块（Repeated Switches）。这两条属 judgement call，适合进 `CODING_STANDARDS.md` 而非机械检查。

## 7. Tool economy（低）

- 并发 4 个重型子代理触发用户并发上限，1 个失败重跑（多花一轮）；本环境并行重型 agent 以 ≤3 为宜。
- Wiki 发布走 SSH（同发现 5）。

## No-ops 检查

AGENTS.md 各节均能对应到行为改变，未发现整段 no-op；主要问题是发现 4 的重复与发现 3 的过期，而非死指令。
