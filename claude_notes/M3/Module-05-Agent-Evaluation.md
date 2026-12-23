# Module 05 — Agent Evaluation

*Course: Agent Evaluation and Observability with Claude · Program: AI Engineering with Claude*

**At a glance:** 1 pages · 1 video (1 with transcript) · 0 exercises · 2 checkpoints · 0 reflections · answers: all Official

## Contents

- [5.1 Agent Evaluation & Metrics](#51-agent-evaluation--metrics)
- [Exercise & Reflection Review](#exercise--reflection-review)
- [Answer Key](#answer-key)

---

## 5.1 Agent Evaluation & Metrics

<details>
<summary>🎬 Video transcript (auto-generated captions)</summary>

You've built your agent, it can call tools, track its state, remember things across sessions, even route to different retrieval pipelines. But now comes the big question. Is it any good? Just because an agent runs doesn't mean it's doing the right thing, or doing it well, or even doing it safely. How do you know? Evaluation. That's what we'll explore. Because without evaluation, you're working in the dark. Imagine launching an agent that automates customer support. One day, it works great, the next, it starts calling the wrong tools, escalating simple tasks and burning through tokens. No alerts, no feedback, just failure. For marketing and sales, imagine this. The agent identifies that a customer named Jane Doe hasn't been buying recently. Instead of suggesting a re-engagement strategy, or alerting a sales rep, it decides to delete all of Jane Doe's records from the database. That's a misunderstanding with real consequences. Evaluation isn't just about scoring, it's about visibility, about understanding how your agent behaves, and how to make it better. You don't need perfection. You do need consistent, measurable, improvable performance. What do we evaluate? Let's look at four key areas. Task completion is all about outcomes. Did the agent actually do what it was supposed to do? How many steps did it take? Did it need human help? Quality control checks if the output follow the rules. Was the format correct? Did the agent respect the prompt instructions? Was the context actually used? Tool interaction looks inside the agent. Did it choose the right tool? Were the arguments valid? Did the tool return something useful? System metrics tell us how the agent uses resources. Our tool calls fast? How many tokens is it burning? How often does it fail silently due to context window overflow? These categories give you a map of what to measure. But how do you measure it? There isn't just one way to evaluate. It really depends on what you care about and how deep you want to go. Final response evaluation is the black box approach. You gave the agent a task, you look at the final output. Did it succeed? This is great for end-to-end testing. You don't care how it got there, just that it worked. You can even use LLM-as-judge to evaluate the output automatically. For example, did this response fully and accurately complete the task. The downside, it tells you what happened but not why. Single-step evaluation is where we zoom in. Instead of evaluating the whole run, we evaluate a single decision. Did the agent pick the right tool? Did it craft a valid input? This is faster to run and easier to debug. You can set up test cases and check if the step output matches the expected tool call. But it doesn't tell you whether the full task will succeed, just that one moment in time. Trajectory evaluation is the most detailed. You trace the entire path the agent took, which tools it called, in what order, with what arguments, and what it did with the results. It's like a flight recorder for your agent. Perfect for complex workflows where the process matters as much as the result. You can compare the actual trajectory to an expected one, or even ask an LLM to judge whether the path was reasonable. It's more work, but it gives you real insight. No matter which method you choose, final output, single step, or the whole trajectory, you'll always need a few essential pieces. Start with inputs. That's the user prompt, the list of tools the agent can use, and maybe some extra context like memory or instructions. Then come the outputs. This could be the agent's final response, or the tool calls it generated along the way. You'll also need reference data, a ground truth answer, a correct sequence of tool calls, or an expected result to compare against. Finally, you need an evaluator. That might be an LLM-as-judge, a set of rules or some heuristics to determine success or failure. Sometimes you'll have a perfect reference to check against. Other times, you'll rely on pattern matching or common sense evaluation. The key is building a repeatable process, so you're not guessing if your agent improved. You know. Evaluating agents is challenging due to their variability and the subjective nature of many tasks, making it difficult to judge success, and requiring careful consideration of cost, and the risk of overfitting evaluation metrics. This complexity necessitates moving beyond simple correctness checks to assess performance, efficiency, and user satisfaction. Except that no metric or strategy is perfect, you're not aiming for a silver bullet, you're building a compass, one that points you consistently toward better agents. Well, once you can evaluate agents, you can start improving them. You might notice that your agent struggles with tool selection. That could point to unclear tool descriptions, or poor prompt design. Maybe it uses too many tokens, time to shorten memory context, or prun results. Maybe it gets the job done, but it takes 10 steps when it could take 3. That's a planning opportunity. Good evaluation reveals opportunities. Great evaluation powers iteration.

</details>

### Evaluating Agents: How to Measure What Matters

Building an agent that can call tools, track state, use memory, and route queries is a major accomplishment — but it’s only half the story. The real question is: does it work well, safely, and efficiently? Agent evaluation provides the feedback loop necessary to understand, improve, and trust your system.

#### Why Evaluation Is Essential

Without evaluation, agent behavior can drift unnoticed. An agent might start making incorrect tool calls, wasting tokens, or even taking harmful actions. For example, rather than alerting a sales rep about a disengaged customer, it might delete their records — a critical mistake. Evaluation ensures visibility into performance and safety, enabling iteration and progress.

#### Four Dimensions of Evaluation

Effective evaluation looks across multiple dimensions:

* **Task Completion**: Did the agent achieve its goal? How many steps did it take? Was human intervention needed?
* **Quality Control**: Was the output in the correct format? Did it follow prompt instructions and use the provided context?
* **Tool Interaction**: Did the agent choose appropriate tools and use valid arguments?
* **System Metrics**: How efficient was the run in terms of time, token usage, and failure rates?

Together, these give a comprehensive view of how the agent performs.

#### Three Evaluation Strategies

1. **Final Response Evaluation**: Judges the end result only. This black-box method is great for end-to-end testing and can use an LLM-as-judge to assess success. However, it lacks insight into how the result was produced.
1. **Single-Step Evaluation**: Focuses on one decision at a time, like selecting a tool or formatting a query. It’s fast and ideal for debugging, but doesn’t capture the agent’s overall effectiveness.
1. **Trajectory Evaluation**: Reviews the full execution path — tool calls, order, arguments, and results. This offers the richest insight, especially for complex workflows, but requires more setup and analysis.

#### What You Need for Evaluation

No matter the method, four core components are required:

* **Inputs**: User queries, tool options, memory, and instructions
* **Outputs**: Agent responses and tool call sequences
* **Reference Data**: Ground truth answers or expected actions
* **Evaluators**: Rules, heuristics, or models (like an LLM) to assess success

Sometimes exact reference data exists. Other times, evaluations rely on approximations and best-guess heuristics. The key is consistency — enabling meaningful comparisons over time.

#### The Challenge of Evaluation

Agents are dynamic and their tasks can be subjective. There’s no universal metric for success, and overfitting to narrow criteria is a risk. Evaluation needs to go beyond correctness, covering efficiency, robustness, and user experience.

#### Summary

Agent evaluation isn’t about finding a perfect score — it’s about building a reliable compass. Whether judging outcomes, individual steps, or full trajectories, thoughtful evaluation reveals where to improve:

* Unclear tool descriptions?
* Inefficient planning?
* Bloated memory use?

Great evaluation doesn’t just monitor performance. It drives better design.

#### ✅ Checkpoint Q5.1 (single answer)

Which of the following best describes the purpose of agent evaluation?

- **A.** It gives you visibility into how the agent behaves, enabling measurable and consistent improvement.
- **B.** It guarantees that your agent will always respond accurately and efficiently.
- **C.** It is only useful when launching an agent to production for the first time.
- **D.** It replaces the need for debugging or observability tools in complex workflows.

*Answer in the Answer Key at the end of this file.*

#### ✅ Checkpoint Q5.2 (matching)

Match the evaluation dimensions with their descriptions or methods.

**Evaluation Method options:** `Heuristic Evaluation` · `Single-Step Evaluation` · `Tool Interaction` · `Trajectory Analysis` · `Comparative Analysis` · `Task Completion` · `Final Response Evaluation`

| # | Evaluation Dimension | Evaluation Method |
|---|---|---|
| 1 | Did the agent achieve its goal? | ______ |
| 2 | Did the agent choose appropriate tools and use valid arguments? | ______ |
| 3 | Judges the end result only, ideal for end-to-end testing. | ______ |
| 4 | Focuses on one decision at a time, ideal for debugging. | ______ |

*Answer in the Answer Key at the end of this file.*

---

## Exercise & Reflection Review

This lesson has no exercises or reflections. It is conceptual groundwork for Modules 06–09.

**How to use it:** map every later system onto the lesson's vocabulary.

| Lesson concept | Where it shows up later |
|---|---|
| Final-response evaluation | The calculation-accuracy and sentiment-accuracy evaluators (Module 06) |
| Single-step evaluation | The tool-call evaluator (was the right tool called with the right args?) (Module 06) |
| Trajectory evaluation | The `AgentTrace` captures tool calls plus the result (Module 06) |
| Quality control | Schema validity (Modules 03, 06) and validators (Modules 04, 07) |
| Reference data | Test cases with expected values; the calibration labels (Module 07) |
| Evaluators | Rules and heuristics (validators, integration checks) and models (the independent reviewer in Module 07 acts like a second-model judge) |
| System metrics | Retry counts, `validation_history`, routing counts (Module 07) |

---

## Answer Key

All answers below are **Official**: they come from the answer flags (`is_correct` / `correct_answer`) in the quiz data of the export.

| # | Page | Type | Question (short) | Answer | Status |
|---|---|---|---|---|---|
| Q5.1 | 5.1 | Single | Which of the following best describes the purpose of agent evaluation? | A | Official |
| Q5.2 | 5.1 | Matching | Match the evaluation dimensions with their descriptions or methods. | 1→Task Completion; 2→Tool Interaction; 3→Final Response Evaluation; 4→Single-Step Evaluation | Official |

### Official feedback for every option

**Q5.1** — Which of the following best describes the purpose of agent evaluation?

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | It gives you visibility into how the agent behaves, enabling measurable and consistent improvement. | ✅ | *(no feedback text in quiz data)* |
| B | It guarantees that your agent will always respond accurately and efficiently. | — | Not quite. Evaluation helps monitor and improve performance — but no system is guaranteed to be perfect. |
| C | It is only useful when launching an agent to production for the first time. | — | Evaluation is an ongoing process. Agents evolve, and continuous evaluation is key to maintaining reliability over time. |
| D | It replaces the need for debugging or observability tools in complex workflows. | — | Evaluation complements debugging — it doesn’t replace it. You still need observability tools to trace, log, and fix deeper issues. |

**Q5.2** — Match the evaluation dimensions with their descriptions or methods.

| # | Item | Correct match | Official feedback |
|---|---|---|---|
| 1 | Did the agent achieve its goal? | **Task Completion** | This isn't the right match. Think about what aspect measures the agent's ability to complete tasks. |
| 2 | Did the agent choose appropriate tools and use valid arguments? | **Tool Interaction** | Not quite. This match investigates the interaction with tools and their effectiveness. |
| 3 | Judges the end result only, ideal for end-to-end testing. | **Final Response Evaluation** | Try again! This method evaluates the final outcome without diving into the process. |
| 4 | Focuses on one decision at a time, ideal for debugging. | **Single-Step Evaluation** | This isn't the right match. Which evaluation method allows for a step-by-step analysis? |

Options not used by any item (distractors): `Heuristic Evaluation`, `Trajectory Analysis`, `Comparative Analysis`
