# Glossary — Bounded Autonomy and Guardrails

*Plain-language definitions written from the course content. Tags: module(s) · theme.*
**Themes:** Orchestration · Agent SDK · Scoping & Contracts · Validation · Bounded Autonomy · Deterministic Enforcement · Production Utilities · Environment

---

| Term | Definition | Module(s) | Theme |
|---|---|---|---|
| `$refStrategy: 'root'` | `zodToJsonSchema` option the project calls critical for SDK compatibility when building `outputFormat`. | 03, 06 | Validation |
| `acquire` / `release` | Rate-limiter entry and exit: `acquire` waits for a concurrency slot and rate-limit room, then records the request; `release` frees the slot. | 06 | Production Utilities |
| `AgentDefinition` | Agent SDK object that configures a subagent: description, prompt, tools, model (plus options like disallowed tools and MCP servers). | 03, 06 | Agent SDK |
| `allowedTools` | `query()` option listing the tools the agent may use. Orchestrators need `Task`; the project adds MCP tools. | 03, 06 | Agent SDK |
| `agents` (option) | `query()` option that registers subagent definitions so the orchestrator can call them. | 03, 06 | Agent SDK |
| Allowlist (permissive) | A set of accepted tokens checked by substring, so qualified strings like `defect_type=SOLDER-BRIDGE` pass. | 04 | Validation |
| `ANTHROPIC_BASE_URL` | Env var pointing the SDK at a custom endpoint (Vocareum proxy). Leave unset/empty with a personal key. | 01, 06 | Environment |
| `ANTHROPIC_MODEL` | Env var naming the model; required by TS lessons and the project; must not be hardcoded in the orchestrator. | 03, 06 | Environment |
| `asyncio.gather` | Python call that awaits several coroutines together, so independent subagents share wall-clock time. | 04 | Orchestration |
| BANT | Sales qualification criteria: Budget, Authority, Need, Timeline. | 03 | Orchestration |
| Bounded autonomy | Letting agents decide within hard limits you control (caps, hooks, scoped tools). The course's central theme. | 01, 04, 05 | Bounded Autonomy |
| Bounded refinement loop | Detect a quality gap, re-investigate with a focused directive, stop at a hard cap. | 04 | Bounded Autonomy |
| Business error | A denied tool result marked `is_error=True`, `error_category="business"`, `is_retryable=False` so the model treats it as final. | 05 | Deterministic Enforcement |
| Claude Skills | Reusable domain expertise in `.claude/skills/` that agents invoke through the `Skill` tool. | 06 | Agent SDK |
| Compliance log | Engine record of every hook decision (tool, customer, decision, reason). | 05 | Deterministic Enforcement |
| Competing agents | Same task to several agents; an evaluator picks the best. Better ideas, more cost and latency. | 02 | Orchestration |
| Coordinator | The hub in hub-and-spoke: owns every cross-agent message. Same role as an orchestrator. | 04 | Orchestration |
| `coverage_gap` | Report agent's field flagging what the hypothesis misses; the refinement loop's trigger. | 04 | Bounded Autonomy |
| `Decimal` | Exact decimal number type; required for money (floats lose cents). | 05 | Validation |
| Description (subagent) | Statement of what a subagent is good at; the orchestrator reads it to pick a specialist. | 02, 03, 06 | Orchestration |
| Deterministic vs. probabilistic | Code checks always produce the same outcome; prompt-based compliance is a rate you can measure but not guarantee. | 05 | Deterministic Enforcement |
| Evaluator agent | Scores or ranks outputs from competing agents. | 02 | Orchestration |
| Exponential backoff | Retry delays that grow each attempt: `delayMs * 2^(attempt-1)`. | 06 | Production Utilities |
| Explicit invocation | Orchestrator prompt phrasing like "Use the code-quality-analyzer agent to…", more reliable than indirect wording. | 06 | Agent SDK |
| Handoff summary | Self-contained escalation payload for a human officer, built only from tool input and records. | 05 | Deterministic Enforcement |
| Hook | Deterministic check that runs around a tool call and returns a decision. | 05 | Deterministic Enforcement |
| Hook engine | Your own framework that registers and runs Pre/PostToolUse hooks and enforces decisions. | 05 | Deterministic Enforcement |
| `HookDecision` | Hook return value: allow, deny (with reason), or redirect (with target and payload). | 05 | Deterministic Enforcement |
| Hub-and-spoke | One coordinator in the center, specialist subagents around it, no subagent-to-subagent calls. | 04 | Orchestration |
| Hybrid pattern | Mix of parallel and sequential steps; how most real systems work. | 02 | Orchestration |
| Idempotent | Running it twice gives the same result as once. Required of the normalization hook. | 05 | Validation |
| Jitter | Random extra delay (0–100 ms in the project) added to backoff to avoid synchronized retries. | 06 | Production Utilities |
| Key family | Group of field names normalized the same way (monetary, timestamp, status). | 05 | Validation |
| KYC | Know Your Customer verification; the prerequisite before any money movement in Meridian Trust. | 05 | Deterministic Enforcement |
| Least privilege | Grant each agent only the tools its job needs. | 03, 04, 06 | Scoping & Contracts |
| `max_refinements` | Constructor cap on refinement rounds; default 1; negative rejected. | 04 | Bounded Autonomy |
| `maxTurns` | `query()` limit on agent turns; too low stops subagents spawning. | 03, 06 | Bounded Autonomy |
| MCP (Model Context Protocol) | Standard protocol for connecting agents to external tools (GitHub, ESLint in the project). | 06 | Agent SDK |
| MCP tool name | Pattern `mcp__<server>__<tool>`, e.g., `mcp__github__pull_request_read` (verify). | 06 | Agent SDK |
| `model: 'inherit'` | Subagent uses the orchestrator's model. | 06 | Agent SDK |
| `model_validate` | Pydantic call that checks a dict against a model's structure and raises `ValidationError`. | 04 | Validation |
| `model_validator(mode="after")` | Pydantic hook for cross-field/semantic rules; runs after field checks; must return `self`. | 04 | Validation |
| Multi-agent architecture | Divide-and-conquer design with specialist agents collaborating. | 02 | Orchestration |
| Normalization | Converting messy, mixed-format data into one canonical typed shape. | 05 | Validation |
| Orchestration pattern | How the orchestrator coordinates subagents (sequential, parallel, hybrid, advanced). | 02 | Orchestration |
| Orchestrator | Central agent that delegates tasks and manages workflow and state. | 02, 03, 06 | Orchestration |
| `outputFormat` | `query()` option `{ type: "json_schema", schema }` forcing a structured final answer. | 03, 06 | Validation |
| Parallel pattern | Independent subagents run at the same time; faster, harder to merge. | 02, 04 | Orchestration |
| Partial failure | One branch fails while others succeed; recorded (e.g., `partial_failures`) instead of crashing the run. | 04, 06 | Bounded Autonomy |
| `permissionMode` | Agent SDK setting for how tool permissions are handled; the project asks which suits CI/CD (verify modes). | 06 | Agent SDK |
| PostToolUse | Hook that runs after a tool returns and before the model sees the result. | 05 | Deterministic Enforcement |
| PreToolUse | Hook that runs before a tool executes; a deny means the tool never runs. | 05 | Deterministic Enforcement |
| Producer–reviewer | One agent creates, another gives actionable feedback, the producer revises. | 02, 04 | Orchestration |
| Prompt caching | Reusing a cached large prefix across calls to cut cost; verify via `cache_*_input_tokens`. | 01 | Environment |
| `Promise.race` | Resolves/rejects with whichever promise settles first; basis of `withTimeout`. | 06 | Production Utilities |
| Rate limiter | Controls request rate, token rate, and concurrency to avoid API throttling. | 06 | Production Utilities |
| Redirect | A hook decision that blocks a call **and** routes a payload to another workflow. | 05 | Deterministic Enforcement |
| `refinement_rounds` | Count of refinement rounds actually run, recorded on the final report. | 04 | Bounded Autonomy |
| `return_exceptions=True` | `gather` option that returns exceptions as values instead of cancelling siblings. | 04 | Bounded Autonomy |
| `ReviewReport` | The project's Zod schema for the aggregated report. | 06 | Validation |
| Right-sizing | Choosing cheaper/faster models for simpler subagents. | 02, 03 | Orchestration |
| Risk flags | Cheap deterministic rules: `over_threshold`, `cross_border`, `round_amount`, `dormant_account`. | 05 | Deterministic Enforcement |
| `safeParse` | Zod validation that returns success/error instead of throwing. | 06 | Validation |
| Scope fence | Prompt line forbidding another agent's work ("do not look up supplier information"). | 04 | Scoping & Contracts |
| `SCOPE_COVERAGE` | Map from each subagent to the one analysis dimension it owns; test-checked. | 04 | Scoping & Contracts |
| Scoped context / payload | Giving each subagent only the fields its scope needs. | 02, 04 | Scoping & Contracts |
| Sequential pattern | Agents run in order, each using the previous output; predictable, slower. | 02 | Orchestration |
| `Skill` tool | Tool that lets an agent invoke Claude Skills. Required in project subagents. | 06 | Agent SDK |
| Sliding window | Counting only events in the last N seconds (60 in the project) at every moment. | 06 | Production Utilities |
| State | Context and data passed between agents; agents don't keep it themselves. | 02 | Orchestration |
| Stateless | Not retaining memory between tasks. | 02 | Orchestration |
| `structured_output` | Field on the final `result` message holding the schema-shaped answer. | 03, 06 | Validation |
| Structured output | Forcing the final answer into a schema-conforming format. | 03, 04, 06 | Validation |
| Subagent | Specialist agent with its own prompt, tools, model, and description. | 02, 03, 04, 06 | Orchestration |
| `SubagentDefinition` | Lesson 4 dataclass: `name`, `system_prompt`, `allowed_tools`, `output_schema`. | 04 | Scoping & Contracts |
| Task tool | Built-in tool an orchestrator uses to spawn/delegate to a subagent. | 02, 03, 06 | Agent SDK |
| Thundering herd | Many clients retrying at once; prevented by jitter. | 06 | Production Utilities |
| Token bucket | Rate-limiting approach named in the project (combined with a sliding window). | 06 | Production Utilities |
| Vocareum | Udacity's cloud workspace; provides `voc-...` keys and a proxy base URL. | 01 | Environment |
| `withRetry` | Project helper: retry with exponential backoff + jitter, then `RETRY_EXHAUSTED`. | 06 | Production Utilities |
| `withTimeout` | Project helper: race the operation against a rejecting timer (`AGENT_TIMEOUT`). | 06 | Production Utilities |
| Zod | TypeScript-first schema declaration and validation library. | 03, 06 | Validation |
| `zodToJsonSchema` | Converts a Zod schema to JSON Schema for `outputFormat`. | 03, 06 | Validation |

