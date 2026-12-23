# Module 09 · Introduction to Custom Tools in Claude Agent SDK

*MCP in Action (Course 2 of 4) · AI Engineering with Claude Nanodegree*

**At a glance:** 4 pages · 1 video (0 with transcript) · 0 exercises · 3 checkpoints · 0 reflections · answers: **Official** (from quiz data)

## Contents

| # | Screen | Est. time | Checkpoint |
|---|---|---|---|
| 9.1 | [Introduction to Custom Tools in Claude Agent SDK](#91-introduction-to-custom-tools-in-claude-agent-sdk) | ~2 min |  |
| 9.2 | [Custom Tools in Claude Agent SDK](#92-custom-tools-in-claude-agent-sdk) | ~5 min + video |  |
| 9.3 | [Quiz](#93-quiz) | ~1 min | ✅ |
| 9.4 | [Module Summary](#94-module-summary) | ~2 min |  |
| | [Exercise & Reflection Review](#exercise--reflection-review) | | |
| | [Answer Key](#answer-key) | | |

*Estimated times assume ~200 words/min. The export has no official screen times.*

---

## 9.1 Introduction to Custom Tools in Claude Agent SDK

AI agents can reason and use pre-built tools to solve problems. Now, it is time to give agents superpowers by connecting them to a unique business world.

##### Why build custom tools?

A general-purpose agent is powerful, but it does not know about a company's private databases, internal APIs, or specific business rules. This is where its usefulness can hit a wall. Imagine trying to ask an agent about a customer's recent order when it has no access to an order management system. It simply cannot help.

**Custom tools** are the bridge between an agent's reasoning capabilities and specific systems. They transform a generalist agent into a specialized expert that can take meaningful action in a particular environment.

Consider what this makes possible:

-   An e-commerce agent that can check **real-time inventory** by calling a warehouse API.
-   A customer support agent that can look up a user's **order history** from a private database.
-   An internal productivity agent that can **create a Jira ticket** or **send a Slack message**.

##### What you will learn

In this module, you will learn how to design and build these custom tools from the ground up. This involves moving from telling a program *what to do* to giving the agent a set of tools and *letting it decide their usage* by itself.

Specifically, you will learn:

-   How to **design and build** custom tools that connect to unique business systems.
-   Techniques for **writing effective tool descriptions** that guide the agent's reasoning.
-   How an agent performs the **tool selection process** to decide which capability to use.
-   **Common use cases** for custom tools in e-commerce, customer support, and internal productivity.

By the end of this module, you will be able to build agents that are no longer just knowledgeable, but are truly helpful and integrated into daily workflows.

#### Key Terms

- **Custom tool**
- **Handler**
- **Interleaved thinking**
- **Semantic match**

## 9.2 Custom Tools in Claude Agent SDK

To interact with a unique business environment, agents require **custom tools**. These serve as the essential bridge, connecting an agent's reasoning abilities to private systems, internal APIs, or proprietary databases.

From the agent's perspective, there is no difference between a built-in tool and a custom tool. It views all available functions as a set of capabilities it can choose from to accomplish a task. This marks a shift from traditional programming, where a function call is explicitly determined. With an agent, a set of capabilities is provided, and the agent intelligently decides which one to use based on the user's request.

> 🎬 **Video** — [watch on YouTube](https://www.youtube.com/watch?v=JizCL8jVbNs)
>
> *No transcript in the export. Watch it in the classroom.*

##### The structure of a custom tool

Every custom tool consists of four core components that the agent uses to understand and execute it.

###### Name

The **name** is a unique identifier for the tool. It should be clear and descriptive, such as `calculate_shipping_cost` or `get_customer_details`. The agent uses this name to invoke the tool.

###### Parameters

The **parameters** define the inputs the tool requires to function. These are defined using a schema that ensures the agent provides the necessary data in the correct format. This structured approach helps prevent errors and guides the agent.

###### Description

The **description** is the most critical component for the agent's success. It is a natural language explanation of what the tool does, what problem it solves, and when it should be used. The agent does not execute code; instead, it reads these descriptions to make decisions. A clear, accurate, and specific description is essential for the agent to select the correct tool for a given task.

###### Handler

The **handler** is the actual function that contains the business logic. When the agent invokes a tool, the code within the handler is executed, and the result is returned to the agent.

##### The tool selection process

When an agent receives a prompt, it follows a logical process to respond.

1.  **Intent analysis:** The agent analyzes the user's request to understand the underlying goal.
2.  **Tool scanning:** It scans the descriptions of all available tools, both built-in and custom.
3.  **Semantic matching:** The agent looks for a *semantic match* between the user's intent and the tool descriptions. It selects the tool whose description most closely aligns with the task.
4.  **Execution:** Once a tool is selected, the agent provides the required parameters, and the tool's handler code is executed.
5.  **Response generation:** The result from the tool is sent back to the agent, which then uses that information to formulate a natural language response for the user.

##### Common scenarios for custom tools

Custom tools are versatile and can be applied in numerous situations. Four common patterns include:

-   **External API integration:** Create tools to connect the agent to external services. For example, a tool like `check_inventory(product_id)` could call an e-commerce platform's API.
-   **Domain-specific calculations:** For tasks requiring precision, such as tax or financial calculations, a custom tool ensures deterministic and accurate results. A language model might approximate, but a tool like `calculate_tax(amount, jurisdiction)` executes exact logic.
-   **Database queries:** Allow the agent to retrieve information from private databases. A `query_orders(customer_id)` tool can fetch real data from a system of record, preventing the model from hallucinating information.
-   **System integrations:** Enable the agent to take action in other software systems. Tools like `send_slack_message(channel, text)` or `create_jira_ticket(title, description)` turn the agent into an active participant in organizational workflows.

##### Design principles for effective tools

Building robust and reliable custom tools involves following a few key design practices.

-   **Do one thing well:** Avoid creating large, complex tools that perform multiple tasks. Smaller, focused tools are easier for the agent to understand and select correctly.
-   **Provide informative returns:** A tool's return value should be useful. Instead of returning a simple "success" message, a tool like `submit_order` should return the new order ID so the agent can reference it in subsequent steps.
-   **Separate logic for testing:** Keep the core business logic of a tool separate from the agent framework code. This allows for unit testing the logic directly, which is faster, more reliable, and less expensive than testing through the agent.
-   **Sophisticated Reasoning:** The agent can be configured to show its reasoning process. This feature, known as *interleaved thinking*, enables Claude to think between tool calls and make more sophisticated reasoning after receiving tool results. It also provides visibility on the reasoning process.

#### Key Terms

- **Custom tool**: A function created to give an agent a specific capability, such as querying a private database or calling a company's API.
- **Handler**: The function within a custom tool that contains the executable code. It runs when the agent invokes the tool.
- **Interleaved thinking**: A feature that provides a transparent view of an agent's reasoning process, showing which tools were considered and selected.
- **Semantic match**: The process an agent uses to compare the meaning of a user's request with the descriptions of available tools to find the best fit.

## 9.3 Quiz

> ✅ **Checkpoint Q1** · *Select one* · answer in the [Answer Key](#answer-key)
>
> Why is the tool description considered the most important part of a custom tool?
>
> - **A.** It determines how fast the tool executes when called.
> - **B.** It is displayed to the end user so they can understand what the tool does.
> - **C.** The agent reads the description to understand what the tool does and when to use it, so a clear description determines whether the agent selects the right tool.

> ✅ **Checkpoint Q2** · *Select one* · answer in the [Answer Key](#answer-key)
>
> Why would you build a custom tool for tax calculations instead of letting the agent calculate the tax directly?
>
> - **A.** The agent cannot work with numbers at all
> - **B.** Language models are probabilistic, not deterministic calculators. Tax rules are exact, so you want guaranteed correct results from your own code
> - **C.** Custom tools run faster than the agent's built-in reasoning

> ✅ **Checkpoint Q3** · *Select all that apply* · answer in the [Answer Key](#answer-key)
>
> Which of the following are best practices when designing custom tools? (Select all that apply)
>
> - **A.** Design each tool to do one thing well, rather than creating a single massive tool for many tasks
> - **B.** Always return just "success" or "failure" from your tool handler to keep things simple.
> - **C.** Make your tool returns informative so the agent has the data it needs for subsequent steps.
> - **D.** Separate your tool's business logic from the agent framework so you can unit test the core logic directly

## 9.4 Module Summary

Congratulations on completing this module. We have learned how to create custom tools, transforming a general agent into a powerful assistant tailored to specific needs. This is a significant step in building sophisticated and genuinely useful agents that can interact with private systems, internal APIs, and proprietary databases.

#### Recap of Custom Tools

We are now equipped to design and implement our own functions, bridging the gap between a model's general reasoning and the specific actions required in an environment.

##### The structure of a custom tool

A **custom tool** is a function created to give an agent a new capability. Every custom tool consists of four core components that the agent uses to understand and execute it.

-   **Name**: A unique, descriptive identifier that the agent uses to call the tool.
-   **Parameters**: The inputs the tool requires, defined in a schema to ensure the agent provides the correct data.
-   **Description**: A clear, natural language explanation of what the tool does and when to use it. This is the most critical component for successful tool selection.
-   **Handler**: The function containing the business logic that executes when the tool is called.

##### Best practices for tool design

To build reliable and effective tools, remember these design principles:

-   **Do one thing well**: Create focused tools that perform a single task. This makes them easier for the agent to understand and use correctly.
-   **Provide informative returns**: A tool's return value should be useful. For example, instead of returning "Success," a tool that creates an order should return the new order ID.
-   **Separate logic for testing**: Keep the core logic separate from the agent framework. This allows for direct testing of the function's logic.
-   **Enable transparency**: Use features like *interleaved thinking* to see the agent's reasoning process, which is valuable for debugging and refinement.

We now have the fundamental building blocks to create agents that solve real-world problems. Keep experimenting with different tool designs and integrations to expand an agent's capabilities.

---

## Exercise & Reflection Review

This lesson has no exercises or reflection prompts. Its checkpoints are in the Answer Key below.

---

## Answer Key

All answers are **Official**, taken from the course quiz data (`is_correct` flags).

| Q | Screen | Type | Answer | Question |
|---|---|---|---|---|
| Q1 | 9.3 | Single | **C** | Why is the tool description considered the most important part of a custom tool? |
| Q2 | 9.3 | Single | **B** | Why would you build a custom tool for tax calculations instead of letting the agent calculate the tax directly? |
| Q3 | 9.3 | Multi-select | **A, C, D** | Which of the following are best practices when designing custom tools? (Select all that apply) |

### Course feedback for every option

*In the quiz data, each option's feedback is shown when the learner gets that option wrong (picks a wrong one, or misses a correct one).*

**Q1.** Why is the tool description considered the most important part of a custom tool?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | It determines how fast the tool executes when called. | ✘ | The description has no effect on execution speed. Its role is much more fundamental to whether the agent even knows to use your tool in the first place. |
| B | It is displayed to the end user so they can understand what the tool does. | ✘ | The description is not written for end users. It serves a very specific audience that reads it to make decisions about which tool to use. |
| C | The agent reads the description to understand what the tool does and when to use it, so a clear description determines whether the agent selects the right tool. | ✔ | Exactly! The description is the instruction manual you write for the AI. The agent uses it to find a semantic match between the user's request and your tool's purpose. A vague or misleading description means the tool gets ignored or misused. |

**Q2.** Why would you build a custom tool for tax calculations instead of letting the agent calculate the tax directly?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | The agent cannot work with numbers at all | ✘ | Language models can work with numbers, but that is not the same as being reliable for precise calculations. The issue is more nuanced than a complete inability to handle numbers. |
| B | Language models are probabilistic, not deterministic calculators. Tax rules are exact, so you want guaranteed correct results from your own code | ✔ | That's right! When your domain requires exact, deterministic results, you should not rely on a probabilistic model to guess the answer. A custom tool lets you run your own precise logic and return guaranteed correct results. |
| C | Custom tools run faster than the agent's built-in reasoning | ✘ | Depending on the code running in the tool, it may or may not be faster than the agent's reasoning. |

**Q3.** Which of the following are best practices when designing custom tools? (Select all that apply)

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | Design each tool to do one thing well, rather than creating a single massive tool for many tasks | ✔ | Focused, single-purpose tools are easier for the agent to select correctly and make your system more predictable and maintainable. |
| B | Always return just "success" or "failure" from your tool handler to keep things simple. | ✘ | Returning only "success" leaves the agent without the data it needs for its next step. Informative returns, like an order ID or result details, allow the agent to continue reasoning effectively. |
| C | Make your tool returns informative so the agent has the data it needs for subsequent steps. | ✔ | If your tool returns useful result data instead of just "done," the agent can immediately reference that information in its next action or in its response to the user. |
| D | Separate your tool's business logic from the agent framework so you can unit test the core logic directly | ✔ | Testing your business logic independently is faster, cheaper, and makes your tools more robust than only testing through the agent |
