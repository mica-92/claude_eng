# Module 2 — Introduction to Claude 4 Model Architecture

> **Course:** AI Engineering with Claude (Udacity) › Harness Engineering with Claude and Claude Code · Lesson 2 of 16  
> **Source:** learner's HTML export of the lesson pages. No personal data was present.

**At a glance:** 4 pages · 2 video transcript(s) · 3 checkpoint question(s) — **official** answers

## Contents

*Screen times aren't included in the export, so pages are listed in course order.*

1. [Claude 4.5 Model Family](#1-claude-45-model-family)
2. [Trade-offs in the Claude 4.5 Model Family](#2-trade-offs-in-the-claude-45-model-family)
3. [Quiz](#3-quiz)
4. [Module Summary](#4-module-summary)
5. [Exercise & Reflection Review](#exercise--reflection-review)
6. [Answer Key](#answer-key)

---

## 1. Claude 4.5 Model Family

The Claude 4.5 model family offers a spectrum of powerful AI models, each designed with a specific balance of intelligence, speed, and cost. Selecting the appropriate model is a critical decision that directly impacts an agent's performance, user experience, and operational cost when building with the Claude Agent SDK.

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

You are building an AI app, and you open the Anthropic docs, and you see three choices: Haiku, Sonnet, or Opus, and they all say Claude 4.5. What is the real difference? You might even wonder if it matters which one you pick. Here's the thing. It matters a lot.

Picking the wrong one could mean your app is too slow for your users, way too expensive to run or just not smart enough to do the job you needed to do. Think of Claude 4.5 family as three specialized tiers of the same powerful architecture. Your job is to pick the right balance of intelligence, speed, and cost for what you're building. Each one is a tool for a different job. First top is Haiku, the sprinter of the family.

It's the fastest and most cost-effective model. You would use it for high-volume tasks where you need an answer, and you need it right now. Consider a chat application. You could use Haiku for quick and simple tasks like moderating comments or categorizing user questions in real time. It's built for speed and efficiency, giving your users instant feedback.

Next is Sonnet, your reliable workhorse. It offers a fantastic balance between intelligence and speed. Or most applications you built. You'll find Sonnet is the best starting point. You'll go to default.

What does that look like? Do you sign it for drafting professional emails, summarizing long documents or handling your everyday coding tasks? It's the personal all-rounder for your production workloads. Finally, we have Opus, the strategist. This is the most powerful model built for your most complex challenges.

You trade some speed for maximum brain power, which is exactly what you need sometimes. You save Opus for the heavy lifting. Think about designing new software architecture, performing deep financial analysis or helping you develop a long-term business strategy. It's for tasks needing deep multi-step reasoning. Why do you need three models?

Let's use a weather service app as an example. Some tasks your app handles are simple, like classifying a sunny day alert. That's straightforward. But different tasks are much harder. What about analyzing a hurricane's trajectory and its potential impact on a city?

That requires a completely different level of analytical power and understanding. You wouldn't use your most powerful and expensive tool for the simplest Europe. Haiku is perfect for processing millions of those simple sunny-day alerts. It's fast and cheap. But for other complex European warnings, you need the analytical power of Opus.

It can examine multiple data sources, understand historical trends, and provide a detailed forecast. Using Haiku here just wouldn't work.

</details>

#### The three tiers of claude 4.5

The model family is structured into three tiers. Each shares the same underlying architecture but is optimized for different purposes.

##### Claude 4.5 Haiku: The sprinter

**Haiku** is the fastest and most cost-effective model in the Claude 4.5 family. Its design prioritizes speed and efficiency. This makes it suitable for applications that require near-instant responses or must handle a high volume of requests affordably.

Common applications for Haiku include:

-   Real-time content moderation
-   Quick customer service chat responses
-   Categorizing user input or support tickets

##### Claude 4.5 Sonnet: The workhorse

**Sonnet** provides a strong balance between high intelligence and impressive speed. It is engineered to be a reliable and versatile model for a wide array of enterprise and production workloads. For many applications, Sonnet is the recommended starting point due to its balanced capabilities.

Common applications for Sonnet include:

-   Summarizing long documents or articles
-   Drafting professional communications like emails
-   Assisting with everyday coding tasks

##### Claude 4.5 Opus: The strategist

**Opus** is the most intelligent and powerful model in the family. It is built to handle highly complex tasks that demand deep reasoning, analysis, and sophisticated problem-solving. While it is not as fast as Haiku or Sonnet, its advanced cognitive abilities make it the right choice for the most challenging problems.

Common applications for Opus include:

-   Conducting in-depth financial analysis
-   Developing complex business or marketing strategies
-   Designing new software architectures

#### Matching the model to the task

The existence of three distinct models allows for efficient resource allocation. It is not practical or cost-effective to use the most powerful model for every simple task.

Consider an automated weather agent.

-   For simple, high-volume tasks like classifying a "sunny day" weather alert, **Haiku** is the appropriate choice. It can process millions of these requests quickly and at a low cost.
-   For a complex task like analyzing a hurricane's trajectory and its potential economic impact, the deep analytical power of **Opus** is required. It can synthesize data from multiple sources and perform the multi-step reasoning needed for an accurate forecast.

By matching a model's capabilities to a task's complexity, an agentic application can operate with maximum efficiency, performance, and cost-effectiveness.

#### Key terms

- **Claude 4.5 Haiku**: The fastest, most compact model for near-instant responsiveness.
- **Claude 4.5 Sonnet**: A balanced model offering a blend of intelligence and speed for most enterprise workloads.
- **Claude 4.5 Opus**: The most powerful model for tasks requiring a high degree of intelligence and complex reasoning.

### Summary

### The Claude 4.5 Family

The Claude 4.5 family consists of three distinct models built on the same architecture, each optimized for a different balance of **intelligence**, **speed**, and **cost**.

-   **Haiku** is the fastest and most cost-effective model, designed for high-volume, real-time tasks.
-   **Sonnet** is the balanced workhorse, offering a strong mix of intelligence and speed for most production workloads.
-   **Opus** is the most powerful model, built for highly complex tasks that require deep, multi-step reasoning.

## 2. Trade-offs in the Claude 4.5 Model Family

The Claude 4.5 model family offers a range of options, each with a different balance of performance characteristics. Choosing the right model for a specific task involves understanding and navigating the trade-offs between three core dimensions: intelligence, speed, and cost.

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

We have been discussing the performance of modules in the CoT 4.5 family among three different dimensions, price, speed, and intelligence. Let us now make this discussion concrete by talking about benchmarks and trade-offs. The performance differences between different models aren't just a feeling, they are measurable. Coding tests like SWE-bench, which test real-world software problems, are a good proxy for the model's intelligence. You can see a clear ranking in capability between the models here.

Opus 4.5 is the first model to break 80%, while Sonnet 4.5 was the best coding model at launch. Haiku 4.5 is smaller and hence cheaper, but still provides near-frontier performance. But intelligence isn't the whole story, what about speed? For your users' latency, it's a huge deal. A slow, laggy response can ruin the experience in your application.

You can feel this in your app's responsiveness. Haiku is incredibly fast, generating text almost instantly. Sonnet is quick, and Opus is more purposeful, taking its time to form a complete thought. One measure of speed is the number of tokens a model can output per second. Here, we can see that Haiku's fast responses at approximately 150 tokens per second feels almost real-time.

While Sonnet is slower than Haiku, it still feels snappy at approximately 63 tokens per second. Finally, Opus is the slowest of them all at 15-25 tokens per second. Another factor that influences how fast a model feels is its latency, that is the amount of time the model takes to produce its first output token. Or this metric, a smaller value makes the model feel faster. Haiku provides near-instantaneous responses at less than 0.5 seconds.

Sonnet has a quick start-up, but is still slower than Haiku at roughly 1.8 seconds. Whereas "Opus" thinks and average takes 3-5 seconds to respond. Finally, we look at cost. Pricing for these models is based on tokens. You'll see Opus can be five times more expensive than Sonnet, which itself is about three times more than Haiku.

This brings you to the key trade-off you'll always be making. Balancing intelligence against cost and speed. As you climb the ladder from Haiku to Opus for more power, you also increase the cost and response time. A few cents might not sound like much, but what happens at scale? Consider processing one million support tickets a month.

If you use the most expensive model for every ticket, your cost can balloon unexpectedly. Here's the amazing part, by intelligently routing simple tickets to Haiku, moderate ones to Sonnet, and only the toughest to Opus, you can get massive savings. This is called smart routing. For example, a simple password set ticket goes to Haiku. A request to summarize a customer's history goes to Sonnet.

Only a complex bug report needs Opus. This approach can often cut your cost by 80% or more. How do you decide? Think about it like hiring for a role. You wouldn't bring in a senior architect to change a light bulb, and you wouldn't ask an intern to design your system architecture.

Match the talent to the task. When a new task comes in, assess what it actually requires. Simple classification, that's entry-level work, Haiku handles it. Detailed analysis with new ones, mid-level, Sonnet is your pick. Complex strategic reasoning across multiple domains, that's senior talent, bring in Opus.

Let's bust a common myth. You might think bigger is always better, but for simple tasks, Haiku is just as good and much faster. Using Opus for a simple classification is like using a sledgehammer to hack a picture. Another myth is that cost is the only difference. As you have seen, latency can completely change your user's experience.

A fast, cheap answer from Haiku is often better than a slow, expensive one from Opus for many use cases. Here's the key mental shift, stop thinking of model choice as just a setting. You should treat model selection as a basic part of your systems architecture. Different parts of your app can and should use different models. Ultimately, this all comes down to a classic principle.

Using the right tool for the job, you match the model's capability to the task's complexity. That is how you build applications that are intelligent, efficient, and scalable.

</details>

#### The three dimensions of model performance

Every model can be evaluated along three primary axes:

-   **Intelligence:** This refers to the model's capability to perform complex reasoning, understand nuance, and handle difficult, multifaceted tasks. Performance on benchmarks like SWE-bench, which tests real-world coding problems, serves as a good proxy for a model's intelligence.
-   **Speed:** This is measured by *latency*, which is the time it takes for the model to generate a response. Low latency is crucial for creating a responsive and positive user experience in real-time applications. High latency can make an application feel slow and unresponsive.
-   **Cost:** The price of using a model is typically calculated based on the number of *tokens* (pieces of words) in the input and output. The cost per token can vary significantly between models.

#### The model hierarchy and its trade-offs

The Claude 4.5 family presents a clear hierarchy, allowing for a choice based on the specific needs of an application.

-   **Claude 4.5 Haiku:** The fastest and most cost-effective model in the family. It is best suited for simple, high-volume tasks where near-instantaneous responses are critical.
-   **Claude 4.5 Sonnet:** A balanced model that offers a strong mix of intelligence, speed, and cost. It is a capable choice for many enterprise workloads, such as data analysis and summarization.
-   **Claude 4.5 Opus:** The most intelligent and powerful model. It excels at complex, open-ended tasks that require deep reasoning. This power comes at a higher cost and with greater latency compared to the other models.

The fundamental trade-off is clear: as a model's intelligence increases from Haiku to Opus, its cost and latency also tend to increase.

#### Strategic model selection with smart routing

Instead of choosing one model for all tasks, a more effective approach is to use a multi-model strategy. This involves dynamically choosing the best model for each individual task, a technique known as **smart routing**.

Think of it like hiring for different roles within a company. A simple, repetitive task does not require a senior expert, just as a complex strategic decision should not be left to an intern.

-   **Simple tasks** like basic classification or answering frequently asked questions can be routed to **Haiku**.
-   **Moderately complex tasks** such as summarizing a customer conversation can be handled by **Sonnet**.
-   **Highly complex tasks** that demand deep analysis, like troubleshooting a multi-system bug report, should be sent to **Opus**.

By matching the model to the task's complexity, applications can operate efficiently. This approach can lead to significant cost savings—often 80% or more—while ensuring both high performance on complex tasks and rapid responses for simple ones.

#### Common misconceptions

Two common myths can lead to inefficient model usage:

1.  **"Bigger is always better."** For simple tasks, a less powerful model like Haiku is often just as effective as Opus but provides the answer much faster and at a lower cost. Using an overly powerful model for a simple job is inefficient.
2.  **"Cost is the only difference."** Latency has a direct impact on the user experience. For many interactive applications, a fast answer from a less-powerful model is far better than a slow answer from a more powerful one.

Ultimately, model selection should be treated as a core part of an application's architecture. By using the right tool for the job, it is possible to build applications that are intelligent, scalable, and cost-effective.

#### Key terms

- **Smart routing**: A technique where incoming tasks are automatically directed to the most appropriate AI model based on the task's complexity, optimizing for cost, speed, and performance.
- **Latency**: The delay between a user's request and the AI's response. Lower latency results in a faster, more responsive user experience.
- **Tokens**: The basic units of text that AI models process. Models are priced based on the number of tokens in the input (prompt) and the output (completion).

### Summary

#### Understanding the trade-offs

Choosing a model from the Claude 4.5 family involves balancing three factors: **intelligence**, **speed**, and **cost**. A model's speed is measured by its *latency*, or the time it takes to respond. The models exist on a spectrum:

-   **Haiku** is the fastest and most affordable, suited for simple tasks.
-   **Sonnet** offers a balance of all three dimensions for general-purpose use.
-   **Opus** provides the highest intelligence for complex reasoning but at a greater cost and with higher latency.

As a model’s intelligence increases, so do its cost and response time.

## 3. Quiz

### ✅ Checkpoint Q1 (choose one)

You are building a chat application that needs to moderate user comments in real-time. Which Claude 4.5 model would be the best fit for this task?

- **A.** Haiku
- **B.** Sonnet
- **C.** Opus
- **D.** It doesn't matter, all three would perform the same

### ✅ Checkpoint Q2 (choose one)

What is "smart routing" in the context of using multiple Claude models?

- **A.** Sending all requests to Opus to ensure the highest quality responses
- **B.** Alternating between models randomly to distribute the workload evenly
- **C.** Assessing each task's complexity and directing it to the most appropriate model to optimize cost and performance

### ✅ Checkpoint Q3 (select all that apply)

Which of the following are common myths about Claude model selection? (Select all that apply)

- **A.** Bigger is always better, so you should default to Opus for everything.
- **B.** Model selection should be treated as part of your system's architecture.
- **C.** Cost is the only meaningful difference between the three models.
- **D.** You should match the model's capability to the task's complexity

## 4. Module Summary

Congratulations on completing this introduction to agentic engineering and the Claude model family. You are now familiar with the different models in the Claude family and can choose among them based on trade-offs.

---

## Exercise & Reflection Review

*Study notes written for this kit. They explain the exercises step by step, give the reasoning behind each design choice, list the pitfalls, and offer **derived** answers to the reflection prompts (the course gives no official answers for reflections).*

This lesson has no hands-on exercise. Use this section to lock in the decision rules the quiz tests.

### Decision table: which tier?

| Signal in the scenario | Tier | Reason |
|---|---|---|
| Real-time, high volume, simple (moderation, classification, FAQ, ticket tagging) | **Haiku** ("the sprinter") | Lowest latency and cost, and quality is sufficient for simple tasks |
| Everyday production work (summarizing, drafting email, everyday coding, data analysis) | **Sonnet** ("the workhorse") | Balanced. The course calls it the recommended starting point |
| Deep, multi-step reasoning (financial analysis, strategy, architecture, multi-system bug triage) | **Opus** ("the strategist") | Highest intelligence, but slower and more expensive |

**The three axes.** *Intelligence* (SWE-bench is the proxy the course names), *speed* (latency), and *cost* (per input and output token). Moving from Haiku to Opus, intelligence rises, and so do cost and latency.

**Smart routing.** Assess each task's complexity and send it to the cheapest model that can do it well. The course claims this often saves **80% or more** in cost.

**The two myths.** (1) "Bigger is always better." (2) "Cost is the only difference." Latency affects user experience directly, so it matters too.

**Self-check.** A real-time comment-moderation feature should use which model? *Haiku.* Why not Opus? *It adds cost and latency without a meaningful quality gain on a simple task.*

---

## Answer Key

**Status: OFFICIAL.** Taken from the `is_correct` flags in the course's quiz data. Letters match the option order shown above.

| # | Page | Type | Answer | Correct option text |
|---|---|---|---|---|
| Q1 | Quiz | Single | **A** | Haiku |
| Q2 | Quiz | Single | **C** | Assessing each task's complexity and directing it to the most appropriate model to optimize cost and performance |
| Q3 | Quiz | Multi-select | **A, C** | Bigger is always better, so you should default to Opus for everything. / Cost is the only meaningful difference between the three models. |

### Feedback for every option (official)

**Q1** — You are building a chat application that needs to moderate user comments in real-time. Which Claude 4.5 model would be the best fit for this task?
- ✅ **A.** Haiku
- ❌ **B.** Sonnet — Sonnet is a great all-rounder, but for a simple, high-volume task like real-time comment moderation, you'd want the fastest and cheapest option available.
- ❌ **C.** Opus — Opus is the most powerful model, but it's also the slowest and most expensive. Using it for simple comment moderation would add unnecessary cost and latency without meaningful quality improvement.
- ❌ **D.** It doesn't matter, all three would perform the same — There is a difference between the three models in their performance along the speed, intelligence, and cost axes.

**Q2** — What is "smart routing" in the context of using multiple Claude models?
- ❌ **A.** Sending all requests to Opus to ensure the highest quality responses — Sending everything to Opus would result in unnecessarily high costs and slower response times for tasks that don't require that level of reasoning power.
- ❌ **B.** Alternating between models randomly to distribute the workload evenly — Smart routing isn't random. It's about intentionally matching each task to the model that best fits its complexity level.
- ✅ **C.** Assessing each task's complexity and directing it to the most appropriate model to optimize cost and performance — Exactly! Smart routing means sending simple tasks to Haiku, moderate tasks to Sonnet, and only the most complex tasks to Opus. This approach can cut costs by 80 percent or more while maintaining quality.

**Q3** — Which of the following are common myths about Claude model selection? (Select all that apply)
- ✅ **A.** Bigger is always better, so you should default to Opus for everything. — This is a myth! In some applications, you may choose a smaller model to optimize costs and speed.
- ❌ **B.** Model selection should be treated as part of your system's architecture. — This is actually true, not a myth. Different parts of your application can and should use different models based on the task requirements.
- ✅ **C.** Cost is the only meaningful difference between the three models. — Intelligence and speed are also different between the models.
- ❌ **D.** You should match the model's capability to the task's complexity — This is actually good advice, not a myth. Matching the right model to the right task is the core principle behind effective model selection.
