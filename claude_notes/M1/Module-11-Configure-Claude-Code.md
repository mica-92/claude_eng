# Module 11 — Configure Claude Code

> **Course:** AI Engineering with Claude (Udacity) › Harness Engineering with Claude and Claude Code · Lesson 11 of 16  
> **Source:** learner's HTML export of the lesson pages. No personal data was present.

**At a glance:** 5 pages · 2 video transcript(s) · 2 exercise(s) · no checkpoint questions

## Contents

*Screen times aren't included in the export, so pages are listed in course order.*

1. [Introduction to Configure Claude Code](#1-introduction-to-configure-claude-code)
2. [Demo: Configuring Claude Code for Multi-Agent Systems](#2-demo-configuring-claude-code-for-multi-agent-systems)
3. [Exercise: Claude Code Configuration for Support Ticket System](#3-exercise-claude-code-configuration-for-support-ticket-system)
4. [Exercise Solution: Claude Code Configuration for Support Ticket System](#4-exercise-solution-claude-code-configuration-for-support-ticket-system)
5. [Module Summary](#5-module-summary)
6. [Exercise & Reflection Review](#exercise--reflection-review)
7. [Answer Key](#answer-key)

---

## 1. Introduction to Configure Claude Code

Welcome to an introduction to configuring Claude Code. In this module, you will move from simply talking to an AI to building and directing a team of intelligent agents.

#### Go beyond the prompt

You have likely become skilled at writing prompts to get an AI to perform a task. But what happens when the task becomes complex, with many steps and different kinds of expertise required? A single, massive prompt can become fragile and unpredictable.

This is where *configuration* comes in. Instead of giving one AI a giant list of instructions, you will learn to build a system of specialized assistants that work together. Think of yourself as the *director of an AI team*. Your job is to define the project, assign roles, and teach your team the specific knowledge they need to succeed.

#### From design to a working system

Imagine building an automated system for researching companies. You could create:

*   An AI assistant that is an expert at searching the web for news and product information.
*   Another assistant that specializes in finding information about a company's leadership team.
*   A "playbook" that teaches the main AI a step-by-step process for combining that research into a final, structured report.

This **modular approach** is powerful. It allows you to build complex, reliable, and efficient AI applications that can tackle real-world challenges, from routing thousands of customer support tickets to analyzing complex financial data.

#### What you will learn

In this module, you will discover how to bring these multi-agent systems to life. You will learn how to:

*   Provide Claude with high-level instructions for an entire project.
*   Define specialized AI agents, each with a focused mission and a limited set of tools.
*   Teach Claude reusable skills and domain-specific knowledge.

By the end, you will be able to configure a complete, working AI system from a set of simple text files, turning your architectural designs into reality.

### Key Terms

- **Configuration**
- **Specialized AI agents**
- **Reusable skills**

## 2. Demo: Configuring Claude Code for Multi-Agent Systems

This demonstration translates the multi-agent architecture for a company research system into a working Claude Code configuration. It covers the practical implementation of agentic design patterns using configuration files.

The goal is to implement the company research system by:
*   Setting up a project-level configuration.
*   Creating specialized subagents with focused responsibilities.
*   Defining skills to teach domain-specific knowledge.
*   Configuring tool access and permissions for security.

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

In this lesson, we will focus on configuring Claude code. I have a demo to show you how to translate the multi agent architecture that we saw in Lesson 3, the company research system into a working Claude code configuration. You'll learn the practical implementation of agentic design patterns using Claude code. We will also learn a lot more about Claude code, how it works, the different aspects of it, and the different tools it provides for you. In this lesson, we will spend most of our time in the terminal.

As you can see, I navigate it to a Lesson 4, that I will navigate to the demo. Now, the first step to run Claude code on your machine after installing it is to type in Claude wherever you wanted to run. Now this is the Welcome screen. It says welcome back, some information about what model you're using, what subscription type, if any or if you're using API usage, it tells you that you're using API usage. Then it tells you some tips and tricks here to get started.

If you had any recent activity, it shows up here. Now, the first thing I want to tell you about is how to choose the right model. We've seen how to select the appropriate model from Haiku, Sonnet, and Opus based on the task. It's no different when working with Claude code. In order to change the model, you do slash model.

Slash model would sit the AI model for Claude code. If I hit Enter, I can see that the default and the recommended one is Sonnet 4.5 tells you about the price. That's $3 per million per million token in, and $15 per million tokens out. We have Opus and then we have Haiku. I'll keep it the default as Sonnet 4.5.

Now we can ask Claude anything we want ideally about this code base. Plain this repository. Then you can Control C to interrupt or you can Control O to get into the thinking process of Claude, and this is toggle. Now here, it asks you if it wants to read a certain file, tells you what file it wants to read, invoking the Read tool. Do you want to proceed?

You can allow this or allow it for all read operations during the session or not allow it. I'll go ahead and allow it now. Then it would read what this repository is about. It would read claude.md, which I will tell you about later. Then it will come up with an answer to my question.

I can always allow just to speed up the process. We'll read all the files it needs. This is the power of Claude code, being an agentic development environment or being an agentic coding assistant, it can use tools however it pleases. Here you can see it's using the Bash tool, it's using the Read tool, and if it needs to make a web search or web fetch tools, so it can use tools intelligently and autonomously. Here it came up with a description of what this repo is.

To close Claude code, you do slash quid. To rename the session to get back to it later, you just do slash rename, and then you give it a name. I won't rename this for now. I'll just quiet. Now, I'll clear this so we can start from scratch.

Let me do Claude again. Now let's get into some more powerful features. We can create subagents for Claude. Right now, we have a single agent, our main agent, that we talk to. It uses the tools, and then it comes back with a response.

But what if we want specialized subagents, like, for example, the ones we saw in Lesson 3? We can do slash agents. Here you can see all the agents that come pre-configured with Claude. There are some built-in agents here. There's a dash, there's a general purpose, the status Line help, and explore agent, a plan agent, a Claude code guide agent, so it is aware about its own documentation.

That's one of the powerful things about it. Here it tells you which model each of these subagents use. There are also some subagents that are defined in this project. How to define subagents within this project, they should be configured inside a dot Claude folder slash agents. In dot Claude, in the current working directory, there is a agents subfolder.

That's where your custom agents live. Let's create a new agent. At the top here, you can select Create new agent, and it tells you whether you want to create this sub agent for this project only, something that's specific to what you're doing here or if you want to create it for user directory. I'll choose for this project. Then you have two options here.

You can generate it with Claude. You can just prompt your way through generating an agent or you can configure it manually. I'll choose generating with Claude. Here, I can give a description. Think of it like vibe coding subagents.

I can give it a description of what I want. Just to show you, I want to do a weather checker subagent. We generate the agent just from the description I just give it. This is just for the sake of example. I have some agents to show you that are more focused.

Now, while that is working, if I expand the dot Claude folder here, I can see a few things. One of them is the agents folder. Now that agents folder has two subagents that are already defined. Now, I'm adding my weather checker. Here, it tells you whether you want to give it access to all the tools or you just want read only tools or you want to edit the tools or you can give it some MCP tools, and so on so forth, and you can show some advanced options or you can hide those.

Once you choose the tools you want to give it, you can hit Continue. Then you can choose the model, that's Sonnet, Opus, Haiku or inherit from pen. This is a simple weather agent, I'll go with Haiku. Then you can choose a color so that when that agent or that sub agent is used in the terminal, you know exactly what it is. I'll go for orange.

Here, you can see what Claude is trying to generate. Give it a name, the location is just for this project, all the tools, the model or description, use this agent when the user requests current weather conditions. There is an example here for few shuttle learning. This is the system prompt, and that agent has access to all tools so Claude warrant 2. Press S or Enter to save, E to save and edit.

I'll click "Enter" to save. Now, as you can see, I have my weather checker agent showing up here. Then let's go back to our folder here. Here we can see that we have our weather checker that's just been added with a description, the sub examples, the model, the color, and what this sub agent specializes in. Now, those are subagents.

You can define them as markdown files inside the slash agent subfolder of your dot Claude folder. There are a few other things we see here. One of the most notable ones is Claude.md. Now, this is your project memory. This is what you want all the things or all the instructions you want Claude to keep in mind while working in this directory.

Now here, this is scope to the project, which means this is scope to my Lesson 4 demo, and you can also have one that's scoped to your actual user folder. Here, you can start a Claude.md file by typing slash init, that initializes a new Claude.md file with code-based documentation.

</details>

Access the workspace from the Cloud Resources tab and navigate to the `lesson-04-claude-code-config/demo` folder to find the demo code. If you want to run the code locally, you can also find it on GitHub [here](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-04-claude-code-config/demo).

### Mapping Design to Implementation

|   Design Element   |   Implementation File   |
| --- | --- |
|   System architecture   |   `.claude/CLAUDE.md`   |
|   Web researcher agent   |   `.claude/agents/web-researcher.md`   |
|   People finder agent   |   `.claude/agents/people-finder.md`   |
|   Analysis methodology   |   `.claude/skills/company-analysis/SKILL.md`   |

### Project Structure

All configuration for Claude Code lives within a hidden directory named `.claude` at the root of your project.

The directory is organized as follows:

```javascript
demo/
├── .claude/
│   ├── CLAUDE.md
│   ├── agents/
│   │   ├── web-researcher.md
│   │   └── people-finder.md
│   └── skills/
│       └── company-analysis/
│           └── SKILL.md
└── README.md
```

### Configuration File Breakdown

Examine the role of each file in the `.claude` directory. These files work together to define the behavior of your multi-agent system.

#### The main configuration file: `CLAUDE.md`

The **`CLAUDE.md`** file is the main entry point for configuring Claude Code at the project level. It provides the initial context Claude needs to understand your project.

-   **Purpose**: Defines the project's description, available tools, system architecture, and usage examples.
-   **YAML Frontmatter**: The top of the file uses *YAML frontmatter* to set metadata. The `description` tells Claude what the project is about, and `tools` lists the tools available to the main agent.
-   **Markdown Body**: The rest of the file uses markdown to provide high-level instructions, outline the system's architecture (including the subagents and skills), and give examples of how to interact with the system.

The example below shows the YAML frontmatter and the beginning of the markdown body.

```yaml
---
description: "Company research system using multi-agent architecture"
tools:
    - bash
    - read
    - grep
    - glob
---

# Company Research Assistant

This file configures Claude Code for an AI-powered company research system...
```

#### Specialized subagents

**Subagents** are specialized AI assistants designed to perform specific, focused tasks. They operate with their own context and a restricted set of tools. You define them in the `.claude/agents/` directory.

##### The `web-researcher.md` subagent

-   **Purpose**: A specialist agent for web research tasks, such as gathering company information, product details, and technology stacks.
-   **Configuration**: The YAML frontmatter defines its `name`, a `description` that tells Claude when to delegate to it, a limited set of `tools` (WebFetch, WebSearch, Read, Grep, Glob), and a cost-effective `model` (Haiku).
-   **Instructions**: The body of the file provides a detailed mission, a step-by-step research process, a required output format, and clear guidelines.

##### The `people-finder.md` subagent

-   **Purpose**: A specialist for finding information about a company's leadership team, founders, and organizational structure.
-   **Configuration**: Like the web researcher, it has a specific `name`, `description`, a restricted set of `tools`, and uses the `haiku` model for speed and efficiency.
-   **Instructions**: The markdown body outlines its specific research process for finding people, the format for its output, and guidelines on what to include and what to avoid.

#### Domain knowledge with skills

**Skills** teach Claude a reusable methodology or domain-specific knowledge. Claude automatically applies a skill when a user's request matches the skill's description. You define skills in the `.claude/skills/` directory.

##### The `company-analysis/SKILL.md` skill

-   **Purpose**: Teaches Claude a standardized, multi-phase process for conducting company research and generating a comprehensive report.
-   **Activation**: The `description` in the YAML frontmatter ("Analyze companies and generate comprehensive research reports...") acts as a trigger.
-   **Methodology**: The file details a three-phase research process, provides a standard report template, suggests effective search patterns, and includes a quality checklist.
-   **Delegation**: Importantly, the skill instructs Claude when and how to delegate tasks to the `web-researcher` and `people-finder` subagents.

### The Execution Flow

When you ask Claude to perform a task in this configured project, a specific sequence of events occurs.

1.  **Skill activation**: Your request to "Research Anthropic" matches the description in the `company-analysis` skill, so Claude loads and follows its instructions.
2.  **Planning**: Claude uses the methodology outlined in the skill to create a plan. It sees that it needs to gather company data and leadership information.
3.  **Delegation**: Following the skill's instructions, Claude delegates work to the specialized subagents.

    -   It invokes the **`web-researcher`** subagent to gather general company information, product details, and the tech stack.
    -   It invokes the **`people-finder`** subagent to find the founders and executive team.

4.  **Synthesis**: Once the subagents return their structured findings, the main Claude agent synthesizes the information. It uses the standard report format provided by the `company-analysis` skill.
5.  **Delivery**: Claude delivers the final, comprehensive report to you, combining the work of both subagents into a single, structured document.

### Summary

This demonstration shows how to structure a multi-agent system using Claude Code's declarative configuration files. The `.claude` directory acts as the control center, defining the overall system behavior, specialized subagents, and reusable skills. This approach allows you to translate a high-level architectural design into an executable agentic workflow.

#### Takeaways

-   The **`CLAUDE.md`** file is the central configuration for your AI-assisted project.
-   **Subagents** are suited for handling specialized, repeatable tasks, improving efficiency and focus.
-   **Skills** provide Claude with domain-specific methodologies and procedural knowledge.
-   A clear separation of concerns between the main agent, subagents, and skills creates a powerful and maintainable multi-agent system.
-   Architectural designs directly translate into configuration files, bridging the gap between planning and implementation.

## 3. Exercise: Claude Code Configuration for Support Ticket System

This exercise challenges you to apply your knowledge of Claude Code configuration to a practical scenario. You will build an intelligent assistant capable of analyzing, classifying, and routing support tickets.

### Exercise Overview

Your task is to configure Claude Code for the support ticket routing system introduced in a previous lesson. You will start with a set of template files and fill them in to create a complete configuration. This involves defining the main project instructions, creating a specialized subagent for analysis, and building a skill to teach Claude about ticket classification.

### Your Goal

By the end of this exercise, you will have a working Claude Code configuration that can analyze sample support tickets. When given a ticket, Claude will correctly identify its urgency and category, and recommend which team should handle it.

### Requirements

To complete this exercise, you will need:

-   Node.js and npm installed.
-   An Anthropic API key configured as an environment variable.
-   The starter files provided for this exercise.

### Project Files

Access the workspace from the Cloud Resources tab and navigate to the `lesson-04-claude-code-config/exercise/starter` folder to find your starter code. If you want to run the code locally, you can also find it on GitHub [here](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-04-claude-code-config/exercise/starter).

Navigate to the `exercise/starter/` directory. Inside, you will find the following structure:

-   `.claude/`: The directory where you will create your configuration.
    -   **`CLAUDE.md`**: The main configuration file for the project. You will complete this file.
    -   `agents/`: A folder for subagents.
        -   **`ticket-analyzer.md`**: The configuration for a specialized agent that analyzes tickets. You will complete this file.
    -   `skills/`: A folder for skills.
        -   `ticket-classification/`: A directory for a specific skill.
            -   **`SKILL.md`**: A file that teaches Claude how to classify tickets. You will complete this file.
-   `sample-tickets/`: Contains `.txt` files with example support tickets for testing.
-   `README.md`: Contains detailed instructions and reference material for the exercise.

---

### Instructions

Follow the steps below to build and test your support ticket system configuration. Open the `TODO` files in the `.claude/` directory and complete them according to the instructions.

#### Step 1: configure the main `CLAUDE.md` file

The **`CLAUDE.md`** file is the central hub for your project. It defines the project's purpose, available tools, and overall architecture.

-   Open `.claude/CLAUDE.md`.
-   Complete the YAML frontmatter to describe the project and list the allowed tools (`bash`, `read`, `grep`, `glob`).
-   Write a project overview, document the architecture (subagents and skills), and provide example commands for users.
-   Define the Service Level Agreement (SLA) requirements for different customer tiers.

#### Step 2: create the ticket analyzer subagent

A *subagent* is a specialist AI that performs a specific task. Your `ticket-analyzer` subagent will be responsible for the detailed analysis of individual tickets.

-   Open `.claude/agents/ticket-analyzer.md`.
-   Complete the YAML frontmatter, giving the agent a name, a clear description of when to use it, a restricted set of tools, and a recommended model (`claude-3-haiku-20240307` is good for speed).
-   Define the step-by-step process the agent should follow to analyze a ticket.
-   Specify the desired output format, which should be structured JSON.

#### Step 3: define the ticket classification skill

A *skill* teaches Claude specific domain knowledge. This skill will teach Claude the rules for classifying support tickets based on their content.

-   Open `.claude/skills/ticket-classification/SKILL.md`.
-   Complete the YAML frontmatter with a name and a description that helps Claude know when to use this skill.
-   Create a classification matrix in a table to define urgency levels and their criteria.
-   List keywords that indicate different levels of urgency.
-   Provide at least three distinct examples of tickets and their correct classification to give Claude a clear model to follow.

#### Step 4: test your configuration

After completing the configuration files, test your system using the provided sample tickets. Run the following commands from the `exercise/starter/` directory:

```bash
# Analyze a high-urgency technical ticket
claude "Analyze the ticket in sample-tickets/technical.txt"

# Analyze a medium-urgency billing ticket
claude "Analyze the ticket in sample-tickets/billing.txt"

# Analyze a low-urgency general ticket
claude "Analyze the ticket in sample-tickets/general.txt"
```

When you run these commands, Claude should use your subagent and skill to produce a JSON output that correctly classifies each ticket's urgency, category, and recommended routing destination.

### Success Criteria

Your configuration is successful if it meets the following criteria:

-   **`CLAUDE.md` is complete**: It has valid YAML, a project overview, architecture notes, usage examples, and SLA requirements.
-   **Subagent is functional**: The `ticket-analyzer.md` file has complete YAML, a clear purpose, appropriate tools, a specified model, and defines a structured JSON output.
-   **Skill is well-defined**: The `SKILL.md` file includes a classification matrix, keywords for urgency, category rules, and at least three examples.
-   **Testing is successful**:
    -   `technical.txt` is classified as **HIGH** urgency.
    -   `billing.txt` is classified as **MEDIUM** urgency.
    -   `general.txt` is classified as **LOW** urgency.
    -   All tickets receive the correct category and an appropriate routing recommendation.

## 4. Exercise Solution: Claude Code Configuration for Support Ticket System

This exercise solution provides a complete Claude Code configuration for an intelligent support ticket system. This solution demonstrates how to translate an architectural design into a functional set of configuration files, including agents, skills, and security settings.

### Solution Overview

This solution implements the support ticket system using a clear, modular file structure. It is designed to be efficient, secure, and easily extendable.

#### Configuration structure

The solution is organized into distinct directories for agents and skills, promoting separation of concerns.

```javascript
.claude/
├── CLAUDE.md               # Main project configuration
├── settings.json           # Security and permission settings
├── agents/
│   ├── ticket-analyzer.md  # Subagent for fast ticket triage
│   └── kb-searcher.md      # (Bonus) Subagent for knowledge base search
└── skills/
    ├── ticket-classification/
    │   └── SKILL.md        # Skill for classifying tickets
    └── sla-calculation/
        ├── SKILL.md        # (Bonus) Skill for calculating SLA
        └── examples.md     # (Bonus) Examples for the SLA skill
```

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

In the exercise for this lesson, you were asked to configure Claude's code for the intelligent support ticket routing system from Lesson 3. We wanted to create a couple of agents, some skills, a comprehensive project memory so that Claude can easily classify and analyze our tickets that you are given in the sample tickets folder. Let's walk through the solution for this exercise. Now, here, if I expand my solution folder. I have my sample tickets.

The first one is a billing, the second one is a general ticket, then there is a technical ticket. What you are asked to do is to complete the.claude folder. Let's see what we have. We have two subagents. The first one is a knowledge-based researcher.

Search is the knowledge base for existing solutions to customer issues. Use when analyzing tickets that may have existing solutions, or when the user asks to check the KV for similar issues. Let's test this agent. Now, I am in my Lesson 4, exercise solution folder. I'm going to run Claude.

Just to check what sub agents do I have. I do /agents, and here you can see, I have my ticket analyzer and I have my knowledge base searcher. If I go back from that, let me do /skills to check what skills I have. I have my SLA calculation and my ticket classification skill. If I go back from that as well, let me try to analyze one of the tickets in the sample tickets folder.

Analyze the billing ticket. Now here, the expectation is that it should invoke the appropriate subagent and the appropriate skill or vote to analyze the ticket. Now, here it's reading the ticket, the billing ticket. That is asking me to invoke the skill ticket classification, which is one of the skills we have in the skills folder. That is it right there.

I will allow that for now. Now it's slowed the scale. Based on the ticket methodology, let me analyze the bill and ticket, and now it's calling the ticket-analyzer subagent to analyze the bill and ticket structure. My subagent that's being called is the ticket-analyzer here. Now it's check in the knowledge base, so I expect it to invoke my knowledge base.

This is it here. Searching for billing solutions. The idea here is that by giving Claude specialized subagents and specialized skills on how to perform certain tasks, it becomes so much more efficient at performing those tasks. Instead of it relying on its either training data or some generic web search, you can embed your actual company knowledge inside skills and execution inside subagents, and it would perform so much better than just relying on generic tools. Here, it's using my SLA calculation.

I'm going to allow that. As we can see, it also doesn't stop until it's finished. It determined that it needed to analyze the ticket, it did, then to search the knowledge base, then now to calculate the SLA. It will keep loading the skills, the subagents, and the tools that it needs until it's done. Claude code is done.

Here we can see the risk assessment, we can see the actions required. We can see the classification reasoning, the SLA status. All of this is done for my billing ticket from a single prompt, simply because I have all of these specialized agents in these specialized skills and comprehensive project instructions in claude.md that allowed Claude code to be super efficient and analyzing this in line with my company practices. You could also protip. You could also, if you quit here, instead of typing in Claude to go inside Claude.

We can also do just Claude, and then we give it what we want. Analyze the technical ticket in the sample folder. You don't have to go inside the actual Claude terminal; you just type in Claude and give it a prompt. Here we'll do a similar thing. We just open Claude by itself, and then perform all of what we just saw without you entering Claude first.

</details>

## 5. Module Summary

You have successfully translated a **multi-agent system** design into a working, configured application. By structuring agents, skills, and project-level instructions within a `.claude` directory, you brought an intelligent system to life from the ground up. This practical, hands-on work demonstrates an ability to apply agentic design patterns to solve real-world problems.

You configured a complete system that can analyze, classify, and delegate tasks with precision and consistency.

#### How the system works

The multi-agent system is defined by a set of configuration files that work together to control its behavior.

##### The project configuration

All configuration lives within the `.claude` directory. The main entry point is the **`CLAUDE.md`** file, which sets the project's overall context.

-   It uses **YAML frontmatter** to define top-level metadata like a `description` and a list of available `tools`.
-   It uses markdown to provide high-level instructions about the system's architecture and how the different components, such as subagents and skills, work together.

##### Specialized subagents

You created **subagents**, which are specialized AI assistants designed for specific, focused tasks. Each subagent is defined in its own file within the `.claude/agents/` directory and has its own:

-   Clear mission or purpose
-   Restricted set of tools
-   Specific instructions and output formats

##### Domain knowledge with skills

You also implemented **skills**, which teach the system a reusable methodology or domain-specific process. Defined in the `.claude/skills/` directory, a skill provides a standard process for complex tasks, like conducting company analysis. A skill is triggered when a request matches its description, and it often includes instructions on when and how to delegate work to the appropriate subagents.

### Key Terms

- **Configuration**: The process of building a system of specialized AI assistants that work together to accomplish complex tasks.
- **Specialized AI agents**: Individual AI assistants designed with focused missions and limited tools to perform specific tasks within a larger system.
- **Reusable skills**: Domain-specific knowledge or methodologies taught to Claude that can be applied automatically when relevant.

### What You Can Do Now

You are now equipped to build sophisticated AI assistants that can manage complex tasks by delegating work to specialized subagents. Consider applying this new capability to a personal or professional workflow. For example, you could create a personal research assistant that uses one subagent to find articles and another to summarize them.

The modular approach you now understand—separating orchestration, specialized tasks, and domain knowledge—is a powerful method for building scalable and maintainable AI systems. A strong foundation has been established for tackling even more ambitious projects.

---

## Exercise & Reflection Review

*Study notes written for this kit. They explain the exercises step by step, give the reasoning behind each design choice, list the pitfalls, and offer **derived** answers to the reflection prompts (the course gives no official answers for reflections).*

### Demo recap: company research system

**Design → file mapping (memorize the shape)**

```text
.claude/
├── CLAUDE.md                         # project context: frontmatter (description, tools) + architecture + usage
├── agents/
│   ├── web-researcher.md             # subagent: WebFetch, WebSearch, Read, Grep, Glob · model haiku
│   └── people-finder.md              # subagent: leadership/org research · model haiku
└── skills/
    └── company-analysis/SKILL.md     # methodology: 3 phases, report template, delegation rules
```

**Execution flow:** the request "Research Anthropic" → **matches the skill's `description`** → the skill's methodology produces a plan → the plan **delegates** to `web-researcher` and `people-finder` → the main agent **synthesizes** using the skill's report template → the report is delivered.

*Key insight:* the **skill decides when to delegate** to subagents. CLAUDE.md describes the system, subagents do focused work in their own context with restricted tools, and skills carry the *how*.

---

### Exercise: Claude Code Configuration for Support Ticket System

**Goal.** Fill in three template files so that `claude "Analyze the ticket in sample-tickets/<x>.txt"` returns **structured JSON** with urgency, category, and routing.

**File by file: what to write and why**

| File | Required content | Why it's there |
|---|---|---|
| `.claude/CLAUDE.md` | YAML frontmatter (`description`, `tools: [bash, read, grep, glob]`), project overview, architecture (names the subagent and skill), example commands, **SLA requirements per customer tier** | Session-wide context. Every request inherits it, so the SLA rules live here |
| `.claude/agents/ticket-analyzer.md` | Frontmatter: `name`, a **description that says when to delegate**, **restricted `tools`**, `model` (a fast Haiku); body: step-by-step analysis process plus a **JSON output schema** | A focused specialist. Its `description` is the routing signal for delegation, and the JSON schema makes the output machine-usable |
| `.claude/skills/ticket-classification/SKILL.md` | Frontmatter: `name`, a trigger `description`; body: **urgency matrix table**, **urgency keywords**, category rules, **≥ 3 worked examples** | Domain rules. Examples are few-shot anchors that make classification consistent |

**Expected results**

| Sample | Urgency |
|---|---|
| `technical.txt` | **HIGH** |
| `billing.txt` | **MEDIUM** |
| `general.txt` | **LOW** |

**What the reference solution adds**

- `settings.json` for **permission and security** settings.
- A bonus `kb-searcher` subagent: "use when analyzing tickets that may have existing solutions…"
- A bonus `sla-calculation` skill with a separate `examples.md`. *That's progressive disclosure: supporting files the skill can pull in when needed.*

**What the solution video shows** (the text page is thin, so this comes from the transcript)

- `/agents` lists the subagents and `/skills` lists the skills. Use them to confirm Claude can see your configuration.
- One prompt, "Analyze the billing ticket", triggers the chain *ticket-classification skill → ticket-analyzer subagent → kb-searcher → sla-calculation skill*, with permission prompts along the way. Claude keeps loading what it needs until the task is done.
- You can skip the interactive session and pass the prompt directly: `claude "Analyze the technical ticket…"`.

**Common problems**

- *The subagent is never used.* Its `description` is too vague to match. Write it as "Use when…".
- *The skill never activates.* Same cause: the `description` doesn't match how users phrase requests.
- *Output isn't JSON.* The subagent body lacks an explicit schema or example.

> ⚠️ *Time-sensitive:* the exercise suggests `claude-3-haiku-20240307`. Model IDs change, so use a current Haiku ID (the course's Vocareum list includes `claude-haiku-4-5-20251001`).

---

## Answer Key

This lesson has no checkpoint questions.
