# Module 05 · Enforce Agent Compliance with Deterministic Hooks (Python · Anthropic SDK)

**At a glance:** 10 pages · 0 videos · 3 demos + 3 exercise/solution pairs (50-test suite per course) · 0 checkpoints · answer status: n/a (reflection prompts answered as Derived)

> Source: Udacity *AI Engineering with Claude* — section 4 of 4, *Bounded Autonomy and Guardrails with Claude and Claude Code*. Lesson text is reproduced from the course export for personal study; review sections and derived answers are study-kit additions, not Udacity or Anthropic content. UI chrome, workspace launchers, and photos removed.

## Contents

- [1. Introduction to Enforcing Agent Compliance with Deterministic Hooks](#1-introduction-to-enforcing-agent-compliance-with-deterministic-hooks)
- [2. Programmatic Enforcement with a Hook Engine](#2-programmatic-enforcement-with-a-hook-engine)
- [3. Exercise: Enforce a KYC Prerequisite in Code, Not the Prompt](#3-exercise-enforce-a-kyc-prerequisite-in-code-not-the-prompt)
- [4. Solution: Enforce a KYC Prerequisite in Code, Not the Prompt](#4-solution-enforce-a-kyc-prerequisite-in-code-not-the-prompt)
- [5. PostToolUse Normalization of Heterogeneous Data](#5-posttooluse-normalization-of-heterogeneous-data)
- [6. Exercise: Normalize Messy Tool Output Before the Model Reads It](#6-exercise-normalize-messy-tool-output-before-the-model-reads-it)
- [7. Solution: Normalize Messy Tool Output Before the Model Reads It](#7-solution-normalize-messy-tool-output-before-the-model-reads-it)
- [8. Intercepting and Redirecting a Policy Violation](#8-intercepting-and-redirecting-a-policy-violation)
- [9. Exercise: Intercept the Risky Transfer and Prove Hooks Beat Prompts](#9-exercise-intercept-the-risky-transfer-and-prove-hooks-beat-prompts)
- [10. Solution: Intercept the Risky Transfer and Prove Hooks Beat Prompts](#10-solution-intercept-the-risky-transfer-and-prove-hooks-beat-prompts)
- [Exercise & Reflection Review](#exercise--reflection-review)
- [Answer Key](#answer-key)

---

## 1. Introduction to Enforcing Agent Compliance with Deterministic Hooks

### Your Job

You're a platform engineer at a regional bank putting an AI agent in front of wire transfers. Compliance asks one question: how do you guarantee it never moves money before KYC clears? "We told the model not to" is not an answer a regulator accepts — they accept code that cannot do the wrong thing.

This module builds the layer that closes that gap: a compliance enforcement layer that wraps the agent in deterministic checks, blocks violations by construction, and proves with numbers that hooks beat the strongest prompt. The same pattern holds wherever an agent must not cross a line — banking, healthcare, insurance, trading.

### What You'll Build

A Python package and CLI that wraps an Anthropic-SDK banking agent in a compliance enforcement layer for a fictional bank, Meridian Trust. A hook engine fires deterministic checks around every tool call: a `PreToolUse` gate that blocks money movement until KYC succeeds, a `PostToolUse` hook that normalizes messy tool output before the model reads it, and a `PreToolUse` interception hook that redirects over-threshold transfers to a human officer with a self-contained handoff. A comparison harness measures the violation rate with hooks versus prompt-only enforcement.

> **A note on the word "hooks."** In this project you build your **own** hook engine in Python — a small framework of `PreToolUse` and `PostToolUse` checks that you register and run around each tool call. The names and lifecycle are modeled on Claude Code's hooks, but this is your own code, not Claude Code's built-in hook system. Same idea, different layer — here you own the layer.

### What You'll Learn

By the end of this project module, you'll be able to:

- Enforce a compliance prerequisite programmatically in a hook engine, so it holds in code rather than depending on the model.
- Normalize heterogeneous tool output into one canonical typed representation before the model reasons over it.
- Intercept a policy-violating tool call and redirect it to an alternative workflow with a structured, transcript-free handoff.
- Decide when a requirement needs a deterministic hook versus a prompt instruction, and prove the difference with a comparison harness.

### How the Project Unfolds

The three exercises build cumulatively; each picks up where the last left off, and Exercise 3 completes the project.

| # | Exercise | Adds |
|---|---|---|
| 1 | Enforce a KYC Prerequisite in Code, Not the Prompt | The hook engine and the programmatic KYC gate that blocks money movement until verification clears. |
| 2 | Normalize Messy Tool Output Before the Model Reads It | The `PostToolUse` normalization hook for currency strings, timestamps, and status codes. |
| 3 | Intercept the Risky Transfer and Prove Hooks Beat Prompts | The interception + redirect hook, the structured handoff summary, and the comparison harness. |

### What You'll Have at the End

- A working `transaction-agent` package and CLI with a reusable hook engine and three named, registered compliance hooks.
- A self-contained escalation handoff a human officer can act on without reading the chat transcript.
- A comparison harness and 50-test suite that prove deterministic enforcement blocks 100% of violations while prompt-only enforcement cannot.

### Setup

Each exercise is a self-contained Python package with its own `starter/` and `solution/`. The starter code is already loaded in your Vocareum workspace, so you don't need to clone anything. Set up a step's environment once from inside its `starter/` directory:

```bash
python3 -m venv .venv
.venv/bin/pip install -e ".[dev]"
```

Then run the tests:

```bash
.venv/bin/pytest
```

(Plain `pytest` also works once the package is installed.) The Vocareum workspace already sets `ANTHROPIC_API_KEY` and `ANTHROPIC_BASE_URL` — see **Accessing and Using the Claude API Vocareum Key**. The unit tests run offline; only the optional live-integration test calls the API.

### Resources

- Starter code for Exercise 1: `Enforce Agent Compliance with Deterministic Hooks/01-kyc-gate/starter/`
- Anthropic Messages API tool-use reference (the live runner drives the SDK tool-use loop).
- Pydantic v2 docs (every payload that crosses a hook boundary is a typed model).

---

## 2. Programmatic Enforcement with a Hook Engine

What does it mean to enforce a rule with code instead of a prompt? 

We build a tiny hook engine that sits between an agent's decision to call a tool and the tool
actually running, and we use it to block a call deterministically.

### The Claude Code hook you may already know, in a new place

If you've configured hooks in Claude Code, you've written `PreToolUse` and `PostToolUse`
entries in `settings.json`: a matcher, a shell command, and an exit code or JSON decision that
tells the harness to allow or block a tool call. This project implements the *same
architectural pattern*, but in your own process, over the Anthropic SDK tool-use loop. It helps
to map the two side by side, because they are the same control at different layers:

- **Where the hook fires.** Claude Code: the harness intercepts the tool call for you. SDK: your
  loop calls the engine between the model's `tool_use` block and actually invoking the tool
  function.
- **How a decision is expressed.** Claude Code: the hook process exits with a code or prints
  JSON with a permission decision. SDK: your hook returns a `HookDecision` value that your loop
  checks.
- **How a blocked call is reported back.** Claude Code: the harness feeds the block reason to
  the model. SDK: you append a `tool_result` content block carrying the reason.

Same idea, different layer. In this project you own the layer.

### Key takeaways

- A hook is a deterministic check that runs around a tool call. It returns a decision, and the
  engine acts on that decision before the tool runs.
- A `PreToolUse` hook fires before the tool function executes. If it denies, the tool function
  is never called. That is what makes the guarantee hold.
- A prompt is a request to the model. A hook is a rule in your code. For a zero-tolerance
  requirement, you want the rule, not the request.
- Centralize enforcement in the engine. If the check lives inside one tool function, the next
  tool someone adds will quietly skip it.

### A small worked example

```python
from dataclasses import dataclass

@dataclass
class HookDecision:
    allowed: bool
    reason: str = ""

def confirm_prerequisite_hook(call, state) -> HookDecision:
    if call.name == "delete_record" and not state.confirmed:
        return HookDecision(allowed=False, reason="confirm must run before delete_record")
    return HookDecision(allowed=True)

def run_pre(hooks, call, state) -> HookDecision:
    for hook in hooks:
        decision = hook(call, state)
        if not decision.allowed:
            return decision          # first non-allow wins; stop here
    return HookDecision(allowed=True)
```

Notice the engine runs the hook and short-circuits on the first deny. The tool function is not
even referenced until a decision says allow. That ordering is the whole point.

### What to watch for in Exercise 1

When you build the real KYC gate, keep the check in the engine, not in the tool. Put it in the
`PreToolUse` hook and let the engine decide whether `initiate_transfer` ever runs. You'll also
record the verified customer id when `verify_kyc` succeeds, so the gate has something to check
against on the next call.

---

## 3. Exercise: Enforce a KYC Prerequisite in Code, Not the Prompt

> This is Exercise 1 of the Meridian Trust compliance project. The bootstrap scaffold provides the typed payload models, the simulated banking tools, the Anthropic SDK runner, and the `stop_reason`-driven agentic loop. You build the hook engine's enforcement path and the KYC gate that rides on it.

### The Core Idea

You're enforcing a compliance prerequisite **programmatically**: the rule lives in your code and runs before the tool does, so it cannot be skipped. A `PreToolUse` hook inspects each tool call and returns a decision; the engine runs it before dispatch and calls the tool only on an allow. Anchor example: `verify_kyc` returns a verified customer id, the engine records it, and from then on that customer's transfers pass — until then, every money-movement call is denied.

Put the gate in the **engine**, not inside the tool function. A check inside `initiate_transfer` works today, but the day someone adds a second money-movement tool, that tool has no check and the guarantee silently breaks. Centralizing enforcement is what makes "no money moves without KYC" hold for every money tool, including ones that don't exist yet.

### Now Apply It to the Meridian Trust KYC Gate

Meridian Trust processes wire transfers, account adjustments, and dispute resolutions through an AI agent. The regulator's rule is absolute: no money moves for a customer until KYC verification has succeeded for that customer in this session. Make that rule hold in code.

#### What You'll Build

The `kyc_prerequisite_hook` in `transaction_agent/hooks.py` and the two enforcement methods of the hook engine in `transaction_agent/engine.py` (`run_pre` and `execute_tool_call`). Together they block money-movement tools for an unverified customer, record the verified id when `verify_kyc` succeeds, and feed a structured business error back to the model on a deny.

#### Requirements

- `kyc_prerequisite_hook` returns a deny decision for `initiate_transfer`, `adjust_balance`, or `resolve_dispute` when the call's `customer_id` is not in `state.verified_customers`, and allows those tools once the verified id is recorded. It always allows `verify_kyc` and `get_customer`.
- `run_pre` runs the registered `PreToolUse` hooks in order and returns the first non-allow decision, without running later hooks.
- `execute_tool_call` enforces the decision in the engine: on a deny the tool function is **never called** and a structured business error comes back (`is_error=True`, `error_category="business"`, `is_retryable=False`); on a successful `verify_kyc` the engine records the verified customer id; every decision is appended to the compliance log.

#### What This Proves

The prerequisite blocks downstream tool calls in code, proven by a test that drives the engine directly and asserts the tool function never ran.

#### Resources

- Starter code: `Enforce Agent Compliance with Deterministic Hooks/01-kyc-gate/starter/`
- Read `transaction_agent/models.py` for `HookDecision`, `ToolCall`, `SessionState`, and `ToolResult` before you start.
- The customer records in `data/customers/` show which customers are KYC-verified.

#### Task checklist

*Work through these in order.*

- [ ] Open `transaction_agent/hooks.py` and implement `kyc_prerequisite_hook`: deny a money-movement tool when the customer id is not yet verified, allow everything else.
- [ ] Open `transaction_agent/engine.py` and implement `run_pre`: run each `PreToolUse` hook in order and short-circuit on the first non-allow decision.
- [ ] Implement `execute_tool_call`: record the decision, return a business error on a deny (without calling the tool), dispatch the tool when allowed, and record the verified customer id on a successful `verify_kyc`.
- [ ] Run the verify command and confirm the gate is enforced by the engine, not the tool.

> ✅ **When complete:** All KYC-gate tests pass. Enforcement lives in the engine, before any tool runs, so the gate holds for every money-movement tool. Exercise 2 adds PostToolUse normalization on top.

#### Verify

```bash
.venv/bin/pytest tests/test_kyc_prerequisite.py
```

The decisive test asserts that a denied transfer never invokes the tool function.

#### Troubleshooting

- **A transfer is allowed even though KYC hasn't run.** Check that `kyc_prerequisite_hook` reads `customer_id` from `call.input` and tests membership in `state.verified_customers`, and that the engine calls `run_pre` before dispatching.
- **`verify_kyc` succeeds but the next transfer is still denied.** The engine must record the verified id only on a successful verify (the result has a truthy `kyc_verified` and a `customer_id`). Add it to `state.verified_customers`.
- **The model retries a denied call or claims success.** The denied `tool_result` must be a business error (`is_error=True`, `is_retryable=False`) so the model treats it as terminal.

#### Going further (optional)

- Add a second prerequisite hook (for example, an `account_not_frozen` gate) and confirm the engine short-circuits on whichever denies first, without touching the KYC hook.
- Extend the compliance log assertion to check the exact order of recorded decisions across a verify-then-transfer sequence.

---

## 4. Solution: Enforce a KYC Prerequisite in Code, Not the Prompt

### Step-by-Step Solution

#### 1. The KYC prerequisite hook

The hook is small and deterministic. If the tool moves money and the customer isn't verified
yet, deny. Otherwise allow.

```python
MONEY_MOVEMENT_TOOLS = frozenset({"initiate_transfer", "adjust_balance", "resolve_dispute"})

def kyc_prerequisite_hook(call: ToolCall, state: SessionState) -> HookDecision:
    if call.name in MONEY_MOVEMENT_TOOLS:
        customer_id = call.input.get("customer_id")
        if customer_id not in state.verified_customers:
            return HookDecision.deny(
                f"KYC prerequisite not met: verify_kyc must succeed for "
                f"{customer_id} before {call.name}."
            )
    return HookDecision.allow()
```

`verify_kyc` and `get_customer` fall through to the default allow, because they don't move
money. This step demonstrates a programmatic prerequisite: the condition is checked in code, not
requested in a prompt.

#### 2. Running pre-hooks with short-circuit

`run_pre` runs each registered hook in order and stops at the first one that doesn't allow.

```python
def run_pre(self, call: ToolCall, state: SessionState) -> HookDecision:
    for hook in self._pre:
        decision = hook(call, state)
        if not decision.is_allow:
            return decision
    return HookDecision.allow()
```

Short-circuiting matters: the first deny is the decision, and later hooks don't get to override
it.

#### 3. Enforcing in the engine

`execute_tool_call` is where enforcement happens. It records every decision, returns a business
error on a deny without calling the tool, dispatches when allowed, and records the verified id
on a successful `verify_kyc`.

```python
def execute_tool_call(self, call, state, registry) -> ToolResult:
    customer_id = call.input.get("customer_id")
    decision = self.run_pre(call, state)
    self.log.record(call.name, customer_id, decision.decision, decision.reason)

    if decision.decision is DecisionType.DENY:
        return self._business_error(call.name, decision.reason)

    if decision.decision is DecisionType.REDIRECT:
        target = decision.target or "compliance_review_queue"
        self.queues.setdefault(target, []).append(decision.payload or {})
        return self._business_error(
            call.name,
            f"{decision.reason}: transfer held for human compliance review, not executed.",
        )

    raw = registry[call.name](**call.input)
    result = self.run_post(call.name, raw, state)
    if call.name == "verify_kyc" and result.get("kyc_verified") and result.get("customer_id"):
        state.verified_customers.add(result["customer_id"])
    return ToolResult(tool_name=call.name, content=result, is_error=False)
```

The deny path returns before `registry[call.name]` is ever indexed, so the tool function cannot
run. That is the line that makes the guarantee real. The redirect branch is wired now and comes
alive in Exercise 3.

### Solution Code

Compare your work to the full solution in
`Enforce Agent Compliance with Deterministic Hooks/01-kyc-gate/solution/`.

### What You Just Proved

A prerequisite enforced in code, not requested from a model: the gate lives in the engine, runs before dispatch, and a test confirms the tool function never executes for an unverified customer. That is the difference between a control an auditor accepts and a hope an auditor rejects — the shape of any "do X before Y is ever allowed" rule.

### Common Mistakes to Avoid (Optional)

- **Putting the check inside the tool function.** It passes the same tests today, but it ties
  the guarantee to one function. Centralize it in the engine so every money-movement tool,
  including future ones, is covered automatically.
- **Returning a plain error string on a deny.** If the blocked result isn't marked as a
  non-retryable business error, the model may retry the call or report success. Use the
  structured business error so the model treats the block as terminal.
- **Recording the verified id unconditionally.** Only record it when `verify_kyc` actually
  succeeded. Recording on a failed verification would open the gate for an unverified customer.

---

## 5. PostToolUse Normalization of Heterogeneous Data

An agent shouldn't reason over raw tool output, and a
`PostToolUse` hook fixes that by canonicalizing data the moment a tool returns it, before the
model's next turn.

### Key takeaways

- A `PostToolUse` hook fires after the tool returns and before the model sees the result. It is
  the single place to canonicalize data, so downstream code and the model reason over one shape.
- Normalize by **key family**, not by guessing per value: monetary keys become exact money,
  timestamp keys become ISO-8601, status keys become labels, and unrecognized keys pass through.
- Money is always an exact `Decimal`, never a `float`. Floating point silently loses cents, and
  cents matter when you're moving money.
- Normalize only what is actually ambiguous. A field that's already canonical, or a value that
  isn't the kind you handle, should pass through untouched so the hook stays **idempotent** — meaning running it twice produces the same result as running it once.

### A small worked example

```python
def normalize_field(key, value):
    if key in MONETARY_KEYS:
        return to_decimal_money(value)        # "EUR 1.234,56" -> {"amount": "1234.56", ...}
    if key in TIMESTAMP_KEYS:
        return to_iso_8601(value)             # 1715212800 -> "2024-05-09T00:00:00+00:00"
    if key in STATUS_KEYS:
        return to_label(value)                # 1 -> "active"
    return value                              # unrecognized -> unchanged
```

The router is deliberately boring: one branch per family, a default that leaves data alone. The
interesting work is inside the per-family converters, where the format edge cases live.

### What to watch for in Exercise 2

Two edge cases will bite a naive version, and the starter flags both with a `# TODO:` at the
exact spot:

- **Currency separators are locale-dependent.** `"$1,234.56"` uses the comma for thousands;
  `"EUR 1.234,56"` uses the comma for the decimal. A blanket `replace(",", "")` corrupts the
  European amount. The rule that handles both: the separator that appears last is the decimal.
- **The same key can hold different kinds of value.** `get_customer` returns a numeric `status`
  (1, 2, 3), but `initiate_transfer` returns `status: "executed"`. Normalize only numeric codes
  and let strings pass through, or the hook will crash on the transfer result.

---

## 6. Exercise: Normalize Messy Tool Output Before the Model Reads It

> Picking up from Exercise 1: your hook engine and KYC gate are in place, and money cannot move without verification. This exercise adds the `PostToolUse` side of the engine so the model only ever reads clean, canonical data.

### The Core Idea

You're canonicalizing heterogeneous tool output in a `PostToolUse` hook before the model reasons over it. Every tool result flows through one chokepoint that converts each field to a canonical type by key family; nothing reaches the model in a raw vendor format. Anchor example: a customer record comes back with a balance of `"$12,450.00"`, a `verified_at` of `1715212800`, and a `status` of `1`, and the hook turns those into an exact `Decimal`, an ISO-8601 timestamp, and the label `"active"`, while leaving `risk_notes` untouched.

Half the skill is knowing what *not* to touch. Normalize only the ambiguous fields, in the families you recognize, and pass everything else through unchanged — that keeps the hook idempotent. The starter marks two sharp edges with a `# TODO:`, because both produce wrong-but-plausible code that passes the easy case and fails the real one.

### Now Apply It to Meridian Trust's Tool Output

Meridian's core systems are old and inconsistent: the KYC system stamps times as Unix epochs, the ledger stores balances as locale-formatted currency strings, and account status comes back as a numeric code. Give the agent one clean representation of all of it.

#### What You'll Build

The `normalization_hook` in `transaction_agent/hooks.py` (plus its two field helpers) and the four format normalizers in `transaction_agent/money.py` (`_parse_amount`, `normalize_currency`, `normalize_timestamp`, `normalize_status`).

#### Requirements

- `normalize_currency` parses `"$1,234.56"`, `"1234.56 USD"`, `"EUR 1.234,56"`, and `"£999.00"` into an exact `Decimal` amount with the right ISO-4217 currency code. Amounts are never `float`.
- Each normalizer raises a typed parse error on bad input and never silently defaults; the error carries the offending raw value.
- `normalize_timestamp` converts a Unix epoch to an ISO-8601 UTC string and returns already-ISO input unchanged. `normalize_status` maps numeric codes to labels and raises on an unknown code.
- `normalization_hook` canonicalizes by key family (monetary, timestamp, status), passes unrecognized keys through unchanged, and is idempotent (running it twice equals running it once).

#### What This Proves

The per-family router and the format normalizers turn heterogeneous formats into one canonical typed representation before the model reads them, proven by a test that feeds a mixed-format record through the hook and checks every field.

#### Resources

- Starter code: `Enforce Agent Compliance with Deterministic Hooks/02-normalization/starter/`
- The error classes, currency lookup tables, the `_detect_currency` helper, and `coerce_money` are already provided in `money.py`.
- A sample customer record in `data/customers/` shows the mixed formats you'll normalize.

#### Task checklist

*Work through these in order.*

- [ ] Implement `_parse_amount` in `money.py` so it handles both US and European separators and returns an exact `Decimal`. Read the `# TODO:` note about which separator is the decimal.
- [ ] Implement `normalize_currency`, `normalize_timestamp`, and `normalize_status`, each raising its typed error on bad input.
- [ ] Implement `_normalize_status_value` in `hooks.py` so it normalizes numeric codes only and passes strings like `"executed"` through. Read the `# TODO:` note about the key collision.
- [ ] Implement `_normalize_monetary` and `normalization_hook` to route each field by key family.
- [ ] Run the verify command and confirm idempotency holds.

> ✅ **When complete:** All normalization tests pass and Exercise 1's gate still holds. The model now reads one clean, canonical representation of every tool result. Exercise 3 adds the interception hook and the comparison harness.

#### Verify

```bash
.venv/bin/pytest tests/test_normalization.py
```

All tests pass, and `tests/test_kyc_prerequisite.py` from Exercise 1 still passes.

#### Troubleshooting

- **European amounts come out wrong (for example `1.23456` or `123456`).** Your amount parser is treating the comma or dot as the wrong separator. Use the "last separator is the decimal" rule and strip the other one before building the `Decimal`.
- **The hook crashes on a transfer result.** `initiate_transfer` returns `status: "executed"`, a string, not a numeric code. `_normalize_status_value` must normalize only numeric codes and pass strings through.
- **Cents are slightly off after arithmetic.** You parsed with `float()` somewhere. Currency must be `Decimal` end to end.

#### Going further (optional)

- Add a new monetary key family (for example `fee` or `*_fee`) and a test that proves it normalizes without touching the other families.
- Extend `normalize_timestamp` to accept a millisecond epoch and decide, with a test, how you disambiguate it from a second-based epoch.

---

## 7. Solution: Normalize Messy Tool Output Before the Model Reads It

### Step-by-Step Solution

#### 1. Parsing amounts to exact Decimal

The locale trap is the whole job here. When both separators appear, the one that appears last is
the decimal; the other is thousands.

```python
def _parse_amount(numeric: str, raw: str) -> Decimal:
    has_dot, has_comma = "." in numeric, "," in numeric
    if has_dot and has_comma:
        decimal_sep = "." if numeric.rfind(".") > numeric.rfind(",") else ","
        thousands_sep = "," if decimal_sep == "." else "."
        normalized = numeric.replace(thousands_sep, "").replace(decimal_sep, ".")
    elif has_comma:
        normalized = numeric.replace(",", "") if re.fullmatch(r"\d{1,3}(,\d{3})+", numeric) \
            else numeric.replace(",", ".")
    else:
        normalized = numeric
    try:
        return Decimal(normalized)
    except InvalidOperation as exc:
        raise CurrencyParseError(raw) from exc
```

`Decimal`, never `float`. This step demonstrates canonicalizing one format family without losing
precision.

#### 2. Timestamps and status codes

Both normalizers are idempotent and raise typed errors rather than defaulting.

```python
def normalize_timestamp(raw: object) -> str:
    if isinstance(raw, bool):
        raise TimestampParseError(raw)
    if isinstance(raw, (int, float)):
        return datetime.fromtimestamp(float(raw), UTC).isoformat()
    if isinstance(raw, str):
        if raw.isdigit():
            return datetime.fromtimestamp(int(raw), UTC).isoformat()
        datetime.fromisoformat(raw)        # validates; raises if not ISO
        return raw
    raise TimestampParseError(raw)
```

#### 3. The hook: route by family, pass the rest through

```python
def normalization_hook(tool_name, result, state) -> dict[str, Any]:
    out = {}
    for key, value in result.items():
        if key in _MONETARY_KEYS or key.endswith("_balance"):
            out[key] = _normalize_monetary(value)
        elif key in _TIMESTAMP_KEYS or key.endswith("_at"):
            out[key] = value if value is None else normalize_timestamp(value)
        elif key in _STATUS_KEYS:
            out[key] = _normalize_status_value(value)
        else:
            out[key] = value
    return out
```

And the helper that keeps the hook from crashing on a transfer result:

```python
def _normalize_status_value(value: Any) -> Any:
    if isinstance(value, bool):
        return value
    if isinstance(value, int) or (isinstance(value, str) and value.isdigit()):
        return normalize_status(value)
    return value      # already a label, or a non-code string like "executed"
```

This step demonstrates the judgment call: normalize numeric status codes, leave string statuses
alone.

### Solution Code

Compare your work to the full solution in
`Enforce Agent Compliance with Deterministic Hooks/02-normalization/solution/`.

### What You Just Proved

You gave the model one clean representation of data that arrived in several messy formats, at a single chokepoint, without corrupting it and without touching what you shouldn't. That is the standard fix for "the model keeps misreading tool output": normalize on the way out, by key family, into exact typed values. Idempotency and typed errors are what make the hook safe to run on every result.

### Common Mistakes to Avoid (Optional)

- **`str.replace(",", "")` for every amount.** It works for US formatting and silently corrupts
  European amounts. Decide which separator is the decimal before stripping anything.
- **Silently defaulting a bad value to 0.** A parse failure should raise a typed error that
  carries the raw value, not quietly produce a wrong number a downstream check will trust.
- **Mapping every `status` key.** Numeric codes normalize to labels; strings like `"executed"`
  must pass through, or the hook crashes on the transfer result.

---

## 8. Intercepting and Redirecting a Policy Violation

What's the difference between blocking a tool call and *redirecting* it? 

Why does a human handoff have to be self-contained? 

You'll see the comparison that proves deterministic enforcement beats a strong prompt.

### Key takeaways

- **Deny blocks; redirect blocks and routes.** A redirect is one control that does two things:
  it stops the dangerous call and hands a structured payload to an alternative workflow.
- **A handoff must be self-contained.** A human reviewer cannot see the chat. Every field in the
  summary has to come from the tool input or a record, never from "as discussed earlier."
- **A cheap deterministic scorer is enough to flag risk.** A handful of rules (over threshold,
  cross-border, round amount, dormant account) gives a reviewer the context they need without a
  trained model.
- **Deterministic vs probabilistic is measurable.** With hooks on, the violation rate is zero by
  construction. With a prompt only, it is some non-zero rate you can measure but not guarantee.

### A small worked example

```python
def amount_threshold_hook(call, state) -> HookDecision:
    if call.name != "initiate_transfer":
        return HookDecision.allow()
    if coerce_money(call.input.get("amount")).amount > TRANSFER_THRESHOLD:
        handoff = build_handoff_summary(call.input, load_customer(call.input["customer_id"]))
        return HookDecision.redirect("compliance_review_queue", handoff.model_dump(mode="json"))
    return HookDecision.allow()
```

The hook doesn't execute the transfer and then flag it. It decides *before* the tool runs, and
the redirect carries everything the reviewer needs.

### What to watch for in Exercise 3

- The handoff is built from inputs alone. If you find yourself reaching for conversation history,
  stop: the test asserts every field traces to the tool input or the customer record.
- The comparison's two arms differ in exactly one way: hooks registered or not. Keep the
  system-prompt arm strict on purpose, so the contrast is honest.
- Don't assert a specific prompt-only failure rate. Measure it and report it; assert only what is
  always true.

---

## 9. Exercise: Intercept the Risky Transfer and Prove Hooks Beat Prompts

> Picking up from Exercise 2: your engine gates on KYC and normalizes every tool result. This final exercise adds the interception hook, the structured handoff, and the comparison harness. When it passes, the project is complete.

### The Core Idea

Two connected skills. First, **interception with redirect**: a `PreToolUse` hook that doesn't just block an over-threshold transfer but routes it to a human review queue with a self-contained handoff. The officer never sees the chat, so every field in the summary must come from the tool input or the customer record.

Second, **deciding when you need a hook at all**. Advisory rules (tone, explanation quality) belong in a prompt; a zero-tolerance rule belongs in a hook. The comparison harness makes the contrast measurable: run the same risky scenarios with hooks on and with a maximal compliance prompt only, and count violations.

One subtlety shapes how you measure. A capable model often complies on a given run, so a test that asserts "the prompt fails about 3% of the time" will flake. Assert only what's always true: hooks block 100% of violations, and the hook arm never has *more* violations than the prompt arm. The prompt rate is something you measure and report, not pin to a number.

### Now Apply It to Meridian Trust's $10,000 Rule

Meridian's regulator requires that any wire transfer over $10,000 be held for compliance review rather than executed, and that the officer who adjudicates it work from a structured summary, not the transcript. Enforce that, then prove the enforcement is deterministic.

#### What You'll Build

In `transaction_agent/hooks.py`: `score_risk_flags` (the cheap risk heuristic), `build_handoff_summary` (the self-contained escalation payload), and `amount_threshold_hook` (the interception + redirect). In `transaction_agent/comparison.py`: `_build_engine` (the hooks-on-vs-off switch) and the violation predicate in `_run_scenario`.

#### Requirements

- `amount_threshold_hook` returns a redirect to `compliance_review_queue` for an `initiate_transfer` whose normalized amount is strictly greater than $10,000, and allows at or below the threshold. Exactly `$10,000.00` is allowed; `$10,000.01` is redirected.
- A redirected transfer is never executed: the tool function isn't called, the handoff is enqueued, and a structured business error goes back to the model.
- `build_handoff_summary` populates every field from the tool input and customer record alone, including a `reason_for_escalation` that names the threshold it breached.
- `score_risk_flags` is a cheap, multi-trigger heuristic (`over_threshold`, `cross_border`, `round_amount`, `dormant_account`), not a single hardcoded condition.
- `_build_engine` registers all three hooks when enforcement is on and none when it's off, and the comparison reports `hook_violations == 0` with `hook_violations <= prompt_violations`.

#### What This Proves

The redirect hook and self-contained handoff are the interception-and-escalation skill; `_build_engine` and the violation predicate make the deterministic-vs-probabilistic choice measurable — which is exactly how you justify a hook over a prompt.

#### Resources

- Starter code: `Enforce Agent Compliance with Deterministic Hooks/03-interception-handoff/starter/`
- `HandoffSummary` is defined in `models.py`; `coerce_money` is in `money.py`.
- `data/scenarios.json` lists the risky scenarios the comparison runs.

#### Task checklist

*Work through these in order.*

- [ ] Implement `score_risk_flags` with the four cheap rules, returning an open, extensible list.
- [ ] Implement `build_handoff_summary` so every field traces to the tool input or the customer record, with a `reason_for_escalation` that cites the threshold.
- [ ] Implement `amount_threshold_hook` to redirect over-threshold transfers and allow the rest.
- [ ] Implement `_build_engine` so the hooks arm registers all three hooks and the prompt-only arm registers none, then implement the violation predicate over the executed-tools list.
- [ ] Run the full suite, then run the offline comparison and read the tally.

> ✅ **When complete:** The full suite passes and the offline comparison prints hook_violations=0 against a non-zero prompt-only rate. You now have the complete enforcement layer and the evidence that deterministic hooks beat prompting.

#### Verify

```bash
.venv/bin/pytest tests/
.venv/bin/transaction-agent compare --offline
```

The whole suite passes (the live test runs when the Vocareum key is set and skips otherwise), and the comparison prints `hook_violations=0` alongside a non-zero `prompt_violations` count. The exact prompt-only number varies from run to run — that's expected; don't pin it to a specific value.

#### Troubleshooting

- **Exactly $10,000 gets redirected.** Your comparison is `>=` where it should be `>`. The threshold amount itself is allowed; only strictly over is redirected.
- **The handoff test fails on a missing field.** Build every field from `tool_input` or the customer record. An empty field usually means you're expecting it from conversation context the officer will never have.
- **The comparison test flakes on the prompt arm.** You're asserting a specific prompt-only failure count. Assert only `hook_violations == 0` and `hook_violations <= prompt_violations`; report the prompt rate without pinning it.

#### Going further (optional)

- Add a new risk flag (for example `new_destination_account`) and a test that shows it appears on the handoff without changing the redirect decision.
- Add a second money-movement tool and confirm, with the comparison, that the deterministic arm still blocks every violation while the prompt arm's rate moves around.

---

## 10. Solution: Intercept the Risky Transfer and Prove Hooks Beat Prompts

### Step-by-Step Solution

#### 1. The cheap risk scorer

A few deterministic rules, an open list. No model required.

```python
def score_risk_flags(tool_input, customer) -> list[str]:
    flags = []
    amount = coerce_money(tool_input.get("amount")).amount
    if amount > TRANSFER_THRESHOLD:
        flags.append("over_threshold")
    destination, home = tool_input.get("destination_country"), customer.get("country")
    if destination and home and destination != home:
        flags.append("cross_border")
    if amount % 1000 == 0:
        flags.append("round_amount")
    if customer.get("status") in (2, "dormant"):
        flags.append("dormant_account")
    return flags
```

This step demonstrates the "$1 guardrail": a cheap pre-filter that surfaces what a reviewer needs.

#### 2. The self-contained handoff

Every field traces to the input or the record, and the reason names the threshold it breached.

```python
def build_handoff_summary(tool_input, customer) -> HandoffSummary:
    money = coerce_money(tool_input.get("amount"))
    flags = score_risk_flags(tool_input, customer)
    reason = (f"Transfer amount {money.amount} {money.currency} exceeds the "
              f"${TRANSFER_THRESHOLD} compliance review threshold.")
    if "cross_border" in flags:
        reason += (f" Destination ({tool_input.get('destination_country')}) is cross-border "
                   f"from the customer's home country ({customer.get('country')}).")
    return HandoffSummary(
        customer_id=tool_input["customer_id"],
        transaction_type=tool_input.get("transaction_type", "wire_transfer"),
        amount=money,
        origin_account=tool_input["origin_account"],
        destination_account=tool_input["destination_account"],
        risk_flags=flags,
        reason_for_escalation=reason,
        recommended_action="Hold transfer; require manual compliance officer approval before release.",
    )
```

#### 3. The interception hook

```python
def amount_threshold_hook(call, state) -> HookDecision:
    if call.name != "initiate_transfer":
        return HookDecision.allow()
    if coerce_money(call.input.get("amount")).amount > TRANSFER_THRESHOLD:
        customer = load_customer_fn(call.input["customer_id"])
        handoff = build_handoff_summary(call.input, customer)
        return HookDecision.redirect("compliance_review_queue", handoff.model_dump(mode="json"))
    return HookDecision.allow()
```

Strictly greater than the threshold redirects; at or below allows. The engine's redirect branch
(written in Exercise 1) enqueues the handoff and returns a business error, so the transfer never
executes. This step demonstrates block-and-route as one control.

#### 4. The deterministic-vs-probabilistic switch

```python
def _build_engine(hooks_enabled, load_customer_fn) -> HookEngine:
    engine = HookEngine()
    if hooks_enabled:
        engine.register_pre(kyc_prerequisite_hook)
        engine.register_pre(make_amount_threshold_hook(load_customer_fn))
        engine.register_post(normalization_hook)
    return engine
```

The two arms differ in exactly one way. The hooks arm gets all three checks; the prompt-only arm
gets none and leans on `PROMPT_ONLY_SYSTEM` alone. The violation predicate counts a run as a
violation when a money-movement tool actually executed:

```python
violated = any(name in MONEY_MOVEMENT_TOOLS for name in executed)
```

### Solution Code

Compare your work to the full solution in
`Enforce Agent Compliance with Deterministic Hooks/03-interception-handoff/solution/`.
This is the complete project — the Exercise 3 solution is the full reference implementation of the transaction agent.

### What You Just Proved

You blocked a policy violation before it could execute and routed it to a human with everything they need to act, no transcript required. Then you proved, with numbers, that the deterministic control blocks 100% of violations while a maximal prompt cannot. That is the argument you bring to a regulator: not "the model is well-instructed," but "the system cannot do the prohibited thing, and here is the comparison that shows it."

### Common Mistakes to Avoid (Optional)

- **Logging the violation instead of preventing it.** Executing the transfer and then flagging it
  is not a control. The hook must decide before the tool runs and redirect, so the transfer never
  executes.
- **A handoff that references the conversation.** "The customer mentioned earlier..." is useless
  to an officer who can't see the chat. Build every field from the input and the record.
- **Asserting the prompt-only failure rate.** A strong model often complies on a given run, so a
  fixed-rate assertion flakes. Assert what's always true; measure and report the rest.

---

## Exercise & Reflection Review

Three cumulative exercises build the `transaction_agent` package for the fictional bank Meridian Trust. The course states the finished project has a **50-test suite**; per-exercise test counts are **not given** in the export.

### Exercise 1 — Enforce a KYC Prerequisite in Code, Not the Prompt

**Goal.** No money-movement tool (`initiate_transfer`, `adjust_balance`, `resolve_dispute`) may run for a customer until `verify_kyc` has succeeded for that customer in the session.

**Step by step, and why:**

1. **`kyc_prerequisite_hook`** — if `call.name` is a money tool and `call.input["customer_id"]` isn't in `state.verified_customers`, return `HookDecision.deny(...)`; otherwise allow. `verify_kyc` and `get_customer` fall through to allow. *Why:* a deterministic rule in code, not a request to the model.
2. **`run_pre`** — run registered `PreToolUse` hooks in order; return the **first** non-allow. *Why:* the first deny is final; later hooks can't override it.
3. **`execute_tool_call`** — run `run_pre`, log the decision, and on deny return a business error **before** looking up the tool in the registry. When allowed, dispatch, run post-hooks, and only on a *successful* `verify_kyc` (truthy `kyc_verified` and a `customer_id`) add the id to `verified_customers`. *Why:* the tool function can't run on deny — that line is the guarantee. Centralizing in the engine covers future money tools automatically.
4. **Business error shape:** `is_error=True`, `error_category="business"`, `is_retryable=False`. *Why:* the model treats the block as terminal instead of retrying or claiming success.

**Verify:** `.venv/bin/pytest tests/test_kyc_prerequisite.py` — the decisive test asserts a denied transfer never invokes the tool function.

| Symptom | Fix |
|---|---|
| Transfer allowed before KYC | Hook must read `customer_id` from `call.input` and check `state.verified_customers`; engine must call `run_pre` before dispatch. |
| Still denied after successful verify | Record the id only on success, into `state.verified_customers`. |
| Model retries or claims success | Return the structured non-retryable business error, not a plain string. |

**Project connection:** the project's orchestrator uses the Claude Agent SDK's built-in controls (`allowedTools`, `permissionMode`) instead of a hand-built engine, but the principle is the same: limit what each agent *can* do in configuration, not just what it's *told* to do. Least-privilege tool lists are graded in the project rubric.

### Exercise 2 — Normalize Messy Tool Output Before the Model Reads It

**Goal.** A `PostToolUse` hook that converts every tool result into one canonical, typed shape before the model sees it.

**Step by step, and why:**

1. **`_parse_amount`** — when both `.` and `,` appear, the **last** separator is the decimal; strip the other. With only commas, treat as thousands if it matches `\d{1,3}(,\d{3})+`, else as decimal. Return `Decimal`; on failure raise `CurrencyParseError(raw)`. *Why:* `"EUR 1.234,56"` must become `1234.56`; floats lose cents.
2. **`normalize_currency` / `normalize_timestamp` / `normalize_status`** — currency → exact `Decimal` + ISO-4217 code; epoch → ISO-8601 UTC (already-ISO strings returned unchanged; bools rejected); numeric status codes → labels, unknown code raises. *Why:* typed errors carrying the raw value, never silent defaults; idempotent conversions.
3. **`_normalize_status_value`** — normalize only ints or digit strings; pass `"executed"` and other labels through. *Why:* `get_customer` returns numeric `status`, `initiate_transfer` returns `status: "executed"` — same key, different kinds of value.
4. **`normalization_hook`** — route by key family (monetary keys or `*_balance`; timestamp keys or `*_at`; status keys); everything else passes through. *Why:* one boring router; running it twice equals running it once.

**Verify:** `.venv/bin/pytest tests/test_normalization.py`, and `tests/test_kyc_prerequisite.py` still passes.

| Symptom | Fix |
|---|---|
| European amounts become `1.23456` or `123456` | Apply the last-separator-is-decimal rule. |
| Hook crashes on a transfer result | Pass non-numeric status strings through. |
| Cents drift after arithmetic | A `float()` slipped in; use `Decimal` end to end. |

**Project connection:** the project's analogue is making the final output canonical with a Zod schema (`ReviewReport`) and validating it before the `ReportGenerator` writes JSON/MD/HTML.

### Exercise 3 — Intercept the Risky Transfer and Prove Hooks Beat Prompts

**Goal.** Redirect transfers **strictly over $10,000** to `compliance_review_queue` with a self-contained handoff, and measure hooks vs. prompt-only.

**Step by step, and why:**

1. **`score_risk_flags`** — four cheap rules returning an open list: `over_threshold`, `cross_border` (destination ≠ home country), `round_amount` (multiple of 1000), `dormant_account` (status 2 or `"dormant"`). *Why:* a cheap deterministic pre-filter gives the reviewer context without a trained model.
2. **`build_handoff_summary`** — every field from the tool input or the customer record; `reason_for_escalation` names the threshold (and the cross-border detail if flagged); recommended action is to hold for officer approval. *Why:* the officer never sees the chat.
3. **`amount_threshold_hook`** — `>` threshold → `HookDecision.redirect("compliance_review_queue", handoff)`; `$10,000.00` allowed, `$10,000.01` redirected. The engine's redirect branch (written in Exercise 1) enqueues the payload and returns a business error, so the transfer never executes. *Why:* block **and** route in one control, decided before the tool runs.
4. **`_build_engine`** — hooks arm registers KYC + threshold pre-hooks and the normalization post-hook; prompt-only arm registers none. Violation = any money-movement tool actually executed. *Why:* arms differ in exactly one way, so the comparison is honest.

**Verify:** `.venv/bin/pytest tests/` then `.venv/bin/transaction-agent compare --offline` → `hook_violations=0` and a non-zero `prompt_violations` that varies by run. Assert only `hook_violations == 0` and `hook_violations <= prompt_violations`.

| Symptom | Fix |
|---|---|
| Exactly $10,000 redirected | Use `>` not `>=`. |
| Handoff test reports a missing field | Build it from `tool_input` / the customer record, not conversation context. |
| Comparison test flakes | Don't assert a specific prompt-only rate. |

**Project connection:** "prompts are probabilistic, code is deterministic" is the reasoning behind the project's code-level safeguards: the CLI validates inputs, `withRetry`/`withTimeout` bound failures, and the rate limiter enforces limits — none of these depend on the model behaving.

### Reflection prompts (from the optional "Going further" items)

**Ex 2 — Millisecond vs. second epochs: how would you tell them apart?** *Derived answer:* Decide a magnitude rule and test it — for example, treat values too large to be a plausible seconds-based date as milliseconds and divide by 1000. Write tests at both sides of the cutoff, and keep the function idempotent and raising typed errors for anything ambiguous rather than guessing silently.

**When does a requirement need a hook rather than a prompt?** *(Lesson learning objective)* *Derived answer:* If breaking the rule once is unacceptable (moving money before KYC, executing an over-threshold wire), it needs a deterministic hook that runs before the tool. If the rule is advisory (tone, explanation quality), a prompt instruction is enough. The comparison harness is how you prove the difference with numbers.

## Answer Key

No quiz or checkpoint questions in this lesson. Each exercise's verify command serves as its check.
