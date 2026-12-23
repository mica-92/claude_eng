# Course Syllabus — Agent Evaluation and Observability with Claude

*Program: AI Engineering with Claude · Built only from the course export. Time estimates and schedules are **my own**, not Udacity's.*

> ⚠️ **Deadline:** the project page shows **due October 6, 2026**, which has passed (today is October 7, 2026). Check your Udacity dashboard for any extension. If you are short on time, start with the [project-first plan](#7-study-and-work-plan).

## Contents

1. [Course facts](#1-course-facts)
2. [How the lessons build toward the project](#2-how-the-lessons-build-toward-the-project)
3. [Lesson-by-lesson objectives](#3-lesson-by-lesson-objectives)
4. [The three project systems](#4-the-three-project-systems)
5. [Rubric map](#5-rubric-map)
6. [Key facts by part](#6-key-facts-by-part)
7. [Study and work plan](#7-study-and-work-plan)

---

## 1. Course facts

| Item | Detail |
|---|---|
| Course goal | Trust what an agent does: **structured outputs** (fixed-format data), **evaluation** (did it finish, was it good, does it hold up run after run), and **observability** (record each run so you can find and fix problems). |
| Prerequisites | Python (functions, classes, type hints), basic TypeScript/Node (`async`/`await`, `npm` scripts), a terminal (macOS, Linux, or WSL), Python 3.11+ with `venv` and `pip`, git, a code editor, experience using an LLM, and a basic grasp of APIs. |
| Languages | **Python** for the three projects and the final project. **TypeScript** (Claude Agent SDK) for the shorter lessons in Modules 03 and 06. |
| Repositories | `udacity/cd15552-Claude-AI-Engineer-Evaluation-and-Observability` (Python; each exercise has `starter/` and `solution/`) · `udacity/cd14715-claude-code-classroom` (TypeScript; `lesson-07-structured-outputs/`, `lesson-12-evaluating-agents/`) |
| Test and quality tools | `pytest`, `mypy`, `ruff` (Python) · `npm start` (TypeScript) |
| API access | A Vocareum key (`voc-…`) with base URL `https://claude.vocareum.com`. Most Python tests replay recorded responses offline. |
| Assessment | **One project** ("Evaluation and Observability"). You submit an evidence pack, a perturbation log, and a reflection brief, graded against five rubric criteria. There is no exam. |
| Submission | A zip file (500 MB uncompressed limit) or a public GitHub repo |
| Deadline | October 6, 2026 (from the export) |
| Instructors | Abdellah Iraamane (author), Kevin Blanco, Sufian Kaki Aslam |

## 2. How the lessons build toward the project

```text
FOUNDATIONS                         PROJECT SYSTEMS (built in lessons)        CAPSTONE
M01 Setup & environment  ─┐
M02 Why structured output ├──► M04 Mortgage extractor  (System 2) ──┐
M03 Zod + outputFormat   ─┘    M07 Insurance pipeline  (System 1) ──┼──► M09 Project:
M05 Evaluation concepts  ─┐                                          │    reproduce → run →
M06 Trace + evaluators   ─┴──► M08 Supply-chain synth  (System 3) ──┘    perturb → reflect
```

- **Structured output (M02–M03)** becomes the forced tool calls and resilient schemas of M04 and M07.
- **Evaluation concepts (M05–M06)** become validators, an independent reviewer, integration checks, and calibration in M07, and conflict-honest synthesis in M08.
- **M09** asks you to *run and explain* the three systems. You write no new code.

## 3. Lesson-by-lesson objectives

| Module | You should be able to… |
|---|---|
| 01 Course Introduction | Set up the key and base URL, choose the right repo per lesson, and use prompt caching (`cache_control`, reading the `usage` fields). |
| 02 Intro to Structured Outputs | Explain why free-text parsing is brittle (a 95% parse rate means about 1 in 20 failures) and list the schema components: types, required/optional, constraints, nesting. |
| 03 Implement Structured Outputs | Define a Zod schema with `.describe()`, convert it with `zodToJsonSchema(…, {$refStrategy:"root"})`, pass `outputFormat: {type:"json_schema"}`, and validate `structured_output` with `.parse()`. |
| 04 Resilient Mortgage Extraction | Design schemas that refuse to fabricate (three idioms), run forced-then-`any` two-pass tool choice, write a three-layer extractor prompt, validate arithmetic with redundant fields, and choose the right pattern for a situation. |
| 05 Agent Evaluation | Name the four evaluation dimensions, the three strategies (final response, single step, trajectory), and the four components (inputs, outputs, reference data, evaluators). |
| 06 Evaluate Agents with Agent SDK | Capture an `AgentTrace` and write evaluators (tool call, schema validity, accuracy) that return `{name, passed, score, details}` against test cases. |
| 07 Insurance Policy Pipeline | Retry with error feedback and futile-retry escalation, run batches with `custom_id` correlation and an SLA helper, review independently with no context contamination, add a within-policy integration pass, route deterministically on three signals, use stratified spot checks, and produce a sliced calibration report. |
| 08 Supply Chain Risk Synthesis | Build a provenance-carrying `Claim` and four readers, use a shared vector store, classify findings into a three-section briefing ("annotate, don't arbitrate"), escalate on explicit criteria, and handle errors as values with local recovery. |
| 09 Project | Reproduce, run, and perturb all three systems, and write a reflection in which every answer cites your own artifacts. |

## 4. The three project systems

| Project name | Built in | Package / CLI | Course test target | What it proves |
|---|---|---|---|---|
| **System 1** — validated, routed pipeline | M07 | `policy_extractor` / `policy-extractor` | **45 passing** | Retry with feedback, batch + SLA, independent review, integration pass, three-signal HITL routing, stratified spot check, sliced calibration |
| **System 2** — schema-enforced two-pass extraction | M04 | `mortgage_extractor` / `mortgage-extract` | Not stated as a total. Per-part: AC-01 has 5 tests; the full suite must pass. | Resilient schema, forced + `any` tool choice, null-not-fabricated, unit normalization, `calculated` vs. `stated` discrepancy |
| **System 3** — multi-source synthesis | M08 | `supply_chain_risk` / `supply-chain-investigate` | Not stated; the full suite must pass. | Provenance-carrying claims, vector-store grouping, Well-Established / Contested / Incomplete, explicit escalation, graceful degradation |

## 5. Rubric map

| Rubric criterion | Lessons that feed it | Evidence (from the project instructions) |
|---|---|---|
| **Reproduce and verify reference systems** | M01 (environment), M04, M07, M08 (test suites) | `pytest` output with passing counts ×3 · clean `mypy` + `ruff` output ×3 · `environment.txt` (Python version + OS) |
| **Demonstrate retry, batch, deterministic HITL routing** (System 1) | M07 (all four exercises), M05 | Pipeline run + `routing_decisions.json` (or the offline `test_us04_routing.py` run) · sliced calibration report · a brief naming one `human_review` record and the signal that drove it |
| **Demonstrate two-pass extraction + arithmetic consistency** (System 2) | M02–M04 | `mortgage-extract` run showing document type + extraction · a discrepancy run (`income_sum_mismatch.txt`) · a brief on why the missing field is null (`income_missing_bonus.txt`) |
| **Demonstrate provenance-preserving synthesis under conflict and failure** (System 3) | M08, M06 | Briefing with three sections · the `--simulate-timeout` run completing · a brief quoting one conflicting pair and explaining why both are kept |
| **Trigger and document edge-case behavior via perturbation** | M04, M07, M08 (troubleshooting and "common mistakes" sections) | `perturbation-log.md`: per system, the change, the command, the result, and the contrast with unperturbed input |
| **Analyze evaluation, reliability, and observability tradeoffs** | M05, M06, M07 (intro "What this lesson is really about"), M08 review | Every brief prompt answered with an artifact citation, plus a synthesis section connecting the three systems to a principle you'd use at work |

## 6. Key facts by part

**Structured outputs (M02–M03)**

- A 95% parse success rate means 1 in 20 requests fail.
- Schemas define types, required/optional fields, constraints (for example a 1–5 range or an enum), and nested objects.
- In the Agent SDK: `outputFormat: { type: "json_schema", schema }`, and the result arrives in `message.structured_output` on a `result`/`success` message.
- `zodToJsonSchema(schema, { $refStrategy: "root" })` flattens nested schemas.

**Mortgage extraction (M04)**

- Every `required` entry is "a license to fabricate."
- Three idioms: plain optional · nullable union `["type","null"]` · `enum + "other" + *_detail`.
- Pass 1 uses forced `{"type":"tool","name":…}`. Pass 2 uses `{"type":"any"}` over the extractor plus `flag_for_review`. With one tool, `any` behaves the same as forced.
- The verbatim null rule is item 1. There are four contrastive examples (clean, missing, informal, mismatch) with `<reasoning>`, and one `NORMALIZATION_RULES` constant (2,400 → 2400; $ → float; 6.5% → 0.065).
- Validator: $1.00 tolerance, strict `>`, `round(delta, 2)`, and `None` (not `0.0`) when there are no components. The sum-mismatch fixture is $9,642.17 vs. $10,892.17, and the CLI exits with 1.
- Default model: `claude-haiku-4-5-20251001`.

**Evaluation (M05–M06)**

- Dimensions: task completion, quality control, tool interaction, system metrics.
- Strategies: final response, single step, trajectory.
- Components: inputs, outputs, reference data, evaluators.
- `EvaluatorResult = {name, passed, score 0–1, details}`. Partial credit for a "neutral" miss.

**Insurance pipeline (M07)**

- Failure categories: `format`, `consistency`, `missing_source`. Only the first two are retried. `max_retries=3`. Consistency tolerance is 0.01.
- Tool choice must include both keys: `{"type":"tool","name":"extract_policy"}`.
- Batch API: 50% of real-time price, results within 24h, correlate by `custom_id`, validate every "succeeded" item, one resubmission round.
- `submission_frequency`: `max(1, ceil(24 / (sla − eta)))`; `SLATooTightError` if sla < eta; at sla == eta, use `ceil(24/eta)`.
- Reviewer: `claude-sonnet-4-6`; it sees only `<source_document>` + `<proposed_extraction>`.
- Integration checks: coverage ≥ Σ endorsement limits; endorsements vs. exclusions by content-word bigram overlap; premium vs. components.
- Routing: `human_review` if any of confidence < 0.90, reviewer disagreement, or integration failure.
- Spot check: `max(1, ceil(pct × n))` per `policy_type`.
- Calibration: Brier score per `(policy_type, field)` plus an overall figure.
- Test targets: 13 → 24 → 36 → 45 passing.

**Supply chain (M08)**

- `Claim`: required `source_date: date`, `confidence` in [0, 1], `metric_id`, `needs_identifier`, and `candidates` as a tuple.
- A readable but empty source returns `ok=True, claims=[]`.
- `REL_TOL = 0.10`. A single source goes in Well-Established with a "single source only" badge.
- Escalation triggers: `needs_identifier`, a high-impact Contested metric, or a high-impact Incomplete metric. Never confidence or sentiment.
- Embedding model: `all-MiniLM-L6-v2`, about 90 MB on first run.
- On a failed read, the reader returns `FailureContext` (type, attempted, partial results, alternatives). Only claims from successful reads are vectorized. Gaps cover only the failed source's **exclusive** metrics.
- Example values: audit on-time 95% vs. logistics 78%.

## 7. Study and work plan

*All hours are **my estimates**.*

| Block | Modules | Est. hours |
|---|---|---|
| Foundations | 01, 02, 03, 05, 06 | 4–5 |
| System 2 (mortgage) | 04 | 5–6 |
| System 1 (insurance) | 07 | 6–7 |
| System 3 (supply chain) | 08 | 4–5 |
| Project: reproduce + run | 09 | 2–3 |
| Project: perturb + reflect + package | 09 | 4–6 |
| **Total** | | **≈ 25–32 h** |

### Project-first plan (deadline already passed — about 5 days)

| Day | Work | Output |
|---|---|---|
| 1 | Set up the environment (Module 09 Env Setup); create three venvs; run all three test suites + `mypy`/`ruff`; write `environment.txt` | Reproduce evidence for all three systems |
| 2 | System 1: re-read the Module 07 review; run the pipeline (or the offline fallback) and the calibration snippet; pick one `human_review` record | System 1 run artifacts |
| 3 | System 2 + System 3: three `mortgage-extract` replays; investigation with and without `--simulate-timeout` | System 2 and 3 artifacts |
| 4 | One perturbation per system; write `perturbation-log.md`; take screenshots | Perturbation log |
| 5 | Write `reflection-brief.md` with the Project Guide; self-check against the rubric; zip and submit | Submission |

### Full-course plan (if you have more time — about 10 days)

| Day | Work |
|---|---|
| 1 | Modules 01–03 (do the Meeting Notes exercise) |
| 2 | Modules 05–06 (do the Sentiment evaluators exercise) |
| 3–4 | Module 04: four exercises, then the decision framework and matching quiz |
| 5–6 | Module 07: four exercises; re-derive the SLA and spot-check math by hand |
| 7 | Module 08: three exercises |
| 8–10 | Project-first plan Days 1–5, compressed |
