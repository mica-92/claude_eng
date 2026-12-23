# Course Syllabus — Bounded Autonomy and Guardrails with Claude and Claude Code

*Udacity · AI Engineering with Claude · section 4 of 4. Built only from the course export. Hour estimates and the schedule are **my estimates**, not Udacity's.*

---

## 1. Course facts

| Item | Detail (from the course) |
|---|---|
| Theme | **Bounded autonomy**: let agents make decisions, but inside firm boundaries you control |
| Prerequisites | Basic Python (functions, classes, `async`/`await`) and basic TypeScript (`async`/`await`, modules, typed signatures); Python venv + pip; Node.js + npm; terminal (macOS, Linux, or WSL); Git; an editor; general LLM user experience; basic API concepts |
| Languages | **TypeScript + Claude Agent SDK** — Lessons 2–3 and the final project. **Python + Anthropic Python SDK** — Lessons 4–5 |
| Repos | Python: `udacity/cd15827-Claude-AI-Engineer-Bounded-Autonomy-Guardrails` · TypeScript: `udacity/cd14715-claude-code-classroom` (demo/exercise under `lesson-10-multi-agent-orchestration/`, project under `project/`) |
| Environment | Vocareum workspace with `ANTHROPIC_API_KEY` and `ANTHROPIC_BASE_URL` preloaded; base URL `https://claude.vocareum.com`; Claude Code available only inside the workspace |
| Assessment | One project: **Enterprise Multi-Agent Code Review Orchestrator**, graded against a 13-criterion rubric. Lesson 2 has a 3-question quiz (not graded toward the project). |
| Submission | Zip of code + project files (500 MB uncompressed limit) **or** a public GitHub repo |
| Deadline | **November 3, 2026** (shown on the submit page). Today is October 7, 2026 → **27 days left**. |

## 2. How the lessons build toward the project

```
L1 Intro ─► L2 Concepts ─► L3 Agent SDK orchestrator (TS) ─────────────► PROJECT (TS)
                 │                         ▲                                ▲
                 └─► L4 Hub-and-spoke (Py) ┘  scoping · parallel · validation · bounds
                     L5 Deterministic hooks (Py) ─ "code beats prompts" ─────┘
```

- **Lesson 3 is the code template.** Same SDK, same `query()` call shape, same `Task` + `agents` + `outputFormat` + Zod pattern the project needs.
- **Lessons 4–5 are the design reasoning.** They teach *why*: least-privilege tools, scoped context, validated handoffs, partial-failure policies, hard caps, and deterministic enforcement. These map onto the project's least-privilege tools, `safeParse`, graceful failure, retry/timeout/rate limits, and CLI validation.

## 3. Lesson-by-lesson objectives

| # | Lesson | Objectives (paraphrased) | Hands-on |
|---|---|---|---|
| 1 | Introduction | Know the two repos, why two languages, how keys/base URL work, prompt caching basics | — |
| 2 | Intro to Multi-Agent Orchestration | Explain orchestrator vs. subagents; choose sequential / parallel / hybrid; describe producer–reviewer, competing agents, state management | Quiz (3) |
| 3 | Orchestrate Multi-Agent Systems | Define `AgentDefinition`s; delegate with `Task`; register `agents`; get structured JSON via `outputFormat` + Zod | Demo (research assistant), exercise (sales qualifier) |
| 4 | Build a Hub-and-Spoke System | Scoped goal-oriented subagent contracts; parallel spawn with scoped payloads; Pydantic-validated handoffs; bounded refinement loop | 4 exercises → 42 unit tests |
| 5 | Enforce Compliance with Deterministic Hooks | Programmatic prerequisite; PostToolUse normalization; intercept + redirect with self-contained handoff; prove hooks beat prompts | 3 exercises → 50-test suite |
| 6 | Final Project | Build and ship the multi-agent code-review CLI and 9 reports | Project |

## 4. Systems built in the project lessons

| System | Lesson | Folder | Key artifact / proof |
|---|---|---|---|
| Research assistant (demo) | 3 | `lesson-10-multi-agent-orchestration/demo` | `npm start` shows researcher → analyzer → summarizer |
| Sales qualifier | 3 | `lesson-10-multi-agent-orchestration/exercise/{starter,solution}` | `SalesBriefing` JSON; logged `Task` calls |
| BrightCircuit `manufacturing_qc` | 4 | `Build a Hub-and-Spoke Multi-Agent System/0{1..4}-*/` | 12 / 22 / 33 / 42 tests; optional live test |
| Meridian Trust `transaction_agent` | 5 | `Enforce Agent Compliance with Deterministic Hooks/0{1..3}-*/` | `transaction-agent compare --offline` → `hook_violations=0` |
| DevFlow code-review orchestrator | 6 | `project/starter` | `npm run build`, `npm test`, 9 reports |

## 5. Rubric map — which lessons feed each criterion

