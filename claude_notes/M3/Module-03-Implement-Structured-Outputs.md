# Module 03 — Implement Structured Outputs

*Course: Agent Evaluation and Observability with Claude · Program: AI Engineering with Claude*

**At a glance:** 5 pages · 2 videos (1 with transcript) · 1 exercise · 0 checkpoints · 0 reflections · answers: no quizzes

> Code for this lesson lives in the **TypeScript** repo (`cd14715-claude-code-classroom`, folder `lesson-07-structured-outputs/`). The folder number reflects that repo's own numbering, not this course's.

## Contents

- [3.1 Introduction to Implementing Structured Outputs](#31-introduction-to-implementing-structured-outputs)
- [3.2 Demo: Product Review Analyzer](#32-demo-product-review-analyzer)
- [3.3 Exercise: Structured Outputs - Meeting Notes Analyzer](#33-exercise-structured-outputs---meeting-notes-analyzer)
- [3.4 Exercise Solution: Structured Outputs - Meeting Notes Analyzer](#34-exercise-solution-structured-outputs---meeting-notes-analyzer)
- [3.5 Module Summary](#35-module-summary)
- [Exercise & Reflection Review](#exercise--reflection-review)
- [Answer Key](#answer-key)

---

## 3.1 Introduction to Implementing Structured Outputs

Welcome to the module on implementing structured outputs. We are ready to move beyond generating free-form text and start getting predictable, usable data from agents.

### Key Terms

- **Structured Output**
- **Schema**
- **JSON Schema**
- **Zod**

### Why Structured Outputs Matter
When asking an agent to summarize information, the response can be slightly different every time. While large language models are powerful, their creative and unpredictable nature can be a challenge when building reliable applications. Parsing unstructured text is often brittle and can easily break.

This is where structured outputs change the game. Instead of receiving a simple string of text, an agent can be instructed to return its response in a clean, perfectly formatted structure—like a JSON object—every single time.

Imagine building an application to analyze customer product reviews. With structured outputs, a response could look like this:

*   **sentiment**: `positive`
*   **rating**: `5`
*   **summary**: `"The customer loved the battery life and design."`
*   **recommends_purchase**: `true`

This data is immediately ready to be used in an application, whether it's to power a dashboard, update a database, or trigger another automated workflow. There is no need to write complex code to guess what the agent meant.

### What to Expect
In this module, we will learn how to define a precise *schema*, or template, for the data we want back from an agent. Then, we will learn how to enforce that schema, guaranteeing that the agent’s response always follows the rules.

By the end of this module, we will be able to transform an agent from a conversational partner into a reliable data processing engine, opening up new possibilities for building robust, intelligent applications.

---

## 3.2 Demo: Product Review Analyzer

This demo shows how to get reliable, structured data from an agent. When an agent needs to return information in a specific format, like JSON, asking for it in the prompt is not enough. The agent might return text that looks like JSON but has errors, or it might ignore the instruction entirely.

This example builds a product review analyzer that extracts specific details from a review text, such as sentiment, a rating, and key points. By enforcing a strict output structure, the agent's response is always in a predictable and usable format.

> ▶️ Run from the demo folder with `npm start` (environment: see Module 01 → Environment essentials).

> 🎬 *Video on this page — no transcript was included in the export.*

> 📁 **Code:** `lesson-07-structured-outputs/demo` · [GitHub](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-07-structured-outputs/demo)

### How It Works

The process involves defining a data structure, telling the agent to use it, and then validating the output. This approach replaces unreliable methods like manually parsing text with a more robust and type-safe system.

#### Step 1: define the output structure with zod

First, define the exact structure for the agent to return. In this demo, the file `product-review-analyzer.ts` uses Zod to create a schema called `ProductReviewSchema`.

This schema specifies that the output must be an object containing:
*   `sentiment`: A string that must be one of `positive`, `negative`, or `neutral`.
*   `rating`: A number between 1 and 5.
*   `keyPoints`: An array of strings with at least one item.
*   `summary`: A string with a maximum length of 200 characters.
*   `recommendsPurchase`: A boolean value (`true` or `false`).

Using Zod provides a clear, single source of truth for the data's shape and rules.

```typescript
export const ProductReviewSchema = z.object({
  sentiment: z
    .enum(["positive", "negative", "neutral"])
    .describe("Overall sentiment of the review"),

  rating: z
    .number()
    .min(1)
    .max(5)
    .describe("Numerical rating from 1-5 stars"),
  // ...and so on
});
```
The `.describe()` method adds human-readable descriptions to each schema field, which can be valuable for documentation, generating API specifications, or improving agent prompt instructions.

#### Step 2: convert the zod schema to a JSON schema

While Zod is great for defining schemas in an application, the agent's API needs the schema in a standard format it understands: *JSON Schema*. Use the `zod-to-json-schema` library to perform this conversion.

```typescript
import { zodToJsonSchema } from "zod-to-json-schema";

export const ProductReviewJSONSchema = zodToJsonSchema(ProductReviewSchema, {
  $refStrategy: "root",
});
```

#### Step 3: query the agent with the schema

When calling the `query` function, include the `outputFormat` option. Here, specify the `type` as `json_schema` and pass the `ProductReviewJSONSchema` just created. This instructs the agent to return its response in a JSON format that strictly follows the rules of the schema.

```typescript
for await (const message of query({
    prompt,
    options: {
    model,
    // use JSON Schema for structured output
    outputFormat: {
        type: "json_schema",
        schema: ProductReviewJSONSchema,
    },
    },
}))
```

#### Step 4: validate and use the response

When the agent sends back a successful result, the data is found in the `message.structured_output` field. Because the schema was specified, the data matches the defined structure.

The final step is to use `ProductReviewSchema.parse()` to validate the output and get a fully-typed TypeScript object. This step provides an additional layer of client-side runtime validation and ensures that the data conforms to the expected types within the application, enhancing robustness. Using `parse()` also provides type safety, meaning the code editor will know the exact shape of the `result` object, preventing common errors.

```typescript
if (message.type === 'result') {
    if (message.subtype === 'success' && message.structured_output) {
        // The output is already validated and structured
        return ProductReviewSchema.parse(message.structured_output);
    }
}
```

### Running the Demo

To run this demo, navigate to the `demo` directory for this module and follow these steps.

#### Execution

1.  **Run the script**: From the demo directory, execute the start command.
    ```bash
    npm start
    ```
2.  **Observe the output**: The console will display the structured output from analyzing a sample review, showing the extracted sentiment, rating, and other details. It will also show the results of the type safety checks.

### Summary

Enforcing structured outputs is critical for building reliable applications with agents. By defining a clear schema with a tool like Zod, the agent's responses become predictable, validated, and type-safe. This eliminates the need for fragile text parsing and makes the agent's output immediately usable in code.

---

## 3.3 Exercise: Structured Outputs - Meeting Notes Analyzer

In this exercise, you will build a meeting notes analyzer. You will use *Zod schemas* and the *Claude Agent SDK's structured output feature* to extract specific information, such as action items, decisions, and participants, from unstructured meeting transcripts. This will help you transform raw text into predictable, validated data.

#### Exercise goal

Your goal is to complete the `analyzeMeeting()` function in `src/meeting-analyzer.ts`. This function will take a meeting transcript as a string and return a structured object that conforms to a predefined Zod schema.

> 📁 **Code:** `lesson-07-structured-outputs/exercise/starter` · [GitHub](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-07-structured-outputs/exercise/starter)

#### Instructions

Follow the `TODO` comments in `src/meeting-analyzer.ts` to complete the exercise. The core tasks involve defining schemas, configuring the SDK, and processing the output.

##### 1. Add descriptions to Zod schemas

The first step is to enhance the predefined **Zod schemas**. The model needs to understand what kind of information to extract for each field. You will provide this guidance using the `.describe()` method on each field in the schemas.

-   In **ActionItemSchema**, **DecisionSchema**, and **MeetingAnalysisSchema**, append `.describe()` to each field.
-   Write a clear, concise description for each field. For example, for a `task` field, a good description would be *"The task to be completed"*. These descriptions are critical as they are passed to the model to guide the extraction process.

##### 2. Convert the Zod schema to JSON schema

The Claude Agent SDK requires a standard *JSON Schema* to enforce structured outputs. The starter code has a placeholder for this conversion.

-   Confirm that **MeetingAnalysisJSONSchema** is correctly created using the `zodToJsonSchema()` function.
-   Ensure the option `{ $refStrategy: "root" }` is used. This option flattens any nested schemas (like **ActionItemSchema** and **DecisionSchema**) into a single, complete schema definition.

##### 3. Configure the query for structured output

Next, you will instruct the `query()` function to use your **JSON Schema**.

-   Inside the `query()` call, add the `outputFormat` option.
-   Set the `type` to `"json_schema"`.
-   Assign your **MeetingAnalysisJSONSchema** to the `schema` property.

##### 4. Validate and return the structured output

Finally, you need to process the response from the model. When you use `outputFormat`, the model's response will contain a `structured_output` field.

-   Inside the `for await` loop, check if a message is a successful result.
-   If a successful message contains `structured_output`, use **MeetingAnalysisSchema.parse()** to validate the data.
-   Parsing with Zod ensures the model's output strictly matches your schema definition. If validation is successful, return the parsed object.

#### Run your code

Once you have completed all the `TODO`s, you can test your implementation.

Run the test script from the exercise directory:

```bash
npm start
```

#### Success criteria

You have successfully completed the exercise if your code runs without errors and meets the following criteria:

-   The program analyzes all three sample transcripts successfully.
-   The output for each analysis includes `date`, `participants`, `topic`, `actionItems`, `decisions`, and a `summary`.
-   Extracted `actionItems` contain `task`, `assignee`, `dueDate`, and `priority`.
-   Extracted `decisions` contain `decision`, `rationale`, and `impact`.
-   The program does not throw a "Failed to get structured output" error.

> ✏️ You edit only `src/meeting-analyzer.ts`; `src/sample-transcripts.ts` holds the test transcripts and `src/index.ts` is the runner (do not modify). Environment: see Module 01.

---

## 3.4 Exercise Solution: Structured Outputs - Meeting Notes Analyzer

This solution guide walks you through the "Structured Outputs - Meeting Notes Analyzer" exercise. You will see how to combine Zod schemas with the Claude agent SDK to extract reliable, structured data from unstructured text.

#### Introduction to the exercise

In this exercise, you will build a function that analyzes meeting transcripts. The goal is to automatically extract key information like action items, decisions, and participants into a structured format. This is a common task where language models excel, but ensuring the output is predictable and validated is crucial for building reliable applications. You will use Zod schemas to define the desired output structure and the SDK's `outputFormat` feature to enforce it.

<details>
<summary>🎬 Video transcript (auto-generated captions)</summary>

In the exercise, you were asked to complete and analyze meeting function. The analyzed meeting function takes a transcript and defines a Claude SDK agent to parse that transcript and return structured output. Now, the structured output that we want to return is of this shape. We need a date, list of participants, which is just a list of string, list of topics, lists of action items, a list of decisions. These two are particular in the sense that they are nested schemas. Each of these is an actual schema of its own. This is the action item schema defined in line 22, and this is the decision schema defined in line 31. This is the main parent schema that we want Claude to follow. If we scroll down to your agent here, In options, we add output format to ask Claude to follow a specific format. This format should return JSON, and should follow the meeting analysis JSON schema that we just defined. Then we check for the type result, subtype of success, and whether or not the message has a structured output field. If it has a structured output field, we use Zods parse method to parse that using the meeting analysis schema and return it to the color. If for whatever reason, we failed to do that, we throw an error. Let's look at our index file and see what we expect here. Here we call our analyzed meeting function passing the sprint flying meeting transcript that is defined in our sample transcript here. This is our sprint flying meeting, a typical meeting you would find. Then we cancel log So output here. Let's run the project. If I navigate to Lesson 7 exercise solution, and PM Run start, we can see that Claude returned exactly what we asked it to. Just from looking at the transcript here, which is a typical exchange between attendees, it was able to parse through it and get the date or the topic was, list of participants, action items, you identified three of them, decisions, just one, and the summary of the meeting. Here we can see the power of structured output weight Claude agent is SDK. To add structured output to your agent, all you need to do is append in output format here of type JSON and the schema, and then you check for whether the message object has a structured output property. If it does, you parse that and return it to your downstream applications.

</details>

> 📁 **Code:** `lesson-07-structured-outputs/exercise/solution` · [GitHub](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-07-structured-outputs/exercise/solution)

#### Solution walkthrough

This walkthrough explains the implementation in the `src/meeting-analyzer.ts` file. The solution involves defining a clear data structure, converting it for the API, and then prompting the model to fill it.

##### Step 1: Define the data structure with Zod

First, you need to define the exact shape of the data you want to extract. Zod is used for this because it provides a clear way to define complex, nested objects and automatically validate data against them.

The solution defines three schemas:

1.  `ActionItemSchema`: Describes a single action item with a `task`, `assignee`, `dueDate`, and `priority`.
2.  `DecisionSchema`: Describes a single decision with the `decision`, `rationale`, and `impact`.
3.  `MeetingAnalysisSchema`: This is the main schema that brings everything together. It includes meeting metadata like `date` and `participants`, along with arrays of `actionItems` and `decisions`.

Notice the use of `.describe()` in the schemas. These descriptions provide additional context to the model, helping it understand what kind of information to place in each field.

The following code shows the main schema, which combines the meeting metadata with arrays of action items and decisions.

```typescript
export const MeetingAnalysisSchema = z.object({
    date: z.string().describe("Meeting date in ISO format (YYYY-MM-DD)"),
    participants: z.array(z.string()).describe("List of meeting participants"),
    topic: z.string().describe("Main topic or title of the meeting"),
    actionItems: z.array(ActionItemSchema).describe("Action items from meeting"),
    decisions: z.array(DecisionSchema).describe("Decisions made during meeting"),
    nextMeetingDate: z
    .string()
    .optional()
    .describe("Next meeting date if mentioned (ISO format)"),
    summary: z
    .string()
    .max(500)
    .describe("Brief summary of the meeting (max 500 chars)"),
});
```

##### Step 2: Convert the Zod schema to a JSON schema

The Claude agent SDK's **outputFormat** option requires a standard JSON Schema, not a Zod schema directly. The `zod-to-json-schema` library makes this conversion simple. This step translates your Zod definition into a format the API can understand and use to structure its response.

```typescript
import { zodToJsonSchema } from "zod-to-json-schema";

// Convert to JSON Schema for API use
export const MeetingAnalysisJSONSchema = zodToJsonSchema(MeetingAnalysisSchema, {
    $refStrategy: "root",
});
```

##### Step 3: Implement the `analyzeMeeting` function

The core logic resides in the `analyzeMeeting` function. This function takes a raw transcript and uses the SDK to get a structured analysis.

-   **Construct the prompt**: The prompt clearly instructs the model to analyze the transcript and extract information corresponding to the fields in your schema. It is important that your instructions in the prompt align with the structure you defined.
-   **Call the `query` function**: The `query` function sends the request to the model. The key part of this call is the `options.outputFormat` object.
    -   You set `type` to `"json_schema"`.
    -   You pass your converted `MeetingAnalysisJSONSchema` to the `schema` property.
    This tells the model to return its answer as a JSON object that strictly follows your defined structure.

```typescript
    for await (const message of query({
      prompt,
      options: {
        model,
        outputFormat: {
          type: "json_schema",
          schema: MeetingAnalysisJSONSchema,
        },
      },
    })) {
      // ... process the result
    }
```

-   **Process and validate the result**: The `query` function streams responses. You need to check for a successful result message that contains the `structured_output`. Once you receive it, you use `MeetingAnalysisSchema.parse()` to validate the JSON object. This final check ensures the model's output is not only structured correctly but also contains the right data types, which prevents errors in the rest of your application.

```typescript
    if (message.type === "result" && message.subtype === "success" && message.structured_output) {
      // Validate with Zod for type safety
      return MeetingAnalysisSchema.parse(message.structured_output);
    }
```

#### Running the solution

To test your implementation, you can run the `index.ts` file. This file imports your `analyzeMeeting` function and calls it with a sample transcript.

```bash
# From the exercise/solution directory
npm start
```

The output will show the structured data extracted from the sample meeting, demonstrating that the schemas and prompt worked correctly.

---

## 3.5 Module Summary

Predictable, structured data can be retrieved directly from a language model by defining a clear output schema.

This module covered a critical skill for building reliable applications by creating a product review analyzer and a meeting notes extractor. This is a significant step forward from basic prompts toward building robust, production-ready systems.

By providing a model with a specific schema, unstructured text, like customer reviews or meeting transcripts, can be transformed into clean, validated data for immediate use in applications. This eliminates the need for fragile text parsing and makes code more dependable.

### Key Terms

- **Structured Output**: Data returned from an agent that conforms to a predefined schema, such as a JSON object, instead of unstructured, free-form text.
- **Schema**: A set of rules or a template that defines the structure and types of data.
- **JSON Schema**: A standard format for describing the structure of JSON data. It's used by APIs to understand the required output format.
- **Zod**: A library used to define a schema, or a set of rules, for the data's structure and types. It helps ensure data is in the correct format.

---

## Exercise & Reflection Review

### Exercise — Meeting Notes Analyzer (`lesson-07-structured-outputs/exercise/starter`)

**Goal.** Complete `analyzeMeeting()` in `src/meeting-analyzer.ts`. It should take a raw transcript and return an object that passes `MeetingAnalysisSchema`.

**What to build, step by step, and why:**

1. **Add `.describe()` to every field** in `ActionItemSchema`, `DecisionSchema`, and `MeetingAnalysisSchema`.
   - *Why:* the descriptions travel to the model inside the JSON Schema. They are the model's only per-field instructions.
2. **Convert with `zodToJsonSchema(MeetingAnalysisSchema, { $refStrategy: "root" })`.**
   - *Why:* the Agent SDK needs standard JSON Schema, not Zod.
   - `$refStrategy: "root"` flattens the nested `ActionItemSchema` and `DecisionSchema` into one complete definition.
3. **Pass the schema to `query()` as `outputFormat: { type: "json_schema", schema: MeetingAnalysisJSONSchema }`.**
   - *Why:* this is what makes the output enforced rather than merely requested.
4. **In the `for await` loop**, look for `message.type === "result"`, `subtype === "success"`, and a `structured_output` field. Return `MeetingAnalysisSchema.parse(message.structured_output)`.
   - *Why:* `parse()` adds client-side runtime validation and gives you a fully typed object.
   - If no such message arrives, throw (the runner's "Failed to get structured output" error).

**Key code (from the solution page):**

```typescript
for await (const message of query({
  prompt,
  options: { model, outputFormat: { type: "json_schema", schema: MeetingAnalysisJSONSchema } },
})) {
  if (message.type === "result" && message.subtype === "success" && message.structured_output) {
    return MeetingAnalysisSchema.parse(message.structured_output);
  }
}
```

**Verify.** Run `npm start` in the exercise folder. A passing run means:

- no "Failed to get structured output" error;
- each analysis contains `date`, `participants`, `topic`, `actionItems`, `decisions`, and `summary`;
- action items carry `task`, `assignee`, `dueDate`, and `priority`;
- decisions carry `decision`, `rationale`, and `impact`.

**Common bugs and fixes (derived):**

| Symptom | Likely cause | Fix |
|---|---|---|
| "Failed to get structured output" | `outputFormat` is missing, or you check the wrong message type | Add `outputFormat`. Check `type === "result"` and `subtype === "success"`. |
| Nested fields come back wrong or missing | Conversion done without `$refStrategy: "root"` | Pass the option so nested schemas are inlined. |
| Fields filled with vague content | Weak or missing `.describe()` text | Write concrete descriptions, e.g. "ISO format (YYYY-MM-DD)". |
| Zod throws on `summary` | The solution caps `summary` at 500 chars with `.max(500)` | Keep the description in line with the constraint, so the model knows the limit. |

**Connection to the final project:** the Python systems use the Messages API with a *forced tool call* rather than the Agent SDK's `outputFormat`, but the idea is the same. You parse structured output (`tool_use.input`), never free text.

---

## Answer Key

This lesson has no quizzes or checkpoints.
