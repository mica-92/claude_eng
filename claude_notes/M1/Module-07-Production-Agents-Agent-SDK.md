# Module 7 — Build Production Agents with Claude Agent SDK

> **Course:** AI Engineering with Claude (Udacity) › Harness Engineering with Claude and Claude Code · Lesson 7 of 16  
> **Source:** learner's HTML export of the lesson pages. No personal data was present.

**At a glance:** 5 pages · 1 video transcript(s) · 1 video(s) without transcript · 2 exercise(s) · no checkpoint questions

## Contents

*Screen times aren't included in the export, so pages are listed in course order.*

1. [Introduction to Building Production Agents with Claude Agent SDK](#1-introduction-to-building-production-agents-with-claude-agent-sdk)
2. [Demo: Claude Agent SDK - Document Summarizer](#2-demo-claude-agent-sdk---document-summarizer)
3. [Exercise: Claude Skills - Contract Standardizer](#3-exercise-claude-skills---contract-standardizer)
4. [Exercise Solution: Claude Skills - Contract Standardizer](#4-exercise-solution-claude-skills---contract-standardizer)
5. [Module Summary](#5-module-summary)
6. [Exercise & Reflection Review](#exercise--reflection-review)
7. [Answer Key](#answer-key)

---

## 1. Introduction to Building Production Agents with Claude Agent SDK

Building applications that go beyond conversation requires creating intelligent agents that do not just talk about tasks, but actually *complete* them. This module is the starting point for building sophisticated, tool-using agents with the Claude Agent SDK.

### Why Build Agents?

An agent is an assistant that can do more than just answer questions; it can perform actions. For example, an agent could read a dense, 50-page technical document and instantly produce a summary with the most critical information, saving hours of reading. Another agent could process a vendor contract, extract key terms like dates and payment details, and flag potential risks for legal review, all automatically.

This is the power of agentic AI. Applications can be created that interact with files, connect to APIs, and execute multi-step workflows to solve real business problems. Instead of just providing information, they become active participants in getting work done.

### What You Will Learn

This module covers how to grant Claude the ability to use **tools**. Tools are defined capabilities, such as reading a file from a computer or writing a new one.

The Claude Agent SDK simplifies this entire process, managing the complex interactions behind the scenes. The focus is on defining the task for the agent and providing the right tools for the job.

By the end of this module, functional agents that can process documents and generate structured, useful outputs will be built. This provides the foundational skills to start creating intelligent applications that can reason, plan, and act.

### Key Terms

- **Agent**
- **Claude Agent SDK**
- **Tools**

## 2. Demo: Claude Agent SDK - Document Summarizer

The document summarizer demo constructs a practical tool using the Claude Agent SDK that can read a file, analyze its content, and produce a structured summary with key points. This process demonstrates how the SDK simplifies building applications that use tools.

The scenario involves creating an automated summarizer for a documentation team. The project has a simple structure:

-   `src/document-summarizer.ts`: This file contains the core logic. The `summarizeDocument` function, which is the main deliverable, is implemented here.
-   `src/sample-api-guide.md`: This is a sample markdown document used to test the summarizer.
-   `src/index.ts`: This file contains a simple script to run and test the `summarizeDocument` function.

> 🎬 *Video on this page has no transcript in the export — any content taught only in the video is not captured here.*

Access the workspace from the Cloud Resources tab and navigate to the `lesson-05-agent-sdk/demo` folder to find the demo code. If you want to run the code locally, you can also find it on GitHub [here](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-05-agent-sdk/demo).

### Setup and Configuration

Before running the demonstration, the project environment needs to be set up.

#### Step-by-step setup

1.  **Install dependencies**: From the root directory of the repository, run the following command to install the necessary packages.

```bash
    npm install
```

2.  **Configure environment variables**: The application requires an environment file to specify the model to use. Copy the example file to create the configuration.

```bash
    cp .env.example .env
```

    In the provided workspace, the `ANTHROPIC_API_KEY` is already configured. The `.env` file only needs to contain the `ANTHROPIC_MODEL`.

#### Troubleshooting setup

If errors are encountered during setup, check the following:

-   `Error: ANTHROPIC_MODEL is not set`: This means the `.env` file is missing or was not created correctly. Ensure `.env.example` has been copied to `.env`.
-   `Error: API key not found`: This should not happen in the provided workspace. When running this project locally, ensure the `ANTHROPIC_API_KEY` is set in the `.env` file.

### Running the Demo

To execute the document summarizer, run the start script from the demo directory.

```bash
npm start
```

The script calls the summarizer function, which processes the sample document and prints the structured output to the console.

### Code Walkthrough

This section examines the key parts of the code to understand how the agent works.

#### The summarizer function: `document-summarizer.ts`

This file contains the core logic for the agent.

-   **Prompt design**: The `documentSummarizerPrompt` function creates a detailed prompt for Claude. It defines the agent's persona, *a document summarization expert*, provides a numbered list of instructions, and specifies the exact output format using markdown headings. This structured approach helps ensure a reliable and parseable response.
-   **Agent SDK pattern**: The `summarizeDocument` function uses the **`query()`** function from the Agent SDK. This is the central piece of the agent's operation.
    -   The prompt is passed to the **`query()`** function.
    -   An `options` object with **`allowedTools: ["Read"]`** is also passed. This tells the agent that it has access to a tool named `Read`.
    -   The code then iterates through the messages from the agent. When a successful result is received, it breaks the loop and proceeds.
-   **Parsing the output**: After the agent returns its raw text response, the code uses regular expressions to parse the "Key Points" and "Summary" sections. This converts the unstructured text into the structured `DocumentSummary` object, which is easier to use in an application.

#### The test script: `index.ts`

This script demonstrates how to use the `summarizeDocument` function. It calls the function with the path to the sample API guide and then prints the extracted key points and summary to the console.

### How the Agent Uses Tools Automatically

The most significant aspect of this demo is how the Claude Agent SDK handles tool execution automatically. There is no need to write any code to manage the tool-use loop. The process works as follows:

1.  The agent receives the prompt, which asks it to read and summarize the document at a given file path.
2.  The agent recognizes that to fulfill the request, it needs to read the contents of the file.
3.  It sees that the `Read` tool is available because it was specified in the **`allowedTools`** option.
4.  The Agent SDK automatically invokes the `Read` tool with the file path.
5.  The agent receives the file's content from the tool.
6.  It then proceeds to analyze the content and generate the key points and summary as requested in the prompt.
7.  Finally, it returns the complete, formatted response.

This automation abstracts away the complexity of the ReAct (Reason and Act) loop, making it possible to focus on defining the agent's task and handling the final result.

## 3. Exercise: Claude Skills - Contract Standardizer

In this exercise, you will build an agent that standardizes vendor contracts for legal review. You will use the Claude Agent SDK to create an agent that can read contract files, extract key terms, and write them into a standardized format.

Access the workspace from the Cloud Resources tab and navigate to the `lesson-05-agent-sdk/exercise/starter` folder to find your starter code. If you want to run the code locally, you can also find it on GitHub [here](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-05-agent-sdk/exercise/starter).

### Exercise Goal

The goal is to implement the `standardizeContract()` function in the `src/contract-standardizer.ts` file. Your implementation will use the `query()` function from the Claude Agent SDK to instruct an agent to perform file reading and writing operations.

Upon completion, your agent will be able to process various contract formats and produce consistent, structured summaries.

### Exercise Setup

Before you begin, make sure your environment is set up correctly.

#### Code structure

The exercise has the following structure. You will only need to modify `src/contract-standardizer.ts`.

-   `src/contracts/`: Contains the input contract files for the agent to read.
-   `src/standardized/`: The output directory where the agent will write the standardized contracts.
-   `src/contract-standardizer.ts`: The file where you will write your implementation. It contains `TODO` comments to guide you.
-   `src/index.ts`: The test runner that executes your `standardizeContract()` function. Do not modify this file.

#### Installation

To install the necessary dependencies, run the following command from the exercise's `starter` directory:

```bash
npm install
```

#### Authentication

The application requires your Anthropic API credentials to be configured.

1.  Copy the example environment file:

```bash
    cp .env.example .env
```

2.  The `.env` file must provide `ANTHROPIC_MODEL`. The starter code is configured to use the model set in this file.

If you encounter an `Error: ANTHROPIC_MODEL is not set`, ensure you have created the `.env` file.

### Your Tasks

Your objective is to complete the `standardizeContract` function located in `src/contract-standardizer.ts`. Follow the `TODO` comments in the file to complete the implementation.

#### 1. Call the agent with query()

First, use the `query()` function to invoke the agent. You must pass a configuration that includes the prompt and the tools the agent is allowed to use. For this task, the agent needs to read and write files.

-   Pass the `prompt` created by the `contractStandardizerPrompt()` helper function.
-   In the `options` object, specify the `model` and set `allowedTools` to an array containing `"Read"` and `"Write"`.

```typescript
for await (const message of query({
    prompt: contractStandardizerPrompt(inputPath, outputPath),
    options: {
    model,
    allowedTools: ["Read", "Write"],
    },
})) {
    // ... handle messages
}
```

#### 2. Capture the raw result

The `query()` function returns an asynchronous stream of messages. You need to iterate over this stream to find the final result.

Inside the loop, check for a message where the `type` is **"result"** and the `subtype` is **"success"**. When you find this message, capture its `result` property. This contains the raw output from the agent after it has completed its tasks.

#### 3. Implement error handling

Wrap your implementation in a `try...catch` block to handle any potential errors during the agent's execution. If an error is caught, you should re-throw it with a more descriptive message: `"Failed to standardize contract: {original message}"`.

### Running Your Solution

Once you have completed the `TODOs` in `src/contract-standardizer.ts`, you can test your implementation by running the test script from the exercise's `starter` directory.

```bash
npm start
```

The script will execute your function, and you should see output in the console as it processes the contracts.

### Success Criteria

Your solution is successful if it meets the following criteria:

-   The script runs and processes all contracts without any errors.
-   New standardized contract files appear in the `src/standardized/` directory.
-   Each output file follows the standardized format defined in the prompt.
-   The `raw` field in the object returned by `standardizeContract()` is correctly populated with the agent's final output.

## 4. Exercise Solution: Claude Skills - Contract Standardizer

This solution demonstrates how to implement the `standardizeContract` function using the *Claude Agent SDK* to automate vendor contract standardization. It focuses on using a detailed prompt and file system tools to extract key information and generate consistently formatted output.

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

The exercise, you were tasked with building a contract standardization agent using the Claude agent SDK. Let's walk through the solution step by step. As you know, in the contracts folder, we have four types of contracts, consulting, e-mail, SAS, and vendor. Each of these is very different in the way it's written, and we don't want that. We want to standardize them for legal reasons or enterprise reasons.

We want to standardize these contracts to follow a predefined format. Now, I have a standardized folder here, where I will put my standardized or where Claude will write my standardized format. Contract, right now, it's empty. Then the sample contract CS is basically a code representation of those files. I have an ID, a file name, a path for each, and a description.

Now all of those four, just to make it easy for me to loop over them. Then I have my contract standardizer, which is the main agent that will do the work. Let's walk through the code for this one. Now, in line 9, we import the query, which is again, the main type script function that lets us interact with the Claude agent SDK. We define our standardized folder, and then we define our prompt.

The prompt is slightly more thorough than what you saw before. You are a contract standardization expert. You have read the contract at the input path, extract the key elements, and then write the standardized output to the output path. It will read from this folder, extract the key element, and it will write to this folder. Let me collapse this.

Now here, we see a read, transform, and write pattern, which is very frequent in agentic scenarios. We want to read some file, perform some logic based on LLM reasoning, and then write the output. Now, the standardized format, we define it within the prompt, but you can have it outside, the contract summary, the parties, the term, financial terms, and legal terms, and IP and data. Then if we see any red flags or missing terms, we fly them here. We have some instructions for our agent.

Again, use the Read tool, extract all business critical terms, and flag any missing or unclear terms, and then use the right tool to save the standardized output. Here in line 84, I have my main function, which is standardized contract. It takes an input path and an output file name. The output path is the standardized folder and the output file name. Then we run the main Claude SDK logic.

Here, the query function takes a prompt, which is the prompt that we just defined, and options, in this case, it's model, and allow to read and write because we want the agent to read from the input folder and write the standardized contract to the output folder. We return the result, and then we look for a message type of result and a subtype of success, which indicates that the engine test finished, and there's a successful response. We map that result into raw result, and we return that. Then we have a file that we use to test, which is the index. In my index file, I have a test SAS contract, which just fines the SAS contract from the contracts that I have in the input folder, defines the output file name, which we provide to the agent, defines the output file name, which we provide to the prompt later, and then we standardize the contract.

Calling standardized contract with the path, AKA the path of the input contract and the output file name, which we will use to write the file to the standardized folder. We'll run the same logic for testing the e-mail, and then we wait both. Let's run this and see what happens. To run this, you need NPM run, start. First, we will look at the SAS agreement.

If I expand this, I should see that my standardized folder now has a standardized SAS agreement, which follows the same format that we told the agent to follow. Then we wait for the e-mail proposal to be standardized as well. As you can see it already showed up here, the standardized e-mail now follows the format that we told our agent to follow. As you can see, to recap, we took messy contracts that are written in different styles from the input folder, we ran some logic with Claude, we asked it to standardize those contracts and write them into the standardized folder. This shows a powerful pattern, which is read, transform, and then write using the Claude agent SDK.

</details>

Access the workspace from the Cloud Resources tab and navigate to the `lesson-05-agent-sdk/exercise/solution` folder to find the solution code. If you want to run the code locally, you can also find it on GitHub [here](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-05-agent-sdk/exercise/solution).

#### Solution walkthrough

The main logic resides in `src/contract-standardizer.ts`. The core of this file is the `standardizeContract` function, which orchestrates the agent's work. The agent will read a file, extract important terms, and write a new, standardized markdown file.

##### The standardizeContract function

```typescript
export async function standardizeContract(
  inputPath: string,
  outputFilename: string
): Promise<StandardizedContract> {
  const outputPath = path.join(STANDARDIZED_FOLDER, outputFilename);

  try {
    const result = query({
      prompt: contractStandardizerPrompt(inputPath, outputPath),
      options: { model, allowedTools: ["Read", "Write"] },
    });

    let rawResult = "";

    // ... loop to process agent response ...

    return {
      inputPath,
      outputPath,
      raw: rawResult,
    };
  } catch (error) {
    // ... error handling ...
  }
}
```

This function performs a few actions:
1.  It constructs the full output path for the new file.
2.  It calls the `query` function from the Agent SDK, which initiates the agent's execution. It passes a detailed prompt and specifies that the agent is allowed to use the **Read** and **Write** tools.
3.  It processes the asynchronous response from the agent to capture the final result.

##### Prompt engineering

The effectiveness of this agent comes from a carefully constructed prompt. The `contractStandardizerPrompt` function creates a prompt that gives the agent clear instructions.

```javascript
const contractStandardizerPrompt = (inputPath: string, outputPath: string) => `
              You are a contract standardization expert.

              TASK:
              1. Read the contract file at: ${inputPath}
              2. Extract key contract elements and format into standardized template
              3. Write the standardized output to: ${outputPath}

              STANDARDIZED FORMAT:

              ## Contract Summary
              // ... markdown template ...

              INSTRUCTIONS:
              1. Use the Read tool to read the contract file
              2. Extract all business-critical terms
              3. Flag any missing or unclear terms in Risk Assessment
              4. Use the Write tool to save the standardized output
              5. Confirm the file was written successfully`;
```

This prompt is successful because it includes:
*   A **persona**: *"You are a contract standardization expert."*
*   A clear, high-level **task list**.
*   A detailed **template** for the output format.
*   Specific **instructions** on which tools to use and what kind of analysis to perform, like flagging missing terms.

##### Running the tests

The `src/index.ts` file is set up to test the agent with two different contracts from the `src/contracts/` directory:
*   `saas.txt`: A well-structured, formal agreement.
*   `email.txt`: A very brief, informal email proposal.

Running `npm start` executes these tests, calling `standardizeContract` for each file and printing the input and output paths to the console.

#### Reviewing the output

After running the solution, two new files are created in the `src/standardized/` folder. These files demonstrate the agent's capabilities.

##### Well-structured contract output

For the `saas.txt` file, the agent produces a detailed and accurate summary in `standardized-saas.md`.

*   **Extraction**: It correctly pulls out names, dates, and financial figures and places them in the correct sections of the template.
*   **Analysis**: The **Risk Assessment** section is particularly valuable. The agent goes beyond simple extraction and uses its expertise to identify what is *missing* from the contract, such as an auto-renewal clause, an SLA, and data breach notification requirements.

##### Poorly-structured contract output

The `email.txt` file is sparse and informal. The agent's output in `standardized-email.md` shows its ability to handle poor-quality input.

*   **Identifies missing information**: The agent correctly fills the template with `[NOT SPECIFIED]` for the many missing terms.
*   **Provides a critical assessment**: The **Risk Assessment** section is a strong warning. The agent correctly identifies that the email lacks essential legal elements and recommends drafting a formal agreement before proceeding.

#### Summary

This solution effectively builds an agent capable of a complex document processing task. The agent successfully uses file system tools to read source documents and write standardized outputs. By providing a detailed prompt with a clear persona, task, and output format, the agent can be guided to not only extract data but also perform valuable analysis, such as identifying risks and missing information in legal documents. This approach is highly effective for automating workflows involving varied and unstructured text.

## 5. Module Summary

This module focused on building a functional agent capable of reading, analyzing, and writing files. The concepts were applied to create a document summarizer agent that performs real-world tasks, providing foundational skills in agent development.

Crafting clear instructions and providing an agent with the right tools allows it to perform its job automatically. This ability to give an agent access to tools is fundamental to building sophisticated applications.

These skills can be used to automate complex document workflows. For example, an agent can be created to read through multiple reports to pull out key data points, process customer feedback emails and categorize them by topic, or convert unstructured notes into a formatted summary.

### Key Terms

- **Agent**: An AI system designed to perform actions and complete tasks by using a set of defined capabilities, known as tools.
- **Claude Agent SDK**: A software development kit that simplifies building applications that use tools by handling the tool-use loop automatically.
- **Tools**: Specific functions or capabilities, like reading a file or accessing an API, that are provided to an agent so it can interact with its environment and complete tasks.

---

## Exercise & Reflection Review

*Study notes written for this kit. They explain the exercises step by step, give the reasoning behind each design choice, list the pitfalls, and offer **derived** answers to the reflection prompts (the course gives no official answers for reflections).*

### Demo recap: Document Summarizer

`summarizeDocument()` calls `query()` with `allowedTools: ["Read"]`. The SDK **runs the tool-use loop automatically**: the model decides it needs the file, calls `Read`, gets the contents, and writes the summary. You write *no* loop code. A regex then parses the "Key Points" and "Summary" sections into a typed `DocumentSummary`.

**Why the prompt is structured.** It sets a persona, gives numbered instructions, and specifies exact markdown headings for the output. *Predictable output headings are what make the regex parsing reliable.*

### Exercise: Contract Standardizer

**Goal.** Implement `standardizeContract(inputPath, outputFilename)` so that the agent reads a contract, extracts its terms into a template, and *writes* the standardized file itself.

**Step-by-step**

1. **Build the output path.** `path.join(STANDARDIZED_FOLDER, outputFilename)`.
2. **Call `query()`** with `contractStandardizerPrompt(inputPath, outputPath)` and `options: { model, allowedTools: ["Read", "Write"] }`. The agent needs `Write` because it saves the file itself. That's least privilege applied: exactly the two tools the task needs, and no `Bash`.
3. **Consume the stream.** `for await (const message of result)`. Look for `message.type === "result" && message.subtype === "success"`, then capture `message.result` into `rawResult`.
4. **Handle errors.** Wrap the call in `try/catch` and re-throw `Failed to standardize contract: {original message}`, which gives downstream callers a descriptive error.
5. **Return** `{ inputPath, outputPath, raw: rawResult }`.

```typescript
try {
  let rawResult = "";
  for await (const message of query({
    prompt: contractStandardizerPrompt(inputPath, outputPath),
    options: { model, allowedTools: ["Read", "Write"] },
  })) {
    if (message.type === "result" && message.subtype === "success") {
      rawResult = message.result;
    }
  }
  return { inputPath, outputPath, raw: rawResult };
} catch (error) {
  throw new Error(`Failed to standardize contract: ${(error as Error).message}`);
}
```
*(This assembles the steps the exercise describes. The course solution shows the same structure with the loop elided.)*

**Why the prompt works.** It has four parts: a **persona**, a **task list**, an **output template**, and **tool instructions**. The tool instructions include *"flag missing or unclear terms in Risk Assessment"*, which turns extraction into analysis.

**Reading the two outputs**

- `saas.txt` (formal): complete extraction, plus the Risk Assessment flags what's *absent* (an auto-renewal clause, an SLA, data-breach notification).
- `email.txt` (informal): the template is filled with `[NOT SPECIFIED]`, and the risk section recommends drafting a formal agreement. *This is the real test: a robust agent handles poor input by being explicit about gaps rather than inventing values.*

**Common problems**

- `ANTHROPIC_MODEL is not set`: copy `.env.example` to `.env`.
- Empty `raw`: you're not matching `type === "result"` together with `subtype === "success"`, or you're reading the wrong field.
- No output file: `Write` is missing from `allowedTools`, or the prompt doesn't give the output path.

> ⚠️ **Naming inconsistency in the course:** the exercise is titled "Claude Skills – Contract Standardizer", but it uses the Agent SDK `query()` with Read/Write tools and no Skills. Skills come in Lessons 12–13.

---

## Answer Key

This lesson has no checkpoint questions.
