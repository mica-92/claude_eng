# Reflection Brief — Evaluation and Observability Capstone

**Name:** Maria Micaela Ninni
**Date:** 2026-12-23

> Ground every answer in your own run. When a question asks for a number, file name, or line, paste
> it from your artifacts — a reviewer should be able to find it. Answers that are correct in the
> abstract but cite nothing do not meet the bar. Keep it short and specific.

---

## 0. Environment

| Field | Value |
|---|---|
| OS & version | Windows 11 Enterprise (10.0.26200) — see `environment.txt` |
| Python version | 3.14.4 |
| Date run | 2026-12-23 |
| Ran any system live? (which) | None against the real Anthropic API — `ANTHROPIC_API_KEY` was not set in this environment. All three systems' offline/replay paths and full `pytest` suites ran for real; see `environment.txt` for the no-API-access notes. |

---

## 1. Validated, routed pipeline

| Evidence | Value |
|---|---|
| Passing test count | 45 passed, 3 skipped (`01-policy-pipeline/tests.txt`) — matches the rubric's "45 passing" exactly, since the 3 skips are the `@pytest.mark.live` tests requiring a real key |
| Routing output file | Not produced — `policy-extractor pipeline` has no offline/replay mode (confirmed via `--help`; it only accepts `policies_dir`, `--routing-out`, `--spot-check-pct`, `--seed`), so it cannot run without `ANTHROPIC_API_KEY`. Followed the project's documented fallback instead and captured `pytest tests/test_us04_routing.py -v` into `01-policy-pipeline/pipeline-run.txt` (9 passed) |
| auto_approve / human_review / spot_check counts | Not available from a live run for the same reason. The routing *logic* is nonetheless exercised and verified by `tests/test_us04_routing.py`'s 9 passing tests, each targeting one routing rule (all-clear → auto_approve, low confidence → human_review, integration failure → human_review, high confidence + reviewer disagreement → still human_review, stratified spot-check sampling, calibration slicing) |

**1a. Retry boundary.** From your perturbation run (a required field removed), paste the escalation
record. How many API calls did the system make, and why is retrying a futile case worse than
escalating it?

> From `perturbation-log.md` / `tests/test_us01_retry.py::test_ac_01_04_missing_source_halts_immediately`:
> the test builds a `RecordedClient` with exactly one recorded response (`endorsements: None` —
> "model couldn't find Schedule A"), calls `extract_with_retry(..., max_retries=3)`, and gets back
> `RetryFutileEscalation(field="endorsements", detected_pattern="endorsements_absent")` after consuming
> only that single response. The system made **one** API call, not three. Retrying would be worse
> because the field is missing from the *source document*, not malformed in the model's answer — no
> rephrased prompt makes the model find text that was never written. Spending 2 more calls (and 2 more
> round-trip latencies) chasing an unfixable case delays the human reviewer's queue for no benefit.

**1b. Reading the router.** Pick one `human_review` record from your routing output. Which of the
three signals (confidence, reviewer, integration) sent it to a human? If you had trusted the model's
confidence alone, what would have happened?

> No live routing output exists in this run (see table above), so I'm citing the equivalent synthetic
> record from `tests/test_us04_routing.py::test_ac_04_05_routing_decisions_written_to_json_file`
> (policy `POL-B`, `policy_type="home"`): its `premium_amount` confidence is set to `0.5` while every
> other field sits at `0.95`. The test asserts `record_b["decision"] == "human_review"` and
> `"premium_amount" in record_b["fields_below_threshold"]` — so **confidence** is the signal that sent
> it to a human; the reviewer and integration signals in that fixture are "all agree" / "all pass." If
> confidence alone had been trusted at the *policy* level instead of the *field* level, the other five
> high-confidence fields would have masked the one weak field in an averaged score, and the record
> would likely have auto-approved with a wrong premium amount silently carried through.

**1c. Where the aggregate lies.** Run the calibration snippet. Quote the one cell whose accuracy lags
its confidence, plus the overall figure. What does slicing by `policy_type × field` catch that a
single number hides?

> From `01-policy-pipeline/calibration-report.txt`:
> `umbrella   exclusions      n=2 conf=0.93 acc=0.00 brier=0.865` against
> `OVERALL brier=0.291`. Slicing by `policy_type × field` catches that the model is confidently wrong
> specifically on umbrella-policy exclusions (93% stated confidence, 0% actually correct) — a
> systematic blind spot a team should fix or route around. The single overall Brier score (0.291,
> "moderate") buries that cell among the well-calibrated `auto`/`premium_amount` and `home`/`deductible`
> cells, so a dashboard showing only the overall number would never surface the one pattern worth
> acting on.

