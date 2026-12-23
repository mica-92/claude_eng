# Project Guide · PriceScout: Agentic Analyst

*MCP in Action · AI Engineering with Claude Nanodegree · built from Module 12 (brief, setup, instructions, submission page, rubric)*

> ⚠️ **Deadline:** the classroom shows **September 8, 2026**, and that date has passed. Check your classroom for your current due date or an extension before planning.
>
> **About this guide**
> - Everything graded comes from the course's own pages (verbatim copies are in `Module-12-PriceScout-Project.md`).
> - I haven't seen your actual `starter_server.py` / `starter_client.py`. Upload them and I can check them line by line against the rubric.
> - Code here is **scaffolding**: course-provided lines plus structure. Write and test your own version.
> - ⚠ **verify** marks anything that changes with versions (model IDs, SDK return shapes).

---

## Contents

1. [What is graded, and how](#1-what-is-graded-and-how)
2. [Systems and deliverables](#2-systems-and-deliverables)
3. [Environment setup (project only)](#3-environment-setup-project-only)
4. [Step-by-step runbook](#4-step-by-step-runbook)
5. [Evidence file and zip layout](#5-evidence-file-and-zip-layout)
6. [Writing guide by rubric line](#6-writing-guide-by-rubric-line)
7. [Cross-system synthesis cheat sheet](#7-cross-system-synthesis-cheat-sheet)
8. [Stand-out extensions](#8-stand-out-extensions)
9. [Troubleshooting](#9-troubleshooting)
10. [Copy-and-fill outline (optional README / evidence notes)](#10-copy-and-fill-outline)
11. ["Defend your design" drill](#11-defend-your-design-drill)
12. [What each artifact proves](#12-what-each-artifact-proves)
13. [Final pre-submission checklist](#13-final-pre-submission-checklist)

---

## 1. What is graded, and how

| Aspect | What the course says |
|---|---|
| Grader | Udacity mentors, using the rubric (M12 · Project Overview) |
| What you submit | **Code + proof it works**, in one `mcp_project_submission.zip` (M12 · Preparing for Submission) |
| Evidence | **3 screenshots** in one file, `evidence.pdf` or `evidence.md`, in order: scrape → comparison → `show data` |
| Written reflection | **None.** The rubric has no essay or brief line. Your explanation lives in your code, logs, and screenshots |
| Citation rules | **None stated** |
| Rubric sections | Custom MCP Server (2 lines) · AI-Powered MCP Client (5 lines) · Orchestrate an Agentic Workflow (3 lines) · optional stand-out suggestions |
| Screenshot-graded lines | "Demonstrate comparison Q&A" and "Demonstrate scraping success" name a screenshot explicitly. `show data` proves the SQLite line |
| Code-graded lines | Each rubric line names an exact function and behaviour (see §12) |

**What this means:** reviewers read your functions against very specific wording ("exactly as specified", "60-second read timeout", "list of dicts containing name, description, input_schema"). Matching the wording matters as much as the code working.

---

## 2. Systems and deliverables

```mermaid
flowchart LR
    U([You at Query:]) --> H
    subgraph H["Host: starter_client.py"]
      CS[ChatSession loop] <--> LLM[Claude · Messages API]
      CS --> DX[DataExtractor]
    end
    CS -- stdio --> S1["Scraper server (yours)<br/>key: llm_inference"]
    CS -- stdio --> S2["SQLite server (pre-built)"]
    CS -- stdio --> S3["Filesystem server (pre-built, npx)"]
    DX -- write_query --> S2
    S1 --> FC[(Firecrawl)]
    S1 --> F[(scraped_content/ + scraped_metadata.json)]
    S2 --> DB[(SQLite: pricing_plans)]
```

| System | Source lesson | Folder / file | Run command | Expected test count | Key artifact |
|---|---|---|---|---|---|
| Custom scraper server | M06 pattern, M12 | `starter_server.py` (project root) | Launched by the client via `uv run starter_server.py` (from `server_config.json`) | **Not stated in the course** | `scraped_content/{provider}_{format}.txt`, `scraped_metadata.json` |
| MCP client + agent loop | M03, M08, M11, M12 | `starter_client.py` | `python starter_client.py` | Not stated | Screenshots 1 and 2; console logs |
| SQLite server | M12 (pre-built) | Configured in `server_config.json` | Started by the client | — | `pricing_plans` rows; Screenshot 3 |
| Filesystem server | M12 (pre-built, Node.js) | Configured in `server_config.json` | Started by the client via `npx` | — | Connection at startup |
| Config | M12 | `server_config.json` (`"mcpServers"`) | — | — | `"llm_inference"` → `starter_server.py` |

Starter files: `udacity/cd14712-exercises` (also preloaded in the workspace).

---

## 3. Environment setup (project only)

| Item | Requirement |
|---|---|
| Python | **3.10+**, with `asyncio` |
| Package manager | `uv`: `uv venv`, activate, `uv sync` (reads `pyproject.toml`) |
| Node.js | Needed for `npx` (filesystem server) |
| Virtual environments | **One** `.venv` for the project; the course doesn't call for separate venvs |
| Keys in `.env` | `ANTHROPIC_API_KEY=…` and `FIRECRAWL_API_KEY=fc-…` (free key from firecrawl.dev → API Keys → "Default") |
| Base URL | The project pages don't mention one. If your key starts with `voc-`, Module 01 says calls must go through `https://claude.vocareum.com`. ⚠ **verify** whether the starter client sets it; locally, a proxy key sent to the default endpoint gives a 401 (M11) |
| Model | Instructions: `claude-sonnet-4-5-20250929`. Rubric example: `claude-3-5-sonnet-20240620`. ⚠ **verify** what your key accepts |
| Cost | Workspace key budget **$5.00**; the course says no expensive reasoning models are needed. Firecrawl free tier has credits too. Answer comparisons from **stored** data to avoid re-scraping (course tip) |
| Offline options | **None in the course.** The project needs live Anthropic and Firecrawl calls |
| Local config change | In `server_config.json`, change `"args": ["run", "mcp-project/server.py"]` to `["run", "starter_server.py"]` |

```bash
uv venv
source .venv/bin/activate          # Windows PowerShell: .venv\Scripts\Activate.ps1
uv sync
```

---

## 4. Step-by-step runbook

### Task 0 · Environment check

| | |
|---|---|
| Do | Create `.env`; fix `server_config.json`; run `node -v` and `python --version` inside the venv |
| Expect | Python ≥ 3.10; Node available |
| Capture | Nothing to submit |
| **Record:** | Python version · Node version · model ID you'll use |

### Task 1.1 · `scrape_websites` (server)

Logic in the order the course specifies:

```python
@mcp.tool()
def scrape_websites(websites: dict[str, str], formats: list[str] = ["markdown", "html"]) -> list[str]:
    """(keep the starter's docstring; Claude reads it to pick this tool)"""
    # 1. Load scraped_metadata.json, or {} if it's missing or empty
    # 2. successful_scrapes = []
    # 3. for provider_name, url in websites.items():
    #      try:
    #        logger.info(f"Scraping {provider_name}: {url}")
    #        scrape_result = app.scrape(url, formats=formats).model_dump()   # course-provided  ⚠ verify shape
    #        metadata = {name, url, domain, scraped_at}
    #        if scrape_result.get("success", False):
    #            write SCRAPE_DIR/f"{provider_name}_{format_type}.txt" for each format
    #            metadata["content_files"] = {format_type: filename, ...}
    #            metadata["title"], metadata["description"] = from scrape_result
    #            successful_scrapes.append(provider_name)
    #        else:
    #            log the error from scrape_result
    #        scraped_metadata[provider_name] = metadata
    #      except Exception as e:
    #        log it and keep going
    # 4. Write the whole dict back to scraped_metadata.json
    # 5. Log the summary, e.g. f"Successfully scraped {len(successful_scrapes)} out of {len(websites)} websites"
    # 6. return successful_scrapes
```

| | |
|---|---|
| Expect | One `.txt` per format per successful provider; metadata with **name, url, domain, scraped_at, content_files, title, description**; return list length = successes |
| Capture | (Later) Screenshot 1 shows the success count |
| **Record:** | ⟨successes⟩ out of ⟨attempted⟩ · providers that failed and why |

### Task 1.2 · `extract_scraped_info` (server)

```python
@mcp.tool()
def extract_scraped_info(identifier: str) -> str:
    # try: load metadata
    #   for provider_name, metadata in scraped_metadata.items():
    #     if identifier in (provider_name, metadata.get("url", ""), metadata.get("domain", "")):
    #       result = metadata.copy()
    #       if "content_files" in metadata:
    #           result["content"] = {fmt: <file text> for fmt, filename in metadata["content_files"].items()}
    #       return json.dumps(result, indent=2)
    # except FileNotFoundError / JSON errors: fall through
    # return f"There's no saved information related to identifier '{identifier}'."
```

| | |
|---|---|
| Expect | Name, full URL, and domain all return the same JSON; an unknown identifier returns the plain-text message |
| **Record:** | Identifiers you tested · whether all three match styles worked |

### Task 2 · Client pieces (`starter_client.py`)

| Piece | Must do (rubric and course wording) |
|---|---|
| `Configuration.load_config` | Open the file → `json.load` → if `"mcpServers"` is missing, raise → return the config (keep the provided `try/except`) |
| `Server.initialize` | `StdioServerParameters(command=command, args=self.config["args"], env={**os.environ, **self.config["env"]} if self.config.get("env") else None)` |
| `Server.list_tools` | Check that the session exists → `await self.session.list_tools()` → `{"name": tool.name, "description": tool.description, "input_schema": tool.inputSchema}` |
| `Server.execute_tool` | **Retry loop**; every attempt logs `Executing {tool_name}...` and calls `session.call_tool(name=…, arguments=…, read_timeout_seconds=timedelta(seconds=60))`, returning on success |
| `DataExtractor.extract_and_store_data` | `for plan in pricing_data.get("plans", []):` run the provided `write_query` INSERT **exactly** (column order, `json.dumps` on features) |
| `ChatSession.process_query` | Real model; text → `full_response += content.text + "\n"`; append the assistant content; single-text exit; the full 7-step `tool_use` loop |
| `ChatSession.show_stored_data` | Provided `read_query` (newest 5) → header prints → bullet per row → closing `"=" * 50` |

The retry loop shape:

```python
attempt = 0
while attempt < retries:
    try:
        logging.info(f"Executing {tool_name}...")
        result = await self.session.call_tool(name=tool_name, arguments=arguments,
                                              read_timeout_seconds=timedelta(seconds=60))
        return result
    except Exception as e:
        attempt += 1
        logging.warning(f"Error executing tool: {e}. Attempt {attempt} of {retries}.")
        if attempt < retries:
            await asyncio.sleep(delay)
        else:
            raise
```

The 7-step tool-use loop (structure only):

```python
# inside: elif content.type == "tool_use":
assistant_content.append(content)                                      # 1 append the request
messages.append({"role": "assistant", "content": assistant_content})
tool_id, tool_args, tool_name = content.id, content.input, content.name # 2
server = <server whose tools include tool_name>                         # 3
result = await server.execute_tool(tool_name, tool_args)                # 4
messages.append({"role": "user", "content": [{"type": "tool_result",    # 5
                 "tool_use_id": tool_id, "content": result.content}]})
response = self.anthropic.messages.create(model=…, max_tokens=…,       # 6
                                          tools=available_tools, messages=messages)
if len(response.content) == 1 and response.content[0].type == "text":   # 7
    full_response += response.content[0].text + "\n"
    process_query = False
```

| | |
|---|---|
| Expect | The client starts and connects to **3 servers**; you get a `Query:` prompt |
| **Record:** | Number of tools listed per server (from your logs) · model ID used |

### Task 3 · Run the three test prompts

| # | Prompt | Expect | Capture | **Record:** |
|---|---|---|---|---|
| 1 | `scrape these sites: {'cloudrift': 'https://www.cloudrift.ai/inference', 'deepinfra': 'https://deepinfra.com/pricing', 'fireworks': 'https://fireworks.ai/pricing#serverless-pricing', 'groq': 'https://groq.com/pricing'}` | A success count such as "Successfully scraped 4 out of 4 websites" | **Screenshot 1:** the command + success line | ⟨n⟩ out of 4 |
| 2 | `Compare cloudrift ai and deepinfra's costs for deepseek v3` | A full natural-language comparison | **Screenshot 2:** the query + full answer | Which tools were called (from logs) |
| 3 | `show data` | A header, then bullets: company, plan, input/output token prices | **Screenshot 3:** `Query: show data` + table | Number of rows shown (max 5) |

Optional extra checks (not screenshotted): the two single-provider questions from the README ("How much does cloudrift ai … charge for deepseek v3?", "How much does deepinfra … charge for deepseek v3").

---

## 5. Evidence file and zip layout

Exactly as the submission page requires:

```text
<your-project-folder>/             → zipped as mcp_project_submission.zip
├── evidence.pdf   (or evidence.md) ← Screenshot 1, 2, 3 in that order
├── starter_server.py               ← completed server
├── starter_client.py               ← completed client (Anthropic API)
├── server_config.json              ← "llm_inference" → starter_server.py
├── pyproject.toml
├── uv.lock
└── README.md
```

**Delete before zipping:** `.env` (never share it) · `test.db` · `scraped_content/` · `.venv/` · every `__pycache__/`.

**Zip:** from *outside* the folder, right-click → Compress (macOS) or Send to → Compressed folder (Windows). Name it `mcp_project_submission.zip`. The limit is 500 MB uncompressed.

**Final check (course step 5):** move the zip elsewhere, unzip it, confirm every required file (especially the evidence) is there and every deleted item is gone.

---

## 6. Writing guide by rubric line

**This project has no graded written brief.** The rubric grades code and screenshots only. Writing still helps in two optional places: your `README.md` (already a required file) and short captions in `evidence.md`. Use this to make each rubric line easy for the reviewer to tick. Fill in ⟨placeholders⟩ from **your own** run; never copy these as results.

| Rubric line | What to explain | Design reason (course vocabulary) | Artifact to point at | Skeleton sentence |
|---|---|---|---|---|
| `scrape_websites` | It saves content and metadata and returns the successes | Tools are just functions (M06); one failure doesn't stop the batch, since errors are handled per provider (M06/M08) | `scraped_metadata.json` keys; Screenshot 1 | "`scrape_websites` saved ⟨formats⟩ for ⟨n⟩ of ⟨m⟩ providers and recorded all seven metadata keys; failures were logged and skipped." |
| `extract_scraped_info` | Matches name, URL, or domain; no-match is a message, not an error | Informative returns; never raise across the tool boundary (M08) | Your test calls | "Lookups by ⟨name⟩, ⟨url⟩ and ⟨domain⟩ return the same JSON; an unknown identifier returns a plain-text notice." |
| List tools | Shape matches the Messages API | `{name, description, input_schema}` scoped tool list (M08) | Startup logs | "The client lists ⟨k⟩ tools across three servers and passes them to Claude unchanged in shape." |
| Execute with retries | Retry loop + 60 s timeout | Recovery decided in the harness, not the model (M08) | Log lines | "Each tool call retries up to ⟨r⟩ times with a 60-second read timeout." |
| Store in SQLite | Provided INSERT, unchanged | Reuse a pre-built server (M02, M11 build vs reuse) | Screenshot 3 | "Pricing plans are written through the SQLite MCP server's `write_query`, exactly as the course specifies." |
| Tool-use loop | 7 steps; stops on a text-only response | The harness loop around the model (M08, M11) | Screenshot 2 + logs | "For ⟨query⟩, Claude called ⟨tools⟩ before answering in text." |
| Show stored data | Newest rows, formatted | Read through MCP, not direct SQL | Screenshot 3 | "`show data` printed ⟨rows⟩ recent plans from `pricing_plans`." |
| Multi-server workflow | Three servers, correct delegation | Host → one client per server over stdio (M03) | Startup logs, Screenshots 1–3 | "The client connects to the scraper, SQLite and filesystem servers over stdio and routes each tool call to the server that owns it." |
| Comparison screenshot | Full answer shown | Answer from stored data to save credits (course tip) | Screenshot 2 | — (the screenshot is the evidence) |
| Scraping screenshot | Success count visible | — | Screenshot 1 | — |

---

## 7. Cross-system synthesis cheat sheet

The rubric's "Orchestrate an Agentic Workflow" section asks you to connect the three servers into one workflow. Here's how they connect:

| Question | Scraper (custom) | SQLite (pre-built) | Filesystem (pre-built) |
|---|---|---|---|
| Role in the brief | "Web researcher" | "Memory" | Read/write local files; shows MCP works across languages |
| Built or reused? | **Built**: the workflow is specific to you | **Reused**: a generic need | **Reused**: a generic need |
| Language | Python (FastMCP) | Pre-built | Node.js via `npx` |
| Transport | stdio | stdio | stdio |
| Called by | Claude via the tool-use loop | `DataExtractor` (`write_query`), `show data` (`read_query`), and Claude if it chooses | Claude if it chooses |
| Writes | `.txt` files + metadata JSON | `pricing_plans` rows | Local files |
| Evidence | Screenshot 1 | Screenshot 3 | Startup connection |

**Data flow:** question → Claude picks a tool → the client finds the server that owns it → stdio JSON-RPC call → result goes back as a `tool_result` → Claude answers. Pricing is stored in SQLite, so follow-up questions can be answered from stored data.

**One-line synthesis:** *Build only what's yours (the scraper), reuse what's generic (SQLite and filesystem), and let one client loop route each request to the server that owns the tool.*

---

## 8. Stand-out extensions

From the rubric, each with a minimal approach:

| Suggestion | Minimal implementation | Module link |
|---|---|---|
| Retry/backoff, robots-aware crawling, per-provider rate limits, deduplication | Exponential delay in `execute_tool`; `urllib.robotparser` check; skip duplicate URLs in a batch | M08 (retry only transient failures) |
| Caching with timestamps + `--force` | Skip a provider if `scraped_at` is recent unless `force=True` (a tool parameter) | M06 tool params |
| "Pricing change alert" tool | Keep the previous file; `difflib` against the new one; return a summary | M06 new tool; M08 single purpose |
| Unit tests + smoke test | Tests for both tools; check the DB schema; scrape-to-answer flow | M10 separate logic for testing |
| CLI that streams tool events | Print scrape → parse → DB write → answer as each happens | M11 gateway / audit idea |

Pick one or two, do them well, and mention them in `README.md`.

---

## 9. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Scraper server won't start | Config still says `mcp-project/server.py` | Point it at `starter_server.py` |
| Auth errors | `.env` not loaded, or the environment wasn't passed to the subprocess | `load_dotenv()`; keep the `{**os.environ, …}` merge |
| 401 with a `voc-` key locally | Missing Vocareum base URL (M01, M11) | Use `https://claude.vocareum.com` ⚠ verify against the starter |
| Every scrape "fails" though content arrived | Firecrawl return shape differs (no top-level `success`, metadata nested) ⚠ verify | Log `scrape_result.keys()` once and adapt |
| Client hangs or output is garbled | Something prints to stdout inside the stdio server (stdout carries the protocol, M03) | Use the logger only |
| `show data` crashes on `content[0]["text"]` | Content items are objects | Try `.text` (the course comment says `.text`) |
| `json.loads` fails on rows | The server returned non-JSON text | Print the raw text first |
| INSERT fails for some plans | A `'` inside a value breaks the f-string SQL | Keep the SQL as provided; sanitize values; note the limitation |
| API error about `tool_use` IDs | `tool_result` sent without the preceding assistant `tool_use` turn, or with the wrong ID | Follow steps 1 and 5 in order |
| Budget drains fast | Re-scraping, or sending large HTML to Claude | Answer from stored data; prefer markdown |
| `npx` fails | Node.js missing | Install Node.js |

---

## 10. Copy-and-fill outline

*Optional. It **supplements** the official requirement (an evidence file with three screenshots in order) and never replaces it. Fill ⟨placeholders⟩ from your own run.*

```markdown
# PriceScout — Evidence

## Screenshot 1 — Scraping
<image>
Command: scrape these sites: {...}
Result: ⟨n⟩ out of 4 websites scraped successfully.

## Screenshot 2 — Comparison Q&A
<image>
Query: Compare cloudrift ai and deepinfra's costs for deepseek v3
Tools used: ⟨from logs⟩

## Screenshot 3 — Stored data
<image>
Query: show data → ⟨rows⟩ rows from pricing_plans.
```

```markdown
# README additions (optional)

## How it works
Client (Claude) ↔ 3 MCP servers over stdio: scraper (custom), SQLite, filesystem (pre-built).

## Design notes
- Built vs reused: ⟨one sentence⟩
- Error handling: ⟨per-provider try/except; retries ⟨r⟩ × 60 s⟩
- Known limitation: f-string SQL from the starter; ⟨how you mitigated it⟩

## Stand-out features (if any)
- ⟨feature⟩: ⟨how to run it⟩
```

---

## 11. "Defend your design" drill

| # | Reviewer question | Reason to give | Artifact to cite |
|---|---|---|---|
| 1 | Why is Claude not calling the servers itself? | Claude only *requests* tools; the host/client runs them over MCP and returns `tool_result` (M03, M08) | `process_query` |
| 2 | Why does each server get its own session? | MCP uses one client per server (1:1), which also keeps security boundaries (M03) | `Server` class |
| 3 | Why stdio for all three? | They all run locally as subprocesses; Streamable HTTP is for remote servers (M03) | `server_config.json` |
| 4 | Why build the scraper but reuse SQLite and filesystem? | Build vs reuse: workflow-specific → build, generic → reuse; this is MCP solving M×N (M02, M11) | Folder contents |
| 5 | Why does one failing site not stop the batch? | Per-provider `try/except`; failures are logged and the count shows partial success (M06, M08) | Screenshot 1, logs |
| 6 | Why return a list from `scrape_websites`? | The rubric requires length = successes; it's also an informative return (M09) | Tool code |
| 7 | Why is "no saved information" a message, not an exception? | Tools shouldn't raise across their boundary; it's a valid answer (M08) | `extract_scraped_info` |
| 8 | Why match on name, URL, *and* domain? | Claude may pass any of them; the rubric requires all three | Test calls |
| 9 | Why `{name, description, input_schema}`? | It's the Messages API tool-definition shape (M08 bridge) | `list_tools` |
| 10 | Why retry, and why 60 s? | Network calls fail intermittently; the rubric sets the timeout; ideally retry only transient failures (M08) | `execute_tool` |
| 11 | Why must the assistant `tool_use` turn come before `tool_result`? | Each result answers a specific request ID in the previous assistant turn | `process_query` |
| 12 | How does the loop know when to stop? | A text-only response ends it (course spec); `stop_reason` is the more robust signal (M11) | `process_query` |
| 13 | Why store in SQLite at all? | Follow-ups use stored data instead of re-scraping, which saves credits and budget (course tip) | Screenshot 3 |
| 14 | Why not edit the provided INSERT? | The rubric says "exactly as specified"; note the quoting limitation instead | `DataExtractor` |
| 15 | How are secrets handled? | Externalized in `.env`, deleted before zipping, never committed (M01, M11) | Zip contents |
| 16 | How does this show MCP is language-agnostic? | The Python client drives a Node.js filesystem server over the same protocol (M01, M12) | Startup logs |

---

## 12. What each artifact proves

| Artifact | Proves | Rubric line |
|---|---|---|
| `scraped_content/*.txt` + `scraped_metadata.json` (shown in a run; deleted before zipping) | Scraping, saving, and metadata work | Implement `scrape_websites` |
| `starter_server.py` · `scrape_websites` | List return, 7 keys, per-provider handling | Implement `scrape_websites` |
| `starter_server.py` · `extract_scraped_info` | Name/URL/domain match, JSON string, no-match message | Implement `extract_scraped_info` |
| `Server.list_tools` | Session check + correct dict shape | List available MCP tools |
| `Server.execute_tool` | Retry loop, logging, 60 s timeout | Execute tools with retries |
| `DataExtractor.extract_and_store_data` | Exact INSERT over `plans` | Persist structured pricing to SQLite |
| `ChatSession.process_query` | Model set, text handling, 7-step loop | Drive tool use via LLM |
| `ChatSession.show_stored_data` + **Screenshot 3** | Reads and prints stored rows | Display recently stored data · Persist to SQLite |
| **Screenshot 1** | The scrape command + success count | Demonstrate scraping success · Orchestrate workflow |
| **Screenshot 2** | Comparison query + full answer | Demonstrate comparison Q&A · Orchestrate workflow |
| `server_config.json` | Three servers configured; scraper path correct | Orchestrate a multi-agent MCP workflow |
| `README.md` notes (optional) | Stand-out features explained | Suggestions to stand out |

---

## 13. Final pre-submission checklist

**Code**
- [ ] `scrape_websites`: files per `{provider}_{format}.txt`; 7 metadata keys; list return
- [ ] `extract_scraped_info`: name/URL/domain match → `json.dumps(result, indent=2)` with `content`; no match → message
- [ ] `load_config` checks `mcpServers`; `initialize` uses the given `StdioServerParameters`
- [ ] `list_tools`: session check + `name` / `description` / `input_schema`
- [ ] `execute_tool`: retry loop + log + 60 s timeout + return
- [ ] `extract_and_store_data`: provided INSERT unchanged
- [ ] `process_query`: real model ⚠ verify; text handling; 7-step loop
- [ ] `show_stored_data`: provided query, header, bullets, separator

**Evidence**
- [ ] Screenshot 1: scrape command + success count
- [ ] Screenshot 2: comparison query + full answer
- [ ] Screenshot 3: `Query: show data` + table
- [ ] Saved in order as `evidence.pdf` or `evidence.md`

**Folder and zip**
- [ ] Deleted `.env`, `test.db`, `scraped_content/`, `.venv/`, `__pycache__/`
- [ ] Present: evidence, `starter_server.py`, `starter_client.py`, `server_config.json`, `pyproject.toml`, `uv.lock`, `README.md`
- [ ] `server_config.json` points at `starter_server.py`
- [ ] No keys anywhere: `grep -rE "sk-ant-|voc-|fc-[A-Za-z0-9]{8,}" --include=*.py --include=*.json --include=*.md .` returns nothing beyond placeholders
- [ ] Zipped as `mcp_project_submission.zip` (< 500 MB), unzipped elsewhere, contents checked

**Deadline**
- [ ] ⚠️ The posted due date (**September 8, 2026**) has passed. Confirm your current deadline in the classroom before you submit.
