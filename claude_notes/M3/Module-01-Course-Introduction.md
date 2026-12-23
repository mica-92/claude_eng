# Module 01 — Introduction to Agent Evaluation and Observability with Claude

*Course: Agent Evaluation and Observability with Claude · Program: AI Engineering with Claude*

**At a glance:** 5 pages · 0 videos (0 with transcripts) · 0 exercises · 0 checkpoints · 0 reflections · answers: no quizzes

> Orientation lesson. I kept the course overview and prerequisites, folded the repository, key, and workspace pages into one **Environment essentials** box, kept the prompt-caching teaching section, and removed the workspace-navigation and budget pages.

## Contents

- [1.1 Introduction to Agent Evaluation and Observability with Claude](#11-introduction-to-agent-evaluation-and-observability-with-claude)
- [1.2 Prerequisites](#12-prerequisites)
- [1.3 Meet Your Instructors](#13-meet-your-instructors)
- [1.4 Course Resources, Workspaces, and Repositories](#14-course-resources-workspaces-and-repositories)
- [1.5 Accessing and Using the Claude API Vocareum Key](#15-accessing-and-using-the-claude-api-vocareum-key)
- [Exercise & Reflection Review](#exercise--reflection-review)
- [Answer Key](#answer-key)

---

## 1.1 Introduction to Agent Evaluation and Observability with Claude

### Agent Evaluation and Observability with Claude

An AI agent is only useful if you can trust what it does. This course teaches you to measure an agent's work and watch how it behaves in production.

You will learn three skills:

- **Structured outputs.** You use a schema to make an agent return data in a fixed format. The output stays predictable, and your code can read it without guesswork.
- **Evaluation.** You write tests that score an agent on three things: did it finish the task, was the answer good, and did it hold up run after run.
- **Observability.** You record what the agent does on each run, so you can find and fix problems in production.

You practice these skills on real systems:

- A mortgage document extractor whose schema refuses to invent data.
- An insurance policy pipeline that sends each document to auto-approve or to a human reviewer.
- A supply-chain risk investigator that turns sources that disagree into one honest briefing.
- A final project that brings evaluation and observability together.

The three projects and the final project are written in Python. A few shorter lessons use the Claude Agent SDK in TypeScript.

By the end, you can build agents you trust, and prove it with numbers.

---

## 1.2 Prerequisites

Before starting this course, you should be comfortable with the following. You don't need to be an expert in any of them — a working familiarity is enough. 

#### Programming

- Python. You can read and write basic Python, including functions, classes, and type hints. The three projects and the final project are Python. You run them with `pytest` and install them with `pip`.
- Basic TypeScript and Node.js. A few shorter lessons use the Claude Agent SDK in TypeScript. You can read `async`/`await` and run `npm` scripts.

#### Tooling

- Command line. You can run commands in a terminal (macOS, Linux, or WSL on Windows).
- Python 3.11 or newer, with `venv` and `pip`.
- Git. You can clone a repo, make a branch, and commit changes.
- A code editor such as VS Code.

#### AI concepts

- General experience using an LLM (Claude, ChatGPT, or similar) as a user. You don't need prior experience building with LLMs — that's what this course teaches.
- Basic understanding of APIs (requests, responses, API keys)

---

## 1.3 Meet Your Instructors

Developed by Udacity's School of Artificial Intelligence. Course author: Abdellah Iraamane. Instructors: Kevin Blanco and Sufian Kaki Aslam.

---

## 1.4 Course Resources, Workspaces, and Repositories

The course uses **two repositories**. Each lesson tells you which one to open.

| Repo | Language | What's in it | How you run it |
|---|---|---|---|
| `udacity/cd15552-Claude-AI-Engineer-Evaluation-and-Observability` | Python | The mortgage extractor, the insurance pipeline, the supply-chain investigator, and the final project. Each exercise has a `starter/` folder (you fill it in) and a `solution/` folder (to check against). | `pytest` |
| `udacity/cd14715-claude-code-classroom` | TypeScript | The shorter Claude Agent SDK lessons: structured outputs (Modules 02–03) and agent evaluation (Module 06). | `npm` |

Links: [Python repo](https://github.com/udacity/cd15552-Claude-AI-Engineer-Evaluation-and-Observability) · [TypeScript repo](https://github.com/udacity/cd14715-claude-code-classroom)

> 🧰 **Environment essentials** (the only setup facts that affect running the code)
>
> | Item | Value |
> |---|---|
> | API key | Comes from Vocareum and starts with `voc-`. Read from `ANTHROPIC_API_KEY`. |
> | Base URL | **Required**: `https://claude.vocareum.com`, because the key calls a Vocareum proxy, not the Anthropic API directly. Set `ANTHROPIC_BASE_URL`, or pass `base_url=` to the client. |
> | Python projects | Python 3.11+, one `venv` per project, install with `pip install -e ".[dev]"`, test with `.venv/bin/pytest`. Static checks use `mypy` and `ruff`. Most tests replay recorded responses, so they run offline. |
> | TypeScript exercises | `npm install` from the repo root, then `cp .env.example .env` in the exercise folder. `.env` must set `ANTHROPIC_MODEL`. Run with `npm start`. |
> | Claude Code | Runs only inside the Vocareum workspace, where the key and base URL are already set. Clone the Python repo there with `git clone`. |
> | Budget | Workspaces have a budget. Use only the models and endpoints the course names, and use Claude Code sparingly because it consumes many tokens. |

---

## 1.5 Accessing and Using the Claude API Vocareum Key

The proxy is standard Anthropic SDK usage. **The only Vocareum-specific change is `base_url`.**

```bash
pip install anthropic
export ANTHROPIC_API_KEY="voc-your-key-here"   # placeholder from the course
```

```python
import anthropic

client = anthropic.Anthropic(
    base_url="https://claude.vocareum.com",
    # api_key is read from ANTHROPIC_API_KEY automatically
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

The course shows three ways to supply the key:

| Option | How | Course guidance |
|---|---|---|
| 1. Environment variable | `export ANTHROPIC_API_KEY=...` | Recommended |
| 2. Inline in code | `anthropic.Anthropic(base_url=..., api_key="voc-...")` | Acceptable only for one-off scripts you never share. **Never commit keys to git.** If a key leaks, rotate it in Vocareum immediately. |
| 3. `.env` file | `load_dotenv()`, then `os.environ["ANTHROPIC_API_KEY"]` | Safer for notebooks and scripts you might share. Add `.env` to `.gitignore`. |

### Prompt caching

Prompt caching saves about 90% on tokens when you reuse a large prefix, such as a long document or system prompt. The easiest way is the top-level `cache_control`, which caches the last cacheable block automatically.

```python
client = anthropic.Anthropic(base_url="https://claude.vocareum.com")

LARGE_CONTEXT = """<long document — must be at least ~1024 tokens to actually cache>"""

def ask(question: str):
    response = client.messages.create(
        model="claude-opus-4-7",
        max_tokens=1024,
        cache_control={"type": "ephemeral"},  # auto-caches the last cacheable block
        system=LARGE_CONTEXT,
        messages=[{"role": "user", "content": question}],
    )
    print(response.usage.cache_creation_input_tokens,
          response.usage.cache_read_input_tokens,
          response.usage.input_tokens)

ask("Summarize the key points.")   # 1st call: writes the cache
ask("What's the main argument?")   # 2nd call: reads the cache (much cheaper)
```

| Call | `cache_creation_input_tokens` | `cache_read_input_tokens` | Relative cost |
|---|---|---|---|
| 1st | > 0 | 0 | about 1.25× to write |
| 2nd | 0 | > 0 | about 0.1× to read |

- If `cache_read_input_tokens` stays at 0 on the second call, something in your prefix is changing (for example, a timestamp in the system prompt).
- The default TTL is 5 minutes. Add `"ttl": "1h"` for a 1-hour cache.

### Models available on Vocareum (as listed in the course)

`claude-3-7-sonnet-20250219`, `claude-opus-4-20250514`, `claude-sonnet-4-20250514`, `claude-opus-4-1-20250805`, `claude-haiku-4-5-20251001`, `claude-sonnet-4-5-20250929`, `claude-opus-4-5-20251101`, `claude-opus-4-6`, `claude-sonnet-4-6`, `claude-opus-4-7`, `claude-opus-4-8`

| Use | Course default |
|---|---|
| General use / best capability | `claude-opus-4-7` |
| Best speed/cost balance | `claude-sonnet-4-6` |
| Cheapest/fastest | `claude-haiku-4-5-20251001` |

> ⚠️ **Verify against current docs:** model IDs, the ~90% / 1.25× / 0.1× caching figures, the 1024-token minimum, and TTL options are time-sensitive.

---

## Exercise & Reflection Review

This lesson has no exercises, quizzes, or reflections.

**Setup checklist for the course (derived from the pages above):**

- [ ] Clone both repos: the Python one for the projects, the TypeScript one for Modules 03 and 06.
- [ ] Set `ANTHROPIC_API_KEY` (your `voc-` key) **and** the base URL `https://claude.vocareum.com`. Forgetting the base URL is the most likely cause of authentication failures with a Vocareum key.
- [ ] Keep keys out of git: add `.env` to `.gitignore`.
- [ ] Python projects: create one `venv` per project and install with `pip install -e ".[dev]"`.
- [ ] TypeScript exercises: run `npm install`, create `.env` from `.env.example`, and set `ANTHROPIC_MODEL`.

**How this connects to the final project:** the project's Environment Setup page (Module 09) builds on exactly these steps: Python 3.11+, one venv per system, and a key needed only for the one live `pipeline` run.

---

## Answer Key

This lesson has no quizzes or checkpoints.
