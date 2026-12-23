# Module 03 · MCP Architecture & Roles

*MCP in Action (Course 2 of 4) · AI Engineering with Claude Nanodegree*

**At a glance:** 5 pages · 4 videos (3 with transcript) · 0 exercises · 9 checkpoints · 0 reflections · answers: **Official** (from quiz data)

## Contents

| # | Screen | Est. time | Checkpoint |
|---|---|---|---|
| 3.1 | [The Host, The Client, and The Server: Uderstanding MCP Roles](#31-the-host-the-client-and-the-server-uderstanding-mcp-roles) | ~15 min + video | ✅ |
| 3.2 | [The Language of MCP- JSON-RPC](#32-the-language-of-mcp--json-rpc) | ~4 min + video |  |
| 3.3 | [Transport Mechanisms- stdio and Streamable HTTP](#33-transport-mechanisms--stdio-and-streamable-http) | ~8 min + video | ✅ |
| 3.4 | [Lifecycle Management](#34-lifecycle-management) | ~5 min + video | ✅ |
| 3.5 | [Quiz: MCP Architecture and Roles](#35-quiz-mcp-architecture-and-roles) | ~1 min | ✅ |
| | [Exercise & Reflection Review](#exercise--reflection-review) | | |
| | [Answer Key](#answer-key) | | |

*Estimated times assume ~200 words/min. The export has no official screen times.*

---

## 3.1 The Host, The Client, and The Server: Uderstanding MCP Roles

We're going to strip away each of the three components of the protocol and look at them individually, and then we'll see how they all communicate to make up an MCP workflow. Each component has a well defined set of roles and responsibilities.

Before we explore each component individually, it's helpful to understand the overall architecture that MCP uses.

> 🎬 **Video** — [watch on YouTube](https://www.youtube.com/watch?v=WIfDZO7W8l8)

<details><summary>📜 Video transcript (auto-generated captions)</summary>

Now that you've seen a walk-through of MCP in action, you're beginning to have some intuition for the various components of the protocol. We're going to strip away each of the three components of the protocol and look at them individually, and then we'll see how they all communicate to make up an MCP workflow. Each component has a well defined set of roles and responsibilities, which enables the seamless workflow we just saw in the walk through. Before we explore each component individually, it's helpful to understand the overall architecture that MCP uses. MCP's architecture is known as a client server architecture, which is a popular model for distributed applications. In this architecture, the server provides a function or a service to one or many clients, which initiate requests for such services. The most famous client server architecture is the Internet. When you visit a website, your browser, the client, sends a request across the Internet to a web server, which processes this request, retrieves the appropriate web page files, and then sends them back to your browser, which displays the page. In the case of MCP, the architecture works in the very same way. The MCP servers provide functions, like queuing a database or fetching data from a website, and the client, facilitated by the host, submits requests for these functions when they're needed. This architecture enables structured and secure communication between AI applications and the external world. It is important to realize that the host can access multiple MCP servers simultaneously. But for each server, a unique client is created, which maintains a one-to-one connection between the client and the server. For example, if Claude Desktop is using three MCP servers, as we saw before at Lasian AWS, and GitHub. It needs to instantiate three separate clients for each of the servers. The reason MCP appear so seamless is because each component has a well defined set of roles, and therefore, a separation of concerns is maintained. Let's look at each of these roles individually. As we briefly mentioned before, the host is the AI application, like Visual Studio Code or Claude Desktop, that users directly interact with. The host's main responsibility is to coordinate all the processes and ensure everything remains compliant. More specifically, the host has the following responsibilities. First, the host is responsible for creating and managing multiple client instances. For example, if a developer using Visual Studio Code wants to connect to Figma's MCP server, the host will create a specific client instance for this connection. If the developer also wants to connect to their local file system, MCP server, the host will create another client instance for this connection. Second, for each client connection, the host controls permissions and the life cycle of the connection. It also enforces security policies and consent requirements, like asking the user if they consent to connecting to Gmail's MCP server before the connection is established. Lastly, the host coordinates LLM integration between the user and the application. This means that the host is responsible for delivering the LLM capabilities to the user through a chat interface or developer environment. Remember, the user is interacting with an AI application that's powered by an LLM that decides when to call an external capability. The next component in the architecture we will look at is the client. As we mentioned before, the client operates behind the scenes, but it is still a critical part of ensuring a seamless workflow. The client can be considered the intermediary between the host and the server and is responsible for the exchange of information between the two components. Each client is created by the host and maintains an isolated connection to the server it is receiving contexts from and sending back to the host. The client has the following responsibilities. First, it is responsible for routing protocol messages by directionally from the server and back to the host. During this exchange, the client is also responsible for protocol negotiation and capability exchange, which we will cover through an example in a little bit. Second, the client manages subscriptions and notifications between the server and the host. An MCP client can subscribe to various events that occur on the server side, such as resource changes. For example, an MCP client working with an MCP file system server can subscribe to project folder changes. The server will notify the client when files are added, modified, or deleted from the folder, and the client can update the host with this information. Lastly, since the client has a separate session for each server is able to maintain security boundaries between each server. This is extremely important because many servers require user authentication to establish the connection. For example, the Gmail MCP server requires users to sign into their Gmail account. If security boundaries were not maintained, these credentials could potentially leak to another MCP server. The last of the three components, and perhaps the most interesting one, is the server. Servers provide specialized capabilities that AI applications can use to connect the LLM to the external world. You will see that an MCP server is just a very lightweight wrapper around existing functionality you already have in your programs, like functions and prompts. They can either run locally on the same system as the host or remotely over a network. These options, local or remote, are called transport mechanisms, and we will look at them more in a little bit. The server has a few main responsibilities. First, the server's main responsibility is to expose its capabilities to the client. The server's capabilities can take the form of tools, prompts, or resources. These are known as MCP primitives, and we will go over each in detail later on. Second, the server facilitates stateful sessions with the client by remembering information about the client and their previous interactions, as opposed to a stateless connection where each interaction would be memoryless. The MCP server typically stores things like session context, conversation history, resource states, and authentication status. Lastly, MCP servers must operate independently and have extremely focused capabilities. The creators of the model context protocol have put forward five important design principles when creating servers. We'll go over a couple here. Firstly, servers should be extremely easy to build. They should only focus on their specific, well defined capabilities and not worry about any orchestration, as this is the responsibility of the host. Secondly, servers should maintain clear boundaries. They should not be able to see into other servers or read the whole conversation occurring within the host. It is common for an application to leverage a multi-server setup, but only the host should control the cross-server interactions. We will put the link to all the design principles in the class resources. Now that we have looked at each component individually, let's see how they all work together in an end-to-end workflow. We will revisit the example we saw in the walkthrough, where we use Claude Desktop as a job search assistant. The first step begins when we interact with the host, Claude Desktop. By posing a query, can you search indeed for ML engineer jobs in Denver? The host, Claude Desktop, processes this query and uses its LLM, Claude Sonnet 4.5, to understand the request and determine which external capabilities are needed to respond to the query. Next, Claude Desktop directs its client component to connect to the Indeed server. The client then queries the Indeed server to discover what capabilities functions, in this case, the server offers, such as job_search and get_job_details. Based on the query and the LLM's determination, Claude Desktop instructs the client to invoke specific capabilities from the server. The client will first invoke the job_search function with our desired search term. Then it will invoke the get_job_details function to search for the keyword we requested. The Indeed server executes the requested functionality and returns the result to the client. Lastly, the client relays the result back to Claude Desktop, which incorporates it into the context for the LLM, and responds directly back to the user. I found the following job in Denver that matches your requirements. The mechanics of how each component communicates with each other will be discussed in the next few sessions. But at this point, you should understand what role each component plays in the workflow and the chronology of events in an end-to-end application.

</details>

##### Client-Server Architecture

MCP's architecture is known as a **client-server architecture**, which is a popular model for distributed applications.

In this architecture, the server provides a function or a service to one or many clients, which initiate requests for such services. The most famous client-server architecture is the Internet. When you visit a website, your browser (the client) sends a request across the Internet to a web server, which processes this request, retrieves the appropriate web page files, and then sends them back to your browser, which displays the page.

In the case of MCP, the architecture works in the very same way. The MCP servers provide functions, like querying a database or fetching data from a website, and the client, facilitated by the host, submits requests for these functions when they're needed.

This architecture enables **structured and secure communication** between AI applications and the external world.

###### One-to-One Connection

It is important to realize that the host can access multiple MCP servers simultaneously. But for each server, a **unique client is created**, which maintains a one-to-one connection between the client and the server.

For example, if Claude Desktop is using three MCP servers (Atlassian, AWS, and GitHub), it needs to instantiate three separate clients for each of the servers.

The reason MCP appears so seamless is because each component has a well defined set of roles, and therefore, a **separation of concerns** is maintained.

![Course diagram](https://video.udacity-data.com/topher/2026/February/69880513_screenshot-2026-02-08-at-9.06.29am/screenshot-2026-02-08-at-9.06.29am.png)

##### The Three Components and Their Roles

Let's look at each of these roles individually.

#### 1. The Host

As we briefly mentioned before, the **host** is the AI application, like Visual Studio Code or Claude Desktop, that users directly interact with.

The host's main responsibility is to coordinate all the processes and ensure everything remains compliant. More specifically, the host has the following responsibilities:

###### Host Responsibilities

**1. Creating and managing multiple client instances**

For example, if a developer using Visual Studio Code wants to connect to Figma's MCP server, the host will create a specific client instance for this connection. If the developer also wants to connect to their local file system MCP server, the host will create another client instance for this connection.

**2. Controlling permissions and lifecycle**

For each client connection, the host controls permissions and the lifecycle of the connection. It also enforces security policies and consent requirements, like asking the user if they consent to connecting to Gmail's MCP server before the connection is established.

**3. Coordinating LLM integration**

The host coordinates LLM integration between the user and the application. This means that the host is responsible for delivering the LLM capabilities to the user through a chat interface or developer environment. Remember, the user is interacting with an AI application that's powered by an LLM that decides when to call an external capability.

![Course diagram](https://video.udacity-data.com/topher/2026/February/69880557_screenshot-2026-02-08-at-9.08.41am/screenshot-2026-02-08-at-9.08.41am.jpeg)

#### 2. The Client

The next component in the architecture we will look at is the **client**.

As we mentioned before, the client operates behind the scenes, but it is still a critical part of ensuring a seamless workflow. The client can be considered the **intermediary** between the host and the server and is responsible for the exchange of information between the two components.

Each client is created by the host and maintains an isolated connection to the server it is receiving context from and sending back to the host.

###### Client Responsibilities

**1. Routing protocol messages**

It is responsible for routing protocol messages bidirectionally from the server and back to the host. During this exchange, the client is also responsible for **protocol negotiation** and **capability exchange**, which we will cover through an example in a little bit.

**2. Managing subscriptions and notifications**

The client manages subscriptions and notifications between the server and the host. An MCP client can subscribe to various events that occur on the server side, such as resource changes.

For example, an MCP client working with an MCP file system server can subscribe to project folder changes. The server will notify the client when files are added, modified, or deleted from the folder, and the client can update the host with this information.

**3. Maintaining security boundaries**

Since the client has a separate session for each server, it is able to maintain **security boundaries** between each server. This is extremely important because many servers require user authentication to establish the connection.

For example, the Gmail MCP server requires users to sign into their Gmail account. If security boundaries were not maintained, these credentials could potentially leak to another MCP server.

![Course diagram](https://video.udacity-data.com/topher/2026/February/6988057f_screenshot-2026-02-08-at-9.09.26am/screenshot-2026-02-08-at-9.09.26am.jpeg)

#### 3. The Server

The last of the three components, and perhaps the most interesting one, is the **server**.

Servers provide specialized capabilities that AI applications can use to connect the LLM to the external world. You will see that an MCP server is just a very lightweight wrapper around existing functionality you already have in your programs, like functions and prompts.

They can either run:

- **Locally** on the same system as the host
- **Remotely** over a network

These options (local or remote) are called **transport mechanisms**, and we will look at them more in a little bit.

###### Server Responsibilities

**1. Exposing capabilities to the client**

The server's main responsibility is to expose its capabilities to the client. The server's capabilities can take the form of:

- **Tools** - Executable functions
- **Prompts** - Predefined templates
- **Resources** - Read-only data sources

These are known as **MCP primitives**, and we will go over each in detail later on.

**2. Facilitating stateful sessions**

The server facilitates **stateful sessions** with the client by remembering information about the client and their previous interactions, as opposed to a stateless connection where each interaction would be memoryless.

The MCP server typically stores things like:

- Session context
- Conversation history
- Resource states
- Authentication status

**3. Operating independently with focused capabilities**

MCP servers must operate independently and have extremely focused capabilities. The creators of the Model Context Protocol have put forward five important design principles when creating servers. We'll go over a couple here:

- **Servers should be extremely easy to build** - They should only focus on their specific, well-defined capabilities and not worry about any orchestration, as this is the responsibility of the host
- **Servers should maintain clear boundaries** - They should not be able to see into other servers or read the whole conversation occurring within the host

It is common for an application to leverage a multi-server setup, but only the host should control the cross-server interactions. You can read the full set of MCP server design principles in the official MCP documentation.

![Course diagram](https://video.udacity-data.com/topher/2026/February/698805aa_screenshot-2026-02-08-at-9.10.03am/screenshot-2026-02-08-at-9.10.03am.jpeg)

#### End-to-End Workflow Example

Now that we have looked at each component individually, let's see how they all work together in an end-to-end workflow. We will revisit the example we saw in the walkthrough, where we use Claude Desktop as a job search assistant.

###### Step 1: User Interacts with the Host

The process begins when we interact with the host (Claude Desktop) by posing a query:

> "Can you search Indeed for ML engineer jobs in Denver?"

The host, Claude Desktop, processes this query and uses its LLM (Claude Sonnet 4.5) to understand the request and determine which external capabilities are needed to respond to the query.

###### Step 2: Client Connects to the Server

Next, Claude Desktop directs its client component to connect to the Indeed server. The client then queries the Indeed server to discover what capabilities (functions, in this case) the server offers, such as `job_search` and `get_job_details`.

###### Step 3: Client Invokes Server Capabilities

Based on the query and the LLM's determination, Claude Desktop instructs the client to invoke specific capabilities from the server.

The client will:

1. First invoke the `job_search` function with our desired search term
2. Then invoke the `get_job_details` function to search for the keyword we requested

###### Step 4: Server Executes and Returns Results

The Indeed server executes the requested functionality and returns the result to the client.

###### Step 5: Response Back to User

Lastly, the client relays the result back to Claude Desktop, which incorporates it into the context for the LLM, and responds directly back to the user:

> "I found the following job in Denver that matches your requirements..."

![Course diagram](https://video.udacity-data.com/topher/2026/February/698805df_screenshot-2026-02-08-at-9.11.00am/screenshot-2026-02-08-at-9.11.00am.jpeg)

> ✅ **Checkpoint Q1** · *Select one* · answer in the [Answer Key](#answer-key)
>
> Which MCP component is responsible for 'Maintaining security boundaries' and 'Routing protocol messages bi-directionally'?
>
> - **A.** (a) The Host
> - **B.** (b) The Client
> - **C.** (c) The Server

## 3.2 The Language of MCP- JSON-RPC

We've talked at a fairly high level about how the Model Context Protocol works. Let's pull back the curtain and look at some lower level features.

We'll start by examining the protocol MCP uses to structure communication between the various components. The protocol used by MCP is called **JSON-RPC 2.0**, which, as we'll see, is widely used.

Let's dig in.

> 🎬 **Video** — [watch on YouTube](https://www.youtube.com/watch?v=fpKuM1-qcGg)
>
> *No transcript in the export. Watch it in the classroom.*

##### Why We Need a Communication Protocol

You might be wondering why we need a communication protocol at all.

Well, in order for the components to exchange messages in a consistent and predictable way, they need to conform to a standard format. Additionally, all MCP server developers in the open source community need to know how the clients expect to receive messages.

This enables an integrated ecosystem, so different developers can develop different components and rest assured, their components will be able to communicate with each other.

##### Breaking Down JSON-RPC 2.0

Let's break down JSON-RPC 2.0 into its different parts.

###### The RPC Component: Remote Procedure Call

First, let's talk about **RPC**, which stands for **Remote Procedure Call**.

Since the client and server can be operating in different networks (a local MCP client calling a remote MCP server) or in the same network (a local MCP client calling a local MCP server), we need a way for application developers to write their programs once with the same function calls working, whether they're calling local or remote services.

This is where the remote procedure call comes in. It handles the network communication and data formatting for that function.

If we're trying to call a remote MCP server, RPC will package the request and send it over the network, where it's remotely executed, and then return to the calling program as if the function ran locally. The specific RPC method used in MCP is the JSON-RPC format.

For your reference, other RPCs include:
- XML-RPC
- gRPC
- SOAP

###### The JSON Component

Let's understand the JSON component next.

The JSON part of the protocol is set apart from other RPCs because its protocol is encoded in **JSON format**. You've likely encountered JSON format. But if the off chance you haven't, it's a lightweight text format based on a collection of name-value pairs. These values can be strings, arrays, etc.

JSON is a convenient format to structure messages in the RPC because:
- It's easy to read by humans
- It's easy to parse by machines
- It's language agnostic, which allows MCP developers to work across many different programming languages
- It's well established in the developer community

###### The Version: 2.0

The last component specifies the version of the protocol being used.

MCP currently uses **version 2.0** of the JSON-RPC protocol, which has slight differences from Version 1.0. You don't really need to worry too much about this, but know that the version of the protocol is very important for behind the scenes exchanges.

When a client and server are about to establish a connection, they both communicate what version of the protocol they're using. In order for that connection to be made, both the server and the client must be using the same version.

This is known as the **negotiation phase** of the MCP workflow, and we'll see more of this later.

##### Three Types of Messages

The JSON-RPC 2.0 protocol defines three types of messages, which should seem intuitive to you based on your knowledge of the client-server architecture.

###### 1. Request Message

The **request message** is sent from the client to the server to initiate an operation.

This request message must include:
- A unique identifier
- The method name to invoke
- The parameters for the method (if any)

###### 2. Response Message

The **response message** is sent from the server back to the client in reply to the request message.

This response message must include:
- The same identifier given by the client in the request
- Either a result (for success) or an error (for failure)

###### 3. Notification Message

The last message is known as a **notification** because it's a one-way message. The receiver must not send a response back.

For example, the server can send a notification to the client that the request is still processing.

##### Resources

* [MCP Protocol Basics](https://modelcontextprotocol.io/specification/2025-06-18/basic)

## 3.3 Transport Mechanisms- stdio and Streamable HTTP

If you've made it this far, great job! We've covered a lot—from the data format of the protocol to the core primitives and the client features.

This topic discusses **how the messages are transported** between clients and servers.

Remember that in each of the previous sections, the server and the client were constantly communicating back and forth with each other to ask for things like:
- "Hey, what kind of tools do you have?"
- "Can you elicit a response from the user?"
- "Can I access this file directory?"

The Model Context Protocol specifies the mechanism of how these messages are transported. Let's see what this entails.

> 🎬 **Video** — [watch on YouTube](https://www.youtube.com/watch?v=OQrqKMbrRwE)

<details><summary>📜 Video transcript (auto-generated captions)</summary>

If you've made it this far, great job, we've covered a lot from the data format of the protocol to the core primitives and the client features. We just need to go over one last topic before we can see how everything fits together. The last topic discusses how the messages are transported between clients and servers. Remember that in each of the previous sections, the server and the client were constantly communicating back and forth with each other to ask for things like, hey, what kind of tools do you have? Or can you elicit a response from the user, or can I access this file directory? The model context protocol specifies the mechanism of how these messages are transported. Let's see what this entails. The first transport mechanism is called standard IO, and it stands for standard input and output. If you've ever written a program where you added logging or print statements for debugging purposes, these messages are all sent to the terminal or screen where your program is running. This is known as standard output. You typically read from this standard output to see what is happening in your program. Moreover, if you've ever written a program where you requested input from the user through the terminal, your terminal is reading from the default input stream, known as standard input. Since this is a simple transport mechanism that runs entirely locally on your machine, it offers a great option for MCP communication between the server and the client. If the client and by extension, the host and the server are running on the same machine, standard IO is a great choice for the MCP transport mechanism. For example, if you write an MCP server as a local program and then expose it to a client, you also have running on your machine, there's no network configuration required for the client and the server to pass messages back and forth. They can simply communicate over standard IO. When standard IO is chosen as the transport mechanism, the following process is initiated. The client launches the MCP server as a sub process. The client submits a request message to the server standard in, such as list all your tools. The server reads this request as a JSON RPC message from its standard input and sends a response message to its standard output. The client reads a message from standard output and proceeds accordingly. When the client is finished, it closes the connection and terminates the sub process. However, what if the MCP client and the server are on different machines? Let's say you're interacting with an MCP client through Cloud desktop running on your machine, and you want to access the Jira MCP server. Of course, the Jira MCP server and its corresponding program do not live on your local machine. You need a way to communicate remotely to access this server. This is where the second transport mechanism comes into play. This transport mechanism is called streamable HTTP, and we will understand why shortly. Note, if you see HTTP plus SSE transport, this is simply an older version of streamable HTTP and was updated in protocol version on November 5th, 2024. To understand this transport mechanism, it's helpful to think about how APIs work. When you interact with an API, you're either submitting a POST or a GET request over an HTTP connection. Each API has an point that you call directly, and typically looks something like name of the end point/route. In the same way, each MCP server that is compatible with this kind of remote transport mechanism must provide clients with a single HTTP endpoint path. The client can send messages to this endpoint path by submitting either an HTTP POST request or an HTTP GET request. The first request the client sends to the server is a POST request to initialize the connection. At this point, the session is assigned an ID, which will organize all interactions between the client and the server. The slight difference between MCP servers and APIs is that MCP servers may use server sent events to send messages back to the client. These types of messages are streamed to the client while the connection is open. In the previous version of the protocol, the MCP server only sent messages through a dedicated SSE endpoint. However, with the new streamable HTTP mechanism, servers can dynamically choose to submit their response as a simple HTTP response or as a server sent event.

</details>

##### Transport Mechanism #1: Standard IO

The first transport mechanism is called **Standard IO**, and it stands for **standard input and output**.

###### Understanding Standard IO

If you've ever written a program where you added logging or print statements for debugging purposes, these messages are all sent to the terminal or screen where your program is running. This is known as **standard output**. You typically read from this standard output to see what is happening in your program.

Moreover, if you've ever written a program where you requested input from the user through the terminal, your terminal is reading from the default input stream, known as **standard input**.

###### When to Use Standard IO

Since this is a simple transport mechanism that runs entirely locally on your machine, it offers a great option for MCP communication between the server and the client.

If the client (and by extension, the host) and the server are running on the **same machine**, standard IO is a great choice for the MCP transport mechanism.

For example, if you write an MCP server as a local program and then expose it to a client you also have running on your machine, there's no network configuration required for the client and the server to pass messages back and forth. They can simply communicate over standard IO.

###### How Standard IO Works

When standard IO is chosen as the transport mechanism, the following process is initiated:

1. **The client launches the MCP server as a subprocess**
1. **The client submits a request message** to the server's standard in, such as "list all your tools"
1. **The server reads this request** as a JSON-RPC message from its standard input and sends a response message to its standard output
1. **The client reads the message** from standard output and proceeds accordingly
1. **When the client is finished**, it closes the connection and terminates the subprocess

![Course diagram](https://video.udacity-data.com/topher/2026/February/69880e6e_screenshot-2026-02-08-at-9.47.36am/screenshot-2026-02-08-at-9.47.36am.jpeg)

##### Transport Mechanism #2: Streamable HTTP

However, what if the MCP client and the server are on different machines?

Let's say you're interacting with an MCP client through Claude Desktop running on your machine, and you want to access the Jira MCP server. Of course, the Jira MCP server and its corresponding program do not live on your local machine. You need a way to communicate remotely to access this server.

This is where the second transport mechanism comes into play.

###### What is Streamable HTTP?

This transport mechanism is called **Streamable HTTP**, and we will understand why shortly.

**Note:** If you see "HTTP + SSE transport," that is the older transport from protocol version 2024-11-05. Streamable HTTP replaced it in version 2025-03-26.

###### Understanding HTTP Endpoints

To understand this transport mechanism, it's helpful to think about how APIs work. When you interact with an API, you're either submitting a POST or a GET request over an HTTP connection.

Each API has an endpoint that you call directly, and typically looks something like:

```javascript
https://api.example.com/endpoint/route
```

In the same way, each MCP server that is compatible with this kind of remote transport mechanism must provide clients with a **single HTTP endpoint path**.

###### How Streamable HTTP Works

The client can send messages to this endpoint path by submitting either:

- An HTTP POST request
- An HTTP GET request

**The workflow:**

1. **The first request the client sends to the server is a POST request** to initialize the connection
2. **At this point, the session is assigned an ID**, which will organize all interactions between the client and the server
3. **The server may use server-sent events (SSE)** to send messages back to the client. These types of messages are streamed to the client while the connection is open

![Course diagram](https://video.udacity-data.com/topher/2026/February/69880e1b_screenshot-2026-02-08-at-9.46.08am/screenshot-2026-02-08-at-9.46.08am.jpeg)

###### Evolution from SSE to Streamable HTTP

In the previous version of the protocol, the MCP server only sent messages through a dedicated SSE endpoint.

However, with the new **streamable HTTP mechanism**, servers can dynamically choose to submit their response as:

* A simple HTTP response, **or**
* A server-sent event

##### Summary

The two transport mechanisms are:

<table>
<thead>
<tr>
<th>Transport</th>
<th>Use Case</th>
<th>Connection Type</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Standard IO</strong></td>
<td>Client and server on same machine</td>
<td>Local subprocess communication</td>
</tr>
<tr>
<td><strong>Streamable HTTP</strong></td>
<td>Client and server on different machines</td>
<td>Remote HTTP connections with optional SSE streaming</td>
</tr>
</tbody>
</table>

> ✅ **Checkpoint Q2** · *Select one* · answer in the [Answer Key](#answer-key)
>
> What is the main difference between the Standard IO mechanism and Streamable HTTP in the context of client-server communication?
>
> - **A.** Standard IO is effective for communication between clients and servers on the same machine, while Streamable HTTP is for communication between different machines.
> - **B.** Standard IO is used for both local and remote communication.
> - **C.** Streamable HTTP requires complex network configurations for communication.
> - **D.** Streamable HTTP is a simple mechanism that runs entirely locally.

> ✅ **Checkpoint Q3** · *Select one* · answer in the [Answer Key](#answer-key)
>
> In the `stdio` mechanism, the Client launches the Server as a _____________ and communicates with it by writing to its `stdin` and reading from its `stdout`.
>
> - **A.** Thread
> - **B.** Container
> - **C.** Subprocess
> - **D.** Network Service

> ✅ **Checkpoint Q4** · *Select one* · answer in the [Answer Key](#answer-key)
>
> The `Streamable HTTP` transport uses Server-Sent Events and a single endpoint path to manage communication.
>
> - **A.** True
> - **B.** False

## 3.4 Lifecycle Management

Now that we've explored the inner workings of the transport mechanism, we've covered all the major concepts of the Model Context Protocol.

The next step is to go through a step-by-step walkthrough of a typical MCP client-server interaction.

Let's check it out.

> 🎬 **Video** — [watch on YouTube](https://www.youtube.com/watch?v=rjS9IDF7SCo)

<details><summary>📜 Video transcript (auto-generated captions)</summary>

Now that we've explored the inner workings of the transport mechanism, we've officially covered all the major concepts of the model context protocol. The next step before looking at some code is to go through a step by step walkthrough of a typical MCP client server interaction. Let's check it out. The first step in the MCP workflow is an initialization exchange. The purpose of this process is for the client and the server to get to know each other. The most important characteristic they're vetting each other for is what protocol version each is using. It's important for both the client and the server to be using compatible protocol versions to prevent communication errors. Next, they determine what capabilities the other has to offer. The client may declare it has a capability to elicit messages from the user, known as elicitation, as we saw before. The server may declare it has the ability to provide tools and resources. This is known as capability negotiation. The whole process of initialization sounds like a first date. The second step is simply known as the operation phase, as it includes all the steps after the initialization and before shutdown. In a typical MCP workflow, the client sends a request to the server for the server to list all the tools it can provide. It is important for the client to know what tools it has access to and how to call each tool. When the time comes for a client to execute a tool, it sends a request to the server to call a specific tool. The server will execute the requested tool and send the output in its response back to the client. The same process applies to prompts and resources. Other than using the server's core primitives, prompts, resources, and tools, the client can also subscribe to notifications from the server. If a server's tool list changes, it can send a notification to the client, so it can update its knowledge of the available capabilities. The final step of the MCP workflow is known as shutdown. Typically, the client is responsible for shutting down the connection with the server. The way in which the client shuts down the connection depends on the transport mechanism used by the client and the server. In the case of standard IO, the client closes the input stream to the child process and waits for a graceful exit. In the case of streamable HTTP, the HTTP connections are closed. Note, the server can also initiate shutdown by closing its output stream to the client and exiting. Typically, you won't have to worry about proper shutdown unless you're writing your own custom clients.

</details>

#### The MCP Workflow: Three Main Phases

##### Phase 1: Initialization

The first step in the MCP workflow is an **initialization exchange**. The purpose of this process is for the client and the server to get to know each other.

The most important characteristic they're vetting each other for is **what protocol version each is using**. It's important for both the client and the server to be using compatible protocol versions to prevent communication errors.

###### Capability Negotiation

Next, they determine what capabilities the other has to offer.

- The **client** may declare it has a capability to elicit messages from the user, known as **elicitation**, as we saw before
- The **server** may declare it has the ability to provide tools and resources

This is known as **capability negotiation**. The whole process of initialization sounds like a first date!

![Course diagram](https://video.udacity-data.com/topher/2026/February/69881110_screenshot-2026-02-08-at-9.58.49am/screenshot-2026-02-08-at-9.58.49am.jpeg)

##### Phase 2: Operation Phase

The second step is simply known as the **operation phase**, as it includes all the steps after the initialization and before shutdown.

In a typical MCP workflow, here's what happens:

###### 1. Discovering Available Tools

The client sends a request to the server for the server to **list all the tools** it can provide. It is important for the client to know:
- What tools it has access to
- How to call each tool

###### 2. Executing Tools

When the time comes for a client to execute a tool, it sends a request to the server to **call a specific tool**. The server will execute the requested tool and send the output in its response back to the client.

The same process applies to **prompts** and **resources**.

###### 3. Subscribing to Notifications

Other than using the server's core primitives (prompts, resources, and tools), the client can also **subscribe to notifications** from the server.

For example, if a server's tool list changes, it can send a notification to the client, so it can update its knowledge of the available capabilities.

![Course diagram](https://video.udacity-data.com/topher/2026/February/69881135_screenshot-2026-02-08-at-9.59.27am/screenshot-2026-02-08-at-9.59.27am.jpeg)

##### Phase 3: Shutdown

The final step of the MCP workflow is known as **shutdown**.

Typically, the **client is responsible for shutting down the connection** with the server. The way in which the client shuts down the connection depends on the transport mechanism used by the client and the server:

- **In the case of standard IO**: The client closes the input stream to the child process and waits for a graceful exit
- **In the case of streamable HTTP**: The HTTP connections are closed

**Note:** The server can also initiate shutdown by closing its output stream to the client and exiting.

Typically, you won't have to worry about proper shutdown unless you're writing your own custom clients.

![Course diagram](https://video.udacity-data.com/topher/2026/February/6988115d_screenshot-2026-02-08-at-9.59.58am/screenshot-2026-02-08-at-9.59.58am.jpeg)

#### Summary

The MCP lifecycle consists of three phases:
1. **Initialization** - Version checking and capability negotiation
2. **Operation** - Tool discovery, execution, and notifications
3. **Shutdown** - Graceful connection termination

> ✅ **Checkpoint Q5** · *Select one* · answer in the [Answer Key](#answer-key)
>
> What is the primary goal of the Initialization phase in the MCP workflow?
>
> - **A.** To execute tools and resources provided by the server.
> - **B.** To subscribe to notifications from the server.
> - **C.** To end the communication session with the server.
> - **D.** To determine compatibility and negotiate capabilities.

## 3.5 Quiz: MCP Architecture and Roles

> ✅ **Checkpoint Q6** · *Select all that apply* · answer in the [Answer Key](#answer-key)
>
> Which of the following statements are true regarding the transport mechanisms discussed in Model Context Protocol?
>
> - **A.** Streamable HTTP can send responses as either HTTP responses or server-sent events.
> - **B.** Standard IO is used when both client and server are running on the same machine.
> - **C.** Streamable HTTP is the preferred mechanism when client and server are on different machines.
> - **D.** Standard IO uses a network connection for communication.
> - **E.** Streamable HTTP only communicates through a single HTTP GET request.

> ✅ **Checkpoint Q7** · *Select all that apply* · answer in the [Answer Key](#answer-key)
>
> Which statements accurately describe aspects of the MCP workflow?
>
> - **A.** The second phase of the MCP workflow is known as the *Operation Phase*.
> - **B.** Typically, the client is responsible for initiating *shutdown*.
> - **C.** During the Initialization phase, the client and server check for compatible *protocol versions*.
> - **D.** The MCP workflow only consists of an *Initialization* and *Operation Phase*.

> ✅ **Checkpoint Q8** · *Select one* · answer in the [Answer Key](#answer-key)
>
> In the Model Context Protocol, which component is primarily responsible for exposing its capabilities, such as tools, resources, and prompts?
>
> - **A.** The client is responsible for executing tool functionalities.
> - **B.** The host coordinates LLM integration and manages permission.
> - **C.** The server is primarily responsible for exposing its capabilities, such as tools, resources, and prompts.
> - **D.** The client is responsible for maintaining security boundaries.

> ✅ **Checkpoint Q9** · *Select all that apply* · answer in the [Answer Key](#answer-key)
>
> In the Model Context Protocol, which responsibilities are primarily held by an MCP server?
>
> - **A.** Facilitating stateful sessions with the client.
> - **B.** Exposing capabilities to the client, like tools and resources.
> - **C.** Initiating communication with the client.
> - **D.** Maintaining security boundaries between servers.

---

## Exercise & Reflection Review

This lesson has no exercises or reflection prompts. Its checkpoints are in the Answer Key below.

---

## Answer Key

All answers are **Official**, taken from the course quiz data (`is_correct` flags).

| Q | Screen | Type | Answer | Question |
|---|---|---|---|---|
| Q1 | 3.1 | Single | **B** | Which MCP component is responsible for 'Maintaining security boundaries' and 'Routing protocol messages bi-directionally'? |
| Q2 | 3.3 | Single | **A** | What is the main difference between the Standard IO mechanism and Streamable HTTP in the context of client-server communication? |
| Q3 | 3.3 | Single | **C** | In the `stdio` mechanism, the Client launches the Server as a _____________ and communicates with it by writing to its `stdin` and reading from its `stdout`. |
| Q4 | 3.3 | Single | **A** | The `Streamable HTTP` transport uses Server-Sent Events and a single endpoint path to manage communication. |
| Q5 | 3.4 | Single | **D** | What is the primary goal of the Initialization phase in the MCP workflow? |
| Q6 | 3.5 | Multi-select | **A, B, C** | Which of the following statements are true regarding the transport mechanisms discussed in Model Context Protocol? |
| Q7 | 3.5 | Multi-select | **A, B, C** | Which statements accurately describe aspects of the MCP workflow? |
| Q8 | 3.5 | Single | **C** | In the Model Context Protocol, which component is primarily responsible for exposing its capabilities, such as tools, resources, and prompts? |
| Q9 | 3.5 | Multi-select | **A, B** | In the Model Context Protocol, which responsibilities are primarily held by an MCP server? |

### Course feedback for every option

*In the quiz data, each option's feedback is shown when the learner gets that option wrong (picks a wrong one, or misses a correct one).*

**Q1.** Which MCP component is responsible for 'Maintaining security boundaries' and 'Routing protocol messages bi-directionally'?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | (a) The Host | ✘ | Take another look at the content. This component plays a crucial role in security and communication. |
| B | (b) The Client | ✔ | Review the responsibilities of each MCP component; the correct choice is integral to maintaining security. |
| C | (c) The Server | ✘ | While this component is significant, it doesn't handle security boundaries or routing protocol messages. |

**Q2.** What is the main difference between the Standard IO mechanism and Streamable HTTP in the context of client-server communication?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | Standard IO is effective for communication between clients and servers on the same machine, while Streamable HTTP is for communication between different machines. | ✔ | You've missed the correct answer. Consider the transport methods and their use cases again. |
| B | Standard IO is used for both local and remote communication. | ✘ | Take another look at the mechanisms described. This doesn't match the function of both transport methods. |
| C | Streamable HTTP requires complex network configurations for communication. | ✘ | This aspect isn't a direct feature of Streamable HTTP as described. |
| D | Streamable HTTP is a simple mechanism that runs entirely locally. | ✘ | This statement reflects the characteristics of just one of the mechanisms. |

**Q3.** In the `stdio` mechanism, the Client launches the Server as a _____________ and communicates with it by writing to its `stdin` and reading from its `stdout`.

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | Thread | ✘ | A thread runs within the same process and does not have its own stdin or stdout. MCP requires a separate process boundary, which threads do not provide. |
| B | Container | ✘ | A container is an environment for running applications, not the execution model itself. While a server could run inside a container, MCP stdio specifically relies on a subprocess, not a container abstraction. |
| C | Subprocess | ✔ | In MCP’s stdio mechanism, the client starts the server as a subprocess. The client then communicates with it using standard input (stdin) and standard output (stdout), which is exactly how subprocess-based communication works. |
| D | Network Service | ✘ | Network services communicate over protocols like HTTP or TCP. The stdio mechanism does not use networking; it relies purely on standard input and output streams. |

**Q4.** The `Streamable HTTP` transport uses Server-Sent Events and a single endpoint path to manage communication.

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | True | ✔ | — |
| B | False | ✘ | It is not false because the transport does not rely on multiple endpoints or bidirectional protocols like WebSockets; communication is intentionally designed around one endpoint with SSE, so the statement cannot be incorrect. |

**Q5.** What is the primary goal of the Initialization phase in the MCP workflow?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | To execute tools and resources provided by the server. | ✘ | Consider what is prioritized during the initial phase of the MCP workflow. |
| B | To subscribe to notifications from the server. | ✘ | This is part of the operation phase, not the initialization. |
| C | To end the communication session with the server. | ✘ | Closing connections happens later in the workflow, during shutdown. |
| D | To determine compatibility and negotiate capabilities. | ✔ | The initialization phase focuses on establishing compatibility first. |

**Q6.** Which of the following statements are true regarding the transport mechanisms discussed in Model Context Protocol?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | Streamable HTTP can send responses as either HTTP responses or server-sent events. | ✔ | You've missed a correct answer. The flexibility of responses is key in this context. |
| B | Standard IO is used when both client and server are running on the same machine. | ✔ | You've missed a correct answer. This mechanism is a convenient method for local communication. |
| C | Streamable HTTP is the preferred mechanism when client and server are on different machines. | ✔ | You've missed a correct answer. This mechanism supports remote communication effectively. |
| D | Standard IO uses a network connection for communication. | ✘ | Take another look at the choices. This option does not accurately represent a connection type. |
| E | Streamable HTTP only communicates through a single HTTP GET request. | ✘ | This choice misses the mark. Consider the details of the transport mechanisms discussed. |

**Q7.** Which statements accurately describe aspects of the MCP workflow?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | The second phase of the MCP workflow is known as the *Operation Phase*. | ✔ | You've missed a correct answer. Understanding the processes in the MCP workflow is crucial. |
| B | Typically, the client is responsible for initiating *shutdown*. | ✔ | You've missed a correct answer. Let's think about how shutdown processes are described in MCP. |
| C | During the Initialization phase, the client and server check for compatible *protocol versions*. | ✔ | You've missed a correct answer. Reflecting on the roles in the MCP workflow can clarify details. |
| D | The MCP workflow only consists of an *Initialization* and *Operation Phase*. | ✘ | Take another look at the answer you selected. This terminology is key in understanding the shutdown process in MCP. |

**Q8.** In the Model Context Protocol, which component is primarily responsible for exposing its capabilities, such as tools, resources, and prompts?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | The client is responsible for executing tool functionalities. | ✘ | Double-check the responsibilities associated with each component of MCP. |
| B | The host coordinates LLM integration and manages permission. | ✘ | Examine the roles of each component; they have distinct responsibilities. |
| C | The server is primarily responsible for exposing its capabilities, such as tools, resources, and prompts. | ✔ | You've missed a correct answer. Think about the core functions of the server. |
| D | The client is responsible for maintaining security boundaries. | ✘ | Take another look at the responsibilities of the MCP components. What does each part specifically do? |

**Q9.** In the Model Context Protocol, which responsibilities are primarily held by an MCP server?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | Facilitating stateful sessions with the client. | ✔ | You've missed a correct answer. This capability is essential for effective communication in client-server interactions. |
| B | Exposing capabilities to the client, like tools and resources. | ✔ | You've missed a correct answer. Recognizing server capabilities is crucial for proper communication. |
| C | Initiating communication with the client. | ✘ | Take another look at the answer you selected. This does not fully capture the server's role in communication. |
| D | Maintaining security boundaries between servers. | ✘ | Take another look at the answer you selected. This function is not strictly part of the server's responsibilities in the MCP. |
