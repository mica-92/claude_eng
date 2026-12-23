# Project Guide — Enterprise Multi-Agent Code Review Orchestrator

*Built from the project pages and rubric in the course export. Supplements — never replaces — the official instructions. Items not stated in the export are marked **not in the export**; SDK option names, package names, and model IDs are marked ⏱️ **verify against current docs**. Placeholders like ⟨this⟩ are for your own values; nothing here invents your results.*

> ⏰ **Deadline: November 3, 2026.** Today is October 7, 2026 — 27 days left. Not past due.

---

## 1. What is graded, and how

- **Graded artifact:** your code + the `reports/` folder (9 files) + a README, submitted as a zip or a public GitHub repo.
- **Graded against:** 13 rubric criteria in 5 sections (System Configuration, Subagent Implementation, Orchestrator Logic and Workflow, Production Deliverables, Code Quality). All must be met.
- **Evidence type:** this project is **evidence in code and output**, not a written reflection. Reviewers read your source, run or inspect tests, and open the reports.
- **Explicit evidence rules from the rubric:**
  - The integration case (a real PR such as `octocat/Hello-World`) must be evidenced "in code logic or comments."
  - Reports must contain data populated by the agents, not empty/undefined values.
  - No hardcoded secrets anywhere in source.
- **No citation rules** apply (no written brief). The submission checklist does require a **clear README with setup and usage instructions** — section 6 below treats the README as your "brief."

---

## 2. Deliverables table

| # | Deliverable | Source lesson(s) | Path | Run / check | Expected tests | Key artifact |
|---|---|---|---|---|---|---|
| 1 | MCP configuration | 06 | `src/config/mcp.config.ts` | Quick test logs show MCP servers connecting | — | GitHub + ESLint configs |
| 2 | Three subagents | 02, 03, 04 | `src/agents/{code-quality-analyzer,test-coverage-analyzer,refactoring-suggester,index}.ts` | `npm run build` | — | `AgentDefinition`s with `Skill` |
| 3 | Prompts | 03, 04 | `src/prompts/{orchestrator,code-quality-analyzer,test-coverage-analyzer,refactoring-suggester}.prompt.ts` + `index.ts` | — | — | Focus + schema + skill guidance |
| 4 | Orchestrator | 03, 04 | `src/orchestrator.ts` | `npm run dev -- octocat Hello-World 1` | — | Logged `Task` calls; validated `ReviewReport` |
| 5 | CLI | 05, 06 | `src/main.ts` | `npm run dev -- <owner> <repo> <pr>` | — | Friendly errors; 3 report files |
| 6 | Error handler | 04, 06 | `src/utils/error-handler.ts` | `npm test` (if you add utility tests) | — | `withRetry`, `withTimeout` |
| 7 | Rate limiter | 06 | `src/utils/rate-limiter.ts` | `npm test` (if you add utility tests) | — | Sliding-window limiter |
| 8 | Tests | 04, 05, 06 | `tests/schemas.test.ts` | `npm test` | **Count not in the export** — "all tests must pass" | Passing test output |
| 9 | Reports | 06 | `reports/` | 3 runs against `udacity/cd14715-simple-todo-app` | — | 9 files |

