# Task: finish the "Evaluation and Observability" capstone evidence pack

You are working in `claude_eng-3/`, on Windows. This folder is the submission root
(the "capstone-submission" folder from the course README). It currently holds only
test-suite output captured on a *different* machine (Linux, `/voc/work/...` paths) for
each of the three reference systems — everything else the submission requires is
missing. Your job is to produce the rest, phase by phase, so a reviewer can open any
file you cite and find the exact value quoted.

Treat `NEEDED.md` and `PYTHON311_SETUP.md` in this folder as obsolete once you've done
Step 0 below (they describe a Linux machine blocked on Python 3.11; this machine has
Python 3.14, which satisfies the project's `>=3.11` requirement) — delete them as part
of your cleanup once Step 0 is confirmed.

## Step 0 — restore the course repo (blocking)

`claude_eng-3/cd15552-Claude-AI-Engineer-Evaluation-and-Observability/` is **not
currently present** in this folder (it disappeared after being cloned once already —
cause unconfirmed, possibly a sync/placeholder issue). A clean copy of the same clone
still exists at `claude_eng/module_3/cd15552-Claude-AI-Engineer-Evaluation-and-Observability/`.
Before anything else:

1. Check whether `claude_eng-3/cd15552-Claude-AI-Engineer-Evaluation-and-Observability/`
   exists and is non-empty.
2. If it is missing or empty, clone it fresh:
   `git clone https://github.com/udacity/cd15552-Claude-AI-Engineer-Evaluation-and-Observability`
   run from inside `claude_eng-3/`.
3. Confirm these three solution folders exist inside it before continuing:
   - `Build a Validated, Routed Insurance Policy Extraction Pipeline/04-hitl-routing/solution/`
   - `Build a Resilient Mortgage Document Extraction System/04-validate-mathematical-consistency/solution/`
   - `Investigate Supply Chain Risk with Multi-Source Synthesis/03-resilient-coordinator/solution/`

Also rename the existing `03-supply-chain-risk/` evidence folder to `03-supply-chain/`
— the course README's submission table uses `03-supply-chain`, not `03-supply-chain-risk`.

## Step 1 — set up a venv per system (none exist yet)

`uv` is not installed in this environment, so use the stdlib venv + pip directly. For
each of the three solution folders above, from inside that folder:

```
python -m venv .venv
.venv/Scripts/python.exe -m pip install -e ".[dev]"
```

(On Windows this nets the console scripts at `.venv/Scripts/policy-extractor.exe`,
`.venv/Scripts/mortgage-extract.exe`, `.venv/Scripts/supply-chain-investigate.exe`,
plus `.venv/Scripts/pytest.exe`, `.venv/Scripts/mypy.exe`, `.venv/Scripts/ruff.exe`.)

Capture `python --version` and a one-line note of this setup method into
`claude_eng-3/environment.txt` (currently missing).

## Step 2 — Reproduce phase (per system, capture every command)

Run each command below from inside that system's `solution/` folder, piping output to
the named file under `claude_eng-3/<evidence-folder>/` (Git Bash: `| tee <path>`;
PowerShell: `| Tee-Object -FilePath <path>`). Overwrite the stale Linux `tests.txt`
files with fresh ones captured on this machine.

**System 1 — `01-policy-pipeline/`** (solution = policy pipeline folder from Step 0):
```
.venv/Scripts/pytest.exe tests/ -v                       → 01-policy-pipeline/tests.txt
.venv/Scripts/mypy.exe policy_extractor/                 → 01-policy-pipeline/static-checks.txt (append mypy then ruff into the same file)
.venv/Scripts/ruff.exe check policy_extractor/ tests/     → append to 01-policy-pipeline/static-checks.txt
```
Then, if `ANTHROPIC_API_KEY` is set:
```
.venv/Scripts/policy-extractor.exe pipeline data/policies/ --routing-out routing_decisions.json --seed 42
                                                           → 01-policy-pipeline/pipeline-run.txt
```
copy the produced `routing_decisions.json` into `01-policy-pipeline/routing_decisions.json`.
**If there is no API access**, instead capture:
```
.venv/Scripts/pytest.exe tests/test_us04_routing.py -v    → 01-policy-pipeline/pipeline-run.txt
```
and note in the file header that this substitutes for the live run.

Regardless of API access, run the pure-Python calibration snippet (no API needed) and
save it to `01-policy-pipeline/calibration-report.txt`:
```python
from policy_extractor.routing import CalibrationLabel, calibration_report
labels = [
    CalibrationLabel(policy_id="POL-1", policy_type="auto",     field="premium_amount", predicted_confidence=0.95, correct=True),
    CalibrationLabel(policy_id="POL-2", policy_type="auto",     field="premium_amount", predicted_confidence=0.95, correct=True),
    CalibrationLabel(policy_id="POL-3", policy_type="auto",     field="premium_amount", predicted_confidence=0.95, correct=True),
    CalibrationLabel(policy_id="POL-4", policy_type="umbrella", field="exclusions",     predicted_confidence=0.93, correct=False),
    CalibrationLabel(policy_id="POL-5", policy_type="umbrella", field="exclusions",     predicted_confidence=0.93, correct=False),
    CalibrationLabel(policy_id="POL-6", policy_type="home",     field="deductible",     predicted_confidence=0.90, correct=True),
]
report = calibration_report(labels)
for (ptype, fname), cell in sorted(report.cells.items()):
    print(f"{ptype:9} {fname:15} n={cell.samples} conf={cell.mean_predicted_confidence:.2f} "
          f"acc={cell.observed_accuracy:.2f} brier={cell.brier_score:.3f}")
print(f"OVERALL brier={report.overall_brier:.3f}")
```
Verify: the `umbrella exclusions` row shows `acc=0.00` despite `conf=0.93`, while
`OVERALL brier` stays moderate — the whole point is that the overall number hides the
bad cell. Also verify the test suite reports 45 passing (expect ~47-48 on this course
version; note any live-API test skip/fail and why — e.g. a pinned model not enabled
for your key is a known, unrelated issue, not a bug in your code).

**System 2 — `02-mortgage-extraction/`**:
```
.venv/Scripts/pytest.exe tests/ -v                        → 02-mortgage-extraction/tests.txt
.venv/Scripts/mypy.exe mortgage_extractor/                → 02-mortgage-extraction/static-checks.txt
.venv/Scripts/ruff.exe check mortgage_extractor/ tests/    → append to static-checks.txt
.venv/Scripts/mortgage-extract.exe fixtures/documents/appraisal_informal_sqft.txt --mode replay
.venv/Scripts/mortgage-extract.exe fixtures/documents/income_missing_bonus.txt --mode replay
.venv/Scripts/mortgage-extract.exe fixtures/documents/income_sum_mismatch.txt  --mode replay
```
Save the three `mortgage-extract` runs together into `02-mortgage-extraction/extract-run.txt`,
and separately save just the `income_sum_mismatch.txt` run (the one that must show a
flagged discrepancy) into `02-mortgage-extraction/discrepancy-run.txt`. Verify:
- `income_sum_mismatch.txt` → consistency discrepancy reported
- `income_missing_bonus.txt` → missing field returns `null`, not invented
- `appraisal_informal_sqft.txt` → "about 2,400 sq ft" normalized to an integer

**System 3 — `03-supply-chain/`** (renamed per Step 0; solution = supply-chain-investigate folder):
```
.venv/Scripts/pytest.exe tests/ -q                                            → 03-supply-chain/tests.txt
.venv/Scripts/mypy.exe supply_chain_risk/                                     → 03-supply-chain/static-checks.txt
.venv/Scripts/ruff.exe check supply_chain_risk/ tests/                        → append to static-checks.txt
.venv/Scripts/supply-chain-investigate.exe meridian --offline                 → 03-supply-chain/investigation-run.txt
.venv/Scripts/supply-chain-investigate.exe meridian --offline --simulate-timeout → 03-supply-chain/timeout-run.txt
```
Copy whatever briefing file/output the first command produces into
`03-supply-chain/briefing.<ext>` (check the solution's README for where it writes the
briefing — likely stdout or a file in the solution folder). Verify: the briefing has
three sections (Well-Established / Contested / Incomplete), lists logistics, and the
on-time-delivery conflict (~95% vs ~78%) appears with both values attributed and dated;
the `--simulate-timeout` run completes with the failed source marked Incomplete.

## Step 3 — Perturb phase (one experiment per system, minimum)

Document each as "change made → prediction → actual result" in `perturbation-log.md`
(template lives in the course repo at
`Project-Evaluation and Observability Project/perturbation-log.md` — copy it to
`claude_eng-3/perturbation-log.md` and fill it in, don't leave the blank template).

- **System 1**: run `.venv/Scripts/pytest.exe tests/test_us01_retry.py -v`, identify the
  test where a null required field escalates with exactly one API call, and cite it by
  name. With API access, optionally also blank a required field in a copied policy
  document and run `policy-extractor extract` on it directly.
- **System 2**: contrast `income_sum_mismatch.txt` (flagged) against
  `appraisal_informal_sqft.txt` (clean) using the two captured runs from Step 2. With
  API access, optionally edit a stated total in a copied fixture and re-run with
  `--mode record`.
- **System 3**: compare `investigation-run.txt` and `timeout-run.txt` from Step 2 —
  show exactly how the Incomplete section differs.

Feel free to design an additional, original perturbation per system — the course notes
this earns more credit than following the starters exactly.

## Step 4 — Reflect phase

Copy `Project-Evaluation and Observability Project/reflection-brief.md` from the course
repo to `claude_eng-3/reflection-brief.md` and fill it in, tying each observed behavior
(calibration hiding a bad cell, the consistency validator catching a mismatch, the
timeout producing an Incomplete section instead of a crash) to the design decision
behind it, in your own words — not a restatement of the course README.

## Step 5 — add screenshots (optional but requested)

At least one screenshot per system's run, saved under
`claude_eng-3/0N-.../screenshots/`. Plain text captures already satisfy the hard
requirement, so this step is lower priority than Steps 2–4.

## Final structure to leave in `claude_eng-3/`

```
claude_eng-3/
├── reflection-brief.md
├── environment.txt
├── perturbation-log.md
├── 01-policy-pipeline/
│   ├── tests.txt
│   ├── static-checks.txt
│   ├── pipeline-run.txt
│   ├── routing_decisions.json      (if API access was available)
│   ├── calibration-report.txt
│   └── screenshots/
├── 02-mortgage-extraction/
│   ├── tests.txt
│   ├── static-checks.txt
│   ├── extract-run.txt
│   ├── discrepancy-run.txt
│   └── screenshots/
└── 03-supply-chain/
    ├── tests.txt
    ├── static-checks.txt
    ├── investigation-run.txt
    ├── briefing.*
    ├── timeout-run.txt
    └── screenshots/
```

(`cd15552-Claude-AI-Engineer-Evaluation-and-Observability/` stays alongside this
structure as the source checkout — it's not itself part of the deliverable, the files
above are.)

## Self-check before calling this done

- [ ] Course repo present and the three solution venvs install cleanly
- [ ] Every command above has a captured output file a reviewer can open
- [ ] Every "Verify" claim above actually holds in the captured output you produced
      (don't assert acc=0.00 or "discrepancy reported" without the line in the file)
- [ ] `perturbation-log.md` and `reflection-brief.md` are filled in, not blank templates
- [ ] `environment.txt` states the Python version and venv setup method actually used
- [ ] Evidence-folder names match the course README table exactly
      (`01-policy-pipeline`, `02-mortgage-extraction`, `03-supply-chain`)
- [ ] `NEEDED.md` / `PYTHON311_SETUP.md` removed once Step 0 is confirmed done