| Rubric section · criterion | Main lessons | What you reuse |
|---|---|---|
| Config · Env vars & secure auth | 1, 6 | Key handling, `.env`, no hardcoded secrets, startup validation |
| Config · MCP servers | 6 | `stdio` + `npx -y` + env mapping (project-only content) |
| Subagents · Distinct roles | 2, 3, 4 | Description for routing, least-privilege tools, `model: 'inherit'`, `Skill` tool |
| Subagents · Specific prompts | 3, 4 | Focus + output contract in each prompt (Lesson 4's "goal + contract" rule) |
| Subagents · Claude Skills | 6 | `.claude/skills/`, when/how to invoke skills (project-only content) |
| Orchestrator · Coordinate execution | 2, 3 | `query()`, `Task`, `agents`, explicit invocation language |
| Orchestrator · Aggregate & validate | 3, 4 | `outputFormat` + `zodToJsonSchema`, `safeParse`, partial-failure handling |
| Deliverables · Multi-format reports | 6 | `ReportGenerator`, 9 files |
| Deliverables · Testing | 4, 5, 6 | Schema valid/invalid/edge tests; integration evidence |
| Deliverables · Retry + timeout | 4, 5, 6 | Bounded operations; `withRetry`, `withTimeout` |
| Deliverables · Rate limiting | 6 | Sliding window; requests, tokens, concurrency |
| Deliverables · CLI validation | 5, 6 | Deterministic checks; user-friendly errors |
| Code quality | all | Typed, modular, camelCase, clear folder separation |

## 6. Key facts by part

**Concepts (L2):** Sequential = assembly line, predictable, slow (sum of steps). Parallel = independent tasks, fast, harder to merge. Hybrid = most real systems. Producer–reviewer = actionable feedback loop. Competing agents + evaluator = more cost and latency. Agents are stateless; the orchestrator brokers state.

**Agent SDK (L3):** `AgentDefinition` = `description`, `prompt`, `tools`, `model`. Orchestrator `allowedTools: ["Task"]` forces delegation. `agents: subagents` registers them. `outputFormat: { type: "json_schema", schema }` + Zod. Demo `maxTurns: 10`; exercise solution `maxTurns: 15`. Specialists on `haiku`, orchestrator on `sonnet` (time-sensitive aliases — verify).

**Hub-and-spoke (L4):** 4 contracts + coordinator; no subagent calls another. Prompts state goal + `return JSON conforming to <Schema>`; no procedures. One `asyncio.gather(..., return_exceptions=True)`; classifier failure fatal, supplier graceful. `model_validate` in, `model_validator(mode="after")` out (must `return self`; substring allowlist). `max_refinements=1` default; increment first; record `refinement_rounds`.

**Hooks (L5):** PreToolUse decides before the tool runs; first deny wins; enforcement in the engine, not the tool. Business error: `is_error=True`, `error_category="business"`, `is_retryable=False`. PostToolUse normalizes by key family, `Decimal` money, idempotent, typed errors. Redirect strictly over $10,000; handoff built from inputs only. Assert `hook_violations == 0` and `<= prompt_violations`.

**Project (L6):** 3 subagents (code quality, test coverage, refactoring); GitHub + ESLint MCP; `Task` + MCP tools in `allowedTools`; `process.env.ANTHROPIC_MODEL`; `zodToJsonSchema(..., { $refStrategy: 'root' })`; `safeParse`; backoff `delayMs * 2^(attempt-1)` + 0–100 ms jitter; 60 s sliding window; 9 reports for PRs 1–3 of `udacity/cd14715-simple-todo-app`.

## 7. Study and work plan (my estimates)

| Block | Hours |
|---|---|
| Review Lessons 1–2 (concepts, quiz) | 2 |
| Lesson 3 demo + exercise (rerun, read solution) | 3 |
| Lesson 4 exercises (or careful review of solutions) | 6 |
| Lesson 5 exercises (or careful review of solutions) | 5 |
| Project Part 1 (MCP, agents, prompts, orchestrator) | 10 |
| Project Part 2 (utilities, CLI, tests) | 8 |
| Reports, README, final checks, buffer | 6 |
| **Total** | **≈ 40** |

### Day-by-day schedule (Oct 8 → Nov 3; finish with a week of buffer)

| Day(s) | Date | Work |
|---|---|---|
| 1 | Thu Oct 8 | Read Module 01–02 notes; take the quiz; skim the rubric |
| 2 | Fri Oct 9 | Module 03: run demo, finish sales-qualifier exercise |
| 3–4 | Oct 10–11 | Module 04 Ex 1–2 (12 → 22 tests) |
| 5 | Mon Oct 12 | Module 04 Ex 3–4 (33 → 42 tests) |
| 6–7 | Oct 13–14 | Module 05 Ex 1–3; run `compare --offline` |
| 8 | Thu Oct 15 | Project setup: clone, `npm install`, `.env`, `GITHUB_TOKEN`; read `src/types/index.ts` schemas and the provided skill |
| 9 | Fri Oct 16 | Phase 1: `mcp.config.ts`; confirm MCP servers connect |
| 10–11 | Oct 17–18 | Phase 2: three agents + four prompts + index files |
| 12–13 | Oct 19–20 | Phase 3: orchestrator; quick test on `octocat/Hello-World` 1 |
| 14 | Wed Oct 21 | Phase 4: `withRetry`, `withTimeout` |
| 15 | Thu Oct 22 | Phase 4: rate limiter; integrate into orchestrator calls |
| 16 | Fri Oct 23 | Phase 5: `main.ts` validation + report generation |
| 17 | Sat Oct 24 | Phase 5: `tests/schemas.test.ts`; `npm run build && npm test` |
| 18 | Sun Oct 25 | Phase 6: run PRs 1–3; inspect 9 reports; fix prompts if thin |
| 19 | Mon Oct 26 | README, secret scan, Complete Validation Checklist; **submit** |
| 20–27 | Oct 27 – Nov 3 | Buffer for reviewer feedback / resubmission; optional stand-out extensions |
