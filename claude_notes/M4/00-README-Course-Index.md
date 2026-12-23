# Study Kit Index — Bounded Autonomy and Guardrails with Claude and Claude Code

*Udacity · AI Engineering with Claude · section 4 of 4 · Final project due **November 3, 2026***

All files were generated from one HTML export (`Bounded-Autonomy-and-Guardrails-with-Claude-and-Claude-Code.html`). Lesson text is reproduced for personal study; review sections, derived answers, and plans are study-kit additions — not Udacity or Anthropic content.

---

## Files

| File | What it is |
|---|---|
| `00-README-Course-Index.md` | This index: intake check, course map, study path, inconsistencies |
| `Module-01-Introduction.md` | Orientation, repos, two-language rationale, environment essentials, prompt caching |
| `Module-02-Intro-to-Multi-Agent-Orchestration.md` | Orchestrator/subagents, patterns, state; quiz with official answers |
| `Module-03-Orchestrate-Multi-Agent-Systems.md` | Agent SDK demo + sales-qualifier exercise (TypeScript) |
| `Module-04-Hub-and-Spoke-Multi-Agent-System.md` | BrightCircuit QC: scoped contracts, parallel spawn, Pydantic handoffs, bounded refinement (Python) |
| `Module-05-Deterministic-Hooks.md` | Meridian Trust: KYC gate, normalization, intercept + redirect, hooks vs. prompts (Python) |
| `Module-06-Final-Project-Code-Review-Orchestrator.md` | Project pages, rubric, submit page (TypeScript) |
| `Course-Syllabus.md` | Facts, lesson objectives, rubric map, plan and day-by-day schedule |
| `Study-Guide.md` | Condensed review, principles, reference tables, 20 self-checks, pre-submission list |
| `Glossary.md` | A–Z terms with module and theme tags; numbers to remember |
| `Project-Guide.md` | **Most important:** runbook, README guide, defend-your-design drill, checklists |

---

## Intake check (Phase 0)

**Sidebar screenshot:** not provided, so lesson order comes from the course's own "How the Course Is Structured" list. All six lessons it names are present. If your sidebar shows extra lessons, upload them and I'll add files.

| # | Lesson | Pages | Videos (with transcript) | Quizzes | Answer flags | Exercises |
|---|---|---|---|---|---|---|
| 1 | Introduction | 6 | 0 | 0 | — | 0 |
| 2 | Intro to Multi-Agent Orchestration | 5 | 2 (2) | 3 questions | ✅ `is_correct` | 0 |
| 3 | Orchestrate Multi-Agent Systems | 5 | 2 (1) | 0 | — | 1 + demo |
| 4 | Build a Hub-and-Spoke System | 13 | 5 (3) | 0 | — | 4 |
| 5 | Deterministic Hooks | 10 | 0 | 0 | — | 3 |
| 6 | Final Project (+ rubric + submit) | 4 + 2 | 0 | 0 | — | 6 phases |

- **Rubric page:** ✅ included (rendered text only). **Project pages:** ✅ all 4 + submit page.
- **Overlap:** single file, no duplicate lessons.
- **Personal data:** one learner ID inside a "Connect With GitHub" link — omitted from all notes. No names or emails of yours found.
- **API keys:** only placeholders (`voc-your-key-here`, `sk-ant-your-key-here`, `ghp_your-token-here`). No real keys.

---

## Course map and answer status

| Module | Type | Quizzes | Answer status | Reflection prompts |
|---|---|---|---|---|
| 01 Introduction | Orientation | 0 | n/a | 0 |
| 02 Multi-Agent Orchestration | Concepts | 3 | **Official** | 1 (Derived model answer) |
| 03 Orchestrate Multi-Agent Systems | Demo + exercise (TS) | 0 | n/a | 1 self-check (Derived) |
| 04 Hub-and-Spoke System | 4 exercises (Py) | 0 | n/a | 4 stretch discussion prompts (Derived) |
| 05 Deterministic Hooks | 3 exercises (Py) | 0 | n/a | 2 (Derived) |
| 06 Final Project | Project (TS) | 0 | n/a | 0 — research questions answered as Derived |

