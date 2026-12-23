# Module 02 · Introduction to Multi-Agent Orchestration

**At a glance:** 5 pages · 2 videos (2 with transcripts) · 0 exercises · 1 quiz page with 3 questions · 1 reflection prompt · answer status: **Official** (quiz data `is_correct`)

> Source: Udacity *AI Engineering with Claude* — section 4 of 4, *Bounded Autonomy and Guardrails with Claude and Claude Code*. Lesson text is reproduced from the course export for personal study; review sections and derived answers are study-kit additions, not Udacity or Anthropic content. UI chrome, workspace launchers, and photos removed.

## Contents

- [1. Introduction to Multi-Agent Orchestration](#1-introduction-to-multi-agent-orchestration)
- [2. Multi-Agent Architecture](#2-multi-agent-architecture)
- [3. Advanced Orchestration Patterns](#3-advanced-orchestration-patterns)
- [4. Quiz](#4-quiz)
- [5. Module Summary](#5-module-summary)
- [Exercise & Reflection Review](#exercise--reflection-review)
- [Answer Key](#answer-key)

---

## 1. Introduction to Multi-Agent Orchestration

You have seen what a single, powerful AI agent can accomplish. But what happens when a task is too big or complex for one agent to handle on its own? The solution isn't a bigger, more complicated prompt. The solution is a team.

Welcome to Multi-Agent Orchestration. In this module, you will learn how to build systems where multiple AI agents collaborate to solve problems that would be difficult or impossible for a single agent.

#### Why use a team of agents?

Think about how a human team tackles a large project. You don't have one person do everything. Instead, you have specialists—a researcher, a writer, an editor, a data analyst—each contributing their unique skills. A project manager coordinates their efforts to ensure everyone is working towards the same goal.

You can apply this same "divide and conquer" strategy to AI. Instead of building one generalist agent, you can create a team of specialist agents and a manager, or *orchestrator* (the agent responsible for coordinating the team), to lead them. This specialized division of labor allows for more robust, efficient, and scalable solutions to complex problems.

#### What you will learn

This module will introduce you to the fundamentals of designing these collaborative AI systems. You will explore:
*   How to break a large task down into smaller, manageable sub-tasks.
*   The role of an **orchestrator** in delegating tasks and managing the workflow.
*   Different strategies for coordinating agents, such as having them work in sequence or all at the same time.

By the end of this module, you will move beyond simply prompting individual agents. You will be able to architect intelligent, automated systems where a team of AI agents works together to efficiently solve complex, real-world problems.

### Key Terms

- **Multi-Agent Architecture**
- **Orchestrator**
- **Subagent**
- **Orchestration Pattern**
- **Sequential Pattern**
- **Parallel Pattern**

---

## 2. Multi-Agent Architecture

A single AI agent can be very effective, but complex, real-world problems often require the collaboration of multiple specialists. Trying to manage a complex task, such as creating a detailed research report, with a single, generalist agent can lead to inconsistent results. The agent's prompt can become overly complicated, making it difficult to manage and debug.

A more effective approach is to use a **multi-agent architecture**. This is a "divide and conquer" strategy where a large problem is broken down into smaller, manageable sub-tasks. Each sub-task is then assigned to a specialized agent designed to excel at that specific function.

<details>
<summary>🎬 Video 1 — transcript (auto-generated captions)</summary>

One agent is powerful, but real-world problems like creating a detailed research report require specialists working together. The question isn't whether to use multiple agents, but how you coordinate them effectively. You have probably noticed that a single generalist agent can struggle with complex tasks. Trying to fit everything into one giant prompt can lead to confusion, and the quality of your work might be inconsistent. It's allowed to juggle. How do you handle this? This is where multi-agent architecture comes in. It's a divide and conquer strategy. You break a large problem into smaller sub-tasks and assign each one to a specialist agent that excels at it. Your system has two main roles; the orchestrator and the sub agents. The orchestrator is the manager. It understands the main goal but doesn't do specialized work itself. The subagents are your specialist workers. A great way to think about this is a project manager and their team. Your orchestrator is the manager who delegates tasks. Your subagents are the team members, each bringing their expert skills to the project. How does your manager delegate? The orchestrator uses a special capability called a task tool. You can think of this as a universal hook it uses to call upon any of its registered subagents to get a job done. What's inside one of these specialist? Each subagent you build is a self-contained unit. It has its own specific prompt defining its role, its own set of tools, and can even use a different AI model for its job. Most importantly, each subagent has a description, a clear statement of what it's good at. This is what the orchestrator reads to decide which specialist to call. Having a team is one thing, but you need a strategy for how they work together. The way your orchestrator coordinates its subagent is an orchestration pattern. Let's look at two foundational ones; sequential and parallel. First stop is the sequential pattern. You can picture this as an assembly line. Agents execute one after another in a strict order. The output for the first agent becomes the input for the second, and so on down the line. Your own research workflow is a perfect example. First, your researcher agent gathers information. Then the analyzer agent process it. Finally, your summarizer creates a report from the findings. This is a very common setup. What's the trade off here? On one hand, your workflow is predictable and much simpler to debug. On the other hand, it can be slow. The total time is the sum of all steps, so it's only as fast as its slowest agent. But what if your tasks are independent? This is where the parallel pattern shines. Your orchestrator can launch multiple agents to work at the same time. This can dramatically reduce the total time to completion for you. Consider you need to research three separate topics. Instead of researching them one by one, your orchestrator can launch three researcher subagents in parallel. Each agent works on its own topic independently and at the same time. The main benefit you get is speed. It's incredibly fast for large scale tasks. The challenge for you, however, is that you need more complex logic to manage all the different threads and combine the final results. How do you choose? Here's a decision framework. Use sequential when each step depends on the previous ones output, like research, then analyze, then report. Use parallel when tasks are independent, like researching three separate topics at once. Use hybrid when you need both, gather data in parallel, then process it sequentially. The key question is always, does this step needs the previous steps output to start? If yes, sequential. If no, parallel. In the real-world, you will find that most systems don't just pick one. They use a hybrid pattern, mixing both. You might start with parallel agents for data gathering. Then merge the results into a sequential pipeline for analysis. Here's a smart way for you to optimize your system. You don't need to use your most powerful and expensive model for every subagent. You can right-size the model to the task using a faster, cheaper model like Haiku for simple summarization. A great analogy is conducting an orchestra. The conductor is your orchestrator. They don't play the instruments. They coordinate the specialist. Sometimes the strings play, sometimes the brass. Other times, everyone plays at once. When you build these systems, it shifts your thinking. You move from just writing prompts to designing architectures. You start thinking about roles, responsibilities, and how work flow between different components of your system. This architecture is useful for more than just research. It can power automated customer support or complex software development pipelines. By composing specialized agents, you can build adaptable AI systems that handle real-world uncertainty. These foundational patterns are your toolkit. With them, you can build robust AI systems that tackle complex business processes, moving beyond simple chatbots to create something much more capable and powerful for your users.

</details>

### Core Components of a Multi-Agent System

A multi-agent system is composed of two primary roles: the *Orchestrator* and the *Subagents*.

-   **Orchestrator**: This agent acts as the manager or coordinator. It understands the overall goal of the task but does not perform the specialized work itself. Its main responsibility is to break down the problem, delegate tasks to the appropriate subagents, and manage the flow of work.
-   **Subagents**: These are the specialist workers. Each subagent is designed to perform a specific function exceptionally well. For example, one subagent might specialize in web research, another in data analysis, and a third in summarizing text.

A helpful analogy is a project manager leading a team. The project manager (the Orchestrator) delegates tasks to team members (the Subagents), each of whom has a specific skill set. The Orchestrator uses a special tool to call upon any of its registered subagents to complete a task.

Each subagent is a self-contained unit with its own configuration:

-   A specific **prompt** that defines its role and instructions.
-   A unique set of **tools** it can use (e.g., a web search API).
-   A designated **AI model**, allowing for model "right-sizing" (using a simpler, faster model for a simple task).
-   A clear **description** of its capabilities. This description is crucial, as it is what the Orchestrator reads to determine which subagent is the best fit for a given task.

### Orchestration Patterns

An *orchestration pattern* defines how the Orchestrator coordinates the work of its subagents. Two foundational patterns are sequential and parallel execution.

#### Sequential pattern

The **sequential pattern** functions like an assembly line. Agents execute their tasks one after another in a predetermined order. The output of one agent becomes the input for the next agent in the sequence.

A common research workflow is a perfect example:

1.  A **Researcher Agent** gathers raw information on a topic.
2.  An **Analyzer Agent** takes this information and processes it, looking for key insights.
3.  A **Summarizer Agent** takes the analyzed findings and creates a concise report.

This pattern is predictable and easier to debug because the flow of work is linear. However, it can be slow, as the total time to completion is the sum of the time taken for each individual step.

#### Parallel pattern

The **parallel pattern** is used when tasks are independent of one another. The Orchestrator can initiate multiple subagents to work simultaneously, which can significantly reduce the overall completion time.

For instance, if research is needed on three separate, unrelated topics, the Orchestrator can deploy three researcher subagents in parallel. Each agent works on one topic at the same time.

The primary advantage of this pattern is speed, especially for large-scale tasks. The main challenge is the added complexity of managing multiple concurrent processes and then combining their individual results into a cohesive final output.

### Choosing the Right Pattern

The decision between sequential and parallel patterns depends on task dependency.

-   Use a **sequential** pattern when the output of one step is required for the next step to begin.
-   Use a **parallel** pattern when tasks can be completed independently without relying on each other.

In practice, many complex systems use a **hybrid pattern**, combining both approaches. For example, a system might start with several parallel agents gathering data from different sources, then feed all of that data into a sequential pipeline for analysis and reporting.

Building multi-agent systems represents a shift from simply writing prompts to designing complex architectures. This involves thinking about roles, responsibilities, and the flow of information between different AI components. This approach can be used to build robust, adaptable systems that automate complex business processes, from customer support to software development.

### Key Terms

- **Multi-Agent Architecture**: A system design that uses multiple, specialized AI agents collaborating to solve a complex problem.
- **Orchestrator**: The central agent that manages and coordinates the workflow, delegating tasks to subagents.
- **Subagent**: A specialized agent designed to perform a specific task within the larger system.
- **Orchestration Pattern**: The method or strategy used by the Orchestrator to coordinate the work of subagents.
- **Sequential Pattern**: An orchestration pattern where agents execute tasks one after another in a specific order.
- **Parallel Pattern**: An orchestration pattern where multiple agents execute tasks simultaneously.

---

## 3. Advanced Orchestration Patterns

Simple orchestration patterns, like sequential or parallel workflows, are effective for straightforward tasks. However, production-grade systems often face more complex challenges. Problems like ensuring quality, exploring multiple solutions, or managing shared information require more sophisticated coordination. Advanced patterns provide the structures needed to build robust, intelligent, and reliable multi-agent systems.

<details>
<summary>🎬 Video 1 — transcript (auto-generated captions)</summary>

Simple agent patterns are like having a single tool, which is great for one job. But what happens where your project needs an entire automated factory? Your production grate systems require more sophisticated coordination, and that's what we're going to look at. Let me ask you a few things. What if one of your agents makes a mistake? How do you catch that? Or what if there isn't one right answer and you want to explore multiple creative options? How do your agents share information? You already know about sequential patterns where one agent's output fits the next. That's your basic assembly line. You also have parallel patterns where multiple agents work at once. This is perfect for speeding up work you can divide. Our first advanced pattern introduces a really important idea. Checks and balances. Here, one agent does the work, and a second specialized agent reviews it. This is how you build quality, control, and safety directly into your system's workflow. The process begins with what we call a producer agent. It completes its tasks and creates an output. But this output isn't final. Instead, you pass it over to a reviewer agent, whose only job is to evaluate that work. The reviewer doesn't just give a thumbs up or thumbs down. It provides specific, actionable feedback that you sent back to the original producer. This creates a powerful loop, allowing the producer to revise and strengthen its work based on that feedback. Picture this. You have a writer agent generating Python code. You can create a reviewer agent that acts as an automated code checker. It can look for box, security issues, or even check if the code follows your team's specific style guide. Now, what if you want more creativity in your output? You can make your agents compete. With this pattern, your orchestrator gives the exact same tasks to multiple agents. Each one then works on its own to generate a unique solution. After all the agents are done, you collect their individual outputs. You then give them to a new specialized evaluator agent? Its job is to score or rank the different solutions and pick the best one based on criteria you have defined. Let's say you need a headline for a new product. One agent might give you something very direct. A second might be more creative. A third might focus on a call to action. Your evaluator can then pick the one that best fits the campaign. This competing pattern is fantastic for finding high-quality or novel solutions, but it does have a trade-off. You're running the same tasks multiple times, which increases both the financial cost and the time it takes to get your final result. Here's a key challenge you'll face. Agents are inherently stateless. They don't automatically share a memory. Your researcher agent has no idea what analyzers just did unless you explicitly tell it. Without managing this state, collaboration falls apart. This is another job for your orchestrator. It doesn't just delegate tasks. It manages the flow of information. It acts as the central state broker, collecting results from one agent and passing the relevant pieces onto the next one. A good way to think about state is like a shared whiteboard in a meeting. Your orchestrator is the facilitator. It decides what information from the last agent gets written on the board for the next agent to see and work with. After an agent finishes its task, your orchestrator updates that whiteboard. It might add new results or summarize key points before the next agent takes its turn. This makes sure every agent gets the context it needs to perform its job well. Managing this state is a careful balancing act. If you pass too little context, your agent will make mistakes from incomplete information. But if you pass too much, you increase costs, slow things down and might just confuse the agent with noise. You have to find the right balance of what information to pass along. The signing this information flow is a core skill you'll develop when building multi-agent systems. It directly affects your cost, performance, and the correctness of the results. In the real world, you will rarely choose one pattern. You will combine them. You could start with a parallel process to gather data. Then switch to a sequential one for analysis, and finishing everything off with a final reviewer for quality. This hybrid approach is perfect for a research task. You can have multiple researcher agents gathering information on subtopics at the same time. Then an analyzer agent can synthesize all those parallel findings into one coherent analysis for a final report. The fundamental mechanism that power all of these patterns is your orchestrator's ability to delegate by invoking sub-agents with a task tool. The orchestrator can direct the flow of work to one agent, to many agents or even in a loop. Mastering these patterns is about learning how to direct that flow effectively. You are the one who decides if the work should happen in a line, in parallel or in a loop. Your orchestrator is just executing your plan. Understanding these patterns is what elevates your role. You move from simply using an agent to architecting sophisticated and intelligent systems. This is how you build AI that can tackle complex multi-step problems you'll find in the real world.

</details>

### Quality Control with a Producer-Reviewer Pattern

A common challenge is ensuring the quality and accuracy of an agent's output. The **Producer-Reviewer** pattern introduces a system of checks and balances directly into the workflow.

This pattern involves two distinct roles:

-   The **Producer agent** is *an agent responsible for creating the initial output or completing the primary task in a workflow*.
-   The **Reviewer agent** is *a specialized agent that evaluates the output of a producer agent and provides specific, actionable feedback for revision*.

Instead of the producer's output being final, it is sent to the reviewer. The reviewer provides specific, actionable feedback, which is then returned to the producer. This creates a feedback loop, allowing the producer to revise and improve its work.

For example, a producer agent could write Python code, while a reviewer agent acts as an automated code checker. The reviewer could check for bugs, security vulnerabilities, or adherence to team-specific style guides, sending feedback to the producer for revisions until the code meets the required standards.

### Generating Creative Solutions with Competing Agents

When a single right answer does not exist, or when creative exploration is desired, the competing agents pattern is highly effective. In this model, the orchestrator assigns the exact same task to multiple agents, each working independently to generate a unique solution.

Once all agents have completed the task, their individual outputs are collected and passed to a specialized **Evaluator agent**, *a specialized agent that scores or ranks the outputs from multiple competing agents to select the best solution based on predefined criteria*.

Consider a task to generate a marketing headline. One agent might produce a direct, descriptive headline, while another offers a more creative and abstract option. The evaluator can then select the headline that best aligns with the campaign's goals. This pattern excels at discovering novel or high-quality solutions, but it comes with a trade-off: running the same task multiple times increases computational cost and latency.

### The Critical Role of State Management

Agents are inherently *stateless*, meaning they do not automatically retain memory or context from one task to the next. A researcher agent has no knowledge of what an analyzer agent has just done unless that information is explicitly provided. Without effective management of this shared information, or **state**—*the context, data, or shared memory that is maintained and passed between agents during a workflow to ensure continuity and collaboration*—collaboration is impossible.

The **orchestrator** is responsible for managing state. It acts as a central information broker, collecting results from one agent and passing the relevant context to the next. This can be conceptualized as a shared whiteboard where the orchestrator, acting as a facilitator, writes down the essential information from one agent for the next agent to use.

Managing state is a careful balancing act.

-   **Too little context:** Agents may make errors due to incomplete information.
-   **Too much context:** Costs increase, performance slows, and agents may become confused by irrelevant information.

Designing the flow of information is a core skill in building multi-agent systems, as it directly impacts cost, performance, and accuracy.

### Combining Patterns for Complex Workflows

In practice, a single pattern is rarely used in isolation. Complex, real-world problems often require combining multiple patterns into a hybrid workflow. An orchestrator can dynamically switch between sequential, parallel, and advanced patterns as needed.

For example, a comprehensive research task could begin with a parallel pattern where multiple researcher agents gather information on different sub-topics simultaneously. Next, the workflow could switch to a sequential pattern, where an analyzer agent synthesizes the findings from all researchers. Finally, a reviewer agent could check the synthesized report for accuracy and coherence before producing the final output.

The fundamental mechanism enabling these patterns is the orchestrator's ability to delegate tasks. By invoking sub-agents, the orchestrator directs the flow of work, deciding whether it should proceed sequentially, in parallel, or within a feedback loop. Mastering these patterns is about architecting an effective flow of work and information to build intelligent systems capable of solving complex, multi-step problems.

---

## 4. Quiz

**Checkpoint Q1** (Choose one) — You need to research three independent topics and then combine the findings into a single report. Which orchestration pattern best fits this workflow?

- A. Sequential, running each research task one after the other, then writing the report
- B. Hybrid, researching the three topics in parallel and then sequentially combining the results into the report
- C. There is no way to combine patterns, so you must choose either Sequential or Parallel.
- D. Parallel, running everything at the same time including the final report.

*Answer held back — see the Answer Key at the end of this file.*

**Checkpoint Q2** (Select all that apply) — Which of the following are true about subagents in a multi-agent architecture? (Select all that apply)

- A. Each subagent is a self-contained unit with its own prompt, tools, and can even use a different AI model
- B. Each subagent has a description that the orchestrator reads to decide which specialist to call
- C. All subagents must use the same AI model as the orchestrator to ensure consistency
- D. You can optimize costs by assigning cheaper, faster models to subagents handling simpler tasks

*Answer held back — see the Answer Key at the end of this file.*

**Checkpoint Q3** (Choose one) — Why is state management a key challenge when building multi-agent systems?

- A. Because agents automatically share all their data with each other, leading to privacy concerns.
- B. Because agents are inherently stateless and do not automatically know what other agents have done, so the orchestrator must explicitly manage the flow of information between them.
- C. Because agents lose their instructions after each task and must be reconfigured every time

*Answer held back — see the Answer Key at the end of this file.*

---

## 5. Module Summary

Congratulations on completing this module. You have moved beyond writing individual prompts and are now thinking like an architect, designing intelligent systems.

### Module Highlights

You have worked through some of the most important concepts in building sophisticated AI applications. Taking the time to understand how to design and coordinate a team of AI agents using a **multi-agent architecture** is a significant step forward.

You can now design workflows that automate complex, multi-step tasks that a single agent could not handle alone. By using an **orchestrator** to manage specialized **subagents**, you can break large problems into smaller, more manageable parts. You are also equipped to build more robust systems using advanced design patterns:

*   **Producer-reviewer:** *Ensures quality and accuracy by having one agent create content and another agent review it.*
*   **Competing agents:** *Generates creative and diverse solutions for open-ended problems by having multiple agents propose different approaches.*

#### Apply what you have learned

Think about a recurring, multi-step process in your own work, such as preparing a weekly report or planning a project. Try mapping out that process. Identify the distinct steps and think about what kind of specialized agent you could design for each one. This exercise will help solidify your understanding of how to break down a large problem for a multi-agent solution.

The ability to design system architecture is what separates simple AI applications from robust, production-grade solutions. You have built a strong foundation in a skill that will become increasingly valuable. Keep this momentum going and continue to think about how you can orchestrate agents to solve bigger and more interesting challenges.

### Key Terms

- **Multi-Agent Architecture**: A system design that uses multiple, specialized AI agents collaborating to solve a complex problem.
- **Orchestrator**: The central agent that manages and coordinates the workflow, delegating tasks to subagents.
- **Subagent**: A specialized agent designed to perform a specific task within the larger system.
- **Orchestration Pattern**: The method or strategy used by the Orchestrator to coordinate the work of subagents.
- **Sequential Pattern**: An orchestration pattern where agents execute tasks one after another in a specific order.
- **Parallel Pattern**: An orchestration pattern where multiple agents execute tasks simultaneously.

---

## Exercise & Reflection Review

This lesson is conceptual (no coding exercise). It has one checkpoint quiz (3 questions) and one reflection prompt.

### Concept map to carry forward

| Idea | One-line rule | Where it reappears |
|---|---|---|
| Orchestrator vs. subagents | The orchestrator delegates and manages flow; it does not do specialist work. | Lesson 3 (`allowedTools: ["Task"]`), Lesson 4 (coordinator owns every message), project orchestrator |
| Subagent contract | Prompt + tools + model + **description** (the description is what the orchestrator reads to pick a specialist). | Lesson 3 `AgentDefinition`, project `src/agents/*.ts` |
| Sequential vs. parallel | Ask: "does this step need the previous step's output?" Yes → sequential; no → parallel; both → hybrid. | Lesson 4 `asyncio.gather`; project question "parallel or sequential?" |
| Producer–reviewer | One agent produces, another gives actionable feedback, producer revises. | Lesson 4 refinement loop (report agent flags `coverage_gap`) |
| Competing agents + evaluator | Same task to several agents, an evaluator picks the best; costs more time and money. | — (concept only) |
| State management | Agents are stateless; the orchestrator is the "shared whiteboard" broker. Too little context → errors; too much → cost, latency, confusion. | Lesson 4 scoped payloads |
| Right-sizing models | Cheaper/faster models (e.g., Haiku) for simple subagents. | Lesson 3 (`model: "haiku"`); project uses `model: 'inherit'` |

### Reflection prompt — "Apply what you have learned"

*Prompt (paraphrased): pick a recurring multi-step process from your work, map its steps, and decide what specialist agent you'd design for each.*

**Derived answer (model example):** A weekly status report. Steps: (1) collect updates from the ticket tracker, (2) collect updates from the team chat, (3) collect metrics from a dashboard, (4) analyze progress against goals, (5) write the summary, (6) check it for accuracy and tone. Design: three **parallel** collector subagents (steps 1–3 are independent; each gets only the read tool for its own source), then a **sequential** analyzer that receives only the merged findings, then a writer, then a **reviewer** that sends specific feedback back to the writer (producer–reviewer), capped at one revision. Collectors and the reviewer could run on a smaller model; the analyzer and writer on a stronger one. The orchestrator holds state and passes each agent only the fields it needs. This is the hybrid pattern the lesson recommends.

## Answer Key

All answers are **Official** (taken from the quiz data's `is_correct` flags). Feedback is quoted from the quiz data; "—" means the quiz data had no feedback text for that option.

**Q1. Three independent research topics, then one combined report — which pattern?** (single choice)

| Option | Correct? | Official feedback |
|---|---|---|
| A. Sequential — run each research task one after another, then write the report | ❌ | Since the three research tasks are independent of each other, running them one after another wastes time. There is a faster approach when tasks don't depend on each other's output. |
| **B. Hybrid — research the three topics in parallel, then sequentially combine into the report** | ✅ **Official** | — |
| C. There's no way to combine patterns; choose Sequential or Parallel | ❌ | Most real-world systems actually combine both patterns. You can run independent tasks in parallel and then feed the combined results into sequential steps. |
| D. Parallel — run everything at once, including the final report | ❌ | The research tasks can run in parallel since they are independent, but the final report depends on all three being complete first. You need a pattern that accounts for this dependency. |

**Q2. Which are true about subagents?** (select all that apply) — **Official answer: A, B, D**

| Option | Correct? | Official feedback |
|---|---|---|
| **A. Each subagent is self-contained with its own prompt and tools, and can even use a different model** | ✅ | You are right! Prompts, tools, and models are configurable. |
| **B. Each subagent has a description the orchestrator reads to decide which specialist to call** | ✅ | You are right! Similar to tools and skills, subagents also have a description in the frontmatter. |
| C. All subagents must use the orchestrator's model for consistency | ❌ | Subagents can use different models. A smart optimization is to "right-size" the model to the task, using a faster, cheaper model like Haiku for simpler work and reserving more powerful models for complex tasks. |
| **D. You can cut costs by giving simpler subagents cheaper, faster models** | ✅ | You are right! Subagents are self-contained and assigning a smaller model will not affect the main agent's functionality. |

**Q3. Why is state management a key challenge?** (single choice)

| Option | Correct? | Official feedback |
|---|---|---|
| A. Agents automatically share all data, causing privacy concerns | ❌ | Agents do not automatically share anything. The challenge is actually the opposite of this assumption. |
| **B. Agents are stateless and don't know what other agents did, so the orchestrator must explicitly manage information flow** | ✅ **Official** | — |
| C. Agents lose their instructions after each task and must be reconfigured | ❌ | Agents don't necessarily forget instructions, and secondly, the state doesn't hold instructions. |
