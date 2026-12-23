# PriceScout — Screenshot Instructions

The rubric asks for three screenshots from one run of the client, plus an `evidence` document with those screenshots pasted in order. This file lists exactly what each screenshot must show. `evidence.md` already contains the text version of each output, which you can use as a reference.

---

## Before you start

1. **Check the environment.** Run this from the project folder:

   ```bash
   .venv/bin/python --version   # should say Python 3.11.18
   ```

2. **Check the keys.** `.env` must contain `ANTHROPIC_API_KEY`, `ANTHROPIC_BASE_URL`, and `FIRECRAWL_API_KEY`. Do not open the file on screen while recording, because the keys would show up in the screenshot.

3. **Start from a clean state (optional but recommended).** Delete `test.db` and `scraped_content/` so the database and scrape folder are built during your run.

4. **Use a clean terminal.** Make the window wide enough that the table and the long scrape command do not wrap badly. Clear the screen (`clear`) before you start.

5. **Start the client:**

   ```bash
   cd /voc/work/claude_eng-2
   source .venv/bin/activate        # or just use .venv/bin/python
   python starter_client.py
   ```

   Wait until you see:

   ```
   Connected to 3 server(s)
   Data extraction enabled
   MCP Chatbot with Data Extraction Started!
   Query:
   ```

   The start-up can take about 30–60 seconds the first time, because the SQLite and filesystem servers download.

---

## Screenshot 1 — Scraping

**Type this at the `Query:` prompt:**

```
scrape these sites: {'cloudrift': 'https://www.cloudrift.ai/inference', 'deepinfra': 'https://deepinfra.com/pricing', 'fireworks': 'https://fireworks.ai/pricing#serverless-pricing', 'groq': 'https://groq.com/pricing'}
```

**The screenshot must show, in one frame:**

- The `Query:` line with the full command you typed.
- The log lines `Scraping cloudrift`, `Scraping deepinfra`, `Scraping fireworks`, `Scraping groq`.
- The success line: `Scraped 4 of 4 websites successfully: ['cloudrift', 'deepinfra', 'fireworks', 'groq']`.
- The bot's reply beneath it (it should confirm that all four sites were scraped).

**Wait** until the bot's reply has finished printing and the next `Query:` prompt is showing before you take the screenshot.

**Reference:** `evidence.md`, Test 1.

---

## Screenshot 2 — Asking a question

**Type this at the `Query:` prompt:**

```
Compare cloudrift ai and deepinfra's costs for deepseek v3
```

**The screenshot must show, in one frame:**

- The `Query:` line with the full comparison question.
- The bot's full answer in natural language. It should cover CloudRift, DeepInfra, and the per-million-token prices.
- The `Query:` prompt again after the answer.

**Notes:**

- The model's wording can differ from run to run. Screenshot whatever your run produces. Do not edit or retype it.
- The answer may be long. If it scrolls past the top of the window, make the window taller, or take the screenshot after scrolling so the question and the start of the answer are both visible. If you cannot fit the whole answer in one frame, take two screenshots and label them 2a and 2b.
- Do not run this query before Screenshot 1, because the bot needs the scraped data.

**Reference:** `evidence.md`, Test 2.

---

## Screenshot 3 — Checking the database

**Type this at the `Query:` prompt:**

```
show data
```

**The screenshot must show, in one frame:**

- The `Query:` line with `show data`.
- The heading `Recently Stored Data:` and the `=====` lines.
- The `Pricing Plans:` section with the stored rows (`• company: plan - Input Token $x, Output Tokens $y`).

**Notes:**

- The rows come from `pricing_plans` in `test.db`, so the table must show data from your own run.
- If the table is empty, run Screenshot 2 again and then `show data`. An empty table means the extraction step did not save anything.

**Reference:** `evidence.md`, Test 3.

---

## Putting the screenshots into the evidence document

1. Create `evidence.md` or `evidence.pdf` in the project folder.
2. Paste the three screenshots **in order**: 1, 2, 3. Add a short heading above each one (for example, "Test 1 — Scraping"). If you took 2a and 2b, paste both under the Test 2 heading.
3. You can keep the text versions from `evidence.md` under each screenshot, or remove them. Either way, the screenshots must be present.
4. Save the file. If you want a PDF, export it from your editor.

---

## After the screenshots

1. Quit the client by typing `quit` at the prompt.
2. Check that no `starter_server.py` processes are left running:

   ```bash
   ps -ef | grep starter_ | grep -v grep
   ```

3. Clean the project folder before zipping. Delete these, as the rubric requires:
   - `.env`
   - `test.db`
   - `scraped_content/`
   - `.venv/`
   - every `__pycache__/` folder

4. Check that these files remain:
   - `evidence.md` or `evidence.pdf`
   - `starter_server.py`
   - `starter_client.py`
   - `server_config.json`
   - `pyproject.toml`
   - `uv.lock`
   - `README.md`

5. Zip the **folder** (not its contents) into `mcp_project_submission.zip`, then unzip it somewhere else to check the contents.

---

## Checklist

- [ ] Python 3.11 venv used for the run
- [ ] Screenshot 1: scrape command plus `Scraped 4 of 4 websites successfully`
- [ ] Screenshot 2: comparison question plus the full bot answer
- [ ] Screenshot 3: `show data` plus the formatted pricing table
- [ ] Screenshots pasted into `evidence.md` / `evidence.pdf` in order 1, 2, 3
- [ ] Keys not visible in any screenshot
- [ ] Folder cleaned (`.env`, `test.db`, `scraped_content/`, `.venv/`, `__pycache__/` removed) after the screenshots are taken