**Provided (don't rewrite):** `src/types/index.ts` (Zod schemas), `src/utils/logger.ts`, `src/utils/report-generator.ts`, `.claude/skills/code-review-best-practices/`, `.env.example`, `package.json`, `tsconfig.json`, `ReviewError` + `ErrorCodes`.

---

## 3. Environment setup (project only)

| Item | Setting |
|---|---|
| Location (Vocareum) | `cd /voc/work && npm install` (npm workspaces install everything), then `cd /voc/work/project/starter` |
| Local | `git clone https://github.com/udacity/cd14715-claude-code-classroom.git` → `cd cd14715-claude-code-classroom/project/starter` → `npm install` |
| Packages | `@anthropic-ai/claude-agent-sdk`, `@modelcontextprotocol/sdk`, `dotenv`, `winston`, `zod` (+ `zod-to-json-schema`) |
| `.env` (Vocareum) | `cp .env.example .env`; set `ANTHROPIC_MODEL=claude-sonnet-4-5-20250929` ⏱️, `PROJECT_ROOT=/voc/work/project/starter`, optional `GITHUB_TOKEN`, `LOG_LEVEL=info`. **Don't** add the API key or base URL — they're already in the workspace environment. |
| `.env` (local, Vocareum creds) | Also paste `ANTHROPIC_API_KEY` and `ANTHROPIC_BASE_URL` from `echo` in the workspace; set your local `PROJECT_ROOT`. |
| Personal key | `ANTHROPIC_API_KEY=sk-ant-...`; don't set `ANTHROPIC_BASE_URL` locally; in Vocareum set `ANTHROPIC_BASE_URL=` (empty) to override. |
| GitHub token | Recommended (higher rate limits, private repos). Scopes per course: `repo`, `read:org`. Public repos work without it but may hit limits. |
| Cost | Workspace budget is limited; the course warns not to use models beyond those indicated. Each PR run invokes four agents — plan your runs (dev on `octocat/Hello-World`, then three deliverable runs). **Exact cost not in the export.** |
| Offline options | **Not in the export** for the project. Unit tests (`tests/schemas.test.ts`) are pure schema tests and need no API. |
| Python venvs | Not needed for the project (TypeScript only). Lessons 4–5 use separate per-step `.venv`s. |

---

## 4. Runbook

### Task 0 — Orient (30–60 min)
1. Open `src/types/index.ts`; note every field in `CodeQualityResultSchema`, `TestCoverageResultSchema`, `RefactoringResultSchema`, `ReviewReportSchema`.
2. Read `.claude/skills/code-review-best-practices/` (provided example skill).
3. Read the TODOs in `mcp.config.ts`, `orchestrator.ts`, `main.ts`, `error-handler.ts`, `rate-limiter.ts`.

**Record:** the names of required fields in `ReviewReportSchema`; the skill names available in `.claude/skills/`.

### Task 1 — MCP configuration (`src/config/mcp.config.ts`)
1. Two entries, each with `type`, `command`, `args`, `env`.
2. GitHub: `type: 'stdio'`, `command: 'npx'`, `args: ['-y', '@modelcontextprotocol/server-github']`, `env: { GITHUB_PERSONAL_ACCESS_TOKEN: process.env.GITHUB_TOKEN }` (from the rubric) ⏱️.
3. ESLint: same shape; package **not in the export** — look it up in the MCP servers repo / ESLint docs ⏱️.
4. Use `as const` for literal types if TypeScript complains.

**Expected:** quick test later shows servers connecting. **Capture:** a log line showing both servers connected. **Record:** the ESLint package you chose and where you verified it.

### Task 2 — Subagents (`src/agents/*.ts`)
1. One `AgentDefinition` per file with: a `description` that says *when* to use it; `prompt` imported from `src/prompts/`; `tools` limited to what's needed (read/search code) **plus `Skill`**; `model: 'inherit'`.
2. `src/agents/index.ts` exports all three, using `.js` extensions in import paths.
3. Keep the agent **names** identical to the names your orchestrator prompt uses.

**Capture:** nothing yet. **Record:** the exact agent names and each agent's tool list (you'll justify least privilege in the README).

### Task 3 — Prompts (`src/prompts/*.ts`)
For each subagent prompt, include: (a) focus area — code quality: security, performance, best practices; test coverage: untested functions, test gaps, meaningful assertions, coverage estimate, critical paths; refactoring: patterns, modern features, extract method/class, dead code, code examples; (b) severity guidance (high/medium/low); (c) the expected output fields from the Zod schema; (d) when to invoke which skill (e.g., "For JavaScript files, invoke the 'javascript-best-practices' skill").
Orchestrator prompt: fetch PR data with the GitHub MCP tool (Hint 1: `mcp__github__pull_request_read` ⏱️), then **"Use the code-quality-analyzer agent to…"** (explicit invocation) for each subagent, then aggregate into `ReviewReport`.

