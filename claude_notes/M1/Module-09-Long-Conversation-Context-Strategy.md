# Module 9 — Engineer a Long-Conversation Context Strategy for a Retail Support Copilot

> **Course:** AI Engineering with Claude (Udacity) › Harness Engineering with Claude and Claude Code · Lesson 9 of 16  
> **Source:** learner's HTML export of the lesson pages. No personal data was present.

**At a glance:** 14 pages · 5 video transcript(s) · 4 exercise(s) · 6 checkpoint question(s) — **official** answers · 1 reflection prompt(s) — **derived** answers

## Contents

*Screen times aren't included in the export, so pages are listed in course order.*

1. [Introduction to Engineering a Long-Conversation Context Strategy for a Retail Support Copilot](#1-introduction-to-engineering-a-long-conversation-context-strategy-for-a-retail-support-copilot)
2. [Tool Context Pruning vs. LLM-Driven Filtering](#2-tool-context-pruning-vs-llm-driven-filtering)
3. [Exercise: Trim the Verbose lookup_order Response](#3-exercise-trim-the-verbose-lookup_order-response)
4. [Solution: Trim the Verbose lookup_order Response](#4-solution-trim-the-verbose-lookup_order-response)
5. [The Persistent Block Pattern](#5-the-persistent-block-pattern)
6. [Exercise: Extract Case Facts into a Persistent Block](#6-exercise-extract-case-facts-into-a-persistent-block)
7. [Solution: Extract Case Facts into a Persistent Block](#7-solution-extract-case-facts-into-a-persistent-block)
8. [Coherent Budgets and Tiered Compression](#8-coherent-budgets-and-tiered-compression)
9. [Exercise: Compress Resolved Segments with a Coherent Budget](#9-exercise-compress-resolved-segments-with-a-coherent-budget)
10. [Solution: Compress Resolved Segments with a Coherent Budget](#10-solution-compress-resolved-segments-with-a-coherent-budget)
11. [Lost in the Middle and the Five-Layer Anatomy](#11-lost-in-the-middle-and-the-five-layer-anatomy)
12. [Exercise: Assemble the Engineered Context and Locate It on the Anatomy](#12-exercise-assemble-the-engineered-context-and-locate-it-on-the-anatomy)
13. [Solution: Assemble the Engineered Context and Locate It on the Anatomy](#13-solution-assemble-the-engineered-context-and-locate-it-on-the-anatomy)
14. [Context Engineering Foundations Review](#14-context-engineering-foundations-review)
15. [Exercise & Reflection Review](#exercise--reflection-review)
16. [Answer Key](#answer-key)

---

## 1. Introduction to Engineering a Long-Conversation Context Strategy for a Retail Support Copilot

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

Hi. This is our second project, context Engineering. Picture a retail support Copilot, where the same customer keeps coming back against one account. A refund yesterday, a cancellation this morning, a card update right now. All of it to remember.

Replaying the whole transcript, every turn grows the bill forever, and the model starts dropping facts. Instead, we engineer the context. We decide what survives, what gets compressed, and where each piece sits. Let me run the finished harness. It's working on a 48 turn transcript.

One customer, three issues. It pulls the 12 case facts, summarizes the two resolved threads under a token cap and keeps the active issue, the card update byte for byte exact. Then it assembles one context file and an auditable budget. Now it is running six questions against the compressed context. Then it runs case facts stripped variant against two questions, Q1 and Q6.

Now that the run has completed, let's open the assembled context. This layout is the whole point, case facts at the top, and we have resolved summaries in the compressible middle and the active issue verbatim at the bottom. Right where the next turn lands, nothing important is buried where the models lose it. Now let's look at the budget. The Rot transcript was about 38,000 tokens, and the assemble tokens is around 16,000 tokens.

There is a reduction of nearly 57% with a methodology line. A review can audit. Same memory, flat cost. Now let's look at the payoff. I'm going to open the two eval files side by side.

On the left, we have val Dogson where six diagnostic questions asked again the full context that we just built, and all the six pass here. On the right, we have eval Control Dogson, the control, the same context with the case facts stripped out. It re asks only two questions whose answer should depend on that block. But you can notice that question six has failed because it does not have the case facts. In this project, you'll build this across four exercises.

Trim a verbals tool response, extract the case facts, build the counter end compressor, then assemble it all with the budget, and by the end, this harness is yours. Let's start with the Pro.

</details>

In this lesson, you'll learn how to:

* Trim a verbose tool response down to exactly the fields the immediate decision needs, and explain why each kept field earns its place
* Pull the important case facts out of a long transcript into a small, structured block that survives compression, with a strict schema that fails loudly rather than guessing
* Count tokens honestly and use that count to compress the already-resolved parts of a conversation, while keeping the live part word for word
* Assemble the final context with the most important facts at the top and bottom edges, where the model pays the most attention

By the end, you'll be able to keep a long-running support conversation coherent without paying the full cost of replaying every prior turn.

> **Heads up — this is a hands-on, code-first project,** a step up from the concept lessons and quizzes. You'll read and write real Python across four steps (prune → case facts → compress → assemble), each verified by a `pytest` suite. Every step ships a `starter/` with `TODO` blocks and a `solution/` to check against. Most tests run offline; a few call the token-counting endpoint with your bundled key. If a term is new, that's expected: go a step at a time and lean on the comments in the starter files.

### What You'll Build

You'll build a working context-engineering harness for a retail customer-support copilot. It loads a 48-turn transcript that covers three issues for the same Pantry Plus account: a refund that's resolved, a subscription cancellation that's resolved, and a payment-method update that's still active.

The harness pulls the important case facts into a persistent block, summarizes the two resolved threads under a tight token cap, keeps the active thread exactly as written, and assembles all of it into one `context.md` with the case facts up top, the summaries in the middle, and the live conversation at the bottom. It also writes a `budget.json` that shows the before-and-after token math so anyone can audit it.

Then we prove it works. The harness runs six diagnostic questions against the assembled context and against a control version that has the case-facts block stripped out. With the block in place, the answers hold up. With it removed, one of them fails. That failure is the visible proof that the case-facts block is doing real work.

### How the Project Unfolds

The project comes together in four exercises. Each one builds on the last, and by the end of Exercise 4 you'll have the whole thing running end to end.

| # | Exercise | What you add |
|---|---|---|
| 1 | Trim the verbose `lookup_order` response | `pruner.py`: pick just 5 fields out of 57, with a short justification for each. An automated check confirms the pruner never calls the model. |
| 2 | Pull case facts into a persistent block | `case_facts.py`: extract 12 fields in one Claude call, with a strict schema that raises an error on missing data instead of quietly filling in blanks. |
| 3 | Build the token counter and the compressor | `tokens.py` counts tokens one consistent way; `compressor.py` summarizes the resolved threads and keeps the active one exact; `run.py` writes the budget. |
| 4 | Assemble and explain the layout | `assemble.py` places the facts at the top, summaries in the middle, and the live thread at the bottom. Then python -m retail_context.run --all runs the whole pipeline, and the eval plus control proves the case-facts block does real work. |

Each exercise leaves the project runnable with its tests passing, so you're never far from something that works.

### What You'll Have at the End

- A Python package, `retail_context`, that runs with a single command and produces a full set of auditable files: `context.md`, `budget.json`, `case_facts_call.json`, `eval.jsonl`, and `eval_control.jsonl`.
- A `budget.json` you could hand to a design review: per-section token counts that add up to the total, a reduction percentage against the baseline, and a plain note on how the numbers were measured.
- A `context.md` a reviewer can actually read: case facts at the top, resolved summaries in the middle, the active issue verbatim at the bottom, each section clearly labeled.
- A test suite covering every piece, all green.
- A reference pattern you can lift into any future project once the conversation gets too long to just send the whole history every time.

### Resources

- Starter code for Exercise 1 lives in `01-prune-tool-output/starter/` in the project workspace.
- The Claude token-counting endpoint reference (https://docs.anthropic.com/en/api/messages-count-tokens).
- A Claude API key with about a dollar of credit. The full project, with a few iterations, comes in well under ten dollars on Haiku 4.5.

> 🖼️ **Figure:** Module 2, Project 2: Engineering a Long-Conversation Context Strategy for a Retail Support Copilot

## 2. Tool Context Pruning vs. LLM-Driven Filtering

### Key takeaways

- A verbose tool response is the raw thing the backend knows. The
  agent's decision is narrow. For a return or refund, only five fields
  matter: `order_id`, `order_date`, `order_total_usd`,
  `fulfillment_status`, and `return_eligible_until`.
- Decide which fields to keep in code, not by asking the model at
  runtime. It's free, instant, and identical every run, where the
  model approach costs an extra call, adds latency, and varies.
- Give each kept field one sentence of why. That sentence shows you
  understood the decision. It's the part that really gets graded, not
  the list itself.
- If a field you expect is missing, fail loudly. A silent fallback
  lets the agent cite a value the model invented from an incomplete
  record.

### A small worked example

Here's the structure of the pruner. You'll write the real version against
the full fifty-seven-field fixture in the next exercise. Notice how
small it is: a fixed list of the fields we keep, a check that raises if
any are missing, and a return that pulls exactly those fields in order.

```python
KEPT_FIELDS: tuple[str, ...] = (
    "order_id",
    "order_date",
    "order_total_usd",
    "fulfillment_status",
    "return_eligible_until",
)

def prune_lookup_order(raw: dict) -> dict:
    missing = [f for f in KEPT_FIELDS if f not in raw]
    if missing:
        raise PrunerMissingFieldError(f"missing required kept fields: {missing}")
    return {field: raw[field] for field in KEPT_FIELDS}
```

> 💭 **Reflection R1:** Imagine the lookup_order tool starts returning a new field that's genuinely useful for some other part of your system, but not for the refund-or-cancel decision. Should it go in your kept set? How do you decide which fields earn a place, and what would you write on the "why" line for one that doesn't?
>
> *Derived answer: see "Exercise & Reflection Review" below (R1).*

## 3. Exercise: Trim the Verbose lookup_order Response

Picking up from the demo: you saw the 57-field raw response, the
slim 5-field version we actually want, and why doing the trimming in
code beats asking the model to do it. Now it is your turn to build
that trimmer against the real data.

Here is the idea in one breath. A tool hands back *everything* the
backend knows about an order. But for return and refund reasoning,
only five fields actually matter. So we decide which five to keep in
plain Python code, not by asking the model. Keeping it in code makes
it fast, free, and predictable every time.

The part that trips people up is the missing-field case. It is
tempting to quietly use `raw.get(field)` and return a partial result
when a field is absent. That feels safe until you notice the agent
has been refunding orders against a `None` total for a week. So we do
the opposite: if a required field is missing, we raise loudly.

### What you'll build

The full `retail_context/pruner.py` module: `KEPT_FIELDS`,
`PrunerMissingFieldError`, `prune_lookup_order`, and a short "why we
keep this field" note for each of the five fields.

### Requirements

- `KEPT_FIELDS` is a `tuple` (not a list) of exactly 5 field names,
  in this output order: `order_id`, `order_date`,
  `order_total_usd`, `fulfillment_status`, `return_eligible_until`.
- `prune_lookup_order(raw)` returns a dict with exactly those 5
  fields, in that order. No extra keys, no reordering.
- If `raw` is missing any required field, `prune_lookup_order` raises
  `PrunerMissingFieldError` and the message names the missing fields.
- The module docstring carries one short "why" line per kept field,
  naming the return/refund decision it supports. Be specific
  (`return_eligible_until` is the deadline the agent compares against
  today's date), not generic.
- The pruner has **no `anthropic` import**. An automated check
  confirms the code never calls the model — an LLM-driven version
  fails that check even if the kept fields are correct.

### Where things live

- Starter code: `01-prune-tool-output/starter/`
- The 57-field fixture: `data/lookup_order_response.json`
- The test file you are verifying against: `tests/test_pruner.py`

**Task checklist** — Work through these in order. Each names the goal, not the keystrokes.

- [ ] Open starter/retail_context/pruner.py and read the module docstring. The 5 kept fields are listed in the TODO comment.
- [ ] Replace the TODO with five one-sentence reasons, one per kept field, each naming the return/refund decision it supports.
- [ ] Define KEPT_FIELDS as a tuple of the 5 field names in the output order above.
- [ ] Implement prune_lookup_order(raw): check every name in KEPT_FIELDS is present, raise PrunerMissingFieldError listing any that are missing, then return an order-preserving 5-field dict.
- [ ] Make sure no anthropic import sneaks into the module.

*On completion:* Nice — your pruner is now fast, justified, and model-free. Verify
with `pytest tests/test_pruner.py tests/test_antipatterns.py::test_pruner_has_no_anthropic_import -v`.

> 🖥️ *Workspace opens at* `/workspace/Engineer a Long-Conversation Context Strategy for a Retail Support Copilot/01-prune-tool-output`

### Verify

From inside `starter/`:

```bash
pip install -e .
pytest tests/test_pruner.py tests/test_antipatterns.py::test_pruner_has_no_anthropic_import -v
```

All 5 tests should pass, and none need an API key — the pruner is
plain code. The tests confirm the fixture really is verbose, the kept
set is exactly the 5 named fields in order, the trimmed output is
small, missing fields fail loudly, and the module never imports
`anthropic`.

### Troubleshooting

- **The "exact kept set" test fails on dict order.** Build the output
  in `KEPT_FIELDS` order, not in `raw`'s order:
  `{f: raw[f] for f in KEPT_FIELDS}`. Python dicts keep insertion
  order, and the test checks it.
- **The "missing field" test fails because you returned a partial
  dict.** You used `raw.get(field)`. Switch to the explicit guard:
  collect the missing names, raise if the list is non-empty, *then*
  build the result.
- **The no-import check fails after a refactor.** Something added an
  `import anthropic` for an unrelated helper. Keep all model calls out
  of this module.

### Going further (optional)

- Write a second pruner for a different tool (say `lookup_customer`,
  which returns ~30 fields where only 3 matter for triage). The
  pattern carries over; the kept set and reasons do not.

## 4. Solution: Trim the Verbose lookup_order Response

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

In this video, we'll take one big tool response and trim it down to the few fields the agent really needs. When our support agent looks up an order, the lookup order tool returns 57 fields. To decide a return or a refund, it only needs five of them. We'll build a small Pruner that keeps those five and drops the rest. No model call, no guessing.

Let's open one of the real response given in the starter code. This is what the tool hands back 57 fields for one order. It has the loyalty points, device fingerprint, warehouse pick lane, and so on. Every field is a token, the model has to read and a chance to get distracted. Most of these don't help in deciding a refund.

Let's switch back to Pruner.py. But here we have three tasks. Let's take them one at a time. The first one is the justification, which we have to fill in here. This is the part graded by a reviewer.

You submit the project, a reviewer reads your justification and checks one thing. Does each field map to a return or a refund decision? A vague line like important for orders would not pass. For each field, we write one short sentence naming the decision it supports. Let's drop these sentences in now.

Each of these fields here answers a different question. Who placed the Order? When was it placed? How much does it cost? Where is the order now?

Let's look at one of the last one. This is the deadline the agent checks against today's date to decide if the customer can still return off all 57 fields. This is the one the decision leans on the most. Let's look at the second task now. This is the list of fields we want to keep.

We need to replace this empty tuple with five fields name that we mentioned above. This has to be in the order, we want them out. A couple of quick things. This is a tuple, not a list. The order is logged and a later change can't quietly reshuffle it and it's also decided once.

When the file loads, there is these fields every single time. Finally, we have the function itself. Here we replace this. To do task with this piece of code. Here we are checking for the missing fields.

If any of the five aren't in the response, we raise an error. That names exactly which ones are gone. There are no qui defaults, no blanks filled in. A broken tool response is a real problem and the agent should notice it loudly. Notice there's no model call anywhere in this file.

We never ask the model what to keep a test checks that next. Now that the file is complete, let's check if it is correct. I'm going to open the terminal and run these tests. The starter code has these tests for the Pruner, and it also has the audit. They run offline and they cost nothing.

Let me run them. You can see all five tests have passed. Let's open the test file and see what they check. Here you can notice that the first check confirms if the response is genuinely big, which means does it have at least 40 fields, we are pruning something real. Here's the second one.

This will check if the output is exactly our five fields in order, so there's nothing more and nothing less. Here's the third check which checks the pruned output stays under 200 tokens. This is our real savings. Finally, here's our fourth test, which removes a required field and confirms we raise the error, instead of returning a half empty record. Let's now open the anti patterns test.

You can notice here, we have this test and this one reads our file and fails if it finds a model input anywhere. No model call. In just a promise, but it is enforced here. One thing that you can try on your own is to remove one of those five named fields and call the Pruner. You'll get that error instead of a silent gap, let's take a step back and look what we did.

What matters lives in the code, five fields decided once, explained in the dock string and guarded by a test. There's no model called, no guessing, and the same test every single time. That's the pattern to reach for first. In the next one, we go from pruning one response to compressing a whole growing transcript where the same idea meets a token budget.

</details>

### Key Takeaways

* The decision about which fields matter lives entirely in code, decided once at module load, not re-figured out by the model on every call.
* A short, specific "why" line for each kept field shows you understand how it feeds the decision. The field name alone would not show that.
* An incomplete response fails with a named exception, so a hole in the data never slips through as a partial dict the agent mishandles.
* No model call, no anthropic import. The same five fields come back in the same order every time.

> 🖥️ *Workspace opens at* `/workspace/Engineer a Long-Conversation Context Strategy for a Retail Support Copilot/01-prune-tool-output`

### Step-by-Step Solution

**Step 1. The justification docstring.** One short "why" line per
kept field, each naming the return or refund decision that field
supports. A generic line like "important for orders" technically
names a field you kept, but it doesn't show you understand *why*
it matters. Be specific.

```python
"""Deterministic tool-output pruning for the verbose `lookup_order` response.

Why each kept field is the only one that matters for return/refund reasoning:
  - `order_id`              — identity. Without it the agent cannot tie the
                              order back to the customer or the CRM.
  - `order_date`            — anchors the return-window math (most policies are
                              "N days from order date" or "N days from delivery").
  - `order_total_usd`       — caps the refund; the agent cannot refund more than
                              the customer paid.
  - `fulfillment_status`    — decides refund vs cancel; "delivered" routes through
                              returns, "in_transit" through cancel.
  - `return_eligible_until` — the deadline the agent compares against today's date
                              to decide eligibility. This is the field that does the
                              most real work in the whole 57-field response.

Implementation: plain field selection in code, no model call. There is no
`anthropic` import here, and an automated check confirms it.
"""
```

**Step 2. The contract constant.** A `tuple`, not a `list`. The
five field names in the order we want them to appear in the
output. Because it's a tuple defined at module load, the kept set
is fixed in code, not re-derived on every call.

```python
KEPT_FIELDS: tuple[str, ...] = (
    "order_id",
    "order_date",
    "order_total_usd",
    "fulfillment_status",
    "return_eligible_until",
)
```

**Step 3. The loud failure mode.** A small custom exception so a
missing field is catchable and easy to spot in logs. Subclassing
`KeyError` keeps it friendly for code that already treats missing
keys as a kind of failure.

```python
class PrunerMissingFieldError(KeyError):
    """Raised when the raw tool response is missing one of the required kept fields."""
```

**Step 4. The projection.** Two lines of real work: build the list
of missing fields, raise if it isn't empty, then return only the
kept fields in order. No `.get(...)`, no defaults, no `try`/`except`
around the lookup. We want an incomplete response to surface, not
hide.

```python
def prune_lookup_order(raw: dict) -> dict:
    missing = [f for f in KEPT_FIELDS if f not in raw]
    if missing:
        raise PrunerMissingFieldError(
            f"lookup_order response is missing required kept fields: {missing}"
        )
    # Preserve KEPT_FIELDS order in the output dict.
    return {field: raw[field] for field in KEPT_FIELDS}
```

Compare your work to the full solution in
`01-prune-tool-output/solution/retail_context/pruner.py`
in the project workspace. This kind of code-only pruning is a common
first move: reach for it before considering anything model-driven.

### Common Mistakes to Avoid (Optional)

- **Falling back to `raw.get(field)` "to be safe."** That quietly
  turns an incomplete response into a partial dict the agent will
  mishandle. The strict guard is the defense, and the test enforces it.
- **Letting the kept set grow to seven or eight fields "just in
  case."** Every extra field is a token cost paid on every call and
  one more thing for the model to latch onto by mistake. Keep exactly
  the five with a documented decision link; adding a sixth means
  documenting the decision it supports.
- **Reaching for an `anthropic` import to "let the model decide."**
  That's the anti-pattern the automated check catches. Here the
  pruning is deliberately code-only; letting the model pick fields is
  slower, costlier, and unpredictable.

### ✅ Checkpoint Q1 (select all that apply)

You just wrote `prune_lookup_order` as a code-only filter.

Which of the following are true about why the solution keeps the field selection in plain Python instead of asking the model?

- **A.** The same fields come back in the same order every call, in well under a millisecond.
- **B.** An automated check can confirm forever that the code never calls the model.
- **C.** A model call would make the kept set more accurate on each request.
- **D.** The decision is committed once at module load, not re-figured out per call.

## 5. The Persistent Block Pattern

### Key takeaways

- Compression throws away narrative. Anything you can't afford to lose
  needs to live in a structured block the compressor can't reach,
  placed above the part of the context that gets compressed.
- The case-facts block is structured: a fixed set of fields, a fixed
  order, clear section headers. The agent finds values by name instead
  of hunting through prose.
- Extraction is done by one model call, because the transcript is
  natural language and a regex would be brittle. Rendering is
  deterministic: the same facts always produce the same block.
- If a required field is missing, fail loudly and list what's missing.
  The silent alternative is the agent confidently reading back null or
  a fabricated value.

### A small worked example

Here's what the rendered block looks like. You'll write the extractor
and the renderer in the next exercise.

```markdown
# Case Facts

**Customer.**
- `customer_id`: CUST-88421

**Refund (resolved).**
- `refund_order_id`: ORD-77310
- `refund_amount_usd`: $22.14
- `refund_status`: processed

**Subscription (resolved).**
- `subscription_id`: SUB-22119
- `subscription_plan`: Pantry Plus Monthly
- `subscription_cancel_reason`: duplicate_charge
- `subscription_status`: cancelled_with_prorated_refund

**Payment update (active).**
- `active_payment_method_last4`: 4242
- `new_payment_method_last4`: 7782
- `payment_update_failure_code`: AVS_MISMATCH
- `payment_update_status`: in_progress
```

Read it twice and look at the status tokens: `in_progress`,
`AVS_MISMATCH`, `cancelled_with_prorated_refund`. Those are exactly the
values that survive in a structured block but get smoothed away in a
narrative summary.

## 6. Exercise: Extract Case Facts into a Persistent Block

Picking up from the last exercise: your pruner is in place. Now you
build the persistent block — a small, structured set of facts that
lives *above* the part of the context that gets compressed, so it
survives every turn.

Here is why it matters. A compressor throws away narrative. If the
agent needs a structured fact later — an order ID, a refund amount, a
status token — and that fact only lived inside narrative that got
summarized away, it is gone. So we pull those facts out *before*
compression and put them in a fixed, named block the model can always
re-read by field.

The part that trips people up is validation. It is tempting to build
the `CaseFacts` straight from the model's JSON and trust the prompt to
keep it honest. It will not — sometimes the model drops a field,
returns `null`, or hands back an empty string. So we check every field
is present and non-empty, and raise loudly if not. Silent gaps would
mean the agent confidently cites a value the model made up.

### What you'll build

The full `retail_context/case_facts.py` module: `REQUIRED_FIELDS`, the
`CaseFacts` dataclass with its `to_markdown()` method,
`CaseFactExtractionError`, `_SYSTEM_PROMPT`, and
`extract(transcript, *, model=None, log_path=None)`.

### Requirements

- `REQUIRED_FIELDS` is a `tuple` of exactly the 12 names in the
  module-docstring TODO: `customer_id`; `refund_order_id`,
  `refund_amount_usd`, `refund_status`; `subscription_id`,
  `subscription_plan`, `subscription_cancel_reason`,
  `subscription_status`; `active_payment_method_last4`,
  `new_payment_method_last4`, `payment_update_failure_code`,
  `payment_update_status`.
- The `CaseFacts` dataclass holds those 12 fields with explicit types
  (`str` for IDs, status tokens, and last4 strings; `float` for
  `refund_amount_usd`).
- `CaseFacts.to_markdown()` opens with `# Case Facts` and groups the
  fields by issue (Customer / Refund (resolved) / Subscription
  (resolved) / Payment update (active)) as bold inline labels, in
  `REQUIRED_FIELDS` order.
- `_SYSTEM_PROMPT` asks for a strict result: every field required,
  `null` when truly missing (never invented), snake_case status tokens
  copied verbatim, `refund_amount_usd` numeric, and JSON only (no
  prose, no code fences).
- `extract(...)` makes one `complete_with_system` call, parses the
  response with `_parse_json` (provided), writes the audit log to
  `log_path` if given, checks every field is present and non-empty
  (raising `CaseFactExtractionError(missing=..., raw=...)` if not),
  and returns a typed `CaseFacts`.

### Where things live

- Starter code: `02-case-facts-block/starter/`
- Provided helpers: `complete_with_system` in
  `retail_context/client.py`, `_parse_json` in `case_facts.py`
- Verify against: `tests/test_case_facts.py`

**Task checklist** — Work through these in order. Each names the goal, not the keystrokes.

- [ ] Open starter/retail_context/case_facts.py and fill REQUIRED_FIELDS with the 12 names in declaration order.
- [ ] Add the 12 typed fields to the CaseFacts dataclass and write to_markdown(self) — a level-1 header, four bold subgroups, fixed field order.
- [ ] Write _SYSTEM_PROMPT: every field required, null when missing not invented, snake_case tokens verbatim, JSON only. Be explicit about types (refund_amount_usd is numeric, last4 strings keep leading zeros).
- [ ] Implement extract(...): build the user message (f"Transcript:\n\n{transcript.full_text}"), call complete_with_system(_SYSTEM_PROMPT, user, model=model, max_tokens=2048), parse with _parse_json, write the audit log if log_path is set, check every field is present and non-empty, raise CaseFactExtractionError(missing=..., raw=...) if not, then build and return a typed CaseFacts.

*On completion:* Great — your extractor now produces a block that survives
compression. Verify the structure with `pytest tests/test_case_facts.py tests/test_pruner.py tests/test_antipatterns.py::test_pruner_has_no_anthropic_import -v`.

> 🖥️ *Workspace opens at* `/workspace/Engineer a Long-Conversation Context Strategy for a Retail Support Copilot/02-case-facts-block`

### Verify

Unit tests first (no API key needed):

```bash
pytest tests/test_case_facts.py tests/test_pruner.py tests/test_antipatterns.py::test_pruner_has_no_anthropic_import -v
```

All 10 tests should pass. They check the structure: 12 names in
`REQUIRED_FIELDS`, 12 fields on the dataclass, `to_markdown()` opening
with `# Case Facts` and keeping the snake_case tokens verbatim, and a
populated `CaseFactExtractionError.missing`.

To try the real extraction (about $0.01 on Haiku 4.5):

```bash
ANTHROPIC_API_KEY=sk-ant-... python3 -c "
from pathlib import Path
from retail_context import case_facts, transcript
t = transcript.load('data/transcript_48turns.json')
facts = case_facts.extract(t, log_path=Path('runs/ex2-smoke/case_facts_call.json'))
print(facts.to_markdown())
"
```

> **On the Udacity (Vocareum) key?** Use your `voc-` key and also export `ANTHROPIC_BASE_URL="https://claude.vocareum.com"` in the same shell (or prepend it to the command). The code reads it automatically — no edits. Without it, a `voc-` key 401s. See Lesson 1 → "Accessing and Using the Claude API Vocareum Key."

Read the rendered block: every field present, IDs and amounts copied
exactly, snake_case status tokens preserved.

### Troubleshooting

- **The header/order test fails.** You used `## Case Facts` (level-2)
  instead of `# Case Facts` (level-1), or the snake_case tokens are
  missing. Render status values exactly as they appear on the
  dataclass — no title-casing, no spaces.
- **The live extraction raises with `payment_update_failure_code`
  missing.** The model returned `null` because the prompt did not
  force it to copy the token. Tighten the prompt: call it a
  "snake_case status token copied verbatim from the CRM" and give an
  example (`AVS_MISMATCH`).
- **JSON parse fails with "Expecting value: line 1 column 1".** The
  model wrapped its answer in a code fence. `_parse_json` handles that
  — make sure you call it, not `json.loads` directly.

### Going further (optional)

- Add a `--re-extract` flag that ignores the cached extraction log and
  re-runs the call, so you can iterate on the prompt without deleting
  `case_facts_call.json` by hand.

## 7. Solution: Extract Case Facts into a Persistent Block

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

In the last exercise, we built a Pruna that trims one tool response down to five fields. This time we go bigger. We take a whole support transcript and pull out the handful of facts, that have to stay with the agent on every turn. That's the case facts block. It sits at the top of the context and survives compression.

The model can always refind a fact by name. One clot call extracts the facts and a strict guard makes sure that the model can never invent something it didn't find. All of this in one file, case facts dot PY with four tasks to fill in. Our first task is the fields list. Let's replace this empty tuple with 12 fields we want to keep, in the order, we want them.

This order is the contract. The prompt names the keys in this order. The data class declares them in this order, and the render prints them in this order, and the fields are grouped by issue. The one transcript covers, three issues for the same customer, a refund, a subscription cancellation, and a payment update still in progress. Here's the second task, the data itself and how it renders.

Let's drop in the data class and its markdown. Here, these data types are chosen on purpose. The refund amount is a number, so we can format it as money. Everything else is a text. The cards last four stays text two.

It keeps any leading zeros instead of turning it into a plain number and the status to stays exactly as written. Now let's look at the rendering. This opens with a case facts header, then one labeled group per issue. Each fact has its own line with its name in bac tics. It's readable markdown, not a wall of JSON so anyone can scan it and find a fact by a name.

The next task is the system prompt. This is the heart of it. There's no aging clop here, no tools, no back and forth. One called one JSON object. The prompt is our only lever for making it reliable, like the justification last time, this prompt is graded by a reviewer who checks that the following that the system prompt reliably returns a clean JSON.

Let's paste it in. You can notice here that the system prompt names every key with its type and a short example. Then we have the rules. Every field is required. If the model can't find one, it must return null and should not invent anything.

IDs and car digits need to stay exactly the same, and the amount has to be a plain number with no dollar sign, and the output is JSON only. There's no pros and no code fences. We want this to parse and not read it. The last task is the extract function. Here we want to make one call, then we check the results hard before we trust it.

Let's paste the body in. Here we build a message from the full transcript. Here we are making the call and we parse the reply. This par JSON is already given to us, so it quietly strips a straight code fence if the model adds one. If there is a log path, we write an audit file which contains the model, the token counts, and the raw output.

Now here's the most important line. We check every field for three ways, it can come back empty. The key is missing, or the value is null, or it could be, there is a blank string. If any field fails, we raise an error that names exactly what's missing. We never quietly fill a blank.

A made up value would flow downstream and later the eval would confidently report a fact that was never in the transcript. Only after that guard passes, we build the block, casting each field to its proper type. Now that all tasks have been completed, let's test this now. And we can see all ten tests have passed. The first one, this checks if the field has exactly 12 entries.

The second one checks if all three issues are covered, refund subscription and payment. The third one checks the data class really declares every one of those fields, and the fourth one checks the rendering that it opens the case facts header. The fifth one checks the error, names the missing fields. The other five are from the last exercise, the four Pune test and the audit that keeps the Pruner free from any model calls. Let's take a step back and see what we have done in this video.

We turned a long transcript into 12 facts in a fixed order rendered as readable markdown behind a guard that fails loudly instead of inventing. That block sits at the top of the context of every turn and survives compression. That's why the model can recall a status token from turn three, even 40 turns later. Next, we build the token counter and the compressor that runs alongside this block.

</details>

### Key Takeaways

* Twelve required fields, defined once, render in the same order in the prompt, the dataclass, and the Markdown. That fixed order is what makes the block easy to scan across runs.
* The block is Markdown with a `# Case Facts` heading and grouped, labeled fields, so a reviewer can find any fact by name.
* The system prompt is the first line of defense: every field named, JSON only, and `null` as the only sanctioned answer for something missing — "do not invent."
* The strict guard checks three failure modes (absent key, `null`, empty string) and raises rather than letting a hole flow silently into a later answer.

> 🖥️ *Workspace opens at* `/workspace/Engineer a Long-Conversation Context Strategy for a Retail Support Copilot/02-case-facts-block`

### Step-by-Step Solution

**Step 1. The contract.** Twelve fields, in the order they render
in `to_markdown()` and the order the prompt names them. The prompt,
the dataclass, and the renderer all walk the same order, and that's
what keeps the block readable run after run.

```python
REQUIRED_FIELDS: tuple[str, ...] = (
    "customer_id",
    "refund_order_id",
    "refund_amount_usd",
    "refund_status",
    "subscription_id",
    "subscription_plan",
    "subscription_cancel_reason",
    "subscription_status",
    "active_payment_method_last4",
    "new_payment_method_last4",
    "payment_update_failure_code",
    "payment_update_status",
)
```

**Step 2. The dataclass and the rendering.** Explicit types:
`float` for `refund_amount_usd`, `str` everywhere else (status
tokens are snake_case strings, and `last4` strings keep their
leading zeros). `to_markdown()` opens with a level-1 `# Case Facts`
heading and groups fields by issue with bold labels, so a reviewer
can scan top to bottom.

```python
@dataclass
class CaseFacts:
    customer_id: str
    refund_order_id: str
    refund_amount_usd: float
    refund_status: str
    # ... eight more fields ...

    def to_markdown(self) -> str:
        return (
            "# Case Facts\n\n"
            "**Customer.**\n"
            f"- `customer_id`: {self.customer_id}\n\n"
            "**Refund (resolved).**\n"
            f"- `refund_order_id`: {self.refund_order_id}\n"
            f"- `refund_amount_usd`: ${self.refund_amount_usd:.2f}\n"
            f"- `refund_status`: {self.refund_status}\n\n"
            # ... subscription and payment-update groups ...
        )
```

**Step 3. The strict system prompt.** Every field listed by name
with its type. `null` is the only allowed answer for a missing
field, and "DO NOT invent" is in the prompt word for word. Status
tokens have to come back in their exact snake_case form. Output is
JSON only: no prose, no fences.

```python
_SYSTEM_PROMPT = """You are extracting structured transactional facts from a long
customer-support transcript. ...

Return ONE JSON object with EXACTLY these keys and types:

  customer_id                  : string         (e.g., "CUST-88421")
  refund_order_id              : string         (e.g., "ORD-77310")
  refund_amount_usd            : number         (e.g., 48.99 — numeric, not "$48.99")
  ...

Rules:
- Every field is required. If a field cannot be located in the transcript, set it to
  the JSON value null — DO NOT invent.
- Preserve identifiers verbatim. Preserve `last4` values as zero-padded strings.
- Preserve status tokens verbatim (snake_case strings exactly as they appear).
- Output ONLY the JSON object. No prose, no markdown, no code fences."""
```

**Step 4. The extraction call and the strict guard.** One model
call, then validation. The guard checks three conditions, because
the model has three ways to fail: the key is missing, the value is
`null`, or the value is an empty string. If anything is on that
list, raise. Only after the guard passes do we build `CaseFacts`
with explicit `str(...)` and `float(...)` casts, so a stringified
number becomes a real float and a numeric ID becomes a real string.

```python
def extract(transcript, *, model=None, log_path=None):
    user = f"Transcript:\n\n{transcript.full_text}"
    text, in_tok, out_tok = complete_with_system(
        _SYSTEM_PROMPT, user, model=model, max_tokens=2048
    )
    raw = _parse_json(text)

    if log_path is not None:
        log_path.parent.mkdir(parents=True, exist_ok=True)
        log_path.write_text(json.dumps({
            "model": model or get_model(),
            "input_tokens": in_tok,
            "output_tokens": out_tok,
            "raw_output": raw,
        }, indent=2))

    missing = [
        f for f in REQUIRED_FIELDS
        if f not in raw or raw[f] is None or raw[f] == ""
    ]
    if missing:
        raise CaseFactExtractionError(missing=missing, raw=raw)

    return CaseFacts(
        customer_id=str(raw["customer_id"]),
        refund_order_id=str(raw["refund_order_id"]),
        refund_amount_usd=float(raw["refund_amount_usd"]),
        # ... nine more typed casts ...
    )
```

Compare your work to the full solution in
`02-case-facts-block/solution/retail_context/case_facts.py`
in the project workspace. After a live `--build` run, the auditable
record lands at `runs/<id>/case_facts_call.json`.

### Common Mistakes to Avoid (Optional)

- **Typing `refund_amount_usd` as `str` because the model
  "sometimes returns a string."** That's the wrong fix. The
  *prompt* should make the model return a number, and the dataclass
  should stay `float` so a stringified number raises early. Loosening
  the type just hides the bug.
- **Skipping the `f not in raw` check because `raw[f] is None`
  covers it.** It doesn't. Sometimes the model leaves the key out
  entirely, not as `null` but absent. The membership check is your
  defense against a `KeyError` in production.
- **Catching `CaseFactExtractionError` in the caller and carrying
  on with a partial dict.** That brings back the exact silent failure
  the guard exists to stop. If extraction fails, surface it — retry,
  switch model, fix the prompt — don't ship a partial block downstream.

### ✅ Checkpoint Q2 (choose one)

The strict guard treats a field as "missing" under three conditions. Why isn't checking `raw[f] is None` enough on its own?

- **A.** Because the model sometimes returns a JSON object with the key absent altogether, not set to null.
- **B.** Because `None` and `null` are different values in Python.
- **C.** Because the dataclass casts would fix a missing field anyway.

## 8. Coherent Budgets and Tiered Compression

### Key takeaways

- A token budget is a measurement, not a guess. Use one counting
  function, in one module, called from everywhere, and record which
  method you used in the artifact.
- Which counting method you pick isn't graded. Using the same one
  consistently across the project is. An automated check confirms no
  other module rolls its own.
- Resolved threads get summarized because their facts have settled.
  The active thread gets preserved word-for-word because any detail
  might still matter. A guard stops you from accidentally summarizing
  the active thread.
- Use a structured summary prompt (outcome, then three to six facts,
  then resolution). A vague prompt produces a thin paraphrase that
  passes the token cap but loses every useful fact.
- The per-section token counts should sum to the assembled total. If
  they don't, something counted differently than the canonical path.

### A small worked example

Here's the structure of the compressor's per-segment dispatch. You'll
write the real version against the forty-eight-turn fixture in the next
exercise. The whole idea is visible right here: resolved segments go
through the model call, the active one gets joined straight from the
raw turns, and we raise if there's no active segment at all.

```python
def compress(transcript, *, model=None):
    summaries = {}
    active_text = ""
    active_id = ""
    for seg in transcript.segments:
        if seg.status == "resolved":
            summaries[seg.issue_id] = summarize_segment(seg, model=model)  # one model call
        else:
            active_text = "\n\n".join(t.render() for t in seg.turns)        # byte-exact
            active_id = seg.issue_id
    if not active_id:
        raise RuntimeError("Transcript has no active segment.")
    return Compressed(summaries=summaries, active_text=active_text, active_issue_id=active_id)
```

## 9. Exercise: Compress Resolved Segments with a Coherent Budget

Picking up from the last exercise: your pruner and your case-facts
extractor are in place. Now you build three pieces that work
together — one token counter everything measures with, a compressor
that summarizes the finished parts of a case but keeps the live part
exactly as-is, and a `budget.json` file that ties the numbers
together honestly.

Two ideas drive this. First, one counter, used everywhere: the
compressor's "stay under 500 tokens" cap only means something if the
same counter measures both the cap and the result. Second, an
asymmetry: threads that are already *resolved* can be summarized, but
the *active* thread cannot, because any turn-by-turn detail might
still matter to the answer.

The part that trips people up is the urge to summarize the active
segment too, "for consistency." Good instinct in normal code — wrong
here. The whole point is the asymmetry: resolved goes through the
model, active is preserved byte-for-byte. A guard in
`summarize_segment` enforces it, and a test checks the active text was
never touched.

### What you'll build

- `count(text)` and `methodology()` in `retail_context/tokens.py`.
- The compression prompt at
  `retail_context/prompts/compression_prompt.md`.
- `summarize_segment(...)` and `compress(...)` in
  `retail_context/compressor.py`.
- The `budget` dict in `retail_context/run.py:_build`.

### Requirements

- `tokens.count(text)` returns an `int`. When `ANTHROPIC_API_KEY` is
  set, it uses the SDK's `messages.count_tokens` endpoint. Otherwise
  it falls back to `len(text) / _CHARS_PER_TOKEN`, with a
  `max(1, ...)` guard so non-empty strings never report 0.
- `tokens.methodology()` returns a string naming the path actually in
  use — the same string that lands in `budget.json`.
- `prompts/compression_prompt.md` carries the 3-part structure
  (outcome -> 3-6 facts -> resolution), the rules for copying values
  verbatim, and the 500-token cap.
- `summarize_segment` refuses any segment whose status is not
  `"resolved"` (raise `ValueError` naming the issue_id and status). On
  a resolved segment it loads the prompt, builds the user message with
  `issue_id` and turn range, calls
  `complete_with_system(system, user, model=model, max_tokens=1024)`,
  and returns a `Summary` with the issue_id, text, and token counts.
- `compress` runs the dispatch: resolved -> summarize, active ->
  byte-exact via `"\n\n".join(t.render() for t in seg.turns)`; raises
  if there is no active segment. Returns a `Compressed` with the
  summaries dict, the active text, and the active issue_id.
- The `budget` dict in `run.py:_build` has six keys:
  `token_counter_methodology` (from `tokens.methodology()`),
  `baseline_tokens`, `assembled_tokens` (the sum of the per-section
  values), `reduction_pct` (rounded to 2 decimals, guarded against a
  zero baseline), `per_section_tokens` (from
  `assembled.section_tokens()`), and `compression_api` (per-issue
  input/output tokens). Write it with
  `json.dumps(budget, indent=2)` to `run_dir / "budget.json"`.

### Where things live

- Starter code: `03-compress-with-budget/starter/`
- Provided helpers: `complete_with_system` in
  `retail_context/client.py`; `Segment` / `Transcript` in
  `retail_context/transcript.py`; `Summary` / `Compressed` and
  `_load_prompt` in `retail_context/compressor.py`
- Verify against: `tests/test_tokens.py`, `tests/test_compressor.py`,
  `tests/test_antipatterns.py`

**Task checklist** — Work through these in order. Each names the goal, not the keystrokes.

- [ ] Open starter/retail_context/tokens.py and fill in count (SDK path when ANTHROPIC_API_KEY is set, heuristic fallback otherwise) and methodology (a string naming whichever path is active).
- [ ] Write starter/retail_context/prompts/compression_prompt.md — the 3-part prompt with verbatim-copy rules and the 500-token cap.
- [ ] Implement summarize_segment in compressor.py with the resolved-only guard, the prompt load, the user-message build, and the complete_with_system call.
- [ ] Implement compress with the per-segment dispatch (resolved -> summarize, active -> byte-exact via "\n\n".join(t.render() for t in seg.turns)) and the no-active-segment guard.
- [ ] Open run.py:_build and replace the budget TODO with the six-key dict; write json.dumps(budget, indent=2) to run_dir / "budget.json".

*On completion:* Nice work — your counter, compressor, and budget now hold together.
Verify with `pytest tests/test_tokens.py tests/test_compressor.py tests/test_case_facts.py tests/test_pruner.py tests/test_transcript.py tests/test_antipatterns.py -v` (25 tests).

> 🖥️ *Workspace opens at* `/workspace/Engineer a Long-Conversation Context Strategy for a Retail Support Copilot/03-compress-with-budget`

### Verify

Unit tests first (no API key needed):

```bash
pytest tests/test_tokens.py tests/test_compressor.py tests/test_case_facts.py tests/test_pruner.py tests/test_transcript.py tests/test_antipatterns.py -v
```

All 25 should pass. We leave out `tests/test_assemble.py` on purpose —
`assemble.py` is the next exercise and is still a stub, so it would
fail with `NotImplementedError`.

Live compression smoke-test (about $0.03 on Haiku 4.5):

```bash
ANTHROPIC_API_KEY=sk-ant-... python3 -c "
from retail_context import compressor, transcript, tokens
t = transcript.load('data/transcript_48turns.json')
c = compressor.compress(t)
for issue, s in c.summaries.items():
    print(f'== {issue} ({s.input_tokens} in, {s.output_tokens} out, {tokens.count(s.text)} t) ==')
    print(s.text[:400])
    print()
print(f'active segment: {tokens.count(c.active_text)} tokens, issue={c.active_issue_id}')
print(f'methodology: {tokens.methodology()}')
"
```

> **On the Udacity (Vocareum) key?** Use your `voc-` key and also export `ANTHROPIC_BASE_URL="https://claude.vocareum.com"` in the same shell (or prepend it to the command). The code reads it automatically — no edits. Without it, a `voc-` key 401s. See Lesson 1 → "Accessing and Using the Claude API Vocareum Key."

Each resolved summary should follow the 3-part structure and stay
under 500 tokens. The active segment is the raw turn renderings joined
byte-for-byte.

### Troubleshooting

- **The "only tokens.py measures" test fails on `compressor.py`.** You
  called `client.messages.count_tokens(...)` directly in the
  compressor. Route all measurement through `tokens.count` instead.
- **The active-byte-exact test fails after a `--build` run.** The
  compressor changed the active text — usually a stray `.strip()` or
  `.replace()`. It must stay byte-identical to
  `"\n\n".join(t.render() for t in seg.turns)`.
- **`summarize_segment` raises with "no active segment" on a resolved
  segment.** You copied the `compress`-level guard into
  `summarize_segment`. The per-segment guard is
  `if segment.status != "resolved"`; the no-active guard belongs in
  `compress`, after the loop.

### Going further (optional)

- Run the compression with Sonnet 4.6
  (python -m retail_context.run --build --model claude-sonnet-4-6)
  and compare summary quality and cost. The structured prompt should
  narrow the gap more than you expect.

## 10. Solution: Compress Resolved Segments with a Coherent Budget

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

So far, we've built a Pruner and a case facts block. Now we deal with the rest of the transcript. We can safely shrink the parts of the conversation that are resolved, and the part that is still being worked on, we keep them word for word. In this exercise, we add four pieces, a token counter, a compression prompt, a compressor, and a budget file that shows the savings due to this compression, and one rule ties these together. Every token count in the whole project flows through one function.

Let's build it now. The first one is the token counter. Has two paths behind one simple function. With an API Key, we ask the model itself, how many tokens a string is. Otherwise, we fall back to a rough estimate, and that is the total number of characters divided by 3.8.

The exact method isn't graded. What matters is that everything counts the tokens from here. Let's fill in these functions. This methodology function just returns which path is active. As a line of text, we save into the budget file.

A reviewer knows how the numbers were measured, and let's look at the count function. This follows the same branch. There's a floor of one, so a non empty string never reports zero, and we have a small cache, so we never count the same string twice. That's everything with this token counter. Let's switch to the compression prompt.

Here we want to keep this prompt in its own file. A reviewer can check our intent, not just the output. A lazy prompt like summarize this gives thin summaries that slip under the limit, but lose facts. We will spell out the shape. Let me add it here.

This prompt asks for three parts. An outcome sentence, 3-6 key fact bullets and the resolution. We then have the rules and the key rule is to keep all the numbers and ID exactly the same. The model can't turn 48.99 into about $50 and drop a fact for a later question. The output is the block only, so no preamble or code fences.

This is done. Let's continue to our third task in compressor.py. Here we have the summarized segment function, which shrinks one resolved part of the conversation with a single cell. But the first thing it does is it needs to refuse to run on wrong input. Let's add this.

This guard here is the heart of this exercise. If a part isn't marked result, there will be a race. The active thread must never be summarized. A paraphrase might drop the line where the customer gave their new cards last four digits. After this guard, we load the system, we load the prompt, and we name the issue and the turn range, and we make one call, and we return a small summary.

Let's look at the second function now, the compress. This works every part of the transcript and decides what to do with each. Let's add this. Here the resolved parts go through the summarizer. The active part we do not send to the model at all.

We just join the raw turns as they are. That's the whole idea. Shrink what's safe to shrink and keep what isn't word for word. If there's no active part at all, then we raise. A broken transcript fails loudly.

The last piece is the budget file that we need to reference in run.py. Let me open it and scroll to the built function. The per section counts and the total are already worked out here. We need to build the budget and write it as a JS1. Two things to notice here.

The reduction percentage is calculated from the numbers never typed in by hand, so it can't go still, and the per section to counts have to add up to the total. That's the visible proof that every number came from R1 counter. We have now completed all the tasks and let's test this. I'm going to open the terminal and run the tests. We have 25 tests across all the files and they have passed with two of them skipped.

The compressor tests check the two data shapes, and the one that matters the most, the summarizer refuses to summarize the active segment. We also have the token tests alongside here, checking the token counter against various inputs. The anti pattern audit here makes sure nothing is outside our token counter. This keeps that one counter rule honest. The two skips over here, They only run once the real build exists on the disk, and that is our next exercise.

Otherwise, the Pruner case facts and transcript tests are all carried over, and it's still green. Let's summarize what we have done so far. We built one token counter that every number flows through, a compression prompt, a compressor that shrinks what's resolved and protects what's active word for word, and a budget that tells the whole story in one file. The next one is the caption, where we wire this compressor and the case facts block into one position aware context.

</details>

### Key Takeaways

* One canonical token counter. Every measurement in the project routes through it, and the methodology line records which path it took.
* The compression prompt is structured — outcome, three to six facts, resolution — with verbatim preservation of IDs, amounts, and status tokens. That structure is what separates a real summary from a thin paraphrase.
* Resolved segments get compressed; the active segment is preserved byte-for-byte. The summarizer refuses to touch the active segment.
* `budget.json` tells the whole story in one readable artifact, and the per-section counts sum to the assembled total — proof the counter was honored everywhere.

### Step-by-Step Solution

**Step 1. The canonical counter.** Two paths, one interface. The
Claude endpoint is used when available; a simple length-based
estimate is the fallback. The methodology string names whichever
path is active, so a reviewer reading `budget.json` knows how the
numbers were measured.

```python
def methodology() -> str:
    if os.environ.get("ANTHROPIC_API_KEY"):
        return "Claude messages.count_tokens endpoint (model-authoritative)"
    return f"len(text) / {_CHARS_PER_TOKEN} heuristic (no API key available)"

@lru_cache(maxsize=4096)
def count(text: str) -> int:
    if not text:
        return 0
    if os.environ.get("ANTHROPIC_API_KEY"):
        resp = get_client().messages.count_tokens(
            model=get_model(),
            messages=[{"role": "user", "content": text}],
        )
        return int(resp.input_tokens)
    return max(1, int(len(text) / _CHARS_PER_TOKEN))
```

**Step 2. The structured prompt.** Three beats — outcome, three to
six facts, resolution. The preservation rules name identifiers,
amounts, and status tokens directly. The "no preamble, no code
fences" line is verbatim so the prompt rejects output that would
otherwise pass the cap just by reading well.

```markdown
You are condensing a resolved customer-support conversation segment into a tight
factual summary that will be placed in the *middle* of a longer context window. ...

# Required structure

Produce a Markdown block with exactly this format:

    **Outcome.** <one sentence stating what was resolved, in past tense>

    **Key facts.**
    - <bullet 1 — a specific, decision-relevant fact>
    - <bullet 2>
    - ...

    **Resolution.** <one sentence stating the final state at segment close>

Rules:
- "Outcome" sentence is past tense and concrete.
- "Key facts" list must be 3-6 bullets. Each bullet is a specific fact...
- Preserve every numeric value, ID, and status code verbatim from the source.
- Total length: ≤ 500 tokens. Aim for ~300 tokens.
- Output ONLY the Markdown block above. No preamble, no postscript, no code fences.
```

**Step 3. The per-segment summarizer.** The resolved-only guard is
the first thing. The user message names the issue_id and turn range
so the model knows where the segment sits in the transcript. One
model call; return a `Summary` with token counts so the budget can
audit the spend.

```python
def summarize_segment(segment: Segment, *, model: str | None = None) -> Summary:
    if segment.status != "resolved":
        raise ValueError(
            f"Refusing to summarize segment {segment.issue_id!r} with status {segment.status!r}."
            " Only resolved segments are compressed; the active segment is preserved verbatim."
        )
    system = _load_prompt()
    user = (
        f"Source segment — issue_id `{segment.issue_id}`, turns "
        f"{segment.turn_range[0]}-{segment.turn_range[1]}:\n\n{segment.text}"
    )
    text, in_tok, out_tok = complete_with_system(system, user, model=model, max_tokens=1024)
    return Summary(issue_id=segment.issue_id, text=text, input_tokens=in_tok, output_tokens=out_tok)
```

**Step 4. The orchestrator.** Dispatch per segment. Resolved goes
through the model call; active is joined byte-for-byte from the raw
rendered turns. The no-active guard at the bottom protects the
assembler from a malformed transcript.

```python
def compress(transcript: Transcript, *, model: str | None = None) -> Compressed:
    summaries: dict[str, Summary] = {}
    active_text = ""
    active_id = ""
    for seg in transcript.segments:
        if seg.status == "resolved":
            summaries[seg.issue_id] = summarize_segment(seg, model=model)
        else:
            # Byte-exact preservation — exactly the raw rendered turns.
            active_text = "\n\n".join(t.render() for t in seg.turns)
            active_id = seg.issue_id
    if not active_id:
        raise RuntimeError("Transcript has no active segment.")
    return Compressed(summaries=summaries, active_text=active_text, active_issue_id=active_id)
```

**Step 5. The coherent budget.** Six keys, written as indented JSON
so a reviewer can read it. The `per_section_tokens` values sum to
`assembled_tokens` — the visible test that the canonical counter was
honored across the whole pipeline.

```python
section_tokens = assembled.section_tokens()
total = assembled.total_tokens()
budget = {
    "token_counter_methodology": tokens.methodology(),
    "baseline_tokens": baseline,
    "assembled_tokens": total,
    "reduction_pct": round((1 - total / baseline) * 100, 2) if baseline else 0,
    "per_section_tokens": section_tokens,
    "compression_api": {
        issue_id: {"input_tokens": s.input_tokens, "output_tokens": s.output_tokens}
        for issue_id, s in compressed.summaries.items()
    },
}
(run_dir / "budget.json").write_text(json.dumps(budget, indent=2))
```

Compare your work to the full solution in
`03-compress-with-budget/solution/retail_context/` in the
project workspace — `tokens.py`, `compressor.py`,
`prompts/compression_prompt.md`, and the budget block in
`run.py:_build`.

> 🖥️ *Workspace opens at* `/workspace/Engineer a Long-Conversation Context Strategy for a Retail Support Copilot/03-compress-with-budget`

### Common Mistakes to Avoid (Optional)

- **Calling the token-count endpoint directly from `compressor.py`
  instead of routing through `tokens.count`.** It looks like a small
  optimization, but it breaks coherence the moment someone needs to
  change the method, and it produces per-section numbers in
  `budget.json` that no longer add up.
- **Summarizing the active segment "for consistency."** The byte-exact
  check catches it, and the symptom is real: questions about the live
  payment-update issue start failing because the model's exact wording
  for the AVS mismatch and the new card's last-four got paraphrased away.
- **A one-line compression prompt like "summarize this
  conversation."** It produces grammatical-but-thin summaries —
  "the customer had a refund issue and it was resolved" — that pass the
  500-token cap and still fail the eval. The structured prompt is the
  defense.

## 11. Lost in the Middle and the Five-Layer Anatomy

### The five-layer context window

Every Claude request lives in a context window with five layers, top
to bottom. This project lives entirely on Layer 2, the conversation
history. That's the layer that grows every turn and needs a real
strategy when a session runs long.

```text
┌─────────────────────────────────────────────────────────┐
│ Layer 5  System prompt                                  │  set at session start
├─────────────────────────────────────────────────────────┤
│ Layer 4  Project boot file (CLAUDE.md)                  │  walked once at boot
├─────────────────────────────────────────────────────────┤
│ Layer 3  Memory / scratchpad files                     │  loaded on demand
├─────────────────────────────────────────────────────────┤
│ Layer 2  Conversation history   ← THIS PROJECT ──┐      │  appended each turn
│                                                  │      │  auto-compressed when full
├─────────────────────────────────────────────────────────┤
│ Layer 1  Current turn                                   │  the user's new message
└─────────────────────────────────────────────────────────┘
```

### Where each section goes

Because attention is strongest at the start and end and weakest in the
middle, we put the important things at the boundaries and the
compressible summaries in between. Case facts sit at the top, the
active issue sits at the bottom next to the new user turn, and the
resolved summaries sit in the middle where a little fuzziness is fine.

```text
┌─────────────────────────────────────────────────────────┐
│ # Case Facts                                            │  ← TOP BOUNDARY (high attention)
│   12 structured fields, ≤ 600 tokens                    │     The model's recall anchor
├─────────────────────────────────────────────────────────┤
│ # Resolved: Refund inquiry                              │
│   3-6 facts, ~300 tokens (compressed)                   │  ← MIDDLE (compressible zone)
│                                                         │
│ # Resolved: Subscription cancellation                   │
│   3-6 facts, ~300 tokens (compressed)                   │
├─────────────────────────────────────────────────────────┤
│ # Active issue: Payment-method update                   │  ← BOTTOM BOUNDARY (high attention)
│   raw turn-by-turn, byte-exact                          │     Adjacent to the new user turn
└─────────────────────────────────────────────────────────┘
       (above this, the next user turn arrives)
```

### Key takeaways

- The context window has five layers. This project works entirely on
  Layer 2, the conversation history, and `context.md` is that layer
  made real.
- Long-context attention is strongest at the start and end and weakest
  in the middle. Use that: put compressible content in the middle and
  reserve the boundaries for content where every detail matters.
- Section headers are how the structure becomes readable to the model.
  Exact, top-level headers like `# Case Facts`, `# Resolved: …`, and
  `# Active issue: …` give the model signposts to navigate by.
- We summarize resolved threads but preserve the active thread
  verbatim, so coherence on the live issue stays intact and the
  case-facts block backstops anything compression might drop.

### A small worked example

Here's the structure of the assembler. You'll write the real version in the
next exercise. The order is the whole lesson in code form: case facts
at the top, the resolved summaries in the middle, and the active issue,
byte-exact, at the bottom.

```python
RESOLVED_TITLES: dict[str, str] = {
    "refund": "# Resolved: Refund inquiry",
    "subscription": "# Resolved: Subscription cancellation",
}
ACTIVE_TITLES: dict[str, str] = {
    "payment_update": "# Active issue: Payment-method update",
}

def build(case_facts, compressed) -> AssembledContext:
    # Top boundary
    case_block = case_facts.to_markdown().rstrip() + "\n"
    # Middle (refund, then subscription)
    refund_block = f"{RESOLVED_TITLES['refund']}\n\n{compressed.summaries['refund'].text.strip()}\n"
    sub_block = f"{RESOLVED_TITLES['subscription']}\n\n{compressed.summaries['subscription'].text.strip()}\n"
    # Bottom boundary (byte-exact active)
    active_title = ACTIVE_TITLES.get(compressed.active_issue_id, f"# Active issue: {compressed.active_issue_id}")
    active_block = f"{active_title}\n\n{compressed.active_text}\n"

    markdown = case_block + "\n" + refund_block + "\n" + sub_block + "\n" + active_block
    return AssembledContext(markdown=markdown, ...)
```

## 12. Exercise: Assemble the Engineered Context and Locate It on the Anatomy

Picking up from the last exercise: your counter, your tiered
compressor, and your `budget.json` are all in place. This is the
capstone. You assemble the finished context with clear section
headers, then write a few README sections that place this work on the
context-window anatomy diagram and explain why the layout is shaped
the way it is. When you finish,
python -m retail_context.run --all runs end-to-end and the eval
proves the layout does real work.

The big idea: models tend to lose track of material buried in the
middle of a long context. So we park the compressible, lower-stakes
parts in the middle and keep the boundaries — top and bottom — for the
parts where exact wording matters. Clear level-1 headers
(`# Case Facts`, `# Resolved: ...`, `# Active issue: ...`) give the
model an obvious label for each region.

The part that trips people up is the active segment. Every Python
instinct says "normalize the whitespace, strip the trailing newline,
re-render the turns cleanly." Do not. The active body in
`compressed.active_text` is the contract — the automated check
compares against it exactly, and the eval depends on the model seeing
the live turns precisely as they appeared. Pass it through unchanged.

### What you'll build

- `RESOLVED_TITLES` and `ACTIVE_TITLES` in
  `retail_context/assemble.py`.
- The `build(case_facts, compressed) -> AssembledContext` body.
- Three README sections: the context-window anatomy diagram, a "Why
  this layout?" rationale, and a before/after token table sourced from
  `budget.json`.

### Requirements

- `RESOLVED_TITLES` and `ACTIVE_TITLES` hold the exact header text:
  `# Case Facts`, `# Resolved: Refund inquiry`,
  `# Resolved: Subscription cancellation`,
  `# Active issue: Payment-method update`. Level-1 headings only — an
  automated check matches these exact strings.
- `build(...)` returns an `AssembledContext` whose `markdown` runs top
  -> middle -> bottom: case facts -> resolved refund -> resolved
  subscription -> active. Sections do not interleave, and the active
  body is byte-identical to `compressed.active_text`.
- The `AssembledContext` carries `markdown`, `case_facts_block`,
  `resolved_blocks`, `active_block`, and
  `active_raw_text=compressed.active_text` (the check uses
  `active_raw_text` to confirm the assembled active body equals the
  raw turns).
- The README "Context-window anatomy" section has a five-layer diagram
  (system prompt -> CLAUDE.md -> memory -> conversation history ->
  current turn) and a paragraph placing this project's work on
  Layer 2. ASCII or Mermaid is fine.
- The README "Why this layout?" section is 3-5 sentences covering: the
  lost-in-the-middle effect, the resolved-vs-active fidelity tradeoff,
  and how this deviates from simply passing the complete history (only
  for resolved threads). Mentioning the "scratchpad" nickname for the
  case-facts block is a nice touch.
- The README before/after table comes straight from
  `runs/<id>/budget.json` (not written from memory) — per-section
  counts, assembled total, baseline, reduction percentage, with the
  methodology line above it.

### Where things live

- Starter code: `04-assemble-and-locate/starter/`
- Provided helpers: `AssembledContext.section_tokens()` /
  `total_tokens()` (already implemented), `case_facts.to_markdown()`
  from earlier, the `Compressed` result from the last exercise
- Verify against: `tests/test_assemble.py`,
  `tests/test_antipatterns.py`, and
  python -m retail_context.run --all

**Task checklist** — Work through these in order. Each names the goal, not the keystrokes.

- [ ] Open starter/retail_context/assemble.py and define RESOLVED_TITLES and ACTIVE_TITLES with the exact header strings.
- [ ] Implement build(case_facts, compressed) — top: case-facts block; middle: refund then subscription resolved blocks; bottom: active block with the byte-exact body; final markdown = top + blank + refund + blank + subscription + blank + active.
- [ ] Construct and return an AssembledContext with all five fields, including active_raw_text=compressed.active_text.
- [ ] Replace the Context-window anatomy TODO in the README with the five-layer diagram and the Layer-2 location paragraph.
- [ ] Replace the Why this layout? TODO with 3-5 sentences on lost-in-the-middle, the resolved-vs-active tradeoff, and the pass-complete-history baseline.
- [ ] Run python -m retail_context.run --all once to create a runs/<id>/ directory, then replace the Before / after token budget TODO with the methodology line and a Markdown table sourced from the resulting budget.json.

*On completion:* You did it — the engineered context now builds end-to-end. Run
`pytest tests/ -v` then python -m retail_context.run --all to
confirm all 30 tests pass and the eval shows the layout doing real
work.

> 🖥️ *Workspace opens at* `/workspace/Engineer a Long-Conversation Context Strategy for a Retail Support Copilot/04-assemble-and-locate`

### Verify

```bash
pytest tests/ -v
ANTHROPIC_API_KEY=sk-ant-... python -m retail_context.run --all
```

> **On the Udacity (Vocareum) key?** Use your `voc-` key and also export
> `ANTHROPIC_BASE_URL="https://claude.vocareum.com"` in the same shell (or
> prepend it to the command). The code reads it automatically — no edits.
> Without it, a `voc-` key 401s. See Lesson 1 → "Accessing and Using the
> Claude API Vocareum Key."

All 30 tests must pass. The `--all` run writes five artifacts to
`runs/<id>/`. Afterward, re-run `pytest tests/` — two checks that were
skipped now run against `runs/<id>/` and should pass, confirming the
active body in `context.md` is byte-identical to the raw turns and the
per-section budget counts add up.

What you should see in `runs/<id>/`:

- `context.md` — case-facts block at the top, two resolved summaries
  in the middle, the active payment-update segment verbatim at the
  bottom.
- `budget.json` — per-section counts plus assembled total, baseline,
  reduction percentage, and the methodology line. Per-section values
  sum to the assembled total.
- `case_facts_call.json` — the extraction audit log.
- `eval.jsonl` — at least 5 of 6 questions PASS.
- `eval_control.jsonl` — Q6 FAIL (Q1 is also case-facts-only and
  expected to fail, though a capable model may still answer it from
  context). Q6 is the reliable signal: its `in_progress` status token is
  only recoverable from the case-facts block, so removing the block
  makes that question fail.

### Troubleshooting

- **The "canonical order" test fails.** Your `build()` produced
  case-facts -> subscription -> refund -> active. The order is part of
  the contract — iterate `("refund", "subscription")` explicitly
  instead of `compressed.summaries.keys()`.
- **The active-byte-exact test fails after `--all`.** Your `build()`
  is stripping or normalizing `compressed.active_text`. The active
  block body must be that text unchanged — no `.strip()`, no
  `.replace()`, no re-rendering.
- **`eval_control.jsonl` shows Q6 PASS (it should fail).** The
  case-facts stripper did not actually remove the structured token,
  usually because your `# Case Facts` header is not exact. The
  stripper matches on that exact header.

### Going further (optional)

- Build a "lost in the middle" variant: a second assembler that puts
  the case-facts block in the *middle* instead of the top, then re-run
  the eval. If Q1 and Q6 degrade, you have shown the position effect on
  your own pipeline.

## 13. Solution: Assemble the Engineered Context and Locate It on the Anatomy

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

We've built the Pruna, the case facts block, and the compressor. This is the capstone. We take all three and assemble them into one context in the right order. Case facts at the top, the result summaries in the middle, and the active issue word for word at the bottom. The order is the whole point, and we'll see why as we build it.

It's all in the assembled.py. Let's start. First, the header contract. These are the exact titles that sit above each section. The model reads them as boundaries, and an audit checks them character for character.

They are part of the contract. Let's add them. Here we have two resolved entities, refund and subscription, and one active title for the payment update. Notice the single hash, a Level 1 heading. Two hashes would still render, but the model reads a weaker boundary, and the audit fails, single-hash exact text.

The next task is the build function. It takes the case facts and the compressed parts and returns one assembled context. We fill it top to bottom. The same order, the model reads. First, the top, the case facts block.

Let's add it. Render the case facts and the end with exactly one line. The spacing between sections stays clean. This is the structured anchor at the top, where attention is the strongest. Next, the middle, the resolved summaries.

Let's add the loop. Here we go in a fixed order: the refund, and then subscription. The order isn't cosmetic, and audit checks it. The refund was opened first. Inside, we make sure each summary exists or raise a clear error.

Then wrap its title, and then at the bottom. Want the active issues. Here we look up the active title with a fallback if there isn't one. Then the body is the active text, unchanged, no strip, no re-render. If you clean it up here, you are quietly breaking the contract.

Finally, we stitch all these parts together. Read the string from top to bottom, and you will see that this is the layout, has got the case facts, then refund, then subscription, and the active with blank lines in between. The last field here, active raw text, is the handle; the byte-exact test reads to confirm the active body matches the raw turns. The code is now done. Before we write anything up, let's test this entire pipeline ones.

The build has now succeeded, and it has created a new run folder with the assembled context.md, the budget.json, and the call log. Now we have real artifacts to check against. Now let me run the tests. All 30 tests have passed, and nothing skipped. Two of these were skipped a moment ago because they need a real run on the disk.

Now that the run exists, they read the real files and pass, and the assembler tests are the new ones. They check the sections come in the right order. The active text is kept byte for byte, and the result and the active parts never mix. One last part we have is a short write-up in the README file. A reviewer can place this work on the context window map.

Let me open the README file. Here we have to add the context window anatomy, five layers and one line pinning this project to layer 2, the conversation history. That pointer lets a reviewer read a box and find the matching part of the context we built. Next, we have to add why this layout. Let me add it.

This names the three reasons lost in the middle, the result versus active trade-off, and the baseline we step away from only for resolved threads. Last, the budget table. This is one line on how we count. These numbers are measured, not typed in. Re-running the pipeline reproduces them.

If you ran the full pipeline with all, you also got the evaluation files. If you open the control eval, it re-asks two questions, against a context which the cases block, stripped out, and you will notice that the Question 6 fails. Failure is the whole point. The structured status token lived only in the case facts block, strip the block and the model can't recover it. That's the proof, the block is load-bearing.

Let's review what we have done so far. This one string is the lesson. Structured facts at the top, compressible summaries in the middle, and the live issue bite for bite at the bottom. That's the layout, built against the lost in the middle effect, and it maps into straight the layer 2 of the context window anatomy. That's this module.

You now hold a complete auditable context strategy for a long support conversation. Nice work.

</details>

### Key Takeaways

* The assembled `context.md` is the lesson in literal form: case facts at the top, resolved summaries in the middle, the live active issue at the bottom.
* Section headers are exact-text, level-1 (`#`) strings the model reads and an automated check verifies.
* The active block's body is `compressed.active_text` unchanged — no strip, no normalize — so the model sees the live turns exactly as they appeared.
* The README ties it together three ways: the anatomy diagram, a "why this layout" rationale, and a measured before/after token table. Running everything makes Q6 FAIL — and Q1, also case-facts-only, is expected to as well — which proves the case-facts block carries a fact nothing else does.

### Step-by-Step Solution

**Step 1. The header contract.** Two dicts of exact-text,
level-1 heading strings. These are part of what the model sees, and
an automated check verifies them.

```python
RESOLVED_TITLES: dict[str, str] = {
    "refund": "# Resolved: Refund inquiry",
    "subscription": "# Resolved: Subscription cancellation",
}
ACTIVE_TITLES: dict[str, str] = {
    "payment_update": "# Active issue: Payment-method update",
}
```

**Step 2. The top boundary.** Render the case-facts block, then
tidy the trailing newline so the assembled Markdown stays
consistent.

```python
case_block = case_facts.to_markdown().rstrip() + "\n"
```

**Step 3. The middle, in declaration order.** Iterate
`("refund", "subscription")` — order matters because the section
sequence is checked. Strip each summary's text so the spacing
around blocks is consistent, then render as title, blank line, body.

```python
resolved_blocks: dict[str, str] = {}
for issue_id in ("refund", "subscription"):
    if issue_id not in compressed.summaries:
        raise KeyError(f"compressed summaries missing required issue {issue_id!r}")
    title = RESOLVED_TITLES[issue_id]
    body = compressed.summaries[issue_id].text.strip()
    resolved_blocks[issue_id] = f"{title}\n\n{body}\n"
```

**Step 4. The bottom boundary — byte-exact.** Look up the active
title; if we don't have a canonical one for this issue, build a
`# Active issue: …` on the fly. The body is `compressed.active_text`
*unchanged* — no strip, no replace, no re-render. That's the whole
point: the model sees the live turn-by-turn exactly as it appeared.

```python
active_title = ACTIVE_TITLES.get(
    compressed.active_issue_id,
    f"# Active issue: {compressed.active_issue_id}",
)
active_block = f"{active_title}\n\n{compressed.active_text}\n"
```

**Step 5. The final concatenation.** Sections joined with blank
lines between them. `AssembledContext` carries
`active_raw_text=compressed.active_text` — the field a test reads
back to confirm the assembled active body still equals the raw turns.

```python
markdown = (
    case_block
    + "\n"
    + resolved_blocks["refund"]
    + "\n"
    + resolved_blocks["subscription"]
    + "\n"
    + active_block
)

return AssembledContext(
    markdown=markdown,
    case_facts_block=case_block,
    resolved_blocks=resolved_blocks,
    active_block=active_block,
    active_raw_text=compressed.active_text,
)
```

**Step 6. The README writeup.** Three sections turn the diagram
into something measurable.

*Context-window anatomy.* The five-layer diagram plus a sentence
locating this project on Layer 2. The pointer line does the real
work: it says the `# Case Facts` block at the top of
`runs/<id>/context.md` is the structured anchor inside Layer 2 that
survives compression.

*Why this layout?* The three reasons from the demo — the lost-in-the-
middle effect, the resolved-vs-active fidelity tradeoff, and the
pass-the-whole-history baseline this project deliberately departs
from. (The case-facts block is sometimes called a "scratchpad.")

*Before / after token budget.* A methodology line on top and a
Markdown table below, sourced from `budget.json`. The numbers are
*measured*, not narrated — re-run the pipeline and you regenerate the
same table, give or take a little drift depending on which counter
path was used.

A reviewer reads the three sections, opens `runs/<id>/context.md` and
`runs/<id>/budget.json`, and sees the same story told three ways.
That's what "locate this work on the anatomy" means in practice.

Compare your work to the full solution in
`04-assemble-and-locate/solution/retail_context/assemble.py`
and the matching README sections in
`04-assemble-and-locate/solution/README.md`. The artifacts
produced by python -m retail_context.run --all land in `runs/<id>/`.

> 🖥️ *Workspace opens at* `/workspace/Engineer a Long-Conversation Context Strategy for a Retail Support Copilot/04-assemble-and-locate`

### How the Solution Pays Off

You just produced an artifact, `runs/<id>/context.md`, whose
top-to-bottom shape is the lesson in literal form. Case facts at the
top sit at the high-attention boundary the model reads every turn.
Resolved summaries in the middle occupy the compressible zone where
the lost-in-the-middle effect makes condensing safe. The live
payment-update segment at the bottom — byte-identical to the raw
turns — sits at the second high-attention boundary, right next to
where the next user turn arrives.

Run python -m retail_context.run --all and `eval_control.jsonl`
shows Q6 FAIL (Q1 is expected to fail too, but a capable model may still
recover it). That's the payoff, made empirical. The `in_progress` status
token for the payment-update issue lives *only* in the case-facts
block. Strip that block and the model has no way to
recover the token — it was never in the resolved summaries, and the
customer described the situation in prose, never using the snake_case
word. The persistent block is doing real work, and your README
writeup is what a reviewer reads to understand why: diagram,
rationale, and measured numbers all pointing at the same `context.md`.

You finish holding a complete context-engineering harness for a
long-conversation customer-support copilot, with auditable artifacts a
design-review meeting or compliance reviewer would expect.

### Common Mistakes to Avoid (Optional)

- **Re-rendering the active segment "to clean up whitespace."** It
  looks harmless, but it breaks the byte-exact contract and quietly
  degrades the live-issue answers, because the model sees slightly
  different text than the transcript held. The active body is
  `compressed.active_text` unchanged.
- **Using `## Section` headers instead of `# Section`.** The level-2
  form still parses, but it gives the model a weaker anchor. The
  contract calls for level-1, and the automated check catches the
  mismatch.
- **Putting the case-facts block at the bottom "for relevance."**
  That confuses recency with boundary attention. Both are real, but
  this layout targets the boundary effect. The section-order check
  catches the swap, and the eval answers shift because the model is
  reading the anchor from a different region.

## 14. Context Engineering Foundations Review

In this lesson, we learned how to:

* Trim a verbose tool response down to exactly the fields the decision needs, with a reason for each kept field and a trimmer that never calls the model
* Pull case facts into a persistent structured block that survives compression, with a strict schema that fails loudly instead of guessing
* Build an honest token counter and use it to compress resolved conversation segments under a budget, while keeping the active segment word for word
* Assemble the context with the important facts at the top and bottom edges, where the model pays the most attention, and explain why that layout works

You now have a pattern you can carry into any future project where the conversation gets too long to just send the whole history every time. The four pieces hold together: the trimmer keeps noise out of the context, the case-facts block is the durable scratchpad, the compressor knows what to summarize and what to preserve exactly, and the assembler puts each piece where the model can use it. Check your understanding with the four questions below.

### ✅ Checkpoint Q3 (choose one)

You are reviewing a teammate's implementation of `prune_lookup_order(raw)`. It looks like this:

```python
def prune_lookup_order(raw: dict) -> dict:
    KEPT = ("order_id", "order_date", "order_total_usd",
            "fulfillment_status", "return_eligible_until")
    return {k: raw.get(k) for k in KEPT}
```

The kept set is the right 5 fields. The output dict preserves the declaration order. Which of the following statements is most accurate about this implementation?

- **A.** Correct as written — the kept set, output order, and field-lookup approach are all fine.
- **B.** Incorrect — the `raw.get(k)` lookup will silently fill missing keys with `None`, restoring exactly the silent-failure mode the strict guard is meant to prevent.
- **C.** Incorrect — the pruner should raise `PrunerMissingFieldError` only when *all* 5 fields are missing; missing one or two is recoverable.
- **D.** Incorrect — `KEPT` should be defined at module scope so it can be inspected from outside; defining it inside the function hides the contract.

### ✅ Checkpoint Q4 (choose one)

Two teams ship the same context-engineering harness against the same 48-turn Pantry Plus transcript. Their `--all` runs differ only in one detail of `case_facts.extract()`:

**Team A:** validates that every required field is present in the parsed dict, non-`None`, and non-empty. Raises `CaseFactExtractionError` listing the missing names if not.

**Team B:** constructs `CaseFacts(**raw)` directly, trusting the prompt to keep the model in line. No validation step.

Both runs pass `pytest tests/test_case_facts.py` (it does not exercise the live extraction path). Both `runs/<id>/context.md` files look fine to a casual reader. The eval results differ:

- Team A: `eval.jsonl` shows 6/6; `eval_control.jsonl` Q6 = FAIL (expected).
- Team B: `eval.jsonl` shows 4/6 (Q1 and Q6 both fail); `eval_control.jsonl` Q6 = FAIL.

What is the most likely explanation?

- **A.** Team B's prompt template is weaker than Team A's, and the model returned incomplete responses that Team B's missing validation step accepted.
- **B.** Team B has a different `assemble.py` ordering that pushes the case-facts block into the middle, where attention degrades Q1 and Q6.
- **C.** Team B's compressor is over-summarizing resolved segments, dropping the facts the eval expects.
- **D.** Team B is running on a less-capable model and the case-facts answers are degraded across the board.

### ✅ Checkpoint Q5 (choose one)

You inherit a `compressor.py` from a prior team. It looks like this:

```python
def compress(transcript, *, model=None):
    summaries = {}
    for seg in transcript.segments:
        summaries[seg.issue_id] = summarize_segment(seg, model=model)
    # All segments now compressed — return the summaries dict and the
    # full active text reconstructed from the summary of the active segment.
    active_id = next(s.issue_id for s in transcript.segments if s.status == "active")
    return Compressed(
        summaries=summaries,
        active_text=summaries[active_id].text,
        active_issue_id=active_id,
    )
```

The unit tests pass (the team wrote them around this implementation). The eval shows Q1, Q2, Q5, Q6 all PASS, but Q3 and Q4 consistently FAIL. What is going on?

- **A.** The eval questions for Q3 and Q4 are mis-keyed against the wrong segment; the implementation is fine.
- **B.** `summarize_segment` is being called on the active segment, paraphrasing exactly the word-for-word content Q3 and Q4 need; the resolved-only guard is missing.
- **C.** The active segment's `issue_id` is being misidentified, so the summary is keyed under the wrong issue.
- **D.** The token counter is over-counting the active segment, causing the summary to be truncated.

### ✅ Checkpoint Q6 (choose one)

A teammate proposes restructuring the assembler so the assembled `context.md` places sections in this order:

```
# Resolved: Refund inquiry
# Resolved: Subscription cancellation
# Case Facts
# Active issue: Payment-method update
```

Their argument: "Case facts are *summary* content — they belong next to the active issue, against the new user turn, so the model has the summary right where it's making decisions. Resolved threads go up top because they're chronologically first."

What is most accurate about this proposal?

- **A.** The proposal is correct — case facts are summary content and should sit next to the active issue. Moving them to position 3 strengthens recall on Q1 and Q6.
- **B.** The proposal moves the case-facts block from the top edge into the middle, the weakest-attention region, which degrades the very questions (Q1, Q6) the block exists to answer.
- **C.** The proposal is equivalent to the current layout — section order is just a convention, not something the model's attention actually depends on.
- **D.** The proposal helps Q3 and Q4 (active word-for-word questions) at the cost of Q1 and Q6 (case-facts questions); the tradeoff is acceptable because Q3/Q4 fail more often in production.

---

## Exercise & Reflection Review

*Study notes written for this kit. They explain the exercises step by step, give the reasoning behind each design choice, list the pitfalls, and offer **derived** answers to the reflection prompts (the course gives no official answers for reflections).*

This lesson is a **cumulative 4-exercise project** (prune → case facts → compress → assemble). By the end, `python -m retail_context.run --all` writes 5 artifacts and **30 tests** pass. It is **System 2 of the final project**.

### The big idea

> **Send less, but lose nothing that matters.** Prune in code, pin the facts you can't afford to lose, compress only what is settled, and place each piece where the model's attention is strongest.

The four exercises use **four different tools on purpose**:

| Exercise | Technique | Uses the model? | Why |
|---|---|---|---|
| 1. Prune | Deterministic field selection | ❌ never | The kept set is a fixed design decision. Code is free, instant, and identical on every run |
| 2. Case facts | One extraction call plus deterministic rendering | ✅ once | The transcript is natural language, so a regex would be brittle. Rendering stays deterministic |
| 3. Compress | One summary call per *resolved* segment | ✅ per resolved segment | Settled facts can be condensed. Live detail can't |
| 4. Assemble | Deterministic concatenation | ❌ | Layout is a design contract |

**The input:** a 48-turn transcript for one Pantry Plus account with three threads: **refund (resolved)**, **subscription cancellation (resolved)**, and **payment-method update (active)**.

---

### Exercise 1: Trim the verbose `lookup_order` response (`pruner.py`)

**Keep 5 of 57 fields, each with a decision-specific reason**

| Field | Why it earns its place (the refund/return decision it supports) |
|---|---|
| `order_id` | Identity. It ties the order to the customer and CRM |
| `order_date` | Anchors the return-window math |
| `order_total_usd` | Caps the refund. You can't refund more than was paid |
| `fulfillment_status` | Refund vs. cancel: `delivered` goes through returns, `in_transit` through cancel |
| `return_eligible_until` | The deadline compared against today. *The hardest-working field of all 57* |

**Implementation contract**

- `KEPT_FIELDS` is a **tuple** at module level, which fixes the decision at load time.
- Collect `missing`, then raise `PrunerMissingFieldError(KeyError)` naming the missing fields, then return `{f: raw[f] for f in KEPT_FIELDS}`. The output follows **KEPT_FIELDS order**, not the order of `raw`.
- **No `anthropic` import.** An automated test checks this.

**Why not `raw.get(f)`?** It silently turns a hole in the data into `None`, and the agent then compares `None` against today's date (Checkpoint Q3). **Fail loudly.**

**Derived answer — Reflection R1 (a useful new field appears).** Ask one question: **does this field support *this* decision (refund or cancel)?** If not, it stays out. Every extra field costs tokens on every call and gives the model something to latch onto by mistake. Other consumers can use their own pruner. If a field *is* added, its "why" line must name the decision it supports. A field you can't write a specific "why" line for doesn't belong.

**Verify:** 5 tests, offline.

---

### Exercise 2: Extract case facts into a persistent block (`case_facts.py`)

**Why a persistent block?** Compression throws narrative away. Exact tokens like `in_progress`, `AVS_MISMATCH`, and `cancelled_with_prorated_refund` get smoothed out in summaries. Pull them into a **structured block above the compressible zone** and they survive every turn. The course nicknames this block the "scratchpad".

**The 12 fields, in contract order:**
`customer_id` · `refund_order_id`, `refund_amount_usd`, `refund_status` · `subscription_id`, `subscription_plan`, `subscription_cancel_reason`, `subscription_status` · `active_payment_method_last4`, `new_payment_method_last4`, `payment_update_failure_code`, `payment_update_status`

**Build steps and their reasons**

1. **`REQUIRED_FIELDS` tuple.** One order shared by the prompt, the dataclass, and the renderer, so the block reads the same on every run.
2. **`CaseFacts` dataclass.** `float` for `refund_amount_usd` and `str` for everything else. `last4` values are strings so leading zeros survive.
3. **`to_markdown()`.** Opens with exactly `# Case Facts` (level-1) and has four bold groups: Customer / Refund (resolved) / Subscription (resolved) / Payment update (active).
4. **`_SYSTEM_PROMPT`.** Every key named with its type, `null` when missing, **"DO NOT invent"**, status tokens and IDs copied verbatim, amounts numeric, JSON only with no fences.
5. **`extract()`.** One `complete_with_system(..., max_tokens=2048)` call, then `_parse_json` (it handles code fences, while plain `json.loads` breaks on them), then write the audit log `case_facts_call.json`, then run the **three-way guard**, then build `CaseFacts` with explicit casts.

**The three-way guard:** `f not in raw or raw[f] is None or raw[f] == ""`. *Why all three?* The model fails in three distinct ways. Checking only `is None` misses a key that is **absent altogether**, which then raises a `KeyError` in production (Checkpoint Q2).

**Mistakes to avoid**

- Loosening `refund_amount_usd` to `str`. Fix the prompt instead.
- Catching `CaseFactExtractionError` and carrying on with partial data. That's the silent failure the guard exists to prevent.

**Verify:** 10 tests offline. A live smoke test costs about $0.01.

---

### Exercise 3: Compress resolved segments with a coherent budget

**Part A: one canonical counter (`tokens.py`)**

- `count(text)`: if `ANTHROPIC_API_KEY` is set, call `messages.count_tokens`; otherwise `max(1, int(len(text)/_CHARS_PER_TOKEN))`. Empty text returns 0. Results are `@lru_cache`d.
- `methodology()` returns the name of the path in use, and that string goes into `budget.json`.
- **Which method you choose isn't graded. Consistency is.** An anti-pattern test fails if any other module (for example `compressor.py`) counts tokens itself.

**Part B: the compression prompt (`prompts/compression_prompt.md`)**

The format is **Outcome** (one past-tense sentence), then **Key facts** (3–6 specific bullets), then **Resolution** (the final state). Copy every number, ID, and status code verbatim, stay at or under **500 tokens** (aim for about 300), and output only the block. *A plain "summarize this" passes the token cap but fails the eval, because it produces something like "customer had a refund issue; resolved."*

**Part C: the compressor (`compressor.py`)**

- `summarize_segment` **refuses** non-resolved segments (`ValueError` naming the issue_id and status). It builds the user message with the issue_id and turn range, then calls `complete_with_system(..., max_tokens=1024)`.
- `compress`: resolved segments are summarized. The active segment is joined **byte-exact** with `"\n\n".join(t.render() for t in seg.turns)`, with no `.strip()` or `.replace()`. After the loop, it raises `RuntimeError` if there is no active segment.
- *Guard placement matters.* The per-segment check (`status != "resolved"`) goes in `summarize_segment`. The "no active segment" check goes in `compress` after the loop.

**Part D: `budget.json` (six keys)**

`token_counter_methodology`, `baseline_tokens`, `assembled_tokens` (= the **sum of the per-section counts**), `reduction_pct` (rounded to 2 decimals, guarded against a 0 baseline), `per_section_tokens`, and `compression_api` (input and output tokens per issue).

*Why must the sections sum to the total?* It's the visible proof that the one counter was used everywhere. If the numbers don't add up, something counted differently.

**Verify:** 25 tests. `test_assemble.py` is excluded because `assemble.py` is still a stub at this point. A live run costs about $0.03.

---

### Exercise 4: Assemble the engineered context (`assemble.py` + README)

**Layout = attention strategy (lost in the middle)**

```text
# Case Facts                               ← TOP edge, high attention (≤ ~600 tokens)
# Resolved: Refund inquiry                 ← MIDDLE, compressible (~300 tokens)
# Resolved: Subscription cancellation      ← MIDDLE
# Active issue: Payment-method update      ← BOTTOM edge, byte-exact, next to the new user turn
```

**Contract details tested automatically**

- Exact **level-1** headers. `##` "still parses" but gives a weaker anchor and fails the check.
- Iterate `("refund", "subscription")` **explicitly** rather than `summaries.keys()`, so the order is guaranteed.
- `case_facts.to_markdown().rstrip() + "\n"`; resolved bodies are `.strip()`ped; the **active body is unchanged**.
- `AssembledContext(markdown, case_facts_block, resolved_blocks, active_block, active_raw_text=compressed.active_text)`. A test compares `active_raw_text` with the assembled active body.

**The three README sections**

1. **Context-window anatomy.** The five layers (5 system prompt → 4 CLAUDE.md → 3 memory/scratchpad → **2 conversation history (this project)** → 1 current turn).
2. **Why this layout?** (3–5 sentences) Lost-in-the-middle, the resolved-vs-active fidelity trade-off, and how this departs from passing the whole history.
3. **Before/after table** taken **from `budget.json`**, not written from memory, with the methodology line on top.

**The evidence (rubric-critical)**

| Artifact | Expected |
|---|---|
| `budget.json` | Assembled context **≥ 50% smaller** than baseline; sections sum to total |
| `eval.jsonl` | **≥ 5 of 6** PASS |
| `eval_control.jsonl` (case facts stripped) | **Q6 FAILS.** Its `in_progress` token exists *only* in the case-facts block. Q1 usually fails too |

*Why does the control matter?* It's empirical proof that the block carries a fact nothing else carries. If Q6 *passes* in the control, your `# Case Facts` header probably isn't exact, so the stripper didn't find it.

**Common mistakes:** cleaning up whitespace in the active block, using `##` headers, and moving case facts to the bottom "for relevance". That last one confuses *recency* with *boundary attention*.

---

### Diagnosis drills (from the checkpoints)

| Symptom | Root cause |
|---|---|
| Pruner returns `None` values | Used `raw.get` instead of a strict guard |
| Q1 and Q6 fail in the main eval; extraction differs only in validation | No validation step, so the model's incomplete JSON went straight through |
| Q3 and Q4 (live-issue wording) fail | The active segment was summarized; the resolved-only guard is missing |
| Proposal moves case facts to position 3 | It moves the anchor into the weak middle, which degrades Q1 and Q6 for no gain |

---

## Answer Key

**Status: OFFICIAL.** Taken from the `is_correct` flags in the course's quiz data. Letters match the option order shown above.

| # | Page | Type | Answer | Correct option text |
|---|---|---|---|---|
| Q1 | Solution: Trim the Verbose lookup_order Response | Multi-select | **A, B, D** | The same fields come back in the same order every call, in well under a millisecond. / An automated check can confirm forever that the code never calls the model. / The decision is committed once at module load, not re-figured out per call. |
| Q2 | Solution: Extract Case Facts into a Persistent Block | Single | **A** | Because the model sometimes returns a JSON object with the key absent altogether, not set to null. |
| Q3 | Context Engineering Foundations Review | Single | **B** | Incorrect — the `raw.get(k)` lookup will silently fill missing keys with `None`, restoring exactly the silent-failure mode the strict guard is meant to prevent. |
| Q4 | Context Engineering Foundations Review | Single | **A** | Team B's prompt template is weaker than Team A's, and the model returned incomplete responses that Team B's missing validation step accepted. |
| Q5 | Context Engineering Foundations Review | Single | **B** | `summarize_segment` is being called on the active segment, paraphrasing exactly the word-for-word content Q3 and Q4 need; the resolved-only guard is missing. |
| Q6 | Context Engineering Foundations Review | Single | **B** | The proposal moves the case-facts block from the top edge into the middle, the weakest-attention region, which degrades the very questions (Q1, Q6) the block exists to answer. |

### Feedback for every option (official)

**Q1** — You just wrote `prune_lookup_order` as a code-only filter.  Which of the following are true about why the solution keeps the field selection in plain Python instead of asking the model?
- ✅ **A.** The same fields come back in the same order every call, in well under a millisecond. — This is one of the benefits of deciding in code.
- ✅ **B.** An automated check can confirm forever that the code never calls the model. — The check walks the file and verifies there is no anthropic import.
- ❌ **C.** A model call would make the kept set more accurate on each request. — The kept set is a fixed design decision; a model call would only add cost and unpredictability.
- ✅ **D.** The decision is committed once at module load, not re-figured out per call. — KEPT_FIELDS is fixed in code at load time.

**Q2** — The strict guard treats a field as "missing" under three conditions. Why isn't checking `raw[f] is None` enough on its own?
- ✅ **A.** Because the model sometimes returns a JSON object with the key absent altogether, not set to null.
- ❌ **B.** Because `None` and `null` are different values in Python. — They map to the same thing here; the real gap is a key that isn't present at all.
- ❌ **C.** Because the dataclass casts would fix a missing field anyway. — The casts run only after the guard passes; a missing key would raise a KeyError instead.

**Q3** — You are reviewing a teammate's implementation of `prune_lookup_order(raw)`. It looks like this:   def prune_lookup_order(raw: dict) -> dict:     KEPT = ("order_id", "order_date", "order_total_usd",           …
- ❌ **A.** Correct as written — the kept set, output order, and field-lookup approach are all fine. — No. The kept set is right, but the implementation drops the loud-failure contract. `dict.get(k)` returns `None` on a missing key, so a `raw` missing `return_eligible_until` returns `{... "return_eligible_until": None}` and the agent goes on to compare `None` against today's date.
- ✅ **B.** Incorrect — the `raw.get(k)` lookup will silently fill missing keys with `None`, restoring exactly the silent-failure mode the strict guard is meant to prevent.
- ❌ **C.** Incorrect — the pruner should raise `PrunerMissingFieldError` only when *all* 5 fields are missing; missing one or two is recoverable. — No. Any missing required field is an incomplete tool response. The agent's decision depends on every kept field; missing one breaks the decision the pruner exists to support.
- ❌ **D.** Incorrect — `KEPT` should be defined at module scope so it can be inspected from outside; defining it inside the function hides the contract. — That is a code-style observation, not the real problem here. The silent-fill bug is what actually matters.

**Q4** — Two teams ship the same context-engineering harness against the same 48-turn Pantry Plus transcript. Their `--all` runs differ only in one detail of `case_facts.extract()`:  **Team A:** validates that every required f…
- ✅ **A.** Team B's prompt template is weaker than Team A's, and the model returned incomplete responses that Team B's missing validation step accepted.
- ❌ **B.** Team B has a different `assemble.py` ordering that pushes the case-facts block into the middle, where attention degrades Q1 and Q6. — The premise rules this out: the teams "differ only in one detail of `case_facts.extract()`." The assembler is the same.
- ❌ **C.** Team B's compressor is over-summarizing resolved segments, dropping the facts the eval expects. — Same — the difference is in extraction, not compression. And note that `eval_control.jsonl` Q6 fails in *both* teams, which is the expected control outcome and tells you the case-facts block IS doing its job in Team A.
- ❌ **D.** Team B is running on a less-capable model and the case-facts answers are degraded across the board. — No model substitution is named. The difference is in the validation step.

**Q5** — You inherit a `compressor.py` from a prior team. It looks like this:   def compress(transcript, *, model=None):     summaries = {}     for seg in transcript.segments:         summaries[seg.issue_id] = summari…
- ❌ **A.** The eval questions for Q3 and Q4 are mis-keyed against the wrong segment; the implementation is fine. — No. The questions are correct against the transcript; the failures happen because the active segment got summarized.
- ✅ **B.** `summarize_segment` is being called on the active segment, paraphrasing exactly the word-for-word content Q3 and Q4 need; the resolved-only guard is missing.
- ❌ **C.** The active segment's `issue_id` is being misidentified, so the summary is keyed under the wrong issue. — The implementation correctly identifies `active_id` via `seg.status == "active"`. The bug is upstream of that — `summarize_segment` was called for all segments, including the active one.
- ❌ **D.** The token counter is over-counting the active segment, causing the summary to be truncated. — The active segment here isn't even the original turns; it's the summary text. Token counting is not the issue.

**Q6** — A teammate proposes restructuring the assembler so the assembled `context.md` places sections in this order:   # Resolved: Refund inquiry # Resolved: Subscription cancellation # Case Facts # Active issue: Payment-m…
- ❌ **A.** The proposal is correct — case facts are summary content and should sit next to the active issue. Moving them to position 3 strengthens recall on Q1 and Q6. — No. The argument confuses *recency* (recent content draws attention) with the fact that *both the start and the end* draw stronger attention while the middle is weakest. The case-facts block is a structured anchor the model needs to find by name; the top edge is where attention is strongest for that role.
- ✅ **B.** The proposal moves the case-facts block from the top edge into the middle, the weakest-attention region, which degrades the very questions (Q1, Q6) the block exists to answer.
- ❌ **C.** The proposal is equivalent to the current layout — section order is just a convention, not something the model's attention actually depends on. — No. The eval is what proves it matters — the `eval_control.jsonl` Q6 FAIL shows the case-facts block's position is decision-relevant. Moving it into the middle is a change the eval would catch.
- ❌ **D.** The proposal helps Q3 and Q4 (active word-for-word questions) at the cost of Q1 and Q6 (case-facts questions); the tradeoff is acceptable because Q3/Q4 fail more often in production. — Q3 and Q4 don't depend on the position of the case-facts block; they depend on the active segment being word-for-word at the bottom edge, which both layouts preserve. The proposal trades away Q1/Q6 recall for nothing.

### Reflection prompts

| # | Page | Answer status |
|---|---|---|
| R1 | Tool Context Pruning vs. LLM-Driven Filtering | Derived (see the Exercise & Reflection Review above) |
