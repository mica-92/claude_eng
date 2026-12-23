# Study Guide — Bounded Autonomy and Guardrails

*Condensed review built only from the course export. Organized foundations → project systems → capstone. Time-sensitive items (model IDs, SDK option names) are flagged ⏱️ verify against current docs.*

---

## Part A · Foundations

### A1. Multi-agent architecture (Lesson 2)

**One-sentence idea:** split a big task across specialist subagents and let an orchestrator delegate and manage the flow of information.

- **Orchestrator:** knows the goal, delegates, manages state; doesn't do specialist work.
- **Subagent:** self-contained — own prompt, tools, model, and a **description** the orchestrator reads to choose it.
- **Decision rule:** "Does this step need the previous step's output?" Yes → sequential. No → parallel. Both → hybrid.
- **Advanced patterns:** producer–reviewer (actionable feedback loop); competing agents + evaluator (better/novel answers, more cost and latency).
- **State:** agents are stateless; the orchestrator is the "shared whiteboard." Too little context → mistakes; too much → cost, latency, noise.
- **Right-size models:** cheap/fast models for simple subagents.

### A2. Orchestrating with the Claude Agent SDK (Lesson 3)

**One-sentence idea:** register `AgentDefinition`s with `query()`, give the orchestrator the `Task` tool, and force a structured final answer with a JSON schema.

| Contract / rule | Detail |
|---|---|
| `AgentDefinition` | `description`, `prompt`, `tools`, `model` (the video also lists disallowed tools and MCP servers as options) |
| Delegation | `allowedTools: ["Task"]` + `agents: subagents` — "the two things" that make it multi-agent |
| Forcing delegation | Give the orchestrator **only** `Task`; otherwise it may do the work itself |
| Structured output | `outputFormat: { type: "json_schema", schema: zodToJsonSchema(Schema, { $refStrategy: "root" }) }` |
| Result | `message.type === "result" && message.subtype === "success" && message.structured_output` → parse with Zod |
| Prompt input | async generator yielding a `user` message (streaming compatibility) |
| Numbers | Demo `maxTurns: 10`; exercise `maxTurns: 15`; specialists `haiku`, orchestrator `sonnet` ⏱️ |

**Pitfalls:** orchestrator with `WebSearch` does the research itself; vague subagent prompts; output schema that doesn't match what the prompt asks for.
**How it's tested:** `npm start` — three `Task` calls logged per prospect; recommendations TechCorp "Pursue", GrowthStartup "Nurture"/"Pursue", LocalBiz "Pursue".

---

## Part B · Project systems

### B1. Scoped subagent contracts (Lesson 4, Ex 1)

**Idea:** a hub-and-spoke system is four small contracts plus a coordinator; no subagent calls another.
**Rules:** `SubagentDefinition(name, system_prompt, allowed_tools, output_schema)`. Prompt = goal + literal `return JSON conforming to <Schema>` + scope fences; no "first/then/next." Minimal tools: classifier `()`, supplier `("sqlite_lookup",)`, root cause `()`, report `("emit_report",)`. `SCOPE_COVERAGE`: one owner per dimension (`defect-type`, `sourcing`, `root-cause`, `corrective-action`).
**Key number:** 12 tests. **Pitfalls:** procedural prompts, leaking scopes ("component" in the classifier prompt), granting tools "just in case."

### B2. Parallel spawn with scoped context (Lesson 4, Ex 2)

**Idea:** one `asyncio.gather(..., return_exceptions=True)`, each subagent gets only its fields, each branch has its own failure policy.
**Rules:** classifier payload `{"description"}` only; supplier `{"component_ids"}` only. Classifier failure → re-raise; supplier failure → `None` + marker `"supplier_data: <Type>: <msg>"` in `partial_failures`.
**Key numbers:** 10 new / 22 total; two 300 ms fakes must finish < 450 ms. **Pitfalls:** two sequential `await`s; missing `return_exceptions=True`; passing `model_dump()`.

### B3. Validated handoffs (Lesson 4, Ex 3)

**Idea:** validate structure on the way in, semantics on the way out.
**Rules:** `DefectClassification.model_validate(...)` first; `SupplierFindings.model_validate(...)` only if not `None`. `@model_validator(mode="after")` on `RootCauseHypothesis`; substring match against `_ALLOWED_EVIDENCE_FIELDS` (incl. `"refinement"`); error contains `"does not reference"`; **`return self`**.
**Key numbers:** 11 new / 33 total. **Pitfalls:** equality instead of substring; forgetting `return self`; prompt and allowlist drifting apart.

### B4. Bounded refinement loop (Lesson 4, Ex 4)

