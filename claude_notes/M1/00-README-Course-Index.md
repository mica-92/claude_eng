# Study Kit Index — Harness Engineering with Claude and Claude Code

**Course:** AI Engineering with Claude (Udacity) › section 1 of 4: *Harness Engineering with Claude and Claude Code* (16 lessons).
**Built from:** three HTML exports covering all 16 lessons (37 videos, 35 with transcripts). No personal data was found.

## Files in this kit

| File | What it is |
|---|---|
| `Module-01` … `Module-16` | Full lesson notes: every page in order, code blocks, task checklists, video transcripts (collapsible), an **Exercise & Reflection Review**, and an **Answer Key** |
| `Project-Guide.md` | Capstone runbook, evidence checklist, a brief-writing guide organized by rubric line, and a cross-system synthesis cheat sheet |
| `Course-Syllabus.md` | Course facts, how the 16 lessons build up, lesson objectives, the four systems, a rubric map, and a study and work plan |
| `Study-Guide.md` | A condensed review of everything: foundations, the four systems, cross-course principles, reference tables, self-check questions |
| `Glossary.md` | An A–Z term list tagged by module and theme, plus a quick-reference table of numbers |

## Course map and answer status

| # | Module | Type | Checkpoints | Answers | Reflections |
|---|---|---|---|---|---|
| 1 | Intro to Harness Engineering | Setup + warm-up exercise | — | — | — |
| 2 | Claude 4 Model Architecture | Concepts | 3 | Official | — |
| 3 | Select Claude 4 Models with API | Demo + exercise | — | — | — |
| 4 | Intro to Agentic System Design | Concepts | 3 | Official | — |
| 5 | Design Agent Architectures | Demo + design exercise | — | — | — |
| 6 | Intro to Claude Agent SDK | Concepts | 3 | Official | — |
| 7 | Build Production Agents (Agent SDK) | Demo + exercise | — | — | — |
| 8 | **Claims Intake Agent** (System 1) | 3-exercise project | 3 | Official | 3 (derived) |
| 9 | **Long-Conversation Context Strategy** (System 2) | 4-exercise project | 6 | Official | 1 (derived) |
| 10 | Intro to Claude Code | Concepts | 3 | Official | — |
| 11 | Configure Claude Code | Demo + config exercise | — | — | — |
| 12 | Intro to Claude Skills | Concepts | 3 | Official | — |
| 13 | Create Claude Skills | Demo + exercise | — | — | — |
| 14 | **Monorepo Claude Code Config** (System 3) | 4-exercise project | 8 | Official | 4 (derived) |
| 15 | **Multi-Shift Orchestration** (System 4) | 4-exercise project | 4 | Official | 4 (derived) |
| 16 | **Capstone Project** | Run + reflection brief | — | — | — |

**Totals:** 36 checkpoint questions, all with **official** answers taken from the course's quiz data. There are 12 reflection prompts. The course provides no answers for these, so every reflection answer in this kit is **derived** and labeled that way.

## Suggested study path

1. **Foundations (M1–M7):** model tiers → the agent loop → the SDK. These are quick reads, and the quizzes test decision rules.
2. **Hands-on systems (M8, M9, M14, M15):** these are the heart of the course and of the capstone. For each one, read the concept page, then the Exercise & Reflection Review, then try the exercise.
3. **Claude Code and Skills (M10–M13):** read these before M14.
4. **Capstone (M16 + `Project-Guide.md`):** keep a running `notes.md` of run IDs and numbers as you go.

## Inconsistencies and gaps found in the course content

| Where | Issue |
|---|---|
| M3 | Pages call the models the "Claude 3 model family", while M2 and the quizzes say "Claude 4.5". The module summary describes a weather scenario, but the exercise uses support tickets |
| M7 | The exercise is titled "Claude **Skills** – Contract Standardizer", but it uses the Agent SDK `query()` with Read/Write tools and no Skills |
| M10 Q3 | The official key marks "Writing a CLAUDE.md file" as **incorrect**, although its feedback says CLAUDE.md helps. Likely intent: CLAUDE.md adds *context*, while subagents and skills *extend capabilities* |
| M10 | Text says `CLAUDE.md` sits at the project root. Quiz Q2 says `.claude/CLAUDE.md`. M11 uses `.claude/CLAUDE.md`, and M14 uses the root |
| M11 | Suggests the dated model ID `claude-3-haiku-20240307` |
| M13 | Says a skill "can only use Read, Grep, and Glob". That describes this exercise's allowlist, not a universal rule (M14 skills declare their own `allowed-tools`) |
| M8 | Says `structured_summary` has six required fields but lists only five by name |
| M15 | Has no closing "Review" page, unlike M8, M9, and M14 |
| Videos | Two videos have no transcript (M3 solution video, M7 demo video). Anything taught only there isn't captured |
| M16 | Shows a due date of **August 11, 2026**, which has passed. Check your classroom |

> ⚠️ **Time-sensitive details** (model IDs, prices, caching multipliers, SDK options, LSP schema) reflect the course at export time. Verify them against current Anthropic documentation.
