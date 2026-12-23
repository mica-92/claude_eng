# Module 4 — Introduction to Agentic System Design

> **Course:** AI Engineering with Claude (Udacity) › Harness Engineering with Claude and Claude Code · Lesson 4 of 16  
> **Source:** learner's HTML export of the lesson pages. No personal data was present.

**At a glance:** 5 pages · 2 video transcript(s) · 3 checkpoint question(s) — **official** answers

## Contents

*Screen times aren't included in the export, so pages are listed in course order.*

1. [Introduction to Agentic System Design](#1-introduction-to-agentic-system-design)
2. [The Perception-Reasoning-Action Loop](#2-the-perception-reasoning-action-loop)
3. [Components of an Agentic System](#3-components-of-an-agentic-system)
4. [Quiz](#4-quiz)
5. [Module Summary](#5-module-summary)
6. [Exercise & Reflection Review](#exercise--reflection-review)
7. [Answer Key](#answer-key)

---

## 1. Introduction to Agentic System Design

Welcome! Learn how to design AI that does not just answer questions, but actively accomplishes goals.

Imagine asking an AI to "plan a weekend trip to the mountains." Instead of just getting a list of links, it researches destinations, checks flight availability, finds hotel options that match a budget, and even looks up hiking trails—presenting a complete, actionable itinerary. This is the power of *agentic AI*.

This module introduces a major shift in how AI systems operate: from passive, single-turn responses to active, multi-step problem-solving. Explore systems that can perceive their environment, reason about what to do next, and take actions to move closer to an objective.

### What You Will Learn

This module provides a high-level overview of the concepts behind agentic systems. You will explore:

*   The fundamental cycle, known as the *Perception-Reasoning-Action loop*, that allows an AI to observe, think, and act.
*   The essential building blocks required to construct an agent.
*   Different patterns for structuring agents to handle simple or complex tasks.

By the end of this module, you will be able to explain the core principles of agentic AI and identify the components needed to design a system that can tackle complex, multi-step problems.

### Key Terms

- **Agentic AI**
- **Perception-Reasoning-Action loop**
- **Goal**
- **Tools**
- **Memory**
- **Reasoning engine**
- **Single-agent pattern**
- **Multi-agent pattern**
- **Hierarchical agent pattern**

## 2. The Perception-Reasoning-Action Loop

Standard generative AI models respond to a prompt in a single turn. For example, a user provides a prompt, and the model generates a response. This is a passive, one-step exchange.

**Agentic AI** represents a shift from this passive model to an active, multi-step process. An agentic AI is a system that can take actions and make decisions to achieve a goal. Instead of just answering a question, it can perform tasks like researching a topic across multiple sources and compiling a report.

At the core of an agentic system is a continuous cycle that allows it to observe a situation, decide what to do, act on that decision, and learn from the result. This fundamental pattern is known as the Perception-Reasoning-Action loop.

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

You know Claude can answer simple questions. But what if you needed to research a company, check three websites, and compile a report all on its own? That's where things get interesting. This is the jump from generative AI to agentic AI. Generative AI can be used to answer your questions.

Agentic AI takes action to achieve a goal you've given it? Think about your usual chat with Claude. You give it a prompt, you get a response. That's a single turn passive exchange. Agentic AI is an active multi-step process that makes decisions.

How does an agent think do things? At its heart is a continuous cycle like an engine. This loop lets the agent look at a situation, decide what to do, act and learn from the result. This cycle, it's called the perception, reasoning action loop. It's the core pattern for any agentic system you build.

Let's examine each step to see how your agent makes choices on its own. For example, your agent has to size up the task. Is it looking at a simple weather update or a severe storm warning, a basic support question or a complex system failure. Next, your agent has to think. This is the reasoning step.

It analyzes the information it perceived and makes a decision about what it should do next to move toward the goal? If the task is complex, it makes a plan and prioritizes the different actions it could take. Once your agent has a plan, it's time for action. This is where it actually does something. It executes a tool that you have provided for it to use?

An action could be calling an API to get information, querying a database for records or running a piece of code? It's how your agent interacts with the world to make progress. The loop is incomplete without feedback. After taking an action, your agent observes the outcome. Did the API call work?

What data came back from the database query? This result is so important because it becomes the new perception for the next turn of the cycle. The agent learns from the feedback and uses it to decide its next move. You have this powerful loop, but an agent is more than just a cycle. It's a complete system.

Like any system you build, it has a core architecture, one we'll break down in detail next.

</details>

### The Agentic Loop

The Perception-Reasoning-Action loop is the engine that drives an agent. It consists of three primary stages that repeat until the agent's goal is achieved.

#### Perception

**Perception** is the input phase. It is how the agent observes its environment and gathers data to understand its current state and context. The agent assesses the task it has been given and collects the initial information needed to get started.

For example, an agent might perceive a user's request and determine its complexity. Is it a simple request for a weather update, or is it a more complex task involving a severe system failure that requires multiple steps to diagnose?

#### Reasoning

**Reasoning** is the "thinking" phase of the loop. The agent analyzes the information gathered during perception and decides what to do next to move closer to its objective.

If a task is complex, the reasoning step involves creating a plan, breaking the problem down into smaller parts, and prioritizing potential actions. The agent evaluates its options and selects the most logical next step.

#### Action

**Action** is the execution phase. Based on the decision made during the reasoning step, the agent performs a task. This typically involves using a *tool*—a function or capability provided to the agent.

An action could be anything from calling an API to retrieve data, querying a database for specific records, or running a script to perform a calculation. This is how the agent interacts with its environment to make progress on its goal.

### The Role of Feedback

The loop does not end after an action is taken. The outcome of that action provides **feedback**, which is essential for the agent's process. The agent observes the result of its action: Did the API call succeed? What information was returned from the database query?

This feedback becomes the new **perception** for the next cycle of the loop. The agent learns from the outcome and uses this new information to inform its next reasoning phase and subsequent action. This continuous cycle of perceiving, reasoning, acting, and observing feedback allows the agent to navigate complex tasks and adapt its approach as it works toward a solution.

### Key Terms

- **Agentic AI**: A system that can autonomously take actions and make decisions in a multi-step process to achieve a specified goal.
- **Perception-Reasoning-Action loop**: The core, continuous cycle that allows an agent to observe its environment (perception), decide on a course of action (reasoning), and execute that action.
- **Perception**: The input stage where the agent gathers data and observes its environment to understand the current situation.
- **Reasoning**: The processing stage where the agent analyzes information, makes a plan, and decides which action to take next.
- **Action**: The execution stage where the agent uses a tool, such as calling an API or querying a database, to interact with its environment.

## 3. Components of an Agentic System

Designing effective agentic systems requires an understanding of their core components. These parts work together to help an agent reason and act to achieve specific objectives.

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

We've seen how agents operate through the perception, reasoning, action loop. Let's look at what makes up the system itself, the key components every agent needs. Every agent you design needs a goal to know what success looks like. It needs tools to interact with the world. An agent could have access to tools that enable it to search, read, or write files, and even fetch search results from the web.

It needs memory to remember what happened and it needs a reasoning engine, which is the LLM that decides the next step. But there's a fifth part that's the most important of all, you. Agents aren't meant to be autonomous black boxes. They are built for you to collaborate with. Your role is key to making them work well.

You are the one who defines the goals, provides the tools, and ultimately supervises the entire process from start to finish. A great way to think about this is the mentorship model. You are the senior expert and the agent is your brilliant but junior teammate. Your job is to delegate, supervise, and step in. Here is where that transparent reasoning is so useful.

In a field like fraud detection, a yes/no answer isn't enough. You need the thinking steps to trust and defend the agent's recommendation. To design agentic systems, you can create different design patterns. There are three main patterns. Single-agent is the simplest.

One agent handles everything sequentially. Perceive, reason, act, repeat. Great for straightforward tasks, but it becomes a bottleneck when work could happen in parallel. Multi-agent is where specialized agents work simultaneously. Think of a research agent gathering data while a rating agent drops content.

Hierarchical adds an orchestrator, a manager agent that delegates to sub-agents. The orchestrator breaks down complex goals, assign tasks, and synthesize results. This is how you tackle truly ambitious workflows. The biggest mental shift for you as a developer is this. You move from programming a rigid workflow to defining a goal and providing tools.

You tell the agent what to achieve, not how. Agentic design isn't just about automation. It's about creating partners that can reason and act. When you build them with transparent reasoning, you create tools that earn your trust and boost your own intelligence.

</details>

#### Core components

Agents have four core technical components that must be defined:

*   **Goal**: The objective or what success looks like for the agent.
*   **Tools**: Functions that allow the agent to interact with its environment, such as searching the web or writing files.
*   **Memory**: The ability to recall past information to maintain context.
*   **Reasoning Engine**: The core LLM that processes information and decides the next action.

#### The human collaborator

A critical component is the **human collaborator**. Agents are designed for collaboration, not full autonomy. The human partner defines goals, provides tools, and supervises the process. This partnership relies on *transparent reasoning*, which allows for trust and verification of the agent's conclusions.

#### Agentic design patterns

Agentic systems can be structured using three main patterns:

*   **Single-agent**: One agent handles a task sequentially.
*   **Multi-agent**: Multiple specialized agents work in parallel.
*   **Hierarchical**: A manager agent orchestrates and delegates tasks to sub-agents for complex workflows.

## 4. Quiz

### ✅ Checkpoint Q1 (choose one)

When is a single-agent approach more appropriate than a multi-agent architecture?

- **A.** When the task requires multiple specialized skills like research, analysis, and summarization
- **B.** When the task is straightforward with a linear workflow that does not benefit from parallelization
- **C.** When you need to process many independent subtasks simultaneously
- **D.** When different parts of the system need different model tiers

### ✅ Checkpoint Q2 (select all that apply)

Which of the following are valid orchestration patterns for multi-agent systems? (Select all that apply)

- **A.** Sequential Pipeline: agents execute one after another, each receiving the previous agent's output
- **B.** Parallel Processing: independent agents execute simultaneously and results are merged
- **C.** Hierarchical Delegation: an orchestrator manages sub-orchestrators that coordinate their own agents
- **D.** Random Selection: agents are chosen at random for each task

### ✅ Checkpoint Q3 (choose one)

Why should each agent in a multi-agent system have a single, focused responsibility?

- **A.** Because language models can only process one type of task
- **B.** It enables easier testing, debugging, and independent scaling of each agent's capabilities
- **C.** It is required by the Claude API and will cause errors otherwise
- **D.** It reduces the total number of agents needed

## 5. Module Summary

Congratulations on completing this module. You have learned how AI is evolving from a passive tool into an active partner. With this knowledge, you can now outline the structure of a basic AI agent and think critically about how an automated system makes decisions.

### Core Concepts of Agentic Systems

You can take a complex objective and break it down into the core loop that drives an agent's behavior and the components that enable it to function.

#### The perception-reasoning-action loop

Unlike single-turn generative AI, **agentic AI** is an active, multi-step system. The engine that powers an agent is the **Perception-Reasoning-Action loop**. This continuous cycle allows an agent to operate autonomously through distinct stages:

*   **Perception**: The agent gathers information to understand its current environment and the task at hand.
*   **Reasoning**: It analyzes the information, creates a plan, and decides on the next step to move closer to its objective.
*   **Action**: The agent executes a task using a tool, such as calling an API or querying a database.

The result of the action provides **feedback**, which becomes the new perception for the next cycle. This allows the agent to learn and adapt its approach.

#### Core components of an agentic system

To design an effective agent, you must define its core technical components. These parts work together to help an agent achieve its objectives.

*   **Goal**: The objective or a description of what success looks like for the agent.
*   **Tools**: Functions that allow the agent to interact with its environment and take action.
*   **Memory**: The ability to recall past information to maintain context.
*   **Reasoning Engine**: The core LLM that processes information and decides the next action.
*   **The human collaborator**: The partner who defines goals, provides tools, and supervises the process, relying on the agent's *transparent reasoning*.

#### Agentic design patterns

Different problems require different agent structures. Understanding common design patterns helps in building more effective and scalable systems.

*   A **single-agent** pattern uses one agent to handle all aspects of a task from beginning to end.
*   A **multi-agent** pattern involves several specialized agents that collaborate to solve a problem, each contributing its unique expertise.
*   A **hierarchical** pattern organizes agents in a structure where a manager agent breaks down a complex goal and delegates sub-tasks to worker agents.

### Putting Concepts into Practice

To put these concepts into practice, consider a common, multi-step task in your work, like organizing event logistics or troubleshooting a customer issue. Think about how you would design an agent to handle it.

What would be its primary **goal**? What **tools** would it need? How would it manage **memory**? What kind of **reasoning engine** would it use? How would you, as the **human collaborator**, interact with it? Would a **single-agent**, **multi-agent**, or **hierarchical** pattern be most suitable? This framework is the first step toward designing effective agentic systems.

### Key Terms

- **Agentic AI**: A system that can autonomously take actions and make decisions in a multi-step process to achieve a specified goal.
- **Perception-Reasoning-Action loop**: The core, continuous cycle that allows an agent to observe its environment (perception), decide on a course of action (reasoning), and execute that action.
- **Goal**: The objective or definition of success for an agent.
- **Tools**: Functions that allow an agent to interact with its environment, like searching the web or writing to a file.
- **Memory**: The capacity for an agent to recall past information to maintain context and inform future actions.
- **Reasoning engine**: The core large language model (LLM) that processes information and decides the agent's next action.
- **Single-agent pattern**: A design where one agent is responsible for completing all steps of a task.
- **Multi-agent pattern**: A design where multiple specialized agents collaborate to achieve a goal.
- **Hierarchical agent pattern**: A design where a manager agent coordinates and delegates tasks to one or more worker agents.

---

## Exercise & Reflection Review

*Study notes written for this kit. They explain the exercises step by step, give the reasoning behind each design choice, list the pitfalls, and offer **derived** answers to the reflection prompts (the course gives no official answers for reflections).*

This lesson has no hands-on exercise. Here is a design worksheet to practice the concepts.

### Worked application: the loop and the components

Take the course's opening example, "plan a weekend trip to the mountains":

| Element | Value |
|---|---|
| **Goal** | A complete, budget-fitting itinerary |
| **Tools** | Destination search, flight availability, hotel search, trail lookup |
| **Memory** | Budget, dates, and options already rejected |
| **Reasoning engine** | The LLM that decides which tool to call next |
| **Human collaborator** | Sets the budget, approves bookings, and reviews the reasoning |
| **Loop pass 1** | Perceive the request, reason "need destinations first", act: search, receive feedback |
| **Loop pass 2** | The feedback (results) becomes the new perception, reason "check flights to top 2", act… |

**The key idea: feedback becomes the next perception.** That is why the loop is a *cycle* and not a pipeline, and Lesson 8 shows the same idea in code (`tool_result` blocks are fed back as the next user turn).

### Choosing a pattern (what the quiz tests)

| Situation | Pattern |
|---|---|
| Straightforward, linear, no benefit from parallelism | **Single-agent** |
| Several specialties and/or independent subtasks that can run at once | **Multi-agent** (sequential pipeline or parallel processing) |
| A complex goal an orchestrator can decompose and delegate | **Hierarchical** |

**Why single responsibility per agent?** It makes testing, debugging, and independent scaling easier. It is a design best practice, not an API requirement, and it usually *increases* the number of agents.

> ℹ️ Quiz Q2 names three orchestration patterns: sequential pipeline, parallel processing, and hierarchical delegation. The text pages only describe single, multi, and hierarchical, so the extra detail comes from the video. The video transcripts are included in the lesson notes above.

---

## Answer Key

**Status: OFFICIAL.** Taken from the `is_correct` flags in the course's quiz data. Letters match the option order shown above.

| # | Page | Type | Answer | Correct option text |
|---|---|---|---|---|
| Q1 | Quiz | Single | **B** | When the task is straightforward with a linear workflow that does not benefit from parallelization  |
| Q2 | Quiz | Multi-select | **A, B, C** | Sequential Pipeline: agents execute one after another, each receiving the previous agent's output / Parallel Processing: independent agents execute simultaneously and results are merged / Hierarchical Delegation: an orchestrator manages sub-orchestrators that coordinate their own agents |
| Q3 | Quiz | Single | **B** | It enables easier testing, debugging, and independent scaling of each agent's capabilities |

### Feedback for every option (official)

**Q1** — When is a single-agent approach more appropriate than a multi-agent architecture?
- ❌ **A.** When the task requires multiple specialized skills like research, analysis, and summarization — Tasks requiring multiple specializations are better suited to a multi-agent architecture.
- ✅ **B.** When the task is straightforward with a linear workflow that does not benefit from parallelization
- ❌ **C.** When you need to process many independent subtasks simultaneously — Processing independent subtasks simultaneously is a strength of multi-agent parallel architectures.
- ❌ **D.** When different parts of the system need different model tiers — Needing different model tiers across components is a reason to use a multi-agent architecture.

**Q2** — Which of the following are valid orchestration patterns for multi-agent systems? (Select all that apply)
- ✅ **A.** Sequential Pipeline: agents execute one after another, each receiving the previous agent's output — used when a task depends on the previous one
- ✅ **B.** Parallel Processing: independent agents execute simultaneously and results are merged — This is used when tasks can be done independently.
- ✅ **C.** Hierarchical Delegation: an orchestrator manages sub-orchestrators that coordinate their own agents — This is better when a task can be decomposed easily.
- ❌ **D.** Random Selection: agents are chosen at random for each task — Random selection is not a valid orchestration pattern, as it provides no structured coordination between agents.

**Q3** — Why should each agent in a multi-agent system have a single, focused responsibility?
- ❌ **A.** Because language models can only process one type of task — Language models are capable of handling multiple task types; this is not a technical limitation.
- ✅ **B.** It enables easier testing, debugging, and independent scaling of each agent's capabilities
- ❌ **C.** It is required by the Claude API and will cause errors otherwise — Single responsibility is a design best practice, not a technical requirement of the API.
- ❌ **D.** It reduces the total number of agents needed — Focused responsibilities typically increase the number of agents, but the resulting system is more maintainable and reliable.
