# Study Guide — Harness Engineering with Claude and Claude Code

A condensed review of all 16 lessons, organized the way the course builds up: **foundations → the four systems → the capstone**. For full detail on any topic, open that module's notes file and its *Exercise & Reflection Review* section.

## Contents

- [Part A — Foundations](#part-a--foundations)
  - [A1. Choosing models (L2–3)](#a1-choosing-models-l23)
  - [A2. Designing agents (L4–5)](#a2-designing-agents-l45)
  - [A3. The Claude Agent SDK (L6–7)](#a3-the-claude-agent-sdk-l67)
  - [A4. Claude Code (L10–11)](#a4-claude-code-l1011)
  - [A5. Claude Skills (L12–13)](#a5-claude-skills-l1213)
- [Part B — The four systems](#part-b--the-four-systems)
  - [B1. System 1: Agentic loop (L8)](#b1-system-1-agentic-loop-l8)
  - [B2. System 2: Context strategy (L9)](#b2-system-2-context-strategy-l9)
  - [B3. System 3: Claude Code config (L14)](#b3-system-3-claude-code-config-l14)
  - [B4. System 4: Layer 3 orchestration (L15)](#b4-system-4-layer-3-orchestration-l15)
- [Part C — Principles that run through the whole course](#part-c--principles-that-run-through-the-whole-course)
- [Part D — Reference tables](#part-d--reference-tables)
- [Part E — Self-check questions](#part-e--self-check-questions)
- [Part F — Final checklist before submitting the capstone](#part-f--final-checklist-before-submitting-the-capstone)

---

# Part A — Foundations

## A1. Choosing models (L2–3)

| Tier | Nickname | Use for | Avoid for |
|---|---|---|---|
| **Haiku** | Sprinter | Real-time, high-volume, simple work: moderation, classification, routing | Deep multi-step reasoning |
| **Sonnet** | Workhorse | Most production work: summaries, extraction, drafting, everyday coding | — (the recommended starting point) |
| **Opus** | Strategist | Complex analysis, strategy, architecture, multi-system debugging | Simple, high-volume tasks (too slow and costly) |

- **Three axes:** intelligence (SWE-bench as a proxy), speed (latency), cost (per token). Moving up the tiers raises cost and latency.
- **Smart routing:** match each task to the cheapest model that does it well. The course claims savings of **80%+**.
- **Two myths:** "bigger is always better" and "cost is the only difference" (latency matters to users).
- **L3 lesson:** simple ticket → Haiku with a closed output set ("respond with only LOW / MEDIUM / HIGH / URGENT"). Moderate → Sonnet with 4-field extraction. Complex → Opus with a persona and a structured plan. Running all three on the same ticket isolates the model variable.

## A2. Designing agents (L4–5)

**The loop:** **Perceive → Reason → Act**, and the result (feedback) becomes the next perception.

**Components:** goal · tools · memory · reasoning engine (the LLM) · **human collaborator**, who supervises and relies on transparent reasoning.

| Pattern | When |
|---|---|
| Single-agent | Linear task, nothing to parallelize |
| Multi-agent | Several specialties or independent subtasks (sequential pipeline or parallel) |
| Hierarchical | A manager decomposes the goal and delegates to workers or sub-orchestrators |

*Why give each agent a single responsibility?* It makes testing, debugging, and scaling easier. It is a design choice, not an API rule, and it means more agents, not fewer.

**L5 reference design (5,000+ tickets a day, 1-hour enterprise SLA):**

```text
Triage(Haiku) → [Technical(Sonnet) ‖ Billing(Haiku) ‖ KB(Haiku)] → Routing(Haiku) → auto-reply | team | escalate
Escalation(Haiku) runs in the background on ticket age
```

Only the deep-analysis agent gets Sonnet. **Graceful degradation** handles failures:

| Failure | Fallback |
|---|---|
| Triage down | Round-robin to humans |
| CRM down | Treat every ticket as enterprise (fail safe) |
| Knowledge base down | Turn off auto-reply |
| Monitor crashes | A dead-man's switch raises an alert |

## A3. The Claude Agent SDK (L6–7)

```typescript
for await (const m of query({ prompt, options: { model, allowedTools: ["Read", "Write"] } })) {
  if (m.type === "result" && m.subtype === "success") raw = m.result;
}
```

- `query()` returns an **iterable stream** of messages, not a single answer. **The SDK runs the tool loop for you.**
- **Tools by risk:** read-only (`Read`, `Glob`, `Grep`) · modify (`Edit`, `Write`) · execute (`Bash`) · web (`WebSearch`, `WebFetch`) · specialized (`Task` for subagents, `Skill` for skills).
- **Least privilege:** a summarizer gets `Read`, never `Bash`.
- **Permission modes:** `default` (approve everything) · `acceptEdits` (edits auto-approved, shell still asks) · `bypassPermissions` (full autonomy, for trusted CI) · `plan` (no tool execution).
- **Prompt recipe (L7):** persona + task list + output template + tool instructions ("flag missing terms"). A good agent handles poor input by writing `[NOT SPECIFIED]` rather than inventing values.

## A4. Claude Code (L10–11)

- **An agent, not a chatbot:** it reads files, writes code, and runs commands.
- **Surfaces:** **CLI** (power use, CI/CD) · **IDE** (daily development) · **Web** (isolated, nothing to install).

| Mechanism | Location | Role | Loads |
|---|---|---|---|
| `CLAUDE.md` | root or `.claude/` | Project context | Every session |
| Subagent | `.claude/agents/*.md` | A focused specialist with restricted tools and its own context | When delegated to (its `description` decides) |
| Skill | `.claude/skills/<n>/SKILL.md` | Method and expertise | When the request matches its `description` |
| `settings.json` | `.claude/` | Permissions and security | Always |

**L11 flow:** the request matches a skill → the skill's method makes a plan → the plan delegates to subagents → the main agent synthesizes using the skill's template. Use `/agents` and `/skills` to confirm what loaded.

## A5. Claude Skills (L12–13)

| | Skill | Tool | System prompt |
|---|---|---|---|
| Role | Teaches **how to think** | **Does** something | Sets general behavior |
| Active | Only when relevant | When called | Always |

- **Anatomy:** YAML frontmatter (`name`, **`description`**, the most important field) plus a Markdown body (rules, checklists, contrasting examples). Write the body the way you'd explain it to a smart new colleague.
- **Loading skills in the SDK (L13), all four required:** `cwd` = the folder that contains `.claude/` · `settingSources: ["project"]` · `"Skill"` in `allowedTools` · a `description` that matches the request.
- **Structured output:** a Zod schema → `zodToJsonSchema(..., {$refStrategy:"root"})` → `outputFormat: {type:"json_schema", schema}` → `safeParse(message.structured_output)`. Keep the skill's described format **in sync** with the schema.

---

# Part B — The four systems

## B1. System 1: Agentic loop (L8)

**One sentence:** *the harness owns the loop, the model owns the decision, and `stop_reason` is the only signal between them.*

**The loop contract (`claims_intake/loop.py`, `run`)**

| `stop_reason` | Action |
|---|---|
| `end_turn` | Append the assistant turn and **return** `FinalState` |
| `tool_use` | Append the assistant turn, run **every** `tool_use` block, append **one** user turn of `tool_result`s (matched by `tool_use_id`), then `continue` |
| anything else | **Raise** `UnexpectedStopReason` naming the turn and value. Never retry silently |

- **Trace (written every turn, before the triage):** `turn`, `stop_reason`, `tool_calls`, `latency_ms`, `input_tokens`, `output_tokens`.
- **Safety net:** a configuration-sourced **`Budget`** (tokens and wall-clock time), **not** a turn cap.

**Tools = the model's action space (7 in total)**

| Fact-gathering / classification | Clarification | Terminal |
|---|---|---|
| `lookup_policy`, `record_claim_fact`, `classify_claim`, `assess_severity` | `request_clarification` (`ambiguity_between`: enum, `minItems: 2`) | `route_to_adjuster`, `escalate_to_human` (both start with a double-terminal guard) |

- **Schema rules:** the description says *what / returns / when*. Mark required only what the dispatcher truly needs. Every category field is an `enum`.
- **Graceful Tool Failure:** return `{"is_error":true, "error_category":"permanent|transient", "is_retryable":bool, "message":…}`. **Errors belong in the conversation**, because that's the only place the model can react to them.

**Four AST audits (decision logic must stay out of Python)**

1. No `"done" in text`
2. No integer-literal iteration cap
3. `stop_reason` drives the loop (a `while` that exits through `return`/`raise`)
4. No `claim_type == "…"` branching

**Dynamic decomposition vs prompt chaining**

- Chaining = a fixed plan.
- Dynamic = the next step comes from what was just learned. In `claim_03`, the model asks "source of the water?" on its own. In `claim_06`, it escalates at about 0.45 confidence.
- The **system prompt is the policy:** claim-type edge cases, severity cues, the process steps, route at ≥ 0.6 with severity set, and "`NO_RESPONSE` means commit or escalate".

**Pitfalls:** reading text to stop · one user turn per tool · retrying on `max_tokens` · `while turn < 10` · raising in dispatchers · a Python `if confidence < 0.6` · the guard placed after validation · case-sensitive clarification matching.

## B2. System 2: Context strategy (L9)

**One sentence:** *send less, lose nothing that matters.*

| Step | File | Model? | Contract |
|---|---|---|---|
| 1 Prune | `pruner.py` | ❌ (no `anthropic` import) | 57 → **5** fields in tuple order; raise `PrunerMissingFieldError`; never `.get()` |
| 2 Case facts | `case_facts.py` | ✅ once | **12** fields; prompt says "null, DO NOT invent", copy tokens verbatim, JSON only; `_parse_json`; three-way guard → `CaseFactExtractionError`; audit log |
| 3 Compress | `tokens.py`, `compressor.py`, `run.py` | ✅ per resolved segment | **One counter** (`count_tokens` endpoint or heuristic) with a `methodology()` string; outcome → 3–6 facts → resolution, ≤ 500 tokens; **refuse to summarize the active segment**; active text byte-exact; `budget.json` (6 keys, sections sum to the total) |
| 4 Assemble | `assemble.py` + README | ❌ | `# Case Facts` → `# Resolved: Refund inquiry` → `# Resolved: Subscription cancellation` → `# Active issue: Payment-method update` (all level 1, active body unchanged) |

**Why this layout:** attention is strongest at the start and end, weakest in the middle (**lost in the middle**). The anchors sit at the edges; the compressible material goes in the middle.

**Proof it works:** `budget.json` shows **≥ 50%** reduction · `eval.jsonl` shows **≥ 5/6** · `eval_control.jsonl` (case facts removed) → **Q6 fails**, because `in_progress` exists only in the case-facts block.

**Five-layer context window:** 5 system prompt · 4 CLAUDE.md · 3 memory / scratchpad · **2 conversation history (this project)** · 1 current turn.

**Diagnosis**

| Symptom | Cause |
|---|---|
| `None` values reach the agent | Pruner used `.get()` |
| Q1 and Q6 fail | Extraction isn't validated |
| Q3 and Q4 fail | The active segment was summarized |
| Control Q6 *passes* | The header isn't exactly `# Case Facts` |

## B3. System 3: Claude Code config (L14)

| Artifact | Path | Why there |
|---|---|---|
| Root context | `./CLAUDE.md` (< 200 lines) | Universal rules, shared through git |
| Standards | `.claude/standards/*.md` via `@path` | Keeps the entry point short (48 lines, not 800) |
| Path rules | `.claude/rules/*.md` + `paths:` glob list | Load only for matching files; globs cut across directories |
| `/review` | `.claude/commands/review.md` | Standard team workflow, read-only |
| `/deploy-check` | `.claude/skills/deploy-check/SKILL.md` + `context: fork` | Verbose work isolated; only the verdict comes back |
| Decision doc | `docs/plan-mode-vs-direct-execution.md` | Shared vocabulary for choosing a mode |
| Personal | `~/.claude/…` | **Never shared** |

- **Cross-cut:** `src/components/Cart/Cart.test.tsx` matches **both** `react.md` (`src/components/**/*`) and `tests.md` (`**/*.test.tsx`).
- **`/review` refinement levers:** explicit must-report vs skip categories · 2 worked I/O examples · an interview step that asks before judging · bundle interacting findings, report independent ones separately. Tools: `Read`, `Grep`, `Glob`, `Bash(git diff:*)`… and **never bare `Bash`**, `Edit`, or `Write`.
- **`/deploy-check`:** checks for uncommitted changes, migrations, and CI, each with Detect / Pass / Fail. The rubric: *on demand / forked / task-specific → skill; always loaded / universal → CLAUDE.md.* The `context: fork` setting is the skill-level analog of *Branching Reality* (`fork_session`). Personal variants go in `~/.claude/skills/deploy-check-strict/`.

**Choosing a mode**

| Mode | Use when | Repo example |
|---|---|---|
| Plan | Multi-file, architectural, several approaches (prevents rework) | Extracting a shared cart hook from 3 components |
| Direct | One sentence, predictable diff | Add `min: 0` validation in `handle` |
| Explore | Verbose discovery; write a scratchpad file | Find all `processRefund` call sites → `tmp/refund-callsites.md` |
| Combined | Unknown scope, then a mechanical edit | Rename `findById` → `getById` |

**Traps:** a bare-string `paths:` · `*.test.tsx` without `**/` · Markdown links instead of `@` · unquoted values containing colons · putting team rules in `~/.claude/` · citing the Playbook for `context: fork` or plan mode (Knight-Webb comes from the Module 8 curriculum table) · backticked paths that don't exist.

## B4. System 4: Layer 3 orchestration (L15)

**One sentence:** *each session is ephemeral, so continuity lives on disk, and the model only sees what needs judgment.*

| Tier | Storage | Access | Contract |
|---|---|---|---|
| Hot | `hot_state.json` (Pydantic, frozen) | Every call | **< 5,120 B**; 4 fields; `max_length=20` (not `max_items`); atomic write: temp file in the same directory → `flush` + `fsync` → `os.replace` |
| Warm | SQLite `defects` + index `idx_defects_shift_ts` | Filtered queries | `WHERE ts > ? ORDER BY ts DESC LIMIT ?`, **SQL only** |
| Cold | `cold/YYYY-MM.md` | Rarely, by humans | Totals and top 3 components; empty months still written |

- **Push work down:** dedup, counting, and filtering happen in SQL or Python. Summaries and root-cause judgment go to the model. `gather_new_defects` is **one line**, checked by an AST scan.
- **Invocation shapes:** `thin` (just the prompt) · `rich` (hot state + new defects + report request; ≤ 4,000 chars) · `resumed` (prior findings + new since the last step). **Exactly one** `client.complete` per shift.

**Crash recovery**

- **Manifest:** `open("ab")`, write the encoded line, `flush`, `fsync`. `complete` = the last step is named `"complete"`.
- **`decide`** (check in this order): no steps → fresh · complete → fresh · incomplete and **≤ 30 min** old → **resume** · otherwise fresh, with a summary injected. 30 min ≈ 1/16 of an 8-hour shift; exactly 30:00 resumes (`<=`).

**Forks**

| Guarantee | Mechanism |
|---|---|
| Shared baseline | `shutil.copyfile`; the base stays byte-identical |
| Isolation | Per-fork `scratchpad.jsonl` |
| Safe merge | Every write goes through `Scratchpad.append` |

Test contamination by **content**, not by comparing paths.

**Pitfalls:** `os.rename` (fails on Windows) · no `fsync` · reading `row[0]` of `EXPLAIN` (the index is in `detail`) · filtering in Python · two model calls per shift · `"a"` instead of `"ab"` · `<` instead of `<=` · a missing empty-manifest branch · bypassing `Scratchpad.append`.

---

# Part C — Principles that run through the whole course

| Principle | Where you saw it |
|---|---|
| **Let the model decide; let code enforce.** Judgment lives in prompts and tools; guarantees live in code and config | S1 audits and guards · S2 strict guards · S3 allowlists and validator · S4 byte budget and one-call assertion |
| **Least privilege** | L6 `allowedTools` · L11 restricted subagents · S3 read-only `allowed-tools` |
| **Fail loudly; don't fill gaps** | S1 raise on unknown stop reason · S2 `PrunerMissingFieldError`, `CaseFactExtractionError` · L7 `[NOT SPECIFIED]` |
| **Errors are data the model can read** | S1 Graceful Tool Failure |
| **Descriptions are interfaces** | Tool descriptions (S1) · skill and subagent `description` (L11–13) |
| **Do deterministic work in code** | S2 pruning · S4 SQL filtering and dedup |
| **Put context where attention is** | S2 layout · S3 path-scoped loading · S4 tiny hot state |
| **Isolate verbose work** | S3 `context: fork`, Explore · S4 forks · L10 subagents |
| **Durable progress** | S4 atomic write, `fsync`, manifest · S3 scratchpad pattern |
| **Prove it with artifacts and tests** | Traces, `budget.json`, eval and control runs, validator `OK`, 128 tests in total |

### The three layers (for the capstone synthesis)

| Layer | Meaning | Example files |
|---|---|---|
| **Model** | The Claude call and its signal | `claims_intake/loop.py` (`messages.create`, `stop_reason`) · `shift_monitor/client.py` |
| **Harness** | Everything around one agent: loop, tools, context, config | `claims_intake/loop.py`, `tools.py` · `retail_context/assemble.py` · `.claude/` |
| **Orchestration** | Sessions over time: state, recovery, forks | `shift_monitor/pipeline.py`, `recovery.py`, `fork.py` |

*These are suggested mappings. Verify each file in your workspace before citing it.*

---

# Part D — Reference tables

### Commands

| Purpose | Command |
|---|---|
| S1 run | `python -m claims_intake.run --all` |
| S2 run | `python -m retail_context.run --all` |
| S3 validate | `python -m ecommerce_team_config .` (or `ecommerce-team-config .`) |
| S4 seed + run | see Project-Guide Task 5 · `python -m shift_monitor run-shift --shift C --warm-db data/warm.sqlite --since 2026-04-01T00:00:00Z --recorded-response fixtures/recorded_responses/shift_C_2026-04-30.json` |
| Tests | `pytest tests/ -v` (inside each system's own venv) |
| Vocareum key | `export ANTHROPIC_API_KEY=voc-…` + `export ANTHROPIC_BASE_URL=https://claude.vocareum.com` |

### Numbers

| Number | Meaning |
|---|---|
| 30 / 30 / 35 / 33 | Test counts for S1–S4 (128 total) |
| 0.6 | S1 route threshold (in the prompt) |
| 7 · 4 · 8 | S1 tools · AST audits · fixture claims |
| 57 → 5 · 12 · 500 · 50% · 5/6 | S2 pruning · case facts · summary cap · reduction target · eval target |
| 13 → 21 → 28 → 35 · < 200 | S3 test progression · CLAUDE.md line limit |
| 5,120 B · 20 · 4,000 · 1 · 30 min · 17/40 | S4 hot budget · hashes · prompt cap · calls per shift · staleness window · demo defects |
| $1–$5 | Cost of all capstone live runs |

---

# Part E — Self-check questions

*Answers are in the module notes indicated.*

1. Why must `max_tokens` raise instead of return? *(M8)*
2. Why do all `tool_result` blocks go in one user turn? *(M8)*
3. Name the four AST audits. *(M8)*
4. Why is the 0.6 threshold in the prompt rather than in Python? *(M8)*
5. Why does `ambiguity_between` require at least 2 items? *(M8)*
6. Why is the pruner forbidden from importing `anthropic`? *(M9)*
7. What three conditions make a case fact "missing"? *(M9)*
8. Why must every token measurement use the same counter? *(M9)*
9. Why is the active segment kept byte-exact, and why at the bottom? *(M9)*
10. Which eval question fails in the control run, and why? *(M9)*
11. What can a path-scoped rule express that a directory CLAUDE.md can't? *(M14)*
12. Why is bare `Bash` forbidden in `/review`? *(M14)*
13. What does `context: fork` give you that a CLAUDE.md section can't? *(M14)*
14. Which mode fits the `findById` → `getById` rename, and why? *(M14)*
15. Why `os.replace` and not `os.rename`? Why `fsync`? *(M15)*
16. Why is `gather_new_defects` a single line? *(M15)*
17. What does `decide` return at exactly 30:00, and why? *(M15)*
18. Why test fork contamination by content and not by path? *(M15)*
19. What four settings must be right to load a skill in the SDK? *(M13)*
20. Which permission mode executes no tools? *(M6)*

---

# Part F — Final checklist before submitting the capstone

- [ ] I can explain each system in one sentence (Part B headers)
- [ ] All four suites pass in **separate venvs** (30 / 30 / 35 / 33)
- [ ] Evidence captured: S1 `summary.md` + trace · S2 `budget.json`, `eval.jsonl`, `eval_control.jsonl` · S3 `OK` + `.claude/` · S4 shift output + `hot_state.json` size
- [ ] `notes.md` lists my run IDs and every number I'll cite
- [ ] The brief cites **my own** artifact in **every** answer
- [ ] Synthesis covers the three layers in named files, deterministic vs prompt examples, and S2 vs S4 context management with numbers
- [ ] Zip layout: `system1/ … system4/` + the brief, no wrapper folder
- [ ] Deadline confirmed in the classroom
