# Module 13 — Create Claude Skills

> **Course:** AI Engineering with Claude (Udacity) › Harness Engineering with Claude and Claude Code · Lesson 13 of 16  
> **Source:** learner's HTML export of the lesson pages. No personal data was present.

**At a glance:** 5 pages · 2 video transcript(s) · 2 exercise(s) · no checkpoint questions

## Contents

*Screen times aren't included in the export, so pages are listed in course order.*

1. [Introduction to Creating Claude Skills](#1-introduction-to-creating-claude-skills)
2. [Demo: Claude Skills - Multi-Skill Email Analysis](#2-demo-claude-skills---multi-skill-email-analysis)
3. [Exercise: Claude Skills - JavaScript Code Reviewer](#3-exercise-claude-skills---javascript-code-reviewer)
4. [Exercise Solution: Claude Skills - JavaScript Code Reviewer](#4-exercise-solution-claude-skills---javascript-code-reviewer)
5. [Module Summary](#5-module-summary)
6. [Exercise & Reflection Review](#exercise--reflection-review)
7. [Answer Key](#answer-key)

---

## 1. Introduction to Creating Claude Skills

Building agents that can follow instructions and use tools is a powerful capability. Now, it is time to give those agents *specialized expertise* that can be reused, shared, and combined.

### The Power of Reusable Expertise

Imagine building a team of human experts. It would not be necessary to re-explain their entire job every time they were given a new assignment. A senior developer already knows the principles of a good code review, and a communications coach knows how to analyze professional tone. They can simply be pointed at a task, and they apply their established skills.

This is the core idea behind **Claude Skills**. They allow a specific set of instructions and knowledge to be packaged into a reusable component. Instead of creating massive, complex prompts, a library of skills can be built that Claude can discover and apply intelligently to solve problems.

### Key Terms

- **Skill**
- **Agent**
- **settingSources**
- **Zod**
- **Structured Output**
- **Skill Tool**

### What to Expect in This Module

This module shows how to transform agents from general assistants into a team of specialists.

*   **See it in action**: A demonstration shows an agent that analyzes an email by discovering and combining two distinct skills: one for professional etiquette and another for communication style.
*   **Build your own**: A hands-on exercise guides the process of building a practical tool from scratch: an expert JavaScript code reviewer powered by a custom skill.

By the end of this module, the ability to build more sophisticated and organized agents will be clear. The knowledge will be in place to create custom skills to give Claude unique capabilities for any task imaginable.

## 2. Demo: Claude Skills - Multi-Skill Email Analysis

This demonstration shows how to build an agent that uses two separate Claude Skills to perform a comprehensive analysis of an email. This showcases how Claude can autonomously discover, select, and combine multiple skills to complete a complex task.

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

Welcome back. Structured outputs that we saw in Lesson 7 guarantee the shape of Claude's response. But what about the quality of that response? How do you ensure Claude applies specific domain knowledge, say your company's style guide or your team's code standards or your industry's regulations if you're in one of the highly regulated industries? That's what skills are for.

Skills in Claude Agent SDK, or in Claude in general, are reusable knowledge modules stored in.claude/skills. As we see here in my Lesson 8 folder in the demo, we can see a.claude folder. In here, we have two skills. There's a skills folder with two skills here. First is communication style, and the second is email etiquette.

That's all you need to define skills. A folder with the name of the skill, and then SKILL.md. What does this SKILL.md contain? Let's explore one of them. The first thing we notice is it has a name and description.

This is the YAML front matter stuff that are very important for Claude to understand what that skill is and what it does, and when to invoke it or when to actually read the whole file. Because first, Claude doesn't read the entire thing. This whole file isn't loaded into Claude's context. The only thing that's loaded at first is this front matter. So the name and the description, then Claude autonomously decides whether a task requires the sort of skill, and then and only then, it goes and reads the entire file.

That's pretty powerful context engineering stuff, context preservation. The second skill we have is email etiquette. Again, the name and the description, professional email communication expert providing guidance and tones, structure, clarity, and etiquette for business emails. These are two things that are specific to our company, let's say, that we're going to use to review some emails. The purpose of the simul or the scenario of the simul is to review some sample emails, according to the skills and the standards that we have in our company.

I have a list of emails here, some are too casual, some are appropriate, some are too formal, and so on and so forth. We're going to use some of them to demonstrate the skills in action in Claude Agent SDK. Let me go to my index files. I have a test skill discovery just to see when does Claude actually load the skill and what it actually loads. I have a very bare bones agent that nothing different from what we saw earlier, except now we have two things in our options that I want you to pay attention to.

The first is sitting sources. You must specify this in order for Claude to understand where to look for the skills. Here we specify project and user. What does that mean? Project means look in the working directory or wherever the current working directory of this project is.

You must find a.claude or you should find a.claude/skills, and that's where you look for skills. If that doesn't exist, then look at the user level. At the user level, there is a.claude in your user directory. Look at that and see if you get the skills from there. First, we'll look at the project, the current folder, and then it will look at the user folder.

Then we specify our model. Then the second most important thing for skills is that allowedTools must have the skill tool. This is the tool that allows Claude to actually read and apply the skill files. Here I have a very simple prompt. What skills do you have available?

This just to test Claude's awareness of skills. Does it actually know that they exist? Then let's run this. To run this is npm run start. Here we can see in Claude's response, I have two skills available.

What you see here is very similar, if not identical, to the front matter we have. That's the name of the skill, and that is the description of the skill, name of the skill, the description of the skill. As you can see, Claude is already aware of the skills it has. Now, let me clear this out and collapse this. I want to actually run you through a real example.

Here, I'm going to comment this out and then uncomment my review casual email. In a review casual email, we're going to review one of the casual emails we have here. Here is our email reviewer. Let me walk you to the agent there. The first is our prompt.

You are an email and communication analyst. Use the available skills to analyze this email, and then we provide one of the emails in the samples, and then we ask it to apply the skills criteria to assess all of these things. Then we return an analysis with all of these things, including a revised email, strengths, issues, a score communication style, and overall tone. Now let's discuss our agent. Review email has a Claude Agent SD agent.

As you can see from the query here, we're listening for messages. We're passing it the prompt we just saw. Then, in options, we specify our current directory, which is the current project route. That's nothing, but I pass this over to the current project route. Then we ask it to look for skills in the project folder, which is this current working directory.

As we understood now, allowedTools must have the skill file in order for Claude to read and apply the skills. Then we add some output format just because we need the review to follow a specific schema that is specified here in Zod like we saw in Lesson 7. Here, overall tone, communications score issues, strengths, and a revised email. Now Claude will return that exact schema. Here, we check for assistant messages.

I'm console logging in the tools just so you can see that we're actually correctly using or invoking the skill tool and the structured output tool. And here, I'm parsing the response from Claude and returning it to the caller. If there are any issues here related to structured outputs, I'm just catching those and throwing an error. Otherwise, I'm just throwing an error in general. Let's run this and see now what happens.

NPM run start again. Here we're reviewing this input email. Hey, boss, need to sign off on that thing Asap. That's the too casual one, I believe. Now we can see that Claude is correctly invoking the skill tool.

That's why it's very important to have the skill tool as one of the allowedTools when you're defining your agent. Now we're preparing the structured output, and that's the full response from Claude. Let's go through it. Here, identify the tone as too casual, correctly so. Communication style is passive-aggressive, and he gave it a score of 25/100.

Identified six issues. Some of them are critical, and others are warning. The tone, clarity here, the tone, for example, asap thinks is too informal and abbreviated shows the lack of professionalism. Then it flagged a few other things here, according to our schema. It also suggested a revised email because in our prompt and in our structured output schema, we asked it to give us a revised email if the score is below 80.

In this case, it is 25, so it suggested a revised email that is more professional and more structured. That's it. That's skills in action in Claude Agent SDK. To recap, the only two things you need really are the setting sources inside your options. This could be a project or user.

AllowedTools must include the skill tool. You must define your skills within.claude/skills in one of the folders you specified here. that's skills in Claude Agent SDK.

</details>

Access the workspace from the Cloud Resources tab and navigate to the `lesson-08-claude-skills/demo` folder to find the demo code. If you want to run the code locally, you can also find it on GitHub [here](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-08-claude-skills/demo).

#### Project scenario

Imagine your team needs to improve the quality and consistency of its email communications. You will build an agent that analyzes emails for two aspects:

-   **Email Etiquette**: Evaluates tone, structure, clarity, and professionalism.
-   **Communication Style**: Identifies assertive, passive,aggressive, or passive-aggressive patterns.

By combining these two skills, the agent can provide a holistic review of any given email.

#### Project structure

The project is organized with a dedicated directory for skills, which is a standard convention. Each skill resides in its own subdirectory.

```javascript
demo/
├── .claude/
│   └── skills/
│       ├── email-etiquette/
│       │   └── SKILL.md        # Skill for reviewing email etiquette
│       └── communication-style/
│           └── SKILL.md        # Skill for analyzing communication style
├── src/
│   ├── email-reviewer.ts       # The main agent function
│   ├── sample-emails.ts        # Sample emails for testing
│   └── index.ts                # Script to run the demo
└── README.md
```

#### Setup and authentication

Follow these steps to set up and run the project.

##### Step 1: Install dependencies

From the repository root directory, run the following command to install the necessary packages:

```bash
npm install
```

##### Step 2: Configure environment variables

You need to create a `.env` file to store your API credentials.

1.  Copy the example file:

```bash
    cp .env.example .env
```

2.  **In the Vocareum workspace**, the `ANTHROPIC_API_KEY` is pre-configured. You only need to ensure the `.env` file specifies the model.
3.  **For local development**, open the `.env` file and add your `ANTHROPIC_API_KEY`.

If you encounter an `Error: ANTHROPIC_MODEL is not set`, it means the `.env` file was not created correctly.

#### Understanding the skills

This agent uses two distinct skills, each defined in its own `SKILL.md` file.

##### The email-etiquette skill

This skill acts as an expert in professional email communication. It assesses an email based on several criteria:

|   Category   |   Issues Analyzed   |
| --- | --- |
|   **Tone**   |   Checks if the language is too casual (slang, emojis) or too formal.   |
|   **Structure**   |   Looks for a clear greeting, purpose, and sign-off.   |
|   **Clarity**   |   Identifies vague requests or missing context.   |
|   **Grammar**   |   Spots typos and incomplete sentences.   |

##### The communication-style skill

This skill focuses on the underlying communication patterns within the text.

|   Style   |   Characteristics   |
| --- | --- |
|   **Assertive**   |   Clear, direct, and respectful language.   |
|   **Passive**   |   Uses excessive hedging or over-apologizing.   |
|   **Aggressive**   |   Contains blaming, demanding, or dismissive language.   |
|   **Passive-aggressive**   |   Uses sarcasm or backhanded compliments.   |

#### How claude discovers and uses skills

A critical part of making skills work is the **YAML frontmatter** at the top of each `SKILL.md` file. Claude reads the `description` field to understand what a skill does.

```yaml
---
description: "Analyzes communication style in messages identifying assertive, passive, aggressive, or passive-aggressive patterns"
---

# Communication Style Analyzer Skill
...
```

When you prompt the agent, Claude uses these descriptions to find and select the most relevant skills for the task. This process is called *skill discovery*.

The following snippet from `email-reviewer.ts` shows how the agent is configured to discover skills from the project directory.

```typescript
// src/email-reviewer.ts

for await (const message of query({
    prompt: `Use the available skills to analyze this email...`,
    options: {
    cwd: PROJECT_ROOT,                    // Path to where .claude/skills/ lives
    settingSources: ["project"],          // Load skills from the filesystem
    allowedTools: ["Skill", "Read", "Grep", "Glob"],
    },
})) { ... }
```

The combination of a descriptive prompt and the `settingSources: ["project"]` option allows Claude to autonomously find and use both the `email-etiquette` and `communication-style` skills. Here, `PROJECT_ROOT` refers to the root directory of the `demo` project.

#### Combining skills with structured outputs

The agent does not just run the skills; it synthesizes their findings into a single, structured JSON object. This is achieved by providing a Zod schema to the agent's `outputFormat` option.

The `EmailReviewResultSchema` in `email-reviewer.ts` defines the final structure, which includes fields for `overallTone`, `communicationStyle`, `score`, and a list of `issues`. Claude populates this structure by combining insights from both skills, demonstrating a powerful way to build robust and predictable agents.

#### Running the demo

To see the agent in action, run the following command from the `demo` directory:

```bash
npm start
```

You will see output in your terminal where the agent:

1.  Receives a sample email.
2.  Indicates that it is using its tools (`[Tool]: Skill`).
3.  Prints a structured analysis of the email.

##### Example output

The final output is a JSON object that combines the analysis from both skills into a single, structured response.

```json
{
    "overallTone": "Slightly Aggressive",
    "communicationStyle": "Aggressive",
    "score": 65,
    "issues": [
    {
      "issue": "The email uses demanding language ('You need to finish this today').",
      "suggestion": "Soften the language to be more collaborative, such as 'Could we prioritize getting this finished today?'"
    },
    {
      "issue": "The email is missing a professional sign-off.",
      "suggestion": "Add a sign-off like 'Best regards' or 'Thanks' followed by your name."
    }
    ]
}
```

#### Summary

This demo shows how you can build sophisticated agents by composing multiple skills. The agent can analyze a problem from different angles by leveraging the specialized expertise defined in each skill. By defining clear skills and using a descriptive prompt, you empower Claude to autonomously select and combine the right tools for the job. Storing skills in the `.claude/skills` directory provides a conventional way to organize and reuse expertise across different agents.

## 3. Exercise: Claude Skills - JavaScript Code Reviewer

In this exercise, an agent will be built that acts as an expert JavaScript code reviewer. It will combine the power of Claude Skills with the reliability of *structured outputs* to create a tool that can automatically analyze code for quality, bugs, and security issues.

This exercise challenges the integration of skills that are loaded from a project directory and the processing of the agent's response in a type-safe manner using *Zod* schemas.

### Goal of the Exercise

The goal is to complete the `src/js-reviewer.ts` file to create a function that takes a JavaScript file path, uses a Claude Skill to review it, and returns a structured, type-safe analysis of the code.

### Learning Objectives

*   Load Claude Skills from the `.claude/skills/` directory using *`settingSources`*.
*   Combine Skills with structured outputs for type-safe results.
*   Use Zod schemas with `zodToJsonSchema()` for API compatibility.
*   Handle structured output validation and error checking.

### Project Setup

Access the workspace from the Cloud Resources tab and navigate to the `lesson-08-claude-skills/exercise/starter` folder to find your starter code. If you want to run the code locally, you can also find it on GitHub [here](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-08-claude-skills/exercise/starter).

Before beginning, the environment needs to be set up. The starter files for this exercise are located in the `exercise/starter/` directory.

1.  **Install dependencies**: From the root directory of the repository, run the following command to install the necessary packages.
    ```bash
    npm install
    ```
2.  **Configure environment variables**: Copy the example environment file to create your own configuration.
    ```bash
    cp .env.example .env
    ```
    In the `.env` file, ensure `ANTHROPIC_MODEL` is set. The API key and base URL are pre-configured in the course environment. For local development, add your own credentials.

### File Structure Overview

The starter project contains several files. Here are the most important ones for this exercise:

*   `.claude/skills/js-code-review/SKILL.md`: The skill that defines the agent's expertise in reviewing JavaScript code.
*   `src/js-reviewer.ts`: The file where the code will be written. It contains `TODO` comments for guidance.
*   `src/index.ts`: A test file that runs the code reviewer against a sample file. This file does not need to be edited.
*   `src/sample-code/issues.js`: A sample JavaScript file with intentional problems for the agent to find.

### Your Tasks

All work will be focused entirely within the `src/js-reviewer.ts` file. Follow the `TODO` comments to complete the implementation.

#### Task 1: define zod schemas

Define the Zod schemas for the structured output. This ensures that the data received from the model is correctly typed and structured.

*   **`CodeIssueSchema`**: Define this schema to represent a single issue found in the code. It should include fields for `line`, `severity`, `category`, `message`, and `suggestion`.
*   **`CodeReviewResultSchema`**: This is the top-level schema. It should include the `filename`, a `summary` of the review, an array of `issues` (using `CodeIssueSchema`), a quality `score`, and an array of `recommendations`.

#### Task 2: convert zod schema to JSON schema

Use the `zod-to-json-schema` library to convert the `CodeReviewResultSchema` into a JSON Schema format that the Claude API understands. Remember to use the `{ $refStrategy: "root" }` option to ensure all definitions are properly inlined.

#### Task 3: create the review prompt

Write a clear and direct prompt for Claude. The prompt should instruct the model to:
*   Act as an expert JavaScript code reviewer.
*   Read the content of the file at the provided path.
*   Use the `js-code-review` skill to perform its analysis.
*   Return its findings in the structured JSON format that was defined.

#### Task 4: implement the `reviewJavaScriptFile` function

This is the main part of the exercise. Use the `query` function from the Claude Agent SDK to interact with the model.

*   Use an `async` generator (`for await...of`) to process the stream of messages from the agent.
*   Configure the `query` options to load the skill and request structured output.
    *   Set `cwd: PROJECT_ROOT` so the SDK can find the `.claude` directory.
    *   Use `settingSources: ["project"]` to enable loading skills.
    *   Include `"Skill"`, `"Read"`, and other necessary tools in `allowedTools`.
    *   Set `outputFormat` to use the JSON schema created in Task 2.
*   Find the message containing the `structured_output`.
*   Use the `CodeReviewResultSchema` schema to parse and validate the output. If validation succeeds, return the data. If not, handle the error appropriately.

### Run and Verify Your Work

Once all the `TODO`s have been completed, run the test harness from the `exercise/starter/` directory.

```bash
npm start
```

### Success Criteria

The program is working correctly if the console output displays a detailed code review for `issues.js`. The output should include:
*   The file name being reviewed.
*   A quality score between 0 and 100.
*   A list of issues found, each with a line number, severity, and suggestion for a fix.
*   A list of overall recommendations for improving the code.

### Summary

In this exercise, a practical tool was built by combining a custom Claude Skill with structured outputs. This covered how to make skills available to an agent using `settingSources` and how to enforce a reliable, type-safe output format using Zod and JSON Schema. This pattern is powerful for creating predictable and robust AI-powered applications.

## 4. Exercise Solution: Claude Skills - JavaScript Code Reviewer

In this exercise, an agent was built that reviews JavaScript files for quality, bugs, and security issues. This solution uses a custom skill to provide the agent with specialized knowledge for code analysis and combines it with *structured output* to ensure predictable, type-safe results.

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

In the exercise, you're asked to work on a JS reviewer agent. Now that JavaScript reviewer agent will use a JavaScript code review skill to analyze some sample code and provide guidance on what the issues are, or if the code is clean, provide some further enhancements. Let's look at the code for the solution. Now, here we start with the.claude folder. Inside the dot clod folder here, we have a skills folder, and within that skills folder, we have a GS code review skill.

Now that SKILL.md, just that Markdown file, defines some guidelines to review JavaScript code. The first thing you need to take note of is that we need a name and a description for that skill, because this is all that gets loaded into Claude's context at first. At first, all Claude sees is the name of the skill and a description of what the skill does. It only loads the rest of the actual markdown if needed, if Claude autonomously decides that I need to review some JavaScript file. Let me look at all this guidance about how to review JavaScript files correctly.

Now, that's the SKILL.md inside the.claude/skills folder. Now let's look at the sample code that we are given. You have a clean file, that's a clean JavaScript code, and then we have some code with issues. As you can see, we have a var keyword being used instead of let or const, and we have an API Key that's actually hard-coded in the file. We have some data set to null.

We have a bunch more issues here, like we're mutating the array as we are iterating over it. That's a problem, things like that. This code clearly has some issues, and we want our JavaScript reviewer agent to use our JS code review skill to tell us about all of these issues. Let's look at the actual agent implementation. That's within the review JavaScript file function.

Here, we have our Claude SDK agent. We have our prompt, which is here at the top. Let's go through it. You are a JavaScript code reviewer, use the js-code review skill to analyze the JavaScript file at, and we provide a file path. The file path is one of these.

We either provide the clean one or the issues one. I will provide the issues one for this exercise. Then we have some steps to follow for the agent, what the agent should focus on, and the shape of the data that will return. The shape of the data is actually enforced to structured outputs. Again, for skills, two things are extremely important.

What you see in line 105, settingSources within options of the query object must be set to either project, user, or both, In alloweTools, we must have the skill tool. The skill tool in allowedTools is what allows Claude to actually read the skill and use and apply the skill correctly. Now that we have our settingSources, we have the skill in our allowedTools, we can correctly or our agent can correctly invoke our skill where needed. We have some outputFormat, we have a schema that we want Claude to follow to generate a consistent output. Then here I'm console logged into tool use just so you can correctly see that Claude used the skill tool.

Then I'm handling some errors here. Nothing you haven't seen before. Now let's run this and see what happens. I navigate to my Lesson 8, Claude Skills Exercise Solution, npm run start here. We are reviewing the code with issues.

We're invoking the read tool, to read the code. Then we're invoking the skill tool to learn more about how we review JavaScript files because Claude internally verified that this is a JavaScript file after reading it, and then it invoked the skill tool to correctly analyze the JavaScript code. Now we're preparing our structured output, matching the schema. Here are all the issues that Claude found. As you can see, there are 15 issues with this code.

Let's see if it figured out some of the ones we spotted in the beginning. Correctly, so we have our hard code at EPI Key. We have using const or let instead of var, some more use let instead of var here. Then we have modifying an array while iterating over it causes infinite loop, that's also correct. Then some more const instead of var.

As you can see, Claude correctly parsed our file, read our skill, applied the knowledge in that skill to analyze the code properly and return a structured output with its recommendations. But as you can see this is a powerful pattern. In case you have some proprietary knowledge that you want Claude to apply to its tasks. You put that, you bundle that in a Markdown file, and you put it under a.claude skill file, using a SKILL.md, and then in the actual code, in the agent, all you need is to specify the skill tool in the allowedTools and set your settingSources and Claude will take it from there.

</details>

Access the workspace from the Cloud Resources tab and navigate to the `lesson-08-claude-skills/exercise/solution` folder to find the solution code. If you want to run the code locally, you can also find it on GitHub [here](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-08-claude-skills/exercise/solution).

### Solution Walkthrough

This solution involves three main parts: defining the skill, creating the agent logic to use that skill, and setting up a test file to run the review.

#### Step 1: define the JavaScript code review skill

The expertise for the agent is defined in the `.claude/skills/js-code-review/SKILL.md` file. This file acts as a detailed instruction set for the agent on how to perform a JavaScript code review.

*   **Expertise and Capabilities**: The skill first establishes its role as a JavaScript and TypeScript code reviewer.
*   **Analysis Criteria**: It provides a comprehensive list of what to look for, categorized into quality issues, potential bugs, security vulnerabilities, and best practices. This gives the agent a structured checklist.
*   **Output Format**: The skill defines the exact JSON structure for the output. This instruction is essential for getting consistent results, especially when combined with a JSON schema.

````markdown
# Output Format

Return JSON with:
```json
{
  "filename": "path/to/file.js",
  "issues": [
    {
      "line": 10,
      "severity": "error" | "warning" | "info",
      "category": "bug" | "security" | "quality" | "style",
      "rule": "no-var",
      "message": "Description of the issue",
      "suggestion": "How to fix it"
    }
  ],
  // ...
}
```
````

#### Step 2: Define the structured output schema

In `src/js-reviewer.ts`, the *Zod* library is used to create a schema that mirrors the JSON structure defined in the skill. This ensures that the data received from the agent is type-safe.

The `CodeReviewResultSchema` defines the expected shape of the review, including nested objects for individual issues. This schema is then converted into a standard JSON Schema format that the Claude Agent SDK can use.

```typescript
const CodeReviewResultSchema = z.object({
  filename: z.string().describe("Name of the reviewed file"),
  summary: z.string().describe("Brief summary of the code review"),
  issues: z.array(CodeIssueSchema).describe("List of issues found"),
  score: z
    .number()
    .describe("Overall code quality score from 0-100"),
  // ...
});
```

#### Step 3: Implement the agent logic

The core logic is inside the `reviewJavaScriptFile` function in `src/js-reviewer.ts`. Here, the agent is configured and called.

The `query` function is configured with specific options to enable the skill and enforce structured output:

*   `cwd: PROJECT_ROOT`: Sets the current working directory to the project root, so the agent can find the `.claude/skills/` directory.
*   `settingSources: ["project"]`: The *`settingSources`* option tells the agent to load skills from the filesystem.
*   `allowedTools: ["Skill", "Read", "Grep", "Glob"]`: The *Skill Tool* (`"Skill"`) must be included to allow the agent to use the loaded skill. The other tools (`Read`, `Grep`, `Glob`) are permissions for the skill itself to use.
*   `outputFormat`: This option is passed the JSON schema generated from the Zod schema, forcing the agent's final output to match it.

```typescript
export async function reviewJavaScriptFile(
  filePath: string
): Promise<CodeReviewResult> {
  for await (const message of query({
    prompt: reviewPrompt(filePath),
    options: {
      cwd: PROJECT_ROOT,
      settingSources: ["project"],
      model,
      allowedTools: ["Skill", "Read", "Grep", "Glob"],
      outputFormat: {
        type: "json_schema",
        schema: CodeReviewJSONSchema,
      },
    },
  })) {
    // ... process result
  }
}
```text

When a successful result is received, it is parsed with `CodeReviewResultSchema.safeParse()` to validate the structure before returning the typed data.

#### Step 4: Test the implementation

The `src/index.ts` file serves as a simple runner to test the agent. It calls `reviewJavaScriptFile` with the path to `src/sample-code/issues.js`, which contains multiple intentional code problems. The script then formats and prints the structured JSON result to the console, demonstrating that the agent successfully identified the issues.

#### Common Mistakes to Avoid

*   **Forgetting to set `settingSources`**: If `settingSources: ["project"]` is omitted, the agent will not load the skill from the `.claude/skills/` directory and will not know how to perform the review.
*   **Incorrect `cwd` path**: The `cwd` path must point to the directory containing the `.claude` folder. An incorrect path will prevent the skill from being loaded.
*   **Missing `"Skill"` in `allowedTools`**: The agent can only use tools that are explicitly permitted. If `"Skill"` is missing from the `allowedTools` array, it cannot apply the code review skill.
*   **Schema Mismatch**: Ensure the Zod schema in the code matches the output format described in the `SKILL.md`. A mismatch can confuse the model and lead to validation errors.

#### Summary

This exercise demonstrates how to create a powerful, specialized agent by defining a reusable skill. By setting `settingSources: ["project"]` and including the `Skill` tool, the agent was instructed to load and apply expert knowledge from a local `SKILL.md` file.

This was combined with structured output by providing a JSON schema derived from a Zod definition. This forced the agent to return its findings in a predictable, machine-readable format. The final agent can read a file, apply the `js-code-review` skill, and return a validated, type-safe JSON object detailing its analysis.

#### Takeaways

*   Skills allow for the encapsulation and reuse of expert knowledge for specific tasks.
*   Filesystem skills are loaded by setting `settingSources: ["project"]` and providing the correct `cwd`.
*   An agent must have the `"Skill"` tool enabled in `allowedTools` to use a loaded skill.
*   A skill can only use a limited set of tools: `Read`, `Grep`, and `Glob`.
*   Combining skills with structured output creates reliable agents that produce predictable, type-safe data.

## 5. Module Summary

Congratulations on completing this module. You have successfully built **agents** that discover, select, and combine multiple **skills** to perform complex tasks. You have moved beyond simple prompts to create sophisticated agents that can follow expert instructions and produce reliable, structured data. This is a powerful combination that unlocks new possibilities for building intelligent applications.

You now have the ability to create specialized AI assistants for your own workflows. For instance, you can build a code reviewer that enforces your team's specific coding standards or an email analyzer that ensures all communications meet a certain quality bar.

#### Apply what you have learned

Think about a repetitive analysis task you perform at work. Could you create an agent to automate it? For example, you could build an agent that reviews user feedback from a survey. By combining separate **skills** for sentiment analysis and feature identification, the agent can produce a single, comprehensive review formatted as a JSON object.

You have learned how to provide your agents with reusable expertise, making them more capable and predictable. This is a fundamental pattern for building robust, production-ready AI applications. Keep exploring and applying these concepts to automate and improve your work.

### Key Terms

- **Skill**: A reusable component that packages a specific set of instructions and knowledge, allowing an agent to apply specialized expertise.
- **Agent**: An AI system capable of following instructions, using tools, and applying skills to solve problems.
- **settingSources**: An option in the `query` function that tells the SDK where to look for configuration files, including skills, typically loading from the `.claude/` directory when set to `["project"]`.
- **Zod**: A TypeScript-first schema declaration and validation library used to define and validate data structures, ensuring type-safe results.
- **Structured Output**: A feature that constrains an agent's response to a specific format, such as a JSON schema, ensuring predictable and parsable results.
- **Skill Tool**: A specific tool (`"Skill"`) that must be included in `allowedTools` for an agent to discover and use a loaded skill.

---

## Exercise & Reflection Review

*Study notes written for this kit. They explain the exercises step by step, give the reasoning behind each design choice, list the pitfalls, and offer **derived** answers to the reflection prompts (the course gives no official answers for reflections).*

### Demo recap: multi-skill email analysis

- Two skills: `email-etiquette` (tone, structure, clarity, grammar) and `communication-style` (assertive / passive / aggressive / passive-aggressive).
- **Skill discovery.** Claude matches the prompt against each skill's `description` and can **combine** several skills in one run. The console shows `[Tool]: Skill` when a skill is invoked.
- **Synthesis.** A Zod schema passed through `outputFormat` combines both skills' findings into a single JSON object (`overallTone`, `communicationStyle`, `score`, `issues[]`).

### Exercise: JavaScript Code Reviewer (`src/js-reviewer.ts`)

**Goal.** `reviewJavaScriptFile(path)` loads the `js-code-review` skill from disk, reviews `issues.js`, and returns **validated, type-safe** JSON.

**Task by task**

| Task | What to write | Why |
|---|---|---|
| 1. Zod schemas | `CodeIssueSchema` {line, severity, category, message, suggestion}; `CodeReviewResultSchema` {filename, summary, issues[], score 0–100, recommendations[]}. Add `.describe()` to fields | One source of truth for both the **runtime validation** and the **TypeScript type** (`z.infer`). Descriptions guide the model |
| 2. Convert | `zodToJsonSchema(CodeReviewResultSchema, { $refStrategy: "root" })` | The API needs JSON Schema. `$refStrategy: "root"` handles definitions so nested schemas resolve |
| 3. Prompt | Expert JS reviewer, read the file at `path`, **use the `js-code-review` skill**, return the defined JSON | Naming the skill and the format makes activation and output reliable |
| 4. `query()` | Options below; iterate the stream; find `structured_output`; `safeParse` it | Load the skill, constrain the output, and validate before trusting it |

```typescript
for await (const message of query({
  prompt: reviewPrompt(filePath),
  options: {
    cwd: PROJECT_ROOT,                       // where .claude/ lives
    settingSources: ["project"],             // load skills from the filesystem
    model,
    allowedTools: ["Skill", "Read", "Grep", "Glob"],  // "Skill" is mandatory to use a skill
    outputFormat: { type: "json_schema", schema: CodeReviewJSONSchema },
  },
})) {
  if (message.type === "result" && message.subtype === "success") {
    const parsed = CodeReviewResultSchema.safeParse(message.structured_output);
    if (parsed.success) return parsed.data;
    throw new Error(`Invalid review output: ${parsed.error.message}`);
  }
}
throw new Error("No result returned from agent");
```
*(This is a sketch of the processing step, which the course's solution elides with `// ... process result`.)*

**The four requirements for loading a skill.** Missing any one of them gives a "skill silently not used" bug.

1. `cwd` points to the folder **containing** `.claude/`.
2. `settingSources: ["project"]`. Without it, the filesystem skills aren't loaded.
3. `"Skill"` in `allowedTools`. Without it, the agent can't invoke a skill.
4. The skill's `description` matches the request.

**Two layers of output control.** The skill's body describes the JSON format (soft guidance), and `outputFormat` with a JSON schema enforces it (a hard constraint). **Keep them in sync**, because a mismatch confuses the model and causes validation errors. `safeParse` is your last line of defense: it returns success or an error instead of throwing.

**Success criteria.** The console shows the filename, a 0–100 score, and issues with line, severity, and suggestion, followed by recommendations.

> ⚠️ *Course claim to verify:* the takeaways say a skill "can only use a limited set of tools: `Read`, `Grep`, and `Glob`." That describes *this exercise's* allowed tools. Lesson 14 shows skills declaring their own `allowed-tools`, and Lesson 12 mentions skills running scripts. Treat it as exercise-specific, not a universal rule.

---

## Answer Key

This lesson has no checkpoint questions.
