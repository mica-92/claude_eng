# Module 07 · Integrate MCP Servers

*MCP in Action (Course 2 of 4) · AI Engineering with Claude Nanodegree*

**At a glance:** 5 pages · 2 videos (2 with transcript) · 1 exercise · 0 checkpoints · 0 reflections · answers: n/a

## Contents

| # | Screen | Est. time | Checkpoint |
|---|---|---|---|
| 7.1 | [Introduction to Integrating MCP Servers](#71-introduction-to-integrating-mcp-servers) | ~2 min |  |
| 7.2 | [Demo: Integrating MCP servers with agents](#72-demo-integrating-mcp-servers-with-agents) | ~12 min + video |  |
| 7.3 | [Exercise: Building a Code Quality Reviewer](#73-exercise-building-a-code-quality-reviewer) | ~4 min |  |
| 7.4 | [Exercise Solution: Building a Code Quality Reviewer](#74-exercise-solution-building-a-code-quality-reviewer) | ~9 min + video |  |
| 7.5 | [Module Summary](#75-module-summary) | ~2 min |  |
| | [Exercise & Reflection Review](#exercise--reflection-review) | | |
| | [Answer Key](#answer-key) | | |

*Estimated times assume ~200 words/min. The export has no official screen times.*

---

## 7.1 Introduction to Integrating MCP Servers

You are now ready to expand your agent's abilities far beyond conversation. In this module, you will learn how to connect your agents to the outside world, giving them the power to perform real-world tasks.

#### The Need for External Tools

An agent, by itself, is limited. It can reason and generate text, but it cannot read a file from your computer, check the status of a service, or analyze code in a repository. To become truly useful for complex jobs, an agent needs access to specialized tools and external data.

#### Connecting Agents and Tools

How do you connect an agent to all the different tools you might want to use? Building a custom integration for every single service is complicated and inefficient.

This is where a standardized approach comes in. You will explore the **Model-Context Protocol (MCP)**, which provides a powerful and consistent way for agents and tools to communicate. Think of it as a universal adapter, allowing your agent to plug into services like GitHub or code analysis tools without needing a different connection for each one.

For example, imagine an agent that can:
*   Automatically review a new piece of code for errors using a professional linting tool.
*   Write a detailed quality report based on the tool's findings.
*   Access a project's documentation on GitHub to answer specific questions for a new developer.

#### What You Will Learn

This is precisely what you will build. You will first see how to integrate an agent with a GitHub server to fetch and summarize files. Then, you will put your skills to the test by building your own automated code reviewer—an agent that uses an external tool to analyze code and provide actionable feedback.

By the end of this module, you will be able to build agents that don't just *think*—they *do*. You'll be equipped to extend their capabilities to solve practical problems by connecting them to the tools they need to get the job done.

#### Key Terms

- **MCP (Model-Context Protocol)**
- **ESLint**
- **stdio**
- **Zod**
- **Async generator**

## 7.2 Demo: Integrating MCP servers with agents

Integrating external services into agents using Model-Context Protocol (MCP) creates a standard way for models to communicate with and use external tools. This demonstration shows how to build an agent that connects to a GitHub MCP server to fetch and summarize files from a repository.

The goal is to create a function that, given a repository owner, name, and file path, can fetch the file's content and provide a structured summary. This process shows how MCP standardizes access to external tools, allowing an agent to use services like GitHub without needing a custom API integration for each one.

> 🎬 **Video** — [watch on YouTube](https://www.youtube.com/watch?v=c1j2a24iPJ0)

<details><summary>📜 Video transcript (auto-generated captions)</summary>

Welcome back. Up to now, our agents have been self-contained. They could reason, generate some texts, but they can't reach out and interact with external services. We try to change that in this lesson. Enter MCP, Model Context Protocol. MCP is an open standard that lets AI agents connect to external tools and services through a unified interface. You can plug in your GitHub server, like we're doing here, an SLN server, database server, whatever you like, as long as there is an MCP server for it. There are about 10,000 of them built already or more. Your agent will get new capabilities without writing custom integration code. In the demo, we will look at a GitHub file summarizer, an agent that connects to the GitHub MCP server, fetches a file from any public repository, will use the Anthropic one, and then it returns a structured analysis. Let's look at the code here. The main thing we will deliver is a summarized GitHub file function using the Claude Agent SDK. Let me walk you through the code. If I go to my index file, you can see I have my main function with a summarized public repro file. But before that, I want to show you a super Bare Bones basic example. I'm comment that, and I'm going to walk you through the code of this basic example. Here, we have our Bare Bones agent that we've been using throughout this course. We have a simple prompt, some options, and all tools, and then we just console the result. The interesting part here is that we're learning a new thing that you can put inside the options object, MCP servers. MCP servers takes a record of the name of the server and an McpServerConfig object. That's the type that you want to pass in. This type, if we explore it a bit further, can be any one of these four, and you can go through them at your own time. For now, I will focus on this stdio, and the HttpMcpServerConfig. For stdio, I have the type, the command, the args, and the env. For the HTTP, I have the type as HTTP, the URL of the MCP server and some headers. We will discover both of these in this lesson. Close those out. So now that we add our MCP servers, just give it a name, claude-code-docs, because this is the documentation for Claude Code. They are nice enough to provide the MCP server so that our agents can read the claude-code-docs without ever leaving your agent logic. Here we provide the URL. We're using the HTTP type that we saw. There is no headers here, no authentication or anything like that. That's the first thing we need to add to support the MCP servers and our agent. The second one is we need to allow all MCP tools or whatever MCP tools we want from the server to be used by our agent. Again, we're using allow tools for that. The convention is you need to have MCP underscore underscore, then the name of the server, in this case, it's claude-code-docs, and then underscore underscore, and then the name of your tool. Here, we're just allowing all tools in the server. We're asking Claude to use the docs MCP server provided to explain what hooks are in Claude Code. Here, we're just console logging the response. We're checking for a successful result. To run this, again, it's npm run start. Now, what we expect our agent to do here, is it will look at the prompt, use the docs MCP server to explain what hooks are in claude code. It will not rely on its internal trained knowledge. It will go and look for an external source. In this case, is the claude code docs, so we get accurate information. As you can see here, based on the claude code documentation, here is what hooks are. What are hooks, you have key characteristics, you have common use cases, types of hooks, and things like that. This is all being pulled from live up to date documentation provided the server is kept up to date. That's a very basic use case for MCP. Now we understand the syntax, how to add MCP servers to our agent. I want to walk you through the actual example that we're looking at in this demo. It's the summarized public repo file. Here in this function, I'm using a GitHub summarizer agent. I'm giving it the name of the owner, the name of the repo, and what file I wanted to summarize. If I go into the code for this one, have an owner, a repo, and a path, and it returns a GitHub file summary. That is just a Zod schema that we saw earlier. That's just to get structured output from our agent. Now let's look at the agent code itself. We have our prompt, we will look at in a second, have our options, our model, allowed tools output format. This is just for structured output. The model is what model we're using. Allowed tools allows any tool from the mcp__github__*. This star here means any tool in this server can be allowed. Now, here in our options, we added our MCP servers, we gave it a name, and the object, the McpServerConfig object. In this case, we're using an stdio with a command and some arguments, and we're giving it an environment variable here, because we want to use the GitHub one, I'm using GITHUB_TOKEN. Now here I have a couple of interesting things. Another message type we're introducing in this demo is system. Message type system and subtype it means what happens when the agent initializes. Now, when the agent initializes, we have a property on the message object called MCP servers. We want to see what are all our available MCP tools or MCP servers, and whether or not they are connected or not. That's what this piece here does. Then we're listening for assistant messages. Again, console log in tool use, because I want you to see that we're actually invoking GitHub MCP server tools. Scroll down a bit. Then we're checking for our structured output as always, and we're returning the parsed output against the GitHub Summary schema. Let's run this now and see how that's different. We will see a bunch of console.logs, but I think they are helpful to help you understand what's happening under note, npm run start. Now I'm actually running the GitHub file summarizer. Summarizing the file from GitHub, as you can see it, identified the owner, the repo, and the path, and this is our system in it. Available MCP tools. We have, this should say available MCP servers. This is the name of the server and the status. If it is not connected for whatever reason, if your token is not correct, it will say disabled or disconnected. Now, these are all our messages. I'll fetch and analyze, read me file from the repo we provided. Then here we have our tool use, the name of the tool. This is pretty important. It identified that within the GitHub server, it has a tool called get_file_contents, and it's invoking that now, using the convention MCP underscore underscore server name Underscore Underscore tool name. We're giving it this input here. You don't have to write any code for this. The agent intelligently figures out what the tool is, what the input to the tool should be, and it passes that. Here, we're invoking the tool. I successfully fetched the README.md file. Now we're using another tool. We're using structured output to get structured output from our agent. If you scroll all the way down through the bottom, this is a natural language summary of everything we figured out. This is the repository, that's the file, and now the purpose of the file, key sections, patterns, and a summary. This is what we asked our agent to do when summarizing files in our prompt. I scrolled up to our prompt here. Fetch and summarize the file from this repository. We have the information here, and then these are the steps. Use the appropriate MCP tool. This is pretty important. If you want to do it, explicitly limits how much the agent can drift, and it ensures to high confidence that we can actually use the tools provided to us. We analyze content and then return this structured data, which is exactly what our agent did here. That's MCP with Claude Agent SDK. Just to recap a little, the only thing you need to add is MCP servers inside options of your query object. You pass in your MCP servers here and make sure you're allowing the tools that you need from that MCP server.

</details>

**Code:** `lesson-09-mcp-integration/demo` · [GitHub](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-09-mcp-integration/demo)

#### Project Setup

Before running the agent, the project environment needs to be set up.

1.  **Install dependencies**: From the root directory of the repository, run the following command to install the necessary packages.
    ```bash
    npm install
    ```
2.  **Configure environment variables**: The agent needs an API key for the Anthropic model and a token for GitHub.
    *   Copy the example environment file to a new `.env` file.
        ```bash
        cp .env.example .env
        ```
    *   Open the new `.env` file. The `ANTHROPIC_MODEL` is already set.
    *   Provide a GitHub personal access token for the `GITHUB_TOKEN` variable. This is required to interact with the GitHub API.

    *Note: In the provided lab environment, the Anthropic credentials (`ANTHROPIC_API_KEY` and `ANTHROPIC_BASE_URL`) are already configured. For local development, these would need to be added to the `.env` file.*

##### Troubleshooting common issues

*   **`Error: ANTHROPIC_MODEL is not set`**: This error occurs if the `.env` file was not created. Make sure the `cp .env.example .env` command was run.
*   **`Error: API key not found`**: In the lab environment, this should not occur. If running the project locally, ensure `ANTHROPIC_API_KEY` and `ANTHROPIC_BASE_URL` are set in the `.env` file.
*   **GitHub API errors**: These usually indicate an issue with the `GITHUB_TOKEN`. Verify that it is a valid personal access token with the necessary permissions.

#### Running the Demo

To execute the agent, run the start command from the `demo` directory for this module.

```bash
npm start
```

The agent will connect to the GitHub MCP server, fetch the `README.md` file from the `anthropics/claude-cookbooks` repository, and print a structured summary to the console.

#### Code Explanation

The agent's logic is primarily in the `src/github-summarizer.ts` file. It demonstrates how to configure an MCP server, define a structured output, and process the results.

##### Defining the output structure

To ensure the agent returns data in a consistent format, a Zod schema is used. The `GitHubFileSummarySchema` defines the exact fields and types the agent should return, such as the repository name, file path, purpose, and summary.

```typescript
export const GitHubFileSummarySchema = z.object({
  repo: z.string().describe("Repository in format owner/repo"),
  path: z.string().describe("File path within the repository"),
  purpose: z.string().describe("The main purpose of this file"),
  keySections: z.array(z.string()).describe("Key sections or functions"),
  patterns: z.array(z.string()).describe("Notable patterns or techniques"),
  summary: z.string().describe("Brief overall summary"),
});
```

This schema is then converted to a JSON Schema format that the `query` function understands.

##### Configuring the MCP server in the query

The core of the integration happens inside the `query` function call. The **`mcpServers`** option is used to declare and configure the connection to the GitHub server.

*   The key (`github`) is a local name assigned to the server.
*   The `command` and `args` properties tell the SDK how to start the local MCP server process. The `npx -y` command automatically installs and runs the GitHub MCP server package without requiring manual confirmation.
*   The `env` property passes necessary environment variables, like the GitHub token, to the server process.

The **`allowedTools`** option specifies which tools the agent can use. The pattern `mcp__github__*` grants the agent access to all tools provided by the `github` server. Tool names follow the format `mcp__<server-name>__<tool-name>`.

```typescript
for await (const message of query({
  prompt: generateMessages(userMessage),
  options: {
    mcpServers: {
      github: {
        command: 'npx',
        args: ['-y', '@modelcontextprotocol/server-github'],
        env: {
          GITHUB_PERSONAL_ACCESS_TOKEN: process.env.GITHUB_TOKEN || ''
        }
      }
    },
    model,
    allowedTools: ["mcp__github__*"],
    outputFormat: {
      type: "json_schema",
      schema: GitHubFileSummaryJSONSchema,
    },
  },
}))
```

##### Handling the structured output

The agent processes messages from the model in a loop. When a message of type `result` is received, it contains the final structured output. This output is then validated against the `GitHubFileSummarySchema` using `parse()` to ensure it matches the expected format before being returned.

```typescript
if (message.type === "result") {
  if (message.subtype === "success" && message.structured_output) {
    console.log("Structured output received, validating against schema...");
    return GitHubFileSummarySchema.parse(message.structured_output);
  }
}
```

#### Summary

This demonstration illustrated how to integrate an agent with an external service using an MCP server. The GitHub MCP server was configured within the `query` function's **`mcpServers`** option. By combining this with the **`allowedTools`** option and a Zod schema for **`outputFormat`**, a powerful agent was created that can interact with GitHub and return type-safe, structured data. This pattern provides a standardized and reliable way to extend an agent's capabilities.

#### Key Terms

- **Model-Context Protocol (MCP)**: A standard for how models communicate with and use external tools and services.
- **`mcpServers`**: An option in the `query` function used to declare and configure connections to MCP servers.
- **`allowedTools`**: An option in the `query` function that specifies which tools, including those from MCP servers, the agent is permitted to use. Tool names follow the format `mcp__<server-name>__<tool-name>`.

## 7.3 Exercise: Building a Code Quality Reviewer

In this exercise, you will build a code quality reviewer agent. This agent will use a Model-Context Protocol (MCP) server to connect to an external tool, ESLint, to analyze JavaScript files. You will configure the agent to handle streaming data, check server connections, and return a structured quality report.

##### Goal

The goal is to complete the `src/code-reviewer.ts` file to implement the `reviewCodeFile()` function. This function will use an ESLint MCP server to lint JavaScript files and return a structured code quality report using a Zod schema.

##### Project structure

**Code:** `lesson-09-mcp-integration/exercise/starter` · [GitHub](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-09-mcp-integration/exercise/starter)

Your work will be focused on the `src/code-reviewer.ts` file. The project includes several other files to support the exercise:

-   `src/config/mcp.config.ts`: Contains the configuration for the ESLint MCP server. You will need to complete this file.
-   `src/sample-code/`: Contains three JavaScript files (`clean.js`, `issues.js`, `errors.js`) for your agent to analyze.
-   `src/index.ts`: The test runner for the exercise. You do not need to modify this file. It will call your `reviewCodeFile` function and print the results.

##### Requirements

To complete this exercise, you will need:

-   Node.js and npm installed.
-   Your environment configured with an Anthropic API key.

##### Setup instructions

First, you need to install the necessary project dependencies.

1.  From the root directory of the repository, run the installation command:

```bash
    npm install
```

2.  Next, set up your environment variables. Copy the example `.env` file to create a new `.env` file in the exercise's starter directory.

```bash
    cp .env.example .env
```

3.  Open the `.env` file and provide the required `ANTHROPIC_MODEL`. If you are working in a provided lab environment, the API key and base URL are already configured. For local development, you must also provide your `ANTHROPIC_API_KEY` and `ANTHROPIC_BASE_URL`.

###### Troubleshooting

-   If you encounter an `Error: ANTHROPIC_MODEL is not set`, ensure you have created the `.env` file from the example.
-   If you see an `Error: API key not found`, verify that your `ANTHROPIC_API_KEY` and `ANTHROPIC_BASE_URL` are correctly set in the `.env` file for your local environment.

##### Your tasks

Your task is to implement the missing logic in `src/code-reviewer.ts`. The file contains `TODO` comments to guide you.

###### 1. Implement the async generator

MCP servers require a streaming input. You must implement the `generateMessages()` async generator function. This function yields a single message object that contains the user's request. This pattern is necessary for handling streaming communication with tools.

-   The generator should `yield` one object.
-   This object should have a `type` of `"user"`.
-   The `message` property should contain the `role` and `content` for the user's prompt.

###### 2. Call the query function with MCP configuration

Next, you will call the `query()` function. You must configure it to use the ESLint MCP server.

-   Pass the `generateMessages(userMessage)` generator to the `prompt` property.
-   In the `options` object, use the imported `mcpServersConfig` for the `mcpServers` property.
-   Set `allowedTools` to include the ESLint tool (`mcp__eslint__lint`) and the built-in `Read` tool.
-   Use the provided `CodeQualityReportJSONSchema` for the `outputFormat` to ensure the agent returns structured JSON data.

###### 3. Handle the message stream

The `query()` function returns an async iterable. You need to loop through the messages and handle different message types to manage the agent's execution flow.

-   **Check for&#32;`init`&#32;messages**: The first message from the stream will be of type `init`. You should inspect it to confirm the MCP server connected successfully. If the `status` is `"failed"`, you should throw an error.
-   **Log tool use**: When the agent uses a tool, it emits an `assistant` message. You can log the `tool_use` blocks from these messages to observe the agent's reasoning process.
-   **Return the final result**: When the agent has finished its work, it will yield a `result` message with a `subtype` of `"success"`. Parse the `structured_output` from this message using the `CodeQualityReportSchema` and return the validated data.

##### Run the exercise

Once you have completed the `TODO`s, you can test your implementation by running the start script from the exercise directory.

```bash
npm start
```

##### Success criteria

You will know you have successfully completed the exercise when:

-   The script analyzes all three sample files (`clean.js`, `issues.js`, `errors.js`).
-   The report for `clean.js` shows a high quality score (80 or higher).
-   The reports for `issues.js` and `errors.js` correctly identify issues with the appropriate severity.
-   Each report is structured correctly with all required fields: `filename`, `qualityScore`, `issues`, `summary`, `categories`, and `recommendations`.
-   Your code verifies that the MCP server connection was successful before proceeding with the analysis.

## 7.4 Exercise Solution: Building a Code Quality Reviewer

This solution demonstrates how to build an automated code quality reviewer. An agent will be created that integrates with an **ESLint Model-Context Protocol (MCP)** server to analyze JavaScript files, identify issues, and generate a comprehensive, structured report.

> 🎬 **Video** — [watch on YouTube](https://www.youtube.com/watch?v=SjtYR51YvvM)

<details><summary>📜 Video transcript (auto-generated captions)</summary>

Welcome back in the exercise, you are asked to complete a code quality reviewer. The deliverable for this was a review code file function. This should create an agent using the Claude Agent SDK that uses the ES-linked MCP server to link and analyze some code quality issues in some given sample code. First, let's look at the sample code. Come here, I have a clean file, I have a file with errors, and I have a file with a lot of issues. Here it's use in vars, there's unused, there are some global variables and things like that. There is a use of eval. We need our agent to analyze all of these issues in this file. Let me walk you through the code for the solution. Here, we have our agent, we have our function, and here we have our prompt, our code quality reviewer, with access to ESLint via MCP. That is pretty important because then it limits the drift of our agent. It knows what tools it needs to use. Analyze the JavaScript file and provide comprehensive quality report, and we pass in a file, one of these three. Here, I have a bunch of things I want the agent to do. Calculate the quality score is one of them, start at 100 and substract 10 for each error, each warning for each info, and things like that. Here is my main agent code. I have my prompt, which we just saw, and in options, the most important part is that we have mcpServers here. Then we have a configuration object for our MCP server. I look at my config folder. I have an mcp.config.ts just to not clutter the code in one file. I have my eslint server, it's of type stdio, uses a command npx, and then some arguments here to run the eslint MCP server. The tools we want to allow our MCP underscore underscore and eslint__lint. These are the tools from the server that we want to allow our agent to use, which is what we specify here under allowed tools. We also want to read because we want to read these files before we link them. Then we have some output format just to get a consistent JSON from the agent. The rest of the code just checks for whether in the initialization stage of the agent, all mcpServers are running and connected. If there is any that have failed, in this case, we just have one, but if it is failed, we will show that it has failed to connect. That I'm console logging, some tool use blocks here just so you can see that we're actually invoking the correct tool, and that I'm handling some errors here. At the end, I return structured output like we saw earlier. There in my index file. That's what I actually run the code. I have a main function that runs reviewCodeWithIssues. Here at the top, we're analyzing the code with issues, which is this file here in my sample code, the one we checked, the issues.js. Here, it just says I'm reviewing the file in the path, and then we invoke our review code file function. Then I have a helper function here to print the report as basically just making sure that the console logs we get are nice and tidy. Let's run this and see what happens. First let me clear this out. Then we navigate to our lesson-09-mcp-integration/exercise/solution, then NPM run start. Here, we're analyzing some JavaScript files, that specifically the code with issues, says the path to the file is correctly invoking the mcp__eslint__lint files, reading the file then lint in again. Then it should spit out a comprehensive structured report. Here, we're preparing our structured output, and that's our full lint in report. That's the file name, the quality score is 60 out of 100. We have a summary here, the total number of issues, how many errors, warnings, and info. This all comes from the actual running of the lint command on this file. If you were to run the lint command on the file, you would get a similar report. But then Claude is summarizing everything in natural language. As you can see here, all the issues it found, and all the recommendations. Here I have some eval, like a very minor eval here, just with the expected issues we need to find. We need to find no unused vars. It correctly found it. We need to find no var, use const instead. Here it is, and then we don't need eval. It should find no eval here, Line 5, and then no console here the warning in Issue Number 4. It correctly identified all of my expected issues and a little more than that, and also came up with recommendations. That's how you solve that problem.

</details>

**Code:** `lesson-09-mcp-integration/exercise/solution` · [GitHub](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-09-mcp-integration/exercise/solution)

##### Step-by-step walkthrough

This walkthrough breaks down the core logic in the `src/code-reviewer.ts` file, which is the main deliverable for the exercise.

##### Step 1: define the output structure with zod

Before building the agent, the exact shape of the data to be received must be defined. Zod schemas are used to create a detailed `CodeQualityReport` structure. This ensures the final output is predictable and type-safe. The `LintIssueSchema` includes a `fix` field, which contains a suggested code snippet or a description of how to resolve the issue.

The main schema, `CodeQualityReportSchema`, combines several smaller schemas for issues, a summary, and categories. It is defined as follows:

```typescript
export const CodeQualityReportSchema = z.object({
  filename: z.string(),
  qualityScore: z.number().min(0).max(100),
  issues: z.array(LintIssueSchema),
  summary: IssueSummarySchema,
  categories: IssueCategoriesSchema,
  recommendations: z.array(z.string()),
});
```

This Zod schema is then converted into a JSON schema format that the agent can understand using the `zod-to-json-schema` library.

##### Step 2: configure the MCP server

The agent needs to know how to start and communicate with the ESLint tool. The configuration in `src/config/mcp.config.ts` tells the SDK to launch the ESLint MCP server using a standard `npx` command.

This configuration is shown here:

```typescript
export const mcpServersConfig: Record<string, McpServerConfig> = {
  eslint: {
    type: "stdio",
    command: "npx",
    args: ["-y", "@eslint/mcp@latest"],
    env: {},
  },
};
```

This configuration allows the agent to treat ESLint as a tool it can call directly.

##### Step 3: create the main agent function

The `reviewCodeFile` function contains the main logic. It starts by creating a detailed prompt that guides the agent. This prompt is critical, as it tells the agent:

*   Its role (a code quality reviewer).
*   Which tools to use (`mcp__eslint__lint` and `Read`).
*   The specific analysis steps to perform (identify issues, categorize them, calculate a score).
*   The requirement to return the final analysis in the structured JSON format.

The beginning of the function and its prompt are structured like this:

```typescript
export async function reviewCodeFile(filePath: string): Promise<CodeQualityReport> {

  const userMessage = `You are a code quality reviewer with access to ESLint via MCP.

Analyze the JavaScript file and provide a comprehensive quality report.

File path: ${filePath}

ANALYSIS REQUIREMENTS:
// ... (detailed instructions from the code) ...
Return the complete quality report in the structured JSON format.`;

// ... function continues
}
```

##### Step 4: invoke the agent with query

The `query` function is called with the prompt and a set of options. These options are essential for integrating with the MCP server and getting structured output.

*   `mcpServers`: Links to the server configuration from Step 2.
*   `allowedTools`: Grants permission for the agent to use the ESLint MCP tool and the built-in `Read` tool.
*   `outputFormat`: Provides the JSON schema generated in Step 1, forcing the final output to match the desired structure.

The call to the agent looks like this:
```typescript
for await (const message of query({
  prompt: generateMessages(userMessage),
  options: {
    mcpServers: mcpServersConfig,
    model,
    allowedTools: [...eslintTools, 'Read'],
    // Structured output configuration
    outputFormat: {
      type: "json_schema",
      schema: CodeQualityReportJSONSchema,
    },
  },
})) {
  // ... message processing
}
```

##### Step 5: process the result and validate the output

The code iterates through messages from the agent. It includes logic to check the MCP server connection status in the `init` message.

The most important part is handling the `result` message. When a successful result with `structured_output` is received, the function uses the Zod schema (`CodeQualityReportSchema.parse`) to validate and parse the JSON. This converts the raw JSON into a typed JavaScript object, which is then returned.

This final processing step is handled with the following logic:
```typescript
} else if (message.type === "result" && message.subtype === "success" && message.structured_output) {
  return CodeQualityReportSchema.parse(message.structured_output);
}
```

If the agent fails to produce a valid report, the function throws an error.

##### Common mistakes to avoid

*   **Forgetting to list tools in `allowedTools`**: If an MCP server is defined but its tools (e.g., `mcp__eslint__lint`) are not included in the `allowedTools` array, the agent will not have permission to use them and the request will fail.
*   **Mismatch between prompt and schema**: The instructions in the prompt should align with the fields in the `outputFormat` schema. If the agent is asked to produce data that does not fit the schema, it may struggle to generate a valid response.
*   **Not handling MCP server errors**: The solution code includes a check for the MCP server status in the `init` message. In a production application, it is important to handle cases where the server fails to start, as this will prevent the agent from using its tools.

##### Takeaways

This exercise demonstrates how to integrate external, specialized tools with a Claude agent using MCP. By combining a powerful local tool like ESLint with the reasoning capabilities of a large language model, sophisticated automated workflows can be built. Using structured output with Zod schemas ensures that the data received is reliable, valid, and easy to work with in application code.

## 7.5 Module Summary

This module covered building agents that connect to external tools using the **Model-Context Protocol (MCP)**, a significant step in creating more powerful and specialized AI assistants.

The progression was from understanding the theory of MCP to hands-on application, culminating in an agent that connects to a GitHub MCP server to fetch and summarize files from a repository. This process required careful configuration, a clear understanding of structured data, and the ability to manage communication between the agent and an external service.

##### Practical applications

Agents can be created to leverage specialized tools to perform complex tasks. For example, an assistant can be built to interact directly with a code repository for automated quality checks, or one that pulls data from a live service to generate summaries. This ability to integrate with external systems is a foundational skill for building practical, real-world automations.

##### Further practice

To continue practicing, consider connecting an agent to a different external tool. A simple agent could use an MCP server to connect to a project management tool's API. The agent could then fetch and summarize open tasks for the day, creating a practical workflow.

The exercises in this module demonstrated how to extend an agent's functionality in a standardized and reliable way, a key step in building more intelligent and useful agents.

#### Key Terms

- **MCP (Model-Context Protocol)**: A protocol that allows Claude agents to communicate with and control external tools or servers running in your environment.
- **ESLint**: A popular static code analysis tool used to find and fix problems in JavaScript code.
- **stdio**: Standard input/output. In the context of MCP, it refers to a transport mechanism where the agent communicates with a tool's process through its standard input and output streams.
- **Zod**: A TypeScript-first schema declaration library used to define data structures and validate that the agent's output conforms to them.
- **Async generator**: A special type of function that can be paused and resumed, allowing it to produce a sequence of values over time. It is used for streaming data to the `query` function.

---

## Exercise & Reflection Review

### Exercise: Building a Code Quality Reviewer (screens 7.3–7.4)

**Goal.** Finish `src/code-reviewer.ts` (`reviewCodeFile()`) and `src/config/mcp.config.ts`. The agent lints JavaScript through an **ESLint MCP server** and returns a report checked against a Zod schema.

**What to build, step by step, and why**

| Step | What | Why |
|---|---|---|
| 1 | Configure the ESLint MCP server: `type: "stdio"`, `command: "npx"`, `args: ["-y", "@eslint/mcp@latest"]` | The SDK launches ESLint as a local subprocess. The config key (`eslint`) becomes the server part of every tool name. |
| 2 | Write a `generateMessages()` async generator that yields one `{ type: "user", message: { role, content } }` | The course says MCP servers need **streaming input**, so the prompt is passed as an async generator, not a plain string. |
| 3 | Call `query({ prompt: generateMessages(userMessage), options: { mcpServers, model, allowedTools, outputFormat } })` | `mcpServers` declares the connection. `allowedTools` grants permission (`mcp__eslint__lint` plus the built-in `Read`). `outputFormat` with a JSON schema forces structured output. |
| 4 | Check the **init** message; if the server's status is `"failed"`, throw | Fail fast. Without a connected server, the agent has no lint tool. |
| 5 | Log `tool_use` blocks from `assistant` messages | This lets you watch the agent's reasoning and tool calls. |
| 6 | On `result` with `subtype === "success"`, run `CodeQualityReportSchema.parse(message.structured_output)` and return it | Runtime validation turns raw JSON into a typed, trusted object. Throw if no valid report arrives. |

**Key code (from the solution)**

```typescript
for await (const message of query({
  prompt: generateMessages(userMessage),
  options: {
    mcpServers: mcpServersConfig,
    model,
    allowedTools: [...eslintTools, "Read"],
    outputFormat: { type: "json_schema", schema: CodeQualityReportJSONSchema },
  },
})) {
  // init check → log tool_use → on success:
  // return CodeQualityReportSchema.parse(message.structured_output);
}
```

**Verify.** Run `npm start` from the exercise directory. You're done when all three samples are analyzed, `clean.js` scores **80 or higher**, `issues.js` and `errors.js` are flagged with the right severities, every report has `filename`, `qualityScore`, `issues`, `summary`, `categories`, and `recommendations`, and the code checks the MCP connection before analyzing.

**Common bugs and fixes**

| Bug | Fix |
|---|---|
| The server is configured but its tool isn't in `allowedTools`, so the request fails | Add `mcp__eslint__lint` to `allowedTools` |
| The prompt asks for fields the schema doesn't have | Keep the prompt and the `outputFormat` schema aligned |
| An init failure is ignored | Throw when the status is `"failed"` |
| `Error: ANTHROPIC_MODEL is not set` | Create `.env` from `.env.example` (see the Environment essentials box in Module 01) |

**Connection to the project.** PriceScout does the same thing by hand in Python. `server_config.json` plays the role of `mcpServers`, `Server.initialize` launches each stdio server (like the init check), `list_tools` replaces the SDK's tool discovery, and your own loop replaces the SDK's message stream.

---

## Answer Key

This lesson has no quiz questions.