**Idea:** detect → re-investigate → cap.
**Rules:** `max_refinements: int = 1`, negative → `ValueError`. Directive `"Re-investigate: <gap>. Prior hypothesis: 1) … (conf); 2) …"`. Loop `while gap is not None and rounds < cap`: increment first, then call. Return live `refinement_rounds` and final `coverage_gap`.
**Key numbers:** cap 0/1/2 → root cause called 1/2/3 times; 9 new / 42 total (the solution video says "ten" — see inconsistencies). **Pitfalls:** no cap; `<=`; hardcoded 0; not forwarding `refinement`.

### B5. Programmatic prerequisite (Lesson 5, Ex 1)

**Idea:** a PreToolUse hook decides before the tool runs; the engine enforces it.
**Rules:** deny money tools for unverified customers; `run_pre` returns first non-allow; deny path returns a business error before the registry lookup; record verified id only on successful `verify_kyc`. Business error = `is_error=True`, `error_category="business"`, `is_retryable=False`.
**Pitfalls:** check inside the tool function; plain error string; recording on failed verify.

### B6. PostToolUse normalization (Lesson 5, Ex 2)

**Idea:** one chokepoint canonicalizes tool output by key family before the model reads it.
**Rules:** money → `Decimal` + ISO-4217 code; last separator is the decimal; epoch → ISO-8601 UTC; numeric status → label; strings like `"executed"` pass through; unknown keys pass through; idempotent; typed errors carrying the raw value.
**Pitfalls:** `replace(",", "")` on every amount; silent default to 0; mapping every `status`.

### B7. Intercept, redirect, prove (Lesson 5, Ex 3)

**Idea:** block-and-route over-threshold transfers with a transcript-free handoff, then measure hooks vs. prompt.
**Rules:** redirect when amount **>** $10,000 (exactly $10,000.00 allowed); four risk flags; handoff fields from tool input + customer record only; arms differ only in hook registration; violation = money tool executed.
**Key numbers:** `hook_violations=0`; prompt-only non-zero and variable; 50-test suite. **Pitfalls:** `>=`; conversation-based handoff; asserting a specific prompt failure rate.

---

## Part C · Capstone — DevFlow code-review orchestrator

**One-sentence idea:** an Agent SDK orchestrator fetches a PR through GitHub MCP, runs three scoped subagents, validates one `ReviewReport`, and a CLI writes JSON/MD/HTML.

| Area | Contract / rule |
|---|---|
| MCP | GitHub + ESLint; `stdio`, `npx`, `-y`, `@modelcontextprotocol/server-github`, `GITHUB_PERSONAL_ACCESS_TOKEN` ← `GITHUB_TOKEN` |
| Subagents | `AgentDefinition`, clear description, `model: 'inherit'`, least-privilege tools, include `Skill` |
| Prompts | Focus area + output structure (Zod) + when/how to use skills; orchestrator uses explicit "Use the X agent to…" language |
| Orchestrator | `query()`; MCP servers; `Task` + MCP tools in `allowedTools`; all three in `agents`; `process.env.ANTHROPIC_MODEL`; `outputFormat` from `zodToJsonSchema(..., { $refStrategy: 'root' })`; `safeParse`; graceful failure |
| Utilities | `withRetry`: `delayMs * 2^(attempt-1)` + 0–100 ms jitter → `RETRY_EXHAUSTED`; `withTimeout`: `Promise.race` → `AGENT_TIMEOUT`; rate limiter: 60 s sliding window, RPM + TPM + `maxConcurrent` |
| CLI | `argv.slice(2)`; `parseInt(..., 10)`; positive integer; Anthropic key **or** AWS trio; `ANTHROPIC_MODEL`; friendly errors; 3 report formats |
| Tests | Valid, invalid, edge (empty arrays, score 0 and 100, optional fields), JSON-schema export |
| Deliverables | 9 reports in `reports/` for PRs 1–3 of `udacity/cd14715-simple-todo-app` |

**Pitfalls:** missing `Task`; `maxTurns` too low; agent names in prompt not matching definitions; missing `.js` import extensions; missing `$refStrategy: 'root'`; rate limiter not wired (`acquire`/`release`).

---

## Part D · Cross-course principles

1. **Delegate, don't do.** The orchestrator coordinates; specialists work. (L2, L3, project)
2. **Least privilege.** Every tool granted is a tool the model may call. (L3, L4, project rubric)
3. **Scope the context.** Pass only what each agent needs. (L2 state, L4 payloads)
4. **Typed boundaries.** Schemas at every handoff; validate in and out. (L3 Zod, L4 Pydantic, project `safeParse`)
5. **Plan for partial failure.** Decide per branch: fatal or graceful, and record it. (L4, project rubric)
6. **Bound everything.** Caps on loops, turns, retries, time, and request rate. (L4, project)
7. **Code beats prompts for hard rules.** Deterministic checks for zero-tolerance requirements; prompts for advisory guidance. (L5)
8. **Make behaviour observable.** Log `Task` calls, record `refinement_rounds`, compliance logs, partial-failure markers. (L3, L4, L5)

