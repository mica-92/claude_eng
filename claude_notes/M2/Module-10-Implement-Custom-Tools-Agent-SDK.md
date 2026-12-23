# Module 10 · Implement Custom Tools in Claude Agent SDK

*MCP in Action (Course 2 of 4) · AI Engineering with Claude Nanodegree*

**At a glance:** 5 pages · 2 videos (2 with transcript) · 1 exercise · 0 checkpoints · 0 reflections · answers: n/a

## Contents

| # | Screen | Est. time | Checkpoint |
|---|---|---|---|
| 10.1 | [Introduction to Implementing Custom Tools in Claude Agent SDK](#101-introduction-to-implementing-custom-tools-in-claude-agent-sdk) | ~2 min |  |
| 10.2 | [Demo: Custom Tools - Multiple Tools with External API Integration](#102-demo-custom-tools---multiple-tools-with-external-api-integration) | ~16 min + video |  |
| 10.3 | [Exercise: Custom Tools - API Validator](#103-exercise-custom-tools---api-validator) | ~5 min |  |
| 10.4 | [Exercise Solution: Custom Tools - API Validator](#104-exercise-solution-custom-tools---api-validator) | ~10 min + video |  |
| 10.5 | [Module Summary](#105-module-summary) | ~2 min |  |
| | [Exercise & Reflection Review](#exercise--reflection-review) | | |
| | [Answer Key](#answer-key) | | |

*Estimated times assume ~200 words/min. The export has no official screen times.*

---

## 10.1 Introduction to Implementing Custom Tools in Claude Agent SDK

You are now ready to move beyond using pre-built tools and start teaching your agent brand-new skills. While standard tools are useful, the true power of an agent is unlocked when it is customized to solve specific, real-world problems. This is where custom tools come in.

##### Why this matters

Imagine an agent that can do more than just general tasks. What if it could perform actions unique to your business?

*   Query your company's internal inventory database to check stock levels.
*   Connect to a live weather service to give real-time forecasts.
*   Automatically check if a critical company API is running correctly and meeting performance goals.

These are not just ideas; they are practical applications that can be built. By creating custom tools, an agent gains the ability to interact with any system, API, or data source. This transforms it from a general assistant into a specialized, powerful collaborator.

##### What you will learn

In this module, learn how to design and build your own tools from the ground up using the Claude Agent SDK. Learn how to bundle multiple tools together and connect them to external APIs to fetch live information. Best practices for structuring code to make tools reliable and easy to test will also be covered.

By the end of this module, it will be possible to extend an agent's capabilities to perform nearly any task imaginable, tailored perfectly to unique needs.

#### Key Terms

- **Agent**
- **Claude Agent SDK**
- **Custom Tool**
- **createSdkMcpServer**
- **tool() helper**
- **Zod schema**

## 10.2 Demo: Custom Tools - Multiple Tools with External API Integration

Build powerful, custom tools for your agents using the Claude Agent SDK. A single tool server can house multiple tools, such as some for local calculations and another that integrates with an external API to fetch real-time data. This approach allows for a significant extension of an agent's capabilities.

##### Scenario

An application will be built where an agent needs to perform two distinct tasks:

1.  Calculate tax amounts and tips with accurate decimal precision.
2.  Fetch real-time weather data from an external API.

To achieve this, three custom tools (`calculate_tax`, `calculate_tip`, and `get_weather`) will be implemented within a single server.

> 🎬 **Video** — [watch on YouTube](https://www.youtube.com/watch?v=T6NtVucTkX4)

<details><summary>📜 Video transcript (auto-generated captions)</summary>

Welcome back. In previous lessons, we saw how you can give your agent tools. We saw the tool read and the tool write. Now, these are built-in tools, which means they come with the SDK. You don't have to do any extra logic or write any custom code for these to work. They just come bundled with the SDK when you npm install it. Now, there is read, write, bash, and a couple of others that are already included in the SDK that you can read about. Now, what if you want to define your own custom tools? What if you have your own proprietary server that you want to connect to, or what if you just want to write some custom logic or some custom code that runs when you do or agent calls a custom tool? This is what we will explore in this demo. First, I want to introduce you to two helpers that come from the claude-agent-sdk, the createSdkMcpServer and the tool. Let's see how these work in action. Let's scroll all the way down to where I have my custom tool server. The first thing you need to understand is a tool server. A tool server is a container that has a name, a version, and array of tools. This is a container for your tools, if you will. You cannot, in the SDK, use tool in isolation. It has to be wrapped inside a createSdkMcpServer. That is what you provide to the agent, and not individual tool definitions. First, in Line 197, we will create a taxToolServer, which has two tools that we will explore in a bit. First thing you need to do is createSdkMcpServer, call that helper function. It takes an object with a name, a version, and an array of tools. The first tool I want to talk about, which we can define like so. You have a tool helper, that's just a function that takes four arguments. Calculate_tax, that is the name. This is the name of the tool. Then we have a description of what the tool does. Then we have a schema of what input the tool expects. Then we have a handler, which is the actual code that runs when your agent calls this tool. For this tool here, the name is calculate_tax. It calculates the tax amount and total, including tax. The description needs to be as comprehensive as you can make it. Then calculateTaxSchema is just a Zod schema. The SDK supports Zod v3 and v4. For here, we're using v4 in this project. It takes the amount, the taxRate, and a round to the nearest cent, whether or not that's optional, but that is the Zod schema for the input for the calculate_tax tool. If you scroll back down, now, the fourth one and most important is your actual handler. That's the actual code you want to run when the agent invokes this task. Now the agent runs and reads the description. The description is in the context window of the agent. Now, whenever the agent sees a task, it thinks, do I need to perform any operation in this vein? If the answer is yes, it looks at the list of tools that it has and sees if it has a tool that can perform that operation. It has one in this case, that's calculate_tax, and then once that decision is made, it returns some JSON that tells you runtime or the SDK runtime that I need to run this code. Now, what this code is is simply a calculate_tax function that I can go into. Here, it takes the amount, the taxRate, and whether or not we want to round to the nearest zero. There's some validation, some more validation, and then we calculate the tax amount and the total, including the tax. Then we return the subtotal, the tax, the total, effectiveRate, and the currency is hard-coded to USD here. Now, the question you're probably asking is, where does the amount, taxRate, and round to the nearest cent come from? This is where Claude shows its magic. When you ask it a question, like, calculate the tax for this amount, it will internally reason and think, this is the amount that the user gave me. This is the taxRate, and whether or not the user wants to round to the nearest cent, it parses all of that from natural language and puts these as arguments to your calculate_tax function. Runs that function and returns a content. This is a known ToolResult type. It must return a ToolResult type. Now, there is a ToolResult in the SDK, but I'm overriding it here, because all we deal with is text. There is one for videos, there's one for images, and things like that. For text, it only returns content that is an array of type text, and then the text is whatever the JSON that is returned from calculate_tax is stringified. I hope that makes sense. That is the calculate_tax tool. Now we have another tool here that calculates the tip that does exactly the same thing. We have the name, we have the description, and we have the schema, that is just the amount, the tipPercentage, and whether or not we want to round as well. Then we have our handler for calculate_tip. We have our handler here. Now the handler calls the calculate_tip function. Calculate_tip is, again, defined in isolation. The reason why these tools are defined as functions in isolation is because they can be unit-tested independently. Do not just bundle your tools inside the tool definition in handlers, because that makes it harder to test them or unit-test them independently, in isolation. For our calculate_tip, it returns the subtotal, the tip amount, the total, and the tipPercentage, and the currency is hard-coded, again, to USD. Now this is our tool server created with two tools. How do we call this? How do we add this to our agent? If I navigate to my index file, we can see that I have a bunch of testers here. The first one I want to focus on is testing a single tool. Here, I have my agent definition. For await, because it's an async generator, a const message of query. Then the query is the function that we saw earlier. It takes an object with two parameters, the first one being a prompt and the second one being options. The prompt is just calculate the tax on $150 purchase with 8.5% sales tax. Now, these are the input that Claude should deduce from the sentence. Then in options, if you remember, we had allow tools earlier that had read and write. In custom tools, we must do two things. The first one is include mcpServers as part of options, and that's just a record of a name of your MCP server and what the actual code definition of the server is. That's created with create SDK tool server. If we click on this one, you'll see that it takes us to createSdkMcpServer here that we defined in taxCalculator.ts in Line 197. If we navigate back, you can see that we chose the model, and we allow tools. The second thing that needs to happen is the tools that are in allow list, in allowedTools array, must be prefixed with mcp underscore underscore, and then the name of the server, and then underscore underscore, and then the name of the function. That is how Claude calls MCP tools. That's how Claude calls custom tools in your code. Even though the name of the tool is just calculate_tax, in order for Claude, the agent here, to understand it correctly, it must begin with mcp underscore underscore, and then the name of the server that is created with createSdkMcpServer, and then two underscores again, and then the name of the tool. Now, here, I want to introduce you to different types of messages. Earlier, we just saw a result. Now we have assistant. Now, Claude will decide whether it wants to call a tool. If the content is an array, and it includes a block of type tool_use, then we just console.log that it wants to call a tool just to show you how these things actually happen under the hood. Then we check for a successful response, like we did earlier, and then we just show the result to the user in the end. Let's run this and see how it works. I am in Lesson 6 demo. I'll do npm run start. Now here we're testing the tax calculator. This is the tool_use block. The type of the block is tool_use. It has a name of the tool that it wants to call. This is the convention that I spoke about, mcp underscore underscore, and then financial-tools, the name of the server, and then underscore underscore, and then the name of the tool. This is the input. Now, Claude intelligently deduced from just my natural language prompt from just calculate the tax on this, that the amount is 150 and the tax rate is 8.5. Then we have caller type of direct, which isn't important here. Now, the agent result is basically this. It's a subtotal, a tax amount, a total, and an effective tax rate. If you remember correctly, this is exactly what is returned from our tool. Now, it took the JSON that is returned from our tool, massaged it a little bit to make it natural language understandable, and then it returns the sales tax on your 150 is 12.75, making your total, including the tax 162.75. Now I hope that makes sense. Now, to recap, we define our tool server, which is a container for our tools, using createSdkMcpServer helper. It takes an object, has a name, a version, and a array of tools. Then a tool helper that has four things: the name, the description, the schema. The schema of the input, that is the input schema. Then the actual handler. The handler needs to be in a separate function as a best practice for it to be unit-tested independently. Then in order to call that tool server, we add mcpServers in the options of our query function, we provide the name of our tool server and the code to it, and then allowedTools must follow the convention of mcp underscore underscore the name of the server, underscore underscore the name of the tool. In order to check for the actual tool_use block, we follow this logic here. Now, that is tool_use for custom tools in Claude agent SDK.

</details>

**Code:** `lesson-06-custom-tools/demo` · [GitHub](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-06-custom-tools/demo)

#### Getting Started

Follow these steps to set up the project environment.

##### Step 1: install dependencies

From the root directory of the repository, run the following command to install the necessary packages from `node_modules`.

```bash
npm install
```

##### Step 2: configure authentication

An `.env` file must be set up for environment variables.

1.  Copy the example file to create a personal configuration.
    ```bash
    cp .env.example .env
    ```
2.  In the Vocareum workspace, `ANTHROPIC_API_KEY` and `ANTHROPIC_BASE_URL` are already configured. Only the `ANTHROPIC_MODEL` needs to be provided in the `.env` file.
3.  For local development, credentials for `ANTHROPIC_API_KEY` and `ANTHROPIC_BASE_URL` must also be provided in the `.env` file.

If an `Error: ANTHROPIC_MODEL is not set` is encountered, ensure the `.env` file has been created correctly.

##### Step 3: run the demo

Once the setup is complete, the integration tests can be run from the demo directory.

```bash
npm start
```

#### Building Custom Tool Servers

The Claude Agent SDK provides helpers like *createSdkMcpServer* and *tool* to streamline the creation of custom tools.

##### A server with multiple tools

Multiple related tools can be grouped into a single server by passing an array of tool definitions to the `tools` property. This is efficient for managing related functionalities. The following example shows a server with `calculate` and `translate` tools:

```typescript
const multiToolServer = createSdkMcpServer({
  name: "utilities",
  version: "1.0.0",
  tools: [
    tool(
      "calculate",
      "Perform calculations",
      { expression: z.string() },
      async (args) => { /* ... */ }
    ),
    tool(
      "translate",
      "Translate text",
      { text: z.string(), target_lang: z.string() },
      async (args) => { /* ... */ }
    ),
  ],
});
```

##### Integrating with external APIs

Tools can interact with external services to bring real-time data into an agent. The `get_weather` tool demonstrates this by calling the Open-Meteo weather API.

When integrating APIs, it is important to implement robust error handling.
*   **Use `fetch()`** for making HTTP requests.
*   **Check `response.ok`** to handle non-successful HTTP status codes.
*   **Validate the API response structure** to ensure the data is in the expected format before use.
*   **Use a `try-catch` block** to handle network failures, JSON parsing errors, and other exceptions gracefully.
*   Return structured error messages to help with debugging.

The following code shows an example of a tool that calls an external API with error handling:
```typescript
tool(
  "get_weather",
  "Get current temperature for a location",
  { /* ...Zod schema... */ },
  async (args) => {
    try {
      const apiUrl = `https://api.open-meteo.com/v1/forecast?latitude=${args.latitude}&longitude=${args.longitude}&current=temperature_2m`;
      const response = await fetch(apiUrl);

      if (!response.ok) {
        // Handle HTTP errors
      }
      const data = await response.json();
      // ... process data
    } catch (error) {
      // Handle network errors or other exceptions
    }
  }
)
```

#### Using Your Custom Tools

To use the tools, the `query` function needs to be configured correctly.

##### Providing streaming input

Custom MCP tools require a streaming input mode. An **`async generator` must be used** for the `prompt` parameter. A simple string will not work.

For example, the prompt generator and query would be structured like this:
```typescript
// Create an async generator for the prompt
async function* generateMessages() {
  yield {
    type: "user" as const,
    message: { role: "user", content: "Your prompt here" },
    parent_tool_use_id: null,
    session_id: "demo-session"
  };
}

// Pass the generator to the query function
for await (const message of query({
  prompt: generateMessages(),
  options: { /* ... */ },
})) {
  // Handle response
}
```

##### Selectively allowing tools

When a server contains multiple tools, which ones the agent is permitted to use for a given task can be controlled with the `allowedTools` option. Tool names follow the format `mcp__<server_name>__<tool_name>`.

The agent will automatically choose the most appropriate tool from the allowed list based on the user's prompt. This is useful for security, cost management, and ensuring the agent's behavior is contextually appropriate.

Here is how to allow only the `calculate` and `translate` tools from a server named `utilities`:
```typescript
for await (const message of query({
  prompt: generateMessages(),
  options: {
    mcpServers: { "utilities": multiToolServer },
    // Only allow the calculate and translate tools
    allowedTools: [
      "mcp__utilities__calculate",
      "mcp__utilities__translate",
    ]
  },
})) { /* ... */ }
```

#### Testing Your Tools

A robust testing strategy is essential for building reliable tools.

##### Unit testing business logic

It is a best practice to unit test a tool's core logic separately from the agent integration. This allows for faster development cycles, costs nothing in API calls, and makes it easier to debug specific functions.

To make tools testable, extract the main business logic into separate, exported functions. The tool handler then becomes a thin wrapper that calls this logic.

*   **Hard-to-test approach**: Logic is embedded directly inside the `tool` handler.
    ```typescript
    tool("calculate_tax", "...", schema, async (args) => {
      // All logic is here, making it difficult to test in isolation.
    });
    ```
*   **Easy-to-test approach**: Logic is in a separate function.
    ```typescript
    export function calculateTax(amount: number, rate: number): TaxResult {
      // Business logic is here and can be unit tested directly.
    }
    
    tool("calculate_tax", "...", schema, async (args) => {
      const result = calculateTax(args.amount, args.rate);
      // Return the result
    });
    ```

Unit tests, which make no API calls, can be run with the following command:

```bash
npm run test:unit
```

##### Agent integration tests

After unit testing, integration tests can be run to verify that the tool works correctly within the agent environment.

```bash
npm run test
```

#### Combining Extended Thinking with Tools

Extended thinking can be enabled alongside tool use to gain insight into the model's reasoning process. When enabled, Claude provides its thought process before selecting a tool and after receiving the tool's result.

This creates an interleaved pattern in the response: `thinking` → `tool_use` → `thinking` → `text`.

##### Implementation

To enable this feature, set the `thinking` property in the API request. Here is how to set the `thinking` property in a `messages.create` call:

```typescript
const response = await client.messages.create({
  model: "claude-sonnet-4-5-20250929",
  thinking: {
    type: "enabled",
    budget_tokens: 10000,
  },
  tools: [/* ... */],
  messages: [/* ... */],
});
```

When a conversation is continued after a tool has been used, the `thinking` block from the previous turn **must be included** in the assistant's message history. This preserves the context of the model's reasoning.

This combination is useful for creating audit trails, debugging complex workflows, and ensuring compliance by documenting the AI's decision-making process.

#### Summary

This content showed how to build and use custom tools effectively.
*   A server with multiple related tools can be created using the `tools` array in `createSdkMcpServer`.
*   Tools are identified using the naming convention `mcp__<server_name>__<tool_name>`.
*   Agent access to tools can be controlled with the `allowedTools` option.
*   Agents automatically select the best tool from the ones allowed.
*   Tools can call external APIs using `fetch`, but require careful error handling.
*   Using custom MCP tools requires providing the prompt as an `async generator`.
*   Extracting business logic into separate functions is a best practice for enabling fast and cost-effective unit testing.
*   Combining extended thinking with tools provides transparency into the agent's reasoning before and after tool execution.

## 10.3 Exercise: Custom Tools - API Validator

In this exercise, you will build a custom tool from scratch. This tool will act as an API validator, capable of checking an API endpoint for correctness, performance, and adherence to a defined schema. This is a common requirement for engineering teams that need to monitor services, detect breaking changes, and ensure service level agreements (SLAs) are met.

You will implement the core logic for making HTTP requests, parsing responses, and performing various checks. You will then wrap this logic in a custom tool server using the Claude Agent SDK, making it available for an agent to use.

**Code:** `lesson-06-custom-tools/exercise/starter` · [GitHub](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-06-custom-tools/exercise/starter)

#### Exercise Goal

Your goal is to complete the `api-validator.ts` file to create a fully functional API validation tool. When finished, an agent will be able to use your tool to measure an API's latency, validate its response structure, and check for performance issues against a specified SLA.

#### Setup and Requirements

To complete this exercise, you will need the following:

*   The starter files located in the `M12_Implement_Custom_Tools_in_Claude_Agent_SDK/exercise/starter/` directory.
*   All necessary dependencies installed. From the repository root, run the command `npm install`.
*   A properly configured `.env` file. Copy the example file by running `cp .env.example .env` in the starter directory.
*   You must set the `ANTHROPIC_MODEL` in the `.env` file. Your API key and base URL are pre-configured in the workspace environment.

#### Your Task

Your primary task is to implement the logic and server definition in the `src/api-validator.ts` file. The file contains `TODO` comments to guide you through the process. The provided `index.ts` file contains a set of tests that will use your tool to validate your implementation. You should not modify `index.ts`.

##### Implement the validation logic

The core of the tool is the `validateApiResponse` async function. This function takes arguments like the API URL, expected fields, and a latency threshold, and it performs the validation. Your implementation should handle the following:

*   **HTTP request creation**: Construct the necessary options for the `fetch` call, including the method, headers, and request body (if applicable).
*   **Request execution and timing**: Send the request to the specified API endpoint. You must measure the time it takes to receive a response to calculate the request **latency**.
*   **Response parsing and validation**:
    *   Safely parse the JSON response body, handling any potential parsing errors.
    *   Compare the fields in the response against the `expectedFields`. Identify and report any **missing fields** as *breaking changes*.
    *   Identify any **extra fields** in the response that were not expected and report them as *warnings*.
*   **Status and performance checks**:
    *   Validate the HTTP status code to ensure it indicates success (2xx).
    *   Compare the measured latency against the `maxLatencyMs` threshold to check for **SLA violations**.
*   **Error handling**: Implement `try/catch` blocks to gracefully handle network errors that may occur if the `fetch` call fails.
*   **Structured result**: Assemble and return a `ValidationResult` object containing all the findings from your checks.

##### Create the tool server

Once your validation logic is complete, you must expose it as a custom tool.

*   Use the **createSdkMcpServer** function to initialize a new tool server named `api-validator`.
*   Inside the server definition, use the **tool() helper** to define a tool named `validate_api_response`.
*   Provide a clear description for the tool.
*   Assign the provided `validateApiSchema` to define the tool's input parameters.
*   The tool's handler should call your `validateApiResponse` function with the arguments provided by the agent. It must format the result as a JSON string and return it in the expected content block structure.

#### Running the Exercise

To test your implementation, run the pre-built tests from the exercise directory:

```bash
npm start
```

This command executes `index.ts`, which runs three tests against your tool:
1.  A basic validation of a public API.
2.  A test to detect an SLA violation using a very low latency threshold.
3.  A test to detect breaking changes by checking for non-existent fields.

#### Success Criteria

You have successfully completed the exercise when your implementation meets these conditions:

*   The `apiValidatorServer` is correctly exported from `api-validator.ts`.
*   The tool successfully validates API responses, identifying both missing and extra fields.
*   HTTP errors and network failures are handled correctly.
*   SLA violations are detected when API latency exceeds the given threshold.
*   All three automated tests pass without errors.

#### Exercise Summary

In this exercise, you built a practical, custom API validation tool using the Claude Agent SDK. You implemented the complete lifecycle of a tool's operation, from handling input and making external network requests to performing logic and returning a structured result.

##### Takeaways

*   You can create custom tool servers using **createSdkMcpServer** to host one or more related tools.
*   The **tool() helper** is used to define a tool's name, description, input schema, and handler function.
*   **Zod schemas** are used to declare the expected inputs for a tool, providing robust type-checking and validation.
*   Custom tools can perform complex tasks like making HTTP requests, processing data, and enforcing business logic.
*   A tool's handler function must process the input arguments and return its results in a specific format that the agent can understand.
*   The standard naming convention for custom tools is `mcp__<server_name>__<tool_name>`, which you use when specifying `allowedTools`.

## 10.4 Exercise Solution: Custom Tools - API Validator

This exercise solution details a custom tool that validates API responses for schema compliance, performance, and Service Level Agreement (SLA) adherence. This walkthrough explains how the solution is structured and highlights best practices for creating robust, testable custom tools.

> 🎬 **Video** — [watch on YouTube](https://www.youtube.com/watch?v=syZgaaBwKhI)

<details><summary>📜 Video transcript (auto-generated captions)</summary>

In the exercise, you're tasked with creating a custom tool that validates an API response. Measures the latency, checks for SLA compliance, and things like that. How would you implement this using createSdkMcpServer and the tool helpers from the Claude Agent SDK? Let's walk through the solution together. Let me scroll all the way to the bottom, where I have my API validator server. That uses createSdkMcpServer, as we saw takes an object of a name, a version, and an array of tools. Now, an array of tools is created using the tool helpers. In this case, we have a single tool helper here that takes a name. This is the name of the tool, a description of what the tool does. This helps Claude decide when to call it, and then the API schema, this is the input schema. The input to that tool handler would be following this schema here. Then, finally, we have our handler. The handler simply calls a validate API response function that I have defined independently for ease of unit testing. Let's inspect that. If I go navigate to validate API response, I can see that it takes an apiurl, a method, and an expected fields array, maxLatency, that's an SLA threshold, if you will, headers and a body. What it does is it makes a fetch request, or it makes a method request to the apiurl, and then measures a few things. Here, we have some validations, and then the actual response is here. It makes a fetch request to that apiurl using the fetch options above, and then checks the status code and measures the latency using Date.now minus when this whole thing started here in line 67. Then takes the responseData. If there are any errors, we return those as well. Checks for expected fields, checks for extra fields, if any, checks the status code, and checks the performance, and then returns all of this in a big object. In success, the statusCode, delayedLatency, is the schema valid, any errors in the schema, performance issues, breaking chances, or warnings. That is what the function does. Now, let's go and add it to our agent in index.ts. Index.ts, I have already opened it here. Now, all this does is it defines three tests. The first one is a basic validation test. The prompt for this is very straightforward. Validate the JSONPlaceholder users API. So httpsjsonplaceholder.typicode.com/users/1. You're probably familiar with this API. Check for fields, ID, name, email, and phone; the SLA threshold is 500 milliseconds. Now in options, we provide the MCP servers, the name of our server, API validator, and then the actual code to it here that we defined using createSdkMcpServer. Then we add the model, and we add the allowedTools following the convention, mcp, double underscore the name of the mcp server, double underscore, and then the name of the actual tool. Then here, we check if there is an assistant message that has any blocks of type tool_use, and then we console.log the Tool. Used blocks just to show you how these things work under the hood. And then otherwise, we check for the result. And if there's subtype success, then we console.log the result to the console. Now that's test Number 1. Let's run this and then run some more basic tests. To run this, it's npm run start again. Now, as you can see, a few things happened. First, Claude took our natural language prompt here. Validate the JSONPlaceholder users API. It decided that it needs to call a tool in order to validate that API, because internally, or as a built-in capability, it doesn't have a feature that checks API validation. I could try that with natural language, but that is prone to error. We need a custom tool for that. I decided to use a tool called mcp__api-validator__validate_API_response. This is the tool we provided to it. Then, for the input, it intelligently parsed at the API or JSONPlaceholders.typic.com/users/1. The method is get, and then these are the expected fields, and the maxLatency as specified in the prompt. Now, here, it called our tool, and this is the result. I'm just synifying the JSON that is returned. In particular, pay attention to the latency and any missing fields. There are no missing fields in this case. But there are extra fields in the response. Let's see how that helps. Now, the agent result, the API validation is complete. Here's the summary. Great. We took our tool result JSON and converted it to natural language. Now we can see the API endpoint, the performance, the status passed, because the latency is 79, well within the 500 milliseconds, the threshold that we specified. Everything else passed, and it correctly identified that there are some extra feels, but these don't constitute errors for us. Now, let's run it with an actual problematic call. Let me collapse this again and then scroll down to call an SLA violation that I have here. In this test, the fetch request would exceed the SLA. If we look at this one, the SLA is 10 milliseconds. Then it should validate the jsonplaceholder.typo.com/posts, which I expect to take longer than 10 milliseconds to complete. But the configuration is exactly the same. We have a tool_use block, we have a result block. Everything is exactly the same, but we expect a different response from the agent this time. Let's run it again. Npm run start. That is completed. Let's see what happens. Now, it correctly identified again that it needs an API validator tool to be used, then correctly identified the input as well. In particular, pay attention to this maxLatency that is passed as ten milliseconds. Now this is the result from the tool. The latency is 78, again, similar to the previous test, but this time it exceeds the SLA. Let's see what happens with the result here. That's the endpoint. Validation failed because of SLA validation detected. The expected is under 10 milliseconds, the actual is 78 milliseconds. Claude identified that it exceeds by 68 milliseconds. Then returned a bunch more texts and some recommendations and analysis. As you can see, Claude can be very helpful in navigating this sort of issues and these sorts of problems, and custom tools are the way to write custom logic to write custom code to check these types of issues.

</details>

**Code:** `lesson-06-custom-tools/exercise/solution` · [GitHub](https://github.com/udacity/cd14715-claude-code-classroom/tree/main/lesson-06-custom-tools/exercise/solution)

##### Solution walkthrough

The solution is broken into three main files: `api-validator.ts` for the tool itself, `api-validator.test.ts` for unit tests, and `index.ts` for agent integration tests. **This separation is a key practice for tool development.**

###### Defining the tool's schema and output

In `api-validator.ts`, the first step is to define the shape of the data your tool will work with.

1.  **Output Interface**: The `ValidationResult` interface specifies the structure of the JSON object that the tool's logic will return. This ensures a consistent and predictable output.

```typescript
    export interface ValidationResult {
      success: boolean;
      statusCode: number;
      latencyMs: number;
      schemaValid: boolean;
      // ... and other fields
    }
```

2.  **Input Schema**: The `validateApiSchema` object is a *Zod schema* that defines the inputs the tool expects from the agent. This includes the API URL, HTTP method, expected fields, and the maximum latency, along with optional fields like headers and body. Using a schema ensures that the agent provides valid and correctly typed arguments.

```typescript
    const validateApiSchema = {
      apiUrl: z.url().describe("The API endpoint URL to validate"),
      method: z.enum(["GET", "POST", "PUT", "DELETE"]),
      expectedFields: z.array(z.string()),
      maxLatencyMs: z.number().positive(),
      // ... optional fields
    };
```

###### Implementing the core validation logic

The core functionality of the tool is contained within the `validateApiResponse` function. This function is intentionally kept separate from the tool server definition. This separation makes the logic easy to test independently without needing to run a full agent.

The function performs several checks:

-   It makes an HTTP request to the specified `apiUrl`.
-   It measures the response time (`latencyMs`) and compares it against the `maxLatencyMs` to check for SLA violations.
-   It verifies that all `expectedFields` are present in the response, flagging any missing fields as breaking changes.
-   It warns about any extra, unexpected fields, which could indicate potential data leaks.
-   It checks for non-2xx HTTP status codes.

###### Creating the custom tool server

Finally, the *createSdkMcpServer* and *tool()* helpers are used to wrap the core logic into an MCP-compatible tool that Claude can use.

-   `createSdkMcpServer` initializes a server for your tool.
-   The `tool()` function defines the `validate_api_response` tool, passing its name, description, and the Zod schema.
-   The last argument to `tool()` is a handler function that receives the arguments from the agent, calls your `validateApiResponse` function, and formats the result into the structure the agent expects.

```typescript
export const apiValidatorServer = createSdkMcpServer({
    name: "api-validator",
    tools: [
    tool(
      "validate_api_response",
      "Validates API responses...",
      validateApiSchema,
      async (args) => {
        const result = await validateApiResponse(/*...args*/);
        return {
          content: [
            {
              type: "text",
              text: JSON.stringify(result, null, 2),
            },
          ],
        };
      }
    ),
    ],
});
```

##### Testing your custom tool

The solution includes two types of tests, demonstrating a comprehensive testing strategy.

###### Unit testing the business logic

The file `api-validator.test.ts` contains unit tests for the `validateApiResponse` function. These tests use a mock `fetch` to simulate various API responses (success, errors, slow responses) without making actual network calls. This allows for quick and reliable verification that the tool's logic works correctly in all scenarios.

###### Integrating the tool with an agent

The `index.ts` file shows how to use the `apiValidatorServer` with an agent. It registers the tool server in the `mcpServers` option of the `query` function. The prompts are designed to trigger the agent to use the `validate_api_response` tool to check different API endpoints and conditions.

```typescript
for await (const message of query({
    prompt: "Validate the API at ...",
    options: {
    mcpServers: {
      "api-validator": apiValidatorServer,
    },
    // ... other options
    },
})) { /* ... */ }
```

##### Common mistakes to avoid

-   **Mixing business logic with the tool definition**: Avoid writing complex logic directly inside the `tool()` handler. Extract it into a separate, testable function as shown in the solution.
-   **Neglecting unit tests**: Without unit tests, a full agent interaction is needed to test any change, which is slow and inefficient. Unit tests for the core logic provide fast feedback.
-   **Forgetting to register the MCP server**: If a custom tool is created but not added to the `mcpServers` object in the `query` options, the agent will not be able to find or use it.

## 10.5 Module Summary

You have successfully built and tested a **custom tool** from scratch. This involved using the **Claude Agent SDK** to connect an **agent** to an **external API**, enabling it to perform a complex, multi-step validation task.

##### Future applications

With this skill, your agents are no longer limited to their training data. You can now build tools that allow them to interact with live services and data sources, such as checking flight prices or monitoring server health. Consider automating a repetitive task to apply what you have learned and solve a tangible problem.

#### Key Terms

- **Agent**: An intelligent program capable of understanding and executing tasks, often by using tools.
- **Claude Agent SDK**: A toolkit for building intelligent agents, providing utilities for tool creation and agent interaction.
- **Custom Tool**: A user-defined function or service that extends an agent's capabilities, allowing it to interact with external systems or perform specialized tasks.
- **createSdkMcpServer**: A function from the Claude Agent SDK used to create a server that hosts one or more custom tools.
- **tool() helper**: A function that helps define the name, description, schema, and handler for a custom tool within the server.
- **Zod schema**: A schema used for defining the expected structure and types of a tool's input arguments, enabling automatic validation.

---

## Exercise & Reflection Review

### Exercise: Custom Tools – API Validator (screens 10.3–10.4)

**Goal.** Complete `src/api-validator.ts`. You write `validateApiResponse()` (the logic) and export `apiValidatorServer`, an SDK MCP server named `api-validator` with one tool, `validate_api_response`.

**What to build, step by step, and why**

| Step | What | Why |
|---|---|---|
| 1 | Keep `validateApiResponse()` separate from the tool definition | Logic you can unit-test without running an agent (the solution mocks `fetch`) |
| 2 | Build `fetch` options: method, headers, and a body when needed | The input schema allows GET, POST, PUT, and DELETE |
| 3 | Time the request to get `latencyMs` | Needed for the SLA check |
| 4 | Parse JSON inside `try/catch` | Bad JSON shouldn't crash the tool |
| 5 | Report **missing** expected fields as *breaking changes* and **extra** fields as *warnings* | The course treats extra fields as a possible data leak |
| 6 | Check for a 2xx status and that `latencyMs <= maxLatencyMs` | Catches HTTP errors and SLA violations |
| 7 | Catch network errors and return a structured `ValidationResult` | The agent always gets a usable result |
| 8 | Wrap it: `createSdkMcpServer({ name: "api-validator", tools: [tool("validate_api_response", description, validateApiSchema, handler)] })` | `tool()` takes a name, description, Zod schema, and handler |
| 9 | The handler returns `{ content: [{ type: "text", text: JSON.stringify(result, null, 2) }] }` | This is the content-block shape the agent expects |

**Key code (from the solution)**

```typescript
export const apiValidatorServer = createSdkMcpServer({
  name: "api-validator",
  tools: [
    tool("validate_api_response", "Validates API responses...", validateApiSchema,
      async (args) => {
        const result = await validateApiResponse(/*...args*/);
        return { content: [{ type: "text", text: JSON.stringify(result, null, 2) }] };
      }),
  ],
});
```

**Verify.** Run `npm start`. Three tests should pass: (1) basic validation of a public API, (2) an SLA violation caught with a very low latency threshold, and (3) breaking changes caught using fields that don't exist.

**Common bugs and fixes**

| Bug | Fix |
|---|---|
| Business logic written inside the `tool()` handler | Move it into a separate function you can test |
| No unit tests | Mock `fetch` to cover success, error, and slow responses |
| The server isn't in `query({ options: { mcpServers } })` | Register it as `"api-validator": apiValidatorServer` |
| The handler returns a raw object | Wrap it in `content: [{ type: "text", text }]` |
| `allowedTools` uses the wrong name | Tool names follow `mcp__<server>__<tool>` |

**Connection to the project.** Your scraper tools follow the same split: core logic (the Firecrawl call, file writes) plus a thin tool wrapper. Like this handler, `extract_scraped_info` returns a JSON string, and keeping logic separate makes the rubric's "stand out" unit tests easy.

---

## Answer Key

This lesson has no quiz questions.
