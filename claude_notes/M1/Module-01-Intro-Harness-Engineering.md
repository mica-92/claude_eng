# Module 1 — Introduction to Harness Engineering with Claude and Claude Code

> **Course:** AI Engineering with Claude (Udacity) › Harness Engineering with Claude and Claude Code · Lesson 1 of 16  
> **Source:** learner's HTML export of the lesson pages. No personal data was present.

**At a glance:** 8 pages · 0 video transcript(s) · 1 exercise(s) · no checkpoint questions

## Contents

*Screen times aren't included in the export, so pages are listed in course order.*

1. [Welcome to Harness Engineering with Claude and Claude Code](#1-welcome-to-harness-engineering-with-claude-and-claude-code)
2. [Prerequisites](#2-prerequisites)
3. [Meet Your Instructors](#3-meet-your-instructors)
4. [Course Workspaces, Resources, and Repositories](#4-course-workspaces-resources-and-repositories)
5. [Access Claude Code-Enabled Vocareum Workspaces](#5-access-claude-code-enabled-vocareum-workspaces)
6. [Accessing and Using the Claude API Vocareum Key](#6-accessing-and-using-the-claude-api-vocareum-key)
7. [Exercise: Getting Started with your Workspace](#7-exercise-getting-started-with-your-workspace)
8. [What's Next](#8-whats-next)
9. [Exercise & Reflection Review](#exercise--reflection-review)
10. [Answer Key](#answer-key)

---

## 1. Welcome to Harness Engineering with Claude and Claude Code

AI models are powerful on their own, but the systems that put them to work in production — the loops, the tools, the context strategies, the configuration — are what turn a model into a reliable product. We call that work **harness engineering**, and it's what this course is about.

In this course, you'll move from choosing the right Claude model for a job to standing up complete, tested systems.  You'll write real code, run it against real test suites, and finish with a capstone where you operate and defend four working systems end to end.

### What You'll Build

- **A stop-reason-driven agentic loop** — a claims-intake agent whose control flow is driven entirely by the model's `stop_reason`, with a disciplined tool kit and an anti-pattern audit.
- **A long-conversation context strategy** — a retail support copilot that stays affordable by pruning tool output, pinning case facts, and compressing resolved segments under a coherent token budget.
- **A configured Claude Code harness** — a multi-surface monorepo team setup with a layered `CLAUDE.md` hierarchy, path-scoped rules, a custom slash command, and a forked-context skill.
- **A multi-shift orchestration system** — a Layer 3 quality-monitoring system that runs fresh each shift, keeps state tiny through tiered storage, recovers from crashes, and forks state for hypothesis exploration.

Along the way you'll select Claude models by weighing intelligence, speed, and cost; design agent architectures around the perceive–reason–act loop; build production agents with the Claude Agent SDK; and author reusable Claude Skills. The final project ties all four systems together.

## 2. Prerequisites

Before starting this course, you should be comfortable with the following. You don't need to be an expert in any of them — a working familiarity is enough. 

#### Programming                                                                                                       

- Python. You can read and write basic Python — functions, classes, modules, and virtual environments (`venv`, `pip`). Most of the hands-on modules and the capstone project are written in Python.
- JavaScript or TypeScript. You can read and write basic TypeScript, including async/await, modules, and typed function signatures. Several of the foundational lessons use TypeScript with the Claude Agent SDK.
- Node.js and npm. You can install dependencies, run scripts, and navigate a workspace-based repo.

#### Tooling

- Command line. You're comfortable running commands in a terminal (macOS, Linux, or WSL on Windows).
- Git. You can clone a repo, create branches, and commit changes.
- A code editor such as VS Code.

#### AI concepts

- General experience using an LLM (Claude, ChatGPT, or similar) as a user. You don't need prior experience building with LLMs — that's what this course teaches. 
- Basic understanding of APIs (requests, responses, API keys)

## 3. Meet Your Instructors

Developed by Udacity's School of Artificial Intelligence. Course author: Abdellah Iraamane. Instructors: Kevin Blanco and Sufian Kaki Aslam. *(Bios trimmed from these notes.)*

## 4. Course Workspaces, Resources, and Repositories

Two sets of resources are provided with this course: 

1. A Claude API Key with a budget. 
1. A Claude Code Workspace. 

Instructions for accessing these resources are on the following pages.

Everything you need to complete this course runs in a **browser-based Vocareum workspace**  and the **Udacity workspaces**.  

* **Vocareum Workspace:** A full VS Code environment with course code, exercises, and your Claude API key already loaded. You don't have to install anything to do the coursework. The next two pages walk you through opening the workspace and using the bundled Claude API key.
* **Udacity Workspaces:** full VS Code environments with course code and exercises.  You can use the Claude API Key with the Udacity Workspaces.  Instructions for accessing the Claude API key are on the following pages. 

#### Course Repositories

The course code is also published on GitHub, in case you'd like to browse it, run it locally, or refer back to it:

* <a href="https://github.com/udacity/cd14715-claude-code-classroom" target="_blank">**Agentic Engineering with Claude Code**</a> — the foundational lessons' warm-up, demo, exercise, and solution code (model selection, agentic architecture, the Claude Agent SDK, and Claude Skills).
* <a href="https://github.com/udacity/cd15315-Claude-AI-Engineer-Harness-Engineering" target="_blank">**Claude AI Engineer: Harness Engineering**</a> — the project and capstone code for the harness-engineering modules (the agentic loop, context strategy, Claude Code configuration, and orchestration systems).

If you do run anything locally, you'll need your own Claude API key, see the API key page that follows.

> **Claude Code is only running in the Vocareum Workspace.**  To work on the code in the Udacity workspaces with Claude Code, Git Clone the <a href="https://github.com/udacity/cd15315-Claude-AI-Engineer-Harness-Engineering" target="_blank">https://github.com/udacity/cd15315-Claude-AI-Engineer-Harness-Engineering</a> repository into the Vocareum workspace.  
>

## 5. Access Claude Code-Enabled Vocareum Workspaces

### **What are Vocareum Workspaces?**

Vocareum Workspaces provide access to paid cloud environments designed for your coursework. It provides you with a fully functional Visual Studio Code (VS Code) interface right in your browser, allowing you to edit, explore, and run your code seamlessly without needing local setup.

### **Finding Your Vocareum Workspace**

You will find the access point for your workspace on the navigation pane of your lesson.

1. Click on the **"Cloud Resources"** tab located next to the "Lesson" tab at the top of the page.  
2. Under the VM Resources section, click the **"Start Cloud Resource"** button.  
3. Once the environment has spun up, click the **"Open Cloud Console"** button to launch your VS Code workspace in a new tab.

> 🖼️ **Figure:** Screenshot of the VM resources panel inside the Cloud Resources tab in Udacity Classroom UI.

### **Your Budget**

As you use the workspaces, you will have a budget allocated to you. You can check the budget inside the workspace.

The budgets are set to align with the demos, exercises, and projects in the program. To avoid prematurely running out of your budgeted credits, do not use models or endpoints beyond those indicated in the program content.

### **Using Claude Code in the Workspace**

Your workspace comes pre-configured so you can start working with Claude immediately.

- **Environment Variables:** The necessary API configurations, specifically the ANTHROPIC\_API\_KEY and the ANTHROPIC\_BASE\_URL, have already been loaded into your environment. You do not need to manually set these up.  
- **Course Files:** All required course code, exercises, and starter files are already uploaded and available in the workspace file explorer on the left side of the screen.  
- **Accessing the Terminal:** To run commands, simply open a new terminal within the VS Code interface by clicking **Terminal > New Terminal** from the top menu.  
- **Using Claude:** You can access and interact with the Claude CLI directly by typing the claude command into the terminal.

Please modulate your use of Claude Code according to the budget as the application tends to use tokens liberally.

## 6. Accessing and Using the Claude API Vocareum Key

### Using the Udacity-Provided Claude API Key from Vocareum

Vocareum provides a proxy to the Anthropic API at `https://claude.vocareum.com`. Your API key looks like `voc-...`. The only Vocareum-specific change is the `base_url` — everything else is standard Anthropic SDK.

### Install

```bash
pip install anthropic
```

### Option 1: Environment variable (recommended)

Set the key in your shell:

```bash
export ANTHROPIC_API_KEY="voc-your-key-here"
```

Then in Python:

```python
import anthropic

client = anthropic.Anthropic(
    base_url="https://claude.vocareum.com",
    # api_key is read from ANTHROPIC_API_KEY env var automatically
)

response = client.messages.create(
    model="claude-opus-4-7",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "What is the capital of France?"}
    ],
)

for block in response.content:
    if block.type == "text":
        print(block.text)
```

### Option 2: Inline in Python code

You can pass the key directly to the client constructor:

```python
import anthropic

client = anthropic.Anthropic(
    base_url="https://claude.vocareum.com",
    api_key="voc-your-key-here",
)

response = client.messages.create(
    model="claude-opus-4-7",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello!"}],
)

print(response.content[0].text)
```

**Warnings:**

* **Don't commit keys to git.** If this code goes into a repo, the key will be in your history forever (and scrapers find them fast on public repos).
* If you accidentally share or commit a key, rotate it in Vocareum immediately.
* For one-off scripts on your own machine that you're not sharing, inline is fine.

### Option 3: Load from a `.env` file

Safer pattern for notebooks and scripts you might share:

```python
from dotenv import load_dotenv
import os
import anthropic

load_dotenv()  # reads .env from the current directory

client = anthropic.Anthropic(
    base_url="https://claude.vocareum.com",
    api_key=os.environ["ANTHROPIC_API_KEY"],
)
```

Put your key in a `.env` file:

```text
ANTHROPIC_API_KEY=voc-your-key-here
```

And add `.env` to `.gitignore` so it never gets committed.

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

**What to expect in `usage`****:**

* 1st call → `cache_creation_input_tokens > 0`, `cache_read_input_tokens = 0` (paid ~1.25× to write)
* 2nd call → `cache_creation_input_tokens = 0`, `cache_read_input_tokens > 0` (paid ~0.1× to read)

If `cache_read_input_tokens` stays 0 on the 2nd call, your prefix is changing somewhere (e.g., a timestamp in the system prompt). Cache has a 5-minute TTL by default — add `"ttl": "1h"` for a 1-hour cache.

### Available models on Vocareum

```text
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

## 7. Exercise: Getting Started with your Workspace

In this exercise, you will familiarize yourself with the Vocareum workspace, the Claude Code CLI, and the Claude Agent SDK—the core tools you will use throughout this course. You will explore your development environment, interact with an AI assistant directly from your terminal, and run your first agentic script.

This hands-on activity will ensure you are comfortable navigating the tools required for upcoming lessons.

Access the workspace from the Cloud Resources tab and navigate to the `lesson-00-warm-up/exercise/starter` folder to find your starter code. If you want to run the code locally, you can also find it on GitHub [here](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-00-warm-up/exercise/starter).

### **Exercise Goal**

Your goal is to successfully navigate the workspace, verify your pre-configured environment, use the Claude Code CLI to interactively explore the repository, and execute a TypeScript program that utilizes the Claude Agent SDK to accomplish the exact same task programmatically.

### **Requirements**

To complete this exercise, you will interact with the following pre-configured elements:

- **Vocareum Workspace**: The browser-based IDE where your course work happens.  
- **Terminal**: Located at the bottom of your workspace, used for running commands.  
- **Environment Variables**: Your `ANTHROPIC_API_KEY` and `ANTHROPIC_BASE_URL` are already set up for you. Some exercises also set an `ANTHROPIC_MODEL` to pick which model runs.

### **Setup and Authentication**

Good news! In this learning environment, your setup and authentication are handled automatically. You do not need to configure any API keys or install core Node.js tools, so you can focus entirely on learning.

### **Instructions**

Work through these four steps using the terminal and the file explorer in your workspace.

#### **Step 1: Explore the Vocareum Workspace**

Open the terminal at the bottom of your screen and verify your environment runtimes by running:

```bash
# Check Node.js and TypeScript runner versions  
node --version  
npx tsx --version

# Confirm the repo structure  
pwd  
ls
```

#### **Step 2: Inspect Environment Variables**

Confirm that your required API key and model configurations are injected into your environment:

```bash
printenv | grep -E "ANTHROPIC|CLAUDE"
```

You should see `ANTHROPIC_API_KEY` and `ANTHROPIC_BASE_URL` (and `ANTHROPIC_MODEL` if the current exercise sets one).

#### **Step 3: Run Claude Code**

Launch the interactive AI CLI to explore the repository directly from the terminal:

1. Type claude in the terminal to start the session.  
2. Ask it a question: Explain what this repository is about by reading the top-level `package.json`  
3. Try a follow-up question: List all the lesson topics in this repo  
4. Type `/exit` or press `Ctrl+C` to leave the session.

#### **Step 4: Run a Claude Agent SDK Script**

Replicate the CLI's file-reading task programmatically.

1. Open `lesson-00-warm-up/exercise/starter/src/hello-agent.ts` and notice how it imports query and gives Claude a file-reading tool.  
2. Install the specific dependencies for this warm-up:  
   `npm install --workspace lesson-00-warm-up/exercise/starter`
3. Execute the code to see the SDK in action (see "Run Your Code" below).

### **Run Your Code**

To run the Agent SDK script from Step 4, navigate to the correct directory and run the start command:

```bash
cd lesson-00-warm-up/exercise/starter  
npm start
```

Compare the output in your terminal to the answers you received from the Claude Code CLI in Step 3.

### **Success Criteria**

You have successfully completed the exercise when:

- You have successfully executed basic navigation commands in the terminal (node --version, ls, etc.).  
- You have verified the presence of your Claude API environment variables.  
- You have launched the claude CLI, prompted it to read your files, and received a summary of the repository.  
- The hello-agent.ts script runs without errors and outputs an AI-generated description of the repository using the Agent SDK.

### **Summary**

This exercise introduced you to your core toolset. You learned how to navigate the **Vocareum workspace** and verified your pre-configured **Environment variables**. You experienced **Claude Code**, an interactive CLI that acts as a knowledgeable pair-programming partner. Finally, you ran your first script using the **Claude Agent SDK**, demonstrating how a few lines of TypeScript can give Claude the exact same file-reading tools and tasks that power the CLI under the hood. You're now ready to move on to the first lesson!

## 8. What's Next

### What's Next

Your workspace is ready, your Claude API key is wired up, and you've run your first agent. Next, you'll start making real engineering decisions — beginning with the model itself.

In the next lesson, **Introduction to Claude 4 Model Architecture**, you'll meet the Claude 4.5 model family and learn to weigh the trade-offs between intelligence, speed, and cost so you can match the right model to each job. From there, the course builds toward designing agent architectures, building production agents with the Claude Agent SDK, and engineering the harnesses that hold them together.

See you in Lesson 2.

---

## Exercise & Reflection Review

*Study notes written for this kit. They explain the exercises step by step, give the reasoning behind each design choice, list the pitfalls, and offer **derived** answers to the reflection prompts (the course gives no official answers for reflections).*

### Exercise: Getting Started with your Workspace

**Goal.** Confirm the toolchain works before any real coding: the Vocareum workspace, the environment variables, the interactive Claude Code CLI, and a first Claude Agent SDK script. The core lesson is that **the CLI and the SDK do the same thing through different interfaces**.

**Walkthrough with explanations**

| Step | What you do | Why it matters |
|---|---|---|
| 1. Explore the workspace | `node --version`, `npx tsx --version`, `pwd`, `ls` | The foundational lessons run TypeScript through `tsx`, so a missing runtime would break every later exercise. |
| 2. Inspect env vars | `printenv \| grep -E "ANTHROPIC\|CLAUDE"` | `ANTHROPIC_API_KEY` authenticates. `ANTHROPIC_BASE_URL` points at the Vocareum proxy (`https://claude.vocareum.com`). `ANTHROPIC_MODEL` appears only when an exercise pins one. A `voc-` key without the base URL returns **401**. |
| 3. Run Claude Code | `claude`, then ask about `package.json` and the lesson topics, then `/exit` | You see an agent reading files on its own (tool use) from a plain-language request. |
| 4. Run the SDK script | `npm install --workspace lesson-00-warm-up/exercise/starter`, then `npm start` in the starter folder | `hello-agent.ts` imports `query` and allows a file-reading tool. It reproduces Step 3 *programmatically*. |

**What to notice in `hello-agent.ts`.** A prompt plus an `options` object that grants a read tool is all it takes. The SDK runs the read-reason-answer loop for you. Lesson 6 formalizes this (`query()`, `allowedTools`, permission modes), and Lesson 8 builds the same loop by hand with the raw Messages API.

**Common problems**

- *401 / auth error locally.* Your key starts with `voc-` but `ANTHROPIC_BASE_URL` is not set. Set both.
- *Budget drain.* Claude Code is token-hungry. Stick to the models and endpoints named in each exercise.
- *Key leakage.* Never commit keys. Use an env var or a `.env` file listed in `.gitignore`. If a key leaks, rotate it in Vocareum.

### Prompt-caching facts from this lesson (worth memorizing)

| Fact | Value given in the course |
|---|---|
| Savings on a reused prefix | ~90% of input-token cost |
| Cache write cost | ~1.25× normal input |
| Cache read cost | ~0.1× normal input |
| Minimum cacheable prefix | ~1,024 tokens |
| Default TTL | 5 minutes (`"ttl": "1h"` for 1 hour) |
| How to verify | 1st call shows `cache_creation_input_tokens > 0`; 2nd call shows `cache_read_input_tokens > 0` |
| Most common reason it fails | The prefix changes between calls, for example a timestamp in the system prompt |

> ⚠️ *Time-sensitive:* the Vocareum model list, the recommended defaults, and the caching multipliers reflect the course at export time. Check them against current Anthropic docs.

---

## Answer Key

This lesson has no checkpoint questions.