---

## 2. Schema-enforced two-pass extraction

| Evidence | Value |
|---|---|
| Passing test count | 25 passed (`02-mortgage-extraction/tests.txt`) |
| Document run | All three fixtures: `appraisal_informal_sqft.txt`, `income_missing_bonus.txt`, `income_sum_mismatch.txt` (`02-mortgage-extraction/extract-run.txt`) |
| Classified type | Inferred from which top-level section the extraction populates vs. leaves `null`: `appraisal_informal_sqft.txt` → `property` populated, `loan`/`income` null; the two income fixtures → `income` populated, `property`/`loan` null |

**2a. Two guarantees.** Paste your discrepancy-run output. Tool use already forces valid JSON, yet the
validator still catches a bad sum. Why are these two different guarantees? Name one error each cannot
catch.

> From `02-mortgage-extraction/discrepancy-run.txt`: `"consistent": false, "discrepancies": [{"field":
> "total_monthly_income", "calculated": 9642.17, "stated": 10892.17, "delta": -1250.0}]`. Forced tool
> choice guarantees *shape*: every response is syntactically valid JSON matching the schema (a number
> is a number, a required key is present). It cannot guarantee *arithmetic truth* — the model can
> correctly extract `base_monthly=5416.67, bonus_monthly=1250.0, commission_monthly=2140.0,
> overtime_monthly=385.5, other_monthly=450.0` and `stated_monthly_total=10892.17` as individually
> well-formed numbers while the stated total simply doesn't equal their sum. The consistency validator
> catches exactly that arithmetic mismatch by recomputing the total independently — but it would not
> catch a schema violation (e.g. a string where a number belongs), because that's tool-choice's job, not
> the validator's.

**2b. Refusing to fabricate.** Run on a document missing a field. Paste that field's output. Why null
instead of an invented value? Point to the schema choice that allows it.

