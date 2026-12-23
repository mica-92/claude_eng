# Module 07 — Build a Validated, Routed Insurance Policy Extraction Pipeline

*Course: Agent Evaluation and Observability with Claude · Program: AI Engineering with Claude*

**At a glance:** 13 pages · 5 videos (4 with transcripts) · 4 exercises · 12 checkpoints · 5 reflections · answers: all Official

> **Project system 1** in the final project ("validated, routed pipeline"). Python repo, exercise folders `01-retry-with-error-feedback/`, `02-batch-and-sla/`, `03-independent-review/`, `04-hitl-routing/`. Test targets: 13 → 24 → 36 → 45 passing.

## Contents

- [7.1 Introduction to Insurance Policy Extraction Pipeline](#71-introduction-to-insurance-policy-extraction-pipeline)
- [7.2 Retry With Error Feedback](#72-retry-with-error-feedback)
- [7.3 Exercise: Retry With Error Feedback and Futile-Retry Escalation](#73-exercise-retry-with-error-feedback-and-futile-retry-escalation)
- [7.4 Solution: Retry With Error Feedback and Futile-Retry Escalation](#74-solution-retry-with-error-feedback-and-futile-retry-escalation)
- [7.5 Batch Processing and the SLA Helper](#75-batch-processing-and-the-sla-helper)
- [7.6 Exercise: Batch Processing With SLA-Driven Submission Frequency](#76-exercise-batch-processing-with-sla-driven-submission-frequency)
- [7.7 Solution: Batch Processing With SLA-Driven Submission Frequency](#77-solution-batch-processing-with-sla-driven-submission-frequency)
- [7.8 Independent Review Without Context Contamination](#78-independent-review-without-context-contamination)
- [7.9 Exercise: Independent Reviewer and Within-Policy Integration Pass](#79-exercise-independent-reviewer-and-within-policy-integration-pass)
- [7.10 Solution: Independent Reviewer and Within-Policy Integration Pass](#710-solution-independent-reviewer-and-within-policy-integration-pass)
- [7.11 Deterministic Routing on Three Signals](#711-deterministic-routing-on-three-signals)
- [7.12 Exercise: Deterministic HITL Routing With Stratified Sampling and Calibration](#712-exercise-deterministic-hitl-routing-with-stratified-sampling-and-calibration)
- [7.13 Solution: Deterministic HITL Routing With Stratified Sampling and Calibration](#713-solution-deterministic-hitl-routing-with-stratified-sampling-and-calibration)
- [Exercise & Reflection Review](#exercise--reflection-review)
- [Answer Key](#answer-key)

---

## 7.1 Introduction to Insurance Policy Extraction Pipeline

### See the Finished Project in Action

The video below walks through one full run of the finished pipeline. A directory of 10 renewal documents goes in. The retry loop fires on a malformed premium. One document escalates without retry because the source is missing data. The independent reviewer call fires on a stronger model. The run ends at a JSON file naming which policies can auto-post and which need a human reviewer.

> 🎬 *Video on this page — no transcript was included in the export.*

### Why This Matters at Work

A regional insurance carrier processes about 2,000 policy renewal documents every month. Premiums, deductibles, coverage limits, and endorsement schedules all need to land in the policy administration system before each renewal's anniversary date. When the operations team gets it wrong, the carrier sends out incorrect billing notices, and the call center spends the next quarter cleaning up the mess.

You build the kind of pipeline an applied-LLM engineer would ship on a document-processing team. The pipeline takes messy OCR text, runs it through Claude with checks at every step, and produces a queue of routing decisions an ops manager can act on. By the end you'll have a real Python package with 45 passing tests. It cuts API costs in half. It stops hallucinated values from corrupting downstream billing. And it routes work to humans in a way that catches drift.

### What This Lesson Is Really About: Evaluation and Observability

The insurance pipeline is a means to an end. The real skill underneath every exercise is the theme of this course: **evaluation and observability** for systems built on Claude. One idea ties it all together: *never trust a model's word that it got the answer right.* You evaluate the output. You watch the system over time. You build the plumbing that lets a human see what the model can't tell you itself.

That theme shows up in each of the four exercises.

You evaluate output, not API status. A validator that sorts failures into `format`, `consistency`, and `missing_source` is an evaluation harness. In batch processing, a request that "succeeded" is not the same as an extraction that's *correct*. The success metric and the quality metric are two different things.

You add independent judgment. The reviewer is a second, stronger model that judges the first model's work. The hard part isn't calling the API. The hard part is keeping the judge *independent*, so the extractor's reasoning never contaminates the reviewer's verdict.

You measure calibration and drift. The calibration report asks the question at the heart of observability: when the model says it's 95% confident, is it right 95% of the time, and *where* is it wrong? You slice that report by policy type and field to find the bad cells an overall number would hide. You add a stratified sampler that catches the model drifting before it becomes a quarter-end incident.

You act on the signals. The router turns all of this into a decision. It refuses to auto-approve on the model's self-reported confidence alone when an independent reviewer or a structural check disagrees.

Every validator, reviewer, calibration slice, and drift sampler you build here is a pattern you'll reach for any time you put an LLM in front of work that has to be right.

> 💭 **Reflection R7.1**
>
> Think about a document-heavy workflow you've seen at work or in a project — invoices, forms, contracts, medical records, anything where structured fields get pulled out of messy source text.
>
> Where in that workflow would a wrong value do the most damage downstream? And how would someone even notice it had gone wrong?
>
> *Model answer (derived) in the review section at the end of this file.*

### What You'll Build

You'll build a Python package called `policy_extractor` with a command-line tool. Point it at a directory of insurance renewal documents. For each one, the tool produces either a clean structured extraction record or a routing decision that says "this needs a human."

The package retries the recoverable mistakes and gives up early on the unrecoverable ones. It batches the monthly cycle through the Message Batches API for a 50% cost discount. It gets a second independent reading from a stronger Claude model on every extraction. And it routes each policy to one of three queues: auto-approve, human-review, or spot-check.

### What You'll Learn to Do

By the end of this project, you will be able to:

- Build retry-with-error-feedback loops that pass the prior offending value back to the model, and tell the difference between mistakes a retry can fix and mistakes no retry will ever fix.
- Design batch processing workflows with `custom_id` correlation, per-item failure isolation, and a follow-up batch for the recoverable failures. You'll also work out how often to submit a batch given a stated SLA.
- Run independent reviewers as a second Claude call built only from the source document and the proposed extraction, with no extractor reasoning leaking into the reviewer's prompt. You'll pair that with a within-policy integration pass that catches cross-field contradictions the per-field reviewer can't see.
- Build a deterministic human-in-the-loop router that decides on three independent signals at once. You'll also add a stratified spot-check sampler that catches drift in the high-confidence band before it becomes a quarter-end incident.

### How the Project Unfolds

You assemble the pipeline across four exercises. Each one picks up where the previous one left off. Each one leaves the project runnable with its tests passing.

| Exercise | What you add | Working state when you finish |
|---|---|---|
| 1. Retry With Error Feedback | The single-document extractor, the validator, and the retry loop | 13 tests pass; `policy-extractor extract` works on one document |
| 2. Batch Processing + SLA | Batch submission with one resubmission round, plus the SLA-to-frequency helper | 24 tests pass; `policy-extractor batch` works on a directory |
| 3. Independent Review + Integration | The reviewer call (no extractor context) plus three within-policy integration checks | 36 tests pass; the review and integration layers are callable |
| 4. Deterministic HITL Routing | The router on three signals, the stratified spot-check sampler, and the calibration report | 45 tests pass; the full `policy-extractor pipeline` command works |

By the end of Exercise 4 you have the whole pipeline.

### What You'll Have at the End

- A working Python package (`policy_extractor`) with a command-line tool and 45 passing tests.
- A real test suite that covers each layer in isolation and end-to-end.
- A routing-decision JSON file from one full pipeline run, ready to hand to an ops team.
- A sliced calibration report that shows where the model's self-rated confidence is and is not trustworthy.
- A portfolio-ready demo of the pipeline running on 10 synthetic renewal documents, with no PII and no real carriers.

### Resources

- Starter code for Exercise 1: `01-retry-with-error-feedback/starter/`
- Bundled policy fixtures: `data/policies/POL-2025-*.txt` (10 documents: clean, missing-schedule, and inconsistent-premium cases)
- [Anthropic Messages API reference](https://docs.anthropic.com/en/api/messages)
- [Anthropic Message Batches API reference](https://docs.anthropic.com/en/api/creating-message-batches)

---

## 7.2 Retry With Error Feedback

### Why Naive Retries Get You Stuck

Here's a trap that's easy to fall into. You ask Claude to extract a structured policy record. The premium amount comes back as `-1850.62`. A premium can't be negative, so you retry. The model returns `1850.62`, the rest of the record looks fine, and you move on thinking the retry worked. Three weeks later your billing system flags 40 policies where the model "fixed" the negative premium but quietly changed the deductible on the second pass.

The fix is not "retry more times." The fix is to tell the model exactly what was wrong on the previous attempt, with the offending value embedded verbatim. The fix also means recognizing the cases where no retry will ever work, so you stop spending tokens on doomed attempts.

> 💭 **Reflection R7.2**
>
> The "fixed" premium that quietly changed the deductible is a sneaky kind of failure: the retry looked like it worked.
>
> In your own words, why is a silent wrong-but-plausible value more dangerous than an obviously malformed one? Where would a failure like that surface first — and how long might it take?
>
> *Model answer (derived) in the review section at the end of this file.*

### The Three Moving Parts

Three pieces of code work together.

First, a validator that categorizes the failure. When you check the extraction, you don't just answer "good" or "bad." You answer "good," "bad in a way I can describe and the model can fix," or "bad in a way no retry can fix because the source document doesn't contain the answer." The three categories are `format` (the value is structurally wrong, like a negative premium), `consistency` (the values are individually fine but they contradict each other, like a stated premium that doesn't equal the sum of its line items), and `missing_source` (the document doesn't state this field).

Second, a retry loop that branches on the category. On `format` or `consistency`, you retry. On `missing_source`, you escalate right away and don't call the API again. The escalation goes to a human reviewer with a note explaining what the document was missing.

Third, a prompt-builder that feeds the prior attempt back in. This is the heart of the pattern. The retry prompt contains the raw offending value plus a description of what was wrong. The model can only correct what it can see. If you tell it "the extraction was invalid" it will guess. If you show it `premium_amount: -1850.62` and `the premium amount cannot be negative; re-read the document`, it has a concrete anchor to correct against.

### Key Steps

1. Run the extraction. Force the model into a structured tool call. The Anthropic SDK enforces the schema, so you never have to recover from malformed JSON. You only validate the *content*.
2. Validate the result. Check required fields first. If a required field is `null`, that's `missing_source`. Check numeric ranges next. Negative premium, negative deductible, negative coverage limit are all `format` errors. Check cross-field consistency last. A stated premium that disagrees with the sum of its line items is a `consistency` error.
3. Branch on the category. `missing_source` returns an escalation record right away. `format` or `consistency` appends the prior extraction and error to a list of prior attempts and re-runs the loop.
4. Build the retry prompt with the prior attempt embedded verbatim. Wrap the prior extraction value and the validator's error message in a structured block the model can read. The model then revises the *specific field* the validator flagged, instead of guessing.
5. Cap the retry budget. Three attempts is plenty. If the model can't get it right in three tries on a recoverable failure, escalate. Otherwise you spend money on a doomed run.

### A Representative Snippet

Here is the retry-feedback block. It is close to what you'll write in Exercise 1.

```python
if prior_attempts:
    feedback_blocks = []
    for i, attempt in enumerate(prior_attempts, start=1):
        feedback_blocks.append(
            f"<prior_attempt index=\"{i}\">\n"
            f"  <extraction>{attempt['extraction']}</extraction>\n"
            f"  <validation_error field=\"{attempt['error_field']}\" "
            f"category=\"{attempt['error_category']}\">\n"
            f"    {attempt['error_message']}\n"
            f"  </validation_error>\n"
            f"</prior_attempt>"
        )
    user_content += (
        "\n\nYour previous attempts were rejected by the validator. Review the "
        "errors and produce a corrected extraction.\n\n" + "\n".join(feedback_blocks)
    )
```

The `attempt['extraction']` is the raw dict the model returned last time. Not a description of it. Not a summary. The actual value. That is what gives the model a concrete anchor for the correction.

#### ✅ Checkpoint Q7.1 (single answer)

Consider the following scenario:

Your extractor processes a renewal document and returns a record where every field is present and well-formed, but the stated `premium_amount` of `2,400` doesn't equal the sum of its line items, which add up to `2,650`.

Which failure category should your validator assign to this result?

- **A.** `format` — the premium value is structurally wrong
- **B.** `consistency` — the values are individually fine but contradict each other
- **C.** `missing_source` — the document is missing required data
- **D.** No category — this is a clean extraction

*Answer in the Answer Key at the end of this file.*

#### ✅ Checkpoint Q7.2 (select all that apply)

You're writing the retry prompt that gets sent back to the model after a recoverable validation failure.

Which of the following should that retry prompt include so the model can actually correct its mistake?

(Select all that apply.)

- **A.** The raw offending value from the previous attempt, embedded verbatim
- **B.** A description of what the validator found wrong with that value
- **C.** A paraphrased summary of the error instead of the actual value
- **D.** The full text of every prior attempt's offending field and error
- **E.** The Anthropic API key, so the model can authenticate the retry

*Answer in the Answer Key at the end of this file.*

---

## 7.3 Exercise: Retry With Error Feedback and Futile-Retry Escalation

> Picking up from the demo, you saw the retry-with-error-feedback pattern in isolation. Now it's your turn to wire it up over a real Anthropic API call, with a real validator, a real Anthropic SDK client, and a real policy renewal document as the input.

### What You're Learning Here

You're building a retry loop that can tell the difference between a mistake the model can fix and a mistake the model can never fix. That distinction stops your pipeline from burning tokens on doomed retries and from quietly corrupting downstream systems with hallucinated values.

The mental model has two parts. First, the model can only correct what it can see. Append the prior offending value verbatim to the retry prompt, not a paraphrase of the error. Second, not every validation failure is recoverable. If the source document does not contain the field, no number of retries will produce a real answer. Halt and escalate.

Here is one concrete case. When a policy document says "Endorsements: see attached Schedule A" but Schedule A is not in the document, your validator should return `category="missing_source"` and your retry loop should call the API exactly once. The same document with a negative premium should retry and succeed on attempt two, because the model can see what it returned and revise it.

### Now Apply It to the Single-Document Extractor

You're working on the single-document path of the policy extraction pipeline. Make `policy-extractor extract data/policies/POL-2025-009.txt --policy-id POL-2025-009` return a structured extraction record on a clean document, retry once on a malformed one, and escalate without retry when the document is missing an endorsement schedule.

#### What You'll Build

A working `extract_with_retry` function in `policy_extractor/retry.py`, a `validate_extraction` function (with three helpers) in `policy_extractor/validator.py`, and the retry-feedback block in `policy_extractor/extractor.py`'s `build_extraction_messages`.

#### Requirements

- The extractor calls the Anthropic Messages API with the `extract_policy` tool forced via `tool_choice={"type": "tool", "name": "extract_policy"}`.
- The validator returns a `ValidationError` with a `category` of `"format"`, `"missing_source"`, or `"consistency"` and a `detected_pattern` tag (for example `"negative_premium"`, `"endorsements_absent"`, `"premium_does_not_match_components"`).
- On `format` or `consistency` failure, the retry loop appends the prior extraction and validation error to a `prior_attempts` list and re-runs up to `max_retries=3`. The retry prompt embeds the raw prior value verbatim.
- On `missing_source` failure, the loop returns a `RetryFutileEscalation` immediately and makes no further API call.
- The successful return record carries `retry_count`, `final_attempt_index`, and a `validation_history` listing each rejected attempt with its `detected_pattern`.

#### How This Exercises Retry With Error Feedback

You write the retry loop, the validator's three-stage check, and the feedback block. Together they make a working extractor that tells recoverable failures apart from irrecoverable ones.

#### Resources

- Starter code: `01-retry-with-error-feedback/starter/`
- Sample policies in `data/policies/`. Try `POL-2025-001.txt` for a clean run, `POL-2025-010.txt` for a stated-premium-vs-components mismatch (consistency error), and `POL-2025-009.txt` for an endorsement schedule that is referenced but not enclosed (missing_source).
- [Anthropic Messages API reference](https://docs.anthropic.com/en/api/messages)
- [Anthropic tool use guide](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)

#### 📋 Task checklist

Work through these tasks in order. Each one lands on the LO's retry-with-error-feedback decisions.

- [ ] In `policy_extractor/validator.py`, implement `_check_required_present`, `_check_numeric_ranges`, and `_check_premium_components_consistency`. Order matters: required-present is first, then numeric ranges, then cross-field consistency. Use a tolerance on the floating-point comparison; cents will trip a strict equality check.
- [ ] In `policy_extractor/validator.py`, implement `validate_extraction` to run those three helpers in order and return the first error found (or `None`).
- [ ] In `policy_extractor/extractor.py`, implement the `if prior_attempts:` block inside `build_extraction_messages`. Each prior attempt becomes a `<prior_attempt>` block with the raw prior extraction embedded verbatim.
- [ ] In `policy_extractor/retry.py`, implement the `extract_with_retry` loop. Call the API, parse the tool use, validate, and branch on the validator's category. Halt on `missing_source`. Append to `prior_attempts` on `format` or `consistency` and re-run. Make sure your API call passes `tool_choice={"type": "tool", "name": "extract_policy"}` with both keys; passing only `{"name": "..."}` lets the model decide not to call the tool, and your parser will raise.
- [ ] Run the tests in `tests/test_us01_retry.py` and confirm 13 pass and 1 skips. The skipped one is marked `@pytest.mark.live` and requires `ANTHROPIC_API_KEY`.

*On completion:* All four files in place. Run the verify command to confirm 13 tests pass.

#### Verify

```bash
.venv/bin/pytest tests/test_us01_retry.py -v
```

Target: 13 passed, 1 skipped.

#### Troubleshooting

- **`ValueError: No tool_use block found in response`.** The model returned text instead of calling the tool. Check that you are passing the full `tool_choice={"type": "tool", "name": "extract_policy"}` dict with both keys. Only the `"name"` key alone is not enough.
- **The consistency test fires false positives on every policy with itemized line items.** You wrote `stated == sum(components)`. Use a tolerance: `abs(stated - sum(...)) > 0.01`. Cents drift through floating-point arithmetic.
- **The model "fixes" the wrong field on retry.** Your retry prompt is missing the prior extraction verbatim. Make sure the `<prior_attempt>` block contains the raw extraction dict, not just a description of the error.
- **`POL-2025-009.txt` runs three retries and exhausts the budget instead of escalating after one call.** Your validator is returning the error with the wrong category. The "Schedule A referenced but not enclosed" case should produce `endorsements: null` from the model, and your `_check_required_present` should catch that as `missing_source`.

#### Stretch Challenges (Optional)

- Add a per-policy retry-budget telemetry hook that logs each attempt's `detected_pattern` to stderr. The `summarize_patterns` helper in `policy_extractor/summary.py` will then surface recurring patterns across a full run.
- Extend the validator with a fourth check that flags a deductible larger than the coverage limit. Decide which category that belongs to (`consistency` is the right call). Verify your retry loop handles it the way you expect.

---

## 7.4 Solution: Retry With Error Feedback and Futile-Retry Escalation

<details>
<summary>🎬 Video transcript (auto-generated captions)</summary>

In this video, we are going to pull structured data out of an insurance renewal document, check that it actually makes sense, and then retry in a smart way when the model gets something wrong. The real skill here is twofold. We feed the model's own mistake back to it so it can correct it. We also recognize where a mistake can never be fixed by retrying, we stop early, instead of burning calls. We build it across three files, so let's start with the checks in the validator.py. The job of validate extraction function is to look at one extracted record and return either nothing, meaning it is clean or a single validation error that says what is wrong and which category it falls into. Let me add it. The order of these three checks matter. We look for missing fields first because you cannot range check a value that is not even there. Then we check the numbers are in range because a negative number cannot be cross checked against anything, and consistency comes last, now let me fill in the three checks themselves here. So each check tags its failure with a category. A missing field is missing source, which means the data is just not in the document. A negative number is a format error, and a mismatched premium is a consistency error. The category is what tells the retrial loop what to do next. One detail worth pausing on is right here. We compare the premium to the sum of its parts with a small tolerance $0.01. If you used a plain equal sign instead, floating point math on cents would drift, and you would flag a false error on almost every itemized policy. Now let's open the extractor.py file, where we have the tool schema and the prompt available already. The piece we add is the feedback block inside the built extraction messages function. Let me add it. Within this function, on a retry, we hand the model back exactly what it returned last time and exactly why it was rejected. For each earlier attempt, we build a small block that holds the raw value, the model produced, and the validators complaint about it. This is what makes the correction work. Without the prior value in front of it, the model often fixes the wrong thing by luck, and you just trade one bug for another. Now the loop that ties it together in the retry dot py file. Let me open it. Here is the extract with tri function. It calls the model, validates the result, and then decides what to do based on that category. Let me add it. Let's take a look into this one. If the result is clean, We return the finished record, and we are done. However, if the failure is missing source, we stop right there and return an escalation because no amount of retrying will make the document say something it does not say. For the format or consistency error, we add that attempt to the history and loop again. This time with the feedback block attached. One small thing that trips people up is the tool choice setting. It needs both the type and the name. Leave out the type key, and the model is suddenly free to skip the tool entirely, and then there is no structured output to pars. Let's check this now. The tests for this exercise use a recorded model response, so they run offline with no key and no cost. Let me run them. All checks have passed. They confirm the three checks fire in the right order. The retry prompt really carries the prior value, a missing field escalates without a second call and a recoverable error loops and corrects. Let's step back. We built a loop that does two jobs at once. It gives the model what it needs to fix a real mistake, and it refuses to waste calls on a mistake that can never be fixed. Next, we take this single document extractor and run a whole month of renewals through it with the MH batches API for half the cost.

</details>

### Step-by-Step Solution

Let's walk through the solution one piece at a time, in the same order the system runs them.

#### Step 1. The validator

The validator looks at one extraction dict and returns either `None` (clean) or a `ValidationError` tagged with `category` and `detected_pattern`. The order of the checks matters because the earlier checks short-circuit the later ones. Required-present runs first because a `null` field cannot be range-checked. Numeric range runs next because a negative number cannot be cross-field-consistent. Consistency runs last.

The required-present check walks `_REQUIRED_FIELDS` and returns a `missing_source` error for the first `null` field it finds. The numeric-range check returns a `format` error for the first negative number. The consistency check compares stated `premium_amount` to the sum of `premium_components` with a tolerance of `0.01`, returning a `consistency` error when they diverge. Every failure has a category, and the category tells the retry loop what to do next.

#### Step 2. The retry-feedback block

In `build_extraction_messages`, the `if prior_attempts:` branch builds one `<prior_attempt>` block per prior attempt and concatenates them onto the user message. Each block contains the raw prior extraction dict, the field that failed, the category, the detected pattern, and the validator's message. The model reads those blocks and sees exactly what it returned last time, plus what was wrong with it. That gives it a concrete anchor for the correction. Without the raw prior value the model often "fixes" a different field by luck and you end up with a different bug.

#### Step 3. The retry loop

`extract_with_retry` is a `for attempt_index in range(max_retries + 1)` loop. Each iteration: build the messages with the running `prior_attempts` list, call the API with the tool forced, parse the tool use, validate. The branch on the validator's result is the skill applied: `None` returns the success record, `category == "missing_source"` returns a `RetryFutileEscalation` immediately (no further API call), and any other category appends to `prior_attempts` and loops. If the loop falls through, we have exhausted the budget on a format or consistency failure and we escalate with `retries_exhausted__` prefixed to the last detected pattern.

Notice what the success record carries: `retry_count`, `final_attempt_index`, and a `validation_history` of every rejected attempt with its detected pattern. The run-level aggregator (`summarize_patterns`) reads those histories across a full run and produces a frequency table, so the ops team can see "5 of 10 auto policies hit `premium_does_not_match_components` this month" and investigate upstream.

### Solution Code

Compare your work to the full solution in `01-retry-with-error-feedback/solution/`. The interesting files are `policy_extractor/validator.py`, `policy_extractor/extractor.py` (the `if prior_attempts:` block in `build_extraction_messages`), and `policy_extractor/retry.py`.

### How the Solution Demonstrates Retry With Error Feedback

You wrote a retry loop that does two things at once. First, it gives the model the information it needs to correct its mistakes, by embedding the prior value verbatim. Second, it recognizes when no correction is possible, by categorizing missing-source failures and halting right away. The same pattern shows up any time you ask an LLM to produce structured output you have to validate: document extraction, code generation, data normalization.

### Common Mistakes to Avoid (Optional)

- **Calling the model again with the same prompt on retry.** This is the most common version of the bug. The model has no signal about what went wrong, so it returns either the same output or a different output by luck. Always include the prior offending value and the validator's error in the retry prompt.
- **Treating all validation failures as recoverable.** A document that does not mention the endorsement schedule is not going to start mentioning it after a retry. Categorize the failure as `missing_source` and escalate without spending more tokens.
- **Using `==` for the premium-components consistency check.** Floating-point arithmetic on cents will introduce drift. Use a tolerance like `abs(stated - sum(components)) > 0.01`.
- **Passing only `{"name": "extract_policy"}` to `tool_choice` instead of `{"type": "tool", "name": "extract_policy"}`.** Without the `"type"` key, the SDK treats this as `tool_choice="auto"` and the model can decide not to call the tool at all. The response will then have no `tool_use` block and your parser will raise.

#### ✅ Checkpoint Q7.3 (single answer)

Consider the following scenario:

A renewal document never mentions the endorsement schedule at all, so your extractor returns `null` for that required field. Your validator tags it `missing_source`. In `extract_with_retry`, what should happen next?

- **A.** Return a `RetryFutileEscalation` immediately, without making another API call.
- **B.** Append the prior attempt to `prior_attempts` and loop, like any other failure.
- **C.** Keep retrying until the `max_retries` budget is exhausted, then escalate with the `retries_exhausted__` prefix.
- **D.** Force the tool call again with a stronger model so it can find the missing field.

*Answer in the Answer Key at the end of this file.*

---

## 7.5 Batch Processing and the SLA Helper

### Why Batch the Monthly Cycle

Let's start with the numbers. Your carrier processes 2,000 renewals a month. If you call the real-time Messages API for each one, you pay full price for every call and you tie up a worker waiting on each response. The Message Batches API solves both problems at once. You submit a list of requests as a single batch. The API processes them asynchronously and returns the results within 24 hours, at 50% of the real-time price.

But here's the thing: "asynchronous within 24 hours" is not a free win. If your operations SLA says "all renewals processed within 8 hours of receipt," and the batch API's own ETA is 12 hours, then batching cannot meet your SLA no matter how often you submit. You need a helper that does that math up front and tells you, in plain English, "this SLA is too tight for batching, fall back to the real-time API."

> 💭 **Reflection R7.3**
>
> Think about a workload you've seen where cost and turnaround time pull against each other — a nightly report, a billing run, a queue of documents that has to clear before some cutoff.
>
> Where would the cheaper-but-slower option quietly break a promise? And who would be the first to notice the deadline slipped — the engineer, or the customer downstream?
>
> *Model answer (derived) in the review section at the end of this file.*

### The Three Constraints That Shape the Code

**Constraint 1: per-item correlation by `custom_id`, not by index.** When you submit a batch, you assign each request a `custom_id`. When the results come back, you correlate by that id. You do not use the position in the response list because the API can reorder results, and you do not use the index because partial failures mean some items will be missing from the response entirely.

**Constraint 2: per-item validation runs after the batch ends.** The Batch API's `status="succeeded"` only tells you the API call returned. The model's output can still be malformed, exactly like a real-time call. You still run your validator on every successful item, exactly the same way you did in Exercise 1.

**Constraint 3: no multi-turn tool conversations inside a batch request.** The Batch API does not support multi-turn within one request. If your validator rejects an item on `format` or `consistency`, you cannot retry inside the same batch. You queue the failed items for a follow-up batch with the prior-attempts feedback threaded in.

### Key Steps

1. **Submit one batch.** Build one request per policy with a unique `custom_id`. Submit via `client.messages.batches.create(requests=[...])`. Get back a batch id. The SDK gives you a `BatchClient` boundary you can stub for tests; in production it adapts to `anthropic.Anthropic().messages.batches`.
2. **Collect when it ends.** Poll `client.messages.batches.retrieve(batch_id)` until `processing_status == "ended"`, then iterate `client.messages.batches.results(batch_id)`. Each result is one of `MessageBatchSucceededResult`, `MessageBatchErroredResult`, or `MessageBatchExpiredResult`. Normalize them into your own `BatchItemResult` shape.
3. **Per-item branch.** Walk the results. For each succeeded item with a `tool_input`, run `validate_extraction`. Clean → final record. `missing_source` → escalate. `format`/`consistency` → queue for round 2 with the prior-attempts feedback. Errored or expired → queue for round 2 without feedback.
4. **Round 2 is one follow-up batch.** Submit the queue as a second batch. Treat any second-round failure as terminal escalation. There is no round 3.
5. **The SLA helper is pure math.** Given `sla_hours` and `batch_eta_hours`, compute `head_room = sla_hours - batch_eta_hours`. `head_room` is the longest a request can wait before it must be submitted and still finish in time. If `head_room` is negative, raise `SLATooTightError` and recommend the real-time API. Otherwise return `max(1, ceil(24 / head_room))` as the minimum batches-per-day.

### A Representative Snippet

This is the shape of the SLA helper. Notice the boundary case.

```python
def submission_frequency(*, sla_hours: float, batch_eta_hours: float) -> int:
    if sla_hours <= 0 or batch_eta_hours <= 0:
        raise ValueError("sla_hours and batch_eta_hours must be positive.")
    if sla_hours < batch_eta_hours:
        raise SLATooTightError(
            f"SLA {sla_hours}h is shorter than batch_eta {batch_eta_hours}h. "
            "Batch processing cannot meet this SLA; use the real-time Messages API."
        )
    head_room = sla_hours - batch_eta_hours
    if head_room <= 0:  # sla_hours == batch_eta_hours: submit once per batch cycle
        return max(1, math.ceil(24.0 / batch_eta_hours))
    return max(1, math.ceil(24.0 / head_room))
```

The denominator is `head_room`, not `sla_hours`. That difference is the whole point. A batch takes `batch_eta_hours` to come back, so a request must be submitted at least that long before the deadline. Divide by `sla_hours` and you ignore that turnaround: you submit too rarely, and the last request in a window misses its SLA.
When `sla_hours == batch_eta_hours`, `head_room` is zero. You cannot divide by zero, so the helper falls back to `24 / batch_eta_hours` — one submission per batch cycle, the most often batching can run.

#### ✅ Checkpoint Q7.4 (single answer)

Consider the following scenario:

You submit a batch of 300 renewal requests, each tagged with a unique `custom_id`. When you collect the results, the response list contains only 287 items, and they come back in a different order than you submitted them.

How should your code map each returned result back to the right policy?

- **A.** Correlate each result to its policy by its `custom_id`
- **B.** Match each result to the request at the same index in your submission list
- **C.** Use the position of each result in the response list
- **D.** Discard the whole batch and resubmit, since 13 results are missing

*Answer in the Answer Key at the end of this file.*

#### ✅ Checkpoint Q7.5 (select all that apply)

Your operations team hands you two SLAs to run through `submission_frequency`. The batch API's ETA is fixed at `batch_eta_hours = 12`. SLA A says renewals must process within 8 hours; SLA B says within 24 hours.

Which of the following statements about how the helper handles these cases are correct?

(Select all that apply.)

- **A.** For SLA A (8h), the helper raises `SLATooTightError` and recommends the real-time Messages API
- **B.** For SLA B (24h), `head_room` is 12 and the helper returns a valid batches-per-day number
- **C.** For SLA A (8h), submitting more batches per day would let batching meet the SLA
- **D.** When `sla_hours` equals `batch_eta_hours`, the helper divides by `batch_eta_hours` instead of `head_room`
- **E.** Passing `batch_eta_hours = -12` would still return a frequency for SLA B

*Answer in the Answer Key at the end of this file.*

---

## 7.6 Exercise: Batch Processing With SLA-Driven Submission Frequency

> Picking up from Exercise 1: you have a working single-document extractor with retry-with-error-feedback. In this exercise you plug that per-item logic into the Message Batches API for a 50% cost discount on the monthly cycle, and add the helper that derives submission frequency from an SLA.

### What You're Learning Here

Here's what we're after: you're learning to design a batch processing workflow that can survive partial failures, and to do the math that says whether batching is even viable for your SLA.

The mental model has three load-bearing constraints, and it's worth holding all three in your head before you write a line. First: correlate by `custom_id`, never by index. The Batch API can reorder responses, and partial failures mean some indices will be missing entirely. Second: the Batch API does not support multi-turn tool conversations inside one batch request. If your validator rejects an item, you cannot retry inside the same batch; you queue the item for a follow-up batch with the prior-attempts feedback threaded in. Third: the batch's 24-hour completion contract is the only guaranteed bound. There is no latency SLA. So if your operations SLA is shorter than the batch's own ETA, batching cannot meet it.

**Heads up: a batch item with `status="succeeded"` is not the same as a validated extraction.** The succeeded status only means the API call returned a tool_use block. The model's output can still be malformed (negative premium, mismatched components, missing endorsements). You run your validator on every successful item exactly the same way you did in Exercise 1. If you only check the batch status, you ship corrupt data to the next layer.

### Now Apply It to the Monthly Renewal Cycle

Let's wire up the batch path of the pipeline. Your job is to make `policy-extractor batch data/policies/ --dry-run-sample 3` work end-to-end. The dry-run gate runs three policies real-time first, reports a first-pass success rate, and only authorizes the full bulk batch if the rate clears a configurable threshold.

#### What You'll Build

Two functions in `policy_extractor/batch.py`: `submission_frequency` (the SLA math) and `process_with_resubmission` (the two-round batch flow).

#### Requirements

- `submission_frequency(sla_hours, batch_eta_hours)` raises `SLATooTightError` when `sla_hours < batch_eta_hours`, raises `ValueError` on non-positive inputs, and otherwise returns `max(1, ceil(24 / head_room))` where `head_room = sla_hours - batch_eta_hours`. When `head_room` is zero (`sla_hours == batch_eta_hours`), fall back to `max(1, ceil(24 / batch_eta_hours))` instead of dividing by zero.
- `process_with_resubmission(...)` submits the policies as a single batch with each request keyed by `custom_id = policy_id`.
- Per-item results are routed by `custom_id`. Succeeded + clean validation → final record. Succeeded + `missing_source` → escalate immediately. Succeeded + `format`/`consistency` → queue for one resubmission round with the prior-attempts feedback. Errored / expired / canceled → queue for resubmission without feedback.
- The resubmission round submits a second batch with the queued policies and their prior-attempts threaded in. Any second-round failure (validation or batch-item) escalates as terminal with `detected_pattern` prefixed by `"retries_exhausted__"` or `"batch_item_{status}"`.
- The function returns a dict mapping `policy_id` to either `PolicyExtraction` or `RetryFutileEscalation`.

#### How This Exercises Batch Processing

You write the SLA math, and you write the two-round batch flow with `custom_id` correlation and per-item failure isolation. Each of those is the skill applied to the same project's monthly renewal cycle.

#### Resources

- Starter code: `02-batch-and-sla/starter/`
- Sample policies in `data/policies/`. The bundled set covers all the per-item outcomes you need to test.
- [Anthropic Message Batches API reference](https://docs.anthropic.com/en/api/creating-message-batches)
- [Batches API pricing](https://docs.anthropic.com/en/docs/build-with-claude/batch-processing)

#### 📋 Task checklist

Heads up on the `process_with_resubmission` task below: a `BatchItemResult` with `status="succeeded"` is not yet a validated extraction. Always run `validate_extraction` on every succeeded item before treating its `tool_input` as final. Skipping that step is how malformed extractions slip through to downstream systems.

- [ ] In `policy_extractor/batch.py`, implement `submission_frequency`. Start with the `SLATooTightError` guard. Then compute `head_room` and return the ceil-division. Watch the denominator at the boundary case where `sla_hours == batch_eta_hours`.
- [ ] In `policy_extractor/batch.py`, implement Round 1 of `process_with_resubmission`. Build the requests via `_build_request`, submit, collect, and walk the per-item results. For each succeeded item, call `validate_extraction` and branch on the result. Queue format/consistency failures with prior-attempts feedback. Queue errored/expired items without feedback.
- [ ] In `policy_extractor/batch.py`, implement Round 2 of `process_with_resubmission`. Build resubmission requests with `prior_attempts=prior or None`. Submit, collect, and walk again. Treat any second-round failure as terminal escalation.
- [ ] Run the tests and confirm 24 pass and 2 skip.

*On completion:* Batch processing layer is in place. Run the verify command to confirm 24 tests pass cumulatively.

#### Verify

```bash
.venv/bin/pytest tests/test_us01_retry.py tests/test_us02_batch.py -v
```

Target: 24 passed, 2 skipped.

#### Troubleshooting

- **All test results come back keyed by integer indices, not policy ids.** You are correlating by position in the response list. Use `item.custom_id` instead. The Batch API can reorder.
- **One test asserts a `format` failure was resubmitted, but your code reports it as terminal escalation.** You categorized the error wrong, or you put it on the wrong path in the round 1 branch. The branch is: succeeded + clean → final, succeeded + missing_source → escalate immediately, succeeded + format/consistency → queue for Round 2.
- **`submission_frequency(sla_hours=24, batch_eta_hours=24)` returns `1` but you expected something else.** That is actually correct. At the boundary, `head_room` is zero, so the helper falls back to `ceil(24 / batch_eta_hours) = ceil(24 / 24) = 1` batch per day. The test for this boundary case is checking that you didn't silently divide by zero or return `0` here.
- **`SLATooTightError` is being raised for SLAs that should be valid.** Check your inequality. The guard is `sla_hours < batch_eta_hours`, strictly less than. Equal SLAs are tight but viable.

#### Stretch Challenges (Optional)

- Add a third round of resubmission for batch-level failures (where the entire batch errored, not individual items). Decide what the budget should be and how to surface the failure mode to the caller.
- Generalize `_build_request` to accept a `tool_choice` override, so callers can swap in a different tool definition for related batch jobs (claims intake, endorsement processing) without touching the orchestration.

---

## 7.7 Solution: Batch Processing With SLA-Driven Submission Frequency

<details>
<summary>🎬 Video transcript (auto-generated captions)</summary>

In the last exercise, we built an extractor that handles one document at a time with tries. Now we are going to run a whole month of renewals through it around 2000 documents and cut the cost in half using the message batch as API. Before any of that, there is a small piece of math that tells us how often to submit a batch so we still hit our deadline. It all lives in the batch.py file, so let's start with that math. The submission frequency function is pure math with one important guard. Let me add it. First, the guard, if the deadline is actually shorter than the time one batch takes to finish, we raise. Batching simply cannot meet that deadline, so the right answer is to fall back to the real time API and here is the part that is easy to get wrong. The denominator is the head room plus the batch time, not just the deadline on its own. Right at the boundary where your deadline equals the batch time, those two happen to match, but a few hours apart, they drift, and dividing by the deadline alone gives you a frequency that is too loose, so your last patch of the day misses its window. Now the main flow, the process with resubmission function. It submits everything as one batch and then gives the recoverable failures exactly one more retry. Let me add it. In the first round, we build one request per policy and submit them all as one batch. Then we walk the results and here is the careful part. We validate every item that comes back as succeeded. Because in batch world, succeeded only means the API call returned a tool block, it says nothing about whether the values make sense so we run the same validator from last time on each one. A clean result becomes a record, a missing field escalates, and a recoverable error goes into a Q for one more try. Notice we line everything up by its custom ID, never by position. The batch can come back in a different order or drop an item, so the ID is the only safe way to match a result to its policy. Then the second round takes just that queue and resubmits it. This time carrying the prior value and the error, so the model can correct itself and round two is the end of the line. Anything still failing escalates to a human. There is no round three because a batch cannot hold a multi ton conversation. Now let's run the tests. All 26 passed. On top of last exercises tests, these confirm the SLA math, the per item validation, the custom ID matching, and the single resubmission round. Let's step back. We turned a one at a time extractor into a batch pipeline that is correlated, validated, and self correcting at half the API cost. Next, we add a second independent reader that double checks every extraction with a stronger model.

</details>

### Step-by-Step Solution

Let's walk through the three pieces you built, in the order they run.

#### Step 1. `submission_frequency`

The function is pure math with one guard. The guard rejects negative inputs, then rejects SLAs that are shorter than the batch's own ETA (the batch cannot finish in time no matter how often you submit). Otherwise it computes `head_room = sla_hours - batch_eta_hours` and returns `max(1, ceil(24 / head_room))`.

The denominator is `head_room`, not `sla_hours`. A batch takes `batch_eta_hours` to come back, so each request must be submitted at least that long before the deadline. Divide by `sla_hours` and you ignore that turnaround: you submit too rarely, and the last request in a window misses its SLA. At the boundary `sla_hours == batch_eta_hours`, `head_room` is zero. You cannot divide by zero, so the helper falls back to `24 / batch_eta_hours` — one submission per batch cycle.

#### Step 2. `process_with_resubmission` round 1

You build one request per `(policy_id, document)` pair via `_build_request` and submit the batch via `batch_client.submit`. Then you collect the results.

Notice that the per-item walk is the core of the LO. For each `BatchItemResult`, you read the `status` and the `tool_input`. A succeeded item with a tool_input is the path where you have to be careful: you call `validate_extraction(tool_input)` and branch on the result. Clean → `build_extraction(...)` into `final`. `missing_source` → `RetryFutileEscalation`. `format` or `consistency` → record the error in `history` and append the policy to the retry queue with prior-attempts carrying the offending value verbatim. Errored, expired, and canceled items go to the queue without prior-attempts feedback.

Here's why every succeeded item still gets validated: "succeeded" in batch land means only "the API call returned a tool_use block." It says nothing about whether the model's output is sensible. If you skip the validation, you ship malformed extractions to the next layer.

#### Step 3. `process_with_resubmission` round 2

If anything is queued, you build a second batch with `_build_request(pid, docs_by_id[pid], model=model, prior_attempts=prior or None)` and submit it. The `prior_attempts` argument is what threads the round-1 error feedback into the round-2 prompt, so the model sees what it produced last time and what was wrong.

Round 2's per-item walk is the same shape as round 1, but every failure path is terminal. There is no round 3. Succeeded + valid → final record. Succeeded + missing_source → escalate. Succeeded + format/consistency on second try → escalate with detected_pattern prefixed by `retries_exhausted__`. Non-succeeded → escalate with `batch_item_{status}`.

### Solution Code

Compare your work to the full solution in `02-batch-and-sla/solution/`. The interesting file is `policy_extractor/batch.py`.

### How the Solution Demonstrates Batch Processing

Take a step back and look at what you built. You wrote the batch processing layer with three properties that production systems need. Correlation by `custom_id`, so reordering and partial failures don't break the mapping. Per-item validation after the batch ends, so malformed extractions don't sneak through on a "succeeded" status. A single resubmission round with prior-attempts feedback, so recoverable failures self-correct. And on top of that you wrote a small pure helper that does the SLA math up front, so the team knows when batching is the right tool and when to fall back to the real-time API.

### Common Mistakes to Avoid (Optional)

A few traps tend to catch people on this layer. Here's what to watch for.

- **Correlating by index instead of `custom_id`.** This works on a test set with no failures, then breaks the first time the API reorders a response or drops an item. Always use `item.custom_id`.
- **Treating `status="succeeded"` as the final answer.** Run the validator on every succeeded item. The "succeeded" status only says the API call returned a tool_use block; the model's output can still be malformed.
- **Putting retry logic inside the per-item batch params.** The Batch API does not support multi-turn tool conversations inside one batch request. Format and consistency retries must be a follow-up batch.
- **Dividing 24 by the SLA in `submission_frequency`.** The right denominator is `head_room`, which leaves room for the batch's own ETA. Dividing by `sla_hours` ignores that turnaround, so you submit too rarely and the last request in a window misses its SLA.

#### ✅ Checkpoint Q7.6 (single answer)

Consider the following scenario:

Your ops team runs the monthly batch with a stated SLA of 6 hours, and the batch's own ETA is 6 hours. A teammate wrote `submission_frequency` using `ceil(24 / sla_hours)` instead of `ceil(24 / head_room)`. On this run the two formulas return the same number, so the tests pass — but next month the SLA loosens to 10 hours while the ETA stays at 6.

What happens with the `24 / sla_hours` version once the SLA and the ETA diverge?

- **A.** It computes a too-loose frequency, so fewer batches get submitted than the deadline actually requires and the last batch of the day can miss its SLA.
- **B.** It computes a too-tight frequency, submitting far more batches than needed and wasting the batch discount.
- **C.** It raises an error, because the guard rejects any case where the SLA differs from the batch ETA.
- **D.** Nothing changes — the two formulas are mathematically equivalent for all inputs, so the result stays correct.

*Answer in the Answer Key at the end of this file.*

---

## 7.8 Independent Review Without Context Contamination

### When "Just Ask Claude to Check It" Goes Wrong

Here's a trap that looks like a feature. You finish your extractor. You add a review step: "ask Claude to double-check the extraction." So you pass the extractor's full message history to a second `messages.create` call, append a "now verify this" message, and call it independent review. Six weeks later, your review layer is rubber-stamping bad extractions because the second call inherited the first call's reasoning. The "independent" reviewer is reading the extractor's own justification for the answer and nodding along.

Independence in this pattern is not an SDK feature. There is no `messages.create(independent=True)` flag. Independence is enforced by what you *do not put in the prompt*. The reviewer receives only two things: the original source document, and the proposed extraction. Nothing from the extractor's prompts, scratchpad, tool-call history, or chain of thought flows into the reviewer's context. If you find yourself passing `[messages_from_extractor, new_user_msg]` to the reviewer for "context," stop. That defeats the entire pattern.

> 💭 **Reflection R7.4**
>
> Think about a review or approval step you've seen at work — a second set of eyes on a pull request, a sign-off on an invoice, a peer review of an analysis.
>
> What would change if the reviewer could see all of the original author's private reasoning before forming their own opinion? Where would that contamination do the most damage — and how would anyone even notice the reviews had stopped being independent?
>
> *Model answer (derived) in the review section at the end of this file.*

### Why a Stronger Model for Review

Model choice here is a deliberate decision. The extractor uses Haiku because it is fast and cheap and good enough for the 90% of policies where the document is clean. The reviewer uses Sonnet because the 10% where the document is messy is exactly where Haiku might cut a corner and Sonnet might catch it. This is a cost-quality split: cheap extractor, stronger reviewer. The pipeline writes both per-field confidence scores into the routing decision so the human reviewer can see "the extractor was 0.95 confident, but the reviewer disagreed on this field."

### Why You Also Need an Integration Pass

The reviewer alone can't close one gap. Per-field independent review catches errors where the extractor read the wrong value from the source document. It does not catch errors where every individual field is fine but the fields contradict each other. Consider a policy where the extractor read `coverage_limit = 250000` and read three endorsements each with `limit = 100000`. Per-field, the reviewer might agree with every value. As a system, the policy is broken: the endorsements together promise more coverage than the primary limit can pay out.

That is what the integration pass catches. It runs pure cross-field consistency checks within one policy: `coverage_limit >= sum(endorsements.limit)`, endorsements vs exclusions non-contradiction, premium-vs-components match. Each check emits an `IntegrationFinding` with a status and a detail string. The findings join the reviewer's disagreements as inputs to the routing layer.

### Key Steps

1. **Build the reviewer's messages from only the source and the extraction.** The user message wraps `<source_document>` and `<proposed_extraction>` in two XML blocks. The system prompt explicitly tells the model "you have no access to the extractor's reasoning, tool-call history, or scratchpad." There is no message history from the extractor anywhere in this call.
2. **Force the reviewer into a structured tool call.** Use `tool_choice={"type": "tool", "name": "review_extraction"}` so the reviewer always returns the same per-field shape. Each `field_review` carries an `agreement` ("agree" or "disagree") and a `review_confidence` in `[0.0, 1.0]`.
3. **Use a stronger model for the reviewer than for the extractor.** This is a cost-quality decision. Haiku extracts cheaply on the easy cases; Sonnet catches what Haiku might miss on the messy ones.
4. **Run the integration pass right after the reviewer.** It is a pure function over the extracted record (no API call). The three minimum checks: coverage limit vs endorsement sum, endorsements vs exclusions non-contradiction, premium vs components match.
5. **Match endorsements to exclusions with a fuzzy bigram overlap, not an exact string match.** "Roadside Assistance Coverage" and "Loss while using vehicle for roadside towing" never match exactly, but they share content-word bigrams. Bigrams plus a stopword list is the cheapest workable middle ground.

### A Representative Snippet

Here is the reviewer's user content. Notice what is *not* in it: no `extractor_messages`, no `thinking_block`, no `tool_use_id` references.

```python
extraction_json = json.dumps(extracted_record, indent=2, sort_keys=True)
user_content = (
    "<source_document>\n"
    f"{source_document.strip()}\n"
    "</source_document>\n\n"
    "<proposed_extraction>\n"
    f"{extraction_json}\n"
    "</proposed_extraction>"
)
```

This is `(source_document, extracted_record)` and nothing else.

#### ✅ Checkpoint Q7.7 (single answer)

Consider the following scenario:

A teammate wants to "give the reviewer more context," so they build the reviewer's call by passing in the extractor's full message history — its prompts, its tool-call records, and its chain-of-thought scratchpad — and then append a "now verify this extraction" user message.

What is the most important problem with this approach?

- **A.** The reviewer is no longer independent — it inherits the extractor's reasoning and tends to agree with it instead of forming its own judgment
- **B.** It costs slightly more tokens, but the review quality is otherwise unaffected
- **C.** They forgot to set `messages.create(independent=True)`, which would have isolated the call
- **D.** The problem is only that the reviewer must use the same model as the extractor for the history to parse correctly

*Answer in the Answer Key at the end of this file.*

#### ✅ Checkpoint Q7.8 (select all that apply)

You're reviewing a policy where the extractor read `coverage_limit = 250000` and read three endorsements, each with `limit = 100000`. The per-field independent reviewer ran first and agreed with every single field value.

Which statements about this situation are true?

(Select all that apply.)

- **A.** As a system the policy is broken — the endorsements together promise more coverage than the primary limit can pay out
- **B.** The integration pass is what catches this, via a `coverage_limit >= sum(endorsements.limit)` check
- **C.** Per-field review legitimately agreed because each value is fine in isolation; it isn't designed to catch cross-field contradictions
- **D.** The integration pass requires its own Claude API call to reason about the contradiction
- **E.** The reviewer agreeing with every field proves the reviewer is broken and should be rerun on a stronger model

*Answer in the Answer Key at the end of this file.*

---

## 7.9 Exercise: Independent Reviewer and Within-Policy Integration Pass

> Picking up from Exercise 2, you've got extraction with retry and batch processing working. In this exercise you add the second-pass QA layer: an independent Claude reviewer (a stronger model, with no access to the extractor's prompts) plus a within-policy integration pass that catches contradictions the per-field reviewer cannot see.

### What You're Learning Here

In this exercise you build a reviewer that is independent by construction, paired with a pure cross-field check that catches systemic errors a per-field reviewer cannot.

The mental model has two parts. First, independence is enforced by what you do not put in the prompt, not by any SDK feature. The reviewer receives only the source document and the proposed extraction. No extractor messages, no scratchpad, no `<thinking>` blocks, no tool-call ids. If your reviewer's messages list contains anything from the extractor's call, the reviewer is no longer independent. Second, per-field review catches misreads, but it does not catch field-level facts that are individually plausible and together impossible. A `coverage_limit` of 250000 and three endorsements each promising 100000 are each fine on their own. As a system, the policy is broken. That is what the integration pass is for.

Here is one concrete case. When an extraction has `coverage_limit = 250000` and `endorsements = [{"name": "Comprehensive", "limit": 150000}, {"name": "Collision", "limit": 150000}]`, the per-field reviewer might agree with every field. The integration check `coverage_limit >= sum(endorsements.limit)` returns `status="fail"` because 250000 < 300000. That finding becomes an input to the routing layer.

### Now Apply It to the Policy Extraction Pipeline

Now you'll wire up the review path of the pipeline. Make `independent_review(...)` and `integration_pass(...)` work together over an extracted record, so the downstream routing layer has reviewer-disagreement and integration-failure signals to act on.

#### What You'll Build

Five functions in `policy_extractor/reviewer.py`. The reviewer call (`build_review_messages` plus `independent_review`), the integration orchestrator (`integration_pass`), and two of the three integration checks (`_check_coverage_limit_vs_endorsements` and `_check_endorsements_vs_exclusions`). The third check, `_check_premium_vs_components`, is given because it parallels the consistency check you wrote in Exercise 1.

#### Requirements

- `build_review_messages(source_document, extracted_record)` returns `(messages, system)` built from only those two inputs. No extractor inputs of any kind flow into the prompt.
- `independent_review(...)` calls the reviewer model with `REVIEW_TOOL` forced and parses the response into a `ReviewResult` whose `agreements` dict maps field name to a `FieldAgreement` with `agreement`, `reason`, and `review_confidence`.
- The default reviewer model (`claude-sonnet-4-6`) is stronger than the default extractor model (`claude-haiku-4-5-20251001`).
- `integration_pass(extraction)` runs the three cross-field checks in order and returns a list of `IntegrationFinding`s. Skip `_check_premium_vs_components` when it returns `None` (no components or no stated premium).
- `_check_coverage_limit_vs_endorsements` returns a `pass` finding when the check is skipped or satisfied, and `fail` when `coverage_limit < sum(endorsement.limit for endorsement in endorsements if endorsement.limit is not None)`.
- `_check_endorsements_vs_exclusions` returns `fail` when any endorsement name shares a content-word bigram with any exclusion clause (using the pre-built `_bigrams` and `_STOPWORDS` helpers).

#### How This Exercises Independent Review

You write the reviewer call from scratch, and you write two of the three integration checks. Your choice of what to include in the prompt is what keeps the reviewer independent. The integration checks are pure cross-field logic over the extracted record.

#### Resources

- Starter code: `03-independent-review/starter/`
- `REVIEW_TOOL` schema, `REVIEWER_SYSTEM_PROMPT`, `_bigrams`, and `_STOPWORDS` are all pre-built in `policy_extractor/reviewer.py`. Read them before you start.
- [Anthropic Messages API reference](https://docs.anthropic.com/en/api/messages)

#### 📋 Task checklist

Work through these tasks in order. Each one lands on the reviewer's independence and the integration pass's cross-field checks.

- [ ] In `policy_extractor/reviewer.py`, implement `build_review_messages`. The user message wraps `<source_document>` and `<proposed_extraction>` in two XML-style blocks. The system prompt is `REVIEWER_SYSTEM_PROMPT`. Do not pass any of the extractor's messages, system prompt, tool-call ids, or thinking blocks.
- [ ] In `policy_extractor/reviewer.py`, implement `independent_review`. Build the messages, call `client.create` with the reviewer model and `tool_choice={"type": "tool", "name": "review_extraction"}`, then parse the `field_reviews` via the provided `_parse_field_reviews` helper into a `ReviewResult`.
- [ ] In `policy_extractor/reviewer.py`, implement `_check_coverage_limit_vs_endorsements`. Skip the check when `coverage_limit` or `endorsements` is `None`, or when the sum of endorsement limits is zero. Otherwise compare and return `pass` or `fail` with a detail string the next layer can read.
- [ ] In `policy_extractor/reviewer.py`, implement `_check_endorsements_vs_exclusions`. Walk every `(endorsement, exclusion)` pair and check whether `_bigrams(endorsement.name) & _bigrams(exclusion)` is non-empty. Collect contradictions and return `pass` or `fail`.
- [ ] In `policy_extractor/reviewer.py`, implement `integration_pass`. Run the three checks and assemble the findings list (skipping `_check_premium_vs_components` when it returns `None`).
- [ ] Run the tests and confirm 36 pass and 3 skip.

*On completion:* Reviewer and integration pass are in place. Run the verify command to confirm 36 tests pass cumulatively.

#### Verify

```bash
.venv/bin/pytest tests/test_us01_retry.py tests/test_us02_batch.py tests/test_us03_review.py -v
```

Target: 36 passed, 3 skipped.

#### Troubleshooting

- **The independence test fails: it finds extractor tokens in the reviewer's user content.** You are passing something from the extractor into the reviewer call. Strip the prompt down to `<source_document>` and `<proposed_extraction>` only.
- **`_check_endorsements_vs_exclusions` reports false positives on common words like "the" and "and".** You are not using the stopword list. Call `_bigrams(...)` instead of building your own token set; the helper already filters stopwords and requires content-word bigrams (pairs of adjacent non-stopword tokens longer than two characters).
- **`_check_endorsements_vs_exclusions` misses real contradictions.** You are doing an exact string match. The wording in real endorsements and exclusions never lines up perfectly. Use the bigram-overlap approach.
- **`_check_coverage_limit_vs_endorsements` is failing the "no numeric limits" test case.** When all endorsement limits are `None`, the sum is zero. Return `pass` in that case, not `fail`. The check skips because there is nothing to compare.

#### Stretch Challenges (Optional)

- Add a fourth integration check that verifies the deductible is less than the coverage limit. Decide what to do when either is `null`.
- Extend `integration_pass` to optionally accept a list of `(check_name, check_fn)` pairs, so a future module can add domain-specific checks without modifying this file.

---

## 7.10 Solution: Independent Reviewer and Within-Policy Integration Pass

<details>
<summary>🎬 Video transcript (auto-generated captions)</summary>

By now we can extract a policy and validate it, even at batch scale. But one reading is still just one opinion. In this video, we add a second independent reader plus a set of within policy checks that catch contradictions, a field by field reader would never see. It all lives in the reviewer.py file, so let's start with the reviewer's Brompt. The build review messages function is small on purpose because the whole point is what we leave out, let me add it. The reviewer sees exactly two things, the original document, and the extraction we are checking. Nothing from the extractors prompt, its reasoning, or its tool calls comes anywhere near here, and that is what makes the review independent. The moment you add extractor context, to be helpful, you have broken it. Now the call itself in the independent review function. Let me add it. We build those two blocks, make one tool call, and read back a bar field judgment. For each field, does the reviewer agree or disagree? How confident is it? Here is a deliberate choice. The reviewer runs on a stronger model than the extractor. OPS checking sonnets work or sonnet checking iCos work. If you used the same model for both, they would tend to make the same mistakes and the second opinion would not really be independent. Alongside the reviewer, we run a set of structural checks inside a single policy. Let me add the integration pass functions. This runs three checks and collects their findings. Now let me add the remaining ones. This check makes sure the main coverage limit is at least as big as everything the endorsement promises. If the coverage is smaller, that is a contradiction. This check looks for an endorsement and an exclusion that describe the same thing, which would mean the policy both adds and removes the same coverage. The trick is how we match them. Exact text never lines up in real policy wording. Matching any single word fires on fillers like the word D. We compare bigrams, pairs of meaningful words, which is the cheapest match that actually works. Let's check it now. All checks have based. They confirm the reviewer prompt carries only the document and the extraction. The reviewer runs on the stronger model, and each integration check fires when it should. Let's step back. We turned one model opinion into two independent ones, plus a structural check across the fields. This is what makes the next layers decision trustworthy. Next, we take all of these signals, the confidence, the reviewer, and the integration checks, and route each policy to auto approve to a human or to a spot check.

</details>

### Step-by-Step Solution

Let's walk through each piece in the order you built it.

#### Step 1. `build_review_messages`

The function returns `(messages, system)` where the user message is exactly two XML-style blocks: `<source_document>` and `<proposed_extraction>`. The system prompt is the pre-built `REVIEWER_SYSTEM_PROMPT`, which tells the model in plain English that it has no access to the extractor's reasoning.

That is the whole function. What makes this independent is what is missing: no extractor messages, no scratchpad, no tool-call ids, no `<thinking>` blocks. If you found yourself adding extractor context "for the reviewer's benefit," you broke the pattern.

#### Step 2. `independent_review`

You build the messages via `build_review_messages`, call `client.create` with the default reviewer model (`claude-sonnet-4-6`, deliberately stronger than the extractor's Haiku), `tools=[REVIEW_TOOL]`, and `tool_choice={"type": "tool", "name": "review_extraction"}`. The helper `_parse_field_reviews` already handles the response shape; you walk its output and build a `ReviewResult` whose `agreements` dict maps field name to `FieldAgreement`.

#### Step 3. `_check_coverage_limit_vs_endorsements`

Three early returns and one comparison. If `coverage_limit` is `None` or `endorsements` is `None`, the check is skipped (returns `pass` with a "missing inputs" detail). If the sum of endorsement limits is zero (no numeric limits anywhere), the check is also skipped. Otherwise: `coverage_limit >= endorsement_total` returns `pass`, anything else returns `fail` with the comparison in the detail so a reader can see the math.

#### Step 4. `_check_endorsements_vs_exclusions`

You walk every `(endorsement, exclusion)` pair and compute `_bigrams(endorsement.name) & _bigrams(exclusion)`. Any non-empty intersection is a contradiction. Collect them; if the list is empty return `pass`, otherwise return `fail` with a detail listing each contradicting pair.

The match strategy matters. Exact string match misses almost every real contradiction because endorsement and exclusion wording never lines up. Full-text any-token overlap fires false positives on common words like "the." Bigrams of content words (with stopwords removed) is the cheapest workable middle ground. The `_bigrams` helper already handles the tokenization and stopword filter; you just call it.

#### Step 5. `integration_pass`

You run the three checks in order: coverage-vs-endorsements first, then endorsements-vs-exclusions, then premium-vs-components (which is given). Append each finding. The premium-vs-components check can return `None` when the data is missing, so guard that with an `if`.

### Solution Code

Compare your work to the full solution in `03-independent-review/solution/`. The interesting file is `policy_extractor/reviewer.py`.

### How the Solution Demonstrates Independent Review

You wrote a reviewer that is independent by construction. The prompt contains only the source document and the proposed extraction, in that order, in two XML blocks. Nothing from the extractor's call leaks in. You paired it with a within-policy integration pass that catches the contradictions a per-field reviewer would never see. Together, those two layers turn the model's output from "one opinion" into "two independent opinions plus a structural check," which is what makes the routing layer's decisions trustworthy in production.

### Common Mistakes to Avoid (Optional)

- **Passing extractor messages to the reviewer "for context."** This is the canonical way to break independence. The reviewer should never see what the extractor said about the document.
- **Using exact string match for the endorsements-vs-exclusions check.** Real policy wording never lines up perfectly. You will miss almost every real contradiction.
- **Using full-text any-token overlap.** Now you fire false positives on filler words. Bigrams of content words (with stopwords removed) is the right granularity.
- **Calling the same model for the reviewer as for the extractor.** It is technically still independent (no context leaks), but it makes correlated errors. The cost-quality split (cheap extractor, stronger reviewer) is what gives the pattern teeth.

#### ✅ Checkpoint Q7.9 (select all that apply)

A teammate is reviewing your `build_review_messages` function before it ships. They're worried the reviewer isn't truly independent and ask you to confirm what the reviewer's prompt is allowed to contain.

Which of the following belong in the reviewer's prompt for it to stay independent by construction?

(Select all that apply.)

- **A.** The source document, in a `<source_document>` block
- **B.** The proposed extraction, in a `<proposed_extraction>` block
- **C.** The extractor's messages and tool calls, so the reviewer sees how the answer was produced
- **D.** The extractor's `<thinking>` scratchpad, to explain its reasoning
- **E.** The extractor's tool-call ids, for traceability in the reviewer prompt

*Answer in the Answer Key at the end of this file.*

---

## 7.11 Deterministic Routing on Three Signals

### When Confidence-Only Routing Lets the Wrong Things Through

Here's a failure that looks like success. You have an extractor with per-field confidence scores. You write a routing function: if every field is at or above 0.90 confidence, auto-approve. If anything is below, send to human review. You ship it. Three months later you find a stack of auto-approved policies where every field is at 0.99 confidence and the values are nonsense. The model hallucinated cleanly. Your reviewer caught it on the test set, but the router never asked the reviewer.

The fix is not "raise the confidence threshold." Hallucinated extractions can come out at 0.99 too. The fix is to treat the model's self-rated confidence as one signal among three. You have two others sitting right there: the reviewer's agreement and the integration pass's findings. The routing decision should be deterministic on all three together.

> 💭 **Reflection R7.5**
>
> The all-0.99 hallucinated extraction is the dangerous case here: the single signal you trusted said everything was fine, loudly and confidently.
>
> Think about a routing or approval workflow you've seen — code review, fraud scoring, an automated gate of any kind. If that gate trusted just one signal, where would a confident-but-wrong input slip through, and what second or third signal would have caught it?
>
> *Model answer (derived) in the review section at the end of this file.*

### The Three Signals

The router takes three independent inputs.

The first is field-level extractor confidence below the threshold. Each extracted field has a self-rated `confidence` score. Any field below `0.90` (the default threshold) flags the extraction for human review.

The second is reviewer disagreement. The independent reviewer (Exercise 3) returns a per-field `agreement` of `"agree"` or `"disagree"`. Any field marked `"disagree"` triggers human review, regardless of the extractor's confidence. This is the safety net against hallucinated all-0.99 extractions.

The third is integration findings. The integration pass (Exercise 3) returns a list of `IntegrationFinding` objects. Any one with `status="fail"` triggers human review. This is the safety net against per-field-plausible-but-structurally-broken extractions.

Routing is the conjunction of all three, not a rule over confidence alone. It is tempting to write `auto_approve if all_high_confidence else human_review` and call it done. That silently throws away the reviewer and integration signals. The deterministic rule is: `auto_approve` only when all three signals are clean. Any one of them flips the decision to `human_review`.

### Stratified Spot-Check for Drift Detection

The auto-approve queue has a problem of its own. If the model is silently getting worse over time on `umbrella.exclusions`, you would not see it from the routing decisions. Everything looks "auto-approved." You need a way to spot-check the auto-approve band.

The fix is a stratified sampler. You bucket the auto-approve decisions by `policy_type` (auto, home, umbrella, other). From each bucket, you promote `max(1, ceil(sample_pct * n))` decisions to `spot_check`. The `max(1, ...)` is important: with 2 umbrella policies and a 20% sample rate, `int(0.4)` gives you zero spot-checks for umbrella, and umbrella drift goes undetected. `max(1, ceil(0.4)) = 1` guarantees that every stratum with at least one eligible record gets at least one spot-check.

### Why the Calibration Report Is Sliced

You also want to know whether the model's self-rated confidence is *calibrated*. If the model says it is 0.95 confident, is it actually right 95% of the time? You compute that on a labeled validation set with the Brier score: the mean squared error between predicted confidence and the binary correct-or-not outcome.

An overall Brier score is useful, but it hides where things are going wrong. A model can be well-calibrated on `auto.premium_amount` and a disaster on `umbrella.exclusions` and the overall Brier looks fine. The fix is a sliced report: a 2D table of `policy_type × field`, each cell carrying samples, mean predicted confidence, observed accuracy, and per-cell Brier. The bad cells show up. The spot-check sampler then prioritizes those cells in the next cycle.

### Key Steps

1. **Build a deterministic `route_extraction` function.** Compute `fields_below`, `disagreements`, `integration_failures` as three sorted lists. If any one is non-empty, the decision is `human_review` with a `reason` string listing which fired. Otherwise the decision is `auto_approve`.
2. **Carry all three signal sources on the `RoutingDecision` record.** Downstream consumers (the human reviewer UI, the spot-check sampler) need to see which signal triggered.
3. **Bucket auto-approves by `policy_type` for the stratified sampler.** From each bucket, promote `max(1, ceil(sample_pct * len(bucket)))` decisions. Use `random.Random(seed)` so the sample is reproducible.
4. **Build the calibration report from a `(policy_type, field)` bucket.** Per cell: mean predicted confidence, observed accuracy, Brier. Also report the overall Brier.

### A Representative Snippet

Here is the route_extraction branch. The decision is the conjunction of three independent sources, not "all confidence high."

```python
if fields_below or disagreements or integration_failures:
    decision = "human_review"
else:
    decision = "auto_approve"
```

The naive "all_high_confidence" check is what the test `test_ac_04_06_extractor_high_confidence_with_reviewer_disagreement` catches: extractor self-rates 0.99, reviewer disagrees on one field, expect `human_review`. If your code returns `auto_approve` there, you wrote the disjunction.

#### ✅ Checkpoint Q7.10 (single answer)

Consider the following scenario:

An extraction comes through with every field self-rated at `0.99` confidence. The independent reviewer marked `umbrella.exclusions` as `"disagree"`, and the integration pass returned no failures.

What decision should your `route_extraction` function return?

- **A.** `auto_approve` — all confidence scores are well above the 0.90 threshold
- **B.** `human_review` — the reviewer disagreed on a field, and any one signal flips the decision
- **C.** `spot_check` — disagreements get sampled rather than reviewed
- **D.** Retry the extraction until the reviewer agrees

*Answer in the Answer Key at the end of this file.*

#### ✅ Checkpoint Q7.11 (select all that apply)

You're hardening the auto-approve band against silent drift. Over the last cycle, the sliced calibration report flagged `umbrella.exclusions` as poorly calibrated, but only 2 umbrella policies came through and your sample rate is 20%.

Which design choices keep drift on a small, high-confidence stratum like this from going undetected?

(Select all that apply.)

- **A.** Promote `max(1, ceil(sample_pct * n))` per bucket so every non-empty stratum gets at least one spot-check
- **B.** Compute the calibration report sliced by `policy_type × field` rather than as a single overall Brier score
- **C.** Have the spot-check sampler prioritize the cells the sliced report flagged as poorly calibrated
- **D.** Raise the confidence threshold above 0.90 so low-sample strata auto-route to human review
- **E.** Drop strata with fewer than 5 records from spot-checking, since the sample is too small to be meaningful

*Answer in the Answer Key at the end of this file.*

---

## 7.12 Exercise: Deterministic HITL Routing With Stratified Sampling and Calibration

> Picking up from Exercise 3: you have extraction, batch processing, the reviewer, and the integration pass all working. This final exercise wires those signals into a deterministic routing decision and adds the drift-detection plumbing. After this, the pipeline runs end-to-end.

### What You're Learning Here

In this exercise you make the routing decision a pure function of three independent signals: the extractor's confidence threshold, the reviewer's agreement, and the integration pass's findings. Get that right and the result is a queue an operations team can trust.

The mental model has one load-bearing rule. **Routing is deterministic on the conjunction of three signals, not on confidence alone.** Any one of (low confidence, reviewer disagreement, integration failure) flips the decision to `human_review`. The naive "auto_approve if all field confidences are high" check silently throws away the reviewer and integration signals. A hallucinated all-0.99 extraction would then sail through, which is the exact bug the routing layer exists to prevent.

On top of `auto_approve`, you also need to catch drift in the high-confidence band. The stratified sampler promotes a fraction of auto-approve decisions to `spot_check`, bucketed by `policy_type`. The math is `max(1, math.ceil(sample_pct * n))`, never `round(...)` or `int(...)`. With small strata (2 umbrella policies at 20%), `int(0.4)` is zero and the stratum vanishes from the drift-detection net. Umbrella drift then goes undetected.

The calibration report is sliced by `(policy_type, field)` for the same reason an overall accuracy number can lie: a model can be well-calibrated on `auto.premium_amount` and a disaster on `umbrella.exclusions`, and the overall Brier hides it.

### Now Apply It to the Pipeline's Routing Layer

Now you'll wire up the routing path of the pipeline. Make `policy-extractor pipeline data/policies/ --routing-out out.json` run end-to-end: extract → review → integration → route, producing one routing record per policy.

#### What You'll Build

Three functions in `policy_extractor/routing.py`: `route_extraction`, `apply_stratified_spot_check`, and `calibration_report`.

#### Requirements

- `route_extraction(...)` returns a `RoutingDecision` with `decision` equal to `"human_review"` when any of (`fields_below_threshold`, `reviewer_disagreements`, `integration_failures`) is non-empty, and `"auto_approve"` otherwise.
- The `reason` string lists which signal(s) fired in a deterministic order, so downstream consumers can read the trigger.
- `apply_stratified_spot_check(decisions, sample_pct, seed=None)` bucketed by `policy_type`, promotes `max(1, math.ceil(sample_pct * n))` auto-approve decisions to `spot_check` per stratum. The `random.Random(seed)` keeps the sample reproducible.
- A stratum with at least one eligible record always gets at least one spot-check. No stratum is silently dropped.
- `calibration_report(labels)` produces a `CalibrationReport` with one `CalibrationCell` per `(policy_type, field)` bucket (samples, mean predicted confidence, observed accuracy, Brier) plus an `overall_brier` across all samples.

#### How This Exercises Deterministic HITL Routing

You write the three-signal deterministic router, the stratified sampler with the `max(1, ceil(...))` clamp, and the sliced calibration report. Together they form the routing layer the rest of the pipeline feeds into.

#### Resources

- Starter code: `04-hitl-routing/starter/`
- `RoutingDecision`, `CalibrationLabel`, `CalibrationCell`, `CalibrationReport`, `DEFAULT_CONFIDENCE_THRESHOLD`, and `write_routing_decisions` are pre-built.
- [Brier score on Wikipedia](https://en.wikipedia.org/wiki/Brier_score)

#### 📋 Task checklist

Work through these tasks in order. Each one lands on a piece of the three-signal routing layer.

- [ ] In `policy_extractor/routing.py`, implement `route_extraction`. Compute three sorted lists; `fields_below` from `extraction.confidence`, `disagreements` from `review.agreements`, `integration_failures` from `integration_findings`. The decision is `human_review` if any list is non-empty, else `auto_approve`. Build a deterministic `reason` string listing the triggers.
- [ ] In `policy_extractor/routing.py`, implement `apply_stratified_spot_check`. Bucket auto-approve decisions by `policy_type` (keep the index so you can rebuild the output list in order). For each non-empty bucket, promote `max(1, math.ceil(sample_pct * n))` indices via `rng.sample(...)`. Rebuild the output list with promoted entries marked `spot_check`.
- [ ] In `policy_extractor/routing.py`, implement `calibration_report`. Bucket labels by `(policy_type, field)`. Per cell, compute count, mean confidence, accuracy, Brier. Plus overall Brier across all labels.
- [ ] Run the tests and confirm 45 pass and 3 skip.

*On completion:* Routing layer is complete and the full pipeline runs end-to-end. Run the verify command to confirm 45 tests pass.

#### Verify

```bash
.venv/bin/pytest tests/ -v
```

Target: 45 passed, 3 skipped.

#### Troubleshooting

- **`test_ac_04_06_extractor_high_confidence_with_reviewer_disagreement` fails: the test expects `human_review` and you returned `auto_approve`.** You wrote `auto_approve if all_high_confidence else human_review`. The right rule is "any one of three signals fired → human review." Confidence is one signal of three.
- **`test_stratified_sampler_never_drops_small_strata` fails: a stratum has zero promotions.** You used `round()` or `int()` instead of `max(1, math.ceil(...))`. With 2 records at 20% sample rate, `int(0.4)` is 0 and the stratum disappears. The fix is the `max(1, ...)` clamp.
- **The output order from `apply_stratified_spot_check` is shuffled.** You are iterating the decisions in arbitrary order. Rebuild the output list by walking the input indices in order, replacing each promoted index with a `spot_check` decision and passing every other index through unchanged.
- **The overall Brier is `nan` or behaves weirdly.** You divided by zero. Guard against an empty `labels` input with an early return of `CalibrationReport()` (already done in the stub).

#### Stretch Challenges (Optional)

- Add a per-stratum drift alert that fires when a stratum's observed accuracy drops more than 10 percentage points below its mean predicted confidence. Decide what "drift" means for your team and where the alert surfaces.
- Replace the Brier score with the log-loss formula. Compare the two reports on the same calibration set and decide which is easier to act on.

---

## 7.13 Solution: Deterministic HITL Routing With Stratified Sampling and Calibration

<details>
<summary>🎬 Video transcript (auto-generated captions)</summary>

By now, we have an extraction, a confidence score, an independent reviewer, and a set of integration checks. In this final exercise, we turn all of that into one clear decision per policy: auto-approve, send to a human or spot check. We add a calibration report that shows where the model's confidence can and cannot be trusted. It all lives in the routing.py file, so let's start with that decision itself. The route extraction function takes three signals: the per-field confidence, the reviewers' agreement, and the integration findings. Let me complete this. Here is the whole rule in one line. If any of the three signal fires a low confidence, a reviewer disagreement, or a failed integration check, the policy goes to a human; otherwise, it is auto-proved. The common shortcut is to only look at confidence and approve when every field is high. But that lets a confidently wrong extraction sail straight through, even when the reviewer flagged it. All three signals get a vote. Now the spot check sampler in the apply stratified spot check function. Even the auto-approved pile needs a little auditing to catch the drift. Let me add it. We group the auto-approved policies by type and sample a small percentage from each group. This line is the one that matters. We take the ceiling, and we flow it at one. If you used plane truncation instead, a small group, say two umbrella policies, at 10% would round down to zero, and that whole type would drop out of the audit. The max of one guarantees every type gets at least one spot check. The last piece is the calibration report function. It answers a sharper question. Where is the model's confidence actually trustworthy? Let me add it. Here, we slice the result by policy type and field. For each cell, we compute the model's average confidence, it's real accuracy and a brier score, which is just the squared error between the two, and the slicing is the whole point. An overall score can look great while hiding one terrible cell, like exclusions on umbrella policies. Splitting it by type and field makes that bad cell visible, which is exactly the drift the spot check sampler is there to catch. Let's run the whole test suite now because this is the last piece. All checks have passed the entire pipeline is now complete. If you want to see it all working together, you can run the full pipeline on the bundled policies with an anthropic APIKey. Now this is extracting and validating each renewal. This gets a second opinion, runs the integration checks, and writes one routing decision per policy into a single JSON file, ready to hand to the operation team. The execution has completed, and you can see the summary here. The output JSON file is also available in the same directory with further details. Let's step back and look at the whole thing. We built a pipeline that takes messy document text, pulls out structured data, retries the recoverable mistakes, and escalates the impossible ones. Runs a whole month through batching at half the cost. Gets an independent second reading and routes every policy to the right queue with a recorded reason. You'd now have a production-shaped pipeline that an operations team could actually run.

</details>

### Step-by-Step Solution

Let's walk the three functions in order.

#### Step 1. `route_extraction`

The function takes the extraction, the review result, the integration findings, and a confidence threshold. It computes three sorted lists: `fields_below`, `disagreements`, `integration_failures`. The decision rule is one line: if any of those three is non-empty, the result is `human_review`; otherwise `auto_approve`.

The reason string lists which signal(s) fired in a deterministic order (fields_below first, then reviewer, then integration), so downstream consumers can read the trigger without parsing free text. The `RoutingDecision` carries all three signal sources plus a `confidence_summary` copy of the extractor's per-field confidence.

The model's self-rated confidence is just one of three independent signals. A hallucinated all-0.99 extraction with a reviewer disagreement should still land in human review. The "any one fires → human review" rule is what makes that determinism explicit.

#### Step 2. `apply_stratified_spot_check`

The function takes a list of routing decisions and a sample percentage. It buckets the auto-approve decisions by `policy_type`, keeping the original index so the output list can be rebuilt in order. For each non-empty bucket: `k = max(1, math.ceil(sample_pct * n))`, then `rng.sample(indices, min(k, n))` to pick the spot-check indices.

The clamp `max(1, math.ceil(...))` is the key. With `int()`, a stratum of two umbrella policies at 20% gives you `int(0.4) = 0` and the stratum disappears from the drift-detection sample. Umbrella drift then goes undetected. `max(1, math.ceil(...))` guarantees that every stratum with at least one eligible record gets at least one spot-check.

The output walk is straightforward: for each index, either pass through the original decision or build a new `RoutingDecision` with `decision="spot_check"` and `reason="stratified drift-detection sample"` (preserving the other fields).

#### Step 3. `calibration_report`

You bucket the labels by `(policy_type, field)`. Per bucket: sample count, mean predicted confidence, observed accuracy, Brier score (mean squared error between predicted confidence and the 0/1 outcome). Per `CalibrationReport`: the bucket dict plus an `overall_brier` across all samples.

The reason the report is sliced is the same reason an overall accuracy can lie. A model can be well-calibrated on `auto.premium_amount` and a disaster on `umbrella.exclusions`, and the overall Brier hides it. The sliced cells make the bad ones visible.

### Solution Code

Compare your work to the full solution in `04-hitl-routing/solution/`. The interesting file is `policy_extractor/routing.py`.

### How the Solution Demonstrates Deterministic HITL Routing

You wrote a deterministic router that takes three independent signals and produces one of three decisions, with a `reason` string that names the trigger. You wrote a stratified sampler with the `max(1, ceil(...))` clamp that protects small strata from disappearing. And you wrote a sliced calibration report that catches per-cell mis-calibration the overall number would hide. Together those three components turn the model's self-rated confidence from "one number to trust or not" into "an input alongside reviewer agreement, integration findings, and a drift-detection sample." That is what makes the operations queue trustworthy.

### Common Mistakes to Avoid (Optional)

- **`auto_approve if all_high_confidence else human_review`.** The shortcut that silently ignores the reviewer and integration signals. A hallucinated all-0.99 extraction sails through. The right rule is "any one of three signals fired → human review."
- **Using `int()` or `round()` for the stratum sample size.** Small strata silently zero out and drift in those buckets goes undetected. Use `max(1, math.ceil(sample_pct * n))`.
- **Using log-loss or confidence intervals instead of the Brier score.** Both are valid choices and both will pass the calibration test on a normal dataset, but they produce numbers that are harder to read at a glance. Brier is squared error against the 0/1 outcome; a Brier of 0.04 reads directly as 0.04 mean squared error in confidence space, comparable across cells. Log-loss and CIs need extra interpretive work and they will not jump out at a reviewer as "this cell is much worse than the overall number."
- **Writing the calibration report as a single overall number.** Slicing by `(policy_type, field)` is what makes a bad cell visible. An overall-good Brier can hide a 60%-accuracy umbrella.exclusions bucket.

#### ✅ Checkpoint Q7.12 (single answer)

Consider the following scenario:

Your `apply_stratified_spot_check` runs at a 20% sample rate. One of the auto-approve strata contains exactly two `umbrella` policies. A teammate proposes computing the per-stratum sample size as `k = int(sample_pct * n)` to keep the math simple.

What happens to the umbrella stratum under that proposal, and why does the solution use `max(1, math.ceil(sample_pct * n))` instead?

- **A.** `int(0.2 * 2)` is `int(0.4) = 0`, so the umbrella stratum gets zero spot-checks and drops out of drift detection; the clamp forces at least one spot-check per non-empty stratum
- **B.** `int()` rounds every stratum up, oversampling the queue and wasting reviewer time across all policy types
- **C.** `int()` and `max(1, math.ceil(...))` produce identical results here, so the choice is purely stylistic
- **D.** The fix is to raise `sample_pct` until even the smallest stratum rounds up to a non-zero sample

*Answer in the Answer Key at the end of this file.*

---

## Exercise & Reflection Review

Four exercises build the `policy_extractor` package. The test targets climb at each step: **13 passed / 1 skipped → 24 / 2 → 36 / 3 → 45 / 3.** The skipped tests are `live` tests that need an API key.

### Exercise 1 — Retry With Error Feedback and Futile-Retry Escalation (`01-retry-with-error-feedback/starter/`)

**Goal.** Build `validate_extraction` and its three helpers in `validator.py`, the `if prior_attempts:` block in `extractor.py`, and `extract_with_retry` in `retry.py`.

**Steps and why:**

1. **Run the validator checks in this order:**
   - required-present → `missing_source`;
   - numeric ranges (negative premium, deductible, or limit) → `format`;
   - premium vs. components → `consistency`, with `abs(stated - sum) > 0.01`.
   - Return the first error found, tagged with a `detected_pattern`.
   - *Why the order:* a null value can't be range-checked, and a negative number can't be meaningfully consistent.
2. **Build the feedback block:** one `<prior_attempt>` per earlier attempt, containing the **raw prior extraction dict verbatim** plus the field, category, pattern, and message.
   - *Why:* the model can only correct what it can see. A paraphrase invites it to "fix" the wrong field.
3. **Write the loop** as `for attempt_index in range(max_retries + 1)`, with the tool forced as `tool_choice={"type":"tool","name":"extract_policy"}` (both keys).
   - `None` → return the success record.
   - `missing_source` → return `RetryFutileEscalation` immediately, with no further API call.
   - `format` or `consistency` → append to `prior_attempts` and loop.
   - Budget exhausted → escalate with the pattern prefixed `retries_exhausted__`.
4. **The success record carries** `retry_count`, `final_attempt_index`, and `validation_history`. `summarize_patterns` aggregates these across a run.

**Fixtures:** `POL-2025-001` is clean; `POL-2025-010` is a consistency mismatch; `POL-2025-009` has Schedule A referenced but not enclosed (`missing_source`, exactly one call).

**Verify.** `.venv/bin/pytest tests/test_us01_retry.py -v` → 13 passed, 1 skipped.

**Common bugs:**

| Symptom | Fix |
|---|---|
| "No tool_use block found" | `tool_choice` is missing `"type"`. Without it the SDK treats the choice as auto. |
| Consistency false positives | Use a tolerance, not `==`. |
| The wrong field gets "fixed" on retry | Embed the raw prior dict. |
| `POL-2025-009` burns three retries | The category is wrong. A null `endorsements` must be `missing_source`. |

### Exercise 2 — Batch Processing With SLA-Driven Submission Frequency (`02-batch-and-sla/starter/`)

**Goal.** Build `submission_frequency` and `process_with_resubmission` in `batch.py`.

**Steps and why:**

1. **SLA math:**
   - `ValueError` on non-positive inputs;
   - `SLATooTightError` if `sla_hours < batch_eta_hours` (strictly less than);
   - otherwise `head_room = sla - eta` and return `max(1, ceil(24 / head_room))`;
   - if `head_room == 0`, return `max(1, ceil(24 / batch_eta_hours))`.
   - *Why `head_room`:* each request must be submitted at least `batch_eta_hours` before its deadline.
2. **Round 1:**
   - one request per policy with `custom_id = policy_id`;
   - submit, collect, and **correlate by `custom_id`** (results can be reordered or missing);
   - **validate every succeeded item**, because "succeeded" only means a `tool_use` block came back;
   - clean → final; `missing_source` → escalate; `format`/`consistency` → queue *with* prior-attempts feedback; errored/expired/canceled → queue *without* feedback.
3. **Round 2:** one follow-up batch built with `prior_attempts=prior or None`. Every failure here is terminal (`retries_exhausted__…` or `batch_item_{status}`). There is no round 3, because the Batch API can't run multi-turn tool conversations inside a request.

**Verify.** `.venv/bin/pytest tests/test_us01_retry.py tests/test_us02_batch.py -v` → 24 passed, 2 skipped.

**Worked numbers (from the course):** with ETA 12h, an SLA of 8h raises `SLATooTightError`. An SLA of 24h/24h returns 1.

**Common bugs:**

- Results keyed by index → use `custom_id`.
- `SLATooTightError` raised for an equal SLA → the guard must be `<`, not `<=`.
- Dividing by `sla_hours` → you submit too rarely.

### Exercise 3 — Independent Reviewer and Within-Policy Integration Pass (`03-independent-review/starter/`)

**Goal.** Build five functions in `reviewer.py`.

**Steps and why:**

1. **`build_review_messages`:** the user message is exactly `<source_document>` + `<proposed_extraction>`, and the system prompt is `REVIEWER_SYSTEM_PROMPT`.
   - **Nothing** from the extractor goes in: no messages, scratchpad, thinking blocks, or tool-call IDs.
   - *Why:* independence is enforced by what you leave out. No SDK flag does it for you.
2. **`independent_review`:** call `claude-sonnet-4-6` (stronger than the `claude-haiku-4-5-20251001` extractor) with `REVIEW_TOOL` forced, and parse into a `ReviewResult` of per-field `FieldAgreement`s.
   - *Why a different, stronger model:* the same model tends to make correlated errors.
3. **`_check_coverage_limit_vs_endorsements`:**
   - skip (return `pass`) if either side is `None` or the endorsement-limit sum is 0;
   - otherwise `fail` when `coverage_limit < sum`.
4. **`_check_endorsements_vs_exclusions`:** any non-empty `_bigrams(endorsement.name) & _bigrams(exclusion)` counts as a contradiction.
   - *Why bigrams:* exact match misses real conflicts, and any-token overlap fires on filler words.
5. **`integration_pass`:** run the three checks in order, skipping premium-vs-components when it returns `None`.

**Verify.** `pytest` over us01–us03 → 36 passed, 3 skipped.

**Course example:** a coverage limit of 250,000 against endorsements of 150,000 + 150,000 gives `fail`.

### Exercise 4 — Deterministic HITL Routing With Stratified Sampling and Calibration (`04-hitl-routing/starter/`)

**Goal.** Build `route_extraction`, `apply_stratified_spot_check`, and `calibration_report` in `routing.py`.

**Steps and why:**

1. **Routing:** compute three sorted lists: `fields_below` (confidence < 0.90), `disagreements`, and `integration_failures`.
   - **Any** non-empty list → `human_review`; otherwise `auto_approve`.
   - The reason string lists the triggers in a fixed order.
   - *Why:* a hallucination can still be rated 0.99, so confidence is only one signal.
2. **Spot check:** bucket the auto-approves by `policy_type` and promote `max(1, ceil(sample_pct * n))` per bucket using `random.Random(seed)`. Rebuild the list in its original order.
   - *Why:* `int(0.2 × 2) = 0` would silently drop the umbrella stratum.
3. **Calibration:** per `(policy_type, field)` cell, compute samples, mean confidence, accuracy, and Brier score. Add an `overall_brier`.
   - *Why slice:* a good overall number can hide one bad cell.

**Verify.** `.venv/bin/pytest tests/ -v` → 45 passed, 3 skipped.

**Common bugs:**

| Symptom | Fix |
|---|---|
| `test_ac_04_06…` returns `auto_approve` | You trusted confidence alone. |
| A stratum gets zero spot checks | Use `max(1, ceil())`, not `int()`. |
| Output order shuffled | Rebuild the list by index. |
| `nan` Brier | Return early on empty labels. |

**Connection to the final project.** This is **System 1**. You'll run:

- the 45-test suite, plus `mypy` and `ruff`;
- `policy-extractor pipeline … --routing-out routing_decisions.json --seed 42` (the one live run);
- the calibration snippet.

Your brief must name a `human_review` record from **your** output and say which of the three signals fired.

### Reflection prompts — model answers

**R7.1** (page 7.1): *Think about a document-heavy workflow you've seen at work or in a project — invoices, forms, contracts, medical records, anything where structured fields get pulled out of messy source text. Where in that workflow would a wrong value do the most damage downstream? And how would someone even notice it had gone wrong?*

**Derived answer:** Same idea as the mortgage lesson, applied to insurance. The most damage comes from a wrong amount that flows straight into money or obligations: a premium in a billing notice, a deductible, a coverage limit. It gets noticed late and indirectly: customers dispute bills, the call center fields complaints, or a reconciliation fails at renewal. Nothing in the pipeline itself flags a plausible but wrong value unless you add evaluation: validators, an independent reviewer, cross-field checks, and spot checks that compare outputs against the source.

**R7.2** (page 7.2): *The "fixed" premium that quietly changed the deductible is a sneaky kind of failure: the retry looked like it worked. In your own words, why is a silent wrong-but-plausible value more dangerous than an obviously malformed one? Where would a failure like that surface first — and how long might it take?*

**Derived answer:** A malformed value (negative, wrong type, missing) trips a validator or crashes a parser right away, so it gets fixed or escalated. A plausible wrong value passes every structural check and is trusted downstream. In the course's example, the deductible changed silently during a "successful" retry. It would surface first in a downstream system or with a customer, and the course describes it taking about three weeks to appear in billing. The fix the lesson teaches is to show the model the exact offending value on retry, so it corrects only the flagged field, and to keep a `validation_history` so changes between attempts are visible.

**R7.3** (page 7.5): *Think about a workload you've seen where cost and turnaround time pull against each other — a nightly report, a billing run, a queue of documents that has to clear before some cutoff. Where would the cheaper-but-slower option quietly break a promise? And who would be the first to notice the deadline slipped — the engineer, or the customer downstream?*

**Derived answer:** The cheaper option breaks promises when its turnaround is longer than the deadline. For example, a batch whose own ETA is longer than the operations SLA can never meet it, no matter how often you submit. The person who notices first is usually downstream (the customer or the ops team waiting on renewals), not the engineer, because the batch itself "succeeded." That is why the course computes the SLA math up front, raising `SLATooTightError` and recommending the real-time API, rather than finding out from a missed deadline.

**R7.4** (page 7.8): *Think about a review or approval step you've seen at work — a second set of eyes on a pull request, a sign-off on an invoice, a peer review of an analysis. What would change if the reviewer could see all of the original author's private reasoning before forming their own opinion? Where would that contamination do the most damage — and how would anyone even notice the reviews had stopped being independent?*

**Derived answer:** If the reviewer reads the author's reasoning first, they tend to adopt the author's framing and conclusions. The review stops being an independent check and becomes agreement with an argument. The contamination does the most damage on exactly the cases where the original reasoning was wrong but persuasive, which are the ones review exists to catch. It's hard to notice because the reviews still look healthy: approval rates may even go up. You'd only see it by comparing against independent ground truth, such as spot checks, or by seeing errors that "passed review." The course's fix is structural: the reviewer gets only the source document and the proposed extraction.

**R7.5** (page 7.11): *The all-0.99 hallucinated extraction is the dangerous case here: the single signal you trusted said everything was fine, loudly and confidently. Think about a routing or approval workflow you've seen — code review, fraud scoring, an automated gate of any kind. If that gate trusted just one signal, where would a confident-but-wrong input slip through, and what second or third signal would have caught it?*

**Derived answer:** A single-signal gate lets through any input that fools that one signal, such as a confidently wrong extraction rated 0.99. The lesson's answer is to combine signals that fail differently:

- an independent reviewer that re-reads the source catches misreads and hallucinations;
- structural/integration checks catch values that are each plausible but together impossible (endorsements exceeding the coverage limit);
- stratified spot checks on the auto-approve band catch slow drift that no per-record signal shows.

Routing to a human when **any** signal fires makes the gate deterministic and harder to fool.

---

## Answer Key

All answers below are **Official**: they come from the answer flags (`is_correct` / `correct_answer`) in the quiz data of the export.

| # | Page | Type | Question (short) | Answer | Status |
|---|---|---|---|---|---|
| Q7.1 | 7.2 | Single | Which failure category should your validator assign to this result? | B | Official |
| Q7.2 | 7.2 | Multi | Which of the following should that retry prompt include so the model can actually correct its mistake? | A, B, D | Official |
| Q7.3 | 7.4 | Single | In `extract_with_retry`, what should happen next? | A | Official |
| Q7.4 | 7.5 | Single | How should your code map each returned result back to the right policy? | A | Official |
| Q7.5 | 7.5 | Multi | Which of the following statements about how the helper handles these cases are correct? | A, B, D | Official |
| Q7.6 | 7.7 | Single | What happens with the `24 / sla_hours` version once the SLA and the ETA diverge? | A | Official |
| Q7.7 | 7.8 | Single | What is the most important problem with this approach? | A | Official |
| Q7.8 | 7.8 | Multi | Which statements about this situation are true? | A, B, C | Official |
| Q7.9 | 7.10 | Multi | Which of the following belong in the reviewer's prompt for it to stay independent by construction? | A, B | Official |
| Q7.10 | 7.11 | Single | What decision should your `route_extraction` function return? | B | Official |
| Q7.11 | 7.11 | Multi | Which design choices keep drift on a small, high-confidence stratum like this from going undetected? | A, B, C | Official |
| Q7.12 | 7.13 | Single | Two umbrella policies at a 20% rate: what does `int(sample_pct * n)` do, and why use `max(1, ceil(...))`? | A | Official |

### Official feedback for every option

**Q7.1** — Consider the following scenario: Your extractor processes a renewal document and returns a record where every field is present and well-formed, but the stated `premium_amount` of `2,400` doesn't equal the sum of its line items, which add up to `2,650`. Which failure category should your validator assign to this result?

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | `format` — the premium value is structurally wrong | — | Each value here is individually well-formed (no negatives, nothing malformed). `format` is for structurally wrong values like a negative premium. The problem here is that two valid values disagree with each other. |
| B | `consistency` — the values are individually fine but contradict each other | ✅ | Correct! Every field is well-formed, but the stated premium disagrees with the sum of its components. That's a cross-field contradiction, which the model can often fix on a retry once it sees the mismatch spelled out. |
| C | `missing_source` — the document is missing required data | — | Nothing is missing here — all the fields are present. `missing_source` is for when the document simply doesn't state a required field, which no retry can fix. |
| D | No category — this is a clean extraction | — | Not quite. A stated premium that doesn't match the sum of its line items is a real defect; if it slips through, downstream billing will be wrong. |

**Q7.2** — You're writing the retry prompt that gets sent back to the model after a recoverable validation failure. Which of the following should that retry prompt include so the model can actually correct its mistake? (Select all that apply.)

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | The raw offending value from the previous attempt, embedded verbatim | ✅ | Correct! The model can only correct what it can see. Showing it the exact value it returned last time gives it a concrete anchor. |
| B | A description of what the validator found wrong with that value | ✅ | Correct! Pairing the raw value with a clear statement of what was wrong tells the model which field to revise and why. |
| C | A paraphrased summary of the error instead of the actual value | — | A paraphrase strips away the concrete anchor. If the model can't see the exact value it produced, it tends to "fix" a different field by luck and introduce a new bug. |
| D | The full text of every prior attempt's offending field and error | ✅ | Correct! Carrying the prior attempts forward keeps the model from repeating a correction it already tried that the validator rejected. |
| E | The Anthropic API key, so the model can authenticate the retry | — | The API key authenticates your client to the API; it's never part of the prompt content sent to the model. |

**Q7.3** — Consider the following scenario: A renewal document never mentions the endorsement schedule at all, so your extractor returns `null` for that required field. Your validator tags it `missing_source`. In `extract_with_retry`, what should happen next?

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | Return a `RetryFutileEscalation` immediately, without making another API call. | ✅ | Correct! A `missing_source` failure means the data was never in the document, so no retry can conjure it. The loop short-circuits and escalates to a human without spending more tokens. |
| B | Append the prior attempt to `prior_attempts` and loop, like any other failure. | — | That's the right move for `format` and `consistency` failures, but not here. Retrying a `missing_source` error just burns tokens on a doomed attempt — the document still won't contain the field. |
| C | Keep retrying until the `max_retries` budget is exhausted, then escalate with the `retries_exhausted__` prefix. | — | The `retries_exhausted__` path is for format or consistency failures that survive the full budget. A `missing_source` error should escalate on the first detection, not after spending the whole budget. |
| D | Force the tool call again with a stronger model so it can find the missing field. | — | No model, however strong, can extract a field the source document doesn't contain. This is exactly the case the `missing_source` category exists to catch and escalate. |

**Q7.4** — Consider the following scenario: You submit a batch of 300 renewal requests, each tagged with a unique `custom_id`. When you collect the results, the response list contains only 287 items, and they come back in a different order than you submitted them. How should your code map each returned result back to the right policy?

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | Correlate each result to its policy by its `custom_id` | ✅ | Correct! The API can reorder results, and partial failures mean some items are missing entirely. The `custom_id` you assigned on submission is the only stable handle back to the original policy. |
| B | Match each result to the request at the same index in your submission list | — | Index matching breaks the moment results are reordered or items go missing — here 13 items dropped, so every position past the first gap would point at the wrong policy. |
| C | Use the position of each result in the response list | — | Position in the response is exactly what you cannot trust: the API may reorder results, so a result's slot tells you nothing about which policy it belongs to. |
| D | Discard the whole batch and resubmit, since 13 results are missing | — | Partial failures are normal and isolated — you keep the 287 good results and queue only the missing items for a follow-up batch. Throwing away everything wastes the work that succeeded. |

**Q7.5** — Your operations team hands you two SLAs to run through `submission_frequency`. The batch API's ETA is fixed at `batch_eta_hours = 12`. SLA A says renewals must process within 8 hours; SLA B says within 24 hours. Which of the following statements about how the helper handles these cases are correct? (Select all that apply.)

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | For SLA A (8h), the helper raises `SLATooTightError` and recommends the real-time Messages API | ✅ | Correct! 8 hours is shorter than the 12-hour batch ETA, so no submission frequency can meet it. The helper refuses to recommend batching and points you to the real-time API. |
| B | For SLA B (24h), `head_room` is 12 and the helper returns a valid batches-per-day number | ✅ | Correct! With `sla_hours = 24` and `batch_eta_hours = 12`, `head_room` is 12, the SLA is met, and the formula returns `max(1, ceil(24 / 12)) = 2` batches per day. |
| C | For SLA A (8h), submitting more batches per day would let batching meet the SLA | — | Submission frequency can't help when the SLA is shorter than a single batch's ETA — each batch still takes 12 hours to come back, so the 8-hour deadline is unreachable no matter how often you submit. |
| D | When `sla_hours` equals `batch_eta_hours`, the helper divides by `batch_eta_hours` instead of `head_room` | ✅ | Correct! At the boundary `head_room` is zero, and you cannot divide by zero. The helper falls back to `24 / batch_eta_hours`, which submits once per batch cycle — the most often batching can run. |
| E | Passing `batch_eta_hours = -12` would still return a frequency for SLA B | — | A non-positive `batch_eta_hours` triggers the `ValueError` guard at the top of the function before any frequency is computed. |

**Q7.6** — Consider the following scenario: Your ops team runs the monthly batch with a stated SLA of 6 hours, and the batch's own ETA is 6 hours. A teammate wrote `submission_frequency` using `ceil(24 / sla_hours)` instead of `ceil(24 / head_room)`. On this run the two formulas return the same number, so the tests pass — but next month the SLA loosens to 10 hours while the ETA stays at 6. What happens with the `24 / sla_hours` version once the SLA and the ETA diverge?

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | It computes a too-loose frequency, so fewer batches get submitted than the deadline actually requires and the last batch of the day can miss its SLA. | ✅ | Correct! Once `head_room` is non-zero, `24 / sla_hours` divides by a larger denominator than `24 / head_room`, producing too few submissions per day. Dividing by `head_room` accounts for the batch's own ETA so the final batch still lands in time. |
| B | It computes a too-tight frequency, submitting far more batches than needed and wasting the batch discount. | — | It's the opposite direction. Dividing by the larger `sla_hours` denominator yields a smaller frequency, which is too loose, not too tight. |
| C | It raises an error, because the guard rejects any case where the SLA differs from the batch ETA. | — | The guard only rejects negative inputs and SLAs shorter than the batch ETA. An SLA of 10 hours with a 6-hour ETA passes the guard cleanly; the bug is silent. |
| D | Nothing changes — the two formulas are mathematically equivalent for all inputs, so the result stays correct. | — | They're only equivalent at the boundary where `sla_hours == batch_eta_hours` (making `head_room` zero). A few hours apart they diverge, which is exactly why the wrong denominator is dangerous. |

**Q7.7** — Consider the following scenario: A teammate wants to "give the reviewer more context," so they build the reviewer's call by passing in the extractor's full message history — its prompts, its tool-call records, and its chain-of-thought scratchpad — and then append a "now verify this extraction" user message. What is the most important problem with this approach?

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | The reviewer is no longer independent — it inherits the extractor's reasoning and tends to agree with it instead of forming its own judgment | ✅ | Correct! Independence is enforced by what you leave out of the prompt. Once the extractor's reasoning flows into the reviewer's context, the reviewer reads the extractor's own justification and nods along, which turns the review into a rubber stamp. |
| B | It costs slightly more tokens, but the review quality is otherwise unaffected | — | Token cost is a minor side effect at most. The real damage is to independence: the reviewer inherits the extractor's reasoning and stops being a genuine second opinion. |
| C | They forgot to set `messages.create(independent=True)`, which would have isolated the call | — | There is no `independent=True` flag. Independence is not an SDK feature — it is enforced entirely by what you do and do not put in the prompt. |
| D | The problem is only that the reviewer must use the same model as the extractor for the history to parse correctly | — | Model choice is a separate decision (a stronger reviewer model is actually preferred). The core problem here is that the extractor's reasoning is leaking into the reviewer's context at all. |

**Q7.8** — You're reviewing a policy where the extractor read `coverage_limit = 250000` and read three endorsements, each with `limit = 100000`. The per-field independent reviewer ran first and agreed with every single field value. Which statements about this situation are true? (Select all that apply.)

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | As a system the policy is broken — the endorsements together promise more coverage than the primary limit can pay out | ✅ | Correct! Three endorsements at 100000 each sum to 300000, which exceeds the coverage_limit of 250000. Every field is fine on its own, but together they contradict. |
| B | The integration pass is what catches this, via a `coverage_limit >= sum(endorsements.limit)` check | ✅ | Correct! The integration pass runs pure cross-field consistency checks within one policy, and the coverage-limit-vs-endorsement-sum check is exactly the one that flags this. |
| C | Per-field review legitimately agreed because each value is fine in isolation; it isn't designed to catch cross-field contradictions | ✅ | Correct! Per-field review checks each value against the source document. A contradiction that only appears when you combine fields is outside what it can see — that's the gap the integration pass fills. |
| D | The integration pass requires its own Claude API call to reason about the contradiction | — | The integration pass is a pure function over the extracted record — no API call. It runs deterministic cross-field checks right after the reviewer. |
| E | The reviewer agreeing with every field proves the reviewer is broken and should be rerun on a stronger model | — | The reviewer behaved correctly — each field really is consistent with the source. The issue is a system-level contradiction, which is the integration pass's job, not a sign the reviewer is buggy. |

**Q7.9** — A teammate is reviewing your `build_review_messages` function before it ships. They're worried the reviewer isn't truly independent and ask you to confirm what the reviewer's prompt is allowed to contain. Which of the following belong in the reviewer's prompt for it to stay independent by construction? (Select all that apply.)

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | The source document, in a `<source_document>` block | ✅ | Correct! The reviewer needs the original document to form its own opinion. Without it, there's nothing to review the extraction against. |
| B | The proposed extraction, in a `<proposed_extraction>` block | ✅ | Correct! The reviewer needs the proposed answer so it can judge it against the source. The source plus the proposed extraction are the only two things the prompt should carry. |
| C | The extractor's messages and tool calls, so the reviewer sees how the answer was produced | — | This is the canonical way to break independence. If the reviewer sees the extractor's reasoning, it stops being a second opinion and starts agreeing with the first one. |
| D | The extractor's `<thinking>` scratchpad, to explain its reasoning | — | Letting the extractor's scratchpad leak in defeats the whole point. The reviewer should reason from the source and the answer alone, not from how the extractor talked itself into that answer. |
| E | The extractor's tool-call ids, for traceability in the reviewer prompt | — | Tool-call ids are extractor context. They don't help the reviewer judge the extraction, and including them starts leaking the extractor's call into a prompt that's supposed to be independent. |

**Q7.10** — Consider the following scenario: An extraction comes through with every field self-rated at `0.99` confidence. The independent reviewer marked `umbrella.exclusions` as `"disagree"`, and the integration pass returned no failures. What decision should your `route_extraction` function return?

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | `auto_approve` — all confidence scores are well above the 0.90 threshold | — | This is exactly the trap. High confidence on every field is only one of the three signals. The reviewer disagreed on a field, and a single disagreement flips the decision regardless of how confident the extractor was. |
| B | `human_review` — the reviewer disagreed on a field, and any one signal flips the decision | ✅ | Correct! Routing is the conjunction of all three signals. `auto_approve` requires all three to be clean; a single reviewer disagreement is enough to send it to a human, even at 0.99 confidence. |
| C | `spot_check` — disagreements get sampled rather than reviewed | — | `spot_check` is produced by the stratified sampler promoting a fraction of the *auto-approve* band to catch drift. It is not a destination for a reviewer disagreement, which routes straight to `human_review`. |
| D | Retry the extraction until the reviewer agrees | — | The router does not retry. It makes a deterministic decision over the signals it already has. A reviewer disagreement routes to `human_review`. |

**Q7.11** — You're hardening the auto-approve band against silent drift. Over the last cycle, the sliced calibration report flagged `umbrella.exclusions` as poorly calibrated, but only 2 umbrella policies came through and your sample rate is 20%. Which design choices keep drift on a small, high-confidence stratum like this from going undetected? (Select all that apply.)

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | Promote `max(1, ceil(sample_pct * n))` per bucket so every non-empty stratum gets at least one spot-check | ✅ | Correct! With 2 umbrella policies at 20%, `int(0.4)` rounds to zero, so umbrella would get no spot-check. `max(1, ceil(0.4)) = 1` guarantees at least one whenever the stratum has an eligible record. |
| B | Compute the calibration report sliced by `policy_type × field` rather than as a single overall Brier score | ✅ | Correct! An overall Brier can look healthy while one cell like `umbrella.exclusions` is a disaster. Slicing surfaces the bad cell so the sampler can prioritize it. |
| C | Have the spot-check sampler prioritize the cells the sliced report flagged as poorly calibrated | ✅ | Correct! Feeding the bad cells from the sliced report back into the sampler focuses spot-checks where calibration is weakest, instead of sampling blindly. |
| D | Raise the confidence threshold above 0.90 so low-sample strata auto-route to human review | — | Raising the threshold doesn't help here — the drift hides at high confidence, and hallucinated extractions come out at 0.99 too. The guard against silent drift is the sampler and the sliced report, not a higher threshold. |
| E | Drop strata with fewer than 5 records from spot-checking, since the sample is too small to be meaningful | — | This is the opposite of what you want. Small strata are exactly where the `max(1, ...)` clamp matters; dropping them is how umbrella drift goes undetected in the first place. |

**Q7.12** — Consider the following scenario: Your `apply_stratified_spot_check` runs at a 20% sample rate. One of the auto-approve strata contains exactly two `umbrella` policies. A teammate proposes computing the per-stratum sample size as `k = int(sample_pct * n)` to keep the math simple. What happens to the umbrella stratum under that proposal, and why does the solution use `max(1, math.ceil(sample_pct * n))` instead?

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | `int(0.2 * 2)` is `int(0.4) = 0`, so the umbrella stratum gets zero spot-checks and drops out of drift detection; the clamp forces at least one spot-check per non-empty stratum | ✅ | Correct! `int(0.4)` truncates to 0, the umbrella bucket vanishes from the sample, and drift there goes undetected. `max(1, math.ceil(...))` guarantees every stratum with at least one eligible record gets at least one spot-check. |
| B | `int()` rounds every stratum up, oversampling the queue and wasting reviewer time across all policy types | — | `int()` truncates toward zero — it rounds down, not up. The danger is the small stratum silently dropping to zero, not oversampling. |
| C | `int()` and `max(1, math.ceil(...))` produce identical results here, so the choice is purely stylistic | — | They differ exactly in the case that matters. `int(0.4)` is 0 while `max(1, math.ceil(0.4))` is 1. The clamp is what keeps the small stratum in the sample. |
| D | The fix is to raise `sample_pct` until even the smallest stratum rounds up to a non-zero sample | — | Cranking the global rate to protect the smallest bucket oversamples every large bucket. The clamp solves it locally: `max(1, math.ceil(...))` floors each non-empty stratum at one without inflating the rest. |
