# Module 04 — Build a Resilient Mortgage Document Extraction System

*Course: Agent Evaluation and Observability with Claude · Program: AI Engineering with Claude*

**At a glance:** 14 pages · 5 videos (3 with transcripts) · 4 exercises · 13 checkpoints · 5 reflections · answers: all Official

> **Project system 2** in the final project ("schema-enforced two-pass extraction"). Python repo, folders `01-…` to `04-…` for the four parts.

## Contents

- [4.1 Introduction to Building a Mortgage Document Extraction System](#41-introduction-to-building-a-mortgage-document-extraction-system)
- [4.2 Designing a Schema That Refuses to Fabricate](#42-designing-a-schema-that-refuses-to-fabricate)
- [4.3 Exercise: Design the Resilient Extraction Schema](#43-exercise-design-the-resilient-extraction-schema)
- [4.4 Solution: Design the Resilient Extraction Schema](#44-solution-design-the-resilient-extraction-schema)
- [4.5 Forced and Any Tool Choice for a Two-Pass Pipeline](#45-forced-and-any-tool-choice-for-a-two-pass-pipeline)
- [4.6 Exercise: Orchestrate Two-Pass Tool Choice](#46-exercise-orchestrate-two-pass-tool-choice)
- [4.7 Solution: Orchestrate Two-Pass Tool Choice](#47-solution-orchestrate-two-pass-tool-choice)
- [4.8 Contrastive Few-Shot Prompts With Inline Reasoning](#48-contrastive-few-shot-prompts-with-inline-reasoning)
- [4.9 Exercise: Write the Extractor System Prompt](#49-exercise-write-the-extractor-system-prompt)
- [4.10 Solution: Write the Extractor System Prompt](#410-solution-write-the-extractor-system-prompt)
- [4.11 Redundant-Field Validation for Arithmetic Consistency](#411-redundant-field-validation-for-arithmetic-consistency)
- [4.12 Exercise: Validate Mathematical Consistency](#412-exercise-validate-mathematical-consistency)
- [4.13 Solution: Validate Mathematical Consistency](#413-solution-validate-mathematical-consistency)
- [4.14 When To Use These Patterns](#414-when-to-use-these-patterns)
- [Exercise & Reflection Review](#exercise--reflection-review)
- [Answer Key](#answer-key)

---

## 4.1 Introduction to Building a Mortgage Document Extraction System

### Why This Matters at Work

Picture yourself as the senior AI engineer at Meridian Home Lending, a mid-sized mortgage lender that processes roughly 800 loan files a month. Today,
underwriters spend about 25 minutes per file re-keying loan
applications, appraisals, and paystubs into the loan origination
system — and about 7% of those re-keyed values come out wrong. The
errors land on exactly the numeric fields that gate credit decisions, so
a small typo compounds into a slow approval, or a denied application that
should have closed.

The system you build in this lesson takes that work off the
underwriters' plates. It hands them a record they can trust: an
auditable, consistency-checked record that refuses to invent data and
flags anomalies before a person ever sees them.

<details>
<summary>🎬 Video transcript (auto-generated captions)</summary>

Hi. Picture a mortgage lender processing around 800 loan files every month. Right now, underwriters spend about 25 minutes per file retyping values from appraisals and paystubs into their system. About 7% of those values come out wrong. These are the numbers that gate the credit decision, so one small typo can slow down an approval or deny a loan that should have closed. In this project, we build a pipeline that reads these documents and hands back a structured, checked record the team can actually trust. Let me show you two runs side by side. First, let me run it on an appraisal document. Now, this document writes the living area as about 2,400 square feet, and the pipeline turns that into a clean integer, 2,400. But notice everything it could not find. For instance, the date of birth, the phone number, it leaves as null. It does not guess, and it does not make up anything. Now, let me run on a paystub whose numbers do not add up. This still extracts the record, but look at the validation part. The income line items add up to about $9,600, but the stated total says 10,800. The pipeline flags it and points at the exact field with the math error. An underwriter sees that problem before it even reaches a credit decision. You build all of this across four exercises, a resilient schema that never fabricates a field, a two pass pipeline that first classifies the document, and then extracts it, a carefully written extractor prompt, and the math validator, you just watched catch that mismatch. The whole thing is covered by 25 tests that run completely offline. By the end, this pipeline is yours, and the same shape carries over to insurance claims, invoices, or any document, you need to turn into trusted data. Let's get started.

</details>

In this lesson, you'll learn how to:

* Design a resilient extraction schema that refuses to fabricate
* Orchestrate a two-pass classify-then-extract pipeline with forced and `any` tool choice
* Write an extractor system prompt that constrains the model's behavior on silent and ambiguous fields
* Validate mathematical consistency between what the document states and what its line items add up to
* Decide when each of these patterns is the right tool for the job

By the end of this lesson, you'll be able to build a structured-extraction pipeline on the Claude API.

> 💭 **Reflection R4.1**
>
> Think about a document-heavy workflow you've seen — invoices, forms, contracts, medical records, anything where structured fields get pulled out of messy source text by a person or a script.
>
> Where in that workflow would a single wrong value do the most damage downstream? And how would anyone even notice it had gone wrong?
>
> *Model answer (derived) in the review section at the end of this file.*

### See the Finished Project in Action

The short video below walks through two extraction runs side by side. The first runs against an
appraisal whose gross living area is written as "about 2,400 sq ft" and
produces a structured record with `2400` as an integer. The second
runs against a paystub whose line items don't add up to the stated total.
It produces a structured record *plus* a discrepancy flag pointing at
the exact field with the math error. The pipeline never silently fixes or fabricates a value, and it
flags anomalies before they reach an underwriter.

*[Image in course: Building a Resilient Mortgage Document Extraction System]*

### What You'll Build

A Python package called `mortgage_extractor` with a command-line entry
point, `mortgage-extract`. You point it at the text of a mortgage
document and it prints a typed JSON record plus a validation report. The
record refuses to invent fields the document never stated, normalizes
informal numerics ("about 2,400 sq ft") into typed values (`2400`), and
flags arithmetic discrepancies between line items and stated totals
instead of silently smoothing them over.

### How the Lesson Unfolds

You build the pipeline across four exercises. Each one picks up where
the previous left off, and each leaves the project runnable with its
tests passing.

| Part | What you add |
|---|---|
| 1. Resilient Schema | The JSON Schema and tool definitions: nullable unions, `enum + "other" + *_detail`, and per-document-type `required` lists. |
| 2. Two-Pass Tool Choice | The `Pipeline` class: a forced `classify` pass, an `any`-mode `extract` pass, and the `tool_use` parser. |
| 3. Extractor Prompt | The production prompt: a verbatim null rule, four contrastive few-shot examples, and one shared `NORMALIZATION_RULES` constant. |
| 4. Math-Consistency Validation | The validator: a `calculated` vs `stated` cross-check with a tolerance, and the `None`-not-`0.0` invariant that keeps real bugs visible. |

By the end of Part 4, the whole pipeline runs end-to-end.

### Resources

- Starter code: `01-design-resilient-extraction-schema/starter/`
- [Anthropic Messages API tool use](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)
- [JSON Schema draft-2020-12 reference](https://json-schema.org/draft/2020-12)
- [Anthropic cookbook: extracting structured JSON](https://github.com/anthropics/anthropic-cookbook/blob/main/tool_use/extracting_structured_json.ipynb)

---

## 4.2 Designing a Schema That Refuses to Fabricate

### Developing Your Intuition About Resilient Schemas

Imagine you
hand the model a business card and a JSON Schema, and your schema lists
`phone` as a required field. The card has no phone number on it. What
does the model do? It invents one. Not because it's broken — because you
told it the field was required, and it's doing its best to honor the
contract you wrote.

**Every field you mark `required` is a
license to fabricate when the document is silent.** A schema isn't just a
description of the output format. It's a set of instructions about how to
behave when the document doesn't fit the format cleanly. Get those
instructions right and the model tells you the truth — including the
truth "this wasn't stated." Get them wrong and it fills in the blanks for
you, confidently, on exactly the fields you most need to trust.

In the demo below, you'll watch a schema get built around a real
document, with each design choice narrated as it happens. Keep one
question in mind: for each field, what should happen when
the document just doesn't say?

> 💭 **Reflection R4.2**
>
> A schema marks a field `required`, and the source document is silent on it. The model fills in a plausible value anyway.
>
> In your own words, why is that more dangerous than the model leaving the field blank or erroring out? Where would a fabricated-but-plausible value surface first — and who would catch it?
>
> *Model answer (derived) in the review section at the end of this file.*

### The Three Idioms, and the Absence Each One Handles

The demo uses exactly three idioms. There are three because
"the field isn't here" can mean three different things.

1. **Plain optional — "the document may not carry this at all."** Leave
   the field out of `required` and give it a plain `type`. The model is
   free to emit it or omit it; consumers handle absence.
2. **Nullable union — "the field is here, but its value can be unstated."**
   Use `type: ["string", "null"]`. Omitting the key means the section
   wasn't there; writing `null` means it was there and empty. Different
   facts, different downstream handling.
3. **Enum + "other" + detail — "the value space will grow over time."**
   Use `enum: [..., "other"]` paired with a sibling `*_detail` string.
   When the model meets a value outside the list, it emits `"other"` and
   writes the real value into the detail field — no redeploy required.

The rule that ties them together: **`required` is a contract you're
enforcing, and every entry in it is a license to fabricate when the
document is silent.** Reach for it deliberately, never as a default.

### Code Reference

The full schema built in the demo:

```python
def business_card_schema():
    return {
        "type": "object",
        "properties": {
            "name": {"type": "string"},
            "company": {"type": ["string", "null"]},
            "email": {"type": ["string", "null"]},
            "phone": {"type": ["string", "null"]},
            "job_title": {
                "type": "string",
                "enum": ["engineer", "designer", "manager", "other"],
            },
            "job_title_detail": {"type": ["string", "null"]},
        },
        "required": ["name"],
    }
```

The mortgage project applies these same three idioms across four
sub-objects (borrower, property, loan, income) and serves three document
types from one canonical schema. You'll write it in the exercise.

#### Related Resources

- [JSON Schema draft-2020-12: type union](https://json-schema.org/draft/2020-12/json-schema-core#section-4.3.1)
- [Anthropic cookbook: extracting structured JSON](https://github.com/anthropics/anthropic-cookbook/blob/main/tool_use/extracting_structured_json.ipynb)

#### ✅ Checkpoint Q4.1 (single answer)

Consider the following scenario:

You're extracting from paystubs. Every paystub has a base-pay section, but only some employees earn a bonus, and when there's no bonus the paystub simply has a "Bonus" line with the amount left blank.

Which idiom best models the `bonus_monthly` field so the model can say "the bonus line was present but empty" without inventing a number?

- **A.** A nullable union: `type: ["number", "null"]`, left out of `required`
- **B.** A plain `type: "number"` listed in `required`
- **C.** An `enum: ["low", "high", "other"]` with a `bonus_detail` sibling
- **D.** Leave the field out of the schema entirely

*Answer in the Answer Key at the end of this file.*

#### ✅ Checkpoint Q4.2 (select all that apply)

You're deciding which fields belong in a sub-object's `required` list.

Which of the following are good reasons to keep a field *out* of `required`?

(Select all that apply.)

- **A.** The field is frequently absent in real documents of this type
- **B.** The field only appears on some document types, not all of them
- **C.** A downstream consumer would find the field convenient to always have
- **D.** The field is sometimes present in the document but with a blank value

*Answer in the Answer Key at the end of this file.*

---

## 4.3 Exercise: Design the Resilient Extraction Schema

> Picking up from the project preview: the starter scaffold gives you the
typed result objects, the recording client, the fixture documents, and an
empty `mortgage_extractor/schema.py` and `tools.py`. This is where you
make the design decisions the whole rest of the pipeline depends on.

### What You're Learning Here

You're designing a JSON Schema that refuses
to fabricate. Recall the mental model from the demo: three different kinds of "field absent" each need their
own idiom.

- A field that may not appear in the JSON at all stays out of `required`
  and uses a plain `type`.
- A field that appears but whose value can be unknown uses the nullable
  union `type: ["<base>", "null"]`.
- A categorical field whose value space grows over time uses
  `enum: [..., "other"]` paired with a sibling `*_detail` string.

Ground it in one concrete document: the appraisal in
`fixtures/documents/appraisal_informal_sqft.txt`. It carries a full
`property` section but **no** `income` section, and it lists
`property_type: Single Family` (which is in the enum) where another
appraisal might say `Earth-Sheltered` (which isn't). Your schema has to
handle both without making the model invent an income section or pretend
"earth-sheltered" is "single family."

> **Heads up — nullable and enum + "other" are not interchangeable.** An
> enum *without* a nullable variant forces the model to choose between
> fabricating and emitting "other" when the document is silent. For fields
> that can be both silent *and* have a growing value space (like
> `occupancy_type`), reach for both idioms together.

### Now Apply It to the Schema and Tool Definitions

You're the senior AI engineer at the mortgage lender, and your job in
this exercise is to write the JSON Schema every downstream extractor will
share. The schema decides what counts as "the document said so" and what
counts as "the document was silent." Get it wrong and the model
fabricates fields underwriting will trust.

#### What You'll Build

Two files in the `mortgage_extractor/` package: `schema.py` (the
canonical JSON Schema plus a nullable-fields walker) and `tools.py` (the
four Anthropic tool definitions plus the per-document-type required-
sections helper).

#### Requirements

- `tools.extract_mortgage_data()` returns a `ToolDefinition` whose
  `input_schema` is an object with a non-empty properties map.
- The schema marks `borrower.full_name`, `property.address`, and
  `loan.amount` as required in their sub-objects. Optional fields like
  `borrower.coborrower_name` and `property.year_built` live in
  `properties` but not in `required`.
- At least one categorical field uses `enum: [..., "other"]` paired with
  a sibling `*_detail` string field.
- At least three frequently-absent fields use the nullable union idiom.
  The test asserts that `borrower.coborrower_name`,
  `property.hoa_dues_monthly`, and `income.bonus_ytd` are all nullable.
- `schema.list_nullable_fields(schema)` returns the dotted paths of every
  nullable leaf (e.g., `"income.bonus_ytd"`).
- `tools.doc_type_extractor(doc_type)` narrows the top-level `required`
  per document type: loan applications require `borrower`, `property`,
  `loan`; appraisals require `property`; income verifications require
  `borrower`, `income`. `OTHER` raises `ValueError`.

#### Resources

- Starter code: `01-design-resilient-extraction-schema/starter/`
- [JSON Schema draft-2020-12 type-union spec](https://json-schema.org/draft/2020-12/json-schema-core)
- [Anthropic Messages API tool use](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)

#### 📋 Task checklist

Implement the schema and tool definitions, then verify all five acceptance tests pass.

- [ ] Open `mortgage_extractor/schema.py` and define the three categorical enum constants (`PROPERTY_TYPES`, `OCCUPANCY_TYPES`, `LOAN_PURPOSES`). Each list ends with `"other"`.
- [ ] Implement `mortgage_data_schema()` so it returns the canonical schema. Use the three idioms deliberately — nullable union for fields that are often absent, `enum + "other" + *_detail` for property type and the others, plain `type` for fields that always appear.
- [ ] Implement `list_nullable_fields(schema)` so it walks the schema and returns the dotted paths of every leaf whose `type` list contains `"null"`. Recurse into nested object properties.
- [ ] Open `mortgage_extractor/tools.py` and implement `extract_mortgage_data()`, `classify_document()`, `doc_type_extractor(doc_type)`, and `flag_for_review()`. The descriptions are part of the prompt — write them so the model has no excuse to fabricate.
- [ ] Implement `_required_sections_for(doc_type)` per the document-type-to-required-sections mapping above.
- [ ] Run `.venv/bin/pytest tests/test_us01_schema.py -v` and confirm all five `test_ac_01_*` tests pass.

*On completion:* Schema and tool definitions in place. Compare your work to the reference solution on the next page, then carry it forward into Part 2 — the pipeline orchestration is the next layer up.

#### Verify

```bash
.venv/bin/pytest tests/test_us01_schema.py -v
```

You're done when all five tests pass.

#### Troubleshooting

- **`AssertionError: 'other' not in property_type enum`.** Your
  `PROPERTY_TYPES` list is missing the `"other"` sentinel. Every enum the
  schema uses must end with `"other"` so the model has a legal escape
  hatch.
- **`AssertionError: expected 'income.bonus_ytd' in nullable_paths`.**
  Either your `income.bonus_ytd` uses `type: "number"` instead of
  `type: ["number", "null"]`, or your `list_nullable_fields` walker isn't
  recursing into the `income` sub-object. The first is a schema fix; the
  second is a walker fix.
- **`KeyError: 'amount'` during AC-01-02.** `loan.required` is missing
  `"amount"`. Required is set at the sub-object level, not the top level.

#### Stretch Challenges (Optional)

- Add a fourth document type (e.g., `TITLE_REPORT`) and a matching
  `extract_title_report` tool, narrowing `_required_sections_for`
  accordingly.
- Extend `list_nullable_fields` to also return each field's expected
  `type` alongside the dotted path, so downstream tooling could drive UI
  form widgets from it.

---

## 4.4 Solution: Design the Resilient Extraction Schema

> 🎬 *Video on this page — no transcript was included in the export.*

### Key Takeaways

- **Three idioms, three kinds of absence.** Plain optional for "may not
  appear," nullable union for "appears but can be empty," enum + "other"
  + detail for "value space grows over time."
- **`required` is a contract, not a wish list.** Every entry licenses
  fabrication when the document is silent. Keep the shared `required`
  list to what *every* supported document type carries, and narrow it per
  document type with `doc_type_extractor`.
- **The schema is reusable introspection.** A small recursive walker over
  `properties` gives you every nullable path for free — useful for UI
  generation, audit logging, and documentation.

### Step-by-Step Solution

#### Step 1: Categorical enum constants

Three constants, each ending with `"other"`. The trailing sentinel is
what gives the model a legal exit when the document names a category
outside the schema's value space.

```python
PROPERTY_TYPES = ["single_family", "condo", "townhouse", "multi_family_2_4_unit",
                  "manufactured", "planned_unit_development", "other"]
OCCUPANCY_TYPES = ["primary_residence", "second_home", "investment", "other"]
LOAN_PURPOSES = ["purchase", "refinance_rate_term", "refinance_cash_out", "other"]
```

#### Step 2: `mortgage_data_schema()` applies the three idioms per field

Top-level `required` lists what every supported document type carries:
`borrower`, `property`, `loan`. `income` is intentionally absent; only
income-verification documents carry it. Each sub-object has its own
`required` list and its own mix of plain, nullable, and enum-with-detail
fields.

```python
"borrower": {
    "properties": {
        "full_name": {"type": "string"},
        "coborrower_name": {"type": ["string", "null"]},     # nullable: often absent
        "ssn_last4": {"type": ["string", "null"]},
        # ...
    },
    "required": ["full_name"],
},
"property": {
    "properties": {
        "address": {"type": "string"},
        "property_type": {"type": "string", "enum": PROPERTY_TYPES},  # enum
        "property_type_detail": {"type": ["string", "null"]},         # detail spillover
        "occupancy_type": {"type": ["string", "null"], "enum": [*OCCUPANCY_TYPES, None]},  # nullable + enum
        "year_built": {"type": ["integer", "null"]},
        # ...
    },
    "required": ["address", "property_type"],
},
```

#### Step 3: `list_nullable_fields()` is schema introspection

A recursive walker that returns the dotted path of every leaf whose
`type` list contains `"null"`.

```python
def list_nullable_fields(schema):
    paths = []
    _walk(schema, prefix="", out=paths)
    return paths

def _walk(node, prefix, out):
    properties = node.get("properties")
    if not isinstance(properties, dict):
        return
    for name, value in properties.items():
        path = f"{prefix}.{name}" if prefix else name
        type_field = value.get("type")
        if isinstance(type_field, list) and "null" in type_field:
            out.append(path)
            continue
        if value.get("type") == "object":
            _walk(value, prefix=path, out=out)
```

#### Step 4: Tool definitions wrap the schema for the API

Four tool definitions: the canonical extractor, the per-document-type
extractor, the classifier, and the `flag_for_review` escape hatch.

```python
def extract_mortgage_data():
    return {
        "name": "extract_mortgage_data",
        "description": _EXTRACT_DESCRIPTION,  # null + "other" + detail rules
        "input_schema": mortgage_data_schema(),
    }

def doc_type_extractor(doc_type):
    schema = mortgage_data_schema()
    schema["required"] = _required_sections_for(doc_type)  # narrow per type
    return {
        "name": f"extract_{doc_type.value}",
        "description": (f"Extract structured mortgage data from a {doc_type.value} "
                        "document. Use null for any field not explicitly stated. ..."),
        "input_schema": schema,
    }
```

### Why This Transfers

The schema you wrote is the contract every downstream extractor respects.
Nullable unions let the model say "the document didn't state this"
without breaking the schema. `enum + "other" + *_detail` absorbs
categories the schema doesn't know yet, so adding a new property type next
quarter is a data change, not a deployment. Per-document-type
`required` lists keep `required` honest. This design fits any extraction task where
"the document was silent" and "the document said zero" are
different facts.

### Common Mistakes to Avoid (Optional)

- **Marking every section required so the model "can't omit anything."**
  It's tempting to put `["borrower", "property", "loan", "income"]` in the
  top-level `required` so the output is always complete. In practice the
  model then fabricates `loan.amount = 0` on income-verification documents
  that don't state a loan at all — the exact behavior the project is meant
  to prevent. Use per-document-type `required` lists instead. Every entry
  in `required` is a license to fabricate when the document is silent.

#### ✅ Checkpoint Q4.3 (select all that apply)

In this exercise you designed a schema and its tool definitions.

Which of the following design choices help the model avoid fabricating values when a document is silent?

(Select all that apply.)

- **A.** Narrowing the top-level `required` per document type with `doc_type_extractor`
- **B.** Using nullable unions for fields that are frequently absent
- **C.** Ending every categorical enum with `"other"` and pairing it with a `*_detail` field
- **D.** Adding every section to the shared top-level `required` list for completeness

*Answer in the Answer Key at the end of this file.*

---

## 4.5 Forced and Any Tool Choice for a Two-Pass Pipeline

### Developing Your Intuition About Tool Choice

When you ask the model to
do something with a tool available, who decides whether the tool gets
called — you, or the model? The answer depends on a single parameter,
`tool_choice`. Getting it wrong is one of the most common reasons an
extraction pipeline returns free text when you expected structured data.

Think of it like the difference between *asking* a colleague to use the
official form ("here's the form if you want it") and *requiring* it
("fill out this exact form, nothing else"). A pipeline that has to produce
a routing decision can't afford "if you want it." It needs the form, every
time, no exceptions.

In the demo below, you'll watch the same prompt run against three
`tool_choice` configurations and see exactly what comes back each time.
By the end you'll know why a two-pass design forces the tool on the first
call and uses `"any"` on the second — and why `"any"` does nothing useful
until you've registered a second tool.

> 💭 **Reflection R4.3**
>
> Imagine a pipeline step whose only job is to decide which of three buckets a document belongs in. The model returns a friendly paragraph explaining its reasoning instead of a structured answer.
>
> Why is that a failure for this step, even though the paragraph might be completely correct? What would you rather the step had been forced to return?
>
> *Model answer (derived) in the review section at the end of this file.*

### The Three Modes, and Where Each Belongs

1. **`tool_choice="auto"` — the model decides.** It may call the tool or
   answer in plain text. Fine for chat; wrong for a pipeline step that
   must produce structured output.
2. **`tool_choice={"type":"tool","name":...}` — forced.** The model must
   call that exact tool. This is the right mode for **pass 1**, where the
   only acceptable output is a routing decision.
3. **`tool_choice={"type":"any"}` — must call *some* tool, model picks
   which.** Only meaningful with two or more tools registered. This is the
   right mode for **pass 2**, where the model extracts via the doc-type
   tool *or* bails via `flag_for_review`.

One gotcha: **`"any"` with one tool is identical to
forced.** Registering `"any"` feels like a softer choice, but until you
add the second tool there's no choice to make. The `flag_for_review`
escape hatch is what makes `"any"` load-bearing.

Parse the `tool_use` block, never the assistant text. The
structured output lives in the tool call.

### Code Reference

The pattern the demo uses, condensed:

```python
# Pass 1: forced
response = client.messages.create(
    model="claude-haiku-4-5-20251001",
    max_tokens=1024,
    system=classifier_prompt,
    tools=[classify_document_tool],
    tool_choice={"type": "tool", "name": "classify_document"},
    messages=[{"role": "user", "content": document_text}],
)

# Pass 2: any, with an escape hatch
response = client.messages.create(
    model="claude-haiku-4-5-20251001",
    max_tokens=1024,
    system=extractor_prompt,
    tools=[extract_paystub_tool, flag_for_review_tool],  # <- two tools
    tool_choice={"type": "any"},
    messages=[{"role": "user", "content": document_text}],
)

# Read the tool_use block
for block in response.content:
    if isinstance(block, ToolUseBlock):
        result = block.input  # the structured output
        break
```

The code above shows the raw SDK call so the two passes are easy to read.
In the package you do not call `client.messages.create` directly. You call
`self.client.call(...)` with the same arguments. `self.client` is a
`RecordingClient`. It saves each request and response to disk and replays
them, so the tests run offline with no API key. The arguments (`model`,
`tools`, `tool_choice`, `messages`) are identical either way.

You'll wire this into `Pipeline.classify_document` and `Pipeline.extract`
in the exercise.

#### Related Resources

- [Anthropic docs: tool_choice modes](https://docs.anthropic.com/en/docs/build-with-claude/tool-use#tool-choice)
- [Anthropic cookbook: extracting structured JSON](https://github.com/anthropics/anthropic-cookbook/blob/main/tool_use/extracting_structured_json.ipynb)

#### ✅ Checkpoint Q4.4 (single answer)

Consider the following scenario:

Your pipeline's first pass must classify each document into exactly one type and must never return prose. You register a single `classify_document` tool.

Which `tool_choice` setting guarantees the model returns a structured classification every time?

- **A.** `tool_choice={"type": "tool", "name": "classify_document"}`
- **B.** `tool_choice="auto"`
- **C.** Omit `tool_choice` entirely
- **D.** `tool_choice={"type": "any"}`

*Answer in the Answer Key at the end of this file.*

#### ✅ Checkpoint Q4.5 (single answer)

You set `tool_choice={"type": "any"}` on your extraction pass but register only the doc-type extractor tool. A teammate says the escape hatch is "extra code that doesn't change anything."

Are they right, and why?

- **A.** Right *as written* — with one tool, `"any"` behaves identically to forced; the escape hatch is what makes `"any"` meaningful
- **B.** Wrong — `"any"` always lets the model choose to return text
- **C.** Wrong — `"any"` with one tool raises an error
- **D.** Right, but only because two tools make the call slower

*Answer in the Answer Key at the end of this file.*

---

## 4.6 Exercise: Orchestrate Two-Pass Tool Choice

> Picking up from Part 1: you have a resilient schema and a set of typed
tool definitions. The pipeline still needs the orchestration that
actually calls those tools — one forced call to route the document, one
`tool_choice="any"` call to extract.

### What You're Learning Here

The skill here is wiring up the two `tool_choice` modes that turn a single
document's text into a typed Python object. The mental model from the
demo, restated for the build:

- Forced `tool_choice={"type":"tool","name":...}` is for steps that must
  produce a routing decision and never text.
- `tool_choice={"type":"any"}` is for steps that must produce *some*
  structured tool call but can choose which one — only meaningful with at
  least two tools registered.
- Parse the `tool_use` block, never the assistant text.

Ground it in one concrete document: the loan application in
`LOAN_APP_TEXT` (in `tests/test_us02_pipeline.py`). It needs to be
classified as `LOAN_APPLICATION`, then routed to `extract_loan_application`,
which the model picks over `flag_for_review` because the document is
clean. Two API calls, one typed `MortgageExtraction` at the end.

> **Heads up — `"any"` with one tool collapses to forced.** Registering
> `tool_choice={"type":"any"}` with only one tool behaves exactly like
> forcing that tool. The `flag_for_review` escape hatch is what makes
> `"any"` load-bearing in pass 2. Without it, you've written extra code for
> no functional difference.

### Now Apply It to the Pipeline Class

You finished Part 1 with the schema and tool definitions. Now you build
the `Pipeline` class that uses them: one forced classify call, one
`any`-mode extract call, and a clean typed return.

#### What You'll Build

The `mortgage_extractor/pipeline.py` module: a `Pipeline` class with three
methods (`run`, `classify_document`, `extract`) and a
`_single_tool_use_block` helper that pulls structured output out of an
Anthropic `Message` response.

#### Requirements

- `Pipeline.classify_document(document_text)` calls the API with
  `tool_choice={"type": "tool", "name": "classify_document"}` and returns
  a `Classification(document_type, reason)`.
- `Pipeline.extract(document_text, doc_type)` calls the API with
  `tool_choice={"type": "any"}` against the doc-type extractor *and*
  `flag_for_review`. Returns a `MortgageExtraction`. Raises
  `FlaggedForReviewError` when the model calls the escape hatch. Raises
  `ExtractionError` when the model calls any other tool, or returns no
  tool call at all.
- `Pipeline.run(document_text)` chains classify, then extract. Raises
  `UnsupportedDocumentTypeError` with the classifier's reason when the
  type is `OTHER`.
- `Pipeline.extract()` has a defensive guard at the top: if
  `doc_type is DocumentType.OTHER`, raise `UnsupportedDocumentTypeError`
  immediately.
- `_single_tool_use_block(response)` filters `response.content` for
  `ToolUseBlock` instances and returns the first match. When
  `expected_name` is passed, it narrows the filter.
- Default model is `claude-haiku-4-5-20251001`; the model is configurable via the
  `Pipeline` constructor.

#### Resources

- Starter code: `02-orchestrate-two-pass-tool-choice/starter/`
- [Anthropic Messages API tool use, tool_choice modes](https://docs.anthropic.com/en/docs/build-with-claude/tool-use#tool-choice)
- [Anthropic cookbook: extracting structured JSON](https://github.com/anthropics/anthropic-cookbook/blob/main/tool_use/extracting_structured_json.ipynb)

#### 📋 Task checklist

Wire up the two-pass pipeline and confirm AC-02-01 through AC-02-05 pass.

- [ ] Open `mortgage_extractor/pipeline.py` and implement `Pipeline.classify_document`. Use the `classify_document()` tool function from `tools.py` to get the tool definition, then build the forced `tool_choice` payload.
- [ ] Implement `Pipeline.extract`. Build a two-tool list (`doc_type_extractor(doc_type)` and `flag_for_review()`), set `tool_choice={"type": "any"}`, and dispatch on `block.name` to return the extraction, raise `FlaggedForReviewError`, or raise `ExtractionError` for an unexpected tool call.
- [ ] Add the defensive guard at the top of `Pipeline.extract` that raises `UnsupportedDocumentTypeError` when `doc_type is DocumentType.OTHER`.
- [ ] Implement `Pipeline.run` to chain classify, then extract with the `OTHER` short-circuit.
- [ ] Implement `_single_tool_use_block` to walk `response.content` and return the matching `ToolUseBlock`.
- [ ] Run `.venv/bin/pytest tests/test_us02_pipeline.py -v` and confirm all six tests pass.

*On completion:* Pipeline orchestration is in place. Compare against the reference solution on the next page, then move to Part 3, where production prompts replace the placeholder ones.

#### Verify

```bash
.venv/bin/pytest tests/test_us01_schema.py tests/test_us02_pipeline.py -v
mortgage-extract fixtures/documents/appraisal_informal_sqft.txt
```

You're done when both test files pass and the CLI prints a structured
JSON payload.

#### Troubleshooting

- **`ExtractionError: Response contained no tool_use block`.** Most often
  `tool_choice` was set to `"auto"` instead of `"any"` (or omitted), and
  the model returned a `TextBlock`. Re-check the `tool_choice` argument in
  your `extract()` call.
- **`AC-02-02` fails with "expected ≥2 tools, got 1".** You only
  registered the doc-type extractor in `extract()`. `tool_choice="any"` is
  only meaningful with at least two tools; add `flag_for_review()`.
- **`UnsupportedDocumentTypeError` not raised when extracting with
  `OTHER`.** The defensive guard at the top of `extract()` is missing or
  in the wrong place. It must run *before* the API call, not after.

#### Stretch Challenges (Optional)

- Add a third pass that calls a `summarize_extraction` tool to produce a
  one-paragraph summary of the record. Use `tool_choice="auto"`
  deliberately and notice how it differs from the other two passes.
- Add latency and token-count instrumentation that records each call's
  wall-clock time and token counts, surfaced in a `Pipeline.last_run_stats`
  property.

---

## 4.7 Solution: Orchestrate Two-Pass Tool Choice

<details>
<summary>🎬 Video transcript (auto-generated captions)</summary>

In the last exercise, we built the schema and the tools. Now we wire them into two pass pipeline. First pass, we force the model to classify the document. Second pass, we hand it the matching extractor and let it pull the data. The reason for two passes is simple. A different document type needs a different required list, so we have to know what its before we extract. It all lives in the pipeline.py file. Let's start with the classifier here. The classify document method makes the model commit to one document type. Let me add it. This line is what makes pass one reliable. By naming the tool in tool choice, we force the call. The model has no path to free text. Let me explain my thinking, it must return a classified document tool call, which we then pass and validate into a typed classification. Now, the second pass the extract method. Here we want the data, but we also want a clean way out if the document cannot be read. Let me add. Here we offer two tools, the document type extractor and a flag for review escape hatch, and we set tool choice to any. Now, any is the important word. It guarantees the model calls one of the tools. If we use auto instead, the model could answer with plain conversational text, and our passer would have nothing to read. Notice the guard right here at the top. If somebody calls extract directly with the other type, we raise a clear error. The run method short circuits this case too, but a second entry point needs its own seat belt. If the model reaches for flag for review, we raise with its stated reason. Otherwise, we passe and validate into a mortgage extraction. Now let's look at the run method. This changes the two passes together. Let me add it. We classify first, and if the type comes back as other, we stop right here, and we carry the classifier's own reason into the error. A downstream sees exactly why the document was turned away in the model's words. Otherwise, we extract with the type we just found. The last piece is the small passer both passes lean on. The single tool use block function. Let me add it. This is the load bearing idea of the whole module. The structured data lists in the tool use block, never in the assistants text. We walk the response content, keep only the tool use blocks, and read the input of the first one. When we pass an expected name for the forced classify pass, we also confirm we got the tool we actually asked for. Let's now run the tests. These use recorded response, so they are fully offline. Eleven tests have passed on top of the schema tests. These confirm the forced classify the any extraction, the escape hatch, and the tool use passing. Let's step back. We built a two pass pipeline that forces a classification, then drives a dock type extractor with the guaranteed tool call and a clean escape hatch, and every typed value came out of tool use block, not loose text. Next, we write the system prompt that tells the extractor exactly how to read these documents without making things up.

</details>

### Key Takeaways

- **Forced pass 1, `any` pass 2.** Forcing the classifier makes routing
  reliable; `"any"` against the extractor plus `flag_for_review` makes
  extraction reliable *and* gives the model a clean way to bail.
- **Two short-circuits, one per entry point.** Guard `OTHER` in both
  `run()` and `extract()`, because callers can invoke `extract()`
  directly.
- **The parse is the pipeline.** `_single_tool_use_block` is the line that
  turns an API response into typed data. Read the tool-use block; ignore
  the text.

### Step-by-Step Solution

#### Step 1: `Pipeline.classify_document` is the forced first pass

```python
def classify_document(self, document_text):
    classifier = classify_document()  # from tools.py
    response = self.client.call(
        model=self.model,
        max_tokens=self.max_tokens,
        system=prompts.classifier_system_prompt(),
        tools=[classifier],
        tool_choice={"type": "tool", "name": classifier["name"]},
        messages=[{"role": "user", "content": document_text}],
    )
    block = _single_tool_use_block(response, expected_name=classifier["name"])
    return Classification.model_validate(block.input)
```

#### Step 2: `Pipeline.extract` is `any` with an escape hatch

```python
def extract(self, document_text, doc_type):
    if doc_type is DocumentType.OTHER:
        raise UnsupportedDocumentTypeError(
            "extract() called with DocumentType.OTHER; classifier should "
            "have short-circuited earlier."
        )

    tools = [doc_type_extractor(doc_type), flag_for_review()]
    response = self.client.call(
        model=self.model,
        max_tokens=self.max_tokens,
        system=prompts.extractor_system_prompt(doc_type),
        tools=tools,
        tool_choice={"type": "any"},
        messages=[{"role": "user", "content": document_text}],
    )
    block = _single_tool_use_block(response)

    if block.name == "flag_for_review":
        reason = str(block.input.get("reason", "")) if isinstance(block.input, dict) else ""
        raise FlaggedForReviewError(reason)

    expected_extractor = doc_type_extractor(doc_type)["name"]
    if block.name != expected_extractor:
        raise ExtractionError(f"Unexpected tool call: {block.name!r}")

    return MortgageExtraction.model_validate(block.input)
```

#### Step 3: `Pipeline.run` chains classify, then extract

```python
def run(self, document_text):
    classification = self.classify_document(document_text)
    if classification.document_type is DocumentType.OTHER:
        raise UnsupportedDocumentTypeError(classification.reason)
    return self.extract(document_text, classification.document_type)
```

The classifier's `reason` carries forward into the error so downstream
queues and logs have the model's stated reason for the rejection.

#### Step 4: `_single_tool_use_block` extracts the typed payload

```python
def _single_tool_use_block(response, *, expected_name=None):
    tool_uses = [b for b in response.content if isinstance(b, ToolUseBlock)]
    if not tool_uses:
        raise ExtractionError(f"Response contained no tool_use block; got "
                              f"{[type(b).__name__ for b in response.content]!r}")
    if expected_name is not None:
        named = [b for b in tool_uses if b.name == expected_name]
        if not named:
            raise ExtractionError(f"Expected tool_use for {expected_name!r}, got "
                                  f"{[b.name for b in tool_uses]!r}")
        return named[0]
    return tool_uses[0]
```

The expected-name path is for pass 1 (forced); the wildcard path is for
pass 2 (`any`). Error messages name the actual block types received so the
caller can diagnose schema or routing problems.

### Why This Transfers

The pipeline you wrote is a production version of the cookbook's
two-pass classify-then-extract pattern. This orchestration fits any pipeline that routes an input to one of several typed extractors
with a fallback path for cases it can't handle.

### Common Mistakes to Avoid (Optional)

- **Treating `extract()` as a private helper and guarding only `run()`.**
  It's tempting to assume the classifier always short-circuits `OTHER`
  before `extract()` runs. But callers who skip `run()` and invoke
  `extract()` directly — testing flows, batch processors, retry loops —
  need the defensive guard at the top of `extract()` too. Without it they
  get a confusing "unexpected tool call" error when the model picks
  `flag_for_review`, instead of the proper `UnsupportedDocumentTypeError`.
  Two short-circuits, one for each entry point.

#### ✅ Checkpoint Q4.6 (single answer)

Consider the following scenario:

On the extraction pass, the model calls `flag_for_review` instead of the doc-type extractor, because the document is unreadable. Your `_single_tool_use_block` returns that block.

What should `Pipeline.extract` do next?

- **A.** Detect `block.name == "flag_for_review"` and raise `FlaggedForReviewError` with the model's reason
- **B.** Pass `block.input` straight into `MortgageExtraction.model_validate`
- **C.** Retry the extraction with `tool_choice` forced to the doc-type extractor
- **D.** Ignore the block and return an empty `MortgageExtraction`

*Answer in the Answer Key at the end of this file.*

---

## 4.8 Contrastive Few-Shot Prompts With Inline Reasoning

### Developing Your Intuition About Prompt Leverage

The schema told the model what *structure* the output must take. But the
schema can't tell the model how to *behave* when a document doesn't fit
the structure cleanly — when a field is silent, when a number is written
informally, when the arithmetic doesn't add up. That behavior comes from
the system prompt, and a system prompt has three layers of leverage on
the model:

- **Rules** tell it *what* to do.
- **Examples** show it *how* the rules apply.
- **Reasoning inside the examples** teaches it *why* a rule fires when it
  does.

Drop any one layer and the model starts improvising at the edges — and
the edges are exactly where extraction goes wrong. In the demo below,
you'll watch a single prompt evolve through three drafts on the same task,
and see why only the third one — explicit rules *plus* contrastive
examples *with* visible reasoning — actually stops the model from
fabricating.

> 💭 **Reflection R4.4**
>
> A paystub doesn't mention a bonus at all. One extractor returns `bonus: 0`; another returns `bonus: null`.
>
> Both look reasonable. Which one is correct, and why does the difference matter to whoever reads the record downstream?
>
> *Model answer (derived) in the review section at the end of this file.*

### Why the Third Draft Works

The three drafts map cleanly onto the three layers of leverage.

1. **Draft 1 (vague)** had no rules, so the model improvised — `bonus: 0`
   on a silent field.
2. **Draft 2 (explicit criteria)** added rules, led by the verbatim null
   rule. It fixed the silent-field case but still mishandled an informal
   numeric because no example showed normalization in action.
3. **Draft 3 (criteria + contrastive examples with `<reasoning>`)** added
   the missing layers. Four examples — clean, missing, informal,
   mismatch — each carrying an inline `<reasoning>` block that makes the
   *why* visible. The model matches not on how the document looks but on the
   decision behind each output.

Two things do the heaviest lifting:

- **The verbatim null rule** is the single biggest piece of leverage
  against fabrication. Every other rule says which-bucket-when; this one
  prevents the bucket-stuffing reflex that vague prompts induce.
- **`<reasoning>` is the part that teaches.** Examples without it teach the
  format; examples with it teach the rule. The model only emits the
  `<output>`, but it attends to the reasoning while generating.

### Code Reference

The demo's third-draft prompt, abbreviated:

```python
SYSTEM = """\
You are an extraction agent. Call extract_paystub exactly once.

Categorical criteria:
1. Return null for any field not explicitly stated in the document. Do not infer, default, or fabricate.
2. Distinguish base income from bonus, commission, and overtime by the document's exact wording.
3. Numeric fields receive numbers, not strings.

Normalization rules:
- Square footage: emit an INTEGER (e.g., "about 2,400 sq ft" -> 2400).
- Currency amounts: strip "$" and commas; emit a NUMBER (e.g., "$5,200" -> 5200.0).

<example name="clean">
<input>Base monthly: $4,800. Bonus: $400.</input>
<reasoning>Both components stated. Sum equals stated total $5,200, validator will mark consistent.</reasoning>
<output>{"base_monthly": 4800.0, "bonus_monthly": 400.0, "stated_total": 5200.0}</output>
</example>

<example name="missing-bonus">
<input>Base monthly: $3,500. No mention of bonus, commission, or overtime.</input>
<reasoning>bonus is null because the document didn't state a value. Returning 0 would imply zero earned, not zero reported — different facts.</reasoning>
<output>{"base_monthly": 3500.0, "bonus_monthly": null, "stated_total": null}</output>
</example>
"""
```

The mortgage project's prompt extends this to four contrastive examples.
You'll write it in the exercise.

#### Related Resources

- [Anthropic docs: multishot prompting](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/multishot-prompting)
- [Anthropic docs: use XML tags](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/use-xml-tags)

#### ✅ Checkpoint Q4.7 (single answer)

Consider the following scenario:

Your prompt has four few-shot examples, and all four are clean, complete paystubs with every field present. In production, the model still writes `bonus: 0` when a paystub omits the bonus.

What's the most likely reason the examples aren't preventing this?

- **A.** The examples are uniform, not contrastive — none of them shows a silent field resolving to `null`
- **B.** Four examples is too many; the model averages them together
- **C.** The examples are in the wrong order
- **D.** The schema must be marking `bonus` as required

*Answer in the Answer Key at the end of this file.*

#### ✅ Checkpoint Q4.8 (select all that apply)

You're assembling the three layers of leverage into one extractor prompt.

Which of the following belong in the prompt to stop the model from fabricating and to teach it the right decisions?

(Select all that apply.)

- **A.** A verbatim rule, placed first: "Return null for any field not explicitly stated. Do not infer, default, or fabricate."
- **B.** Contrastive examples covering clean, missing, informal, and mismatch cases
- **C.** An inline `<reasoning>` block inside each example explaining the *why*
- **D.** A line instructing the model to set its own temperature to 0

*Answer in the Answer Key at the end of this file.*

---

## 4.9 Exercise: Write the Extractor System Prompt

> Picking up from Part 2: your pipeline runs end-to-end against the cached
fixtures, but the prompt layer is doing the bare minimum. The model still
fabricates fields the document never stated, still echoes "about 2,400 sq
ft" as a string, and still silently corrects arithmetic it should be
surfacing. This is where you build the prompt that actually constrains the
model's behavior to what underwriting needs.

### What You're Learning Here

The skill here is layering three kinds of pressure onto an extractor
prompt. The mental model from the demo: the schema says what *structure* the
output takes; the prompt says how to *behave* when the document doesn't
fit cleanly. Three layers stack to handle that:

- **Explicit numbered categorical criteria**, with the verbatim
  null-handling rule first, tell the model what to do at each decision
  point.
- **Four contrastive few-shot examples**, each with an inline
  `<reasoning>` block, show the model what *kind* of decision belongs at
  each point.
- **A single `NORMALIZATION_RULES` constant**, interpolated into every
  extractor prompt, locks in the same answer to "what does 6.5% mean as a
  value" everywhere.

Ground it in one document: the missing-bonus paystub in
`fixtures/documents/income_missing_bonus.txt`. Without the verbatim null
rule, the model writes `bonus_monthly: 0` because the schema asks for a
number and "zero earned" is a plausible default. With it, the model writes
`bonus_monthly: null`. Two valid-looking outputs; one of them is wrong.

### Now Apply It to the Extractor Prompt

You finished Part 2 with a pipeline that works against simple prompts. Now
you write the production prompt that handles the cases the simple version
can't.

#### What You'll Build

The full `mortgage_extractor/prompts.py` module: `NORMALIZATION_RULES`,
`_CATEGORICAL_CRITERIA`, `_FEW_SHOT_EXAMPLES`, and the prompt-assembly
functions `extractor_system_prompt` and `income_verification_system_prompt`.

#### Requirements

- `NORMALIZATION_RULES` is a single string referenced from both
  `extractor_system_prompt` and `income_verification_system_prompt`. It
  names at minimum the three rules (square footage as integer, currency
  strip and float, percentage as decimal) with examples (`"2,400" -> 2400`,
  `"6.5%" -> 0.065`).
- `_CATEGORICAL_CRITERIA` is a numbered list with at least four items.
  Item 1 is the literal substring `"Return null for any field not
  explicitly stated in the document. Do not infer, default, or fabricate."`
- `_FEW_SHOT_EXAMPLES` contains exactly four `<example name="...">` blocks.
  Names contain (in any order) `clean`, `missing`, `informal`, and
  `mismatch`. Each example has `<input>`, `<reasoning>`, and `<output>`
  sub-elements.
- `income_verification_system_prompt()` interpolates
  `_CATEGORICAL_CRITERIA`, `NORMALIZATION_RULES`, and `_FEW_SHOT_EXAMPLES`.
  Against `income_missing_bonus.txt`, the pipeline returns
  `bonus_monthly = None`.
- `extractor_system_prompt(DocumentType.APPRAISAL)` interpolates
  `NORMALIZATION_RULES` and `_FEW_SHOT_EXAMPLES`. Against
  `appraisal_informal_sqft.txt`, the pipeline returns
  `property.gross_living_area_sqft = 2400` (integer).

#### Resources

- Starter code: `03-write-extractor-system-prompt/starter/`
- [Anthropic prompt engineering: multishot prompting](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/multishot-prompting)
- [Anthropic prompt engineering: use XML tags](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/use-xml-tags)

#### 📋 Task checklist

Build NORMALIZATION_RULES, the categorical criteria, the four contrastive examples, and the two prompt-assembly functions.

- [ ] Write `NORMALIZATION_RULES` as a single string. Name the square-footage, currency, and percentage rules. Include the example pairs the structural test asserts.
- [ ] Write `_CATEGORICAL_CRITERIA` as a numbered list with the verbatim null rule as item 1. Add at least three more rules covering the base-vs-bonus-vs-commission distinction, enum + "other" + detail handling, and numeric typing.
- [ ] Write `_FEW_SHOT_EXAMPLES` as four contrastive `<example>` blocks. Cover clean, missing-bonus, informal-sqft, and sum-mismatch cases. Each block has an inline `<reasoning>` element explaining the *why*.
- [ ] Implement `extractor_system_prompt(doc_type)` and `income_verification_system_prompt()` per the assembly rules in the TODO comments.
- [ ] Run `.venv/bin/pytest tests/test_us03_prompts.py -v` and confirm all six tests pass.

*On completion:* Production prompt assembled. Compare to the reference solution on the next page, then move to Part 4 to close the consistency-validation loop.

#### Verify

```bash
.venv/bin/pytest tests/ -v
mortgage-extract fixtures/documents/income_missing_bonus.txt
```

You're done when the full test suite passes and the CLI returns
`bonus_monthly: null` for the missing-bonus paystub.

#### Troubleshooting

- **`AC-03-01: expected ≥4 numbered criteria`.** Your `_CATEGORICAL_CRITERIA`
  block has fewer than four numbered items, or the items start with `1)`
  instead of `1.` so the test's `^\s*\d+\.\s` regex doesn't match. Use the
  `\d+. ` format.
- **`AC-03-02b: example #N missing <reasoning>`.** One of the four
  `<example>` blocks has no `<reasoning>...</reasoning>`. Re-check each.
- **`bonus_monthly` is `0`, not `null`, on the missing-bonus fixture.**
  Either item 1 isn't the verbatim null rule, or your few-shot examples
  don't include the missing-bonus contrastive case. Both layers are
  needed: the rule tells the model to return null, the example shows it
  what that looks like.

#### Stretch Challenges (Optional)

- **In-prompt XML vs. prior message turns.** The few-shot examples here
  live inside the system prompt as `<example>` XML blocks. An alternative
  is embedding them as prior user/assistant message turns, which often
  nudges tool-use mimicry harder — but makes test assertions opaque, since
  your tests can no longer grep the prompt string for structure. Try
  rewriting the four examples as `messages` entries, rerun the behavioral
  tests, and decide which format suits this team's tooling.
- Add a fifth example covering a case the current four don't (e.g., a
  paystub with overtime but no commission). Confirm the test still passes —
  it only asserts ≥4.

---

## 4.10 Solution: Write the Extractor System Prompt

> 🎬 *Video on this page — no transcript was included in the export.*

### Key Takeaways

- **One normalization constant, interpolated everywhere.** A single
  `NORMALIZATION_RULES` string means "6.5% → 0.065" has exactly one answer
  across the whole pipeline.
- **The verbatim null rule goes first.** It's the heaviest lever against
  fabrication; lead with it so it sets the default for every silent field.
- **Four contrastive examples, four decisions.** Clean, missing, informal,
  mismatch — each with inline `<reasoning>` so the model learns the *why*,
  not just the format.
- **Assemble per document type.** Income prompts get the categorical
  criteria; other types don't need the base-vs-bonus disambiguation.

### Step-by-Step Solution

#### Step 1: `NORMALIZATION_RULES` is one source of truth

```python
NORMALIZATION_RULES = """\
Normalization rules. Apply BEFORE writing values into structured fields:
1. Square footage: emit an INTEGER (e.g., "about 2,400 sq ft" -> 2400; "~3,100 SF" -> 3100).
2. Currency amounts: strip "$" and commas; emit a NUMBER (e.g., "$485,000" -> 485000.0; "$1,234.56" -> 1234.56).
3. Percentage fields (interest rates, ratios): emit a DECIMAL (e.g., "6.5%" -> 0.065; "6.875%" -> 0.06875).
"""
```

#### Step 2: `_CATEGORICAL_CRITERIA` carries explicit rules, verbatim first

```python
_CATEGORICAL_CRITERIA = """\
Categorical criteria:
1. Return null for any field not explicitly stated in the document. Do not infer, default, or fabricate.
2. Base income is regularly recurring wages paid for ordinary hours. Distinguish it from bonus (irregular, performance-tied), commission (tied to sales volume), and overtime (premium hours). When ambiguous, place the value in the most specific matching field; only use `other_earnings` as a last resort.
3. When a categorical field's value is not in the listed enum, emit "other" and write the actual value into the corresponding `*_detail` field. Do not pick the "closest" enum value.
4. Numeric fields receive numbers (per the normalization rules above), not strings. If the document is ambiguous about a numeric value (e.g., a smudged digit), emit null and rely on the validator / human review path.
"""
```

Item 1 is the verbatim null rule the test asserts. Items 2–4 disambiguate
the rest of the categorical decision space.

#### Step 3: `_FEW_SHOT_EXAMPLES` carries four contrastive cases with `<reasoning>`

Each `<example>` block has `<input>`, `<reasoning>`, and `<output>`
sub-elements. The four cases together teach the model when to return null,
when to normalize an informal numeric, when to record an arithmetic
discrepancy rather than fix it, and what a clean output looks like. See
`mortgage_extractor/prompts.py` in the solution folder for the full
four-block string.

#### Step 4: Assembly functions

```python
def extractor_system_prompt(doc_type):
    if doc_type is DocumentType.INCOME_VERIFICATION:
        return income_verification_system_prompt()
    intro = (f"You are an extraction agent for a mortgage lender. The document is a "
             f"{doc_type.value} document. Call `extract_{doc_type.value}` exactly once "
             "with the structured data the document contains, or `flag_for_review` if "
             "the document is unreadable or off-topic.\n\n")
    return intro + NORMALIZATION_RULES + "\n" + _FEW_SHOT_EXAMPLES

def income_verification_system_prompt():
    intro = ("You are an extraction agent for a mortgage lender. The document is an "
             "income-verification document (W-2, paystub, employer letter, etc.). "
             "Call `extract_income_verification` exactly once with the structured "
             "data the document contains, or `flag_for_review` if the document is "
             "unreadable.\n\n")
    return intro + _CATEGORICAL_CRITERIA + "\n" + NORMALIZATION_RULES + "\n" + _FEW_SHOT_EXAMPLES
```

### Why This Transfers

The verbatim null rule does the heavy lifting against fabrication. The
contrastive examples teach the model what counts as a "stated value"
versus a silent field, what counts as normalization versus parsing, and
how to record arithmetic discrepancies rather than fix them. The single
`NORMALIZATION_RULES` constant means the same answer to "what does 6.5%
mean as a value" applies to every extractor. This three-layer pattern
fits any extraction problem where the document's silences and
ambiguities matter as much as its statements.

### Common Mistakes to Avoid (Optional)

- **Treating per-document-type `required` lists as a "completeness"
  contract.** It's tempting to require every section a document carries so
  the model "can't omit anything," then be surprised when the model
  fabricates on silent fields. The fix: every entry in `required` is a
  license to fabricate when the document is silent. Mark only what *that*
  document type genuinely carries — `["borrower", "income"]` for income
  verification, not `["borrower", "loan", "income"]`. The prompt's null
  rule and the schema's per-type narrowing work together; weaken either and
  fabrications slip through.

#### ✅ Checkpoint Q4.9 (single answer)

Consider the following scenario:

You move the verbatim null rule from item 1 of the categorical criteria down to item 4, and you keep all four contrastive examples. A teammate asks whether ordering really matters.

What's the best answer?

- **A.** Lead with the null rule — it sets the default behavior for every silent field, and the examples reinforce it rather than introduce it
- **B.** Ordering never matters; the model reads the whole prompt anyway
- **C.** Drop the rule entirely — the four examples already cover every case
- **D.** Put it last so it's the final thing the model "remembers"

*Answer in the Answer Key at the end of this file.*

---

## 4.11 Redundant-Field Validation for Arithmetic Consistency

### Developing Your Intuition About Cross-Checking the Model

A paystub lists
base pay, bonus, commission, and overtime, and it also prints a monthly
total. The line items add up to one number; the printed total says
another. Ask a model for "the monthly total" and it'll often hand you back
a clean, confident number — having quietly resolved the conflict for you.
Now you have a record that looks perfect and is wrong, and nobody knows.

The fix isn't a smarter prompt. It's **redundancy**: ask for the *same*
number by two independent paths, then compare them in code. Have the
model extract the stated total verbatim from the document, and have Python
sum the line items itself. The two should agree. When they don't, the
document is internally inconsistent — and the right move is to surface the
conflict, not pick a winner.

In the demo below, you'll watch a small validator catch a discrepancy
the model would otherwise have silently
"corrected" away.

> 💭 **Reflection R4.5**
>
> A model is asked for a single total and it returns one clean number, even when the document's own line items contradict that total.
>
> Why can't a better prompt fully solve this on its own? What does asking for the number *twice*, by two different paths, give you that one ask never can?
>
> *Model answer (derived) in the review section at the end of this file.*

### Why Redundancy Is the Trick

The validator only works because the schema asked the model to do
redundant work. If the only field were `monthly_total`, there'd be no
second number to compare against — the model could read it from anywhere
in the document (or invent it) and Python would have no way to check.

Same number, two derivation paths, surfaced separately:

- The **model** derives `stated_monthly_total` from the document text.
- **Python** derives `calculated_monthly_total` from the line items.

The two should agree. When they don't, the document is internally
inconsistent, and the validator's job is to **surface the conflict, not
resolve it.** Two more decisions make the validator trustworthy:

- **Tolerance.** Compare with `abs(calculated - stated) > tolerance`. A
  `$1.00` tolerance absorbs cent-level OCR rounding without hiding a `$500`
  mismatch.
- **The `None`-vs-`0.0` invariant.** When there are no components,
  `calculated_monthly_total` must return `None`, not `0.0`. Returning
  `0.0` makes the validator say "$0 vs stated $0 = consistent" and hides
  real bugs. `None` makes it skip the comparison, keeping the bug visible.

### Code Reference

The validator the demo builds:

```python
def validate(extraction, *, tolerance=1.00):
    discrepancies = []
    if extraction.income is not None:
        calculated = extraction.income.calculated_monthly_total
        stated = extraction.income.stated_monthly_total
        if calculated is not None and stated is not None:
            delta = round(calculated - stated, 2)
            if abs(delta) > tolerance:
                discrepancies.append(Discrepancy(
                    field="total_monthly_income",
                    calculated=round(calculated, 2),
                    stated=round(stated, 2),
                    delta=delta,
                ))
    return ValidationReport(
        consistent=not discrepancies,
        discrepancies=discrepancies,
    )
```

And the property it depends on:

```python
@property
def calculated_monthly_total(self):
    components = [
        self.base_monthly,
        self.bonus_monthly,
        self.commission_monthly,
        self.overtime_monthly,
        self.other_monthly,
    ]
    non_null = [c for c in components if c is not None]
    return sum(non_null) if non_null else None
```

You'll write both in the exercise.

#### Related Resources

- [Anthropic docs: reducing hallucinations with verification](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/reduce-hallucinations)
- [Anthropic cookbook: extracting structured JSON](https://github.com/anthropics/anthropic-cookbook/blob/main/tool_use/extracting_structured_json.ipynb)

#### ✅ Checkpoint Q4.10 (single answer)

Consider the following scenario:

You change `calculated_monthly_total` so that when every component is `None` it returns `0.0` instead of `None`. You run it on an appraisal that has no income section, whose `stated_monthly_total` is also absent (`None`).

What goes wrong?

- **A.** Nothing visible breaks here, but the invariant is now unsafe — a `0.0` calculated total can compare "consistent" against a stated `0.0` elsewhere and hide a real bug
- **B.** The validator raises a `TypeError` comparing `0.0` to `None`
- **C.** It always emits a discrepancy on income-less documents
- **D.** Nothing — `0.0` and `None` are interchangeable for this purpose

*Answer in the Answer Key at the end of this file.*

#### ✅ Checkpoint Q4.11 (select all that apply)

You're designing a redundant-field consistency check for any line-itemized total.

Which design choices make the check trustworthy?

(Select all that apply.)

- **A.** Extract the stated total verbatim *and* compute the sum of line items independently, then compare the two
- **B.** Compare with a tolerance rather than strict equality
- **C.** Surface the conflict as a discrepancy rather than auto-correcting it
- **D.** When the two disagree, trust the model's stated total and overwrite the sum

*Answer in the Answer Key at the end of this file.*

---

## 4.12 Exercise: Validate Mathematical Consistency

> Picking up from Part 3: your pipeline now extracts structured records,
returns null when documents are silent, and normalizes informal numerics.
The last gap is the validator that catches the silent failure case — a
paystub whose stated total doesn't equal the sum of its components. Today
those documents land in the underwriter's queue with bad arithmetic. This
is where you close that gap.

### What You're Learning Here

The skill here is enforcing arithmetic consistency through redundant
fields. The mental model from the demo: for every line-itemized total,
pull two values — `calculated` from the per-component fields in Python,
and `stated` from the document verbatim through the model. The two should
agree. When they don't, surface the discrepancy as a `Discrepancy` record
rather than silently picking a winner.

The absent-vs-zero distinction is load-bearing: an income-less appraisal
must report `calculated = None`, not `0.0`, so the validator skips the
comparison instead of confidently confirming "$0 vs stated $0."

Ground it in one document: the sum-mismatch paystub in
`fixtures/documents/income_sum_mismatch.txt`. Base monthly is $5,416.67,
commission $2,140.00, bonus $1,250.00, overtime $385.50, other $450.00 —
the sum is $9,642.17. Stated monthly total: $10,892.17. The document says
one number; the line items say another. The validator's job is to flag
that gap before the loan moves to underwriting.

### Now Apply It to the Income Sum and the Stated Total

You finished Part 3 with a pipeline that returns structured records. Now
you make the records auditable.

#### What You'll Build

Two functions: `Income.calculated_monthly_total` (the property that sums
the line items) in `mortgage_extractor/models.py`, and
`validate(extraction, *, tolerance)` in `mortgage_extractor/validator.py`.

#### Requirements

- `Income.calculated_monthly_total` returns the sum of the five
  `*_monthly` fields, ignoring any that are `None`. Returns `None` (not
  `0.0`) when every component is `None`.
- `validate(extraction)` returns a `ValidationReport(consistent,
  discrepancies)`. `consistent` is `True` when the report has no
  discrepancies.
- A `Discrepancy(field, calculated, stated, delta)` is added when
  `extraction.income` has both a `calculated_monthly_total` and a
  `stated_monthly_total` and `abs(calculated - stated)` exceeds the
  tolerance.
- The default tolerance is `DEFAULT_TOLERANCE_USD = 1.00` (from
  `config.py`), overridable per call via the `tolerance` keyword.
- Against `fixtures/documents/income_sum_mismatch.txt`, the report is
  `consistent=False` with one discrepancy on `total_monthly_income`.
- Against a clean extraction, the report is `consistent=True`.

#### Resources

- Starter code: `04-validate-mathematical-consistency/starter/`
- [Anthropic docs: reducing hallucinations with verification](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/reduce-hallucinations)

#### 📋 Task checklist

Implement the property, the validator, and confirm the full test suite passes.

- [ ] Open `mortgage_extractor/models.py` and implement `Income.calculated_monthly_total`. Build a list of the five `*_monthly` component values, filter out `None`, and return `sum(filtered)` if anything's left or `None` if the list is empty. Do not return `0.0` for the empty case.
- [ ] Open `mortgage_extractor/validator.py` and implement `validate(extraction, *, tolerance=DEFAULT_TOLERANCE_USD)`. Compare `calculated` and `stated`, emit a `Discrepancy` when the diff exceeds tolerance, and return the `ValidationReport`.
- [ ] Run `.venv/bin/pytest tests/test_us04_validator.py -v` and confirm every test passes.
- [ ] Run the full suite and lint checks `.venv/bin/pytest tests/ -v && .venv/bin/mypy mortgage_extractor/ && .venv/bin/ruff check mortgage_extractor/ tests/`.
- [ ] Run the CLI on the sum-mismatch fixture `mortgage-extract fixtures/documents/income_sum_mismatch.txt; echo $?`. The exit code is `1`.

*On completion:* The validator is in place — you now have a working mortgage-document extraction pipeline end-to-end. Compare against the reference solution on the next page.

#### Verify

```bash
.venv/bin/pytest tests/ -v
mortgage-extract fixtures/documents/income_sum_mismatch.txt; echo "exit: $?"
```

You're done when every test passes and the CLI exit code on the
sum-mismatch fixture is `1`.

#### Troubleshooting

- **`test_ac_04_02_default_tolerance_is_one_dollar` fails on a
  `$4,501.00 vs stated $4,500.00` case.** The tolerance comparison should
  be `delta > tolerance` (strict greater-than is right), but the rounding
  is off. The reference uses `delta = round(calculated - stated, 2)` so
  cent-level rounding doesn't pile up.
- **The clean extraction trips a discrepancy of one cent.** This is exactly
  why the default tolerance is `$1.00`, not `0.0`. Cent-level OCR rounding
  (a `$4,500.00` document showing up as `$4,499.99` after a PDF pass) would
  otherwise produce false positives. If you set `tolerance=0.0` in a test,
  expect to see them.
- **`AssertionError: report.discrepancies != []` on an income-less
  appraisal.** Your `calculated_monthly_total` returns `0.0` instead of
  `None` for the empty-components case. The validator's
  `if calculated is not None and stated is not None` guard depends on
  `None` to skip the comparison.

#### Stretch Challenges (Optional)

- Add a second consistency check: loan applications with itemized closing
  costs. Add `closing_costs_calculated` and `closing_costs_stated` to the
  schema, then extend `validate()` to emit a discrepancy on that pair too.
- Add a percentage-based tolerance mode (e.g., 0.1% of the stated total)
  as an alternative to the absolute-dollar default. The validator picks
  whichever is larger, so large totals get a proportional tolerance.

---

## 4.13 Solution: Validate Mathematical Consistency

<details>
<summary>🎬 Video transcript (auto-generated captions)</summary>

In the last exercise, we told the model to record a sum that does not add up and not to silently fix it. In this final exercise, we build the thing that actually catches that mismatch, the math consistency value data, and the idea is redundancy. The model gives us the line items and the stated total. We add up the line items ourselves in Python and compare. It starts in the models.py file, so let's add the sum first. The calculated monthly total property adds up the monthly income components, and there is one subtle line that matters a lot. Let me add it. We sum the components that are actually present, skipping the nulls. Here is the subtle part. If every component is null, we return null, not zero. Because an appraisal with no income section has not earned zero. It simply said nothing. Returning zero there would let a document with no income pass a confident match. Null keeps absent and zero apart. Also, notice, we sum only the five monthly fields. The year-to-date bonus is deliberately left out because mixing a yearly number into a monthly total would make every clean paystub look broken. Now, the validator itself in the validator.py file. Let me switch over and add the validator function. There are three guards in order. First, does this document even have an income section? Second, do we have both halves, the calculated sum and the stated total, and third, is the gap bigger than R tolerance? The tolerance is the careful bit. The default is $1. It uses a strict greater than. A gap of exactly $1 still passes. Small enough to catch a real arithmetic error, lose enough to forgive a cent of rounding from the document scan. When all three guards hold, we record a discrepancy, and report comes back not consistent. Let's run the whole suit now because this is the last piece. All 25 pass, the entire pipeline is now complete, schema, two-pass extraction, the prompt and the validator. Let's see it in a real document. This is the pace sub whose numbers do not add up. The line items add up about $9,600, but the stated total says 10,800. The validator flags it, names the field, and the command exits with code one. Exactly the anomaly we wanted to surface before it reaches an underwriter. Let's step back and look at what we have achieved. We designed a schema that never forces a fabrication, drove it through a two-pass pipeline that classifies then extracts with a guaranteed tool call. We wrote a layered prompt that teaches Null Vs zero and tells the model to surface conflicts, not hide them, and we closed the loop with a validator that checks the model's math against itself. You now have a production-shaped extraction pipeline, typed, honest, about what it does not know and self-checking. The same shape carries straight over to claims, invoices, and intake forms.

</details>

### Key Takeaways

- **`None` is not `0.0`.** "No components to sum" and "the components
  summed to zero" are different facts. The `else None` is what keeps the
  validator from confidently passing income-less documents.
- **Three guards, in order.** Has an income section → both halves present →
  delta exceeds tolerance. Only then is it a real discrepancy.
- **Strict `>` on the tolerance.** A `$1.00` default should let a `$1.00`
  delta through as consistent; `>=` would flip that.
- **You've built the whole pipeline.** Schema, two-pass orchestration,
  production prompt, and now the validator that makes the output
  auditable — all four parts now run together end-to-end.

### Step-by-Step Solution

#### Step 1: `Income.calculated_monthly_total` enforces the None-vs-zero invariant

```python
@property
def calculated_monthly_total(self) -> float | None:
    components = [
        self.base_monthly,
        self.bonus_monthly,
        self.commission_monthly,
        self.overtime_monthly,
        self.other_monthly,
    ]
    non_null = [c for c in components if c is not None]
    return sum(non_null) if non_null else None
```

The critical line is the `else None`: if every component is `None`, the
property returns `None`, not `0.0`. That's what makes the validator's
skip-when-either-side-is-None guard work correctly on income-less
appraisals.

#### Step 2: `validate()` diffs calculated vs stated and emits a Discrepancy on mismatch

```python
def validate(extraction, *, tolerance=DEFAULT_TOLERANCE_USD):
    discrepancies = []

    if extraction.income is not None:
        calculated = extraction.income.calculated_monthly_total
        stated = extraction.income.stated_monthly_total
        if calculated is not None and stated is not None:
            delta = round(calculated - stated, 2)
            if abs(delta) > tolerance:
                discrepancies.append(Discrepancy(
                    field="total_monthly_income",
                    calculated=round(calculated, 2),
                    stated=round(stated, 2),
                    delta=delta,
                ))

    return ValidationReport(
        consistent=not discrepancies,
        discrepancies=discrepancies,
    )
```

Three guards in order: `extraction.income is not None`, then
`calculated is not None and stated is not None`, then
`abs(delta) > tolerance`. The strict `>` lets exactly-`$1.00` deltas
through as consistent; `>=` would flip that.

#### Step 3: Wire it into the CLI

`__main__.py` (provided in Part 2's scaffold) was already calling
`validate()`; it just had nothing to compute against. With Part 4's bodies
in place, the CLI now returns the validation report with real
discrepancies for inconsistent documents:

```bash
mortgage-extract fixtures/documents/income_sum_mismatch.txt; echo $?
```

Exit code `1` for inconsistent. The JSON `validation` block names the
discrepancy with calculated, stated, and delta.

### Why This Transfers

The validator enforces mathematical consistency through redundant-field
design. The model emits both the line items and the stated total; Python
sums the line items independently; the diff catches what the model would
have silently corrected. The `None`-not-`0.0` invariant keeps absent-vs-
zero distinct, and the `$1.00` tolerance lets cent-level OCR rounding
through without hiding dollar-level mismatches. This pattern fits
anywhere the source document and the structured extraction can be
cross-checked through redundancy, such as invoice line items against invoice totals.

### Common Mistakes to Avoid (Optional)

- **Summing across monthly and YTD fields.** It's tempting to also include
  `bonus_ytd` in the sum because "more components is more accurate." In
  practice, mixing `base_monthly` with `bonus_ytd` produces a number with
  no meaningful relationship to `stated_monthly_total`, which is monthly.
  The validator then surfaces discrepancies that aren't there — every clean
  paystub looks inconsistent because the sum includes year-to-date numbers
  that dwarf the monthly total. Stick to the five `*_monthly` fields.
  `bonus_ytd` exists for downstream consumers that care about year-to-date
  trends; it doesn't belong in the consistency sum.

#### ✅ Checkpoint Q4.12 (single answer)

Consider the following scenario:

A clean paystub extracts with `calculated_monthly_total = 4500.00` and `stated_monthly_total = 4500.00`. After a PDF re-conversion, the same document extracts as `4499.99` vs `4500.00`. Your default tolerance is `$1.00`.

What does `validate()` report in each case, and why?

- **A.** Both report `consistent=True` — the `$0.01` drift is within the `$1.00` tolerance, so it's absorbed rather than flagged
- **B.** The first reports consistent; the second reports a discrepancy of `$0.01`
- **C.** Both report a discrepancy because the two values differ at all
- **D.** Both report inconsistent because you should use `tolerance=0.0`

*Answer in the Answer Key at the end of this file.*

---

## 4.14 When To Use These Patterns

### A Decision Framework for the Four Patterns

The mortgage pipeline used all four patterns together. Here's how to decide when to reach for
each on your next extraction problem.

**1. Resilient schema** (nullable unions, `enum + "other" + detail`,
per-document-type `required`)

- *Reach for it when:* "the document was silent" and "the document said
  zero" are different facts, and a fabricated value would do real damage.
- *Strengths:* stops fabrication at its source; one schema serves many
  document shapes; categorical value spaces grow without redeploys.
- *Cost:* requires up-front thought about every field's kind of absence.
- *Skip it when:* the output is genuinely free-form and you don't need
  typed fields at all.

**2. Two-pass tool choice** (forced classify, `any` extract with an escape
hatch)

- *Reach for it when:* one input could be several document types, each
  needing a different extractor, and you need a clean bail-out for inputs
  you can't handle.
- *Strengths:* reliable routing; structured output guaranteed; a graceful
  path for unreadable inputs.
- *Cost:* two API calls instead of one.
- *Skip it when:* there's only one document type and no routing decision —
  a single forced pass is simpler.

**3. Contrastive few-shot prompt** (verbatim null rule, contrastive
examples with `<reasoning>`, shared normalization)

- *Reach for it when:* the schema is right but the model still misbehaves
  on edges — informal numerics, ambiguous categories, silent fields.
- *Strengths:* fixes behavior the schema can't express; teaches decisions,
  not just shape.
- *Cost:* examples consume tokens and need maintenance as cases evolve.
- *Skip it when:* one clear rule would solve the problem — don't paper over
  it with ten examples.

**4. Redundant-field validation** (`calculated` vs `stated`, tolerance,
`None`-not-`0.0`)

- *Reach for it when:* the same fact appears by two independent paths (line
  items and a stated total) so you can cross-check in code.
- *Strengths:* catches errors the model would silently "correct"; turns
  extraction into something auditable.
- *Cost:* only works where the document carries redundancy to exploit.
- *Skip it when:* there's no second derivation to compare against — invest
  in review or human-in-the-loop instead.

Most production extraction systems use a mix of all four: shape the
contract with the schema, route with tool choice, correct behavior with
the prompt, and cross-check the result with validation.

#### ✅ Checkpoint Q4.13 (matching)

Match each situation to the pattern that best addresses it.

**Pattern options:** `Redundant-field validation` · `Resilient schema` · `Contrastive few-shot prompt` · `Two-pass tool choice`

| # | Situation | Pattern |
|---|---|---|
| 1 | A field is frequently absent in real documents, and you must not let the model invent a value when it's missing | ______ |
| 2 | A categorical field's set of valid values will keep growing over time, and you don't want to redeploy the schema each time | ______ |
| 3 | One input could be any of several document types, each needing a different extractor, plus a clean bail-out for unreadable inputs | ______ |
| 4 | A pipeline step must return a structured routing decision and never free text | ______ |
| 5 | The schema is right, but the model still echoes "about 2,400 sq ft" as a string instead of the integer 2400 | ______ |
| 6 | A document states a total that disagrees with the sum of its own line items, and the model "fixes" it silently | ______ |

*Answer in the Answer Key at the end of this file.*

---

## Exercise & Reflection Review

The four exercises build one package, `mortgage_extractor`. Each part leaves the tests passing.

### Exercise 1 — Design the Resilient Extraction Schema (`01-design-resilient-extraction-schema/starter/`)

**Goal.** Write `schema.py` (the canonical schema plus a nullable-field walker) and `tools.py` (four tool definitions plus per-document-type `required` lists).

**Steps and why:**

1. **Define the enum constants `PROPERTY_TYPES`, `OCCUPANCY_TYPES`, and `LOAN_PURPOSES`, each ending in `"other"`.**
   - *Why:* `"other"` is the legal escape hatch when a document names a category the schema doesn't know (for example "Earth-Sheltered").
2. **Build `mortgage_data_schema()` using the three idioms on purpose:**
   - plain `type` for fields that are always present (`full_name`, `address`, `loan.amount` are required in their sub-objects);
   - nullable unions for often-absent fields (`coborrower_name`, `hoa_dues_monthly`, `bonus_ytd`);
   - `enum + "other" + *_detail` for categories.
   - `occupancy_type` uses **both** nullable and enum: it can be silent *and* its value space can grow.
3. **Keep the top-level `required` to `borrower`, `property`, and `loan`. `income` is not required.**
   - *Why:* every `required` entry is a license to fabricate when the document is silent.
4. **Write `list_nullable_fields`** as a recursive walk over `properties` that returns dotted paths of leaves whose `type` list contains `"null"`.
5. **In `tools.py`, narrow `required` per document type:**
   - loan application → `borrower`, `property`, `loan`;
   - appraisal → `property`;
   - income verification → `borrower`, `income`;
   - `OTHER` → raises `ValueError`.

**Verify.** `.venv/bin/pytest tests/test_us01_schema.py -v` → all five `test_ac_01_*` tests pass.

**Common bugs** (from the course's troubleshooting):

| Symptom | Fix |
|---|---|
| `'other' not in property_type enum` | Add `"other"` to the enum. |
| `income.bonus_ytd` missing from the nullable paths | Either the field isn't `["number","null"]`, or the walker doesn't recurse into nested objects. |
| `KeyError: 'amount'` | `loan.required` must include `"amount"`. Required is set at the sub-object level. |
| The model fabricates `loan.amount = 0` on income documents | You put every section in the top-level `required`. Narrow it per document type instead. |

### Exercise 2 — Orchestrate Two-Pass Tool Choice (`02-orchestrate-two-pass-tool-choice/starter/`)

**Goal.** Build `Pipeline.classify_document`, `Pipeline.extract`, `Pipeline.run`, and `_single_tool_use_block` in `pipeline.py`.

**Steps and why:**

1. **Pass 1 — classify with a forced tool:** `tool_choice={"type":"tool","name":"classify_document"}`.
   - *Why:* a routing step must never return prose.
2. **Pass 2 — extract with `tool_choice={"type":"any"}` over two tools:** `[doc_type_extractor(doc_type), flag_for_review()]`.
   - *Why:* the model must call *some* tool but may bail out.
   - With only one tool, `"any"` collapses to forced, so the escape hatch is what makes `"any"` meaningful.
3. **Dispatch on `block.name`:**
   - `flag_for_review` → raise `FlaggedForReviewError(reason)`;
   - an unexpected name → raise `ExtractionError`;
   - otherwise → `MortgageExtraction.model_validate(block.input)`.
4. **Guard `DocumentType.OTHER` in both `run()` and `extract()`**, so callers who invoke `extract()` directly still get `UnsupportedDocumentTypeError`.
5. **In `_single_tool_use_block`, filter `response.content` for `ToolUseBlock`** and never read the text. Narrow by name when `expected_name` is given.

**Verify.**

```bash
.venv/bin/pytest tests/test_us01_schema.py tests/test_us02_pipeline.py -v
mortgage-extract fixtures/documents/appraisal_informal_sqft.txt
```

The CLI should print JSON. (Note: the task list says "six tests" in `test_us02_pipeline.py`, while the requirements name AC-02-01 to AC-02-05. Count what your run reports.)

**Common bugs:**

| Symptom | Fix |
|---|---|
| "Response contained no tool_use block" | `tool_choice` was `"auto"` or omitted. |
| "expected ≥2 tools, got 1" | Register `flag_for_review()` as well. |
| `OTHER` not rejected | The guard must come *before* the API call. |

### Exercise 3 — Write the Extractor System Prompt (`03-write-extractor-system-prompt/starter/`)

**Goal.** Build `prompts.py` with `NORMALIZATION_RULES`, `_CATEGORICAL_CRITERIA`, `_FEW_SHOT_EXAMPLES`, and the two prompt-assembly functions.

**Steps and why:**

1. **`NORMALIZATION_RULES` is one string** with three rules:
   - square feet → integer (`"2,400"` → `2400`);
   - currency → number with `$` and commas stripped;
   - percent → decimal (`"6.5%"` → `0.065`).
   - *Why:* every extractor then gives the same answer to the same question.
2. **`_CATEGORICAL_CRITERIA` is a numbered list (`1.` style) whose item 1 is exactly:** "Return null for any field not explicitly stated in the document. Do not infer, default, or fabricate."
   - *Why:* this verbatim null rule is the biggest lever against fabrication, so it goes first.
   - Further items cover base vs. bonus/commission/overtime, `"other"` + detail, and numeric typing.
3. **Write four `<example name=…>` blocks — clean, missing, informal, mismatch — each with `<input>`, `<reasoning>`, and `<output>`.**
   - *Why:* examples teach the format; the reasoning teaches the rule.
4. **Assemble the prompts:**
   - income prompt = intro + criteria + normalization + examples;
   - other document types = intro + normalization + examples.

**Verify.** `.venv/bin/pytest tests/ -v`, then `mortgage-extract fixtures/documents/income_missing_bonus.txt` → `bonus_monthly: null`. The appraisal fixture should give `gross_living_area_sqft = 2400` as an integer.

**Common bugs:**

| Symptom | Fix |
|---|---|
| "expected ≥4 numbered criteria" | Use `1.` rather than `1)`. The test regex is `^\s*\d+\.\s`. |
| An example is missing `<reasoning>` | Add one to every block. |
| `bonus_monthly` comes back as `0` | The null rule isn't verbatim item 1, or the missing-bonus example is absent. Both layers are needed. |

### Exercise 4 — Validate Mathematical Consistency (`04-validate-mathematical-consistency/starter/`)

**Goal.** Implement `Income.calculated_monthly_total` in `models.py` and `validate()` in `validator.py`.

**Steps and why:**

1. **Sum the five `*_monthly` fields, ignoring `None`. If every one is `None`, return `None`, not `0.0`.**
   - *Why:* returning `0.0` would let "$0 vs. $0" pass as consistent and hide bugs.
2. **Apply three guards in order:**
   - `income is not None`;
   - both `calculated` and `stated` are not `None`;
   - `abs(round(calculated - stated, 2)) > tolerance`, with `DEFAULT_TOLERANCE_USD = 1.00`.
   - The strict `>` lets an exact $1.00 difference count as consistent.
3. **Emit a `Discrepancy(field="total_monthly_income", calculated, stated, delta)`.** Set `consistent = not discrepancies`.

**Key fixture.** In `income_sum_mismatch.txt`, the line items sum to $9,642.17 but the stated total is $10,892.17. That gives `consistent=False` with one discrepancy.

**Verify.**

```bash
.venv/bin/pytest tests/ -v
mortgage-extract fixtures/documents/income_sum_mismatch.txt; echo "exit: $?"
```

The exit code should be `1`. Also run `mypy` and `ruff` as listed in the task list.

**Common bugs:**

| Symptom | Fix |
|---|---|
| False positives from rounding | Use the `round(…, 2)` delta. |
| One-cent false positives | The tolerance is too small (that's why it is $1.00). |
| A discrepancy reported on an income-less appraisal | The property returns `0.0` instead of `None`. |
| Every clean paystub looks inconsistent | `bonus_ytd` was added to the sum. Monthly fields only. |

**Connection to the final project (all four parts).** This is **System 2**. You'll run three replays:

- `appraisal_informal_sqft.txt` — normalization;
- `income_missing_bonus.txt` — null, not invented;
- `income_sum_mismatch.txt` — consistency discrepancy.

The rubric asks you to explain, from your own output, why a missing field came back as null rather than fabricated. The answer is the combination of the nullable schema, the narrowed `required` list, and the verbatim null rule.

### Reflection prompts — model answers

**R4.1** (page 4.1): *Think about a document-heavy workflow you've seen — invoices, forms, contracts, medical records, anything where structured fields get pulled out of messy source text by a person or a script. Where in that workflow would a single wrong value do the most damage downstream? And how would anyone even notice it had gone wrong?*

**Derived answer:** The most damaging spot is a numeric field that gates a decision downstream: a loan amount, an income figure, or an invoice total feeding a payment. A wrong value there changes an approval, a price, or a payout, and every later step trusts it. Usually nobody notices at extraction time, because a plausible wrong number looks exactly like a right one. It surfaces later, as a customer complaint, a reconciliation failure, or an audit finding. That is why the lesson pushes for safeguards that flag problems *before* a person sees the record: a schema that allows "not stated," and validators that cross-check numbers.

**R4.2** (page 4.2): *A schema marks a field `required`, and the source document is silent on it. The model fills in a plausible value anyway. In your own words, why is that more dangerous than the model leaving the field blank or erroring out? Where would a fabricated-but-plausible value surface first — and who would catch it?*

**Derived answer:** A blank field or an error is honest: it tells you something is missing, and your code or a reviewer can act on it. A fabricated but plausible value is silent. It passes type checks, looks normal, and flows into decisions as if the document had said it. It would most likely surface downstream, for example in underwriting or billing, possibly weeks later, and probably be caught by a human comparing against the source or by a customer, not by the system. Marking the field `required` is what created the pressure to invent, which is why the course calls every `required` entry "a license to fabricate."

**R4.3** (page 4.5): *Imagine a pipeline step whose only job is to decide which of three buckets a document belongs in. The model returns a friendly paragraph explaining its reasoning instead of a structured answer. Why is that a failure for this step, even though the paragraph might be completely correct? What would you rather the step had been forced to return?*

**Derived answer:** The step's consumer is code, not a person. A paragraph, even a correct one, cannot be routed reliably: the code would have to parse prose to find the bucket, which is brittle, and the next document may phrase it differently. The step should have been forced to return a structured tool call, using `tool_choice={"type":"tool","name":"classify_document"}`, with the bucket as a typed field (and a reason field for logging). That guarantees a machine-readable decision every time.

**R4.4** (page 4.8): *A paystub doesn't mention a bonus at all. One extractor returns `bonus: 0`; another returns `bonus: null`. Both look reasonable. Which one is correct, and why does the difference matter to whoever reads the record downstream?*

**Derived answer:** `null` is correct. The document didn't state a bonus, so the honest answer is "not reported." `0` asserts a fact the document never made: that the borrower earned zero bonus. Downstream, a reader would treat `0` as verified information (for example, in an income calculation), while `null` tells them the value is unknown and may need checking. The course's missing-bonus example makes the same point: "zero earned" and "zero reported" are different facts.

**R4.5** (page 4.11): *A model is asked for a single total and it returns one clean number, even when the document's own line items contradict that total. Why can't a better prompt fully solve this on its own? What does asking for the number *twice*, by two different paths, give you that one ask never can?*

**Derived answer:** A prompt can only ask the model to behave well. It can't give you an independent way to check the answer. When the document contradicts itself, a model asked for one total has to pick a number, and it may silently "correct" the conflict. Asking twice, by two different paths, gives you a cross-check you control:

- the model copies the stated total verbatim from the document;
- Python sums the extracted line items itself.

If the two numbers disagree beyond a tolerance, the document is internally inconsistent. You surface that as a discrepancy instead of letting one number hide it. That is verification, not trust.

---

## Answer Key

All answers below are **Official**: they come from the answer flags (`is_correct` / `correct_answer`) in the quiz data of the export.

| # | Page | Type | Question (short) | Answer | Status |
|---|---|---|---|---|---|
| Q4.1 | 4.2 | Single | Which idiom best models the `bonus_monthly` field so the model can say "the bonus line was present but empty" without inventing a number? | A | Official |
| Q4.2 | 4.2 | Multi | Which of the following are good reasons to keep a field *out* of `required`? | A, B, D | Official |
| Q4.3 | 4.4 | Multi | Which of the following design choices help the model avoid fabricating values when a document is silent? | A, B, C | Official |
| Q4.4 | 4.5 | Single | Which `tool_choice` setting guarantees the model returns a structured classification every time? | A | Official |
| Q4.5 | 4.5 | Single | With `tool_choice=any` and only the extractor registered, is the escape hatch just "extra code"? | A | Official |
| Q4.6 | 4.7 | Single | The model calls `flag_for_review` on the extraction pass. What should `Pipeline.extract` do next? | A | Official |
| Q4.7 | 4.8 | Single | What's the most likely reason the examples aren't preventing this? | A | Official |
| Q4.8 | 4.8 | Multi | Which of the following belong in the prompt to stop the model from fabricating and to teach it the right decisions? | A, B, C | Official |
| Q4.9 | 4.10 | Single | Does moving the verbatim null rule from item 1 to item 4 matter? | A | Official |
| Q4.10 | 4.11 | Single | `calculated_monthly_total` returns `0.0` instead of `None` on an income-less appraisal. What goes wrong? | A | Official |
| Q4.11 | 4.11 | Multi | Which design choices make the check trustworthy? | A, B, C | Official |
| Q4.12 | 4.13 | Single | What does `validate()` report in each case, and why? | A | Official |
| Q4.13 | 4.14 | Matching | Match each situation to the pattern that best addresses it. | 1→Resilient schema; 2→Resilient schema; 3→Two-pass tool choice; 4→Two-pass tool choice; 5→Contrastive few-shot prompt; 6→Redundant-field validation | Official |

### Official feedback for every option

**Q4.1** — Consider the following scenario: You're extracting from paystubs. Every paystub has a base-pay section, but only some employees earn a bonus, and when there's no bonus the paystub simply has a "Bonus" line with the amount left blank. Which idiom best models the `bonus_monthly` field so the model can say "the bonus line was present but empty" without inventing a number?

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | A nullable union: `type: ["number", "null"]`, left out of `required` | ✅ | Correct! The bonus line is structurally present but its value can be unstated, which is exactly what the nullable union expresses. The model writes `null` for "present but empty" instead of guessing a number, and leaving it out of `required` means it's never forced to fabricate. |
| B | A plain `type: "number"` listed in `required` | — | Marking `bonus_monthly` required tells the model the field is always present — so on a no-bonus paystub it will invent a number rather than admit the value was blank. Required is a license to fabricate when the document is silent. |
| C | An `enum: ["low", "high", "other"]` with a `bonus_detail` sibling | — | Enum + "other" + detail is for categorical fields whose value space grows over time. A bonus amount is a number, not a category, so this idiom doesn't fit. |
| D | Leave the field out of the schema entirely | — | Dropping the field means you can never capture a bonus when one *is* stated. You want to model the field and let its value be `null` when the line is blank. |

**Q4.2** — You're deciding which fields belong in a sub-object's `required` list. Which of the following are good reasons to keep a field *out* of `required`? (Select all that apply.)

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | The field is frequently absent in real documents of this type | ✅ | Correct! If the field is often genuinely absent, requiring it forces the model to fabricate a value whenever the document is silent. |
| B | The field only appears on some document types, not all of them | ✅ | Correct! A field that only some document types carry (like an income section) belongs in a per-document-type required list, not the shared one — otherwise income-less documents get a fabricated income. |
| C | A downstream consumer would find the field convenient to always have | — | Convenience for the consumer is not a reason to require a field. If the document doesn't reliably state it, requiring it just trades a missing value for a fabricated one — which is worse. |
| D | The field is sometimes present in the document but with a blank value | ✅ | Correct! "Present but blank" is the nullable-union case. Keep it out of `required` and let the model write `null` rather than invent a value. |

**Q4.3** — In this exercise you designed a schema and its tool definitions. Which of the following design choices help the model avoid fabricating values when a document is silent? (Select all that apply.)

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | Narrowing the top-level `required` per document type with `doc_type_extractor` | ✅ | Correct! An appraisal that requires only `property` never forces the model to invent a `loan` or `income` section it doesn't carry. |
| B | Using nullable unions for fields that are frequently absent | ✅ | Correct! A nullable union lets the model write `null` for "not stated" instead of guessing a value to satisfy the schema. |
| C | Ending every categorical enum with `"other"` and pairing it with a `*_detail` field | ✅ | Correct! The "other" sentinel plus the detail field give the model a legal place to put a value outside the enum, instead of forcing the nearest wrong category. |
| D | Adding every section to the shared top-level `required` list for completeness | — | This is the trap. A shared `required` list that includes every section makes the model fabricate the sections a given document type doesn't carry. Required is a license to fabricate, not a completeness guarantee. |

**Q4.4** — Consider the following scenario: Your pipeline's first pass must classify each document into exactly one type and must never return prose. You register a single `classify_document` tool. Which `tool_choice` setting guarantees the model returns a structured classification every time?

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | `tool_choice={"type": "tool", "name": "classify_document"}` | ✅ | Correct! The forced, named-tool form removes the model's option to answer in text. It must call `classify_document` and return a structured tool_use block. |
| B | `tool_choice="auto"` | — | With `auto` the model may decide the tool isn't needed and reply in plain text — exactly the failure mode a routing pass can't tolerate. |
| C | Omit `tool_choice` entirely | — | Omitting `tool_choice` defaults to `auto`, which leaves the model free to return text instead of calling the tool. |
| D | `tool_choice={"type": "any"}` | — | With a single tool registered, `"any"` collapses to forcing that tool, so it would actually work here — but `"any"` is meant for the two-or-more-tools case. The clearest, most intention-revealing choice for a single-tool forced pass is the named-tool form. |

**Q4.5** — You set `tool_choice={"type": "any"}` on your extraction pass but register only the doc-type extractor tool. A teammate says the escape hatch is "extra code that doesn't change anything." Are they right, and why?

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | Right *as written* — with one tool, `"any"` behaves identically to forced; the escape hatch is what makes `"any"` meaningful | ✅ | Correct! Until a second tool exists, `"any"` just forces the one tool, so the teammate is right about the current code. Adding `flag_for_review` is exactly what gives the model a real choice and makes `"any"` load-bearing. |
| B | Wrong — `"any"` always lets the model choose to return text | — | `"any"` never allows free text; it always forces *some* tool call. The issue is that with one tool there's nothing to choose between. |
| C | Wrong — `"any"` with one tool raises an error | — | It doesn't error. `"any"` with one tool runs fine; it just behaves the same as forcing that tool. |
| D | Right, but only because two tools make the call slower | — | Latency isn't the point. The point is that `"any"` only expresses a real choice once there are at least two tools to choose between. |

**Q4.6** — Consider the following scenario: On the extraction pass, the model calls `flag_for_review` instead of the doc-type extractor, because the document is unreadable. Your `_single_tool_use_block` returns that block. What should `Pipeline.extract` do next?

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | Detect `block.name == "flag_for_review"` and raise `FlaggedForReviewError` with the model's reason | ✅ | Correct! `flag_for_review` is the model's signal that the document can't be extracted, so you surface it as `FlaggedForReviewError` carrying the reason — not as a generic extraction error. |
| B | Pass `block.input` straight into `MortgageExtraction.model_validate` | — | The `flag_for_review` input doesn't match the extraction schema, so validating it would raise a confusing error. Check `block.name` first and route the escape hatch to `FlaggedForReviewError`. |
| C | Retry the extraction with `tool_choice` forced to the doc-type extractor | — | Forcing the extractor would strip the model of the escape hatch it just used for a good reason — the document is unreadable. Forcing a structured answer here just produces fabricated data. |
| D | Ignore the block and return an empty `MortgageExtraction` | — | Silently returning an empty record hides the fact that the document needs human attention. The escape hatch exists precisely so this case is visible downstream. |

**Q4.7** — Consider the following scenario: Your prompt has four few-shot examples, and all four are clean, complete paystubs with every field present. In production, the model still writes `bonus: 0` when a paystub omits the bonus. What's the most likely reason the examples aren't preventing this?

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | The examples are uniform, not contrastive — none of them shows a silent field resolving to `null` | ✅ | Correct! Uniform examples teach the output *format* but not the *decisions*. Without an example that shows a missing field becoming `null`, the model has no demonstration of the behavior you want on silent fields. |
| B | Four examples is too many; the model averages them together | — | The count isn't the problem — the model doesn't "average" examples. The problem is that all four show the same easy case, so none demonstrates the missing-field decision. |
| C | The examples are in the wrong order | — | Ordering is a minor effect at most. The real gap is that no example is contrastive — none shows a silent field resolving to `null`. |
| D | The schema must be marking `bonus` as required | — | A required field would indeed push toward fabrication, but the scenario is about the *examples*. Even with a nullable schema, uniform examples won't teach the null decision; you need a contrastive missing-field example. |

**Q4.8** — You're assembling the three layers of leverage into one extractor prompt. Which of the following belong in the prompt to stop the model from fabricating and to teach it the right decisions? (Select all that apply.)

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | A verbatim rule, placed first: "Return null for any field not explicitly stated. Do not infer, default, or fabricate." | ✅ | Correct! The verbatim null rule is the single heaviest lever against fabrication, and putting it first sets the default behavior for every silent field. |
| B | Contrastive examples covering clean, missing, informal, and mismatch cases | ✅ | Correct! Contrastive examples teach the decisions — when to null, when to normalize, when to record a conflict — not just the output shape. |
| C | An inline `<reasoning>` block inside each example explaining the *why* | ✅ | Correct! The model attends to the reasoning while generating, even though it only emits the output. Reasoning is what turns an example from "here's a shape" into "here's a rule." |
| D | A line instructing the model to set its own temperature to 0 | — | Temperature is a request parameter you control in code, not something the prompt text sets. It also isn't what teaches the null/normalize decisions. |

**Q4.9** — Consider the following scenario: You move the verbatim null rule from item 1 of the categorical criteria down to item 4, and you keep all four contrastive examples. A teammate asks whether ordering really matters. What's the best answer?

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | Lead with the null rule — it sets the default behavior for every silent field, and the examples reinforce it rather than introduce it | ✅ | Correct! The null rule is the heaviest single lever against fabrication. Leading with it establishes the default the examples then demonstrate. Burying it makes the silent-field behavior depend entirely on the examples carrying it. |
| B | Ordering never matters; the model reads the whole prompt anyway | — | The model does read the whole prompt, but a foundational behavior rule carries more weight when it's stated first and the examples reinforce it. The structural test also pins the verbatim rule as item 1. |
| C | Drop the rule entirely — the four examples already cover every case | — | Examples teach decisions but don't generalize as reliably as an explicit rule for cases the examples don't cover. You want both layers; the rule is the default, the examples are the demonstrations. |
| D | Put it last so it's the final thing the model "remembers" | — | Recency is a weak and unreliable effect here, and the structural test expects the verbatim null rule as item 1. Lead with the rule that sets the default. |

**Q4.10** — Consider the following scenario: You change `calculated_monthly_total` so that when every component is `None` it returns `0.0` instead of `None`. You run it on an appraisal that has no income section, whose `stated_monthly_total` is also absent (`None`). What goes wrong?

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | Nothing visible breaks here, but the invariant is now unsafe — a `0.0` calculated total can compare "consistent" against a stated `0.0` elsewhere and hide a real bug | ✅ | Correct! The danger of returning `0.0` is exactly that it *looks* fine. The validator's `calculated is not None and stated is not None` guard relies on `None` to skip the comparison; `0.0` slips past it and lets "$0 vs $0 = consistent" hide genuine problems. |
| B | The validator raises a `TypeError` comparing `0.0` to `None` | — | It doesn't crash — the `stated is not None` half of the guard still short-circuits when `stated` is `None`. The real problem is subtler: `0.0` defeats the invariant in cases where `stated` *is* present. |
| C | It always emits a discrepancy on income-less documents | — | With `stated` also `None`, the guard skips the comparison and no discrepancy is emitted. The problem isn't a false positive — it's that `0.0` can produce a false *negative* when a stated zero appears. |
| D | Nothing — `0.0` and `None` are interchangeable for this purpose | — | They're not interchangeable. `None` means "no components to sum," while `0.0` means "the components summed to zero." Treating absent as zero is exactly the bug the invariant prevents. |

**Q4.11** — You're designing a redundant-field consistency check for any line-itemized total. Which design choices make the check trustworthy? (Select all that apply.)

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | Extract the stated total verbatim *and* compute the sum of line items independently, then compare the two | ✅ | Correct! Two independent derivations of the same number are what make a cross-check possible. One field alone gives you nothing to compare against. |
| B | Compare with a tolerance rather than strict equality | ✅ | Correct! A small tolerance (like `$1.00`) absorbs cent-level OCR rounding so you don't drown in false positives, while still catching the real mismatches. |
| C | Surface the conflict as a discrepancy rather than auto-correcting it | ✅ | Correct! An internally inconsistent document is a signal for human review. Picking a winner in code hides the very problem you built the check to catch. |
| D | When the two disagree, trust the model's stated total and overwrite the sum | — | Overwriting one number to make the math close is exactly the silent "correction" this whole pattern exists to prevent. Surface the conflict; don't resolve it for the underwriter. |

**Q4.12** — Consider the following scenario: A clean paystub extracts with `calculated_monthly_total = 4500.00` and `stated_monthly_total = 4500.00`. After a PDF re-conversion, the same document extracts as `4499.99` vs `4500.00`. Your default tolerance is `$1.00`. What does `validate()` report in each case, and why?

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | Both report `consistent=True` — the `$0.01` drift is within the `$1.00` tolerance, so it's absorbed rather than flagged | ✅ | Correct! The tolerance exists precisely so cent-level OCR/PDF drift doesn't trip a false discrepancy. A `$0.01` gap is well under `$1.00`, so both extractions are reported consistent. |
| B | The first reports consistent; the second reports a discrepancy of `$0.01` | — | That's what strict equality would do, but the validator compares with a tolerance: `abs(delta) > 1.00`. A `$0.01` delta is under the threshold, so no discrepancy is emitted. |
| C | Both report a discrepancy because the two values differ at all | — | The validator doesn't flag any difference — only differences larger than the tolerance. `$0.01` is within `$1.00`, so neither case is flagged. |
| D | Both report inconsistent because you should use `tolerance=0.0` | — | `tolerance=0.0` is exactly what you *don't* want — it turns unavoidable cent-level rounding into a flood of false positives. The `$1.00` default is deliberate. |

**Q4.13** — Match each situation to the pattern that best addresses it.

| # | Item | Correct match | Official feedback |
|---|---|---|---|
| 1 | A field is frequently absent in real documents, and you must not let the model invent a value when it's missing | **Resilient schema** | A nullable union in the schema lets the model say "not stated" without breaking the contract — the resilient-schema pattern. |
| 2 | A categorical field's set of valid values will keep growing over time, and you don't want to redeploy the schema each time | **Resilient schema** | `enum + "other" + *_detail` absorbs new values as data, not deployments — also the resilient-schema pattern. |
| 3 | One input could be any of several document types, each needing a different extractor, plus a clean bail-out for unreadable inputs | **Two-pass tool choice** | Forced classify then `any`-mode extract with an escape hatch — the two-pass tool-choice pattern. |
| 4 | A pipeline step must return a structured routing decision and never free text | **Two-pass tool choice** | A forced tool choice guarantees a structured tool call — the routing half of the two-pass tool-choice pattern. |
| 5 | The schema is right, but the model still echoes "about 2,400 sq ft" as a string instead of the integer 2400 | **Contrastive few-shot prompt** | Normalization rules plus contrastive examples fix edge behavior the schema can't express — the contrastive-few-shot-prompt pattern. |
| 6 | A document states a total that disagrees with the sum of its own line items, and the model "fixes" it silently | **Redundant-field validation** | Cross-checking a calculated sum against the stated total in code surfaces the conflict — the redundant-field-validation pattern. |