**Record:** which skill(s) your prompt names, for the rubric's Skills criterion.

### Task 4 — Orchestrator (`src/orchestrator.ts`)
1. Class `Orchestrator` with `reviewPullRequest(owner, repo, prNumber)`.
2. `query()` options: `mcpServers` from your config ⏱️ (option name — verify), `allowedTools: ['Task', ...MCP tool names, 'Skill' if needed]`, `agents: { ... }`, `model: process.env.ANTHROPIC_MODEL`, `maxTurns` with headroom (Lesson 3 used 15 for three delegations; exact project value **not in the export**), a non-interactive `permissionMode` ⏱️, `outputFormat: { type: 'json_schema', schema: zodToJsonSchema(ReviewReportSchema, { $refStrategy: 'root' }) }`.
3. `for await` over messages; log `Task` tool uses; on `type === 'result'` take `structured_output`; validate with `ReviewReportSchema.safeParse(...)`; on failure throw a clear `ReviewError` (or return a report marking missing sections).

**Expected (quick test):** `npm run dev -- octocat Hello-World 1` → MCP connects, three subagents invoked, JSON matching `ReviewReportSchema`.
**Capture:** console/log excerpt showing the three `Task` invocations. **Record:** whether `safeParse` succeeded on the first try; any agents that failed and how the report reflected it.

### Task 5 — Error handler (`src/utils/error-handler.ts`)
1. `withRetry(fn, maxRetries, delayMs)`: try; on failure, if retries remain wait `delayMs * 2^(attempt-1) + random(0–100)` ms and retry; when exhausted, throw `ReviewError` with `RETRY_EXHAUSTED`.
2. `withTimeout(fn, timeoutMs)`: `Promise.race([fn(), rejectAfter(timeoutMs, AGENT_TIMEOUT)])`.
3. Integrate: wrap the orchestrator's call (or `query`) in `withTimeout` inside `withRetry` (rubric: "integrated where appropriate").

**Record:** where you integrated each helper (file + function), for the README.

### Task 6 — Rate limiter (`src/utils/rate-limiter.ts`)
Implement in order: `pruneOldRecords` (keep records newer than `Date.now() - 60000`) → `canProceed(tokens)` (prune, then check concurrency, requests/min, tokens/min) → `waitForSlot` (push resolver onto `waitQueue`) → `waitForRateLimit(tokens)` (loop: sleep until the oldest record expires) → `acquire(tokens)` (slot → limit → `activeRequests++` → record). Uncomment exports in `src/utils/index.ts`. Wrap calls: `await acquire(...)` / `try { ... } finally { release(); }`.

**Record:** your configured limits (requests/min, tokens/min, `maxConcurrent`) — these are your choices; the course doesn't fix them.

### Task 7 — CLI (`src/main.ts`)
1. `const [owner, repo, prNumberStr] = process.argv.slice(2)`; usage message and exit if any missing; `parseInt(prNumberStr, 10)` must be a positive integer.
2. Auth: `ANTHROPIC_API_KEY` **or** (`AWS_ACCESS_KEY_ID` + `AWS_SECRET_ACCESS_KEY` + `AWS_REGION`); log which method; clear instructions if neither.
3. Require `ANTHROPIC_MODEL`, with examples of the expected format.
4. Run `new Orchestrator().reviewPullRequest(...)`; catch errors and print friendly messages (no raw stack traces).
5. `ReportGenerator` → JSON, Markdown, HTML into `reports/`; log saved paths.
6. Add a comment documenting the integration case (`octocat/Hello-World` PR 1) — rubric evidence.

**Expected:** bad input → one-line usage/error; good input → three files written.

