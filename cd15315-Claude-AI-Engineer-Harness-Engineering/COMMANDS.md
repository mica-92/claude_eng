# Capstone commands, in order

Run these in a Linux terminal. Each block starts in the folder it needs. Paths are the real ones in this repo.

Shorthand used below:

```bash
ROOT="/voc/work/cd15315-Claude-AI-Engineer-Harness-Engineering"
S1="$ROOT/Build a Claims Intake Agent with a stop_reason-Driven Loop/exercises/03-dynamic-decomposition/solution"
S2="$ROOT/Engineer a Long-Conversation Context Strategy for a Retail Support Copilot/04-assemble-and-locate/solution"
S3="$ROOT/Configure Claude Code for a Multi-Surface Monorepo Team/04-plan-mode-and-explore-decision-doc/solution"
S4="$ROOT/Build a Multi-Shift Quality Monitoring System with Claude Orchestration/04-fork-scratchpad/solution"
EV=/voc/work/evidence
```

## 1. Install and test each system

Use `--without-pip` and `pip --python`, because this Python has no `ensurepip`. The `--python` flag must come before `install`.

```bash
for S in "$S1" "$S2" "$S3" "$S4"; do
  cd "$S" && rm -rf .venv && python3 -m venv --without-pip .venv
  pip --python .venv/bin/python install -q -e ".[dev]"
  .venv/bin/python -m pytest tests/ -v
done
```

Expected: System 1 = 30 passed. System 2 = 28 passed, 2 skipped (until step 3). System 3 = 35 passed. System 4 = 33 passed.

## 2. System 1: claims agent

```bash
cd "$S1"
mkdir -p "$EV/system1"
.venv/bin/python -m pytest tests/ -v > "$EV/system1/test-log.txt" 2>&1
.venv/bin/python -m claims_intake.run --all > "$EV/system1/run-stdout.txt" 2>&1
RUN=$(ls -td runs/*/ | head -1)
cp "$RUN/summary.md" "$EV/system1/summary.md"
cp "$RUN/traces/claim_01_kitchen_fire.jsonl" "$EV/system1/trace_claim_01.jsonl"
cp "$RUN/escalations.jsonl" "$EV/system1/escalations.jsonl"
```

## 3. System 2: context strategy

```bash
cd "$S2"
mkdir -p "$EV/system2"
.venv/bin/python -m retail_context.run --all > "$EV/system2/run-stdout.txt" 2>&1
RUN=$(ls -td runs/*/ | head -1)
cp "$RUN/budget.json" "$RUN/eval.jsonl" "$RUN/eval_control.jsonl" "$EV/system2/"
.venv/bin/python -m pytest tests/ -v > "$EV/system2/test-log.txt" 2>&1
```

## 4. System 3: Claude Code config

```bash
cd "$S3"
mkdir -p "$EV/system3"
.venv/bin/python -m pytest tests/ -v > "$EV/system3/test-log.txt" 2>&1
.venv/bin/python -m ecommerce_team_config . > "$EV/system3/validator-output.txt" 2>&1
cp -r .claude "$EV/system3/"
```

## 5. System 4: shift orchestrator

```bash
cd "$S4"
mkdir -p "$EV/system4" data
.venv/bin/python -m pytest tests/ -v > "$EV/system4/test-log.txt" 2>&1
.venv/bin/python -c "import json; from pathlib import Path; from shift_monitor.warm import WarmStore; w=WarmStore(Path('data/warm.sqlite')); w.initialize(); w.insert_many(json.load(open('fixtures/defects.json')))"
.venv/bin/python -m shift_monitor run-shift --shift C --warm-db data/warm.sqlite --since 2026-04-01T00:00:00Z --recorded-response fixtures/recorded_responses/shift_C_2026-04-30.json > "$EV/system4/run-shift-output.txt" 2>&1
cp data/hot_state.json data/shift_scratchpad.jsonl "$EV/system4/"
wc -c data/hot_state.json
```

Expected: `shift C: 17 new defects`, and `hot_state.json` about 965 bytes.

## 6. Local git commit (not pushed)

```bash
cd "$EV"
git init -q && git checkout -q -b main && git add -A
git -c user.name="$(git config --global user.name)" -c user.email="$(git config --global user.email)" commit -q -m "Add harness engineering capstone evidence and reflection brief

Co-Authored-By: Claude Haiku 5.5 <noreply@anthropic.com>"
```

## 7. GitHub CLI (optional, for pushing)

Install `gh` into your home directory:

```bash
mkdir -p ~/.local/bin && cd /tmp && curl -sSL -o gh.tgz https://github.com/cli/cli/releases/download/v2.63.2/gh_2.63.2_linux_amd64.tar.gz && tar -xzf gh.tgz && cp gh_2.63.2_linux_amd64/bin/gh ~/.local/bin/gh && ~/.local/bin/gh --version
```

Log in (choose GitHub.com and a personal account):

```bash
~/.local/bin/gh auth login
```

Then create a private repo and push the evidence folder:

```bash
cd "$EV"
~/.local/bin/gh repo create harness-engineering-capstone --private --source . --push
```
