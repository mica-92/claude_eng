# Course Syllabus — Harness Engineering with Claude and Claude Code

**Program:** AI Engineering with Claude (Udacity) · **Section:** 1 of 4 · **Lessons:** 16 · **Graded by:** the capstone project (Lesson 16) against the classroom rubric

This syllabus covers *this course*: what each lesson teaches, how the lessons build into the four systems, what the project rubric asks for, and a study and work plan to finish. Everything comes from your lesson exports. No outside exam material is used.

## Contents

1. [Course facts](#1-course-facts)
2. [How the course is built](#2-how-the-course-is-built)
3. [Lesson-by-lesson syllabus](#3-lesson-by-lesson-syllabus)
4. [The four systems you build](#4-the-four-systems-you-build)
5. [Rubric map: what each lesson feeds into](#5-rubric-map-what-each-lesson-feeds-into)
6. [Key facts to know, by part](#6-key-facts-to-know-by-part)
7. [Study and work plan](#7-study-and-work-plan)
8. [Course resources](#8-course-resources)
9. [Known issues in the course content](#9-known-issues-in-the-course-content)

---

## 1. Course facts

| Item | Detail |
|---|---|
| Course | *Harness Engineering with Claude and Claude Code* |
| Definition | **Harness engineering**: the loops, tools, context strategies, and configuration that turn a model into a reliable product |
| Developed by | Udacity School of AI. Author: Abdellah Iraamane. Instructors: Kevin Blanco, Sufian Kaki Aslam |
| Prerequisites | Basic Python (functions, classes, venv/pip) · basic TypeScript (async/await, modules) · Node/npm · command line · Git · general LLM use · basic API concepts |
| Languages | **TypeScript** in the foundation lessons (Agent SDK, Skills) · **Python** in the four project lessons and the capstone |
| Environment | **Vocareum workspace** (browser VS Code with Claude Code and a budgeted API key) plus Udacity workspaces. Claude Code runs only in Vocareum |
| API key | `voc-…` key **plus** `ANTHROPIC_BASE_URL=https://claude.vocareum.com`. Without the base URL you get a 401 |
| Repositories | `udacity/cd14715-claude-code-classroom` (foundation lessons) · `udacity/cd15315-Claude-AI-Engineer-Harness-Engineering` (projects and capstone) |
| Assessment | Capstone: run four reference systems, submit evidence, and write a reflection brief graded by rubric |
| Project deadline | The export shows **August 11, 2026** ⚠️ (already passed). Check your classroom |
| Cost to run the capstone live | About **$1–$5** total |

---

## 2. How the course is built

```text
PART A · FOUNDATIONS (Lessons 1–7, 10–13)          PART B · BUILD THE FOUR SYSTEMS          PART C · CAPSTONE
──────────────────────────────────────────         ─────────────────────────────────        ─────────────────
L1  Setup + warm-up                                L8  System 1: Agentic loop               L16 Run all four,
L2–3 Model tiers & selection        ─┐               (claims intake)                          capture evidence,
L4–5 Agent design & architectures    ├──►          L9  System 2: Context strategy             write the brief
L6–7 Claude Agent SDK               ─┘               (retail support copilot)
L10–11 Claude Code & configuration  ─┐             L14 System 3: Claude Code config
L12–13 Claude Skills                ─┴──►            (monorepo team)
                                                   L15 System 4: Layer 3 orchestration
                                                     (multi-shift quality monitoring)
```

**Lesson types**

| Type | Lessons | What you do |
|---|---|---|
| Concept + quiz | 2, 4, 6, 10, 12 | Read, watch, answer checkpoints |
| Demo + exercise (TypeScript or config) | 3, 5, 7, 11, 13 | Complete TODOs in starter code; compare with the solution |
| Cumulative project (Python, pytest) | 8, 9, 14, 15 | 3–4 exercises that each extend the previous one until the full test suite passes |
| Capstone | 16 | No coding. Operate, verify, and defend |

---

## 3. Lesson-by-lesson syllabus

| # | Lesson | You will learn to… | Hands-on | Notes file |
|---|---|---|---|---|
| 1 | Introduction to Harness Engineering | Use the Vocareum workspace, env vars, the `claude` CLI, and a first Agent SDK script. Know the prompt-caching basics | Warm-up: `hello-agent.ts` | Module-01 |
| 2 | Claude 4 Model Architecture | Compare Haiku / Sonnet / Opus on intelligence, speed, and cost. Explain **smart routing** and the two myths | Quiz (3) | Module-02 |
| 3 | Select Claude 4 Models with Claude API | Send tickets of different complexity to the right tier and compare time, tokens, and cost | Ticket classifier (`classifier.ts`) | Module-03 |
| 4 | Introduction to Agentic System Design | Explain the perceive → reason → act loop and its feedback, the core components, and single / multi / hierarchical patterns | Quiz (3) | Module-04 |
| 5 | Design Agent Architectures | Break a business problem into specialist agents, run them in parallel, pick models per agent, analyze failure modes | Design doc + 4 Mermaid diagrams | Module-05 |
| 6 | Introduction to Claude Agent SDK | Use `query()` (which returns a message stream), the tool categories, least privilege, and the 4 permission modes | Quiz (3) | Module-06 |
| 7 | Build Production Agents with Agent SDK | Build agents that read and write files with `allowedTools`; consume the result stream; handle errors | Contract standardizer | Module-07 |
| 8 | **Claims Intake Agent (System 1)** | Build a `stop_reason`-driven loop; write tool schemas with Graceful Tool Failure; add AST anti-pattern audits; use clarification and escalation for dynamic decomposition | 3 exercises → **30 tests** | Module-08 |
| 9 | **Long-Conversation Context Strategy (System 2)** | Prune tool output in code; extract a persistent Case Facts block; use one token counter; compress resolved threads; assemble the context by attention position | 4 exercises → **30 tests** | Module-09 |
| 10 | Introduction to Claude Code | Explain chatbot vs agent, the 3 surfaces, and CLAUDE.md, skills, and subagents | Quiz (3) | Module-10 |
| 11 | Configure Claude Code | Turn a design into `.claude/` files: CLAUDE.md, agents, skills | Support-ticket config | Module-11 |
| 12 | Introduction to Claude Skills | Explain skill vs tool vs system prompt and skill anatomy; know why `description` matters most | Quiz (3) | Module-12 |
| 13 | Create Claude Skills | Load skills in the SDK (`settingSources`, `"Skill"`, `cwd`); get structured output with Zod and JSON Schema | JS code reviewer | Module-13 |
| 14 | **Monorepo Claude Code Config (System 3)** | Build a CLAUDE.md hierarchy with `@`-imports and path-scoped rules; a read-only `/review` command; a forked `/deploy-check` skill; a plan-mode decision doc | 4 exercises → **35 tests** | Module-14 |
| 15 | **Multi-Shift Orchestration (System 4)** | Use tiered hot / warm / cold state with atomic writes; push work down to SQL; one call per shift; a crash-recovery manifest; state forks | 4 exercises → **33 tests** | Module-15 |
| 16 | **Capstone Project** | Run, verify, and defend all four systems in an evidence-based reflection brief | Evidence + brief | Module-16, **Project-Guide** |

---

## 4. The four systems you build

| | System 1 | System 2 | System 3 | System 4 |
|---|---|---|---|---|
| **Lesson** | 8 | 9 | 14 | 15 |
| **Package** | `claims_intake` | `retail_context` | `ecommerce_team_config` | `shift_monitor` |
| **Scenario** | Insurance claims triage: route to 4 adjuster queues or escalate | 48-turn support chat: 2 resolved threads, 1 active | 12-person monorepo team: React, Node, Postgres | Plant defect stream, 3 shifts a day |
| **Core idea** | The model owns the decision; `stop_reason` drives control | Send less, lose nothing that matters | Configuration as code, scoped by layer | Ephemeral sessions with continuity on disk |
| **Exercises** | Loop → tools + audit → clarify / escalate | Prune → case facts → compress → assemble | Hierarchy → `/review` → forked skill → decision doc | Tiered state → pipeline → recovery → fork |
| **Tests** | 30 | 30 | 35 (13 → 21 → 28 → 35) | 33 (9 → 15 → 29 → 33) |
| **Run** | `python -m claims_intake.run --all` | `python -m retail_context.run --all` | `python -m ecommerce_team_config .` | `python -m shift_monitor run-shift --shift C …` |
| **Key evidence** | `summary.md` + trace | `budget.json`, `eval*.jsonl` | `OK` + `.claude/` | Shift output + `hot_state.json` size |
| **Needs API key** | Yes | Yes | No | No (recorded response) |

---

## 5. Rubric map: what each lesson feeds into

| Rubric criterion | Built in | Lessons that support it | What to be able to explain |
|---|---|---|---|
| Operate a `stop_reason`-driven agentic loop | **L8** | L4 (loop), L6–7 (SDK runs the loop for you), L3 (model choice) | Where termination is decided (file and function); one avoided anti-pattern; how the trace shows `tool_use` → `end_turn` |
| Engineer a context strategy | **L9** | L4 (memory), L2 (cost and latency) | What was summarized vs kept verbatim vs pinned, with *your* token numbers; why the control run regresses |
| Configure a Claude Code harness | **L14** | L10, L11 (config), L12–13 (skills), L6 (least privilege, plan mode) | Path rule vs directory CLAUDE.md; why `context: fork`; read-only `allowed-tools` |
| Layer 3 orchestration | **L15** | L4–5 (architecture, failure modes), L9 (context budget) | Resume vs fresh and the 30-minute threshold; SQL pre-filter (17 of 40); hot state < 5 KB; fork isolation |
| Verify against test suites | L8, L9, L14, L15 | — | One behavior a test guarantees that a single run can't show |
| Reflection & synthesis | All | L4–5 (layers, patterns) | The three layers in named files; deterministic vs prompt-based examples; context management in S2 vs S4 with numbers |

---

## 6. Key facts to know, by part

### Part A — Foundations

- **Model tiers (L2–3):** Haiku = fastest and cheapest ("sprinter") · Sonnet = balanced default ("workhorse") · Opus = deepest reasoning ("strategist"). Smart routing claims **80%+** savings.
- **Agent loop (L4):** perceive → reason → act, and the **feedback becomes the next perception**. Components: goal, tools, memory, reasoning engine, human collaborator.
- **Patterns (L4–5):** single (linear) · multi (specialists, parallel) · hierarchical (manager delegates). Single responsibility per agent makes testing and scaling easier.
- **Reference support architecture (L5):** Triage → Technical / Billing / KB in parallel → Routing, plus a background Escalation agent. Fail safe (unknown tier → treat as enterprise). A dead-man's switch watches the monitor.
- **Agent SDK (L6–7):** `query({prompt, options})` returns a **stream**. `allowedTools` = least privilege. Permission modes: **default, acceptEdits, bypassPermissions, plan**. Read the result where `type:"result"` and `subtype:"success"`.
- **Claude Code (L10–11):** an agent that reads, writes, and runs commands. Surfaces: CLI (CI/CD), IDE, web. Configure with CLAUDE.md (context), `.claude/agents/` (subagents), `.claude/skills/` (expertise).
- **Skills (L12–13):** a skill teaches *how to think*; a tool *does something*. `description` is the most important field. To load skills in the SDK you need `cwd`, `settingSources: ["project"]`, `"Skill"` in `allowedTools`, and a matching description.

### Part B — The four systems

| System | The numbers and rules to know |
|---|---|
| **1 · Loop** | `end_turn` → return · `tool_use` → run **all** tools, return **one** user turn of `tool_result`s · anything else → **raise**. 7 tools · 4 AST audits · route when confidence ≥ **0.6** (in the prompt) · 6-field escalation summary · 500k-token budget · 8 claims (reference: 7 routed, 1 escalated) |
| **2 · Context** | **57 → 5** fields pruned in code (no `anthropic` import) · **12** case facts with a three-way guard (missing key / `null` / `""`) · one counter, sections sum to the total · summaries **≤ 500** tokens with 3–6 facts · layout: facts **top**, summaries middle, active thread **bottom, byte-exact** · **≥ 50%** reduction · **≥ 5/6** eval · control: **Q6 fails** |
| **3 · Config** | `@path` imports · root CLAUDE.md **< 200** lines · `paths:` YAML list; `**/*.test.tsx` cuts across directories · `/memory` to diagnose · `/review`: read-only `allowed-tools`, 4 refinement levers · `/deploy-check`: `context: fork`, 3 checks (Detect / Pass / Fail) · plan / direct / Explore / combined |
| **4 · Orchestration** | Hot state **< 5,120 B**, ≤ 20 hashes, atomic write (temp file → `fsync` → `os.replace`) · warm SQLite with index `(shift, ts)` · rich prompt **≤ 4,000** chars · **exactly 1** call per shift · manifest written `ab` + `fsync` · resume if ≤ **30 min** (`<=`), otherwise fresh · forks by `shutil.copyfile`, per-fork scratchpad, merge through `Scratchpad.append` |

### Part C — Capstone

- Test counts **30 / 30 / 35 / 33**. System 2 shows 28 passed + 2 skipped until its first run.
- **One venv per system** (`anthropic` 0.39.0 vs 0.69.0).
- Every brief answer **cites your own artifact**. Part 2 synthesizes **across** systems.
- Zip: `system1/ … system4/` + the brief at the top level, with no wrapper folder.

---

## 7. Study and work plan

*Hour estimates are mine; the course doesn't give them.*

| Block | Lessons | Est. hours | Goal |
|---|---|---|---|
| Foundations review | 1–7 | 4 | Read the module notes and their Exercise & Reflection Reviews; redo the quizzes |
| Claude Code and Skills review | 10–13 | 3 | Same, focusing on `.claude/` structure and skill loading |
| **System 1** deep dive | 8 | 4 | Know the loop contract, the tool schemas, the audits, and the clarify / escalate design |
| **System 2** deep dive | 9 | 4 | Know prune → facts → compress → assemble, and why the control fails |
| **System 3** deep dive | 14 | 3 | Know every file in `.claude/` and why it lives there |
| **System 4** deep dive | 15 | 4 | Know the tiers, one call per shift, recovery rules, fork isolation |
| **Capstone runs** | 16 | 3 | Run all four systems, capture evidence, keep `notes.md` |
| **Reflection brief** | 16 | 4 | Write and cite; do the synthesis; final check |
| **Total** | | **≈ 29 h** | |

### Suggested 2-week schedule

| Day | Work |
|---|---|
| 1 | Module notes 1–7 (skim) + quizzes |
| 2 | Module notes 10–13 + quizzes |
| 3 | Module 8 review → **run System 1**, capture evidence |
| 4 | Module 9 review → **run System 2**, capture evidence |
| 5 | Module 14 review → **run System 3**, capture evidence |
| 6 | Module 15 review → **run System 4**, capture evidence |
| 7 | Buffer: fix environment problems, re-run anything missing |
| 8 | Brief: System 1 + System 2 sections |
| 9 | Brief: System 3 + System 4 sections |
| 10 | Brief: verification + synthesis (layers, deterministic vs prompt, S2 vs S4) |
| 11 | *Optional* stand-out extension (e.g., System 1 on two models) |
| 12 | Organize folders, zip, check against the Project Guide §9 checklist |
| 13–14 | Buffer and submit |

---

## 8. Course resources

| Resource | Where |
|---|---|
| Vocareum workspace | Classroom → **Cloud Resources** → Start Cloud Resource → Open Cloud Console |
| Foundation code | `github.com/udacity/cd14715-claude-code-classroom` (lesson-00 … lesson-08) |
| Project code | `github.com/udacity/cd15315-Claude-AI-Engineer-Harness-Engineering` |
| Capstone materials | `/workspace/Project-Harness Engineering with Claude and Claude Code/` (`README.md`, `reflection-brief-template.md`) |
| Lesson downloads | Each lesson offers Videos and Transcripts zip files |
| Docs the course points to | Claude Messages API (tool use), token counting endpoint, Pydantic v2 fields, SQLite `EXPLAIN QUERY PLAN`, Python `os.fsync` and `shutil.copyfile` |
| This kit | Module-01…16 · **Study-Guide** · **Glossary** · **Project-Guide** |

---

## 9. Known issues in the course content

| Where | Issue |
|---|---|
| L3 | Says "Claude 3 family" in places; L2 says Claude 4.5 |
| L7 | The exercise title mentions "Skills", but the exercise uses only the Agent SDK |
| L10 | The quiz says `.claude/CLAUDE.md`; the text says root CLAUDE.md (L14 uses root) |
| L10 Q3 | The official key marks "CLAUDE.md" as not extending capabilities |
| L11 | Uses an old model ID (`claude-3-haiku-20240307`) |
| L13 | "Skills can only use Read/Grep/Glob" applies to that exercise only |
| L8 | Says 6 summary fields but names 5 |
| L15 | No closing review page |
| Videos | Two videos have no transcripts (L3 solution, L7 demo) |
| L16 | Due date shown (Aug 11, 2026) has passed |