---

## Suggested study path

1. **Module 01 → 02** (1–2 h): concepts and quiz.
2. **Module 03** (2–3 h): this is the project's code template — rerun it.
3. **Module 04 → 05** (8–11 h): the *why* behind scoping, validation, failure handling, bounds, and code-level enforcement.
4. **Project-Guide.md** alongside **Module 06** (≈ 24 h): build in Task order 0 → 9.
5. **Study-Guide.md** self-checks and final checklist before submitting.

If time is short, go straight to step 4 and use Modules 03–05 as reference.

---

## Inconsistencies found in the course export

| # | Where | Issue | Impact / what to do |
|---|---|---|---|
| 1 | Module 01 intro | Says Lessons 2 **and** 3 are TypeScript, but Lesson 2 has no code at all | None — only Lesson 3 and the project are TypeScript |
| 2 | Module 03 | Repo folder is `lesson-10-multi-agent-orchestration`, not matching this course's lesson numbers | Use the folder name as given |
| 3 | Module 03 exercise | `.env` example model `claude-3-5-sonnet-20240620` is not on the Vocareum model list | Use a listed model ⏱️ verify |
| 4 | Module 03 demo page | Ends with an empty bullet — possibly truncated text | Removed in notes; check the classroom page |
| 5 | Module 03 summary | Says you built a "research assistant" — that was the demo; the exercise was the sales qualifier | None |
| 6 | Module 04 Ex 4 | Page says 9 new unit tests (42 total); the solution video says "all ten tests have passed" | Trust the test runner; page totals 12+10+11+9 = 42 |
| 7 | Module 05 | Intro states a 50-test suite; no per-exercise counts are given | Can't verify per-step counts from the export |
| 8 | Videos | 3 of 9 have no transcript (Module 03 demo, Module 04 intro, Module 04 Ex 3 solution) | Watch in classroom |
| 9 | Transcripts | Auto-captions mangle terms ("Cloud Agent STK" = Claude Agent SDK, etc.) | Read with care |
| 10 | Rubric vs. instructions | Rubric names files `report.json/md/html`; instructions name them `udacity_cd14715-simple-todo-app_N.*` | Follow instructions; mention it in README |
| 11 | Rubric | Says subagents are registered in the "`agents` array"; the SDK option is an object/record of definitions | Register all three in `agents` |
| 12 | Rubric | Asks for `allowedTools` "derived from the connected MCP servers" plus `Task`; Part 1 instructions stress only `Task` | Include **both** |
| 13 | Rubric vs. deliverables | Rubric/deliverables say each subagent includes `Skill`; checklist says "at least one" | Give `Skill` to all three |
| 14 | Rubric | Mentions `src/config/env.ts`, which isn't in the project structure | Validate in `main.ts` (allowed) |
| 15 | Rubric | Testing line wants "basic utility functions" tested; Task 5.1 lists schema tests only | Add small utility tests |
| 16 | Rubric text | Formatting artifacts: literal `\n\n•` in the MCP line; stray `",` after the CLI line | Cosmetic |
| 17 | Project hints | Hint 1 tool `mcp__github__pull_request_read` may not match the tool names of the package the rubric names | ⏱️ Verify the server's tool list at runtime |
| 18 | Project | ESLint MCP package never named | Look it up; record your source |
| 19 | Project CLI | Phase 5 treats `AWS_REGION` as a follow-up check; Hint 10 folds it into the credential check | Either works; be consistent |
| 20 | Code fences | Project architecture diagram fenced as `javascript` (it's ASCII art); some fences unlabeled or indented inside lists | Cosmetic |
| 21 | Dates | Due **November 3, 2026** — not past due as of October 7, 2026 | 27 days left |
| 22 | Time-sensitive | Model list (incl. `claude-opus-4-8`), caching multipliers, SDK option names | ⏱️ Verify against current docs |
