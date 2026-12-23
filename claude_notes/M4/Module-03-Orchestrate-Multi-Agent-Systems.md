# Module 03 · Orchestrate Multi-Agent Systems (TypeScript · Claude Agent SDK)

**At a glance:** 5 pages · 2 videos (1 with transcript) · 1 demo + 1 exercise/solution pair · 0 checkpoints · answer status: n/a

> Source: Udacity *AI Engineering with Claude* — section 4 of 4, *Bounded Autonomy and Guardrails with Claude and Claude Code*. Lesson text is reproduced from the course export for personal study; review sections and derived answers are study-kit additions, not Udacity or Anthropic content. UI chrome, workspace launchers, and photos removed.

## Contents

- [1. Introduction to Orchestrating Multi-Agent Systems](#1-introduction-to-orchestrating-multi-agent-systems)
- [2. Demo: Coordinating Multiple Specialized Agents](#2-demo-coordinating-multiple-specialized-agents)
- [3. Exercise: Build a Sales Opportunity Qualification Multi-Agent System](#3-exercise-build-a-sales-opportunity-qualification-multi-agent-system)
- [4. Exercise Solution: Build a Sales Opportunity Qualification Multi-Agent System](#4-exercise-solution-build-a-sales-opportunity-qualification-multi-agent-system)
- [5. Module Summary](#5-module-summary)
- [Exercise & Reflection Review](#exercise--reflection-review)
- [Answer Key](#answer-key)

---

## 1. Introduction to Orchestrating Multi-Agent Systems

You are now ready to build systems that solve problems too complex for a single agent to handle alone.

So far, you have worked with individual AI agents. But what happens when a task has multiple distinct steps, each requiring a different skill? Imagine asking one person to be a master researcher, a brilliant data analyst, and a concise writer all at once. It’s possible, but not always efficient. The same is true for AI.

This is where multi-agent systems come in.

#### Why coordinate multiple agents?

Think of it like building a specialized team. Instead of relying on one generalist, you can create a team of specialist **subagents**, *agents that perform a specific task*, and a manager—or **orchestrator**, *a primary agent that coordinates the subagents*—to guide their work. This approach allows you to break down a complex problem into smaller, more manageable parts.

For example, to automate a sales qualification process, you could build:
*   An agent that excels at **researching** companies online.
*   Another agent that specializes in **analyzing** competitive landscapes.
*   A third agent that is an expert at **scoring** sales leads.

The orchestrator acts as the project manager, delegating tasks to the right subagent at the right time. The result is a more powerful, reliable, and scalable system.

#### What you will learn

In this module, you will learn the fundamentals of orchestrating multi-agent systems. You will learn how to design workflows where specialized agents collaborate to achieve a common goal. You will build a system where a primary agent coordinates a team of subagents to produce a comprehensive research report.

By the end of this module, you will be able to build your own multi-agent applications that can automate sophisticated, multi-step business processes from start to finish.

### Key Terms

- **Orchestrator**
- **Subagent**

---

## 2. Demo: Coordinating Multiple Specialized Agents

In this demonstration, you will build a multi-agent system where a central **orchestrator** coordinates the work of several specialized **subagents**. This approach allows you to break down a complex task into smaller, manageable parts, with each agent handling a specific responsibility.

You will create a research assistant system composed of three specialized agents:

-   A **researcher** agent to gather information from the web.
-   An **analyzer** agent to identify patterns and insights.
-   A **summarizer** agent to compile the final report.

An orchestrator agent will manage the workflow, delegating tasks to the appropriate subagent in a specific sequence to produce a comprehensive research report.

> 🎬 **Video 1** — no transcript was available in the export (the video page had no transcript button). Watch it in the classroom.

> 📁 **Code:** `lesson-10-multi-agent-orchestration/demo` · GitHub: <https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-10-multi-agent-orchestration/demo>

### Project Setup and Execution

Follow these steps to set up and run the multi-agent research assistant demo.

*Setup: install dependencies and create `.env` as described in Environment essentials (Module 01); in Vocareum only `ANTHROPIC_MODEL` matters.*

#### 3. Run the demo

To execute the project, navigate to the `demo` directory for this lesson and run the start command. This will trigger the sequential research process.

```bash
npm start
```

You will see the orchestrator invoke the researcher, then the analyzer, and finally the summarizer to produce a final report on the topic "Recent advances in renewable energy storage."

### Code Walkthrough

The demo is structured around an orchestrator that manages a team of specialized subagents. Let's examine the key components in `src/research-orchestrator.ts`.

#### Defining specialized subagents

Instead of creating one general-purpose agent, the system defines three specialists. Each is created using a factory function (e.g., `createResearchAgent`) that returns an `AgentDefinition`. This pattern allows for easy customization.

Each subagent has a unique configuration:

-   **`description`**: Explains the agent's specialty so the orchestrator knows when to use it.
-   **`prompt`**: Provides specific instructions for how the agent should perform its task.
-   **`tools`**: Lists the tools the agent can use. Only the `researcher` has access to `WebSearch`.
-   **`model`**: Specifies the model to use. Lighter models like `haiku` can be used for simpler tasks like summarizing to reduce cost and latency.

```typescript
// Subagents are defined using factory functions
const subagents: Record<string, AgentDefinition> = {
    researcher: createResearchAgent(),
    analyzer: createAnalyzerAgent(),
    summarizer: createSummarizerAgent(),
};
```

#### Orchestrating the workflow

The `conductResearch` function orchestrates the multi-agent workflow. The orchestrator's prompt is crucial, as it defines the entire plan. It explicitly tells the orchestrator to use the subagents in a specific sequence: research, then analyze, then summarize.

To enable the orchestrator to delegate tasks, two key options are passed to the `query` function:

-   **`agents: subagents`**: This registers the specialized agents, making them available to the orchestrator.
-   **`allowedTools: ["Task"]`**: This gives the orchestrator access to the `Task` tool, which is the mechanism for invoking a subagent.

```typescript
export async function conductResearch(topic: string): Promise<ResearchResult> {
    const orchestratorPrompt = `You are a research orchestrator...
                      For the topic "${topic}", coordinate these agents in sequence:

                      1. RESEARCH PHASE: Use the researcher subagent...
                      2. ANALYSIS PHASE: Use the analyzer subagent...
                      3. SUMMARY PHASE: Use the summarizer subagent...`;

    // ...

    for await (const message of query({
    prompt: generateMessages(orchestratorPrompt),
    options: {
      allowedTools: ["Task"], // Allows orchestrator to invoke subagents
      agents: subagents,       // Registers the subagents
      model: process.env.ANTHROPIC_MODEL,
      maxTurns: 10,
    },
    })) {
    // ...
    }
    // ...
}
```

#### Orchestration patterns

The demo showcases two primary orchestration patterns.

-   **Sequential orchestration**: As seen in `conductResearch`, agents are called in a specific order. The analyzer must wait for the researcher's findings before it can begin its work. This is useful for dependent tasks.
-   **Parallel orchestration**: The `conductParallelResearch` function demonstrates how to run multiple tasks at the same time. The prompt asks the orchestrator to research multiple topics "IN PARALLEL." The SDK handles these simultaneous `Task` tool calls, significantly speeding up workflows with independent tasks.

---

## 3. Exercise: Build a Sales Opportunity Qualification Multi-Agent System

In this exercise, you will build a multi-agent system that automates the sales qualification process. You will create an orchestrator agent that coordinates three specialized subagents to research a company, analyze its competitive position, and score the opportunity based on standard criteria.

Your goal is to complete the `qualifyOpportunity()` function in the `src/sales-qualifier.ts` file. This involves defining the subagents, implementing the orchestration logic, and processing the results to produce a structured sales briefing.

#### Learning goals

In this exercise, you will learn how to:

-   Define subagents with a description, prompt, tools, and model.
-   Use an async generator to provide a prompt for streaming compatibility.
-   Enable an orchestrator agent to invoke subagents using the **Task** tool.
-   Combine the output from multiple agents into a structured JSON object.

#### Exercise goal

The objective is to implement a multi-agent system that takes a company name and contact information as input and produces a detailed, structured **sales briefing** in JSON format. The system will use an orchestrator to delegate tasks to specialized agents for research, analysis, and scoring.

#### Requirements

To complete this exercise, you will need:

-   Node.js and npm installed.
-   An `.env` file configured for your environment.
-   The starter code provided for this exercise.

#### Setup instructions

> 📁 **Code:** `lesson-10-multi-agent-orchestration/exercise/starter` · GitHub: <https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-10-multi-agent-orchestration/exercise/starter>

*Setup: see Environment essentials (Module 01). In the workspace, `.env` only needs the model — the page's example is `ANTHROPIC_MODEL=claude-3-5-sonnet-20240620` (⚠️ not on the Vocareum model list; verify). Working locally, also add `ANTHROPIC_API_KEY` and `ANTHROPIC_BASE_URL`.*

#### Project overview

The starter code is organized into a `src` directory containing three key files:

-   `sales-qualifier.ts`: This is the main file where you will write your implementation. It contains `TODO` comments to guide you.
-   `sample-prospects.ts`: This file provides test data for three different sales prospects to ensure your system works as expected.
-   `index.ts`: This is the test runner that executes your `qualifyOpportunity` function with the sample data. You do not need to modify this file.

##### System architecture

Your system will have one main **orchestrator** agent that coordinates the work of three specialized subagents.

1.  The orchestrator receives the initial request to qualify an opportunity.
2.  It uses the **Task** tool to invoke the appropriate subagent for each step.

    -   **company-researcher**: Gathers public information about the company using its **WebSearch** tool.
    -   **competitive-analyzer**: Analyzes the prospect's needs and our competitive position.
    -   **qualification-scorer**: Assesses the opportunity against BANT criteria (*Budget, Authority, Need, Timeline*).

3.  The orchestrator collects the outputs from all subagents and compiles them into a final, structured **sales briefing**.

#### Your tasks

Your work will focus exclusively on the `src/sales-qualifier.ts` file. Follow the four `TODO` comments to complete the implementation.

##### Todo 1: Implement the generateMessages async generator

The `query` function can accept an async generator for its prompt. This pattern is necessary for streaming compatibility. Your first task is to implement the `generateMessages` function to yield a user message in the required format.

```typescript
async function* generateMessages(userMessage: string) {
    yield {
    type: "user" as const,
    message: { role: "user" as const, content: userMessage },
    parent_tool_use_id: null,
    session_id: "sales-qualifier-session",
    };
}
```

##### Todo 2: Define the subagents

Next, define the three subagents in the `subagents` object. Each subagent requires a **description**, a **prompt**, a list of **tools**, and a **model**. Fill in the missing values for the `company-researcher`, `competitive-analyzer`, and `qualification-scorer`.

-   The **description** helps the orchestrator understand what each subagent does.
-   The **prompt** contains the core instructions for the subagent's task.
-   For the `company-researcher`, remember to assign it the `WebSearch` tool. The other two agents do not require tools, as they will operate on the context provided by the orchestrator.

##### Todo 3: Call the query function

With the subagents defined, you can now call the `query()` function. The orchestrator needs to be configured correctly to manage the subagents. Pass an options object that includes:

-   **allowedTools**: Set this to `["Task"]` to permit the orchestrator to invoke other agents.
-   **agents**: Pass the `subagents` object you defined in the previous step.
-   **outputFormat**: Use the provided `SalesBriefingJSONSchema` to ensure the final output is a structured JSON object.
-   **model**: Use a capable model like `"sonnet"` for the orchestrator.

##### Todo 4: Handle the message stream

The `query()` function returns a stream of messages. You need to loop through these messages to monitor the process and capture the final result.

-   **Log subagent activity**: When you see a message of type `tool_use` where the tool name is `Task`, log the input to the console. This shows you which subagent the orchestrator is calling and with what instructions.
-   **Return the final result**: When you receive a `result` message with a `subtype` of `success`, extract the `structured_output` and parse it using the `SalesBriefingSchema` before returning it.

#### Running the exercise

Once you have completed all the `TODO`s, you can run the test script from the exercise's starter directory.

```bash
npm start
```

#### Success criteria

Your implementation is successful if it meets the following criteria:

-   The script runs without errors and qualifies all three sample prospects.
-   The console logs show the orchestrator invoking each of the three subagents via the **Task** tool.
-   The final output for each prospect is a complete sales briefing that matches the structure of `SalesBriefingSchema`.
-   The final recommendations are logical:
    -   TechCorp: "Pursue"
    -   GrowthStartup: "Nurture" or "Pursue"
    -   LocalBiz: "Pursue"

---

## 4. Exercise Solution: Build a Sales Opportunity Qualification Multi-Agent System

In this exercise, you will build a sophisticated multi-agent system to automate the qualification of sales opportunities. You will create an **orchestrator** that coordinates the work of three specialized **subagents** responsible for researching a company, analyzing its competitive position, and scoring the sales opportunity.

This solution demonstrates how to combine multiple agents, each with its own expertise and tools, to accomplish a complex business task. You will also use structured output to ensure the final result is a consistent, machine-readable JSON object.

#### Solution overview

The goal is to build a system that takes a prospect's company name and contact information and produces a detailed `SalesBriefing` JSON object. This briefing will help a sales team decide whether to pursue, nurture, or disqualify a lead.

<details>
<summary>🎬 Video 1 — transcript (auto-generated captions)</summary>

Welcome back. In the exercise, you were tasked with creating a multi-agent system for a sales opportunity qualifier agent. We have an orchestrator that coordinates a researcher, and analyzer, and a scorer. Let's look at the code for that. In our qualified enterprise prospect function, we get a prospect from our sample prospects TS file, as you can see here. We just get the first one for the sake of the exercise, and now we're going to call our qualified opportunity with the company name and then the name of the prospect. Here, this is the meat of this exercise. Let's walk through the code for the actual agent. This is a Cloud Agent STK agent. That defines a sales qualifier orchestrator that coordinates three subagents. First, we have our prompt. You are a sales intelligent orchestrator, coordinating specialized subagents. We have access to three subagents: company researcher, competitive analyzer, and qualification scorer. We have a workflow defined for our multi-agent system here. After all agents complete, compile a comprehensive sales briefing with the following information. Now, the main thing in this exercise that I want you to remember is that in order to turn this from a simple agent to a multi-agent orchestration system, you must add this agent's property under options of our query input object. The subagents is nothing but a record of a string and agent definitions. Here, let's look at our subagents. First one is a company researcher. That's the string, that's the name of the sub agent. The second, we have an agent definition. If you inspect the agent definition from STK, and see that you expect a description, a set of tools that this agent is allowed to use, disallowed tools that this agent is not allowed to use. The prompt a model, some MCP servers and an experimental flag. Here we're using the description, research specialist, the prompt, you're a company research specialist, and so on and so forth. Then we have the tools because this is a research agent, we want to give it web search. This sub-agent is going to perform web search itself and not pollute the context window of the main orchestrator agent with web search data. It's using Haiku, a simple and fast model, because we don't really want it to reason over anything. Then we have our competitive analyzer, again, a description, a prompt. It doesn't have a tool set because it doesn't need any and then Haiku as well. The third one is our score description, a prompt, no tools because it doesn't need any again, and the model is Haiku. As you can see, we have defined a record of three subagents here. Subagents 1, 2, and 3, and we will invoke all of these from our main orchestrator agent by using the task tool. The task tool is what the Cloud STK agent uses to spawn subagents on the mad. When a sub-agent is needed, we'll look into performing a test tool if that is allowed. You must add it to your allowed tool ray. These two things are really what defines a multi-agent system using Cloud Agent STK. Here we define our model, some structured output format, max turns, the number of turns that we don't want this agent to exceed and then we have some login here of running inside subagents, just to make sure that we are running the correct tools, and we're invoking the correct subagents. I also have a lapse here that just calculates the amount of time this entire same takes. Let's run this and see what happens. Inside the Lesson 10 multi-agent orchestration Exercise solution, NPM run. Now we're qualifying Tech Corp industries. That's the name of the company, and that's the contact. We just grabbed a random contact from our sample contacts list, VP of Engineering. Now, here's what everything that's happening within our multi-agent system. First, we invoked our sub-agent to research the Tech Corp. That's the tool used the Task tool, which is why it's very important to add it in allowed tools. This is the sub agent that we are spawning right now, the company researcher, we're giving it a prompt and then here after we researched the company, we're analyzing this competitive position by using the Task tool again, but calling a different sub agent now, the competitive analyzer with a dedicated prompt, as well. Then, when that is completed, we're calling the qualifier agent. Here, the qualification score agent, using the task tool again, giving it a prompt. Each one of these agents is working on the output of the agent before it. As you can see here, we're researching. That's the tool use of the researcher agent, actually, so that's running inside the researcher agent. See here, we're doing some research. Once all of this is completed, we will get a nice report using our structured output schema. Our report has now come back. It took a significant amount of time. But now we can see the company profile, competitive analysis, and qualification, some deal metrics, and talking points and that's multi-agents in Cloud Agent STK.

</details>

> 📁 **Code:** `lesson-10-multi-agent-orchestration/exercise/solution` · GitHub: <https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-10-multi-agent-orchestration/exercise/solution>

##### The architecture

The system uses a hierarchical agent structure:

*   **Orchestrator Agent**: This is the main agent. Its only job is to delegate tasks to the appropriate subagents in a specific sequence. It uses the `Task` tool for this delegation.
*   **Subagents**: These are specialized agents that perform specific parts of the overall task.
    *   `company-researcher`: Uses the `WebSearch` tool to gather public information about a company.
    *   `competitive-analyzer`: Analyzes the prospect's current situation based on the researcher's findings.
    *   `qualification-scorer`: Uses the research and analysis to assess the opportunity against BANT criteria (*Budget, Authority, Need, Timeline*).

The orchestrator calls each subagent in order, waits for the result, and then compiles all the information into a single, structured `SalesBriefing` object.

#### Step-by-step instructions

Follow these steps to build the multi-agent system. The main logic is in the `src/sales-qualifier.ts` file.

##### Step 1: Define the output schema

First, you need to define the exact structure of the final output. Using a schema ensures the orchestrator agent always returns data in the correct format. The solution uses the **Zod** library for this.

The `SalesBriefingSchema` defines all the fields for the final report, including the company profile, competitive analysis, and qualification scores. This Zod schema is then converted into a JSON Schema format that the agent system can understand.

```typescript
// src/sales-qualifier.ts

export const SalesBriefingSchema = z.object({
  companyProfile: z.object({
    name: z.string(),
    industry: z.string(),
    // ... other fields
  }),
  competitiveAnalysis: z.object({
    currentSolution: z.string(),
    // ... other fields
  }),
  // ... other main sections
});

export const SalesBriefingJSONSchema = zodToJsonSchema(SalesBriefingSchema, {
  $refStrategy: "root",
});
```

##### Step 2: Define the specialized subagents

Next, you define the three subagents. Each subagent is an `AgentDefinition` object with a unique `description`, `prompt`, `tools`, and `model`.

*   **`company-researcher`**: Its prompt instructs it to gather company intelligence. It is the only agent with access to the `WebSearch` tool.
*   **`competitive-analyzer`**: Its prompt focuses on strategic positioning. It has no tools and relies on information provided to it.
*   **`qualification-scorer`**: Its prompt directs it to assess the opportunity using the BANT framework and calculate a win probability.

Notice that the subagents use the `haiku` model, which is faster and more cost-effective for these specialized tasks.

```typescript
// src/sales-qualifier.ts

const subagents: Record<string, AgentDefinition> = {
  "company-researcher": {
    description: "Research specialist that gathers company intelligence",
    prompt: `You are a company research specialist...`,
    tools: ["WebSearch"],
    model: "haiku",
  },

  "competitive-analyzer": {
    description: "Analyst that compares prospect's solution to ours",
    prompt: `You are a competitive analysis specialist...`,
    tools: [],
    model: "haiku",
  },

  "qualification-scorer": {
    description: "Scorer that assesses BANT criteria and deal probability",
    prompt: `You are a sales qualification specialist...`,
    tools: [],
    model: "haiku",
  },
};
```

##### Step 3: Create the orchestrator agent's prompt

The orchestrator's prompt is crucial. It defines the high-level workflow and tells the agent how to use its subagents. The prompt explicitly lists the subagents and the three-step workflow it must follow. It also instructs the agent to return the final result as structured JSON.

```typescript
// src/sales-qualifier.ts

const orchestratorPrompt = `You are a sales intelligence orchestrator...

You have access to three subagents via the Task tool:
- company-researcher: Gathers company intelligence
- competitive-analyzer: Analyzes competitive position
- qualification-scorer: Assesses BANT and calculates deal metrics

...

WORKFLOW:
1. Use company-researcher to research the company
2. Use competitive-analyzer to analyze their competitive position
3. Use qualification-scorer to assess BANT and calculate deal probability

...

Return the briefing as structured JSON.`;
```

##### Step 4: Implement the main qualification function

The `qualifyOpportunity` function brings everything together. It calls the `query` function with the orchestrator's prompt and a specific configuration.

The `options` object is key here:
*   `allowedTools: ["Task"]`: This restricts the orchestrator to only use the `Task` tool, forcing it to delegate all work.
*   `agents: subagents`: This provides the definitions of the subagents to the system.
*   `model: "sonnet"`: The orchestrator uses the more capable `sonnet` model for its coordination role.
*   `outputFormat`: This tells the agent to structure its final response according to the `SalesBriefingJSONSchema` defined in Step 1.

The code then iterates through the agent's messages. When a final `result` message with `structured_output` is received, it is parsed against the Zod schema and returned.

```typescript
// src/sales-qualifier.ts

for await (const message of query({
  prompt: generateMessages(orchestratorPrompt),
  options: {
    allowedTools: ["Task"],
    agents: subagents,
    model: "sonnet",
    outputFormat: {
      type: "json_schema",
      schema: SalesBriefingJSONSchema,
    },
    maxTurns: 15,
  },
})) {
  // ...
  if (message.type === "result" && message.subtype === "success" && message.structured_output) {
    return SalesBriefingSchema.parse(message.structured_output);
  }
  // ...
}
```

##### Step 5: Run the solution

To see the system in action, you can run the test file from the terminal. This file imports `qualifyOpportunity` and calls it with sample prospect data.

From the `exercise/solution` directory, run:
```bash
npm start
```
You will see the orchestrator invoke each subagent in sequence and then print the final, formatted sales briefing to the console.

#### Common mistakes to avoid

*   **Orchestrator doing work itself**: Make sure the orchestrator's `allowedTools` is set to `["Task"]`. If you grant it `WebSearch`, it might try to do the research itself instead of delegating, defeating the purpose of the subagent pattern.
*   **Vague subagent prompts**: The prompts for subagents should be very specific about their roles and responsibilities. A vague prompt can lead to poor or inconsistent performance.
*   **Incorrect schema definition**: If the `outputFormat` schema does not match the orchestrator's final task description, the model may struggle to produce a valid JSON output.

#### Summary

In this exercise, you successfully built a multi-agent system for a practical business use case. You created an orchestrator that delegates work to a team of specialized subagents using the `Task` tool. You also learned how to enforce reliable, structured JSON output using `outputFormat` with a schema defined by Zod. This pattern of coordinating specialized agents is a powerful way to build complex and robust AI applications.

#### Key terms

- **AgentDefinition**: A configuration object that defines an agent's properties, including its prompt, tools, and model.
- **Task Tool**: A special tool that allows an orchestrator agent to delegate a task to a specified subagent.
- **Structured Output**: A feature that forces an agent to return its final answer in a specific format, such as JSON that conforms to a predefined schema.
- **Zod**: A TypeScript-first schema declaration and validation library, often used to define the structure for agent outputs.

---

## 5. Module Summary

Congratulations on designing and implementing a multi-agent system. You have demonstrated the ability to coordinate multiple specialized agents to work together toward a common goal.

### Coordinating Multiple Agents

You built a system where an **orchestrator** managed a team of **subagents**. You applied this pattern by creating a research assistant system that could gather, analyze, and summarize information on a given topic.

### Applying the Orchestration Pattern

This modular approach is highly adaptable for other multi-step processes, such as automating content creation. By moving beyond single-agent applications, you are now equipped to build more robust and scalable solutions.

### Key Terms

- **Orchestrator**: A primary agent responsible for coordinating one or more subagents to accomplish a complex goal.
- **Subagent**: A specialized agent that performs a specific task under the direction of an orchestrator.

---

## Exercise & Reflection Review

### Exercise — Build a Sales Opportunity Qualification Multi-Agent System

**Goal.** Finish `qualifyOpportunity()` in `src/sales-qualifier.ts` so an orchestrator turns a company name + contact into a validated `SalesBriefing` JSON by delegating to three subagents: `company-researcher`, `competitive-analyzer`, `qualification-scorer` (BANT: Budget, Authority, Need, Timeline).

**Build it step by step — and why:**

| TODO | What to write | Why this design |
|---|---|---|
| 1. `generateMessages` | An `async function*` that yields one `{type: "user", message: {role: "user", content}, parent_tool_use_id: null, session_id: ...}` object. | `query()` accepts an async generator as its prompt; the course says this form is needed for streaming compatibility. |
| 2. Subagents | A `Record<string, AgentDefinition>` with `description`, `prompt`, `tools`, `model` for each. Only `company-researcher` gets `["WebSearch"]`; the other two get `[]`. All three use `"haiku"`. | The description is how the orchestrator chooses a specialist. Giving the search tool only to the researcher keeps web results out of the orchestrator's context (the solution video stresses this) and keeps the analyzers working from the context they're handed. Haiku is right-sizing: the specialists don't need heavy reasoning. |
| 3. `query()` options | `allowedTools: ["Task"]`, `agents: subagents`, `model: "sonnet"`, `outputFormat: { type: "json_schema", schema: SalesBriefingJSONSchema }`, `maxTurns: 15` (solution value). | `Task` is the delegation mechanism; restricting the orchestrator to **only** `Task` forces it to delegate instead of doing the research itself. `agents` registers the specialists. `outputFormat` makes the final answer machine-readable. A stronger model coordinates. |
| 4. Message loop | Log `tool_use` messages whose tool name is `Task` (shows which subagent was called and with what instructions). On `type === "result" && subtype === "success" && structured_output`, return `SalesBriefingSchema.parse(message.structured_output)`. | Logging `Task` calls is your evidence that delegation happened. Parsing with the Zod schema validates the structured output at the boundary. |

**Key code (from the solution):**

```typescript
for await (const message of query({
  prompt: generateMessages(orchestratorPrompt),
  options: {
    allowedTools: ["Task"],
    agents: subagents,
    model: "sonnet",
    outputFormat: { type: "json_schema", schema: SalesBriefingJSONSchema },
    maxTurns: 15,
  },
})) {
  if (message.type === "result" && message.subtype === "success" && message.structured_output) {
    return SalesBriefingSchema.parse(message.structured_output);
  }
}
```

**Verify:** `npm start` in the exercise folder. Expected: no errors; three `Task` invocations logged per prospect; a briefing matching `SalesBriefingSchema`; recommendations TechCorp → "Pursue", GrowthStartup → "Nurture" or "Pursue", LocalBiz → "Pursue". The video notes the full run takes a noticeable amount of time.

**Common bugs and fixes:**

| Symptom | Likely cause | Fix |
|---|---|---|
| Orchestrator does the research itself | It was granted `WebSearch` | Set `allowedTools: ["Task"]` only |
| No subagents spawn | `Task` missing from `allowedTools`, or `agents` not passed | Add both — the video calls these "the two things" that make it multi-agent |
| Inconsistent or weak output | Vague subagent prompts | Make each prompt specific about role and responsibilities |
| Final JSON fails or is malformed | `outputFormat` schema doesn't match what the orchestrator prompt asks for | Align the prompt's description of the briefing with the schema |
| Run stops early | `maxTurns` too low for three delegations | Raise it (solution uses 15) |

**Connection to the final project.** This exercise is the project's skeleton in miniature: `AgentDefinition` records, `Task` in `allowedTools`, `agents` registration, `outputFormat` built from a Zod schema via `zodToJsonSchema(..., { $refStrategy: "root" })`, and a result loop that validates `structured_output`. The project changes three things: subagents use `model: 'inherit'`, the orchestrator also gets MCP tools (GitHub, ESLint), and the rubric asks for `safeParse` (graceful handling) rather than `parse` (throws).

### Reflection prompts

This lesson has no explicit reflection prompt. A useful self-check (**Derived answer**): *Why give the researcher its own `WebSearch` tool instead of letting the orchestrator search?* Because delegation keeps raw search results inside the subagent's context; the orchestrator receives only the distilled result, which keeps its context small and its job focused on coordination.

## Answer Key

No quiz or checkpoint questions in this lesson. The exercise's success criteria (above) serve as its check.
