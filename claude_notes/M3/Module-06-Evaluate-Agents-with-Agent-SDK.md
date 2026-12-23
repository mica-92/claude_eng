# Module 06 — Evaluate Agents Built with Claude Agent SDK

*Course: Agent Evaluation and Observability with Claude · Program: AI Engineering with Claude*

**At a glance:** 5 pages · 2 videos (2 with transcripts) · 1 exercise · 0 checkpoints · 0 reflections · answers: no quizzes

> Code for this lesson lives in the **TypeScript** repo (`cd14715-claude-code-classroom`, folder `lesson-12-evaluating-agents/`).

## Contents

- [6.1 Introduction to Evaluating Agents Built with Claude Agent SDK](#61-introduction-to-evaluating-agents-built-with-claude-agent-sdk)
- [6.2 Demo: Evaluating Agentic Systems - Tip Calculator](#62-demo-evaluating-agentic-systems---tip-calculator)
- [6.3 Exercise: Evaluating Agentic Systems - Sentiment Analysis](#63-exercise-evaluating-agentic-systems---sentiment-analysis)
- [6.4 Exercise Solution: Evaluating Agentic Systems - Sentiment Analysis](#64-exercise-solution-evaluating-agentic-systems---sentiment-analysis)
- [6.5 Module Summary](#65-module-summary)
- [Exercise & Reflection Review](#exercise--reflection-review)
- [Answer Key](#answer-key)

---

## 6.1 Introduction to Evaluating Agents Built with Claude Agent SDK

By the end of this module, you will know how to build an automated testing suite to measure and validate the performance of your agents.

You have built a powerful agent that can use tools and reason through complex tasks. But a critical question remains: how do you know if it's working correctly? How can you prove that it's reliable, not just for one test, but for thousands of different scenarios?

Imagine a customer support agent designed to process refunds. If it occasionally miscalculates the refund amount or fails to call the correct processing tool, it could lead to unhappy customers and financial errors. Simply running the agent a few times by hand is not enough to build confidence. To create production-ready applications, you need a systematic and automated way to verify their behavior.

This module introduces the fundamental practices for evaluating agentic systems. You will move beyond manual testing and learn to build a structured framework that automatically measures your agent's performance.

### Key Terms

- **Agent trace**
- **Evaluator**
- **Test case**
- **Schema**

### Learning Objectives
#### What you will learn
*   The importance of creating repeatable and scalable evaluation processes.
*   How to assess an agent's performance across different dimensions, from its internal reasoning to its final output.
*   How to build specific evaluators that check for tool usage, data formatting, and accuracy.

By learning to systematically evaluate your agents, you gain the ability to build more robust, predictable, and trustworthy AI applications. You will be able to catch errors early, measure improvements over time, and deploy your agents with confidence.

---

## 6.2 Demo: Evaluating Agentic Systems - Tip Calculator

To build reliable agents, a systematic way to measure their performance is necessary. This demonstration introduces a structured framework for evaluating an agent's behavior. A tip calculator agent is explored, and three specific evaluators are used to check its correctness, from tool usage to final output accuracy. This approach provides a clear, repeatable, and scalable method for agent assessment.

The demonstration focuses on three core evaluation tasks:
*   Verifying that the agent called the **correct tool** with the **correct parameters**.
*   Confirming that the agent's output matches a **predefined data schema**.
*   Checking the **mathematical accuracy** of the agent's calculations.

> ▶️ Run with `npm start` from the demo folder (environment: see Module 01 → Environment essentials). If you see `ANTHROPIC_MODEL is not set`, the `.env` file is missing.

<details>
<summary>🎬 Video transcript (auto-generated captions)</summary>

Welcome back. So far, we've been building agents and console logging their tool use, their schemas, all sorts of things. But we never validated if those tool uses are correct, or if that schema is respected, or if the actual response makes sense. In this lesson, that's exactly what we will do. Let me walk you through the code. Here we have our tip agent. Tip agent is one agent that we've seen before. The code for it is pretty simple. So far, it's simply a clawed agent SDK agent with a prompt, some options, an MCP server. The MCP server defines a single tool that's calculate_tip. Calculate_tip just calls the calculative function. We've seen all of this before, and it just returns the total amount per person amount. But that's not what we're here to talk about today. Here, I have my allowed tools. Again, mcp__, name of the server__, name of the tool, just makes it correct. Then we have our output format, which is following this tip analysis JSON Schema, which we defined up here. As you can see, we have our bill amount, tip percentage, tip amount, total amount, etc, and a recommendation. This is what we expect to get back from our agent. Now, let's walk through the interesting part. Here, in the response, in the messages that I get back from the agent. I check for any tool use blocks, and I push them into a trace.toolCalls array. I have a trace defined at the top. The trace only has, in my case, a tool calls array and a result. We want to check if the agent called the correct tools, and we want to check if the result followed the schema. These are two things that we will evaluate. Here I'm pushing the tool call inside a trace.toolCalls array. I just push the name, and I push the input to that tool because I also want to verify if the input is correct. Then, down here, the result of the agent, the actual structured output, is pushed into trace.result. Again, my trace has an array of tool calls and a result. Now, that's all done. Let's go inside my Index.ts file. Let me walk you through what we will actually execute. Here, I have a list of test cases. Test cases is just an array of a tip tip test case, has a bill, a tip, a split, expected tip, expected total, expected per person, and a description. I'm going to run the agent for each and every one of these, and I will make sure that the tools are called correctly. Our calculate tip tool is called correctly with the correct arguments, and the structure output is respected by the end. How do we do that? Let's go back to the index. Here in Line 22, we're just calling the analyzed tip agent that we just discussed. Down here, I have a report. The report is nothing but an aggregation of all of these evaluators running. Let's check our evaluators. If I click into run evaluators, I can see that it takes a trace, which is of type agent trace again, just an array of tool calls and a result. The test case. For that test case, we will evaluate a few things. We will evaluate if the trace for this test case is correct. Is it calling the correct tool, and is the input to that tool correct? We're checking the schema validity, if the schema validity is correct, and then, optionally, we have a calculation accuracy just to check if the math is correct. Then we check how many passed and what's the score overall. All of this code is available to you. Let's check an example of these evaluators. Let's say, evaluate tool calls. Let's check what type does. Here I have it at the top. It checks if the agent called the tip calculator tool correctly. This is the name of the expected tool. We have this in our MCP server and our tip calculator here. This is the name of the tool. Calculate tip. We have our MCP MCP__, the name of the server, which is tip calculator, and the underscore the name of the tool itself. Let me go back to my evaluators. Here we're checking if the expected tool has been called. That's number 1. The tool calls we get from the trace and trace is passed to the function. We're going to check if this has that. Now, if the length is zero, that failed because it hasn't made any tool call. Now, we check if the correct tool has been called. A tool calls that sum, and then we check if the array has at least one tool with the expected name. Then, if none is called, then we return this failed response here. To call evaluator pass is false. Then, here, we check if the correct parameters are provided. Not only do we check if the tool name is correct, we also check if the parameters are correct. This is the input. We're checking if it doesn't have a bill amount, and it doesn't have a tip percentage; that's the wrong parameters. Again, we fail the test or the evaluation. Here, we're checking if the parameters match the test case, if no match is found, again, we fail the test. Then lastly, we return that the tool call evaluator has passed because all of these don't match, which means we haven't failed. I'm calling this tool with the correct number of parameters and with the correct parameters. That's one of my evaluators. I can walk you through a second one that just evaluates the scheme of validity. We give it a trace, we get the result from the trace. If there is no result, obviously, that failed. Then we safe parse this result here. If it doesn't succeed, the Zod safe parse doesn't succeed, which means that failed again. Then we have a few checks here. All required fields are present and valid. We fail if the score is less than one, and then otherwise, we just pass the schema validator. Those are my evaluators here. Let's run this agent. All this code is available to you, so you can inspect it at your own time. Let's run this code and see what happens: npm run start. We're starting the evaluation. This is our first test. Standard 15% tip, no splits. We're going to check if the inputs are correct. We're going to check if the schema is respected, and we're going to check if the mathematical logic is actually correct. These are the evaluator results. Pass the tool call evaluator correctly called this tool, which means one of those objects inside the tool calls array has that name. Schema validity: all schema fields are valid. Calculation accuracy is also correct here. Then there is another case, and then there is another case. For all of these cases, all the evaluators have passed for my agent. We run three tests, we passed three tests. The score is 100%. That's an introduction of how you evaluate agents in Claude Agents SDK. In the wild in production, there are tools to do this. The frameworks usually come with their own tracing, but it's very helpful to know how those tracing tools actually work under the hood.

</details>

> 📁 **Code:** `lesson-12-evaluating-agents/demo` · [GitHub](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-12-evaluating-agents/demo)

#### Running the evaluation

Once the setup is complete, the agent and the evaluators can be run with a single command.

```bash
npm start
```

The script will execute the agent against a series of predefined test cases. For each case, it will display the agent's output and a report from the evaluators, concluding with a final summary of the agent's overall performance.

#### Understanding the evaluation framework

The evaluation process relies on a few components working together: capturing a trace of the agent's work, defining a standard structure for evaluation results, and creating a set of test cases to check against.

##### The agent trace

To evaluate an agent, it is first necessary to know what it did. An **agent trace** is a log of the agent's significant actions. For this tip calculator agent, the trace captures two important pieces of information: the tool calls it made and the final structured result it produced.

The `AgentTrace` interface defines this structure:
```typescript
export interface AgentTrace {
  toolCalls: Array<{ name: string; input: Record<string, unknown> }>;
  result: TipAnalysis | null;
}
```
By capturing this data, the agent's internal decision-making process can be analyzed, not just its final answer.

##### The evaluator structure

To keep the evaluation process organized and consistent, each evaluator returns an object with a standard format. This ensures that results from different evaluators can be easily combined and reported.

The `EvaluatorResult` interface includes:
*   `name`: The name of the evaluator.
*   `passed`: A boolean indicating if the test passed.
*   `score`: A number from 0 to 1, allowing for partial credit.
*   `details`: A human-readable string explaining the outcome.

```typescript
interface EvaluatorResult {
  name: string;
  passed: boolean;
  score: number;
  details: string;
}
```

##### The test cases

Evaluations require a source of truth. **Test cases** provide specific inputs and the corresponding expected outcomes. The agent's performance is measured against these known-good examples.

Here are the test cases used in this demo:

| Bill | Tip % | Split | Expected Tip | Expected Total |
|------|-------|-------|--------------|----------------|
| $50 | 15% | 1 | $7.50 | $57.50 |
| $120 | 20% | 4 | $24.00 | $144.00 |
| $85.50 | 18% | 2 | $15.39 | $100.89 |

#### A closer look at the evaluators

This demonstration uses three distinct evaluators, each responsible for checking a different aspect of the agent's behavior.

| Evaluator | What It Checks | Partial Scores |
|---|---|---|
| **Tool Call Evaluator** | Did the agent call the correct tool with the correct parameters? | Yes, score varies based on the type of error. |
| **Schema Validity Evaluator** | Does the agent's final output conform to the Zod schema? | Yes, score is based on the proportion of valid fields. |
| **Calculation Accuracy Evaluator** | Do the numerical results match the expected values? | Yes, score is based on the proportion of correct calculations. |

##### Tool call evaluator

This evaluator confirms that the agent properly interacted with its tools. It checks four things in sequence:
1.  Was at least one tool called?
2.  Was the *correct* tool (`calculate_tip`) called?
3.  Were all required parameters (`billAmount`, `tipPercentage`) included?
4.  Did the values for the parameters match the inputs from the test case?

A failure at any step results in a failing grade with a partial score, providing insight into the specific error.

##### Schema validity evaluator

An agent that produces unpredictable output is unreliable. This evaluator ensures the agent's final result adheres to the predefined `TipAnalysisSchema` defined with Zod. It performs a `safeParse` operation and then checks that all fields in the output are present and have the correct data types. The score is calculated as the ratio of valid fields to the total number of fields, allowing for partial credit.

##### Calculation accuracy evaluator

The final and most straightforward evaluator checks if the agent's math is correct. It compares the `tipAmount`, `totalAmount`, and `perPersonAmount` from the agent's output to the expected values in the test case. A small tolerance is included to account for potential floating-point rounding differences.

#### The evaluation process

The `index.ts` file acts as the runner for the entire evaluation. Its logic is simple and effective:

1.  It iterates through each `TipTestCase` defined in `types.ts`.
2.  For each test case, it calls the `analyzeTip` function to run the agent and capture the `AgentTrace`.
3.  It passes the `AgentTrace` and the `TipTestCase` to the `runEvaluators` function.
4.  The `runEvaluators` function executes all three evaluators and compiles their results into a single `EvaluationReport`.
5.  Finally, the script prints the detailed report for each test case and a summary of the overall performance across all tests.

#### Summary

This demonstration illustrates a powerful and adaptable pattern for evaluating agentic systems. By capturing a trace of the agent's actions and running a suite of focused evaluators against predefined test cases, an agent's behavior can be systematically assessed. This method allows for verification that the agent uses tools correctly, produces outputs in the right format, and delivers accurate results. This framework can be extended to evaluate any agent by defining the appropriate test cases and custom evaluators for a specific application.

---

## 6.3 Exercise: Evaluating Agentic Systems - Sentiment Analysis

In this exercise, you will build a set of automated evaluators to assess the performance of a sentiment analysis agent. You are provided with a complete agent, a custom tool, and a testing framework. Your task is to implement the evaluation logic. This process is crucial for ensuring that agentic systems are reliable, accurate, and function as intended.

### Goal

Your goal is to implement three distinct evaluators in TypeScript to verify an agent's tool usage, output structure, and analytical accuracy against a predefined set of test cases.

### Project Overview

> 📁 **Code:** `lesson-12-evaluating-agents/exercise/starter` · [GitHub](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-12-evaluating-agents/exercise/starter)

The starter code contains a complete sentiment analysis application. Take a moment to familiarize yourself with the project structure.

-   `src/sentiment-agent.ts`: Contains the agent logic. It captures a *trace* of its execution, including tool calls and the final result, which is essential for evaluation.
-   `src/sentiment-tool.ts`: A custom tool provided to the agent for analyzing sentiment.
-   `src/types.ts`: Defines the Zod schemas for the agent's structured output and the test cases you will use for evaluation.
-   `src/index.ts`: The main script that runs the agent against each test case and executes your evaluators.
-   `src/evaluators/index.ts`: **This is the file you will modify.** It contains the boilerplate and `TODO` comments for the three evaluators you need to build.

### Your Implementation Tasks

Navigate to `src/evaluators/index.ts` and implement the logic for the three functions described below. Each function should return an `EvaluatorResult` object, which includes a `passed` status, a `score` from 0 to 1, and descriptive `details`.

#### 1. Tool call evaluator

In the `evaluateToolCall` function, you will verify that the agent used its tools correctly. A reliable agent should consistently call the right tool with the correct parameters.

-   Confirm that the agent made at least one tool call.
-   Check that the name of the tool called was `mcp__sentiment-analyzer__analyze_sentiment`.
-   Verify that the `text` parameter was included in the tool call's input.

#### 2. Schema validity evaluator

In the `evaluateSchemaValidity` function, you will ensure the agent's output conforms to the expected structure. This is critical for applications that rely on predictable, machine-readable data.

-   Confirm that the agent produced a final result.
-   Use the provided `SentimentAnalysisSchema.safeParse()` method to validate the structure of the agent's output.
-   Ensure all required fields (`text`, `sentiment`, `confidence`, `keywords`, `explanation`) are present and correctly typed.

#### 3. Accuracy evaluator

In the `evaluateAccuracy` function, you will measure whether the agent's analysis is correct. This evaluator assesses the quality of the agent's reasoning and final answer.

-   Compare the `sentiment` value in the agent's result with the `expectedSentiment` from the test case.
-   Assign a full score (1) for a correct match.
-   Consider giving partial credit if the agent's answer is "neutral" when the expected sentiment was "positive" or "negative," as this is a less severe error than a direct contradiction.

### Success Criteria

Your implementation is successful when you run `npm start` and the output shows that:

-   All five test cases are executed.
-   The **Tool Call Evaluator** passes for all test cases.
-   The **Schema Validity Evaluator** passes for all test cases.
-   The **Accuracy Evaluator** passes for all test cases.

### Key Terms

- **Evaluator**: A function or system designed to automatically assess a specific aspect of an AI agent's performance, such as its accuracy, tool use, or output format.
- **Agent Trace**: A record of an agent's execution path, capturing key events like tool calls, inputs, and final outputs. This data is used as input for evaluators.
- **Zod Schema**: A declaration that defines the structure and data types of an object, used here to validate the agent's structured JSON output.

### Summary

Completing this exercise provides hands-on experience in building an essential component of a robust agentic system: an evaluation suite. By implementing evaluators for tool use, schema adherence, and accuracy, you learn how to programmatically verify and measure an agent's behavior. This automated approach is fundamental for maintaining quality, catching regressions, and building trust in AI applications.

> ▶️ Run with `npm start` in `exercise/starter`. Before you implement anything, each evaluator prints "Not implemented"; re-run after each task to see progress.

---

## 6.4 Exercise Solution: Evaluating Agentic Systems - Sentiment Analysis

This solution demonstrates how to build and evaluate a sentiment analysis agent. It shows how a complete evaluation system is structured, from capturing agent actions to running automated checks and generating a performance report. This approach provides a repeatable and structured way to measure agent quality.

#### Project structure and setup

> 📁 **Code:** `lesson-12-evaluating-agents/exercise/solution` · [GitHub](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-12-evaluating-agents/exercise/solution)

The project is organized to separate concerns. The agent, tool, data types, and evaluators each have their own file.

```javascript
src/
├── sentiment-tool.ts    # Custom tool for sentiment detection
├── types.ts             # Zod schemas and test case definitions
├── sentiment-agent.ts   # Agent that uses the tool and captures a trace
├── index.ts             # Evaluation runner that executes tests
└── evaluators/
    └── index.ts         # The three evaluator functions
```

Before running the solution, the environment variables need to be set up.

1.  Copy the example environment file:

```bash
    cp .env.example .env
```

2.  The `.env` file requires the `ANTHROPIC_MODEL`. The API key and base URL are pre-configured in the workspace.

<details>
<summary>🎬 Video transcript (auto-generated captions)</summary>

Welcome back. In the exercise, you were given a task to build some evaluators. We had the sentiment analysis agent with a sentiment analysis tool provided, and your task was to implement the evaluators for that agent. You were given the tool with the server, you were given the types, you were given the actual agent, and your task was to implement the evaluators for that agent. Let's walk through the code for the solution. Now here, starting with my sentiment agent. This is the agent you were given. It's a simple Claude-agent-sdk agent that incorporates most of what we studied so far. We have our prompt, we have our options just to model MCP servers, which is basically our sentiment analysis tool server. If I go into that, you can see that it has a single tool to analyze sentiment, which calls a detect sentiment function. Again, the reason why we have it as a separate function is because it's easy to unitize it. Now here, we have some logic that detects a sentiment, whether it's positive, negative, or neutral. Let's go back to our agent. We allow the sentiment analyzer server analyze sentiment tool, and then we have an output format that we expect this agent to output. It follows this JSON schema that we have defined here. Text, sentiment, confidence, and some keywords, an explanation of why this sentiment was detected. If I go back to my agent. Here, the interesting part, again, I'm looking for the tool calls of this agent. I have a trace object defined at the top. It has two properties. The first one is a tool calls array, where we will push, like we're doing here, any tool call that's been made for that agent or by that agent, and then we will push the result of that agent. Your task was to build the evaluators to check if the agent called the correct tool and if the result matches the scheme. Here we just pushed the name of the tool and the input to that tool, and you also needed to build an evaluator to check if the tool call was called with the correct inputs. Here in line 90, we push the actual structured output result into the trace. This was all provided code for you. Now let's look at the evaluators that you were supposed to build. Here, evaluator number 1 is a tool call evaluator. This checks if the agent called the sentiment analysis tool correctly. On line 37, we have the name of the tool that we expect. Our task is to rate code to check if that tool calls array that we defined in the trace has that tool called. If the length is zero, which means it didn't call any tools, we fail. We check here if any or some of the tools called by the agent is that expected tool, which is this one. Then here, we also fail the evaluation if the parameters were not provided correctly. We check if it has a text input, if it doesn't, failed. Otherwise, we pass the tool call evaluate. The second evaluator is the schema validity evaluator. Here we check if the result in that trace, first exists. Second, it validates against the Zod schema. And third, since we already have all the fields, we check if all the fields are present. If not, we fail. If they are present, and everything else checks out, then we pass the eval. Here the accuracy. We check what the agent told us, the result of the agent is actually accurate. It's correct and matches what we expect. If there's no result, we fail there. Otherwise, if the actual sentiment is the expected sentiment, which every test case you're given has an expected sentiment, which could be either positive, negative or neutral. If that is indeed what the agent detected, then we correctly classify the sentiment, and we pass the eval. We give it partial credit if the expected is positive, negative, but the agent detected neutral. We partially pass that. Otherwise, we fail. We run all of these evaluators on our agent to check what the result is. Let's run the code. In the terminal. We run npm run start. Here you can see that our agent is running and he is testing the strongly positive review. I absolutely love this product best purchase ever. The expected outcome here is that the classifier should classify it as positive. Detect it is positive with a 0.95 confidence. The keywords here absolutely love best ever. Passes all the evaluation tests that we have. Then for the negative review, also passes all the evals. Here for the neutral one, this is simple keyword matching, by the way, it's not a sophisticated evaluator. Just checks if those keywords exist in the agent response. Here we have a neutral with 0.75 confidence again, past all the evals, and it will run for all of our test cases that we have. Hope that makes sense. That is how evaluators work on a very high level. Most of these frameworks, again, that you use to build agents have their own eval frameworks built in, that have their own tracing, but it's very helpful to know how these things sort of work under the hood.

</details>

---

## 6.5 Module Summary

You can now build and implement a systematic evaluation framework to measure the performance of an agentic system.

Congratulations on completing this module. You have invested your time in learning one of the most critical skills for creating reliable and trustworthy AI applications: automated evaluation. Moving from theory to hands-on implementation is a significant step, and you have successfully navigated it.

### What You Learned

You are now equipped to move beyond simply building agents that *work* and can now build agents you can *prove* work correctly. You have learned to capture an **agent trace**, *a record of an agent's actions during a task*, and write focused **evaluators**, *functions that assess specific aspects of an agent's performance*. These evaluators programmatically check if an agent:
*   Calls the correct tools with the correct parameters.
*   Produces output that conforms to a predefined data **schema**, *a formal definition of the structure of data*.
*   Delivers an accurate and correct final answer.

#### Apply what you have learned

Consider an agent you might build for a personal project, such as one that helps organize your notes or summarizes news articles. Before using it regularly, you can apply the evaluation pattern from this module. Create a few **test cases**, *specific inputs and their corresponding expected outputs*, to verify the agent's correctness. This practice will solidify your skills and give you confidence in your creation.

The ability to systematically test and validate AI behavior is what separates simple prototypes from professional, production-ready systems. You have established a strong foundation for building high-quality agents. Keep applying this disciplined approach, and continue to build with confidence.

### Key Terms

- **Agent trace**: A record of an agent's execution path, capturing key events like tool calls, inputs, and final outputs. This data is used as input for evaluators.
- **Evaluator**: A function or system designed to automatically assess a specific aspect of an AI agent's performance, such as its accuracy, tool use, or output format.
- **Test case**: A specific input and a corresponding expected output used to verify the correctness of a system.
- **Schema**: A formal definition of the structure of data. In this context, it defines the expected format of the agent's output.

---

## Exercise & Reflection Review

### Exercise — Sentiment Analysis Evaluators (`lesson-12-evaluating-agents/exercise/starter`)

**Goal.** Implement three evaluators in `src/evaluators/index.ts`. Each returns an `EvaluatorResult` with `name`, `passed`, a `score` from 0 to 1, and `details`.

**Steps and why:**

1. **`evaluateToolCall(trace, testCase)`:**
   - fail if `trace.toolCalls` is empty;
   - fail if no call is named `mcp__sentiment-analyzer__analyze_sentiment`;
   - fail if that call has no `text` input;
   - otherwise pass.
   - *Why:* this is a single-step check on tool use, judged on the trace rather than the final answer.
2. **`evaluateSchemaValidity(trace)`:**
   - fail if there is no `trace.result`;
   - run `SentimentAnalysisSchema.safeParse(result)`;
   - confirm `text`, `sentiment`, `confidence`, `keywords`, and `explanation` are all present and correctly typed.
   - *Why:* this is quality control on output format. `safeParse` returns a result instead of throwing, so the evaluator can report.
3. **`evaluateAccuracy(trace, testCase)`:**
   - full score if `result.sentiment === testCase.expectedSentiment`;
   - **partial credit** if the agent said `neutral` while the expected value was positive or negative (a less severe miss than a contradiction);
   - otherwise fail.

**Derived sketch** (my own code following the solution video's description; the course does not show the code or the partial-credit value):

```typescript
const EXPECTED_TOOL = "mcp__sentiment-analyzer__analyze_sentiment";

export function evaluateToolCall(trace: AgentTrace): EvaluatorResult {
  if (trace.toolCalls.length === 0)
    return { name: "Tool Call", passed: false, score: 0, details: "No tool calls" };
  const call = trace.toolCalls.find(c => c.name === EXPECTED_TOOL);
  if (!call)
    return { name: "Tool Call", passed: false, score: 0, details: "Expected tool not called" };
  if (!("text" in call.input))
    return { name: "Tool Call", passed: false, score: 0.5, details: "Missing text param" }; // score choice is mine
  return { name: "Tool Call", passed: true, score: 1, details: "Correct tool and params" };
}
```

**Verify.** Run `npm start`. All five test cases should run, with the Tool Call, Schema Validity, and Accuracy evaluators passing on every case.

**Common bugs (derived):**

| Symptom | Fix |
|---|---|
| The tool evaluator always fails | Compare against the full MCP-prefixed name, not `analyze_sentiment`. |
| A schema failure crashes the run | Use `safeParse` rather than `parse`. |
| A neutral-vs-positive miss scores 0 | Add the partial-credit branch. |
| The exercise mentions `claude-3-5-sonnet-20240620` as an example `ANTHROPIC_MODEL` | That is an old model ID. Use one listed in Module 01 (verify against current docs). |

**Connection to the final project:** the Python systems apply the same evaluation pattern at larger scale. Recorded test suites act as test cases with reference data. Validators, reviewers, and integration checks are evaluators. Routing decisions and calibration reports are the evaluation reports you'll cite in your brief.

---

## Answer Key

This lesson has no quizzes or checkpoints.
