# Module 02 — Introduction to Structured Outputs

*Course: Agent Evaluation and Observability with Claude · Program: AI Engineering with Claude*

**At a glance:** 4 pages · 1 video (1 with transcript) · 0 exercises · 3 checkpoints · 0 reflections · answers: all Official

## Contents

- [2.1 Introduction to Structured Outputs](#21-introduction-to-structured-outputs)
- [2.2 Structured Outputs in Claude Agent SDK](#22-structured-outputs-in-claude-agent-sdk)
- [2.3 Quiz](#23-quiz)
- [2.4 Module Summary](#24-module-summary)
- [Exercise & Reflection Review](#exercise--reflection-review)
- [Answer Key](#answer-key)

---

## 2.1 Introduction to Structured Outputs

Welcome to the module on **structured outputs**. You have seen how large language models can generate amazing, creative, and human-like text. But what happens when your application does not need a story, but instead needs specific, predictable data?

Imagine you are building a customer support tool. A user writes, "My order #ABC-123 hasn't arrived, and I'm pretty upset about it." Your application needs to extract two key pieces of information: the order number (`ABC-123`) and the customer's sentiment (*unhappy*). If the model responds with a full paragraph explaining the situation, your code has to somehow find and parse that information. If the model formats it differently next time, your code might break. This is where the power of structured outputs comes in.

### Why You Need Structured Outputs

This module is all about transforming a model from a creative conversationalist into a reliable data-processing engine. Instead of getting back unpredictable free-form text, you can command the model to provide its response in a perfect, consistent format every single time. It’s like giving the model a fill-in-the-blanks template that it must follow. This template is often referred to as a *schema*, which precisely defines the expected structure, data types, and constraints for the output.

This completely changes what you can build. You can create applications that:

*   Automatically extract names, dates, and locations from news articles.
*   Classify user feedback into neat categories like "bug report," "feature request," or "positive feedback."
*   Generate data that can be sent directly to another program or database without any extra cleanup.

By the end of this module, you will be able to control a model's output, ensuring you get predictable and validated data that your applications can depend on.

### Key Terms

- **Structured outputs**
- **Schema**

---

## 2.2 Structured Outputs in Claude Agent SDK

Relying on an AI agent to produce free-form text is unreliable for your applications that need to parse data. A model might express the same information in many different ways, causing your parsing code to fail. Even when you request a specific format like JSON, the output is not guaranteed to be valid or contain all the necessary fields, which can lead to errors in your production system.

<details>
<summary>🎬 Video transcript (auto-generated captions)</summary>

You ask an agent to analyze a product review and pull out the key details. It responds with a perfect paragraph for a human, but it's a nightmare for your code. How do you reliably parse that? Relying on parsing free-form text is brittle. Ask for a score, and you might get the score is eight, or eight out of 10 or eight, or even at rated highly, the same meaning four completely different strings. Your parsing code breaks on every variation. You think, I'll just ask for JSON. This work sometimes, but it isn't a guarantee. The model can still give you malformed JSON, miss fields you need, or even invent new ones you weren't expecting. In a demo, a 95% success rate for parsing seems pretty good. But in a production system, a 5% failure rate is a huge problem. That means one in 20 requests could fail, creating real issues for your users. There is a way to enforce Claude's output format while working with the Claude's agent SDK. It's called structured output. This feature compels the model to generate output that strictly follows a predefined structure you give it. Think of it like a binding contract between your code and the agent. Your code defines the role in a schema, and the agent it's obligated to follow them, making invalid output extremely rare. That means no regex to extract values, no try-catch blocks around JSON parsing. No null checks for missing fields. All of that defensive code you would normally write just disappears. The schema enforces the shape of your data. This contract is typically defined using tools like Zod or Pydantic, which translate to JSON schema under the hood, which is an industry standard for validating JSON data. You're not just asking for JSON. You are providing the precise architectural plans for the output you expect. The most basic part of your schema is defining the names of your fields. For each field, you must specify its data type. Is it a string of text, a number, or maybe a boolean? You also control which fields are required and which ones are optional. Required fields are guaranteed to be present in every response. The model must fill them in. Optional fields give the model flexibility when a value doesn't apply, like discount code that not every order has. Schemas can also contain nested objects, which is how you model real-world data. A review analysis might have a top-level sentiment field, but also a nested metadata object containing reviewer name, date, and verified purchase. You can nest as deep as your data requires. Let's walk through a practical example. An agent that analyzes customer reviews. Your goal is to reliably extract key information from unstructured text, like sentiment, a star rating, key points, and a summary. To do this, you first define your product review schema. It specifies that sentiment must be one of three choices, and rating is a number 1-5. This schema becomes your single source of truth. Your agent starts with this, a block of unstructured text from a review. A human can easily read it, but your application just sees a long string of characters. This is your input. After processing it with your schema, the agent produces this. It's not just structured, it's validated. You know the rating is in range, and the sentiment is in allowed value. This is trustworthy data. This reliability changes how you build applications. You can eliminate entire classes of errors related to parsing and data validation. Your code becomes simpler, more robust, and much easier to maintain. The most common use case is pulling specific fields from any unstructured text. You can extract key details from emails, legal documents, or support tickets to automate your workflows and save time. You can also use structured outputs to categorize user input. By defining the possible categories in your schema, you force the model to choose one, which makes your classification tasks highly consistent. When your agent needs to talk to another system, the data format has to be perfect. Structured outputs, let your agent generate data that can be directly used by other APIs, enabling reliable integrations. Here's a good way to think about it. A free-form response is like a blank page, creative, but unpredictable. Structured outputs are like a form with required fields constraint, but you're guaranteed to get the information you need. What happens if the model still can't produce a valid output? The SDK is built for production. It gives you a specific error, so you can build robust error handling, like trying a simpler prompt or notifying a user. This is the fundamental shift in thinking. Structured outputs transform an AI from just a creative conversational partner into a reliable, predictable data source that you can build automated systems on top of. This reliability is the bridge between impressive demos and production-grade applications. When data integrity is non-negotiable, structured outputs are a foundational requirement. It's how you move from look what AI can do to look what my application can do powered by AI.

</details>

#### Enforcing structure with schemas
With **Structured Outputs**, you can force an AI agent's response to conform to a predefined **schema**. This schema acts as a contract, defining the exact structure, data types, and constraints for the output data.

##### Core components of a schema
*   **Fields and data types**: Specifying field names and their types, like `string` or `number`.
*   **Required and optional fields**: Guaranteeing that essential data is always present.
*   **Constraints**: Adding rules, such as a number range for a rating or a list of allowed values for a category.
*   **Nested objects**: Modeling complex data by including objects within other objects.

By using a schema, your applications receive predictable, validated data. This eliminates the need for you to write complex parsing logic and error handling, making your code simpler and more robust.

#### Benefits and common applications
The primary benefit of structured outputs is that you can transform the AI from a creative conversationalist into a reliable data source. This is essential for building production-grade applications.

##### Common use cases
*   **Extracting** key details from documents, emails, or user feedback.
*   **Classifying** user input into predefined categories.
*   **Generating** perfectly formatted data for integrations with other APIs and systems.

---

## 2.3 Quiz

#### ✅ Checkpoint Q2.1 (single answer)

What problem do structured outputs solve when working with AI agents?

- **A.** They make the agent respond faster by simplifying its output
- **B.** They enforce a predefined structure on the agent's output, eliminating brittle parsing and guaranteeing the data shape your code expects.
- **C.** They allow the agent to generate longer, more detailed responses.

*Answer in the Answer Key at the end of this file.*

#### ✅ Checkpoint Q2.2 (single answer)

Why is a 95% success rate for parsing AI output considered a serious problem in production?

- **A.** It means one in twenty requests could fail, which creates real issues at scale for your users and your system's reliability
- **B.** Because the remaining 5% of responses will always contain harmful content
- **C.** Because regulators require 100% accuracy from all AI systems.

*Answer in the Answer Key at the end of this file.*

#### ✅ Checkpoint Q2.3 (select all that apply)

Which of the following are capabilities you get when defining a structured output schema? (Select all that apply)

- **A.** Specifying field data types such as string, number, or boolean
- **B.** Adding constraints like restricting a rating to a range of 1 to 5, or limiting a field to predefined choices.
- **C.** Nesting objects within objects to model complex, real-world data structures.
- **D.** Automatically correcting factual inaccuracies in the agent's analysis.

*Answer in the Answer Key at the end of this file.*

---

## 2.4 Module Summary

You have successfully learned how to transform a large language model from a creative text generator into a predictable data source for your applications.

Congratulations on completing this module. You have taken a significant step toward building more robust and reliable AI-powered systems by learning how to enforce structure on model outputs.

With the ability to define and apply *schemas*—predefined structures that dictate the format, data types, and constraints for model outputs—you can now confidently build applications that **extract** specific information from unstructured text, like pulling a customer's name and order number from an email. You can also **classify** user requests into predefined categories, creating smoother workflows for any system that needs to route information.

#### Apply what you have learned

To put this into practice, try creating a simple schema to pull the main subject, sentiment (positive, negative, neutral), and key entities from a recent news article or product review. This small exercise will solidify your understanding of how structured outputs work in a real-world context.

Your ability to get structured, predictable data from an AI agent is a powerful skill. It moves your work from experimentation to production-ready development. Keep this momentum going, and continue to build applications that are not just intelligent, but also dependable.

### Key Terms

- **Structured outputs**: The practice of forcing a large language model to generate data in a specific, predictable, and validated format.
- **Schema**: A predefined structure that acts as a template or contract, defining the exact fields, data types, and rules for the model's output.

---

## Exercise & Reflection Review

This lesson has no graded exercise. The Module Summary suggests one optional practice task.

**Optional practice (from the Module Summary):** write a schema that extracts the main subject, the sentiment (positive / negative / neutral), and the key entities from a news article or product review.

**Derived sketch** (my own example in the course's Zod style, not course code):

```typescript
const ArticleSchema = z.object({
  subject: z.string().describe("Main subject of the article in a few words"),
  sentiment: z.enum(["positive", "negative", "neutral"]).describe("Overall tone"),
  entities: z.array(z.string()).min(1).describe("People, companies, and places named"),
});
```

Why it is shaped this way:

- The `enum` is a *constraint*: it limits the field to the allowed choices.
- `.min(1)` guarantees at least one entity.
- `.describe()` tells the model what belongs in each field.

These are the schema components the lesson lists: types, required/optional fields, constraints, and nesting.

**Connection to the final project:** every system in the project starts from the same idea, that the schema is a contract between your code and the model. Module 04 goes further and shows how a schema can *cause* fabrication if `required` is overused.

---

## Answer Key

All answers below are **Official**: they come from the answer flags (`is_correct` / `correct_answer`) in the quiz data of the export.

| # | Page | Type | Question (short) | Answer | Status |
|---|---|---|---|---|---|
| Q2.1 | 2.3 | Single | What problem do structured outputs solve when working with AI agents? | B | Official |
| Q2.2 | 2.3 | Single | Why is a 95% success rate for parsing AI output considered a serious problem in production? | A | Official |
| Q2.3 | 2.3 | Multi | Which of the following are capabilities you get when defining a structured output schema? | A, B, C | Official |

### Official feedback for every option

**Q2.1** — What problem do structured outputs solve when working with AI agents?

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | They make the agent respond faster by simplifying its output | — | Structured outputs are not about speed. The problem they solve is about the reliability and predictability of the data format the agent returns. |
| B | They enforce a predefined structure on the agent's output, eliminating brittle parsing and guaranteeing the data shape your code expects. | ✅ | That's right! Without structured outputs, the same information can come back in many unpredictable formats. Structured outputs act like a binding contract, ensuring the agent's response always matches the exact schema you defined. |
| C | They allow the agent to generate longer, more detailed responses. | — | Response length is not the issue. The core problem is that free-form text output, no matter how detailed, is unreliable for your code to parse and process consistently. |

**Q2.2** — Why is a 95% success rate for parsing AI output considered a serious problem in production?

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | It means one in twenty requests could fail, which creates real issues at scale for your users and your system's reliability | ✅ | Exactly! What seems like a small failure rate in a demo becomes a major problem in production. At scale, 5% means a significant number of broken requests, failed workflows, and frustrated users. |
| B | Because the remaining 5% of responses will always contain harmful content | — | The 5% failure rate refers to parsing and format issues, not content safety. The problem is that your code cannot reliably extract the data it needs from inconsistently formatted responses. |
| C | Because regulators require 100% accuracy from all AI systems. | — | This is not about regulatory requirements. The issue is practical: think about what a 5% failure rate means when your system is handling thousands or millions of requests. |

**Q2.3** — Which of the following are capabilities you get when defining a structured output schema? (Select all that apply)

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | Specifying field data types such as string, number, or boolean | ✅ | Correct answer! Data types are available when defining schemas. |
| B | Adding constraints like restricting a rating to a range of 1 to 5, or limiting a field to predefined choices. | ✅ | Correct answer! Constraints are available when defining schemas. |
| C | Nesting objects within objects to model complex, real-world data structures. | ✅ | Correct answer! You are allowed to nest objects when defining schemas. |
| D | Automatically correcting factual inaccuracies in the agent's analysis. | — | Structured outputs control the shape and format of the data, not the accuracy of the content itself. They guarantee you get the right fields and valid types, but verifying factual correctness is a separate concern. |
