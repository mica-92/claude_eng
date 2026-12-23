# Study Guide · MCP in Action

*A condensed review in three parts: **foundations → project systems → capstone**. Built only from the course modules; each item points to its module (M01–M12).*

---

## Contents

- [Part A · Foundations](#part-a--foundations)
- [Part B · Project systems](#part-b--project-systems)
- [Part C · Capstone: PriceScout](#part-c--capstone-pricescout)
- [Cross-course principles](#cross-course-principles)
- [Reference tables](#reference-tables)
- [20 self-check questions](#20-self-check-questions)
- [Pre-submission checklist](#pre-submission-checklist)

---

## Part A · Foundations

### A1. Why MCP exists (M02)

- **The idea in one sentence:** MCP is one standard way to connect AI applications to tools and data, so each connection is built once and reused everywhere.
- **Why it's needed:** an LLM is limited by its training data, has no real-time information, has no specialized tools, and has no access to the outside world.
- **The M×N problem:** every app × every service needs its own integration (3 apps × 3 services = 9). With MCP, servers are written once, often by the service vendors themselves.
- **Real-world cases:** Supabase (databases), GitHub (code), Slack, Notion, and Google Drive (productivity), PermitNow (an agentic workflow that replaces long questionnaires with chat).
- **Pitfall:** treating MCP as "just another API." The standard interface plus discovery is what makes servers reusable across hosts.

### A2. Architecture and roles (M03)

| Component | Responsibilities |
|---|---|
| **Host** (e.g., Claude Desktop, VS Code) | Creates and manages client instances; controls permissions, lifecycle, and consent; coordinates the LLM |
| **Client** (one per server, 1:1) | Routes messages both ways; negotiates protocol and capabilities; manages subscriptions and notifications; **keeps security boundaries** between servers |
| **Server** (local or remote) | Exposes tools, prompts, and resources; keeps a stateful session; a lightweight wrapper around existing functions |

- **JSON-RPC 2.0:** RPC lets code call local or remote services the same way. JSON makes messages human-readable, machine-parseable, and language-agnostic. Both sides must use the same version.
- **Transports:**

| | stdio | Streamable HTTP |
|---|---|---|
| When | Same machine | Different machines |
| How | Client launches the server as a **subprocess**, writes to its stdin, reads its stdout | Single endpoint path; POST to initialize; session ID assigned; responses as plain HTTP **or** SSE |
| Note | No network setup | Replaced "HTTP + SSE" (2024-11-05) in 2025-03-26 |

- **Lifecycle:** initialization (protocol version and capability negotiation) → operation (list and call tools, prompts, and resources; notifications such as tool-list changes) → shutdown (usually the client; the server can also close its output and exit).
- **Pitfall:** one client per *host*. The rule is one client **per server**.

### A3. Server features (M04)

| Primitive | What it is | Key details |
|---|---|---|
| **Tools** | Functions the server exposes to take action | Fields: name, title (optional), description, input schema (required), output schema (optional), annotations (optional). `tools/list` → `tools/call`. Need **explicit user approval** |
| **Resources** | Read-only data (files, records, configs, docs) | **Application-controlled**; direct paths or parameterized URLs; clients can **subscribe** to updates |
| **Prompts** | Predefined templates with placeholders | Save prompt engineering; guide how tools are used |

### A4. Client features (M05)

| Feature | What it does | Safety detail |
|---|---|---|
| **Roots** | Tell the server which directories it may work in | Restricts file-system access |
| **Sampling** | The server asks the client's LLM (model preference, max tokens, prompts) | User approves the request and reviews the response |
| **Elicitation** | The server asks the user for information mid-workflow (`elicitation/create`) | User can accept, decline, or cancel; servers shouldn't request sensitive data |

---

## Part B · Project systems

### B1. Calculator server (M06)

- **The idea in one sentence:** an MCP server is just decorated Python functions.
- **Rules:** a type hint and docstring (with `Args:`) on every tool; return formatted strings; validate before computing; namespaced resource URIs (`constants://pi`); prompts tell the LLM to use your tools; separate tools rather than one catch-all.
- **Key numbers:** 7 tools, 4 resources, 2 prompts.
- **How it's tested:** MCP Inspector, e.g. `add(2, 3)` → `"2 + 3 = 5"`.
- **Pitfalls:** missing docstrings, bare float returns, an unchecked divide, the vague URI `"pi"`.

### B2. Integrating servers with agents (M07)

- **The idea in one sentence:** declare servers, allow their tools, and let the agent call them.
- **Rules:** `mcpServers` (a `stdio` config such as `npx -y @eslint/mcp@latest`); `allowedTools` uses `mcp__<server>__<tool>`; the prompt is an async generator; `outputFormat` takes a JSON schema made from Zod; check the init status; `Schema.parse(structured_output)`.
- **Key numbers:** `clean.js` should score **≥ 80**.
- **How it's tested:** `npm start` against three sample files.
- **Pitfalls:** a tool missing from `allowedTools`; the prompt and schema don't match; ignoring a failed init.

### B3. Inventory agent tool layer (M08)

- **The idea in one sentence:** the layer around the model (results, descriptions, and selection policy) decides whether an agent is safe to ship.
- **Rules:**
  1. **Structured results:** `ToolResult.ok(data)` or `ToolResult.fail(category, message)`, never raising. Categories are transient, validation, business, and permission; **only transient is retryable**, and retryability comes from the category. Zero stock is a success. Check permission before changing anything.
  2. **Descriptions:** purpose, inputs, outputs, boundary, example, edge case. Look-alikes name each other. No `mode`/`action` parameter. No routing rules in the system prompt.
  3. **Distribution and choice:** 4–5 scoped tools built from `list_tools()`; `tool_choice` set per workflow (forced / `any` / `auto`); force only the first turn; an application guard (stock check before return).
  4. **Selection:** the narrowest correct tool; domain work → custom tools; Edit with no unique anchor → Read + Write; default to `Read`.
- **How it's tested:** `pytest` files `test_structured_errors`, `test_tool_definitions`, `test_tool_distribution`, `test_tool_selection`, then the full suite.
- **Pitfalls:** treating an empty result as an error; setting retryability by hand; validating after acting; forcing a tool every turn; leaking out-of-scope tools.

### B4. Custom tools in the Agent SDK (M09–M10)

- **The idea in one sentence:** custom tools connect an agent's reasoning to private systems; to the agent, built-in and custom tools look the same.
- **Rules:** four parts (name, parameters, description, handler); selection runs intent → scan → semantic match → execute → respond; `createSdkMcpServer` + `tool()` + Zod; the handler returns `content` text blocks; keep logic separate so you can unit-test it; external APIs need `response.ok` checks, structure validation, and `try/catch`.
- **Key numbers:** the API validator has three tests (basic, SLA violation, breaking change).
- **Extended thinking:** `thinking: { type: "enabled", budget_tokens }`. Responses alternate thinking → tool_use → thinking → text. Include the previous thinking block when continuing.
- **Pitfalls:** logic inside the handler; the server not registered in `mcpServers`; a raw object return.

### B5. MCP governance (M11)

- **The idea in one sentence:** a fleet of agents is only as safe as the servers you let them call.
- **Rules:**
  - Scope is set per file (`.mcp.json` is project, `~/.claude.json` is personal).
  - Credentials are `${VAR}` / `${VAR:-default}`, expanded once from an environment you pass in.
  - The CI gate fails on a literal secret or a missing variable.
  - Build vs reuse: proprietary or PII data → custom; generic needs with a mature server → community.
  - Descriptions need "use this when", "instead of …", and "example:".
  - The schema catalog is published as a resource (`claims://schema`) from a single source.
  - Registry, identity, gateway, and audit trail are each real components.
  - The audit trail is append-only and stores argument digests. The loop runs on `stop_reason`.
- **How it's tested:** `pytest`; `mcp-governance ci-check` (exit 0 when clean, 1 on a leak); `mcp-governance decide`; optional `-m live` (needs `ANTHROPIC_BASE_URL`).
- **Pitfalls:** setting scope per server; reading `os.environ` ad hoc; flagging `${VAR}` as a leak; a bridge connected to only one server; stopping the loop on an iteration count.

---

## Part C · Capstone: PriceScout

- **The idea in one sentence:** a Python MCP client (Claude) orchestrates a custom Firecrawl scraper server plus pre-built SQLite and filesystem servers to find, store, and compare competitor pricing.
- **Contracts:**
  - `scrape_websites(websites, formats)` → writes `{provider}_{format}.txt` files and records 7 metadata keys (name, url, domain, scraped_at, content_files, title, description). Returns a list of successful providers.
  - `extract_scraped_info(identifier)` → matches name, URL, or domain and returns a JSON string with `content`. Otherwise it returns a plain-text "no saved information" message.
  - `list_tools` → `{name, description, input_schema}`. `execute_tool` → retry loop with a 60 s timeout.
  - The `write_query` INSERT must be exactly as provided. `read_query` returns the 5 newest rows.
- **The 7-step loop:** append the tool request → get id, args, and name → find the server → execute → append the tool result → call the model again → stop when the response is text only.
- **Key numbers:** 3 servers · 4 test sites · 3 screenshots · $5 key budget · 500 MB zip limit.
- **How it's graded:** a mentor reviews the code and the evidence against the rubric. See `Project-Guide.md`.
- **Pitfalls:** the config path still pointing at `mcp-project/server.py`; re-scraping instead of reading stored data; changing the provided SQL.

---

## Cross-course principles

1. **Standardize once, reuse everywhere.** That's the reason MCP exists (M02), and it's why PriceScout reuses two servers.
2. **Separation of concerns.** Host, client, and server each have one job (M03). Tool logic stays separate from the tool wrapper (M10).
3. **The description is the interface.** The model routes on descriptions (M06, M08, M09, M11).
4. **Errors are data.** Use structured results with categories and never raise across a tool boundary (M08, M11).
5. **Decide recovery in code, not in the model.** The harness handles retries and halts (M08).
6. **Fewer, sharper tools.** Keep each agent to 4–5 scoped tools and set the choice mode per workflow (M08).
7. **Least privilege.** Use roots, `allowedTools`, user approval, and scoped config (M04, M05, M07, M11).
8. **Secrets live in the environment.** Use `.env` and `${VAR}`, and gate leaks in CI (M01, M11, M12).
9. **Make it auditable.** Use one gateway and an append-only trail (M11).

---

## Reference tables

### Commands

| Command | Where |
|---|---|
| `uv add mcp` · `uv venv` · `uv sync` | M06, M12 |
| `source .venv/bin/activate` | M12 |
| `.venv/bin/pytest tests/<file>.py` · `.venv/bin/pytest` | M08, M11 |
| `.venv/bin/pytest -m live` (needs the API key and base URL) | M11 |
| `.venv/bin/mcp-governance ci-check fixtures/.mcp.json` · `mcp-governance decide` | M11 |
| `npm install` · `cp .env.example .env` · `npm start` | M07, M10 |
| `npx -y @eslint/mcp@latest` (the ESLint server launch) | M07 |
| `python starter_client.py` | M12 |
| `git clone …` · `git pull` · `claude` | M01 |

### Names and formats

| Thing | Format |
|---|---|
| Agent SDK tool name | `mcp__<server>__<tool>` |
| Resource URI | `scheme://identifier` (e.g. `constants://pi`, `claims://schema`) |
| Tool definition for the Messages API | `{name, description, input_schema}` |
| `tool_choice` | `{"type":"tool","name":…}` · `{"type":"any"}` · `{"type":"auto"}` |
| Credential reference | `${VAR}` · `${VAR:-default}` |
| Elicitation method | `elicitation/create` |
| Tool methods | `tools/list` · `tools/call` |
| Resource methods | `resources/list` · `resources/templates/list` · `resources/read` · `resources/subscribe` |

### Numbers

| Number | Meaning | Module |
|---|---|---|
| 9 | Integrations needed for 3 apps × 3 services without MCP | M02 |
| 2.0 | JSON-RPC version | M03 |
| 2025-03-26 | Protocol version where Streamable HTTP replaced HTTP + SSE | M03 |
| 7 / 4 / 2 | Calculator tools / resources / prompts | M06 |
| ≥ 80 | Quality score expected for `clean.js` | M07 |
| 4 | Error categories (only 1 retryable) | M08 |
| 4–5 | Tools per agent guideline | M08 |
| 3 | `tool_choice` modes | M08 |
| 4 | Enterprise MCP decisions | M11 |
| 60 s | Tool-call read timeout in PriceScout | M12 |
| 5 | Rows shown by `show data` | M12 |
| $5 | Project API key budget | M12 |
| 3 | Evidence screenshots | M12 |
| 500 MB | Zip upload limit | M12 |

---

## 20 self-check questions

| # | Question | Answer in |
|---|---|---|
| 1 | What are the four LLM limitations MCP addresses? | M02 (2.1) |
| 2 | How many integrations do 3 apps × 3 services need without MCP, and why does MCP reduce that? | M02 (2.1) |
| 3 | Why does the host create a separate client for each server? | M03 (3.1) |
| 4 | Which component keeps security boundaries between servers? | M03 (3.1) |
| 5 | What do the "JSON" and "RPC" parts of JSON-RPC each contribute? | M03 (3.2) |
| 6 | When do you choose stdio vs Streamable HTTP, and how does stdio start the server? | M03 (3.3) |
| 7 | What happens during initialization? | M03 (3.4) |
| 8 | Which tool-definition fields are required? | M04 (4.1) |
| 9 | Who controls resources, and how do clients learn about changes? | M04 (4.2) |
| 10 | How do sampling and elicitation differ, and where does the user approve? | M05 (5.2–5.3) |
| 11 | Why return `"2 + 3 = 5"` instead of `5`? | M06 (6.3) |
| 12 | What happens if a configured MCP tool isn't in `allowedTools`? | M07 (7.4) |
| 13 | Why is the prompt passed as an async generator? | M07 (7.3), M10 (10.5) |
| 14 | Which error category is retryable, and why is zero stock a success? | M08 (8.2–8.4) |
| 15 | What is a boundary clause, and when must a description name its neighbor? | M08 (8.5–8.7) |
| 16 | Why should you force `tool_choice` only on the first turn? | M08 (8.8–8.10) |
| 17 | What are the four components of a custom tool, and which matters most for selection? | M09 (9.2) |
| 18 | Why keep validation logic outside the `tool()` handler? | M10 (10.4) |
| 19 | Why is scope a file-level property, and how does the CI gate treat `${VAR}`? | M11 (11.2–11.4) |
| 20 | Why does the audit trail store argument digests, and what ends the loop? | M11 (11.8–11.10) |

---

## Pre-submission checklist

- [ ] `server_config.json` → `"llm_inference"` runs `starter_server.py`
- [ ] Both server tools behave as the rubric says (7 metadata keys; matches name, URL, or domain; JSON string or plain-text message)
- [ ] `list_tools`, `execute_tool` (retry + 60 s), `extract_and_store_data` (the exact SQL), `process_query` (the 7-step loop), and `show_stored_data` are all done
- [ ] A real model name is set (⚠ verify against current docs)
- [ ] Screenshots: scrape (with the success count), comparison answer, `show data`
- [ ] Deleted: `.env`, `test.db`, `scraped_content/`, `.venv/`, `__pycache__/`
- [ ] Present: `evidence.pdf`/`.md`, `starter_server.py`, `starter_client.py`, `server_config.json`, `pyproject.toml`, `uv.lock`, `README.md`
- [ ] `mcp_project_submission.zip` unzipped and checked in a different folder
