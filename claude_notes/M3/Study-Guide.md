# Study Guide — Agent Evaluation and Observability with Claude

*A condensed review built only from the course export, organized foundations → project systems → capstone. Explanations are paraphrased. Code and numbers are the course's.*

## Contents

- [Part A — Foundations](#part-a--foundations)
- [Part B — Project systems](#part-b--project-systems)
  - [System 2: Mortgage extractor (M04)](#system-2-mortgage-extractor-m04)
  - [System 1: Insurance policy pipeline (M07)](#system-1-insurance-policy-pipeline-m07)
  - [System 3: Supply-chain synthesis (M08)](#system-3-supply-chain-synthesis-m08)
- [Part C — Capstone (M09)](#part-c--capstone-m09)
- [Cross-course principles](#cross-course-principles)
- [Reference tables](#reference-tables)
- [20 self-check questions](#20-self-check-questions)
- [Pre-submission checklist](#pre-submission-checklist)

---

## Part A — Foundations

### Environment (M01)

- **Key and base URL:** the Vocareum key starts with `voc-` and only works through `https://claude.vocareum.com`. Set `ANTHROPIC_BASE_URL` or pass `base_url=`. Never commit keys.
- **Prompt caching:** add `cache_control={"type":"ephemeral"}` at the top level.
  - First call: `cache_creation_input_tokens > 0`. Second call: `cache_read_input_tokens > 0`.
  - If the read stays at 0, something in the prefix is changing.
  - The default TTL is 5 minutes; `"ttl":"1h"` extends it.

### Structured outputs (M02–M03)

- **Idea:** a schema is a binding contract between your code and the model. It replaces regex, try/catch, and null checks.
- **Why it matters:** "just ask for JSON" can produce malformed JSON or missing or extra fields. A 95% success rate means 1 in 20 failures in production.
- **Schema components:** field types, required vs. optional, constraints (ranges, enums), nesting.
- **Agent SDK recipe:**
  1. Define a Zod schema with `.describe()` on each field (descriptions guide the model).
  2. Convert with `zodToJsonSchema(schema, {$refStrategy:"root"})`.
  3. Call `query({prompt, options:{model, outputFormat:{type:"json_schema", schema}}})`.
  4. On `type==="result" && subtype==="success"`, run `Schema.parse(message.structured_output)` for runtime validation and types.
- **Limit:** structured output controls *shape*, not factual accuracy.

### Evaluation concepts (M05)

| Four dimensions | Three strategies | Four components |
|---|---|---|
| Task completion · Quality control · Tool interaction · System metrics | Final-response (black box, can use LLM-as-judge) · Single-step (fast, good for debugging) · Trajectory (full path; richest, most setup) | Inputs · Outputs · Reference data · Evaluators |

Evaluation is a compass rather than a perfect score. Watch out for overfitting to narrow criteria.

### Evaluating Agent SDK agents (M06)

- **`AgentTrace`** = `toolCalls[]` + `result`. You judge the path, not just the answer.
- **`EvaluatorResult`** = `{name, passed, score 0–1, details}`. Partial scores tell you *which* step failed.
- **Tip-calculator demo evaluators:**
  - Tool call: called at all? right tool? required params? values match?
  - Schema validity: `safeParse`, then the ratio of valid fields.
  - Calculation accuracy: compare with a tolerance.
- **Sentiment exercise:** expected tool `mcp__sentiment-analyzer__analyze_sentiment` with a `text` param; schema fields `text, sentiment, confidence, keywords, explanation`; accuracy gives partial credit when the agent says neutral but the expected answer is positive or negative.

---

## Part B — Project systems

### System 2: Mortgage extractor (M04)

**One-sentence idea:** extract mortgage documents into typed JSON that never invents values, normalizes informal numbers, and flags arithmetic that doesn't add up.

**Contracts and rules**

| Layer | Rule |
|---|---|
| Schema | Plain optional = "may not appear" · nullable `["t","null"]` = "present but can be empty" · `enum + "other" + *_detail` = "value space grows." Top-level `required` = `borrower`, `property`, `loan`. Per document type: loan app → borrower, property, loan · appraisal → property · income → borrower, income · `OTHER` → `ValueError`. |
| Tool choice | Pass 1: forced `classify_document`. Pass 2: `any` over `extract_<type>` + `flag_for_review`. Read the `tool_use` block, never the text. Guard `OTHER` in both `run()` and `extract()`. |
| Prompt | Item 1 is verbatim: "Return null for any field not explicitly stated in the document. Do not infer, default, or fabricate." Four contrastive examples (clean, missing, informal, mismatch), each with `<input>`, `<reasoning>`, `<output>`. One shared `NORMALIZATION_RULES`. |
| Validator | `calculated` (Python sum of five `*_monthly` fields) vs. `stated` (from the model). Guards: income present → both non-None → `abs(round(Δ,2)) > 1.00`. Return `None`, not `0.0`, when there are no components. |

**Key numbers:** 800 files/month · 25 min/file · 7% re-key errors (business case) · tolerance $1.00 · mismatch fixture Σ $9,642.17 vs. stated $10,892.17 · CLI exit code 1 when inconsistent · AC-01 = 5 tests.

**Pitfalls:**

- Every section in `required` → fabrication (e.g. `loan.amount = 0`).
- `any` with one tool behaves like forced.
- Criteria numbered `1)` instead of `1.`.
- `bonus_ytd` in the monthly sum.
- `>=` instead of `>`.

**How it's tested:** `tests/test_us01_schema.py`, `test_us02_pipeline.py`, `test_us03_prompts.py`, `test_us04_validator.py` (recorded via `RecordingClient`, offline), plus `mypy` and `ruff`. The CLI has `--mode replay` and `--mode record`.

### System 1: Insurance policy pipeline (M07)

**One-sentence idea:** extract insurance renewals with checks at every step, then route each policy to auto-approve, human review, or spot check, without ever trusting the model's word alone.

**Contracts and rules**

| Layer | Rule |
|---|---|
| Validator | Checks run in order: required-present (`missing_source`) → numeric ranges (`format`) → premium vs. components with tolerance 0.01 (`consistency`). Each error carries a `detected_pattern`. |
| Retry | Forced `extract_policy` with both keys. `format`/`consistency` → append the **raw prior extraction verbatim** inside `<prior_attempt>` and retry (`max_retries=3`). `missing_source` → `RetryFutileEscalation` with no further call. When the budget is exhausted → `retries_exhausted__<pattern>`. The success record has `retry_count`, `final_attempt_index`, `validation_history`. |
| Batch | `custom_id = policy_id`; correlate by ID. Validate every succeeded item. Round 2 = one follow-up batch with feedback; every failure in round 2 is terminal (`batch_item_{status}`). No multi-turn inside a batch. |
| SLA helper | `ValueError` if ≤ 0 · `SLATooTightError` if sla < eta · otherwise `max(1, ceil(24/(sla−eta)))` · at sla == eta, `ceil(24/eta)` |
| Reviewer | `claude-sonnet-4-6` (extractor: `claude-haiku-4-5-20251001`). Input is only `<source_document>` + `<proposed_extraction>`. `review_extraction` is forced. Per-field `agreement` + `review_confidence`. |
| Integration | Coverage limit ≥ Σ endorsement limits (skip if None or sum 0) · endorsement/exclusion bigram overlap → fail · premium vs. components |
| Routing | `human_review` if confidence < 0.90, **or** reviewer disagrees, **or** an integration check fails; else `auto_approve`. Reason order: fields_below, reviewer, integration. |
| Drift | Spot check `max(1, ceil(pct·n))` per `policy_type`, using `random.Random(seed)`. Calibration: per `(policy_type, field)` samples, mean confidence, accuracy, Brier; plus overall Brier. |

**Key numbers:** 2,000 renewals/month · 10 bundled documents (`POL-2025-*.txt`) · batch = 50% price, ≤24h · test targets 13 → 24 → 36 → **45** · fixtures: 001 clean, 009 missing schedule (one call), 010 consistency mismatch.

**Pitfalls:**

- `tool_choice={"name":…}` without `"type"` is treated as auto.
- Same prompt on retry.
- Correlating by index.
- Trusting "succeeded."
- Dividing by `sla_hours`.
- Extractor history passed to the reviewer.
- Same model for extractor and reviewer (correlated errors).
- Exact-string matching for exclusions.
- Confidence-only routing.
- `int()` for strata.
- A single overall Brier.

**How it's tested:** `tests/test_us01_retry.py` … `test_us04_routing.py`. Live tests are marked `@pytest.mark.live` and skip without a key. The key test is `test_ac_04_06_extractor_high_confidence_with_reviewer_disagreement`.

### System 3: Supply-chain synthesis (M08)

**One-sentence idea:** combine four disagreeing sources into a briefing that is honest about agreement, conflict, and gaps, and keeps working when a source fails.

**Contracts and rules**

| Layer | Rule |
|---|---|
| Claim | Frozen; `source_date: date` (required); `confidence` in [0, 1]; `metric_id`; `needs_identifier`; `candidates` as a tuple |
| Readers | audit JSON · logistics CSV (derives on-time % from rows) · quality SQLite · news prose (via extractor). Empty but readable → `ok=True, claims=[]`. Ambiguous name → flag; never guess. |
| Memory | Embed claim text; store the full claim as JSON metadata with the date as an ISO string; unique collection name per instance. |
| Synthesis | Group by metric + merge neighbours that share ≥ 2 name tokens. `REL_TOL = 0.10`. Agree → Well-Established · disagree → Contested (all values, sources, dates; **no average**) · single source → Well-Established + "single source only" · tracked but uncovered → Incomplete. |
| Escalation | `needs_identifier` · high-impact Contested · high-impact Incomplete. **Never** confidence or sentiment. |
| Failure | The reader returns `ok=False` + `FailureContext` (type, attempted, partial results, alternatives). The coordinator keeps successful claims only, notes unavailable sources, and makes gaps only for the failed source's exclusive metrics. |

**Key numbers:** audit 95% vs. logistics 78% on-time · 180 vs. 190 ppm counts as agreement (within 10%) · `all-MiniLM-L6-v2`, about 90 MB.

**Pitfalls:**

- Averaging to 86.5%.
- Raising instead of returning an error value.
- Vectorizing partial results.
- Turning every metric of a failed source into a gap.
- Chroma "collection already exists."

**How it's tested:** `tests/test_readers.py`, `test_memory.py`, `test_synthesis.py`, then the full `tests/`. CLI: `supply-chain-investigate meridian --offline [--simulate-timeout]`.

---

## Part C — Capstone (M09)

**Four phases × three systems:** reproduce (tests + `mypy` + `ruff`) → run (end to end, save artifacts) → perturb (one deliberate change per system) → reflect (every answer cites your own artifact). You write no new code. See **Project-Guide.md** for the runbook.

---

## Cross-course principles

1. **Never trust the model's word that it's right.** Evaluate outputs with validators, reviewers, and calibration.
2. **Absent is not zero.** Use `null` vs. `0`, `None` vs. `0.0`, and empty-read vs. failed-read consistently.
3. **Enforce structure; parse structure.** Force tool calls or `outputFormat`, and read `tool_use` or `structured_output`, never prose.
4. **Cross-check by redundancy.** Derive the same fact two ways (stated vs. calculated) or with two independent opinions (extractor vs. reviewer).
5. **Surface conflict, don't resolve it.** Discrepancy records, Contested sections, `needs_identifier`.
6. **Decide on explicit rules.** Deterministic routing and escalation, not vibes or confidence alone.
7. **Know when not to retry.** `missing_source` and SLA-too-tight cases fail fast.
8. **Degrade gracefully.** Errors as values, local recovery, gaps scoped to exactly what was lost.
9. **Slice your metrics.** An overall number can hide a bad cell. Make sure small strata still get sampled.

## Reference tables

### Commands

| Purpose | Command |
|---|---|
| Create venv (per project) | `python3 -m venv .venv && .venv/bin/pip install -e ".[dev]"` |
| System 1 tests / checks | `.venv/bin/pytest tests/ -v` · `.venv/bin/mypy policy_extractor/` · `.venv/bin/ruff check policy_extractor/ tests/` |
| System 1 run | `.venv/bin/policy-extractor pipeline data/policies/ --routing-out routing_decisions.json --seed 42` |
| System 1 offline fallback | `.venv/bin/pytest tests/test_us04_routing.py -v` |
| System 1 single document | `policy-extractor extract data/policies/POL-2025-009.txt --policy-id POL-2025-009` |
| System 1 batch | `policy-extractor batch data/policies/ --dry-run-sample 3` |
| System 2 tests / checks | `.venv/bin/pytest tests/ -v` · `.venv/bin/mypy mortgage_extractor/` · `.venv/bin/ruff check mortgage_extractor/ tests/` |
| System 2 run | `.venv/bin/mortgage-extract fixtures/documents/<file>.txt --mode replay` |
| System 3 tests / checks | `.venv/bin/pytest tests/ -q` · `.venv/bin/mypy supply_chain_risk/` · `.venv/bin/ruff check supply_chain_risk/ tests/` |
| System 3 run | `.venv/bin/supply-chain-investigate meridian --offline [--simulate-timeout]` |
| TypeScript lessons | `npm install` (repo root) · `cp .env.example .env` · `npm start` |
| Capture output | `<cmd> \| tee <evidence-path>` |

### Numbers

| Value | Meaning | Module |
|---|---|---|
| 95% / 1 in 20 | Parse success rate that is still too low | 02 |
| 1–5, ≤200 / ≤500 chars | Demo rating range, summary limits | 03 |
| $1.00, strict `>` | Mortgage consistency tolerance | 04 |
| 0.01 | Policy premium-components tolerance | 07 |
| 3 | `max_retries` | 07 |
| 50%, 24h | Batch discount, completion bound | 07 |
| 0.90 | Default confidence threshold | 07 |
| `max(1, ceil(pct·n))` | Spot-check sample per stratum | 07 |
| 13 / 24 / 36 / 45 | Cumulative passing tests | 07 |
| 0.10 | Relative tolerance for agreement | 08 |
| ~90 MB | Embedding model download | 08, 09 |
| ~300 MB, Python 3.11+ | Project disk and version requirements | 09 |

## 20 self-check questions

| # | Question | Answered in |
|---|---|---|
| 1 | Why is a 95% JSON-parse success rate unacceptable in production? | M02 |
| 2 | What does `$refStrategy: "root"` do, and why is it needed? | M03 |
| 3 | Where does structured data appear in an Agent SDK response, and why call `.parse()` on it anyway? | M03 |
| 4 | Name the three schema idioms and the kind of absence each handles. | M04 (4.2) |
| 5 | Why is `required` called "a license to fabricate"? | M04 (4.2, 4.4) |
| 6 | Why does `tool_choice: any` need at least two tools? | M04 (4.5) |
| 7 | Why must `extract()` guard `DocumentType.OTHER` when `run()` already does? | M04 (4.7) |
| 8 | What do the three layers of prompt leverage do, and why does `<reasoning>` matter? | M04 (4.8) |
| 9 | Why must `calculated_monthly_total` return `None`, not `0.0`? | M04 (4.11–4.13) |
| 10 | Name the four evaluation dimensions and the three strategies. | M05 |
| 11 | What does an `AgentTrace` capture, and why evaluate the trace and not only the answer? | M06 |
| 12 | Which validator categories trigger a retry, and which escalate immediately? | M07 (7.2–7.4) |
| 13 | What exactly goes into the retry prompt, and why verbatim? | M07 (7.2) |
| 14 | Why correlate batch results by `custom_id`, and why validate "succeeded" items? | M07 (7.5–7.7) |
| 15 | Compute `submission_frequency` for SLA 18h, ETA 12h (show the formula). | M07 (7.5) |
| 16 | How is reviewer independence enforced, and why use a stronger model? | M07 (7.8–7.10) |
| 17 | What does the integration pass catch that the reviewer can't? | M07 (7.8) |
| 18 | State the routing rule, and explain the `max(1, ceil())` clamp and why calibration is sliced. | M07 (7.11–7.13) |
| 19 | Where does a single-source metric go, and when does a finding escalate? | M08 (8.6–8.8) |
| 20 | After a logistics timeout, which metrics become gaps, and which degrade to single-source? | M08 (8.9–8.11) |

## Pre-submission checklist

- [ ] `environment.txt` contains the Python version and OS.
- [ ] Each system has full `pytest` output (passing count visible) and `mypy` + `ruff` output with no errors.
- [ ] System 1: `routing_decisions.json` (or the offline `test_us04_routing.py` run) + calibration output.
- [ ] System 2: three `mortgage-extract` runs (normalization, null, discrepancy).
- [ ] System 3: briefing + `--simulate-timeout` run.
- [ ] `perturbation-log.md`: one entry per system, with change, command, result, and contrast with normal behavior.
- [ ] `reflection-brief.md`: every answer cites a named artifact, and it includes the synthesis section.
- [ ] At least one screenshot per system.
- [ ] Every value you quote can be found in the cited file.
- [ ] Layout follows the starter `README.md`; zip under 500 MB.
