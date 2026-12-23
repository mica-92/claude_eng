# Module 08 · Build an Inventory Agent with MCP Tools

*MCP in Action (Course 2 of 4) · AI Engineering with Claude Nanodegree*

**At a glance:** 14 pages · 2 videos (0 with transcript) · 4 exercises · 11 checkpoints · 5 reflections · answers: **Official** (from quiz data)

> ⚠️ Both videos on the first screen point to the same YouTube ID in the export, though the text describes two different videos (intro and "See the Finished Project"). Check in the classroom.

## Contents

| # | Screen | Est. time | Checkpoint |
|---|---|---|---|
| 8.1 | [Introduction to Tool Design and MCP Integration](#81-introduction-to-tool-design-and-mcp-integration) | ~4 min + video |  |
| 8.2 | [Designing Tool Results an Agent Can Act On](#82-designing-tool-results-an-agent-can-act-on) | ~3 min | ✅ |
| 8.3 | [Exercise: Returning Structured Tool Results](#83-exercise-returning-structured-tool-results) | ~3 min |  |
| 8.4 | [Solution: Returning Structured Tool Results](#84-solution-returning-structured-tool-results) | ~3 min | ✅ |
| 8.5 | [Writing Descriptions That Stop Misrouting](#85-writing-descriptions-that-stop-misrouting) | ~3 min | ✅ |
| 8.6 | [Exercise: Designing Differentiated Tool Descriptions](#86-exercise-designing-differentiated-tool-descriptions) | ~3 min |  |
| 8.7 | [Solution: Designing Differentiated Tool Descriptions](#87-solution-designing-differentiated-tool-descriptions) | ~3 min | ✅ |
| 8.8 | [Choosing How an Agent Picks Its Tools](#88-choosing-how-an-agent-picks-its-tools) | ~3 min | ✅ |
| 8.9 | [Exercise: Distributing Tools and Setting tool_choice](#89-exercise-distributing-tools-and-setting-toolchoice) | ~4 min |  |
| 8.10 | [Solution: Distributing Tools and Setting tool_choice](#810-solution-distributing-tools-and-setting-toolchoice) | ~3 min | ✅ |
| 8.11 | [Matching Each Task to the Right Tool](#811-matching-each-task-to-the-right-tool) | ~3 min | ✅ |
| 8.12 | [Exercise: Selecting Built-in vs Custom Tools](#812-exercise-selecting-built-in-vs-custom-tools) | ~3 min |  |
| 8.13 | [Solution: Selecting Built-in vs Custom Tools](#813-solution-selecting-built-in-vs-custom-tools) | ~2 min | ✅ |
| 8.14 | [Tool Design Review](#814-tool-design-review) | ~2 min | ✅ |
| | [Exercise & Reflection Review](#exercise--reflection-review) | | |
| | [Answer Key](#answer-key) | | |

*Estimated times assume ~200 words/min. The export has no official screen times.*

---

## 8.1 Introduction to Tool Design and MCP Integration

#### Your Job

Picture yourself as the platform engineer at a retail chain that just decided to put an
AI agent in front of its store-operations team. The agent can check stock, change prices,
authorize returns, and flag suspected theft across dozens of warehouses. On a good day it
saves hours. On a bad day it calls the wrong tool, or pushes a price change nobody
approved, on real merchandise in a real store.

Here is the part that surprises people: the thing that decides whether that agent is safe
to ship is not the model. It is the layer you build around the model. The tool
descriptions, the error contract, the selection policy. That layer is your job, and it is
the difference between an agent demo and an agent a business will actually let near its
pricing system.

In this lesson you build that layer for a multi-location retail chain. The shape of the
work transfers far beyond retail: the same patterns hold for any agent that touches
money, inventory, or customer records, where a wrong call does real damage downstream.

> 🎬 **Video** — [watch on YouTube](https://www.youtube.com/watch?v=m9UQikDKniU)
>
> *No transcript in the export. Watch it in the classroom.*

In this lesson, you'll learn how to:

- Return structured tool results that tag every failure with a category an agent can act on
- Write differentiated tool descriptions that keep an agent from confusing tools that share an input
- Split a monolithic tool into focused, single-purpose tools
- Distribute a small, reliable tool set across an agent and set `tool_choice` per workflow
- Select the correct built-in or custom tool for a given task

By the end of this lesson, you'll be able to design the tool layer that makes an agent
safe enough to ship, and carry the same patterns into any domain where a wrong tool call
does real damage: payments, account changes, scheduling, anything that writes to a system
of record.

> 📝 **Reflect** — Think about an agent or automation you've seen that takes real actions: it moves money, changes a record, sends a message on someone's behalf.  Where in that workflow would a single wrong action do the most damage? And how would the system even know it had done something wrong, instead of quietly carrying on?
>
> *Model answer in the Exercise & Reflection Review below.*

#### See the Finished Project

The short video below walks through the finished agent handling two real requests back to
back, so you can see the payoff before you build it. In the first, a user asks how many
units of SKU-1001 are on hand in the WH-EAST warehouse, the warehouse API times out, and
the agent recovers on its own. In the second, a clerk without approval asks to change a
price, and the agent refuses to make the change and escalates instead. That contrast is
the whole point: an agent that recovers from a flaky call without help, and stops cold on
an action that needs a human.

> 🎬 **Video** — [watch on YouTube](https://www.youtube.com/watch?v=m9UQikDKniU)
>
> *No transcript in the export. Watch it in the classroom.*

#### What You'll Build

A Python MCP tool server for a multi-location retail chain. It exposes four
single-purpose tools, returns one structured result envelope from every tool, scopes the
agent to a small reliable tool set with a `tool_choice` policy per workflow, and includes
a framework for choosing the right tool for a task. A runnable command-line demo replays a
real captured agent session offline, so you can show it without live API access.

#### How the Lesson Unfolds

You assemble the tool server across four exercises. Each one picks up where the previous
left off, and each leaves the project runnable with its tests passing.

| Part | What you add |
|---|---|
| 1. Structured Tool Results | The shared structured-error contract every tool returns, with the four failure categories an agent can act on. |
| 2. Differentiated Tool Descriptions | Four single-purpose tool descriptions that keep the agent from confusing tools that share an input. |
| 3. Tool Distribution and Choice | The tool-distribution and `tool_choice` policy that scopes a small, reliable tool set per workflow. |
| 4. Built-in vs. Custom Selection | The framework for picking the right built-in or custom tool for each task. |

By the end of Part 4, the whole server runs end-to-end with a green test suite you can
show as a portfolio example.

#### Resources

- Starter code: `01-structured-tool-results/starter/`
- [Anthropic Messages API tool use](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)
- [Model Context Protocol tool specification](https://modelcontextprotocol.io/docs/concepts/tools)

## 8.2 Designing Tool Results an Agent Can Act On

#### Developing Your Intuition About Structured Tool Results

Let's start with a small story that contains the whole idea. Your inventory agent calls a
tool, and the tool fails. The handler raises an exception, or returns the string "error:
something went wrong." Now picture the agent on the other side of that result, trying to
decide what to do next. Should it try again? Give up? Ask a human? It cannot tell. The
failure arrived with no information about its own nature, so the agent is left to guess.

Here is the lesson buried in that: a failure that does not say what kind of failure it is
forces the agent to guess, and a guessing agent is exactly the agent you cannot ship. Put
two failures from the same tool side by side. A warehouse API times out. A clerk tries to
change a price without approval. Both are failures, but the right reaction could not be
more different. The timeout is worth retrying in a second. The unapproved price change
must never be retried as-is: it needs a human to approve it first. The only way the agent
can tell them apart is if the result itself carries a category that says which kind of
failure this was.

That is the whole idea behind a structured tool result. One envelope from every tool. On
success it carries the data. On failure it carries a category the agent can act on. In the
demo below, watch the four categories come to life through the agent loop, and hold one
question the whole time: when does a result that looks like nothing actually mean success?

> 📝 **Reflect** — A tool fails and returns nothing more than the string "error: something went wrong." The agent has to decide whether to retry, stop, or escalate.  In your own words, why does that plain error make the agent's job impossible? What is the smallest piece of information you could add to the result to let the agent choose correctly on its own?
>
> *Model answer in the Exercise & Reflection Review below.*

#### Key Steps

1. **One envelope for everything.** `ToolResult.ok(data)` for success,
   `ToolResult.fail(category, message)` for failure. Every handler returns this and never
   raises across its boundary.
2. **The category does the work.** `transient`, `validation`, `business`, and `permission`
   each imply a different agent reaction. Only `transient` is retryable, so retryability is
   derived from the category, never set by hand at each call site.
3. **Zero is a real answer.** A SKU with zero units returns `isError: false` with
   `quantity: 0`. That keeps an empty-but-valid result distinct from a warehouse that could
   not be reached.
4. **Block before you mutate.** The unapproved price change returns a `permission` failure
   before any value is written, so a blocked request leaves no trace.

#### Why It Works

The category is the contract between the tool and the agent. Here is the part worth holding
onto: the decision of what to do about each category lives in the harness loop around the
model, not in the model itself. The harness retries transient failures and halts on
permission failures. Because that recovery logic is deterministic, the agent behaves the
same way no matter which model is driving it. Good error design moves the recovery decision
out of the model's hands and into code you can test.

#### Code Reference

The envelope built in the demo, with retryability derived from the category in one place:

```python
_RETRYABLE = {ErrorCategory.TRANSIENT}

@classmethod
def ok(cls, data: dict) -> "ToolResult":
    return cls(is_error=False, data=data)

@classmethod
def fail(cls, category: ErrorCategory, message: str) -> "ToolResult":
    return cls(is_error=True, error_category=category,
               is_retryable=category in _RETRYABLE, message=message)
```

The inventory project applies this one envelope across all four tools (`check_stock`,
`update_price`, `process_return`, `flag_shrinkage`). You'll write it in the exercise.

##### Related Resources

- [MCP tool result `isError` convention](https://modelcontextprotocol.io/docs/concepts/tools)
- [Anthropic Messages API tool use](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)

> ✅ **Checkpoint Q1** · *Select one* · answer in the [Answer Key](#answer-key)
>
> Which of these failures should an agent be allowed to retry automatically?
>
> - **A.** A warehouse API call that timed out.
> - **B.** A price change submitted without manager approval.
> - **C.** A return requested 40 days after purchase when the window is 30 days.
> - **D.** A malformed SKU like 'SKU-12'.

## 8.3 Exercise: Returning Structured Tool Results

> Picking up from the demo: you saw how a result envelope and its error category let an
> agent decide whether to retry, stop, or escalate. The starter scaffold hands you the
> packaged project, the dataset, the tests, the MCP server, and the agent loop. In this
> exercise you write the error contract those pieces depend on.

#### The Core Idea

You are building the structured result that every tool in this project returns. The mental
model is one envelope, two shapes. A success carries data and nothing else. A failure
carries a category, a human-readable message, and a retryability flag derived from the
category. The four categories are `transient`, `validation`, `business`, and `permission`,
and the category is what an agent reacts to.

Keep one thing in mind as you write the handlers. The recovery decision is not yours to
make inside the tool. Your job is to label the failure correctly. The harness loop decides
what to do with that label, and it can only be as smart as your labels are accurate. A
mislabeled failure is worse than no label at all, because the agent will trust it.

#### Now Apply It to the Inventory Tools

You are the retail operations engineer building the inventory agent. Before any tool can be
described or wired into the agent, every handler needs to speak the same result language.
You will implement that contract and the four tool handlers that return it.

##### What You'll Build

The `ToolResult` envelope and the four inventory handlers (`check_stock`, `update_price`,
`process_return`, `flag_shrinkage`), each returning a `ToolResult` and never raising, plus
the escalation payload used when an action is blocked.

##### Requirements

- A success result has `isError: false` and carries only its data payload, no error fields.
- A failure result has `isError: true`, an `errorCategory`, a `message`, and an
  `isRetryable` flag derived from the category. Only `transient` is retryable.
- A malformed or unknown SKU is a `validation` failure; an unreachable warehouse is
  `transient`; a return past its window is `business`; a price change without approval is
  `permission`.
- A stock lookup for a SKU with zero units is a **success** with quantity 0, not an error.
- An unapproved price change is blocked before any value is mutated.
- No handler raises an exception across its boundary.

##### What This Proves

Mapping each real inventory failure to the correct category, and keeping zero-stock on the
success path, is exactly the skill of returning structured tool results an agent can act
on. Get the labels right here, and every later exercise can trust them.

##### Resources

- Starter code: `01-structured-tool-results/starter/`
- [MCP tool result `isError` convention](https://modelcontextprotocol.io/docs/concepts/tools)
- [Anthropic Messages API `tool_result` field](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)

**☑ Task list** — Complete each of these to finish the exercise.

- [ ] Implement `ToolResult.ok` and `ToolResult.fail`, and derive `isRetryable` from the category using `_RETRYABLE`.
- [ ] Implement `to_wire` so the serialized result uses the camelCase field names and omits empty error fields on a success.
- [ ] Implement the validation helpers and the four handlers in `service.py`, each returning the right category.
- [ ] Make zero-stock a successful result, and block the unapproved price change before it mutates.
- [ ] Implement `build_escalation` so a blocked action produces a compact handoff payload.

##### Verify

```bash
.venv/bin/pytest tests/test_structured_errors.py
```

##### Troubleshooting

- **A success result still shows `errorCategory` or `message` keys.** Your `to_wire` is not
  dropping `None` fields. Serialize with the by-alias, exclude-none options so a success
  carries only `isError` and `data`.
- **`isRetryable` is `True` for a validation or business failure.** You are setting
  retryability by hand instead of deriving it. Only membership in `_RETRYABLE` (just
  `transient`) should make a result retryable.
- **A price actually changed even though approval was missing.** The permission check is
  running after the mutation. Move the approval check above the line that writes the new
  price.

##### Going further (optional)

- Add a fifth category for rate-limiting and decide whether it should be retryable.
- Add a structured `retry_after` hint to transient failures and have the demo loop respect it.

## 8.4 Solution: Returning Structured Tool Results

#### Key Takeaways

- **One envelope, two shapes.** A success carries data; a failure carries a category an
  agent can act on. Every handler returns this and never raises across its boundary.
- **Derive retryability, never set it by hand.** Looking up the category in `_RETRYABLE`
  keeps the rule in one place, so no caller can mislabel a validation error as retryable.
- **An empty-but-valid result is a success.** Zero stock returns `isError: false` with
  quantity 0. Modeling it as an error teaches the agent to retry or escalate something that
  is already correct.

#### Step-by-Step Solution

##### Step 1: The envelope (`errors.py`)

`ok` builds a success; `fail` records the category and message and looks up retryability,
so the result, not the caller, owns the recovery signal.

```python
_RETRYABLE = {ErrorCategory.TRANSIENT}

@classmethod
def fail(cls, category: ErrorCategory, message: str) -> "ToolResult":
    return cls(is_error=True, error_category=category,
               is_retryable=category in _RETRYABLE, message=message)
```

##### Step 2: The category decisions (`service.py`)

Each handler validates first, then encodes its one domain rule. The price handler blocks
before it writes, which is the whole point of a permission category.

```python
if not manager_approved:
    return ToolResult.fail(
        ErrorCategory.PERMISSION,
        f"Price change for {sku} requires manager approval; no change was made.",
    )
# ...only past this line is the price mutated
```

Validation, transient, business, and permission each come from a specific condition: a
malformed SKU, an unreachable warehouse, a return past its window, a missing approval.

##### Step 3: Zero is success

`check_stock` returns `ToolResult.ok({... "quantity": quantity})` even when quantity is 0.
That keeps a valid empty answer distinct from an unreachable warehouse, which is the edge
case the skill is really about.

#### What You Just Proved

You took four failures that look alike from the outside and gave each one a category that
an agent can act on, while keeping a valid zero result on the success path. That is the
core of structured tool results: the tool reports what kind of thing happened, and the
agent's recovery logic reads that label instead of guessing. At work this is what lets an
agent retry a flaky call on its own and stop cold on one that needs a human.

#### Solution Code

Compare your work to the full solution in `01-structured-tool-results/solution/`.

> ✅ **Checkpoint Q2** · *Select all that apply* · answer in the [Answer Key](#answer-key)
>
> Which statements about the `ToolResult` contract are true?

(Select all that apply.)
>
> - **A.** A success result omits the error fields entirely.
> - **B.** Retryability is derived from the error category.
> - **C.** A zero-stock lookup returns `isError: true`.
> - **D.** A handler may raise an exception for an unknown SKU.

#### Common Mistakes to Avoid (Optional)

- **Treating an empty result as an error.** It is tempting to flag zero stock as a failure
  so the agent "knows" there is nothing there. In practice that pushes the agent to retry
  or escalate a correct answer. Return it as a success with quantity 0.
- **Setting `isRetryable` by hand at each call site.** Sooner or later someone marks a
  validation error retryable and the agent loops on bad input. Derive it from the category
  in one place.
- **Validating after acting.** If the permission or validation check runs after the
  mutation, a blocked request can still leave a side effect. Check first, act second.

## 8.5 Writing Descriptions That Stop Misrouting

#### Developing Your Intuition About Tool Descriptions

Let me start with a moment from the inventory project that gave the whole idea away. I had two tools, `check_stock` and `process_return`, and both of them took a product id. A customer typed "I want to send this back," and the agent called `check_stock`. It read the on-hand quantity, reported it cheerfully, and never started the return. The handler was fine. The schema was fine. The thing that failed was the description.

Here is what I had to absorb: a tool description is not documentation for a human reader. It is the main text the model reads when it decides which tool to call. When two tools both fit the request, the description is the tiebreaker. So a vague description is not a cosmetic issue. It is a routing bug waiting for the right sentence to trigger it.

The fix is small and almost boring: a boundary clause. Each description says, in plain words, what the tool is **not** for, and it names the neighbor. "Do not use this to process a return. For that, use `process_return`." That one sentence is what turns two look-alike tools into two distinct ones the agent can tell apart.

There is a second instinct I want you to catch early too. When you have several related operations, it feels tidy to expose one big tool with a `mode` or `action` parameter. In the demo below I'll show you why that backfires, and I'll split it into four. As you watch, keep one question in mind: for each request, what tells the model this tool and not its neighbor?

> 📝 **Reflect** — Picture an agent with two tools, `send_email` and `schedule_email`, that both take a recipient and a body. In your own words, why is the shared input shape the thing that makes them easy to confuse? Write the one-sentence "do not use for" boundary you would add to each so the agent never picks the wrong one.
>
> *Model answer in the Exercise & Reflection Review below.*

#### Key Steps

1. **Give every description the same skeleton.** Purpose, inputs, outputs, an explicit "do not use for" boundary, an example query, and an edge case. A fixed shape forces you to state the boundary every time, even when you think the tool is obvious.
2. **Name the neighbor.** Because `check_stock` and `process_return` share an input, each one's boundary names the other. That is what prevents misrouting between look-alikes.
3. **Split the monolith.** Replace one `manage_inventory(action=...)` tool with four single-purpose tools. Each gets a typed schema and a precise description. No catch-all `mode` parameter remains.
4. **Keep steering out of the system prompt.** The descriptions do the routing. Hard-coding "if the user says price, call update_price" in the system prompt overrides good descriptions and brings back the coupling you just removed.

#### Why It Works

The model routes on descriptions, so the description is where reliability is won or lost. A fixed skeleton makes precision a habit instead of an afterthought, and an explicit boundary turns two ambiguous tools into two distinct ones. Splitting the monolith matters for the same reason: a tool that does one thing can be described in one precise paragraph, and a precise paragraph is exactly what the model needs to choose well.

#### Code Reference

The shared-input boundary that fixes the misrouting:

```python
"check_stock": ToolContract(
    purpose="Read-only lookup of on-hand quantity for one SKU at one warehouse.",
    inputs="sku: str, warehouse_id: str",
    outputs="on_hand: int",
    boundaries="Do not use this to process a return; for that, use process_return. "
               "A zero result means in stock = 0, not an error.",
    example_query="How many of SKU-1001 are on hand in the east warehouse?",
    edge_case="Unknown SKU returns a not-found result, not a zero.",
)
```

Each look-alike tool names its neighbor in the boundary, and the monolithic `manage_inventory(action=...)` tool becomes four single-purpose tools. You will write all four contracts in the exercise.

##### Related Resources

- [Anthropic tool use overview](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)
- [Anthropic cookbook: tool use](https://github.com/anthropics/anthropic-cookbook/tree/main/tool_use)

> ✅ **Checkpoint Q3** · *Select one* · answer in the [Answer Key](#answer-key)
>
> Why do four single-purpose tools route more reliably than one `manage_inventory`
tool with a `mode` parameter?
>
> - **A.** Each tool can carry a precise, single-purpose description the model can match against.
> - **B.** Fewer tools always route better than more tools.
> - **C.** A `mode` parameter is slower to execute.

## 8.6 Exercise: Designing Differentiated Tool Descriptions

> Picking up from the previous exercise: every handler now returns a structured `ToolResult`. The handlers work. What they cannot do yet is help the agent decide which one to call. In this exercise you write the descriptions the agent reads to make that choice.

#### The Core Idea

Here is the skill in one line: you are writing the descriptions that drive tool selection, and splitting one would-be monolithic tool into four single-purpose ones. The mental model from the demo is the thing to keep in front of you. The description is the model's decision input, and a boundary clause is how you keep two similar tools apart.

Two of your tools, `check_stock` and `process_return`, share a product-id input. That shared shape is exactly what makes them easy to confuse, so each of their descriptions must name the other in a "do not use for" clause.

> **Heads up: a `mode` parameter is a signal, not a feature.** The moment a tool needs a `mode` or `action` parameter to decide what it does, it should have been more than one tool. Keep each tool focused on one job, and the descriptions stay precise.

#### Now Apply It to the Inventory Tools

You are the engineer on the inventory agent, and your handlers work, but the agent still cannot reliably choose between them. Two of them take the same product id, and right now nothing in their descriptions tells them apart. You will write the four tool contracts and the intent router that encodes their boundaries.

##### What You'll Build

The four `ToolContract` descriptions in `contracts.py` (purpose, inputs, outputs, boundary, example, edge case for each), and the priority-ordered keyword lists in `router.py` that resolve a natural-language intent to exactly one tool.

##### Requirements

- The server registers exactly four tools and no catch-all: `check_stock`, `update_price`, `process_return`, `flag_shrinkage`.
- Each description states purpose, inputs, outputs, an explicit boundary, an example query, and an edge case.
- `check_stock` and `process_return` each name the other in their boundary clause.
- The router resolves each representative intent to the correct single tool, with more specific intents checked before general stock-availability phrasing.
- No tool exposes an `action`, `mode`, `operation`, or `command` selector parameter.

##### What This Proves

Writing boundaries that separate two tools sharing an input, across four single-purpose tools, is the skill of designing descriptions an agent can route on.

##### Resources

- Starter code: `02-differentiated-tool-descriptions/starter/`
- `docs/monolithic_antipattern.md` in the project for the split rationale.
- [Anthropic tool use overview](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)

**☑ Task list** — Write the four tool contracts and the intent router, then verify the tests pass.

- [ ] Fill in all six fields (purpose, inputs, outputs, boundary, example query, edge case) for each of the four contracts in `contracts.py`.
- [ ] In `check_stock` and `process_return`, write boundary clauses that name the other tool by name.
- [ ] Encode the same boundaries as priority-ordered keyword lists in `router.py`, with specific intents checked before general availability phrasing.
- [ ] Keep each tool single-purpose. Do not introduce a `mode`, `action`, `operation`, or `command` parameter.
- [ ] Run `.venv/bin/pytest tests/test_tool_definitions.py` and confirm the tests pass.

##### Verify

```bash
.venv/bin/pytest tests/test_tool_definitions.py
```

You are done when the tests pass.

##### Troubleshooting

- **The agent keeps calling `check_stock` for a return (or vice versa).** Your boundary clauses are missing or do not name the other tool. Each shared-input description has to say what it is not for and point at its neighbor.
- **A tool's input schema shows the parameters nested under an `args` key.** That happens when a tool takes a single Pydantic-model parameter. Use flat, typed function parameters (for example, `sku: str, warehouse_id: str`) so the fields appear at the top level of the schema where the model expects them.
- **The router sends "return this item" to `check_stock`.** Your keyword order is too general first. Check the specific intents (shrinkage, return, price) before the broad availability keywords so the first match is the right one.

##### Going further (optional)

- Add a fifth inventory operation and write its contract so it does not overlap the existing four.
- Write a short test that fails if any future description drops its boundary clause.

## 8.7 Solution: Designing Differentiated Tool Descriptions

#### Key Takeaways

- **The description is the model's routing input.** Boundaries are what keep look-alike tools apart, so write them deliberately for any two tools that share an input shape.
- **A fixed skeleton makes precision a habit.** Purpose, inputs, outputs, boundary, example, edge case. The same six fields every time means you never forget the boundary.
- **Four single-purpose tools beat one `mode`-driven tool.** Each one can be described precisely, and a precise description is what the model needs to choose well.

#### Step-by-Step Solution

##### Step 1: The shared-input boundary (`contracts.py`)

`check_stock` and `process_return` both take a product id, so each names the other in its boundary. That mutual pointing is the part of the skill that prevents misrouting between tools that share an input shape.

```python
"check_stock": ToolContract(
    purpose="Read-only lookup of on-hand inventory quantity for one SKU at one warehouse.",
    boundaries="Do not use this to process a return or any write. It only reads "
               "availability; to take back merchandise use process_return. "
               "A zero result means in stock = 0, not an error.",
    # ...inputs, outputs, example_query, edge_case
)
```

##### Step 2: The router encodes the same boundaries (`router.py`)

Specific intents are checked before general ones, so the first match is the correct one.

```python
_INTENT_KEYWORDS = [
    ("flag_shrinkage", ("shrinkage", "loss", "missing", "theft", "stolen")),
    ("process_return", ("return", "refund", "rma")),
    ("update_price",   ("price", "markdown", "reprice", "discount")),
    ("check_stock",    ("in stock", "on hand", "how many", "available")),
]
```

Ordering expresses the same boundary logic as the descriptions, as priority.

##### Step 3: Exactly four tools, no catch-all

The server registers the four named tools and nothing else. This is the decomposition that replaced the monolithic `manage_inventory(action=...)` tool: one job per tool, one precise description per job.

#### What You Just Proved

You gave two tools that share a product-id input descriptions that point at each other, and you kept every tool single-purpose instead of hiding four behaviors behind one `mode` parameter. That is tool design used as a reliability lever: the agent now routes correctly because the descriptions make each tool's job, and its limits, unambiguous. This is the work that separates an agent that occasionally calls the wrong tool from one a business can rely on.

#### Solution Code

Compare your work to the full solution in `02-differentiated-tool-descriptions/solution/`.

> ✅ **Checkpoint Q4** · *Select one* · answer in the [Answer Key](#answer-key)
>
> A new teammate proposes merging `check_stock` and `process_return`
into one `handle_product(action, sku)` tool to "reduce duplication." What is the strongest reason
not to?
>
> - **A.** One description would have to cover both behaviors, so it cannot be precise enough for reliable routing.
> - **B.** Two tools run faster than one.
> - **C.** The Messages API does not allow a parameter named `action`.

#### Common Mistakes to Avoid (Optional)

- **Descriptions that read like marketing.** "Powerful tool for all your stock needs" tells the model nothing. State purpose, inputs, outputs, and what the tool is *not* for.
- **Steering in the system prompt.** Adding "if they mention price, use update_price" overrides the descriptions and recreates the coupling you removed. Let the descriptions route.
- **A `mode` parameter creeping back in.** The first time a tool needs `action="..."` to decide what it does, split it. One tool, one job.

## 8.8 Choosing How an Agent Picks Its Tools

#### Developing Your Intuition About Tool Distribution and Choice

Let me start with the moment on the inventory project where this clicked. I had four tools that worked, with descriptions sharp enough to tell apart. And the agent still misbehaved. A customer asked to send an item back, the agent processed the return, and it never checked stock first. The handlers were fine. The descriptions were fine. What was missing was a decision I had not made yet: how the agent was allowed to choose.

Here is what I had to absorb. Two questions govern an agent's tools, and they are separate. The first is which tools the agent even sees. The second is how it is allowed to choose among them. Good descriptions answer neither. They make each tool legible, but they do not decide the shape of the list, and they do not decide whether the model may answer in plain text or must call something.

Distribution comes first. It feels generous to hand an agent every tool you own. The opposite is true: selection gets worse as the list grows. A focused set of four or five scoped tools is easy to choose from. Eighteen tools, and the model starts guessing. So part of the design is restraint, and part is making sure no out-of-scope tool quietly leaks into the list.

Then the choosing. The Messages API gives you three `tool_choice` modes, and the right one depends on the workflow. In the demo below, watch for one thing: for each workflow, what governs the agent, the list it sees or the way it is told to choose?

> 📝 **Reflect** — Picture a support agent that must always log a ticket before it answers a billing question. In your own words, why is "which tools it sees" a different decision from "how it is allowed to choose"? Which `tool_choice` mode would you set on the first turn, and what would you switch to afterward, and why?
>
> *Model answer in the Exercise & Reflection Review below.*

#### Key Steps

1. **Scope the list.** `anthropic_tool_schemas` returns exactly the four registered tools as `{name, description, input_schema}`. Nothing out of scope is added.
2. **Stay within the guideline.** Four tools sits inside the four-to-five-per-agent range that keeps selection reliable. The longer the list, the more the model guesses.
3. **Match the mode to the workflow.** Force a single tool when sequence matters, use `any` when a structured call is required, use `auto` when the model should decide.
4. **Guard the sequence.** A small application-layer guard refuses `process_return` until a `check_stock` has been recorded, backing up the forced-first-turn choice.

#### Why It Works

The tool list and the choice mode are the two levers that turn good descriptions into reliable behavior. A short, scoped list keeps the model's decision easy. The right `tool_choice` per workflow makes the agent decisive where it should be and free where it should be. And remembering that forced selection is per-turn keeps a sequencing rule from turning into an infinite loop.

#### Code Reference

One mode per workflow, the choice lever applied to concrete retail workflows:

```python
def tool_choice_for(workflow: Workflow) -> dict[str, str]:
    if workflow is Workflow.VERIFY_BEFORE_RETURN:
        return {"type": "tool", "name": "check_stock"}   # force the first turn
    if workflow is Workflow.GUARANTEED_TOOL:
        return {"type": "any"}
    return {"type": "auto"}
```

The forced branch steers only the first turn; later turns use `auto` so the conversation can move on. You will write this mapping, the scoped schema list, and the return guard in the exercise.

##### Related Resources

- [Anthropic tool use overview](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)
- [Anthropic Messages API: tool_choice](https://docs.anthropic.com/en/api/messages)

> ✅ **Checkpoint Q5** · *Select one* · answer in the [Answer Key](#answer-key)
>
> Your agent must always produce a structured tool call in response to a request and
never reply with plain text. Which `tool_choice` mode fits?
>
> - **A.** `any`: the model must call some tool, but picks which.
> - **B.** `auto`: the model decides whether to use a tool.
> - **C.** Forced single tool by name.

## 8.9 Exercise: Distributing Tools and Setting tool_choice

> Picking up from the previous exercise: four well-described tools are registered with the server. The descriptions tell the agent what each tool is for. What they do not decide is which tools the agent sees and how it is allowed to choose among them. In this exercise you set both policies.

#### The Core Idea

Here is the skill in one line: you are setting two policies, tool distribution and `tool_choice`, on top of tools that already work. The mental model from the demo is the thing to keep in front of you. Keep the tool list short and scoped so selection stays reliable, then match the choice mode to the workflow. Force a single tool when sequence matters, use `any` when a structured call is required, use `auto` when the model should decide.

Two of your tools encode an ordering rule: a return must be preceded by a stock check. That rule lives in two places, the forced first turn and an application-layer guard, so the agent never processes a return it has not verified.

> **Heads up: forcing a tool is a per-turn decision, not a setting for the whole conversation.** If you force the same tool on every turn, the agent is compelled to call it again as soon as it returns, and the loop never ends. Steer the first turn, then move to `auto`.

#### Now Apply It to the Inventory Agent

You are the engineer on the inventory agent. The four tools exist and are described, but nothing yet decides which of them the model receives or how it chooses. You will assemble the schema list the model sees, write the policy that governs its choice, and enforce the rule that a return must follow a stock check.

##### What You'll Build

The `anthropic_tool_schemas` conversion in `bridge.py`, and in `policy.py` the `tool_choice_for` mapping, the `build_messages_request` assembler, and the `ReturnWorkflowGuard` that enforces `check_stock` before `process_return`.

##### Requirements

- `anthropic_tool_schemas` returns exactly the four scoped tools as `{name, description, input_schema}`, with no out-of-scope tool present.
- The agent's tool count stays within the four-to-five-per-agent guideline.
- Each workflow maps to the correct `tool_choice` payload: forced single tool, `any`, or `auto`.
- `build_messages_request` produces a well-formed request carrying the tools and the workflow's `tool_choice`.
- `ReturnWorkflowGuard` blocks `process_return` until a `check_stock` has been recorded, and leaves unrelated tools unaffected.

##### What This Proves

Scoping the tool list, selecting the choice mode per workflow, and enforcing a required sequence is exactly the distribution-and-choice skill: turning tools that work into an agent that uses them reliably.

##### Resources

- Starter code: `03-tool-distribution-and-choice/starter/`
- [Anthropic Messages API: tool_choice](https://docs.anthropic.com/en/api/messages)
- [Anthropic tool use overview](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)

**☑ Task list** — Assemble the scoped schema list, write the choice policy, and enforce the return sequence, then verify the tests pass.

- [ ] Implement `anthropic_tool_schemas` in `bridge.py` to return one schema per registered tool, built only from `server.list_tools()` so nothing out of scope leaks in.
- [ ] Implement `tool_choice_for` in `policy.py` so each workflow returns its correct payload: forced single tool, `any`, or `auto`.
- [ ] Implement `build_messages_request` to assemble model, messages, tools, and `tool_choice` into a well-formed request.
- [ ] Implement `ReturnWorkflowGuard.record` and `can_run` to enforce stock-check-before-return, leaving unrelated tools unaffected.
- [ ] Run `.venv/bin/pytest tests/test_tool_distribution.py` and confirm the tests pass.

##### Verify

```bash
.venv/bin/pytest tests/test_tool_distribution.py
```

You are done when the tests pass.

##### Troubleshooting

- **`RuntimeError: asyncio.run() cannot be called from a running event loop`.** The server's `list_tools()` is async, and `anthropic_tool_schemas` wraps it with `asyncio.run`. That is fine from ordinary synchronous code, but it raises if you call it from inside an already-running event loop. Call it from sync code, or await `list_tools()` directly when you are already in async land.
- **The agent calls the forced tool over and over.** You are forcing `tool_choice` on every turn. Force the first turn only, then build the next request with `auto`.
- **An out-of-scope tool shows up in the schema list.** You are adding tools from somewhere other than the server's registered set. Build the list only from `server.list_tools()`.

##### Going further (optional)

- Add a workflow that forces a different tool first and write the guard rule it implies.
- Make `MAX_TOOLS_PER_AGENT` enforced at request-build time, raising if the list grows too large.

## 8.10 Solution: Distributing Tools and Setting tool_choice

#### Key Takeaways

- **Selection reliability comes from a short, scoped list.** Build the list only from the server's registered tools, and keep it inside the four-to-five-per-agent guideline. Giving the agent everything makes it guess.
- **The right `tool_choice` mode depends on the workflow.** Force a single tool when sequence matters, use `any` when a structured call is required, use `auto` when the model should decide.
- **Forced selection is per-turn.** Steer the first turn, then switch to `auto`, or the agent loops on the forced tool forever.

#### Step-by-Step Solution

##### Step 1: The scoped schema list (`bridge.py`)

The list the model sees is built only from the server's registered tools, so nothing out of scope can leak in.

```python
def anthropic_tool_schemas(server: FastMCP) -> list[dict[str, Any]]:
    tools = asyncio.run(server.list_tools())
    return [{"name": t.name, "description": t.description, "input_schema": t.inputSchema}
            for t in tools]
```

This is the distribution lever: four tools in, four tools out, nothing leaked.

##### Step 2: One mode per workflow (`policy.py`)

Each branch is the choice skill applied to a concrete retail workflow.

```python
def tool_choice_for(workflow: Workflow) -> dict[str, str]:
    if workflow is Workflow.VERIFY_BEFORE_RETURN:
        return {"type": "tool", "name": "check_stock"}   # force the first turn
    if workflow is Workflow.GUARANTEED_TOOL:
        return {"type": "any"}
    return {"type": "auto"}
```

The forced branch steers the first turn only; later turns use `auto`.

##### Step 3: The sequence guard

`ReturnWorkflowGuard` records when `check_stock` runs and refuses `process_return` until then, backing the forced-first-turn choice with an application-layer rule. In the agent loop, the first turn is forced and later turns use `auto`, which is what keeps a forced choice from looping.

#### What You Just Proved

You kept the agent's tool list short and scoped, then matched each workflow to the choice mode that fits it, and enforced a required ordering with a guard. That is the difference between an agent that *has* good tools and one that *uses* them reliably. At work this is how you make an agent decisive where a wrong answer is costly and flexible where it should explore.

#### Solution Code

Compare your work to the full solution in `03-tool-distribution-and-choice/solution/`.

> ✅ **Checkpoint Q6** · *Select all that apply* · answer in the [Answer Key](#answer-key)
>
> Which are true about `tool_choice` and tool distribution?

(Select all that apply.)
>
> - **A.** A shorter, scoped tool list improves selection reliability.
> - **B.** Forcing a specific tool should usually be applied to every turn of the conversation.
> - **C.** `any` guarantees the model calls some tool.
> - **D.** `auto` forbids a plain-text reply.

#### Common Mistakes to Avoid (Optional)

- **Over-provisioning tools.** Adding every available tool "just in case" degrades selection. Scope to what this agent actually needs.
- **Forcing a tool every turn.** It feels safe and it deadlocks the loop. Steer once, then let the model decide.
- **Skipping the sequence guard.** Relying on the forced first turn alone is fragile; the application-layer guard makes the ordering rule explicit and testable.

## 8.11 Matching Each Task to the Right Tool

#### Developing Your Intuition About Tool Selection

Let me tell you about a bug that taught me this skill. I was building the inventory agent, and I asked it to find every place a function got called. It reached for Bash and ran a shell `grep`. It worked. The next day it ran again, the shell quoting tripped on a special character, and the search came back empty. The agent reported "no callers found" and moved on. The tool was not broken. I had simply handed a content search to the wrong kind of tool.

Here is the idea hiding in that story. There is a difference between choosing which tool an agent calls and choosing what type of tool to reach for in the first place. A capable agent has built-in tools for files and code, and it has custom tools for the business domain. Every task has a narrowest correct tool, and picking the wrong type is a quiet reliability failure. Content search is Grep. Finding files by name pattern is Glob. Reading a known file is Read. Reaching for the general tool when a specific one exists works often enough to fool you, then fails in ways that are hard to debug.

The domain line matters even more. Checking stock or changing a price must go through the custom inventory tools, never a built-in. A Grep over the raw data file cannot enforce the typed schema, the approval intercept, or the structured errors those operations require. Use it and you bypass everything the earlier exercises built.

In the demo below, you will watch a task description get routed to the narrowest correct tool, the domain work sent to the custom tools, and one tricky fallback in action. Keep one question in mind as you watch: when the obvious tool cannot do the job cleanly, what is the reliable thing to do instead?

> 📝 **Reflect** — You need to rename a variable that appears on twelve lines in one file. A surgical Edit needs a unique anchor, and this text is not unique. Would you force the Edit, or fall back to Read the whole file and Write it back? Say why in your own words.
>
> *Model answer in the Exercise & Reflection Review below.*

#### Key Steps

1. **Match the task type to the tool.** Content search is Grep, name-pattern search is Glob, reading is Read, full writes are Write, surgical edits are Edit, execution is Bash.
2. **Send domain work to custom tools.** Stock, price, returns, and shrinkage go to the inventory tools, never a built-in.
3. **Use priority order.** The selection rules are checked most-specific first, so the first match is the right one.
4. **Fall back when Edit cannot anchor.** No unique anchor means Read + Write, not a forced Edit.

#### Why It Works

Each tool has a job it does best, and a task has a narrowest correct tool. Matching them avoids the quiet failures that come from using a general tool for a specific job, or a built-in where a domain tool's guarantees are required. The Edit fallback follows the same principle: when the surgical tool cannot work safely, the reliable path is the broader one.

#### Code Reference

The selection rules, checked most-specific first:

```python
_RULES = [
    (CUSTOM_INVENTORY, ("stock", "inventory level", "price", "return", "refund", "shrinkage")),
    ("Read+Write",     ("not unique", "no unique", "ambiguous anchor")),  # Edit-fails fallback
    ("Glob",           ("matching", "by name pattern", "extension", "glob", "*.")),
    ("Grep",           ("search", "callers", "find all", "occurrences", "where is")),
    # ...Bash, Write, Edit, Read
]
```

The first matching rule wins, so the domain boundary and the Edit fallback sit above the general file tools. You will build this table in the exercise.

##### Related Resources

- [Claude Code built-in tools](https://docs.claude.com/en/docs/claude-code/settings)
- [Anthropic guide: tool use](https://docs.claude.com/en/docs/build-with-claude/tool-use)

> ✅ **Checkpoint Q7** · *Select one* · answer in the [Answer Key](#answer-key)
>
> **Checkpoint:** A task says "change the on-hand stock count for SKU-1002." Which tool is correct?
>
> - **A.** The custom inventory tool.
> - **B.** Edit, to change the number in the data file.
> - **C.** Grep, to find the current value.

## 8.12 Exercise: Selecting Built-in vs Custom Tools

> Picking up from the last exercise: the agent has a scoped tool set and a `tool_choice` policy. The last piece is a framework that decides, per task, which tool is the right one to reach for.

#### The Core Idea

You are building a decision framework for choosing the type of tool a task needs. The mental model is simple: every task has a narrowest correct tool. Built-in tools handle files and code. The custom inventory tools handle domain operations, and a built-in must never stand in for them. When a surgical Edit cannot find a unique anchor, the reliable fallback is Read + Write. The rules are checked in priority order, so you order them most-specific first.

#### Now Apply It

Your agent can already select among its domain tools and choose how to call them. Now you give it a framework for the broader question of which kind of tool fits a given task, so it does not reach for Bash when Grep is right, or a built-in when a domain operation is required.

##### What You'll Build

The `_RULES` priority table and the default return in `select_tool` (`selection.py`), mapping a task description to the correct built-in tool, the custom inventory tool, or the Read + Write fallback.

##### Requirements

- Domain operations (stock, price, return, refund, shrinkage) route to the custom inventory tool.
- Content search routes to Grep; name or path-pattern search to Glob; reading to Read; full writes to Write; surgical edits to Edit; execution to Bash.
- A task describing an Edit with no unique anchor routes to the Read + Write fallback.
- Rules are evaluated most-specific first, so the first match is the right tool.
- An unmatched task falls back to a safe, read-only default.

##### What This Proves

Mapping representative tasks to the narrowest correct tool, including the domain boundary and the Edit fallback, is the selection skill itself.

##### Resources

- Starter code: `04-built-in-vs-custom-selection/starter/`
- `docs/tool_selection_guide.md` in the project for the decision table.

**☑ Task list** — Instructions

- [ ] Build the `_RULES` table mapping keyword groups to tools, ordered most-specific first.
- [ ] Route all domain operations to the custom inventory tool.
- [ ] Add the Edit-fails rule that returns the Read + Write fallback.
- [ ] Choose a safe read-only default for unmatched tasks in `select_tool`.

##### Verify

```bash
.venv/bin/pytest tests/test_tool_selection.py
# then the whole project:
.venv/bin/pytest
```

##### Troubleshooting

- **A domain task routes to Grep or Read.** Your custom-inventory rule is below the file-tool rules. Put the domain keywords first so they win.
- **An "edit the import line" task returns Read + Write instead of Edit.** Your fallback keywords are too broad and catch normal edits. The fallback should match only the no-unique-anchor case, with phrases like "not unique" or "ambiguous anchor".
- **An unmatched task raises instead of returning.** Give `select_tool` a safe default return, the most read-only option, for tasks no rule matches.

##### Going further (optional)

- Add a rule for a new task type, for example formatting a file, and place it correctly in the priority order.
- Return a short rationale string alongside the tool so a caller can log why each choice was made.

## 8.13 Solution: Selecting Built-in vs Custom Tools

#### Key Takeaways

- Every task has a narrowest correct tool; selecting it avoids the quiet failures of using a general tool for a specific job.
- Domain operations must use the custom tools, which carry the schemas, approvals, and structured errors a built-in cannot.
- When Edit has no unique anchor, the reliable fallback is Read + Write.

#### Step-by-Step Solution

**1. Priority-ordered rules (`selection.py`).** The first matching rule wins, so domain operations and the Edit fallback come before the general file tools:

```python
_RULES = [
    (CUSTOM_INVENTORY, ("stock", "inventory level", "price", "return", "refund", "shrinkage")),
    ("Read+Write",     ("not unique", "no unique", "ambiguous anchor")),  # Edit-fails fallback
    ("Glob",           ("matching", "by name pattern", "extension", "glob", "*.")),
    ("Grep",           ("search", "callers", "find all", "occurrences", "where is")),
    # ...Bash, Write, Edit, Read
]
```

Ordering is the skill here: specific cases are checked before general ones.

**2. The safe default.** When nothing matches, `select_tool` returns `Read`, the most read-only, least destructive option.

**3. The whole project runs.** With selection in place, the full suite passes, including the end-to-end agent run that recovers from a transient timeout and halts-with-escalation on a permission error.

#### What You Just Proved

You built the framework that matches a task to the narrowest correct tool, kept domain operations on the custom tools, and handled the Edit-fails case with a fallback. That completes the picture this module has been building: well-structured results, differentiated descriptions, a scoped tool set with the right choice mode, and now a principled answer to "which tool for this task." Together they are what make an agent reliable enough to trust with real retail operations.

#### Solution Code

Compare your work to the full solution in `04-built-in-vs-custom-selection/solution/`. This is the complete project: the four exercises together are the finished inventory agent.

> ✅ **Checkpoint Q8** · *Select one* · answer in the [Answer Key](#answer-key)
>
> **Check your understanding:** Why must a "change the price of SKU-1003" task route to the custom
tool rather than an Edit on the data file?
>
> - **A.** The custom tool enforces the typed schema, the approval intercept, and structured errors that an Edit would bypass.
> - **B.** Edit cannot open JSON files.
> - **C.** The data file is read-only.

#### Common Mistakes to Avoid (Optional)

- **Reaching for Bash to grep.** When you need content search, the built-in Grep is the right tool; shelling out is harder to reason about and to debug.
- **Editing raw data for a domain change.** It looks faster and it skips every guarantee the domain tool provides. Route domain operations to the custom tools.
- **Forcing an Edit with no unique anchor.** If the target text is not unique, the Edit is unreliable. Read the file, change it in memory, and Write it back.

## 8.14 Tool Design Review

#### What You Built and Proved

You assembled a working inventory agent one layer at a time, and each layer was a real tool-design skill:

- **Structured tool results.** You returned one envelope from every tool and tagged each failure with a category an agent can act on, while keeping a zero result on the success path. You can now design results that let an agent retry, stop, or escalate on its own.
- **Differentiated descriptions.** You wrote descriptions that route reliably, with boundary clauses that keep two tools sharing an input apart, and you split a monolith into four single-purpose tools. You can now design tool interfaces an agent selects from correctly.
- **Distribution and tool_choice.** You scoped the agent to a small, reliable tool set and matched each workflow to the right choice mode, forced, `any`, or `auto`, with a guard for required ordering. You can now control how decisively an agent uses its tools.
- **Built-in vs custom selection.** You built a framework that maps a task to the narrowest correct tool, kept domain work on the custom tools, and handled the Edit-fails fallback. You can now pick the right type of tool for a job.

Put together, these are tool design as a reliability lever: the work that turns an agent demo into an agent a business will trust near its inventory and pricing.

> ✅ **Checkpoint Q9** · *Select one* · answer in the [Answer Key](#answer-key)
>
> **Review 1:** An agent tool times out talking to a flaky upstream service. Which error category
lets the harness retry it automatically?
>
> - **A.** `transient`
> - **B.** `validation`
> - **C.** `permission`
> - **D.** `business`

> ✅ **Checkpoint Q10** · *Select all that apply* · answer in the [Answer Key](#answer-key)
>
> **Review 2 (select all that apply):** Which choices improve an agent's tool-selection reliability?
>
> - **A.** Giving two tools that share an input a boundary clause naming the other.
> - **B.** Splitting a `mode`-driven monolith into single-purpose tools.
> - **C.** Adding every available tool so the agent always has an option.
> - **D.** Forcing the same `tool_choice` tool on every turn.

> ✅ **Checkpoint Q11** · *Select one* · answer in the [Answer Key](#answer-key)
>
> **Review 3:** A task says "find every caller of `process_return` in the codebase." Which tool fits?
>
> - **A.** Grep
> - **B.** Glob
> - **C.** The custom inventory tool
> - **D.** Bash

---

## Exercise & Reflection Review

### Exercise 1: Returning Structured Tool Results (screens 8.3–8.4)

**Goal.** Build the `ToolResult` envelope and four inventory handlers (`check_stock`, `update_price`, `process_return`, `flag_shrinkage`). Every handler returns a `ToolResult` and never raises. You also build `build_escalation` for blocked actions.

**Steps and why**

1. **`ToolResult.ok` / `ToolResult.fail`.** A failure records its category and message, and `isRetryable` is **looked up** from `_RETRYABLE`. Keeping the rule in one place means no caller can mislabel a failure.
2. **`to_wire`.** Serialize with camelCase aliases and drop `None` fields, so a success carries only `isError` and `data`.
3. **Map each failure to a category.** A bad or unknown SKU is `validation`. An unreachable warehouse is `transient`. A return past its window is `business`. A price change without approval is `permission`. The harness decides what to do based on that label.
4. **Zero stock is a success.** It returns `isError: false, quantity: 0`, which keeps a valid empty answer separate from an outage.
5. **Block before you mutate.** The approval check sits above the line that writes the price, so a blocked request leaves no side effect.

```python
_RETRYABLE = {ErrorCategory.TRANSIENT}

@classmethod
def fail(cls, category, message):
    return cls(is_error=True, error_category=category,
               is_retryable=category in _RETRYABLE, message=message)
```

**Verify.** Run `.venv/bin/pytest tests/test_structured_errors.py`. The tests should pass. *The export doesn't state a test count.*

| Bug | Fix |
|---|---|
| A success still shows `errorCategory` or `message` | Serialize by alias with exclude-none |
| A validation or business failure comes back retryable | Derive retryability from `_RETRYABLE`; don't set it by hand |
| The price changed even without approval | Move the permission check above the mutation |

**Connection to the project.** PriceScout's `execute_tool` retries every failure the same way. Categories would tell it which failures deserve a retry (a Firecrawl timeout is `transient`; a bad URL is `validation`). `extract_scraped_info` returning a "no saved information" message instead of raising follows the same never-raise rule.

### Exercise 2: Designing Differentiated Tool Descriptions (screens 8.6–8.7)

**Goal.** Write four `ToolContract`s in `contracts.py` with six fields each: purpose, inputs, outputs, boundary, example query, and edge case. Then write the priority-ordered keyword router in `router.py`.

**Steps and why**

1. **Use the same six fields for every tool.** A fixed skeleton forces you to state the boundary even when a tool seems obvious.
2. **`check_stock` and `process_return` name each other** in their "do not use for" clauses. They share a product-id input, so the description is the only tiebreaker.
3. **Order the router from most specific to most general** (shrinkage → return → price → stock), so the first match is the right tool.
4. **Register exactly four tools** and no `mode`, `action`, `operation`, or `command` parameter. If a tool needs a `mode`, it should have been split.

```python
"check_stock": ToolContract(
    purpose="Read-only lookup of on-hand inventory quantity for one SKU at one warehouse.",
    boundaries="Do not use this to process a return or any write. ... "
               "to take back merchandise use process_return. ...",
)
```

**Verify.** Run `.venv/bin/pytest tests/test_tool_definitions.py`. The tests should pass.

| Bug | Fix |
|---|---|
| A return gets routed to `check_stock` | Boundary clauses must name the neighbor; order router keywords specific-first |
| Parameters appear nested under `args` | Use flat, typed parameters, not a single Pydantic-model parameter |
| Routing rules written in the system prompt | Let the descriptions do the routing |

**Connection to the project.** `scrape_websites` and `extract_scraped_info` both take provider/URL-shaped input. A boundary on each ("do not scrape again to answer questions; use `extract_scraped_info`") cuts needless re-scrapes and API spend.

### Exercise 3: Distributing Tools and Setting tool_choice (screens 8.9–8.10)

**Goal.** Implement `anthropic_tool_schemas` (`bridge.py`), plus `tool_choice_for`, `build_messages_request`, and `ReturnWorkflowGuard` (`policy.py`).

**Steps and why**

1. **Build the schema list only from `server.list_tools()`.** That's four tools in and four out, with nothing out of scope, staying within the course's 4–5 tools per agent.
2. **Pick one mode per workflow.** `{"type":"tool","name":"check_stock"}` when sequence matters, `{"type":"any"}` when some tool call is required, `{"type":"auto"}` otherwise.
3. **Force only the first turn.** Forcing a tool on every turn makes the agent loop forever.
4. **Add a guard.** `process_return` is refused until a `check_stock` has been recorded. The rule lives in testable code, not just in the forced first turn.

```python
def anthropic_tool_schemas(server):
    tools = asyncio.run(server.list_tools())
    return [{"name": t.name, "description": t.description,
             "input_schema": t.inputSchema} for t in tools]
```

**Verify.** Run `.venv/bin/pytest tests/test_tool_distribution.py`. The tests should pass.

| Bug | Fix |
|---|---|
| `asyncio.run() cannot be called from a running event loop` | Call it from sync code, or `await list_tools()` directly |
| The forced tool gets called over and over | Force only the first turn, then use `auto` |
| An out-of-scope tool appears | Build the list only from `server.list_tools()` |

**Connection to the project.** PriceScout's `Server.list_tools` builds exactly this `{name, description, input_schema}` shape. Because you merge tools from three servers, keep an eye on list size and description clarity.

### Exercise 4: Selecting Built-in vs Custom Tools (screens 8.12–8.13)

**Goal.** Fill the `_RULES` priority table and the default in `select_tool` (`selection.py`). Each task should map to the narrowest correct tool.

**Steps and why**

1. **Domain operations go first**, so stock, price, return, refund, and shrinkage always route to the custom tool. A built-in would bypass the schema, the approval check, and the structured errors.
2. **The Edit-fails rule comes next.** "Not unique" or "ambiguous anchor" routes to Read + Write.
3. **Then the file tools.** Glob for name patterns, Grep for content search, then Bash, Write, Edit, and Read.
4. **Default to `Read`**, the safest read-only choice, when nothing matches.

**Verify.** Run `.venv/bin/pytest tests/test_tool_selection.py`, then the whole suite with `.venv/bin/pytest`. The full suite should pass, including the end-to-end run that recovers from a timeout and escalates on a permission error.

| Bug | Fix |
|---|---|
| A domain task goes to Grep or Read | Move the domain rule to the top |
| A normal edit goes to Read + Write | Narrow the fallback keywords to the no-unique-anchor case |
| An unmatched task raises an error | Return the safe default (`Read`) |

**Connection to the project.** Pricing data should be fetched through your custom scraper and stored through the SQLite server, not through generic shell or file tricks.

### Reflection model answers

> **Derived answer: Reflection 8.1 (where a wrong action hurts most).** Damage peaks at irreversible writes to a system of record: a price pushed live, money moved, a message sent. The system only *knows* something went wrong if tool results carry structured failure information and checks run *before* the action. Otherwise it reads a vague result as success and carries on.

> **Derived answer: Reflection 8.2 (why a plain error fails).** "error: something went wrong" doesn't say whether retrying could help, so the agent can't choose between retrying, stopping, and escalating. The smallest useful addition is an **error category** (transient, validation, business, or permission) with retryability derived from it.

> **Derived answer: Reflection 8.5 (`send_email` vs `schedule_email`).** Both accept a recipient and a body, so the schema can't tell them apart and only the description can. Boundaries: *send_email*, "Sends immediately. Do not use when a future send time is given; use schedule_email." *schedule_email*, "Only for sending at a specified future time. Do not use to send now; use send_email."

> **Derived answer: Reflection 8.8 (log a ticket first).** Which tools the agent *sees* is distribution; how it *may choose* is `tool_choice`. They're separate levers. Force the ticket tool on the first turn (`{"type":"tool","name":"log_ticket"}`), then switch to `auto` so the agent can answer. Forcing it every turn would loop.

> **Derived answer: Reflection 8.11 (rename on 12 lines).** Fall back to Read + Write. Edit needs a unique anchor, and this text isn't unique, so a forced Edit could fail or change the wrong line. Reading the whole file and writing it back is the reliable path.

---

## Answer Key

All answers are **Official**, taken from the course quiz data (`is_correct` flags).

| Q | Screen | Type | Answer | Question |
|---|---|---|---|---|
| Q1 | 8.2 | Single | **A** | Which of these failures should an agent be allowed to retry automatically? |
| Q2 | 8.4 | Multi-select | **A, B** | Which statements about the `ToolResult` contract are true?  (Select all that apply.) |
| Q3 | 8.5 | Single | **A** | Why do four single-purpose tools route more reliably than one `manage_inventory` tool with a `mode` parameter? |
| Q4 | 8.7 | Single | **A** | A new teammate proposes merging `check_stock` and `process_return` into one `handle_product(action, sku)` tool to "reduce duplication." What is the strongest reason not to? |
| Q5 | 8.8 | Single | **A** | Your agent must always produce a structured tool call in response to a request and never reply with plain text. Which `tool_choice` mode fits? |
| Q6 | 8.10 | Multi-select | **A, C** | Which are true about `tool_choice` and tool distribution?  (Select all that apply.) |
| Q7 | 8.11 | Single | **A** | **Checkpoint:** A task says "change the on-hand stock count for SKU-1002." Which tool is correct? |
| Q8 | 8.13 | Single | **A** | **Check your understanding:** Why must a "change the price of SKU-1003" task route to the custom tool rather than an Edit on the data file? |
| Q9 | 8.14 | Single | **A** | **Review 1:** An agent tool times out talking to a flaky upstream service. Which error category lets the harness retry it automatically? |
| Q10 | 8.14 | Multi-select | **A, B** | **Review 2 (select all that apply):** Which choices improve an agent's tool-selection reliability? |
| Q11 | 8.14 | Single | **A** | **Review 3:** A task says "find every caller of `process_return` in the codebase." Which tool fits? |

### Course feedback for every option

*In the quiz data, each option's feedback is shown when the learner gets that option wrong (picks a wrong one, or misses a correct one).*

**Q1.** Which of these failures should an agent be allowed to retry automatically?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | A warehouse API call that timed out. | ✔ | Correct. A timeout is transient and usually clears on a second attempt. |
| B | A price change submitted without manager approval. | ✘ | No. A permission failure must not be retried as-is; it needs approval first. |
| C | A return requested 40 days after purchase when the window is 30 days. | ✘ | No. That is a business-rule rejection; retrying changes nothing. |
| D | A malformed SKU like 'SKU-12'. | ✘ | No. That is a validation failure; the same bad input will fail again. |

**Q2.** Which statements about the `ToolResult` contract are true?

(Select all that apply.)

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | A success result omits the error fields entirely. | ✔ | Correct. `to_wire` drops the None error fields on success. |
| B | Retryability is derived from the error category. | ✔ | Correct. Only `transient` is in the retryable set. |
| C | A zero-stock lookup returns `isError: true`. | ✘ | No. Zero stock is a successful result with quantity 0. |
| D | A handler may raise an exception for an unknown SKU. | ✘ | No. An unknown SKU is returned as a validation failure; nothing raises across the boundary. |

**Q3.** Why do four single-purpose tools route more reliably than one `manage_inventory`
tool with a `mode` parameter?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | Each tool can carry a precise, single-purpose description the model can match against. | ✔ | Correct. Precision per tool is exactly what the model needs to choose well. |
| B | Fewer tools always route better than more tools. | ✘ | Not here. The win is precision per tool, not tool count; the monolith hides four behaviors behind one vague description. |
| C | A `mode` parameter is slower to execute. | ✘ | Execution speed is not the issue; the problem is that one description cannot be precise about four behaviors. |

**Q4.** A new teammate proposes merging `check_stock` and `process_return`
into one `handle_product(action, sku)` tool to "reduce duplication." What is the strongest reason
not to?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | One description would have to cover both behaviors, so it cannot be precise enough for reliable routing. | ✔ | Correct. Precision per tool is what makes routing reliable; one tool hides two jobs behind a vague description. |
| B | Two tools run faster than one. | ✘ | Speed is not the issue; reliable selection is. |
| C | The Messages API does not allow a parameter named `action`. | ✘ | It is allowed; the problem is that a mode parameter forces a vague description. |

**Q5.** Your agent must always produce a structured tool call in response to a request and
never reply with plain text. Which `tool_choice` mode fits?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | `any`: the model must call some tool, but picks which. | ✔ | Correct. `any` guarantees a tool call without dictating which tool. |
| B | `auto`: the model decides whether to use a tool. | ✘ | No. `auto` allows a plain-text reply, which you want to prevent here. |
| C | Forced single tool by name. | ✘ | That works only when you know the exact tool in advance; here any of several tools is acceptable. |

**Q6.** Which are true about `tool_choice` and tool distribution?

(Select all that apply.)

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | A shorter, scoped tool list improves selection reliability. | ✔ | Correct. Fewer, well-scoped tools are easier for the model to choose among. |
| B | Forcing a specific tool should usually be applied to every turn of the conversation. | ✘ | No. Force the first turn, then switch to `auto`, or the agent loops on the forced tool. |
| C | `any` guarantees the model calls some tool. | ✔ | Correct. `any` requires a tool call but lets the model pick which one. |
| D | `auto` forbids a plain-text reply. | ✘ | No. `auto` lets the model answer in text or call a tool. |

**Q7.** **Checkpoint:** A task says "change the on-hand stock count for SKU-1002." Which tool is correct?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | The custom inventory tool. | ✔ | Correct. Domain operations must use the custom tools so schemas, approvals, and structured errors apply. |
| B | Edit, to change the number in the data file. | ✘ | No. Editing the raw data file bypasses the typed schema and structured errors the domain operation requires. |
| C | Grep, to find the current value. | ✘ | Grep only searches; it cannot perform the domain write safely. |

**Q8.** **Check your understanding:** Why must a "change the price of SKU-1003" task route to the custom
tool rather than an Edit on the data file?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | The custom tool enforces the typed schema, the approval intercept, and structured errors that an Edit would bypass. | ✔ | Correct. Domain guarantees live in the custom tool, not in a raw file edit. |
| B | Edit cannot open JSON files. | ✘ | Edit can open the file; the problem is it bypasses the domain guarantees. |
| C | The data file is read-only. | ✘ | The issue is the bypassed schema, approval, and error handling, not file permissions. |

**Q9.** **Review 1:** An agent tool times out talking to a flaky upstream service. Which error category
lets the harness retry it automatically?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | `transient` | ✔ | Correct. Only transient failures are retryable. |
| B | `validation` | ✘ | Validation means bad input; retrying the same input fails again. |
| C | `permission` | ✘ | Permission failures must not be retried as-is; they need approval. |
| D | `business` | ✘ | A business-rule rejection will not change on retry. |

**Q10.** **Review 2 (select all that apply):** Which choices improve an agent's tool-selection reliability?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | Giving two tools that share an input a boundary clause naming the other. | ✔ | Correct. Boundaries disambiguate look-alike tools. |
| B | Splitting a `mode`-driven monolith into single-purpose tools. | ✔ | Correct. Each tool can then carry a precise description. |
| C | Adding every available tool so the agent always has an option. | ✘ | No. A longer list degrades selection; scope it. |
| D | Forcing the same `tool_choice` tool on every turn. | ✘ | No. That loops; force the first turn, then use `auto`. |

**Q11.** **Review 3:** A task says "find every caller of `process_return` in the codebase." Which tool fits?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | Grep | ✔ | Correct. Content search across files is Grep's job. |
| B | Glob | ✘ | Glob matches file names and paths, not contents. |
| C | The custom inventory tool | ✘ | That is for domain operations, not codebase search. |
| D | Bash | ✘ | Use the built-in Grep rather than shelling out for content search. |

> **Answer-key oddity:** in this lesson the correct option is always listed first (A). Don't learn to guess by position.
