# Module 15 — Build a Multi-Shift Quality Monitoring System with Claude Orchestration

> **Course:** AI Engineering with Claude (Udacity) › Harness Engineering with Claude and Claude Code · Lesson 15 of 16  
> **Source:** learner's HTML export of the lesson pages. No personal data was present.

**At a glance:** 13 pages · 5 video transcript(s) · 4 exercise(s) · 4 checkpoint question(s) — **official** answers · 4 reflection prompt(s) — **derived** answers

## Contents

*Screen times aren't included in the export, so pages are listed in course order.*

1. [Introduction to Multi-Shift Quality Monitoring with Layer 3 Claude Orchestration](#1-introduction-to-multi-shift-quality-monitoring-with-layer-3-claude-orchestration)
2. [Tiered State for Ephemeral Sessions](#2-tiered-state-for-ephemeral-sessions)
3. [Exercise: Tiered State Foundation](#3-exercise-tiered-state-foundation)
4. [Solution: Tiered State Foundation](#4-solution-tiered-state-foundation)
5. [Push Work Down the Stack](#5-push-work-down-the-stack)
6. [Exercise: Push-Work-Down Invocation Pipeline](#6-exercise-push-work-down-invocation-pipeline)
7. [Solution: Push-Work-Down Invocation Pipeline](#7-solution-push-work-down-invocation-pipeline)
8. [Crash Recovery and Resume Decisions](#8-crash-recovery-and-resume-decisions)
9. [Exercise: Crash Recovery with an Incremental Manifest](#9-exercise-crash-recovery-with-an-incremental-manifest)
10. [Solution: Crash Recovery with an Incremental Manifest](#10-solution-crash-recovery-with-an-incremental-manifest)
11. [Forking State for Hypothesis Exploration](#11-forking-state-for-hypothesis-exploration)
12. [Exercise: Fork State for Hypothesis Exploration](#12-exercise-fork-state-for-hypothesis-exploration)
13. [Solution: Fork State for Hypothesis Exploration](#13-solution-fork-state-for-hypothesis-exploration)
14. [Exercise & Reflection Review](#exercise--reflection-review)
15. [Answer Key](#answer-key)

---

## 1. Introduction to Multi-Shift Quality Monitoring with Layer 3 Claude Orchestration

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

Hi. Imagine you're wiring Cloud into a long-running operational loop. A plant runs around the clock, or a fraud batch runs every hour, or a digest goes out every morning. The tricky part is every Cloud session is short-lived, but the work isn't. You can't replay the whole history each time and stay in budget.

You can't trust the model to just remember the things between the runs. In this project, we build an orchestration that wakes up on a schedule, looks at only what changed since last time, and survives a crash without losing its work. Let me show you a single shift running. Here's one 18-hour shift. I'll run it against a recorded Cloud response, so it's fast and repeatable, and that's the whole shift, two log lines and a summary.

It pulled only the defects nearer than the cutoff out of a SQL warm tier, made one Cloud call, and finished it under a second. Now let me open the state. It just wrote. Here's one of the things I really want you to notice. This entire hot state is under 5 kilobytes.

It isn't the full history. It's just what the next shift reads. A short summary, a few active alerts, and the threshold statuses, two of which are in alarm, and it's written atomically. If the process crashed mid-right, this file would never end up half-written. This has also appended one line to a shift-wide scratch pad.

Let me open this. The findings survive from one session to the next, even though the session itself is gone, and you'll build this across four exercises: the tiered state, the invocation pipeline, crash recovery with a manifest, and a fork workflow for chasing competing hypotheses. The whole thing is covered by 33 tests. By the end, this orchestration is going to be yours, ready to drop onto any shift-shaped workload your team runs. Let's get started.

</details>

### Why This Matters at Work

If you wire Claude into a long-lived operational loop, you'll keep
hitting the same wall: every session is ephemeral, but the business
problem isn't. A 24/7 plant produces defects all day. A fraud-batch
pipeline runs every hour. A customer-success digest goes out at 6 a.m.
You can't show the model the full history every time and stay within
budget, and you can't trust the model to "remember" anything between
calls.

This project is the template you reach for when you need a Claude
orchestration that wakes up on a schedule, looks at only what changed
since last time, and survives a mid-run crash without losing the work
it had already done. By the end you'll own a working Layer 3
orchestration you can transplant to any shift-shaped workload your team
runs.

> **Heads up — this is a hands-on, code-first project, and the most
> code-heavy in the course.** It's a real step up from the concept
> lessons: you'll read and write Python built on Pydantic models and
> SQLite, with atomic writes and crash recovery, each step verified by a
> `pytest` suite. Every step ships a `starter/` with `TODO` blocks and a
> `solution/` to check against, and the tests run offline. Plenty of
> terms here may be new — go a step at a time and lean on the comments in
> the starter files.

### See the Finished Project in Action

The short video above shows the finished orchestration running an 8-hour
shift end-to-end against a recorded Claude response, so you can see the
inputs, the single Claude call, and the printed shift summary before you
start building.

### What You'll Build

A four-file orchestration package (`shift_monitor`) that runs one Claude
session every 8 hours against a manufacturing defect stream. Each
session reads a kilobyte-sized hot state plus a SQL-filtered slice of
new defects, makes exactly one Claude call, writes the updated hot state
atomically, and appends a one-line entry to a shift-wide scratchpad. The
same package exposes a fork-and-scratchpad workflow so a quality
investigator can chase competing hypotheses about a defect cluster from
the same baseline state, with no chance of cross-contamination.

### What You'll Learn to Do

By the end of this project module, you'll be able to:

- Design a tiered hot/warm/cold state layout for ephemeral Claude
  sessions, with atomic disk writes for the hot tier and an indexed SQL
  warm tier.
- Push filtering, counting, and dedup work into Python and SQL so the
  model is left with only judgment, and shape each invocation (thin,
  rich, or resumed) to match the task.
- Implement crash recovery via an incremental fsync'd manifest, and
  decide between resuming a session and starting fresh with an injected
  summary based on staleness.
- Use `fork_session`-style state-file isolation to explore competing
  hypotheses from a shared baseline, and persist findings across context
  boundaries via per-fork scratchpads with a non-destructive merge.

### How the Project Unfolds

Each exercise picks up where the previous one left off. By the end of
Exercise 4, you have the full working project.

| # | Exercise | Sub-component you add |
|---|---|---|
| 1 | Tiered State Foundation | Hot state (`HotState` + atomic write), warm SQLite tier (`WarmStore` with an indexed `defects_since` query), cold monthly Markdown rollup |
| 2 | Push-Work-Down Invocation Pipeline | Three invocation shapes (`thin` / `rich` / `resumed`) and the `run_shift` loop: one Claude call, atomic state write, one scratchpad entry |
| 3 | Crash Recovery with an Incremental Manifest | `Manifest.append_step` (binary append + fsync), `Manifest.load`, and the `recovery.decide` resume-vs-fresh rule |
| 4 | Fork State for Hypothesis Exploration | `fork.fork_for_hypothesis` (state-file copy into a namespaced dir) and `fork.merge_findings` (non-destructive scratchpad merge) |

### What You'll Have at the End

- A `shift_monitor` Python package that runs one Claude shift end-to-end
  via `shift-monitor run-shift --shift <ID>`, with the full project's 33
  tests passing.
- A `data/hot_state.json` artifact that stays under 5 KB and is updated
  atomically.
- A pattern you can lift into other Layer 3 orchestrations: tiered
  state, SQL pre-filter, single-shot invocation shapes, fsync'd
  manifest, fork-for-hypothesis.

### Resources

- Exercise 1 starter: `01-tiered-state/starter/`
- PRD and acceptance criteria for every exercise: `spec/PRD.md`
- Claude SDK reference (used by `client.AnthropicClaudeClient`): https://platform.claude.com/

> 🖼️ **Figure:** Module 4, Project 4: Build a Multi-Shift Quality Monitoring System with Layer 3 Claude Orchestration

## 2. Tiered State for Ephemeral Sessions

Let's watch how a single Claude session keeps a "memory" of prior shifts
without ever growing the prompt. A tiny hot state file gets read on every
call, a SQLite warm tier is queried for recent items only, and a
cold-tier Markdown rollup sits unread until someone actually needs it. By
the end, you'll know which tier to reach for when, and why each one has
the storage shape it has.

### Key Steps

1. **Hot tier is for every-call data.** It's a single JSON file (`data/hot_state.json`) under 5 KB. Each shift reads it whole. The fields are typed by a Pydantic model so a malformed file fails loudly, not silently.
2. **Atomic writes mean two-phase, not one.** Write the new bytes into a tempfile in the *same* directory, `fsync` the file descriptor, then `os.replace` the tempfile over the target. The rename is the atomic step. `os.rename` would work on Linux and macOS, but `os.replace` is the cross-platform call that also overwrites an existing destination on Windows.
3. **Warm tier is for filtered queries.** SQLite with a `defects` table plus a `(shift, ts)` index. The query you care about is `SELECT * FROM defects WHERE ts > ? ORDER BY ts DESC LIMIT ?`. `EXPLAIN QUERY PLAN` confirms the index is used.
4. **Cold tier is for occasional rollups.** Monthly Markdown summaries written from SQL counts. Nothing reads them on the hot path; they exist for the rare lookback.
5. **The size budget on hot state is doing work.** A 5_120-byte ceiling forces you to filter at the warm tier instead of letting hot state grow into a history dump.

### Why It Works

The reason this pattern survives a long-running orchestration is that each tier matches its access shape. Hot is small and read every call, so it lives in memory-sized JSON. Warm is queried with a filter, so it lives in indexed SQL. Cold is read once in a blue moon, so it lives as plain Markdown a human can scan. The model never sees the warm or cold tiers directly. It only ever sees hot state plus whatever the warm tier filtered down to.

The atomic-write step is what makes the hot tier safe to share between shifts. A crash one nanosecond after `os.replace` leaves you with either the old hot state or the new one, never a half-written file. That's the property you want when the next shift might wake up at any moment.

### Reference code

The demo uses these three files from the reference repo:

```python
# shift_monitor/state.py
class HotState(BaseModel):
    model_config = ConfigDict(frozen=True)
    recent_defect_hashes: list[str] = Field(max_length=MAX_RECENT_HASHES)
    current_shift_summary: str
    active_alerts: list[str]
    threshold_statuses: dict[str, str]

    def write_atomic(self, path: Path) -> None:
        path.parent.mkdir(parents=True, exist_ok=True)
        payload = self.to_json_bytes()
        if len(payload) > HOT_STATE_BYTE_BUDGET:
            raise ValueError(f"hot state {len(payload)} bytes exceeds {HOT_STATE_BYTE_BUDGET}-byte budget")
        with tempfile.NamedTemporaryFile(mode="wb", dir=path.parent, delete=False,
                                          prefix=".hot_state.", suffix=".tmp") as tmp:
            tmp.write(payload)
            tmp.flush()
            os.fsync(tmp.fileno())
            tmp_path = Path(tmp.name)
        os.replace(tmp_path, path)
```

The full warm-tier and cold-tier code lives in `01-tiered-state/solution/shift_monitor/warm.py` and `cold.py`.

### Related Resources

- [Pydantic v2 field constraints reference](https://docs.pydantic.dev/latest/concepts/fields/). Use this when you decide what types and constraints to put on `HotState`'s fields.
- [SQLite `EXPLAIN QUERY PLAN` docs](https://www.sqlite.org/eqp.html). Read this before you write the index check in `warm.explain_defects_since`.

> 💭 **Reflection R1:** You've just watched the three tiers laid out side by side. Imagine the plant asks you to add one new piece of information to the orchestration: a running count of high-severity defects for the current calendar month, which a manager glances at maybe once a week.
> 
> Which tier would you store it in — hot, warm, or cold — and what is it about that piece of data's access pattern that drives your answer?
>
> *Derived answer: see "Exercise & Reflection Review" below (R1).*

## 3. Exercise: Tiered State Foundation

> Picking up from the bootstrap scaffold: you have the package skeleton, the fixtures, the Pydantic and SQLite imports wired up, and a test suite waiting. This exercise gets the three storage tiers in place so every shift session can stay small.

### What You're Learning Here

Every Claude session is a fresh process with no memory of prior calls, so continuity has to live on disk. But the disk layout you pick is what decides whether the model gets useful context or drowns in history. *Match each tier to its access pattern.* 

* Kilobyte-sized hot state read on every call, 
* an indexed warm tier queried by filter, 
* occasional cold rollups read by humans.

The hot tier also has to be durable. A crashed write must leave you with the old file or the new one, never half of each. That's the job of an atomic write: write to a tempfile, fsync, then `os.replace` (not `os.rename`) into place.

The preceding **Demo Tiered State for Ephemeral Sessions** page walks through the mechanics in isolation; come back to that if you want to see the three tiers laid out side by side before you build them.

### Now Apply It to the `shift_monitor` Storage Layer

Northridge Plant 3 runs three shifts a day, all year. A sub-agent already writes per-shift defect reports into a SQLite warm tier; your job is to give the orchestration the three storage tiers it needs so every 8-hour Claude session can read a small hot state plus a SQL-filtered slice of new defects, instead of the full defect history.

#### What You'll Build

* The three storage modules of the `shift_monitor` package: `state.py` 
* (the `HotState` Pydantic model with atomic write), 
* `warm.py` (the `WarmStore` SQLite wrapper with an indexed `defects_since` query), 
* and `cold.py` (the monthly Markdown rollup). 
* When you're done, the 9 `test_us01_*` tests should pass.

#### Requirements

* `HotState` is a Pydantic model with exactly four fields: `recent_defect_hashes: list[str]` (capped at 20 items), `current_shift_summary: str`, `active_alerts: list[str]`, `threshold_statuses: dict[str, str]`.
* `HotState.to_json_bytes()` returns UTF-8 JSON bytes for the fixture under 5_120 bytes; `HotState.from_json_bytes()` round-trips.
* `HotState.write_atomic(path)` writes durably: tempfile in the same directory → `fsync` → `os.replace`. It raises `ValueError` if the serialized payload exceeds `HOT_STATE_BYTE_BUDGET`.
* `WarmStore.initialize()` creates the `defects` table with columns `(id TEXT PK, ts TEXT, shift TEXT, component TEXT, severity TEXT, description TEXT)` and a named index `idx_defects_shift_ts` on `(shift, ts)`.
* `WarmStore.defects_since(ts, limit=50)` runs `SELECT ... WHERE ts > ? ORDER BY ts DESC LIMIT ?` and returns dict rows. No Python-side filtering.
* `WarmStore.explain_defects_since(...)` returns the `EXPLAIN QUERY PLAN` row tuples for that same query, so a test can scan the `detail` column for the index name.
* `ColdStore.write_monthly_summary(year, month)` writes `cold_dir/<YYYY-MM>.md` with a `# YYYY-MM` heading, a `Total defects: N` line, and a `## Top components` section listing the top three components for that month. An empty month still produces a valid file with `Total defects: 0`.

#### How This Exercises Tiered State Design

Each requirement above pins one storage decision: the field shape of hot state, the byte budget that forces filtering, the index that makes the warm query cheap, the atomic-write contract that keeps state safe across crashes, and the cold-tier format that stays human-readable. Together they are the data layer's part of the LO.

#### Resources

* Starter code: `01-tiered-state/starter/`
* Sub-agent-generated defect fixture: `fixtures/defects.json` (40 rows, used by tests)
* <a href="https://docs.pydantic.dev/latest/concepts/fields/" target="_blank">Pydantic v2 fields reference</a>
* <a href="https://www.sqlite.org/eqp.html" target="_blank">SQLite `EXPLAIN QUERY PLAN` docs</a>

> 🖥️ *Workspace opens at* `/workspace/Build a Multi-Shift Quality Monitoring System with Claude Orchestration/01-tiered-state`

**Task checklist** — Work through these tasks in order. Each one lands on the LO's storage decisions.

- [ ] In `shift_monitor/state.py`, declare the four `HotState` fields with the right types and constraints, then fill in `to_json_bytes`, `from_json_bytes`, `from_path`, and `write_atomic`.
- [ ] In `shift_monitor/warm.py`, fill in `SCHEMA_SQL` (table + the named `(shift, ts)` index), then `initialize`, `insert_many`, `defects_since`, `explain_defects_since`, `top_components_for_month`, and `count_for_month`.
- [ ] In `shift_monitor/cold.py`, fill in `ColdStore.write_monthly_summary` so it emits the right Markdown for both populated and empty months.

*On completion:* All three modules in place. Run the verify command to confirm 9 tests pass.

## 4. Solution: Tiered State Foundation

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

In this video, we are laying the foundation for an orchestration that wakes up every shift and has to remember things between runs. The trick is to use the three tiers of state: a tiny Hot-state that fits in every prompt, a warm SQL tier, we can filter quickly and a cold tier of monthly summaries for the archive. We'll build them in that order, starting with the Hot-state in state.py. The Hot-state is a small-typed model. Its whole job is to fit inside every prompt.

A later shift can trust what the last one wrote. Let me fill in the fields and the round trip on detail that bytes people. The cap, on that hash list, is the max_length. In older pedantic, it was Max items, and that name is now silently ignored, so the cap just wouldn't fire. The rest is a clean round trip, two and to_json_bytes.

Now the important method, which is write_atomic. This is what makes the Hot-state survive a crash. Let me add this. First, there is a budget check. If the state is over about five kilobytes, we raise, instead of quietly writing something too big.

That budget is what forces us to prefilter in SQL instead of dumping everything into the prompt. Then we have the write itself. Write to attempt file in the same folder, flush it and force the OS buffers, the bytes really reach the disc, and then os.replace swaps it in in one atomic step. A crash leaves either the old file or the new one, never a half written mess. Notice we use os.replace here and not os.rename.

This is on purpose. On Windows, a plane rename refuses to run when the target file already exists, which is exactly our situation here. Os.replace does the swap cleanly on every platform. Now, let's open the worm tier, warm.py. Here we have a SQL lite table of defects.

First, the schema, let me add it. Notice here, we give the index a name. The name matters because a test, actually, checks that the query planner uses it. Now, let me fill in the methods that uses this table. The one that we really need to pay attention to is the defects since.

Pulls only the defects newer than a timestamp, newest first, right there in SQL. There's no loading the whole table in Python and filtering it there. That SQL filter is what keeps the next exercises prompt cheap. Then we have the last tier, which is the cold one. I'll open cold.py, and this just writes a plain markdown summary for a whole month from warm tier.

Let me add this. This one pulls the month's total and the top components, and it also writes the redouble file, and even an empty month still gets a valid file with total defects equal to zero, instead of that being skipped. This is everything with the code, so let's check this now. The starter code has already shipped the tests for this tier, and they all run offline. Here I run them.

All nine checks have come out green. This confirms the Hot-state caps its hash list and writes under the budget. The warm tier really uses its index and the cold summary renders for both an empty month and a busy one. Let's step back and review what we've done in this video. We pick the right shape for each axis.

A tiny hot file, read on every call and indexed table, we filter in SQL and a redouble roll up for the archive, and the hot tier is durable. Every later shift can just trust it. Next, we'll wire these tiers into the invocation pipeline where one shift makes exactly one cold call.

</details>

### Step-by-Step Solution

The hot state's job is to fit inside every prompt. That's why `HotState` is a Pydantic v2 model with a frozen `model_config` and explicit field types: a malformed file fails at parse time, and the typed shape is what lets every shift trust the prior shift's output. The `max_length=MAX_RECENT_HASHES` on `recent_defect_hashes` is the v2 spelling of the cap. The v1 keyword `max_items` was renamed and is ignored, which is why some references-online versions silently accept a 30-item list.

```python
class HotState(BaseModel):
    model_config = ConfigDict(frozen=True)
    recent_defect_hashes: list[str] = Field(max_length=MAX_RECENT_HASHES)
    current_shift_summary: str
    active_alerts: list[str]
    threshold_statuses: dict[str, str]
```

`write_atomic` is the durability lever. It writes to a `NamedTemporaryFile` in the *same* directory as the target (so the rename is on one filesystem, not across two), then `tmp.flush()` + `os.fsync(tmp.fileno())` pushes the bytes through the kernel buffer to disk, then `os.replace(tmp_path, path)` swaps the new file in atomically. A crash one nanosecond after `os.replace` leaves you with the new file fully on disk; a crash one nanosecond before it leaves you with the old file untouched.

```python
def write_atomic(self, path: Path) -> None:
    path.parent.mkdir(parents=True, exist_ok=True)
    payload = self.to_json_bytes()
    if len(payload) > HOT_STATE_BYTE_BUDGET:
        raise ValueError(f"hot state {len(payload)} bytes exceeds {HOT_STATE_BYTE_BUDGET}-byte budget")
    with tempfile.NamedTemporaryFile(mode="wb", dir=path.parent, delete=False,
                                      prefix=".hot_state.", suffix=".tmp") as tmp:
        tmp.write(payload)
        tmp.flush()
        os.fsync(tmp.fileno())
        tmp_path = Path(tmp.name)
    os.replace(tmp_path, path)
```

In `warm.py`, `SCHEMA_SQL` creates the table and a *named* index on `(shift, ts)`. The name matters because the test reads `EXPLAIN QUERY PLAN`'s output and checks the `detail` string for `idx_defects_shift_ts`. `defects_since` is a parameterised SQL filter that returns `dict` rows in newest-first order, capped by `limit`. There is no Python-side filtering, and that constraint is what makes the next exercise's pipeline cheap.

```python
def defects_since(self, since_ts: str, limit: int = 50) -> list[dict[str, Any]]:
    with self._connect() as conn:
        cur = conn.execute(
            "SELECT * FROM defects WHERE ts > ? ORDER BY ts DESC LIMIT ?",
            (since_ts, limit),
        )
        return [dict(r) for r in cur.fetchall()]
```

`cold.py` writes a Markdown rollup from two warm-tier helpers (`count_for_month`, `top_components_for_month`) and handles the empty-month case by emitting a valid file with `Total defects: 0` rather than skipping it. Cold tier reads are rare; the format is human-readable on purpose.

Compare your work to the full solution in [`01-tiered-state/solution/`](01-tiered-state/solution/).

> 🖥️ *Workspace opens at* `/workspace/Build a Multi-Shift Quality Monitoring System with Claude Orchestration/01-tiered-state`

### How the Solution Demonstrates Tiered State Design

What you proved here is that you can pick the right storage shape for each access pattern: a 5 KB hot file read on every call, an indexed SQL table queried by filter, a human-readable Markdown rollup written for occasional review. You also proved you can make the hot tier durable across crashes, which is the property that lets every subsequent exercise read prior state without checking whether it's valid. This is the same pattern you'd reach for in any Layer 3 orchestration: on-call shift digests, fraud-batch summaries, customer-success morning reports. The technology changes; the tiered shape does not.

### ✅ Checkpoint Q1 (select all that apply)

You're building the hot tier's durable write and the warm tier's indexed query for `shift_monitor`. Which of the following choices are required to make the tiered-state foundation behave correctly across crashes and across platforms?

(Select all that apply.)

- **A.** Use `os.replace` rather than `os.rename` to swap the tempfile over the target
- **B.** Cap `recent_defect_hashes` with `max_length`, not the Pydantic v1 `max_items`
- **C.** Call `fsync` on the tempfile before `os.replace`, so the bytes are on disk before the rename
- **D.** Filter the `defects` rows by timestamp in Python after `SELECT *` returns them
- **E.** Read the `EXPLAIN QUERY PLAN` result from `row[0]` to confirm the index is used

### Common Mistakes to Avoid (Optional)

- **Using `max_items` for the hash cap on Pydantic v2.** The argument was renamed to `max_length`. The old key is silently ignored, so the field accepts arbitrary list sizes and the test that should have failed quietly passes.
- **Calling `os.rename` instead of `os.replace`.** On Linux and macOS the two are interchangeable for this use case. On Windows, `os.rename` raises `FileExistsError` when the destination already exists, which is exactly the case an atomic write is designed for. `os.replace` is the cross-platform call.
- **Reading `EXPLAIN QUERY PLAN` output by column index.** Its rows are `(id, parent, notused, detail)`. The index name lives in the `detail` column, not `row[0]`. A code path that reads only the first column passes a "schema not empty" check but never confirms the planner actually used the index.
- **Loading the whole `defects` table into Python to filter by timestamp.** The whole point of the warm tier is that the filter runs in SQL. The next exercise's tests will catch this, but it's worth getting right here.

## 5. Push Work Down the Stack

Let's look at why filtering, counting, and deduplication belong in code
(not in the model) and how to shape a Claude invocation so the model only
ever gets the work it actually needs to do. By the end you'll know when to
reach for a thin, rich, or resumed prompt shape.

### Key Steps

1. **The model is the most expensive call in your loop.** Filtering, counting, dedup, and time math are cheap in code and unreliable in the model. Move them to the warm tier (SQL) or to a Python helper before you build the prompt.
2. **`gather_new_defects` is a pass-through to SQL.** It does not re-filter in Python. The test for this exercise reads the function's source with AST and rejects any `if` / `filter` / comprehension that drops rows.
3. **The rich shape is for fresh shifts.** It carries hot state + new defects + a trailing instruction asking for Summary / Findings / Recommended actions / Updated hot state JSON. The hot state lives in the prompt so the model can refer to alerts and thresholds without you re-passing them.
4. **The thin shape is for one-shots.** A single user-supplied prompt, no project context. Use it when you're delegating work that doesn't need to know about the shift state.
5. **The resumed shape is for re-entry.** Prior partial findings + prior summary + new defects since the last partial step + a latest instruction. You'll wire this to the manifest in Exercise 3.
6. **One Claude call per shift.** `run_shift` invokes `client.complete()` exactly once. The test asserts this with `RecordedClaudeClient.call_count == 1`.

### Why It Works

The constraint "the model only sees what needs judgment" sounds soft, but it's enforced by tests. The "no Python filter" assertion in `gather_new_defects` keeps you honest. The 4_000-character ceiling on the rich prompt keeps the prompt small even when defect descriptions grow. The single-call rule means you can never accidentally fan a shift into ten Claude calls when the user expected one.

The three invocation shapes look like a small detail, but they protect you from a real failure mode: a single mega-prompt-builder that takes every parameter and grows tentacles. Three named shapes makes the cost of "yet another shape" visible. If you find yourself reaching for a fourth, that's a signal to stop and look at the architecture.

### Reference code

```python
# shift_monitor/pipeline.py
def gather_new_defects(warm: WarmStore, since_ts: str, limit: int = 50) -> list[dict[str, Any]]:
    return warm.defects_since(since_ts, limit=limit)  # no Python-side filtering

def build_rich_prompt(role: str, hot_state: HotState, new_defects: Sequence[Mapping[str, Any]]) -> str:
    return rich(role=role, hot_state=hot_state, new_defects=new_defects).prompt

# shift_monitor/invocation.py. Three shapes, each returns Invocation(shape, prompt)
def thin(prompt: str) -> Invocation: ...
def rich(role, hot_state, new_defects) -> Invocation: ...
def resumed(session_id, summary, latest_message, prior_steps, new_defects) -> Invocation: ...
```

The full `run_shift` body lives in [`02-invocation-pipeline/solution/shift_monitor/pipeline.py`](02-invocation-pipeline/solution/shift_monitor/pipeline.py).

### Related Resources

- [Claude API: `messages.create`](https://platform.claude.com/en/api/messages). The API call wrapped by `AnthropicClaudeClient.complete`.
- [Python `inspect.getsource`](https://docs.python.org/3/library/inspect.html#inspect.getsource). How the test scans `gather_new_defects` for Python-side filtering.

> 💭 **Reflection R2:** You just saw three invocation shapes — thin, rich, and resumed — and the rule that each one is a commitment to what that call needs to know.
> 
> Think of a Layer 3 orchestration you've worked on or could imagine (a nightly report, a triage bot, a batch summarizer). Pick one task in it and decide which of the three shapes it would use. What is it about the task that makes that shape the right one — and what would go wrong if you used one of the other two?
>
> *Derived answer: see "Exercise & Reflection Review" below (R2).*

## 6. Exercise: Push-Work-Down Invocation Pipeline

> Picking up from Exercise 1: you have a working data layer (hot / warm / cold tiers). This exercise wires that data layer to Claude through a Python pipeline that filters in SQL and calls the model exactly once per shift.

### What You're Learning Here

The skill here is *deciding what the model does and what code does.* Filtering, counting, deduplication, and time math are cheap in Python and SQL and unreliable in the model. The model is for judgment, language, and taste.

Once you've made that decision, you also pick the shape of the invocation: thin (one prompt, no context), rich (hot state + new items + ask for output), or resumed (prior partial findings + new items since the last partial step). Different shapes aren't stylistic preferences. They're commitments to what each call needs to know.

This is the first time the course teaches this skill. The preceding **Demo Push Work Down the Stack** page shows the three shapes side by side; come back to it if you want a refresher on what each shape carries before you write the builders.

### Now Apply It to `run_shift`

A sub-agent is dropping defect rows into the warm tier all shift long. Your orchestration wakes up once per shift, looks at only the new rows since the previous shift's cutoff, and produces a shift report (Summary / Findings / Recommended actions / Updated hot state) with exactly one Claude call. The same module also has to support thin one-shots and resumed re-entries, which Exercise 3 will use.

#### What You'll Build

Two modules of the `shift_monitor` package. `invocation.py` exposes `thin` / `rich` / `resumed` as three structurally distinct prompt builders, each returning an `Invocation(shape, prompt)` value object. `pipeline.py` exposes `gather_new_defects` (pure pass-through to SQL), `build_rich_prompt` (≤ 4_000 characters for the fixture batch), and `run_shift` (one Claude call, atomic state write, one scratchpad entry). When you're done, the 6 `test_us02_*` tests should pass on top of the 9 from Exercise 1.

#### Requirements

- `invocation.thin(prompt)` returns `Invocation(shape="thin", prompt=prompt)`. The prompt is whatever the caller supplied, unchanged.
- `invocation.rich(role, hot_state, new_defects)` returns `Invocation(shape="rich", prompt=...)` where the prompt has a `## Current hot state` section listing the four hot-state fields and a `## New defects since last shift` section enumerating each defect.
- `invocation.resumed(session_id, summary, latest_message, prior_steps, new_defects)` returns `Invocation(shape="resumed", prompt=...)` with `## Prior partial findings`, `## Prior summary`, `## New defects since last partial step` (or `- (none)`), and `## Latest instruction`.
- `pipeline.gather_new_defects(warm, since_ts, limit=50)` is a single SQL call: `warm.defects_since(since_ts, limit=limit)`. No `if`, no `filter`, no list comprehension.
- `pipeline.build_rich_prompt(role, hot_state, new_defects)` returns the rendered prompt string under 4_000 characters for the fixture batch.
- `pipeline.run_shift(...)` reads prior `HotState`, gathers new defects, builds the rich prompt, calls `client.complete([Message(role="user", content=prompt)])` exactly once, parses any JSON fence in the response for `current_shift_summary` / `active_alerts` / `threshold_statuses`, updates and atomically writes hot state, and appends a single `ScratchpadEntry` to the shift scratchpad.

#### How This Exercises Push-Work-Down + Invocation Shape

The "no Python filter" assertion in `gather_new_defects` is what makes the push-work-down principle observable in code. The three distinct invocation shapes are what makes the shape decision a first-class object instead of a tangled parameter list. The exactly-one-call assertion on `run_shift` is what makes the cost contract real.

#### Resources

- Starter code: `02-invocation-pipeline/starter/`
- Recorded Claude response (offline mode): `fixtures/recorded_responses/shift_C_2026-04-30.json`
- [Claude Messages API reference](https://platform.claude.com/en/api/messages)
- [Python AST docs](https://docs.python.org/3/library/ast.html). Useful for understanding the no-filter assertion

> 🖥️ *Workspace opens at* `/workspace/Build a Multi-Shift Quality Monitoring System with Claude Orchestration/02-invocation-pipeline`

**Task checklist** — Work through these tasks. Each lands on a piece of the push-work-down + invocation-shape LO.

- [ ] In `shift_monitor/invocation.py`, fill in `thin`, `rich`, and `resumed`. Make sure each returned `Invocation` has a distinct `shape` and a structurally distinct `prompt` (the snapshot test will tell you if any two collapse).
- [ ] In `shift_monitor/pipeline.py`, fill in `gather_new_defects` as a single pass-through call. Resist any urge to "tidy up" with a comprehension that drops rows.
- [ ] In the same file, fill in `build_rich_prompt` and the `run_shift` body. Use `_parse_hot_state_update`, `_short_summary_from_response`, `_new_hashes`, and `_trim_to_budget`. They're already written for you.
- [ ] Run the CLI smoke command from the starter README and confirm `data/hot_state.json` updates atomically and one new line lands in `data/shift_scratchpad.jsonl`.

*On completion:* Pipeline wired up. Run the verify command to confirm 15 tests pass and the CLI smoke run prints a shift summary.

#### Verify

```bash
.venv/bin/pytest tests/test_us01_tiered_state.py tests/test_us02_invocation_pipeline.py -v
```

Goal: 15 passed.

#### Troubleshooting

- **`test_gather_new_defects_is_pure_passthrough_to_sql` fails even though your function returns the right rows.** The test reads the function's source with `inspect.getsource` + AST and rejects any `if`, `filter`, or filtering comprehension. Keep the body to a single `return warm.defects_since(...)` and nothing else.
- **`test_invocation_shapes_are_distinct` fails on the snapshot.** Each of `thin`, `rich`, `resumed` must produce a prompt with section headers the others don't have. If `rich` and `resumed` both emit a `## New defects since last shift` block, the snapshot will collapse them.
- **`test_run_shift_invokes_client_exactly_once_and_writes_state` fails because the call count is 2.** A common cause is calling `client.complete` inside a helper that also calls it once. Trace the path: `run_shift` should produce exactly one `Message`, pass it to `client.complete`, and not re-enter.

#### Stretch Challenges (Optional)

- Add a fourth invocation shape, `delegated`, that wraps an arbitrary tool-use payload. Make sure the snapshot test still passes (no two shapes share a structure) and decide whether `run_shift` should ever switch into the new shape.
- Wire up `AnthropicClaudeClient` against a real API key (`export ANTHROPIC_API_KEY=...`; on the Udacity/Vocareum key also `export ANTHROPIC_BASE_URL="https://claude.vocareum.com"`, which the code reads automatically — no edits) and run a live shift. Compare the live model's hot-state update JSON to the recorded fixture; what does the live model say differently?

## 7. Solution: Push-Work-Down Invocation Pipeline

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

Last time we built the tiered state that contained the tiny hot file, the SQL warm tier, and the cold roll-up. Now let's actually run a shift. The whole idea here is to push the heavy work down into Python and SQL, so the model is left with just the judgment. One shift makes exactly one Claude call. We'll do this in two files.

First, the shapes a call can take in invocation.py, then the pipeline that ties it together. There are three shapes a call can take. Let me add the first two now. Here, the thin shape is just a prompt, nothing else, and the rich shape is the everyday one. It folds in the small hot state and the new defects and asks for a shift report.

Notice it only includes the new defects, never a full history. The third shape is for picking up after a crash. Let me add it. The resumed shape carries the partial findings from before the crash, the prior summary and only the defect that arrived since the last step. We'll actually use this one in the crash recovery exercise.

It's worth saying why these are three separate named shapes instead of one big function that branches on every option. Three small named shapes, each stay simple, and each one gets its own test. Now let's open pipeline.py. Two small pieces first, pulling the new defects and building the prompt. Let me add these.

The key thing here is that gathering new defects is just that SQL query from last time. The filtering happens in SQL, so the prompt only ever sees the slice that's actually new. It really is just that one line. There's actually a test that scans this function and fails. If you sneak any filtering into Python here, like keeping only the high-severity ones.

The whole point is that the SQL does the filtering and notes. Now, the heart of it, which is the run shift. This runs one whole shift with exactly one Claude call. Let me add this. When you read it from the top to bottom, you'll notice that it's the whole shift in one place.

We load the hot state, pull only the new defects, build the prompt, and make one Claude call. Then we take the model's proposed update, build a fresh hot state, trim it back under a budget if it grew too big and write atomically. Finally, we append one line to the scratchpad, one call, one atomic write, one scratchpad entry. That's the shift. That one call isn't just a guideline.

There's a test that fails if a shift calls the model twice. It's an easy slip asking once for the draft summary and again for a final one. But the right move is to ask for everything in a single-shaped prompt. Let's test this now. Great, six green.

They confirm the three shapes build the right prompts. The new defects gather stats in SQL, and a full shift makes exactly one call and writes the state back under budget. Let's review what we have done so far. We pushed all the filtering and counting down into Python and SQL and shaped the call to fit the task. The model gets a small focused prompt, and we get back one clean update.

Next, we make this survive a crash with an incremental manifest and a resume or start fresh decision.

</details>

### Step-by-Step Solution

The pipeline's job is to keep the model fed with only what needs judgment. `gather_new_defects` is a single return statement that calls `warm.defects_since`. The AST scan in the test rejects any branching or filtering inside the function body, so the cleanest implementation also happens to be the only one that passes:

```python
def gather_new_defects(warm: WarmStore, since_ts: str, limit: int = 50) -> list[dict[str, Any]]:
    return warm.defects_since(since_ts, limit=limit)
```

`invocation.rich` is the workhorse for fresh shifts. It frames the role, lays out the four hot-state fields as Markdown bullets, enumerates each new defect on its own line, and closes with an explicit ask for Summary / Findings / Recommended actions / Updated hot state JSON. The structure is deliberate: it gives the model a small, predictable surface and a single output format to follow.

```python
def rich(role, hot_state, new_defects):
    lines = [
        f"You are the on-call {role} for Northridge Plant 3.",
        "",
        "## Current hot state",
        f"- Recent defect hashes (last {len(hot_state.recent_defect_hashes)}): "
        f"{', '.join(hot_state.recent_defect_hashes)}",
        f"- Current shift summary: {hot_state.current_shift_summary}",
        f"- Active alerts: {hot_state.active_alerts}",
        f"- Threshold statuses: {hot_state.threshold_statuses}",
        "",
        "## New defects since last shift",
    ]
    for d in new_defects:
        lines.append(
            f"- {d['id']} / {d['ts']} / {d['shift']} / {d['component']} / "
            f"{d['severity']} / {d['description']}"
        )
    lines.extend([
        "",
        "Produce a shift report: Summary, Findings, Recommended actions, "
        "and an Updated hot state proposal as a JSON block.",
    ])
    return Invocation(shape="rich", prompt="\n".join(lines))
```

`invocation.thin` and `invocation.resumed` are the two other shapes. Thin is for one-shot work that doesn't need shift context; resumed is for re-entering a partially-finished session, which Exercise 3's `recovery.decide` will use.

`pipeline.run_shift` is where everything composes. It reads the prior `HotState`, gathers new defects via SQL, builds the rich prompt, calls `client.complete` exactly once, parses the JSON-fenced state proposal from the response, applies `_new_hashes` and `_trim_to_budget` to keep hot state inside its byte budget, atomically writes the result, and appends one `ScratchpadEntry` to the shift scratchpad.

```python
def run_shift(shift_id, client, warm, hot_state_path, scratchpad_path, since_ts, role="quality engineer"):
    hot_state = HotState.from_path(hot_state_path)
    new_defects = gather_new_defects(warm, since_ts, limit=50)
    prompt = build_rich_prompt(role=role, hot_state=hot_state, new_defects=new_defects)
    response = client.complete([Message(role="user", content=prompt)])
    parsed = _parse_hot_state_update(response.content)
    # ... build the updated HotState, then write_atomic + scratchpad append
```

Compare your work to the full solution in [`02-invocation-pipeline/solution/`](02-invocation-pipeline/solution/).

> 🖥️ *Workspace opens at* `/workspace/Build a Multi-Shift Quality Monitoring System with Claude Orchestration/02-invocation-pipeline`

### How the Solution Demonstrates Push-Work-Down + Invocation Shape

You proved you can take a problem that *looks* like "ask the model to figure it out" and split it correctly: cheap, deterministic work in SQL and Python; expensive, judgment-flavored work in one focused Claude call. You also gave the system a vocabulary for invocation shape. `thin` / `rich` / `resumed`. Which means the next time you add a code path that talks to the model, you decide which shape it belongs to before you write the call. That same vocabulary will carry forward when Exercise 3 wires `resumed` to the crash-recovery manifest.

### ✅ Checkpoint Q2 (select all that apply)

The push-work-down principle says cheap, deterministic work stays in code and the model is reserved for judgment. Of the tasks below, which ones belong in Python or SQL — *not* in a Claude call — in the `shift_monitor` pipeline?

(Select all that apply.)

- **A.** Deciding which incoming defects are new versus already-seen
- **B.** Counting how many high-severity defects appeared this week
- **C.** Selecting only the defect rows whose timestamp is after the last cutoff
- **D.** Writing the prose Summary and Recommended actions for the shift report
- **E.** Interpreting whether a cluster of defects points to a likely root cause

### Common Mistakes to Avoid (Optional)

- **"Just one little filter" inside `gather_new_defects`.** A `[r for r in rows if r["severity"] == "high"]` looks harmless but pushes filtering back into Python and makes the warm-tier index meaningless. The AST scan in the test exists because this is the most common path of least resistance.
- **Calling the model to deduplicate or count.** "Which of these are new defects?" is filtering. "How many high-severity defects did we see this week?" is counting. Both belong in SQL and `_new_hashes`, not in a prompt.
- **A single mega-prompt-builder that branches on every parameter.** It works at first, but every new shape adds another branch, and the function becomes the place where mistakes hide. The fix is the one this exercise enforces: three named shapes, each tested for structural distinctness.
- **Calling `client.complete` twice in a single shift.** Easy to do if you call it once to get a "draft summary" and once to get a "final summary". The exactly-one-call assertion catches it; the right architecture is to ask for everything in one shaped prompt.

## 8. Crash Recovery and Resume Decisions

Let's see how an incremental manifest keeps a partially-finished shift
recoverable, and how a three-branch decision rule turns that manifest into
either a resumed Claude call or a fresh one with the captured findings
injected as summary. By the end you'll know which boundary cases trip
learners every time.

### Key Steps

1. **Durable means binary append + `fsync`.** `Manifest.append_step` opens the file with `open(path, "ab")` (not `"a"`), writes one JSON-encoded line, flushes, then `os.fsync(f.fileno())`. Text mode would buffer the write through Python's text layer and let the file lie about its durability state.
2. **Each step is a typed `Step`, not a free-form dict.** Five fields: `step_id`, `name`, `ts` (`datetime`), `invocation_shape` (literal `"thin" | "rich" | "resumed"`), `payload` (`dict[str, Any]`). The fixed shape is what lets the next shift parse a partial manifest without bespoke logic.
3. **`Manifest.load` handles partial files.** It reads line by line, parses each non-empty line with `Step.model_validate_json`, and reports `complete=True` iff at least one step exists *and* the last step's name is exactly `"complete"`. An empty file is *not* complete.
4. **`recovery.decide` is a three-branch rule.** Empty manifest → `"fresh"`. Complete manifest → `"fresh"`. Incomplete-and-recent → `"resume"`. The "recent" check is `now - last_step.ts <= STALE_RESUME_THRESHOLD_MINUTES`.
5. **The threshold is a named constant with a reason.** Thirty minutes is about one-sixteenth of an 8-hour shift cycle. A resume inside that window is still operating on the same shift's working set; older than that, you've moved on and should treat the partial findings as a summary, not a context.
6. **At exactly 30:00 the boundary goes to resume.** Use `<=`, not `<`. A `<` shrinks the window by one second and silently fails a boundary test.

### Why It Works

The split between "write durably after every meaningful step" and "decide what to do with what's on disk" is the same pattern WAL-style databases use, just at a different layer. The manifest captures *what already happened*; the resume decision captures *what to do next*. Keeping them separate is what lets you swap the threshold without rewriting the manifest format, and what lets you load the manifest in a test without invoking the recovery logic.

The 30-minute rule sounds arbitrary, but it's anchored to a real operational tempo: a shift is 8 hours, and the working set rolls over with each shift. Resuming an hour-old partial means asking the model to pick up where it was when the world has moved on. Starting fresh with the prior findings injected as a one-paragraph summary is cheaper and produces a better answer.

### Reference code

```python
# shift_monitor/manifest.py. Append + fsync, never text-mode
def append_step(self, step: Step) -> None:
    self.path.parent.mkdir(parents=True, exist_ok=True)
    line = step.model_dump_json() + "\n"
    with open(self.path, "ab") as f:        # binary append, not "a"
        f.write(line.encode("utf-8"))
        f.flush()
        os.fsync(f.fileno())

# shift_monitor/recovery.py. Three-branch rule
STALE_RESUME_THRESHOLD_MINUTES = 30

def decide(state: ManifestState, now: datetime) -> Decision:
    if not state.steps:
        return "fresh"
    if state.complete:
        return "fresh"
    last_step = state.steps[-1]
    if now - last_step.ts <= timedelta(minutes=STALE_RESUME_THRESHOLD_MINUTES):
        return "resume"
    return "fresh"
```

The full solution code lives in [`03-crash-recovery/solution/shift_monitor/`](03-crash-recovery/solution/shift_monitor/).

### Related Resources

- [Python `os.fsync` docs](https://docs.python.org/3/library/os.html#os.fsync). The call that forces the kernel buffer to disk.
- [Pydantic v2 `Literal` types](https://docs.pydantic.dev/latest/concepts/types/#literal-types). Used for `invocation_shape` in `Step`.

> 💭 **Reflection R3:** The 30-minute staleness window isn't a round number picked for convenience — it's tied to the 8-hour shift cycle, roughly one-sixteenth of it.
> 
> Suppose you lifted this same crash-recovery pattern into a different orchestration: a fraud-batch pipeline that runs every hour. Where would you set the staleness window, and what about that workload's natural cadence would drive the number you pick?
>
> *Derived answer: see "Exercise & Reflection Review" below (R3).*

## 9. Exercise: Crash Recovery with an Incremental Manifest

> Picking up from Exercise 2: you have a working shift pipeline that makes one Claude call and writes hot state atomically. This exercise makes that pipeline crash-resilient. A SIGKILL mid-analysis can be recovered from on the next invocation.

### What You're Learning Here

A long-running orchestration is a long-running target for crashes. Without an incremental manifest, a shift that dies halfway through loses every finding it had captured up to that point. The mental model is *write durable progress after every meaningful step, and on restart decide what to do with what's on disk.*

Two pieces matter. The manifest itself must use binary append + `fsync` (text mode silently lies about durability), and the resume-vs-fresh decision must handle three branches: empty, complete, and incomplete-and-recent — with the staleness window as a named constant tied to the shift cycle.

This is the first time the course teaches this skill. The preceding **Demo Crash Recovery and Resume Decisions** page walks through the three-branch rule and the 30-minute boundary; come back to it if the staleness window is still abstract.

> **Heads-up on a special case:** an empty manifest (one that exists but has zero steps) is "fresh", not "resume". Learners forget this branch alongside the complete-vs-incomplete check. Make sure `decide` returns `"fresh"` when `state.steps` is empty.

### Now Apply It to the Shift Pipeline

Northridge's overnight shift was interrupted by a host reboot three hours into the analysis. The next shift wakes up and finds a manifest with seven completed steps but no `"complete"` marker. Your job is to make the right call: resume the in-flight analysis if it's recent enough, or start fresh and inject the captured findings as a one-paragraph summary.

#### What You'll Build

Two modules: `manifest.py` with `Step` + `ManifestState` + `Manifest.append_step` + `Manifest.load`, and `recovery.py` with `STALE_RESUME_THRESHOLD_MINUTES` + `decide`. When you're done, the 14 `test_us03_*` tests should pass on top of the 15 from Exercises 1 and 2.

#### Requirements

- `Step` is a Pydantic v2 model with `step_id: str`, `name: str`, `ts: datetime`, `invocation_shape: Literal["thin", "rich", "resumed"]`, `payload: dict[str, Any]`.
- `Manifest.append_step(step)` writes a single JSON line and calls `os.fsync` before returning. A test that opens the file mid-write (between two appends) must see the prior complete line.
- `Manifest.load(path)` returns `ManifestState(complete: bool, steps: list[Step])`. `complete` is `True` iff at least one step exists *and* the last step's `name == "complete"`. A missing file returns `complete=False, steps=[]`.
- `STALE_RESUME_THRESHOLD_MINUTES = 30` is a module-level named constant. Document the shift-cycle rationale in a comment so the next reader doesn't read it as a magic number.
- `recovery.decide(state, now)` returns `"resume"` only when the manifest has steps AND `complete is False` AND `now - last_step.ts <= 30 minutes`. Every other case is `"fresh"`. Including the empty-manifest case.
- When `decide` returns `"resume"`, the next shift uses `invocation.resumed(...)` whose rendered prompt has a `"Prior partial findings"` section listing each prior step's `name` and a one-line summary, and a `"New defects since last partial step"` section listing any defect rows whose `ts` is greater than the manifest's last step `ts`. (You already wrote `invocation.resumed` in Exercise 2. The test wires the two together here.)

#### How This Exercises Crash Recovery + Resume Decisions

The "mid-write read recovers prior complete lines" assertion is what makes the binary-append + `fsync` discipline observable. The three-branch `decide` truth-table test is what makes the resume rule a contract, not a vibe. The boundary case at exactly 30 minutes is what makes `<=` vs `<` a real decision, not a typo.

#### Resources

- Starter code: `03-crash-recovery/starter/`
- [Python `os.fsync`](https://docs.python.org/3/library/os.html#os.fsync)
- [Pydantic v2 `Literal` field types](https://docs.pydantic.dev/latest/concepts/types/#literal-types)

> 🖥️ *Workspace opens at* `/workspace/Build a Multi-Shift Quality Monitoring System with Claude Orchestration/03-crash-recovery`

**Task checklist** — Three durable-writes-and-resume-rule tasks. Each lands on a piece of the LO.

- [ ] In `shift_monitor/manifest.py`, fill in `Manifest.append_step` so it writes durably (binary append, fsync before return) and `Manifest.load` so it parses partial files and reports `complete` correctly.
- [ ] In `shift_monitor/recovery.py`, name the staleness constant and document its rationale, then implement `decide` with the three branches.
- [ ] Make sure the `<=` (not `<`) is at the boundary check. The test that exercises 30:00 exactly will tell you if you got it wrong.

*On completion:* Manifest is durable and the resume rule is in place. Run the verify command to confirm 29 tests pass.

#### Verify

```bash
.venv/bin/pytest tests/test_us01_tiered_state.py tests/test_us02_invocation_pipeline.py tests/test_us03_crash_recovery.py -v
```

Goal: 29 passed.

#### Troubleshooting

- **`test_mid_write_read_reveals_prior_complete_lines` fails because the prior line is missing.** Almost always caused by opening the file in text mode (`"a"`). Switch to `"ab"` and encode the JSON string yourself; the `fsync` after `flush` only guarantees durability for whatever bytes the kernel sees, and text-mode writes can sit in Python's buffer indefinitely.
- **`test_recovery_decide_truth_table` passes on most cases but fails at the 30-minute mark.** Off-by-one second. Use `<= timedelta(minutes=30)`, not `<`. At exactly 30:00 the case should return `"resume"`.
- **`test_recovery_decide_empty_manifest_is_fresh` fails because `decide` raises an `IndexError`.** You're reaching for `state.steps[-1]` without the no-steps guard. Add the `if not state.steps: return "fresh"` branch first.

#### Stretch Challenges (Optional)

- The 30-minute window is a single constant. Add a *per-invocation-shape* threshold (e.g., resumed sessions allow 60 minutes, others stay at 30) and update `decide`'s signature so the test fixture can choose. Decide whether the per-shape value belongs on the `Step` or as a recovery-side config.
- Add a `Manifest.replay(state, run_shift_fn)` helper that, given a recent partial state, calls `run_shift_fn(invocation.resumed(...))` with the right prior-steps payload. What's the right unit boundary for this helper, and which tests would you write against it?

## 10. Solution: Crash Recovery with an Incremental Manifest

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

We can now run a full shift with a single Claude call. But what happens if the process dies halfway through? That's what we are solving here. We'll keep an incremental manifest, a little log of each step written durably as we go. Then a simple rule that decides after a crash, whether to resume or just start fresh.

Let's start with the manifest in manifest.py. The manifest is just a file of JSON Lines, one per step. The important part is that each line is on disc before we move on. Let me add the append(). Here we open the file in append() mode, write the one line, flush it, and force the OS buffers, so that fsync() is the whole point, it pushes the bytes through to the disc.

If the power drops a moment later, that step is still there. Because we only ever append(), the steps already written are never at risk. Here's a subtle but important detail. It's a binary append() mode with that "b". If you used plain text mode instead, Python buffers the right behind its own layer and the fsync() only pushes what the kernel has already seen.

The line could look written and still vanish on a real crash. Binary append() is what makes that fsync() actually mean something. Now reading it back, let me add the load. If there's no file yet, we just return an empty state. Otherwise, we read each line back into a step, and we mark the run complete.

Only if the very last step is the one named complete. That little flag is what the recovery rule leans on next. Now let's open recovery.py. This is the decision after a crash. Do we resume the old session or start a clean one?

First, the threshold, let me set it. Thirty minutes is our staleness line. It's about a 1/16 of an eight-hour shift, so a crash within that window is still the same shifts work. Anything older, we treat as stale. Now the decision itself.

Let me add it. There are three cases here. If there are no steps at all, we start fresh. If the run already finished, we also start fresh. There's nothing to resume, otherwise, if the last step was recent enough, we resume.

If it's gone stale, we start fresh and just carry forward whatever the manifest already captured. One small detail that matters. The comparison is less than or equal. A crash at exactly 30 minutes still counts as recent and we resume. Switch it to a plane less than and that exact boundary quietly flips to fresh, which a test will catch.

Let's test this now. These tests run offline, so let me run them. Fourteen green, they confirm each step lands durably, a half written manifest still loads cleanly, and the resume or fresh rule picks the right answer for a recent crash, a stale one, and a finished run. In this video, we made the work crash safe without any heavier machinery, and append() only log that's fsynced as it goes. One clear rule for resuming vs.

restarting. For the last exercise, we'll let an investigator fork the state and chase competing theories about a defect from the same starting point without stepping on each other.

</details>

### Step-by-Step Solution

`Manifest.append_step` is short on purpose. The body is four lines, and each one is doing real work: make the parent directory, open the file in **binary append** mode, write the encoded JSON line, flush, then `fsync` the file descriptor before returning. The `fsync` is the call that forces the kernel buffer to disk. Without it, a crash one nanosecond after `f.write` returns leaves the file in whatever state the kernel happens to have flushed so far. The binary-append mode matters because text mode buffers writes through Python's text layer, and that buffer is not what `fsync` flushes.

```python
def append_step(self, step: Step) -> None:
    self.path.parent.mkdir(parents=True, exist_ok=True)
    line = step.model_dump_json() + "\n"
    with open(self.path, "ab") as f:
        f.write(line.encode("utf-8"))
        f.flush()
        os.fsync(f.fileno())
```

`Manifest.load` reads the file line by line and uses `Step.model_validate_json` for each non-empty line. The `complete` flag is true only when steps exist AND the last step's name is exactly `"complete"`. The empty-file branch returns `ManifestState(complete=False, steps=[])` so the rest of the system has one shape to handle:

```python
@classmethod
def load(cls, path: Path) -> ManifestState:
    if not path.exists():
        return ManifestState(complete=False, steps=[])
    steps: list[Step] = []
    with open(path, "rb") as f:
        for raw in f:
            line = raw.decode("utf-8").strip()
            if line:
                steps.append(Step.model_validate_json(line))
    complete = bool(steps) and steps[-1].name == "complete"
    return ManifestState(complete=complete, steps=steps)
```

`recovery.decide` is the three-branch rule. The order matters: check empty first (so `state.steps[-1]` is safe), then check complete (a finished manifest is always fresh), then compare the last step's age to the threshold. The boundary uses `<=`, which means exactly 30:00 goes to resume:

```python
STALE_RESUME_THRESHOLD_MINUTES = 30  # ~1/16 of an 8-hour shift

def decide(state: ManifestState, now: datetime) -> Decision:
    if not state.steps:
        return "fresh"
    if state.complete:
        return "fresh"
    last_step = state.steps[-1]
    if now - last_step.ts <= timedelta(minutes=STALE_RESUME_THRESHOLD_MINUTES):
        return "resume"
    return "fresh"
```

When `decide` returns `"resume"`, the next shift wires the manifest's prior steps into the `invocation.resumed` shape you already wrote in Exercise 2. The test (`test_resumed_prompt_has_both_sections`) confirms the resulting prompt has both a `Prior partial findings` section and a `New defects since last partial step` section.

Compare your work to the full solution in [`03-crash-recovery/solution/`](03-crash-recovery/solution/).

> 🖥️ *Workspace opens at* `/workspace/Build a Multi-Shift Quality Monitoring System with Claude Orchestration/03-crash-recovery`

### How the Solution Demonstrates Crash Recovery + Resume Decisions

You proved you can write durable progress fast enough that a crash mid-shift doesn't cost you a single step's worth of work, and you can decide what to do with the surviving manifest without hand-tuning per case. The same pattern transfers directly to other long-running orchestrations: a batch pipeline that takes an hour, a multi-stage report that fans out to several Claude calls, a periodic compliance review that can't afford to start over from scratch. The interesting decisions are which steps deserve a manifest entry (anything that takes more than a few seconds and produces a result you don't want to recompute) and where the staleness window sits (tied to the natural cadence of the workload, not a round number).

### ✅ Checkpoint Q3 (choose one)

A shift's manifest has five steps, none of them named `"complete"`. The last step's timestamp is *exactly* 30 minutes and 0 seconds before `now`. The recovery rule is:

```python
if now - last_step.ts <= timedelta(minutes=STALE_RESUME_THRESHOLD_MINUTES):
    return "resume"
return "fresh"
```

What does `recovery.decide` return for this case, and why?

- **A.** `"resume"`, because the comparison is `<=` and 30:00 falls inside the window
- **B.** `"fresh"`, because 30:00 is the threshold and the threshold itself is excluded
- **C.** `"fresh"`, because a manifest with five steps counts as complete
- **D.** It raises an error, because `decide` can't compare a `datetime` difference to a threshold

### Common Mistakes to Avoid (Optional)

- **Using `"a"` instead of `"ab"` for the manifest append.** Text mode buffers writes through Python's text layer. `flush()` + `os.fsync()` only force whatever bytes the kernel has seen, so a write that's still in Python's buffer never makes it to disk. The append looks durable, the test passes locally, the production system loses lines on a real crash. Binary append + UTF-8 encoding is the fix.
- **Off-by-one second at the 30-minute boundary.** Writing `now - last_step.ts < timedelta(minutes=30)` shrinks the window by one second and silently fails the boundary test. The right comparison is `<=`. Exactly 30:00 belongs to "resume".
- **Forgetting the empty-manifest branch.** Without an `if not state.steps: return "fresh"` guard, `decide` raises `IndexError` on `state.steps[-1]`. Learners often handle complete-vs-incomplete and forget that "no steps at all" is a third case.
- **Writing the manifest only at end of run.** A manifest that says "complete: true" once after every shift offers nothing on a crash. There's nothing on disk to read. The whole point of the incremental manifest is that each meaningful step appends a line before you move on.

## 11. Forking State for Hypothesis Exploration

Let's see how a Layer 3 `fork_session` works without an SDK primitive: a
single state-file copy into a namespaced directory, plus a per-fork
scratchpad. Two competing hypotheses can run from the same baseline at the
same time, and neither one can leak into the other or back into the main
shift state.

### Key Steps

1. **A fork is a state-file copy, not a process fork.** `fork_for_hypothesis(base_hot_state_path, hypothesis_id, forks_root)` creates `forks_root / hypothesis_id /`, calls `shutil.copyfile(base_hot_state_path, fork_dir / "hot_state.json")`, and returns the fork directory.
2. **The base file is byte-identical before and after.** That's the test (`fork_for_hypothesis_copies_state_without_mutating_base`), and it's the property that lets two forks share a baseline without coordinating.
3. **Each fork has its own scratchpad path.** Per-fork scratchpads at `data/forks/<id>/scratchpad.jsonl` are how findings stay isolated. The contamination bug almost always lands in the *scratchpad path* the fork writes to, not in the hot-state copy.
4. **`merge_findings` re-appends through `Scratchpad.append`.** It opens each fork's scratchpad with `Scratchpad(...).read()` and feeds every entry into `Scratchpad(main_scratchpad).append(entry)`. That keeps fsync semantics uniform. Every write to the main scratchpad goes through the same durable code path.
5. **Skip forks that didn't produce anything.** If a fork's scratchpad file doesn't exist, just continue. A fork that produced no findings shouldn't crash the merge.

### Why It Works

The Layer 3 framing is that you don't need an SDK fork primitive to get the *semantics* of `fork_session`. What `fork_session` actually buys you is (a) a shared baseline, (b) isolated working storage per branch, and (c) a merge step that combines findings without overwriting the base. All three are achievable with `shutil.copyfile` plus a per-fork directory plus an append-only scratchpad. The SDK primitive lives at Layer 2 and is the subject of a later course; here the state-file abstraction makes the *reasoning* about forking concrete.

The reason to route the merge through `Scratchpad.append` instead of raw file appends is uniform durability. Every other write to a scratchpad in the system fsyncs. A merge that bypasses that path silently weakens the guarantee, and a later operator who finds half a merge after a crash will not be able to tell why.

### Reference code

```python
# shift_monitor/fork.py
def fork_for_hypothesis(base_hot_state_path: Path, hypothesis_id: str, forks_root: Path) -> Path:
    fork_dir = forks_root / hypothesis_id
    fork_dir.mkdir(parents=True, exist_ok=True)
    target = fork_dir / "hot_state.json"
    shutil.copyfile(base_hot_state_path, target)
    return fork_dir

def merge_findings(scratchpad_paths: Iterable[Path], main_scratchpad: Path) -> None:
    main = Scratchpad(main_scratchpad)
    for path in scratchpad_paths:
        if not path.exists():
            continue
        for entry in Scratchpad(path).read():
            main.append(entry)  # routes through fsync, every time
```

The full code lives in [`04-fork-scratchpad/solution/shift_monitor/fork.py`](04-fork-scratchpad/solution/shift_monitor/fork.py).

### Related Resources

- [Python `shutil.copyfile`](https://docs.python.org/3/library/shutil.html#shutil.copyfile). The cross-platform byte-copy used for the hot-state fork.
- [Claude Agent SDK: session-fork primitive](https://platform.claude.com/). The Layer 2 fork primitive a later course will introduce; here you're reproducing its semantics at Layer 3.

> 💭 **Reflection R4:** In the video, the contamination bug "almost always lands in the scratchpad path, not in the hot-state copy." Forks defensively guard the `shutil.copyfile` and then forget to namespace where each fork writes its findings.
> 
> Why is the base hot-state copy essentially never where contamination happens, while the scratchpad path almost always is? Describe what each one is doing differently with the filesystem.
>
> *Derived answer: see "Exercise & Reflection Review" below (R4).*

## 12. Exercise: Fork State for Hypothesis Exploration

> Picking up from Exercise 3: your shift orchestration is crash-resilient. This exercise adds a side-channel for quality investigators. Isolated working copies of the current state, with per-hypothesis scratchpads that merge back without contaminating the main shift stream.

### What You're Learning Here

Forking, at this layer, is a discipline about *where state lives* and *which append path you use.* The mental model is: a fork shares a baseline (a byte-equal copy of the hot state in a namespaced directory) but writes to its own per-fork scratchpad. The base file is never touched by a fork.

The merge step takes findings from each fork's scratchpad and re-appends them into the main scratchpad through the same durable code path the rest of the system uses, so fsync semantics stay uniform. The Layer 2 SDK's session-fork primitive lives in a later course; here you're reproducing the *semantics* with a `shutil.copyfile` plus a per-fork directory.

This is the first time the course teaches this skill. The preceding **Demo Forking State for Hypothesis Exploration** page walks through both halves (the copy + the merge); come back to it if the "where does the contamination bug actually land" question is still abstract.

### Now Apply It to a Two-Hypothesis Investigation

A quality investigator at Northridge sees a defect cluster on `capacitor-bank-C-7` and wants to chase two competing hypotheses in parallel: H1 ("it's the lot from impregnation"), H2 ("it's the test-station calibration drift"). Each investigation runs from the same baseline state, writes its findings to its own scratchpad, and merges back into the main shift scratchpad once decisions are made. Your job is to make this possible without either fork contaminating the other and without overwriting the main shift's running record.

#### What You'll Build

The `fork.py` module of the `shift_monitor` package. Two functions: `fork_for_hypothesis` (state-file copy into a namespaced dir) and `merge_findings` (non-destructive scratchpad merge through `Scratchpad.append`). When you're done, the 4 `test_us04_*` tests should pass on top of the 29 from Exercises 1-3, bringing the full project to 33 passing tests.

#### Requirements

- `fork_for_hypothesis(base_hot_state_path, hypothesis_id, forks_root)` creates `forks_root / hypothesis_id /` if it doesn't exist, copies `base_hot_state_path` to `<fork_dir>/hot_state.json` via `shutil.copyfile`, and returns the fork directory.
- After `fork_for_hypothesis` runs, the base hot-state file is byte-identical to its pre-call state (the test verifies via hash).
- Two forks `H1` and `H2` running sequentially against the same baseline produce scratchpad entries at distinct paths (`data/forks/H1/scratchpad.jsonl` vs `data/forks/H2/scratchpad.jsonl`). The contamination test does *content inclusion*: neither fork's findings appear in the other's scratchpad.
- `merge_findings(scratchpad_paths, main_scratchpad)` appends entries from each fork's scratchpad to the main scratchpad without rewriting existing lines (the test hashes the pre-existing content and re-checks after the merge).
- Every appended write goes through `Scratchpad.append`, not raw `open(..., "a")`. The durability semantics of the main scratchpad must match the rest of the system.

#### How This Exercises Fork-and-Scratchpad

The byte-equality assertion on the base file is what makes "shared baseline" a property of the code, not a slogan. The per-fork scratchpad isolation test is what catches the most common bug (forgetting to namespace the scratchpad path). The "hash of pre-existing content survives the merge" assertion is what makes non-destructive merge mechanical, not aspirational. The routing through `Scratchpad.append` is what keeps fsync semantics uniform across the whole system.

#### Resources

- Starter code: `04-fork-scratchpad/starter/`
- [Python `shutil.copyfile`](https://docs.python.org/3/library/shutil.html#shutil.copyfile)
- `Scratchpad` class: `shift_monitor/scratchpad.py`. Already implemented; use `.append()` and `.read()`.

> 🖥️ *Workspace opens at* `/workspace/Build a Multi-Shift Quality Monitoring System with Claude Orchestration/04-fork-scratchpad`

**Task checklist** — Three tasks. Each lands on a piece of the fork-and-scratchpad LO.

- [ ] In `shift_monitor/fork.py`, fill in `fork_for_hypothesis` so it copies the hot-state file into a per-hypothesis directory without touching the base file.
- [ ] In the same file, fill in `merge_findings` so it re-appends every entry from each fork's scratchpad into the main scratchpad through `Scratchpad.append`. Skip fork paths that don't exist.
- [ ] Run a quick smoke; create two forks against `data/hot_state.json`, write a couple of `ScratchpadEntry` rows into each, run `merge_findings`, and confirm the main scratchpad's pre-existing content is unchanged.

*On completion:* Fork and merge in place. Run the verify command to confirm all 33 tests pass. You now have the full project.

#### Verify

```bash
.venv/bin/pytest tests/ -v
```

Goal: 33 passed. The full project.

#### Troubleshooting

- **`test_two_forks_produce_independent_scratchpads` fails on content inclusion.** Almost always means both forks ended up writing to the same scratchpad path. Check the fork directory you compute against your hypothesis_id. Is each `H1` and `H2` actually getting its own subdirectory under `forks_root`? The test uses content inclusion (not path comparison) on purpose: `assert h1.path != h2.path` would pass even if both fork loops shared a `Scratchpad` instance.
- **`test_fork_for_hypothesis_copies_state_without_mutating_base` fails on the post-call hash.** You probably opened the base file for writing somewhere. `shutil.copyfile(src, dst)` reads `src` and writes `dst`; it never modifies the source. If your code does anything besides copy, audit it.
- **`test_merge_findings_appends_without_rewriting_existing` shows a different hash for the pre-existing prefix.** You bypassed `Scratchpad.append` and opened the main file with `open(..., "a")` or, worse, `open(..., "w")`. Route every appended entry through the typed helper so the fsync path is uniform.

#### Stretch Challenges (Optional)

- Add a `fork.diff_against_base(fork_dir)` helper that returns the structural diff between a fork's hot state and the base. Decide what "structural diff" means here. Exact JSON equality, or a semantic comparison of `active_alerts` and `threshold_statuses`?
- Wire a "two-hypothesis run" CLI: `shift-monitor fork-shift --shift C --hypotheses H1 H2 --merge`. What's the right boundary for "run a shift inside a fork" so the existing `run_shift` doesn't need a new flag for every fork case?

## 13. Solution: Fork State for Hypothesis Exploration

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

We have built the state tiers, the one-call shift pipeline, and the crash recovery. For this last piece, picture a quality investigator with a cluster of defects and two or three competing theories about the cause. They want to chase each theory from the same starting point without one investigation contaminating another. That's a fork. Each hypothesis gets its own copy of the state off to the side.

It's all in one small file, fork.py. The first function creates the isolated copy here. Let me add it. Here, we make a folder named after the hypothesis and copy the baseline hot state into it. Now each investigation works on its own copy, so nothing that one folk does can leak into another.

It's the same idea as forking a session just done here with a state file copy. When the investigations are done, we want to bring their findings back together. That's the merge. Let me add it. Here we go through each fork's scratchpad and append its entries into the main one.

Notice this is non-destructive. We only ever add, we never overwrite. Every theory's findings survive in one place, even the ones that didn't pan out, which is exactly what you want when you revisit the investigation later. One thing worth calling out. We append through the same scratch pad helper that every other write uses, not a raw file open.

That keeps the typed check and the F sync the same everywhere. The copy of the hot state is almost never where things get contaminated. It's the scratchpad path, so that's where the care goes. Let's check this exercise first. Let me run the tests.

For green, they confirm, each folk gets its own copy. The folks stay isolated, and the merge brings every finding back without losing any. Since this is the last piece, let me run the whole project. 33 all green. The entire orchestration is now complete.

Let's take a step back and look at the whole thing. We built an orchestration that wakes up each shift, reads a tiny hot state, and only the new defects makes one cloud call and writes everything back atomically. It survives a crash with a F sync manifest, and it can fork to chase competing theories from a shade baseline. That's the module. You now have a layer three template, you can drop onto any shift-shaped workload, a plant, a fraud batch, or a morning digest.

</details>

### Step-by-Step Solution

`fork_for_hypothesis` is intentionally small. The whole responsibility is "make a per-hypothesis directory and put a byte-equal copy of the hot state in it." Nothing else. The base file is not opened for writing; the only filesystem mutation is the new file under `forks_root / hypothesis_id /`:

```python
def fork_for_hypothesis(base_hot_state_path: Path, hypothesis_id: str, forks_root: Path) -> Path:
    fork_dir = forks_root / hypothesis_id
    fork_dir.mkdir(parents=True, exist_ok=True)
    target = fork_dir / "hot_state.json"
    shutil.copyfile(base_hot_state_path, target)
    return fork_dir
```

The returned directory is the fork's working root. Whatever runs inside the fork (a `run_shift` invocation, a scratch script, an investigator's interactive session) writes its findings to that directory. Typically `<fork_dir>/scratchpad.jsonl`. The namespacing is what keeps two forks from stepping on each other.

`merge_findings` reads each fork's scratchpad and re-appends every entry into the main scratchpad through `Scratchpad.append`. The skip-if-missing branch handles forks that produced no findings. The routing through `Scratchpad.append` (not raw `open(..., "a")`) is what keeps fsync semantics uniform with every other write in the system:

```python
def merge_findings(scratchpad_paths: Iterable[Path], main_scratchpad: Path) -> None:
    main = Scratchpad(main_scratchpad)
    for path in scratchpad_paths:
        if not path.exists():
            continue
        for entry in Scratchpad(path).read():
            main.append(entry)
```

The contamination test in `test_us04` uses *content inclusion*, not path comparison, on purpose. A weaker test like `assert h1.path != h2.path` would still pass if both fork loops accidentally shared a `Scratchpad` instance. The real bug surface is "did findings from H1 end up in H2's file?". That's exactly what content inclusion catches.

Compare your work to the full solution in [`04-fork-scratchpad/solution/`](04-fork-scratchpad/solution/).

> 🖥️ *Workspace opens at* `/workspace/Build a Multi-Shift Quality Monitoring System with Claude Orchestration/04-fork-scratchpad`

### How the Solution Demonstrates Fork-and-Scratchpad

You proved you can give an orchestration a fork primitive at Layer 3 without an SDK call, by being deliberate about *where state lives* (per-fork directory) and *which append path you use* (one durable helper, used everywhere). That's the same pattern you'd reach for in any system that needs isolated branches with safe merge: a research workflow exploring two prompts against the same dataset, a customer-support investigation chasing two refund explanations, a debugging session running two model versions on the same trace. The technology is unchanged; the discipline is what makes it safe.

### ✅ Checkpoint Q4 — Matching

The fork-and-scratchpad design splits its safety guarantees across three mechanisms. Match each guarantee to the mechanism that delivers it.

| Guarantee | 
|---|
| Two forks share an identical starting point without coordinating |
| Findings from one hypothesis never leak into another's record |
| Merging fork findings never rewrites or corrupts the main record, and stays as durable as every other write |

**Mechanism:**
- A `shutil.copyfile` of the hot state that leaves the base byte-identical
- Routing every merged entry through `Scratchpad.append`
- A per-fork scratchpad at `data/forks/<id>/scratchpad.jsonl`

### Common Mistakes to Avoid (Optional)

- **Worrying about the hot-state copy when the bug is really in the scratchpad path.** Learners often write defensive code around `shutil.copyfile`, then forget to namespace the scratchpad. The base file is essentially never the place contamination happens. The scratchpad path almost always is. Spend the attention budget there.
- **Bypassing `Scratchpad.append` to "speed up" the merge.** Reaching for `open(main_scratchpad, "a")` skips the typed-entry validation and the fsync. Both costs are silent until a crash, at which point you discover the durability guarantee you thought you had wasn't there. Route every appended entry through the same typed helper.
- **Verifying "no cross-contamination" by comparing file paths.** `assert h1.path != h2.path` reads like a contamination check but passes even when both fork loops share the same `Scratchpad` instance and write to the same file. The real test is content inclusion: confirm no findings from H1 appear in H2's file and vice versa.
- **Re-deriving `starter(N)` from scratch each exercise.** This isn't a fork-and-scratchpad mistake, but it's worth naming once across the arc: each starter is byte-identical to the prior solution. Copying, not re-implementing, is what keeps the cumulative chain trustworthy.

---

## Exercise & Reflection Review

*Study notes written for this kit. They explain the exercises step by step, give the reasoning behind each design choice, list the pitfalls, and offer **derived** answers to the reflection prompts (the course gives no official answers for reflections).*

This lesson is a **cumulative 4-exercise build** and the most code-heavy in the course (Pydantic v2, SQLite, atomic writes). The test count grows 9 → 15 → 29 → **33**, all offline. It is **System 4 of the final project**.

**The problem it solves.** Every Claude session is ephemeral, but the plant runs 24/7. The orchestration has to wake up every **8 hours**, look only at **what changed**, make **one** Claude call, and **survive crashes**. The scenario is Northridge Plant 3, a manufacturing defect stream, 3 shifts a day.

### Architecture at a glance

```text
                ┌──────────── every shift (one process, ephemeral) ────────────┐
warm (SQLite) ──► gather_new_defects (SQL only) ─┐                              │
hot_state.json (<5 KB) ──────────────────────────┼─► rich prompt (≤4,000 chars) ─► ONE client.complete()
                                                 │                              │
manifest.jsonl ◄── append_step (ab + fsync) ◄────┘   parse JSON → write_atomic(hot) + Scratchpad.append
cold/<YYYY-MM>.md  (monthly rollup, humans only)                                 │
forks/<H>/hot_state.json + scratchpad.jsonl ──► merge_findings ──► main scratchpad
```

---

### Exercise 1: Tiered State Foundation (9 tests)

**Match each tier to how it's accessed**

| Tier | Storage | Read pattern | Key contract |
|---|---|---|---|
| **Hot** | `data/hot_state.json`, Pydantic `HotState`, frozen | **Every call**, read whole | **< 5,120 bytes**; 4 fields; atomic write |
| **Warm** | SQLite `defects` table + index `idx_defects_shift_ts (shift, ts)` | **Filtered** queries | `WHERE ts > ? ORDER BY ts DESC LIMIT ?`, filtered in SQL, never in Python |
| **Cold** | `cold/<YYYY-MM>.md` | **Rarely**, by humans | `# YYYY-MM`, `Total defects: N`, `## Top components` (top 3). An empty month still gets a file showing 0 |

**`HotState`'s four fields:** `recent_defect_hashes: list[str] = Field(max_length=20)`, `current_shift_summary: str`, `active_alerts: list[str]`, `threshold_statuses: dict[str, str]`.

**The atomic write, step by step**

1. Serialize, and **raise `ValueError`** if the payload exceeds `HOT_STATE_BYTE_BUDGET`. *The budget forces filtering to happen in the warm tier instead of letting hot state grow into a history dump.*
2. Write to a `NamedTemporaryFile` in the **same directory**, so the rename stays on one filesystem.
3. `flush()`, then `os.fsync(fileno)`, so the bytes are actually on disk.
4. `os.replace(tmp, target)`. This is the atomic step: a crash at any moment leaves the old file or the new one, never half of each.

**Four traps the checkpoint tests**

| Trap | Why it's wrong |
|---|---|
| `max_items` (Pydantic v1) | **Silently ignored in v2.** The cap never fires. Use `max_length` |
| `os.rename` | Raises `FileExistsError` on **Windows** when the target exists. `os.replace` is cross-platform |
| No `fsync` | The rename can point at bytes that never reached disk |
| Reading `EXPLAIN QUERY PLAN` as `row[0]` | Rows are `(id, parent, notused, detail)`. The index name is in **`detail`** |

**Derived answer — Reflection R1 (a monthly high-severity count, glanced at weekly).** **Cold**, or computed from warm on demand. It's needed *rarely* and by a *human*, not on every call. Putting it in hot state would spend part of the 5 KB budget, and tokens on every prompt, on something the model doesn't need for each shift's judgment. Access pattern decides the tier: every call → hot, filtered query → warm, occasional lookback → cold.

---

### Exercise 2: Push-Work-Down Invocation Pipeline (15 tests)

**The principle:** the model is the most expensive and least reliable step for **filtering, counting, dedup, and time math**. Do those in SQL or Python. Save the model for **judgment, language, and taste**.

| Work | Where it belongs (Checkpoint Q2) |
|---|---|
| New vs. already-seen defects (dedup) | Code: SQL plus `_new_hashes` |
| Counting high-severity defects | Code: SQL |
| Rows after the last cutoff | Code: `defects_since` |
| Prose summary and recommended actions | **Model** |
| Root-cause interpretation of a cluster | **Model** |

**Three invocation shapes, each structurally distinct (a snapshot test checks this)**

| Shape | Contents | Use |
|---|---|---|
| `thin(prompt)` | The caller's prompt, unchanged | One-shots needing no shift context |
| `rich(role, hot_state, new_defects)` | Role line, `## Current hot state` (4 fields), `## New defects since last shift` (one line per defect), and a request for Summary / Findings / Recommended actions / Updated hot state **JSON** | Fresh shifts |
| `resumed(session_id, summary, latest_message, prior_steps, new_defects)` | `## Prior partial findings`, `## Prior summary`, `## New defects since last partial step` (or `- (none)`), `## Latest instruction` | Re-entry after a crash (Exercise 3) |

*Why named shapes?* A single mega prompt-builder grows a branch for every parameter, and mistakes hide in it. Three named shapes make the cost of adding a fourth visible.

**Tested contracts**

- `gather_new_defects` is **one line**: `return warm.defects_since(since_ts, limit=limit)`. An AST and `inspect.getsource` scan rejects any `if`, `filter`, or filtering comprehension.
- The rich prompt stays **≤ 4,000 characters** for the fixture batch.
- `run_shift` calls `client.complete` **exactly once** (`RecordedClaudeClient.call_count == 1`). It then parses the JSON fence, applies `_new_hashes` and `_trim_to_budget`, runs `write_atomic`, and appends **one** `ScratchpadEntry`.

**Derived answer — Reflection R2 (example).** A nightly sales digest's main run is **rich**: it needs yesterday's state plus the new rows, and asks for a structured report. A thin call would lack context and produce generic output. A resumed call would carry partial-step baggage that doesn't exist for a clean run. The re-run after a midnight crash is **resumed**, since partial findings exist and the window is still fresh. A one-off "rewrite this paragraph for execs" is **thin**, because adding state would only add tokens and noise.

---

### Exercise 3: Crash Recovery with an Incremental Manifest (29 tests)

**The manifest:** one JSON line per meaningful step, written durably **as you go** (WAL-style).

- `Step` (Pydantic): `step_id`, `name`, `ts: datetime`, `invocation_shape: Literal["thin","rich","resumed"]`, `payload: dict`.
- `append_step`: `open(path, "ab")`, write `line.encode("utf-8")`, `flush()`, `os.fsync()`. **Binary mode matters**, because text mode (`"a"`) can leave bytes in Python's buffer, which `fsync` never sees.
- `load`: a missing file gives `ManifestState(False, [])`. Parse each non-empty line with `Step.model_validate_json`. `complete = bool(steps) and steps[-1].name == "complete"`.

**`recovery.decide`: a three-branch truth table (order matters)**

| Manifest state | Decision |
|---|---|
| No steps (missing or empty) | `fresh` *(check this first, or `steps[-1]` raises `IndexError`)* |
| Last step is `"complete"` | `fresh` |
| Incomplete, last step **≤ 30 min** old | **`resume`** (uses the `resumed` shape) |
| Incomplete, older than 30 min | `fresh` + inject prior findings as a one-paragraph summary |

`STALE_RESUME_THRESHOLD_MINUTES = 30` is about **1/16 of an 8-hour shift**. Document that in a comment so it doesn't read as a magic number. **Exactly 30:00 → resume**, because the comparison is `<=`. Using `<` is the off-by-one-second bug (Checkpoint Q3).

*Why fresh-with-summary when stale?* After about 30 minutes the working set has moved on. Re-entering old context costs more and answers worse than a fresh call with a compact summary.

**Derived answer — Reflection R3 (hourly fraud batch).** Scale the window to the workload's **natural cadence**. Keeping the 1/16 ratio gives roughly **4 minutes**. More generally, pick a window well inside one batch interval so a resume always happens within the *same* batch's working set. A 30-minute window on an hourly job would let a resume span half a cycle of new transactions.

---

### Exercise 4: Fork State for Hypothesis Exploration (33 tests: the full project)

**Scenario:** a defect cluster on `capacitor-bank-C-7`. H1 says the impregnation lot is at fault; H2 says test-station calibration drift.

**Three guarantees, three mechanisms (Checkpoint Q4)**

| Guarantee | Mechanism |
|---|---|
| Shared baseline without coordination | `shutil.copyfile(base, forks_root/<id>/hot_state.json)`. The **base stays byte-identical** (checked by hash) |
| No leakage between hypotheses | A **per-fork scratchpad** at `data/forks/<id>/scratchpad.jsonl` |
| Non-destructive, uniformly durable merge | Re-append each entry **through `Scratchpad.append`**. Never a raw `open(..., "a")`, and certainly not `"w"` |

```python
def merge_findings(scratchpad_paths, main_scratchpad):
    main = Scratchpad(main_scratchpad)
    for path in scratchpad_paths:
        if not path.exists():          # a fork with no findings must not crash the merge
            continue
        for entry in Scratchpad(path).read():
            main.append(entry)         # typed validation + fsync, same as every other write
```

**Why test contamination by *content inclusion* rather than path inequality?** `h1.path != h2.path` passes even when both fork loops share one `Scratchpad` instance. The real question is whether H1's findings appear in H2's file.

**Derived answer — Reflection R4.** The base copy is safe **by construction**: `shutil.copyfile` only *reads* the source and writes a *new* target, so nothing writes to the base. The scratchpad is where **repeated writes** happen throughout a fork's life, and its path has to be **computed** from the hypothesis id. One shared default path or one shared `Scratchpad` instance sends both forks' findings to the same file. Contamination happens where writes happen and where paths are derived, so focus your defensive effort there.

**Layer note.** This reproduces the **semantics** of the SDK's `fork_session` (shared baseline, isolated branch storage, merge) at **Layer 3** with plain files. The SDK primitive belongs to Layer 2 and is "a later course".

> ℹ️ *Course-structure note:* unlike Lessons 8, 9, and 14, this lesson has no closing "Review" page in the export. Its checkpoints are spread through the solution pages instead.

---

## Answer Key

**Status: OFFICIAL.** Taken from the `is_correct` flags in the course's quiz data. Letters match the option order shown above.

| # | Page | Type | Answer | Correct option text |
|---|---|---|---|---|
| Q1 | Solution: Tiered State Foundation | Multi-select | **A, B, C** | Use `os.replace` rather than `os.rename` to swap the tempfile over the target / Cap `recent_defect_hashes` with `max_length`, not the Pydantic v1 `max_items` / Call `fsync` on the tempfile before `os.replace`, so the bytes are on disk before the rename |
| Q2 | Solution: Push-Work-Down Invocation Pipeline | Multi-select | **A, B, C** | Deciding which incoming defects are new versus already-seen / Counting how many high-severity defects appeared this week / Selecting only the defect rows whose timestamp is after the last cutoff |
| Q3 | Solution: Crash Recovery with an Incremental Manifest | Single | **A** | `"resume"`, because the comparison is `<=` and 30:00 falls inside the window |
| Q4 | Solution: Fork State for Hypothesis Exploration | Matching | Two forks share an identical starting point without coordinating → A `shutil.copyfile` of the hot state that leaves the base byte-identical<br>Findings from one hypothesis never leak into another's record → A per-fork scratchpad at `data/forks/<id>/scratchpad.jsonl`<br>Merging fork findings never rewrites or corrupts the main record, and stays as durable as every other write → Routing every merged entry through `Scratchpad.append` | Exactly — each guarantee maps to one deliberate mechanism. |

### Feedback for every option (official)

**Q1** — You're building the hot tier's durable write and the warm tier's indexed query for `shift_monitor`. Which of the following choices are required to make the tiered-state foundation behave correctly across crashes and a…
- ✅ **A.** Use `os.replace` rather than `os.rename` to swap the tempfile over the target — Correct! `os.rename` raises `FileExistsError` on Windows when the destination exists; `os.replace` is the cross-platform call that overwrites it.
- ✅ **B.** Cap `recent_defect_hashes` with `max_length`, not the Pydantic v1 `max_items` — Correct! In Pydantic v2 `max_items` is silently ignored, so the cap never fires and the list accepts arbitrary sizes.
- ✅ **C.** Call `fsync` on the tempfile before `os.replace`, so the bytes are on disk before the rename — Correct! Without the `fsync`, a crash can leave the rename pointing at a file whose contents never reached disk.
- ❌ **D.** Filter the `defects` rows by timestamp in Python after `SELECT *` returns them — Not this one. The whole point of the warm tier is that the filter runs in SQL against the `(shift, ts)` index; Python-side filtering makes the index meaningless and the next exercise's tests catch it.
- ❌ **E.** Read the `EXPLAIN QUERY PLAN` result from `row[0]` to confirm the index is used — Not this one. The plan rows are `(id, parent, notused, detail)` — the index name lives in the `detail` column, not `row[0]`.

**Q2** — The push-work-down principle says cheap, deterministic work stays in code and the model is reserved for judgment. Of the tasks below, which ones belong in Python or SQL — *not* in a Claude call — in the `shift_monitor…
- ✅ **A.** Deciding which incoming defects are new versus already-seen — Correct! "Which of these are new?" is filtering/dedup — it belongs in SQL and `_new_hashes`, not a prompt.
- ✅ **B.** Counting how many high-severity defects appeared this week — Correct! Counting is cheap and exact in SQL and unreliable in the model.
- ✅ **C.** Selecting only the defect rows whose timestamp is after the last cutoff — Correct! That's the warm tier's filtered query — `gather_new_defects` passes it straight to SQL with no Python-side filtering.
- ❌ **D.** Writing the prose Summary and Recommended actions for the shift report — Not this one. Summarizing and recommending is exactly the judgment-and-language work the single Claude call exists to do.
- ❌ **E.** Interpreting whether a cluster of defects points to a likely root cause — Not this one. Interpretation and taste are what you keep in the model; that's the whole reason you make the one call.

**Q3** — A shift's manifest has five steps, none of them named `"complete"`. The last step's timestamp is *exactly* 30 minutes and 0 seconds before `now`. The recovery rule is:   if now - last_step.ts <= timedelta(min…
- ✅ **A.** `"resume"`, because the comparison is `<=` and 30:00 falls inside the window — Correct! `<=` includes the boundary, so exactly 30:00 is still "recent enough" to resume.
- ❌ **B.** `"fresh"`, because 30:00 is the threshold and the threshold itself is excluded — That would be true if the code used `<`. But it uses `<=`, so the boundary value belongs to resume — using `<` here is the classic off-by-one-second bug.
- ❌ **C.** `"fresh"`, because a manifest with five steps counts as complete — No — `complete` is true only when the last step's name is exactly `"complete"`. Five steps with no completion marker is an incomplete manifest.
- ❌ **D.** It raises an error, because `decide` can't compare a `datetime` difference to a threshold — No — `now - last_step.ts` is a `timedelta`, which compares cleanly against `timedelta(minutes=30)`.

**Q4 (Matching)** — official pairs:
- *Two forks share an identical starting point without coordinating* → **A `shutil.copyfile` of the hot state that leaves the base byte-identical** — A shared baseline comes from copying the hot state with `shutil.copyfile` and leaving the base file untouched.
- *Findings from one hypothesis never leak into another's record* → **A per-fork scratchpad at `data/forks/<id>/scratchpad.jsonl`** — Isolation comes from giving each fork its own namespaced scratchpad path under `forks_root / hypothesis_id /`.
- *Merging fork findings never rewrites or corrupts the main record, and stays as durable as every other write* → **Routing every merged entry through `Scratchpad.append`** — Non-destructive, uniformly-durable merge comes from re-appending each entry through `Scratchpad.append` rather than a raw file open.

### Reflection prompts

| # | Page | Answer status |
|---|---|---|
| R1 | Tiered State for Ephemeral Sessions | Derived (see the Exercise & Reflection Review above) |
| R2 | Push Work Down the Stack | Derived (see the Exercise & Reflection Review above) |
| R3 | Crash Recovery and Resume Decisions | Derived (see the Exercise & Reflection Review above) |
| R4 | Forking State for Hypothesis Exploration | Derived (see the Exercise & Reflection Review above) |