### Task 8 — Tests (`tests/schemas.test.ts`)
Valid data parses; invalid data (wrong types, missing fields, bad enums) throws `ZodError`; edge cases (empty arrays, score 0 and 100, optional fields present/absent); `zodToJsonSchema` output is valid and marks required properties. Rubric also mentions "basic utility functions" — add small tests for `withRetry`/`withTimeout`/rate limiter if feasible.
Run `npm run build` then `npm test` (`npm test -- --reporter=verbose` for detail).

**Capture:** final passing test summary. **Record:** ⟨number of test files⟩, ⟨number of tests⟩ — from your own output.

### Task 9 — Final deliverables
```bash
npm run dev -- udacity cd14715-simple-todo-app 1
npm run dev -- udacity cd14715-simple-todo-app 2
npm run dev -- udacity cd14715-simple-todo-app 3
```
Check each set: JSON valid; issues have file paths, line numbers, severity; test suggestions are specific; refactoring suggestions include code examples; overall score 0–100; coherent summary; MD readable; HTML renders.

**Capture:** the 9 files. **Record:** each PR's ⟨overall score⟩ and ⟨count of issues by severity⟩ from your reports (for the README summary).

---

## 5. Submission layout

**Required by the course:** all code and project files, the entire `reports/` directory with 9 files, a README with setup/usage. Zip ≤ 500 MB uncompressed, or a public GitHub repo. An exact zip folder structure is **not in the export** — the layout below follows the provided project structure.

```
project-submission.zip
└── starter/                      (or your repo root)
    ├── src/
    │   ├── agents/   (3 agents + index.ts)
    │   ├── prompts/  (4 prompts + index.ts)
    │   ├── config/mcp.config.ts
    │   ├── utils/    (error-handler.ts, rate-limiter.ts, logger.ts, report-generator.ts, index.ts)
    │   ├── types/index.ts
    │   ├── orchestrator.ts
    │   └── main.ts
    ├── tests/schemas.test.ts
    ├── reports/
    │   ├── udacity_cd14715-simple-todo-app_1.{json,md,html}
    │   ├── udacity_cd14715-simple-todo-app_2.{json,md,html}
    │   └── udacity_cd14715-simple-todo-app_3.{json,md,html}
    ├── .claude/skills/...
    ├── .env.example              (template only — never .env)
    ├── package.json · tsconfig.json
    └── README.md
```

My recommendations (not course rules): exclude `node_modules/`, `dist/`, and `.env` to stay well under the size limit and avoid leaking keys. Note in your README that the rubric mentions `report.json/md/html` while the instructions name files `udacity_cd14715-simple-todo-app_N.*` — you followed the instructions' naming.

---

## 6. README-writing guide, by rubric line

The README is your "brief." For each line: what to explain → design reason (course vocabulary) → artifact to point at → skeleton sentence.

