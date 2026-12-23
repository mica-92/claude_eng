# Glossary — Harness Engineering with Claude and Claude Code

Every key term across the 16 modules, A–Z, with a plain-language definition. Each term is tagged with the module(s) that teach it (**M#**) and a course **theme**:

`MODEL` Model selection · `DESIGN` Agent design · `SDK` Claude Agent SDK · `LOOP` Agentic loop & tools · `CONTEXT` Context engineering · `CODE` Claude Code configuration · `SKILL` Skills · `ORCH` Layer 3 orchestration · `ENV` Course environment

A [quick-reference table of numbers and facts](#quick-reference-numbers-and-facts-to-memorize) is at the end.

---

## @–B

**`@`-import directive** — A line in `CLAUDE.md` with `@` immediately followed by a path (`@.claude/standards/api.md`). It pulls that file in as always-loaded context. A Markdown link `[x](path)` renders but does **not** import. *M14 · CODE*

**`acceptEdits`** — Agent SDK permission mode that auto-approves low-risk file edits but still asks before powerful actions such as shell commands. *M6 · SDK*

**Action** — The stage of the loop where the agent executes, usually by calling a tool. *M4, M6 · DESIGN*

**Active segment** — The unresolved thread in a conversation (here, the payment-method update). It is kept **byte-exact** and never summarized. *M9 · CONTEXT*

**Agent** — An AI system that takes actions with tools to complete tasks, rather than only producing text. *M7, M10, M13 · DESIGN*

**Agent architecture** — A blueprint for an intelligent system that solves multi-step problems autonomously. *M5 · DESIGN*

**Agentic AI / agentic system** — A system that autonomously decides and acts across multiple steps toward a goal, using tools and iterating. *M4, M5 · DESIGN*

**Agentic assistant** — An AI that uses deep project context to reason, plan, and act, such as Claude Code. *M10 · CODE*

**Agentic loop** — The repeating cycle of perceive → reason → act. In code it is the send → inspect `stop_reason` → execute tools → thread results back loop. *M6, M8 · LOOP*

**Agentic workflow** — The sequence of autonomous, tool-using, iterative steps an agentic system follows. *M5 · DESIGN*

**`allowed-tools`** — Frontmatter list in a slash command or skill. Anything not listed is denied while it runs. Keep it read-only by construction. *M14 · CODE*

**`allowedTools`** — Agent SDK `query()` option listing the tools an agent may use. This is how you apply least privilege. *M6, M7, M13 · SDK*

**Anti-pattern audit (AST audit)** — Static tests that parse source into an abstract syntax tree and fail if a forbidden structure appears, even in code paths no test executes. *M8 · LOOP*

**Architect's Playbook** — A course reference that documents patterns such as *Branching Reality* (`fork_session`). It does **not** document `context: fork` or plan mode. *M14 · CODE*

**`argument-hint`** — Frontmatter field showing how to pass arguments to a command or skill. Quote it if the value contains a colon. *M14 · CODE*

**`ambiguity_between`** — Required `request_clarification` parameter (`enum` claim types, `minItems: 2`) that forces the model to name the candidates it's trying to tell apart. *M8 · LOOP*

**Atomic write** — Write to a temp file in the same directory, `fsync`, then `os.replace` over the target. A crash leaves either the old file or the new one, never a partial file. *M15 · ORCH*

**`budget.json`** — An auditable artifact recording the token-counter methodology, baseline, assembled total, reduction %, per-section counts, and compression API usage. *M9, M16 · CONTEXT*

**Budget (`Budget` class)** — Configuration-sourced cap on token spend and wall-clock time that raises `BudgetExceeded`. It is the correct safety net instead of a turn-count cap. *M8 · LOOP*

**Bundling (interacting vs. independent)** — Review rule: findings that share one fix are bundled into one message; unrelated findings are reported separately. Heuristic: "if fixing A changes the code B references, they interact." *M14 · CODE*

**`bypassPermissions`** — Agent SDK permission mode giving full autonomy within the allowed tools. For trusted automated environments. *M6 · SDK*

**Branching Reality** — Playbook pattern of forking a session (`fork_session`) to explore alternatives in isolation. `context: fork` is its analog at the skill layer. *M14, M15 · ORCH*

## C

**Case Facts block** — A 12-field structured Markdown block (`# Case Facts`) extracted once and placed at the **top edge** of the context. It survives compression. Nicknamed the "scratchpad". *M9 · CONTEXT*

**`CaseFactExtractionError`** — Raised when any required case fact is absent, `null`, or an empty string (the three-way guard). *M9 · CONTEXT*

**CLAUDE.md** — Markdown file of project context that Claude Code reads at the start of every session. Project-level files are version-controlled and shared. *M10, M11, M14 · CODE*

**Claude Agent SDK** — TypeScript/Python library for building autonomous agents. It runs the tool-use loop for you. Entry point: `query()`. *M6, M7, M12, M13 · SDK*

**Claude Code** — Anthropic's agentic coding tool that reads files, writes code, and runs commands. Available as a CLI, an IDE extension, and on the web. *M10 · CODE*

**Cold tier** — Rarely read, human-oriented storage (monthly Markdown rollups). *M15 · ORCH*

**Combined workflow** — Plan mode to investigate scope, then direct execution for the mechanical edit (for example, the `findById` → `getById` rename). *M14 · CODE*

**Configuration** — Building a system of specialized assistants from text files (`CLAUDE.md`, agents, skills) instead of one giant prompt. *M11 · CODE*

**`context: fork`** — Skill frontmatter field that runs the skill in a forked sub-agent, so only its structured result returns to the main session. *M14 · CODE / SKILL*

**Context-window anatomy (five layers)** — From top to bottom: 5 system prompt, 4 project boot file (CLAUDE.md), 3 memory/scratchpad, 2 conversation history, 1 current turn. Module 9 works on Layer 2. *M9 · CONTEXT*

**Coherent budget** — All token measurements go through one counter, so per-section counts add up to the total. *M9 · CONTEXT*

**Crash recovery** — Writing durable progress after every meaningful step (the manifest), then deciding to resume or start fresh on restart. *M15 · ORCH*

## D–E

**`default` (permission mode)** — The most restrictive Agent SDK mode: every action needs explicit approval. *M6 · SDK*

**Dead-man's switch** — A monitor that alerts when a component *stops checking in*, used to watch the escalation agent. *M5 · DESIGN*

**`description` (frontmatter)** — The text Claude reads to decide whether a skill or subagent matches a request. The most important field for activation. *M11, M12, M13 · SKILL*

**Direct execution** — Edit immediately. For simple, well-scoped changes where you can predict the diff. *M14 · CODE*

**Dynamic decomposition** — The next step emerges from what the agent just learned (for example, an unplanned clarification turn). Contrast with prompt chaining. *M8 · LOOP*

**`end_turn`** — The `stop_reason` meaning the model is done. **The only legitimate loop exit.** *M8 · LOOP*

**Escalation (`escalate_to_human`)** — Terminal tool that hands a case to a human with a structured summary when confidence is too low. *M8 · LOOP*

**Explore sub-agent** — Claude Code sub-agent that isolates verbose discovery and returns a summary, often writing findings to a scratchpad file. *M14 · CODE*

## F–G

**Failure mode analysis** — Listing each component's possible failures, their impact, and mitigations, aiming for graceful degradation. *M5 · DESIGN*

**Feedback** — The result of an action. It becomes the next perception in the loop. *M4 · DESIGN*

**Fork (state fork) / `fork_for_hypothesis`** — Copy the hot state into `forks/<id>/` to explore a hypothesis from a shared baseline without touching the base file. *M15 · ORCH*

**`fork_session`** — The SDK's session-fork primitive (Layer 2). Module 15 reproduces its semantics at Layer 3 with files. *M14, M15 · ORCH*

**`fsync`** — OS call that forces buffered bytes to disk. Required for real durability. *M15 · ORCH*

**Frontmatter** — YAML metadata at the top of a skill, command, agent, or rule file (`name`, `description`, `paths`, `allowed-tools`, …). *M11–M14 · SKILL / CODE*

**Goal** — An agent's objective, or its definition of success. *M4 · DESIGN*

**Graceful degradation** — Keep operating with reduced functionality instead of failing completely. *M5 · DESIGN*

**Graceful Tool Failure** — Tool errors returned as JSON (`is_error`, `error_category`, `is_retryable`, `message`) rather than raised, so the model can read them and adapt. *M8 · LOOP*

## H–L

**Haiku** — The fastest, cheapest Claude tier ("the sprinter"), for high-volume simple tasks. *M2, M3 · MODEL*

**Harness / harness engineering** — The loops, tools, context strategies, and configuration that turn a model into a reliable product. *M1 · LOOP*

**Hierarchical (agent pattern)** — A manager or orchestrator agent decomposes a goal and delegates to worker agents. *M4 · DESIGN*

**Hot tier / `HotState`** — A small (< 5,120-byte) JSON state file read on every session. Pydantic-typed and written atomically. *M15 · ORCH*

**Human collaborator** — The person who defines goals, provides tools, and supervises. Agents are built for collaboration, not full autonomy. *M4 · DESIGN*

**IDE extension** — The Claude Code surface inside an editor such as VS Code, aware of the active project. *M10 · CODE*

**Interview pattern** — The reviewer asks clarifying questions *before* reporting when the author's intent is ambiguous. *M14 · CODE*

**Invocation shape (thin / rich / resumed)** — Three structurally distinct prompt builders: thin (prompt only), rich (hot state + new items + output request), resumed (prior partial findings + new items since the last step). *M15 · ORCH*

**Latency** — The delay between a request and the response. *M2 · MODEL*

**Least privilege (principle of)** — Give an agent only the tools its task needs. *M6, M7, M14 · SDK / CODE*

**Lost in the middle** — Long-context attention is strongest at the start and end and weakest in the middle, so anchors go at the edges. *M9 · CONTEXT*

## M–O

**Manifest (incremental)** — An append-only JSON-lines log of steps written with binary append + `fsync`. `complete` is true only if the last step is named `"complete"`. *M15 · ORCH*

**`max_tokens` (stop reason)** — The model was cut off. It's an unplanned state, so **raise**; don't retry silently or treat it as done. *M8 · LOOP*

**Memory** — An agent's ability to recall past information to keep context. *M4 · DESIGN*

**`/memory`** — Claude Code command showing which configuration files actually loaded. The first troubleshooting step. *M14 · CODE*

**Model routing / smart routing** — Send each task to the cheapest model that can handle it. *M2, M3 · MODEL*

**Multi-agent (pattern)** — Several specialized agents collaborate, often in parallel. *M4, M5 · DESIGN*

**`NO_RESPONSE`** — The clarification reply when the claimant can't answer. The prompt rule is to commit or escalate, not re-ask. *M8 · LOOP*

**Opus** — The most capable Claude tier ("the strategist"), for deep multi-step reasoning. Slower and more expensive. *M2, M3 · MODEL*

**`os.replace`** — Cross-platform atomic rename that overwrites the target. `os.rename` fails on Windows if the target exists. *M15 · ORCH*

**`outputFormat`** — Agent SDK option that constrains the final output to a JSON schema (structured output). *M13 · SDK*

## P–R

**Path-scoped rule** — A `.claude/rules/*.md` file with a `paths:` glob list in its frontmatter. It loads only when Claude edits a matching file, and globs can cut across directories. *M14 · CODE*

**Perception** — The input stage of the loop: observing the environment and the current state. *M4, M6 · DESIGN*

**Perception-Reasoning-Action loop** — The core continuous cycle of an agent. *M4 · DESIGN*

**Permission modes** — Agent SDK autonomy settings: `default`, `acceptEdits`, `bypassPermissions`, `plan`. *M6 · SDK*

**Persistent block pattern** — Pull facts you can't lose into a structured block that sits above the compressible zone. *M9 · CONTEXT*

**`plan` (permission mode)** — Agent SDK mode with no tool execution: analyze and plan only (may use `AskUserQuestion`). *M6 · SDK*

**Plan mode (Claude Code)** — Investigate and propose before editing. For multi-file, architectural, multi-approach changes, because it prevents costly rework. *M14 · CODE*

**Prompt caching** — Reuse a large prompt prefix across calls for about 90% input savings. Writes cost about 1.25×, reads about 0.1×. *M1 · MODEL*

**Prompt chaining** — A fixed pipeline of prompt steps decided up front. Right when the next step doesn't depend on earlier findings. *M8 · LOOP*

**Pruning (tool-output)** — Deterministic, code-only selection of the fields a decision needs (57 → 5). No model call. *M9 · CONTEXT*

**Push work down the stack** — Do filtering, counting, dedup, and time math in SQL or Python; save the model for judgment. *M15 · ORCH*

**`query()`** — Agent SDK entry point. It takes a prompt and options and returns an **iterable stream of messages**. *M6, M7, M13 · SDK*

**Reasoning** — The thinking stage of the loop: analyze, plan, choose the next action. *M4, M6 · DESIGN*

**Reasoning engine** — The LLM at the core of an agent. *M4 · DESIGN*

**`recovery.decide`** — Three-branch rule: empty → fresh; complete → fresh; incomplete and ≤ 30 min old → resume; otherwise fresh. *M15 · ORCH*

**`request_clarification`** — Tool for asking the claimant one focused question when the claim type is ambiguous. *M8 · LOOP*

**Resolved segment** — A finished conversation thread. Safe to summarize into outcome / 3–6 facts / resolution. *M9 · CONTEXT*

**Reusable skills** — Domain knowledge or methods packaged so they apply automatically when relevant. *M11 · SKILL*

**`/review` command** — The project-scoped, read-only slash command codifying the team's PR checklist. *M14 · CODE*

**`route_to_adjuster`** — Terminal tool that routes a classified claim to a queue. Needs classification and severity set; guards against a double terminal call. *M8 · LOOP*

## S

**Scratchpad (pattern)** — Writing findings to a file so they survive context or session boundaries (for example `tmp/refund-callsites.md`, `scratchpad.jsonl`). Also the nickname for the Case Facts block. *M9, M14, M15 · CONTEXT / ORCH*

**`Scratchpad.append`** — The single durable, typed append path. Merges must go through it. *M15 · ORCH*

**`settingSources`** — Agent SDK option telling it where to load configuration from. `["project"]` loads `.claude/skills/` from `cwd`. *M13 · SDK*

**Single-agent (pattern)** — One agent handles every step. Best for linear tasks with no benefit from parallelism. *M4 · DESIGN*

**Skill** — A Markdown file (`SKILL.md`) that teaches *how to think* about a task. It loads on demand when its description matches. *M10, M12, M13, M14 · SKILL*

**Skill discovery** — Claude matching a request against skill descriptions to choose, and possibly combine, skills. *M13 · SKILL*

**Skill tool (`"Skill"`)** — Must be in `allowedTools` for an SDK agent to use loaded skills. *M6, M13 · SDK*

**Slash command (project-scoped)** — `.claude/commands/<name>.md`, shared through git. Personal commands live in `~/.claude/commands/`. *M14 · CODE*

**SLA (service-level agreement)** — A response-time commitment, such as 1 hour for enterprise tickets. *M5, M11 · DESIGN*

**Sonnet** — The balanced Claude tier ("the workhorse") and the recommended starting point for most production work. *M2, M3 · MODEL*

**Specialized AI agents / subagents** — Separate Claude instances with a focused mission, restricted tools, and their own context, defined in `.claude/agents/`. *M10, M11 · CODE*

**`stop_reason`** — Response field telling the harness what to do next: `end_turn` (return), `tool_use` (continue), anything else (raise). *M8 · LOOP*

**Structured output** — Constraining the response to a schema (JSON Schema, often from Zod) for predictable, parseable results. *M13 · SDK*

## T–Z

**Tiered state (hot / warm / cold)** — Storage matched to access pattern: every call / filtered query / rare human review. *M15 · ORCH*

**Token counter (canonical)** — One function (`tokens.count`) used for every measurement. It uses the `count_tokens` endpoint when a key is present and a length heuristic otherwise. *M9 · CONTEXT*

**Tokens** — The units of text models process. Pricing is per input and output token. *M2 · MODEL*

**`tool_result` / `tool_use`** — Message blocks. All `tool_result`s for one assistant turn go back in **one** user turn, matched by `tool_use_id`. *M8 · LOOP*

**Tools** — Functions that let an agent act (read files, call APIs, run commands). The tool set *is* the agent's action space. *M4, M6, M7, M8, M12 · LOOP / SDK*

**Trace** — One JSON record per turn (`turn`, `stop_reason`, `tool_calls`, `latency_ms`, tokens). The lifecycle artifact. *M8 · LOOP*

**Vocareum workspace** — The course's browser-based VS Code environment with a preloaded API key and base URL. *M1 · ENV*

**Warm tier** — Indexed SQLite storage queried by filter (`defects_since`). *M15 · ORCH*

**Web platform (Claude Code)** — An isolated, install-free browser environment for remote repos and investigations. *M10 · CODE*

**Zod / `zodToJsonSchema`** — TypeScript schema library, plus a converter (use `$refStrategy: "root"`) to produce JSON Schema for `outputFormat`. Validate with `safeParse`. *M13 · SDK*

---

## Quick reference: numbers and facts to memorize

| Fact | Value | Module |
|---|---|---|
| Smart-routing savings claimed | **80%+** cost | M2 |
| Prompt-caching savings / write / read cost | **~90%** / **~1.25×** / **~0.1×** | M1 |
| Minimum cacheable prefix; default TTL | **~1,024 tokens**; **5 min** (`"ttl": "1h"` option) | M1 |
| Permission modes | **default, acceptEdits, bypassPermissions, plan** | M6 |
| Support scenario | **5,000+** tickets/day, **4 h** average response, **1 h** enterprise SLA | M5 |
| Reference multi-agent design | **6** agents; **50,000+**/day, **5–10 s**/ticket, **> 98%** SLA, **~40%** auto-resolved | M5 |
| Claim types / severities | **4** (property_damage, theft, liability, auto) / **3** (low, medium, high) | M8 |
| Claims-intake tools | **7** (4 in Ex 2 + 3 in Ex 3) | M8 |
| AST anti-pattern audits | **4** | M8 |
| Route threshold (in the prompt) | confidence **≥ 0.6** + severity set | M8 |
| Escalation `structured_summary` | **6** required fields | M8 |
| Budget cap per claim | **500k** input tokens | M8 |
| Fixture run | **8** claims; reference **7** routed / **1** escalated; ~**$0.05** on Haiku 4.5 | M8 |
| `lookup_order` pruning | **57 → 5** fields | M9 |
| Case Facts fields | **12** | M9 |
| Summary cap / target; key facts | **≤ 500** / **~300** tokens; **3–6** bullets | M9 |
| `budget.json` keys | **6** | M9 |
| Transcript | **48** turns, **3** threads (2 resolved, 1 active) | M9 |
| Eval | **≥ 5/6** pass; control: **Q6** fails | M9, M16 |
| Context reduction target | **≥ 50%** | M16 |
| Root `CLAUDE.md` size | **< 200** lines (solution: 48) | M14 |
| Config tests per exercise | **13 → 21 → 28 → 35** | M14 |
| `/review` allowed-tools (solution) | **10** read-only entries | M14 |
| Deploy-check | **3** checks, each Detect / Pass / Fail | M14 |
| Hot-state budget | **5,120** bytes (< 5 KB); `recent_defect_hashes` ≤ **20** | M15 |
| Rich prompt cap | **≤ 4,000** characters | M15 |
| Claude calls per shift | **exactly 1** | M15 |
| Staleness threshold | **30 min** (~1/16 of an **8 h** shift); **`<=`** → 30:00 resumes | M15 |
| Orchestrator tests per exercise | **9 → 15 → 29 → 33** | M15 |
| Shift C demo | **17** of **40** defects | M16 |
| Capstone test counts | **30 + 30 + 35 + 33** | M16 |
| Capstone live cost | ~**$1–$5** | M16 |
| `anthropic` versions pinned | **0.39.0** and **0.69.0** (separate venvs) | M16 |
| Vocareum base URL | `https://claude.vocareum.com` (without it a `voc-` key returns **401**) | M1, M16 |

> ⚠️ **Time-sensitive:** model IDs, prices, caching multipliers, SDK option names, and the LSP frontmatter schema reflect the course at export time. Verify them against current Anthropic documentation.
