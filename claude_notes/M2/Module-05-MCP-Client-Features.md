# Module 05 · MCP Client Features

*MCP in Action (Course 2 of 4) · AI Engineering with Claude Nanodegree*

**At a glance:** 4 pages · 1 video (1 with transcript) · 0 exercises · 7 checkpoints · 0 reflections · answers: **Official** (from quiz data)

## Contents

| # | Screen | Est. time | Checkpoint |
|---|---|---|---|
| 5.1 | [Client Features - Roots, Sampling and Elicitation](#51-client-features---roots-sampling-and-elicitation) | ~5 min + video | ✅ |
| 5.2 | [Client Features: Sampling](#52-client-features-sampling) | ~2 min | ✅ |
| 5.3 | [Client Features: Elicitation](#53-client-features-elicitation) | ~2 min | ✅ |
| 5.4 | [Quiz: Client Features](#54-quiz-client-features) | ~1 min | ✅ |
| | [Exercise & Reflection Review](#exercise--reflection-review) | | |
| | [Answer Key](#answer-key) | | |

*Estimated times assume ~200 words/min. The export has no official screen times.*

---

## 5.1 Client Features - Roots, Sampling and Elicitation

Let's focus on MCP clients. We'll cover three important client features that enable safe and powerful MCP workflows.

> 🎬 **Video** — [watch on YouTube](https://www.youtube.com/watch?v=Q-elXtaarjA)

<details><summary>📜 Video transcript (auto-generated captions)</summary>

Let's switch our focus to clients. The first feature of clients will cover is called roots, not to be confused with the house band on late night with Jimmy Fallon. Since we saw that some servers operate on the user's file system to read files, move files, delete files, etc, it's important to provide guidance on how the server should interact with the file system. Most importantly, restrictions on what directories the server is allowed to operate in. Roots are therefore a mechanism for the client to provide this guidance and restriction for safe operations by the server. In our job search assistant, a user may have a directory of previous job applications the assistant can pull from. But the client will restrict other directories that don't pertain to the job search. The directory containing previous job applications will be provided as a root directory from the client to the server. The next feature of clients is the ability to call LLMs on behalf of the server. In the world of MCP, when a server decides it needs to submit a query to an LLM, it will submit a sampling request to the client. The request will include pertinent information for calling the LLM, such as the model preference, maximum tokens, and prompts. Since the client already has access to the LLM, it can fulfill this request, and after receiving approval from the user, send the response back to the server. This enables the server to indirectly access the LLM through the secure boundaries of the client. Here is an example of how sampling could work in the job search assistant. After the AI application finds relevant jobs, we want the job to be filtered down and ranked based on relevance or likelihood of success. The server can send a sampling request with all the job search results and the previous applications I submitted. The client will receive this request, and after user approval, send it to the LLM with a prompt like, here are five job descriptions and 20 past applications. First, read through each job application to understand what jobs companies and industries the user is interested in. Then read through the five job descriptions and rank them in order of relevance and applicability to the user's skills based on what you see in the other applications. The client will send this request to the LLM and first pass the response back to the user for review. If the user approves the response, the LLM message is then sent to the server, which uses the information to continue its processing. The user would eventually get the final result through the host. The last feature of MCP clients is called elicitation, and it's pretty self explanatory. Elicitation is the process of a server eliciting information from the user in order to proceed in the workflow. It's difficult for all the information to be elicited from the user up front and much more realistic for the server to require information along the way. When the server decides it needs input from the user, it will submit an elicitation request to the client. The client can display the request to the user on behalf of the server, and the user can decide whether they want to accept and provide the information requested from the server, decline and not provide the information or cancel the request altogether. The elicitation request can be either a simple text request or a more structured data request. There are obvious security risks with this exchange. What if the server submits an elicitation request to the client requesting sensitive information from the user? Based on the published specification of MCP, server should not do this, and clients can even add a protective layer to prevent it. In our job search assistant example, the server may not have the user specific job preferences that it needs to rank the job openings? For example, the server may send an elicitation request to the client to ask the user to submit their preferences for working remotely or in person. Additionally, if the job search assistant was also responsible for submitting applications on behalf of the user, the server may send another elicitation request for the user to confirm all the application information is correct before submitting the application.

</details>

##### 1. Roots

The first feature of clients we'll cover is called **roots** (not to be confused with the house band on late night with Jimmy Fallon!).

Since we saw that some servers operate on the user's file system to read files, move files, delete files, etc., it's important to provide guidance on how the server should interact with the file system. Most importantly, **restrictions on what directories** the server is allowed to operate in.

**Roots are therefore a mechanism for the client to provide this guidance and restriction for safe operations by the server.**

##### Example: Job Search Assistant

In our job search assistant, a user may have a directory of previous job applications the assistant can pull from. But the client will restrict other directories that don't pertain to the job search.

The directory containing previous job applications will be provided as a **root directory** from the client to the server.

![Course diagram](https://video.udacity-data.com/topher/2026/February/698816a6_screenshot-2026-02-08-at-10.22.29am/screenshot-2026-02-08-at-10.22.29am.jpeg)

> ✅ **Checkpoint Q1** · *Select one* · answer in the [Answer Key](#answer-key)
>
> What is the primary function of roots in the context of MCP clients?
>
> - **A.** Roots primarily facilitate data transfer between the client and server.
> - **B.** Roots are mainly used to enhance the speed of data processing in servers.
> - **C.** The primary function of roots is to provide guidance and restrictions for safe operations by the server.
> - **D.** The primary function of roots is to act as backup storage for client data.

## 5.2 Client Features: Sampling

![A flowchart illustrating the process of sampling and creating a message. It begins with the server initiating sampling and includes interactions between the server, client, user, and a large language model (LLM). Key steps include human-in-the-loop review for request approval, model interaction for forwarding requests and generating responses, and response review for final approval before completing the request.](https://video.udacity-data.com/topher/2025/November/691b423d_screenshot-2025-11-17-at-9.41.18am/screenshot-2025-11-17-at-9.41.18am.jpeg)

##### 2. Sampling

The next feature of clients is the ability to **call LLMs on behalf of the server**.

In the world of MCP, when a server decides it needs to submit a query to an LLM, it will submit a **sampling request** to the client. The request will include pertinent information for calling the LLM, such as:

* Model preference
* Maximum tokens
* Prompts

Since the client already has access to the LLM, it can fulfill this request, and after receiving approval from the user, send the response back to the server. This enables the server to **indirectly access the LLM** through the secure boundaries of the client.

##### Example: Ranking Job Search Results

Here is an example of how sampling could work in the job search assistant.

After the AI application finds relevant jobs, we want the jobs to be filtered down and ranked based on relevance or likelihood of success. The server can send a sampling request with:

* All the job search results
* The previous applications I submitted

The client will receive this request, and after user approval, send it to the LLM with a prompt like:

> "Here are five job descriptions and 20 past applications. First, read through each job application to understand what jobs, companies and industries the user is interested in. Then read through the five job descriptions and rank them in order of relevance and applicability to the user's skills based on what you see in the other applications."  
>

The client will send this request to the LLM and first pass the response back to the user for review. If the user approves the response, the LLM message is then sent to the server, which uses the information to continue its processing. The user would eventually get the final result through the host.

> ✅ **Checkpoint Q2** · *Select one* · answer in the [Answer Key](#answer-key)
>
> In the context of Sampling for LLMs, who is responsible for submitting the sampling request?
>
> - **A.** The LLM directly communicates with the server without client involvement.
> - **B.** The user directly sends the sampling request to the LLM.
> - **C.** The server submits a sampling request to the client to call the LLM.
> - **D.** The client initiates the sampling request to the LLM.

## 5.3 Client Features: Elicitation

![A flowchart illustrating the process of 'elicitation/create' in a system involving a User, Client, and Server. The chart highlights key interactions: the Server initiates the elicitation, the Client presents the elicitation UI for user interaction, and the User provides requested information. It concludes with the Client completing the request by returning the user response and the Server continuing processing with the new information.](https://video.udacity-data.com/topher/2025/November/691b4267_screenshot-2025-11-17-at-9.42.14am/screenshot-2025-11-17-at-9.42.14am.jpeg)

##### 3. Elicitation

The last feature of MCP clients is called **elicitation**, and it's pretty self-explanatory.

**Elicitation is the process of a server eliciting information from the user in order to proceed in the workflow.**

It's difficult for all the information to be elicited from the user up front, and much more realistic for the server to require information along the way.

##### How Elicitation Works

When the server decides it needs input from the user, it will submit an **elicitation request** — the JSON-RPC method `elicitation/create` — to the client. The client can display the request to the user on behalf of the server, and the user can decide whether they want to:

* **Accept** and provide the information requested from the server
* **Decline** and not provide the information
* **Cancel** the request altogether

The elicitation request can be either:

* A simple text request
* A more structured data request

##### Security Considerations

There are obvious security risks with this exchange. What if the server submits an elicitation request to the client requesting sensitive information from the user?

Based on the published specification of MCP, servers should not do this, and clients can even add a protective layer to prevent it.

##### Example: Job Preferences

In our job search assistant example, the server may not have the user-specific job preferences that it needs to rank the job openings.

For example, the server may send an elicitation request to the client to ask the user to submit their preferences for:

* Working remotely
* Working in person

Additionally, if the job search assistant was also responsible for submitting applications on behalf of the user, the server may send another elicitation request for the user to **confirm all the application information is correct** before submitting the application.

#### Summary

The three client features are:

1. **Roots** - Directory restrictions for safe file system operations
1. **Sampling** - Allowing servers to indirectly call LLMs through the client
1. **Elicitation** - Enabling servers to request information from users during workflow

> ✅ **Checkpoint Q3** · *Select all that apply* · answer in the [Answer Key](#answer-key)
>
> Which of the following statements are true regarding the elicitation feature of MCP clients?
>
> - **A.** Clear security measures can prevent the server from requesting sensitive information during elicitation.
> - **B.** Elicitation allows the server to securely ask for information incrementally throughout the workflow.
> - **C.** Elicitation can be used to gather nuanced job preferences from the user.
> - **D.** Elicitation requests are always bound to provide information immediately without user approval.

## 5.4 Quiz: Client Features

> ✅ **Checkpoint Q4** · *Select all that apply* · answer in the [Answer Key](#answer-key)
>
> Which of the following statements accurately describe features of MCP clients?
>
> - **A.** Roots serve as mechanisms to restrict server access to designated directories.
> - **B.** Elicitation allows the server to request additional information from the user when needed.
> - **C.** Clients can process sampling requests from servers to interact with LLMs securely.
> - **D.** Servers can send elicitation requests for any type of information without restrictions.

> ✅ **Checkpoint Q5** · *Select one* · answer in the [Answer Key](#answer-key)
>
> Which JSON-RPC method does the server use to initiate an Elicitation request?
>
> - **A.** elicit/get_response
> - **B.** elicit/create
> - **C.** elicit/start
> - **D.** elicit/request

> ✅ **Checkpoint Q6** · *Select one* · answer in the [Answer Key](#answer-key)
>
> What is the primary purpose of the elicitation process in MCP clients?
>
> - **A.** The server requests information from the user to proceed with the workflow.
> - **B.** The elicitation process is designed to obtain direct user input during execution.
> - **C.** The server has no need for direct user input throughout the process.
> - **D.** The server can only send requests to clients for error handling.

> ✅ **Checkpoint Q7** · *Select all that apply* · answer in the [Answer Key](#answer-key)
>
> Which of the following statements are true regarding the Sampling features of clients in an MCP context?
>
> - **A.** The client's workflow requires user approval to send LLM responses back to the server.
> - **B.** The client initiates sampling requests to the server for processing.
> - **C.** The client can operate independently without user involvement.
> - **D.** The client can fulfill sampling requests from the server.

---

## Exercise & Reflection Review

This lesson has no exercises or reflection prompts. Its checkpoints are in the Answer Key below.

---

## Answer Key

All answers are **Official**, taken from the course quiz data (`is_correct` flags).

| Q | Screen | Type | Answer | Question |
|---|---|---|---|---|
| Q1 | 5.1 | Single | **C** | What is the primary function of roots in the context of MCP clients? |
| Q2 | 5.2 | Single | **C** | In the context of Sampling for LLMs, who is responsible for submitting the sampling request? |
| Q3 | 5.3 | Multi-select | **A, B, C** | Which of the following statements are true regarding the elicitation feature of MCP clients? |
| Q4 | 5.4 | Multi-select | **A, B, C** | Which of the following statements accurately describe features of MCP clients? |
| Q5 | 5.4 | Single | **B** | Which JSON-RPC method does the server use to initiate an Elicitation request? |
| Q6 | 5.4 | Single | **B** | What is the primary purpose of the elicitation process in MCP clients? |
| Q7 | 5.4 | Multi-select | **A, D** | Which of the following statements are true regarding the Sampling features of clients in an MCP context? |

### Course feedback for every option

*In the quiz data, each option's feedback is shown when the learner gets that option wrong (picks a wrong one, or misses a correct one).*

**Q1.** What is the primary function of roots in the context of MCP clients?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | Roots primarily facilitate data transfer between the client and server. | ✘ | This choice does not address the role of roots in guiding server operations. |
| B | Roots are mainly used to enhance the speed of data processing in servers. | ✘ | Think about the safe operations and the role of restrictions in client-server interactions. |
| C | The primary function of roots is to provide guidance and restrictions for safe operations by the server. | ✔ | You need to consider what guidance roots provide to improve server safety. |
| D | The primary function of roots is to act as backup storage for client data. | ✘ | Take a closer look at how roots function for client-server interactions. |

**Q2.** In the context of Sampling for LLMs, who is responsible for submitting the sampling request?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | The LLM directly communicates with the server without client involvement. | ✘ | Look closely at the interaction outlined between the server and client. |
| B | The user directly sends the sampling request to the LLM. | ✘ | Consider the responsibilities and roles discussed in the content. |
| C | The server submits a sampling request to the client to call the LLM. | ✔ | Review the process described regarding the roles of server and client. |
| D | The client initiates the sampling request to the LLM. | ✘ | Think about who initiates the request in the context provided. |

**Q3.** Which of the following statements are true regarding the elicitation feature of MCP clients?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | Clear security measures can prevent the server from requesting sensitive information during elicitation. | ✔ | You've missed a correct answer. Understanding the boundaries of information requests is essential for security. |
| B | Elicitation allows the server to securely ask for information incrementally throughout the workflow. | ✔ | You've missed a correct answer. It forms a crucial part of securely handling information during workflows. |
| C | Elicitation can be used to gather nuanced job preferences from the user. | ✔ | You've missed a correct answer. If prepared carefully, elicitation can collect nuanced information. |
| D | Elicitation requests are always bound to provide information immediately without user approval. | ✘ | Take another look at the answer you selected. This statement does not accurately describe elicitations. |

**Q4.** Which of the following statements accurately describe features of MCP clients?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | Roots serve as mechanisms to restrict server access to designated directories. | ✔ | You've missed a correct answer. Roots provide guidance on server operations within specified directories. |
| B | Elicitation allows the server to request additional information from the user when needed. | ✔ | You've missed a correct answer. Elicitation requests help the server gather necessary user information. |
| C | Clients can process sampling requests from servers to interact with LLMs securely. | ✔ | You've missed a correct answer. The sampling request enables workflows by involving clients in LLM interactions. |
| D | Servers can send elicitation requests for any type of information without restrictions. | ✘ | Take another look at the answer you selected. Server requests for sensitive information must be carefully managed. |

**Q5.** Which JSON-RPC method does the server use to initiate an Elicitation request?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | elicit/get_response | ✘ | This option suggests a follow-up action. Consider what the server actually does to start the elicitation. |
| B | elicit/create | ✔ | Consider what action the server performs to create an elicitation request for the client. |
| C | elicit/start | ✘ | Take another look at the elicitation request method used by the server. It initiates the process for information gathering. |
| D | elicit/request | ✘ | Think about whether this method follows the correct terminology for requesting information. |

**Q6.** What is the primary purpose of the elicitation process in MCP clients?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | The server requests information from the user to proceed with the workflow. | ✘ | Consider the role of the server in elicitation. What does it request? |
| B | The elicitation process is designed to obtain direct user input during execution. | ✔ | Recall how user interaction is defined in elicitation. |
| C | The server has no need for direct user input throughout the process. | ✘ | Consider whether the server's requirements relate explicitly to user responses. |
| D | The server can only send requests to clients for error handling. | ✘ | Think about the error handling side of elicitation in relation to user communication. |

**Q7.** Which of the following statements are true regarding the Sampling features of clients in an MCP context?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | The client's workflow requires user approval to send LLM responses back to the server. | ✔ | You've missed a correct answer. User interaction is crucial for the success of the sampling feature. |
| B | The client initiates sampling requests to the server for processing. | ✘ | Take another look at the workflow process described. The server initiates interactions. |
| C | The client can operate independently without user involvement. | ✘ | This is not a reliable contributor to the features of Sampling and Elicitation. |
| D | The client can fulfill sampling requests from the server. | ✔ | You've missed a correct answer. The client plays an essential role in fulfilling requests between the server and the LLM. |