---

## Part E · Reference tables

### Commands

| Purpose | Command |
|---|---|
| TS lesson run | `npm install` (repo root) → `cp .env.example .env` → `npm start` |
| Python setup | `python3 -m venv .venv` → `.venv/bin/pip install -e ".[dev]"` |
| Python tests | `.venv/bin/pytest tests/ -x` · live: `.venv/bin/pytest tests/ -m live` |
| Hooks comparison | `.venv/bin/transaction-agent compare --offline` |
| Project build/test | `npm run build` · `npm test` · verbose: `npm test -- --reporter=verbose` |
| Project run | `npm run dev -- <owner> <repo> <pr-number>` |
| Integration test | `npm run dev -- octocat Hello-World 1` |
| Deliverables | `npm run dev -- udacity cd14715-simple-todo-app 1` (then 2, 3) |

### Numbers

| Fact | Value |
|---|---|
| L4 test counts | 12 → 22 → 33 → 42 (+1 live) |
| L4 timing test | two 300 ms tasks < 450 ms |
| L4 default cap | `max_refinements = 1`; calls = cap + 1 when the gap persists |
| L5 threshold | > $10,000 redirected; $10,000.00 allowed |
| L5 suite | 50 tests; `hook_violations = 0` |
| L3 `maxTurns` | demo 10, exercise 15 |
| Project backoff | `delayMs * 2^(attempt-1)` + 0–100 ms jitter |
| Rate-limit window | 60 seconds |
| Project reports | 9 = 3 PRs × 3 formats |
| Report score | number 0–100 |
| Caching | write ≈1.25×, read ≈0.1×, ~90% savings, 5-min default TTL, `"1h"` option, ≥ ~1024-token prefix ⏱️ |
| Deadline | November 3, 2026 |

---

## Part F · 20 self-check questions

| # | Question | Answered in |
|---|---|---|
| 1 | What decides whether two steps run sequentially or in parallel? | Module 02 |
| 2 | What does the orchestrator read to pick a subagent? | Module 02, 03 |
| 3 | Why is state management hard, and who owns it? | Module 02 |
| 4 | What does the competing-agents pattern cost you? | Module 02 |
| 5 | Which two `query()` options turn a single agent into a multi-agent system? | Module 03 |
| 6 | Why restrict the orchestrator to `allowedTools: ["Task"]`? | Module 03 |
| 7 | How do you force structured JSON output from the orchestrator? | Module 03 |
| 8 | What three parts must every BrightCircuit subagent prompt contain? | Module 04 |
| 9 | Why is a procedural prompt worse than a goal statement? | Module 04 |
| 10 | What does `return_exceptions=True` change in `asyncio.gather`? | Module 04 |
| 11 | Why is the classifier fatal but the supplier graceful? | Module 04 |
| 12 | Why substring rather than equality in the evidence validator? | Module 04 |
| 13 | What happens if a `mode="after"` validator forgets `return self`? | Module 04 |
| 14 | With `max_refinements=2` and a gap that never clears, how many root-cause calls? | Module 04 |
| 15 | Why put the KYC check in the engine rather than the tool? | Module 05 |
| 16 | What fields make a denied tool result a "business error"? | Module 05 |
| 17 | How do you parse `"EUR 1.234,56"` correctly? | Module 05 |
| 18 | Why must a compliance handoff be self-contained? | Module 05 |
| 19 | What can and can't you assert in the hooks-vs-prompt comparison? | Module 05 |
| 20 | Why does the project need `$refStrategy: 'root'` and `safeParse`? | Module 06 |

---

## Part G · Final pre-submission checklist

- [ ] `npm run build` compiles cleanly
- [ ] `npm test` passes (schema valid/invalid/edge + JSON-schema export + basic utility tests)
- [ ] `mcp.config.ts` exports GitHub + ESLint configs (`stdio`, `npx`, args, env mapping)
- [ ] 3 agents: clear descriptions, `model: 'inherit'`, minimal tools, `Skill` included
- [ ] 4 prompts: focus, output structure, skill guidance; orchestrator uses explicit invocation
- [ ] Orchestrator: `Task` + MCP tools, all agents registered, env model, `outputFormat`, `safeParse`, graceful failure
- [ ] `withRetry`, `withTimeout`, rate limiter implemented, exported, and integrated
- [ ] CLI validates args, PR number, auth, model; friendly errors; writes 3 formats
- [ ] Integration evidence for `octocat/Hello-World` 1 (code comment or log)
- [ ] 9 reports present, populated, valid JSON, MD readable, HTML renders
- [ ] No secrets in code or committed `.env`
- [ ] README with setup and usage
- [ ] Submitted before **November 3, 2026**
