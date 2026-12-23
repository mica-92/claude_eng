# Project Guide — Evaluation and Observability

*Built from the project pages (Module 09) and the rubric in the course export. This guide adds structure and explanations. It **supplements** the official starter `README.md` and reflection-brief template, which are not in the export, and never replaces them. Every ⟨placeholder⟩ is a value **you** must take from your own run. I never fill in your numbers.*

> ⚠️ **Deadline:** the project page shows **due October 6, 2026**, which has passed (today is October 7, 2026). Check your Udacity dashboard right away for an extension or grace period, and submit as soon as you can.

## Contents

1. [What is graded, and how](#1-what-is-graded-and-how)
2. [Systems and deliverables](#2-systems-and-deliverables)
3. [Environment setup (project only)](#3-environment-setup-project-only)
4. [Step-by-step runbook](#4-step-by-step-runbook)
5. [Evidence folder and zip layout](#5-evidence-folder-and-zip-layout)
6. [Brief-writing guide by rubric line](#6-brief-writing-guide-by-rubric-line)
7. [Cross-system synthesis cheat sheet](#7-cross-system-synthesis-cheat-sheet)
8. [Stand-out extensions](#8-stand-out-extensions)
9. [Troubleshooting](#9-troubleshooting)
10. [Copy-and-fill brief outline](#10-copy-and-fill-brief-outline)
11. ["Defend your design" drill](#11-defend-your-design-drill)
12. [Artifact → rubric map](#12-artifact--rubric-map)
13. [Final pre-submission checklist](#13-final-pre-submission-checklist)

---

## 1. What is graded, and how

**The task:** set up the three systems you built in the course, run them, break each one on purpose, and explain why they behave as they do. **You write no new code.**

| Graded part | Kind | What makes it pass |
|---|---|---|
| **Evidence pack** | Evidence (captured output) | Test suites with passing counts, clean `mypy`/`ruff`, end-to-end runs, and generated artifacts for all three systems, plus `environment.txt` and at least one screenshot per system |
| **Perturbation log** | Evidence + short analysis | One deliberate change per system, with the command, the result, and a contrast with unperturbed behavior |
| **Reflection brief** | Written reflection | Answers every prompt in the brief; **each answer cites a specific artifact from your own pack** (a quoted value, file name, screenshot, or log line); includes the synthesis section |

**Citation rule (from the Instructions page):** a reviewer must be able to open any artifact you cite and find the value you quoted. General descriptions don't count. The rubric explicitly wants "a real artifact from your run."

**Rubric criteria (5):**

1. Reproduce and verify (×3 systems)
2. Demonstrate System 1 behavior (retry, batch, HITL routing)
3. Demonstrate System 2 behavior (two-pass extraction + consistency)
4. Demonstrate System 3 behavior (synthesis under conflict and failure)
5. Perturbation log + tradeoff analysis (two criteria under "Stress-Test & Reflect")

See Module 09 §9.4 for the full rubric text.

## 2. Systems and deliverables

| System | Source lesson | Folder / package | Run command | Expected tests | Key artifact |
|---|---|---|---|---|---|
| **1** Validated, routed pipeline | M07 | `policy_extractor/` | `.venv/bin/policy-extractor pipeline data/policies/ --routing-out routing_decisions.json --seed 42` | **45 passing** (some `live` tests skip without a key) | `routing_decisions.json` + routing counts + calibration report |
| **2** Schema-enforced two-pass extraction | M04 | `mortgage_extractor/` | `.venv/bin/mortgage-extract fixtures/documents/<fixture>.txt --mode replay` | Not stated in the export. Record your count. | Three extraction outputs (normalization, null, discrepancy) |
| **3** Multi-source synthesis | M08 | `supply_chain_risk/` | `.venv/bin/supply-chain-investigate meridian --offline [--simulate-timeout]` | Not stated in the export. Record your count. | The briefing (three sections) + the timeout-run briefing |

> **Note on skips:** the Environment page says that without a key "one `live` test is skipped." The M07 exercise says "45 passed, 3 skipped." Record exactly what your run reports. Skipped is not failed.

The exact project-folder names come from the course repo (`cd15552-…`). Check the repo's top-level README for which folder holds each finished system.

## 3. Environment setup (project only)

| Item | Detail |
|---|---|
| Versions | Python **3.11+** (`python3 --version`), git, a terminal |
| Disk | About **300 MB** free. System 3 downloads a ~90 MB embedding model (`all-MiniLM-L6-v2`) on first run. |
| Virtual envs | **One per system.** From inside each project folder: `python3 -m venv .venv && .venv/bin/pip install -e ".[dev]"`. On Windows use `.venv\Scripts\`. |
| Offline (no key) | All three test suites replay recorded responses · System 2 `--mode replay` · System 3 `--offline` · the calibration report is pure Python |
| Live (key needed) | Only the System 1 `pipeline` command. Fallback without API access: capture `.venv/bin/pytest tests/test_us04_routing.py -v` instead. |
| API key + base URL | In the Vocareum workspace, both are preset. Locally with a **Vocareum** key, set both `ANTHROPIC_API_KEY=voc-…` **and** `ANTHROPIC_BASE_URL=https://claude.vocareum.com` (Module 01). The project page's `sk-ant-…` example is a direct Anthropic key. |
| Models used by System 1 | Extractor `claude-haiku-4-5-20251001`, reviewer `claude-sonnet-4-6` *(verify against current docs)* |
| Cost | The export gives no dollar figure for the live run. Only one live run is needed. Use only course-named models, because the workspace has a budget. |

## 4. Step-by-step runbook

Do these from each project folder, using its `.venv`. Capture every command with `| tee <path>` (paths shown follow §5).

### 4.0 Environment note

```bash
{ python3 --version; uname -a; } | tee environment.txt     # Windows: use `ver` / systeminfo for the OS
```

- **Capture:** `environment.txt`.
- **Record:** ⟨Python version⟩, ⟨OS name/version⟩.

### 4.1 System 1 — validated, routed pipeline

**Step 1 — Reproduce**

```bash
.venv/bin/pytest tests/ -v              | tee ../evidence/01-policy-pipeline/tests.txt
.venv/bin/mypy policy_extractor/        | tee ../evidence/01-policy-pipeline/mypy.txt
.venv/bin/ruff check policy_extractor/ tests/ | tee ../evidence/01-policy-pipeline/ruff.txt
```

- **Expect:** 45 passing; `mypy` and `ruff` report no errors.
- **Record:** ⟨passed⟩ / ⟨skipped⟩ / ⟨failed = 0⟩, the final `mypy` line, the final `ruff` line.

**Step 2 — Run end to end (live)**

```bash
.venv/bin/policy-extractor pipeline data/policies/ --routing-out routing_decisions.json --seed 42 \
  | tee ../evidence/01-policy-pipeline/pipeline-run.txt
cp routing_decisions.json ../evidence/01-policy-pipeline/
```

- **Expect:** the run writes `routing_decisions.json` and prints counts for `auto_approve`, `human_review`, and `spot_check`.
- **Record:** ⟨auto_approve count⟩, ⟨human_review count⟩, ⟨spot_check count⟩; and one `human_review` record: ⟨policy_id⟩, ⟨reason string⟩, and which signal it shows (⟨fields below threshold / reviewer disagreement / integration failure⟩). Note any retry or escalation lines in the run output.
- **No API access?** Run `.venv/bin/pytest tests/test_us04_routing.py -v | tee …/routing-offline.txt`. Then pick a test name that shows a human-review routing (for example `test_ac_04_06_extractor_high_confidence_with_reviewer_disagreement`) as your cited evidence.

**Step 3 — Calibration report (pure Python)**

Run the snippet exactly as given on the Instructions page (Module 09 §9.3) and `tee` it to `…/calibration.txt`.

- **Expect (course):** the `umbrella / exclusions` cell shows `acc=0.00` despite `conf=0.93`, while the overall Brier stays moderate. "The overall number hides the bad cell."
- **Record:** the umbrella/exclusions line ⟨n, conf, acc, brier⟩ and the ⟨OVERALL brier⟩ line, copied from your output.

**Step 4 — Perturbation** (see §4.4)

### 4.2 System 2 — schema-enforced two-pass extraction

**Step 1 — Reproduce:** run `pytest tests/ -v`, `mypy mortgage_extractor/`, and `ruff check mortgage_extractor/ tests/`, each tee'd to `02-mortgage/`.

- **Record:** ⟨passed count⟩ and a clean `mypy`/`ruff` result.

**Step 2 — Run the three fixtures**

```bash
.venv/bin/mortgage-extract fixtures/documents/appraisal_informal_sqft.txt --mode replay | tee ../evidence/02-mortgage/run-appraisal.txt
.venv/bin/mortgage-extract fixtures/documents/income_missing_bonus.txt   --mode replay | tee ../evidence/02-mortgage/run-missing-bonus.txt
( .venv/bin/mortgage-extract fixtures/documents/income_sum_mismatch.txt --mode replay; echo "exit: $?" ) | tee ../evidence/02-mortgage/run-sum-mismatch.txt
```

> The `( … )` wrapper puts both the run output and the exit code into the file.

| Fixture | Safeguard | Course expectation | Record |
|---|---|---|---|
| `appraisal_informal_sqft.txt` | Unit normalization | "about 2,400 sq ft" → integer | ⟨document type⟩, ⟨gross_living_area_sqft value⟩ |
| `income_missing_bonus.txt` | Missing → null, not invented | `bonus_monthly` is null | ⟨document type⟩, ⟨bonus_monthly as printed⟩ |
| `income_sum_mismatch.txt` | Arithmetic consistency | A discrepancy is reported (M04 lists the fixture as $9,642.17 vs. $10,892.17; the CLI exits with 1 when inconsistent) | ⟨calculated⟩, ⟨stated⟩, ⟨delta⟩, ⟨consistent flag⟩, ⟨exit code⟩ |

### 4.3 System 3 — multi-source synthesis

**Step 1 — Reproduce:** run `pytest tests/ -q`, `mypy supply_chain_risk/`, and `ruff check supply_chain_risk/ tests/`. The first run may pause while the embedding model downloads.

- **Record:** ⟨passed count⟩ and a clean `mypy`/`ruff` result.

**Step 2 — Run, then force a failure**

```bash
.venv/bin/supply-chain-investigate meridian --offline                    | tee ../evidence/03-supply-chain/briefing.txt
.venv/bin/supply-chain-investigate meridian --offline --simulate-timeout | tee ../evidence/03-supply-chain/briefing-timeout.txt
```

- **Expect (course):**
  - The briefing has Well-Established, Contested, and Incomplete sections and lists the logistics data.
  - The on-time conflict (~95% vs. ~78%) appears with both values attributed and dated.
  - The timeout run completes, with logistics marked unavailable and the logistics-only metric under Incomplete.
- **Record:** the exact Contested lines for on-time delivery (⟨value — source (as of date)⟩ ×2); which metrics are in each section in both runs; the "unavailable" line; which metric moved to Incomplete; which metric degraded to single-source.

### 4.4 Perturbations (one per system)

*The course says "your own experiment earns more credit." Course starters are marked **(course)**. Lines marked **(my idea)** are suggestions you should check before relying on them. For those, write down your prediction first, then what you observed.*

| System | Option | Command / change | Contrast with |
|---|---|---|---|
| 1 | **(course)** | Run `.venv/bin/pytest tests/test_us01_retry.py -v` and find the test where a null required field escalates after exactly one API call. | The clean-document test path |
| 1 | **(course, API)** | Copy a policy document, blank a required field, and run `policy-extractor extract <copy> --policy-id <id>` | The same command on the original |
| 1 | **(my idea, offline)** | Copy the calibration snippet and change its labels (e.g. add correct umbrella/exclusions labels, or a new policy type) | The original calibration output |
| 2 | **(course)** | Contrast `income_sum_mismatch.txt` (flagged) with `appraisal_informal_sqft.txt` (clean) | Each other |
| 2 | **(course, API)** | Edit a stated total in a copied fixture and re-run with `--mode record` | The replayed original |
| 3 | **(course)** | Run with and without `--simulate-timeout` and compare the Incomplete section | The normal briefing |
| 3 | **(my idea, offline)** | In a copy of the repo, edit one value in a structured source under `data/meridian/` (e.g. move the audit's on-time figure closer to logistics) and re-run `--offline`. Per the 10% rule, a gap within tolerance should no longer be Contested. Verify this, because the news fixtures are recorded and other sources are local files. | The unedited briefing |

**Each log entry needs:** ⟨what you changed⟩, ⟨exact command⟩, ⟨observed result (quoted)⟩, ⟨normal behavior (quoted)⟩, and ⟨which safeguard fired and why (course vocabulary)⟩.

## 5. Evidence folder and zip layout

The Instructions page says: *"Put everything in one folder (or `.zip`) following the starter `README.md` layout."* **That README is not in the export, so its layout is authoritative.** The only path the course shows is `01-policy-pipeline/tests.txt`. The tree below is a suggestion built from the official checklist. Rename folders to match the README.

```text
evidence/
├── environment.txt                 # Python version + OS               (required)
├── 01-policy-pipeline/             # name shown in the course's tee example
│   ├── tests.txt  mypy.txt  ruff.txt
│   ├── pipeline-run.txt            # or routing-offline.txt (fallback)
│   ├── routing_decisions.json
│   ├── calibration.txt
│   └── screenshot-*.png            # ≥1 per system                       (required)
├── 02-mortgage/                    # suggested name
│   ├── tests.txt  mypy.txt  ruff.txt
│   ├── run-appraisal.txt  run-missing-bonus.txt  run-sum-mismatch.txt
│   └── screenshot-*.png
├── 03-supply-chain/                # suggested name
│   ├── tests.txt  mypy.txt  ruff.txt
│   ├── briefing.txt  briefing-timeout.txt
│   └── screenshot-*.png
├── perturbation-log.md                                                    (required)
└── reflection-brief.md                                                    (required)
```

**Submission:** a zip under 500 MB uncompressed, or a public GitHub repo. Don't include `.venv/` folders or any `.env` file or key.

## 6. Brief-writing guide by rubric line

*The brief's own prompts are in the starter template (not in the export). Answer those prompts. Use this section so that every rubric requirement is covered somewhere in your answers.*

### R1 — Reproduce and verify

- **Explain:** all three systems build, pass their tests, and are statically clean, on a stated environment.
- **Design reason:** recorded responses make the suites deterministic and runnable offline. That reproducibility is what makes a test result trustworthy evidence.
- **Cite:** each `tests.txt`, `mypy.txt`, `ruff.txt`, and `environment.txt`.
- **Skeleton:** "On ⟨OS⟩ with Python ⟨version⟩ (`environment.txt`), System 1 reported ⟨N passed, M skipped⟩ (`01-policy-pipeline/tests.txt`), and `mypy`/`ruff` reported ⟨result line⟩ …"

### R2 — System 1: retry, batch, deterministic HITL routing

- **Explain:** one `human_review` record from **your** `routing_decisions.json`, and which signal drove it. Also explain why routing is the conjunction of three signals, and what the sliced calibration shows.
- **Design reason:**
  - The model's self-rated confidence is one signal of three. A hallucination can still score 0.99.
  - The independent reviewer (a stronger model, given only the source and the extraction) and the integration pass catch what confidence misses.
  - Slicing by policy type × field exposes bad cells that an overall Brier hides.
  - Stratified sampling with `max(1, ceil())` keeps small strata in the drift net.
- **Cite:** `routing_decisions.json` (policy_id + reason), the pipeline-run counts, `calibration.txt` (umbrella/exclusions line vs. the overall line).
- **Skeleton:** "In `routing_decisions.json`, ⟨policy_id⟩ was routed to `human_review` with reason ⟨quoted reason⟩. The signal was ⟨signal⟩, not low confidence alone, because ⟨…⟩. In `calibration.txt`, the umbrella/exclusions cell shows ⟨conf⟩ confidence but ⟨acc⟩ accuracy, while the overall Brier is ⟨value⟩ …"
- Mention retry and batch where your evidence shows them (e.g. retry/escalation lines in the run output, or the retry test from your perturbation).

### R3 — System 2: two-pass extraction + consistency

- **Explain:** the classified document type and the extraction; the discrepancy run; and why the missing field came back null rather than invented.
- **Design reason:**
  - Pass 1 is a forced classify; pass 2 uses `any` over the extractor plus `flag_for_review`.
  - Null comes from three layers working together: the nullable schema field kept out of `required`, the per-document-type `required` list, and the verbatim null rule with the missing-bonus contrastive example.
  - The discrepancy comes from redundant fields: the model states the total, Python sums the line items, and anything beyond a $1.00 tolerance is reported rather than fixed.
- **Cite:** `run-missing-bonus.txt` (the `bonus_monthly` line), `run-sum-mismatch.txt` (calculated/stated/delta + exit code), `run-appraisal.txt` (document type + integer sq ft).
- **Skeleton:** "`run-missing-bonus.txt` shows `bonus_monthly: ⟨value⟩` for a ⟨doc type⟩. The model didn't write 0 because ⟨schema + prompt reason⟩; 0 would assert 'zero earned' rather than 'not reported.' `run-sum-mismatch.txt` reports calculated ⟨x⟩ vs. stated ⟨y⟩ (delta ⟨d⟩) …"

### R4 — System 3: synthesis under conflict and failure

- **Explain:** quote one conflicting pair from **your** briefing, and explain why both are kept; describe the timeout run.
- **Design reason:**
  - "Annotate, don't arbitrate": averaging (e.g. to 86.5%) or picking a source destroys the disagreement, which is itself the signal.
  - Errors are values (`ok=False` + `FailureContext`), and recovery is local.
  - Gaps are scoped to the failed source's exclusive metrics. Shared metrics degrade to single-source.
- **Cite:** `briefing.txt` (Contested lines), `briefing-timeout.txt` (unavailable line + Incomplete section).
- **Skeleton:** "My briefing lists on-time delivery as Contested: ⟨value 1 — source — date⟩ and ⟨value 2 — source — date⟩. Both are kept because ⟨…⟩. With `--simulate-timeout`, the run still completed: ⟨quoted unavailable line⟩; ⟨metric⟩ moved to Incomplete, while ⟨metric⟩ stayed, now single-source …"

### R5a — Perturbation log

- **Explain:** for each system, the change, the command, the result, and the contrast with normal behavior.
- **Design reason:** name the safeguard (e.g. `missing_source` → escalate after one call; consistency validator; scoped gap).
- **Cite:** the log entries plus the run files.
- **Skeleton:** "Change: ⟨…⟩. Command: `⟨…⟩`. Observed: ⟨quoted⟩. Unperturbed: ⟨quoted⟩. This shows ⟨safeguard⟩ because ⟨…⟩."

### R5b — Tradeoffs + synthesis section

- **Explain:** evaluation, reliability, and observability tradeoffs grounded in your evidence; then connect all three systems to one principle you'd apply at work.
- **Design reason (examples to choose from):**
  - Two-pass costs two calls but buys reliable routing.
  - A stronger reviewer costs more but avoids correlated errors.
  - Batch halves cost but can't meet SLAs shorter than its ETA.
  - Tolerances trade false positives against hidden errors.
  - Offline replay buys reproducibility but can drift from live behavior.
- **Cite:** at least one artifact per claim.
- **Skeleton:** "Across the three systems the shared principle is ⟨e.g. never trust the model's own word; verify through independent evidence⟩. System 1 shows it via ⟨artifact⟩, System 2 via ⟨artifact⟩, System 3 via ⟨artifact⟩. In my work I'd apply it by ⟨…⟩."

## 7. Cross-system synthesis cheat sheet

| Principle | System 1 (policy) | System 2 (mortgage) | System 3 (supply chain) |
|---|---|---|---|
| Don't trust the model's word | Independent reviewer + integration pass + calibration | Python recomputes the total | Escalate on rules, never on confidence |
| Absent ≠ zero / ≠ failure | `missing_source` → escalate, no retry | `null` not `0`; `None` not `0.0` | Empty read (`ok=True, []`) vs. failed read (`ok=False`) |
| Surface conflict, don't resolve | Reviewer disagreement → human review | `Discrepancy` record, exit 1 | Contested keeps all values |
| Structure in, structure out | Forced `extract_policy` / `review_extraction` | Forced classify, `any` extract, parse `tool_use` | Uniform `Claim`; structured `FailureContext` |
| Explicit, deterministic decisions | Three-signal routing | Per-document-type `required`; tolerance rule | Three escalation criteria; `REL_TOL` |
| Fail fast / degrade gracefully | Futile-retry escalation; `SLATooTightError` | `flag_for_review`; `UnsupportedDocumentTypeError` | Partial briefing + scoped gaps |
| Observe over time | Stratified spot check, sliced Brier, `validation_history` | Validation report per document | "Unavailable" annotations, provenance dates |
| Tolerances are policy | 0.01 premium; 0.90 confidence | $1.00, strict `>` | 10% relative |

## 8. Stand-out extensions

From the rubric's "Suggestions to Make Your Project Stand Out":

1. **Regenerate live fixtures.** Run one system against the live API, regenerate the recorded responses, compare live vs. recorded extractions, and discuss the drift and what it means for observability.
2. **Add your own evaluation slice.** Add a new breakdown dimension to the calibration report or a new stratum to the sampler, and show it surfacing a weakness the aggregate hid. (The offline calibration-label idea in §4.4 is a starting point.)
3. **Adapt one system to your domain.** Use a small, non-sensitive document or source set from your field, and report where the schema, prompts, or conflict rules held up or broke.
4. **Write the on-call note.** A half-page runbook for one system: what to check first, which signal can mislead (e.g. self-rated confidence), and what a healthy run looks like.

## 9. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Auth errors with a `voc-` key locally | Base URL not set | Set `ANTHROPIC_BASE_URL=https://claude.vocareum.com` |
| A test shows as skipped | `live` test without a key | Expected. Skipped is not failed. Record the count. |
| System 3 seems to hang on first run | Downloading the ~90 MB embedding model | Let it finish; later runs are cached |
| "Collection already exists" (System 3) | Shared Chroma collection name | A course-code issue. Use a fresh run; the solution uses unique names per instance. |
| Commands not found | Not using the project's venv | Run `.venv/bin/<tool>` from inside that project folder |
| Windows paths fail | `.venv/bin` is POSIX-only | Use `.venv\Scripts\` |
| `tee` file contains only "exit: 1" | Pipe placement | Wrap the command and `echo` in `( … )` before `| tee` |
| No API access for the System 1 run | No key/budget | Capture `pytest tests/test_us04_routing.py -v` (official fallback) |
| Mortgage run on an edited fixture fails in replay | No recording for the new input | Use `--mode record` (needs a key) or pick an unedited fixture |
| `mypy`/`ruff` errors | Shouldn't happen on reference systems | Check you're in the right folder with the right venv; reinstall with `pip install -e ".[dev]"` |
| A value you quote isn't in a file | Typed from memory | Re-copy from the artifact; reviewers will check |

## 10. Copy-and-fill brief outline

*Use this alongside the official template: map each template prompt to the matching section below.*

```markdown
# Reflection Brief

## Environment
Python ⟨…⟩ on ⟨OS⟩ — see `environment.txt`.

## System 1 — Validated, routed pipeline
- Tests/static checks: ⟨passed/skipped⟩; mypy ⟨…⟩; ruff ⟨…⟩ (`01-policy-pipeline/tests.txt`, …)
- Routing outcome: ⟨auto / human / spot counts⟩ (`pipeline-run.txt`)
- Human-review example: ⟨policy_id⟩ — reason "⟨quoted⟩" (`routing_decisions.json`). Signal: ⟨…⟩. Why that signal matters: ⟨…⟩
- Calibration: umbrella/exclusions ⟨conf, acc, brier⟩ vs. overall ⟨brier⟩ (`calibration.txt`). What the slice reveals: ⟨…⟩

## System 2 — Two-pass extraction
- Document types + extraction: ⟨…⟩ (`run-appraisal.txt`)
- Missing field: `bonus_monthly` = ⟨…⟩ (`run-missing-bonus.txt`). Why not fabricated: ⟨…⟩
- Discrepancy: calculated ⟨…⟩ vs. stated ⟨…⟩, delta ⟨…⟩, exit ⟨…⟩ (`run-sum-mismatch.txt`). Why surfaced, not fixed: ⟨…⟩

## System 3 — Multi-source synthesis
- Conflict pair: "⟨quoted line 1⟩" / "⟨quoted line 2⟩" (`briefing.txt`). Why both kept: ⟨…⟩
- Source failure: "⟨unavailable line⟩"; Incomplete now lists ⟨…⟩ (`briefing-timeout.txt`). Why the run didn't abort: ⟨…⟩

## Tradeoffs
⟨2–4 tradeoffs, each with an artifact citation⟩

## Synthesis
Principle: ⟨…⟩. Evidence: System 1 ⟨artifact⟩, System 2 ⟨artifact⟩, System 3 ⟨artifact⟩. How I'd apply it: ⟨…⟩
```

```markdown
# Perturbation Log

## System ⟨1/2/3⟩
- Change: ⟨…⟩
- Command: `⟨…⟩`
- Observed: ⟨quoted output⟩ (file: ⟨…⟩)
- Unperturbed behavior: ⟨quoted output⟩ (file: ⟨…⟩)
- Safeguard and why: ⟨…⟩
```

## 11. "Defend your design" drill

| # | Reviewer question | Reason to give (course vocabulary) | Cite |
|---|---|---|---|
| 1 | Why not auto-approve whenever every field is ≥ 0.90 confident? | A hallucination can be rated 0.99. Confidence is one signal of three; reviewer disagreement or an integration failure also forces `human_review`. | Your `human_review` record in `routing_decisions.json` |
| 2 | How do you know the reviewer is independent? | It receives only `<source_document>` + `<proposed_extraction>`, with no extractor history; independence comes from what is left out. A different, stronger model avoids correlated errors. | M07 design + your routing reason showing reviewer disagreement (if present) |
| 3 | Why does the overall Brier look fine if umbrella/exclusions is wrong? | Aggregates hide cells. The sliced report exposes `acc=0.00` at `conf=0.93`. | `calibration.txt` |
| 4 | Why spot-check auto-approves at all? | To catch drift in the high-confidence band. `max(1, ceil())` guarantees small strata are sampled. | `spot_check` count in the pipeline run |
| 5 | Why does a missing required field escalate after one call? | `missing_source` is futile to retry; the source doesn't contain the answer. | The retry test from your perturbation |
| 6 | Why show the model its previous answer on retry? | It can only correct what it sees. The verbatim value anchors the fix to the flagged field. | M07 design (+ retry lines if they appear in your run) |
| 7 | Why null instead of 0 for the bonus? | Absent ≠ zero; 0 would assert "zero earned." The nullable schema, per-type `required`, and verbatim null rule produce null. | `run-missing-bonus.txt` |
| 8 | Why not let the model compute the total? | It may silently "fix" conflicts. Redundant fields let Python check the stated total against the summed line items. | `run-sum-mismatch.txt` |
| 9 | Why a $1.00 tolerance? | It absorbs cent-level rounding without hiding real mismatches. Strict `>`. | Delta in `run-sum-mismatch.txt` |
| 10 | Why classify first, in a separate call? | A forced classify guarantees a structured routing decision. `any` + `flag_for_review` gives a safe bail-out. | Document type in each `mortgage-extract` run |
| 11 | Why not average 95% and 78%? | "Annotate, don't arbitrate." The disagreement is the finding; averaging destroys it. | `briefing.txt` Contested lines |
| 12 | Why didn't the timeout crash the run? | Errors are values (`ok=False` + `FailureContext`), and the coordinator recovers locally. | `briefing-timeout.txt` unavailable line |
| 13 | Why does on-time delivery survive the logistics timeout? | Gaps are scoped to the failed source's exclusive metrics; the audit still reports on-time, so it degrades to single-source. | `briefing-timeout.txt` vs. `briefing.txt` |
| 14 | Why not escalate low-confidence findings? | Escalation runs on explicit, defensible criteria (`needs_identifier`, high-impact Contested or Incomplete), never confidence or sentiment. | Escalation flags in your briefing (if shown) |
| 15 | Can you trust results recorded offline? | Replay makes tests deterministic and reproducible, but live behavior can drift. That is why regenerating fixtures is a stand-out item. | `tests.txt` (+ a live comparison if you did one) |

## 12. Artifact → rubric map

| Artifact | What it proves | Rubric line |
|---|---|---|
| `environment.txt` | Runs are reproducible on a stated setup | R1 |
| `*/tests.txt` (×3) | Each system passes its suite (count visible) | R1 |
| `*/mypy.txt`, `*/ruff.txt` (×3) | Static analysis is clean | R1 |
| `pipeline-run.txt` / `routing-offline.txt` | End-to-end System 1 behavior; retry/escalation; routing counts | R2 |
| `routing_decisions.json` | Deterministic routing with a stated reason per policy | R2 (+ the brief's human-review example) |
| `calibration.txt` | Sliced calibration exposes a hidden bad cell | R2, R5b |
| `run-appraisal.txt` | Classification + structured extraction + normalization | R3 |
| `run-missing-bonus.txt` | Null instead of fabrication | R3 (brief) |
| `run-sum-mismatch.txt` | The consistency validator reports a discrepancy | R3 |
| `briefing.txt` | Three sections; attributed conflict | R4 (+ brief quote) |
| `briefing-timeout.txt` | Graceful degradation with annotation | R4 |
| `perturbation-log.md` | Deliberate edge-case triggers, contrasted with normal behavior | R5a |
| `reflection-brief.md` | Artifact-grounded tradeoffs + synthesis | R2–R4 brief parts, R5b |
| Screenshots (≥1 per system) | Visual confirmation (required by the checklist) | Supports all |

## 13. Final pre-submission checklist

- [ ] **Deadline:** confirmed whether submission is still accepted (the due date was Oct 6, 2026).
- [ ] `environment.txt` with Python version + OS.
- [ ] System 1: tests (45 passing visible), `mypy`, `ruff`; `routing_decisions.json` **or** the offline `test_us04_routing.py` run; calibration output.
- [ ] System 2: tests, `mypy`, `ruff`; all three `mortgage-extract` runs, including the discrepancy and the exit code.
- [ ] System 3: tests, `mypy`, `ruff`; the briefing; the `--simulate-timeout` run.
- [ ] `perturbation-log.md`: three entries, each with change, command, observed result, and unperturbed contrast.
- [ ] `reflection-brief.md`: every template prompt answered; each answer cites a named artifact; one `human_review` record + its signal; the null-field explanation; one quoted conflict pair; the synthesis section.
- [ ] At least one screenshot per system.
- [ ] Spot-check five quoted values: each one is findable in the cited file.
- [ ] Layout matches the starter `README.md`; no `.venv/`, `.env`, or keys; zip < 500 MB (or a public GitHub repo).
- [ ] Self-checked against the rubric (Module 09 §9.4).
