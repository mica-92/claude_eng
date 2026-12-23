# MCP in Action · Study Kit Index

*AI Engineering with Claude Nanodegree · Course 2 of 4 · Project: **PriceScout: Agentic Analyst***

Everything here is built from the Udacity classroom export. Practice material and explanations are my own wording, not Udacity's or Anthropic's.

---

## File list

| File | What it is |
|---|---|
| `00-README-Course-Index.md` | This index |
| `Course-Syllabus.md` | Course facts, lesson objectives, rubric map, study and work plan |
| `Study-Guide.md` | Condensed review, reference tables, 20 self-check questions, pre-submission checklist |
| `Glossary.md` | Terms A–Z with module and theme tags, plus a quick-reference facts table |
| `Project-Guide.md` | **PriceScout** runbook, evidence and zip layout, "defend your design" drill |
| `Module-01-Introduction-to-MCP-in-Action.md` | Intro, prerequisites, repos, **Environment essentials** box |
| `Module-02-MCP-Fundamentals.md` | Why MCP, core concepts, case studies, job-search walkthrough |
| `Module-03-MCP-Architecture-and-Roles.md` | Host/client/server, JSON-RPC, transports, lifecycle |
| `Module-04-MCP-Server-Features.md` | Tools, resources, prompts |
| `Module-05-MCP-Client-Features.md` | Roots, sampling, elicitation |
| `Module-06-Building-MCP-Servers.md` | Calculator server exercise and solution |
| `Module-07-Integrate-MCP-Servers.md` | GitHub demo, ESLint code-reviewer exercise |
| `Module-08-Inventory-Agent-Tool-Design.md` | Four tool-design exercises, five reflections |
| `Module-09-Intro-Custom-Tools-Agent-SDK.md` | Custom-tool anatomy and selection |
| `Module-10-Implement-Custom-Tools-Agent-SDK.md` | Multi-tool demo, API-validator exercise |
| `Module-11-MCP-Governance.md` | Scoped config + CI gate, governed servers, audited loop |
| `Module-12-PriceScout-Project.md` | Project brief, setup, instructions, submission, rubric |

---

## Course map and answer status

| # | Lesson | Type | Quizzes | Answers | Exercises | Reflections | Transcripts |
|---|---|---|---|---|---|---|---|
| 01 | Introduction | Intro | 0 | — | 0 | 0 | 1/1 |
| 02 | MCP Fundamentals | Concept | 6 | Official | 0 | 0 | 3/4 |
| 03 | Architecture & Roles | Concept | 9 | Official | 0 | 0 | 3/4 |
| 04 | Server Features | Concept | 6 | Official | 0 | 0 | 1/1 |
| 05 | Client Features | Concept | 7 | Official | 0 | 0 | 1/1 |
| 06 | Building MCP Servers | Hands-on | 0 | — | 1 | 0 | — |
| 07 | Integrate MCP Servers | Demo + hands-on | 0 | — | 1 | 0 | 2/2 |
| 08 | Inventory Agent Tool Design | Hands-on | 11 | Official | 4 | 5 (Derived answers) | 0/2 |
| 09 | Intro to Custom Tools | Concept | 3 | Official | 0 | 0 | 0/1 |
| 10 | Implement Custom Tools | Demo + hands-on | 0 | — | 1 | 0 | 2/2 |
| 11 | MCP Governance | Hands-on | 3 | Official | 3 | 0 | — |
| 12 | PriceScout | **Project** | 0 | — | — | — | — |
| | **Total** | | **45** | **All official** | **10** | **5** | **13/18** |

---

## Suggested study path

1. **Skim** `Course-Syllabus.md` §2 to see how the lessons build toward the project.
2. **Foundations:** Modules 01 → 05. Answer each checkpoint before checking that module's Answer Key.
3. **Build:** Modules 06 → 07. Run the exercises, then read each module's Exercise & Reflection Review.
4. **Design:** Module 08 (write your own reflection answers before reading the derived ones), then 09 → 10.
5. **Govern:** Module 11.
6. **Project:** `Module-12` for the official brief, then work through `Project-Guide.md` from top to bottom.
7. **Review:** `Study-Guide.md` self-check questions plus `Glossary.md` quick reference. Finish with the pre-submission checklist.

*Short on time?* Do Modules 01, 03, 06, and 12, then go straight to `Project-Guide.md`. The project mostly uses ideas from those modules.

---

## Inconsistencies found in the course

| # | Where | Issue | What to do |
|---|---|---|---|
| 1 | M12 submit page | Due **September 8, 2026**, which has passed | Check your classroom for your current deadline |
| 2 | M01 / M12 instructions / M12 rubric | Model IDs disagree: `claude-opus-4-7` and `claude-sonnet-4-6` (recommended), `claude-sonnet-4-5-20250929` (instructions), `claude-3-5-sonnet-20240620` (rubric example; **not** in the course's available-models list) | Use a model your key accepts; verify against current docs |
| 3 | M12 instructions | A code fence was never closed, so "Step 3" rendered inside code | Fixed in `Module-12` |
| 4 | M12 instructions | `show_stored_data` indexes `content[0]["text"]`, but its own comment says `.text` | Test against your starter |
| 5 | M06 | The exercise asks for a calculation-history resource; the solution has only 4 constants resources | Treat history as optional |
| 6 | M06 | Run command `uv run server calculator_server.py` looks malformed | Check `instructions.md` in the repo |
| 7 | M10 (10.3) | Starter path given as `M12_Implement_Custom_Tools…/exercise/starter/` vs `lesson-06-custom-tools/exercise/starter` | Use the repo's actual folder |
| 8 | M07, M10 | Repo folders `lesson-09-…` / `lesson-06-…` are numbered from another course | Naming only |
| 9 | M02 (2.2), M03 (3.2), M08 (×2), M09 | 5 videos have no transcript | Watch them in the classroom |
| 10 | M08 (8.1) | Two different videos share one YouTube ID | May be a duplicate; check the classroom |
| 11 | M02 (2.2) | The video lists different MCP hosts than the text (the course notes this) | Go by the text |
| 12 | M08, M11 | The correct quiz option is always **A** | Don't guess by position |
| 13 | M03 (3.1) | Title typo "Uderstanding" | Cosmetic |
| 14 | M12 server tasks | Instruction typos (e.g. "contine your response here") | Cosmetic; match the starter's comments |
