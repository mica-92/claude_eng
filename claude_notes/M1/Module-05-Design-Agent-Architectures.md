# Module 5 — Design Agent Architectures

> **Course:** AI Engineering with Claude (Udacity) › Harness Engineering with Claude and Claude Code · Lesson 5 of 16  
> **Source:** learner's HTML export of the lesson pages. No personal data was present.

**At a glance:** 5 pages · 2 video transcript(s) · 2 exercise(s) · no checkpoint questions

## Contents

*Screen times aren't included in the export, so pages are listed in course order.*

1. [Introduction to Designing Agent Architectures](#1-introduction-to-designing-agent-architectures)
2. [Demo: Design Agentic Workflows](#2-demo-design-agentic-workflows)
3. [Exercise: Design a Multi-agent Architecture for a Customer Support Ticket System](#3-exercise-design-a-multi-agent-architecture-for-a-customer-support-ticket-system)
4. [Exercise Solution: Design a Multi-agent Architecture for a Customer Support Ticket System](#4-exercise-solution-design-a-multi-agent-architecture-for-a-customer-support-ticket-system)
5. [Module Summary](#5-module-summary)
6. [Exercise & Reflection Review](#exercise--reflection-review)
7. [Answer Key](#answer-key)

---

## 1. Introduction to Designing Agent Architectures

Getting a single answer from a large language model is a common task. However, many business processes are much bigger than a single question.

Automating a complex business process, like researching a new sales lead or managing thousands of customer support tickets every day, requires more than a simple back-and-forth conversation. It requires a system that can think, plan, and act on its own.

This is where designing **agent architectures** comes in. An *agent architecture* is a blueprint for an intelligent system that can tackle multi-step problems autonomously. It is like moving from giving instructions to a single assistant to designing and managing an entire team of specialized experts.

### Why This Matters

Designing an agent architecture allows for the solution of real-world problems that are too complex for a single prompt.

*   A **sales research agent** could browse a company's website, find key employees, and scan recent news—all at the same time—delivering a complete report in minutes instead of hours.
*   An **intelligent customer support system** could instantly categorize incoming tickets, route them to the right department, and find solutions in a knowledge base, ensuring no customer has to wait long for help.

These systems do not just answer questions; they complete tasks and achieve goals.

### What You Will Learn

This module covers the architectural thinking behind intelligent systems. It explores how to decompose a complex problem and design a system of cooperating agents to solve it. The outcome is the ability to analyze a business challenge and outline a plan for an autonomous system to handle it, setting the foundation for building powerful, agent-driven applications.

### Key Terms

- **Agent architecture**
- **Agentic system**
- **Agentic workflow**

## 2. Demo: Design Agentic Workflows

An *agentic workflow* solves complex problems autonomously. It contrasts with a traditional system by its ability to use tools, perform multiple steps, and iterate to find a solution. This design process can be used to automate tasks like company research for a sales team, turning a manual process that takes hours into an automated one that takes only minutes.

To understand agentic systems, it helps to compare them with the more common non-agentic approach.

##### Non-agentic approach

A non-agentic system follows a simple, linear path. You provide a prompt, and the model gives you a single answer based only on the information in that prompt.

```javascript
User → Prompt → Model → Single Response
```

This approach is limited because the model cannot search for new information, verify facts, or perform multiple steps to get a better answer.

##### Agentic approach

An agentic system is more dynamic. It can use tools to gather new information, evaluate the results of each step, and continue working until it reaches a comprehensive solution.

```javascript
User → Agent → Use a tool → Agent evaluates → Use another tool → Agent evaluates → Final Report
```

The key benefits of an agentic approach are **autonomy**, **tool use**, and **iteration**. The agent can work on its own, use external tools like a web search, and repeat steps until it has gathered enough information.

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

So far, we've made some individual API calls. We pick the model, we wrote prompts, we got a response. That works for single tasks. In real world, your applications aren't really single tasks. They're more of a workflow.

In this lesson, we're not going to write any code. We're going to design architecture. Because I think building the wrong architecture is far more expensive than writing the wrong code. You can fix a function in minutes. But you can't rebuild an architecture in a matter of weeks even.

In our scenario, we have a sales team that spends about two and three hours manually researching each prospect company. We want to automate that for them down to some five minutes using a comprehensive company research agent. Let's walk through the problem statement, some approaches, both agentic and non-agentic, single agent versus multi agent. How does this all fit together? Let's start with a problem statement.

The sales team needs to research potential customers before outreach. Currently, this is a research, and I think this may resonate with many. Search a company website, news, LinkedIn, find key decision makers, identify the company size, funding and text. Take about two, three hours per company, and repeat for as many companies as you'd like. Our goal is to automate this process into about a five minute agent powered.

Let's talk about two approaches. First, non-agentic, and then we'll talk about an agentic approach for this. Now, the traditional approach is that there is a user go uses Claude, research Acme Corp, and they get a single response. That's done. The problem is with this that they can only use information in the prompt, no ability to search for additional data, cannot verify or cross reference information unless you keep prompting the model, and then single shot responses may miss important details.

There's no comprehensive research being done, if you will. Now, an agentic approach to this. An example would be a user goes, Research Acme Corp. The agent, runs web search in parallel with read in websites, search in LinkedIn, cross reference in everything and then generates a final report. Now, that's the same input.

But the input to the model, give it a single response. The input to the agent, actually spawned multiple processes in parallel, and then by the end of all of those, there is a cross reference, and then we generate a final report. There are various benefits to this approach, some of which, it autonomously gathers information, the agent. You don't have to keep prompting over and over. It iterates until it's comprehensive.

It decides when to stop. It verifies the data across the sources, and then it follows interesting leads. Say we find someone very interesting on LinkedIn, takes note of them, tells you to maybe email them or suggest that they email them, that the agent actually emails them and things like that. Now we have two options for building agentic architectures. The first is a single agent architecture.

Let's look at a diagram for this. If you have a single agent doing all the research, you would have to give it a web search tool, web fetch, to fetch the websites, read, to read files, analyze, to analyze data, and a bunch of other tools like this. It's responsibilities will be searching for company information, reading, extracting data from websites, finding key people on LinkedIn, analyzing, compiling the report. There's a single agent doing all of this. Searches the company name, reading the company website, then by the end of it compiles a comprehensive report for you.

That works for most cases. The prose is that this is very simple to implement. There's no coordination overhead. There's a single context window. The cons is that you can't really parallelize searches.

A deep search can take many minutes or even up to an hour. One agent is doing everything, and then we have a very long sequence of workload that I just mentioned. The second approach is a multi agent workflow, which is recommended for most complex tasks. You may not need a multi agent for a simple task, but you probably do if your task is super complex. I have a diagram for this as well.

Now, here in a multi agent architecture, we would have an orchestrator agent. Now, that orchestrated, think of it like an orchestra. It conducts and coordinates research and compiles the report. It has access to other agents that do the actual web search, that do the people finding, that do the analyzing of the news. Each of these specialized agents have their own tools and only the tools that they need.

Instead of giving the search and the web fetch tool and the reed tool to the orchestrator, it would then have a web researcher that only specializes in web search and finds company in phone text tack and products. Then a people finder that only specializes in LinkedIn and specialized tools for LinkedIn finds executives titles. Then we have a news analyst agent that only specializes in funding, press, finances, acquisitions. All of these come together. They spin up in parallel, and then they come together with a combined report that the orchestrator then presents to the user.

There are several pros to this approach, if you have a complex enough task. It's parallelized, so it's much faster, specialized agents, better quality because each agent is only concerned with its own task. You don't have a LinkedIn agent doing some financial search and things like that. You get better quality. Then you have a clear separation of concerns, and it's pretty easy to add new research areas, and just pin up a new agent for those.

The cons, as you might think, this is more complex. It adds coordination overhead. There are multiple API calls, and it needs the report to actually merge everything coherently and present it nicely to the user. If you are using a multi agent architecture, using Claude, the orchestrated should almost always have a special model like Sonnet. You probably don't want Haiku to do the orchestration because the capabilities of Haiku are slightly limited compared to Sonnet and Opus.

A web researcher, because it just does any agent that does gathering of data, research, finding people, you probably want to use Haiku for these. Then for anything that requires analysis as you saw in the first lesson, probably need to give it to Sonnet or Opus as well. Then each of these must have its own specialized tools just so there's no mixing of concerns here. I have a workflow diagram they're on to show you here. Now, let's say a user starts a research for Acme Corp, goes to our orchestrator and then spins up three agents in parallel.

Each agent is specialized in a single thing. Then go back to the orchestrator by the time they finish all of their findings, then the orchestrator would compile a final report. Now we have a sequence diagram just to further understand what we're talking about here, a user would want to research Acme Corp, then it goes through the orchestrator, which then spawns all of the three sub agents. Then one would do research. One would find the leadership, the other one would analyze the news.

Then you understand they come back with the results, and the orchestrator merges the result and provides a comprehensive report to the user. Think of it like the orchestrator is doing something like this. If you're familiar with JavaScript promised at all, the orchestrator is doing something like this under the seats. Then it compiles the report and presents it to the user. This pattern is ideal when the subtasks are independent, which means each of them can be researched and acted on in parallel.

Speed matters, you want results fast by parallelizing things, and then they can be merged at the end. When we talk about agentic systems, we mainly mean there's some autonomy, there are some tools involved in iteration. Think of it like an LLM using tools in the loop. That's all an agent is. Agents can search, read, and iterate until satisfied, or until your requirements are satisfied.

Not just single shot responses. It's not just prompting Claude or ChatGPT to give you a report and then come back. Use a single agent for simple tasks, only use multi agent when your tasks are complex enough. Because there are a significant overhead that comes with multi agent systems, they must be used wisely. The orchestrator, as we understand, is a central coordinator, spawns and manages the sub agents and handles merging of results, and then provides a unified interface to the user.

You only talk to the orchestrator, the orchestrator will take care of spawning sub agents as needed.

</details>

Access the workspace from the Cloud Resources tab and navigate to the `lesson-03-agentic-architecture/demo` folder to find the demo code. If you want to run the code locally, you can also find it on GitHub [here](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-03-agentic-architecture/demo).

## 3. Exercise: Design a Multi-agent Architecture for a Customer Support Ticket System

In this exercise, you will apply agentic design principles to solve a common business problem. You will design a multi-agent architecture for an intelligent customer support ticket system. This hands-on activity will challenge you to think about agent specialization, workflow orchestration, and system resilience.

### Exercise Overview

The goal of this exercise is to design a robust multi-agent system that can automatically triage, route, and respond to a high volume of customer support tickets, improving efficiency and meeting strict service-level agreements (SLAs).

You will work with a starter file, `ARCHITECTURE.md`, to document your design. This includes creating several diagrams using the Mermaid syntax to visualize the system's structure and flow.

### The Scenario

Your company is a Software as a Service (SaaS) provider that receives over 5,000 support tickets every day through various channels. The current manual process is slow, leading to an average response time of four hours and frequent violations of the one-hour SLA for enterprise customers. Your task is to design an automated, intelligent system to solve this problem.

### Requirements for Completion

To complete this exercise, you will need to:

-   Understand the functional and non-functional requirements outlined in `ARCHITECTURE.md`.
-   Use a text editor to modify the markdown and Mermaid (`.mmd`) files.
-   Use the Mermaid command-line tool (`mmdc`) to render your diagrams into SVG images. This tool is available in the provided workspace.

The primary files you will be working with are:

-   `ARCHITECTURE.md`: The main design document where you will fill in your architectural decisions.
-   `diagrams/multi-agent.mmd`: For your system architecture diagram.
-   `diagrams/workflow.mmd`: For your ticket flow diagram.
-   `diagrams/sequence.mmd`: For your interaction timeline diagram.
-   `diagrams/sla-monitoring.mmd`: For your SLA monitoring agent design.

### Instructions

Follow these steps to complete your design. The exercise encourages you to make your own design decisions rather than follow a strict recipe.

Access the workspace from the Cloud Resources tab and navigate to the `lesson-03-agentic-architecture/exercise/starter` folder to find your starter code. If you want to run the code locally, you can also find it on GitHub [here](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-03-agentic-architecture/exercise/starter).

#### 1. Analyze the problem and existing approach

Begin by opening `ARCHITECTURE.md`. Carefully read the **Problem Statement** and the **Requirements Analysis** sections. Familiarize yourself with the business needs and constraints.

Next, review **Option A: Single Agent Approach**. This section is provided as a baseline to help you understand the limitations of a simpler architecture.

#### 2. Design the multi-agent architecture

Your main task is to design **Option B: Multi-Agent Approach**. This involves breaking down the complex problem into smaller, manageable tasks, each handled by a specialized agent.

-   **Define your agents**: Design a set of 4-6 specialized agents. Consider agents for triage, technical analysis, billing inquiries, knowledge base searches, routing, and SLA monitoring.
-   **Assign responsibilities**: For each agent, clearly define its single responsibility, the tools it needs (like access to a CRM or knowledge base), and an appropriate model choice (e.g., a faster model for simple classification vs. a more powerful model for complex analysis). Decide which agents can operate in parallel to improve speed.
-   **Document your agents**: Fill in the **Agent Definitions** table in `ARCHITECTURE.md` with the details of your agent designs.

#### 3. Create system diagrams

Visual diagrams are crucial for communicating your architectural design. You will create four diagrams using Mermaid.

-   **System architecture diagram**: Edit `diagrams/multi-agent.mmd` to show all your agents, their relationships, and the flow of information between them.
-   **Workflow diagram**: Edit `diagrams/workflow.mmd` to create a flowchart that illustrates a ticket's complete journey through your system, from receipt to resolution. Include decision points and parallel processes.
-   **Sequence diagram**: Edit `diagrams/sequence.mmd` to show the timeline of interactions between the customer, your system, and the various agents. Use `par` blocks to indicate parallel agent execution.
-   **SLA monitoring diagram**: Edit `diagrams/sla-monitoring.mmd` to design how a background agent will monitor tickets and trigger escalations to prevent SLA breaches.

After editing each `.mmd` file, run the `mmdc` command to generate the corresponding SVG image, which will automatically appear in your `ARCHITECTURE.md` file.

#### 4. Analyze failure modes

A resilient system must be able to handle failures. In the **Failure Mode Analysis** section of `ARCHITECTURE.md`, identify potential failures for critical components of your system. For each potential failure, describe its impact and propose a mitigation strategy.

#### 5. Make a recommendation

Finally, complete the **Recommendation** section. Justify your choice of the multi-agent approach over the single-agent one. Base your reasoning on the system requirements, such as ticket volume, SLA speed, scalability, and specialization. Provide your performance estimates for key metrics like processing time, daily capacity, and SLA compliance.

### Summary of Learnings

Completing this design exercise will give you practical experience in:

-   Decomposing a complex problem into specialized tasks suitable for a multi-agent system.
-   Visualizing and documenting a system architecture using standard diagramming tools.
-   Analyzing the trade-offs between different architectural patterns, such as single-agent versus multi-agent systems.
-   Thinking critically about system resilience, scalability, and performance.

## 4. Exercise Solution: Design a Multi-agent Architecture for a Customer Support Ticket System

This solution details a multi-agent architecture that effectively addresses the challenges of high volume, speed requirements, and task complexity in a customer support ticket system.

### Understanding the Problem

This solution addresses the customer support ticket system problem outlined in the exercise. The focus is on automating the triage, routing, and response process for over 5,000 daily tickets while meeting strict *Service Level Agreements (SLAs)*, particularly the one-hour response time for high-priority enterprise customers.

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

In the exercise, you were asked to design a multi-agent architecture for an intelligent customer support ticket system that handles about 5,000 tickets per day. All within strict enterprise SLA requirements. Let's walk through the scenario, and then I'll walk you through the solution for the exercise. Our source company receives about 5,000 plus support tickets daily across email, chat, web forms. The current process is that all the tickets go to L1 support, manual categorization and routing.

Average response time is about four hours, so it's not super fast. The SLA we have is one hour that we frequently miss. Now our goal is to design a system that automatically triages, routes, and resolves tickets. Let's look at the solution for this problem. Here we're looking at our customer support ticket routing system.

We have the problem statement. We start with some requirement analysis. We need to triage tickets by urgency and complexity. We need to route the technical issues to engineering, and so on and so forth. We also have our non-functional requirements.

For example, Enterprise SLA is under one hour. That's the same one we missed all the time. The Standard SLA is under four hours. We need to handle about 5,000 plus, this route in accuracy and an auditorial for decisions. We have a few approaches.

Now, here in a single agent approach, we have one support agent. We give it all the tools it needs, and this is the workflow for that agent. Let's walk through that. The first tool is a CRM. We need to look up customers, then a knowledge base, we need to search solutions.

Ticket system, we need to create update and route, and then email to send responses. One agent, multiple tools, and this is the workflow. We're reading coming ticket, look at the customer and CRM, determine the ticket type and urgency, and then you search knowledge base for solutions, either auto-respond or route to the team and update the ticket with context. One agent does all of these. Let's look through the pros and cons of this approach.

The pros is that this is very simple to implement. It's a single agent, a bunch of tools, and that's it. This is a single context, so it doesn't have to worry about scattered information. All the information is in one place. It's very easy to debug, because again, it's a single agent.

The cone for this is that this is a sequential processor, which is slow. It can't handle parallel tickets, so we have to wait for one ticket processing to finish to get to the second one. Then we have one agent doing too many things. You see the CRM lookups, the email sending, all of these things. It's hard to specialize for different ticket types.

Estimated performance, we're still going to process within like one minute per ticket. Data capacity is about 2,500. If we queue in properly, SLA compliance will be okay. The second approach is a multi-agent approach. Let's look at that.

Here, let me open the image again. In our multi-agent approach, I want you to imagine an incoming ticket that has a triage agent. What that triage agent does is it categorizes the urgency type and customer tier. Then it has a tool to look up the CRM because that's all it cares about. Just needs to look up the customer tear from the CRM.

It can internally, with its own reasoning, categorize the urgency and time. We use Haiku because it's fast, and we don't really need to reason a lot. The only thing we need to do is define the urgency and type, which Haiku can do really well. The output is something like this: the urgency, the type, the tier, and the routing suggestion. This is our triage.

Then we have our three agents here that the triage agent routes to. The first one is technical agent, the tools, Error Logs, Docs, GitHub, things like that. This guy finds issues, handles the bugs, and integrations and API issues. The billing agent handles the bill and API, the invoice, the refunds, and things like that. The knowledge base agent looks for information in our knowledge base.

The past tickets, KB search, and things like that, handles common questions, how to use FAQs. These two are Haiku, and the technical agent is on it because we expect some level of competency. Then all of these go into our routing agent. The triage agent first handles which agent looks at the ticket when the agent is decided, it goes to a routing agent. The routing agent determines what the final destination is based on all the analysis we have.

Routes to either auto-response or a human team or escalation. It has a ticket system tool and an email because it needs to send emails. Auto-response is about 40%, then 55%, then we escalate to 5% of the tickets. As you can see, first call, though. We have a definition of what each agent does, and we have a workflow of how that works.

We start. We have our triage agent, if technical, it goes here, if billing goes here. Always search the knowledge base because we need information anyway. Then these three run in parallel. Then we run the technical analysis, the billing analysis, and the KB match results.

Then we have a routing agent which decides based on the decision logic, if the confidence is 0.9 and type is not critical, the new auto-response. You can define your own logic. If it's billing and it's a simple request, you can auto-process it, for example, a refund or an upgrade. The agent can do that. If the urgency is critical or tiers enterprise, you always route to a senior support.

Then you alert the team lead. Else, you route to the appropriate team with context. Here, auto-response. We just answer from the knowledge base and fix things, a human team, more technical expertise, more billing expertise, and some general queries. Escalation: if an SLA alert is in place, we escalate to the manager or the executive.

Have a sequence diagram that I prepared here. Again, this is just saying exactly the same thing we saw already. Customer submits the support ticket, and then we have the interactions among all of these agents that we have in place. The escalation agent always runs in the background. This is a concept of background agents.

Every five minutes, you'd query all the open tickets, check the time remaining against the SLA. If it's 20% of the time remaining and still unassigned, you alert somebody. If the SLA is breached, you escalate to the manager, lock the compliance violation. It has a bunch of tools, and it's Haiku because it doesn't need to do any reasoning, but it does run in the background. That's why I'm calling it out separately.

Analyzing failure modes. Then the recommendation choosing Option B for this specific case for our support ticket system because the volume is large. We need the SLA as pretty tight, and we have some specialization in place. We need to debug technical issues versus billion issues. They need different types of expertise.

A single agent can still do this, but it won't be as performant or as fast like we saw. It's very easy to add new agent types, let's say, we want to handle different type of support tickets. We can easily sign up another sub-agent for that. The performance will be extremely good in this case because we have specialization.

</details>

Access the workspace from the Cloud Resources tab and navigate to the `lesson-03-agentic-architecture/exercise/solution` folder to find the solution code. If you want to run the code locally, you can also find it on GitHub [here](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-03-agentic-architecture/exercise/solution).

### Solution: A Multi-Agent Architecture

While a single agent could handle all tasks sequentially, it would quickly become a bottleneck and fail to meet the speed and volume requirements. A multi-agent architecture is the recommended approach because it allows for parallel processing and specialization.

#### Defining specialized agents

This architecture divides the problem into distinct tasks, with a specialized agent assigned to each one. This separation of concerns improves speed, accuracy, and scalability. The model for each agent is chosen based on the complexity of its task—*Haiku* for speed and cost-effectiveness on simpler tasks, and *Sonnet* for more complex analysis.

|     Agent     |     Responsibility     |     Recommended Model     |
| --- | --- | --- |
|     **Triage**     |     Performs initial analysis to categorize ticket type, urgency, and customer tier. Acts as the entry point.     |     Haiku     |
|     **Technical**     |     Analyzes technical issues by looking at logs, documentation, and code repositories.     |     Sonnet     |
|     **Billing**     |     Handles payment, subscription, and account-related inquiries using the billing API.     |     Haiku     |
|     **Knowledge Base**     |     Searches internal documentation for existing solutions to common problems.     |     Haiku     |
|     **Routing**     |     Gathers insights from the other agents to make a final decision on where to send the ticket.     |     Haiku     |
|     **Escalation**     |     Runs in the background to monitor ticket ages and ensure SLAs are not breached.     |     Haiku     |

#### Mapping the ticket workflow

The workflow is designed for maximum efficiency. Instead of a slow, step-by-step process, this system uses parallel execution for the analysis phase.

1.  A new ticket arrives and is picked up by the **Triage Agent**.
2.  The Triage Agent performs a quick initial assessment.
3.  Next, it triggers three agents to work in **parallel**:

    -   The **Technical Agent** investigates for technical errors.
    -   The **Billing Agent** checks for billing-related keywords.
    -   The **Knowledge Base Agent** searches for a matching article.

4.  Once the parallel analysis is complete, the **Routing Agent** collects the findings from all three agents.
5.  The Routing Agent makes an informed decision to either auto-reply with a knowledge base article, route the ticket to the correct human team, or escalate it if necessary.

This parallel approach significantly reduces processing time from minutes to seconds, which is essential for meeting the strict one-hour enterprise SLA.

#### Planning for failure

A robust system must anticipate and handle potential failures. Instead of a complete system shutdown, the goal is *graceful degradation*, where the system continues to operate with reduced functionality.

Here are some potential failures and their mitigation strategies:

|     Failure Scenario     |     Impact on the System     |     Mitigation Strategy     |
| --- | --- | --- |
|     The Triage Agent is down.     |     New tickets cannot be processed.     |     Implement a fallback to a simple round-robin routing system that distributes tickets evenly to human agents.     |
|     The *CRM* is unavailable.     |     The system can't identify customer tiers.     |     To be safe, treat all tickets as high-priority enterprise tickets until the CRM is back online.     |
|     The Knowledge Base search fails.     |     No tickets can be auto-resolved.     |     Temporarily disable auto-responses and route all tickets directly to human agents.     |
|     The Escalation Agent crashes.     |     SLAs might be breached without alerts.     |     Use a "dead-man's switch" monitoring system that sends an alert if the Escalation Agent stops checking in.     |

### Summary

This multi-agent solution directly meets the project's requirements by leveraging specialization and parallelism. It can process over 50,000 tickets daily with an estimated processing time of 5-10 seconds per ticket. This design is expected to achieve over 98% SLA compliance and automatically resolve around 40% of common issues.

By breaking down a complex problem into manageable parts, it is possible to build a system that is not only fast and accurate but also resilient and scalable for future growth.

## 5. Module Summary

Designing a complete multi-agent architecture to solve a real-world business problem is a significant achievement. Moving from theory to a practical, documented design requires careful analysis and a solid grasp of agentic principles. The ability to translate complex requirements into a functional and resilient system has been demonstrated.

Now, a manual, time-consuming business process can be redesigned as an automated, intelligent workflow. By identifying opportunities for **specialization** and **parallel processing**, it is possible to build systems that are significantly faster and more scalable than simpler, single-agent approaches.

#### Apply your skills

To put this knowledge into practice, think about a repetitive, multi-step process in a work environment. This could be anything from compiling weekly reports to onboarding a new team member. Try sketching a multi-agent design for it.

*   Who would the specialized agents be?
*   What would each agent's single responsibility be?
*   Where could tasks run in parallel to save time?

This exercise is a great way to strengthen new design skills and identify automation opportunities.

The ability to think in terms of specialized agents and orchestrated workflows is a foundational skill for building sophisticated AI solutions. A strong foundation has been built in this module. Continue to approach problems through this new lens to create powerful, autonomous systems.

### Key Terms

- **Agent architecture**: The blueprint or design for an intelligent system that can solve multi-step problems on its own.
- **Agentic system**: A system that can work autonomously, use tools, and iterate through steps to solve a problem.
- **Agentic workflow**: The sequence of autonomous, tool-using, and iterative steps an agentic system follows to complete a complex task.

---

## Exercise & Reflection Review

*Study notes written for this kit. They explain the exercises step by step, give the reasoning behind each design choice, list the pitfalls, and offer **derived** answers to the reflection prompts (the course gives no official answers for reflections).*

### Exercise: Design a Multi-agent Architecture for a Customer Support Ticket System

**The task.** Write an architecture document, not code. The deliverables are the `ARCHITECTURE.md` sections plus four Mermaid diagrams rendered with `mmdc`.

**Scenario constraints to design against:** more than 5,000 tickets a day across several channels, a current average response time of 4 hours, and a **1-hour SLA for enterprise customers** that is often breached.

**How to approach each deliverable**

1. **Analyze Option A (single agent).** Its limits are the argument for Option B: one agent working sequentially becomes a throughput bottleneck at this volume, can't specialize, and fails as a single point.
2. **Design Option B (4–6 agents).** For each agent, give *one responsibility*, *the tools it needs* (CRM, billing API, KB search, logs), and *a model chosen by task complexity*. Mark which agents run in parallel.
3. **Diagrams.** Each `.mmd` diagram answers a different question:
   - `multi-agent.mmd` (**what** exists): agents and information flow.
   - `workflow.mmd` (**how a ticket moves**): decision points and parallel branches.
   - `sequence.mmd` (**when** things happen): use `par` blocks for parallel agents.
   - `sla-monitoring.mmd` (**what keeps the SLA**): the background agent and its escalation triggers.
4. **Failure-mode analysis.** For each critical component, list the failure, the impact, and the mitigation. Aim for *graceful degradation*, not a full stop.
5. **Recommendation.** Justify your choice with numbers: volume, SLA, scalability, specialization.

**The reference solution in one view**

```text
Ticket → Triage (Haiku) ──┬─→ Technical (Sonnet) ─┐
                           ├─→ Billing (Haiku) ────┼─→ Routing (Haiku) → auto-reply KB | human team | escalate
                           └─→ Knowledge Base (Haiku)┘
Escalation agent (Haiku) runs in the background, watching ticket age against the SLA.
```

*Why these model choices?* Only the Technical agent does deep analysis of logs, docs, and code, so only it gets Sonnet. Everything else is classification, lookup, or rules, so Haiku is enough. This is Lesson 2's smart routing applied *per agent*.

*Why run in parallel?* Running Technical, Billing, and KB at the same time cuts per-ticket processing from minutes to seconds. That speedup is what makes the 1-hour SLA achievable.

**Failure modes: learn the pattern behind each fix**

| Failure | Mitigation | The principle |
|---|---|---|
| Triage down | Round-robin to humans | Fall back to a dumb but safe default |
| CRM down (tier unknown) | Treat every ticket as enterprise and high priority | **Fail safe**: when uncertain, assume the highest-stakes case |
| KB search fails | Turn off auto-responses and route everything to humans | Disable the automated path and keep the human path |
| Escalation agent crashes | A **dead-man's switch** alerts when its check-ins stop | Monitor the monitor |

**Estimated performance (from the solution).** More than 50,000 tickets a day, 5–10 seconds per ticket, over 98% SLA compliance, and about 40% auto-resolved.

**Self-check.** Why is the Escalation agent a *background* agent rather than a step in the pipeline? *Because SLA risk grows with time, not with events. It has to watch ticket age continuously, even when nothing new happens to a ticket.*

---

## Answer Key

This lesson has no checkpoint questions.
