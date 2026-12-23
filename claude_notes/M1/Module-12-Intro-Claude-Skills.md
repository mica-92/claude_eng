# Module 12 — Introduction to Claude Skills

> **Course:** AI Engineering with Claude (Udacity) › Harness Engineering with Claude and Claude Code · Lesson 12 of 16  
> **Source:** learner's HTML export of the lesson pages. No personal data was present.

**At a glance:** 4 pages · 1 video transcript(s) · 3 checkpoint question(s) — **official** answers

## Contents

*Screen times aren't included in the export, so pages are listed in course order.*

1. [Introduction to Claude Skills](#1-introduction-to-claude-skills)
2. [Skills in Claude Agent SDK](#2-skills-in-claude-agent-sdk)
3. [Quiz](#3-quiz)
4. [Module Summary](#4-module-summary)
5. [Exercise & Reflection Review](#exercise--reflection-review)
6. [Answer Key](#answer-key)

---

## 1. Introduction to Claude Skills

Welcome to Introduction to Claude Skills. By the end of this module, you will be ready to teach an AI agent your team's specific ways of working, ensuring it performs tasks exactly to your standards.

### Key Terms

- **Skill**
- **Tool**

### Why Skills Are Important

Imagine explaining the same complex process to a new colleague over and over. It is inefficient and leads to inconsistent results. You face a similar challenge when working with AI agents. How can you make sure an AI not only has the right tools but also understands the *expert thinking* behind how to use them?

This is where skills come in. Think of a skill as a digital playbook for your agent. It’s a reusable package of your unique expertise, methodologies, and best practices. While a skill teaches the agent *how to think*, a tool is what the agent uses *to perform an action*.

For example, you can create a skill that teaches an agent:

-   How to analyze code quality according to your company's strict engineering standards.
-   The exact framework to follow when summarizing financial reports.
-   The specific tone and style to use when drafting customer support emails.

By creating a library of these skills, you transform your team’s hard-won knowledge from static documents into an active, intelligent resource that the agent can use on demand.

### What You Will Learn

This module introduces the foundational concepts behind skills. You will explore what skills are, how they provide an agent with expertise, and how they work alongside tools to get work done. You will also learn how to structure and write a basic skill so an agent knows precisely when and how to apply it.

Get ready to start building a smarter, more consistent AI assistant that truly understands how your organization operates.

## 2. Skills in Claude Agent SDK

When interacting with AI models, it is common to repeat the same instructions or context to ensure consistent and accurate results. This process can be inefficient and lead to variability in outputs. A more structured approach is needed to encode specific methodologies, standards, and expertise for an AI to use reliably.

**Skills** in the Claude Agent SDK provide a solution by allowing the creation of reusable modules of expertise. A skill is a structured text file that teaches an AI *how to think* about a particular task or apply a specific framework. By packaging instructions, metadata, and optional resources, skills create a standardized knowledge base that can be applied consistently across different tasks and users.

#### Key terms

- **Frontmatter**: The metadata section at the top of a skill file, written in YAML format, that includes fields like `name` and `description` to inform the agent what the skill is and when to use it.

- **Body**: The main content section of a skill file, written in Markdown, that contains the detailed instructions, rules, examples, and frameworks for the agent to follow.

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

Your company has its own way of doing things, coding standards, communication rules, you name it. You probably find yourself explaining these over and over to an AI, which wastes time and gives you inconsistent results. It's a frustrating loop. Claude skills, break that repetitive loop. They let you package your team's expertise into reusable modules.

It's a simple idea. Teach once and let Claude apply that knowledge everywhere for any task. What is this skill really? It's a structured text file that teaches Claude how to think about a task. Each skill packages instructions, metadata, and optional resources, which may include scripts and/or templates.

These components make up your methodologies, your standards, and your frameworks. Now, let's get one key idea straight. The difference between skills and tools, they sound similar, but they do completely different jobs in your agents architecture. Getting this right, it's very important. Skills provide expertise.

They teach Claude how to think. Tools, on the other hand, perform actions. They are what Claude uses to do things, like calling an API or running a script. Here's a simple way to picture it. Skills are the training that explains how a job should be done.

Think of it as the training manual. Tools are the hands that actually perform the job. You need both for a good agent. Let's look at a concrete example. A skill for code quality analysis would define your team's standards, like code must be dry.

In half over 90% test coverage, the tool will be a function like run_linter that gets the data. The skill uses that data to make a judgment. You might be thinking, why not just stuff all this into the system prompt. System prompts are good for setting a general personality, but they are always active like a constant background instruction for your agent. Skills are different.

They are modular, and the agent only activates them when they are relevant to your specific task, provided you have configured to do so. This makes your agent's knowledge base much more organized, scalable and easier for you to maintain. This conditional activation also helps performance. By loading only the relevant knowledge for a task, you keep your context window focused and manage your token usage more efficiently. It's a smarter, more economical approach.

How do you build one? Every skill lives in a simple markdown file at a specific path. That claude/skills/your skill-name/skill.md. That's inside your projects that Claude directory or the user's home/.claude directory. It has two parts.

The top, the front matter, tells the agent what the skill is and when to use it. The bottom, the body is where you teach the how and why behind your processes. Inside that front matter, the description field is the most important part. You may already know about tools and how they require a description field for the agent to understand when to use them. Skills work the same way.

This single sentence is what Claude reads to decide. If your skill matches the request, a clear description is the secret to reliable activation. A vague description means your skill never triggers. A specific description means precise activation. Compare these, helps with code versus analyze as Python code for PEP8 compliance.

Type heat coverage and cyclomatic complexity, then produces a severity ranked report. The first one, Claude has no idea when to use it. Now, the second one, Claude knows exactly when this skill is the right match. The body of the file is where you put the actual knowledge. Using standard markdown, you can use headers, tables, and lists to structure your frameworks.

This structure helps the model accurately understand and apply your rules. Consider your collection of skills as a reference library for your agent. The description is the title of each booked spine. Based on your request, the agent scans the titles to find the most relevant book to open. Let's look at a practical example, a communication style analyzer.

In this skill, you can teach the model by providing contrasting examples. You can show what passive language looks like and compare it to your company's preferred assertive language. The body of a skill is incredibly flexible. You can put rules, step by step samples, decision frameworks, checklist, whatever captures your expertise best. It's just markdown, so you're not locked into any rigid format.

The key is to write it the way you'd explain your process to a smart colleague who is new to the team. Here's another skill you could build, an email etiquette expert. This skill can hold your company's specific rules, providing actionable feedback. It won't just say an email is bad. It can't identify the issue, it's severity, and suggest a fix.

The real power of this design appears when agents combine multiple skills. For a request like analyze this email, the agent can autonomously select both the communication style and email adequate skills to give a complete answer. For your organization, skills are the path to standardization and skill. You define your best practices once in one place. Every agent can then use that same skill, giving you consistent quality across your entire company.

Because skills are just files, distribution is just file management. Private skills leave version controlled in your repo. Commit them, review them in PRs, and they travel with your code base. Public skills can be shared across teams or even with the product community. There's no special registry or package manager.

It's files all the way down. This also improves knowledge transfer. New team members can get up to speed faster by interacting with agents that already know your company's processes. It's like having an expert mentor available on demand. By creating a library of custom skills, you are building a digital brain for your organization.

You are encoding the hard won wisdom of your best people into a reusable scalable acid for everyone to use. This does more than make your AI helpful. It preserves and distributes your company's most valuable knowledge. You are turning institutional wisdom into an active part of your daily operations.

</details>

## 3. Quiz

### ✅ Checkpoint Q1 (choose one)

What is the key difference between Skills and Tools in the Claude agent architecture?

- **A.** Skills and Tools are interchangeable terms for the same concept
- **B.** Skills provide expertise and teach Claude how to think about a task, while Tools perform actions like calling an API or running a script.
- **C.** Tools are always active, while Skills must be manually triggered by the user each time

### ✅ Checkpoint Q2 (choose one)

Why is the description field in a Skill's frontmatter considered the most important part?

- **A.** It is displayed to the end user as a summary of the agent's capabilities
- **B.** It controls how many tokens the skill consumes in the context window
- **C.** It is what Claude reads to decide if the skill matches the current request, so a clear and specific description ensures reliable activation.

### ✅ Checkpoint Q3 (select all that apply)

Which of the following are advantages of using Skills instead of putting all instructions in the system prompt? (Select all that apply)

- **A.** Skills are modular and only activated when relevant.
- **B.** Skills run faster than system prompts because they are compiled before execution.
- **C.** Skills are easier to maintain and organize.
- **D.** Skills completely replace the need for system prompts in all agent configurations

## 4. Module Summary

Congratulations on completing this module. You can now create reusable modules of expertise, called **skills**, that teach an AI agent how to think and perform tasks according to your specific standards.

You have learned how to structure and encode your knowledge in a way that makes AI agents more reliable and consistent. By creating a skill file with *frontmatter* for metadata and a *body* for detailed instructions, you can build truly helpful assistants. With this understanding, you can translate an organizational best practice—like a code review checklist or a communication style guide—into a skill that any agent can use. This means you can ensure tasks are completed with the same level of quality and attention to detail every single time, turning institutional wisdom into an active, automated asset.

### Key Terms

- **Skill**: A structured text file that provides an AI agent with specific expertise, instructions, and frameworks on how to approach a task. It can also run scripts assigned to the skill wherever required.
- **Tool**: A function or API that an AI agent uses to perform an action, such as running a script, fetching data, or interacting with an external system.

---

## Exercise & Reflection Review

*Study notes written for this kit. They explain the exercises step by step, give the reasoning behind each design choice, list the pitfalls, and offer **derived** answers to the reflection prompts (the course gives no official answers for reflections).*

This lesson has no hands-on exercise. The video carries most of the content, so the key points from its transcript are summarized here.

### Skill vs. tool vs. system prompt

| | Skill | Tool | System prompt |
|---|---|---|---|
| Role | **Expertise**: teaches *how to think* ("the training manual") | **Action**: does things ("the hands") | General personality and behavior |
| When active | **Only when relevant** (matched by `description`) | When the model calls it | **Always** |
| Example | Code-quality standards: DRY, > 90% test coverage | `run_linter()` returns the data | "You are a helpful assistant…" |

The skill uses the tool's output to make a judgment. **You need both.**

### Anatomy of a skill

```text
.claude/skills/<skill-name>/SKILL.md      # project-level (or ~/.claude/skills/ for user-level)
---
name: python-quality
description: Analyzes Python code for PEP 8 compliance, type-hint coverage and cyclomatic
  complexity, then produces a severity-ranked report.        # ← the most important field
---
# Body: Markdown rules, step-by-step procedures, decision frameworks, checklists,
# contrasting examples (passive vs. assertive), templates. Optional scripts/resources.
```

**Why `description` matters most.** Claude reads it to decide whether the skill matches the request. Picture a library: the description is the title on the book's spine. "Helps with code" never triggers. A specific description triggers precisely.

### Advantages over putting everything in the system prompt

- **Modular and conditionally loaded.** This keeps the context focused and token use efficient.
- **Easier to maintain and organize.** Skills are version-controlled files reviewed in PRs.
- **Composable.** One request ("analyze this email") can pull in several skills (communication style plus email etiquette).
- **Shareable.** Distribution is just file management. There's no registry.
- ❌ Skills are *not* compiled or faster in themselves, and they do *not* replace system prompts (both are quiz distractors).

### Writing tip from the course

Write the body the way you'd explain your process to a **smart colleague who is new to the team**.

---

## Answer Key

**Status: OFFICIAL.** Taken from the `is_correct` flags in the course's quiz data. Letters match the option order shown above.

| # | Page | Type | Answer | Correct option text |
|---|---|---|---|---|
| Q1 | Quiz | Single | **B** | Skills provide expertise and teach Claude how to think about a task, while Tools perform actions like calling an API or running a script. |
| Q2 | Quiz | Single | **C** | It is what Claude reads to decide if the skill matches the current request, so a clear and specific description ensures reliable activation. |
| Q3 | Quiz | Multi-select | **A, C** | Skills are modular and only activated when relevant. / Skills are easier to maintain and organize. |

### Feedback for every option (official)

**Q1** — What is the key difference between Skills and Tools in the Claude agent architecture?
- ❌ **A.** Skills and Tools are interchangeable terms for the same concept — They sound similar but serve completely different purposes. One teaches the agent how to think, while the other gives the agent the ability to take action.
- ✅ **B.** Skills provide expertise and teach Claude how to think about a task, while Tools perform actions like calling an API or running a script.
- ❌ **C.** Tools are always active, while Skills must be manually triggered by the user each time — Skills are not manually triggered. The agent activates them automatically when they are relevant to the task. The distinction between Skills and Tools is about expertise versus action, not about how they are activated.

**Q2** — Why is the description field in a Skill's frontmatter considered the most important part?
- ❌ **A.** It is displayed to the end user as a summary of the agent's capabilities — The description is not written for end users. Its audience is Claude itself, and it plays a critical role in determining whether the skill gets activated at all.
- ❌ **B.** It controls how many tokens the skill consumes in the context window — Token usage is influenced by the skill's body content, not the description. The description serves a much more fundamental purpose in the skill activation process.
- ✅ **C.** It is what Claude reads to decide if the skill matches the current request, so a clear and specific description ensures reliable activation. — That's right! The description works just like a tool description. Claude scans it to determine relevance. A vague description like "Helps with code" will rarely trigger, while a specific one that details exactly what the skill analyzes and produces will activate precisely when needed.

**Q3** — Which of the following are advantages of using Skills instead of putting all instructions in the system prompt? (Select all that apply)
- ✅ **A.** Skills are modular and only activated when relevant. — You are right! This keeps the context window focused and manages token usage efficiently.
- ❌ **B.** Skills run faster than system prompts because they are compiled before execution. — Skills are not compiled. They are Markdown files that get loaded into context when relevant. Their performance advantage comes from selective activation, not from any compilation step.
- ✅ **C.** Skills are easier to maintain and organize. — You are right! This help you scale skills across your organization since they are separate, version-controlled files
- ❌ **D.** Skills completely replace the need for system prompts in all agent configurations — System prompts still serve a purpose for setting general personality and behavior. Skills complement system prompts by handling modular, task-specific expertise that does not need to be active all the time.