| Rubric line | What to explain | Design reason | Artifact | Skeleton |
|---|---|---|---|---|
| Env vars & secure auth | Where secrets come from; what's validated at startup | Secrets never in code; fail fast with clear messages | `src/main.ts` ⟨function⟩ | "Credentials are read from `process.env`; `⟨function⟩` checks for ⟨vars⟩ and exits with ⟨message⟩ if missing." |
| MCP servers | Both servers, transport, command, env mapping | Standard tool integration instead of custom API code | `src/config/mcp.config.ts` | "GitHub and ESLint MCP servers run over stdio via `npx`; `GITHUB_TOKEN` is mapped to ⟨env var⟩." |
| Distinct subagents | Each role, description, tools | Least privilege; descriptions drive routing; `inherit` keeps one model setting | `src/agents/*.ts` | "⟨agent⟩ handles ⟨focus⟩ with only ⟨tools⟩ plus `Skill`, because ⟨reason⟩." |
| Specific prompts | Focus + output structure per prompt | Goal and output contract stated explicitly (Lesson 4) | `src/prompts/*.ts` | "Each prompt names its focus and lists the ⟨schema⟩ fields it must return." |
| Claude Skills | Which skill, when invoked | Reusable domain expertise | prompt file + `.claude/skills/` | "The code-quality analyzer invokes ⟨skill⟩ when ⟨condition⟩." |
| Orchestrator coordination | `query()` config, `Task`, explicit invocation | Delegate, don't do (Lessons 2–3) | `src/orchestrator.ts` | "The orchestrator fetches PR data via ⟨tool⟩, then explicitly invokes all three agents through `Task`." |
| Aggregate & validate | `outputFormat`, `safeParse`, failure behaviour | Typed boundary; partial-failure policy (Lesson 4) | `src/orchestrator.ts` | "Output is constrained by `zodToJsonSchema(ReviewReportSchema, { $refStrategy: 'root' })` and checked with `safeParse`; if ⟨failure⟩, ⟨behaviour⟩." |
| Multi-format reports | Where files go, naming | — | `reports/` | "Running `npm run dev -- ⟨owner⟩ ⟨repo⟩ ⟨pr⟩` writes ⟨file names⟩." |
| Testing | What's covered; integration evidence | Contracts proven by tests | `tests/schemas.test.ts`, comment in ⟨file⟩ | "⟨N⟩ tests cover ⟨areas⟩; integration verified against `octocat/Hello-World` #1 (see ⟨file:line⟩)." |
| Retry + timeout | Algorithm and where used | Bound every operation (Lesson 4) | `error-handler.ts` | "`withRetry` backs off `delayMs * 2^(attempt-1)` plus jitter; used in ⟨place⟩. `withTimeout` caps ⟨operation⟩ at ⟨ms⟩." |
| Rate limiting | Window, limits, integration | Deterministic safeguard (Lesson 5 spirit) | `rate-limiter.ts` | "A 60-second sliding window enforces ⟨rpm⟩ requests/min, ⟨tpm⟩ tokens/min, ⟨n⟩ concurrent." |
| CLI validation | Arg + auth + model checks | User-friendly, actionable errors | `src/main.ts` | "Invalid input prints ⟨usage⟩ instead of a stack trace." |
| Code quality | Structure, typing | Separation of agents/config/prompts/main | repo tree | "Code is split into ⟨folders⟩; shared types live in `src/types`." |

---

## 7. Cross-system synthesis cheat sheet

The rubric doesn't ask you to compare systems, but these links help you explain your design:

| Concept | Lesson 3 (TS) | Lesson 4 (Py) | Lesson 5 (Py) | Project |
|---|---|---|---|---|
| Delegation | `Task` + `agents` | coordinator calls runner | — | `Task` + `agents` |
| Least privilege | only researcher has `WebSearch` | `allowed_tools` per contract | hooks block tools | minimal tools + `Skill` |
| Typed output | Zod + `outputFormat` | Pydantic models | typed `HookDecision`, `HandoffSummary` | Zod `ReviewReport` + `safeParse` |
| Failure handling | — | fatal vs. graceful branches | business errors | graceful report or clear error |
| Bounds | `maxTurns` | `max_refinements` | threshold, hard denies | `maxTurns`, retry, timeout, rate limit |
| Determinism | — | validators | hooks beat prompts | CLI validation, utilities |

---

## 8. Stand-out extensions (from the rubric)

1. **Automated PR commenting** — post the summary to the PR with the GitHub MCP tool. (Adds a write capability: grant it only to the orchestrator, and consider a flag to turn it on.)
2. **Interactive CLI** — progress bar (`ora` / `cli-progress`) updating as each subagent finishes.
3. **Regression suite** — golden dataset of PR snapshots with known issues; assert agents catch specific bugs (e.g., SQL injection).
4. **Execution traces** — a Mermaid.js sequence diagram in the report showing which tools each agent called, in order.

---