> From `02-mortgage-extraction/extract-run.txt`, `income_missing_bonus.txt` run:
> `"bonus_monthly": null` (alongside `"bonus_ytd": null`, `"commission_monthly": null`, etc. — only
> `base_monthly: 5673.08` is populated). This is possible because the schema marks these fields
> explicitly nullable (per the course's US01: "at least three nullable fields") rather than requiring a
> value for every key. A model forced to always fill every field with *something* has no way to express
> "the document doesn't say" and ends up inventing a plausible-looking number; a schema that allows
> `null` gives the model a truthful way to report absence instead of fabricating a bonus that was never
> stated.

**2c. Normalization.** Quote one field where the source text and extracted value differ in format
("about 2,400 sq ft" → `2400`). Why normalize at extraction time rather than downstream?

> From `02-mortgage-extraction/extract-run.txt`, `appraisal_informal_sqft.txt` run:
> `"gross_living_area_sqft": 2400` — an integer, extracted from the fixture's informal phrasing
> ("about 2,400 sq ft" per the fixture name and the course's `test_ac_03_04_informal_sqft_normalized_to_integer`
> test). Normalizing at extraction time means every downstream consumer (the consistency validator, a
> database column, a comparison against an appraisal threshold) can treat the field as a plain integer
> without re-parsing free text; pushing normalization downstream would mean every single consumer has to
> re-implement the same "strip commas, drop the word 'about', parse the number" logic, and any consumer
> that forgets to do so gets a silent type mismatch instead of a clean integer.

---

## 3. Multi-source synthesis

| Evidence | Value |
|---|---|
| Passing test count | 34 passed, 3 warnings (`03-supply-chain/tests.txt`) — warnings are a benign Windows `huggingface_hub` symlink notice, not test failures |
| Briefing file | `03-supply-chain/briefing.md` (and the full run capture `investigation-run.txt`) |
| Section the conflict landed in | `## Contested` |

**3a. Annotate, don't arbitrate.** Quote one conflicting-metric pair from your briefing — both values,
sources, dates. Give one way a reader is better served by the preserved conflict than by a single
reconciled number.

> From `03-supply-chain/briefing.md`: `on_time_delivery_rate` — `95.0 percent — supplier_audit (as of
> 2026-04-10)` vs. `78.0 percent — logistics (as of 2026-04-05)`. A reader is better served by seeing
> both numbers with their sources than by one "reconciled" figure (an average, or whichever source
> happened to run last) because the 17-point gap is itself the signal: it tells a buyer that the
> supplier's own self-reported number and an independent logistics tracker disagree sharply on exactly
> the metric that matters most for a sourcing decision — prompting them to ask *why* before committing,
> instead of trusting a single smoothed-over number that hides the disagreement entirely.

**3b. Source goes dark.** Run with `--simulate-timeout`. Paste the part of the briefing showing the
failed source. How is "unreachable" handled differently from "nothing to report," and why does the run
still finish?

> From `03-supply-chain/timeout-run.txt`: header `> Sources unavailable: logistics unavailable
> (timeout)`, and under `## Incomplete`: `late_shipment_count  _[missing source: timeout reading
> logistics]_`. "Unreachable" (a source that should have an answer but couldn't be read) is tagged with
> the specific failure reason ("timeout reading logistics") and demoted to Incomplete; "nothing to
> report" (`production_capacity_utilization`, present in both runs — `_[missing source: no source
> reported this metric]_`) gets a different, generic reason because no source ever covered that metric
> at all, timeout or not. The run still finishes because each metric's data is gathered independently —
> one source's failure doesn't block the coordinator from assembling and rendering every other metric it
> did get.

**3c. Dates as a guardrail.** Quote two claims about the same supplier with different dates. How does
requiring a date stop a time difference from reading as a contradiction?

> From `03-supply-chain/briefing.md`: `port_disruption` — "A 72-hour dockworker strike... beginning
> March 16, 2026" (`industry_news, 2026-03-17`) and `supplier_financial_distress` — "...facing supplier
> financial distress..." (`industry_news, 2026-03-09`). Both are about Meridian but dated eight days
> apart. Requiring a date on every claim means a reader (or the system itself) can tell "this changed
> over time" apart from "these two sources disagree about the same point in time" — without the date,
> an older claim and a newer claim about a fast-moving situation could be misread as two sources
> contradicting each other, when they're really just two snapshots of an evolving situation.

---

## 4. Synthesis

**4a. One principle.** Name the single moment in your runs (system + artifact) where *evaluate the
output, don't trust the model's word* most clearly caught something a trusting design would have
shipped.

> System 2, `02-mortgage-extraction/discrepancy-run.txt`. Tool-choice already forced the model to
> return well-formed JSON with every number in the right place — a design that trusted "valid JSON
> extraction = correct extraction" would have shipped `stated_monthly_total: 10892.17` as-is. The
> consistency validator recomputed the total from the individual line items anyway and caught the
> $1250 gap. Nothing about forced tool use would have caught this; only independently re-deriving and
> comparing the number did.

**4b. Confidence ≠ correctness.** Pick the system where this mattered most, and explain why using
something you observed.

> System 1. `01-policy-pipeline/calibration-report.txt` shows `umbrella exclusions` at `conf=0.93,
> acc=0.00` — the model was *more* confident on the field it got *completely* wrong than on fields it
> got right (`home deductible` at `conf=0.90, acc=1.00`). A routing system that used confidence as a
> direct proxy for correctness would auto-approve exactly the umbrella/exclusions records it should
> most distrust. This mattered most here specifically because the whole point of the routing system is
> to decide, per-record, whether a human needs to look — and this is the one evidenced case where
> trusting the stated confidence number would have produced the opposite of the right decision.

**4c. Apply it.** Describe a real workflow where an LLM pulls structured results from messy input.
Which pattern — validated retry with escalation, independent review with deterministic routing, or
provenance-preserving conflict annotation — would you reach for first, and what would you instrument
to know when it broke?

> A real workflow: extracting line-item totals from vendor invoices (PDFs with inconsistent formats)
> into an accounts-payable system before payment is released. I'd reach for **validated retry with
> escalation** first — invoices have a hard arithmetic ground truth (line items must sum to the stated
> total, same shape as System 2's consistency check), and a wrong total triggering an overpayment is a
> direct financial loss, so the priority is catching and halting on a bad extraction before it reaches
> payment, not reconciling conflicting opinions about it. I'd instrument: the discrepancy rate over
> time per vendor (a sudden spike for one vendor likely means their invoice format changed, not that the
> model got worse), the distribution of `calculated - stated` deltas on flagged invoices (to catch a
> systematic rounding or tax-handling bug versus genuine data entry errors), and — borrowing directly
> from System 1 — a calibration report sliced by vendor and field, because a single "95% accuracy"
> number could easily be hiding one vendor's invoice format that the extractor silently fails on every
> time.
