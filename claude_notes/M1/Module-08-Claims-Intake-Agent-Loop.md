# Module 8 — Build a Claims Intake Agent with a stop_reason-Driven Loop

> **Course:** AI Engineering with Claude (Udacity) › Harness Engineering with Claude and Claude Code · Lesson 8 of 16  
> **Source:** learner's HTML export of the lesson pages. No personal data was present.

**At a glance:** 11 pages · 4 video transcript(s) · 3 exercise(s) · 3 checkpoint question(s) — **official** answers · 3 reflection prompt(s) — **derived** answers

## Contents

*Screen times aren't included in the export, so pages are listed in course order.*

1. [Introduction to Building a Claims Intake Agent with a stop_reason-Driven Loop](#1-introduction-to-building-a-claims-intake-agent-with-a-stop_reason-driven-loop)
2. [The Agentic Loop Lifecycle](#2-the-agentic-loop-lifecycle)
3. [Exercise: Build the Agentic Loop](#3-exercise-build-the-agentic-loop)
4. [Solution: Build the Agentic Loop](#4-solution-build-the-agentic-loop)
5. [Tools Are the Agent's API](#5-tools-are-the-agents-api)
6. [Exercise: Define the Tool Kit and Add the Anti-Pattern Audit](#6-exercise-define-the-tool-kit-and-add-the-anti-pattern-audit)
7. [Solution: Define the Tool Kit and Add the Anti-Pattern Audit](#7-solution-define-the-tool-kit-and-add-the-anti-pattern-audit)
8. [Dynamic Decomposition vs. Prompt Chaining](#8-dynamic-decomposition-vs-prompt-chaining)
9. [Exercise: Wire Up Clarification and Escalation, Run the Fixtures End-to-End](#9-exercise-wire-up-clarification-and-escalation-run-the-fixtures-end-to-end)
10. [Solution: Wire Up Clarification and Escalation, Run the Fixtures End-to-End](#10-solution-wire-up-clarification-and-escalation-run-the-fixtures-end-to-end)
11. [The Agentic Loop Review](#11-the-agentic-loop-review)
12. [Exercise & Reflection Review](#exercise--reflection-review)
13. [Answer Key](#answer-key)

---

## 1. Introduction to Building a Claims Intake Agent with a stop_reason-Driven Loop

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

Hi, and welcome to the first project of the course. A property insurance carrier takes hundreds of first touch claims a day, and everyone needs the same fast decision. What kind of claim is this, how serious is it, and who should handle it? Get it wrong and an adjuster finds out hours later. In this project, we build the agent that makes that first call, and the thing driving it is a single loop.

We have a finished agent running against eight real claim fixtures. Watch the terminal. Each claim comes in as a plain statement from a policy holder. Agent works it. It looks up the policy, gathers the facts, decides the claim type and severity, and then either routes it to the right adjust a queue or escalates it to a human.

Eight claims, each one finishing on its own. No fixed script telling it the order. Now that it is done, we get a summary. Seven of the eight claims were routed across four queues, and one was escalated because the agent wasn't confident enough to route it safely. Notice it knew the difference.

It didn't force a guess on the hard one. It handed the one to a person with a structured summary. Now, the moment I want you to see. This is a trace for a water damage claim, one turn per line. Water damage is ambiguous, it could be property damage, or it could be liability.

Follow the terns, it looks up the policy, records the facts, and then right here, it asks the claimant a question. What was the source of the water? Nothing in the code asked it to do that. Here we have the model asking what was the cause for the flooding. No branch, no rule.

It looked at the facts, saw the ambiguity, and decided a question was the right next step. Only after the reply, a burst supply line under the claimant's own sink. Does it commit to property damage with high confidence and route it? This is the whole idea of this course in one moment. Agents plan came from the model, not from us.

You'll build this in three steps. First, the loop that drives every turn, then the toolkit that gives the agent its actions with a static audit that keeps the decision making in the model and out of your code. Finally, the clarification and escalation that produced the moment you just saw. By the end, this whole thing is yours. Let's start with the loop.

</details>

### Welcome to the Project

In this project, you'll build the harness pattern that almost every production agent on the Claude API uses. Think of the role you're stepping into: the AI engineer whose job is to *"build an agent that calls tools, decides what to do next, and knows when to stop."* That work shows up on platform and applied-AI teams everywhere there's a high-volume, first-touch workflow — an insurance carrier triaging inbound claims, an IT help desk routing tickets, a support team handling refunds, a healthcare desk pulling history.

The business outcome you're building toward is **first-touch triage**: the step that decides whether a case goes to the matching specialist, gets a follow-up question, or escalates to a human reviewer with full context. Get that step wrong and an adjuster discovers the mismatch hours later. Get it right and your team takes back the minutes per case that the whole volume runs on.

> **Heads up — this is a hands-on, code-first project,** a step up from the concept lessons and quizzes. You'll read and write real Python and drive a `stop_reason` loop against a `pytest` suite. Each step ships a `starter/` with `TODO` blocks and a `solution/` to check against, and the tests run offline with a scripted client — no API calls, no cost. If a term is new, that's expected: go a step at a time and lean on the comments in the starter files.

### See the Finished Project in Action

Before you build anything, take a look at where you're headed. The preview video shows the finished project running end-to-end against 8 realistic claim fixtures. You'll see the claims pile up in the terminal, each one terminating cleanly with either a route to one of four adjuster queues or an escalation to a human reviewer. The video closes on the trace file for one ambiguous water-damage claim, where the model emits a clarifying question to the claimant *on its own* before committing to a classification. That moment — the model choosing its own next step — is dynamic decomposition, and by the end of this lesson you'll have built it.

### In This Lesson You Will Learn How To

- Implement an agentic loop whose control flow is driven by `response.stop_reason` — terminating on `end_turn`, continuing on `tool_use`, and raising on any other value.
- Build a model-driven tool kit that exposes the agent's choices through tool schemas and Graceful Tool Failure, then verify with a static AST audit that decision logic doesn't leak into Python branches.
- Use clarification and escalation tools to make the agent's decomposition dynamic, so the next action emerges from what the agent just learned instead of from a pre-planned pipeline.

By the end of this lesson, you'll have a working claims intake agent for a property insurance carrier. The agent takes a claimant's opening statement and a policy id, gathers facts through a focused tool kit, classifies the claim into one of four types (`property_damage`, `theft`, `liability`, or `auto`), assesses severity, and chooses one of two terminal actions. It routes the claim to the matching adjuster queue when its classification is confident enough, and it escalates to a human reviewer when it isn't — with a structured handoff payload that names the candidate types and what would resolve the uncertainty.

You are not writing a fixed pipeline. The agent decides at every turn what to do next, based on what it has just learned. That distinction is the spine of the lesson.

### How the Project Unfolds

The project assembles in three cumulative exercises. Each one picks up where the previous one left off, so by the end of Exercise 3 you hold the full working project.

<table>
<thead>
<tr>
<th>#</th>
<th>Exercise</th>
<th>What you add</th>
</tr>
</thead>
<tbody><tr>
<td>1</td>
<td>Build the agentic loop</td>
<td><code>loop.py</code>: the <code>while True:</code> body that triages on <code>response.stop_reason</code>.</td>
</tr>
<tr>
<td>2</td>
<td>Define the tool kit and add the anti-pattern audit</td>
<td><code>tools.py</code>: four fact-gathering and classification tools, the Graceful Tool Failure structure, and four AST tests that audit <code>loop.py</code> against the named Module 1 anti-patterns.</td>
</tr>
<tr>
<td>3</td>
<td>Wire up clarification and escalation, run the fixtures end-to-end</td>
<td><code>tools.py</code> extended with the three remaining tools (clarification plus two terminal tools), the system prompt, and the runner wiring. The agent now processes all 8 fixtures end-to-end.</td>
</tr>
</tbody></table>

Each exercise leaves the project in a runnable state. Exercise 1 makes the unit tests for the loop pass. Exercise 2 brings the tool-dispatcher tests and the anti-pattern audit online. Exercise 3 makes python -m claims_intake.run --all work end-to-end against the live API.

### What You'll Have at the End

* A Python package, `claims_intake`, runnable as python -m claims_intake.run --all, that processes 8 fixture claims end-to-end and writes per-claim trace files, routing records, and escalation records.
* A unit test suite covering the loop, the tool kit, the fixture set, and four named anti-patterns. All 30 tests green.
* A reference implementation of `stop_reason`-driven loop control that you can lift into any later harness you build.

### Resources

* Starter code for Exercise 1: the `exercises/01-loop/starter/` directory in the project workspace.
* Claude Messages API docs for tool use.
* A Claude API key with about $1 of credit (the full project, including iteration, comes in well under $10 on Haiku 4.5).

## 2. The Agentic Loop Lifecycle

Before you build the claims intake loop, let's walk through the lifecycle on a toy example. A two-tool weather agent will do nicely. The point of this demo is to see the four moments of every agentic turn in isolation: **send**, **inspect `stop_reason`**, **execute tools**, **thread results back**.

### The Four Moments of Every Turn

Every iteration of the loop does the same four things, in this order:

1. **Send.** You call `client.messages.create(...)` with the running message history, the tool schemas, and the system prompt. This is the only point where the loop talks to the model.
2. **Inspect `stop_reason`.** The response carries a `stop_reason` field, and that field is the signal that crosses the boundary between the model and your harness. It says *what the model wants the harness to do next*: keep going (`tool_use`), return (`end_turn`), or stop because something unplanned happened (`max_tokens`, `pause_turn`, `refusal`, `stop_sequence`).
3. **Execute tools.** If `stop_reason == "tool_use"`, the response also contains one or more `tool_use` blocks. Each one names a tool and gives its arguments. You execute every one and collect the results.
4. **Thread results back.** You append the model's assistant turn to the message history, then append **one** user turn whose `content` is a list of `tool_result` blocks, each matched to its `tool_use_id`. Then you loop. The next iteration sends the extended history and the model picks the next move.

When `stop_reason == "end_turn"`, you skip steps 3 and 4 and return. The model is done.

### What "The Model Controls the Loop" Actually Means

Here's the part worth slowing down on. The loop you're about to write is mechanical. The same three or four lines triage `stop_reason` no matter what the agent is doing. What varies — what tool to call, when to call it, when to stop — lives inside the model. The harness's whole job is to give the model a faithful channel for that decision.

That sounds abstract, so here's a concrete version. Suppose the agent is gathering weather data. On turn 1 the model decides to call `lookup_forecast("New York")`. On turn 2 it sees a low chance of rain and decides to call `lookup_forecast("Boston")` because the user asked about both cities. On turn 3 it has enough information and produces a text answer with `stop_reason == "end_turn"`. The harness has no idea which cities are involved, no idea how many turns the agent will take, no idea what order the forecasts will arrive in. And it doesn't need to know. It runs the same `while True:` body each turn.

### Key Steps to Take Away

- The signal that drives control flow is `response.stop_reason`. Nothing else. Not the message text. Not a turn counter. Not the presence of a magic string.
- A `tool_use` response can contain multiple `tool_use` blocks in one assistant turn. You execute all of them and return all of their `tool_result` blocks in *one* following user turn.
- Anything other than `tool_use` or `end_turn` is an unplanned state. Raise an exception that names the offending value, instead of guessing.
- The trace is the lifecycle artifact. One JSON object per turn, with `stop_reason` and the `tool_use` blocks called, is enough to reconstruct any conversation after the fact.

### A Small Worked Example

Here's the structure of the loop body in pseudocode. You'll write the real version in the next exercise.

```python
while True:
    response = client.messages.create(...)        # Send

    # Inspect
    if response.stop_reason == "end_turn":
        return FinalState(...)

    if response.stop_reason == "tool_use":
        # Execute tools
        tool_results = [
            {"type": "tool_result",
             "tool_use_id": block.id,
             "content": run_tool(block.name, block.input)}
            for block in response.content
            if block.type == "tool_use"
        ]
        # Thread results back: one assistant turn + one user turn with ALL results
        messages.append({"role": "assistant", "content": response.content})
        messages.append({"role": "user", "content": tool_results})
        continue

    raise UnexpectedStopReason(response.stop_reason)
```

Read that twice. The next exercise asks you to write a version of it on a real harness, with a real trace, against a real test suite.

> 💭 **Reflection R1:** Look at the pseudocode above. Suppose the model returns a response with `stop_reason == "max_tokens"`.
> 
> What should the loop do, and why does guessing — silently retrying, or treating it like `end_turn` — get you into trouble later?
>
> *Derived answer: see "Exercise & Reflection Review" below (R1).*

## 3. Exercise: Build the Agentic Loop

> Picking up from the demo: you've seen the four moments of every agentic turn (send, inspect `stop_reason`, execute tools, thread results back). Now you'll implement those four moments in a real harness, against a real test suite, on top of the project's bootstrap scaffold.

### What You're Learning Here

An agent harness is a loop the model controls. On each iteration the harness does one thing: send the messages to the model. Then it reads `response.stop_reason` to decide what to do next. The mental model to hold onto is **separation of concerns** — the *harness* owns the loop, the *model* owns the decision, and the signal that crosses the boundary is `stop_reason`.

Here's the contract in three lines:

- When `stop_reason == "end_turn"`, the model is done. Return.
- When `stop_reason == "tool_use"`, the model wants to use one or more tools. Execute every one, package the results into a *single* user turn of `tool_result` blocks, and ask the model again.
- Anything else is unplanned. Raise an exception that names the value.

The non-obvious bit — the one that bites almost every first agentic loop — is the multi-tool turn. A single assistant response can carry several `tool_use` blocks at once, and the matching protocol requires them all to come back in one following user turn, with the `tool_use_id`s lined up. Returning them as several user turns is the most common message-format error you'll hit, and the Claude API rejects it.

(See the preceding demo for a worked weather-agent example of the four moments in isolation.)

### Now Apply It to the Claims Intake Loop

The good news: the starter package `claims_intake` is already wired together. The client factory, the `Budget` class, the `Tracer`, the `ClaimSession` dataclass, the `FinalState` dataclass, the `UnexpectedStopReason` exception, and the loop's signature are all in place. The `while True:` header, `budget.check()`, `client.messages.create(...)`, and the per-turn token bookkeeping are provided. Your job is the body of the iteration: build the trace record, write it, and triage `response.stop_reason`.

#### What You'll Build

The function body of `claims_intake.loop.run(...)` between the API call and the implicit end of the `while True:` block.

#### Requirements

* The loop terminates only when `response.stop_reason == "end_turn"`. It returns a `FinalState` carrying the messages, token totals, turn count, and the final assistant content.
* The loop continues only when `response.stop_reason == "tool_use"`. It executes every `tool_use` block via `tool_executor(block.name, dict(block.input))` and appends a single user turn whose `content` is the list of matching `tool_result` blocks.
* Any other `stop_reason` raises `UnexpectedStopReason` naming the turn and the offending value. No silent retry.
* Each iteration writes one JSON object to the tracer with these keys: `turn`, `stop_reason`, `tool_calls`, `latency_ms`, `input_tokens`, `output_tokens`. `tool_calls` is a list of `{id, name, input}` dicts, one per `tool_use` block in the response.

#### How This Exercises stop_reason-Driven Control Flow

Writing the triage body forces the loop to terminate on `end_turn`, continue on `tool_use`, and raise on anything else — which is the structural form of "the model controls the loop."

#### Resources

* Starter code: the `01-LOOP/starter/` directory in the project workspace.
* Provided scaffolding to lean on: `claims_intake/budget.py`, `claims_intake/tracer.py`, `tests/fakes.py`.
* Claude Messages API tool-use format reference.

**Task checklist** — Work through these tasks in order. Each one names the goal, not the keystrokes.

- [ ] Open starter/claims_intake/loop.py and read the function signature and the existing scaffold above the TODO.
- [ ] Build the per-turn trace record (turn, stop_reason, tool_calls, latency_ms, input_tokens, output_tokens) and call tracer.write(record).
- [ ] Handle the end_turn case: append the assistant turn to working_messages, return a FinalState.
- [ ] Handle the tool_use case: append the assistant turn, then for every tool_use block call tool_executor(name, input), collect the results into matching tool_result blocks, append a single user turn containing all of them, and continue the loop.
- [ ] Handle the fallback: raise UnexpectedStopReason naming the turn and the stop_reason.

*On completion:* Nice work — your `loop.run(...)` is now a real agentic loop. Run `pytest tests/test_loop.py -v` to verify against the 5 scripted scenarios.

> 🖥️ *Workspace opens at* `/workspace/Build a Claims Intake Agent with a stop_reason-Driven Loop/exercises/01-loop`

## 4. Solution: Build the Agentic Loop

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

In this exercise, we build the single most important piece of the whole project. The agentic loop. It's the function that drives every turn the agent ever takes. Here's the idea. An agent harness is a loop the model controls.

By end of this video, you'll have a loop whose control flow is driven entirely by the model's stop_reason. It returns on end_turn, continues on tool_use and refuses to guess on anything else. Here is the loop.py file from the Stata file. Most of the harness is already here. The function signature that's highlighted and the messages list, the turn counter, and inside the loop, we have the create call and the token bookkeeping.

What's missing is the part that makes this an agent. Right now, the loop sends one request then hits this NotImplementedError. Our job is to replace it. There are two tasks here build a trace record for the turn and triage on models stop_reason. Our first task is the trace record.

Before the loop makes any decision, we write down what is happening on this turn. This trace is the agent's flight recorder, one JSON line per turn. Later, we can reconstruct exactly what the model does and what it costs without rerunning anything. Let me replace this with the tool_calls list and the tracer write function. The response content here can contain a mix of blocks, text the model writes, and the tool use blocks.

We keep only the tool_calls, so we filter on the block type. The get attribute with a default is just defensiveness so a surprise block can't crush the trace. Then we write the records turn, the stop_reason, the tools_called, latency, and the tokens. Our second task is the triage. This is the heart of the whole module.

The model has just told us it's stop_reason, and that single field is what decides what we do next. Not the text wrote, not a turn counter, just the stop reason. Let's handle those cases now. Here I'm going to replace all these comments with the first case, which is the end_turn. This means the model has finished.

It has nothing more to ask for. We append the model's final turn, so the caller can read the reply and we return the final state. Notice what we are not doing, not checking whether the text looks finished, not stopping on turn limit, the loop ends here, and only here. Only because the stop_reason is end_turn, and let's look at the Case 2. This is the tool_use.

The model wants to call one or more tools before it can continue. Here we append the assistant turn. Then we walk its blocks for every tool_use block. We hand the name and input to the tool_executive, and we wrap whatever comes back as a tool result, tagged with the same ID the model used. It knows which answer goes with which request.

Here's the detail people get wrong. Watch this line. All the tool results, go back in one user turn as a list. Ask for three tools, and that's still one user message with three tool result blocks. Send them separately and the API rejects the conversation.

Then we continue and the loop sends again with the results now in the history. Finally, the case for everything else. Maybe the model stops because it hits max tokens, maybe it refuses. These are the states we did not plan for. We raise, and we name the turn and the offending value.

We do not retry and we do not treat max tokens as success. A surprise should show up loudly, not hide inside the loop. Three branches, return, continue, or raise. The function is done. Now that the loop is written, how do we know it's correct?

This starter ships with a test suit for exactly this loop in tests directory in the test loop.py file. We didn't write these, they come with the exercise. They use a scripted fake client, so they run offline and costs nothing. Let's run them. Here's the Python program I'm running and I see that all five tests have passed.

Let's look at what are these five tests. Here we have the test directory and the test loop file. The first one, checks the loop_terminates_on_end_turn, and we have the second that checks if the loop_continues_on_tool_use, and here we have the third one. This is an important one. When the model asks for several tools in one turn, it checks their results go back correctly in a single user turn.

We have the fourth that checks that the loop_raises_on_unexpected_stop_reason, and finally, the fifth that checks if the budget stops a runaway. This is when the token cap is exceeded. That's every branch we wrote confirmed in a single command. Let's take a step back and read what we have built. No way does this loop read the model's words.

No way does it count turns against a ceiling. The decision is to keep going. To call tools or to stop lives in the model and reaches us through one field, that is the stop_reason. That's what we mean when we say the model controls the loop. This shape, send, inspect, act is the skeleton of every agent you build in this program.

Our loop works, but it has no tools yet. That's the next exercise.

</details>

### Step-by-Step Solution

Let's walk through the loop body one branch at a time.

**Step 1. Build the trace record.** Before the triage, extract the `tool_use` blocks from `response.content` for the trace's `tool_calls` field, then call `tracer.write(...)` with a dict of `turn`, `stop_reason`, `tool_calls`, `latency_ms`, `input_tokens`, `output_tokens`. The trace is your lifecycle artifact: anyone reading it later sees one JSON object per turn with the signal that drove control flow at that turn.

```python
tool_calls = [
    {"id": b.id, "name": b.name, "input": b.input}
    for b in response.content
    if getattr(b, "type", None) == "tool_use"
]
tracer.write({
    "turn": turn,
    "stop_reason": response.stop_reason,
    "tool_calls": tool_calls,
    "latency_ms": round(latency_ms, 1),
    "input_tokens": input_tokens,
    "output_tokens": output_tokens,
})
```

**Step 2. The `end_turn` branch.** Append the assistant's content to `working_messages` and return a `FinalState`. The assistant's last turn belongs in the message history so the caller can read the final text reply. This is the *terminate-iff* half of the contract: the loop returns only on `end_turn`, never on something that merely looks like a finished response.

```python
if response.stop_reason == "end_turn":
    working_messages.append({"role": "assistant", "content": response.content})
    return FinalState(
        messages=working_messages,
        total_input_tokens=total_input,
        total_output_tokens=total_output,
        turn_count=turn,
        final_content=list(response.content),
    )
```

**Step 3. The `tool_use` branch.** Append the assistant's content, then iterate over `response.content`, skipping non-`tool_use` blocks, calling `tool_executor` on each, and collecting matching `tool_result` blocks. All of them get appended in **one** user turn whose `content` is the list of `tool_result` dicts. Then `continue`. This is the *continue-iff* half of the contract, plus the multi-tool protocol the API requires.

```python
if response.stop_reason == "tool_use":
    working_messages.append({"role": "assistant", "content": response.content})
    tool_results: list[dict[str, Any]] = []
    for block in response.content:
        if getattr(block, "type", None) != "tool_use":
            continue
        result_content = tool_executor(block.name, dict(block.input))
        tool_results.append({
            "type": "tool_result",
            "tool_use_id": block.id,
            "content": result_content,
        })
    working_messages.append({"role": "user", "content": tool_results})
    continue
```

**Step 4. The fallback.** Anything else raises. The exception message names the turn and the offending value, so a downstream operator reading a crash log can see exactly what happened. This is the *raise-on-unexpected* half of the lifecycle: the loop does not guess on `max_tokens`, `stop_sequence`, `pause_turn`, or `refusal`. It surfaces the unplanned state.

```python
raise UnexpectedStopReason(
    f"turn {turn}: unexpected stop_reason={response.stop_reason!r}"
)
```

> 🖥️ *Workspace opens at* `/workspace/Build a Claims Intake Agent with a stop_reason-Driven Loop/exercises/01-loop`

### Solution Code

Compare your work to the full solution in the `exercises/01-loop/solution/claims_intake/loop.py` file in the project workspace. The reference for the multi-tool turn protocol is the Claude Messages API tool-use docs.

### How the Solution Demonstrates the Agentic Loop

You just wrote a loop where `response.stop_reason` is literally the value that decides what the harness does next. The `if`/`if`/`raise` you typed is the structural form of "the model controls the loop." Read your own code back: nowhere does it read the model's text output, and nowhere does it count turns against a hard-coded ceiling. The decision authority lives in the model and crosses the boundary through `stop_reason`. That's the pattern every later module in this course extends — when you build a multi-agent orchestrator down the road, the outer coordinator's loop has the same structure as the one you just wrote.

### Common Mistakes to Avoid (Optional)

- **Reading the message text to decide whether to stop.** It's tempting to check whether the last text block contains the word "done" or "finished." This breaks the moment the model says "we're done here" but means it as conversational filler, not as a control signal. `stop_reason` is the signal. Trust it.
- **One user turn per tool on a multi-tool response.** This is the most common message-format error in first agentic loops. The API rejects it with a confusing error about message ordering. The fix is always: all the `tool_result` blocks go in one user turn, with matching `tool_use_id`s.
- **Silently continuing on `max_tokens`.** A loop that re-issues the request on `max_tokens` looks robust until you discover it has been silently truncating outputs for weeks. Raise instead. If you need higher `max_tokens`, raise it explicitly; the loop should not paper over it.
- **Capping iterations with `while turn_count < 10`.** A counter cap masks runaway loops instead of fixing them. The provided `Budget` object is the right safety mechanism: it caps on token spend and wall-clock, both sourced from configuration, and raises `BudgetExceeded` when hit. Exercise 2's AST audit will fail your project if the counter cap creeps back in.

## 5. Tools Are the Agent's API

You have a loop. Now you need to teach it what to do. The model only has the actions you give it through tool schemas — nothing more. This demo shows what those schemas look like on the wire, why **Graceful Tool Failure** matters, and how a static AST audit catches decision logic that sneaks back into Python.

### Tools as the Action Space

Think of every tool schema as one entry on a menu the model reads. The model picks an item by name and fills in its parameters. The harness executes the item and threads the result back. That's the whole interaction.

A minimal tool schema looks like this:

```python
{
    "name": "lookup_policy",
    "description": (
        "Look up a policyholder's coverage record. Use this early in the "
        "conversation to confirm the policy exists. Returns coverage, "
        "deductible, status, and policy_holder."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "policy_id": {"type": "string", "description": "Policy identifier, e.g. POL-1001"}
        },
        "required": ["policy_id"],
    },
}
```

Two parts of this schema do more work than they look like they do.

The **description** is the only thing the model reads at runtime that tells it when to call this tool. Treat it like documentation written *for the model*. "Returns coverage, deductible, status" tells the model what structure comes back; "Use this early in the conversation" tells the model when to call it. A schema without that framing is a tool the model misuses.

The **`required` list** is the contract. If the model omits a required field, the API rejects the call before your dispatcher ever sees it. If the model adds an extra field, your dispatcher should ignore it gracefully. Categorical fields (`claim_type`, `severity`, `queue`) belong in `enum` so the model cannot invent a value outside the allowed set.

### Graceful Tool Failure

Here's a distinction worth holding onto. A dispatcher that raises a Python exception on bad input crashes the loop. A dispatcher that returns a JSON object with `is_error: true` lets the model read the error and adapt on the next turn.

The format this module uses is:

```json
{
  "is_error": true,
  "error_category": "permanent",
  "is_retryable": false,
  "message": "policy_id 'POL-MISSING' not found"
}
```

The model reads this on its next turn just like any other `tool_result`. If it sees `is_retryable: true` and a transient category, it can retry. If it sees `permanent`, it should change tack — usually by asking the claimant a clarifying question or escalating.

Why does this matter so much? Because an exception bubbles out of the dispatcher, through the executor, into the loop, and onto your traceback — and the model never sees what went wrong. With Graceful Tool Failure, the error is part of the conversation, which is the only place the model can react to it.

### The AST Audit, End to End

The four Module 1 anti-patterns are the structures that put decision logic back into Python, and the audit catches them statically. Take the first one: "no string-membership tests against assistant text in `loop.py`." The heuristic is one walk over the AST:

```python
import ast
tree = ast.parse(open("claims_intake/loop.py").read())
offenders = []
for node in ast.walk(tree):
    if isinstance(node, ast.Compare):
        for op in node.ops:
            if (isinstance(op, ast.In)
                and isinstance(node.left, ast.Constant)
                and isinstance(node.left.value, str)):
                offenders.append(ast.unparse(node))
assert offenders == [], f"loop.py contains: {offenders}"
```

That single test catches every `"done" in text` structure regardless of which variable holds the text. The other three audits follow the same pattern: parse, walk, look for the AST structure that represents the anti-pattern, fail if found.

### Key Steps to Take Away

- The model's action space is exactly the set of tools you register. Add a tool, add an action; remove a tool, remove the action. The description is your only at-runtime channel for telling the model when to use each one.
- Tool errors are part of the conversation, not exceptions to the loop. Return a JSON object with `is_error: true` and let the model react.
- Static AST audits catch decision-logic structures the unit tests miss. Four named anti-patterns, four short tests, and the audit will keep tripping any later refactor that brings them back.

> 💭 **Reflection R2:** Imagine your `lookup_policy` dispatcher is handed a `policy_id` that doesn't exist in `data/policies.json`.
> 
> Would you rather it raise a Python exception or return a Graceful Tool Failure object? Walk through what the model gets to see — and gets to do next — in each case.
>
> *Derived answer: see "Exercise & Reflection Review" below (R2).*

## 6. Exercise: Define the Tool Kit and Add the Anti-Pattern Audit

> Picking up from Exercise 1: your loop in `claims_intake/loop.py` drives a model that calls tools and returns when `stop_reason == "end_turn"`. But the tool kit is empty — the model has nothing to call. This exercise gives the model its action space and locks in the audit that keeps decision logic out of Python.

### What You're Learning Here

The tool schemas you write are the agent's API. The set of tools you expose is the set of actions the model can take. So when the model has to choose between "ask a clarifying question" and "commit to a classification," it is choosing between two tool schemas you registered.

That has a sharp consequence: decision logic does not belong in Python. The moment your harness reads the model's text and branches on it, you've moved the decision out of the model. That looks helpful, but it's the named anti-pattern Module 1 is built around. The four structures that put decision logic back into Python are:

1. **Natural-language termination.** Using `"done" in text` to decide whether to stop.
2. **Integer-literal iteration caps.** `for _ in range(10)` or `while turn < N` as the primary stop mechanism. A `Budget` sourced from configuration is the safety net; an inline integer cap is not.
3. **Text-content completion checks.** Exiting because the response looks finished, instead of because `stop_reason == "end_turn"`.
4. **`if claim_type == "..."` branching.** Python deciding what to do based on what the model said.

A **static AST audit** is how you keep them out. The four tests parse `loop.py` (and the package) into an AST and walk the tree looking for the structures that represent these anti-patterns. They catch the offending code statically, even when no unit test exercises that code path.

The preceding demo walked through what tool schemas look like on the wire, why Graceful Tool Failure is part of the conversation rather than an exception to the loop, and one AST test end-to-end. You'll build on that here.

### Now Apply It to the Claims Intake Tool Kit

The starter for this exercise is your finished Exercise 1 code plus three new sites of work: an empty `TOOL_SCHEMAS` list, stubbed `_err` and `_ok` helpers, stub bodies for the four fact-gathering and classification dispatchers, and an empty `test_antipatterns.py` with one TODO per audit.

#### What You'll Build

Four tool schemas the model will call to gather facts and commit to a classification:

| Tool | Purpose |
|---|---|
| `lookup_policy(policy_id)` | Returns the policy record from `data/policies.json`. |
| `record_claim_fact(field, value)` | Appends a normalized fact (`incident_date`, `location`, ...) to the case file. |
| `classify_claim(claim_type, confidence, rationale)` | Commits the model to one of the four claim types with a confidence in `[0, 1]`. |
| `assess_severity(severity, rationale)` | Commits the model to `low` / `medium` / `high`. |

Plus the Graceful Tool Failure helpers `_err` and `_ok`, the matching four dispatcher functions, and four AST tests in `tests/test_antipatterns.py`.

Exercise 3 will add the remaining three tools (`request_clarification`, `route_to_adjuster`, `escalate_to_human`) and the system prompt that pulls them together.

#### Requirements

- All four schemas are registered in `TOOL_SCHEMAS` with `name`, `description`, and `input_schema`. `input_schema.required` lists every parameter the dispatcher reads.
- Categorical fields use `enum`: `claim_type` against `CLAIM_TYPES`, `severity` against `SEVERITIES`.
- Tool errors return a JSON string with the format `{"is_error": true, "error_category": "permanent" | "transient", "is_retryable": bool, "message": "..."}`. Errors are never raised as Python exceptions to the loop.
- Each dispatcher validates its inputs and returns `_err(...)` on bad input.
- The four AST tests pass against `loop.py`. Each test is named for the anti-pattern it audits.

#### How This Exercises Model-Driven Tool Kits and the Anti-Pattern Audit

The schemas you write here are exactly the model's action space (decision logic lives in *choosing* among them, not in branching on text), and the AST audit you write alongside them is what catches Python branching if it sneaks back in.

#### Resources

- Starter code: the `exercises/02-tools-and-audit/starter/` directory in the project workspace.
- Tool dispatcher tests already in place: `tests/test_tools.py`.
- Provided data: `data/policies.json`.

**Task checklist** — Work through these tasks in order. Each one names the goal, not the keystrokes.

- [ ] In starter/claims_intake/tools.py, populate TOOL_SCHEMAS with the four schemas above. Treat each description as documentation the model reads at runtime, not a comment for humans.
- [ ] Implement _err and _ok so they return the right JSON format.
- [ ] Implement _t_lookup_policy, _t_record_claim_fact, _t_classify_claim, _t_assess_severity. Each validates its input and returns a graceful error on bad input.
- [ ] In starter/tests/test_antipatterns.py, write the four AST tests. Each TODO comment in the file names the heuristic and the AST nodes to look for.

*On completion:* Your tool kit is in place and the anti-pattern audit is green. Move on to wire up clarification and escalation in Exercise 3.

> 🖥️ *Workspace opens at* `/workspace/Build a Claims Intake Agent with a stop_reason-Driven Loop/exercises/02-tools-and-audit`

### Verify

```bash
pytest tests/test_antipatterns.py -v
pytest tests/test_tools.py::test_lookup_policy_returns_record \
       tests/test_tools.py::test_lookup_policy_unknown_id_returns_graceful_error \
       tests/test_tools.py::test_unknown_tool_returns_graceful_error \
       tests/test_tools.py::test_handler_exception_is_caught_as_transient_error -v
```

The four AST tests should be green. The four dispatcher tests above should be green. The rest of `tests/test_tools.py` references `request_clarification`, `route_to_adjuster`, and `escalate_to_human`, which you'll wire up in Exercise 3; those tests will still fail until then.

### Troubleshooting

- **`test_seven_tools_registered_with_schemas` fails.** That test counts 7 tools; after Exercise 2 you have 4 of them. Expected. It goes green at the end of Exercise 3.
- **`test_no_string_membership_against_text_in_loop` flags an audit-only string.** Your audit may have used a string literal in an `in` test inside the audit itself. The audit parses `PKG / "loop.py"`, not its own source. Double-check the path you parse.
- **A dispatcher crashes the test rather than returning an error.** Your handler raised instead of returning `_err(...)`. The `make_executor` wrapper does catch exceptions and convert them to transient errors, but your own handler should prefer to return a graceful error rather than rely on the wrapper.
- **`enum` rejects a valid value.** Check that you used the *list* `CLAIM_TYPES` (or `SEVERITIES`) directly, not a different copy.

### Stretch Challenges (Optional)

- Add a fifth AST test that fails if `loop.py` imports anything from `claims_intake.tools` other than the function or class signatures. A loop that knows about specific tool names has been tempted into branching on them.
- Add a lint that asserts every tool's `description` is at least 80 characters and mentions when to call the tool. Tool descriptions are documentation for the model, and a thin description is a bug.

## 7. Solution: Define the Tool Kit and Add the Anti-Pattern Audit

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

We already have a working loop, but the agent can't do anything yet because it has no tools. In this video, we do two things. First, we define the agent's toolkit. Then we write a static audit that proves our decisions stay in the model and never leak into Python. The tools we define are the agent's whole action space, it's API.

Let's build it. Our first task is to define the tool schemas. Am in tools.py, and I'll replace this empty tool schema list with four tools all at once since it's a single list. Let's take a look into one of these tool schemas, the classify claim as an example. The description is the instructions that the model reads on every turn, what the tool does and when to call it.

One of the inputs this tool needs is the claim_type. It is an enumerate, so the model can only pick one of the four valid types. Confidence is pinned 0-1, and only the fields that the dispatcher truly needs are marked as required. The other three tools follow the same shape. Next, we have two small helpers for the tool results.

I'm going to replace this with the actual code, and here the design choice matters. When a tool fails, we do not raise a Python exception because the model never sees one. Instead, we return the error as JSON, the model reads it in its next turn and adapts. This is graceful tool failure, and a success is just the payload as a JSON. Now let's take a look at the dispatchers.

These are functions that actually run each tool. Each one does the same three things, read the input, validate it, then return ok or a graceful error. It never raises, I'll add them one at a time. First, the look up policy. This checks the ID, looks up the policy, and returns the graceful error if it is missing.

Next, we have the claim fact, same idea, it validates the inputs, stores the fact, and returns ok. Then we have the classify claim. This one classifies The claim. It checks the type, the confidence range and the rationale. Each bad case returns an error, the model can read and fix never a crash.

The last one will assess the severity. This validates the bucket and the rationale. Record it, return. ok We have four tools, which has four dispatchers, and not one of them decides anything. The model does.

That's everything in the tools file. Let's now look into the part that makes this rigorous. I'm switching to test anti-patterns Python file. We keep saying the model decides, not the Python. This audit enforces it by reading our loop's own source as a syntax tree and failing if a band pattern shows up.

There are four checks here. First, the string membership check. This flags anything like the word done in the models text. That would be reading the model's words to decide when to stop the exact anti-pattern. Second, we have the Iration cap check.

Let me replace this. This flags for a four range over a literal or a while compared to a literal number. A config source budget is fine, but a magic number is not. The third and the fourth recipe follow the same. Third one is the positive check.

This one asserts that stop reason is what breaks the loop and the fourth, the claim type branch. This one checks the claim type. This fails, if any, file, branches on claim type, because that moves a slice of the decision back into Python, four structural rules, and the decision stays in the model. That's everything in this file. Let's verify this.

I'm going to open the terminal and test the anti-patterns. We see that we have four checks we wrote and everything has passed. The loop has no string membership control flow, no literal cap. It does break on stop reason and nothing branches on claim type. Then we have the dispatchers.

This is already available with the starter code and the command names the four we care about. You can notice here that a good look up returns the record and an unknown policy returns a graceful error. An unknown tool returns the graceful error. Finally, any exception inside the handler is caught as a transient error. All four green, the tool kit works and it fails gracefully.

To summarize, we defined four actions, and those four are the only things the agent can do, and we wrote an audit that holds the line. New action lands as a new scheme. Any attempt to sneak a decision into Python fails the audit before it merges. That is what makes an agent trustworthy. In the next exercise, we will give the agent the last three tools and the ones that let it ask a question or finish, and we will watch it run end-to-end.

</details>

### Step-by-Step Solution

Let's build the tool kit up one piece at a time.

**Step 1. Write `_err` and `_ok` to the Graceful Tool Failure format.** The dispatcher leans on these on every error path. They return JSON, not Python exceptions, because the model has to read them on the next turn.

```python
def _err(category: str, retryable: bool, message: str) -> str:
    return json.dumps({
        "is_error": True,
        "error_category": category,
        "is_retryable": retryable,
        "message": message,
    })

def _ok(payload: dict[str, Any]) -> str:
    return json.dumps(payload)
```

This is what makes errors part of the conversation rather than exceptions to the loop: the model reads this on its next turn and adapts.

**Step 2. The four tool schemas.** Each one is a dict with `name`, `description`, and `input_schema`. Treat the description as documentation the model reads at runtime — it's the only at-runtime cue for *when* to call the tool. Use `enum` on every categorical field.

```python
TOOL_SCHEMAS: list[dict[str, Any]] = [
    {
        "name": "lookup_policy",
        "description": (
            "Look up a policyholder's coverage record. Use this early in the "
            "conversation to confirm the policy exists, what is covered, and the "
            "deductible. Returns coverage, deductible, status, and policy_holder."
        ),
        "input_schema": {
            "type": "object",
            "properties": {
                "policy_id": {"type": "string", "description": "Policy identifier, e.g. POL-1001"}
            },
            "required": ["policy_id"],
        },
    },
    # ... record_claim_fact, classify_claim, assess_severity follow the same structure.
]
```

Notice that the model's action space *is* `TOOL_SCHEMAS`. The list literally enumerates the choices the model has.

**Step 3. The dispatchers.** Each handler reads `inp`, validates each field, and either records state on the session and returns `_ok(...)`, or returns `_err(...)` on bad input. The dispatchers never raise.

```python
def _t_classify_claim(session: ClaimSession, inp: dict[str, Any]) -> str:
    claim_type = inp.get("claim_type")
    confidence = inp.get("confidence")
    rationale = inp.get("rationale")
    if claim_type not in CLAIM_TYPES:
        return _err("permanent", False, f"claim_type must be one of {CLAIM_TYPES}")
    if not isinstance(confidence, (int, float)) or not 0.0 <= float(confidence) <= 1.0:
        return _err("permanent", False, "confidence must be a number in [0,1]")
    if not isinstance(rationale, str):
        return _err("permanent", False, "rationale must be a string")
    session.classification = {
        "claim_type": claim_type,
        "confidence": float(confidence),
        "rationale": rationale,
    }
    return _ok({"recorded": True, **session.classification})
```

Every error path is Graceful Tool Failure: bad input is something the model gets to read and respond to.

**Step 4. The four AST audits.** Each one parses the relevant file with `ast`, walks the tree, and looks for the AST structure that represents an anti-pattern. The structural fact each audit checks is named in the test itself.

```python
def test_no_string_membership_against_text_in_loop() -> None:
    tree = _parse(LOOP_PY)
    offenders: list[str] = []
    for node in ast.walk(tree):
        if isinstance(node, ast.Compare):
            for op in node.ops:
                if (isinstance(op, ast.In)
                    and isinstance(node.left, ast.Constant)
                    and isinstance(node.left.value, str)):
                    offenders.append(ast.unparse(node))
    assert offenders == [], (
        "loop.py contains string-membership tests that may be driving control flow:\n  "
        + "\n  ".join(offenders)
    )
```

The other three audits follow the same structure — parse, walk, look for the bad AST node, fail if found. `test_no_integer_literal_iteration_cap_in_loop` flags `for _ in range(<int>)` and `while <var> < <int>`. `test_stop_reason_is_loop_control` flips the polarity and asserts that `stop_reason` is referenced and that a `while` loop exits via `return`/`raise` inside its body. `test_no_claim_type_equality_branching_in_package` walks every `.py` file in the package (skipping `tools.py` and `pricing.py`) and flags `claim_type == "..."` comparisons.

The payoff: anti-patterns get caught by structural rules rather than by case-by-case review.

> 🖥️ *Workspace opens at* `/workspace/Build a Claims Intake Agent with a stop_reason-Driven Loop/exercises/02-tools-and-audit`

### Solution Code

Compare your work to the full solution in `exercises/02-tools-and-audit/solution/`. The interesting files are `claims_intake/tools.py` and `tests/test_antipatterns.py`.

### How the Solution Demonstrates Model-Driven Tool Kits and the Anti-Pattern Audit

You just defined four actions and wrote four audits. The actions are dicts in `TOOL_SCHEMAS` — the only things the model can do. The audits look at the AST of `loop.py` and reject any structure where decision logic crosses from the model into Python. Together, these two artifacts hold the line that defines Module 1: the model decides, the harness executes. If a future change adds a fifth action, it lands as a new schema entry and a new dispatcher. If a future change adds a shortcut that branches on the model's text, it fails the audit before it merges.

### Common Mistakes to Avoid (Optional)

- **Marking every field as required so the model can't omit anything.** It feels safe, but it forces the model to invent values when the case file doesn't actually carry them. Mark only the parameters your dispatcher truly needs. Optional fields are how the model says "I don't have this yet."
- **A thin tool description.** "`Looks up policies.`" is not a description. The model reads this on every turn and uses it to decide whether to call the tool. A useful description names what the tool does, what it returns, and when to call it. Treat tool descriptions like the most-read code comment you'll ever write — because they are.
- **Raising in a dispatcher instead of returning `_err(...)`.** Even though `make_executor` wraps handlers in `try/except` so a raised exception becomes a transient `_err`, that fallback should not be your design. The `try/except` exists for *unexpected* failures. Anticipated failures (bad input, missing record) should be Graceful Tool Failure by intent.
- **Using `claim_type == "..."` inside `claims_intake/` outside the schema definition.** Even one branch on `claim_type` equality moves a slice of the decision back into Python. The AST audit `test_no_claim_type_equality_branching_in_package` will catch it. If you find yourself wanting to branch, ask whether the model could have decided this instead.

## 8. Dynamic Decomposition vs. Prompt Chaining

Here's a contrast that comes up everywhere in agent design. **Prompt chaining** is a fixed pipeline. **Dynamic decomposition** is when the agent decides the next step based on what the previous step learned. This demo shows what each one looks like on the same ambiguous case, so you can read a trace and tell which structure produced it.

### The Fixed Pipeline Shape

A prompt chain for claims intake looks tidy:

```text
extract_facts(transcript) → classify(facts) → assess_severity(facts, type) → route(queue)
```

Each step is a single prompt call. Each step's output is the next step's input. The four steps are known up front, and the code that drives the pipeline is straight-line: call step one, call step two, call step three, call step four. For four of the eight fixture claims in this project — the unambiguous ones — this pipeline runs cleanly.

The other four expose why it fails.

Take `claim_03_water_damage`. The opening statement is: *"my basement is flooded… hardwood buckled… drywall soaked."* That sentence doesn't say whether the water came from the policyholder's own plumbing (property_damage) or from a neighbor's negligence (liability). A fixed `classify(facts)` step has to commit from the surface facts alone. It either guesses, and is wrong half the time, or it shells out to an extra "ask a clarifying question" step that wasn't in the original plan. And that "wasn't in the original plan" part is the whole problem. The pipeline cannot grow a new step from inspection of its own partial state.

### The Dynamic Decomposition Shape

Now watch the same case go through the agentic loop. The model is given the same opening statement, the same tool kit, and the same system prompt. On turn 1 it calls `lookup_policy`. On turn 2 it calls `record_claim_fact` for two facts. On turn 3 it calls `request_clarification("What was the source of the water in your basement?", ambiguity_between=["property_damage", "liability"])`. The harness returns the scripted reply: *"burst supply line under my own bathroom sink."* On turn 4 the model calls `classify_claim(claim_type="property_damage", confidence=0.95, ...)`. On turn 5 it calls `assess_severity`. On turn 6 it calls `route_to_adjuster`. On turn 7 `stop_reason == "end_turn"` and the harness returns.

That clarification on turn 3 was not in any plan. The model emitted it *because* it had inspected the facts in flight and noticed the ambiguity. The agent's decomposition into a clarification-then-classification chain *emerged* from looking at the partial state. Same loop, same tool kit, different observed behavior than on the unambiguous fixtures.

The other end of the spectrum is `claim_06_low_confidence_escalation`. Storm damage. The claimant cannot tell whether what hit their car was a tree limb or debris from a neighbor's shed; emergency services are blocking access. After one clarification the source is still unknown. A fixed pipeline has no graceful exit — it would commit to *some* classification with low confidence and route the claim to the wrong queue. The agentic loop's terminal-choice step lets the model pick `escalate_to_human(reason="unresolved_ambiguity", structured_summary={...})` with `confidence=0.45`. The case lands in front of a human reviewer with the full context.

### When Prompt Chaining Is the Right Shape

Prompt chaining is not the villain here. It's correct, and often better, for workflows where the steps are known in advance. A code-review system that splits "lint each file" + "type-check the integration" into a fixed parallel chain is fine. A document-classification pipeline that runs `extract → classify → tag` over a stream of structured documents is fine. The rule of thumb: when the right next action does not depend on what the previous step learned, fix the chain. When it does, dynamic decomposition is the only correct structure.

### Key Steps to Take Away

- Prompt chaining commits to the step sequence up front. Dynamic decomposition lets the next action emerge from inspecting the partial state.
- The single observable difference is whether a step appears in the trace that was not in any pre-specified plan. If yes, that's dynamic decomposition. The clarification turn in `claim_03_water_damage.jsonl` is the canonical example.
- You don't need a new harness to get dynamic decomposition. The agentic loop from Exercise 1 produces it for free, once the tool kit includes `request_clarification` and the system prompt tells the model when to ask.
- Knowing which structure applies to your workflow is the engineering decision that comes first. Pick wrong and the symptom is "the model keeps doing one extra thing nobody coded" (you wanted a chain) or "the model commits wrong on half the cases" (you wanted dynamic decomposition).

> 💭 **Reflection R3:** Think about a workflow from your own work or studies — anything with a few steps that take some input and produce a result.
> 
> Would a fixed prompt chain handle it, or does the right next step depend on what an earlier step turned up? What's the tell that pushes it one way or the other?
>
> *Derived answer: see "Exercise & Reflection Review" below (R3).*

## 9. Exercise: Wire Up Clarification and Escalation, Run the Fixtures End-to-End

> Picking up from Exercise 2: your tool kit lets the model look up policies, record facts, classify claims, and assess severity. But the loop has no way to terminate (no terminal tools) and no way to ask the claimant a follow-up (no `request_clarification`). This is the exercise that turns the agent on for real.

### What You're Learning Here

The contrast from the demo is the mental model to hold onto. **Dynamic decomposition** is when the right next action depends on what the agent just learned. A prompt chain commits to its plan up front; the agentic loop lets the plan emerge from inspection of partial state.

For the claims intake project, this gets concrete. A claim that opens with *"my basement is flooded"* doesn't say whether the water came from the policyholder's plumbing or from a neighbor. The model can't tell from the surface facts. The right next action is `request_clarification("What was the source of the water?")`. The agent decides on that step *after* gathering the initial facts and noticing that two claim types are plausible. The harness doesn't script it — the system prompt names the *condition* under which the model should ask, then steps out of the way.

The same mechanism handles the other end: when even one clarification cannot produce a confident classification, the model picks `escalate_to_human` instead of `route_to_adjuster`. The terminal-choice step is itself a decomposition decision. It lives in the model, not in a Python branch on `confidence < 0.6`.

(Same loop you wrote in Exercise 1. Same `_err` / `_ok` format from Exercise 2. The new pieces here are the three remaining tools, the system prompt, and the fixture wiring.)

### Now Apply It to the Claims Intake Project

The starter for this exercise is your finished Exercise 2 code plus four new sites of work: three tool schemas missing from `TOOL_SCHEMAS`, three stub dispatchers in `tools.py`, an empty `SYSTEM_PROMPT` in `system_prompt.py`, and a stubbed `clarification_responses=` line in `run.py`'s `_run_one`.

#### What You'll Build

The full agent. After this exercise, running

```bash
python -m claims_intake.run --all
```

processes 8 fixture claims end-to-end. Six route cleanly to one of the four adjuster queues. One escalates to a human reviewer (`claim_06_low_confidence_escalation`, where the claimant cannot tell whether the storm damage came from a tree or from the neighbor's shed). One more (`claim_03_water_damage`) is ambiguous-but-resolvable and routes after the model asks a clarifying question.

#### Requirements

- `request_clarification`, `route_to_adjuster`, and `escalate_to_human` are registered in `TOOL_SCHEMAS` with valid input schemas. `claim_type`-bearing fields use `enum`.
- The matching dispatchers (`_t_request_clarification`, `_t_route_to_adjuster`, `_t_escalate_to_human`) are implemented per the contract in `tools.py`. Errors go through `_err(...)`. Both terminal tools guard against double-terminal by checking `session.terminal_called` first.
- The system prompt covers: the four claim types with examples that distinguish edge cases, the three severity buckets with dollar-amount and injury cues, the step-by-step process the model should follow (look up the policy → record facts → clarify on ambiguity → classify → assess severity → terminal choice), and the rule that a `NO_RESPONSE` reply means commit or escalate, not re-ask.
- The fixture runner passes `fixture["clarification_responses"]` into the session so `_t_request_clarification` can return scripted replies.
- All 8 fixtures terminate cleanly with exactly one terminal record. `claim_03` routes after at least one `request_clarification` turn. `claim_06` escalates. `claim_05` (unambiguous) routes without clarification.

#### How This Exercises Dynamic Decomposition

The agent's plan (clarify-then-route on `claim_03`, escalate on `claim_06`, no clarification on `claim_05`) emerges from the model inspecting its own partial state rather than from any harness-side branch you wrote.

#### Resources

- Starter code: the `exercises/03-dynamic-decomposition/starter/` directory in the project workspace.
- The full 8 fixtures live under `fixtures/claims/`.
- Claude Messages API tool-use docs.
- An `ANTHROPIC_API_KEY`; a full `--all` run on Haiku 4.5 costs about $0.05.

**Task checklist** — Work through these tasks in order. Each one names the goal, not the keystrokes.

- [ ] In starter/claims_intake/tools.py, add the three remaining schemas to TOOL_SCHEMAS. Read the existing four for the structure pattern.
- [ ] Implement _t_request_clarification. Validate input, append the asked clarification to session.clarifications_asked, substring-match the question case-insensitively against session.clarification_responses, return the matching reply or NO_RESPONSE.
- [ ] Implement _t_route_to_adjuster. Guard against double-terminal, validate, require classification and severity to be set, build the routing record, append to runs/<run>/queues/<queue>.jsonl via _append_jsonl, set session.routing.
- [ ] Implement _t_escalate_to_human. Guard against double-terminal, validate that structured_summary carries all required fields, append to runs/<run>/escalations.jsonl, set session.escalation.
- [ ] In starter/claims_intake/system_prompt.py, write SYSTEM_PROMPT. The TODO comment in the file lists the eight elements to cover, in order.
- [ ] In starter/claims_intake/run.py, wire clarification_responses=fixture.get('clarification_responses', {}) into the ClaimSession(...) call.

*On completion:* Your agent is complete. Run python -m claims_intake.run --all to see all 8 fixtures terminate cleanly — each one routed or escalated (the exact split varies by model; the reference run produced 7 routed, 1 escalated). Then read the `claim_03_water_damage.jsonl` trace to see dynamic decomposition in the wild.

> 🖥️ *Workspace opens at* `/workspace/Build a Claims Intake Agent with a stop_reason-Driven Loop/exercises/03-dynamic-decomposition`

### Verify

```bash
export ANTHROPIC_API_KEY=sk-ant-...
# On the Udacity (Vocareum) key? Use your voc- key above and also export:
export ANTHROPIC_BASE_URL="https://claude.vocareum.com"
python -m claims_intake.run --all
pytest tests/ -v
```

> The code reads `ANTHROPIC_BASE_URL` automatically — no edits needed. Skip it with a `voc-` key and the run 401s. See Lesson 1 → "Accessing and Using the Claude API Vocareum Key."

`runs/<ts>/summary.md` should show all 8 claims terminating cleanly, each routed or escalated — the exact split depends on the model (the reference run produced 7 routed, 1 escalated). If the model ends a claim's turn without calling either terminal tool, run.pyescalates that claim itself, so every claim still ends with an outcome. The full pytest suite (30 tests acrosstest_loop, test_tools, test_fixtures, test_antipatterns, test_run_backstop) should be green.

### Troubleshooting

- **All claims terminate in `escalate_to_human`.** The system prompt's terminal-choice clause is probably backwards or missing. Re-read step 6 of the process you wrote: route when confidence is at least 0.6 *and* severity is set.
- **`claim_03` routes without any `request_clarification`.** Either the prompt doesn't name the "ask one focused question when the claim type is ambiguous" rule, or `ambiguity_between` is missing from the schema (the model uses that hint to decide whether to clarify).
- **`request_clarification` always returns `NO_RESPONSE`.** Your substring matcher is comparing the question to the keys without lower-casing both sides. The keys in `fixture["clarification_responses"]` are short keywords like `"source"`, `"locked"`, `"police"`. Match case-insensitively.
- **The model calls both `route_to_adjuster` and `escalate_to_human`.** Your dispatcher guard on `session.terminal_called` is missing or in the wrong place. The check must be the first thing the dispatcher does, before any input validation.
- **`BudgetExceeded` on long claims.** The default token cap is 500k input per claim. If a claim is hitting it, the model is probably looping on clarifications. Check that your `NO_RESPONSE` handling tells the model not to re-ask the same question.

### Stretch Challenges (Optional)

- Add a `--interactive` mode to `run.py` that takes claimant input from stdin instead of fixtures, so the agent can be used live.
- Cap `request_clarification` at 3 per claim via a session-level counter so the model cannot loop on clarifications. This is *not* an anti-pattern, because it's a session-state guard, not a control-flow signal. The loop still exits on `stop_reason`; the cap just makes one extra tool return an error if exceeded.
- Add a Sonnet-4.6 baseline to compare against the default Haiku 4.5. The cost difference is roughly 6x; the routing-accuracy difference is what you're after.

## 10. Solution: Wire Up Clarification and Escalation, Run the Fixtures End-to-End

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

This is the one that brings the whole project to life. Our agent can already look up a policy, record facts, classify, and assess severity, but it can't handle uncertainty yet, and it can't finish. Here's the objective, and it has a name, dynamic decomposition. We give the agent tools to ask a question and to finish, and then we watch its plan emerge from the facts not from R code. Tree new tools to do it.

One to ask the claimant a clarifying question and two terminal tools to route the claim or escalate it. This is where the agent stops being a pipeline and starts making its own plan. First, let's add the three new schemas. Add in tools.py, adding the tool schemas to the end of where we had left off. Let's take a look at request clarification.

Its ambiguity between field is an enumerate of claim types with a minimum of two. The model can't ask a weak question. It has to name the candidate types. It's trying to tell apart and that makes it question sharper. Then we have the two terminal tools, which is about how the agent finishes and notice escalate to Human needs a full structured summary.

Six named fields because a human reviewer reads exactly those. Never the chart. Let's now move on to the dispatchers for these three tools. Still in tools.py, I'll add them one after the other. First, the request clarification.

This is the clever one. It records the question, then matches it against the fixtures scripted replies. A match returns the claimant's answer. Otherwise, no response. That's how we simulate a claimant in a test.

Next, we have the route to adjuster. This guards against a second terminal call, and it refuses to run until classification and severity both exist. Finally, we have escalate to human. Same guard plus it requires all six summary fields before it will escalate. Every failure here is a graceful error.

The model can read, never a crash. Now the policy. I'm switching to system.py. Here the important part. None of the insurance knowledge lives in our Python.

The harness is generic, all of the domain, the claim types, the severity buckets, the process lives in this system prompt. A couple of things to point out as it goes in. This line is what makes the magic moment possible. Water from the policy holders own plumbing is property damage. Water from a neighbor's negligence is liability.

That's exactly the distinction the agent will need to ask about and read the step 6, if confidence is at least 0.6 route, otherwise escalate. That threshold lives in the prompt, not in a Python, which is exactly why the audit from last exercise passes. The constraint below do the real work and on no response, don't re ask, commit or escalate, and never call both terminal tools. Finally, the last piece in run.py. This is just one line.

Each fixture carries a few scripted replies, and now the clarification tool can find them. The project is now complete. Let's verify this by switching to terminal, and here I'm going to call the water damage claim. You can notice here that the claim comes back routed after one clarification. Now, here's the full batch I captured earlier.

This has all eight claims. Seven have been routed across the four queues, and one has been escalated. The one the agent isn't confident enough to route. Same loop for everyone and the full suit. Let's check this against all the test cases that we have.

You can notice all 29 tests have passed, the loop, the tools, the audit, and the fixtures all hold together. Let's take a look at the recently held trace. I'm switching back to the trace for the recently executed run. You can notice here how the various runs, start with looking up the policy. It requests for clarification and records the claim fact, assess severity, and route to adjuster.

Here, the model inspected the facts, noticed the ambiguity, and chose to ask. That is dynamic decomposition. That's what separates a real agentic loop from a prompt chain in a costume. This loop, the one you started the module with, is the foundation for everything you will build next.

</details>

### Step-by-Step Solution

Let's wire up the three remaining tools, the prompt, and the runner.

**Step 1. The `request_clarification` schema and dispatcher.** The schema's `ambiguity_between` parameter is the model's signal of *why* it's asking. The dispatcher matches the question against the fixture's scripted replies case-insensitively, and returns the matching reply or `"NO_RESPONSE"`.

```python
{
    "name": "request_clarification",
    "description": (
        "Ask the claimant ONE clarifying question to disambiguate the claim "
        "type or fill a critical missing fact. Use only when the claim type "
        "is genuinely ambiguous between two or more types. Returns the "
        "claimant's reply, or NO_RESPONSE if the claimant cannot answer."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "question": {"type": "string"},
            "ambiguity_between": {
                "type": "array",
                "items": {"type": "string", "enum": CLAIM_TYPES},
                "minItems": 2,
            },
        },
        "required": ["question", "ambiguity_between"],
    },
},
```

```python
def _t_request_clarification(session, inp):
    question = inp.get("question")
    candidates = inp.get("ambiguity_between")
    if not isinstance(question, str):
        return _err("permanent", False, "question must be a string")
    if not isinstance(candidates, list) or len(candidates) < 2:
        return _err("permanent", False, "ambiguity_between must list at least two candidate types")
    session.clarifications_asked.append({"question": question, "candidates": list(candidates)})
    qlow = question.lower()
    for pattern, reply in session.clarification_responses.items():
        if pattern.lower() in qlow:
            return _ok({"claimant_reply": reply})
    return _ok({"claimant_reply": "NO_RESPONSE"})
```

This is the *clarification* half of dynamic decomposition: a tool whose call the model decides to emit based on what it learned from earlier tool results.

**Step 2. The two terminal tools.** Each starts with the double-terminal guard. `route_to_adjuster` requires both `session.classification` and `session.severity` to be set; `escalate_to_human` requires `structured_summary` to carry all six required fields. Both append the record to a JSONL file in the run directory.

```python
def _t_route_to_adjuster(session, inp):
    if session.terminal_called:
        return _err("permanent", False, "terminal tool already called this claim")
    # validation, build record, _append_jsonl, set session.routing, return _ok(...)

def _t_escalate_to_human(session, inp):
    if session.terminal_called:
        return _err("permanent", False, "terminal tool already called this claim")
    # validation, missing-field check, build record, _append_jsonl, set session.escalation
```

This is the *terminal-choice* half of dynamic decomposition: the model picks between routing and escalation based on its own confidence, not a Python branch on `confidence < 0.6`.

**Step 3. The system prompt.** This is the only place the *domain* of insurance claims handling appears in prose. The harness is generic; the prompt teaches the model the four claim types, the three severity buckets, the step-by-step process, and the constraints (one clarification per missing piece, NO_RESPONSE means commit-or-escalate, never both terminal tools).

The first four claim-type definitions matter most. Without distinguishing "water from your own plumbing is property_damage; water from the neighbor's negligence is liability," the model has no way to know what to ask the claimant about. The system prompt does that work.

This is where the model's decision authority is named. The tool schemas are the action space; the prompt is the policy.

**Step 4. The fixture wiring.** One line in `run.py`'s `_run_one`:

```python
session = ClaimSession(
    claim_id=fixture["claim_id"],
    policy_id=fixture["policy_id"],
    run_dir=run_dir,
    policies=policies,
    clarification_responses=fixture.get("clarification_responses", {}),
)
```

This is what makes "dynamic decomposition" observable: the fixture's scripted replies are exactly the conditional next steps the model chooses to take *only when* it asks.

> 🖥️ *Workspace opens at* `/workspace/Build a Claims Intake Agent with a stop_reason-Driven Loop/exercises/03-dynamic-decomposition`

### Solution Code

Compare your work to the full solution in `exercises/03-dynamic-decomposition/solution/`. Run it end-to-end with python -m claims_intake.run --all. The interesting trace to read is `runs/<ts>/traces/claim_03_water_damage.jsonl` (one will be generated when you run the project).

### How the Solution Demonstrates Dynamic Decomposition

You just built an agent whose plan is not in the harness. The harness runs the same `while True:` body whether the claim is unambiguous (no clarification turn), ambiguous (one clarification turn), or unresolvable (one clarification turn followed by escalation instead of routing). The variation across those three observed structures lives entirely in the model. Read three traces side by side (`claim_01`, `claim_03`, `claim_06`) and you can see dynamic decomposition for what it is: the same code producing different per-case plans because the model inspects state at each step. That ability is what separates a real agentic loop from a prompt chain dressed up to look like one.

### Common Mistakes to Avoid (Optional)

- **Forcing escalation in Python on `confidence < 0.6`.** It's tempting to add a wrapper that checks the model's confidence and forces `escalate_to_human`. That moves the terminal decision from the model into Python and trips the AST audit from Exercise 2. The threshold belongs in the system prompt, where the model reads it and applies it.
- **Letting the model retry on `NO_RESPONSE`.** Without a prompt rule that says "NO_RESPONSE means commit or escalate, do not re-ask," the model will sometimes loop on the same clarification and burn through the budget. The system prompt does the work; the harness doesn't need a counter.
- **A vague `ambiguity_between` schema.** If the model can pass anything in `ambiguity_between`, it has no incentive to think before asking. The `enum: CLAIM_TYPES` + `minItems: 2` constraint forces the model to *name the candidates it's trying to distinguish*. That alone improves the quality of the clarifying questions the model emits.
- **A `structured_summary` schema that is loose.** Listing all six required fields in `escalate_to_human`'s `structured_summary.required` means the model cannot escalate without naming the root cause, the candidates, the case facts, the recommended action, and the confidence. The downstream human reviewer reads exactly those fields. A loose schema means the escalation arrives empty.

## 11. The Agentic Loop Review

### You Just Built the Agentic Loop Pattern from End to End

Nice work. Across three exercises, you learned how to:

- **Implement an agentic loop driven by `response.stop_reason`.** Your `loop.run(...)` returns on `end_turn`, continues on `tool_use`, threads multi-tool blocks back in a single user turn, and raises on anything else. That contract is the spine of every later harness this course builds.
- **Implement a model-driven tool kit, and verify it with a static AST audit.** Your tool schemas in `tools.py` are the agent's action space; your dispatchers return Graceful Tool Failure JSON rather than raising exceptions; the four AST tests in `test_antipatterns.py` make sure decision logic stays in the model, not in Python branches.
- **Make decomposition dynamic with clarification and escalation.** Your `request_clarification` tool plus your terminal-choice tools (`route_to_adjuster`, `escalate_to_human`) let the agent inspect its own partial state and choose what to do next: clarify, route, or escalate. The trace for `claim_03_water_damage` shows the model emitting a clarification on its own, without any Python branch telling it to.

The three pieces hold together: the loop drives execution, the tool kit is the action space, and the system prompt is the policy.

Now check your understanding with three short questions.

### ✅ Checkpoint Q1 (choose one)

In an agentic loop driven by `response.stop_reason`, the model returns a response with `stop_reason == "max_tokens"`. What is the correct behavior for the loop?

- **A.** Append the assistant turn, re-issue the same request with a higher `max_tokens`, and continue the loop.
- **B.** Inspect the assistant's text content; if the reply looks complete, return. Otherwise raise an exception.
- **C.** Raise an exception that names the turn and the unexpected `stop_reason`.
- **D.** Treat the response as equivalent to `end_turn` and return immediately.

### ✅ Checkpoint Q2 (choose one)

You are reviewing this snippet from `claims_intake/loop.py`:

```python
MAX_TURNS = 25
for _ in range(MAX_TURNS):
    response = client.messages.create(...)
    if response.stop_reason == "end_turn":
        return state
    ...
```

Which of the named Module 1 anti-patterns does this code exhibit?

- **A.** Natural-language termination, because the loop reads assistant text to decide what to do next.
- **B.** Integer-literal iteration cap, because the loop relies on a hard-coded `MAX_TURNS = 25` to bound iteration.
- **C.** Text-content completion check, because the loop exits when the assistant message looks finished.
- **D.** Decision-tree branching, because Python is selecting the next action based on what the model returned.

### ✅ Checkpoint Q3 (choose one)

Two agents process the same ambiguous water-damage claim. Both use the same agentic-loop harness, the same tool kit (including `request_clarification`), and the same system prompt. Their traces differ:

**Agent A:**
```
turn 1: tool_use lookup_policy
turn 2: tool_use record_claim_fact (×2)
turn 3: tool_use classify_claim(property_damage, confidence=0.7)
turn 4: tool_use assess_severity
turn 5: tool_use route_to_adjuster
turn 6: end_turn
```

**Agent B:**
```
turn 1: tool_use lookup_policy
turn 2: tool_use record_claim_fact (×2)
turn 3: tool_use request_clarification
turn 4: tool_use classify_claim(property_damage, confidence=0.95)
turn 5: tool_use assess_severity
turn 6: tool_use route_to_adjuster
turn 7: end_turn
```

What best explains the difference between the two traces?

- **A.** Agent B's harness has an extra "ask a clarifying question" step that Agent A's harness does not have.
- **B.** Agent B's tool kit includes `request_clarification`; Agent A's tool kit does not.
- **C.** The model in Agent B inspected its partial state after turn 2 and decided to emit `request_clarification` to resolve an ambiguity; the model in Agent A skipped that step.
- **D.** Agent A is running on a more capable model that did not need to clarify, while Agent B is running on a weaker model that did.

---

## Exercise & Reflection Review

*Study notes written for this kit. They explain the exercises step by step, give the reasoning behind each design choice, list the pitfalls, and offer **derived** answers to the reflection prompts (the course gives no official answers for reflections).*

This lesson is a **cumulative 3-exercise project**. By the end, `python -m claims_intake.run --all` processes 8 claims and **30 tests** pass. It is also **System 1 of the final project**.

### The big idea in one sentence

> **The harness owns the loop, the model owns the decision, and `stop_reason` is the only signal that crosses the boundary.**

Each exercise protects one part of that sentence:

- Exercise 1 builds the loop.
- Exercise 2 defines the model's choices (tools) and statically blocks Python from taking decisions back.
- Exercise 3 adds the tools that let the model *change its plan*, which is dynamic decomposition.

---

### Exercise 1: Build the Agentic Loop (`loop.py`)

**What's provided:** the client factory, `Budget`, `Tracer`, `ClaimSession`, `FinalState`, `UnexpectedStopReason`, the `while True:` header, `budget.check()`, the `messages.create(...)` call, and token bookkeeping. **What you write:** the body that runs after the API call.

**The contract you implement**

| `stop_reason` | Action | Why |
|---|---|---|
| `end_turn` | Append the assistant turn and **return** `FinalState(messages, total_input_tokens, total_output_tokens, turn_count, final_content)` | The model decided it is done. This is the only legitimate exit. |
| `tool_use` | Append the assistant turn, run **every** `tool_use` block through `tool_executor(block.name, dict(block.input))`, append **one** user turn containing all the `tool_result` blocks (each with its matching `tool_use_id`), then `continue` | The model wants actions. The results must come back in a single turn or the API rejects the history. |
| anything else (`max_tokens`, `stop_sequence`, `pause_turn`, `refusal`) | `raise UnexpectedStopReason(f"turn {turn}: unexpected stop_reason={...!r}")` | It's an unplanned state. Surface it and never guess. |

**The trace record (written every turn, before triage):** `turn`, `stop_reason`, `tool_calls` (a list of `{id, name, input}`), `latency_ms`, `input_tokens`, `output_tokens`. *Why before triage?* So even the turn that raises is recorded. The trace is the lifecycle artifact you debug with, and it is the evidence the project rubric asks for.

**Details that trip people up**

- `getattr(block, "type", None) == "tool_use"` skips text blocks that can appear alongside tool calls in the same response.
- `dict(block.input)` gives the executor a plain dict, not an SDK object.
- The assistant turn is appended **before** the tool results, because the API expects the order assistant(tool_use) → user(tool_result).
- No `turn < N` cap. The provided **`Budget`** (token spend plus wall-clock, read from config, raising `BudgetExceeded`) is the safety net.

**Verify:** `pytest tests/test_loop.py -v` runs 5 scripted scenarios offline with a fake client, at no cost.

**Derived answer — Reflection R1 (`max_tokens`).** The loop should **raise** `UnexpectedStopReason` naming the turn and the value. `max_tokens` means the model was *cut off*, not that it finished. Treating it like `end_turn` returns a truncated answer as if it were complete. Silently retrying hides the condition, so outputs can be truncated for weeks before anyone notices. If you need more room, raise `max_tokens` *explicitly in config*. The loop must never paper over a state it didn't plan for.

---

### Exercise 2: Define the Tool Kit and Add the Anti-Pattern Audit

**Part A: four tool schemas (the model's action space)**

| Tool | Required inputs | Validation in the dispatcher | Side effect |
|---|---|---|---|
| `lookup_policy` | `policy_id` | Must exist in `data/policies.json`, otherwise a permanent error | Returns coverage, deductible, status, policy_holder |
| `record_claim_fact` | `field`, `value` | Field and value are well-formed | Appends to the case file |
| `classify_claim` | `claim_type` (enum `CLAIM_TYPES`), `confidence` in [0, 1], `rationale` | Each field type-checked | Sets `session.classification` |
| `assess_severity` | `severity` (enum `low/medium/high`), `rationale` | enum check | Sets `session.severity` |

**Schema-writing rules from the lesson**

1. **The description is runtime documentation for the model.** Say *what it does, what it returns, and when to call it*. "Looks up policies." is a bug.
2. **`required` lists only what the dispatcher truly needs.** Over-requiring forces the model to invent values. Optional fields are how the model says "I don't have this yet."
3. **Every categorical field uses `enum`**, built from the shared `CLAIM_TYPES` and `SEVERITIES` lists, so the model can't invent a category.

**Part B: Graceful Tool Failure**

```python
_err(category, retryable, message) -> json.dumps({"is_error": True, "error_category": category,
                                                    "is_retryable": retryable, "message": message})
_ok(payload) -> json.dumps(payload)
```

- `permanent` + `is_retryable: false`: the model should change approach (clarify or escalate).
- `transient` + `is_retryable: true`: the model may retry.
- Dispatchers **never raise** on anticipated problems. `make_executor` does catch unexpected exceptions and convert them to *transient* errors, but that's a backstop, not the design.

**Derived answer — Reflection R2 (unknown `policy_id`).** *If it raises:* the exception passes through the executor and the loop into a traceback. The run crashes, the model **never sees** what went wrong, and it can't recover. *If it returns Graceful Tool Failure:* the model reads `{"is_error": true, "error_category": "permanent", "message": "policy_id 'X' not found"}` as an ordinary `tool_result` and can adapt. It might ask the claimant to confirm the policy number, or escalate with that fact recorded. **Errors belong in the conversation, because that's the only place the model can react to them.**

**Part C: the four AST audits (`tests/test_antipatterns.py`)**

| Test | Anti-pattern | AST structure it hunts |
|---|---|---|
| `test_no_string_membership_against_text_in_loop` | Natural-language termination (`"done" in text`) | `ast.Compare` with an `ast.In` op whose left side is a string `ast.Constant` |
| `test_no_integer_literal_iteration_cap_in_loop` | Integer-literal iteration cap | `for _ in range(<int>)` and `while <var> < <int>` |
| `test_stop_reason_is_loop_control` | Text-content completion check (a *positive* test) | Asserts `stop_reason` is referenced **and** a `while` loop exits through `return`/`raise` inside its body |
| `test_no_claim_type_equality_branching_in_package` | Decision-tree branching | `claim_type == "..."` anywhere in the package except `tools.py` and `pricing.py` |

*Why static audits?* Unit tests only check the paths they exercise. An AST walk inspects the **structure** of all the code, so a "helpful" shortcut added in a later refactor fails CI before it merges.

**Verify:** `pytest tests/test_antipatterns.py -v` plus the 4 named dispatcher tests. `test_seven_tools_registered_with_schemas` is *expected* to fail until Exercise 3.

**Common problems:** the audit parsed its own file instead of `PKG / "loop.py"`, a handler raises instead of returning `_err`, or the `enum` uses a copy of the list instead of `CLAIM_TYPES` itself.

---

### Exercise 3: Wire Up Clarification and Escalation (dynamic decomposition)

**The three new tools**

| Tool | Key schema details | Dispatcher rules |
|---|---|---|
| `request_clarification` | `question` (str) and `ambiguity_between` (array, `items.enum = CLAIM_TYPES`, **`minItems: 2`**), both required | Validate, append to `session.clarifications_asked`, **case-insensitive substring match** of each key in `clarification_responses` against the question, return `{"claimant_reply": reply}` or `"NO_RESPONSE"` |
| `route_to_adjuster` | queue / claim_type uses an enum | **First line: the double-terminal guard** (`if session.terminal_called: return _err(...)`). Requires `classification` **and** `severity` to be set. Appends to `runs/<run>/queues/<queue>.jsonl` and sets `session.routing` |
| `escalate_to_human` | `structured_summary` with **6 required fields** (root cause, candidate types, case facts, recommended action, confidence…) | Double-terminal guard first, then the missing-field check. Appends to `runs/<run>/escalations.jsonl` and sets `session.escalation` |

*Why does `minItems: 2` on `ambiguity_between` matter?* It forces the model to **name the candidate types it is trying to tell apart** before it may ask. That one constraint produces sharper questions ("What was the source of the water?" instead of "Tell me more").

*Why must the guard come before validation?* Otherwise a second terminal call with bad input returns a validation error instead of "already terminated", and a second call with good input succeeds. Either way the claim could end up both routed and escalated.

**The system prompt is the policy.** It must cover, in order:

1. The 4 claim types, with **edge-case distinctions** (own plumbing → `property_damage`, neighbor's negligence → `liability`)
2. The 3 severity buckets, with dollar and injury cues
3. The process: look up policy → record facts → clarify on ambiguity → classify → assess severity → terminal choice
4. The terminal rule: route when confidence ≥ **0.6** *and* severity is set, otherwise escalate
5. **`NO_RESPONSE` means commit or escalate. Do not ask again.**
6. Never call both terminal tools

*The confidence threshold lives in the prompt, never in Python.* A wrapper like `if confidence < 0.6: escalate()` moves the decision into the harness and fails the AST audit.

**Runner wiring:** `clarification_responses=fixture.get("clarification_responses", {})` in `ClaimSession(...)`.

**Expected run.** All 8 claims end cleanly with exactly one terminal record. The reference run had 7 routed and 1 escalated, but the split varies by model. `claim_03` (water damage) routes **after** a clarification. `claim_06` (storm, unknown source) **escalates** at about 0.45 confidence. `claim_05` routes **without** clarifying. If the model ends a turn with no terminal tool, `run.py`'s backstop escalates the claim. A full run costs about $0.05 on Haiku 4.5.

**Troubleshooting map**

| Symptom | Likely cause |
|---|---|
| Every claim escalates | The terminal rule in the prompt is backwards or missing |
| `claim_03` routes without clarifying | The prompt lacks the clarify-on-ambiguity rule, or the schema lacks `ambiguity_between` |
| Every reply is `NO_RESPONSE` | The substring match isn't lower-casing both sides |
| Both terminal tools fire | The `terminal_called` guard is missing or comes after validation |
| `BudgetExceeded` | The model keeps re-asking. Strengthen the `NO_RESPONSE` rule (cap is 500k input tokens per claim) |

**Derived answer — Reflection R3 (chain or dynamic?).** The tell is a single question: **does the right next step depend on what an earlier step found?** Payroll export → format → upload is a fixed chain, because the steps never change. Troubleshooting a customer's outage is dynamic, because the next diagnostic depends on what the last one revealed. Choosing wrong has a recognizable symptom. "The model keeps doing an extra thing nobody coded" means you wanted a chain. "The model commits wrongly on half the cases" means you needed dynamic decomposition.

**Stretch-challenge insight.** Capping `request_clarification` at 3 per claim with a *session-state counter* is **not** an anti-pattern. The loop still exits on `stop_reason`, and the cap only makes the tool return an error. Contrast that with `while turn < 10`, which *is* control flow.

### Dynamic decomposition vs. prompt chaining

| | Prompt chaining | Dynamic decomposition |
|---|---|---|
| Plan | Fixed in advance (`extract → classify → severity → route`) | Emerges from inspecting partial state |
| Handles ambiguity? | No. It must guess or grow an unplanned step | Yes. It adds a `request_clarification` turn on its own |
| Graceful exit for unresolvable cases? | No | Yes. It chooses `escalate_to_human` |
| When it's right | When the steps don't depend on earlier findings (lint each file, extract→classify→tag) | When the next step depends on what was just learned |
| How to tell from a trace | Same steps every time | A step appears that no plan specified (the clarification in `claim_03`) |

---

## Answer Key

**Status: OFFICIAL.** Taken from the `is_correct` flags in the course's quiz data. Letters match the option order shown above.

| # | Page | Type | Answer | Correct option text |
|---|---|---|---|---|
| Q1 | The Agentic Loop Review | Single | **C** | Raise an exception that names the turn and the unexpected `stop_reason`. |
| Q2 | The Agentic Loop Review | Single | **B** | Integer-literal iteration cap, because the loop relies on a hard-coded `MAX_TURNS = 25` to bound iteration. |
| Q3 | The Agentic Loop Review | Single | **C** | The model in Agent B inspected its partial state after turn 2 and decided to emit `request_clarification` to resolve an ambiguity; the model in Agent A skipped that step. |

### Feedback for every option (official)

**Q1** — In an agentic loop driven by `response.stop_reason`, the model returns a response with `stop_reason == "max_tokens"`. What is the correct behavior for the loop?
- ❌ **A.** Append the assistant turn, re-issue the same request with a higher `max_tokens`, and continue the loop. — Silently re-issuing on `max_tokens` is exactly the anti-pattern Module 1 is built around. It looks robust but it papers over a state the loop did not plan for; learners discover weeks later that outputs were silently truncated. The loop must surface the unplanned state instead.
- ❌ **B.** Inspect the assistant's text content; if the reply looks complete, return. Otherwise raise an exception. — Reading assistant text to decide whether to stop is the "text-content completion check" anti-pattern. The signal that drives control flow is `stop_reason`, not the message text. Even when the reply looks finished, you cannot trust your eyes for this.
- ✅ **C.** Raise an exception that names the turn and the unexpected `stop_reason`.
- ❌ **D.** Treat the response as equivalent to `end_turn` and return immediately. — `max_tokens` and `end_turn` are not interchangeable. `end_turn` means the model decided it was done; `max_tokens` means the model was cut off mid-response. Treating them the same loses information about whether the agent's plan completed.

**Q2** — You are reviewing this snippet from `claims_intake/loop.py`:   MAX_TURNS = 25 for _ in range(MAX_TURNS):     response = client.messages.create(...)     if response.stop_reason == "end_turn":         return st…
- ❌ **A.** Natural-language termination, because the loop reads assistant text to decide what to do next. — That anti-pattern shows up as `"done" in text` or similar string-membership tests against the assistant's reply. Nothing in this snippet reads the assistant's text content. Look at what's bounding the loop, not what's inside it.
- ✅ **B.** Integer-literal iteration cap, because the loop relies on a hard-coded `MAX_TURNS = 25` to bound iteration.
- ❌ **C.** Text-content completion check, because the loop exits when the assistant message looks finished. — This anti-pattern means returning *because the text looks finished* rather than because `stop_reason == "end_turn"`. The snippet actually does check `stop_reason` correctly. The issue is how the outer loop is bounded, not how termination is decided inside the body.
- ❌ **D.** Decision-tree branching, because Python is selecting the next action based on what the model returned. — This anti-pattern shows up as `if claim_type == "..."` style branches inside the harness. The snippet has no such branch. The issue is the iteration mechanism, not domain branching.

**Q3** — Two agents process the same ambiguous water-damage claim. Both use the same agentic-loop harness, the same tool kit (including `request_clarification`), and the same system prompt. Their traces differ:  **Agent A:** `…
- ❌ **A.** Agent B's harness has an extra "ask a clarifying question" step that Agent A's harness does not have. — The premise rules this out: both agents use the same harness. The point of dynamic decomposition is exactly that the same harness can produce traces with or without a clarification turn. The variation lives in the model's decision, not in the harness.
- ❌ **B.** Agent B's tool kit includes `request_clarification`; Agent A's tool kit does not. — The premise rules this out: same tool kit. Both agents *have* `request_clarification`; what differs is whether the model decided to invoke it. Tool availability is the action space; the decision to invoke is what makes decomposition dynamic.
- ✅ **C.** The model in Agent B inspected its partial state after turn 2 and decided to emit `request_clarification` to resolve an ambiguity; the model in Agent A skipped that step.
- ❌ **D.** Agent A is running on a more capable model that did not need to clarify, while Agent B is running on a weaker model that did. — Model strength is not what defines dynamic decomposition. A weaker model might in fact be more likely to commit without clarifying, but that is a question of decision quality, not whether the decomposition is dynamic. Dynamic decomposition means the model decides the next step from partial state, regardless of which model it is.

### Reflection prompts

| # | Page | Answer status |
|---|---|---|
| R1 | The Agentic Loop Lifecycle | Derived (see the Exercise & Reflection Review above) |
| R2 | Tools Are the Agent's API | Derived (see the Exercise & Reflection Review above) |
| R3 | Dynamic Decomposition vs. Prompt Chaining | Derived (see the Exercise & Reflection Review above) |
