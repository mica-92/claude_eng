# Module 10 — Introduction to Claude Code

> **Course:** AI Engineering with Claude (Udacity) › Harness Engineering with Claude and Claude Code · Lesson 10 of 16  
> **Source:** learner's HTML export of the lesson pages. No personal data was present.

**At a glance:** 5 pages · 2 video transcript(s) · 3 checkpoint question(s) — **official** answers

## Contents

*Screen times aren't included in the export, so pages are listed in course order.*

1. [Introduction to Claude Code](#1-introduction-to-claude-code)
2. [Claude Code Platform Overview](#2-claude-code-platform-overview)
3. [Claude Code - Subagents and Skills](#3-claude-code---subagents-and-skills)
4. [Quiz](#4-quiz)
5. [Module Summary](#5-module-summary)
6. [Exercise & Reflection Review](#exercise--reflection-review)
7. [Answer Key](#answer-key)

---

## 1. Introduction to Claude Code

Welcome to Introduction to Claude Code. You're about to move beyond simple code completion and start collaborating with an AI that understands your entire project.

### An Introduction to Claude Code

What if your coding assistant could do more than just suggest the next line of code? Imagine an assistant that understands your project's unique architecture, follows your team's specific coding conventions, and can even run tests for you. This is the difference between a simple tool and a true coding *agent*.

This module introduces you to an AI assistant designed to act as a partner in your development workflow. You are not just learning about a chatbot that answers questions; you are learning to work with an **agent** that can take direct action in your coding environment.

#### What you will learn

You will discover how to use this powerful assistant to read your project files, write and modify code, and even execute commands in your terminal. This capability allows you to automate tasks and solve problems in a completely new way.

Think bigger than just generating a single function. You can ask this assistant to:

-   Refactor an entire module to improve its performance.
-   Write a complete set of tests for a feature you just built.
-   Analyze a complex codebase and explain its architecture.

To do this, you will learn how to give the AI deep, specific knowledge about your projects. You will also see how it can tackle large requests by breaking them down into smaller, manageable tasks, much like a senior developer would delegate work to a team.

By the end of this module, you will be ready to integrate an agentic AI into your development process, making you a more efficient and powerful programmer.

### Key Terms

- **Agentic assistant**
- **CLAUDE.md**
- **Skill**
- **Subagent**

## 2. Claude Code Platform Overview

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

In this video, we will explore the Claude code platform. This is your high level tour of the different ways you can interact with your new AI per programmer. You may have learned about Claude models and Agentic architecture. Now, let's meet the tool that brings it all together. Claude code.

It runs on your terminal, your IDE, and on the web. Here's the key idea you need to grasp. This is not just another chat bot. It's an agent. What's the difference?

A chat bot talks, but an agent takes action in your environment. What actions are we talking about? First, it can read your existing files. This is how it builds context and understands the bigger picture of what you're trying to accomplish in your project. Of course, it can also write code.

You can ask it to generate new functions, modify existing logic, or refactor complex sections, and it will apply those changes directly to your files for you. This is a real game changer. It can execute commands. It can run tests, start your application, or use command line tools to analyze your code, just like you would in your own terminal. You can harness all this power in three distinct environments, each designed for your different workflows.

You have the command line, your favorite IDE, and a powerful web interface. Let's look at each one. First stop is the command line interface or CLI. Think of it as the core engine of flowd code. Everything else you'll see is built right on top of this powerful foundation.

You can start by simply running the Claude command from any interface. Why would you use the CLI directly? It's all about power, speed, and automation. This is your interface for scripting tasks, integrating with CICD pipelines, and having maximum control over the agent. For example, you could write a script that uses Claude to run a complex fraud analysis on new data.

This allows you to build automated systems that use Claude's reasoning without any manual steps. Next is the IDE extension, which brings Claude code right into your daily coding flow in editors like VS code. This is where you'll likely spend most of your time as a developer. The IDE is fantastic because it's context aware. It sees the files you have opened and understands your project structure.

It's designed for your active day to day development and refactoring work. This is perfect when you are deep in your code. Consider you're building a support system. You can ask Claude to classify a ticket and it generates the logic right inside your editor for you. But here's the best part.

You don't have to choose. Your IDE extension includes the full power of the CLI, right in the integrated terminal. You get the visuals and the command line together. Finally, there's the web platform. This gives you a powerful, isolated coding environment right in your browser.

You get all the capabilities without needing to install anything on your own machine. The web interface is perfect for jumping into a task quickly. Because it requires no local setup, you can work on repositories that you don't even have pulled out on your computer. This is ideal for architecture questions or bug investigations. You can ask it to find the root cause of an issue in a remote repository, and it will perform the deep analysis for you.

Which one is for you? If you're starting out, your IDE is the friendliest path for automation, the CLI is your foundation. For remote work, the webs Claude's environments are perfect.

</details>

#### Claude code as an agent
Claude Code functions as an *agent*, capable of taking direct action within a development environment.

Primary actions this **agent** can perform include:
*   Reading project files to understand context.
*   Writing and modifying code directly in files.
*   Executing terminal commands, such as running tests or applications.

#### Three environments for development
Claude Code is accessible across three distinct environments, each designed for different developer workflows.

##### Command line interface (CLI)
The **CLI** is the platform's core engine, used for power and automation. It is the best choice for scripting complex tasks and integrating with CI/CD pipelines.

##### IDE extension
The **IDE extension** brings Claude Code directly into a code editor, like VS Code. It is context-aware and understands the active project, which makes it effective for daily development and refactoring work.

##### Web platform
The **web platform** provides a complete, isolated coding environment in a browser. Since it requires no local installation, it is useful for analyzing remote repositories, investigating bugs, or exploring high-level architectural questions without affecting a local setup.

## 3. Claude Code - Subagents and Skills

A core strength of Claude Code is its ability to understand the context of an entire project, not just a single file. This deep project awareness is what empowers Claude Code as an *agentic assistant*, allowing it to reason, plan, and take action toward larger objectives.

This is achieved by teaching the AI about a project using a **`CLAUDE.md`** file placed in the project's root directory. This file serves as a guide, containing details about the project's architecture, conventions, and other essential information.

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

Now, let's look at the features in Claude Code that unlocks its real power, giving it relevant knowledge about the project, enabling scaled execution, and adding specialization. The features we're talking about are the CLAUDE.md file, subagents, and skills. The true power of Claude Code isn't the interface. It's the context. It doesn't just see one file.

It understands your entire project. How does it get this context? You teach it. You can give your AI assistant project specific instructions using a CLAUDE.md file. You tell it about your architecture and your coding standards.

This Claude project awareness is what moves Claude Code from a simple generative tool to a true agentic assistant. It can reason and act effectively because it understands your project's unique goals. What does this all mean for you? It means you have more than just a code generator. You have a partner that understands the why behind your project, helping you build better systems.

Claude Code can also spawn subagents. Separate Claude instances that work on isolated tasks. Think of it like delegating to a junior developer. You might have the main agent architect a feature while a subagent handles the boiler plate, writes tests, or researches documentation. They work in parallel each with their own context.

Then report back. This is how you scale complex work without overwhelming a single context window. Skills extend what Claude Code can do. They are markdown files that teach Claude specialized knowledge, your deployment process, your API patterns, your team's conventions. Unlike tools that performs actions, skills provide expertise.

Claude reads the skill, then applies tack knowledge to its work. You can use Anthropic pre-built skills for things like creating PowerPoints or PDFs, or write your own, drop them in your data Claude/skills folder, and Claude loads them when relevant. The features we have discussed here are what make Claude Code an effective AI partner. It knows your project, breaks it into smaller tasks, delegates those tasks, and has expertise.

</details>

### Subagents for Scaled Work

For complex tasks, Claude Code can create and manage **subagents**. These are separate, independent instances of Claude that work on specific, isolated tasks in parallel.

Think of this process as delegating work to a team. The main AI agent might focus on architecting a new feature, while it assigns **subagents** to handle smaller, related tasks, such as:

-   Writing boilerplate code
-   Generating unit tests
-   Researching documentation for a specific library

Each **subagent** works within its own context, preventing confusion and allowing for focused, parallel processing. Once their tasks are complete, they report their results back to the main agent. This approach allows for scaling complex work without overwhelming a single context window.

### Skills for Specialized Knowledge

**Skills** are another way to extend Claude Code's capabilities. A **skill** is a markdown file that teaches the AI specialized knowledge or processes specific to a project or team.

Unlike tools, which perform concrete actions, **skills** provide expertise. The AI reads the information in the **skill** file and applies that knowledge to its reasoning and code generation. Examples of **skills** include:

-   Documenting the team's API design patterns.
-   Outlining the specific steps for project deployment.
-   Explaining internal coding conventions.

To use a **skill**, place the markdown file in the `.claude/skills/` directory within a project. Claude will automatically discover and load these **skills** when it determines they are relevant to the task at hand. Anthropic provides pre-built **skills** for common tasks, and custom **skills** can be written to capture any unique project or team knowledge.

### Key Terms

- **CLAUDE.md**: A markdown file in the root of a project that provides Claude with project-specific instructions, such as architecture details and coding standards.
- **Agentic assistant**: An AI that uses deep contextual understanding to reason, plan, and act to achieve a project's goals, moving beyond simple prompt-and-response interactions.
- **Subagent**: A separate, temporary Claude instance created to handle a specific, isolated task in parallel with the main agent.
- **Skill**: A markdown file containing specialized knowledge, patterns, or processes that Claude can read and apply to its work.

## 4. Quiz

### ✅ Checkpoint Q1 (choose one)

What is the key difference between Claude Code and a traditional AI chatbot?

- **A.** Claude Code can only be used in a web browser.
- **B.** Claude Code produces longer, more detailed responses.
- **C.** A chatbot talks, but Claude Code is an agent that takes action in your environment, such as reading files, writing code, and executing commands
- **D.** Claude Code only works with Python projects

### ✅ Checkpoint Q2 (choose one)

What is the primary purpose of the .claude/CLAUDE.md file in a Claude Code project?

- **A.** To store environment variables and API keys for the project
- **B.** To provide project-level context and instructions that Claude Code reads at the start of every session
- **C.** To log conversation history between the developer and Claude Code

### ✅ Checkpoint Q3 (select all that apply)

Which of the following are ways to extend Claude Code's capabilities beyond its default behavior? (Select all that apply)

- **A.** Using subagents to delegate isolated tasks in parallel.
- **B.** Adding skills, which are markdown files that teach Claude specialized knowledge like your deployment process or API patterns.
- **C.** Upgrading to a more expensive Claude model, which is the only way to improve Claude Code's output quality.
- **D.** Writing a CLAUDE.md file to give Claude project-specific context and instructions.

## 5. Module Summary

In this module, you learned how to use Claude Code as an *agentic assistant*—an AI capable of understanding context, planning, and taking direct action within your development environment. This moves beyond simple code generation to create a more effective, collaborative partner.

#### Understanding claude as an agent

An *agent* is a system that can perform actions, distinguishing it from a generative tool that only provides conversational responses. Claude Code can:
*   Read your project files to understand context.
*   Write and modify code directly.
*   Execute terminal commands to run tests or applications.

You can interact with Claude Code in three environments designed for different workflows: the command line interface (CLI), the IDE extension, and the web platform.

#### Providing project-specific context

To function as an **agentic assistant**, Claude needs deep, project-specific context. You can provide this information using two primary methods:

*   A **`CLAUDE.md`** file in the project's root directory serves as a central guide. It contains details about the project's architecture, conventions, and overall goals, allowing the AI to reason and act in alignment with your standards.
*   **Skills** are markdown files that teach the AI specialized knowledge or processes. Placed in the `.claude/skills/` directory, these files can document anything from API design patterns to unique deployment steps.

#### Scaling work with subagents

For complex tasks, Claude Code creates and manages **subagents**. These are separate, independent AI instances that work on isolated tasks in parallel. This approach allows the main agent to delegate work, such as writing unit tests or researching documentation, enabling it to handle larger objectives more efficiently.

A practical way to reinforce these concepts is to create a **`CLAUDE.md`** file in one of your personal projects. Outlining the project's purpose and a few key conventions is a great first step in teaching Claude how to be a more effective assistant for your work.

### Key Terms

- **Agentic assistant**: An AI that uses deep contextual understanding to reason, plan, and act to achieve a project's goals, moving beyond simple prompt-and-response interactions.
- **CLAUDE.md**: A markdown file in the root of a project that provides Claude with project-specific instructions, such as architecture details and coding standards.
- **Skill**: A markdown file containing specialized knowledge, patterns, or processes that teaches the AI how to perform tasks specific to a project or team.
- **Subagent**: A separate, temporary Claude instance created to handle a specific, isolated task in parallel with the main agent.

---

## Exercise & Reflection Review

*Study notes written for this kit. They explain the exercises step by step, give the reasoning behind each design choice, list the pitfalls, and offer **derived** answers to the reflection prompts (the course gives no official answers for reflections).*

This lesson has no hands-on exercise. Here is a consolidated view of its concepts.

### Chatbot vs. agent

| | Chatbot | Claude Code (agent) |
|---|---|---|
| Output | Text | **Actions**: reads files, writes and modifies code, runs terminal commands |
| Context | The current prompt | The **whole project**, through `CLAUDE.md` and skills |
| Scale | One context | Delegates to **subagents** with their own contexts |

### Three surfaces

| Surface | Best for |
|---|---|
| **CLI** (the core engine) | Power use, scripting, **CI/CD** automation |
| **IDE extension** (for example VS Code) | Daily development and refactoring with awareness of the active project |
| **Web platform** | An isolated browser environment with no install. Good for remote repos, bug investigation, and architecture questions |

### Three ways to give Claude Code more context and capability

| Mechanism | What it is | Where it lives | How it loads |
|---|---|---|---|
| `CLAUDE.md` | Project context: architecture, conventions, goals | Project root (the quiz also says `.claude/CLAUDE.md`) | Read at the **start of every session** |
| **Skill** | A markdown file of expertise or process (API patterns, deploy steps) | `.claude/skills/` | **Auto-discovered and loaded when relevant** |
| **Subagent** | A separate, temporary Claude instance for an isolated task | Created on demand | Runs **in parallel in its own context** and reports back |

**Tools vs. skills:** tools *perform actions*, while skills *provide expertise* that the model applies in its reasoning.

> ⚠️ **Answer-key oddity (Checkpoint Q3).** The official key marks only A (subagents) and B (skills) as correct and marks D ("Writing a CLAUDE.md file…") as *incorrect*, even though D's feedback text says CLAUDE.md "can help situate Claude". The likely intent: CLAUDE.md supplies *context*, while subagents and skills *extend capabilities*. Learn the official answer, but know the distinction behind it.

---

## Answer Key

**Status: OFFICIAL.** Taken from the `is_correct` flags in the course's quiz data. Letters match the option order shown above.

| # | Page | Type | Answer | Correct option text |
|---|---|---|---|---|
| Q1 | Quiz | Single | **C** | A chatbot talks, but Claude Code is an agent that takes action in your environment, such as reading files, writing code, and executing commands |
| Q2 | Quiz | Single | **B** | To provide project-level context and instructions that Claude Code reads at the start of every session |
| Q3 | Quiz | Multi-select | **A, B** | Using subagents to delegate isolated tasks in parallel. / Adding skills, which are markdown files that teach Claude specialized knowledge like your deployment process or API patterns. |

### Feedback for every option (official)

**Q1** — What is the key difference between Claude Code and a traditional AI chatbot?
- ❌ **A.** Claude Code can only be used in a web browser. — Claude Code actually runs in three environments: the command line, your IDE, and a web interface. But the real difference from a chatbot is much more fundamental than where it runs.
- ❌ **B.** Claude Code produces longer, more detailed responses. — The difference isn't about response length. It's about what Claude Code can actually do in your environment beyond just generating text.
- ✅ **C.** A chatbot talks, but Claude Code is an agent that takes action in your environment, such as reading files, writing code, and executing commands
- ❌ **D.** Claude Code only works with Python projects — Claude Code is not limited to any single language. The key distinction is that it's an agent that can take real actions in your development environment, not just chat with you.

**Q2** — What is the primary purpose of the .claude/CLAUDE.md file in a Claude Code project?
- ❌ **A.** To store environment variables and API keys for the project — The CLAUDE.md file is not used for storing secrets or environment variables; it provides project-level context in natural-language Markdown.
- ✅ **B.** To provide project-level context and instructions that Claude Code reads at the start of every session
- ❌ **C.** To log conversation history between the developer and Claude Code — Conversation history is not stored in CLAUDE.md; the file provides static project-level context for Claude Code sessions.

**Q3** — Which of the following are ways to extend Claude Code's capabilities beyond its default behavior? (Select all that apply)
- ✅ **A.** Using subagents to delegate isolated tasks in parallel. — Think about how delegation can extend functionality!
- ✅ **B.** Adding skills, which are markdown files that teach Claude specialized knowledge like your deployment process or API patterns. — How do you give Claude specific knowledge?
- ❌ **C.** Upgrading to a more expensive Claude model, which is the only way to improve Claude Code's output quality. — While model selection matters, subagents and skills are powerful ways to extend Claude Code's capabilities without simply switching to a more expensive model.
- ❌ **D.** Writing a CLAUDE.md file to give Claude project-specific context and instructions. — CLAUDE.md files can help situate Claude in a specific project.
