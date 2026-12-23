# Reflection Brief — Harness Engineering Capstone

**Name:** [to be filled in by you]
**Date:** 2026-12-15

Every answer cites an artifact from my own runs. Evidence folders are in `/voc/work/evidence/system1` through `system4`. Run IDs: System 1 `runs/20261215_174256`, System 2 `runs/20261215-174408`, System 4 shift C (seeded warm tier, 40 defects).

**Environment**

- Model(s): `claude-haiku-5-5` (from `summary.md` header, System 1)
- OS / Python: Linux 4.19 (gVisor), Python 3.10.14
- Approx. API spend: System 1 **$0.0207** (`summary.md`, "total estimated cost"). System 2 was not priced by its run (about 11 model calls: 1 case-facts extraction, 2 compressions, 6 eval, 2 control). System 4 was not priced; `run-shift` calls `client.complete` once (`shift_monitor/pipeline.py:99`), and I did not confirm whether the recorded response avoided a live call.

**Test results before running demos:** System 1: 30 passed. System 2: 28 passed, 2 skipped; after its run, 30 passed. System 3: 35 passed. System 4: 33 passed. Logs are in each `test-log.txt`.

---

## Part 1 — Per-system

### System 1 — Agentic loop

1. **Loop control.** Trace `claim_01_kitchen_fire.jsonl` shows stop_reasons `tool_use` (turn 1), `tool_use` (turn 2), `tool_use` (turn 3), `end_turn` (turn 4). The decision is in `claims_intake/loop.py`: line 103 returns when `response.stop_reason == "end_turn"`, line 113 continues when it is `"tool_use"`, and any other value raises `UnexpectedStopReason` (around line 131). The turn 3 call was `route_to_adjuster` (queue `property_damage`), a terminal tool whose description tells the model to stop with `end_turn` after it.

2. **Anti-pattern.** `test_no_integer_literal_iteration_cap_in_loop` checks that the loop has no hard-coded turn limit used as the exit condition. My run shows why this matters: four claims took 5 turns to reach `end_turn` (claim_03, claim_06, claim_07, claim_08 in `summary.md`). A cap of 4 would have cut those four off before routing or escalating, leaving them with no outcome. Using `stop_reason` means the loop ends when the model is done, not after a fixed count.

3. **Tool design.** `route_to_adjuster` and `escalate_to_human` are both marked "TERMINAL TOOL" and have thresholds that split them: route when confidence is at least 0.6, escalate when it is below 0.6 after clarification (`claims_intake/tools.py`, around lines 129–156). In my run, claim_06 had confidence 0.4 and was escalated with three candidate types (`escalations.jsonl`), which shows the boundary held. The structured error envelope (`tools.py` lines 7–8: `is_error`, `error_category` of `transient` or `permanent`) lets the agent retry transient failures and stop on permanent ones. I did not see an error in this run, so I can't show that behavior from output.

4. **Your numbers.** claim_01: 4 turns, 18,384 input and 1,372 output tokens, $0.0025, 7.7 s, routed to `property_damage`. claim_06 (escalated): 5 turns, 22,468 input and 1,953 output tokens, $0.0032, with 1 clarification. I could not find the README sample numbers in the `solution/` folder, so I cannot make a direct comparison. The difference within my run is clear: claim_01 had enough facts to route with no clarification, while claim_06 needed one clarification round and a longer conversation before escalating.

### System 2 — Context strategy

5. **The reduction.** `budget.json`: baseline 52,347 tokens, assembled 22,812, reduction **56.42%** (above the 50% target). Per section: `case_facts` 270, `resolved_refund` 596, `resolved_subscription` 593, `active` 21,374. The active segment is 93.7% of the assembled context. It stays verbatim because it holds the live turns, and the test `test_active_segment_byte_exact` passed on the source. Summarizing it would change the exact text the next answer depends on.

6. **Summarize vs preserve.** Resolved issues are summarized: the refund segment went from 16,357 input tokens to a 596-token block, and the subscription segment from 15,836 to 593 (`budget.json` `compression_api`). The active segment and the case-facts block are kept exact. Case facts are a fixed-key structured block (270 tokens), so IDs and status tokens survive compression. `test_assemble_section_order_exact` checks the section order.

7. **Facts block.** Full run: `eval.jsonl` passed 6/6. Control (case facts removed) passed 1 of 2: Q1 (refund amount $22.14) still passed because the resolved summary kept it. Q6, which asks for the exact status token `payment_update_status: in_progress`, **regressed** and the model answered "unknown" (`eval_control.jsonl`). The control shows that the structured block is what carries exact tokens that a summary paraphrases. The control is not a statistical test: one run shows the regression once, not every time.

### System 3 — Claude Code config

8. **Path-scoped rules.** `.claude/rules/react.md` frontmatter:
   ```
   paths:
     - "src/components/**/*"
     - "src/pages/**/*"
   ```
   A directory-level CLAUDE.md applies to everything below it. A glob-scoped rule applies to matching files wherever they sit, so a React convention fires for `src/pages/x` and `src/components/y` without being duplicated into two CLAUDE.md files. `test_ac_02_04_react_file_matches_only_react_rule` passed, which confirms the glob matches only React files.

9. **Forked skill.** `.claude/skills/deploy-check/SKILL.md` has `context: fork` and `allowed-tools` limited to `Read`, `Grep`, `Glob`, and `Bash(git status/diff/log:*)`. Forking runs the checks in a sub-agent that returns one pass/fail summary, so the main session does not fill with command output. Read-only tools mean the check cannot push, deploy, or edit. Without `fork`, the intermediate diffs and logs would land in the main context. Without the allowlist, a check could change the repo it is supposed to validate. I verified the frontmatter (`test_ac_04_02`, `test_ac_04_03`) but did not run the skill itself.

