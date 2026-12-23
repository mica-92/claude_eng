# Perturbation Log

For each system, make one deliberate change to an input or configuration, predict the outcome, run
it, and record what actually happened. See the starters in the Instructions, or design your own (your
own experiment earns more credit).

Note: `ANTHROPIC_API_KEY` was not available in this environment, so the API-requiring variants of
these starters (editing a live document and calling `policy-extractor extract` / `--mode record`)
were not run. All three perturbations below are the no-API-access starters explicitly offered by the
project instructions, and each is grounded in a captured artifact in this evidence pack.

---

### System 1 — validated, routed pipeline

- **Change I made (file + what I changed):** None — this is the "no API access" starter: identify,
  by reading `tests/test_us01_retry.py`, the existing test that exercises a null required field.
- **Command I ran:** `pytest tests/test_us01_retry.py -v` (see `01-policy-pipeline/tests.txt`)
- **What I predicted:** A test exists where a required field comes back `None` from the model and the
  system escalates without burning extra retries on a request that can never succeed.
- **What actually happened (paste the key output line):**
  `tests/test_us01_retry.py::test_ac_01_04_missing_source_halts_immediately PASSED`.
  The test's own docstring states the contract directly: *"Null required field => RetryFutileEscalation,
  exactly one API call."* It builds a `RecordedClient` with a single recorded response (`endorsements: None`),
  calls `extract_with_retry(..., max_retries=3)`, and asserts the result is a `RetryFutileEscalation` for
  field `"endorsements"` — even though up to 3 retries were allowed, only the one pre-recorded response
  was ever consumed.
- **How this differs from the unperturbed run:** A *format* failure (e.g. malformed JSON) retries with
  the error appended to the prompt — the model gets another shot because the mistake is plausibly
  fixable. A *missing-source* failure (the field was never stated in the document) is different: no
  amount of re-prompting invents information that isn't there, so the system halts on attempt 1 instead
  of wasting 2 more API calls chasing a response that cannot change.

---

### System 2 — schema-enforced two-pass extraction

- **Change I made (file + what I changed):** None — this is the "no API access" starter: contrast two
  of the three fixtures already run in replay mode.
- **Command I ran:** `mortgage-extract fixtures/documents/income_sum_mismatch.txt --mode replay` vs.
  `mortgage-extract fixtures/documents/appraisal_informal_sqft.txt --mode replay`
  (both captured in `02-mortgage-extraction/extract-run.txt`; the first alone in `discrepancy-run.txt`)
- **What I predicted:** The mismatch fixture's line items don't sum to its stated total, so the
  consistency validator should flag it (`"consistent": false`); the appraisal fixture has no such
  internal contradiction, so it should pass clean (`"consistent": true`).
- **What actually happened (paste the key output line):**
  `income_sum_mismatch.txt` → `"consistent": false, "discrepancies": [{"field": "total_monthly_income",
  "calculated": 9642.17, "stated": 10892.17, "delta": -1250.0}]`.
  `appraisal_informal_sqft.txt` → `"consistent": true, "discrepancies": []`.
- **How this differs from the unperturbed run:** Both go through the identical two-pass extraction and
  identical validator — there's no special-casing per document. The $1250 gap (which happens to equal
  the extracted `bonus_monthly`) is caught purely because the validator independently recomputes the
  total from line items and compares it to the stated total; it isn't told in advance which document is
  "the bad one."

---

### System 3 — multi-source synthesis

- **Change I made (file + what I changed):** None — this is the exact starter: run with and without
  `--simulate-timeout` and compare the Incomplete section.
- **Command I ran:** `supply-chain-investigate meridian --offline` and
  `supply-chain-investigate meridian --offline --simulate-timeout`
  (captured in `03-supply-chain/investigation-run.txt` and `03-supply-chain/timeout-run.txt`)
- **What I predicted:** Forcing the `logistics` source to fail should move any metric that only
  `logistics` reported into the Incomplete section, annotated as a timeout rather than silently
  dropped, and the run should still finish instead of crashing.
- **What actually happened (paste the key output line):**
  Normal run: `## Contested` contains `on_time_delivery_rate` (95.0% supplier_audit vs. 78.0% logistics)
  and `late_shipment_count` / `average_lead_time_days` both appear in `## Well-Established` sourced
  partly from `logistics`.
  Timeout run: header line `> Sources unavailable: logistics unavailable (timeout)`; `## Contested` is
  now `_none_` (the only contested metric needed the now-missing logistics value to conflict with);
  `## Incomplete` gains `late_shipment_count _[missing source: timeout reading logistics]_`; exit code 0.
- **How this differs from the unperturbed run:** The system doesn't fabricate a value for the metric
  only `logistics` could supply, and it doesn't silently drop it either — it demotes exactly that metric
  to Incomplete with the specific reason ("timeout reading logistics"), while every other metric sourced
  elsewhere is reported unchanged. "Unreachable" and "nothing to report" stay visibly different outcomes.