## 9. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| "Agent not found" | Not registered; wrong import path; name mismatch | Register in `agents`; `.js` extensions; match names in prompt |
| Subagents never spawn | `Task` missing; indirect prompt wording; `maxTurns` too low; vague descriptions | Add `Task`; "Use the X agent to…"; raise `maxTurns`; sharpen descriptions |
| Output fails schema | Prompts don't specify format; missing `$refStrategy: 'root'`; required fields unpopulated | Reference schema fields in prompts; add option; check agents fill them |
| MCP connection failure | Wrong package; missing `GITHUB_TOKEN`; `npx` not on PATH | Verify package; set token; check PATH |
| TS compile errors | Missing return types; wrong imports; untyped MCP config | Add types; `.js` paths; `as const` |
| `ANTHROPIC_MODEL ... required` | Not in `.env` | Add it |
| "Cannot find module" | Deps not installed at repo root | `cd /voc/work && npm install` |
| Auth failure | Key/base URL not set or conflicting | `echo $ANTHROPIC_API_KEY \| head -c 10`; check `.env` |
| GitHub rate limits | No token | Set `GITHUB_TOKEN` |
| `PROJECT_ROOT is required` | Missing in `.env` | Absolute path |
| Still throttled | Limiter not wired; no `release()`; limits too high | `acquire` → `try` → `finally release()` |
| Reports show undefined | Subagents not invoked; prompts vague; silent validation failure | Check logs for `Task`; reference schemas; add examples |
| Unit tests fail | Bad test data; missing `await`; syntax | `npm test -- --reporter=verbose` |
| CLI rejects valid input | argv off-by-one; `Number()` vs `parseInt`; AND vs OR | `slice(2)`; `parseInt(x, 10)`; OR for auth |

---

## 10. Copy-and-fill README outline

```markdown
# DevFlow Multi-Agent Code Review Orchestrator

## Overview
⟨one paragraph: what it does, the three subagents, the outputs⟩

## Architecture
- Orchestrator: ⟨how it fetches PR data and invokes agents⟩
- Subagents: code-quality-analyzer (⟨tools⟩), test-coverage-analyzer (⟨tools⟩), refactoring-suggester (⟨tools⟩)
- Skills: ⟨skill names and when used⟩
- MCP: GitHub (⟨package⟩), ESLint (⟨package⟩)

## Setup
1. `npm install` at ⟨path⟩
2. `cp .env.example .env`; set ANTHROPIC_MODEL, PROJECT_ROOT, (optional) GITHUB_TOKEN
3. Credentials: ⟨Vocareum env / personal key instructions⟩

## Usage
npm run dev -- <owner> <repo> <pr-number>
Reports are written to reports/ as ⟨naming⟩.

## Reliability
- Validation: ⟨safeParse behaviour⟩; failure handling: ⟨behaviour⟩
- Retry/timeout: ⟨parameters and where used⟩
- Rate limiting: ⟨limits⟩

## Testing
npm run build && npm test → ⟨your result⟩
Integration: octocat/Hello-World #1 (⟨evidence location⟩)

## Deliverables
PR 1: ⟨score⟩ · PR 2: ⟨score⟩ · PR 3: ⟨score⟩ (from reports/)

## Notes
Report file naming follows the instructions page (udacity_cd14715-simple-todo-app_N.*).
```

---

## 11. "Defend your design" drill

