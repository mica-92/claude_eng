# Module 11 · Implement MCP Governance with Scoped Config and an Audited Agent Loop

*MCP in Action (Course 2 of 4) · AI Engineering with Claude Nanodegree*

**At a glance:** 11 pages · 0 videos (0 with transcript) · 3 exercises · 3 checkpoints · 0 reflections · answers: **Official** (from quiz data)

## Contents

| # | Screen | Est. time | Checkpoint |
|---|---|---|---|
| 11.1 | [Introduction to MCP Governance and CI Integration](#111-introduction-to-mcp-governance-and-ci-integration) | ~3 min |  |
| 11.2 | [Scoping MCP Config and Externalizing Credentials](#112-scoping-mcp-config-and-externalizing-credentials) | ~2 min |  |
| 11.3 | [Exercise: Scoped MCP Config Registry and Secret-Leak CI Gate](#113-exercise-scoped-mcp-config-registry-and-secret-leak-ci-gate) | ~3 min |  |
| 11.4 | [Solution: Scoped MCP Config Registry and Secret-Leak CI Gate](#114-solution-scoped-mcp-config-registry-and-secret-leak-ci-gate) | ~2 min |  |
| 11.5 | [Tool Descriptions That Beat the Built-In](#115-tool-descriptions-that-beat-the-built-in) | ~3 min |  |
| 11.6 | [Exercise: Custom Servers, Tool Descriptions, and a Schema Resource](#116-exercise-custom-servers-tool-descriptions-and-a-schema-resource) | ~4 min |  |
| 11.7 | [Solution: Custom Servers, Tool Descriptions, and a Schema Resource](#117-solution-custom-servers-tool-descriptions-and-a-schema-resource) | ~2 min |  |
| 11.8 | [The Four Enterprise MCP Decisions and the Audited Loop](#118-the-four-enterprise-mcp-decisions-and-the-audited-loop) | ~2 min |  |
| 11.9 | [Exercise: Audited Agent Loop and Append-Only Audit Trail](#119-exercise-audited-agent-loop-and-append-only-audit-trail) | ~3 min |  |
| 11.10 | [Solution: Audited Agent Loop and Append-Only Audit Trail](#1110-solution-audited-agent-loop-and-append-only-audit-trail) | ~2 min |  |
| 11.11 | [MCP Governance Review](#1111-mcp-governance-review) | ~2 min | ✅ |
| | [Exercise & Reflection Review](#exercise--reflection-review) | | |
| | [Answer Key](#answer-key) | | |

*Estimated times assume ~200 words/min. The export has no official screen times.*

---

## 11.1 Introduction to MCP Governance and CI Integration

#### Your Job

A fleet of agents is only as safe as the servers you let them call. On a
platform team at a regulated insurance carrier, that safety is your job.
Today every engineer wires up MCP servers by hand. Someone pastes an API
key straight into a config file. Someone runs a community server at the
wrong scope. And when compliance asks "which tool calls touched a claim,
and who made them?", nobody can answer.

You are going to fix that by building the governance layer the whole team
runs on. The artifact you walk away with is a version-controlled MCP
registry that cannot merge a secret, two custom servers that act as the
system of record, and an audit trail a compliance reviewer can actually
read.

#### What You'll Build

You will build `mcp_governance`, a Python package that turns the four
enterprise MCP decisions into working code. It carries a scoped config
registry with credential expansion and a CI gate, two custom MCP servers
over the carrier's claims and policy records, a schema catalog the servers
publish as a resource, a build-vs-reuse decision engine, and an audited
agent loop whose append-only trail records every governed tool call.

#### What You'll Learn

By the end of this project module, you'll be able to:

- Configure project-scoped and personal-scoped MCP servers with `${VAR}`
  credential expansion, and gate a config in CI so a committed secret
  fails the build.
- Apply a build-vs-reuse framework to decide between community and custom
  MCP servers, and write tool descriptions that keep an agent from falling
  back to a generic built-in.
- Publish a content catalog as an MCP resource so agents discover fields
  without exploratory tool calls.
- Implement the four enterprise MCP decisions, registry, identity, gateway,
  and audit trail, as named components driven by a real agent loop.

#### How the Project Unfolds

Each exercise picks up where the previous one left off. By the end of
Exercise 3 you have the full project.

| Exercise | You add | The decision it lands |
|---|---|---|
| 1 | A scoped config loader, credential expansion, and a secret-leak CI gate | Registry and identity |
| 2 | Two custom servers, built-in-resistant tool descriptions, a schema resource, and a build-vs-reuse engine | The governed tool surface |
| 3 | An audited agent loop and an append-only audit trail | Gateway and audit trail |

#### What You'll Have at the End

- A version-controlled MCP registry that fails CI on a committed secret or
  a missing referenced variable.
- Two custom FastMCP servers (claims database and policy lookup) with
  descriptions that steer an agent to them instead of a generic built-in,
  plus a schema resource.
- An append-only audit trail that records every governed tool call as a
  digest, ready for compliance review, with proof that a real model
  selects the governed tool.

#### Resources

- Exercise 1 starter code: `01-scoped-config-ci-gate/starter/`
- The Model Context Protocol Python SDK (`mcp`) docs for FastMCP servers
  and resources.
- The Claude Code MCP configuration docs (`.mcp.json` and `~/.claude.json`
  scoping).

## 11.2 Scoping MCP Config and Externalizing Credentials

This demo teaches the skill Exercise 1 applies: how Claude Code config
scoping works, and how to keep credentials out of version control by
externalizing them.

#### The Mental Model

Claude Code reads MCP servers from two places, and the place decides the
scope. A project `.mcp.json` lives in the repo and is shared with the
whole team, so everything in it is project scope. A personal
`~/.claude.json` lives in your home directory and is yours alone, so
everything in it is personal scope. Scope is a property of the file, not
of an individual server. You do not tag one server "personal" inside a
shared `.mcp.json`.

Credentials follow one rule: externalize them. A config value is either a
`${VAR}` reference that gets resolved from the environment, or it is a
literal. A literal that looks like a credential is a leak, because it
ships in version control for anyone with repo access to read. So the
config declares `"${POLICY_API_KEY}"`, and the real value lives in the
environment, resolved once at load time.

#### Key Steps

1. Parse the config file into typed models so a malformed file fails
   loudly, not silently.
2. Tag the loaded config with the scope of the file it came from.
3. Expand every `${VAR}` token from a passed-in environment mapping, in
   one place.
4. Scan the raw config for literal credentials, treating any `${VAR}`
   reference as safe.
5. Compose those checks into a single pass-or-fail gate that returns an
   exit code for CI.

#### A small worked example

```json
{
  "mcpServers": {
    "policy-lookup": {
      "type": "stdio",
      "command": "python",
      "args": ["-m", "mcp_governance.servers", "policy"],
      "env": { "POLICY_API_KEY": "${POLICY_API_KEY}" }
    }
  }
}
```

The credential is a reference, not a value. The CI gate confirms that on
every commit, so the team never relies on a reviewer noticing a pasted
key.

## 11.3 Exercise: Scoped MCP Config Registry and Secret-Leak CI Gate

> You start from the bootstrap scaffold: the package skeleton, the data,
> the committed config fixtures, the Pydantic models, the regexes, and the
> CLI are all provided. You write the loader logic that makes the registry
> scope-aware and secret-safe.

#### The Core Idea

Here is the mental model to hold while you build.

Claude Code reads MCP servers from two files, and the file decides the
scope. A project `.mcp.json` is shared in the repo, so it is project
scope. A personal `~/.claude.json` is yours alone, so it is personal
scope. Credentials are externalized: a config value is either a `${VAR}`
reference resolved from the environment, or a literal, and a literal that
looks like a credential is a leak.

A common wrong assumption is that you set scope per server, the way you set
a per-server command or env block. You do not. Scope is a file-level
property. The whole `.mcp.json` is project scope and the whole
`~/.claude.json` is personal, so your loaders tag every server in a file
with that one file's scope.

#### Now Apply It to the Config Registry

Northwind Mutual's registry declares two custom servers and one community
server, plus a personal research server for an underwriter. Your loaders
parse those files, classify their scope, and resolve credentials. Your CI
gate then refuses to merge a config that leaks a secret or references a
variable that is not set.

##### What You'll Build

The scope-aware loaders, the one-place credential expansion, and the
secret-leak rule that together make `mcp-governance ci-check` a real
pass-or-fail gate.

##### Requirements

- `load_project_config` tags every server as project scope;
  `load_personal_config` tags every server as personal scope.
- `expand_env` replaces every `${VAR}` and `${VAR:-default}` token in each
  server's `args` and `env` from the passed-in environment, and leaves no
  `${...}` token behind. A referenced variable that is absent and has no
  default raises a named error. Values with no token pass through
  unchanged.
- The secret scan reports a literal credential (a known prefix, a
  credential-named key carrying a literal, or a high-entropy blob) and
  reports zero leaks when every credential is a `${VAR}` reference.
- `mcp-governance ci-check` exits 0 on the clean fixture and exits 1,
  naming each violation, on a config with a planted literal token or a
  missing referenced variable.

##### What This Proves

Meeting these requirements proves you can configure scoped MCP servers
with externalized credentials and enforce "no secrets in version control"
as a test, which is the registry and identity foundation everything else
builds on.

##### Resources

- Starter code: `01-scoped-config-ci-gate/starter/`
- The `# TODO:` markers in `mcp_governance/scoping.py` mark every spot to
  write code.
- Claude Code MCP configuration docs for `.mcp.json` and `~/.claude.json`.

**☑ Task list** — Make the registry scope-aware and secret-safe, all in
`mcp_governance/scoping.py`.

- [ ] Tag scope in load_project_config and load_personal_config by delegating to the provided _load with the right scope.
- [ ] Write expand_env so credential expansion happens once, from the passed-in environment, with no ${...} token left behind.
- [ ] Write the leak rule in _looks_like_secret, treating any ${VAR} reference as safe and flagging only literal-looking credentials.
- [ ] Run the scoped tests and the CI gate on the fixtures to confirm clean passes and planted leaks fail.

##### Verify

```bash
.venv/bin/pytest tests/test_scoping.py
POLICY_API_KEY=x GITHUB_TOKEN=y .venv/bin/mcp-governance ci-check fixtures/.mcp.json   # exit 0
```

##### Troubleshooting

- **The clean fixture reports a leak on a `${VAR}` value.** Your leak rule
  is flagging a reference. Check for `${` first and return "no leak" for
  any externalized value. Only literals leak.
- **`expand_env` leaves `${...}` tokens in the output.** You are likely
  expanding `env` but not `args`, or returning the original config instead
  of a new one. Expand both fields.

##### Going further (optional)

- Extend the secret scan to flag a credential-named key whose value is an
  empty string, which usually means a developer meant to paste a key and
  forgot.
- Add a `--format=github` flag to `ci-check` that prints violations as
  GitHub Actions annotations.

## 11.4 Solution: Scoped MCP Config Registry and Secret-Leak CI Gate

#### Step-by-Step Solution

**1. Tag scope in the loaders.** `load_project_config` and
`load_personal_config` both delegate to the provided `_load`, passing
`Scope.PROJECT` and `Scope.PERSONAL`. Because scope rides on the whole
file, every server in that file inherits it. This is the identity half of
the registry.

**2. Expand credentials once.** `expand_env` walks each server and rebuilds
its `args` and `env` with `_expand_value` applied to every string,
returning a new config. A missing referenced variable with no default
raises `MissingEnvVarError` naming the variable and the server. Expansion
lives only here, so no other module reads `os.environ` for a credential.
This is what keeps secrets externalized and testable.

**3. Write the leak rule.** `_looks_like_secret` returns "no leak"
immediately for any value containing `${`, because that value is
externalized. It flags a known credential prefix, a credential-named key
carrying a literal, or a high-entropy blob. This is the rule the CI gate
runs on every commit.

#### Solution Code

Compare your work to the full solution in
`01-scoped-config-ci-gate/solution/`.

#### What You Just Proved

You just configured project-scoped and personal-scoped MCP servers with
externalized credentials and turned "no secrets in version control" into a
test that fails the build. That is the registry and the identity boundary,
the first two of the four enterprise decisions, made concrete. On a real
platform team this is the gate that stops a pasted key from ever merging,
which is the difference between a policy people remember and a policy the
pipeline enforces.

#### Common Mistakes to Avoid

- Reading `os.environ` directly wherever a credential is needed. Expansion
  belongs in one place, with the environment passed in, so the behavior is
  testable and no module reads secrets ad hoc.
- Setting scope per server. Scope is a file-level property, so a personal
  server does not belong inside the shared `.mcp.json`.

## 11.5 Tool Descriptions That Beat the Built-In

This demo teaches the skills Exercise 2 applies: when to build a custom
MCP server instead of reusing a community one, how to write a tool
description an agent will not ignore, and how a schema resource saves the
agent from guessing.

#### The Mental Model

Start with build versus reuse. The rule is about ownership of data, not
about effort. If a need involves proprietary or PII-bearing data, you
build a custom server so the data stays inside something the team
controls, with its own access controls and audit trail. If a mature
community server already covers a generic, non-proprietary need, you reuse
it. Claims and policy data are proprietary and carry PII, so they are
custom. GitHub and Slack are generic, so they are community.

Next, tool descriptions. A model picks a tool by reading its description,
and it has capable built-ins competing for the same job. A bare
description like "Gets a claim" loses to a generic web search or file
grep. A description wins when it carries three things: a clear "use this
when" trigger, an explicit contrast with the built-in ("use this instead
of a web search, because claim data is proprietary and lives only here"),
and a concrete example invocation. That is what makes the model reach for
your governed tool.

Finally, resources. A schema resource is a content catalog the agent can
read to learn the shape of the data. Without it, an agent burns
exploratory `get_claim` calls just to discover what fields and status
values exist. With it, the agent reads the catalog once and answers the
question directly.

#### Key Steps

1. Score each need against the framework and record the deciding factor.
2. Write each tool's description once, in a single contract, carrying the
   three built-in-resistant elements.
3. Register the tools on a FastMCP server, pulling the description from the
   contract.
4. Build the schema catalog from one source so it cannot drift from the
   data.
5. Publish the catalog as an MCP resource the agent can read.

#### A small worked example

```text
Fetch a single insurance claim by its claim ID from the claims database, the system of record.
Use this when you have a claim ID (CLM-#####) and need its status, amount, or adjuster.
Use this instead of a generic web search or file grep: claim data is proprietary and lives only here.
Example: get_claim(claim_id="CLM-10001")
```

That description names the trigger, contrasts with the built-in, and shows
an example. Those are the same three things the linter checks for, and the
same bar your own descriptions must clear.

## 11.6 Exercise: Custom Servers, Tool Descriptions, and a Schema Resource

> Picking up from Exercise 1: the scoped config registry and CI gate are
> in place. The registry declares two custom servers. Now you build them,
> describe them so an agent reaches for them, and publish the claims schema
> as a resource.

#### The Core Idea

Hold three ideas while you build.

First, build versus reuse is a question about data ownership. Proprietary
or PII-bearing data goes in a custom server the team controls. A generic
need with a mature community server gets reused. Claims and policy are
custom; GitHub and Slack are community.

Second, a tool description has to out-compete the model's built-ins. A
model reads descriptions to pick a tool, and a bare "Gets a claim" loses
to a generic web search or file grep. A winning description names when to
use the tool, says explicitly to use it instead of the built-in and why,
and shows a concrete example. The linter you write checks for exactly
those three elements, and it grades your own tool descriptions against the
same bar the project asks of you. That is deliberate: the quality rule you
enforce is the quality rule you have to meet.

Third, a resource is a content catalog. Publishing the claims schema as a
resource lets an agent learn the available fields and status values by
reading one document, instead of making exploratory `get_claim` calls to
reverse-engineer the shape.

> Where the APIs live: FastMCP servers and resources come from the `mcp`
> Python SDK (`from mcp.server.fastmcp import FastMCP`, `@server.tool`,
> `@server.resource(uri)`). The Anthropic cookbook examples hand-roll the
> protocol and are tool-only, so use the SDK for this work.

#### Now Apply It to the Governed Tool Surface

You will build the `claims-database` and `policy-lookup` servers over
Northwind Mutual's local records, write the contract that describes their
tools, publish the claims schema as a resource, and build the decision
engine that justifies the build-vs-reuse calls.

##### What You'll Build

The build-vs-reuse engine and linter, the tool contracts, the structured
tool-failure path, the schema catalog, and its resource registration.

##### Requirements

- `decide` returns `custom` when a need is proprietary or handles PII,
  returns `community` for a generic non-proprietary need with a mature
  server, and always carries a non-empty rationale naming the deciding
  factor.
- Each tool's description carries the three built-in-resistant elements,
  and every project description passes the linter at full score.
- A lookup for a missing claim or policy returns a structured error result
  with `is_error=true`, never a raised exception.
- The claims schema is published as a resource at `claims://schema`, and
  the catalog is derived from a single schema source so it cannot drift
  from the data.

##### What This Proves

Meeting these requirements proves you can decide build-vs-reuse defensibly,
write tool descriptions that prevent built-in fallback, and expose a
content catalog as a resource, which is the governed tool surface an agent
will actually use well.

##### Resources

- Starter code: `02-governed-tools/starter/`
- The `# TODO:` markers in `decision.py`, `contracts.py`, `servers.py`,
  and `schema.py`.
- The `mcp` Python SDK docs for `@server.tool` and `@server.resource`.

**☑ Task list** — Build the governed tool surface across `decision.py`, `contracts.py`,
`servers.py`, and `schema.py`.

- [ ] Write the four build-vs-reuse rules in decide, in priority order, each naming its deciding factor.
- [ ] Fill in CONTRACTS so every tool description carries a when-to-use, an instead-of-the-built-in, and an example.
- [ ] Write lint_description to score those three elements, and confirm your own descriptions score full marks.
- [ ] Return a structured error from _not_found instead of raising, and register the claims://schema resource backed by build_schema_catalog.

##### Verify

```bash
.venv/bin/pytest tests/test_servers.py tests/test_resource.py tests/test_decision.py
.venv/bin/mcp-governance decide
```

##### Troubleshooting

- **Reading the resource returns a coroutine instead of data.** The MCP
  resource and tool listing APIs are async. `read_resource` and
  `list_tools` must be awaited, and the content comes back as an iterable
  of content objects whose `.content` holds the text. A synchronous call
  hands you the coroutine, not its result.
- **Your own descriptions fail the linter.** The linter matches on the
  phrases the three elements use ("use this when", "instead of",
  "example:"). Make sure each contract field actually contains its phrase.

##### Going further (optional)

- Add a fourth quality check to the linter, such as a stated output shape,
  and decide whether your contracts should meet a higher bar.
- Add a sixth integration need to the decision matrix that is genuinely
  borderline, and write the rationale that defends your call either way.

## 11.7 Solution: Custom Servers, Tool Descriptions, and a Schema Resource

#### Step-by-Step Solution

**1. The decision rules.** `decide` evaluates rules in priority order and
the first match wins. Proprietary or PII data forces custom. No community
server forces custom. High customization forces custom as a borderline
call. Otherwise the recommendation is community. Each branch records its
deciding factor, which is what makes the call defensible later.

**2. The contracts.** `CONTRACTS` holds one `ToolContract` per tool, each
with a when-to-use, an instead-of-the-built-in, and an example. `render()`
turns them into the wire description used by both the server and the
bridge, so the description has a single source of truth.

**3. The linter.** `lint_description` scores the three elements and lists
what is missing. The project test asserts every contract scores full
marks, so the bar you enforce is the bar you meet.

**4. Graceful failure and the resource.** `_not_found` returns a structured
error rather than raising, so a missing record never crashes a loop.
`build_schema_catalog` renders the single schema source, and the claims
server registers it at `claims://schema`.

#### Solution Code

Compare your work to the full solution in
`02-governed-tools/solution/`.

#### What You Just Proved

You just decided build-vs-reuse with a defensible rationale, wrote tool
descriptions that keep an agent from falling back to a generic built-in,
and published a content catalog as a resource. That is the governed tool
surface. At work, this is what makes an agent reach for the authoritative
system of record instead of guessing or web-searching, and it is what lets
the agent discover the data's shape without wasting calls.

#### Common Mistakes to Avoid

- Writing a one-line description like "Gets a claim." A model will pass it
  over for a generic built-in. Name the trigger, contrast with the
  built-in, and give an example.
- Maintaining the schema catalog as a second copy of the field list.
  Derive it from one source so it cannot drift from the data.
- Raising an exception on a missing record. Return a structured error so
  the loop and the audit trail keep working.

## 11.8 The Four Enterprise MCP Decisions and the Audited Loop

This demo teaches the skill Exercise 3 applies: how the four enterprise
MCP decisions become named components, and how an audited agent loop
records every governed tool call without storing raw data.

#### The Mental Model

People can recite the four enterprise MCP decisions as a list. The point
of this exercise is that each one is a thing in the code, not a slogan.

- **Registry** is the scoped config you built in Exercise 1. It is the
  catalog of declared servers.
- **Identity** is the scope carried onto every record. It is the boundary
  that says a call came from project context, not personal.
- **Gateway** is a single runner that every governed tool call passes
  through. Because every call goes through one place, you can record it in
  one place.
- **Audit trail** is an append-only log of those records.

Two ideas make the audit trail trustworthy. First, errors are values, not
exceptions. A tool that hits a missing record returns a structured error
so the loop keeps going and the outcome is recorded as an error, rather
than crashing. Second, the trail stores a digest of the arguments, never
the raw arguments. A claim id is PII-adjacent, so hashing it means the
compliance log never carries the id in cleartext while still proving
identical calls produce identical digests.

The bridge is what connects your governed servers to the model. In a live
Claude Code session, the MCP client connects to each server over stdio and
presents their tools to the model. Here you do the same thing in-process,
and you combine the tools from every configured server so the model sees
all of them at once.

#### Key Steps

1. Hash tool arguments into a stable digest.
2. Append audit entries to a trail that has no mutate or delete API.
3. Route every tool call through one gateway that records exactly one entry
   per call.
4. Build the bridge by reading the tools from both servers, so they are
   available together.
5. Drive the model with a loop that continues on `tool_use` and stops on
   `end_turn`.

#### A small worked example

```json
{
  "timestamp": "1970-01-01T00:00:00+00:00",
  "server": "claims-database",
  "scope": "project",
  "tool": "get_claim",
  "caller_identity": "ci-bot",
  "arg_digest": "9f2c...e1",
  "outcome": "ok"
}
```

A reviewer can see which server and scope handled the call and how it
ended. The claim id that was looked up never appears.

## 11.9 Exercise: Audited Agent Loop and Append-Only Audit Trail

> Picking up from Exercise 2: the governed servers, their descriptions, and
> the schema resource exist. Now you run them under audit, which completes
> the gateway and audit-trail decisions and brings the project to its
> finished state.

#### The Core Idea

Hold these ideas while you build.

The gateway is one runner every governed tool call passes through. Because
every call goes through one place, the audit entry can be written in one
place, exactly once per call. The audit trail is append-only: there is no
mutate or delete API, so a compliance log can never be quietly edited. The
trail stores a digest of the arguments rather than the raw arguments, so a
claim id never lands in the log in cleartext while identical calls still
produce identical digests.

The bridge is worth understanding clearly. In a live Claude Code session,
the MCP client connects to each server over stdio, discovers their tools,
and presents them to the model. You build the in-process equivalent: it
reads each server's registered tools and re-exposes them to the model.
Production would use the real stdio client, and the bridge stands in for
it so the loop is testable end to end.

#### Now Apply It to the Audited Loop

You will hash arguments, make the trail append-only, route every call
through the gateway, combine both servers' tools, and drive the model with
a stop-reason loop.

##### What You'll Build

`arg_digest`, the append-only `record`, the `AuditedToolRunner` gateway,
the bridge that merges both servers, and the `run_agent` loop.

##### Requirements

- `arg_digest` returns a stable hash: identical arguments produce identical
  digests, and a raw claim id or policy id never appears in cleartext in an
  entry.
- The trail is append-only, and the gateway records exactly one entry per
  tool call, on success and on error, each carrying the scope.
- The bridge exposes the tools from both `claims-database` and
  `policy-lookup` at the same time, so the model can choose any of the
  three tools in one loop.
- The loop continues while the model requests tools and stops on
  `end_turn`. The iteration cap is only a backstop.

##### What This Proves

Meeting these requirements proves you can implement the four enterprise
decisions as working components, so every governed tool call is recorded
for compliance without exposing raw data.

##### Resources

- Starter code: `03-audited-loop/starter/`
- The `# TODO:` markers in `audit.py`, `bridge.py`, and `loop.py`.

**☑ Task list** — Run the governed tools under audit, across `audit.py`, `bridge.py`, and
`loop.py`.

- [ ] Write arg_digest to hash a canonical encoding of the arguments.
- [ ] Make AuditTrail.record append-only and write the AuditedToolRunner.run gateway so it records exactly one entry per call.
- [ ] In build_bridge, read the tools from both servers so all three are exposed at once, since wiring only one server is the common under-build.
- [ ] Write the run_agent loop so it dispatches tool calls through the gateway and stops on end_turn.

##### Verify

```bash
.venv/bin/pytest                      # the whole suite is green and equals the reference
.venv/bin/pytest -m live              # optional, needs ANTHROPIC_API_KEY
```

> **Using the Vocareum proxy?** The `-m live` tests make real Claude API calls, so set `ANTHROPIC_BASE_URL=https://claude.vocareum.com` alongside your `ANTHROPIC_API_KEY` — a proxy key sent to the default endpoint returns a 401. See the Vocareum key setup page in Lesson 1.

##### Troubleshooting

- **Only the claims tools show up for the model.** The bridge is reading
  one server. Read both servers' tools and append them to one combined
  list.
- **The loop never stops or stops too early.** Termination is driven by
  `stop_reason`. Continue while it is `tool_use` and return when it is
  `end_turn`. Do not stop on the iteration count except as a backstop.

##### Going further (optional)

- Add a `caller_identity` derived from the active scope and assert the live
  test records it.
- Persist the trail to disk between runs and write a small report that
  groups calls by tool and outcome.

## 11.10 Solution: Audited Agent Loop and Append-Only Audit Trail

#### Step-by-Step Solution

**1. The digest.** `arg_digest` hashes a canonical JSON encoding of the
arguments, so identical arguments produce identical digests and the raw
values never appear in the log.

**2. The append-only trail.** `record` appends to an internal list, and the
class exposes no mutate or delete API. The trail can be read as an ordered
tuple and serialized, but never edited after the fact.

**3. The gateway.** `AuditedToolRunner.run` computes the digest, resolves
the server and scope from the bridge, dispatches the call, maps the result
to an outcome, catches any exception into a structured error so the loop
survives, and records exactly one entry.

**4. The bridge and the loop.** `build_bridge` reads the tools from both
servers and exposes them together. `run_agent` seeds the conversation,
calls the model, dispatches each tool request through the gateway, and
stops on `end_turn`.

#### Solution Code

Compare your work to the full solution in
`03-audited-loop/solution/`. This stage equals the complete
reference project.

#### What You Just Proved

You just implemented the four enterprise MCP decisions as named
components: the registry from Exercise 1, the identity carried as scope,
the gateway every call passes through, and the append-only audit trail.
The live test proves a real model selects your governed custom tool, which
closes the loop on the tool descriptions you wrote in Exercise 2. At work,
this is the artifact that lets a compliance reviewer answer "which tool
calls touched a claim, in which scope, and how did they end?" from a log
that holds no raw PII.

#### Common Mistakes to Avoid

- Logging the raw tool input. A claim id is PII-adjacent, so storing it in
  the audit entry puts cleartext PII in the compliance log. Store a digest
  instead. It still proves identical calls match, and a test asserts the
  raw id never appears in the serialized trail.
- Letting a tool exception propagate. If the gateway does not catch it, one
  failed call crashes the whole loop. Catch it into a structured error and
  record the outcome.
- Wiring a single server into the bridge. The model must see every
  configured server's tools at once, so read both servers when you build
  the bridge.

## 11.11 MCP Governance Review

#### What You Built

You started with a team wiring MCP servers by hand, with keys in config
files and no way to answer a compliance question. You finished with a
governance layer that turns the four enterprise MCP decisions into working
code. Here is what you proved you can do.

- **Configure scoped MCP servers with externalized credentials.** You wrote
  loaders that tag project and personal scope, expanded `${VAR}`
  credentials in one place, and built a CI gate that fails the build on a
  committed secret or a missing referenced variable. (Registry and
  identity.)
- **Decide build-vs-reuse and write descriptions that beat the built-in.**
  You scored integration needs against a framework with a defensible
  rationale, and wrote tool descriptions that keep an agent from falling
  back to a generic built-in, graded by a linter the project holds itself
  to.
- **Publish a content catalog as an MCP resource.** You exposed the claims
  schema at `claims://schema` so an agent discovers fields without
  exploratory tool calls, derived from a single source so it cannot drift.
- **Implement the four enterprise decisions end to end.** You routed every
  governed tool call through one gateway, recorded each as a digest in an
  append-only audit trail carrying its scope, and proved a real model
  selects your governed tool.

#### How It Fits Together

The registry declares the servers. The scope tags them with an identity.
The gateway is the single path every call takes, which is exactly why the
audit trail can record every call in one place. The tool descriptions and
the schema resource are what make the model use the governed servers well
in the first place. Pull any one piece out and the governance story has a
hole.

> ✅ **Checkpoint Q1** · *Select one* · answer in the [Answer Key](#answer-key)
>
> In Claude Code, where does the scope (project vs personal) of an MCP
server come from?
>
> - **A.** A per-server "scope" field set on each server in the config.
> - **B.** The config file the server is declared in. A whole .mcp.json is project scope; a whole ~/.claude.json is personal.
> - **C.** The environment the server runs in at call time.
> - **D.** Whether the server's credentials are committed as literals or ${VAR} references.

> ✅ **Checkpoint Q2** · *Select one* · answer in the [Answer Key](#answer-key)
>
> A teammate writes the tool description "Looks up a policy." Why is a
model likely to ignore this tool and use a generic built-in instead?
>
> - **A.** It names no trigger, does not contrast with the built-in, and gives no example, so the model has no reason to prefer it.
> - **B.** It is too long for the model to read in full.
> - **C.** The tool name does not match the model's built-in tool names.
> - **D.** Policy data is not proprietary, so the model prefers a web search.

> ✅ **Checkpoint Q3** · *Select one* · answer in the [Answer Key](#answer-key)
>
> The audit trail stores an argument digest instead of the raw arguments.
What problem does that solve, and what property keeps the digest useful?
>
> - **A.** It keeps raw PII out of the compliance log, and because the hash is stable, identical calls still produce identical digests.
> - **B.** It compresses the log so the trail uses less disk, and the hash is shorter than the arguments.
> - **C.** It encrypts the arguments so an authorized reviewer can decrypt them later.
> - **D.** It lets the trail be edited later without breaking the entries.

---

## Exercise & Reflection Review

### Exercise 1: Scoped MCP Config Registry and Secret-Leak CI Gate (screens 11.3–11.4)

**Goal.** In `mcp_governance/scoping.py`, make the registry aware of scope and safe from leaked secrets. `mcp-governance ci-check` should pass or fail the build.

**Steps and why**

1. **Tag scope per file.** `load_project_config` and `load_personal_config` both call `_load` with `Scope.PROJECT` or `Scope.PERSONAL`. Scope belongs to the file, not to individual servers: `.mcp.json` is shared with the project, and `~/.claude.json` is personal.
2. **Expand credentials in one place.** `expand_env` resolves `${VAR}` and `${VAR:-default}` in **both** `args` and `env`, from an environment passed in as an argument, and returns a new config. A missing variable with no default raises `MissingEnvVarError`. That makes it testable, and no other module reads `os.environ` directly.
3. **Write the leak rule.** `_looks_like_secret` treats anything containing `${` as safe. It flags a known credential prefix, a credential-named key holding a literal value, or a high-entropy blob.

```python
# Sketch only; match it to the starter's helpers.
TOKEN = re.compile(r"\$\{([A-Z0-9_]+)(?::-([^}]*))?\}")
def _expand_value(value, env, server):
    def sub(m):
        name, default = m.group(1), m.group(2)
        if name in env: return env[name]
        if default is not None: return default
        raise MissingEnvVarError(name, server)
    return TOKEN.sub(sub, value)
```

**Verify.**

```bash
.venv/bin/pytest tests/test_scoping.py
POLICY_API_KEY=x GITHUB_TOKEN=y .venv/bin/mcp-governance ci-check fixtures/.mcp.json   # exit 0
```

A config with a planted secret, or one that references a missing variable, should exit **1** and name each violation.

| Bug | Fix |
|---|---|
| The clean fixture reports a leak on a `${VAR}` value | Check for `${` first and treat it as safe |
| `${...}` tokens remain after expansion | Expand `args` and `env`, and return the new config |

**Connection to the project.** Your PriceScout keys live in `.env` and are read from the environment. The submission requires deleting `.env`, and `Server.initialize` merges `os.environ` into each server's environment.

### Exercise 2: Custom Servers, Tool Descriptions, and a Schema Resource (screens 11.6–11.7)

**Goal.** Build the `claims-database` and `policy-lookup` FastMCP servers, the build-vs-reuse engine, the description linter, structured not-found errors, and a `claims://schema` resource.

**Steps and why**

1. **`decide` runs in priority order.** Proprietary or PII data → custom. No community server exists → custom. High customization → custom (a borderline call). Otherwise → community. Each branch records its deciding factor, so the choice can be defended later.
2. **Each contract has three elements:** "use this when…", "instead of [the built-in] because…", and "example:". Without them, a generic built-in like web search or grep wins.
3. **`lint_description` scores those three elements.** Every project description must score full marks, so the bar you enforce is the bar you meet.
4. **`_not_found` returns a structured error** (`is_error=true`) instead of raising, so the loop and the audit trail keep running.
5. **Build the schema catalog from one source** and register it at `claims://schema`, so the catalog can't drift from the data and agents learn its shape without trial calls.

**Verify.**

```bash
.venv/bin/pytest tests/test_servers.py tests/test_resource.py tests/test_decision.py
.venv/bin/mcp-governance decide
```

| Bug | Fix |
|---|---|
| Reading the resource returns a coroutine | `await read_resource` / `list_tools`; the text is in the content objects' `.content` |
| Your own descriptions fail the linter | Include the exact phrases "use this when", "instead of", and "example:" |

**Connection to the project.** PriceScout is a build-vs-reuse case. You **build** the scraper (your workflow) and **reuse** the SQLite and filesystem servers (generic). Using the three-element description pattern on `extract_scraped_info` steers Claude to stored data instead of a fresh scrape.

### Exercise 3: Audited Agent Loop and Append-Only Audit Trail (screens 11.9–11.10)

**Goal.** Write `arg_digest`, the append-only `AuditTrail.record`, the `AuditedToolRunner` gateway, a bridge that merges both servers, and the `run_agent` loop.

**Steps and why**

1. **`arg_digest` hashes a canonical JSON encoding of the arguments.** The same arguments always give the same digest, and claim or policy IDs never appear in plain text.
2. **`record` only appends.** There is no edit or delete API, so the compliance log can't be quietly altered.
3. **The gateway** computes the digest, resolves the server and scope, dispatches the call, maps the outcome, catches exceptions into structured errors, and writes **exactly one entry per call**, on success or error.
4. **The bridge** combines the tools from **both** servers, so the model can choose among all three tools in one loop.
5. **The loop** continues while `stop_reason == "tool_use"` and returns on `"end_turn"`. The iteration cap is only a backstop.

```python
def arg_digest(args: dict) -> str:
    return hashlib.sha256(json.dumps(args, sort_keys=True).encode()).hexdigest()
```

**Verify.** Run `.venv/bin/pytest`; the whole suite should pass and match the reference. Optionally run `.venv/bin/pytest -m live`, which needs `ANTHROPIC_API_KEY` **and** `ANTHROPIC_BASE_URL=https://claude.vocareum.com` when you use a proxy key. Without the base URL you get a 401.

| Bug | Fix |
|---|---|
| Only the claims tools are visible | Read both servers' tools into one list |
| The loop never stops, or stops early | Use `stop_reason`, not the iteration count |

**Connection to the project.** PriceScout's `process_query` is the same loop written in a simpler form. An append-only log of each tool call (tool, argument digest, outcome) would cover the rubric's "stream tool events" stand-out suggestion.

---

## Answer Key

All answers are **Official**, taken from the course quiz data (`is_correct` flags).

| Q | Screen | Type | Answer | Question |
|---|---|---|---|---|
| Q1 | 11.11 | Single | **B** | In Claude Code, where does the scope (project vs personal) of an MCP server come from? |
| Q2 | 11.11 | Single | **A** | A teammate writes the tool description "Looks up a policy." Why is a model likely to ignore this tool and use a generic built-in instead? |
| Q3 | 11.11 | Single | **A** | The audit trail stores an argument digest instead of the raw arguments. What problem does that solve, and what property keeps the digest useful? |

### Course feedback for every option

*In the quiz data, each option's feedback is shown when the learner gets that option wrong (picks a wrong one, or misses a correct one).*

**Q1.** In Claude Code, where does the scope (project vs personal) of an MCP
server come from?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | A per-server "scope" field set on each server in the config. | ✘ | There is no per-server scope field. A natural assumption, but scope is a property of the file, so a personal server does not belong inside the shared `.mcp.json`. |
| B | The config file the server is declared in. A whole .mcp.json is project scope; a whole ~/.claude.json is personal. | ✔ | — |
| C | The environment the server runs in at call time. | ✘ | The runtime environment resolves credentials, but it does not decide scope. Scope is set by which file declares the server. |
| D | Whether the server's credentials are committed as literals or ${VAR} references. | ✘ | Literal-vs-reference is the secret-leak question, which is separate from scope. Scope comes from the file. |

**Q2.** A teammate writes the tool description "Looks up a policy." Why is a
model likely to ignore this tool and use a generic built-in instead?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | It names no trigger, does not contrast with the built-in, and gives no example, so the model has no reason to prefer it. | ✔ | — |
| B | It is too long for the model to read in full. | ✘ | The problem is the opposite. The description is too bare, not too long. It needs more signal, not less. |
| C | The tool name does not match the model's built-in tool names. | ✘ | Matching built-in names is not the goal. The description has to give the model a reason to choose this tool over a built-in. |
| D | Policy data is not proprietary, so the model prefers a web search. | ✘ | Policy data is proprietary, which is why it is a custom server. The issue is the description, not the data. |

**Q3.** The audit trail stores an argument digest instead of the raw arguments.
What problem does that solve, and what property keeps the digest useful?

| Option | Text | Correct? | Course feedback |
|---|---|---|---|
| A | It keeps raw PII out of the compliance log, and because the hash is stable, identical calls still produce identical digests. | ✔ | — |
| B | It compresses the log so the trail uses less disk, and the hash is shorter than the arguments. | ✘ | Size is not the point. The digest exists so a claim id never lands in the log in cleartext, not to save space. |
| C | It encrypts the arguments so an authorized reviewer can decrypt them later. | ✘ | A digest is a one-way hash, not encryption. It cannot be reversed, which is exactly why it is safe to store. |
| D | It lets the trail be edited later without breaking the entries. | ✘ | The trail is append-only and is never edited. The digest is about keeping raw values out, not about editing. |

> **Answer-key oddity:** in this lesson the correct option is always listed first (A). Don't learn to guess by position.
