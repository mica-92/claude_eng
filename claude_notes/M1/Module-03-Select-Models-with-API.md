# Module 3 — Select Claude 4 Models with Claude API

> **Course:** AI Engineering with Claude (Udacity) › Harness Engineering with Claude and Claude Code · Lesson 3 of 16  
> **Source:** learner's HTML export of the lesson pages. No personal data was present.

**At a glance:** 5 pages · 1 video transcript(s) · 1 video(s) without transcript · 2 exercise(s) · no checkpoint questions

## Contents

*Screen times aren't included in the export, so pages are listed in course order.*

1. [Introduction to Selecting Claude 4 Models with Claude API](#1-introduction-to-selecting-claude-4-models-with-claude-api)
2. [Demo: Claude Model Selection](#2-demo-claude-model-selection)
3. [Exercise: Claude Model Selection](#3-exercise-claude-model-selection)
4. [Exercise Solution: Claude Model Selection](#4-exercise-solution-claude-model-selection)
5. [Module Summary](#5-module-summary)
6. [Exercise & Reflection Review](#exercise--reflection-review)
7. [Answer Key](#answer-key)

---

## 1. Introduction to Selecting Claude 4 Models with Claude API

You are ready to move beyond one-size-fits-all AI and start building smarter, more efficient applications. In the real world, not all problems are created equal. Some require instant, simple answers, while others demand deep, careful thought. Using the most powerful AI model for every single task is not just inefficient—it can be expensive and slow.

This module introduces a more strategic approach. You will learn how to choose the right tool for the job.

#### Why model selection matters

Imagine you are building an automated customer support system that needs to handle thousands of requests.

-   A simple password reset request should be handled instantly and cheaply.
-   A complex billing inquiry needs more careful analysis.
-   A critical, system-wide outage report requires the most advanced reasoning to understand the impact and suggest a plan.

By intelligently matching the task's complexity to the right model, you can create a system that is fast, powerful, and cost-effective. This is the foundation for building professional-grade AI solutions that can operate at scale.

#### What you will learn

In this module, you will be introduced to the Claude 3 model family. You will explore how each model—*Haiku*, *Sonnet*, and *Opus*—has unique strengths, much like a team of specialists. You will learn to identify the complexity of a task and select the model best suited for it.

## 2. Demo: Claude Model Selection

In this demonstration, you will explore how to select the most appropriate Claude model for different tasks. Choosing the right model is a critical skill for balancing performance, speed, and cost in your applications.

You will work with a scenario involving a weather notification service that processes thousands of alerts daily. Some alerts are simple updates that require fast, inexpensive processing, while others are severe warnings that need more detailed analysis. This demo shows how to use the Claude 3 model family—Haiku, Sonnet, and Opus—to handle these different levels of complexity efficiently.

### Key Terms

- **Haiku**: The fastest and most compact model, designed for near-instant responsiveness and simple tasks like classification or routing.
- **Sonnet**: A balanced model that offers a strong combination of performance and speed, suitable for the majority of enterprise workloads like data extraction and analysis.
- **Opus**: The most powerful model, designed for highly complex, multi-step reasoning and tasks requiring deep analysis and understanding.

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

Welcome to the first demo of this course. In this demo, we will build a weather notification service that processes thousands of large daily and needs to classify them. Some are simple, some are more complex, some require reasoning, etc. We will use Claude to do that. Now, before we begin, I want to talk to you about the different flavors of Claude that exist.

There's Claude Haiku, there is Claude Sonnet, and there is Claude Opus. What do these mean? Claude Haiku is our cheapest and fastest model. The price, four million token is about $1. If you compare with Sonnet, that's $3, and then four Opus, that's $5 four million tokens in input, and then for output, that's $5, $15, and $25, respectively.

Haiku is fast and cheap. Sonnet is the most balanced, the one you would use day-to-day. Opus is the most capable, the one that has reason in baked in, the one that accepts an effort parameter could be low, medium or high, depending on how much you want this model to work. The second file I want to talk about is sample-alert.ts. This is where I have some weather alerts.

Some are simple, like the temperature, sunny skies, light breeze, a moderate alert, that severe thunderstorm, some more details in there. Then I have a complex alert, which is something like multihazard, weather advisory, complex weather system approach, and things like that that we want to analyze. Now, for each of these, we will use a different model. We will use Haiku for the simple one, we will use s on it for the moderate one, and we'll use this for the more complex one, and we will see and compare how these models fit. In my index.ts here, again, a weather service, the first thing I will do after importing dick and fig is initialize my Anthropic line.

This is your entry point to Anthropic model APIs. The only thing you need to make this work is the Anthropic API key, which comes bundled in with your work space, so you don't really need to do anything extra there. Second thing I want to define is this function in line 28, which is callClaude. This is basically just a wrapper around what the API gives you. These lines here are what the API actually is.

The raw response would be client or message just create, and you'd pass in a model, you'd pass in the Max tokens just to control the amount of tokens that the model uses, a system prompt, and the message history. So far, straightforward. What we do is we add a start and end timer just to time the response, how long it takes for each model, and we add a cost calculator with a helper function called calculate cost. Takes the input tokens output tokens, and based on the price we saw earlier and the model, we estimate the cost of the operation. We return all of that.

Now, what I want to do is test d function or test the models by calling this function. The first test will be Haiku. The second test will be Sonnet, and the third test will be Opus. For Haiku, I have a very simple system prompt here in line 64. It's just classify whether it's low, medium, high or critical.

Then I'll call the callClaude function with Haiku as the model ID, the system prompt, which we just saw and a simple alert. I'll log the result. I'll log the stats as well, using a helper function that I have in my helper.ts. I'll do the same for Sonnet, and I'll do the same for Opus. For Sonnet, I have a slightly different system prompt here, and I have a slightly different system prompt for Opus as well.

Then we will compare how each of these reasons about and analyzes our alerts. Now let's run this. To run this, first navigate to your demo folder, Lesson 1 model selection into demo, and then NPM run start. Here a couple of things jump out straightaway, that Haiku already finished. Haiku is extremely fast.

It's perfect for simple tasks. Let me just scrawl back to it. It took less than two seconds to analyze the simple warning, used about 140 tokens, and a fraction of $1 here in cost. Now, for Sonnet, Sonnet is also pretty straightforward. It's also fast in a way.

Slower than Haiku, but fast on the grand scheme of things. Now, as you can see, there's more detail. There's more in depth analysis going on here with Sonnet. It took about 5.7 seconds. Used about 350 tokens.

Again a fraction of $1, but considerably more than Haiku. In Step 3, we call Opus for complex reasoning. As you can see here, the nature of the response or the level of detail on the level of depth in the response, the phase by phase timeline, the risk assessment, the recommendations, you see Opus is clearly the more capable model of the three. It's also significantly slower than the other two. Took about 20 seconds in my test here about 1,000 tokens, again, a fraction of $1, but significantly more than Haiku and Sonnet.

That is model selection in action. The idea is to match your task with the flavor of Claude that you want to use. If you want reasoning, you use Opus. For day-to-day more balanced model, you use Sonnet, and for quick and easy solution to problems, you would use Haiku.

</details>

Access the workspace from the Cloud Resources tab and navigate to the `lesson-01-model-selection/demo` folder to find the demo code. If you want to run the code locally, you can also find it on GitHub [here](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-01-model-selection/demo).

## 3. Exercise: Claude Model Selection

In this exercise, you will apply your knowledge of the Claude model family—Haiku, Sonnet, and Opus—to a practical scenario. You will build a support ticket classification system that intelligently routes requests to the appropriate model based on the complexity of the task.

This hands-on activity will help you understand the trade-offs between model performance, cost, and latency.

Access the workspace from the Cloud Resources tab and navigate to the `lesson-01-model-selection/exercise/starter` folder to find your starter code. If you want to run the code locally, you can also find it on GitHub [here](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-01-model-selection/exercise/starter).

### Exercise Goal

Your goal is to complete a pre-built Node.js application that classifies support tickets. You will implement four functions, each designed to test a different model's capabilities for tasks of varying complexity. By the end, you will have a clear comparison of how Haiku, Sonnet, and Opus perform on the same task.

### Requirements

To complete this exercise, you will need the following:

-   **Starter files**: All necessary files are provided in the `exercise/starter/` directory. The primary file you will edit is `src/classifier.ts`.
-   **Node.js environment**: Ensure you have Node.js and npm installed.
-   **Anthropic API Key**: Your `ANTHROPIC_API_KEY` must be configured. In some learning environments, this is pre-configured. For local development, you will need to set this in a `.env` file.

### Setup and Authentication

1.  Navigate to the root directory of the repository and install the necessary dependencies by running `npm install`. This command installs packages for all exercises in a shared `node_modules` folder.
2.  For local development, create a `.env` file by copying the `.env.example` file. Add your `ANTHROPIC_API_KEY` to this file.

### Instructions

Open the `exercise/starter/src/classifier.ts` file. Your task is to complete the `TODO` sections within the four test functions. The application logic, helper functions, and sample data are already provided for you.

#### Helper files

Familiarize yourself with these provided files:

-   **`src/sample-tickets.ts`**: Contains sample support tickets labeled `simple`, `moderate`, and `complex`.
-   **`src/models.ts`**: Defines the model IDs and pricing information for Haiku, Sonnet, and Opus.
-   **`src/helpers.ts`**: Provides utility functions like `calculateCost()` and `displayComparison()` to help you analyze the results.

#### Step 1: implement the testHaiku() function

Use the Claude Haiku model for a simple classification task.

-   **Task**: Write a system prompt that instructs the model to classify a support ticket's priority. The only valid outputs are "LOW", "MEDIUM", "HIGH", or "URGENT".
-   **Model**: Use **Haiku** for its speed and low cost.
-   **Input**: Use the `simple` ticket from `sample-tickets.ts`.
-   **Action**: Complete the `callClaude()` function call and use `logStats()` to display the results.

#### Step 2: implement the testSonnet() function

Use the Claude Sonnet model for more detailed analysis.

-   **Task**: Create a system prompt to analyze a ticket and extract four pieces of information: priority level, issue category, key details, and a recommended action.
-   **Model**: Use **Sonnet** to balance performance and cost.
-   **Input**: Use the `moderate` ticket.
-   **Action**: Complete the `callClaude()` function call and display the structured output along with the performance stats.

#### Step 3: implement the testOpus() function

Use the Claude Opus model for a complex reasoning task.

-   **Task**: Design a system prompt that asks the model to act as a senior support manager. The model should provide a comprehensive analysis including an issue summary, root cause hypothesis, impact assessment, and a prioritized action plan.
-   **Model**: Use **Opus** for its advanced reasoning capabilities.
-   **Input**: Use the `complex` ticket.
-   **Action**: Complete the `callClaude()` function call to get a detailed response and log the results.

#### Step 4: implement the testCompare() function

Compare the performance of all three models on the same task.

-   **Task**: Write a system prompt that asks for a simple analysis: priority, main issue, and one recommended action.
-   **Model**: Call the API using **Haiku, Sonnet, and Opus** in succession.
-   **Input**: Use the `moderate` ticket for all three calls.
-   **Action**: Store the results from each call in an array. Use the `displayComparison()` helper function to see a side-by-side table of each model's time, token usage, and cost.

### Run Your Code

To run the exercise, navigate to the exercise directory (`lesson-01-model-selection/exercise/starter`) in your terminal and run:

```bash
npm start
```

As you complete each step, uncomment the corresponding function call in the `main()` function within `classifier.ts` to see your output.

### Success Criteria

You have successfully completed the exercise when your script runs without errors and:

-   The `testHaiku()` function correctly outputs a single priority level.
-   The `testSonnet()` function outputs a structured analysis of the moderate ticket.
-   The `testOpus()` function provides a detailed, multi-part plan for the complex ticket.
-   The `testCompare()` function displays a formatted table comparing the latency, token count, and cost for all three models.

### Summary

This exercise demonstrates the importance of strategic model selection. By matching the model to the task's complexity, you can build applications that are both effective and cost-efficient. You saw how **Haiku** is excellent for fast, simple tasks, **Opus** is best for complex reasoning, and **Sonnet** offers a strong balance for a wide range of common business tasks. This approach, known as *intelligent model routing*, is a fundamental skill for developing powerful and scalable AI solutions.

## 4. Exercise Solution: Claude Model Selection

This solution explains an exercise designed to show how to choose the right Claude model for different tasks. It shows how **Haiku**, **Sonnet**, and **Opus** are applied to customer support tickets of varying complexity, demonstrating the trade-offs between speed, cost, and reasoning ability.

#### Exercise scenario

Imagine building a system to help a support team manage thousands of tickets daily.
*   *Simple tickets*, like password resets, need to be classified and routed quickly and cheaply.
*   *Moderately complex tickets*, like billing issues, require some analysis to extract key details.
*   *Highly complex tickets*, like enterprise-level outages, demand deep reasoning and a comprehensive action plan.

The goal is to use the best model for each job to maintain high quality while optimizing costs.

> 🎬 *Video on this page has no transcript in the export — any content taught only in the video is not captured here.*

Access the workspace from the Cloud Resources tab and navigate to the `lesson-01-model-selection/exercise/solution` folder to find the solution code. If you want to run the code locally, you can also find it on GitHub [here](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-01-model-selection/exercise/solution).

#### Getting started

Before running the solution, the project environment must be set up.

##### Project setup

1.  Navigate to the repository's root directory in a terminal.
2.  Install the necessary Node.js dependencies by running the following command:

```bash
    npm install
```

##### Authentication

This project requires an Anthropic API key to run.

-   In the provided Vocareum lab environment, the **ANTHROPIC\_API\_KEY** is already configured.
-   If running this on a local machine, create a `.env` file and add an API key.

#### Solution walk-through

The solution code is organized into four steps, each demonstrating a different aspect of model selection. The main logic is in the `src/classifier.ts` file. The code snippets use a helper function named `callClaude` which handles the API interaction, sending the prompt and ticket content to the specified Claude model.

##### Step 1: Using Haiku for simple classification

For simple requests, speed and low cost are the most important factors. The first ticket, `TICKETS.simple` from `src/sample-tickets.ts`, is a basic password reset request.

The task is to classify its priority. A simple **system prompt** instructs the model to return only a priority level.

```typescript
// From testHaiku()
const system = `Classify support ticket priority as: LOW, MEDIUM, HIGH, or URGENT. Respond with only the level.`;

const result = await callClaude("haiku", system, TICKETS.simple);
```

**Haiku** is the best choice here because it is the fastest and most cost-effective model. It can handle simple classification tasks like this easily, providing a quick response that can be used for **automated routing** to the correct support queue or a self-service option.

##### Step 2: Using Sonnet for detailed analysis

The second ticket, `TICKETS.moderate`, is a moderate billing issue. This requires more than just classification; it requires extracting specific information.

The system prompt asks the model to analyze the ticket and pull out key details and a recommended action.

```typescript
// From testSonnet()
const system = `Analyze the support ticket. Extract:
                  1. Priority level
                  2. Issue category
                  3. Key details
                  4. Recommended action

                  Be concise.`;

const result = await callClaude("sonnet", system, TICKETS.moderate);
```

**Sonnet** provides a great balance of performance and cost. It is more capable than Haiku and can handle structured data extraction and analysis, making it a reliable choice for the majority of production workloads.

##### Step 3: Using Opus for complex reasoning

The final ticket, `TICKETS.complex`, is a complex, multi-part problem from an enterprise customer. This ticket is high-stakes and requires sophisticated reasoning to understand interconnected issues and create an action plan.

The system prompt assigns the model the persona of a senior support manager and asks for a detailed breakdown, including a root cause hypothesis and impact assessment.

```typescript
// From testOpus()
const system = `You are a senior support manager. Provide:
                  1. Issue summary
                  2. Root cause hypothesis for each issue
                  3. Impact assessment (business, technical)
                  4. Prioritized action plan

                  Think through each element carefully.`;

const result = await callClaude("opus", system, TICKETS.complex);
```

**Opus** is the most powerful model and is best suited for this task. Its advanced reasoning capabilities allow it to handle complexity, understand nuance, and generate comprehensive, high-quality responses that are critical for resolving urgent, high-impact problems.

##### Step 4: Comparing all models side-by-side

To make the trade-offs clear, the final step runs all three models on the same moderate ticket. This direct comparison highlights the differences in speed, token usage, and cost for the exact same task. An output table clearly displays these differences.

This demonstrates that while Opus *can* handle a moderate task, using Sonnet or even Haiku is far more efficient.

#### Running the solution

To see the output for all four steps, run the start script from the exercise directory:

```bash
npm start
```

The output from each step will print to the console, including the model's response, processing time, token count, and calculated cost.

#### Summary

This exercise solution shows the importance of matching the model to the task. By creating a tiered approach—using Haiku for simple tasks, Sonnet for standard ones, and Opus for complex challenges—it is possible to build powerful and efficient applications. This strategy, often called *model routing*, significantly reduces operational costs and improves response times without sacrificing quality where it matters most.

##### Common mistakes to avoid

-   **Using one model for all tasks**: Avoid defaulting to Opus for simple tasks like classification. This is unnecessarily expensive and slow.
-   **Underestimating task complexity**: Do not use a less powerful model like Haiku for tasks requiring deep reasoning or analysis, as the output quality will likely be insufficient.
-   **Ignoring system prompts**: A well-crafted system prompt is essential for guiding the model to produce the desired output format and quality, regardless of which model is chosen.

## 5. Module Summary

You have now practiced the essential skill of selecting the right AI model for a specific task. Congratulations on completing this module. You invested your time to understand not just *how* to use different models, but *why* choosing the right one is so important for building effective and efficient applications.

#### What you accomplished

Through hands-on practice, you explored the unique strengths of the Claude 3 model family. You learned to match each model to tasks of varying complexity, from simple classification to deep, multi-step reasoning. You practiced this by:

*   Using **Haiku** for fast, simple tasks like classifying a basic weather update.
*   Applying **Sonnet** for more detailed analysis, such as extracting key information from a severe weather warning.
*   Leveraging **Opus** for complex, multi-step reasoning to analyze a multi-hazard advisory with historical context.

With this knowledge, you can now design systems that are both powerful and resourceful. You’ve seen how to build an intelligent weather alert system that uses the fastest model for simple updates and the most powerful model for complex analysis, saving time and operational costs.

### Key Terms

- **Haiku**: The fastest and most compact model, designed for near-instant responsiveness and simple tasks like classification or routing.
- **Sonnet**: A balanced model that offers a strong combination of performance and speed, suitable for the majority of enterprise workloads like data extraction and analysis.
- **Opus**: The most powerful model, designed for highly complex, multi-step reasoning and tasks requiring deep analysis and understanding.

---

## Exercise & Reflection Review

*Study notes written for this kit. They explain the exercises step by step, give the reasoning behind each design choice, list the pitfalls, and offer **derived** answers to the reflection prompts (the course gives no official answers for reflections).*

### Exercise: Claude Model Selection (support-ticket classifier)

**Goal.** Complete four functions in `src/classifier.ts` that send tickets of increasing complexity to the matching tier, then compare all three tiers on the same ticket.

**How each step works and why**

| Function | Model | Ticket | System prompt pattern | Teaching point |
|---|---|---|---|---|
| `testHaiku()` | Haiku | `simple` (password reset) | "Classify … as LOW, MEDIUM, HIGH, or URGENT. Respond with only the level." | A **closed output set** plus "respond with only…" makes the output machine-routable. Haiku handles it fast and cheaply. |
| `testSonnet()` | Sonnet | `moderate` (billing) | Extract 4 fields: priority, category, key details, recommended action. "Be concise." | **Structured extraction** needs more capability than a single label, and Sonnet is the balanced choice. |
| `testOpus()` | Opus | `complex` (enterprise outage) | Persona "senior support manager", then summary, root-cause hypothesis *per issue*, business and technical impact, prioritized plan. "Think through each element carefully." | **Multi-issue reasoning** with interdependencies is where Opus earns its cost. |
| `testCompare()` | All three | `moderate` for all | A simple 3-part analysis | Holding the task constant isolates the **model** variable. `displayComparison()` shows time, tokens, and cost side by side. |

**How the comparison usually comes out.** All three models produce acceptable output for the moderate ticket. Opus is the slowest and most expensive per call. This is the evidence for routing: Opus *can* do moderate tasks, but Sonnet or Haiku do them far more efficiently.

**Helper files.** `sample-tickets.ts` holds the data, `models.ts` the model IDs and pricing, and `helpers.ts` the `calculateCost()` and `displayComparison()` utilities. You only edit the TODOs and uncomment calls in `main()`.

**Mistakes the solution names**

1. **One model for everything.** Opus on classification is wasteful.
2. **Under-powering complex work.** Haiku on deep reasoning produces poor output.
3. **Weak system prompts.** The prompt controls format and quality whichever model you pick.

**Self-check.** Why does Step 1's prompt end with "Respond with only the level"? *So downstream code can route on the output without parsing prose.*

> ⚠️ **Inconsistency in the course.** Pages 1, 2, and 5 call these the "Claude 3 model family", while Lesson 2 and the quizzes use "Claude 4.5". The module summary also describes a *weather* scenario, but the exercise uses *support tickets* (weather is the demo). Treat the tier logic as the content and the version number as a typo.

---

## Answer Key

This lesson has no checkpoint questions.
