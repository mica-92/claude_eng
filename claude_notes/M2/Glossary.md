# Glossary · MCP in Action

*Plain-language definitions from the course. **Modules** = where a term is taught. **Themes:** Foundations · Architecture · Primitives · Building · Agent SDK · Tool Design · Governance · Project.*

[A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [J](#j) · [L](#l) · [M](#m) · [O](#o) · [P](#p) · [R](#r) · [S](#s) · [T](#t) · [U](#u) · [V](#v) · [W](#w) · [Z](#z) · [Quick reference](#quick-reference)

---

### A

| Term | Definition | Modules | Theme |
|---|---|---|---|
| Agent | A program that understands and carries out tasks, often by choosing and calling tools | M09, M10 | Agent SDK |
| `allowedTools` | Agent SDK `query` option listing the tools an agent may use, including MCP tools named `mcp__<server>__<tool>` | M07, M10 | Agent SDK |
| Annotations | Optional fields in a tool definition that describe how the tool behaves | M04 | Primitives |
| `any` (tool_choice) | Mode that forces the model to call *some* tool | M08 | Tool Design |
| Append-only audit trail | A log that can only grow, with no edit or delete API, recording every governed tool call | M11 | Governance |
| `arg_digest` | A stable hash of a tool call's arguments, so identical calls match without storing raw values | M11 | Governance |
| Async generator | A function that yields values over time. The Agent SDK needs the prompt in this form when MCP or custom tools are used | M07, M10 | Agent SDK |
| Audit trail | One of the four enterprise MCP decisions: the record of governed tool calls | M11 | Governance |
| `auto` (tool_choice) | Mode where the model decides whether to call a tool or reply in text | M08 | Tool Design |

### B

| Term | Definition | Modules | Theme |
|---|---|---|---|
| Boundary clause | The "do not use this for… use X instead" sentence in a tool description that keeps look-alike tools apart | M08 | Tool Design |
| Bridge | Code that reads the tools from one or more servers and presents them to the model together | M08, M11 | Governance |
| Build vs reuse | The decision to build a custom server (proprietary or PII data) or reuse a mature community server (generic needs) | M11, M12 | Governance |
| Built-in tool | A tool that ships with the agent (Read, Write, Edit, Grep, Glob, Bash) | M08, M09 | Tool Design |
| Business (error) | A failure caused by a domain rule, e.g. a return past its window. Not retryable | M08 | Tool Design |

### C

| Term | Definition | Modules | Theme |
|---|---|---|---|
| Capability negotiation | The part of initialization where client and server declare what each can do | M03 | Architecture |
| CI gate | A pass/fail check (`mcp-governance ci-check`) that fails the build on a committed secret or missing variable | M11 | Governance |
| Claude Agent SDK | Anthropic's toolkit for building agents, with helpers for tools and agent interaction | M07, M09, M10 | Agent SDK |
| Client (MCP) | The behind-the-scenes go-between that keeps one isolated connection to one server, routes messages, and keeps security boundaries | M02, M03 | Architecture |
| `content_files` | PriceScout metadata key mapping each format to its saved filename | M12 | Project |
| `createSdkMcpServer` | Agent SDK function that creates an in-process server hosting one or more custom tools | M10 | Agent SDK |
| Credential expansion | Replacing `${VAR}` tokens in config with values from the environment, in one place | M11 | Governance |
| Custom tool | A function you write to give an agent a new capability (a private database, an internal API) | M08, M09, M10 | Agent SDK |

### D

| Term | Definition | Modules | Theme |
|---|---|---|---|
| `DataExtractor` | PriceScout class that inserts structured pricing plans into SQLite through the SQLite server's `write_query` | M12 | Project |
| Distribution (tools) | Deciding which tools an agent can see. Keep it short and scoped | M08 | Tool Design |

### E

| Term | Definition | Modules | Theme |
|---|---|---|---|
| Elicitation | Client feature letting a server ask the user for information mid-workflow (`elicitation/create`). The user can accept, decline, or cancel | M05 | Primitives |
| Error category | A label on a failed tool result (transient, validation, business, permission) that tells the agent how to react | M08 | Tool Design |
| Escalation payload | A short handoff built when an action is blocked and needs a human | M08 | Tool Design |
| ESLint | A JavaScript static-analysis tool, used through its MCP server in the code reviewer | M07 | Agent SDK |
| Extended thinking | Claude's visible reasoning, which can alternate with tool use (thinking → tool_use → thinking → text) | M10 | Agent SDK |

### F

| Term | Definition | Modules | Theme |
|---|---|---|---|
| FastMCP | Helper in the `mcp` Python SDK that turns decorated functions into an MCP server | M06, M08, M11, M12 | Building |
| Filesystem server | Pre-built MCP server (run with `npx`) that reads and writes local files. Shows that MCP works across languages | M12 | Project |
| Firecrawl | Third-party scraping service (`firecrawl-py`) that returns clean Markdown or HTML for a URL | M12 | Project |
| Function calling | An LLM's ability to call external functions or tools. Its spread led to the M×N problem | M02 | Foundations |

### G

| Term | Definition | Modules | Theme |
|---|---|---|---|
| Gateway | One runner that every governed tool call passes through, so each call is recorded exactly once | M11 | Governance |

### H

| Term | Definition | Modules | Theme |
|---|---|---|---|
| Handler | The function inside a tool that runs when the tool is called | M09, M10 | Agent SDK |
| Harness | The code loop around the model that runs tools and decides on retries and halts | M08 | Tool Design |
| Host | The user-facing AI app (e.g. Claude Desktop, VS Code) that creates clients, controls permissions, and coordinates the LLM | M02, M03 | Architecture |

### I

| Term | Definition | Modules | Theme |
|---|---|---|---|
| Identity | One of the four enterprise decisions: the scope carried on each record (project vs personal) | M11 | Governance |
| Initialization | First lifecycle phase: protocol-version check and capability negotiation | M03 | Architecture |
| Input schema | The JSON schema describing a tool's parameters (required) | M04, M12 | Primitives |
| `inputSchema` / `input_schema` | The MCP tool attribute, and the key name the Messages API expects | M08, M12 | Project |
| Interleaved thinking | Seeing the agent's reasoning between tool calls, which is useful for debugging | M09, M10 | Agent SDK |
| `isError` / `isRetryable` | Fields in a structured tool result: did it fail, and may it be retried (only transient failures can be) | M08 | Tool Design |

### J

| Term | Definition | Modules | Theme |
|---|---|---|---|
| JSON-RPC 2.0 | MCP's message format: remote procedure calls encoded in JSON. Both sides must use the same version | M03 | Architecture |

### L

| Term | Definition | Modules | Theme |
|---|---|---|---|
| Lifecycle | Initialization → operation → shutdown | M03 | Architecture |
| Linter (descriptions) | Scores a tool description for "use this when", "instead of", and "example:" | M11 | Governance |

### M

| Term | Definition | Modules | Theme |
|---|---|---|---|
| M×N problem | Needing a custom integration for every app × external service (and every model provider) | M02 | Foundations |
| `.mcp.json` | Project-scoped MCP config shared in the repo | M11 | Governance |
| `~/.claude.json` | Personal-scoped MCP config in your home directory | M11 | Governance |
| MCP (Model Context Protocol) | The open standard connecting AI applications to tools, data, and systems | All | Foundations |
| MCP Inspector | A tool for viewing and calling a server's tools, resources, and prompts while testing | M06 | Building |
| `mcpServers` | Agent SDK `query` option declaring the MCP server connections | M07, M10 | Agent SDK |
| `mcp__<server>__<tool>` | Naming format for MCP tools in the Agent SDK | M07, M10 | Agent SDK |
| Monolithic tool | One tool that uses a `mode`/`action` parameter to do many jobs. An anti-pattern; split it | M08 | Tool Design |

### O

| Term | Definition | Modules | Theme |
|---|---|---|---|
| Operation phase | The lifecycle phase between initialization and shutdown: discovery, execution, notifications | M03 | Architecture |
| Output schema | Optional JSON schema for a tool's structured output | M04 | Primitives |
| `outputFormat` | Agent SDK option (type `json_schema`) that forces structured final output | M07 | Agent SDK |

### P

| Term | Definition | Modules | Theme |
|---|---|---|---|
| Permission (error) | A failure because approval is missing. Block before changing anything; never retry as-is; escalate | M08 | Tool Design |
| Primitives | The server's three core features: tools, resources, prompts | M03, M04 | Primitives |
| Prompt (MCP primitive) | A predefined template with placeholders that the user fills in | M04, M06 | Primitives |
| Prompt caching | Reusing a cached prompt prefix across requests (`cache_control`) to cut token cost | M01 | Foundations |

### R

| Term | Definition | Modules | Theme |
|---|---|---|---|
| `read_query` / `write_query` | SQLite MCP server tools for reading and writing rows | M12 | Project |
| Registry | One of the four enterprise decisions: the version-controlled catalog of declared servers | M11 | Governance |
| Resource | Read-only, application-controlled data identified by a URI. Clients can subscribe to changes | M04, M06, M11 | Primitives |
| Retry loop | Repeating a failed tool call a fixed number of times. In PriceScout each attempt has a 60 s timeout | M12 | Project |
| Roots | Client feature restricting which directories a server may work in | M05 | Primitives |
| RPC | Remote Procedure Call: calling remote code as if it were local | M03 | Architecture |

### S

| Term | Definition | Modules | Theme |
|---|---|---|---|
| Sampling | Client feature letting a server ask the client's LLM for a completion, with user approval | M05 | Primitives |
| Schema resource | A content catalog of data fields published as a resource (e.g. `claims://schema`) | M11 | Governance |
| Scope | Where a config applies (project or personal). Set by the file, not per server | M11 | Governance |
| `scraped_metadata.json` | PriceScout index of scraped providers and their files | M12 | Project |
| Secret-leak scan | Check that flags literal credentials and treats `${VAR}` as safe | M11 | Governance |
| Security boundary | Isolation between servers' sessions so credentials can't leak between them | M03 | Architecture |
| Semantic match | How an agent pairs the user's intent with tool descriptions | M09 | Agent SDK |
| Server (MCP) | A program that exposes tools, prompts, and resources to clients, locally or remotely | M02, M03 | Architecture |
| Session ID | Identifier assigned at Streamable HTTP initialization to organize a client–server session | M03 | Architecture |
| Shutdown | Final lifecycle phase, usually started by the client | M03 | Architecture |
| SLA violation | When measured latency exceeds the allowed maximum (API validator) | M10 | Agent SDK |
| SSE (server-sent events) | Messages streamed from server to client over an open HTTP connection | M03 | Architecture |
| stdio | Transport for the same machine: the client launches the server as a subprocess and uses its stdin and stdout | M03, M07, M12 | Architecture |
| `stop_reason` | Messages API field that drives the loop: continue on `tool_use`, stop on `end_turn` | M11 | Governance |
| `StdioServerParameters` | Python `mcp` object (command, args, env) used to launch a stdio server | M12 | Project |
| Streamable HTTP | Remote transport: a single endpoint, POST/GET, a session ID, responses as HTTP or SSE | M03, M06 | Architecture |
| Structured tool result | One result shape (envelope) for every tool: success with data, or failure with category and message | M08 | Tool Design |

### T

| Term | Definition | Modules | Theme |
|---|---|---|---|
| Tool | A function exposed by a server to take action. Needs user approval | M04, M06 | Primitives |
| `tool()` helper | Agent SDK function defining a tool's name, description, Zod schema, and handler | M10 | Agent SDK |
| `tool_choice` | Messages API setting for how the model may pick tools: forced `tool`, `any`, or `auto` | M08 | Tool Design |
| `tool_result` / `tool_use` | The model's tool request block, and the user-turn block that answers it (matched by ID) | M08, M12 | Project |
| `tools/list` / `tools/call` | MCP methods to discover tools and to invoke one | M04 | Primitives |
| Transient (error) | A temporary failure (e.g. a timeout). The only retryable category | M08 | Tool Design |
| Transport | How MCP messages travel: stdio or Streamable HTTP | M03 | Architecture |

### U

| Term | Definition | Modules | Theme |
|---|---|---|---|
| `uv` | Fast Python package and virtual-environment manager (`uv venv`, `uv sync`, `uv add`) | M01, M06, M12 | Building |

### V

| Term | Definition | Modules | Theme |
|---|---|---|---|
| Validation (error) | A failure caused by bad input, e.g. an unknown SKU. Not retryable | M08 | Tool Design |
| Vocareum key | Udacity-provided API key (`voc-…`) used through `https://claude.vocareum.com` | M01, M12 | Foundations |

### W

| Term | Definition | Modules | Theme |
|---|---|---|---|
| Workflow guard | Application code enforcing an order, e.g. stock check before return | M08 | Tool Design |

### Z

| Term | Definition | Modules | Theme |
|---|---|---|---|
| Zod | TypeScript schema library for defining and validating tool inputs and structured outputs | M07, M10 | Agent SDK |
| Zero-is-success | Rule that a valid empty result (zero stock) is a success, not an error | M08 | Tool Design |

---

## Quick reference

| Fact | Value | Module |
|---|---|---|
| Integrations for 3 apps × 3 services without MCP | 9 | M02 |
| Clients per server | 1 (1:1) | M03 |
| JSON-RPC version | 2.0 | M03 |
| Transports | stdio (same machine) · Streamable HTTP (remote) | M03 |
| Streamable HTTP replaced HTTP + SSE in | 2025-03-26 | M03 |
| Lifecycle phases | 3 | M03 |
| Server primitives / client features | 3 / 3 | M04, M05 |
| Required tool fields | name, description, input schema | M04 |
| Calculator tools / resources / prompts | 7 / 4 / 2 | M06 |
| `clean.js` expected score | ≥ 80 | M07 |
| Error categories / retryable | 4 / 1 (transient) | M08 |
| Tools per agent guideline | 4–5 | M08 |
| `tool_choice` modes | 3 | M08 |
| Description skeleton fields | 6 | M08 |
| Built-in-resistant description elements | 3 | M11 |
| Enterprise MCP decisions | 4 | M11 |
| PriceScout servers | 3 | M12 |
| Metadata keys required by the rubric | 7 | M12 |
| Tool-call timeout | 60 s | M12 |
| `show data` rows | 5 | M12 |
| Project key budget | $5 | M12 |
| Screenshots / zip limit | 3 / 500 MB | M12 |
