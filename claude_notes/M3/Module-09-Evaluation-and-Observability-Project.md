# Module 09 — Evaluation and Observability Project

*Course: Agent Evaluation and Observability with Claude · Program: AI Engineering with Claude*

**At a glance:** 5 pages · 1 video (0 with transcripts) · 0 exercises · 0 checkpoints · 0 reflections · answers: no quizzes

> ⚠️ **Deadline:** the project page says the project was **due October 6, 2026**, which has already passed. Check your Udacity dashboard for any extension or grace period.
>
> The Rubric page and the project/submit page (exported under "AI Engineering with Claude") are folded into this module as pages 9.4 and 9.5.

## Contents

- [9.1 Project Overview](#91-project-overview)
- [9.2 Environment Setup](#92-environment-setup)
- [9.3 Instructions](#93-instructions)
- [9.4 Rubric](#94-rubric)
- [9.5 Project Submission](#95-project-submission)
- [Exercise & Reflection Review](#exercise--reflection-review)
- [Answer Key](#answer-key)

---

## 9.1 Project Overview

### Project Overview

In this course you built three systems that give Claude work that must be right:

- a validated, routed insurance-policy extraction pipeline
- a resilient two-pass mortgage-document extraction system
- a provenance-preserving supply-chain risk investigation

In this project you set up all three systems, run them, break them on purpose, and explain why
they behave the way they do. You write no new code. You run the systems and back up their design with your own evidence.

### What You'll Do

- **Reproduce** — install each system and run its full test suite and static checks
- **Run** — execute each system end to end on its bundled data and save what it produces
- **Perturb** — break one input per system and record what the safeguard does
- **Reflect** — answer a short brief, grounding every answer in your own run

### What You'll Submit

- An **evidence pack** — test output, static-check output, and end-to-end runs for all three
  systems, plus the artifacts they generate (routing decisions, structured extractions, an
  executive briefing)
- A **perturbation log** — one experiment per system
- A completed **reflection brief**

### Graded On

- Evidence that all three systems build, run, and pass their checks
- A reflection where every answer cites a real artifact from your run, not a general
  description

### Resources

- The three reference systems (each with a README, `spec/`, and tests)
- The reflection brief and evidence-pack layout in `starter/`
- [Messages API](https://docs.anthropic.com/en/api/messages) ·
  [Message Batches API](https://docs.anthropic.com/en/api/creating-message-batches)

---

## 9.2 Environment Setup

### Prerequisites

- Python 3.11+ (`python3 --version`)
- A terminal and git
- ~300 MB free disk (the supply-chain system downloads a ~90 MB embedding model on first run)

### API Access

Most work runs offline with no key:

- All three **test suites** replay recorded responses
- **Mortgage** runs offline with `--mode replay`
- **Supply chain** runs offline with `--offline`
- The **calibration report** is pure Python

One run uses the live API — the policy **`pipeline`** command. The course workspace gives you
access. Set up your key by following the course's API-key guidance.

> ⚠️ No API access? Use the offline fallback in the Instructions — the policy test suite
> demonstrates the same routing behavior.

### Local Machine Instructions

Set up each project in its own virtual environment. Run from inside each project folder:

```bash
python3 -m venv .venv
.venv/bin/pip install -e ".[dev]"
```

Verify each one:

```bash
# policy pipeline
.venv/bin/pytest tests/ -v

# mortgage
.venv/bin/pytest tests/ -v
.venv/bin/mypy mortgage_extractor/
.venv/bin/ruff check mortgage_extractor/ tests/

# supply chain
.venv/bin/pytest tests/ -q
.venv/bin/mypy supply_chain_risk/
.venv/bin/ruff check supply_chain_risk/ tests/
```

Windows: drop the `.venv/bin/` prefix and use `.venv\Scripts\`.

Optional live runs only:

```bash
export ANTHROPIC_API_KEY=sk-ant-...
```

### Workspace Instructions

The three project folders and Python 3.11+ are already here. Still create a venv per
project.

- **Offline first** — run the suites and the `--offline` investigation with no key
- **First supply-chain run** downloads the embedding model; let it finish
- **Capture as you go** — `tee` each run into your evidence pack:

```bash
.venv/bin/pytest tests/ -v | tee 01-policy-pipeline/tests.txt
```

### Verify Your Setup

From each project folder:

```bash
.venv/bin/pytest tests/ -q
```

All suites should pass (the policy pipeline reports 45). Without a key, one `live` test is
skipped. Skipped is not failed.

---

## 9.3 Instructions

### Project Instructions

Do four phases for all three systems: **reproduce, run, perturb, reflect.** Capture each run
into your evidence pack (`| tee <path>`). Run from each project folder using its `.venv`.
Windows: use `.venv\Scripts\`.

#### System 1 — validated, routed pipeline

```bash
.venv/bin/pytest tests/ -v
.venv/bin/mypy policy_extractor/
.venv/bin/ruff check policy_extractor/ tests/
.venv/bin/policy-extractor pipeline data/policies/ --routing-out routing_decisions.json --seed 42
```

> No API access? Capture `.venv/bin/pytest tests/test_us04_routing.py -v` instead of the live
> run.

#### System 2 — schema-enforced two-pass extraction

```bash
.venv/bin/pytest tests/ -v
.venv/bin/mypy mortgage_extractor/
.venv/bin/ruff check mortgage_extractor/ tests/
.venv/bin/mortgage-extract fixtures/documents/appraisal_informal_sqft.txt --mode replay
.venv/bin/mortgage-extract fixtures/documents/income_missing_bonus.txt --mode replay
.venv/bin/mortgage-extract fixtures/documents/income_sum_mismatch.txt  --mode replay
```

Each fixture exercises one safeguard: unit normalization, a missing field returned as null, and
a line-item sum that fails the consistency check.

#### System 3 — multi-source synthesis

```bash
.venv/bin/pytest tests/ -q
.venv/bin/mypy supply_chain_risk/
.venv/bin/ruff check supply_chain_risk/ tests/
.venv/bin/supply-chain-investigate meridian --offline
.venv/bin/supply-chain-investigate meridian --offline --simulate-timeout
```

The first run produces the briefing; the second forces a source to fail.

#### 📋 Task checklist

Complete each task and capture its output for your evidence pack.

- [ ] Reproduce all three systems: run each test suite plus its `mypy` and `ruff` checks.
- [ ] Run each system end to end and save the artifacts it produces.
- [ ] Generate the calibration report from the snippet below.
- [ ] Run one perturbation per system; record each in your perturbation log.
- [ ] Complete the reflection brief, citing your own artifacts.

*On completion:* All tasks done. Confirm every brief answer points to a real artifact, then assemble your evidence pack.

### Verify Your Runs

**System 1.** Test suite: **45 passing**. The `pipeline` run writes `routing_decisions.json`
and prints `auto_approve` / `human_review` / `spot_check` counts.

Generate the calibration report (pure Python, no API):

```bash
.venv/bin/python - <<'PY'
from policy_extractor.routing import CalibrationLabel, calibration_report
labels = [
    CalibrationLabel(policy_id="POL-1", policy_type="auto",     field="premium_amount", predicted_confidence=0.95, correct=True),
    CalibrationLabel(policy_id="POL-2", policy_type="auto",     field="premium_amount", predicted_confidence=0.95, correct=True),
    CalibrationLabel(policy_id="POL-3", policy_type="auto",     field="premium_amount", predicted_confidence=0.95, correct=True),
    CalibrationLabel(policy_id="POL-4", policy_type="umbrella",  field="exclusions",     predicted_confidence=0.93, correct=False),
    CalibrationLabel(policy_id="POL-5", policy_type="umbrella",  field="exclusions",     predicted_confidence=0.93, correct=False),
    CalibrationLabel(policy_id="POL-6", policy_type="home",     field="deductible",     predicted_confidence=0.90, correct=True),
]
report = calibration_report(labels)
for (ptype, fname), cell in sorted(report.cells.items()):
    print(f"{ptype:9} {fname:15} n={cell.samples} conf={cell.mean_predicted_confidence:.2f} "
          f"acc={cell.observed_accuracy:.2f} brier={cell.brier_score:.3f}")
print(f"OVERALL brier={report.overall_brier:.3f}")
PY
```

Expect the `umbrella / exclusions` cell at `acc=0.00` despite `conf=0.93`, while the overall
number stays moderate. The overall number hides the bad cell.

**System 2.** Each run prints the document type and the extraction:

- `income_sum_mismatch.txt` → consistency discrepancy reported
- `income_missing_bonus.txt` → missing field returns null, not invented
- `appraisal_informal_sqft.txt` → "about 2,400 sq ft" normalized to an integer

**System 3.** The briefing has three sections (Well-Established / Contested / Incomplete) and
lists the logistics. The on-time-delivery conflict (~95% vs ~78%) appears with both values
attributed and dated. `--simulate-timeout` completes with the failed source marked Incomplete.

### Perturbation Starters

One per system (or design your own — your own experiment earns more credit):

- **System 1** — run `.venv/bin/pytest tests/test_us01_retry.py -v` and find the test where a
  null required field escalates with exactly one API call. With API access: blank a required
  field in a copied document and run `policy-extractor extract`.
- **System 2** — contrast `income_sum_mismatch.txt` (flagged) with `appraisal_informal_sqft.txt`
  (clean). With API access: edit a stated total and re-run with `--mode record`.
- **System 3** — run with and without `--simulate-timeout` and compare the Incomplete section.

> 🎬 *Video on this page — no transcript was included in the export.*

### Submission Instructions

Put everything in one folder (or `.zip`) following the starter `README.md` layout. Text captures and
screenshots both work. One rule: a reviewer must be able to open any artifact you cite and find
the value you quoted.

#### Checklist

- [ ] `environment.txt` — Python version and OS
- [ ] Each system: full `pytest` output + `mypy`/`ruff` output
- [ ] System 1: `routing_decisions.json` (or offline `test_us04_routing.py` run) + calibration output
- [ ] System 2: the three `mortgage-extract` runs
- [ ] System 3: the briefing + the `--simulate-timeout` run
- [ ] `perturbation-log.md` — one experiment per system
- [ ] `reflection-brief.md` — every answer grounded in a named artifact
- [ ] At least one screenshot per system

Self-check against the rubric before submitting.

### Summary

- **Reproduce** — prove the systems are healthy
- **Run** — produce the artifacts
- **Perturb** — show the safeguards firing
- **Reflect** — tie each behavior to the decision behind it, in your own words

Submit when your evidence pack and brief tell one story: what you ran, what it did, and why it
was built that way.

---

## 9.4 Rubric

*Rebuilt from the rendered rubric page. The export had no raw data for this page, but the text was complete.*

### Reproduce & Verify

| Criterion | Submission requirements |
|---|---|
| **Reproduce and verify reference systems from source** | (1) The evidence pack contains the full test-suite output for all three systems, each showing the passing test count. (2) It contains the static-analysis output (`mypy` and `ruff`) for all three systems, with no reported errors. (3) A short environment note records the Python version and OS used for the runs. |

### Demonstrate Behavior

| Criterion | Submission requirements |
|---|---|
| **Validation-driven retry, batch processing, and deterministic HITL routing** (System 1) | (1) A full end-to-end pipeline run over the bundled document set, plus the generated routing-decision output file. (2) A sliced (policy-type × field) calibration report, produced by the provided snippet or by the routing test that exercises it. (3) The reflection identifies, from **your own** routing output, at least one record routed to human review, and names which independent signal drove that decision. |
| **Schema-enforced two-pass extraction with arithmetic-consistency validation** (System 2) | (1) A run of the extraction tool over at least one document, showing the classified document type and the structured result. (2) A run in which the consistency validator reports a discrepancy between a line-item sum and a stated total. (3) The reflection explains, from your own output, why a missing field came back empty/null rather than fabricated. |
| **Provenance-preserving multi-source synthesis under conflict and source failure** (System 3) | (1) A full investigation run and the generated briefing, showing the Well-Established, Contested, and Incomplete sections. (2) A run with the source-failure simulation, showing the run completing with the failed source annotated rather than aborting. (3) The reflection quotes one conflicting-metric pair from your own briefing and explains why both values are kept with attribution instead of being reconciled into one. |

### Stress-Test & Reflect

| Criterion | Submission requirements |
|---|---|
| **Trigger and document edge-case behavior through controlled input perturbation** | (1) A perturbation log records, for each of the three systems, one deliberate change to an input or configuration, the command run, and the observed result. (2) Each entry contrasts the observed behavior with what the system does on unperturbed input. |
| **Analyze evaluation, reliability, and observability tradeoffs grounded in observed evidence** | (1) The reflection answers every prompt in the brief. Each answer references a specific artifact from your evidence pack: a quoted value, a file name, a screenshot, or a log line. (2) It includes the synthesis section, connecting the three systems to a reliability principle you would apply to your own work. |

### Suggestions to make your project stand out

- **Regenerate live fixtures.** Run one system against the live API, regenerate the recorded responses, compare a live extraction with the recorded one, and note any drift and what it means for observability over time.
- **Add your own evaluation slice.** Add a new breakdown dimension to the calibration report, or a new stratum to the spot-check sampler, and show the new cell revealing a weakness that an aggregate number hid.
- **Adapt one system to your domain.** Use a small set of your own non-sensitive documents or sources, and report where the schema, prompts, or conflict rules held up and where they broke.
- **Write the on-call note.** Write a half-page runbook for one system: what to check first, which signal can mislead, and what a healthy run looks like.

---

## 9.5 Project Submission

**Due date shown in the export:** October 6, 2026 (already passed; see the warning at the top).

**Submission options** (from the submit page):

- Upload a single **zip file**, with a 500 MB limit (uncompressed).
- *Or* select a **public GitHub repository**. This requires connecting your GitHub account to Udacity.

Follow the starter `README.md` layout. One rule from the Instructions page applies throughout: **a reviewer must be able to open any artifact you cite and find the value you quoted.**

---

## Exercise & Reflection Review

The project is not a coding exercise ("You write no new code"). It has four phases for each of the three systems: **reproduce, run, perturb, reflect.** The detailed runbook, brief-writing guide, and checklists will be in the **Phase 3 Project Guide**. This section only maps the tasks.

| Task (from the task list) | Systems | Evidence produced |
|---|---|---|
| Reproduce: test suite + `mypy` + `ruff` | 1, 2, 3 | Test output with passing counts (System 1 should show **45 passing**; one `live` test may skip without a key), clean static-check output, `environment.txt` |
| Run end to end and save artifacts | 1: `policy-extractor pipeline` (live) or the offline `test_us04_routing.py` fallback · 2: three `mortgage-extract --mode replay` runs · 3: `supply-chain-investigate meridian --offline` | `routing_decisions.json`, extraction outputs, the briefing |
| Calibration report | 1 | Output of the provided snippet. Expect the `umbrella / exclusions` cell at `acc=0.00` despite `conf=0.93`, while the overall number stays moderate. |
| One perturbation per system | 1, 2, 3 | `perturbation-log.md` entries contrasting perturbed vs. unperturbed behavior |
| Reflection brief | all | `reflection-brief.md`: every answer cites a named artifact from **your** runs |

The module has no reflection prompts or quizzes. The brief's prompts are in the starter's reflection template, which isn't in the export.

---

## Answer Key

This lesson has no quizzes or checkpoints.