| # | Reviewer question | Reason to give | Artifact to cite |
|---|---|---|---|
| 1 | Why must `Task` be in `allowedTools`? | It's the built-in mechanism that spawns subagents; without it, no delegation | `orchestrator.ts` |
| 2 | Why `model: 'inherit'`? | One env-controlled model for all agents; nothing hardcoded | `src/agents/*.ts` |
| 3 | Why these tools per agent? | Least privilege — any granted tool may be called | agent files |
| 4 | Why include `Skill`? | Lets agents apply reusable domain expertise from `.claude/skills/` | agent + prompt files |
| 5 | How does the orchestrator know which agent to use? | Clear descriptions + explicit invocation language | agent descriptions, orchestrator prompt |
| 6 | Parallel or sequential? | Analyses are independent → parallel is possible; aggregation waits for all (hybrid) | orchestrator prompt |
| 7 | What if one subagent fails? | Report still generated with gap noted, or a clear error — your choice, stated | `orchestrator.ts` |
| 8 | Why `safeParse` not `parse`? | Handle invalid output gracefully with a clear message | `orchestrator.ts` |
| 9 | Why `$refStrategy: 'root'`? | Course: critical for SDK compatibility | `orchestrator.ts` |
| 10 | How do you avoid hardcoded secrets? | `process.env` + startup validation; `.env` excluded | `main.ts`, repo |
| 11 | Why exponential backoff with jitter? | Transient failures recover; jitter avoids thundering herd | `error-handler.ts` |
| 12 | Why `Promise.race` for timeouts? | Whichever settles first wins; prevents hangs | `error-handler.ts` |
| 13 | Why a sliding window? | Smooth limiting over the true last 60 s; no bucket-edge bursts | `rate-limiter.ts` |
| 14 | Why track tokens and requests separately? | APIs limit both; large requests can exhaust tokens alone | `rate-limiter.ts` |
| 15 | How do you know the system works on real PRs? | Integration run on `octocat/Hello-World` #1 and 9 deliverable reports | comment + `reports/` |

---

## 12. Artifact → rubric line

| Artifact | Proves | Rubric line |
|---|---|---|
| `src/config/mcp.config.ts` | Two MCP servers configured correctly | Configure MCP servers |
| Env validation in `main.ts` + no secrets in repo | Secure auth | Env vars & secure auth |
| `src/agents/*.ts` | Roles, descriptions, `inherit`, tools, `Skill` | Distinct subagents |
| `src/prompts/*.ts` | Focus + output structure | Specific prompts |
| Skill instructions in prompt + `.claude/skills/` | Skills integrated | Claude Skills |
| `src/orchestrator.ts` config + orchestrator prompt | `query`, `Task`, MCP tools, agents, explicit flow | Coordinate execution |
| `outputFormat` + `safeParse` + failure path | Aggregation and validation | Aggregate & validate |
| `reports/` (9 files) | Multi-format, populated output | Multi-format reports |
| `tests/` passing + integration comment | Testing | Verify functionality |
| `error-handler.ts` + call sites | Retry/timeout integrated | Retry + timeout |
| `rate-limiter.ts` + `acquire/release` call sites | Rate limiting | Rate limiting |
| `main.ts` argument/auth checks | CLI validation | CLI entry point |
| Folder structure, types | Readable, modular code | Code quality |

---

## 13. Final pre-submission checklist

- [ ] `npm run build` — no TypeScript errors
- [ ] `npm test` — all pass
- [ ] Quick test on `octocat/Hello-World` 1 works; integration evidence comment present
- [ ] `mcp.config.ts`: GitHub + ESLint (`stdio`, `npx`, args, env mapping)
- [ ] 3 agents with descriptions, `model: 'inherit'`, minimal tools, `Skill`
- [ ] 4 prompts (focus, output structure, skill guidance; explicit invocation)
- [ ] Orchestrator: `Task` + MCP tools, agents registered, `process.env.ANTHROPIC_MODEL`, `outputFormat` + `$refStrategy: 'root'`, `safeParse`, graceful failure
- [ ] `withRetry` (backoff + jitter) and `withTimeout` (`Promise.race`) implemented **and integrated**
- [ ] Rate limiter: all five methods, 60 s window, exported, `acquire`/`release` wired
- [ ] CLI: args, positive-integer PR, auth (key or AWS), model, friendly errors, 3 formats
- [ ] 9 reports present, populated, valid JSON, MD readable, HTML renders
- [ ] No secrets in source; `.env` not included
- [ ] README with setup and usage
- [ ] Submitted as zip (≤ 500 MB) or public GitHub repo **before November 3, 2026**
