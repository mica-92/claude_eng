# Module 02 · MCP Fundamentals

*MCP in Action (Course 2 of 4) · AI Engineering with Claude Nanodegree*

**At a glance:** 5 pages · 4 videos (3 with transcript) · 0 exercises · 6 checkpoints · 0 reflections · answers: **Official** (from quiz data)

## Contents

| # | Screen | Est. time | Checkpoint |
|---|---|---|---|
| 2.1 | [Why MCP?](#21-why-mcp) | ~7 min + video | ✅ |
| 2.2 | [Core Concepts of MCP](#22-core-concepts-of-mcp) | ~2 min + video | ✅ |
| 2.3 | [MCP Case Studies](#23-mcp-case-studies) | ~11 min + video | ✅ |
| 2.4 | [Your First MCP Interaction: Use Case Walkthrough](#24-your-first-mcp-interaction-use-case-walkthrough) | ~21 min + video |  |
| 2.5 | [Quiz: MCP Fundamentals](#25-quiz-mcp-fundamentals) | ~1 min | ✅ |
| | [Exercise & Reflection Review](#exercise--reflection-review) | | |
| | [Answer Key](#answer-key) | | |

*Estimated times assume ~200 words/min. The export has no official screen times.*

---

## 2.1 Why MCP?

Let's look at the motivation behind **MCP** and address some common questions or confusion about why this protocol is necessary in the first place.

We'll begin by discussing the limitations of LLMs and traditional AI systems, how adding context solves these limitations and how MCP facilitates and standardizes the process of adding this context.

> 🎬 **Video** — [watch on YouTube](https://www.youtube.com/watch?v=IKjAmsAqQ_o)

<details><summary>📜 Video transcript (auto-generated captions)</summary>

In this next section, we'll look at the motivation behind MCP and address some common questions or confusion about why this protocol is necessary in the first place. We'll begin by discussing the limitations of LLMs and traditional AI systems, how adding context solves these limitations and how MCP facilitates and standardizes the process of adding this context. When it comes to building AI applications that leverage LLMs, developers should be aware of a few key limitations. LLMs are limited by their training data, both in terms of diversity and date coverage. LLMs don't have access to real time information. LLMS don't have access to specialized tools, limiting their ability to act on a plan. Most importantly, LLMs don't have access to the external world. The consequence for AI application developers is that the LLM driving their application is unable to provide relevant, accurate and helpful responses in specialized environments. For example, if you wanted to integrate an LLM into a customer support chat bot, and a user asks, when will my package be delivered? The LLM will likely respond with something like I don't have access to your company's delivery database to check on that for you. Back in June 2023, Open AI released function calling as a new way to reliably connect the models capabilities with external tools and APIs. Since then, this capability in Open AI's models, as well as other LLMs, has extended beyond calling user defined functions or common APIs. Now, when we think of an LLM calling tools, it can include web search, file search image generation, code interpreter and computer use. However, this actually led to some redundancy, as we will see in the next few slides. As tool use became more popular as a way to resolve LLM limitations, a couple of problems arose. The first problem was that many AI application developers began developing their own custom integrations between the same LLMs and the external world. For example, 100 developers realizing they needed Open AI models to connect to sales force resulted in 100 different OpenAI to sales force connectors. The second problem was that developers found themselves building a new integration for every model provider, since each provider had a slightly different way of integrating with the external world. This included custom prompt logic, custom tool calls and custom implementations to make that specific providers integration work. These problems led to the canonical M by N integration problem. Which describes the challenge of connecting different AI applications to N different external tools. For every application, a custom integration was required. In this example, if you built three AI applications and you wanted each application to connect to Atlassian for project management, AWS, for Cloud infrastructure, and GitHub for code versioning, you would need to build these three integrations for each AI application, leaving you with nine custom integrations. Thankfully, the smart folks at Anthropic were experiencing this problem firsthand. They developed an internal protocol to standardize the bridge between AI applications and external capabilities. When they realized how useful this tool was, they decided to open source it in November 2024. While their focus was on helping claw desktop users connect their applications to external data, business tools, and development environments, it quickly became the standard protocol across the entire AI world. Instead of an M by N integration setup, MCP enables an M+N setup. If you have three AI applications and three tools, you only need six integrations. As each AI application can reuse the same connection to each tool, rather than having to create its own connection. In the same example we saw before, you would first build MCP connections to each of the three tools, and then reuse these connections for each application. Now, you only need to build three integrations, one from each application to MCP, plus the three tool connections, totaling six integrations instead of nine. The result of using MCP to build AI applications is a much simpler and more reliable way to connect AI applications to the external world.

</details>

#### LLM Limitations

When it comes to building AI applications that leverage LLMs, developers should be aware of a few key limitations:

* **LLMs are limited by their training data**, both in terms of diversity and data coverage
* **LLMs don't have access to real time information**
* **LLMs don't have access to specialized tools**, limiting their ability to act on a plan
* **Most importantly, LLMs don't have access to the external world**

The consequence for AI application developers is that the LLM driving their application is unable to provide relevant, accurate and helpful responses in specialized environments.

For example, if you wanted to integrate an LLM into a customer support chat bot, and a user asks, "when will my package be delivered?" The LLM will likely respond with something like "I don't have access to your company's delivery database to check on that for you."

#### The Rise of Function Calling

Back in June 2023, OpenAI released **function calling** as a new way to reliably connect the models capabilities with external tools and APIs.

Since then, this capability in OpenAI's models, as well as other LLMs, has extended beyond calling user defined functions or common APIs.

Now, when we think of an LLM calling tools, it can include:

* Web search
* File search
* Image generation
* Code interpreter
* Computer use

However, this actually led to some redundancy, as we will see in the next few slides.

#### The Integration Problem

As tool use became more popular as a way to resolve LLM limitations, a couple of problems arose.

**The first problem** was that many AI application developers began developing their own custom integrations between the same LLMs and the external world. For example, 100 developers realizing they needed Open AI models to connect to Salesforce resulted in 100 different OpenAI to Salesforce connectors.

**The second problem** was that developers found themselves building a new integration for every model provider, since each provider had a slightly different way of integrating with the external world. This included custom prompt logic, custom tool calls and custom implementations to make that specific providers integration work.

These problems led to the canonical **M by N integration problem**. Which describes the challenge of connecting different AI applications to N different external tools. For every application, a custom integration was required.

In this example, if you built three AI applications and you wanted each application to connect to:

* Atlassian for project management
* AWS for Cloud infrastructure
* GitHub for code versioning

You would need to build these three integrations for each AI application, leaving you with **nine custom integrations**.

#### MCP: The Solution

Thankfully, the smart folks at Anthropic were experiencing this problem firsthand. They developed an internal protocol to standardize the bridge between AI applications and external capabilities.

When they realized how useful this tool was, they decided to open source it in November 2024. While their focus was on helping Claude Desktop users connect their applications to external data, business tools, and development environments, it quickly became the standard protocol across the entire AI world.

Instead of an **M by N** integration setup, **MCP enables an M+N setup**.

If you have three AI applications and three tools, you only need **six integrations**. As each AI application can reuse the same connection to each tool, rather than having to create its own connection.

In the same example we saw before, you would first build MCP connections to each of the three tools, and then reuse these connections for each application. Now, you only need to build three integrations, one from each application to MCP, plus the three tool connections, totaling **six integrations instead of nine**.

> The result of using MCP to build AI applications is a much simpler and  reliable way to connect AI applications to the external world. 

> ✅ **Checkpoint Q1** · *Select one* · answer in the [Answer Key](#answer-key)
>
> What is a primary benefit of the Model Context Protocol (MCP) ?
>
> - **A.** LLMs do not face issues when connecting with different model providers.
> - **B.** MCP solves the M by N integration problem by allowing developers to reuse connections.
> - **C.** LLMs can access real-time information to answer user queries.
> - **D.** LLMs automatically generate custom tools for every project.

##### Resources

* [MCP Documentation](https://modelcontextprotocol.io/docs/getting-started/intro)

## 2.2 Core Concepts of MCP

Now that we've gone over the reasons why the **Model Context Protocol** was created, we're ready to see it in action.

However, before your first use case walk through, I'll briefly introduce the core concepts of MCP to build some intuition behind what you'll see. 

Let's go!

> 🎬 **Video** — [watch on YouTube](https://www.youtube.com/watch?v=YHBM43Xir3M)
>
> *No transcript in the export. Watch it in the classroom.*

**Note:** The list of MCP hosts mentioned in the video is different from what is explained in the text below. The list shown in the video is not mentioned in the text.

The MCP hosts listed in the video are:

* **Claude Desktop**
* **IDE**
* **AI Tools**

#### The Three Main Components

The Model Context Protocol is made up of three main components.

##### 1. The Server

Let's start with the server. Since this is likely the component you're most familiar with.

The **server** is an external program that exposes capabilities the AI model can use to be more useful to the user. For example, Google Sheets' MCP server exposes capabilities such as:
- Getting sheet data
- Adding columns
- Updating cells
- And more

However, the MCP server doesn't just expose tools. It actually has a few other capabilities, as we will see later.

##### 2. The Host

The next component you're likely familiar with is the **host**. Although you've probably never thought about AI applications in this way.

The host is the user-facing application that users directly interact with, such as:
- Claude Desktop
- Chat GPT
- Windsurf
- Cursor

The host's main job is to orchestrate the overall flow, receiving user queries through Claude Desktop, for example, processing the query through the selected LLM, such as Claude Sonnet 4.5, and initiating connections to MCP servers when appropriate.

##### 3. The Client

The last component is the one you're likely the least familiar with because it happens in the background, and it's called the **client**.

The client is the hidden component within the host application that manages the communication with a specific MCP server. The client acts as an intermediary between the host and the server, and is therefore responsible for the nitty-gritty details of the communication protocol.

> ✅ **Checkpoint Q2** · *Select one* · answer in the [Answer Key](#answer-key)
>
> Which statement best describes the role of the host in the Model Context Protocol (MCP) ecosystem?
>
> - **A.** The client and the server are the same component within MCP.
> - **B.** The client exposes abilities of the AI model to the user.
> - **C.** The host is the user-facing application that orchestrates queries and communications between users and the server.
> - **D.** The server is responsible for managing user interactions directly.

##### Resources

* [Model Context Protocol Documentation](https://modelcontextprotocol.io/)
* [MCP Official Blog (Further Reading)](http://blog.modelcontextprotocol.io/)
* [MCP Specification on GitHub (Documentation)](https://modelcontextprotocol.io/specification/2025-03-26)

## 2.3 MCP Case Studies

You may be wondering, how is MCP actually used in the world?

I'm here to tell you that in the last year since the Model Context Protocol was developed, **literally hundreds of production-ready MCP servers** have been developed and are ready for you to use immediately.

All you have to do is:

* Run the server's Python script, **or**
* Use a host to call the MCP server

> 🎬 **Video** — [watch on YouTube](https://www.youtube.com/watch?v=cfBoSL39AYk)

<details><summary>📜 Video transcript (auto-generated captions)</summary>

You may be wondering, how is MCP actually used in the wild. I'm here to tell you that in the last year since the model context protocol was developed, literally hundreds of production ready MCP servers have been developed and are ready for you to use immediately. All you have to do is run the server's Python Script, or use a host to call the MCP server. Hosts, as we saw, include Claude Desktop, Claude Code, VS code, Cursor, and any of your favorite IDEs. Let's see some of these in action. Sup-abase is an open-source tool that comes with a full PostgreSQL database. Supabase has a great MCP server that offers many tools for interacting with your database. When you connect a host of your choice to the Supabase MCP server, you can use natural language to interact with your database. For example, if you hook up Claude Desktop to your database of sales data, you can ask a question like, what was my highest performing product last year? Claude Desktop will use a Claude model of your choice to decide which tool to call in order to answer your question. The Supabase MCP server offers a tool called Execute SQL, which works great as LLMs are adept at generating SQL queries based on natural language text. Once the SQL query has been defined, it can be passed to the tool call, which will execute the query on the database side. When the result is ready, it can be passed back to the user to answer their question. Another useful application for MCP servers is interacting with file systems and code repositories. For example, GitHub offers an MCP server for interacting with your code repositories. A useful workflow would be connecting your IDE of choice to the GitHub MCP server, so you can interact with your remote GitHub repositories using natural language queries. You can ask questions like, when was this class last changed? What poll request was it part of? This brings your development process to an entirely new level. A third real world application of MCP servers is connecting hosts to business and productivity software, such as Slack, Notion or Google Drive. All three of these software companies offer robust production ready MCP servers that you can easily connect Claude Desktop to. You can ask Claude Desktop to summarize a document stored on Google Drive or find a relevant conversation in Slack. As a user, you don't need to know at all how these MCP servers are working as they're all connected to the host in a seamless fashion. The last real world application of MCP that we will cover is using MCP in agentic workflows. These are workflows that allow the LLM to work on behalf of the user to answer a question by choosing a path, backtracking, if necessary, and arriving at an answer. As the LLM and the agent decides which path to take, it may decide to call a function in order to retrieve context for the conversation or perform an action on behalf of the user. When the LLM decides it needs to call a tool, it can now find and use tools exposed by MCP servers that clients are connected to. Since multiple clients can connect to multiple servers, the LLM has many options for which tool to use. One benefit of using MCP servers and their tools is that the agent does not need to deal with diverse implementations of different LLMs and how they choose to call tools. Since the interface with MCP servers is defined in the protocol itself, there is no custom implementation required. This makes building agents a joy. Let's see one actual use case of building an agent connected to MCP servers. Let's take an example of a company we will call PermitNow. The company's purpose is to help users apply for different residential permits for their home construction projects. Permits are often required to perform renovations such as building a new kitchen, constructing a garage, or moving the location of a stairway. Currently, PermitNow has a long question driven flow that attempts to ask users all the questions necessary to apply for the permit. These flows have many divergent paths and are all hard coded in their code base using business logic. The main challenge with this workflow is that the user has to complete lengthy questionnaires to get to the final step where the company is ready to submit their permit. This lengthy process ends up causing very high conversion rates as users get frustrated and abandon the process. One of the developers at PermitNow has an idea that they can replace the lengthy questionnaire with an agent. Instead of the standard questionnaire interface, the agent will offer a chat interface to ask users relevant questions and choose the correct path based on the user's answers. Each step of the process can be converted into an API call, and each API call can be converted to an MCP Server. For example, an MCP server can be created for each of the steps along the process. First, a permit database MCP server can be created, which includes tools for querying permit requirements by location, project type, and property details. Next, a document generation MCP Server can be built, which includes tools for creating permit applications, generating required forms, and assembling submission packages. Lastly, we can create a municipal API MCP server, which includes tools for interfacing with city and county permit systems or checking application status or retrieving fee schedules. This architecture allows the agent to dynamically gather information through natural conversation while making real time API calls to validate requirements, check constraints, and guide users towards the correct permit path. Instead of forcing users through a rigid form, the agent can ask contextual follow up questions like, I see you're planning a deck edition. Will this be attached to your existing structure? Immediately validate zoning compliance or suggest alternative approaches based on the responses. Each MCP server operates independently, making the system modular and allowing different teams to maintain their respective services while the agent orchestrates the entire permit discovery process.

</details>

**Hosts**, as we saw, include:

* Claude Desktop
* Claude Code
* VS Code
* Cursor
* And any of your favorite IDEs

Let's see some of these in action.

#### Case Study #1: Supabase - Database Interactions

**Supabase** is an open-source tool that comes with a full PostgreSQL database. Supabase has a great MCP server that offers many tools for interacting with your database.

When you connect a host of your choice to the Supabase MCP server, you can use **natural language** to interact with your database.

##### Example Workflow

For example, if you hook up Claude Desktop to your database of sales data, you can ask a question like:

> "What was my highest performing product last year?"  
>

Claude Desktop will:

1. Use a Claude model of your choice to decide which tool to call
1. The Supabase MCP server offers a tool called **Execute SQL**
1. LLMs are adept at generating SQL queries based on natural language text
1. Once the SQL query has been defined, it can be passed to the tool call
1. The query executes on the database side
1. When the result is ready, it can be passed back to the user to answer their question

![Course diagram](https://video.udacity-data.com/topher/2026/February/69880fc2_screenshot-2026-02-08-at-9.53.17am/screenshot-2026-02-08-at-9.53.17am.jpeg)

#### Case Study #2: GitHub - Code Repository Management

Another useful application for MCP servers is **interacting with file systems and code repositories**.

For example, **GitHub** offers an MCP server for interacting with your code repositories.

##### Example Workflow

A useful workflow would be connecting your IDE of choice to the GitHub MCP server, so you can interact with your remote GitHub repositories using natural language queries.

You can ask questions like:

* "When was this class last changed?"
* "What pull request was it part of?"

This brings your development process to an entirely new level.

![Course diagram](https://video.udacity-data.com/topher/2026/February/69880ff2_screenshot-2026-02-08-at-9.54.01am/screenshot-2026-02-08-at-9.54.01am.jpeg)

#### Case Study #3: Business & Productivity Software

A third real-world application of MCP servers is connecting hosts to **business and productivity software**, such as:

* **Slack**
* **Notion**
* **Google Drive**

All three of these software companies offer **robust production-ready MCP servers** that you can easily connect Claude Desktop to.

##### Example Queries

You can ask Claude Desktop to:

* Summarize a document stored on Google Drive
* Find a relevant conversation in Slack

As a user, you don't need to know at all how these MCP servers are working—they're all connected to the host in a seamless fashion.

![Course diagram](https://video.udacity-data.com/topher/2026/February/69881015_screenshot-2026-02-08-at-9.54.38am/screenshot-2026-02-08-at-9.54.38am.jpeg)

#### Case Study #4: Agentic Workflows

The last real-world application of MCP that we will cover is using MCP in **agentic workflows**.

These are workflows that allow the LLM to work on behalf of the user to answer a question by:

* Choosing a path
* Backtracking if necessary
* Arriving at an answer

##### How It Works

As the LLM and the agent decides which path to take, it may decide to **call a function** in order to:

* Retrieve context for the conversation
* Perform an action on behalf of the user

When the LLM decides it needs to call a tool, it can now find and use tools exposed by MCP servers that clients are connected to.

Since **multiple clients can connect to multiple servers**, the LLM has many options for which tool to use.

##### Benefits

One benefit of using MCP servers and their tools is that the agent does not need to deal with diverse implementations of different LLMs and how they choose to call tools. Since the interface with MCP servers is defined in the protocol itself, there is **no custom implementation required**.

This makes building agents a joy.

![Course diagram](https://video.udacity-data.com/topher/2026/February/69881038_screenshot-2026-02-08-at-9.55.10am/screenshot-2026-02-08-at-9.55.10am.jpeg)

#### Detailed Case Study: PermitNow

Let's see one actual use case of building an agent connected to MCP servers.

##### The Company

Let's take an example of a company we will call **PermitNow**. The company's purpose is to help users apply for different residential permits for their home construction projects.

Permits are often required to perform renovations such as:

- Building a new kitchen
- Constructing a garage
- Moving the location of a stairway

##### The Problem

Currently, PermitNow has a long question-driven flow that attempts to ask users all the questions necessary to apply for the permit. These flows have many divergent paths and are all hard-coded in their codebase using business logic.

The main challenge with this workflow is that the user has to complete **lengthy questionnaires** to get to the final step where the company is ready to submit their permit.

This lengthy process ends up causing very high **conversion rates** as users get frustrated and abandon the process.

##### The Solution: MCP-Powered Agent

One of the developers at PermitNow has an idea that they can replace the lengthy questionnaire with an **agent**.

Instead of the standard questionnaire interface, the agent will offer a **chat interface** to ask users relevant questions and choose the correct path based on the user's answers.

##### Architecture

Each step of the process can be converted into an API call, and each API call can be converted to an MCP Server. For example, an MCP server can be created for each of the steps along the process:

###### 1. Permit Database MCP Server

Includes tools for:

- Querying permit requirements by location
- Querying by project type
- Querying by property details

###### 2. Document Generation MCP Server

Includes tools for:

- Creating permit applications
- Generating required forms
- Assembling submission packages

###### 3. Municipal API MCP Server

Includes tools for:

- Interfacing with city and county permit systems
- Checking application status
- Retrieving fee schedules

##### How It Works

This architecture allows the agent to **dynamically gather information** through natural conversation while making real-time API calls to:

- Validate requirements
- Check constraints
- Guide users towards the correct permit path

Instead of forcing users through a rigid form, the agent can ask contextual follow-up questions like:

> "I see you're planning a deck addition. Will this be attached to your existing structure?"

The agent can immediately:

- Validate zoning compliance
- Suggest alternative approaches based on the responses

##### Benefits

Each MCP server operates independently, making the system **modular** and allowing different teams to maintain their respective services while the agent orchestrates the entire permit discovery process.

#### Summary

MCP is being used in the world across many domains:

- **Database operations** (Supabase)
- **Code management** (GitHub)
- **Business productivity** (Slack, Notion, Google Drive)
- **Agentic workflows** (PermitNow and many others)

The common thread is that MCP provides a standardized way to connect AI applications to external capabilities, making development faster and more reliable.

> ✅ **Checkpoint Q3** · *Select all that apply* · answer in the [Answer Key](#answer-key)
>
> What are some ways in which Model Context Protocol (MCP) can be utilized in practical applications?
>
> - **A.** Agents can manage multiple MCP servers simultaneously, providing modularity and flexibility in response.
> - **B.** All workflows must be built with hard-coded business logic to function properly.
> - **C.** Agentic workflows could be used to replace lengthy questionnaires with a chat interface that asks relevant questions.
> - **D.** Using natural language to interact with databases requires a tool like Execute SQL on an MCP server.

## 2.4 Your First MCP Interaction: Use Case Walkthrough

The best way to understand the power of MCP is to see it in action.

If you have access to an [Indeed](https://www.indeed.com/) account and [Claude Desktop](https://www.claude.com/download), and you want to try this use case for yourself, instructions are below.

> 🎬 **Video** — [watch on YouTube](https://www.youtube.com/watch?v=ZvAeem6V4Is)

<details><summary>📜 Video transcript (auto-generated captions)</summary>

The best way to understand the power of MCP is to see it in action. Let's say you're in the job market for an ML Engineer position in Denver, Colorado. Your typical process is to search for positions on Indeed, scan the job descriptions, and if one checks off all your requirements, add it to a list and then go back later and apply for each job. Of course, you could manually go to Indeed and perform this search, but it would take a while to find all the postings, read through each one, check the posting against your criteria, and then apply. Instead, you want to use Claude desktop as a job search assistant. Since Claude desktop is an MCP compatible AI application, you can leverage MCP servers within the application. When combined with the LLM, Claude Sonnet four point five, for example, you have a very powerful and easy to use assistant. There are two MCP servers that will help us here. The indeed MCP server and the Gmail MCP server. These servers have already been created and standardized for reliability and comply with the model context protocol. All we have to do is enable them on Claude desktop, the host, and the client will initiate connections to the servers when the LLM determines a tool should be called. Let's see this in action. Hey, everyone, let's go through this actual example that we just discussed. The first step is opening up Claude desktop. Claude desktop can be installed online and it is pretty easy to get going and create an account. Once you have an account created, you'll see this screen. This is the main chat screen that you're probably all very familiar with at this point. What we're going to do is look at some of the features here. Specifically, this icon right here that says Search and tools. If I click this, I'm going to see a list of all of the MCP servers that I've set up, and you have the ability to toggle these servers on or off. Now, let's say I want to create a new server, or as Claude desktop calls it a new connector. If you remember the setup of the problem, I want to establish two new external connectors that are going to help us build this job search assistant. The first connector is Indeed, and the second connector is Gmail. You can see all the connectors here. They look like an app store, and in set of apps, it's MCP servers, and you can enable any of these connectors, and once enabled, you'll be able to see all the tools that that particular connector will give you access to, as well as resources and prompts if they're available. Let's scroll down here until we find Indeed. Let's just click on it for a second. You'll see a brief description of the purpose for this connector and what the tools are and who the developers are. Notice that this is developed directly from Indeed. It's a production ready server. Some of them are produced by individuals, and you'll want to just make sure that there's nothing nefarious in there or it's going to work as intended. What I'm going to do is connect this connector. It's going to ask me if I want to grant access to Indeed. In another window, it's going to confirm that Claude desktop can access my Indeed account. You'll need an Indeed account in order to go through this exercise. On another screen, I'm just going to grant indeed access through this OOS page, and now you'll see on Claude desktop, I'm officially connected. When I click this icon again, you'll see that this Indeed connector has now showed up. I can toggle this on or off, and if it's on, then it tells Claude that when I'm interacting with the chat, it may use any tools that are available from any connector that's been enabled. If I click the arrow here, I'll see the two tools that are enabled by the MCP server or the connector. Notice, I don't have to know anything about these tools. They're pretty self explanatory, I think, in this case. I don't have to know anything about the implementation of how these tools are built. I just want to enable them, and by default, they're both enabled. Now let's go back to our example here. We want to create this job search assistant. We said, we want to enable two connectors. The first one was Indeed, and the second one was Gmail. Of course, Gmail is going to require an authorization. This is important that the user authorizes access to Gmail. I'm going to hit continue. Again, in another screen, it's going to say, Do you want to authorize Gmail, and I'm going to hit continue. I'm going to have to log in on my email. This is again happening on another screen. I'm going to grant Claude access. Once that's done, you'll see that Claude desktop reloaded. If I open this up again, you'll see that the Gmail search has been enabled. Now we have a bunch of tools, but I'm only interested in Indeed and Gmail. Let's just disable the other ones that are not relevant for this exercise. Notice, these connectors all have icons next to them. There are basically two connectors. If I hit Add connector again, you can see that some are available through the web. Usually these connectors will require authorization. Then there's another connector or extension, and these actually operate on your laptop or your machine directly. For example, the file system extension, that allows Claude to access your file system. If you want to ask Claude about files on your laptop, this will enable you to do that. Let's close this out and now that we've set up both the connectors. Let's actually go through the exercise that we want to show. The first thing I want to do is I want to pass in this prompt, and I have the prompt ready. I'm going to paste it in here. I say, Can you search Indeed? I'm going to specify that I want Claude to use this connector for ML Engineer jobs in Denver, Colorado, which is where I'm based. That have the word MCP in the job description, and then I want Claude desktop to help us compose a draft e-mail to myself with the job URLs. You'll see in a minute or two, this particular Gmail connector doesn't actually have the ability to send e-mails for a good reason. It actually is more for searching your e-mails that you've already received. But for this purpose, all I want it to do is recognize who I am and what is my e-mail address. Then it's going to give us a draft e-mail. Let's go ahead and click this. I'm going to use the default model, which is Sonnet four point five. Let's see how this goes. Immediately, Claude indicates to us that in order to answer the question, it thinks it should use the Job search tool from the Indeed MCP server or the Indeed connector. You can see what the request parameters are. It's going to search for this keyword, search, location, and country code. Then most importantly, it's going to confirm that I actually want this to happen, and the user click Allow always or allow once. Otherwise, it will not be able to execute that command. Let's hit allow once. Interestingly, the first time we searched ML Engineer, there was an error. I'm not sure why that error happened, but thankfully, Claude retried the query, and it was able to find relevant jobs. Inside this box, I can see what jobs were returned when we queried Indeed with those search parameters in this dictionary above. The formatting isn't great, but I can see here there's a job title called Senior AI ML Engineer at a company called ARCA Group. There's another one here at a company Deloitte, for a job title Physical AI and robotics specialist. It looks like there's a third job here, which is at a company called MUTUAL GROUP, and the job title is Senior AI Engineer. Overall, a return three different jobs. Now, the second step is, Claude is asking us if we are going to granted access to actually check each jobs description for MCP. These are not guaranteed to have that search term that we requested MCP. All it did was query indeed job listings, for jobs that follow these parameters. The next step is going to actually read the job descriptions and check for the presence of that keyword. We're going to say allow once again. It's going job by job, and the second tool that Indeed has available is this get job details, which references a job Id. Let's just put allow always just for the sake of this exercise. It searched their ARCA Group, and then it s another job, which is from Prologis. It says that it found one job that mentions MCP. Let me continue checking the others. It's automatically checking the jobs because I allowed it to check without my explicit access. It's going through a few more jobs. You'll notice it's checking a lot of jobs here. We're probably on the ninth or tenth job. We probably should have indicated a maximum number of jobs we wanted to check for. Just because we want to demonstrate this process and see the result, let's just stop it here. We can say, thanks for retrieving jobs for me. Can you work on the draft e-mail now with the relevant job postings? What we see here is that Claude was able to read the job descriptions, find the ones that mention MCP, and then format a nice e-mail that we can send to ourself. Remember, it's not going to actually send that e-mail, but it's an e-mail that we can send to ourself, and it has the relevant information built to jobs and it has the link to actually apply to that job. In this example, we saw that Claude did not originally have the context that it needed. When it was trained, it does not have up to date information. For example, this job was posted on October 3rd, which was nine days ago. In order to provide us with an up to date relevant answer, it actually had to go through the process of calling these MCP tools, bringing in the external world into the present context, and then use that in order to answer my question. The e-mail. Knowing that it can't actually send e-mails, let's see what it does just the same. Can you send an e-mail to myself with that information? It says, I can't send this e-mail on your behalf. We knew that already. But let's just see it actually paying the Gmail MCP server so that we can know that it's actually leveraging that connector. It says, would you like to retrieve your e-mail address from your Gmail profile, so you have it handy? Or if you'd prefer I can format the e-mail content differently. Let's say yes, retrieve the e-mail address from my Gmail profile. Now you can see that it actually read the profile, and your e-mail address is gordonaddre, which is correct, and that's because I authenticated with Gmail to Claude Desktop, and it actually has some statistics about my inbox. Apparently I have 96,000 total messages and 82,000 total threads, which is a lot. That's it. We've seen how MCP can be utilized to bring in context to the LM. We saw how easy it was to distill many job postings into the relevant ones and then get to the point where we can have the draft e-mail. The last step is now draft an e-mail to this e-mail address. This is something that we can just copy and paste over to Gmail and send it directly. You can see it it's the same information from before. It's just to Gordon from Gordon, and now I can copy this entire e-mail and paste it into Gmail. That's it for this demo. Thanks for watching.

</details>

##### The Scenario: Job Search Assistant

Let's say you're in the job market for an **ML Engineer** position in Denver, Colorado.

Your typical process is to:

1. Search for positions on Indeed
1. Scan the job descriptions
1. If one checks off all your requirements, add it to a list
1. Go back later and apply for each job

Of course, you could manually go to Indeed and perform this search, but it would take a while to find all the postings, read through each one, check the posting against your criteria, and then apply.

##### Using Claude Desktop as a Job Search Assistant

Instead, you want to use **Claude Desktop** as a job search assistant. Since Claude Desktop is an MCP-compatible AI application, you can leverage MCP servers within the application.

When combined with the LLM (Claude Sonnet 4.5, for example), you have a very powerful and easy-to-use assistant.

##### The MCP Servers We'll Use

There are two MCP servers that will help us here:

* **Indeed MCP Server** - For searching and retrieving job listings
* **Gmail MCP Server** - For email operations

These servers have already been created and standardized for reliability and comply with the Model Context Protocol. All we have to do is enable them on Claude Desktop (the host), and the client will initiate connections to the servers when the LLM determines a tool should be called.

Let's see this in action.

#### Step-by-Step Walkthrough

##### Step 1: Open Claude Desktop

Claude Desktop can be installed online and it is pretty easy to get going and create an account. Once you have an account created, you'll see this screen. This is the main chat screen that you're probably all very familiar with at this point.

What we're going to do is look at some of the features here. Specifically, this icon right here that says **Search and tools**. If I click this, I'm going to see a list of all of the MCP servers that I've set up, and you have the ability to toggle these servers on or off.

##### Step 2: Add New MCP Connectors

Now, let's say I want to create a new server, or as Claude Desktop calls it, a **new connector**.

If you remember the setup of the problem, I want to establish two new external connectors that are going to help us build this job search assistant:

1. **Indeed** connector
1. **Gmail** connector

You can see all the connectors here. They look like an app store, and instead of apps, it's MCP servers. You can enable any of these connectors, and once enabled, you'll be able to see all the tools that that particular connector will give you access to, as well as resources and prompts if they're available.

##### Step 3: Connect to Indeed

Let's scroll down here until we find Indeed. Let's just click on it for a second.

You'll see:

* A brief description of the purpose for this connector
* What the tools are
* Who the developers are

**Note:** This is developed directly from Indeed. It's a production-ready server. Some of them are produced by individuals, and you'll want to just make sure that there's nothing nefarious in there or it's going to work as intended.

What I'm going to do is **connect this connector**. It's going to ask me if I want to grant access to Indeed. In another window, it's going to confirm that Claude Desktop can access my Indeed account.

> **Important:** You'll need an Indeed account in order to go through this exercise.  
>

On another screen, I'm just going to grant Indeed access through this OAuth page, and now you'll see on Claude Desktop, I'm officially connected.

When I click this icon again, you'll see that this Indeed connector has now showed up. I can toggle this on or off, and if it's on, then it tells Claude that when I'm interacting with the chat, it may use any tools that are available from any connector that's been enabled.

If I click the arrow here, I'll see the **two tools** that are enabled by the MCP server or the connector:

* `job_search`
* `get_job_details`

Notice, I don't have to know anything about these tools. They're pretty self-explanatory, I think, in this case. I don't have to know anything about the implementation of how these tools are built. I just want to enable them, and by default, they're both enabled.

##### Step 4: Connect to Gmail

Now let's go back to our example here. We want to create this job search assistant. We said we want to enable two connectors:

1. ✅ Indeed (completed)
1. Gmail (in progress)

Of course, Gmail is going to require an authorization. **This is important** that the user authorizes access to Gmail.

I'm going to hit continue. Again, in another screen, it's going to say, "Do you want to authorize Gmail?" and I'm going to hit continue. I'm going to have to log in with my email. This is again happening on another screen. I'm going to grant Claude access.

Once that's done, you'll see that Claude Desktop reloaded. If I open this up again, you'll see that the Gmail search has been enabled.

Now we have a bunch of tools, but I'm only interested in Indeed and Gmail. Let's just disable the other ones that are not relevant for this exercise.

###### Understanding Connector Types

Notice, these connectors all have icons next to them. There are basically two types of connectors:

**1. Web Connectors**

* Available through the web
* Usually these connectors will require authorization

**2. Local Extensions**

* These actually operate on your laptop or your machine directly
* For example, the **file system extension** allows Claude to access your file system
* If you want to ask Claude about files on your laptop, this will enable you to do that

Let's close this out and now that we've set up both the connectors, let's actually go through the exercise that we want to show.

##### Step 5: Submit the Query

The first thing I want to do is pass in this prompt, and I have the prompt ready. I'm going to paste it in here:

> "Can you search Indeed for ML Engineer jobs in Denver, Colorado, that have the word MCP in the job description, and then help us compose a draft email to myself with the job URLs?"  
>

**Note:** You'll see in a minute or two, this particular Gmail connector doesn't actually have the ability to send emails (for a good reason). It actually is more for searching your emails that you've already received. But for this purpose, all I want it to do is recognize who I am and what is my email address. Then it's going to give us a draft email.

Let's go ahead and click this. I'm going to use the default model, which is **Sonnet 4.5**. Let's see how this goes.

##### Step 6: Tool Execution with User Approval

Immediately, Claude indicates to us that in order to answer the question, it thinks it should use the **Job search tool** from the Indeed MCP server (or the Indeed connector).

You can see what the request parameters are:

* **keyword**: ML Engineer
* **location**: Denver, Colorado
* **country code**: US

Then most importantly, it's going to **confirm that I actually want this to happen**, and the user can click:

* Allow always
* Allow once

Otherwise, it will not be able to execute that command. Let's hit **allow once**.

Interestingly, the first time we searched "ML Engineer", there was an error. I'm not sure why that error happened, but thankfully, Claude retried the query, and it was able to find relevant jobs.

Inside this box, I can see what jobs were returned when we queried Indeed with those search parameters. The formatting isn't great, but I can see here:

* **Senior AI ML Engineer** at ARCA Group
* **Physical AI and Robotics Specialist** at Deloitte
* **Senior AI Engineer** at MUTUAL GROUP

Overall, it returned three different jobs.

##### Step 7: Detailed Job Analysis

Now, the second step is Claude is asking us if we are going to grant access to actually check each job's description for "MCP". These are not guaranteed to have that search term that we requested. All it did was query Indeed job listings for jobs that follow these parameters.

The next step is going to actually **read the job descriptions and check for the presence of that keyword**.

We're going to say **allow once** again. It's going job by job, and the second tool that Indeed has available is this `get_job_details`, which references a job ID.

Let's just put **allow always** just for the sake of this exercise.

It searched the ARCA Group job, and then it searched another job, which is from Prologis. It says that it found one job that mentions MCP. Let me continue checking the others.

It's automatically checking the jobs because I allowed it to check without my explicit approval. It's going through a few more jobs. You'll notice it's checking a lot of jobs here. We're probably on the ninth or tenth job.

> **Tip:** We probably should have indicated a maximum number of jobs we wanted to check for.  
>

Just because we want to demonstrate this process and see the result, let's just stop it here.

##### Step 8: Composing the Draft Email

We can say:

> "Thanks for retrieving jobs for me. Can you work on the draft email now with the relevant job postings?"  
>

What we see here is that Claude was able to:

1. Read the job descriptions
1. Find the ones that mention MCP
1. Format a nice email that we can send to ourselves

**Remember:** It's not going to actually send that email, but it's an email that we can send to ourselves, and it has:

* The relevant information about the jobs
* The link to actually apply to that job

##### Step 9: Understanding the Context

In this example, we saw that Claude did not originally have the context that it needed. When it was trained, it does not have up-to-date information. For example, this job was posted on October 3rd, which was nine days ago.

In order to provide us with an up-to-date, relevant answer, it actually had to go through the process of:

1. Calling these MCP tools
1. Bringing in the external world into the present context
1. Using that information to answer my question

##### Step 10: Attempting to Send (Demonstration)

The email looks good. Knowing that it can't actually send emails, let's see what it does just the same:

> "Can you send an email to myself with that information?"  
>

It says:

> "I can't send this email on your behalf."  
>

We knew that already. But let's just see it actually pinging the Gmail MCP server so that we can know that it's actually leveraging that connector.

It says:

> "Would you like to retrieve your email address from your Gmail profile, so you have it handy? Or if you'd prefer, I can format the email content differently."  
>

Let's say:

> "Yes, retrieve the email address from my Gmail profile."  
>

Now you can see that it actually read the profile, and your email address is `gordon@...`, which is correct. That's because I authenticated with Gmail to Claude Desktop, and it actually has some statistics about my inbox:

* **96,000 total messages**
* **82,000 total threads**

Which is a lot!

##### Final Step: Getting the Draft

The last step is now:

> "Draft an email to this email address"  
>

This is something that we can just copy and paste over to Gmail and send it directly. You can see it's the same information from before:

* **To:** Gordon
* **From:** Gordon

Now I can copy this entire email and paste it into Gmail.

#### Summary

That's it for this demo. We've seen how MCP can be utilized to:

* ✅ Bring in context to the LLM
* ✅ Distill many job postings into the relevant ones
* ✅ Generate a draft email with all the information we need

Thanks for watching!

## 2.5 Quiz: MCP Fundamentals

> ✅ **Checkpoint Q4** · *Select one* · answer in the [Answer Key](#answer-key)
>
> In the context of the "Job Search" MCP system discussed, which connector is used to search for job postings on Indeed?
>
> - **A.** The File System MCP Server.
> - **B.** The Indeed MCP Server.
> - **C.** The Email MCP Server.
> - **D.** The Google Calendar MCP Server.

> ✅ **Checkpoint Q5** · *Select one* · answer in the [Answer Key](#answer-key)
>
> In the context of an MCP-enabled system, what is the primary responsibility of the LLM?
>
> - **A.** Translate server commands into user-friendly formats.
> - **B.** Translate the user's natural language question into a set of queries.
> - **C.** Store user preferences for future interactions.
> - **D.** Act as a communication bridge between the client and server.

> ✅ **Checkpoint Q6** · *Select one* · answer in the [Answer Key](#answer-key)
>
> What is the main challenge that the Model Context Protocol (MCP) is designed to solve?
>
> - **A.** Improving the accuracy of language models.
> - **B.** Facilitating data integration across multiple platforms.
> - **C.** Standardizing the interface between AI applications and data sources.
> - **D.** Increasing the processing speed of AI models.

---

## Exercise & Reflection Review

This lesson has no exercises or reflection prompts. Its checkpoints are in the Answer Key below.

---

## Answer Key

All answers are **Official**, taken from the course quiz data (`is_correct` flags).

| Q | Screen | Type | Answer | Question |
|---|---|---|---|---|
| Q1 | 2.1 | Single | **B** | What is a primary benefit of the Model Context Protocol (MCP) ? |
| Q2 | 2.2 | Single | **C** | Which statement best describes the role of the host in the Model Context Protocol (MCP) ecosystem? |
| Q3 | 2.3 | Multi-select | **A, C, D** | What are some ways in which Model Context Protocol (MCP) can be utilized in practical applications? |
| Q4 | 2.5 | Single | **B** | In the context of the "Job Search" MCP system discussed, which connector is used to search for job postings on Indeed? |
| Q5 | 2.5 | Single | **B** | In the context of an MCP-enabled system, what is the primary responsibility of the LLM? |
| Q6 | 2.5 | Single | **C** | What is the main challenge that the Model Context Protocol (MCP) is designed to solve? |

### Course feedback for every option

*In the quiz data, each option's feedback is shown when the learner gets that option wrong (picks a wrong one, or misses a correct one).*

**Q1.** What is a primary benefit of the Model Context Protocol (MCP) ?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | LLMs do not face issues when connecting with different model providers. | ✘ | Review the challenges outlined regarding custom implementations. |
| B | MCP solves the M by N integration problem by allowing developers to reuse connections. | ✔ | Consider the problem with multiple custom integrations discussed in the content. |
| C | LLMs can access real-time information to answer user queries. | ✘ | Take another look at the LLM limitations; remember their lack of access to live data. |
| D | LLMs automatically generate custom tools for every project. | ✘ | Think about how LLMs interact with external tools. |

**Q2.** Which statement best describes the role of the host in the Model Context Protocol (MCP) ecosystem?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | The client and the server are the same component within MCP. | ✘ | You've missed a correct answer. Think about how the components interact within the MCP ecosystem. |
| B | The client exposes abilities of the AI model to the user. | ✘ | You've missed a correct answer. Review the information about the client's role in the communication process. |
| C | The host is the user-facing application that orchestrates queries and communications between users and the server. | ✔ | You've missed a correct answer. Consider how the host interacts with users and the other components. |
| D | The server is responsible for managing user interactions directly. | ✘ | You've missed a correct answer. Reflect on what each component's role is in relation to the overall operation of MCP. |

**Q3.** What are some ways in which Model Context Protocol (MCP) can be utilized in practical applications?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | Agents can manage multiple MCP servers simultaneously, providing modularity and flexibility in response. | ✔ | [You've missed a correct answer.] Remember how modular design benefits development. |
| B | All workflows must be built with hard-coded business logic to function properly. | ✘ | [You've missed a correct answer.] How do programs interact with API services in the MCP architecture? |
| C | Agentic workflows could be used to replace lengthy questionnaires with a chat interface that asks relevant questions. | ✔ | [You've missed a correct answer.] Think about how well chat interfaces can gather information. |
| D | Using natural language to interact with databases requires a tool like Execute SQL on an MCP server. | ✔ | [You've missed a correct answer.] Consider how tools help in querying data. |

**Q4.** In the context of the "Job Search" MCP system discussed, which connector is used to search for job postings on Indeed?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | The File System MCP Server. | ✘ | This type of server configuration is not meant for job search tasks. |
| B | The Indeed MCP Server. | ✔ | This connector is specifically for retrieving job listings. |
| C | The Email MCP Server. | ✘ | This connector does not assist with job searches. |
| D | The Google Calendar MCP Server. | ✘ | This is not related to job searching. |

**Q5.** In the context of an MCP-enabled system, what is the primary responsibility of the LLM?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | Translate server commands into user-friendly formats. | ✘ | This isn't the right function of the LLM in this context. Consider how it processes user inputs. |
| B | Translate the user's natural language question into a set of queries. | ✔ | You've missed a correct answer. Reflect on the specific role of the LLM with respect to user questions. |
| C | Store user preferences for future interactions. | ✘ | This isn't the primary function of the LLM. Think about its main interaction with user questions. |
| D | Act as a communication bridge between the client and server. | ✘ | You've missed a correct answer. Think about how the LLM interacts with user queries. |

**Q6.** What is the main challenge that the Model Context Protocol (MCP) is designed to solve?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | Improving the accuracy of language models. | ✘ | This choice focuses on a broader issue not directly related to MCP's specific challenge. |
| B | Facilitating data integration across multiple platforms. | ✘ | While integration is important, it doesn't capture the essence of MCP's main focus. |
| C | Standardizing the interface between AI applications and data sources. | ✔ | Think about the challenge that MCP is specifically designed to address in AI ecosystems. |
| D | Increasing the processing speed of AI models. | ✘ | This isn't the primary challenge that MCP aims to address. |
