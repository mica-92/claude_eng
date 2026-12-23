# Study Kit Index — Agent Evaluation and Observability with Claude

*Program: AI Engineering with Claude · Assessment: one project ("Evaluation and Observability"), due **October 6, 2026** per the export (passed). Built from `Agent-Evaluation-and-Observability-with-Claude.html`. Generated content is mine, not Udacity's or Anthropic's.*

## Files

| File | What it is |
|---|---|
| `00-README-Course-Index.md` | This index |
| `Project-Guide.md` | **Start here if the deadline matters.** Runbook, evidence layout, brief-writing guide, drills, checklists. |
| `Course-Syllabus.md` | Course facts, lesson objectives, rubric map, key facts, study and work plan |
| `Study-Guide.md` | Condensed review (foundations → systems → capstone), reference tables, 20 self-check questions |
| `Glossary.md` | A–Z terms tagged by module and theme, plus a quick-reference table of numbers |
| `Module-01-Course-Introduction.md` … `Module-09-Evaluation-and-Observability-Project.md` | Full lesson notes with exercise and reflection reviews and answer keys |

## Course map

| Module | Lesson | Role | Quizzes | Answers | Reflections | Exercises |
|---|---|---|---|---|---|---|
| 01 | Course Introduction | Setup | 0 | — | 0 | 0 |
| 02 | Intro to Structured Outputs | Foundation | 3 | Official | 0 | 0 |
| 03 | Implement Structured Outputs | Foundation (TS) | 0 | — | 0 | 1 |
| 04 | Resilient Mortgage Extraction | **System 2** | 13 | Official | 5 (derived answers) | 4 |
| 05 | Agent Evaluation | Foundation | 2 | Official | 0 | 0 |
| 06 | Evaluate Agents with Agent SDK | Foundation (TS) | 0 | — | 0 | 1 |
| 07 | Insurance Policy Pipeline | **System 1** | 12 | Official | 5 (derived answers) | 4 |
| 08 | Supply Chain Risk Synthesis | **System 3** | 10 | Official | 5 (derived answers) | 3 |
| 09 | Project (+ rubric, submission) | Capstone | 0 | — | 0 | — |
| | **Total** | | **40** | **all Official** | **15** | **13** |

## Suggested study paths

**Deadline-first (recommended now):**

1. `Project-Guide.md` §1–5
2. Run the systems
3. While writing the brief, re-read the "Exercise & Reflection Review" sections of Modules 07, 04, and 08
4. `Project-Guide.md` §6, §10, §11, §13

**Full course:**

1. Modules 01 → 02 → 03 → 05 → 06 (foundations)
2. Module 04 → 07 → 08 (systems, quizzes as checks)
3. `Study-Guide.md` self-check questions
4. `Glossary.md` quick reference
5. Module 09 + `Project-Guide.md`

## Inconsistencies found in the export

| # | Where | Issue | Impact / what to do |
|---|---|---|---|
| 1 | Videos | Only 12 of 17 videos have transcripts. Missing: 3.2 demo, 4.4 and 4.10 solutions, 7.1 intro, 9.3 instructions. | Rely on the written pages; nothing graded depends on them. |
| 2 | M04 Ex 2 | The task list says "six tests" in `test_us02_pipeline.py`, but the requirements name AC-02-01 to AC-02-05. | Count what your run reports. |
| 3 | M07 vs. M09 | M07 expects "45 passed, 3 skipped"; M09 says that without a key "one `live` test is skipped." | Record your actual counts; skipped ≠ failed. |
| 4 | M04 / M08 | No total test count is given for the mortgage or supply-chain suites. | Cite your observed numbers. |
| 5 | M03 Ex | Success criteria expect "all three sample transcripts," but the solution video runs one. | Check `index.ts` in your copy. |
| 6 | M06 Ex | Suggests `claude-3-5-sonnet-20240620` as `ANTHROPIC_MODEL`, which is not on the course's Vocareum model list. | Use a listed model; verify against current docs. |
| 7 | M01 | The model list includes `claude-opus-4-8`; model IDs and caching numbers are time-sensitive. | Verify against current docs. |
| 8 | M09 Env | Shows an `sk-ant-…` key example. A `voc-` key also needs `ANTHROPIC_BASE_URL`. | Set both when running locally with a Vocareum key. |
| 9 | Quiz data | The feedback text for correct options is stored in a field named `incorrect_feedback`; 7 correct options have no feedback. | Cosmetic; answers are unaffected. |
| 10 | Quiz data | 21 of 24 single-answer questions have answer A, and every multi-select includes A (the live course may shuffle options). | Learn the reasoning, not the letter. |
| 11 | M06 solution | The solution page has no code; the logic exists only in the video. | The Module 06 review has a derived sketch. |
| 12 | M08 | The lesson has no videos. | None. |
| 13 | TS repo | Folder names (`lesson-07-…`, `lesson-12-…`) don't match course Modules 03 and 06. | Use the folder names as given. |
| 14 | Rubric page | Exported only as rendered text, with no raw data. | Content complete; rebuilt in Module 09 §9.4. |
| 15 | Two pages | Stray "$28" text (rendering artifact). | Removed. |
| 16 | Project | The starter `README.md` layout and the reflection-brief template are not in the export. | The Project Guide's layout is a suggestion; follow the starter files. |
| 17 | Project page | Due date October 6, 2026 has passed. | Check your dashboard for an extension. |