---

## Quick reference — numbers and facts

| Fact | Value | Module |
|---|---|---|
| Vocareum base URL | `https://claude.vocareum.com` | 01 |
| Recommended models (course) ⏱️ | best: `claude-opus-4-7`; balance: `claude-sonnet-4-6`; cheapest: `claude-haiku-4-5-20251001` | 01 |
| Project `.env` model example ⏱️ | `claude-sonnet-4-5-20250929` | 06 |
| Caching costs ⏱️ | write ≈1.25×, read ≈0.1×; 5-min TTL default; `"1h"` option | 01 |
| L3 `maxTurns` | demo 10, solution 15 | 03 |
| L4 tests | 12 / 22 / 33 / 42 (+1 live) | 04 |
| L4 timing threshold | 2 × 300 ms < 450 ms | 04 |
| L4 refinement default | 1 | 04 |
| L5 transfer threshold | strictly > $10,000 | 05 |
| L5 suite | 50 tests; hook violations 0 | 05 |
| Project backoff | `delayMs * 2^(attempt-1)` + 0–100 ms | 06 |
| Rate-limit window | 60 s | 06 |
| Reports | 9 (PRs 1–3 × JSON/MD/HTML) | 06 |
| Overall score range | 0–100 | 06 |
| Deadline | November 3, 2026 | 06 |
