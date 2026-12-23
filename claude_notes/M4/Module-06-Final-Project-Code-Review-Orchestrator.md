# Module 06 · Final Project — Enterprise Multi-Agent Code Review Orchestrator (TypeScript)

**At a glance:** 6 pages (4 project pages + rubric + submit page) · 0 videos · 6 build phases · 0 checkpoints · **due November 3, 2026** · answer status: n/a (research questions answered as Derived)

> Source: Udacity *AI Engineering with Claude* — section 4 of 4, *Bounded Autonomy and Guardrails with Claude and Claude Code*. Lesson text is reproduced from the course export for personal study; review sections and derived answers are study-kit additions, not Udacity or Anthropic content. UI chrome, workspace launchers, and photos removed.

## Contents

- [1. Project Overview](#1-project-overview)
- [2. Environment Setup](#2-environment-setup)
- [3. Instructions: Core Deliverables](#3-instructions-core-deliverables)
- [4. Instructions: Production Ready & Final Deliverables](#4-instructions-production-ready--final-deliverables)
- [5. Rubric](#5-rubric)
- [6. Submit Project](#6-submit-project)
- [Exercise & Reflection Review](#exercise--reflection-review)
- [Answer Key](#answer-key)

---

## 1. Project Overview

### Introduction

Welcome to one of the most practical AI engineering projects you'll build: a **production-ready, multi-agent code review system** powered by the **Claude Agent SDK**.

**The Scenario:** You've just joined DevFlow, a fast-growing startup that's scaling rapidly. Your engineering team is drowning in pull request reviews. Senior developers spend 30% of their time reviewing code, creating a bottleneck that slows down the entire development pipeline. Your tech lead has tasked you with building an AI-powered solution that can provide comprehensive, automated code reviews—freeing up senior engineers to focus on architecture and mentorship.

**Your Goal:** Build a multi-agent system where specialized AI agents work together to analyze pull requests from multiple angles—code quality, test coverage, and refactoring opportunities—then synthesize their findings into a polished, actionable report.

### The Challenge

Manual code reviews are:

- **Time-consuming**: A thorough review of a 500-line PR can take 30-60 minutes
- **Inconsistent**: Different reviewers catch different issues
- **Limited in scope**: Humans often focus on logic, missing security or performance issues

Your task is to build a system that:

1. Fetches pull request data from GitHub using MCP (Model Context Protocol)
2. Dispatches three specialized subagents to analyze code
3. Aggregates their insights into a unified, validated report
4. Outputs professional HTML/Markdown/JSON reports

### Your Product

The final system architecture:

```javascript
┌─────────────────────────────────────────────────────────────────┐
│                    MAIN ORCHESTRATOR                            │
│         (Coordinates analysis, aggregates results)              │
└───────────────────────────┬─────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│ Code Quality  │   │ Test Coverage │   │  Refactoring  │
│   Analyzer    │   │   Analyzer    │   │   Suggester   │
│               │   │               │   │               │
│ • Security    │   │ • Coverage    │   │ • Patterns    │
│ • Performance │   │ • Test gaps   │   │ • Modernize   │
│ • Best practs │   │ • Assertions  │   │ • Clean code  │
└───────────────┘   └───────────────┘   └───────────────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            ▼
              ┌─────────────────────────┐
              │   ReviewReport (JSON)   │
              │   ─────────────────     │
              │   • File-by-file        │
              │   • Aggregated scores   │
              │   • Recommendations     │
              └─────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
   [report.md]        [report.html]       [report.json]
```

**Key Technologies:**

- **Claude Agent SDK**: Orchestrates agents and handles tool execution
- **MCP (Model Context Protocol)**: Integrates GitHub API and ESLint via standardized protocol
- **Zod**: Runtime validation of structured outputs
- **TypeScript**: Type-safe development
- **Claude Skills**: Reusable domain expertise for specialized code analysis

### Deliverables

Your submission must include all of the following:

#### 1. MCP Configuration (`src/config/mcp.config.ts`)

Configure two MCP servers for external tool integration:

- **GitHub MCP server** - Enables fetching PR data and repository information
- **ESLint MCP server** - Provides code linting and style analysis capabilities

#### 2. Three Specialized Subagents (`src/agents/`)

**Code Quality Analyzer** (`code-quality-analyzer.ts`)

- Analyzes code for security vulnerabilities, performance issues, and maintainability concerns
- Configured with appropriate tools for reading and analyzing code files
- Integrates Claude Skills for specialized code analysis (e.g., javascript-best-practices, security-analysis)

**Test Coverage Analyzer** (`test-coverage-analyzer.ts`)

- Identifies functions/methods without test coverage
- Suggests specific test cases with meaningful assertions
- Estimates coverage percentage and prioritizes critical untested paths

**Refactoring Suggester** (`refactoring-suggester.ts`)

- Identifies opportunities to apply design patterns and modern language features
- Suggests extract method/class candidates
- Identifies dead code or redundant logic

Each agent must:

- Be defined using the `AgentDefinition` type with clear descriptions
- Set `model: 'inherit'` to use the orchestrator's model
- Include only the tools necessary for its specific role
- Include the `Skill` tool to invoke Claude skills

#### 3. Prompt Engineering (`src/prompts/`)

Create targeted prompts for:

- **Orchestrator prompt** (`orchestrator.prompt.ts`) - Instructs the main agent to fetch PR data and coordinate subagent execution
- **Code Quality prompt** (`code-quality-analyzer.prompt.ts`) - Specifies security, performance, and best practice evaluation criteria
- **Test Coverage prompt** (`test-coverage-analyzer.prompt.ts`) - Defines test completeness assessment approach
- **Refactoring prompt** (`refactoring-suggester.prompt.ts`) - Outlines architectural improvement identification

Each prompt must:

- Explicitly instruct the agent on its specific focus area
- Reference the expected output structure (Zod schema requirements)
- Provide clear guidance on when and how to leverage Claude Skills

#### 4. Main Orchestrator (`src/orchestrator.ts`)

Implement the orchestration logic using Claude Agent SDK's `query` method:

- Configure with MCP servers (GitHub and ESLint)
- Include the `Task` tool for spawning subagents
- Register all three subagents in the configuration
- Use `outputFormat` with `zod-to-json-schema` for structured outputs
- Aggregate subagent findings into the `ReviewReport` schema
- Handle potential agent failures gracefully

#### 5. CLI Application (`src/main.ts`)

Complete the entry point with:

- Command-line argument parsing and validation (owner, repo, PR number)
- Environment variable validation (API credentials, model configuration)
- Orchestrator instantiation and `reviewPullRequest` invocation
- Report generation using `ReportGenerator` in three formats (JSON, Markdown, HTML)
- Error handling with meaningful user messages

#### 6. Error Handler (`src/utils/error-handler.ts`)

Complete the error handling utility:

- **Retry logic with exponential backoff** - Implement `withRetry` function that retries failed operations with increasing delays and jitter
- **Timeout wrapper** - Implement `withTimeout` function using Promise.race to limit operation duration
- Custom ReviewError class and ErrorCodes enum are provided

#### 7. Rate Limiter (`src/utils/rate-limiter.ts`)

Complete the rate limiting utility:

- **Token bucket algorithm with sliding window** - Track requests and tokens used in the last 60 seconds
- **Core methods** - Implement `acquire`, `canProceed`, `waitForSlot`, `waitForRateLimit`, and `pruneOldRecords`
- **Concurrent request management** - Respect maxConcurrent limit to prevent overwhelming the API
- Interfaces, configuration, and helper methods are provided

#### 8. Comprehensive Testing (`tests/`)

Implement and pass all tests:

- Schema validation tests (Zod schemas accept valid data, reject invalid data)
- Edge case handling (empty arrays, boundary values)
- JSON schema export validation for SDK structured outputs
- Integration test demonstrating successful PR analysis

#### 9. Final Deliverables: PR Analysis Reports (`reports/`)

**REQUIRED FOR SUBMISSION:** Generate comprehensive analysis reports for three specific pull requests from the `udacity/cd14715-simple-todo-app` repository:

- **PR #1:** "add clean code fixture" (merged)
- **PR #2:** "Add search functionality for todos" (open)
- **PR #3:** "Add premium subscription features" (open)

For each PR, your system must generate all three report formats:

- JSON report (`.json`) - Structured data matching ReviewReport schema
- Markdown report (`.md`) - Human-readable formatted report
- HTML report (`.html`) - Web-viewable styled report

**Total required files:** 9 reports (3 PRs × 3 formats)

**Quality requirements:**

- All reports must contain populated data from agent analysis (not empty or undefined)
- Code quality issues must include specific file paths, line numbers, and severity levels
- Test coverage analysis must include specific suggestions for missing tests
- Refactoring suggestions must be actionable with code examples
- Overall scores must be calculated based on aggregated findings
- Reports must be well-formatted and render correctly

### Success Criteria

Your implementation is complete when:

**Core Functionality:**

- [ ] TypeScript compiles without errors: `npm run build`
- [ ] All tests pass: `npm test`
- [ ] You can review a real GitHub PR: `npm run dev -- owner repo pr-number`
- [ ] At least one subagent demonstrates Claude Skills integration
- [ ] Orchestrator successfully spawns all three subagents using the Task tool
- [ ] Final output matches the `ReviewReport` Zod schema structure
- [ ] No hardcoded API keys or secrets in source code

**Production Quality:**

- [ ] Error handler implements retry logic with exponential backoff and jitter
- [ ] Error handler implements timeout wrapper using Promise.race
- [ ] Rate limiter correctly tracks requests in a sliding 60-second window
- [ ] CLI validates all inputs and provides helpful error messages

**Final Deliverables (Required for Submission):**

- [ ] All 9 PR analysis reports are present in the `reports/` directory:
- 3 reports for PR #1 (udacity/cd14715-simple-todo-app) - JSON, MD, HTML
- 3 reports for PR #2 (udacity/cd14715-simple-todo-app) - JSON, MD, HTML
- 3 reports for PR #3 (udacity/cd14715-simple-todo-app) - JSON, MD, HTML
- [ ] All reports contain populated data from agent analysis (not empty or undefined)
- [ ] JSON files are valid JSON with no syntax errors
- [ ] Markdown files are well-formatted and readable
- [ ] HTML files render correctly in a web browser

---

## 2. Environment Setup

Clone the project starter repository: 

<https://github.com/udacity/cd14715-claude-code-classroom/tree/main/project>

### Vocareum Workspace (Recommended)

Your Vocareum workspace comes pre-configured with Anthropic API credentials. **No additional setup is required** - you can start coding immediately.

*(Workspace launch steps removed.)*

#### Step 2: Install Dependencies

Navigate to the repository root and install all dependencies:

```bash
cd /voc/work
npm install
```

This uses npm workspaces to install dependencies for all lessons and the project, including:

* `@anthropic-ai/claude-agent-sdk` - Multi-agent orchestration
* `@modelcontextprotocol/sdk` - External tool integration
* `dotenv` - Environment variable management
* `winston` - Structured logging
* `zod` - Schema validation

#### Step 3: Navigate to Project Directory

```bash
cd /voc/work/project/starter
```

#### Step 4: Verify Environment

The following environment variables are **already configured** in your workspace:

| Variable | Description |
|---|---|
| `ANTHROPIC_API_KEY` | API key for Claude access |
| `ANTHROPIC_BASE_URL` | API endpoint (Udacity-provided) |

You can verify these are set:

```bash
echo $ANTHROPIC_API_KEY | head -c 10  # Should show first 10 chars
echo $ANTHROPIC_BASE_URL              # Should show the base URL
```

#### Step 5: Configure Project-Specific Variables

Create your `.env` file for project-specific settings:

```bash
cp .env.example .env
```

Edit `.env` and configure only these variables:

```bash
# Model Configuration (REQUIRED)
ANTHROPIC_MODEL=claude-sonnet-4-5-20250929

# Project root (REQUIRED)
PROJECT_ROOT=/voc/work/project/starter

# GitHub Token (RECOMMENDED for higher rate limits)
# GITHUB_TOKEN=ghp_your-token-here

# Logging level (optional)
LOG_LEVEL=info
```

**Note:** Do NOT add `ANTHROPIC_API_KEY` or `ANTHROPIC_BASE_URL` to your `.env` file - these are already in your workspace environment.

#### GitHub Token (Recommended)

A GitHub Personal Access Token improves reliability:

* **Higher rate limits** - More API requests allowed
* **Private repository access** - Analyze PRs in private repos

To create one:

1. Go to https://github.com/settings/tokens
1. Generate a new token with scopes: `repo`, `read:org`
1. Add to your `.env`: `GITHUB_TOKEN=ghp_your-token-here`

**Without a token:** The system works for public repositories, but you may hit rate limits during extended use.

---

### Local Development Setup

If you prefer to work on your local machine, you have two options:

#### Option A: Use Vocareum-Provided Credentials Locally

You can extract the credentials from your Vocareum workspace and use them locally.

##### Step 1: Get Credentials from Vocareum

In your Vocareum terminal, run:

```bash
echo "ANTHROPIC_API_KEY=$ANTHROPIC_API_KEY"
echo "ANTHROPIC_BASE_URL=$ANTHROPIC_BASE_URL"
```

Copy these values - you'll need them in Step 4.

##### Step 2: Clone the Repository

```bash
git clone https://github.com/udacity/cd14715-claude-code-classroom.git
cd cd14715-claude-code-classroom/project/starter
```

##### Step 3: Install Dependencies

```bash
npm install
```

##### Step 4: Configure Environment

```bash
cp .env.example .env
```

Edit `.env` with the credentials from Vocareum:

```bash
# Credentials from Vocareum workspace
ANTHROPIC_API_KEY=<paste-from-vocareum>
ANTHROPIC_BASE_URL=<paste-from-vocareum>

# Model Configuration (REQUIRED)
ANTHROPIC_MODEL=claude-sonnet-4-5-20250929

# Project root (REQUIRED - update to your local path)
PROJECT_ROOT=/absolute/path/to/project/starter

# GitHub Token (RECOMMENDED)
# GITHUB_TOKEN=ghp_your-token-here

# Logging level (optional)
LOG_LEVEL=info
```

#### Option B: Use Your Own Anthropic API Key

If you have your own Anthropic account, you can use your personal API key.

##### Step 1: Get Your API Key

1. Go to https://console.anthropic.com
1. Create an account or sign in
1. Navigate to API Keys and create a new key

##### Step 2: Clone and Install

```bash
git clone https://github.com/udacity/cd14715-claude-code-classroom.git
cd cd14715-claude-code-classroom/project/starter
npm install
```

##### Step 3: Configure Environment

```bash
cp .env.example .env
```

Edit `.env` with your personal key:

```bash
# Your personal Anthropic API key
ANTHROPIC_API_KEY=sk-ant-your-key-here

# Do NOT set ANTHROPIC_BASE_URL when using your own key
# (uses default Anthropic API endpoint)

# Model Configuration (REQUIRED)
ANTHROPIC_MODEL=claude-sonnet-4-5-20250929

# Project root (REQUIRED - update to your local path)
PROJECT_ROOT=/absolute/path/to/project/starter

# GitHub Token (RECOMMENDED)
# GITHUB_TOKEN=ghp_your-token-here

# Logging level (optional)
LOG_LEVEL=info
```

**Important:** When using your own API key, do NOT set `ANTHROPIC_BASE_URL`. The SDK will use the default Anthropic API endpoint.

---

### Using Personal API Key in Vocareum Workspace

If you want to use your own Anthropic API key within the Vocareum workspace (instead of the provided credentials), you need to override the pre-configured environment variables.

Add these lines to your `.env` file:

```bash
# Override workspace credentials with your personal key
ANTHROPIC_API_KEY=sk-ant-your-key-here

# IMPORTANT: Set to empty string to use default Anthropic endpoint
ANTHROPIC_BASE_URL=
```

**Note:** Setting `ANTHROPIC_BASE_URL=` (empty) overrides the workspace's base URL and uses the default Anthropic API endpoint.

---

### Troubleshooting

#### "ANTHROPIC_MODEL environment variable is required"

**Solution:** Add the model name to your `.env`:

```bash
ANTHROPIC_MODEL=claude-sonnet-4-5-20250929
```

#### "Cannot find module" errors

**Solution:** Install dependencies from the repository root:

```bash
cd /voc/work
npm install
```

#### "Authentication failed" or API errors

**Solution:** Verify your credentials are set:

```bash
# In Vocareum workspace
echo $ANTHROPIC_API_KEY | head -c 10

# If using .env file
cat .env | grep ANTHROPIC
```

#### GitHub rate limit errors

**Solution:** Configure a `GITHUB_TOKEN` in your `.env` file:

```bash
GITHUB_TOKEN=ghp_your-token-here
```

#### "PROJECT_ROOT is required" error

**Solution:** Add the absolute path to your `.env`:

```bash
# Vocareum workspace
PROJECT_ROOT=/voc/work/project/starter

# Local setup (use your actual path)
PROJECT_ROOT=/Users/yourname/path/to/project/starter
```

---

### Environment Variables Reference

| Variable | Required | Description |
|---|---|---|
| `ANTHROPIC_API_KEY` | Yes* | API key for Claude access |
| `ANTHROPIC_BASE_URL` | No | Custom API endpoint (set in Vocareum workspace) |
| `ANTHROPIC_MODEL` | Yes | Model to use (e.g., `claude-sonnet-4-5-20250929`) |
| `PROJECT_ROOT` | Yes | Absolute path to project directory |
| `GITHUB_TOKEN` | Recommended | GitHub PAT for higher rate limits |
| `LOG_LEVEL` | No | Logging verbosity (`error`, `warn`, `info`, `debug`) |

*Already configured in Vocareum workspace environment

---

### Next Steps

With your environment configured, you're ready to begin implementation. Head to the **Instructions** pages to start building!

---

## 3. Instructions: Core Deliverables

This guide walks you through building the core of your multi-agent code review system. By the end of Part 1, you'll have a minimal working system that can analyze a GitHub pull request using three specialized subagents.

**What you'll build in Part 1:**
- MCP server configuration for GitHub and ESLint integration
- Three specialized subagents with targeted prompts
- Main orchestrator that coordinates subagents and aggregates results

**What comes next in Part 2:**
- Production utilities (error handling, rate limiting)
- Complete CLI application with validation
- Comprehensive testing
- Final deliverables (9 PR reports for submission)

---

### Project Structure

```
project/starter/
├── src/
│   ├── agents/              # YOU IMPLEMENT: Three subagent definitions
│   │   ├── code-quality-analyzer.ts
│   │   ├── test-coverage-analyzer.ts
│   │   ├── refactoring-suggester.ts
│   │   └── index.ts
│   ├── prompts/             # YOU IMPLEMENT: Prompts for orchestrator and subagents
│   │   ├── orchestrator.prompt.ts
│   │   ├── code-quality-analyzer.prompt.ts
│   │   ├── test-coverage-analyzer.prompt.ts
│   │   ├── refactoring-suggester.prompt.ts
│   │   └── index.ts
│   ├── config/              # YOU IMPLEMENT: MCP server configurations
│   │   └── mcp.config.ts
│   ├── utils/               # Part 2: Error handler and rate limiter
│   │   ├── error-handler.ts
│   │   ├── rate-limiter.ts
│   │   ├── logger.ts        # PROVIDED
│   │   ├── report-generator.ts  # PROVIDED
│   │   └── index.ts
│   ├── types/               # PROVIDED: Zod schemas for all data structures
│   │   └── index.ts
│   ├── orchestrator.ts      # YOU IMPLEMENT: Main coordination logic
│   └── main.ts              # Part 2: Entry point with validation
├── tests/                   # Part 2: Unit tests
│   └── schemas.test.ts
├── .claude/
│   └── skills/              # PROVIDED: Example skill
│       └── code-review-best-practices/
├── .env.example             # PROVIDED: Environment template
├── package.json             # PROVIDED: Dependencies and scripts
└── tsconfig.json            # PROVIDED: TypeScript configuration
```

**Legend:**
- **YOU IMPLEMENT (Part 1)** - Files covered in this guide
- **Part 2** - Files covered in the next guide
- **PROVIDED** - Files already implemented for you

---

### Phase 1: Foundation & Configuration

#### Deliverable: MCP Configuration

**File to complete:** `src/config/mcp.config.ts`

The MCP configuration file needs two server definitions to enable external tool integration.

##### Research Questions

Before implementing, answer these questions:

1. **GitHub MCP Server:**
   - What package provides the GitHub MCP server? (Hint: Check the MCP servers repository)
   - What environment variable does it expect for authentication?
   - How do you map your `GITHUB_TOKEN` from `.env` to the expected variable name?

2. **ESLint MCP Server:**
   - What package provides the ESLint MCP server?
   - Does it require authentication?

##### Implementation Guide

Study the TODO comments in `src/config/mcp.config.ts`. Each MCP server configuration needs:
- `type`: The transport type (what type of process communication?)
- `command`: How to run the server (which command lets you run npm packages without installing?)
- `args`: Arguments to pass to the command
- `env`: Environment variables the server needs

**Resources:**
- [MCP Servers Repository](https://github.com/modelcontextprotocol/servers)
- [GitHub MCP Documentation](https://github.com/modelcontextprotocol/servers/tree/main/src/github)

---

### Phase 2: Building the Subagents

#### Deliverable: Three Specialized Subagents

You need to create three agent definition files in `src/agents/`. Each agent will be defined using the `AgentDefinition` type from the Claude Agent SDK.

##### Understanding Agent Definitions

Before writing code, study the Claude Agent SDK documentation to understand:
- What properties does an `AgentDefinition` have?
- What does the `model: 'inherit'` setting mean?
- What's the purpose of the `description` field? (Hint: How does the orchestrator know when to use each agent?)
- What tools can agents use?

##### Task 2.1: Code Quality Analyzer

**File to create:** `src/agents/code-quality-analyzer.ts`

This agent analyzes code for security vulnerabilities, performance issues, and maintainability concerns.

**Questions to Answer:**
- What tools does this agent need to analyze code files? (Think about reading files, searching for patterns)
- How can this agent leverage Claude Skills for specialized analysis?
- What should the description say to help the orchestrator understand this agent's purpose?

**Key Requirement:** This agent must include the `Skill` tool and be configured to invoke skills like `javascript-best-practices` or `security-analysis`.

**Expected Output:** Look at `CodeQualityResultSchema` in `src/types/index.ts` to understand what this agent should return.

##### Task 2.2: Test Coverage Analyzer

**File to create:** `src/agents/test-coverage-analyzer.ts`

This agent evaluates test completeness and suggests specific test cases.

**Questions to Answer:**
- How can an AI estimate test coverage without running tests? (Think about comparing source files with test files)
- What makes a test suggestion actionable vs. generic?
- What tools does this agent need?

**Expected Output:** Study `TestCoverageResultSchema` in `src/types/index.ts`.

##### Task 2.3: Refactoring Suggester

**File to create:** `src/agents/refactoring-suggester.ts`

This agent identifies opportunities to improve code structure and modernize patterns.

**Questions to Answer:**
- What types of refactoring should this agent look for? (Modernization, design patterns, code clarity)
- How does this differ from code quality analysis?
- What tools are needed?

**Expected Output:** Study `RefactoringResultSchema` in `src/types/index.ts`.

##### Task 2.4: Export Your Agents

**File to create:** `src/agents/index.ts`

Export all three agents so they can be imported by the orchestrator. Use ES module syntax (`.js` extensions in import paths).

---

#### Deliverable: Prompt Engineering

Create targeted prompts in `src/prompts/` for each agent.

##### Prompt Engineering Principles

Effective prompts must:
1. **Be specific about the task** - What exactly should the agent analyze?
2. **Reference the output format** - How should findings be structured?
3. **Provide evaluation criteria** - What makes an issue "high severity"?
4. **Give examples** - Show what good vs. bad findings look like (optional but helpful)
5. **Explain tool usage** - When to invoke skills, what tools are available

##### Task 2.5-2.7: Write Agent Prompts

**Files to create:**
- `src/prompts/code-quality-analyzer.prompt.ts`
- `src/prompts/test-coverage-analyzer.prompt.ts`
- `src/prompts/refactoring-suggester.prompt.ts`

For each prompt, consider:
- What specific issues should this agent look for?
- What severity levels are appropriate? (high/medium/low)
- How should the agent leverage Claude Skills?
- What output format is expected? (Reference the Zod schemas)

**Tip:** Export each prompt as a string constant. Study the Zod schemas in `src/types/index.ts` to understand the exact structure agents should return.

##### Task 2.8: Export Your Prompts

**File to create:** `src/prompts/index.ts`

Export all prompts for easy importing.

---

### Phase 3: The Orchestrator Logic

#### Deliverable: Main Orchestrator Implementation

The orchestrator coordinates all subagents and aggregates their findings into a structured report.

##### Task 3.1: Orchestrator Prompt

**File to create:** `src/prompts/orchestrator.prompt.ts`

This is the most critical prompt. It must instruct the main agent to:

1. **Fetch PR data** using GitHub MCP tools
2. **Invoke all three subagents** for analysis
3. **Aggregate results** into the `ReviewReport` schema

**Key Concept - Explicit Invocation:**

To reliably trigger subagents, your prompt should use explicit language like:
- "Use the code-quality-analyzer agent to analyze src/file.ts"
- NOT "The code-quality-analyzer should analyze..."

**Questions to Answer:**
- Which MCP tool fetches pull request data? (Hint: Check GitHub MCP documentation)
- Should subagents run in parallel or sequentially? Why?
- How should the orchestrator handle if a subagent fails?
- What should the final output structure look like? (Study `ReviewReportSchema`)

##### Task 3.2: Implement the Orchestrator Class

**File to complete:** `src/orchestrator.ts`

You need to implement a class that uses the `query` function from the Claude Agent SDK.

**Key Implementation Questions:**

1. **Configuration:**
   - What should you pass to the `agents` option?
   - What tools should be in `allowedTools`? (Critical: Must include `Task` tool for spawning subagents)
   - Which model should you use? (Hint: Should it be hardcoded?)
   - What's a reasonable `maxTurns` value for multi-agent coordination?
   - What `permissionMode` is appropriate for automated CI/CD use?

2. **Structured Outputs:**
   - How do you convert a Zod schema to JSON Schema? (Hint: `zod-to-json-schema` package)
   - What options are needed for SDK compatibility? (Hint: Check SDK structured outputs documentation)
   - How do you configure `outputFormat` in the `query` function?

3. **Result Processing:**
   - The `query` function returns an async iterable - how do you iterate over it?
   - How do you extract the final `structured_output`?
   - How do you validate it matches your Zod schema? (Hint: `safeParse` vs `parse`)

**Resources:**
- [Claude Agent SDK Documentation](https://platform.claude.com/docs/en/agent-sdk)
- [SDK Subagents Guide](https://platform.claude.com/docs/en/agent-sdk/subagents)
- [SDK Structured Outputs](https://platform.claude.com/docs/en/agent-sdk/structured-outputs)

---

### Phase 1-3 Validation Checkpoint

Before moving to Part 2, verify your core implementation:

#### System Configuration
- [ ] `src/config/mcp.config.ts` exports configurations for GitHub and ESLint MCP servers
- [ ] No hardcoded API keys or secrets in source code

#### Subagent Implementation
- [ ] Three agent definition files exist with clear descriptions
- [ ] Each agent has appropriate tools assigned (least privilege principle)
- [ ] At least one subagent (code-quality-analyzer) includes the `Skill` tool
- [ ] Three prompt files exist with specific instructions for each agent

#### Orchestrator Logic
- [ ] `orchestrator.ts` includes `Task` tool in `allowedTools`
- [ ] All three subagents registered in `agents` array
- [ ] Uses `process.env.ANTHROPIC_MODEL` (not hardcoded)
- [ ] Structured output configured with JSON schema from Zod
- [ ] Result validation using Zod `safeParse`

#### Quick Test

Create a minimal test in `src/main.ts`:

```typescript
import { Orchestrator } from './orchestrator.js';

const orchestrator = new Orchestrator();
const result = await orchestrator.reviewPullRequest('octocat', 'Hello-World', 1);
console.log(JSON.stringify(result, null, 2));
```

Run with: `npm run dev -- octocat Hello-World 1`

**Expected behavior:**
- MCP servers connect successfully
- All three subagents are invoked
- Final output is a structured JSON object matching ReviewReportSchema

If this works, you're ready for Part 2!

---

### Troubleshooting

#### "Agent not found" errors

**Symptom:** Orchestrator can't find subagents

**Common Causes:**
- Agents not registered in the `agents` array in `orchestrator.ts`
- Incorrect export/import paths (missing `.js` extensions for ES modules)
- Agent names in prompt don't match agent definition names

#### Structured output doesn't match schema

**Symptom:** Zod validation fails on final report

**Common Causes:**
- Prompts don't clearly specify the expected output format
- JSON schema conversion missing `{ $refStrategy: 'root' }` option
- Schema has required fields that agents aren't populating

#### Subagents not being invoked

**Symptom:** Only orchestrator runs, subagents never spawn

**Common Causes:**
- `Task` tool not included in `allowedTools`
- Orchestrator prompt doesn't use explicit invocation language
- `maxTurns` too low for multi-agent coordination
- Agent descriptions unclear (orchestrator doesn't know when to use them)

#### MCP connection failures

**Symptom:** "Failed to connect to MCP server" errors

**Common Causes:**
- Incorrect package names in MCP configuration
- Missing environment variables (GITHUB_TOKEN)
- `npx` not available in PATH

#### Type errors during compilation

**Symptom:** TypeScript compilation fails with type errors

**Common Causes:**
- Missing return types on functions
- Incorrect imports (use `.js` extensions for ES modules)
- MCP config not properly typed (use `as const` for string literals)

---

### Hints for Part 1 (Use Sparingly!)

<details>
<summary>Hint 1: MCP Tool Names</summary>

MCP tools follow the pattern `mcp__<server>__<tool>`. For GitHub, the tool to read PR data is `mcp__github__pull_request_read`. Check the GitHub MCP server documentation for the full list of available tools.

</details>

<details>
<summary>Hint 2: Explicit Invocation Pattern</summary>

To reliably trigger subagents, your orchestrator prompt should use phrases like:
- "Use the code-quality-analyzer agent to analyze..."
- "Invoke the test-coverage-analyzer agent for..."

This is more reliable than indirect language like "The agent should..." or "Have the agent..."

</details>

<details>
<summary>Hint 3: JSON Schema Conversion</summary>

```typescript
import zodToJsonSchema from 'zod-to-json-schema';

const schema = zodToJsonSchema(YourZodSchema, {
  $refStrategy: 'root'
});
```

The `$refStrategy: 'root'` option is critical for SDK compatibility.

</details>

<details>
<summary>Hint 4: Async Iteration</summary>

The `query` function returns an async iterable:

```typescript
for await (const message of result) {
  if (message.type === 'result' && message.structured_output) {
    // This is your final output
  }
}
```

</details>

<details>
<summary>Hint 5: Invoking Skills</summary>

In your code-quality-analyzer prompt, instruct the agent to invoke skills based on file type:
- "For JavaScript files, invoke the 'javascript-best-practices' skill"
- "For TypeScript files, invoke the 'typescript-patterns' skill"

The agent needs clear instructions on when and how to use skills.

</details>

---

### Next Steps

Once your core implementation is working, proceed to **Part 2: Production Ready & Final Deliverables** where you'll add:
- Robust error handling with exponential backoff retry logic
- Rate limiting to prevent API throttling
- Complete CLI application with argument validation
- Comprehensive unit and integration tests
- Final deliverables: 9 PR reports for submission

Part 2 will transform your working prototype into a production-ready system!

---

## 4. Instructions: Production Ready & Final Deliverables

Welcome to Part 2! You now have a working multi-agent code review system. This guide will help you transform it into a production-ready application with robust error handling, rate limiting, comprehensive testing, and final deliverables for submission.

**Prerequisites:** Complete Part 1 (Core Implementation) first.

**What you'll build in Part 2:**
- Production utilities: Error handler with exponential backoff, rate limiter with sliding window
- Complete CLI application with validation and user-friendly error messages
- Comprehensive unit and integration tests
- **Final deliverables: 9 PR analysis reports for submission**

---

### Phase 4: Production Utilities

Production systems require robust error handling and rate limiting to handle failures gracefully and prevent API throttling.

#### Deliverable: Error Handler

**File to complete:** `src/utils/error-handler.ts`

The error handler provides retry logic with exponential backoff and timeout wrappers.

##### Task 4.1: Implement Retry Logic

Complete the `withRetry` function that implements exponential backoff.

**Algorithm:**
1. Try to execute the function
2. If it succeeds, return the result
3. If it fails and retries remain:
   - Calculate backoff delay: `delayMs * 2^(attempt - 1)`
   - Add jitter (random 0-100ms) to prevent thundering herd
   - Wait for the calculated duration
   - Retry
4. If all retries exhausted, throw ReviewError with `RETRY_EXHAUSTED` code

**Questions to Answer:**
- How do you implement exponential backoff in JavaScript?
- Why is jitter important?
- How do you wrap setTimeout in a Promise for async/await?

##### Task 4.2: Implement Timeout Wrapper

Complete the `withTimeout` function using Promise.race.

**Algorithm:**
1. Race the provided function against a timeout promise
2. The timeout promise should reject after `timeoutMs` milliseconds
3. Whichever completes first wins

**Questions to Answer:**
- How does `Promise.race` work?
- How do you create a Promise that rejects after a delay?
- What error code should you use for timeouts?

**Resources:**
- [Promise.race Documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/race)
- Exponential backoff pattern (search for algorithm examples)

---

#### Deliverable: Rate Limiter

**File to complete:** `src/utils/rate-limiter.ts`

The rate limiter prevents API throttling using a token bucket algorithm with sliding window.

##### Understanding the Sliding Window

The sliding window tracks requests made in the last 60 seconds:
- At any moment, only count requests from the past 60 seconds
- As time passes, old requests "fall off" the window
- This provides smooth rate limiting vs. fixed time buckets

##### Task 4.3: Implement Core Methods

You need to implement five methods. Study the TODO comments in the file for detailed step-by-step hints.

**Methods to implement:**

1. **`pruneOldRecords()`** - Start here, it's the simplest
   - Filter `requestHistory` to keep only records from the last 60 seconds
   - Use `Array.filter()` and timestamp comparison

2. **`canProceed(estimatedTokens)`** - Check if request can proceed immediately
   - Call `pruneOldRecords()` first
   - Check three conditions: concurrent requests, requests per minute, tokens per minute
   - Return true only if all conditions are met

3. **`waitForSlot()`** - Wait for a concurrent request slot
   - Create a Promise and add its resolve function to `waitQueue`
   - The resolve will be called later by `release()`

4. **`waitForRateLimit(estimatedTokens)`** - Wait until rate limits allow the request
   - Loop while `canProceed()` returns false
   - Calculate wait time based on when the oldest request expires
   - Sleep and check again

5. **`acquire(estimatedTokens)`** - Main entry point
   - Wait for concurrent slot (use `waitForSlot()`)
   - Wait for rate limit (use `waitForRateLimit()`)
   - Increment `activeRequests`
   - Add record to `requestHistory`

**Questions to Answer:**
- Why use a sliding window instead of fixed time buckets?
- How does the waitQueue pattern work for managing concurrent requests?
- Why track both requests and tokens separately?

##### Task 4.4: Integration

Once complete, uncomment the exports in `src/utils/index.ts`.

Consider integrating the rate limiter with your orchestrator to prevent API throttling during testing.

---

### Phase 5: Complete CLI Application

Transform your working prototype into a production-ready CLI tool.

#### Deliverable: CLI with Validation

**File to complete:** `src/main.ts`

The starter file has detailed TODO comments. Your implementation must:

1. **Validate Command-Line Arguments:**
   - Are all three arguments (owner, repo, prNumber) provided?
   - Is prNumber a valid positive integer?
   - Exit with helpful error messages if validation fails

2. **Validate Authentication:**
   - Is either `ANTHROPIC_API_KEY` OR AWS credentials (`AWS_ACCESS_KEY_ID` + `AWS_SECRET_ACCESS_KEY`) configured?
   - If using AWS, is `AWS_REGION` set?
   - Log which authentication method is being used
   - Exit with clear instructions if neither method is configured

3. **Validate ANTHROPIC_MODEL:**
   - Is the model environment variable set?
   - Provide helpful error messages showing correct format for both Bedrock and Anthropic API

4. **Run the Review:**
   - Create an `Orchestrator` instance
   - Call `reviewPullRequest(owner, repo, prNumber)`
   - Handle errors gracefully (don't just let stack traces print)

5. **Generate Reports:**
   - Use `ReportGenerator` to create all three formats (Markdown, HTML, JSON)
   - Save to `reports/` directory with appropriate filenames
   - Log success messages showing where reports were saved

---

#### Deliverable: Comprehensive Testing

Implement and pass all tests to validate your implementation.

##### Task 5.1: Implement Unit Tests

**File to complete:** `tests/schemas.test.ts`

The test file skeleton is provided. You need to implement tests that:

1. **Test Valid Data:**
   - Create valid data objects that match each Zod schema
   - Verify `schema.parse(validData)` doesn't throw

2. **Test Invalid Data:**
   - Create invalid data (wrong types, missing fields, invalid enum values)
   - Verify `schema.parse(invalidData)` throws ZodError

3. **Test Edge Cases:**
   - Empty arrays
   - Boundary values (score of 0, score of 100)
   - Optional fields present vs. absent

4. **Test JSON Schema Export:**
   - Verify `zodToJsonSchema` produces valid JSON schema
   - Verify required properties are marked correctly

**Run Tests:**
```bash
npm test
```

**All tests must pass for successful submission.**

##### Task 5.2: Integration Test

Test your complete system with a real pull request:

```bash
npm run dev -- octocat Hello-World 1
```

**What to Verify:**
- [ ] MCP servers connect successfully (check logs)
- [ ] All three subagents are invoked (check logs for Task tool usage)
- [ ] Final report passes Zod validation
- [ ] Three report files are generated in `reports/` directory
- [ ] Reports contain populated data (not empty or undefined)
- [ ] No error messages or stack traces

---

### Phase 6: Generate Final Deliverables

**REQUIRED FOR SUBMISSION:** You must generate analysis reports for three specific pull requests from the test repository and submit all 9 report files with your code.

#### Test Repository: udacity/cd14715-simple-todo-app

This public repository ([github.com/udacity/cd14715-simple-todo-app](https://github.com/udacity/cd14715-simple-todo-app)) contains three pull requests with realistic code changes that your system will analyze. It is public, so no invitation or special access is needed:

- **PR #1:** "add clean code fixture" (merged)
- **PR #2:** "Add search functionality for todos" (open)
- **PR #3:** "Add premium subscription features" (open)

#### Task 6.1: Analyze All Three Pull Requests

Run your system against each PR and verify the reports are comprehensive:

```bash
# PR #1: Clean code fixture
npm run dev -- udacity cd14715-simple-todo-app 1

# PR #2: Search functionality
npm run dev -- udacity cd14715-simple-todo-app 2

# PR #3: Premium subscription features
npm run dev -- udacity cd14715-simple-todo-app 3
```

#### Task 6.2: Organize Report Files

After running all three analyses, you should have **9 report files total** (3 PRs × 3 formats each):

```
reports/
├── udacity_cd14715-simple-todo-app_1.json
├── udacity_cd14715-simple-todo-app_1.md
├── udacity_cd14715-simple-todo-app_1.html
├── udacity_cd14715-simple-todo-app_2.json
├── udacity_cd14715-simple-todo-app_2.md
├── udacity_cd14715-simple-todo-app_2.html
├── udacity_cd14715-simple-todo-app_3.json
├── udacity_cd14715-simple-todo-app_3.md
└── udacity_cd14715-simple-todo-app_3.html
```

#### Task 6.3: Verify Report Quality

For each set of reports, verify:

**Content Quality:**
- [ ] JSON report contains populated data (not `undefined` or empty placeholders)
- [ ] Code quality issues are identified with specific file paths and line numbers
- [ ] Test coverage analysis includes specific suggestions for missing tests
- [ ] Refactoring suggestions are actionable and include code examples
- [ ] Overall score is a number between 0-100
- [ ] Summary provides a coherent overview of the PR's quality

**Format Quality:**
- [ ] Markdown report is well-formatted and readable
- [ ] HTML report renders correctly in a browser
- [ ] JSON report is valid JSON (no syntax errors)

**Completeness:**
- [ ] All three report formats exist for each PR
- [ ] All 9 files are present in the `reports/` directory

#### Task 6.4: Include Reports in Submission

**CRITICAL:** When submitting your project, include the entire `reports/` directory with all 9 report files. Reviewers will check:
1. That all 9 required files are present
2. That reports contain meaningful analysis (not empty or undefined)
3. That your system successfully analyzed all three PRs

**Tip:** If your reports show significant variance from expected results, verify:
- You're using the correct model (check `ANTHROPIC_MODEL` in `.env`)
- Your prompts are providing clear instructions to subagents
- All three subagents are being invoked (check logs)
- The structured output matches the Zod schemas

---

### Complete Validation Checklist

Before submitting, verify all deliverables across both Part 1 and Part 2:

#### System Configuration
- [ ] `src/config/mcp.config.ts` exports configurations for GitHub and ESLint MCP servers
- [ ] No hardcoded API keys or secrets in source code
- [ ] Environment validation in `main.ts` detects missing credentials and provides helpful messages

#### Subagent Implementation
- [ ] Three agent definition files exist with clear descriptions
- [ ] Each agent has appropriate tools assigned (least privilege principle)
- [ ] At least one subagent (code-quality-analyzer) includes the `Skill` tool
- [ ] Three prompt files exist with specific instructions for each agent

#### Orchestrator Logic
- [ ] `orchestrator.ts` includes `Task` tool in `allowedTools`
- [ ] All three subagents registered in `agents` array
- [ ] Uses `process.env.ANTHROPIC_MODEL` (not hardcoded)
- [ ] Structured output configured with JSON schema from Zod
- [ ] Result validation using Zod `safeParse`

#### Production Utilities
- [ ] Error handler implements `withRetry` with exponential backoff and jitter
- [ ] Error handler implements `withTimeout` with Promise.race
- [ ] Rate limiter implements all core methods (acquire, canProceed, pruneOldRecords, waitForSlot, waitForRateLimit)
- [ ] Rate limiter correctly tracks requests in a sliding 60-second window
- [ ] Utilities are exported in `src/utils/index.ts`

#### CLI Application
- [ ] `main.ts` validates command-line arguments (owner, repo, prNumber)
- [ ] `main.ts` validates PR number is a positive integer
- [ ] Environment validation checks for authentication (Anthropic API or AWS)
- [ ] Error handling provides helpful messages (not stack traces)
- [ ] Report generation creates all three formats (JSON, MD, HTML)

#### Testing
- [ ] TypeScript compiles: `npm run build`
- [ ] All unit tests pass: `npm test`
- [ ] Integration test succeeds with `octocat/Hello-World` PR #1
- [ ] Generated reports contain meaningful, populated data

#### Final Deliverables (REQUIRED FOR SUBMISSION)
- [ ] All 9 report files present in `reports/` directory
- [ ] Reports for PR #1 (udacity/cd14715-simple-todo-app) - 3 files
- [ ] Reports for PR #2 (udacity/cd14715-simple-todo-app) - 3 files
- [ ] Reports for PR #3 (udacity/cd14715-simple-todo-app) - 3 files
- [ ] All reports contain populated data (not empty or undefined)
- [ ] JSON files are valid JSON
- [ ] Markdown files are well-formatted
- [ ] HTML files render correctly in a browser

---

### Troubleshooting

#### Rate limiter not preventing errors

**Symptom:** Still getting rate limit errors from API

**Common Causes:**
- Rate limiter not integrated with orchestrator
- `acquire()` not called before API requests
- `release()` not called after requests complete
- Limits set too high for your API tier

**Solution:** Integrate rate limiter by wrapping your orchestrator's query calls:

```typescript
await rateLimiter.acquire(estimatedTokens);
try {
  const result = await orchestrator.reviewPullRequest(...);
  return result;
} finally {
  rateLimiter.release();
}
```

#### Reports contain undefined values

**Symptom:** JSON reports show `undefined` or empty arrays for findings

**Common Causes:**
- Subagents not being invoked (Task tool missing from allowedTools)
- Prompts don't clearly specify output structure
- Structured output validation failing silently

**Solution:**
1. Check logs to verify all three subagents are invoked
2. Review prompts to ensure they reference the Zod schemas
3. Add more specific examples in prompts

#### Unit tests failing

**Symptom:** `npm test` reports failures

**Common Causes:**
- Invalid test data doesn't match what Zod expects
- Async tests not using `await` properly
- Test file syntax errors

**Solution:** Run with verbose output: `npm test -- --reporter=verbose`

#### CLI validation rejecting valid input

**Symptom:** Valid arguments cause validation errors

**Common Causes:**
- Off-by-one errors in `process.argv` indexing (remember: argv[0] is node, argv[1] is script)
- Integer parsing issues (using `Number()` instead of `parseInt()`)
- Environment variable checks using wrong logic (AND vs. OR)

**Solution:** Add debug logging to see what values are being checked

---

### Hints for Part 2 (Use Sparingly!)

<details>
<summary>Hint 6: Exponential Backoff</summary>

```typescript
const backoff = delayMs * Math.pow(2, attempt - 1);
const jitter = Math.random() * 100;
await new Promise(resolve => setTimeout(resolve, backoff + jitter));
```

</details>

<details>
<summary>Hint 7: Sliding Window Pruning</summary>

```typescript
const oneMinuteAgo = Date.now() - 60000;
this.requestHistory = this.requestHistory.filter(r => r.timestamp > oneMinuteAgo);
```

</details>

<details>
<summary>Hint 8: Promise.race for Timeout</summary>

```typescript
return Promise.race([
  fn(),
  new Promise((_, reject) =>
    setTimeout(() => reject(new ReviewError('Timeout', ErrorCodes.AGENT_TIMEOUT)), timeoutMs)
  )
]);
```

</details>

<details>
<summary>Hint 9: Command-Line Argument Parsing</summary>

```typescript
// process.argv = ['node', 'main.js', 'owner', 'repo', '123']
const [owner, repo, prNumberStr] = process.argv.slice(2);
const prNumber = parseInt(prNumberStr, 10);

if (!owner || !repo || !prNumberStr) {
  console.error('Usage: npm run dev -- <owner> <repo> <pr-number>');
  process.exit(1);
}

if (isNaN(prNumber) || prNumber <= 0) {
  console.error('PR number must be a positive integer');
  process.exit(1);
}
```

</details>

<details>
<summary>Hint 10: Authentication Validation</summary>

```typescript
const hasAnthropicAPI = !!process.env.ANTHROPIC_API_KEY;
const hasAWSCredentials = !!(
  process.env.AWS_ACCESS_KEY_ID &&
  process.env.AWS_SECRET_ACCESS_KEY &&
  process.env.AWS_REGION
);

if (!hasAnthropicAPI && !hasAWSCredentials) {
  console.error('Authentication required. Set one of:');
  console.error('  - ANTHROPIC_API_KEY, or');
  console.error('  - AWS_ACCESS_KEY_ID + AWS_SECRET_ACCESS_KEY + AWS_REGION');
  process.exit(1);
}

console.log(`Using ${hasAnthropicAPI ? 'Anthropic API' : 'AWS Bedrock'} authentication`);
```

</details>

---

### Success!

Once all validation checkpoints pass and you have all 9 report files, you've successfully built a production-ready multi-agent code review system!

Your implementation demonstrates:
- Multi-agent orchestration using Claude Agent SDK
- External integrations via Model Context Protocol
- Structured outputs with Zod validation
- Production practices like error handling, rate limiting, logging, and testing
- Real-world AI engineering skills applicable to industry

**This is a portfolio-quality project showcasing your expertise in agentic AI systems.**

#### Submission Checklist

Before submitting, ensure you have:
- [ ] Complete source code for all implementation files
- [ ] All 9 PR analysis reports in the `reports/` directory
- [ ] All unit tests passing (`npm test`)
- [ ] Clean TypeScript compilation (`npm run build`)
- [ ] No hardcoded secrets in code
- [ ] Clear README with setup and usage instructions

Congratulations on completing the Multi-Agent Code Review System project!

---

## 5. Rubric

*Use this rubric to understand and assess the project criteria.* (Rendered page; no raw page data in the export. Reformatted into tables; wording kept close to the original.)

### System Configuration

| Criterion | Submission requirements |
|---|---|
| **Set up environment variables and manage authentication securely** | Reads sensitive credentials (API keys, GitHub tokens) from environment variables (`process.env`) and does **not** contain hardcoded secrets in source code. · Validates the presence of required environment variables (e.g., `GITHUB_TOKEN`, `ANTHROPIC_API_KEY` or AWS credentials) on startup in `src/main.ts` or `src/config/env.ts`. |
| **Configure MCP servers to enable external tool integration** | `src/config/mcp.config.ts` exports configurations for both the GitHub MCP server and the ESLint MCP server. · Each configuration includes: the transport type (`stdio`); the correct command (`npx`); the appropriate arguments (e.g., `-y`, `@modelcontextprotocol/server-github` for GitHub); required environment variables (e.g., `GITHUB_PERSONAL_ACCESS_TOKEN` mapped from `GITHUB_TOKEN`). |

### Subagent Implementation

| Criterion | Submission requirements |
|---|---|
| **Define specialized subagents with distinct roles and responsibilities** | Three distinct agent definitions in `src/agents/`: `code-quality-analyzer.ts`, `test-coverage-analyzer.ts`, `refactoring-suggester.ts`. · Each uses the `AgentDefinition` type (or equivalent SDK structure) with a clear `description` that helps the orchestrator know when to use it. · Subagent `model` is `'inherit'` (or a specific model is justified), and appropriate tools (e.g., file reading, web search) are assigned to the agents that need them. · The subagents' tools include the `Skill` tool, so they can read from the Claude skills library. |
| **Design specific prompts for each subagent to ensure structured analysis** | Prompt templates in `src/prompts/` for all three subagents. · Prompts explicitly state each agent's focus (e.g., Code Quality mentions security/performance; Test Coverage mentions assertions/gaps). · Prompts reference the expected output structure or Zod schema requirements so the orchestrator can parse the response. |
| **Integrate Claude Skills for specialized code analysis** | At least one subagent is configured to invoke Claude Skills from the `.claude/skills/` directory. · The skills are appropriate to the analysis (e.g., `javascript-best-practices`, `typescript-patterns`, `python-code-review`, or `security-analysis` for code quality). · The agent's prompt or configuration says when and how to use skills during analysis. |

### Orchestrator Logic and Workflow

| Criterion | Submission requirements |
|---|---|
| **Implement the main orchestrator to coordinate multi-agent execution** | `src/orchestrator.ts` implements a class or function using the Claude Agent SDK's `query` (or equivalent unstable V2 client) method. · Configured with `allowedTools` derived from the connected MCP servers (GitHub/ESLint). · Configured with the `Task` tool (the out-of-the-box tool that spawns subagents). · All three subagents registered in the `agents` array of the query configuration. · The orchestrator prompt (`src/prompts/orchestrator.prompt.ts`) explicitly instructs the model to fetch PR data and then invoke the subagents. |
| **Aggregate and validate agent results into a structured report** | Aggregates subagent findings into a single structure matching the `ReviewReport` Zod schema. · Uses the `outputFormat` option with `zod-to-json-schema` to enforce the final JSON structure (alternative, non-Zod validation schemas accepted). · Handles failures gracefully (e.g., if one agent fails, the report is still generated, or a clear error is thrown). |

### Production Deliverables

| Criterion | Submission requirements |
|---|---|
| **Generate comprehensive review reports in multiple formats** | `src/main.ts` invokes the `ReportGenerator` to create three distinct files in `reports/`: report.json, report.md, report.html. · The reports contain data populated from the agents' analysis (issues, test coverage, refactoring suggestions). |
| **Verify system functionality through testing** | Unit tests in `tests/` are implemented and pass (`npm test` exits successfully). · Tests cover at least schema validation (Zod schemas accept valid data) and basic utility functions. · The submission includes evidence (in code logic or comments) that the system handles the integration test case (fetching a real PR, e.g., `octocat/Hello-World`). |
| **Implement error handling with retry logic and timeout wrappers** | `src/utils/error-handler.ts` implements `withRetry` and `withTimeout`. · Retry uses exponential backoff for transient failures. · Timeout limits operation duration and prevents hanging requests. · Error utilities are integrated where appropriate (e.g., orchestrator, API calls). |
| **Implement rate limiting to prevent API throttling** | `src/utils/rate-limiter.ts` has a working implementation. · Tracks requests and tokens in a sliding time window. · Core methods `acquire`, `canProceed`, `pruneOldRecords` implemented. · Respects configured limits for requests per minute, tokens per minute, and concurrent requests. |
| **Implement CLI entry point with argument validation and error handling** | `src/main.ts` parses owner, repo, PR number from `process.argv`. · Validates all three are present; exits with a usage message otherwise. · Validates the PR number is a positive integer. · Instantiates the `Orchestrator`, calls `reviewPullRequest()`, and invokes `ReportGenerator` for all three formats. · Error messages are user-friendly and actionable (not raw stack traces or error objects). |

### Code Quality and Best Practices

| Criterion | Submission requirements |
|---|---|
| **Write code that is readable, type-safe, and modular** | Uses TypeScript features correctly (interfaces, types) and avoids excessive `any`. · Descriptive names following standard conventions (camelCase). · Organized structure with clear separation between agents, config, prompts, and main logic. |

### Suggestions to Make Your Project Stand Out

- **Automated PR commenting:** post the summary as a comment on the GitHub PR using the MCP GitHub tool, not just a local report.
- **Interactive CLI:** add a progress bar (e.g., `ora` or `cli-progress`) in `main.ts` that updates as each subagent finishes.
- **Regression testing suite:** an evaluation pipeline over a "golden dataset" of PR snapshots with known issues, asserting the agents consistently catch specific bugs (e.g., SQL injection).
- **Agent execution traces:** embed a generated Mermaid.js sequence diagram in the report showing which tools each agent triggered and in what order.

## 6. Submit Project

- **Due date shown on the page: November 3, 2026.**
- Submit either a **single zip** of all code and project files (500 MB uncompressed limit) **or** a **public GitHub repository** (requires connecting your GitHub account to Udacity).
- *(A personal account link on this page contained a learner ID; it was omitted.)*

---

## Exercise & Reflection Review

The project has no separate exercises; it is built in six phases across two instruction pages. The detailed runbook lives in **Project-Guide.md**. Below: a compact review of each phase, then **Derived answers** to the "Questions to Answer" prompts the instructions pose. Anything the course does not state is marked **not in the export**, and SDK/package specifics are marked **verify against current docs**.

### Phase review

| Phase | What to build | Why it's designed this way (course reasoning) | Check |
|---|---|---|---|
| 1. MCP config | `src/config/mcp.config.ts`: GitHub + ESLint servers, each with `type`, `command`, `args`, `env` | External data (PR diffs, lint) comes through standard MCP tools rather than custom code | Rubric: `stdio`, `npx`, `-y`, `@modelcontextprotocol/server-github`, `GITHUB_PERSONAL_ACCESS_TOKEN` ← `GITHUB_TOKEN` |
| 2. Subagents + prompts | 3 `AgentDefinition`s (`model: 'inherit'`, minimal tools + `Skill`), 4 prompt files + index files with `.js` import paths | Lessons 2–4: clear description for routing, least privilege, prompts that state focus and output shape | Phase 1–3 checkpoint list |
| 3. Orchestrator | `query()` with MCP servers, `Task` in `allowedTools`, `agents` registered, `outputFormat` from `zodToJsonSchema(..., { $refStrategy: 'root' })`, `safeParse` on `structured_output` | Lesson 3 pattern plus graceful handling (Lesson 4 partial failure) | Quick test: `npm run dev -- octocat Hello-World 1` |
| 4. Utilities | `withRetry` (backoff `delayMs * 2^(attempt-1)` + 0–100 ms jitter, then `RETRY_EXHAUSTED`), `withTimeout` (`Promise.race`), rate limiter (60 s sliding window; `pruneOldRecords`, `canProceed`, `waitForSlot`, `waitForRateLimit`, `acquire`) | Bounded, deterministic safeguards that don't depend on the model | Uncomment exports in `src/utils/index.ts` |
| 5. CLI + tests | `main.ts` validation (args, positive integer PR, auth: Anthropic key **or** AWS trio, `ANTHROPIC_MODEL`), report generation; `tests/schemas.test.ts` | User-friendly errors instead of stack traces; schema tests prove the contract | `npm run build`, `npm test` |
| 6. Deliverables | 9 reports for PRs #1–#3 of `udacity/cd14715-simple-todo-app` | Reviewers check presence and populated content | Report quality checklist |

### Derived answers to the "Questions to Answer"

**MCP configuration**

- *Which package provides the GitHub MCP server, and which env var does it expect?* **Derived (from the rubric):** `@modelcontextprotocol/server-github`, run with `npx -y`, expecting `GITHUB_PERSONAL_ACCESS_TOKEN`, which you map from your `.env` `GITHUB_TOKEN` (e.g., `env: { GITHUB_PERSONAL_ACCESS_TOKEN: process.env.GITHUB_TOKEN }`). ⚠️ *Verify against current docs:* Hint 1 names the tool `mcp__github__pull_request_read`; confirm that the server package you configure actually exposes a tool by that name (MCP tool names follow `mcp__<server>__<tool>`, so the server key in your config must also be `github`).
- *Which package provides the ESLint MCP server, and does it need auth?* **Not in the export.** The course doesn't name the package. Look it up in the MCP servers repository or the ESLint documentation. Linting local code would not normally need a token, but confirm.
- *Transport type / command?* **Derived (rubric):** `stdio` transport; `npx` as the command (runs npm packages without installing them). Use `as const` on string literals if TypeScript complains (course troubleshooting).

**Subagents**

- *What does `model: 'inherit'` mean?* **Derived:** the subagent uses the orchestrator's model, which itself comes from `process.env.ANTHROPIC_MODEL` — so one env var controls every agent and nothing is hardcoded.
- *Purpose of `description`?* The orchestrator reads it to decide which subagent fits a task (Lessons 2–3).
- *What tools does each agent need?* **Derived:** read-only file/code access (reading files, searching for patterns) plus `Skill`. The course says "only the tools necessary" (least privilege). Give none of them write or shell tools unless you can justify it. Exact built-in tool names: ⚠️ *verify against current Agent SDK docs*.
- *How can an AI estimate test coverage without running tests?* **Derived (course hint):** compare source files with test files — list functions/methods changed in the PR, look for tests that reference them, and estimate the covered fraction; prioritize untested critical paths.
- *What makes a test suggestion actionable?* **Derived:** it names the function, the scenario or edge case, and the specific assertion to make, rather than "add more tests."
- *How does refactoring differ from code quality?* **Derived:** code quality finds problems (security, performance, maintainability issues with severity); refactoring proposes structural improvements (design patterns, modern language features, extract method/class, dead code) with code examples.

**Orchestrator**

- *Which MCP tool fetches PR data?* Hint 1: `mcp__github__pull_request_read` (⚠️ verify, see above).
- *Parallel or sequential subagents?* **Derived:** the three analyses are independent of each other (each needs only the PR data), so they can run in parallel; aggregation must wait for all three (the hybrid pattern from Lesson 1).
- *What if a subagent fails?* **Derived:** the rubric accepts either "the report is still generated" or "a clear error is thrown." A good design records which analysis failed and still produces a report with that section marked missing — the `partial_failures` idea from Lesson 4.
- *Reasonable `maxTurns`?* **Not specified for the project.** The Lesson 3 solution used 15 for three sequential delegations; the project also fetches PR data and may use skills, so allow more headroom. Course troubleshooting: "`maxTurns` too low" is a cause of subagents not spawning.
- *`permissionMode` for automated CI/CD?* **Not in the export.** Pick a non-interactive mode so the run never waits for a human, and keep `allowedTools` tight to compensate. ⚠️ *Verify the available modes in current Agent SDK docs.*
- *Zod → JSON Schema?* `zodToJsonSchema(ReviewReportSchema, { $refStrategy: 'root' })` — the `$refStrategy: 'root'` option is called critical for SDK compatibility; pass it as `outputFormat: { type: 'json_schema', schema }`.
- *Iterate and extract?* `for await (const message of query(...))`; capture `message.structured_output` when `message.type === 'result'`.
- *`safeParse` vs. `parse`?* `parse` throws on invalid data; `safeParse` returns `{ success, data | error }` so you can log a clear message and fail gracefully. The rubric checklist specifies `safeParse`.

**Utilities and CLI**

- *Why jitter?* Prevents many clients retrying at the same instant (the "thundering herd" the course names).
- *Promise-wrapped `setTimeout`?* `await new Promise(resolve => setTimeout(resolve, ms))` (Hint 6).
- *Timeout error code?* `ErrorCodes.AGENT_TIMEOUT` (Hint 8).
- *Why a sliding window instead of fixed buckets?* It counts exactly the last 60 seconds at every moment, giving smooth limiting with no burst at bucket boundaries.
- *How does the wait queue work?* `waitForSlot()` pushes a Promise's `resolve` into `waitQueue`; `release()` later calls it, letting the next waiter proceed when a concurrent slot frees up.
- *Why track requests and tokens separately?* APIs limit both requests per minute and tokens per minute; a few huge requests can exhaust tokens while staying under the request limit.
- *Argument parsing pitfalls?* `argv[0]` is node and `argv[1]` is the script, so use `slice(2)`; use `parseInt(x, 10)` and reject `NaN` or ≤ 0; auth check is OR (Anthropic key **or** full AWS credentials), not AND.

### Reflection prompts

The project pages don't include reflection prompts, and there is no written brief in this project's submission (code + 9 reports + README).

## Answer Key

No quiz or checkpoint questions in this lesson. The Phase 1–3 checkpoint and the Complete Validation Checklist (above) serve as the checks.