10. **Scope.** Validator output: `OK` (exit 0). Project-level examples in this config: `CLAUDE.md`, `.claude/standards/*.md`, `.claude/commands/review.md`, `.claude/rules/*.md`. User-level example, from the root `CLAUDE.md` line 12–15: `~/.claude/commands/` and a personal `/morning` summary command, which the file says are "not shared via version control." The validator checks that the file names both scopes and says user-level is not versioned (`ecommerce_team_config/__main__.py` lines 67–69).

### System 4 — Orchestration

11. **Push work down.** The warm tier holds **40** defects (`fixtures/defects.json`, 40 rows). `run-shift --shift C --since 2026-04-01T00:00:00Z` returned **17** new defects (`run-shift-output.txt`: "shift C: 17 new defects"). The query is `defects_since` in `shift_monitor/warm.py` (line ~75), `SELECT * FROM defects WHERE ts > ? ORDER BY ts DESC LIMIT ?`, which uses the `idx_defects_ts` index (line 20). The filter runs in SQL; `test_gather_new_defects_has_no_python_side_filtering` passed. The model sees only the rows the query returns, never the full 40-row history.

12. **Crash recovery.** `shift_monitor/recovery.py` sets `STALE_RESUME_THRESHOLD_MINUTES = 30`. `decide()` returns `fresh` when the manifest is empty or the last step is complete, `resume` when the last step is at most 30 minutes old, and `fresh` otherwise. The truth-table tests cover the boundary: 30 minutes → resume, 31 minutes → fresh. A resume replays a partial run against data that may have changed since, so a fresh start with a summary injected from the last completed shift (`hot_state.json`) is often more reliable. I did not run an actual crash in this environment; the decision logic is verified by the tests.

13. **Small state.** `data/hot_state.json` is **965 bytes** after shift C (`wc -c`), well under the ~5 KB target. It carries 17 defect hashes (the test `test_hotstate_rejects_more_than_20_hashes` enforces a cap of 20) plus a summary and alerts. This is run once per shift, indefinitely. Without a byte budget, each shift would add to the state, the prompt would grow, and cost would rise with every shift. The cap keeps the cost flat.

---

## Part 2 — Synthesis

14. **Three layers.**
    → **Model:** `claude-haiku-5-5` (`summary.md` header, System 1). It decides which tool to call and when to stop, and its stop_reason drives System 1's loop.
    → **Harness:** `claims_intake/loop.py` (lines 103 and 113 enforce termination and tool dispatch) and the System 3 config in `.claude/` (rules, command, and a forked skill with an allowlist). These wrap the model in code and configuration.
    → **Orchestration:** `shift_monitor/pipeline.py` `run_shift` with `recovery.py` and `hot_state.json`. It runs each shift as a fresh session, reads the state, and decides whether to resume or start fresh.

15. **Deterministic vs prompt.** Deterministic: `loop.py` ends the loop only on `end_turn`, and raises on any other stop_reason; System 4's `hot_state.json` is capped at 20 hashes and 965 bytes. Prompt-guided: the 0.6 confidence threshold appears only in the tool descriptions, so the model enforces it. In my run, claim_06 at confidence 0.4 was escalated, so the model followed it. Code is the right choice when a rule must hold every time (termination, size, the read-only allowlist). A prompt fits judgment that code can't express (how confident the classification is, how to word a shift summary).

16. **Context, two faces.** System 2 (within one session) compressed 52,347 tokens to 22,812 (56.42%) by summarizing resolved issues and keeping the active segment exact. System 4 (across sessions) kept 40 defects in SQL and returned 17 for the current shift, with 965 bytes of state carried forward. Same principle: keep the working set small and fetch or summarize the rest. The mechanism differs. System 2 compresses text it already has. System 4 stores everything outside the prompt and retrieves by query, carrying only a hash list and a summary across sessions.

17. **Reliability you can't see in one run.** `test_assemble_section_order_exact` and `test_active_segment_byte_exact` guarantee that the active segment is unchanged and the sections are in order. A single successful run would show a plausible 56% reduction and a correct-looking answer even if the active segment had been reworded slightly, because the answers would still pass. The byte-exact test catches that. It matters before shipping because the answers are checked by the model itself, not by a human reading the context.

18. **Blast radius.** System 4. Its tools are limited to reading the warm store and writing `hot_state.json` and the scratchpad. The model writes the summary that the next shift reads, so a wrong summary (for example, a false "lot quarantine recommended") would carry into the next run. The shift C summary in my run says "Lot quarantine recommended" and sets alerts to ALARM. Those are model outputs I did not check against the SQL counts. Kill switch: stop `run-shift`, and restore or delete `data/hot_state.json`, which is small and can be rebuilt from the warm store. I did not verify whether `run-shift` writes to the warm store.

---

## Part 3 — Honest assessment

19. **What broke.** `python3 -m venv .venv && pip install` failed: this Python 3.10.14 has no `ensurepip` module, so venv creation errored, and `pytest` was not found afterward. My first attempt also left partial `.venv` folders. Fix: `python3 -m venv --without-pip .venv`, then `pip --python .venv/bin/python install -e ".[dev]"` (the `--python` flag has to come before `install`). After that all four suites ran at the expected counts. This was an environment issue, not a code issue.

20. **What you'd change.** System 4's shift summary is written by the model and passed to the next shift without a check. In my run the summary said "3 high + 2 medium" defects on capacitor-bank-C-7. I did not check those counts against the 17 rows the query returned, and nothing in the pipeline does either. I would add a check that the numbers in `current_shift_summary` match the rows returned by `defects_since` before writing `hot_state.json`. That would catch a wrong count before it carries into the next shift.
