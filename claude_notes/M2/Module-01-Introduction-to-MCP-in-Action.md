# Module 01 · Introduction to MCP in Action

*MCP in Action (Course 2 of 4) · AI Engineering with Claude Nanodegree*

**At a glance:** 4 pages · 1 video (1 with transcript) · 0 exercises · 0 checkpoints · 0 reflections · answers: n/a

*Course authors: Gordon Dri and Abdellah Iraamane · Instructor: Kevin Blanco.*

## Contents

| # | Screen | Est. time | Checkpoint |
|---|---|---|---|
| 1.1 | [Introduction to MCP in Action](#11-introduction-to-mcp-in-action) | ~5 min + video |  |
| 1.2 | [Prerequisites](#12-prerequisites) | ~2 min |  |
| 1.3 | [Course repositories](#13-course-repositories) | ~2 min |  |
| 1.4 | [Environment essentials](#14-environment-essentials) | ~3 min |  |
| | [Exercise & Reflection Review](#exercise--reflection-review) | | |
| | [Answer Key](#answer-key) | | |

*Estimated times assume ~200 words/min. The export has no official screen times.*

---

## 1.1 Introduction to MCP in Action

> 🎬 **Video** — [watch on YouTube](https://www.youtube.com/watch?v=s0RicRsEvvc)

<details><summary>📜 Video transcript (auto-generated captions)</summary>

Hey, everyone, and welcome to the course on model context Protocol or MCP. We're going to take a deep dive into the AI World's hottest new protocol. You've most likely come across MCP. And if you're like me, you probably have many questions. Who writes these MCP servers? And what's the point? Is this just another fancy name for an API? What's the difference between MCP servers and LLM tools? We'll answer all these questions and more. By the end of the course, you'll be able to understand why MCP was built in the first place and then open sourced? How MCP standardizes the interface between AI applications and data sources? What the main components of the MCP ecosystem are, and how to build your own MCP servers and clients. We have a lot to go over, so let's get started. Imagine you're a product engineer at a real estate company, and you're responsible for building a web application that lets users search for available listings from your company's portfolio. You have an idea, expose a natural language query interface so users can make more advanced queries. Like, show me all the properties that are within one mile of a grocery store, within the allowed zone of a public elementary school, rated at least seven out of 10 in a registered historical district, over 100-years-old. And have two bedrooms and two bathrooms for under one million dollar. What would you have to do to enable this? You know when LLM can help translate the user's question into a set of queries, some for your company's proprietary data, and others for an online search engine. However, the LLM alone cannot access your company's data or the Internet. But you've heard of LLM tools before. So you think if only you can make a set of tools to interact with these external data sources, you will be set. That would be a great idea. You can develop a tool to call the Fire Crawl API to search the web and another tool to query your company's Google sheets for relevant listings. This approach would work great. But what if I told you that the tools already exist, and were written by the application developers themselves. All you have to do is just call them. Not only does this help you, but it helps all the users who have similar use cases. Now, everyone is using the same standard and singing from the same song sheet. A few weeks later, you overhear your colleague in the Human Resources Department expressing the need for an AI application to help them with their year end reviews. They're concerned about having to sift through multiple Google sheets from quarterly reviews and consolidate them into a single review template. Another engineer suggests building a tool to query Google Sheets and using an LLM to summarize the quarterly reviews. You realize there's no need to build this tool because they can also use the Google Sheets MCP server. You've just saved them hours of development work, and they're very grateful. This scenario should help you begin to understand the problem MCP is solving and the power of a standardized solution. Now that we've set the stage, let's get into more specifics.

</details>

### Welcome to MCP in Action

An LLM on its own is stuck. It can't read your files. It can't call your API. It can't look up a row in your database. It knows only what it was trained on.

The Model Context Protocol, or MCP, fixes that. MCP is a standard way to connect an AI application to the tools, data, and systems it needs. You write one connection to a tool, and any AI application that speaks MCP can use it.

This course teaches you MCP by building with it.

#### What you'll learn

You'll start with how MCP works. MCP has three parts: a host, a client, and a server. You'll see what each part does and how the parts talk to each other.

Then you'll go deeper. You'll learn the features a server offers: tools, resources, and prompts. You'll learn the features a client offers: roots, sampling, and elicitation.

After that, you build. You'll write your own MCP server. You'll connect a server to an agent built with the Claude Agent SDK. You'll add custom tools of your own. You'll set up governance so an agent is safe to run at a real company.

#### What you'll build

You build with your own hands the whole way. A few of the things you'll make:

- A calculator server any AI application can call.
- An agent that reviews code and reports what's wrong.
- An inventory agent for a retail chain.
- A governance layer that blocks leaked secrets and logs every tool call.

You finish with PriceScout, a project of your own. PriceScout is an agentic analyst. You ask it about a competitor's prices, and it goes and finds them, then reasons over what it found.

#### Python and TypeScript

Some lessons use Python. Some use TypeScript. This is on purpose.

MCP is a protocol, not a library. It works the same in every language. A server written in Python can serve a client written in TypeScript, and neither side has to care. You'll see this yourself in the PriceScout project: a Python client talks to a server run with Node.js.

So the language changes, but the ideas don't. The Claude Agent SDK lessons use TypeScript, because that's where the SDK is strongest. The server and project lessons use Python. You don't need to be fluent in both. If you can read basic code in each, you're ready.

Let's get started.

## 1.2 Prerequisites

Before starting this course, you should be comfortable with the following. You don't need to be an expert in any of them — a working familiarity is enough.

##### Programming

- **Python.** You can read and write basic Python, including functions, classes, and `async`/`await`. Most of the exercises and both hands-on projects are in Python.
- **TypeScript (helpful, not required).** A few lessons — integrating MCP servers and building custom tools with the Claude Agent SDK — are in TypeScript. You should be able to read basic typed TypeScript (`async`/`await`, modules, typed function signatures). You do not need to be fluent.
- **Package tooling.** The TypeScript lessons use Node.js and `npm`; the Python projects use `uv` (a fast drop-in for `pip` and `venv`). You can install dependencies and run scripts.

##### Tooling

- **Command line.** You're comfortable running commands in a terminal (macOS, Linux, or WSL on Windows).
- **Git.** You can clone a repo, create branches, and commit changes.
- **A code editor** such as VS Code.

##### AI concepts

- General experience using an LLM (Claude, ChatGPT, or similar) as a user. You don't need prior experience building with LLMs — that's what this course teaches.
- Basic understanding of APIs (requests, responses, API keys).

## 1.3 Course repositories

This course uses three GitHub repositories:

- [cd14712-exercises](https://github.com/udacity/cd14712-exercises): the exercises you'll work through.
- [cd15828-Claude-AI-MCP-in-Action](https://github.com/udacity/cd15828-Claude-AI-MCP-in-Action): course project code.
- [cd14715-claude-code-classroom](https://github.com/udacity/cd14715-claude-code-classroom): Agentic Engineering with Claude course code.

Clone all three to use Claude Code across the course code:

```bash
git clone https://github.com/udacity/cd14712-exercises.git
git clone https://github.com/udacity/cd15828-Claude-AI-MCP-in-Action.git
git clone https://github.com/udacity/cd14715-claude-code-classroom.git
```

Start Claude Code inside the repo you want to work in (`cd <repo>` then `claude`). Run `git pull` to pick up course updates.

## 1.4 Environment essentials

> 🧰 **Environment essentials (applies to the whole course)**
>
> | Item | Value |
> |---|---|
> | API key | `ANTHROPIC_API_KEY`: a Udacity key from Vocareum that starts with `voc-` (placeholder: `voc-your-key-here`) |
> | Base URL | `https://claude.vocareum.com` (the only Vocareum-specific setting). Python: `anthropic.Anthropic(base_url=...)`. TypeScript/`.env`: `ANTHROPIC_BASE_URL`. A proxy key sent to the default endpoint returns **401**. |
> | TypeScript lessons (07, 10) | Node.js + npm. Run `npm install` at the repo root, `cp .env.example .env`, set **`ANTHROPIC_MODEL`** (required), and add `ANTHROPIC_API_KEY` + `ANTHROPIC_BASE_URL` when working locally. Run with `npm start`. |
> | Python lessons (06, 08, 11, 12) | Python 3.10+ and `uv`. Tests run with `.venv/bin/pytest`. The project runs with `python starter_client.py`. |
> | Project only | `FIRECRAWL_API_KEY` (free key, starts with `fc-`) and Node.js for the `npx` filesystem server. The project key has a **$5** budget. |
> | Keys | Keep keys in `.env` and add `.env` to `.gitignore`. Never commit a key; if one leaks, rotate it in Vocareum. |
> | Models | Course-recommended defaults: `claude-opus-4-7` (best capability), `claude-sonnet-4-6` (speed/cost balance), `claude-haiku-4-5-20251001` (cheapest). The project instructions use `claude-sonnet-4-5-20250929`. **Verify against current docs**; model IDs change. |
> | Repos | [cd14712-exercises](https://github.com/udacity/cd14712-exercises) (calculator server, PriceScout starter) · [cd15828-Claude-AI-MCP-in-Action](https://github.com/udacity/cd15828-Claude-AI-MCP-in-Action) (Lessons 08, 11) · [cd14715-claude-code-classroom](https://github.com/udacity/cd14715-claude-code-classroom) (Lessons 07, 10) |
>
> *The key-setup page also shows prompt caching with `cache_control={"type": "ephemeral"}`: cache writes cost about 1.25×, cache reads about 0.1×, the default TTL is 5 minutes, and caching needs a prefix of roughly 1,024+ tokens. None of this course's exercises use it.*

---

## Exercise & Reflection Review

This lesson has no exercises or reflection prompts. Its checkpoints are in the Answer Key below.

---

## Answer Key

This lesson has no quiz questions.
