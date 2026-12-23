# Module 12 · PriceScout: Agentic Analyst

*MCP in Action (Course 2 of 4) · AI Engineering with Claude Nanodegree*

**At a glance:** 7 pages · 0 videos (0 with transcript) · 0 exercises · 0 checkpoints · 0 reflections · answers: n/a

> ⚠️ **Deadline:** the classroom shows **September 8, 2026**, which has already passed. Check your classroom for your current due date.

## Contents

| # | Screen | Est. time | Checkpoint |
|---|---|---|---|
| 12.1 | [Project Overview](#121-project-overview) | ~3 min |  |
| 12.2 | [Environment Setup](#122-environment-setup) | ~6 min |  |
| 12.3 | [Instructions](#123-instructions) | ~8 min |  |
| 12.4 | [Project Workspace](#124-project-workspace) | ~1 min |  |
| 12.5 | [Preparing for Submission](#125-preparing-for-submission) | ~4 min |  |
| 12.6 | [Rubric](#126-rubric) | ~3 min |  |
| 12.7 | [Project:  PriceScout: Agentic Analyst](#127-project--pricescout-agentic-analyst) | ~1 min |  |
| | [Exercise & Reflection Review](#exercise--reflection-review) | | |
| | [Answer Key](#answer-key) | | |

*Estimated times assume ~200 words/min. The export has no official screen times.*

---

## 12.1 Project Overview

#### Project Introduction

##### PriceScout: The AI-Powered Competitor Analyst

For this project, you're a **Senior Strategy Analyst** at a new, fast-growing AI company. Your company builds infrastructure for developers to run large language models, and you're in a market with *tons* of competition. Everyone is changing their prices, adding new models, and updating features every week.

##### The Problem You Face

Right now, you spend more than *half your week* manually checking competitor websites. You have a spreadsheet open, and you're bouncing between tabs, copying and pasting pricing for models like 'Llama 3' or 'Deepseek v3' from different sites. It's slow, it's tedious, and by the time you finish your report, the data is already old. Your team can't make fast, smart decisions about your own pricing and product strategy because you're always playing catch-up.

##### Your Mission: Build an Automated Intelligence Bot

Your goal is to build a tool that does this work *for* you. We're going to create a chatbot that you can simply ask questions to, like:

- *"How much does DeepInfra charge for Deepseek v3?"*
- *"Go find the pricing for Groq."*
- *"Compare the prices for CloudRift AI and DeepInfra."*

Behind the scenes, this bot will use AI to understand your question, use tools to browse the web, scrape the relevant data, and store it in a database for future use.

#### How You'll Build It with MCP

This is where the **Model Context Protocol (MCP)** becomes so useful. Instead of building one giant, complicated application, you're going to use MCP to connect several small, specialized "agents" or servers.

1. **The LLM Client:** This is our "manager" agent. We'll use the Anthropic Claude model. Its job is to understand our natural language questions and decide *which tools* to use.
2. **The Scraper Server:** This is our "web researcher." We will build this custom MCP server ourselves using Python. Its job is to take a URL, use the Firecrawl service to scrape its content, and save that data.
3. **The Database Server:** This is our "memory." We'll use a pre-built MCP server for SQLite. Its job is to store the data our scraper finds so we can ask questions about it later without having to scrape the same site again.
4. **The Filesystem Server:** A pre-built server (run with `npx`) that lets the client read and write local files. It also shows MCP is language-agnostic — your Python client talks to this Node.js server.

You're not just building a chatbot; you're building an entire *system* of agents that work together.

##### Project Assessment

You'll submit your project and it will be graded by Udacity mentors using a **Rubric you'll find on the following pages**.  Make sure to check the rubric as you complete your project and before you submit it.

## 12.2 Environment Setup

Let's walk through the technical environment you'll be using for this project.

##### 1. The Core Protocol: MCP (Model Context Protocol)

This is the most important concept in the project. **MCP** is the set of rules—the "protocol"—that allows our different pieces of software to talk to each other. It's like the common language our "agents" use.

* **Why we're using it:** Instead of building one giant, complex app, we're building a *system* of small, independent "servers." MCP is the protocol that lets our main client discover and give commands to the server and our database.

##### 2. The Main Application: Python & Asyncio

The entire project is written in **Python**. You'll specifically using modern Python (3.10+) for asynchronous programming.

##### 3. The Client

This is the heart of our application and acts as the "orchestrator."

* **Anthropic API:** This is our LLM, our "brain." We use the `anthropic` Python library to send our user's query to a Claude model. The model's job is to understand the text and decide *if* it needs to use a tool.
* **`mcp` (Client Library):** We use the `mcp` library to manage all our server connections. It handles the low-level work of connecting to the servers listed in `server_config.json`, sending the tool-call commands, and getting the results back.
* **`dotenv`:** A simple but handy library for loading our API keys (like `ANTHROPIC_API_KEY`) from the `.env` file. This keeps our secret keys out of the main code.

##### 4. The "Specialists": The MCP Servers

These are our independent workers.

* **The Custom Scraper :**
    * **FastMCP:** This is a helper from the `mcp` library that makes it *very* easy to turn our Python functions into an MCP server.
    * **Firecrawl:** This is the third-party scraping service. You'll use the `firecrawl-py` library to send a URL to it and get back clean Markdown or HTML. This saves us from having to write a complex web scraper ourselves.

* **The SQLite Server (Pre-built):**
    * You are using a **pre-built MCP server** for SQLite.

* **The Filesystem Server (Pre-built):**
    * This is another pre-built server, this one run using `npx` (from the Node.js world). This shows that MCP is language-agnostic. Our Python client can easily talk to this Node.js server to read or write files.

##### 5. The Environment Manager: `uv`

The project uses `uv` instead of `pip` or `conda`.

* **`uv`:** This is a new, extremely fast Python package manager. It does the job of `pip` (installing packages) and `venv` (creating virtual environments). The `uv sync` command reads our `pyproject.toml` file and installs *exactly* the packages we need, making our setup quick and reproducible.

So, to summarize, the environment is:

* **A "manager" (`client.py`)** that uses an **LLM (`anthropic`)** to make decisions.
* **A "language" (`MCP`)** that lets the manager talk to its workers.
* **A team of "workers" (`MCP servers`)** that perform special tasks: one **custom Python server (`server.py`)** for scraping and two **pre-built servers** for databases and files.
* All of it is built in **Python** using modern **`asyncio`** and managed by a fast packager called **`uv`**.

#### Workspace Instructions

1. On the following pages, you'll find a workspace with all of the necessary tooling already installed.  
1. The workspace on the following page contains the starter code for the project
1. If you** click on the "Cloud Resources" tab above**, you'll find an Anthropic API key for you to use in your project. ** This key has a $5.00 budget, so use it wisely**, there is no need to use expensive  reasoning models in this project.

#### Local Machine Instructions

##### Setting Up Your Local Environment

If you prefer to work locally instead of in the provided online workspace, here is a complete guide to getting your environment set up.

##### Step 1: Get the Project Files

First, download the project files (including `starter_server.py`, `starter_client.py`, `pyproject.toml`, `server_config.json`, etc.) to a folder on your computer.

##### Step 2: Install Prerequisite Tools

You'll need three main tools installed on your system:

1. **Python (version 3.10 or newer):** This project requires Python 3.10 or higher. You can download it from [python.org(opens in a new tab)](https://www.python.org/downloads/).
2. **`uv` (the Python packager):** We use `uv` to manage our Python packages. It's incredibly fast. The `README.md` also mentions it. You can install it by following the instructions at [astral.sh/uv(opens in a new tab)](https://docs.astral.sh/uv/getting-started/installation/). A common command is:

   ```bash
   # For macOS, Linux, or WSL
   curl -LfsS https://astral.sh/uv/install.sh | sh
   ```
3. **Node.js (for `npx`):** One of our MCP servers (the `filesystem` server) is run using `npx`, which comes with Node.js. You can download it from [nodejs.org(opens in a new tab)](https://nodejs.org/en/download).

##### Step 3: Create Your Virtual Environment

Once the tools are installed, open your terminal (like Terminal, PowerShell, or Command Prompt) and navigate into your project folder:

```bash
cd path/to/your/mcp-project
```

Now, let's create a Python virtual environment using `uv`:

```bash
# This creates a new virtual environment in a folder named .venv
uv venv
```

##### Step 4: Activate and Sync Your Environment

Next, you need to "activate" this environment. This tells your terminal to use this specific environment's Python and packages.

```bash
# On macOS or Linux
source .venv/bin/activate

# On Windows (PowerShell)
.venv\Scripts\Activate.ps1
```

With your environment active, install all the project dependencies from the `pyproject.toml` file with a single command:

```bash
# This reads pyproject.toml and installs everything
uv sync
```

##### Step 5: Set Up Your API Keys

The project needs API keys for Anthropic (our LLM) and Firecrawl (our scraper). The code in the starter files is set up to read these from a `.env` file.

1. Create a new file in your project folder named `.env`
2. Open this file in your code editor and add your keys, like this:

   ```makefile
   ANTHROPIC_API_KEY=sk-ant-xxxxxxxxxxxxxxxx
   FIRECRAWL_API_KEY=fc-xxxxxxxxxxxxxxxx
   ```

##### Step 6: Update Your Server Configuration (Important!)

This is a small but critical step. The `starter_client.py` file uses `server_config.json` to know how to start the other MCP servers. The default path for your scraper server is set for the online workspace. You need to update it for your local machine.

1. Open `server_config.json`.
2. Find the `"llm_inference"` server.
3. Change the `"args"` list to point to your `starter_server.py` file. The original path is `"mcp-project/server.py"`, but since your file is in the *same folder*, you can just use its name.

**Find this block:**

```json
"llm_inference": {
    "command": "uv",
    "args": ["run", "mcp-project/server.py"]
},
```

**And change it to this** (to match the file you're editing):

```json
"llm_inference": {
    "command": "uv",
    "args": ["run", "starter_server.py"]
},
```

##### Step 7: You're Ready to Go!

That's it! Your local environment is fully configured. You can now complete the tasks in `starter_server.py` and `starter_client.py` and run your project locally by executing the client file from your activated terminal:

```bash
python starter_client.py
```

## 12.3 Instructions

##### Project Rubric

On the following pages, you'll find the rubric that will be used to assess your project, please check the rubric while completing the project, and before submission.

##### Project Starter Files

If working locally, you can download the starter files from the workspace on the following page.  Just select the files and right click, choose "download file".

To complete the project, your scraper server needs to talk to the Firecrawl service. This requires a free API key.

1. **Go to the Sign-up Page**
Use this link to create a new, free account: [https://www.firecrawl.dev/signin](https://www.firecrawl.dev/signin)
You can sign up quickly using a Google, GitHub, or email account.
1. **Find Your API Key**
Once you have signed in, you will be on your dashboard.
   * On the left-hand menu, click on the **"API Keys"** section.
   * You will see your first API key already created for you, labeled "Default".
1. **Copy Your Key**
Copy the API key (it will be a long string that starts with `fc-...`).
1. **Add the Key to Your Project**
Open the **`.env`** file in your project folder. Paste your Firecrawl API key directly after `FIRECRAWL_API_KEY=`.
Your `.env` file should look like this (but with your real keys):
```bash
FIRECRAWL_API_KEY=fc-your-firecrawl-key-goes-here
```

That's it! Once your key is in the `.env` file, your `starter_server.py` will be able to connect to Firecrawl and scrape the websites.

#### Project Instructions

Here are the step-by-step instructions to guide you through completing this project. We'll build the server's tools first, then wire up the client to use them.

##### Step 0: Prerequisites (Your Environment)

Before you write any code, let's make sure your environment is ready.

1. **Set API Keys:** Create a new file in the root of your project folder named `.env`. This file is used to store your secret API keys. Open it and add your keys from Anthropic and Firecrawl:

```makefile
ANTHROPIC_API_KEY=your-anthropic-key-goes-here
FIRECRAWL_API_KEY=your-firecrawl-key-goes-here
```

1. **Configure Your Server Path:** Open the `server_config.json` file. We need to tell the client how to find and run your `starter_server.py` file.
   Find the `"llm_inference"` server configuration:

```json
"llm_inference": {
"command": "uv",
"args": ["run", "mcp-project/server.py"]
},
```

Change the `"args"` to point to the `starter_server.py` file you will be editing:

```json
"llm_inference": {
 "command": "uv",
 "args": ["run", "starter_server.py"]
},
```

---

##### Step 1: Build Your Scraper Server (`starter_server.py`)

Open `starter_server.py`. This file will become your custom MCP server that scrapes websites. We need to complete the two functions marked as tools.

###### Task 1.1: Complete the `scrape_websites` tool

This function will use Firecrawl to scrape a list of websites, save their content to files, and update a central `scraped_metadata.json` file.

Inside the `scrape_websites` function, replace the `# continue your solution here ...` comment with logic to do the following:

1. **Load Existing Metadata:** Try to open and load `scraped_metadata.json`. If it doesn't exist or is empty, initialize `scraped_metadata` as an empty dictionary `{}`.
2. **Initialize:** Create a list called `successful_scrapes` to hold the names of providers we successfully scrape.
3. **Loop Through Websites:** Iterate over the `websites` dictionary (which contains `provider_name` -> `url` pairs).
4. **Inside the Loop (for each website):**
   - Wrap the scraping logic in a `try...except` block to handle any errors.
   - Log that you are starting to scrape (e.g., `logger.info(f"Scraping {provider_name}: {url}")`).
   - Call Firecrawl: `scrape_result = app.scrape(url, formats=formats).model_dump()`.
   - Create a `metadata` dictionary for this provider, including its name, URL, domain, and scrape time.
   - **If Successful:** Check if `scrape_result.get('success', False)` is true.
     - Save Content: Loop through the `formats` (e.g., 'markdown', 'html'). For each format, get the content from `scrape_result`, create a filename (like `f"{provider_name}_{format_type}.txt"`), and write the content to a file in the `SCRAPE_DIR`.
     - Update Metadata: Add the filenames to your `metadata` dictionary (under a `content_files` key). Add the page `title` and `description` from the scrape result.
     - Add the `provider_name` to your `successful_scrapes` list.
   - **If Failed:** Log the error from `scrape_result`.
   - **Finally:** Add your `metadata` dictionary to the main `scraped_metadata` dictionary (e.g., `scraped_metadata[provider_name] = metadata`).
5. **After the Loop:**
   - Write the *entire* `scraped_metadata` dictionary back to the `scraped_metadata.json` file.
   - Log the final results.
   - Return the `successful_scrapes` list.

###### Task 1.2: Complete the `extract_scraped_info` tool

This function will read the data you just saved.

Inside the `extract_scraped_info` function, replace the `# contine your response here ...` comment with logic to do the following:

1. **Load Metadata:** Open and load the `scraped_metadata.json` file inside a `try...except` block.
2. **Find a Match:** Loop through the `scraped_metadata` dictionary. For each `provider_name` and `metadata` entry, check if your `identifier` matches any of these:
   - The `provider_name`
   - The `metadata.get('url', '')`
   - The `metadata.get('domain', '')`
3. **If a Match is Found:**
   - Make a *copy* of the `metadata` (e.g., `result = metadata.copy()`).
   - Check if the metadata has `'content_files'`. If it does, create a new `result['content']` dictionary.
   - Loop through the `content_files` (e.g., `format_type`, `filename`).
   - Read the content from the file (e.g., `os.path.join(SCRAPE_DIR, filename)`) and store it in `result['content'][format_type]`.
   - Return the `result` dictionary as a formatted JSON string: `return json.dumps(result, indent=2)`.
4. **If No Match/Error:** If the loop finishes with no match or if you hit an error (like `FileNotFoundError`), return a string message like `f"There's no saved information related to identifier '{identifier}'."`.

##### Step 2: Build Your Client Application (`starter_client.py`)

Open `starter_client.py`. This is your "manager" app that will talk to your server. We just need to fill in the sections marked `# complete`.

1. **In** **`Configuration.load_config`:**
   - Implement the logic to open and read the `file_path`.
   - Load the JSON: `config = json.load(f)`.
   - Add error handling (the `try...except` block is provided).
   - Check if `mcpServers` is in the config: `if "mcpServers" not in config: ...`
   - Return the `config`.
2. **In** **`Server.initialize`:**
   - The `server_params` object is empty. Fill it using the `self.config` dictionary:

   ```python
   server_params = StdioServerParameters(
   command=command,
   args=self.config["args"],
   env={**os.environ,** self.config["env"]} if self.config.get("env") else None,
   )
   ```
3. **In** **`Server.list_tools`:**
   - Check if the session exists: `if not self.session: ...`
   - Call the session to get tools: `tools_response = await self.session.list_tools()`.
   - Format the response. The starter code provides the loop; you just need to populate the `tool_def` dictionary:

   ```python
   tool_def: ToolDefinition = {
   "name": tool.name,
   "description": tool.description,
   "input_schema": tool.inputSchema
   }
   ```
4. **In** **`Server.execute_tool`:**
   - Implement the retry loop. The core of the `try` block is:

   ```python
   logging.info(f"Executing {tool_name}...")
   result = await self.session.call_tool(name=tool_name, arguments=arguments, read_timeout_seconds=timedelta(seconds=60))
   return result
   ```
5. **In** **`DataExtractor.extract_and_store_data`:**
   - After loading the `pricing_data`, loop through the plans.
   - Inside the `for plan in pricing_data.get("plans", []):` loop, add the `sqlite_server.execute_tool` call to insert the data into the database.

   ```python
   await self.sqlite_server.execute_tool("write_query", {
   "query": f"""
   INSERT INTO pricing_plans (company_name, plan_name, input_tokens, output_tokens, currency, billing_period, features, limitations, source_query)
   VALUES (
   '{pricing_data.get("company_name", "Unknown")}',
   '{plan.get("plan_name", "Unknown Plan")}',
   '{plan.get("input_tokens", 0)}',
   '{plan.get("output_tokens", 0)}',
   '{plan.get("currency", "USD")}',
   '{plan.get("billing_period", "unknown")}',
   '{json.dumps(plan.get("features", []))}',
   '{plan.get("limitations", "")}',
   '{user_query}')
   """
   })
   ```
6. **In** **`ChatSession.process_query`:**
   - **Model Name:** Change `<ENTER_MODEL_NAME>` to a Vocareum-available model. Use the same dated model the solution uses: `'claude-sonnet-4-5-20250929'`.
   - **`if content.type == 'text':` block:**
     - Add the text to the `full_response`: `full_response += content.text + "\n"`.
     - Add the content to the assistant's message: `assistant_content.append(content)`.
     - Check if this is the *only* content. If so, the model is done:

     ```python
     if len(response.content) == 1:
     process_query = False
     ```
   - **`elif content.type == 'tool_use':` block:**
     - This is the full tool-use loop. The logic is:
       1. Append the tool use request to `assistant_content` and then to `messages`.
       2. Get the tool `id`, `args`, and `name` from the `content`.
       3. Find the `server` that has this tool.
       4. `execute_tool` on that server.
       5. Append the `tool_result` to `messages`.
       6. Call `self.anthropic.messages.create` *again* with the new `messages` list.
       7. Check if the *new* response is just text, and if so, stop the loop.
7. **In** **`ChatSession.show_stored_data`:**
   - Add the tool call to read from the `pricing_plans` table:

```python
pricing = await self.sqlite_server.execute_tool("read_query", {
    "query": "SELECT company_name, plan_name, input_tokens, output_tokens, currency FROM pricing_plans ORDER BY created_at DESC LIMIT 5"
})

print("\nRecently Stored Data:")
print("=" * 50)

print("\nPricing Plans:")
# result.content[0].text is a JSON string of rows — parse it first.
import json
rows = json.loads(pricing.content[0]["text"])
for plan in rows:
    print(f"  • {plan['company_name']}: {plan['plan_name']} - Input Token ${plan['input_tokens']}, Output Tokens ${plan['output_tokens']}")

print("=" * 50)
```

> ℹ️ *The original page never closed this code block, so "Step 3" rendered inside the code. Fixed here.*

###### Step 3: Run and Test Your Project

You are now ready to run your application!

1. **Run the Client:** In your terminal (with your virtual environment activated), run:
```bash
python starter_client.py
```

1. **Test Your Tools:** Your client will start, connect to all 3 servers (your scraper, sqlite, and filesystem), and give you a `Query:` prompt.
2. **Use the Test Prompts** from the `README.md`:
   - First, scrape the sites:
     - `"scrape these sites: {'cloudrift': 'https://www.cloudrift.ai/inference', 'deepinfra': 'https://deepinfra.com/pricing', 'fireworks': 'https://fireworks.ai/pricing#serverless-pricing', 'groq': 'https://groq.com/pricing'}"`
   - Then, ask questions about the scraped content:
     - `"How much does cloudrift ai (https://www.cloudrift.ai/inference) charge for deepseek v3?"`
     - `"How much does deepinfra (https://deepinfra.com/pricing) charge for deepseek v3"`
     - `"Compare cloudrift ai and deepinfra's costs for deepseek v3"`
   - Check your database:
   - Type `show data` to see the structured data your `DataExtractor` saved to the SQLite database.

**Note:** One suggestion would be to read the data from the SQLite database at the time of comparing the costs of Cloudrift AI and DeepInfra, and then execute the comparison prompt on the retrieved data. Otherwise, Scape will read the data again, which may result in additional API credit consumption.

## 12.4 Project Workspace

Starter files: [udacity/cd14712-exercises](https://github.com/udacity/cd14712-exercises) (also preloaded in the classroom workspace).

## 12.5 Preparing for Submission

**Project Rubric**

On the following pages, you'll find the rubric that will be used to assess your project, please check the rubric while completing the project, and before submission.

Your submission will consist of two parts: your completed code and proof that your project works.

##### Step 1: Gather Your Evidence

Before you clean your project folder, you must run your completed application and capture screenshots of it working. This is the most important part of your submission.

1. **Run Your Client:** In your terminal (with your virtual environment activated), run your client:
```bash
python starter_client.py
```

1. **Execute the Test Prompts:** At the `Query:` prompt, you will run the test prompts from the `README.md` file and take screenshots.
   * **Test 1: Scraping**
   Run the scrape command. Make sure your screenshot shows the command you typed and the successful "Successfully scraped 4 out of 4 websites" (or similar) output.
   ```text
   Query: scrape these sites: {'cloudrift': 'https://www.cloudrift.ai/inference', 'deepinfra': 'https://deepinfra.com/pricing', 'fireworks': 'https://fireworks.ai/pricing#serverless-pricing', 'groq': 'https://groq.com/pricing'}
   ```
   **Take Screenshot 1**
   * **Test 2: Asking a Question**
   Run one of the comparison questions. Your screenshot should show the query and the bot's full, natural-language answer.
   ```text
   Query: Compare cloudrift ai and deepinfra's costs for deepseek v3
   ```
   **Take Screenshot 2**
   * **Test 3: Checking the Database**
   Run the `show data` command. This proves your `DataExtractor` worked and saved the information to the SQLite database. Your screenshot must show the `Query: show data` command and the formatted table of pricing plans it prints out.
   ```text
   Query: show data
   ```
   **Take Screenshot 3**
1. **Create Your Evidence File:**
   * Create a single document (e.g., using Google Docs, Word, or a Markdown file) named `evidence`.
   * Paste your three screenshots into this document in order.
   * Save this file in your project folder as **`evidence.pdf`** or **`evidence.md`**.

##### Step 2: Clean Your Project Folder

Now that you have your evidence, you must clean your project folder to remove temporary files, cached files, and personal secrets.

Please **DELETE** the following files and folders from your project directory:

* **`.env`** (This file contains your secret API keys and should **NEVER** be shared.)
* **`test.db`** (This database file is generated automatically.)
* **`scraped_content/`** (This entire folder and all the text files inside it.)
* **`.venv/`** (Your virtual environment folder.)
* Any `__pycache__/` folders you see.

##### Step 3: Check for Required Files

After cleaning, your project folder should contain all the code *and* evidence needed for the reviewer. Please make sure the following files are present:

* **`evidence.pdf`** (or `evidence.md`)
* `starter_server.py` (Your completed server file)
* `starter_client.py` (Your completed client file using the Anthropic API)
* `server_config.json` (Make sure the `"llm_inference"` path points to `starter_server.py`!)
* `pyproject.toml`
* `uv.lock`
* `README.md`

##### Step 4: Create Your ZIP File

You will submit a single `.zip` file containing all the required project files.

1. Navigate to the folder *outside* your project directory.
1. Right-click on your project folder (the one containing `starter_server.py`, `evidence.pdf`, etc.).
1. Choose **"Compress..."** (on macOS) or **"Send to > Compressed (zipped) folder"** (on Windows).
1. Name the resulting zip file `mcp_project_submission.zip`.

##### Step 5: Final Check

To prevent submission issues, a great final step is to check the file you just created:

1. Move your new `.zip` file to a different location (like your Desktop).
1. Unzip it (double-click on macOS or "Extract All..." on Windows).
1. Look inside the new folder. Do you see all the required files from Step 3, **especially your `evidence.pdf` file**?
1. Are all the files you were supposed to delete in Step 2 gone?

If everything looks correct, you are ready to submit.

##### Step 6: Submit Your Project

Upload the single `mcp_project_submission.zip` file you created and checked. You're all done!

## 12.6 Rubric

Use this project rubric to understand and assess the project criteria.

### Custom MCP Server

| Criteria | Submission Requirements |
| --- | --- |
| Implement scrape\_websites tool to scrape, persist, and track metadata | Running the tool creates `scraped_content/` with one file per `{provider}_{format}.txt` for each successful provider and creates/updates `scraped_metadata.json` containing provider `name`, `url`, `domain`, `scraped_at`, `content_files`, `title`, `description`. Tool returns a list whose length equals number of successful scrapes. |
| Implement extract\_scraped\_info tool to load metadata and return file contents | Calling the tool with an identifier that matches provider name, URL, or domain returns a formatted JSON string whose `content` field includes loaded text for each available format; non-matching identifier returns a plain-text message indicating no saved information. |

### AI-Powered MCP Client

| Criteria | Submission Requirements |
| --- | --- |
| List available MCP tools | `Server.list_tools` checks session existence, calls `list_tools()`, and returns a list of dicts containing `name`, `description`, `input_schema`. |
| Execute tools with retries | `Server.execute_tool` contains a retry loop and within each attempt logs execution, calls `session.call_tool(...)` with a 60-second read timeout, and returns the result on success. |
| Persist structured pricing to SQLite via MCP | `DataExtractor.extract_and_store_data` iterates `pricing_data["plans"]` and executes the provided `write_query` insertion exactly as specified (including column order and `json.dumps` for features). |
| Drive tool use via LLM and complete tool-use loop | `ChatSession.process_query` sets a real model name (e.g., `claude-3-5-sonnet-20240620`), appends text chunks to `full_response`, appends assistant content, handles single-text completion exit, and for `tool_use` performs the full 1–7 loop (append tool request, locate server, execute tool, append tool result, call model again, and exit if next response is text only). |
| Display recently stored data from DB | `ChatSession.show_stored_data` executes the provided `read_query`, prints the header lines, iterates result rows, and prints the formatted bullet lines including company, plan, and token pricing, then a closing separator. |

### Orchestrate an Agentic Workflow

| Criteria | Submission Requirements |
| --- | --- |
| Orchestrate a functional multi-agent MCP workflow | The running client connects to three MCP servers (custom scraper, SQLite, filesystem where applicable) and, from natural-language queries, delegates to the correct tools to scrape, analyze, and store competitor pricing, then answer follow-ups using stored data. |
| Demonstrate comparison Q&A | **Screenshot** showing the comparison query `Compare cloudrift ai and deepinfra's costs for deepseek v3` and a full natural-language answer. |
| Demonstrate scraping success | **Screenshot** showing the `scrape these sites: {...}` query and output confirming success count (e.g., “Successfully scraped 4 out of 4 websites” or equivalent success log). |

### Suggestions to Make Your Project Stand Out

- Add a retry/backoff and robots-aware crawl policy with per-provider rate limits and deduplication.
- Implement a caching layer: check `scraped_metadata.json` timestamps and skip re-scraping unless stale, with a `--force` option.
- Add a “pricing change alert” tool that diffs current vs. prior scrapes and summarizes changes in the response.
- Add unit tests for the two tools and a smoke test that validates DB schema and a full scrape-to-answer flow.
- Build a small CLI/terminal UI that streams tool events (scrape → parse → DB write → answer) for transparency.

## 12.7 Project:  PriceScout: Agentic Analyst

Project due on September 8, 2026

Before submitting your project, check the following:

1. All project requirements are met.
2. All rubric items are complete.
3. All project files are placed in a .zip file and ready for upload.

### Submit Project

Upload Zip File

Compress your project file(s) into a single zip file on your computer. 500 MB limit (uncompressed).

---

## Exercise & Reflection Review

This lesson is the graded project, not a practice exercise. The full runbook, brief-writing guide, and "defend your design" drill come in **Phase 3 (`Project-Guide.md`)**. Quick map:

| Task | File and function | Rubric line |
|---|---|---|
| Scrape, save, and track metadata | `starter_server.py` · `scrape_websites` | Custom MCP Server |
| Load saved content by name, URL, or domain | `starter_server.py` · `extract_scraped_info` | Custom MCP Server |
| Load config, start servers, list tools | `starter_client.py` · `Configuration.load_config`, `Server.initialize`, `Server.list_tools` | AI-Powered MCP Client |
| Retry tool calls with a 60-second timeout | `Server.execute_tool` | AI-Powered MCP Client |
| Store pricing in SQLite | `DataExtractor.extract_and_store_data` | AI-Powered MCP Client |
| Tool-use loop | `ChatSession.process_query` | AI-Powered MCP Client |
| `show data` | `ChatSession.show_stored_data` | AI-Powered MCP Client |
| Three screenshots plus the zip | `evidence.pdf` / `.md`, `mcp_project_submission.zip` | Orchestrate an Agentic Workflow |

**Lessons that feed each task:** Module 06 (FastMCP servers), Module 03 (stdio and lifecycle), Module 08 (tool results, descriptions, and the `{name, description, input_schema}` list), and Module 11 (externalized credentials and the stop-reason loop).

---

## Answer Key

This lesson has no quiz questions.
