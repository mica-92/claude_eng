# Module 04 · Build a Hub-and-Spoke Multi-Agent System (Python · Anthropic SDK)

**At a glance:** 13 pages · 5 videos (3 with transcripts) · 4 demos + 4 exercise/solution pairs (42 unit tests + 1 live test) · 0 checkpoints · answer status: n/a (stretch prompts answered as Derived)

> Source: Udacity *AI Engineering with Claude* — section 4 of 4, *Bounded Autonomy and Guardrails with Claude and Claude Code*. Lesson text is reproduced from the course export for personal study; review sections and derived answers are study-kit additions, not Udacity or Anthropic content. UI chrome, workspace launchers, and photos removed.

## Contents

- [1. Introduction to Building a Hub-and-Spoke Multi-Agent System with the Anthropic Python SDK](#1-introduction-to-building-a-hub-and-spoke-multi-agent-system-with-the-anthropic-python-sdk)
- [2. Hub-and-Spoke Multi-Agent Systems with Scoped Subagents](#2-hub-and-spoke-multi-agent-systems-with-scoped-subagents)
- [3. Exercise: Define the Coordinator and Four Scoped Subagents](#3-exercise-define-the-coordinator-and-four-scoped-subagents)
- [4. Solution: Define the Coordinator and Four Scoped Subagents](#4-solution-define-the-coordinator-and-four-scoped-subagents)
- [5. Spawning Subagents in Parallel with Scoped Context](#5-spawning-subagents-in-parallel-with-scoped-context)
- [6. Exercise: Spawn Subagents in Parallel with Scoped Context](#6-exercise-spawn-subagents-in-parallel-with-scoped-context)
- [7. Solution: Spawn Subagents in Parallel with Scoped Context](#7-solution-spawn-subagents-in-parallel-with-scoped-context)
- [8. Pydantic-Validated Handoffs Between Agents](#8-pydantic-validated-handoffs-between-agents)
- [9. Exercise: Pass Structured Outputs Between Agents with Pydantic Handoff](#9-exercise-pass-structured-outputs-between-agents-with-pydantic-handoff)
- [10. Solution: Pass Structured Outputs Between Agents with Pydantic Handoff](#10-solution-pass-structured-outputs-between-agents-with-pydantic-handoff)
- [11. Bounded Iterative Refinement Loops](#11-bounded-iterative-refinement-loops)
- [12. Exercise: Add a Bounded Iterative Refinement Loop](#12-exercise-add-a-bounded-iterative-refinement-loop)
- [13. Solution: Add a Bounded Iterative Refinement Loop](#13-solution-add-a-bounded-iterative-refinement-loop)
- [Exercise & Reflection Review](#exercise--reflection-review)
- [Answer Key](#answer-key)

---

## 1. Introduction to Building a Hub-and-Spoke Multi-Agent System with the Anthropic Python SDK

### Why This Matters at Work

You're a junior AI platform engineer at a contract electronics manufacturer. Every shift, the line produces a stream of free-text defect reports written by operators ("shiny blob between pins 3 and 4 on the regulator, board failed continuity"), and a shift supervisor has to turn each one into a structured corrective-action plan within minutes. Done by hand, this is 20-40 minutes per report, scattered across taxonomy lookups, supplier records, and root-cause notes. Done with a coordinated multi-agent system, it's seconds. By the end of this project module you'll own that system: a Python package and CLI that takes one defect report as input and returns a remediation plan a supervisor can act on, ready to drop into the platform team's shared agent infrastructure.

### See the Finished Project in Action

In the video below you'll see the finished CLI pipe one of the sample defect reports into the coordinator, watch four scoped subagents take turns producing structured outputs, and read back a corrective-action report on stdout in under thirty seconds.

> 🎬 **Video 1** — no transcript was available in the export (the video page had no transcript button). Watch it in the classroom.

### What You'll Build

A Python multi-agent system that triages electronics-defect reports for a fictional manufacturer called BrightCircuit. A single coordinator agent receives a JSON defect report, delegates analysis to four specialized subagents (defect classification, supplier sourcing lookup, root cause investigation, and corrective-action report authoring), and returns a structured remediation plan. The system is built to the kind of standards a platform team would expect: typed payloads between every agent, parallel execution where the work is independent, partial-failure handling so one bad subagent doesn't sink the whole run, and a bounded refinement loop that catches thin analyses before they reach the supervisor.

### What You'll Learn to Do

By the end of this project module, you'll be able to:

- Design a hub-and-spoke multi-agent system with scoped, goal-oriented subagent definitions.
- Spawn parallel subagents with per-subagent scoped context.
- Pass structured Pydantic outputs between agents with validated handoff.
- Implement a bounded iterative refinement loop with coverage-gap detection.

### How the Project Unfolds

The four exercises build cumulatively. Each one picks up where the previous left off, and by the end of Exercise 4 you have the full working project.

| # | Exercise | Adds |
|---|---|---|
| 1 | Define the Coordinator and Four Scoped Subagents | The four `SubagentDefinition` contracts plus the `SCOPE_COVERAGE` map. |
| 2 | Spawn Subagents in Parallel with Scoped Context | The `_spawn_independent` parallel branch and the coordinator's orchestration flow. |
| 3 | Pass Structured Outputs Between Agents with Pydantic Handoff | Validated `build_root_cause_payload` plus the cited-evidence model validator. |
| 4 | Add a Bounded Iterative Refinement Loop | The `coverage_gap` while-loop, `_build_refinement_query`, and `max_refinements` bound. |

### What You'll Have at the End

- A working `manufacturing-qc` Python package and CLI that triages one defect report against the real Anthropic API.
- A test suite of 42 tests proving the four coordination patterns (parallel spawn, scoped context, structured handoff, bounded refinement) hold.
- A portfolio-ready example of multi-agent orchestration on a reproducible industrial-IoT domain that transfers directly to other "free text in, structured action plan out" workflows.

### Setup

Each exercise is a self-contained Python package with its own `starter/` and `solution/`. The starter code is already loaded in your Vocareum workspace for each step, so you don't need to clone anything. Before running a step's tests, set up its environment once from inside that step's `starter/` directory:

```bash
python3 -m venv .venv
.venv/bin/pip install -e ".[dev]"
```

Then run the tests:

```bash
.venv/bin/pytest
```

(Plain `pytest` also works once the package is installed in your active environment.) The Vocareum workspace already sets `ANTHROPIC_API_KEY` and `ANTHROPIC_BASE_URL` for you — see **Accessing and Using the Claude API Vocareum Key**. The unit tests run fully offline; only the one optional live-integration test per step calls the API.

### Resources

- Starter code for Exercise 1: `Build a Hub-and-Spoke Multi-Agent System/01-scoped-subagents/starter/`
- Anthropic Messages API tool-use reference (the production runner uses the SDK's `tools` parameter to schema-bind subagent outputs).
- Pydantic v2 docs (every payload crossing an agent boundary is a Pydantic model).

---

## 2. Hub-and-Spoke Multi-Agent Systems with Scoped Subagents

In this short demo you'll see what a hub-and-spoke multi-agent system actually looks like in code: a coordinator at the center, several specialist subagents around it, and a small data structure that names each specialist's role, prompt, allowed tools, and output shape.

### Key takeaways

- A hub-and-spoke system is four small contracts plus a coordinator, not one big agent that branches internally.
- Each subagent gets a goal-oriented system prompt: it names what the agent is trying to do and what shape its output must take. It does not list step-by-step procedures.
- The set of tools a subagent is allowed to call is part of its contract. The supplier subagent gets a database lookup tool; the report agent does not.
- The coordinator owns every cross-agent message. No subagent ever calls another subagent directly. That's what makes it "hub-and-spoke" instead of a mesh.

### A representative snippet

```python
from dataclasses import dataclass
from pydantic import BaseModel

@dataclass(frozen=True)
class SubagentDefinition:
    name: str
    system_prompt: str
    allowed_tools: tuple[str, ...]
    output_schema: type[BaseModel]

QUERY_CLASSIFIER = SubagentDefinition(
    name="query_classifier",
    system_prompt=(
        "You are a research query classifier. Your goal is to label an incoming "
        "research question with a topic taxonomy code. Your output contract: "
        "return JSON conforming to QueryClassification with fields topic_code "
        "and confidence."
    ),
    allowed_tools=(),
    output_schema=QueryClassification,
)
```

Notice how the prompt names the goal, names the output contract using the exact phrase "return JSON conforming to QueryClassification", and gives the subagent zero tools because it doesn't need any. That's the shape you'll write four times in Exercise 1.

### What to watch for in Exercise 1

When you write the four BrightCircuit subagent definitions, keep the scopes clean:
- The defect classifier doesn't know about components.
- The supplier data subagent doesn't read the defect description.
- The root cause agent doesn't author corrective actions.
- The report agent doesn't query the components database.

If two subagents start describing each other's work in their prompts, the scope partition is leaking and you'll have a hard time reasoning about who's responsible for what.

---

## 3. Exercise: Define the Coordinator and Four Scoped Subagents

> This is Exercise 1 of the BrightCircuit Manufacturing QC project. You're starting from the bootstrap scaffold: the project skeleton, the Pydantic models, the Anthropic SDK runner, the SQLite tool, the CLI, and four sample defect reports are all already in place. Your job in this exercise is to write the four subagent contracts that will drive the rest of the system.

### What You're Learning Here

A hub-and-spoke multi-agent system is four small contracts plus a coordinator, not one big agent that branches internally. Each contract names a goal and an output shape, never a procedure. In code, that contract is a `SubagentDefinition` dataclass with four fields: `name`, `system_prompt`, `allowed_tools`, and `output_schema`. The coordinator owns every cross-agent message, so no subagent ever calls a peer directly. Your anchor example: a defect-classifier subagent whose `system_prompt` says "your goal is to convert a defect description into a `DefectClassification`; return JSON conforming to `DefectClassification`" and whose `allowed_tools` is the empty tuple. That's the shape, four times, with the scopes partitioned so each subagent owns exactly one dimension of defect analysis.

You just saw the pattern in isolation in the preceding demo. Here you'll apply it to the project: write four such contracts for BrightCircuit's defect classifier, supplier data, root cause, and report subagents, and fill in a `SCOPE_COVERAGE` map that proves the four dimensions of defect analysis are partitioned across the four subagents with no overlaps and no orphans.

### Now Apply It to the BrightCircuit Subagents

You're at BrightCircuit Electronics on day one of the platform team's multi-agent triage project. The pipeline architecture has already been decided (a coordinator delegating to four scoped subagents), but the subagent contracts themselves haven't been written. Your task is to write them, plus the `SCOPE_COVERAGE` map that documents which dimension each subagent owns.

#### What You'll Build

Four `SubagentDefinition` instances in `manufacturing_qc/subagents.py` (`DEFECT_CLASSIFIER`, `SUPPLIER_DATA`, `ROOT_CAUSE`, `REPORT`) and the `SCOPE_COVERAGE` dict in `manufacturing_qc/coordinator.py`. The four instances each get a goal-oriented `system_prompt` and a scoped `allowed_tools` tuple; the dict maps each subagent's name to the analysis dimension it owns.

#### Requirements

- Each `system_prompt` states the subagent's goal and includes the literal phrase `"return JSON conforming to <SchemaName>"` referencing its output schema.
- No prompt reads like a step-by-step procedure (no "First, ... Then, ... Next, ...").
- `allowed_tools` for each subagent is the minimal set: the classifier and root cause subagents need no external tools; supplier data needs `sqlite_lookup`; the report agent uses `emit_report` to finalize.
- The classifier prompt does not mention components (that's the supplier subagent's scope), and the supplier prompt does not mention the defect description (that's the classifier's scope).
- `SCOPE_COVERAGE` maps each subagent's `.name` to one of `'defect-type'`, `'sourcing'`, `'root-cause'`, `'corrective-action'`, and every dimension is covered exactly once.

#### How This Exercises Designing a Hub-and-Spoke Multi-Agent System with Scoped, Goal-Oriented Subagent Definitions

Writing the four `SubagentDefinition` instances IS the act of designing the hub-and-spoke system. The scopes you partition across them and the goal-oriented prompts you write together define the contract surface the coordinator depends on.

#### Resources

- Starter code: `Build a Hub-and-Spoke Multi-Agent System/01-scoped-subagents/starter/`
- Pydantic models: read `manufacturing_qc/models.py` to see what each subagent's output schema looks like.
- Tool names: `sqlite_lookup` is defined in `manufacturing_qc/tools.py`, but `emit_report` is supplied by the runner (`manufacturing_qc/runner.py`), not `tools.py`. You just name it in `allowed_tools`; you don't implement it. (If you grep `tools.py` for `emit_report` and don't find it, that's expected.)
- BrightCircuit defect taxonomy: codes such as `SOLDER-BRIDGE`, `COLD-JOINT`, `TOMBSTONE`, `MISALIGN`, `CRACK`, `CORROSION`. Severity is `low | medium | high | critical`.

#### Task checklist

*Work through these tasks in order. Each one lands on the LO's embodying construct.*

- [ ] Open `manufacturing_qc/subagents.py` and find the `DEFECT_CLASSIFIER` instance. Write its `system_prompt` so it names the goal (convert a free-text defect description into a `DefectClassification`), the output contract (the exact phrase "return JSON conforming to DefectClassification"), and forbids procedural language. Leave `allowed_tools` as the empty tuple.
- [ ] Write the `SUPPLIER_DATA` `system_prompt` and set `allowed_tools=("sqlite_lookup",)`. The prompt must not mention the defect description.
- [ ] Write the `ROOT_CAUSE` `system_prompt`. It must name the goal (propose ranked root-cause hypotheses with cited evidence) and tell the model that every cited evidence string must begin with one of the known input-field tokens listed in the TODO comment.
- [ ] Write the `REPORT` `system_prompt` and set `allowed_tools=("emit_report",)`. Mention that the agent uses the `emit_report` tool to finalize and populates `coverage_gap` when the hypothesis is incomplete.
- [ ] Open `manufacturing_qc/coordinator.py` and fill in the `SCOPE_COVERAGE` dict so each subagent's `.name` maps to its analysis dimension.
- [ ] Run `pytest tests/test_subagent_definitions.py -x` and confirm all 12 tests pass.

> ✅ **When complete:** All 12 subagent-definition tests pass. The hub-and-spoke contract surface is in place; Exercise 2 wires the parallel orchestration on top of it.

#### Verify

```bash
.venv/bin/pytest tests/test_subagent_definitions.py -x
```

All 12 tests pass.

#### Troubleshooting

- **`test_each_prompt_states_output_contract` fails:** your prompt is missing the literal substring `"return JSON conforming to <SchemaName>"`. The test uses an exact substring match, so the phrase must appear verbatim with the schema name (`DefectClassification`, `SupplierFindings`, `RootCauseHypothesis`, or `SubagentReport`).
- **`test_prompts_are_not_procedural` fails:** check for procedural tells like `"step 1"`, `"first,"`, `"then,"`, `"next,"`, or `"after that"` in any prompt. Replace them with goal statements ("your goal is to ...").
- **`test_classifier_prompt_does_not_mention_components` fails:** the substring `"component"` appears somewhere in the classifier prompt. Strip it. Sourcing is the supplier agent's scope; the classifier reads the defect description, not the parts list.

#### Stretch Challenges (Optional)

- Add a fifth subagent definition for a hypothetical `IMAGE_DEFECT_ANALYZER` that would accept a base64-encoded image of a defective board. Write its goal-oriented prompt (don't wire it into the coordinator) and think about what `output_schema` it would need.
- Refactor `SCOPE_COVERAGE` into a richer per-subagent metadata object that also records "primary input fields" and "produces output fields". Discuss the trade-off with the dict-of-strings version.

---

## 4. Solution: Define the Coordinator and Four Scoped Subagents

<details>
<summary>🎬 Video 1 — transcript (auto-generated captions)</summary>

Here we lay down the contract surface for the whole multi agent system, a coordinator and four scoped subagents, one per dimension of defect analysis, a defect classifier, a supplier data analyst, a root cause investigator, and a report author, each with a goal oriented prompt and only the tools its job needs. This is the hub and spoke pattern. The sub agent definition, data class is already here. Name, system prompt, allowed tools, and output schema. Four definitions exist, but are hollow. Every system prompt is empty with a marker. So we have five tasks. Four prompts plus a scope map in the coordinator. Let's fill them in. First, the defect classifier. Its job is small, turn one free text defect description into a structured classification. This prompt sets the pattern for all four. This has three things. First, it names a goal, convert a description into defect classification, not a procedure. No first this than that, because that choreography burns tokens and crowds out the goal. Second, the output contract, returns JSON confirming to defect classification, which tells the model to emit structured output. Third, the scope fence, do not look up supplier information, do not propose remediation. Those are other agents jobs, and fencing them out keeps the partition clean. The allowed tools tuple stays empty. The classifier needs no external tools, and the runner adds its schema bound emit tool. Then we have the supplier data analyst, where scope becomes concrete. This is the one agent that touches a database. This also has the same shape. Goal, then contract, then fences. But look at allowed tools. This is the only definition that lists SQLite lookup, and that line grants the tool exposed only during the subagents turn. Scope here isn't a comment. It's enforced by axis. Grant only the tool the scope needs, nothing just in case. Then we have the root cause investigator. This takes the classifiers and suppliers output and proposes ranked causes with cited evidence. Finally, let's add the system prompt and allow tools for the report sub agent. Notice the tool here is emit report, not the database. The report author has no business querying SQLite, and coverage gap is a seed for later. When the report spots a hole, it flags it, and a future exercise turns that into a refinement loop. We have one task left in the coordinator file. Let me switch to that. The scope coverage map documents the partition explicitly, mapping each sub agent to its dimension. We have four subagents, four dimensions, no overlap, nothing orphaned. This map isn't just a comment, a test reads it and fails if any subagent is missing, or any dimension goes unclaimed. The partition is machine checked. Let's test this now. All 12 tests have passed. They confirm the four definitions carry the right fields, that the tool fences hold, so the supplier agent is the only one with the SQLite lookup tool, and the report author has no database access, that the prompts state a goal and not a procedure and that the scope coverage map leaves no dimensions or find. So let's review what we have done here. Four small contracts, each naming one dimension. Each prompting a goal instead of a procedure, each holding the minimal tool grant plus a coverage map a test can verify. That's the Hub and Spoke pattern, and it transfers to any free text in structured action out pipeline. Name the dimensions, write one contract each, let the coordinator route. The sub agents are defined, but nobody's driving them in parallel yet. That's the next exercise wiring the coordinator to spawn them.

</details>

### Step-by-Step Solution

#### 1. DEFECT_CLASSIFIER

The classifier's goal is small and self-contained: convert one free-text defect description into a `DefectClassification`. The prompt names that goal and the BrightCircuit taxonomy, then states the structured-output contract. It explicitly forbids the classifier from looking up supplier information or proposing remediation, because those are other agents' scopes.

```python
DEFECT_CLASSIFIER = SubagentDefinition(
    name="defect_classifier",
    system_prompt=(
        "You are the defect-classification specialist for an electronics manufacturer. "
        "Your goal is to convert a free-text defect description into a DefectClassification "
        "using the BrightCircuit defect taxonomy (codes such as SOLDER-BRIDGE, COLD-JOINT, "
        "TOMBSTONE, MISALIGN, CRACK, CORROSION) and assign a severity in "
        "{low, medium, high, critical} based on production impact. Your output contract: "
        "return JSON conforming to DefectClassification with fields defect_type (string), "
        "severity (one of the four), and description_summary (one sentence). Do not propose "
        "remediation. Do not look up supplier information. The coordinator handles routing."
    ),
    allowed_tools=(),
    output_schema=DefectClassification,
)
```

`allowed_tools` is the empty tuple because the classifier doesn't need any external tools. The Anthropic runner adds the schema-bound emit tool automatically; that's how the structured output round-trips back through the SDK.

#### 2. SUPPLIER_DATA

The supplier subagent looks up the implicated components in the SQLite component-sourcing table and summarizes cross-component patterns. The key scope rule: it never sees the defect description, because that's the classifier's territory.

`allowed_tools=("sqlite_lookup",)` is the only place where this tool is granted. That's how the runner knows to expose it during the supplier subagent's turn and only the supplier subagent's turn. This shape demonstrates scope partition through tool access.

#### 3. ROOT_CAUSE

The root cause subagent takes the classifier's and supplier's structured outputs and proposes ranked causes with cited evidence. Its prompt does an unusual thing: it inlines the exact vocabulary of input-field tokens that cited evidence is allowed to reference. That's because Exercise 3 adds a model validator that rejects evidence strings that don't begin with one of those tokens; the prompt and validator are coupled and must be edited together.

#### 4. REPORT

The report agent receives only the root cause hypothesis and the defect ID. It composes the corrective-action report and decides whether the hypothesis has a coverage gap (which will trigger the refinement loop in Exercise 4). `allowed_tools=("emit_report",)` exposes the structured-output emit tool by name.

#### 5. SCOPE_COVERAGE

The map in `coordinator.py` documents the partition explicitly. The test `test_scope_coverage_constant_enumerates_dimensions` asserts each subagent has an entry; `test_subagent_prompts_jointly_cover_all_dimensions` asserts each of the four dimensions is named somewhere in at least one subagent prompt.

```python
SCOPE_COVERAGE: dict[str, str] = {
    DEFECT_CLASSIFIER.name: "defect-type",
    SUPPLIER_DATA.name: "sourcing",
    ROOT_CAUSE.name: "root-cause",
    REPORT.name: "corrective-action",
}
```

### Solution Code

Compare your work to the full solution in `Build a Hub-and-Spoke Multi-Agent System/01-scoped-subagents/solution/`.

### How the Solution Demonstrates Designing a Hub-and-Spoke Multi-Agent System with Scoped, Goal-Oriented Subagent Definitions

The four `SubagentDefinition` instances are the system's hub-and-spoke contract surface. Each names exactly one analysis dimension; each prompts a goal, not a procedure; each holds the minimal tool grant for its scope. The `SCOPE_COVERAGE` map and its joint-coverage test make the partition machine-checked: if you later add a fifth dimension, the test will tell you it's orphaned until a subagent claims it. That's the design pattern transferring directly to any "free text in, structured action out" pipeline: name the dimensions, write one small contract per dimension, and let the coordinator route.

### Common Mistakes to Avoid (Optional)

- **Procedural prompts.** It's tempting to write "First, parse the description. Then, look up the codes. Then, ..." because that's how you'd explain the task to a human. For an LLM subagent, that style burns tokens on choreography the model already knows and crowds out the goal. State the goal and the output contract; let the model decide the steps.
- **Overlapping scopes.** If the classifier prompt mentions components or the supplier prompt mentions the defect description, your scopes are leaking and partial-failure handling will be murky later. Tests `test_classifier_prompt_does_not_mention_components` and `test_supplier_prompt_does_not_mention_defect_description` catch these directly.
- **Granting unused tools.** Every tool a subagent can call is a tool the model can decide to call. If you give the classifier `sqlite_lookup` "just in case," the live test will sometimes see the classifier wander off and try to query the database. Grant only what the scope needs.

---

## 5. Spawning Subagents in Parallel with Scoped Context

Two ideas make `_spawn_independent` interesting: parallel awaiting via `asyncio.gather` (so two independent subagents share wall-clock time instead of running back-to-back), and per-subagent scoped payloads (each subagent receives only the fields its scope requires, not the full parent context).

### Key takeaways

- Parallel = one coordinator turn, two awaited-together subagent calls in a single `asyncio.gather`. Two sequential `await`s do not run in parallel.
- Each subagent receives only the fields its scope requires. The full parent context is not the default payload.
- `return_exceptions=True` lets one subagent fail without canceling the sibling task. Without that flag, a single failure cancels the parallel branch and your partial-failure logic never runs.
- The coordinator catches the exception (or the result), decides whether to downgrade or re-raise, and records partial failures so downstream agents can see them.

### A representative snippet

```python
results = await asyncio.gather(
    self._runner.run(WEATHER_AGENT, {"city": req.city}),
    self._runner.run(TRAFFIC_AGENT, {"route_id": req.route_id}),
    return_exceptions=True,
)
weather_result, traffic_result = results

if isinstance(weather_result, BaseException):
    raise weather_result  # fatal: trip plan needs weather
if isinstance(traffic_result, BaseException):
    partial_failures.append(f"traffic_agent: {type(traffic_result).__name__}")
    traffic_findings = None
else:
    traffic_findings = traffic_result
```

Notice three things: the scoped payloads contain only `city` and `route_id` (not the whole `TripRequest`), `return_exceptions=True` is set so an exception from one branch becomes a value to inspect rather than a cancellation, and the two branches have different failure policies (weather is fatal, traffic is graceful).

### What to watch for in Exercise 2

When you write `_spawn_independent` for BrightCircuit, the classifier failure policy is fatal (the rest of the pipeline can't proceed without a defect type) and the supplier failure policy is graceful (downgrade `supplier_findings` to `None` and record a marker in `partial_failures`). The report agent will see those markers later and note the missing input in its report. That's the whole partial-failure story in a paragraph.

---

## 6. Exercise: Spawn Subagents in Parallel with Scoped Context

> Picking up from Exercise 1: you defined the four subagent contracts and the `SCOPE_COVERAGE` map. The coordinator skeleton calls `Coordinator.run` and returns an empty `CorrectiveActionReport`. In this exercise you wire up the real orchestration: spawn the classifier and supplier subagents in parallel with scoped payloads, then thread their outputs through the existing root cause and report helpers.

### What You're Learning Here

Parallel subagent execution is one coordinator turn that awaits two subagent calls together via `asyncio.gather`, not two sequential `await`s. Each subagent receives only the fields its scope requires; the full parent context is not a default payload. The mental model: every call site is a contract that says "this subagent needs exactly these fields and produces exactly that schema." For BrightCircuit, the classifier needs `{"description": ...}` (nothing about components, nothing about shift), and the supplier needs `{"component_ids": [...]}` (nothing about the defect description). Your anchor example is the `_spawn_independent` method: a single `asyncio.gather(..., return_exceptions=True)` call wrapping two scoped runner invocations, followed by per-branch failure policies (classifier failure is fatal, supplier failure is graceful).

You just saw the pattern in isolation in the preceding demo. Here you'll apply it to the project: replace the coordinator's stub `run` method with the orchestration flow, and implement `_spawn_independent` so the classifier and supplier branches actually run in parallel with scoped payloads and partial-failure handling.

### Now Apply It to Coordinator Orchestration

Same BrightCircuit pipeline. Your task: stand up the parallel branch of the coordinator and orchestrate the full flow end-to-end.

#### What You'll Build

The body of `Coordinator.run` (orchestrate `_spawn_independent` → `_invoke_root_cause` → `_invoke_report` → return a populated `CorrectiveActionReport`) and the body of `_spawn_independent` (parallel `asyncio.gather` with scoped per-subagent payloads and partial-failure handling). The helper methods `_invoke_root_cause`, `_invoke_report`, and `build_root_cause_payload` are already provided.

#### Requirements

- Classifier and supplier subagents run concurrently, not sequentially. A 300ms-per-subagent timing test must complete in under 450ms.
- Classifier receives a payload whose only key is `description`. Supplier receives a payload whose only key is `component_ids`. Neither receives `defect_id`, `line`, `shift`, or any other field.
- If the supplier subagent raises, the pipeline continues with `supplier_findings=None`; a marker like `"supplier_data: RuntimeError: <message>"` is appended to `partial_failures`; the root cause and report subagents still run; the report agent sees the marker in its payload.
- If the classifier subagent raises, the pipeline aborts (re-raise).
- `Coordinator.run` returns a `CorrectiveActionReport` whose `corrective_actions` comes from the report subagent and whose `partial_failures` list is whatever you accumulated.

#### How This Exercises Spawning Parallel Subagents with Per-Subagent Scoped Context

The `_spawn_independent` body IS the parallel scoped-context construct. Wiring it through `Coordinator.run` proves you understand that the rest of the pipeline still works correctly when one independent branch downgrades gracefully.

#### Resources

- Starter code: `Build a Hub-and-Spoke Multi-Agent System/02-parallel-spawn/starter/`
- `asyncio.gather` documentation, especially the `return_exceptions` parameter.

#### Task checklist

*Wire up the parallel orchestration in two passes: first the `Coordinator.run` flow, then the `_spawn_independent` body.*

- [ ] Open `manufacturing_qc/coordinator.py:Coordinator.run`. Replace the stub with the four-step pipeline: build `partial_failures = []`, call `_spawn_independent`, call `_invoke_root_cause`, call `_invoke_report`, return a `CorrectiveActionReport` built from the subagent report's fields plus `partial_failures`.
- [ ] Implement `_spawn_independent`. Use `asyncio.gather(self._runner.run(DEFECT_CLASSIFIER, {...}), self._runner.run(SUPPLIER_DATA, {...}), return_exceptions=True)` and inspect each result with `isinstance(..., BaseException)`.
- [ ] Make the classifier payload exactly `{"description": report.description}` and the supplier payload exactly `{"component_ids": list(report.component_ids)}`.
- [ ] Re-raise classifier exceptions. For supplier exceptions, append a marker string to `partial_failures` and set `supplier_findings = None`.
- [ ] Run `pytest tests/test_parallel_spawn.py -x` and confirm all 10 tests pass.
- [ ] Run `pytest tests/ -x` to confirm Exercise 1's 12 tests still pass.

> ✅ **When complete:** 22 tests pass. The coordinator now runs the parallel branch correctly with scoped payloads and graceful supplier-failure handling. Next: structured handoffs.

#### Verify

```bash
.venv/bin/pytest tests/test_parallel_spawn.py -x
.venv/bin/pytest tests/ -x
```

22 tests total (12 from Exercise 1 + 10 from Exercise 2) should pass.

#### Troubleshooting

- **`test_parallel_elapsed_less_than_sequential_sum` flakes on CI:** the test uses a 450ms threshold for two 300ms parallel tasks. On a heavily loaded CI runner you can see flakes at this ratio. The fix is not to tighten the threshold; the fix is to make sure the threshold has slack. If you're seeing flakes locally, your two awaits are running sequentially, not in parallel; check that both subagent calls are inside a single `asyncio.gather`.
- **`test_supplier_failure_records_marker_and_pipeline_continues` fails with a propagating exception:** you almost certainly omitted `return_exceptions=True` from the `gather` call. Without that flag, an exception in one branch cancels the sibling task and propagates out, and your partial-failure branch never gets to run.
- **`test_classifier_receives_only_description` fails:** your classifier payload has extra keys. The scope rule is strict: exactly one key, `description`, and only that. If you passed `report.model_dump()` to the classifier "to be safe," strip it down.

#### Stretch Challenges (Optional)

- Add a third parallel branch (e.g., a hypothetical `process_history` subagent that takes `{"line": report.line, "shift": report.shift}`). Confirm `asyncio.gather` extends naturally and your partial-failure handling still works.
- Instrument `_spawn_independent` to log the wall-clock duration of each branch, then verify the timing test still passes.

---

## 7. Solution: Spawn Subagents in Parallel with Scoped Context

<details>
<summary>🎬 Video 1 — transcript (auto-generated captions)</summary>

In this exercise, we turn the coordinator into a real pipeline. Run the defect classifier and the supplier data sub-agent concurrently. Give each only the fields its scope requires and tolerate a partial failure without bringing the whole run down. A lot of the starter is already done for us. The coordinator is the hub. Sub agents never call each other. Every handoff is mediated here. The helpers and the expect validator are all provided. Our job is just the two tasks. Our first task is in run, which returns an empty report today. Our second is the spawn independent, which raises no implemented error. That's where the parallel spawn lives. Let's take run first because it reads like the table of contents for everything else. The orchestration is just four steps in order. Track partial failures in a list, spawn the independent pair, and their outputs to root cause, and that hypothesis to the report agent, then assemble the final report. It's the same partial failures list throughout. Any marker a failed sub-agent records travels into the final report, and refinement rounds is a deliberate stub at zero. The refinement loop arrives in a later exercise. For now, let's build the parallel spawn. The spawn independent method is the heart of this exercise. Three ideas pack into one short method, parallelism, scoped context, and partial failure policy. First, the parallel call. Both runner calls sit inside one Async IO.gather. The event awaits them together. The wall clock cost is roughly the slower of the two, not the sum. Two separate await lines would run sequentially instead. A single gather is what makes it parallel. Second, scoped context. The classifier gets exactly one key description. The supplier agent gets exactly one key component IDs. We never pass the full defect report to either. That keeps each sub-agent's context tight and stops it from drifting into another's job. A boundary enforced by what we hand it, not by hoping it behaves. Third, written exceptions equals true, which we will come back to. Also, the failure policy and the two branches are deliberately different. A classifier failure is fatal without a defect type. The rest of the pipeline has nothing to reason about. A supplier failure is survivable. Root cost can still proceed without sourcing data. Here's where return exceptions equal true payoff. With that flag, an exception from one branch comes back as a value in the results list, instead of canceling its sibling. If the supplier call blows up, the classifier still completes. Leave the flag off, and the first failure cancels the other task. This whole partial failure branch never runs. The classifier branch, and exception means we reraise fatal. Otherwise, expect validates a real defect classification. The supplier branch is the graceful one. On failure, we append a marker to partial failures and set supplier findings to none. The none and the marker both flow downstream to the report agent. So the final report can flag the missing sourcing input. Two branches, two policies, one method. Select's test this now. All 10 pass. They cover our three ideas that the two calls overlap on the clock, and the run is faster than running them one after another. That each sub agent receives only its one scoped field and never the defect ID or the shift. That a supplier failure records a marker and lets the pipeline keep going. Now, let me make sure we did not break the previous exercise. All 22 passed, the 10 new parallel tests plus the 12 from exercise one. All green, the new work slots in cleanly. Let's review what we have built so far. Spawn independent holds all three concerns in one place. Parallel awaiting through a single gather per sub agent-scoped payloads and a failure policy that reraises the fatal case and downgrades the survivable one. That's the shape of safe pano, and keeping it in one method means every future change to parallelism or scoping lands in one spot. Next, we make the handoffs stricter, validating each payload against its schema before it crosses the boundary.

</details>

### Step-by-Step Solution

#### Coordinator.run: orchestrate the four-subagent pipeline

`Coordinator.run` is now a real pipeline. It tracks `partial_failures` in a list, spawns the classifier and supplier in parallel, hands their outputs to the root cause helper, hands that hypothesis to the report helper, and assembles a populated `CorrectiveActionReport`.

```python
async def run(self, report: DefectReport) -> CorrectiveActionReport:
    partial_failures: list[str] = []

    classification, supplier_findings = await self._spawn_independent(report, partial_failures)
    hypothesis = await self._invoke_root_cause(classification, supplier_findings)
    subagent_report = await self._invoke_report(
        report.defect_id, hypothesis, partial_failures
    )

    return CorrectiveActionReport(
        defect_id=report.defect_id,
        corrective_actions=list(subagent_report.corrective_actions),
        coverage_gap=subagent_report.coverage_gap,
        refinement_rounds=0,
        partial_failures=partial_failures,
    )
```

`refinement_rounds=0` is a stub for now; Exercise 4 makes it dynamic.

#### _spawn_independent: parallel with scoped payloads and partial failure

The interesting code lives here. Three patterns combine:

```python
async def _spawn_independent(
    self, report: DefectReport, partial_failures: list[str]
) -> tuple[DefectClassification, SupplierFindings | None]:
    results = await asyncio.gather(
        self._runner.run(DEFECT_CLASSIFIER, {"description": report.description}),
        self._runner.run(SUPPLIER_DATA, {"component_ids": list(report.component_ids)}),
        return_exceptions=True,
    )
    classifier_result, supplier_result = results

    if isinstance(classifier_result, BaseException):
        raise classifier_result
    classification = _expect(classifier_result, DefectClassification)

    supplier_findings: SupplierFindings | None
    if isinstance(supplier_result, BaseException):
        partial_failures.append(
            f"supplier_data: {type(supplier_result).__name__}: {supplier_result}"
        )
        supplier_findings = None
    else:
        supplier_findings = _expect(supplier_result, SupplierFindings)

    return classification, supplier_findings
```

The three patterns are:

1. **Parallel via single `gather`.** Both runner calls are inside one `asyncio.gather`, so the event loop awaits them together. The wall-clock cost is roughly `max(t_classifier, t_supplier)`, not the sum.
2. **Scoped payloads.** The classifier dict has exactly one key, and so does the supplier dict. The full `DefectReport` is never passed wholesale. That keeps each subagent's context window tight and prevents one subagent from drifting into another's scope.
3. **`return_exceptions=True` plus per-branch policy.** With this flag, an exception from one branch becomes a value in the results list instead of canceling the sibling. The classifier-failure branch re-raises (fatal), and the supplier-failure branch downgrades to `None` and records a marker (graceful). The marker is later forwarded to the report agent through `_invoke_report`, so the supervisor's report can mention the missing input.

### Solution Code

Compare your work to the full solution in `Build a Hub-and-Spoke Multi-Agent System/02-parallel-spawn/solution/`.

### How the Solution Demonstrates Spawning Parallel Subagents with Per-Subagent Scoped Context

The `_spawn_independent` method holds all three concerns in one place: parallel awaiting, per-subagent scoped payloads, and partial-failure handling. The tests prove each concern independently. `test_classifier_and_supplier_overlap_in_time` proves parallelism via wall-clock overlap; `test_classifier_receives_only_description` proves scoping via payload inspection; `test_supplier_failure_records_marker_and_pipeline_continues` proves graceful degradation via simulated failure. Together they're the answer to "what does it mean for two subagents to run in parallel with scoped context?" written as executable tests.

### Common Mistakes to Avoid (Optional)

- **Sequential `await` masquerading as parallel.** Two `await self._runner.run(...)` statements back-to-back are sequential. The only thing that runs them in parallel is a single `asyncio.gather` (or equivalent) wrapping both coroutines.
- **Passing the full `DefectReport` to each subagent "to be safe".** Doing this leaks scope and makes later reasoning about partial failure harder. The defect classifier should fail the same way whether or not the supplier is alive, and that's only true if it doesn't see the components in the first place.
- **Forgetting `return_exceptions=True`.** Without it, the first failing branch cancels the sibling task and the partial-failure code path never runs.

---

## 8. Pydantic-Validated Handoffs Between Agents

This demo shows how to use Pydantic at two complementary points in a multi-agent pipeline: once on the way INTO a subagent, to validate the structure of the payload before it crosses the boundary, and once on the way OUT, via a model validator that enforces semantic rules the schema alone can't express.

### Key takeaways

- Subagent boundaries are typed payloads, not free text. Validate structure on the way in with `Schema.model_validate(payload)`; this raises `pydantic.ValidationError` on the boundary instead of letting bad data propagate.
- A `model_validator(mode="after")` enforces semantic rules the schema alone can't express. For example: every cited evidence string must reference a known input field. The validator runs after field-level validation, sees the constructed model via `self`, and raises if a rule is violated.
- `model_validator(mode="after")` methods MUST return `self`. If you forget, the validator runs but the model isn't returned and downstream code sees subtle wrongness.
- When the model accepts ANY string the LLM might emit as a citation, use a permissive substring-match allowlist rather than strict equality. The model returns evidence like `"defect_type=SOLDER-BRIDGE"`, not `"defect_type"`.

### A representative snippet

```python
from pydantic import BaseModel, Field, model_validator

_ALLOWED_REFERENCES = frozenset({"page_url", "page_title", "links"})

class Summary(BaseModel):
    text: str
    cited_references: list[str] = Field(min_length=1)

    @model_validator(mode="after")
    def _citations_must_reference_known_fields(self) -> "Summary":
        for ref in self.cited_references:
            if not any(field in ref for field in _ALLOWED_REFERENCES):
                raise ValueError(f"citation '{ref}' references no known input field")
        return self  # do not forget this line
```

Notice the `return self` at the end. Notice also that the check uses `field in ref` (substring) rather than `ref == field` (equality), because the model returns citations like `"links[0]=https://..."` not `"links"`.

### What to watch for in Exercise 3

You'll add the validation in two places. In `coordinator.py:build_root_cause_payload`, call `DefectClassification.model_validate(defect_classification)` and (when supplier findings is not None) `SupplierFindings.model_validate(supplier_findings)` before forwarding. In `models.py:RootCauseHypothesis`, add a `model_validator(mode="after")` that rejects cited evidence strings not referencing a known input field, and a `_ALLOWED_EVIDENCE_FIELDS` frozenset that includes top-level container names, leaf field names, and the `refinement` token (used in Exercise 4). The allowlist is permissive because the model emits qualified strings like `"defect_type=SOLDER-BRIDGE"`.

---

## 9. Exercise: Pass Structured Outputs Between Agents with Pydantic Handoff

> Picking up from Exercise 2: the coordinator now spawns the classifier and supplier in parallel and threads their outputs through to the report agent. But `build_root_cause_payload` just forwards dicts without validating them, and `RootCauseHypothesis` accepts any cited evidence string. In this exercise you tighten the boundaries so structurally bad payloads fail loudly and semantically bad evidence gets rejected.

### What You're Learning Here

Subagent boundaries are typed payloads, not free text. Pydantic does two complementary jobs at those boundaries. On the way IN, `Schema.model_validate(payload)` validates structure and raises `pydantic.ValidationError` if a field is missing or wrong. On the way OUT, a `model_validator(mode="after")` enforces semantic rules that can't be expressed at the field level. For BrightCircuit, the structure check goes on `build_root_cause_payload` (both inputs must conform to their schemas before the call), and the semantic check goes on `RootCauseHypothesis` (every cited evidence string must reference a known input field). Your anchor example: a learner who omits the field check ships a coordinator that silently swallows malformed supplier data; a learner who omits the model validator ships a coordinator whose root cause agent invents fields out of thin air.

A subtle point on the allowlist: the model returns evidence like `"defect_type=SOLDER-BRIDGE"` and `"component_records[0].supplier=Maple Components"`, not bare field names. The allowlist check is a substring match, not an equality match, because the model's responses include qualifiers and array indices that strict equality would reject.

You just saw the pattern in isolation in the preceding demo. Here you'll apply it to the project: add the `model_validate` calls to `build_root_cause_payload` and add the `_evidence_must_reference_known_fields` validator (and its allowlist) to `RootCauseHypothesis`.

### Now Apply It to the Coordinator Handoff

Same BrightCircuit pipeline. Your task: add structural validation to `build_root_cause_payload` and a semantic model validator to `RootCauseHypothesis`.

#### What You'll Build

`_ALLOWED_EVIDENCE_FIELDS` (a frozenset of allowed citation tokens) and `_evidence_must_reference_known_fields` (a `model_validator(mode="after")` on `RootCauseHypothesis`) in `manufacturing_qc/models.py`; plus the `model_validate` calls inside `build_root_cause_payload` in `manufacturing_qc/coordinator.py`.

#### Requirements

- `build_root_cause_payload` raises `pydantic.ValidationError` if `defect_classification` doesn't validate against the `DefectClassification` schema.
- `build_root_cause_payload` raises `pydantic.ValidationError` if `supplier_findings` is not None and doesn't validate against the `SupplierFindings` schema.
- `build_root_cause_payload` accepts a None `supplier_findings` (legitimate state on supplier-subagent partial failure).
- `RootCauseHypothesis` rejects any `cited_evidence` entry that contains none of the allowed tokens as a substring; the error message must include the substring `"does not reference"`.
- The allowlist includes the top-level container names (`"defect_classification"`, `"supplier_findings"`), the `DefectClassification` leaf fields, the `SupplierFindings` leaf fields, the nested `ComponentRecord` leaf fields, and the `"refinement"` token (used by Exercise 4).
- The model validator returns `self`.

#### How This Exercises Passing Structured Pydantic Outputs Between Agents with Validated Handoff

The `build_root_cause_payload` validation IS the inbound boundary check; the `RootCauseHypothesis` model validator IS the outbound semantic check. Both run before any subagent output reaches downstream code, so when a check fails you know exactly which boundary failed and what was wrong with the data.

#### Resources

- Starter code: `Build a Hub-and-Spoke Multi-Agent System/03-structured-handoff/starter/`
- Pydantic v2 `model_validator` documentation.

#### Task checklist

*Tighten the structured handoff in two files: the model validator in models.py, then the structural checks in coordinator.py.*

- [ ] Open `manufacturing_qc/models.py`. Find the `_ALLOWED_EVIDENCE_FIELDS` placeholder above `RootCauseHypothesis` and populate the `frozenset` with all the tokens listed in the TODO comment.
- [ ] In the same file, add the `_evidence_must_reference_known_fields` method to `RootCauseHypothesis` using `@model_validator(mode="after")`. Iterate over `self.ranked_causes` and the entries in each `cause.cited_evidence`. If a string contains none of the allowed tokens as a substring, raise `ValueError(f"ranked_causes[{i}].cited_evidence entry '{evidence}' does not reference any known DefectClassification or SupplierFindings field")`. Return `self` at the end.
- [ ] Open `manufacturing_qc/coordinator.py:build_root_cause_payload`. Add `DefectClassification.model_validate(defect_classification)` at the top. Add `SupplierFindings.model_validate(supplier_findings)` inside the `if supplier_findings is not None:` branch.
- [ ] Run `pytest tests/test_structured_handoff.py -x` and confirm all 11 tests pass.
- [ ] Run `pytest tests/ -x` to confirm Exercises 1-2 tests still pass.

> ✅ **When complete:** 33 tests pass. The coordinator now validates structure on the way in and semantic rules on the way out. Next: bounded refinement.

#### Verify

```bash
.venv/bin/pytest tests/test_structured_handoff.py -x
.venv/bin/pytest tests/ -x
```

33 tests total (12 + 10 + 11) should pass.

#### Troubleshooting

- **`test_root_cause_rejects_evidence_that_does_not_reference_input_fields` fails:** either you forgot to return `self` from the model validator, or your check uses equality instead of substring. The validator must check whether ANY allowed token appears as a substring inside the evidence string.
- **`test_root_cause_accepts_evidence_that_references_classification_fields` fails on a valid string like `"defect_type=SOLDER-BRIDGE"`:** your allowlist doesn't include `"defect_type"` as a bare token, OR your check is using equality. Both produce the same false-rejection symptom.
- **`test_build_root_cause_payload_rejects_malformed_classification` doesn't see a `ValidationError`:** your `build_root_cause_payload` is still the passthrough version. Add `DefectClassification.model_validate(defect_classification)` as the first statement.

#### Stretch Challenges (Optional)

- Replace the substring-based `_evidence_must_reference_known_fields` validator with a structured citation type (e.g., a `Citation` dataclass with `field_path: str` and `value: str`) and adjust `Cause.cited_evidence` to be `list[Citation]`. Discuss what changes in the root cause subagent's prompt to make this work in live runs.
- Add a `model_validator(mode="after")` on `SubagentReport` that requires every `corrective_actions` entry to start with an imperative verb.

---

## 10. Solution: Pass Structured Outputs Between Agents with Pydantic Handoff

> 🎬 **Video 1** — no transcript was available in the export (the video page had no transcript button). Watch it in the classroom.

### Step-by-Step Solution

#### 1. `_ALLOWED_EVIDENCE_FIELDS` (models.py)

The allowlist is intentionally broad. It includes the two top-level container names, the leaf fields from `DefectClassification`, the leaf fields from `SupplierFindings`, the leaf fields from the nested `ComponentRecord`, and the `"refinement"` token (which Exercise 4 will use when the coordinator re-investigates).

```python
_ALLOWED_EVIDENCE_FIELDS = frozenset(
    {
        "defect_classification",
        "supplier_findings",
        "defect_type",
        "severity",
        "description_summary",
        "component_records",
        "supplier_incident_summary",
        "component_id",
        "supplier",
        "lot_id",
        "received_at",
        "prior_incidents",
        "refinement",
    }
)
```

This shape demonstrates "permissive allowlist over strict allowlist". The model returns evidence like `"defect_type=SOLDER-BRIDGE"` and `"component_records[0].supplier=Maple Components"`. A strict equality check would reject every one of those. Substring matching against the bare token list is the contract that survives live runs.

#### 2. `_evidence_must_reference_known_fields` (models.py)

```python
class RootCauseHypothesis(BaseModel):
    model_config = ConfigDict(frozen=True)

    ranked_causes: list[Cause] = Field(min_length=1)

    @model_validator(mode="after")
    def _evidence_must_reference_known_fields(self) -> "RootCauseHypothesis":
        for i, cause in enumerate(self.ranked_causes):
            for evidence in cause.cited_evidence:
                if not any(field in evidence for field in _ALLOWED_EVIDENCE_FIELDS):
                    raise ValueError(
                        f"ranked_causes[{i}].cited_evidence entry "
                        f"'{evidence}' does not reference any known "
                        f"DefectClassification or SupplierFindings field"
                    )
        return self
```

The validator runs once after field-level validation, sees the constructed model via `self`, and iterates. Each evidence string must contain at least one allowed token as a substring. The error message includes the index `i` so a failing live run points directly at the offending cause.

The trailing `return self` is required. Without it, Pydantic's `mode="after"` validator silently does the wrong thing.

#### 3. `build_root_cause_payload` (coordinator.py)

```python
def build_root_cause_payload(
    defect_classification: Mapping[str, object],
    supplier_findings: Mapping[str, object] | None,
) -> dict[str, object]:
    DefectClassification.model_validate(defect_classification)
    if supplier_findings is not None:
        SupplierFindings.model_validate(supplier_findings)
    return {
        "defect_classification": dict(defect_classification),
        "supplier_findings": (
            dict(supplier_findings) if supplier_findings is not None else None
        ),
    }
```

Two lines added. Now if the classifier subagent ever returns a malformed dict (wrong severity value, missing field), this raises a `pydantic.ValidationError` before the root cause subagent runs, and the failure points at the actual boundary that broke instead of surfacing as a confused root cause output downstream.

### Solution Code

Compare your work to the full solution in `Build a Hub-and-Spoke Multi-Agent System/03-structured-handoff/solution/`.

### How the Solution Demonstrates Passing Structured Pydantic Outputs Between Agents with Validated Handoff

The pipeline now has two enforcement points working together: a structural check at every inbound boundary (the `model_validate` calls) and a semantic check on the most rule-rich output (the `RootCauseHypothesis` model validator). Together they're the answer to "what does it mean for two agents to hand off structured outputs?" written as machine-enforced contracts. A learner could now add a fifth subagent and follow the same shape: define a Pydantic model for its output, call `Model.model_validate(...)` at the call site, and add a `model_validator(mode="after")` if the output has cross-field rules.

### Common Mistakes to Avoid (Optional)

- **Strict equality on cited evidence.** Live models return strings like `"defect_type=SOLDER-BRIDGE"`, `"component_records[0].supplier=Maple Components"`, and even `"supplier_findings (no prior incidents)"`. Strict equality against the bare field names rejects every one of those. Use substring containment against a permissive allowlist (the test suite uses both forms to keep you honest).
- **The prompt and the validator drifting apart.** The root cause subagent's system prompt explicitly lists the allowed tokens, and the model validator checks for those same tokens. If you add a payload field later (say, a per-shift operator ID) and update the prompt without updating `_ALLOWED_EVIDENCE_FIELDS`, the live test will occasionally fail in surprising ways: the model cites the new field but the validator rejects it. The prompt and the validator are a coupled pair. Edit them together.

---

## 11. Bounded Iterative Refinement Loops

This demo shows the three ideas that make a refinement loop safe and useful: a quality signal from one agent that the coordinator trusts, a re-investigation directive that focuses the next call, and a hard cap that prevents runaway recursion.

### Key takeaways

- Refinement is "detect, re-investigate, cap". The coordinator trusts a downstream agent's quality signal (here, `coverage_gap`), builds a targeted re-investigation directive, and stops at a hard cap so no run recurses indefinitely.
- The refinement directive should be focused. "Re-investigate: <what's missing>. Prior hypothesis: <summary>" is enough; the model already has its prior context from the structured input.
- The cap must be a constructor argument with a sensible default (1 is a reasonable default). Making the cap configurable lets a learner experiment with deeper loops without changing the framework code.
- Record how many rounds actually ran in the final output (`refinement_rounds: int`). Reviewers, dashboards, and reproducibility checks all care.

### A representative snippet

```python
class Coordinator:
    def __init__(self, runner, max_rounds: int = 1):
        if max_rounds < 0:
            raise ValueError("max_rounds must be >= 0")
        self._max_rounds = max_rounds
        # ...

    async def run(self, doc):
        summary = await self._summarize(doc)
        review = await self._review(summary)

        rounds = 0
        while review.feedback is not None and rounds < self._max_rounds:
            rounds += 1
            summary = await self._summarize(doc, refinement=f"Address: {review.feedback}")
            review = await self._review(summary)

        return FinalSummary(text=summary.text, refinement_rounds=rounds)
```

Notice three things: the `while` loop has both a content condition (`feedback is not None`) and a counter condition (`rounds < self._max_rounds`); the re-investigation is a string passed into the summarizer's payload, not a special API; the final output records `refinement_rounds` so you can see at a glance whether refinement was needed.

### What to watch for in Exercise 4

For BrightCircuit, the report agent's `coverage_gap` field IS the quality signal: if it's non-null, the report agent has flagged a dimension a supervisor would need (e.g., "hypothesis ignores possible PCB warpage"). The coordinator builds `"Re-investigate: <gap>. Prior hypothesis: <summary of prior ranked_causes>"` and re-invokes the root cause subagent with the refinement string added to its payload. The cap is `max_refinements=1` by default; the test suite exercises 0, 1, and 2 to prove the cap is real.

---

## 12. Exercise: Add a Bounded Iterative Refinement Loop

> Picking up from Exercise 3: the coordinator runs parallel classifier and supplier subagents, validates inputs with Pydantic at the root cause boundary, and produces a corrective-action report. But thin root-cause hypotheses still ship without a second look. In this exercise you add the refinement loop that catches them, capped so a stubborn coverage-gap signal can't recurse forever.

### What You're Learning Here

A bounded refinement loop is three pieces working together: a trusted quality signal from one agent, a focused re-investigation directive the coordinator constructs, and a hard cap that stops the loop. For BrightCircuit, the signal is the report agent's `coverage_gap` field. When it's non-null, the report agent has flagged a dimension the supervisor would need. The coordinator builds a targeted directive (`"Re-investigate: <gap>. Prior hypothesis: <summary>"`) and re-invokes the root cause subagent with the refinement string added to its payload. The cap (`max_refinements: int = 1` by default) is a constructor argument so it's both safe by default and configurable for experimentation. Your anchor example: a coordinator that always re-investigates when the signal fires, that always stops at the cap, and that always reports how many rounds actually ran via `CorrectiveActionReport.refinement_rounds`.

You just saw the pattern in isolation in the preceding demo. Here you'll apply it to the project: extend `Coordinator.__init__` to accept the cap, extend `Coordinator.run` with the while-loop, extend `_invoke_root_cause` to accept a refinement string, and implement `_build_refinement_query`.

### Now Apply It to the Coordinator's Refinement Behavior

Same BrightCircuit pipeline. Your task: add the refinement loop, the cap, and the bookkeeping.

#### What You'll Build

A `max_refinements: int = 1` parameter on `Coordinator.__init__` (with non-negative validation), a refinement while-loop inside `Coordinator.run`, an optional `refinement` parameter on `_invoke_root_cause`, the `_build_refinement_query` function, and a `refinement_rounds` counter that lands on the returned `CorrectiveActionReport`.

#### Requirements

- `Coordinator(runner=..., max_refinements=N)` with `N < 0` raises `ValueError`.
- When the report agent's `coverage_gap` is None on the first pass, no refinement happens and `refinement_rounds=0`.
- When the report agent flags a gap, the coordinator builds a refinement query of the form `"Re-investigate: <gap>. Prior hypothesis: <summary>"` and re-invokes `_invoke_root_cause` with `refinement=<that string>`.
- The refinement loop stops at `max_refinements`. With `max_refinements=1` and an always-gapping fake, the root cause subagent is called exactly twice. With `max_refinements=2`, exactly three times. With `max_refinements=0`, exactly once.
- `_invoke_root_cause` adds the `refinement` key to its payload only when the refinement parameter is non-None.
- The live test against the real Anthropic API (`pytest tests/ -m live`) produces a `CorrectiveActionReport` whose `corrective_actions` list is non-empty and whose `coverage_gap` is None after refinement.

#### How This Exercises Implementing a Bounded Iterative Refinement Loop with Coverage-Gap Detection

The refinement while-loop IS the coverage-gap-driven refinement. The cap, the focused directive, and the `refinement_rounds` bookkeeping are the three guard rails that keep the loop safe and observable.

#### Resources

- Starter code: `Build a Hub-and-Spoke Multi-Agent System/04-refinement-loop/starter/`
- Existing `_invoke_root_cause` signature (you'll add a keyword-only `refinement: str | None = None` parameter).

#### Task checklist

*Add the cap, the refinement-aware root cause call, the directive builder, and the while-loop in that order.*

- [ ] Open `manufacturing_qc/coordinator.py:Coordinator.__init__`. Add a `max_refinements: int = 1` parameter. Reject negative values with `raise ValueError("max_refinements must be >= 0")`. Store on `self._max_refinements`.
- [ ] Extend `_invoke_root_cause` with `refinement: str | None = None`. When `refinement` is not None, add it to the payload under the key `"refinement"` before calling the runner.
- [ ] Implement `_build_refinement_query(gap, prior)` at module scope. Return `f"Re-investigate: {gap}. Prior hypothesis: {summary}"` where `summary` is the prior hypothesis's `ranked_causes` joined as `"1) <text> (<confidence>); 2) <text> (<confidence>); ..."`.
- [ ] In `Coordinator.run`, add the while-loop AFTER the first `_invoke_report` call. Track `refinement_rounds = 0` before the loop. Loop while `subagent_report.coverage_gap is not None and refinement_rounds < self._max_refinements`: increment the counter, re-invoke `_invoke_root_cause(classification, supplier_findings, refinement=_build_refinement_query(subagent_report.coverage_gap, hypothesis))`, then re-invoke `_invoke_report`.
- [ ] After the loop, return the `CorrectiveActionReport` with `refinement_rounds=<the counter you maintained>` (NOT hardcoded to 0).
- [ ] Run `pytest tests/test_refinement_loop.py -x` and confirm all 9 unit tests pass.
- [ ] Run `pytest tests/ -x` to confirm Exercises 1-3 tests still pass.
- [ ] Optionally run the live test: `export ANTHROPIC_API_KEY=...; pytest tests/ -m live`.

> ✅ **When complete:** 42 unit tests pass and the live test produces a non-empty CorrectiveActionReport. The multi-agent system is complete.

#### Verify

```bash
.venv/bin/pytest tests/test_refinement_loop.py -x
.venv/bin/pytest tests/ -x
# Optional, requires ANTHROPIC_API_KEY:
.venv/bin/pytest tests/ -m live
```

42 unit tests total (12 + 10 + 11 + 9) should pass.

#### Troubleshooting

- **`test_max_refinements_one_caps_root_cause_at_two_calls` fails with more than two root-cause calls:** your counter or your loop condition is off-by-one, or you're incrementing in the wrong place. The pattern is: increment FIRST, then call.
- **`test_refinement_rounds_one_after_gap_resolved` fails with `refinement_rounds=0`:** the `CorrectiveActionReport` you're returning is hardcoded to `refinement_rounds=0` (the Exercise 3 default). Replace that literal with the counter you maintained in the loop.
- **`test_refinement_query_passed_to_root_cause_on_gap` fails because the second root-cause call has no `"refinement"` key:** your `_invoke_root_cause` is ignoring the `refinement` parameter. Add `if refinement is not None: payload["refinement"] = refinement` AFTER building the payload, BEFORE calling the runner.

#### Stretch Challenges (Optional)

- Add a `--max-refinements` flag to the CLI in `manufacturing_qc/__main__.py` so a learner can experiment with deeper loops from the command line.
- Add an "early termination on no progress" signal: if the same coverage_gap string appears two rounds in a row, stop refinement and surface the deadlock rather than spending another call. Discuss the trade-off with the simple counter cap.
- Add a `refinement_history: list[str]` field to `CorrectiveActionReport` that records each refinement directive that fired, so a reviewer can see exactly what the coordinator pushed back on.

---

## 13. Solution: Add a Bounded Iterative Refinement Loop

<details>
<summary>🎬 Video 1 — transcript (auto-generated captions)</summary>

Now our coordinator spawns the subagents hands off typed outputs, and the report agent can flag a coverage gap when hypothesis is too thin. Here's the objective for this exercise. When the gap shows up, we let the coordinator push back, reinvestigate through the root cause sub agent and do it a bounded number of times. The system can never loop forever. That's the whole idea of a refinement loop. One agent gets to say that's not good enough without giving the system permission to never terminate. Four edits all in this one file, let's build it. Our first task and the safety rail goes in before anything else. The constructor takes a max refinements cap, defaulting to one. Most defects need zero refinement, a few need exactly one, so one is sensible default, and we reject a negative cap right here. A misconfiguration fails loudly at construction instead of silently doing nothing. That's it. A cap you can configure validated upfront, stored on self. Our second task, the root cause sub agent already knows how to read a reinvestigation directive, we just have to deliver one. Invoke root cause gets an optional refinement string. When it's present, we add it to the payload under the key refinement, and the subagents system prompt already watches for exactly that token. When it's absent, call looks exactly like the first pass call. One method serves both rounds. Notice, it's just one if. The default is none, so the first call carries no refinement field at all, and only the reinvestigation rounds add it. A third task, the helper that writes the directive. The string has to do two things. Name exactly what's missing and remind the model what it already concluded. It pushes harder instead of starting over. We take the gap text, then summarize the prior hypothesis as a numbered list, each ranked cause with its confidence. The model already holds the structured input from Round 1. This string just tells it where to dig. Let me add this. A gap like hypothesis ignores possible PCB warpage, becomes reinvestigate hypothesis ignores possible PCB warpage. Prior hypothesis one reflow under heat medium, focused and no extra context piled on. Our last task, and it's the one everything else was building toward. The first root cause and report calls already run above. Now, while the report still has a coverage gap, and we haven't hit the gap, refine, three details make this correct. Let me add this. The Detail 1, we increment first, then call with max refinements of one, that's exactly one extra root case call, two total never three. Detail 2. Both conditions have to hold to keep going, so either a clean report or hitting the gap exits the loop, and whichever it is, the final coverage gap lands on the returned report. Reader can see whether refinement actually resolved the gap or just ran out of budget. The Detail 3 refinement rounds is now the live counter, not the zero place holder from before. The work is visible in the output. Let's test the refinement clue. All ten tests have passed. This confirms the first root cause call carries no refinement field, and the second one does that the cap holds, so a max of one gives two calls. Two gives three, and zero skips refinement entirely. A negative cap is rejected at construction, and the refinement rounds counter reads zero, one or pins at the cap, exactly as the gap resolves or persists. Let's test the full sit down. All tests have passed, so the multi agent system is now complete. Let's go ahead and perform one real run against the API on Opus. Here you can see the pipeline classifies it, pulls the supplier lot, finds the root cause, and writes the plan. Look at the refinement rounds on the result. That is the system's own bookkeeping. Here it reads zero, so the first pass was clean. If the report agent had flagged a thin hypothesis, you would watch this number climb as the coordinator reinvestigated, capped so it can never run away. The tests we just ran prove that loop fires and stops exactly on Q. This run proves the whole pipeline is real.

</details>

### Step-by-Step Solution

#### 1. The cap on the constructor

```python
def __init__(self, runner: SubagentRunner, max_refinements: int = 1) -> None:
    if max_refinements < 0:
        raise ValueError("max_refinements must be >= 0")
    self._runner = runner
    self._max_refinements = max_refinements
```

`max_refinements: int = 1` is a sensible default. Most defects need zero refinement; a few need exactly one. Higher caps are available for experimentation; the constructor rejects negative values up front so misconfiguration fails loudly.

#### 2. `_invoke_root_cause` accepts a refinement directive

```python
async def _invoke_root_cause(
    self,
    classification: DefectClassification,
    supplier_findings: SupplierFindings | None,
    refinement: str | None = None,
) -> RootCauseHypothesis:
    payload = build_root_cause_payload(
        classification.model_dump(),
        supplier_findings.model_dump() if supplier_findings is not None else None,
    )
    if refinement is not None:
        payload["refinement"] = refinement
    result = await self._runner.run(ROOT_CAUSE, payload)
    return _expect(result, RootCauseHypothesis)
```

The refinement string flows into the payload under the key `"refinement"`. The root cause subagent's system prompt already mentions that token, so the model knows what to do when it's present. (Recall from Exercise 3 that `"refinement"` is in `_ALLOWED_EVIDENCE_FIELDS` so the model is permitted to cite it as evidence in its re-investigation.)

#### 3. `_build_refinement_query`

```python
def _build_refinement_query(gap: str, prior: RootCauseHypothesis) -> str:
    summary = "; ".join(
        f"{i + 1}) {c.text} ({c.confidence})" for i, c in enumerate(prior.ranked_causes)
    )
    return f"Re-investigate: {gap}. Prior hypothesis: {summary}"
```

The directive is focused: it names exactly what's missing and summarizes the prior hypothesis as a numbered list with confidence levels. The model already has the structured input from the first round; the refinement string tells it where to push harder. No extra context is sent.

#### 4. The while-loop in `Coordinator.run`

```python
async def run(self, report: DefectReport) -> CorrectiveActionReport:
    partial_failures: list[str] = []

    classification, supplier_findings = await self._spawn_independent(report, partial_failures)

    hypothesis = await self._invoke_root_cause(classification, supplier_findings)
    subagent_report = await self._invoke_report(
        report.defect_id, hypothesis, partial_failures
    )

    refinement_rounds = 0
    while (
        subagent_report.coverage_gap is not None
        and refinement_rounds < self._max_refinements
    ):
        refinement_rounds += 1
        hypothesis = await self._invoke_root_cause(
            classification,
            supplier_findings,
            refinement=_build_refinement_query(subagent_report.coverage_gap, hypothesis),
        )
        subagent_report = await self._invoke_report(
            report.defect_id, hypothesis, partial_failures
        )

    return CorrectiveActionReport(
        defect_id=report.defect_id,
        corrective_actions=list(subagent_report.corrective_actions),
        coverage_gap=subagent_report.coverage_gap,
        refinement_rounds=refinement_rounds,
        partial_failures=partial_failures,
    )
```

Three details:

- **Increment first, then call.** That ordering keeps the cap honest: with `max_refinements=1`, exactly one extra root-cause call happens (root cause runs twice total). Test `test_max_refinements_one_caps_root_cause_at_two_calls` is the lockstep proof.
- **Both termination conditions must hold to continue.** Either a clean report (`coverage_gap is None`) or hitting the cap exits the loop. The final `subagent_report.coverage_gap` lands on the returned `CorrectiveActionReport`, so a learner can see in the output whether refinement resolved the gap or hit the cap with the gap still flagged.
- **`refinement_rounds` is the actual counter, not a literal.** Replacing the `refinement_rounds=0` placeholder from Exercise 3 with the live counter is the bookkeeping that makes the loop observable in production.

#### 5. The live test

`test_end_to_end_live_against_anthropic_api` runs the full pipeline against the real Anthropic API using `D-0001.json`. It asserts the result has non-empty `corrective_actions` and `coverage_gap is None` after refinement (the report agent is given enough rope to flag a gap on the first pass and resolve it on the refinement round). The test is gated by `@pytest.mark.live` and `ANTHROPIC_API_KEY`, so it doesn't run in CI by default.

### Solution Code

Compare your work to the full solution in `Build a Hub-and-Spoke Multi-Agent System/04-refinement-loop/solution/`.

### How the Solution Demonstrates Implementing a Bounded Iterative Refinement Loop with Coverage-Gap Detection

The three pieces work together. The `coverage_gap` signal is the quality check (set by the report agent, trusted by the coordinator). The `_build_refinement_query` directive is the focused re-investigation (a string the root cause subagent reads as a re-investigation instruction). The `max_refinements` cap plus the `refinement_rounds` counter is the safety rail (the loop can't recurse indefinitely, and the bookkeeping is visible in the final output). Together they're the answer to "how do I let one agent push back on another's output without giving the system permission to never terminate?" The answer fits in five lines of `while`, one helper function, one constructor argument, and one integer field on the result.

### Common Mistakes to Avoid (Optional)

- **No cap at all.** "I'll add the cap later" is the version that goes infinite in a live run. The cap is the first thing to add, not the last.
- **Counting wrong.** If `max_refinements=1` produces three root-cause calls, you're either incrementing in the wrong place or using `<=` instead of `<`. Run the three count tests (`_zero_skips`, `_one_caps_at_two_calls`, `_two_caps_at_three_calls`) and stare at the counter until each one passes.
- **Forgetting to forward the refinement string.** A refinement loop where the second root-cause call doesn't actually carry the gap is "two calls with the same input, expecting different output." Make sure `_invoke_root_cause` adds `"refinement"` to the payload when the parameter is set, and check it in a test or with a print statement before running the live test against the real API.

---

## Exercise & Reflection Review

The four exercises build one Python package (`manufacturing_qc`) cumulatively. Test counts from the course: **12 → 22 → 33 → 42** unit tests, plus one optional live test.

### Exercise 1 — Define the Coordinator and Four Scoped Subagents (12 tests)

**Goal.** Write four `SubagentDefinition` contracts and the `SCOPE_COVERAGE` map so each of the four analysis dimensions has exactly one owner.

**Step by step, and why:**

1. **Prompt shape: goal → output contract → scope fence.** Each `system_prompt` states the goal ("your goal is to…"), includes the exact phrase `return JSON conforming to <SchemaName>`, and forbids neighbours' work. *Why:* procedural prompts ("first… then…") spend tokens on choreography and crowd out the goal; the literal contract phrase is checked by an exact-substring test; fences keep the partition clean.
2. **Minimal tools.** `DEFECT_CLASSIFIER` and `ROOT_CAUSE` → `()`; `SUPPLIER_DATA` → `("sqlite_lookup",)`; `REPORT` → `("emit_report",)`. *Why:* any tool you grant is a tool the model may decide to call; the supplier is the only agent that touches the database. `emit_report` comes from `runner.py`, not `tools.py`.
3. **Scope rules the tests enforce.** The classifier prompt must not contain "component"; the supplier prompt must not mention the defect description.
4. **Root-cause prompt lists the allowed evidence tokens.** *Why:* Exercise 3's validator checks those same tokens — the prompt and validator are a coupled pair.
5. **`SCOPE_COVERAGE`** maps `defect_classifier → defect-type`, `supplier_data → sourcing`, `root_cause → root-cause`, `report → corrective-action`. *Why:* makes the partition machine-checked (no overlaps, no orphans).

**Verify:** `.venv/bin/pytest tests/test_subagent_definitions.py -x` → 12 pass.

| Failing test | Fix |
|---|---|
| `test_each_prompt_states_output_contract` | Add the verbatim phrase with the right schema name (`DefectClassification`, `SupplierFindings`, `RootCauseHypothesis`, `SubagentReport`). |
| `test_prompts_are_not_procedural` | Remove "step 1", "first,", "then,", "next,", "after that". |
| `test_classifier_prompt_does_not_mention_components` | Delete every "component" substring from the classifier prompt. |

**Project connection:** the same "one clear role + least-privilege tools + description that tells the orchestrator when to use it" design drives the project's three `AgentDefinition` files and the rubric's least-privilege checklist item.

### Exercise 2 — Spawn Subagents in Parallel with Scoped Context (10 new, 22 total)

**Goal.** Implement `Coordinator.run` (spawn → root cause → report → assemble) and `_spawn_independent` (parallel, scoped, failure-tolerant).

**Step by step, and why:**

1. **One `asyncio.gather(...)` wrapping both runner calls.** *Why:* wall-clock ≈ the slower call, not the sum. Two back-to-back `await`s are sequential. The timing test runs two 300 ms fakes and needs < 450 ms.
2. **Scoped payloads.** Classifier gets exactly `{"description": ...}`; supplier gets exactly `{"component_ids": [...]}`. Never `report.model_dump()`. *Why:* keeps each context tight and stops scope drift; makes failure behaviour independent.
3. **`return_exceptions=True`.** *Why:* an exception becomes a value in the results list instead of cancelling the sibling task, so your partial-failure branch can run.
4. **Different failure policies.** Classifier failure → re-raise (nothing downstream can work without a defect type). Supplier failure → `supplier_findings = None` and append `"supplier_data: <ExcType>: <message>"` to `partial_failures`. *Why:* the report agent sees the marker and can note the missing input.
5. **`refinement_rounds=0`** stays a placeholder until Exercise 4.

**Verify:** `.venv/bin/pytest tests/test_parallel_spawn.py -x` (10) then `.venv/bin/pytest tests/ -x` (22).

| Symptom | Fix |
|---|---|
| Timing test fails or flakes locally | Calls aren't inside one `gather`. Don't tighten the threshold. |
| Supplier failure propagates and kills the run | Add `return_exceptions=True`. |
| `test_classifier_receives_only_description` fails | Payload has extra keys; send exactly one. |

**Project connection:** the rubric asks that "if one agent fails, the report is still generated, or a clear error is thrown" and the project instructions ask whether subagents should run in parallel. This exercise is the reasoning: independent analyses can run concurrently, and each branch needs an explicit failure policy.

### Exercise 3 — Pass Structured Outputs Between Agents with Pydantic Handoff (11 new, 33 total)

**Goal.** Validate structure on the way **in** (`build_root_cause_payload`) and semantics on the way **out** (`RootCauseHypothesis` validator).

**Step by step, and why:**

1. **`_ALLOWED_EVIDENCE_FIELDS` frozenset**: the two container names, the `DefectClassification` leaf fields, the `SupplierFindings` leaf fields, the `ComponentRecord` leaf fields, and `"refinement"`. *Why:* a permissive allowlist survives live output like `"defect_type=SOLDER-BRIDGE"` or `"component_records[0].supplier=Maple Components"`.
2. **`@model_validator(mode="after")`** iterating `ranked_causes` → `cited_evidence`; reject when no token appears as a **substring**; message must contain `"does not reference"`; **`return self`**. *Why:* equality would reject every qualified string; forgetting `return self` makes the validator silently misbehave.
3. **`DefectClassification.model_validate(...)` first; `SupplierFindings.model_validate(...)` only when not `None`.** *Why:* malformed data fails at the boundary that broke; `None` is a legitimate partial-failure state.

**Verify:** `.venv/bin/pytest tests/test_structured_handoff.py -x` (11) then `.venv/bin/pytest tests/ -x` (33).

| Symptom | Fix |
|---|---|
| Valid evidence like `"defect_type=SOLDER-BRIDGE"` rejected | Token missing from allowlist, or you used `==` instead of `in`. |
| Invalid evidence accepted | Missing `return self`, or wrong comparison. |
| Malformed classification not rejected | Add `model_validate` as the first line of `build_root_cause_payload`. |

**Project connection:** the project's equivalent is converting the `ReviewReport` Zod schema with `zodToJsonSchema` for `outputFormat`, then validating `structured_output` with Zod `safeParse` before generating reports.

### Exercise 4 — Add a Bounded Iterative Refinement Loop (9 new, 42 total)

**Goal.** Let the report agent's `coverage_gap` trigger focused re-investigation, capped by `max_refinements`.

**Step by step, and why:**

1. **Cap first:** `max_refinements: int = 1` on `__init__`; negative → `ValueError("max_refinements must be >= 0")`. *Why:* the course says the cap is the first thing to add; misconfiguration should fail at construction.
2. **`_invoke_root_cause(..., refinement=None)`** adds `payload["refinement"]` only when set. *Why:* first-pass calls look unchanged; the root-cause prompt already watches for that key.
3. **`_build_refinement_query(gap, prior)`** → `"Re-investigate: <gap>. Prior hypothesis: 1) <text> (<confidence>); 2) ..."`. *Why:* name what's missing and remind the model what it concluded, without resending extra context.
4. **The loop** after the first report: `while coverage_gap is not None and rounds < max_refinements:` → **increment first**, re-run root cause with the directive, re-run report. Return the live `refinement_rounds` and the final `coverage_gap`. *Why:* two exit conditions; output shows whether refinement fixed the gap or ran out of budget.

**Verify:** `.venv/bin/pytest tests/test_refinement_loop.py -x` (9) → `.venv/bin/pytest tests/ -x` (42) → optional `.venv/bin/pytest tests/ -m live` (needs the API key; runs `D-0001.json`).

| Symptom | Fix |
|---|---|
| `max_refinements=1` gives 3 root-cause calls | Off-by-one: increment before calling; use `<` not `<=`. |
| `refinement_rounds` always 0 | You kept the hardcoded literal; return the counter. |
| Second call lacks `"refinement"` | `_invoke_root_cause` ignores the parameter; add it after building the payload. |

**Project connection:** the project doesn't require a refinement loop, but the same "bound everything" thinking applies to `maxTurns`, `withRetry` (finite attempts), `withTimeout`, and the rate limiter.

### Reflection prompts (from the optional "Stretch Challenges")

These are optional discussion prompts; answers below are **Derived** from the lesson.

**Ex 1 — Image-defect analyzer: what `output_schema` would it need?** *Derived answer:* A new Pydantic model scoped to what can be seen in an image, for example a defect-type code from the same taxonomy, a severity, the visible location on the board, and a confidence. Its prompt would follow the same shape (goal, "return JSON conforming to ImageDefectFinding", fences such as "do not look up suppliers"), and it would need no tools. Adding it to `SCOPE_COVERAGE` would force a decision about whether it shares the `defect-type` dimension or owns a new one — the joint-coverage test would flag an orphan dimension.

**Ex 1 — Richer `SCOPE_COVERAGE` metadata vs. dict of strings: trade-off?** *Derived answer:* Recording each subagent's primary input fields and output fields documents the scoped-payload contract and lets tests check, for example, that the classifier never receives `component_ids`. The cost is more surface to keep in sync with the prompts, payload builders, and validator allowlist. The simple dict is easy to read and test but only proves "one owner per dimension," not "only the right fields flow."

**Ex 3 — Structured `Citation` type instead of substring matching: what changes in the prompt?** *Derived answer:* The prompt would have to ask for each piece of evidence as a field path plus a value (instead of free text such as `defect_type=SOLDER-BRIDGE`), and list the valid field paths. Validation becomes exact (check `field_path` against known paths) and stricter, but the model has more chances to produce output that fails the schema, so the prompt and schema still have to be edited together.

**Ex 4 — "Stop on no progress" vs. a simple counter cap: trade-off?** *Derived answer:* Detecting the same `coverage_gap` twice in a row saves calls and surfaces a deadlock explicitly, which is useful information. But it depends on the model repeating the gap string exactly, so it can miss near-duplicates. The counter cap is a guaranteed bound regardless of wording. The two work best together: keep the cap as the hard limit and add the no-progress check as an early exit.

## Answer Key

No quiz or checkpoint questions in this lesson. Each exercise's verify command and test count (12 / 22 / 33 / 42) serves as its check.
