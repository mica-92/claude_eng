# Capstone Project Guide — Harness Engineering with Claude and Claude Code

A runbook and brief-writing guide for Lesson 16. It is built from the course's project pages and rubric. Nothing here replaces the official README or `reflection-brief-template.md` in your workspace, so read those first. The template's exact questions are **not** in your export, which is why this guide is organized around the **rubric**, the thing your reviewer grades against.

> ⚠️ **Deadline check.** The classroom export shows "Project due on August 11, 2026", and that date has passed. Confirm your current deadline in the classroom.

## Contents

1. [What you're actually being graded on](#1-what-youre-actually-being-graded-on)
2. [Before you start: environment](#2-before-you-start-environment)
3. [Runbook: Tasks 1–5](#3-runbook-tasks-15)
4. [Organizing and submitting evidence (Tasks 6–7)](#4-organizing-and-submitting-evidence-tasks-67)
5. [Writing the reflection brief: a guide by rubric line](#5-writing-the-reflection-brief-a-guide-by-rubric-line)
6. [Cross-system synthesis cheat sheet](#6-cross-system-synthesis-cheat-sheet)
7. [Stand-out extensions](#7-stand-out-extensions)
8. [Troubleshooting](#8-troubleshooting)
9. [Final pre-submission checklist](#9-final-pre-submission-checklist)
10. [Brief outline you can copy and fill](#10-brief-outline-you-can-copy-and-fill)
11. [Defend-your-design drill](#11-defend-your-design-drill)
12. [What each system's evidence proves](#12-what-each-systems-evidence-proves)

---

## 1. What you're actually being graded on

You **do not write code**. The four systems are complete reference implementations (the final `solution/` of each course project). The reviewer checks two things:

1. **Evidence:** all four systems were built, run, and pass their tests.
2. **The brief:** it is accurate and **grounded in your own artifacts**. Cited numbers are cross-checked against what you submit.

There's no single correct set of numbers. Token counts, turn counts, and outcomes vary by model and input. **What matters is that your analysis matches what *your* runs produced.** A generic answer that would read the same for every learner **fails**.

| System | Course module | Folder (under `/workspace/`) | Tests |
|---|---|---|---|
| 1. Agentic loop (`claims_intake`) | Module 8 | `Build a Claims Intake Agent with a stop_reason-Driven Loop/exercises/03-dynamic-decomposition/solution/` | 30 |
| 2. Context strategy (`retail_context`) | Module 9 | `Engineer a Long-Conversation Context Strategy for a Retail Support Copilot/04-assemble-and-locate/solution/` | 30 |
| 3. Claude Code config (`ecommerce_team_config`) | Module 14 | `Configure Claude Code for a Multi-Surface Monorepo Team/04-plan-mode-and-explore-decision-doc/solution/` | 35 |
| 4. Layer 3 orchestrator (`shift_monitor`) | Module 15 | `Build a Multi-Shift Quality Monitoring System with Claude Orchestration/04-fork-scratchpad/solution/` | 33 |

The capstone materials (`README.md`, `reflection-brief-template.md`) are in `Project-Harness Engineering with Claude and Claude Code/`.

---

## 2. Before you start: environment

| Requirement | Detail |
|---|---|
| Python | **3.11+** (`python --version`) |
| API key | Needed for Systems 1, 2, and 4 (live). **System 3 needs none.** System 4 can run **offline** with a recorded response |
| Vocareum key | `export ANTHROPIC_API_KEY="voc-..."` **and** `export ANTHROPIC_BASE_URL="https://claude.vocareum.com"`. Without the base URL, a `voc-` key goes to `api.anthropic.com` and returns **401** |
| Virtual envs | **One venv per system.** Two systems pin different `anthropic` versions (**0.39.0** and **0.69.0**) |
| Cost | About **$1–$5** total for live runs on the default models |
| Windows | Use WSL, or activate with `.venv\Scripts\activate` |

**Key check** (with a venv active):

```bash
python -c "import os; print('key set:', bool(os.environ.get('ANTHROPIC_API_KEY')), '| base_url:', os.environ.get('ANTHROPIC_BASE_URL'))"
```

> 💡 **Tip:** start a `notes.md` now. Each time you run something, paste the command, the run ID or timestamp folder, and the key numbers. You'll cite these in the brief, and reconstructing them later is painful.

---

## 3. Runbook: Tasks 1–5

### Task 1: Build and verify all four environments

Repeat for each system directory:

```bash
cd "<system-directory>"
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
pytest tests/ -v 2>&1 | tee test-log.txt     # keep the log as evidence
deactivate
```

| System | Expected now |
|---|---|
| 1 | 30 passed |
| 2 | **28 passed, 2 skipped**. *Normal.* The last two tests read the output of a run, so you re-run them in Task 3 |
| 3 | 35 passed |
| 4 | 33 passed |

📝 **Record:** any environment failure you hit and how you fixed it (Task 1 asks you to document these).

### Task 2: Run the agentic loop (System 1)

```bash
python -m claims_intake.run --all
```

**Expect:** `runs/<timestamp>/` containing `summary.md`, `traces/`, `queues/*.jsonl`, and `escalations.jsonl`, exit code 0. Every claim **routes or escalates**. The reference run had 7 routed and 1 escalated, but your split may differ.

**Capture:** `summary.md` plus **one trace**. The best choice is `traces/claim_03_water_damage.jsonl`, because it shows `tool_use` turns continuing, a `request_clarification` turn (dynamic decomposition), and the final `end_turn`.

📝 **Record:** the run timestamp, the routed/escalated counts, which claim escalated and its confidence, and the turn count and `stop_reason` sequence for your chosen trace.

### Task 3: Run the context strategy (System 2)

```bash
python -m retail_context.run --all
pytest tests/ -v 2>&1 | tee test-log.txt    # now 30 passed; this is System 2's test evidence
```

**Capture from `runs/<run_id>/`:** `budget.json`, `eval.jsonl`, `eval_control.jsonl`. `context.md` is useful too.

| Check | Pass condition |
|---|---|
| `budget.json` | `reduction_pct` **≥ 50**; `per_section_tokens` sum to `assembled_tokens` |
| `eval.jsonl` | **≥ 5 of 6** PASS |
| `eval_control.jsonl` | **≥ 1 regression**, normally **Q6** (its `in_progress` token lives only in the case-facts block), often Q1 too |

📝 **Record:** baseline tokens, assembled tokens, reduction %, per-section counts, the methodology string, eval pass count, and which questions regressed in the control.

### Task 4: Validate the Claude Code config (System 3)

```bash
python -m ecommerce_team_config .     # expect: OK, exit 0
echo "exit code: $?"
```

**Capture:** the `OK` output and the `.claude/` structure, for example `find .claude -type f | sort`, plus excerpts showing:

- the `@.claude/standards/...` import lines in `CLAUDE.md`
- the `paths:` glob frontmatter in `.claude/rules/*.md`
- the `/review` command (`.claude/commands/review.md`) with its read-only `allowed-tools`
- the skill's `context: fork` and `allowed-tools` lines in `.claude/skills/deploy-check/SKILL.md`

### Task 5: Run the orchestrator (System 4)

```bash
# 1) Seed the warm tier once
python -c "import json; from pathlib import Path; from shift_monitor.warm import WarmStore; w=WarmStore(Path('data/warm.sqlite')); w.initialize(); w.insert_many(json.load(open('fixtures/defects.json')))"

# 2) Run a shift offline against the recorded response
python -m shift_monitor run-shift --shift C --warm-db data/warm.sqlite \
  --since 2026-04-01T00:00:00Z \
  --recorded-response fixtures/recorded_responses/shift_C_2026-04-30.json

# 3) Evidence of the size budget
wc -c data/hot_state.json        # or: ls -l data/hot_state.json
```

**Expect:** `shift C: 17 new defects` (17 of 40 in the warm tier), a printed summary, `hot_state.json` updated and **under ~5 KB**, and one new line in `shift_scratchpad.jsonl`.

📝 **Record:** the defect count returned (17) vs. the warm-tier total (40), the `hot_state.json` byte size, and the scratchpad line.

---

## 4. Organizing and submitting evidence (Tasks 6–7)

```text
submission.zip            ← no wrapper folder; these sit at the top level
├── system1/   test-log.txt · summary.md · traces/claim_03_water_damage.jsonl
├── system2/   test-log.txt (30 passed) · budget.json · eval.jsonl · eval_control.jsonl
├── system3/   test-log.txt · validator-output.txt (OK) · claude-structure.txt (+ excerpts)
├── system4/   test-log.txt · shift-output.txt · hot_state-size.txt
└── reflection-brief.md      (your completed copy of reflection-brief-template.md)
```

Make sure each test log is **identifiable to its system**: the file path or header must be visible. Putting the logs in per-system folders, and starting each with the command you ran, handles this.

---

## 5. Writing the reflection brief: a guide by rubric line

**The citation rule:** every answer cites at least one concrete artifact from *your* runs, such as a run ID, file path, token count, test count, or claim outcome.

The template below works for any answer:

> **Claim** (what the design does) → **Evidence** (your artifact and number) → **Why** (the design reason, in course vocabulary) → **Trade-off / alternative rejected**.

The **⟨angle brackets⟩** below mark where your own numbers go. Never paste these skeletons unfilled.

### System 1: Agentic loop

**Where termination is decided (by file and function).** It is decided in `claims_intake/loop.py`, in `run(...)`: the `while True:` body returns only when `response.stop_reason == "end_turn"`, continues on `"tool_use"`, and raises `UnexpectedStopReason` for anything else.
*Evidence:* "In run ⟨timestamp⟩, trace `⟨claim⟩.jsonl` shows turns 1–⟨n−1⟩ with `stop_reason: tool_use` and turn ⟨n⟩ with `end_turn`."

**One anti-pattern the loop avoids.** Pick one and explain it:

- *Integer-literal iteration cap.* There's no `for _ in range(N)`. A configuration-sourced `Budget` caps tokens and wall-clock time instead. Enforced by `test_no_integer_literal_iteration_cap_in_loop`.
- *Natural-language termination.* There's no `"done" in text`. Enforced by `test_no_string_membership_against_text_in_loop`.
- *Python branching on `claim_type`.* Enforced by `test_no_claim_type_equality_branching_in_package`.

**Good extra evidence:** your `claim_03` trace's clarification turn shows **dynamic decomposition**, a step no plan specified. Your escalated claim's confidence shows the **terminal choice made by the model** through the prompt's 0.6 rule, not by a Python `if`.

### System 2: Context strategy

**What was summarized, what was kept verbatim, and why, with your numbers.**

- **Summarized:** the two **resolved** threads (refund, subscription), using the structured outcome → 3–6 facts → resolution prompt at ≤ 500 tokens. *Why:* their facts have settled, and they sit in the middle, where attention is weakest anyway.
- **Kept verbatim:** the **active** payment-update thread, byte-exact at the bottom edge. *Why:* any live detail may matter (the AVS mismatch wording, the new card's last four).
- **Pinned:** the 12-field **Case Facts** block at the top edge. *Why:* exact status tokens such as `in_progress` don't survive summarization.
- **Pruned in code:** 57 → 5 `lookup_order` fields, deterministic, with no model call.

*Evidence skeleton:* "Baseline ⟨B⟩ → assembled ⟨A⟩ tokens (⟨R⟩% reduction, methodology: ⟨string⟩). Per-section counts were case facts ⟨x⟩, refund ⟨y⟩, subscription ⟨z⟩, active ⟨w⟩. `eval.jsonl` passed ⟨k⟩/6, and in `eval_control.jsonl` Q6 regressed, which shows the block carries a fact nothing else does."

### System 3: Claude Code config

**Why a path-scoped rule beats a directory-level CLAUDE.md for conventions that span the codebase.** A glob such as `**/*.test.tsx` **cuts across directory trees**. `src/components/Cart/Cart.test.tsx` loads both `react.md` and `tests.md`. A directory `CLAUDE.md` covers only its own subtree, so "test files everywhere" would mean copying the rule into every folder.
*Evidence:* quote your `tests.md` frontmatter and the validator `OK`.

**Why the skill runs in a forked context.** `/deploy-check` is **on-demand, verbose, and task-specific**. `context: fork` keeps the file lists, diff parsing, and CI lookups in a sub-agent, and only the structured pass/fail verdict returns to the main session. It's the skill-layer analog of *Branching Reality* / `fork_session`. Mention that its read-only `allowed-tools` make "never modifies files" true **by construction**.

### System 4: Orchestrator

**Resume vs. fresh, and the threshold.** `recovery.decide` follows three branches: no steps → fresh; last step `"complete"` → fresh; incomplete **and** the last step ≤ `STALE_RESUME_THRESHOLD_MINUTES = 30` old → **resume**; otherwise fresh, with the prior findings injected as a summary. Thirty minutes is about 1/16 of an 8-hour shift, so a resume stays inside the same shift's working set. The comparison is `<=`, so exactly 30:00 resumes.

**How a forked investigation stays isolated.** `shutil.copyfile` creates a byte-identical baseline under `forks/<id>/` and leaves the base untouched. Each fork has its own scratchpad at `data/forks/<id>/scratchpad.jsonl`, and `merge_findings` re-appends entries through `Scratchpad.append`, which is non-destructive and fsync'd.

*Evidence skeleton:* "Shift C processed ⟨17⟩ of ⟨40⟩ defects through the SQL filter (`defects_since`). `hot_state.json` was ⟨N⟩ bytes, under the 5,120-byte budget."

### Verification: one behavior a test guarantees that one run can't reveal

Pick one and explain why a single run couldn't show it:

| Test-guaranteed behavior | Why one run won't reveal it |
|---|---|
| The AST audits (System 1) reject decision logic in Python | They inspect **code paths a run never executes** |
| `recovery.decide` at exactly 30:00 returns resume (System 4) | A boundary case that a normal run almost never hits |
| `test_mid_write_read_reveals_prior_complete_lines` (System 4) | Durability only shows up **under a crash** |
| The double-terminal guard (System 1) | Only matters when the model misbehaves, which is rare in one run |
| The active segment is byte-exact (System 2) | A paraphrased active block can still *look* fine to a human reader |
| The validator rejects bare `Bash` (System 3) | Nothing goes wrong until someone runs a destructive command |

---

## 6. Cross-system synthesis cheat sheet

### Locating the three layers (Model, Harness, Orchestration) in named files

The rubric asks you to name a file for each layer. These suggested mappings follow the course's framing. Verify each file in your own workspace before citing it.

| Layer | What it is | A file you can cite |
|---|---|---|
| **Model** | The call to Claude and its decision signal | System 1 `claims_intake/loop.py` → `client.messages.create(...)` and `response.stop_reason`; System 4 `shift_monitor/client.py` (`AnthropicClaudeClient.complete`) |
| **Harness** | The code around one agent: loop, tools, context, config | System 1 `claims_intake/loop.py` + `tools.py`; System 2 `retail_context/assemble.py` / `compressor.py`; System 3 `.claude/` |
| **Orchestration** (Layer 3) | Scheduling sessions, state across sessions, recovery, forking | System 4 `shift_monitor/pipeline.py` (`run_shift`), `recovery.py`, `fork.py` |

### Deterministic enforcement vs. prompt-based guidance

| Deterministic (code or config *guarantees* it) | Prompt-based (the model is *asked* to) |
|---|---|
| `stop_reason` triage plus AST audits (S1) | Route vs. escalate at confidence ≥ 0.6 in `SYSTEM_PROMPT` (S1) |
| `enum` / `minItems: 2` in tool schemas (S1) | "NO_RESPONSE means commit or escalate; don't re-ask" (S1) |
| The pruner with no `anthropic` import; the strict three-way guard (S2) | Compression structure and the ≤ 500-token instruction (S2) |
| `allowed-tools` allowlists; the validator (S3) | The `/review` taxonomy, interview pattern, and examples (S3) |
| Hot-state byte budget; one-call assertion; `<=` threshold (S4) | The rich prompt's requested report format (S4) |

**The point to make:** the course puts **guarantees** in code or config wherever possible and uses prompts for **judgment**. Cite one example of each from your runs.

### Context management: one conversation (S2) vs. across sessions (S4)

| | System 2 | System 4 |
|---|---|---|
| Problem | One long conversation grows too large | Many ephemeral sessions need continuity |
| Technique | Prune, pin, compress, position | Tiered state, SQL pre-filter, one call per shift |
| What persists | The Case Facts block (top edge) | `hot_state.json` (< 5 KB) + scratchpad |
| Your numbers | ⟨baseline → assembled, R%⟩ | ⟨17 of 40 defects⟩, ⟨N bytes⟩ hot state |
| Shared idea | **Send the model only what needs judgment, and keep exact facts in structured form** | |

---

## 7. Stand-out extensions

These are optional. Each one gives you **more original evidence** to cite.

1. **Two models on System 1.** `--model claude-sonnet-4-6` vs. the Haiku baseline. Compare turns, escalation rate, and cost.
2. **Break something on purpose.** Strip the case facts (S2), or feed S1 a deliberately ambiguous claim, and document how it degrades.
3. **Run the fork path end to end (S4).** Fork H1/H2, write findings, merge, then prove isolation by content and show the main scratchpad's prefix is unchanged.
4. **Map a system to a new use case** you know.
5. **Re-frame one system for your industry**, and note what changes in the tools, context strategy, or state design.

> ⚠️ Model IDs are time-sensitive. Confirm the current Sonnet and Haiku IDs available on your key before running comparisons.

---

## 8. Troubleshooting

| Symptom | Fix |
|---|---|
| `401 Unauthorized` | A `voc-` key without `ANTHROPIC_BASE_URL=https://claude.vocareum.com` |
| Import or version errors across systems | You reused one venv. Create **one venv per system** (`anthropic` 0.39.0 vs. 0.69.0) |
| System 2 shows 28 passed, 2 skipped | Expected before the first run. Run `--all`, then re-test |
| System 2 control **doesn't** regress | The `# Case Facts` header isn't exact, so the stripper didn't find it (reference code shouldn't do this; re-run cleanly) |
| System 4 returns 0 defects | The warm tier wasn't seeded, or the `--since`/`--warm-db` path is wrong |
| System 1 shows `BudgetExceeded` | The model is re-asking clarifications. Check the prompt and model; re-run |
| Validator not found | Run `pip install -e ".[dev]"` inside System 3's venv; use `python -m ecommerce_team_config .` |

---

## 9. Final pre-submission checklist

- [ ] Test logs: **30 / 30 / 35 / 33**, each clearly labeled by system
- [ ] S1: `summary.md` + a trace with per-turn `stop_reason` (`tool_use` … `end_turn`)
- [ ] S2: `budget.json` (≥ 50%), `eval.jsonl` (≥ 5/6), `eval_control.jsonl` (≥ 1 regression)
- [ ] S3: validator `OK` (exit 0) + the `.claude/` structure and excerpts
- [ ] S4: shift output (17 of 40) + `hot_state.json` size (< ~5 KB)
- [ ] Evidence in `system1/` … `system4/` at the zip's top level, with no wrapper folder
- [ ] Brief: **every** answer cites your own artifact. The three layers are located in files. Deterministic vs. prompt examples are given. S2 vs. S4 context management is compared with numbers from both
- [ ] Re-read the brief for any ⟨placeholder⟩ left unfilled

---

## 10. Brief outline you can copy and fill

> Use the **official `reflection-brief-template.md`** as your file. Its prompts take priority. This outline only makes sure you cover every rubric line. Replace every ⟨…⟩ with **your** numbers.

```markdown
# Reflection Brief — ⟨your name⟩

## Run log (what I cite below)
| System | Run ID / folder | Key numbers |
|---|---|---|
| 1 Agentic loop | runs/⟨timestamp⟩ | ⟨n⟩ routed, ⟨n⟩ escalated; trace ⟨claim⟩ = ⟨n⟩ turns |
| 2 Context strategy | runs/⟨id⟩ | baseline ⟨B⟩ → ⟨A⟩ tokens (⟨R⟩%); eval ⟨k⟩/6; control regressed: ⟨Q6…⟩ |
| 3 Claude Code config | — | validator OK (exit 0); 35 passed |
| 4 Orchestrator | shift C | ⟨17⟩/⟨40⟩ defects; hot_state.json = ⟨N⟩ bytes |

## Part 1 — Each system
### System 1: Agentic loop
- Where termination is decided: `claims_intake/loop.py` → `run()` … (cite trace line ⟨…⟩)
- Anti-pattern avoided: ⟨…⟩, enforced by `⟨test name⟩`
- Dynamic decomposition seen in: ⟨claim_03 trace, turn ⟨n⟩⟩

### System 2: Context strategy
- Summarized: ⟨resolved threads⟩ (⟨x⟩ and ⟨y⟩ tokens) because …
- Kept verbatim: ⟨active thread⟩ (⟨w⟩ tokens) because …
- Pinned: Case Facts (⟨z⟩ tokens) because … → control lost ⟨Q6⟩

### System 3: Claude Code config
- Path rule vs directory CLAUDE.md: ⟨tests.md glob⟩ cross-cut example …
- Why the skill is forked: … (quote `context: fork` and `allowed-tools` lines)

### System 4: Orchestrator
- SQL pre-filter: ⟨17 of 40⟩ via `defects_since`
- Hot state budget: ⟨N⟩ bytes < 5,120
- Resume vs fresh: `recovery.decide` … threshold 30 min because …
- Fork isolation: copyfile + per-fork scratchpad + Scratchpad.append …

## Verification
- One behavior a test guarantees that a single run can't show: ⟨…⟩ (`⟨test file::name⟩`)

## Part 2 — Synthesis
- Three layers: Model → `⟨file⟩`; Harness → `⟨file⟩`; Orchestration → `⟨file⟩`
- Deterministic vs prompt-based: ⟨example + artifact⟩ vs ⟨example + artifact⟩
- Context management, S2 vs S4: ⟨R⟩% reduction within one conversation vs ⟨N⟩-byte state across sessions …

## (Optional) Stand-out extension
- ⟨what I ran, numbers, what I learned⟩
```

---

## 11. Defend-your-design drill

Practice answering these out loud before you write. Each answer should name **a design reason** and **one of your artifacts**.

| # | Question a reviewer might ask | The design reason to give | Cite |
|---|---|---|---|
| 1 | Why not stop the loop when the reply says "done"? | Text isn't a control signal; only `end_turn` means finished. An AST audit blocks text checks | Your trace's final `end_turn` line; `test_no_string_membership_against_text_in_loop` |
| 2 | Why no `max_turns = 25`? | A turn cap hides runaway loops. A config `Budget` (tokens and time) is the safety net | `test_no_integer_literal_iteration_cap_in_loop` |
| 3 | Why does the model, not Python, choose escalation? | A Python branch would take the decision away from the model; the threshold lives in the prompt | Your escalated claim and its confidence in `escalations.jsonl` |
| 4 | Why return tool errors instead of raising them? | The model can only adapt to errors it can read | A `tool_result` with `is_error` (if one appears in your trace) or `test_tools.py` |
| 5 | Why prune in code, not with the model? | The kept set is a fixed decision: free, instant, identical every run | The no-import test; 5 of 57 fields |
| 6 | Why keep the active thread byte-exact? | Every live detail may matter; it sits next to the next user turn | The byte-exact test plus your active-section token count |
| 7 | How do you know the case-facts block matters? | The control run without it regresses | `eval_control.jsonl` Q6 FAIL |
| 8 | Why rules with globs instead of `src/api/CLAUDE.md`? | Globs cut across directories (test files everywhere) | `tests.md` frontmatter |
| 9 | Why is `/review` read-only "by construction"? | Only the allowlist enforces it; body instructions don't | The `allowed-tools` block, with no bare `Bash` |
| 10 | Why fork the deploy check? | Verbose on-demand output stays out of the main session | `context: fork` in `SKILL.md` |
| 11 | Why only one Claude call per shift? | A cost contract; deterministic work happens in SQL | Shift output; `call_count == 1` test |
| 12 | Why a 5 KB hot state? | It forces filtering into SQL instead of dumping history into every prompt | Your `hot_state.json` byte size |
| 13 | Why resume within 30 min but start fresh after? | After that the working set has moved on; a fresh call with a summary is cheaper and better | `recovery.py` constant plus the boundary test |
| 14 | How can forks not contaminate each other? | Separate copies, separate scratchpads, one durable merge path | `test_two_forks_produce_independent_scratchpads` |
| 15 | What's common to Systems 2 and 4? | Send the model only what needs judgment; keep exact facts structured | ⟨R⟩% (S2) vs ⟨N⟩ bytes and 17/40 (S4) |

---

## 12. What each system's evidence proves

| Artifact | Proves | The rubric line it satisfies |
|---|---|---|
| S1 `summary.md` | Every claim terminated in a route or escalation | "claims processed end-to-end" |
| S1 trace `.jsonl` | `tool_use` continues the loop and `end_turn` ends it, turn by turn | "turn-by-turn `stop_reason` values" |
| S2 `budget.json` | Measured reduction ≥ 50%; one counter (sections sum to total) | "at least 50% smaller" |
| S2 `eval.jsonl` | The smaller context still answers ≥ 5/6 questions | "answers at least 5 of 6" |
| S2 `eval_control.jsonl` | Removing case facts breaks at least one question | "at least one question regressing" |
| S3 validator `OK` | The configuration is structurally valid | "validator … OK, exit code 0" |
| S3 `.claude/` excerpts | `@` imports, glob rules, project command, forked read-only skill | "Submitted evidence shows …" |
| S4 shift output | Only the SQL-filtered slice (17 of 40) was processed | "SQL-filtered slice … rather than full history" |
| S4 `hot_state.json` size | State stays within budget after a run | "under ~5 KB" |
| All four test logs | 30 + 30 + 35 + 33 passing, labeled by system | "Verify each project against its automated test suite" |
