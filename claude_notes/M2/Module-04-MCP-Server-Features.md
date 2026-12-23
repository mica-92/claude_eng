# Module 04 · MCP Server Features

*MCP in Action (Course 2 of 4) · AI Engineering with Claude Nanodegree*

**At a glance:** 4 pages · 1 video (1 with transcript) · 0 exercises · 6 checkpoints · 0 reflections · answers: **Official** (from quiz data)

## Contents

| # | Screen | Est. time | Checkpoint |
|---|---|---|---|
| 4.1 | [Server Features- Tools, Prompts and Resources](#41-server-features--tools-prompts-and-resources) | ~8 min + video | ✅ |
| 4.2 | [Server Features: Resources](#42-server-features-resources) | ~2 min | ✅ |
| 4.3 | [Server Features: Prompts](#43-server-features-prompts) | ~2 min |  |
| 4.4 | [Quiz: Server Features](#44-quiz-server-features) | ~1 min | ✅ |
| | [Exercise & Reflection Review](#exercise--reflection-review) | | |
| | [Answer Key](#answer-key) | | |

*Estimated times assume ~200 words/min. The export has no official screen times.*

---

## 4.1 Server Features- Tools, Prompts and Resources

It's finally time to talk in depth about the specialized capabilities of an MCP server.

These specialized capabilities are used to connect the LLM to the external world, so they're extremely important. There are **three main capabilities** or features of an MCP server, and they're also known as the **core primitives of MCP**, underscoring their importance to the overall system.

> 🎬 **Video** — [watch on YouTube](https://www.youtube.com/watch?v=-rBadRO2f8A)

<details><summary>📜 Video transcript (auto-generated captions)</summary>

It's finally time to talk in depth about the specialized capabilities of an MCP server that I've been mentioning since the earliest slides. Recall that these specialized capabilities are used to connect the LLM to the external world, so they're extremely important. There are three main capabilities or features of an MCP server, and they're also known as the core primitives of MCP, underscoring their importance to the overall system. Let's look at them one by one. The first primitive is known as Tools. If you've used LLMs before to perform function calling, this term will be no surprise to you. Tools are simply functions that the MCP server exposes to the client that can be used to take action or run a piece of code. As the user is interacting through the host with the LLM, the LLM may determine that in order to respond to the user it needs to query your database, make calculations, or fetch information from the Internet. These actions, querying a database, performing a calculation, or fetching from the Internet, are known as tools. The tools are either executed on a remote MCP server or on the same machine as the host. Since tools allow the LLM to take action is extremely important to have explicit user approval before any tool is executed. Similar to an API, a tool definition includes certain required and optional fields. Let's see a list of these fields and go through them one by one. First, there is name, which is a unique identifier for the tool. Next, there is title, which is an optional human readable name of the tool for display purposes. Then we have description, description of the functionality. Next, we have the input schema, which is a JSON schema, defining the expected parameters. Then we have output schema, which is an optional JSON schema, defining expected output structure. Lastly, we have annotations, which are optional properties describing tool behavior. Tools can return either structured or unstructured content. Let's now look at how these tools are used in action. In the initial discovery stage of the MCP life cycle, more on this later, the client will send a request to the server to ask what tools are available for invocation. The server will send a response back in JSON format with a list of available tools, like search job and get job details. Now that the client knows what tools are available, it can send this information to the host, and together with the LLM, they can decide which tool to call and when. When it's time for a tool to be invoked, the client will send another request to the server to call a particular tool with the appropriate inputs, and the function will be executed locally or remotely. The server will send a response back with the output of the tool call. This information will be used by the LLM to process the user's request. The next core primitive of MCP we will discuss is resources. Resources provide the user with read only access to data sources, such as file contents or database records. The purpose of these resources is to provide the LLM with external context. It may find helpful when responding to a user's query. If an AI application is working with a database MCP server, like PostgreS through Supabase, it may be helpful to have a file that outlines the schemas and the relational model of the various tables in the database. The AI application will decide when it needs to reference this additional context before responding to a user. Resources are very flexible as they can provide direct paths to a file or a parameterized URL for accessing many different files. In the same way the client and the server communicate back and forth about what tools are available and when to call the tools, the client and the server communicate about what resources are available and what the contents of the resources are. Clients can also subscribe to servers for updates on resources. For example, if the schema of the database changes. If a change occurs, the server can send an update to the client, and the client will request to read the updated contents. The updated resource is now available again to the AI application to use in the exchange with the user. The last primitive is prompts. You could think of prompts as predefined templates the server has already set up for common tasks. The templates will have a body of text with some variables left empty as placeholders meant for the user to fill in. Prompts can be actual LLM prompt templates that take away the need to do prompt engineering, but they can also be simpler templates for interacting with the server's tools. Instead of the user giving an unstructured input into the AI application, the user can simply fill in the placeholders of the predefined template, and the filled out template will be sent to the server. Since the server developer knows the server's tools and resources the best, they are the best person to provide guidance on how to best use the resources and tools. For example, if the job search assistant was made more generic, so it could assist with any job title and any keywords, we could add a prompt called Search for a Job. And we could add placeholders for job title, Keyword 1, Keyword 2, city, and salary. This would prevent the user from having to submit an unstructured request to the AI application that may miss a key ingredient for the job search assistant, like the city in which they're searching for a job. This also reduces the need for the LLM to ask follow up, clarifying questions or worse, hallucinated response when it is unknown. It should go without saying at this point, but prompts operate the same way as resources and tools in that the client requests the server to list their prompts, and when needed, the client requests the server to get a prompt. These three primitives, tools, resources, and prompts make up the main features of the server. Now we'll see the main features that make up the client.

</details>

##### 1. Tools

The first primitive is known as **Tools**.

If you've used LLMs before to perform function calling, this term will be no surprise to you.

**Tools are simply functions that the MCP server exposes to the client** that can be used to take action or run a piece of code. As the user is interacting through the host with the LLM, the LLM may determine that in order to respond to the user it needs to:

* Query your database
* Make calculations
* Fetch information from the Internet

These actions—querying a database, performing a calculation, or fetching from the Internet—are known as tools. The tools are either executed on a remote MCP server or on the same machine as the host.

Since tools allow the LLM to take action, it's extremely important to have **explicit user approval** before any tool is executed.

![Course diagram](https://video.udacity-data.com/topher/2026/February/698815f5_screenshot-2026-02-08-at-10.19.40am/screenshot-2026-02-08-at-10.19.40am.jpeg)

###### Tool Definition Fields

Similar to an API, a tool definition includes certain required and optional fields. Let's see a list of these fields and go through them one by one:

* **name** - A unique identifier for the tool (required)
* **title** - An optional human readable name of the tool for display purposes
* **description** - Description of the functionality (required)
* **input schema** - A JSON schema defining the expected parameters (required)
* **output schema** - An optional JSON schema defining expected output structure
* **annotations** - Optional properties describing tool behavior

Tools can return either structured or unstructured content.

###### How Tools Are Used in Action

Let's now look at how these tools are used in action.

In the initial **discovery stage** of the MCP life cycle (more on this later), the client will send a request to the server to ask what tools are available for invocation. The server will send a response back in JSON format with a list of available tools, like `job_search` and `get_job_details`.

Now that the client knows what tools are available, it can send this information to the host, and together with the LLM, they can decide which tool to call and when.

When it's time for a tool to be invoked, the client will send another request to the server to call a particular tool with the appropriate inputs, and the function will be executed locally or remotely. The server will send a response back with the output of the tool call. This information will be used by the LLM to process the user's request.

![Course diagram](https://video.udacity-data.com/topher/2025/November/691b336b_screenshot-2025-11-17-at-8.26.52am/screenshot-2025-11-17-at-8.26.52am.jpeg)

> ✅ **Checkpoint Q1** · *Select all that apply* · answer in the [Answer Key](#answer-key)
>
> What are the two primary methods used in a 'Tools' interaction flow between an LLM and an MCP server?
>
> - **A.** Using `tools/call` to invoke a specific tool.
> - **B.** Using `tools/list` to discover available tools.
> - **C.** Using `tools/delete` to remove a tool from the server.
> - **D.** Using `tools/update` to refresh the tool list.

## 4.2 Server Features: Resources

![A list of application-controlled resources, including request types: resources/list, resources/templates/list, resources/read, and resources/subscribe.](https://video.udacity-data.com/topher/2025/November/691b3116_screenshot-2025-11-17-at-8.28.19am/screenshot-2025-11-17-at-8.28.19am.jpeg)

##### 2. Resources

The next core primitive of MCP we will discuss is **Resources**.

**Resources provide the user with read-only access to data sources**, such as:

* File contents
* Database records
* Configuration files
* Documentation

The purpose of these resources is to provide the LLM with external context it may find helpful when responding to a user's query.

For example, if an AI application is working with a database MCP server, like PostgreSQL through Supabase, it may be helpful to have a file that outlines the schemas and the relational model of the various tables in the database. The AI application will decide when it needs to reference this additional context before responding to a user.

###### Resource Flexibility

Resources are very flexible as they can provide:

* Direct paths to a file
* Parameterized URLs for accessing many different files

###### Resource Communication

In the same way the client and the server communicate back and forth about what tools are available and when to call the tools, the client and the server communicate about what resources are available and what the contents of the resources are.

Clients can also **subscribe to servers for updates on resources**. For example, if the schema of the database changes. If a change occurs, the server can send an update to the client, and the client will request to read the updated contents. The updated resource is now available again to the AI application to use in the exchange with the user.

> ✅ **Checkpoint Q2** · *Select one* · answer in the [Answer Key](#answer-key)
>
> According to the content, how are Resources defined in relation to data accessibility?
>
> - **A.** Resources are ***server*** - controlled, making the data available without user input.
> - **B.** Resources are ***application*** - controlled, providing structured access to various data sources.
> - **C.** Resources are ***database*** - controlled, serving only as connectors to the data without context.
> - **D.** Resources are ***user*** - controlled, allowing individuals to retrieve any data without limitations.

## 4.3 Server Features: Prompts

![A code snippet titled 'Job Search' that defines a function 'search_for_job' with parameters for job title, primary keyword, and city. The function aims to create a structured prompt for searching jobs based on specific criteria.](https://video.udacity-data.com/topher/2025/November/691b3198_screenshot-2025-11-17-at-8.27.37am/screenshot-2025-11-17-at-8.27.37am.jpeg)

##### 3. Prompts

The last primitive is **Prompts**.

You could think of prompts as **predefined templates** the server has already set up for common tasks. The templates will have a body of text with some variables left empty as placeholders meant for the user to fill in.

Prompts can be:

* Actual LLM prompt templates that take away the need to do prompt engineering
* Simpler templates for interacting with the server's tools

Instead of the user giving an unstructured input into the AI application, the user can simply fill in the placeholders of the predefined template, and the filled out template will be sent to the server.

###### Why Prompts Are Useful

Since the server developer knows the server's tools and resources the best, they are the best person to provide guidance on how to best use the resources and tools.

For example, if the job search assistant was made more generic, so it could assist with any job title and any keywords, we could add a prompt called "Search for a Job" with placeholders for:

* Job title
* Keyword 1
* Keyword 2
* City
* Salary

This would prevent the user from having to submit an unstructured request to the AI application that may miss a key ingredient for the job search assistant, like the city in which they're searching for a job. This also reduces the need for the LLM to ask follow-up clarifying questions or worse, provide a hallucinated response when information is unknown.

###### How Prompts Work

It should go without saying at this point, but prompts operate the same way as resources and tools in that:

1. The client requests the server to list their prompts
1. When needed, the client requests the server to get a specific prompt

#### Summary

These three primitives—**tools**, **resources**, and **prompts**—make up the main features of the server.

## 4.4 Quiz: Server Features

> ✅ **Checkpoint Q3** · *Select one* · answer in the [Answer Key](#answer-key)
>
> What are the three core primitives of an MCP server that facilitate interaction with clients?
>
> - **A.** The core primitives of an MCP server are Database, Functions, and Scripts.
> - **B.** The three core primitives of an MCP server are Tools, Resources, and Prompts.
> - **C.** MCP servers provide Outputs, Results, and Responses as their core primitives.
> - **D.** The core components of an MCP server are Invitations, Commands, and Interactions.

> ✅ **Checkpoint Q4** · *Select all that apply* · answer in the [Answer Key](#answer-key)
>
> According to the video, which of the following are key properties used to define a tool?
>
> - **A.** inputSchema
> - **B.** executionTime
> - **C.** description
> - **D.** template
> - **E.** name

> ✅ **Checkpoint Q5** · *Select one* · answer in the [Answer Key](#answer-key)
>
> What role do prompts serve in enhancing user interaction with the server?
>
> - **A.** Prompts are associated with the server's resources.
> - **B.** Prompts are solely user-generated requests.
> - **C.** Prompts provide predefined templates for common tasks to enhance user interaction.
> - **D.** Prompts are complex algorithms that require engineering from the user.

> ✅ **Checkpoint Q6** · *Select one* · answer in the [Answer Key](#answer-key)
>
> What type of access do Resources provide to data sources?
>
> - **A.** Resources provide users with write-access to data sources.
> - **B.** Resources allow users to edit database records on-demand.
> - **C.** Resources are meant for immediate direct manipulation of data by users.
> - **D.** Resources provide read-only access to data sources.

---

## Exercise & Reflection Review

This lesson has no exercises or reflection prompts. Its checkpoints are in the Answer Key below.

---

## Answer Key

All answers are **Official**, taken from the course quiz data (`is_correct` flags).

| Q | Screen | Type | Answer | Question |
|---|---|---|---|---|
| Q1 | 4.1 | Multi-select | **A, B** | What are the two primary methods used in a 'Tools' interaction flow between an LLM and an MCP server? |
| Q2 | 4.2 | Single | **B** | According to the content, how are Resources defined in relation to data accessibility? |
| Q3 | 4.4 | Single | **B** | What are the three core primitives of an MCP server that facilitate interaction with clients? |
| Q4 | 4.4 | Multi-select | **A, C, E** | According to the video, which of the following are key properties used to define a tool? |
| Q5 | 4.4 | Single | **C** | What role do prompts serve in enhancing user interaction with the server? |
| Q6 | 4.4 | Single | **D** | What type of access do Resources provide to data sources? |

### Course feedback for every option

*In the quiz data, each option's feedback is shown when the learner gets that option wrong (picks a wrong one, or misses a correct one).*

**Q1.** What are the two primary methods used in a 'Tools' interaction flow between an LLM and an MCP server?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | Using `tools/call` to invoke a specific tool. | ✔ | [You've missed a correct answer.] This method directly involves the execution of a tool action. |
| B | Using `tools/list` to discover available tools. | ✔ | [You've missed a correct answer.] Consider the initial communication phase in the LLM and MCP interaction. |
| C | Using `tools/delete` to remove a tool from the server. | ✘ | [Incorrect choice.] Reflect on the different roles of tools within the server's system. |
| D | Using `tools/update` to refresh the tool list. | ✘ | [Incorrect choice.] Review the definition characteristics of tools for more clarity. |

**Q2.** According to the content, how are Resources defined in relation to data accessibility?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | Resources are ***server*** - controlled, making the data available without user input. | ✘ | Consider how resources operate within the context of a server and client interaction. |
| B | Resources are ***application*** - controlled, providing structured access to various data sources. | ✔ | You've missed a correct answer. Think about how resources relate to providing accessibility to underlying data structures. |
| C | Resources are ***database*** - controlled, serving only as connectors to the data without context. | ✘ | Reflect on who dictates the accessibility of information within an AI application. |
| D | Resources are ***user*** - controlled, allowing individuals to retrieve any data without limitations. | ✘ | Think about the relationship between resources and the context they provide. |

**Q3.** What are the three core primitives of an MCP server that facilitate interaction with clients?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | The core primitives of an MCP server are Database, Functions, and Scripts. | ✘ | Consider how an MCP server is structured. |
| B | The three core primitives of an MCP server are Tools, Resources, and Prompts. | ✔ | You've missed a correct answer. |
| C | MCP servers provide Outputs, Results, and Responses as their core primitives. | ✘ | Think about the unique identifiers used in interaction flows. |
| D | The core components of an MCP server are Invitations, Commands, and Interactions. | ✘ | Reflect on the specialized capabilities discussed. |

**Q4.** According to the video, which of the following are key properties used to define a tool?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | inputSchema | ✔ | You've missed a correct answer. This property defines the expected inputs to a tool's function. |
| B | executionTime | ✘ | Consider the definition of a tool. This detail is not typically a necessary part of a tool definition. |
| C | description | ✔ | You've missed a correct answer. The functionality of a tool is defined by this property. |
| D | template | ✘ | Take another look at the answer you selected. This option is usually a requirement for defining a tool. |
| E | name | ✔ | You've missed a correct answer. This is essential for identifying a tool uniquely. |

**Q5.** What role do prompts serve in enhancing user interaction with the server?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | Prompts are associated with the server's resources. | ✘ | This option does not accurately represent how prompts are defined. |
| B | Prompts are solely user-generated requests. | ✘ | Consider the functionality outlined in the description of prompts. |
| C | Prompts provide predefined templates for common tasks to enhance user interaction. | ✔ | [You've missed a correct answer.] Think about what prompts do for the user in relation to server tools. |
| D | Prompts are complex algorithms that require engineering from the user. | ✘ | This choice mischaracterizes the nature of prompts. |

**Q6.** What type of access do Resources provide to data sources?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | Resources provide users with write-access to data sources. | ✘ | Take another look to see how resources are accessed. |
| B | Resources allow users to edit database records on-demand. | ✘ | Check again the capability of resources as highlighted in the text. |
| C | Resources are meant for immediate direct manipulation of data by users. | ✘ | Think about the purpose of resources mentioned in the video. |
| D | Resources provide read-only access to data sources. | ✔ | [You've missed a correct answer.] |
