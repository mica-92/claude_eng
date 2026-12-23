# Module 01 · Introduction to Bounded Autonomy and Guardrails

**At a glance:** 6 pages (1 removed as workspace setup, 1 condensed) · 0 videos · 0 exercises · 0 checkpoints · answer status: n/a

> Source: Udacity *AI Engineering with Claude* — section 4 of 4, *Bounded Autonomy and Guardrails with Claude and Claude Code*. Lesson text is reproduced from the course export for personal study; review sections and derived answers are study-kit additions, not Udacity or Anthropic content. UI chrome, workspace launchers, and photos removed.

## Contents

- [1. Introduction to Bounded Autonomy and Guardrails with Claude and Claude Code](#1-introduction-to-bounded-autonomy-and-guardrails-with-claude-and-claude-code)
- [2. Prerequisites](#2-prerequisites)
- [3. Meet Your Instructors (condensed)](#3-meet-your-instructors-condensed)
- [4. Course Resources, Workspaces, and Repositories](#4-course-resources-workspaces-and-repositories)
- [5. Environment Essentials, Prompt Caching, and Available Models](#5-environment-essentials-prompt-caching-and-available-models)
- [Exercise & Reflection Review](#exercise--reflection-review)
- [Answer Key](#answer-key)

---

## 1. Introduction to Bounded Autonomy and Guardrails with Claude and Claude Code

### Welcome

AI agents are most useful when you let them act on their own — and most dangerous for the same reason. This course is about **bounded autonomy**: giving agents room to make decisions while keeping them inside firm boundaries you control.

You'll start by designing multi-agent systems where an **orchestrator** coordinates a team of specialized agents. You'll build a **hub-and-spoke** system in Python, where one coordinator delegates scoped work to focused subagents and passes validated data between them. Then you'll add guardrails that hold no matter what the model decides to do: **deterministic hooks** that enforce compliance in code, not in the prompt. Finally, you'll bring it together in a capstone — an enterprise code-review orchestrator that routes work across multiple agents and keeps each one accountable.

### What You'll Learn

By the end of this course, you'll be able to:

- Design multi-agent systems that use orchestrators and scoped subagents to break a big task into coordinated pieces.
- Build a hub-and-spoke system that spawns subagents in parallel, passes structured (validated) data between them, and refines its own output within safe limits.
- Enforce agent compliance with deterministic hooks — code-level guardrails that block prohibited actions even when a prompt alone would not.
- Combine these skills to build an accountable, production-minded multi-agent application.

### How the Course Is Structured

The course moves from concepts to hands-on builds:

1. **Introduction** (this lesson) — prerequisites, resources, and how to work in the Vocareum workspace.
2. **Introduction to Multi-Agent Orchestration** — the core patterns (sequential, parallel, and advanced).
3. **Orchestrate Multi-Agent Systems** — build an orchestrator that coordinates specialized subagents.
4. **Build a Hub-and-Spoke Multi-Agent System** — a four-part Python project.
5. **Enforce Agent Compliance with Deterministic Hooks** — a three-part Python project.
6. **Final Project** — an enterprise multi-agent code-review orchestrator.

This course uses **two languages** on purpose: Lessons 2 and 3 and the final project are in **TypeScript** (Claude Agent SDK), and Lessons 4 and 5 are in **Python** (Anthropic Python SDK). The next pages explain the prerequisites, the repositories, and why working in both is valuable experience.

---

## 2. Prerequisites

Before starting this course, you should be comfortable with the following. You don't need to be an expert in any of them — a working familiarity is enough.

#### Programming

This course uses **two languages**, so a working familiarity with both will help:

- **Python.** You can read and write basic Python, including functions, classes, and `async`/`await`. Lessons 4 and 5 (the hub-and-spoke system and the deterministic-hooks project) are written in Python with the Anthropic Python SDK.
- **TypeScript / JavaScript.** You can read and write basic TypeScript, including `async`/`await`, modules, and typed function signatures. Lessons 2 and 3 and the final project use TypeScript with the Claude Agent SDK.

You don't need to be fluent in both — every exercise ships starter code, and the concepts walk through the patterns. See **Course Resources, Workspaces, and Repositories** for why the course mixes the two languages and why that's useful experience.

#### Tooling

- **Python 3 and virtual environments.** You can create a `venv` and install packages with `pip`.
- **Node.js and npm.** You can install dependencies and run scripts.
- **Command line.** You're comfortable running commands in a terminal (macOS, Linux, or WSL on Windows).
- **Git.** You can clone a repo, create branches, and commit changes.
- A code editor such as VS Code.

#### AI concepts

- General experience using an LLM (Claude, ChatGPT, or similar) as a user. You don't need prior experience building with LLMs — that's what this course teaches.
- Basic understanding of APIs (requests, responses, API keys).

---

## 3. Meet Your Instructors (condensed)

This course was developed by Udacity's School of Artificial Intelligence. Course author: **Abdellah Iraamane**; course instructors: **Kevin Blanco** and **Sufian Kaki Aslam**. *(Bios and photos removed.)*

---

## 4. Course Resources, Workspaces, and Repositories

### Repositories

This course has two code repositories, one per language:

- **Python — Bounded Autonomy & Guardrails** (Lessons 4 and 5):
https://github.com/udacity/cd15827-Claude-AI-Engineer-Bounded-Autonomy-Guardrails
- **TypeScript — Claude Code Classroom** (Lessons 2 and 3, and the final project):
https://github.com/udacity/cd14715-claude-code-classroom

### Why Two Languages?

Real AI-engineering teams don't standardize on a single language, and Anthropic ships first-class SDKs for several. This course reflects that on purpose:

- **Lessons 2 and 3** and the **final project** use **TypeScript** with the **Claude Agent SDK** — a higher-level, batteries-included way to define subagents and tools.
- **Lessons 4 and 5** use **Python** with the **Anthropic Python SDK**, where you build the orchestration, the structured handoffs, and the guardrail "hooks" yourself.

Seeing the same ideas — orchestration, scoped subagents, structured outputs, and bounded autonomy — expressed two ways is deliberate. It shows you which patterns are fundamental (they appear in both) versus which are SDK conveniences, and it makes you comfortable moving between the two toolchains you'll actually meet on the job.

### Workspaces and Claude Code

The exercises are designed to run in the **Vocareum workspace** (see **Access Claude Code-Enabled Vocareum Workspaces**). The starter code for every lesson is already loaded there, so you can begin each exercise without cloning anything.

**Claude Code is available only inside the Vocareum workspace.** If you'd like to work through the Python project (Lessons 4–5) with Claude Code, clone the Python repo into your workspace:

```bash
git clone https://github.com/udacity/cd15827-Claude-AI-Engineer-Bounded-Autonomy-Guardrails
```

Then open the cloned folder in the workspace and run the `claude` command from a terminal.

---

## 5. Environment Essentials, Prompt Caching, and Available Models

> ### 🧰 Environment essentials (applies to every lesson)
>
> | Item | Value from the course |
> |---|---|
> | Required env vars | `ANTHROPIC_API_KEY` (Vocareum keys look like `voc-...`) and `ANTHROPIC_BASE_URL` — both are preloaded in the Vocareum workspace. TypeScript lessons and the project also need `ANTHROPIC_MODEL` in `.env`. |
> | Vocareum base URL | `https://claude.vocareum.com` — the only Vocareum-specific change; everything else is the standard Anthropic SDK. |
> | Personal key instead | Use your own `sk-ant-...` key and **do not** set `ANTHROPIC_BASE_URL` (or set it to empty to override the workspace value). |
> | TypeScript lessons (Lessons 2–3, project) | Claude Agent SDK · `npm install` at the repo root, `cp .env.example .env` in the lesson folder, run with `npm start` (lessons) or `npm run dev -- <owner> <repo> <pr>` (project). |
> | Python lessons (Lessons 4–5) | Anthropic Python SDK · per step: `python3 -m venv .venv` then `.venv/bin/pip install -e ".[dev]"`, test with `.venv/bin/pytest`. Unit tests run offline; only the optional live test calls the API. |
> | Key safety | Never commit keys. Prefer env vars or a `.env` file listed in `.gitignore`; rotate a key immediately if it leaks. |
> | Claude Code | Available only inside the Vocareum workspace (`claude` in a terminal). |
>
> ⏱️ *Model IDs, the model list, and caching prices below are time-sensitive — verify against current docs.*

The three ways the course shows to supply the key (env var — recommended; inline in code — only for private one-off scripts; `.env` file loaded with `python-dotenv`) all build the same client:

```python
import anthropic

client = anthropic.Anthropic(
    base_url="https://claude.vocareum.com",
    # api_key read from ANTHROPIC_API_KEY automatically (or pass api_key=os.environ["ANTHROPIC_API_KEY"])
)

response = client.messages.create(
    model="claude-opus-4-7",
    max_tokens=1024,
    messages=[{"role": "user", "content": "What is the capital of France?"}],
)
for block in response.content:
    if block.type == "text":
        print(block.text)
```

### With prompt caching

Prompt caching saves ~90% on tokens when you reuse a large prefix (e.g., a long document or system prompt) across multiple requests. The easiest way is the top-level `cache_control`, which auto-caches the last cacheable block:

```python
import anthropic

client = anthropic.Anthropic(base_url="https://claude.vocareum.com")

LARGE_CONTEXT = """<paste a long document, codebase, or instructions here —
must be at least ~1024 tokens to actually cache>"""

def ask(question: str):
    response = client.messages.create(
        model="claude-opus-4-7",
        max_tokens=1024,
        cache_control={"type": "ephemeral"},  # auto-caches the last cacheable block
        system=LARGE_CONTEXT,
        messages=[{"role": "user", "content": question}],
    )

    # Verify caching worked
    print(f"cache_creation_input_tokens: {response.usage.cache_creation_input_tokens}")
    print(f"cache_read_input_tokens:     {response.usage.cache_read_input_tokens}")
    print(f"input_tokens (uncached):     {response.usage.input_tokens}")

    for block in response.content:
        if block.type == "text":
            print(block.text)

ask("Summarize the key points.")    # 1st call: writes cache
ask("What's the main argument?")    # 2nd call: reads cache (much cheaper)
```

**What to expect in ****`usage`****:**

* 1st call → `cache_creation_input_tokens > 0`, `cache_read_input_tokens = 0` (paid ~1.25× to write)
* 2nd call → `cache_creation_input_tokens = 0`, `cache_read_input_tokens > 0` (paid ~0.1× to read)

If `cache_read_input_tokens` stays 0 on the 2nd call, your prefix is changing somewhere (e.g., a timestamp in the system prompt). Cache has a 5-minute TTL by default — add `"ttl": "1h"` for a 1-hour cache.

### Available models on Vocareum

```
claude-3-7-sonnet-20250219
claude-opus-4-20250514
claude-sonnet-4-20250514
claude-opus-4-1-20250805
claude-haiku-4-5-20251001
claude-sonnet-4-5-20250929
claude-opus-4-5-20251101
claude-opus-4-6
claude-sonnet-4-6
claude-opus-4-7
claude-opus-4-8
```

**Recommended defaults:**

* **General use / best capability:** `claude-opus-4-7`
* **Best speed/cost balance:** `claude-sonnet-4-6`
* **Cheapest/fastest:** `claude-haiku-4-5-20251001`

---

## Exercise & Reflection Review

This orientation lesson has **no exercises, quizzes, or reflection prompts**. What matters for later work:

- **Two languages, two SDKs, on purpose.** Lessons 2–3 and the final project use TypeScript with the **Claude Agent SDK** (higher-level: you declare subagents and tools and the SDK runs the loop). Lessons 4–5 use Python with the **Anthropic Python SDK** (lower-level: you write the orchestration, handoffs, and hooks yourself). Patterns that show up in both — orchestration, scoped subagents, structured outputs, bounded autonomy — are the fundamentals; anything that appears in only one is an SDK convenience.
- **Project connection.** The capstone is TypeScript, so Lessons 2–3 are the direct template for the project's code. Lessons 4–5 supply the design reasoning you'll want when explaining least-privilege tools, validated outputs, failure handling, and bounded loops.
- **Prompt caching (from the API-key page).** Caching a large, stable prefix cuts the cost of repeated calls: the first call writes the cache (`cache_creation_input_tokens > 0`), later calls read it (`cache_read_input_tokens > 0`). If reads stay at 0, something in the prefix is changing (a timestamp is the classic culprit). Default TTL is 5 minutes; `"ttl": "1h"` extends it.

## Answer Key

No checkpoints in this lesson.
