# Module 6 — Introduction to Claude Agent SDK

> **Course:** AI Engineering with Claude (Udacity) › Harness Engineering with Claude and Claude Code · Lesson 6 of 16  
> **Source:** learner's HTML export of the lesson pages. No personal data was present.

**At a glance:** 4 pages · 1 video transcript(s) · 3 checkpoint question(s) — **official** answers

## Contents

*Screen times aren't included in the export, so pages are listed in course order.*

1. [Introduction to Claude Agent SDK](#1-introduction-to-claude-agent-sdk)
2. [Claude Agent SDK](#2-claude-agent-sdk)
3. [Quiz](#3-quiz)
4. [Module Summary](#4-module-summary)
5. [Exercise & Reflection Review](#exercise--reflection-review)
6. [Answer Key](#answer-key)

---

## 1. Introduction to Claude Agent SDK

It is time to move beyond simple question-and-answer interactions with large language models. This module is the starting point for building something more powerful: *AI agents* that can reason, plan, and act on their own to accomplish goals.

Imagine giving an AI a high-level task like, "Analyze our latest customer feedback logs, identify the top three most reported issues, and create a summary document." Instead of just getting a text response, an AI agent could actually execute the steps: read the log files, analyze the text, and write a new summary file, all within a safe and controlled environment. This is the power of *agentic AI*.

#### What you will learn

In this module, discover how to use the **Claude Agent SDK** to build these autonomous assistants. Learn how to:

-   Give an agent a clear goal using natural language.
-   Equip an agent with a set of *tools* so it can interact with its environment, like reading files or searching the web.
-   Set the rules for how *autonomously* an agent can operate, ensuring it always acts predictably and safely.

The focus is on transforming applications from passive tools into active partners. By the end of this module, it will be possible to build a first AI agent and integrate it into a workflow, automating complex tasks with a single, simple instruction.

### Key Terms

- **Claude Agent SDK**
- **`query()` method**
- **Agentic loop**
- **Tools**
- **Permission modes**

## 2. Claude Agent SDK

The **Claude Agent SDK** is a library, available in TypeScript and Python, designed for building AI agents that can operate *autonomously* within applications. It can be used to integrate agentic capabilities into automated workflows, such as CI/CD pipelines or background data processing jobs.

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

Welcome. We're going to explore the architecture and core patterns of the Claude Agent SDK. You'll learn how to think about building your own programmatic AI agents. You have probably used Claude code interactively, typing prompts and watching it work. But what if you want to build your own application with that same agentic power baked right in?

That's where you would use the Claude Agent SDK. What is the SDK? It's a type script in Python library for building these AI agents. It lets them run autonomously inside your applications. It's perfect for automated workflows, CI/CD pipelines, or background data processing jobs.

The key mental model here is one engine, two interfaces. Both the CLI you have used and the SDK are powered by the same intelligent engine. You're just accessing it differently. Your main entry point into this world is a single method query. Think of this as the start button for any agentic task you want to perform.

It's that central. A great way to think about query is like hiring a contractor. You give them a job description, your prompt, then you give them rules and equipment, your options. Let's look at its anatomy. The prompt is your natural language instruction for the agent's goal.

The options object is your configuration, telling it which model to use and importantly, what tools are available. Now, here's what so different from a typical API. Query doesn't just return one final answer, it returns a query object that you can iterate over a stream of messages that lets you observe the agent's thought process as it works, process in each step as it happens. Here's a powerful detail. Sessions can maintain state across multiple queries when you configure them to do so.

Your agent remember its previous work. You can build multi-step workflows where each query picks up where the last one left off. This is what makes complex multi-turn interactions possible. This stream is part of an agentic loop the SDK manages for you. You may already know about the perception, reasoning, action cycle in agentic systems.

This is that cycle implemented for you by the SDK. The agent reasons about what to do, acts on that thought, and observes the result. Let's see this in action. Your goal is summarize API guide, that MD. The agent reasons, to summarize, I must first read the file.

It then acts by using the read tool and observes the files content as the result. Those actions are performed by tools. Tools are the specific capabilities you give your agent. They come in distinct categories, each with a different level of impact. Let's walk through them.

First, the read only tools, read, glob, and grip. These are the safest they only observe. Your agent can explore files and search through code without changing anything. Think of this as your agent's eyes. Next, modification tools, edit and write.

These let your agent change files. Now we're moving beyond observation into action. This is where you start thinking about permissions and guard rails. Next, the web tools, web search and web fetch. These give your agent Internet access to search for information and fetch content from URLs.

They extend your agent's knowledge beyond local files. Then there's the execution tool, bash. This give your agent access to run shell commands. It's the most powerful single tool because it can do almost anything on the system. Then finally, we have specific tools that Claude uses to invoke skills and sub-agents.

For sub-agents, Claude uses a special task tool that comes built in. Similarly for skills, the skill tool is used. Here, you apply the principle of least privilege. You should only give an agent the tools it absolutely needs for a task. By setting allowed tools, you create a safe and predictable capability boundary for your agent.

But having tools is one thing, how the agent uses them is another. This is where permission management comes in. Claude has four layers of permissions, hooks, rules, modes, and finally a specialized callback. Here, we will focus on permission modes. Permission modes provide global control over how Claude uses tools.

They answer, how much do you trust your agent to act on its own? The default permission mode is the safest, like a red light. Your code has to explicitly approve every single action the agent wants to take giving you full veto power. Next is accept edits. Like a yellow light, it balances autonomy and safety.

It automatically approves common file modifications, which are often low risk, but still asks your permission for more powerful actions like running shell commands. Then bypass permissions is the green light. This gives your agent full autonomy to use any allowed tool. It's ideal for trusted automated environments like a CI/CD pipeline. Finally, we have plan mode which prevents tool execution entirely.

Claude can analyze code and create plans, but cannot make changes. Claude may use ask user question to clarify requirements before finalizing the plan. Let's connect this to a practical example. Consider an agent that reads a document and produces a summary. Your goal is simple.

Take a file path and return structured data. Here is the real magic. Your code just gives the prompt and allows the read tool. The agent itself infers that it needs to use that tool to achieve your goal. The SDK handles this entire reasoning process automatically.

Now, consider a more complex workflow, like standardizing contract, your agent might get documents in many formats, and its job is to make them consistent for your legal team. This demonstrates a full autonomous file-based workflow. The agent uses the read tool to get its input and the right tool to produce its output, completing a complex, multi-step task all on its own. That single line of code, your query call is the starting point. From that instruction, the Claude Agent SDK transforms it into a sophisticated autonomous workflow.

It allows you to build systems that don't just process data, but reason and act to accomplish complex goals on your behalf.

</details>

The SDK and interactive tools like the Claude Code CLI are powered by the same underlying intelligent engine. The primary difference is the interface used to access that engine.

##### The query() method

The main entry point for initiating any task with the SDK is the **`query()`** method. This method serves as the starting point for any agentic workflow.

The process is analogous to assigning a task:

-   A **`prompt`** is provided, which is a natural language instruction that describes the agent's goal.
-   An **`options`** object is configured, which specifies parameters like the model to use and, most importantly, the *tools* available to the agent.

Unlike a traditional API call that returns a single, final response, the **`query()`** method returns a stream of messages. This allows for observation of the agent's thought process and actions as it works, step-by-step.

For more complex tasks, sessions can be configured to **maintain state** across multiple queries. This enables the agent to remember its previous work, allowing for multi-step workflows where each query builds upon the last.

#### The agentic loop

The SDK manages an *agentic loop*, a fundamental concept in agentic systems. This loop follows a cycle of perception, reasoning, and action.

1.  **Perception**: The agent observes its environment and the current state.
2.  **Reasoning**: The agent thinks about what to do next to achieve its goal.
3.  **Action**: The agent acts on its thought by using an available tool.

For example, if the goal is to "Summarize api-guide.md", the agent first reasons that it must read the file to summarize it. It then takes the action of using a `Read` tool and perceives the file's content as the result of that action. This entire cycle is handled automatically by the SDK.

#### Tools: An agent's capabilities

**Tools** are the specific capabilities or actions given to an agent to accomplish its goals. They are categorized based on their function and potential impact.

-   **Read-only tools**: These tools, like `Read`, `Glob`, and `Grep`, allow the agent to observe the file system without making any changes. They act as the agent's "eyes."
-   **Modification tools**: `Edit` and `Write` give the agent the ability to change or create files, moving from observation to action.
-   **Execution tools**: The `Bash` tool allows the agent to run shell commands, providing it with powerful system-level access.
-   **Web tools**: `WebSearch` and `WebFetch` grant the agent access to the internet to find information and retrieve content from URLs.
-   **Specialized tools**: The `Task` and `Skill` tools are used by Claude to invoke subagents and specific skills.

When an agent is configured, it is best practice to apply the *principle of least privilege*. This means only providing the agent with the tools it absolutely needs for a given task, which creates a safe and predictable operational boundary.

#### Permission management

Permission modes provide global control over how an agent uses its tools, determining its level of autonomy.

-   **`default`**: This is the most restrictive mode. Every action the agent attempts must be explicitly approved by the code, providing complete veto power.
-   **`acceptEdits`**: This mode offers a balance between safety and autonomy. It automatically approves common, low-risk file modifications but still requires permission for more powerful actions like executing shell commands.
-   **`bypassPermissions`**: This mode grants the agent full autonomy to use any of its allowed tools without seeking permission. It is suitable for trusted, automated environments.
-   **`plan`**: This mode prevents the agent from executing any tools. The agent can analyze a problem and create a step-by-step plan, but it cannot make any changes. It may use the `AskUserQuestion` tool to clarify requirements.

#### Building workflows with the SDK

A simple workflow, like reading a document to produce a summary, showcases the agent's reasoning. The code provides a prompt and allows the `Read` tool. The agent infers that it must use that tool to achieve the goal.

A more complex workflow, such as standardizing legal contracts from various formats, demonstrates a fully autonomous process. The agent uses the `Read` tool to ingest the documents and the `Write` tool to save the standardized output, completing a multi-step task with a single **`query()`** call. This single instruction is transformed by the SDK into a sophisticated, autonomous workflow where the agent reasons and acts to accomplish complex goals.

## 3. Quiz

### ✅ Checkpoint Q1 (choose one)

What does the query() method return, and why is that significant?

- **A.** It returns a single final answer as a string, just like a typical API call.
- **B.** It returns a Query object you can iterate over, providing a stream of messages that lets you observe the agent's reasoning and actions as they happen
- **C.** It returns a list of all tools the agent plans to use before it starts working
- **D.** It returns a boolean indicating whether the task was completed successfully

### ✅ Checkpoint Q2 (select all that apply)

Which of the following correctly describe the principle of least privilege as it applies to the Claude Agent SDK? (Select all that apply)

- **A.** You should only give an agent the specific tools it needs for its task using the allowedTools configuration.
- **B.** You should always enable all tools so the agent can handle any unexpected situation.
- **C.** An agent that only needs to read and summarize a file should not be given access to the Bash execution tool.

### ✅ Checkpoint Q3 (choose one)

What are the core permission modes available in the Claude Agent SDK?

- **A.** read, write, execute, and admin
- **B.** safe, moderate, full, and restricted
- **C.** default, acceptEdits, bypassPermissions, and plan
- **D.** default, acceptEdits, bypassPermissions, and sandbox

## 4. Module Summary

Congratulations on completing this module! You now have the foundational knowledge to build autonomous AI agents using the Claude Agent SDK. You have learned how to give an agent a goal, provide it with the right tools, and manage its level of autonomy.

#### Building autonomous workflows

With these skills, you are ready to design and implement sophisticated, automated workflows. You can now build an agent that reads through a folder of reports, extracts specific data, and writes a consolidated summary—all from a single, natural language instruction. This capability moves you beyond simple API calls into creating intelligent, self-directed applications.

To put your new knowledge into practice, try building a simple agent for a personal task, such as organizing your downloaded files. This is a great way to experiment with file system tools in a controlled environment. Keep experimenting with different prompts and tool combinations to discover what is possible with agentic AI.

### Key Terms

- **Claude Agent SDK**: A library designed for building AI agents that can operate autonomously within your applications.
- **`query()` method**: The main entry point for initiating a task with the SDK, which takes a prompt and configuration options.
- **Agentic loop**: The cycle of perception, reasoning, and action that an agent follows to achieve a goal.
- **Tools**: The specific capabilities or actions you give an agent to accomplish its goals, such as reading files or searching the web.
- **Permission modes**: Global settings that control an agent's level of autonomy and how it uses its tools.

---

## Exercise & Reflection Review

*Study notes written for this kit. They explain the exercises step by step, give the reasoning behind each design choice, list the pitfalls, and offer **derived** answers to the reflection prompts (the course gives no official answers for reflections).*

This lesson has no hands-on exercise. Its concepts are applied in Lessons 7, 12, and 13. Use these tables for review.

### Tools by risk level (least privilege)

| Category | Tools | Risk |
|---|---|---|
| Read-only ("eyes") | `Read`, `Glob`, `Grep` | Low. Observe only |
| Modification | `Edit`, `Write` | Medium. Change files |
| Execution | `Bash` | High. System-level access |
| Web | `WebSearch`, `WebFetch` | External access |
| Specialized | `Task` (subagents), `Skill` (skills) | Delegate to other capabilities |

**Rule:** grant only what the task needs through `allowedTools`. A summarizer gets `Read`. It does **not** get `Bash`.

### Permission modes, from most to least restrictive

| Mode | Behavior | When to use |
|---|---|---|
| `default` | Every action needs explicit approval from your code (full veto) | Untrusted or new workflows |
| `acceptEdits` | Auto-approves low-risk file edits; still asks for powerful actions such as shell | Day-to-day assisted work |
| `bypassPermissions` | Full autonomy within the allowed tools | Trusted, automated environments (CI) |
| `plan` | **No tool execution.** Analyze and plan only; may use `AskUserQuestion` | Design or review before changing anything |

> 🧠 Memory trick: **D-A-B-P**, for "Don't Allow Bad Practices". The distractor "sandbox" is **not** a mode.

### `query()` in one sentence

`query({prompt, options})` starts the agentic loop and returns an **iterable stream of messages**, not a single answer, so you can watch the agent reason and act step by step. Sessions can keep state across queries for multi-step workflows.

---

## Answer Key

**Status: OFFICIAL.** Taken from the `is_correct` flags in the course's quiz data. Letters match the option order shown above.

| # | Page | Type | Answer | Correct option text |
|---|---|---|---|---|
| Q1 | Quiz | Single | **B** | It returns a Query object you can iterate over, providing a stream of messages that lets you observe the agent's reasoning and actions as they happen |
| Q2 | Quiz | Multi-select | **A, C** | You should only give an agent the specific tools it needs for its task using the allowedTools configuration.  / An agent that only needs to read and summarize a file should not be given access to the Bash execution tool. |
| Q3 | Quiz | Single | **C** | default, acceptEdits, bypassPermissions, and plan |

### Feedback for every option (official)

**Q1** — What does the query() method return, and why is that significant?
- ❌ **A.** It returns a single final answer as a string, just like a typical API call. — Unlike a typical API, query() does not just return one final answer. Its return type is what makes the SDK fundamentally different from a standard request-response pattern.
- ✅ **B.** It returns a Query object you can iterate over, providing a stream of messages that lets you observe the agent's reasoning and actions as they happen — That's right! This streaming, iterable response is what sets the SDK apart. Instead of waiting for a single answer, you can process each step of the agent's thought process in real time as it reasons, acts, and observes.
- ❌ **C.** It returns a list of all tools the agent plans to use before it starts working — The agent doesn't return a pre-planned list of tools. It reasons dynamically, deciding which tools to use as it works through the task step by step.
- ❌ **D.** It returns a boolean indicating whether the task was completed successfully — The query method does not return a boolean.

**Q2** — Which of the following correctly describe the principle of least privilege as it applies to the Claude Agent SDK? (Select all that apply)
- ✅ **A.** You should only give an agent the specific tools it needs for its task using the allowedTools configuration. — You should use the principal of least privilege.
- ❌ **B.** You should always enable all tools so the agent can handle any unexpected situation. — Enabling all tools is the opposite of least privilege. Giving an agent more capabilities than it needs increases risk without adding value for the specific task.
- ✅ **C.** An agent that only needs to read and summarize a file should not be given access to the Bash execution tool. — You should use the principal of least privilege.

**Q3** — What are the core permission modes available in the Claude Agent SDK?
- ❌ **A.** read, write, execute, and admin — These sound like file system permissions, not Claude Agent SDK permission modes. The SDK uses its own set of modes that control how much autonomy the agent has.
- ❌ **B.** safe, moderate, full, and restricted — These are not the correct names. The four permission modes each represent a different level of trust you give the agent, from full manual control to complete autonomy.
- ✅ **C.** default, acceptEdits, bypassPermissions, and plan — That's right! Default requires approval for everything, acceptEdits auto-approves file changes but asks for powerful actions, bypassPermissions gives full autonomy, and plan prevents tool execution entirely so the agent can only analyze and plan.
- ❌ **D.** default, acceptEdits, bypassPermissions, and sandbox — These are not the correct names.
