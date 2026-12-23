# Course Syllabus · MCP in Action

*AI Engineering with Claude Nanodegree · Course 2 of 4 · Final project: **PriceScout: Agentic Analyst***

Built only from the course export (12 lesson files, `Module-01` … `Module-12`). Hours and schedules are **my estimates**, not Udacity's.

---

## Contents

1. [Course facts](#1-course-facts)
2. [How the lessons build toward the project](#2-how-the-lessons-build-toward-the-project)
3. [Lesson-by-lesson objectives](#3-lesson-by-lesson-objectives)
4. [What you build in the hands-on lessons](#4-what-you-build-in-the-hands-on-lessons)
5. [Rubric map: which lessons feed each criterion](#5-rubric-map-which-lessons-feed-each-criterion)
6. [Key facts by part](#6-key-facts-by-part)
7. [Study and work plan](#7-study-and-work-plan)

---

## 1. Course facts

| Item | Detail (source module) |
|---|---|
| Prerequisites | Python (functions, classes, `async`/`await`); reading basic TypeScript helps but isn't required; Node.js/npm; `uv`; command line; Git; a code editor; LLM user experience; basic API concepts (01) |
| Languages | **Python** for servers, the Lesson 08 and 11 projects, and PriceScout. **TypeScript** for the Claude Agent SDK lessons (07, 10). The course's point: MCP is a protocol, not a library, so the language doesn't matter (01) |
| Tooling | `uv` (`uv venv`, `uv sync`), `.venv/bin/pytest`, `npm start`, MCP Inspector, Claude Code (01, 06, 08, 11, 12) |
| API access | Udacity key starting with `voc-`, used through the base URL `https://claude.vocareum.com`. The project key has a **$5** budget (01, 12) |
| Repositories | `udacity/cd14712-exercises` (calculator, PriceScout starter) · `udacity/cd15828-Claude-AI-MCP-in-Action` (course project code) · `udacity/cd14715-claude-code-classroom` (Agent SDK lessons) (01) |
| Instructors | Gordon Dri and Abdellah Iraamane (authors), Kevin Blanco (instructor) (01) |
| Assessment | One project, **PriceScout**, graded by Udacity mentors against a rubric. You submit code plus an evidence file of **3 screenshots** in `mcp_project_submission.zip` (12) |
| Deadline | **September 8, 2026**, per the classroom. ⚠️ This date has passed; check your classroom (12) |
| Quizzes | 45 checkpoint questions, all with official answers. They are not part of the project rubric (02–05, 08, 09, 11) |

---

## 2. How the lessons build toward the project

```mermaid
flowchart TD
    A[01 Intro and environment] --> B[02 Why MCP: the M×N problem]
    B --> C[03 Architecture: host/client/server, JSON-RPC, stdio vs HTTP, lifecycle]
    C --> D[04 Server features: tools, resources, prompts]
    C --> E[05 Client features: roots, sampling, elicitation]
    D --> F[06 Build a server: FastMCP calculator]
    F --> G[07 Integrate servers with Agent SDK agents]
    G --> H[08 Tool design: results, descriptions, tool_choice, selection]
    G --> I[09–10 Custom tools in the Agent SDK]
    H --> J[11 Governance: scoped config, secrets, audited loop]
    F --> P[12 PriceScout]
    H --> P
    J --> P
    C --> P
```

**The arc in one sentence per stage:**

1. **Why (01–02):** an LLM alone can't reach your data, and MCP replaces M×N custom integrations with one standard.
2. **How it works (03–05):** the roles, the message format, how messages travel, and the features each side offers.
3. **Build (06–07):** write a server, then connect servers to agents.
4. **Design well (08–10):** make tools that agents choose correctly and recover from errors cleanly.
5. **Run safely (11):** keep secrets out of config, decide build vs reuse, and audit every call.
6. **Capstone (12):** write a custom server *and* the client and agent loop yourself, wired to two pre-built servers.

---

## 3. Lesson-by-lesson objectives

| Module | Lesson | By the end you can… |
|---|---|---|
| 01 | Introduction | Explain what the course builds, set up the key and base URL, and clone the repos |
| 02 | MCP Fundamentals | Name the four LLM limitations, explain the M×N integration problem and how MCP solves it, identify host, client, and server in real cases (Supabase, GitHub, productivity tools, PermitNow), and trace a full job-search walkthrough |
| 03 | Architecture & Roles | List each component's responsibilities, explain the 1:1 client–server rule, describe JSON-RPC 2.0, choose stdio or Streamable HTTP, and walk through initialization → operation → shutdown |
| 04 | Server Features | Define tools (with their definition fields, `tools/list`, `tools/call`), resources (read-only, application-controlled, URI-addressed, subscribable), and prompts (predefined templates) |
| 05 | Client Features | Explain roots (directory limits), sampling (the server asks the client's LLM, with user approval), and elicitation (`elicitation/create`, with accept, decline, or cancel) |
| 06 | Building MCP Servers | Build a FastMCP server with tools, resources, and prompts; handle errors; choose a transport; test with MCP Inspector |
| 07 | Integrate MCP Servers | Configure `mcpServers` and `allowedTools` (`mcp__server__tool`), stream the prompt with an async generator, get structured output with Zod, and check the init status |
| 08 | Inventory Agent Tool Design | Return structured tool results with four error categories; write descriptions with boundary clauses; split a monolithic tool; scope tool lists and set `tool_choice`; pick the narrowest correct tool |
| 09 | Intro to Custom Tools | Describe the four parts of a custom tool (name, parameters, description, handler), the five-step selection process, and common use cases |
| 10 | Implement Custom Tools | Build `createSdkMcpServer` servers with `tool()` and Zod, call external APIs safely, unit-test logic separately, and combine extended thinking with tools |
| 11 | MCP Governance | Scope config by file, expand `${VAR}` credentials, gate secrets in CI, decide build vs reuse, write descriptions that beat built-in tools, publish a schema resource, and run an audited loop with append-only digests |
| 12 | PriceScout project | Build the scraper server and the client loop, store pricing in SQLite through MCP, collect evidence, and submit |

---

## 4. What you build in the hands-on lessons

| Module | Deliverable | Stack | Folder (from the course) | Run / verify |
|---|---|---|---|---|
| 06 | Calculator MCP server (7 tools, 4 resources, 2 prompts) | Python, FastMCP | `Exercises-Calculator-Server/exercises/exercise_3a/` | MCP Inspector |
| 07 | GitHub file summarizer (demo); ESLint code-quality reviewer | TypeScript, Agent SDK | `lesson-09-mcp-integration/{demo,exercise}` | `npm start` |
| 08 | Inventory agent tool layer (4 exercises → one project) | Python, FastMCP | `01-structured-tool-results/` … `04-built-in-vs-custom-selection/` | `.venv/bin/pytest …` |
| 10 | Tax/tip/weather tool server (demo); API validator | TypeScript, Agent SDK | `lesson-06-custom-tools/{demo,exercise}` | `npm start` |
| 11 | `mcp_governance` package (registry, governed servers, audited loop) | Python, FastMCP | `01-scoped-config-ci-gate/` … `03-audited-loop/` | `.venv/bin/pytest`, `mcp-governance ci-check` / `decide` |
| 12 | **PriceScout** | Python, `mcp`, `anthropic`, Firecrawl, SQLite and filesystem MCP servers | `cd14712-exercises` starter | `python starter_client.py` |

The course doesn't state test counts for any exercise.

---

## 5. Rubric map: which lessons feed each criterion

| Rubric section | Criterion | Main lessons | What those lessons give you |
|---|---|---|---|
| Custom MCP Server | `scrape_websites` scrapes, saves files, and tracks metadata | 06, 04, 08 | FastMCP tool pattern; tools as functions; handle failures without crashing the batch |
| Custom MCP Server | `extract_scraped_info` returns file contents | 06, 08, 11 | Informative returns; "no saved information" as a non-error result; a JSON string as the return |
| AI-Powered MCP Client | List tools | 03, 04, 08 | `tools/list` in the operation phase; the `{name, description, input_schema}` shape (8.10) |
| AI-Powered MCP Client | Execute tools with retries | 03, 08 | `tools/call`; transient vs other failures; retry decisions belong in the harness |
| AI-Powered MCP Client | Store pricing in SQLite through MCP | 02, 03 | Reuse a pre-built server; JSON-RPC calls to `write_query` |
| AI-Powered MCP Client | LLM tool-use loop | 08, 11, 10 | The harness loop around the model; continue on `tool_use`; `tool_result` turns |
| AI-Powered MCP Client | Show stored data | 03 | Calling `read_query` on a pre-built server |
| Orchestrate an Agentic Workflow | Three servers, correct delegation | 03, 07, 08, 11 | One client per server; stdio subprocesses; descriptions that route; build vs reuse |
| Orchestrate an Agentic Workflow | Comparison Q&A screenshot | 08, 12 | Read stored data rather than re-scraping |
| Orchestrate an Agentic Workflow | Scraping success screenshot | 06, 12 | Log a success count |
| Stand-out | Retry/backoff, caching, change alerts, tests, event streaming | 08, 10, 11 | Retryability by category; separate logic for unit tests; audit trail |

---

## 6. Key facts by part

**Foundations (02–05)**
- Four LLM limitations: limited training data, no real-time information, no specialized tools, no access to the outside world.
- The M×N problem: 3 apps × 3 services = **9** custom integrations without MCP.
- The host creates **one client per server**, each with a 1:1 connection.
- Messages use **JSON-RPC 2.0**, and both sides must use the same version.
- **stdio** is for the same machine (the client launches the server as a **subprocess**). **Streamable HTTP** is for different machines: a single endpoint path, POST to initialize, a session ID, and responses sent as either an HTTP response or SSE. It replaced HTTP+SSE (2024-11-05) in protocol version 2025-03-26.
- Lifecycle: **initialization** (version check and capability negotiation) → **operation** (discovery, execution, notifications) → **shutdown** (usually started by the client).
- Server primitives: **tools** (executable; need explicit user approval), **resources** (read-only; application-controlled; URI; subscribable), **prompts** (templates).
- Client features: **roots**, **sampling** (with user approval), **elicitation** (accept, decline, or cancel).

**Building and integrating (06–07, 09–10)**
- FastMCP: `FastMCP("name")`, `@mcp.tool()`, `@mcp.resource("scheme://id")`, `@mcp.prompt()`, `mcp.run(transport=...)`.
- Agent SDK: `mcpServers`, `allowedTools`, tool names `mcp__<server>__<tool>`, the prompt as an async generator, `outputFormat` with a JSON schema.
- Custom tools: `createSdkMcpServer({ name, tools: [tool(name, description, zodSchema, handler)] })`. The handler returns `{ content: [{ type: "text", text }] }`.
- Extended thinking with tools: `thinking → tool_use → thinking → text`. Pass the previous turn's thinking block back.

**Tool design and governance (08, 11)**
- Four error categories: transient, validation, business, permission. Only **transient** is retryable.
- Zero results are a success. Block an action before it changes anything.
- Description skeleton: purpose, inputs, outputs, boundary, example, edge case. Look-alike tools name each other.
- Give each agent **4–5 tools**. `tool_choice` can be forced (`tool`), `any`, or `auto`; force only per turn.
- Scope is set per **file**: `.mcp.json` is project scope, `~/.claude.json` is personal. Credentials are written as `${VAR}`.
- The four enterprise decisions: registry, identity, gateway, audit trail. Store digests of arguments, not the raw values.

**Project (12)**
- Three servers: your custom scraper (config key `llm_inference`), pre-built SQLite, and pre-built filesystem (`npx`).
- Tool calls use a **60-second** read timeout. `show data` returns the 5 newest rows.
- Evidence: 3 screenshots. Zip: `mcp_project_submission.zip`, 500 MB limit.

---

## 7. Study and work plan

*All hours are **my estimates** for someone meeting the prerequisites.*

| Part | Modules | Study | Hands-on | Total |
|---|---|---|---|---|
| Foundations | 01–05 | 3.5 h | 0.5 h | 4 h |
| Build and integrate | 06–07 | 1 h | 2.5 h | 3.5 h |
| Tool design | 08 | 1 h | 3 h | 4 h |
| Custom tools | 09–10 | 1 h | 2 h | 3 h |
| Governance | 11 | 1 h | 3 h | 4 h |
| Project | 12 | 1 h | 6–8 h | 7–9 h |
| Review | — | 1.5 h | — | 1.5 h |
| **Total** | | | | **≈ 27–29 h** |

**Day-by-day (my suggested schedule).** Because the posted deadline has passed, this counts from the day you restart. If you're short on time, do Days 1, 6, 7, and 8 first; Module 12 doesn't require the Lesson 08 or 11 exercises to be finished.

| Day | Focus | Output |
|---|---|---|
| 1 | Modules 01–03, plus their checkpoints | Can draw host/client/server and explain stdio vs HTTP |
| 2 | Modules 04–05, then the Module 06 calculator exercise | A working calculator server in Inspector |
| 3 | Module 07 (demo and code reviewer), Module 09 | ESLint reviewer passing |
| 4 | Module 08, exercises 1–2 | Structured results and descriptions tests pass |
| 5 | Module 08, exercises 3–4; Module 10 | Full inventory suite green; API validator passing |
| 6 | Module 11, all three exercises | Governance suite green |
| 7 | Module 12: set up the environment, build the server tools, test each tool | Both tools verified in isolation |
| 8 | Module 12: client and loop, the three test prompts, evidence, clean, zip, submit | `mcp_project_submission.zip` |
