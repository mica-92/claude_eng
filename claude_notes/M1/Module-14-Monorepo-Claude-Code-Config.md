# Module 14 — Configure Claude Code for a Multi-Surface Monorepo Team

> **Course:** AI Engineering with Claude (Udacity) › Harness Engineering with Claude and Claude Code · Lesson 14 of 16  
> **Source:** learner's HTML export of the lesson pages. No personal data was present.

**At a glance:** 14 pages · 5 video transcript(s) · 4 exercise(s) · 8 checkpoint question(s) — **official** answers · 4 reflection prompt(s) — **derived** answers

## Contents

*Screen times aren't included in the export, so pages are listed in course order.*

1. [Introduction to Configuring Claude Code for a Multi-Surface Monorepo Team](#1-introduction-to-configuring-claude-code-for-a-multi-surface-monorepo-team)
2. [Modular Claude Code Configuration](#2-modular-claude-code-configuration)
3. [Exercise: Compose Modular Claude Code Configuration](#3-exercise-compose-modular-claude-code-configuration)
4. [Solution: Compose Modular Claude Code Configuration](#4-solution-compose-modular-claude-code-configuration)
5. [Project-Scoped Slash Commands](#5-project-scoped-slash-commands)
6. [Exercise: Author the Project-Scoped /review Slash Command](#6-exercise-author-the-project-scoped-review-slash-command)
7. [Solution: Author the Project-Scoped /review Slash Command](#7-solution-author-the-project-scoped-review-slash-command)
8. [Forked Skills with context: fork](#8-forked-skills-with-context-fork)
9. [Exercise: Author the Forked /deploy-check Skill](#9-exercise-author-the-forked-deploy-check-skill)
10. [Solution: Author the Forked /deploy-check Skill](#10-solution-author-the-forked-deploy-check-skill)
11. [Plan Mode and the Explore Sub-Agent](#11-plan-mode-and-the-explore-sub-agent)
12. [Exercise: Document the Plan-Mode vs Direct-Execution vs Explore Decision Framework](#12-exercise-document-the-plan-mode-vs-direct-execution-vs-explore-decision-framework)
13. [Solution: Document the Plan-Mode vs Direct-Execution vs Explore Decision Framework](#13-solution-document-the-plan-mode-vs-direct-execution-vs-explore-decision-framework)
14. [Configuration Foundations Review](#14-configuration-foundations-review)
15. [Exercise & Reflection Review](#exercise--reflection-review)
16. [Answer Key](#answer-key)

---

## 1. Introduction to Configuring Claude Code for a Multi-Surface Monorepo Team

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

Hi, so let's say you've just been handed a big job, rolling out clot code to a 12% team that all works in one large mono repo. Right now, everyone sets up their own way. The conventions drift, the reviews come out inconsistent, and the pre-deploy checks dump piles of output right into the conversation. In this module, we're going to fix all of that with one version-controlled setup that the whole team picks up automatically. Let me show you what it feels like to use.

Here I've opened a react component, and the nice part is the rules for react load on their own. Just because of the file, I'm in. Now, let me ask Claude right here in the Claude code session to make each card row clickable, using a div with an on-click. You can see it here, it won't do it because this directly violates the project rule defined in the react.md file, and it offers to create a button instead. I didn't have to remember this.

The configuration did it for me. Now, let me switch over to the API file handler.ts. The react rules quietly step aside and the API rules will take over here. Let's review this file. I'm back to the Claude session, and I will review this handler file.

Here's the thing I like. It's the same review command, the whole team runs. But because I'm in API code right now, it checks our API conventions, not the react ones. This has now completed the review and given us the output. Similarly, right before the shipping, we can also run the deploy check skill that we have.

It will look over the working tree, the dips, and the CI checks. Normally, that's a flood of output. But here all of that work runs off to the side in a forged subagent. What comes back is just this one tight verdict. It will be pass or fail with the three checks.

My main conversation will stay clean. You will build all of this across four short exercises: the shade rules, the review command, the forged deploy check, and a decision dock for your team. By the end, the configuration will be yours, so let's get started.

</details>

In this lesson, you'll learn how to:

* Compose modular Claude Code configuration for a team monorepo by combining a `CLAUDE.md` hierarchy with `@`-imported standards and path-scoped `.claude/rules/` files with glob frontmatter
* Author a project-scoped slash command with read-only `allowed-tools` and iterative-refinement criteria — explicit categories, worked I/O examples, an interview pattern, and interacting-vs-independent bundling
* Author a project-scoped skill with `context: fork` and read-only `allowed-tools` so verbose pre-deployment output stays out of the main session
* Select plan mode vs. direct execution and delegate isolated discovery to the Explore sub-agent, with reasoning anchored in the codebase

By the end, you'll be able to ship a configuration the whole team loads automatically, so the right conventions activate for whichever surface a teammate is editing.

> **Heads up — this is a hands-on, build-it project,** a step up from the concept lessons and quizzes. Instead of writing algorithms you'll author real Claude Code config — `CLAUDE.md` files, YAML frontmatter, a `/review` slash command, and a forked skill — checked by a `pytest` suite and a validator CLI. Each step ships a `starter/` with `TODO` blocks and a `solution/` to check against. There's a lot of Claude Code-specific vocabulary here; if a term is new, that's expected — go a step at a time and lean on the starter comments.

### What You'll Build

You'll build a version-controlled Claude Code configuration for a 12-person retail team's monorepo — React frontend, Node API, Postgres data layer, tests co-located throughout.

At the root sits a `CLAUDE.md` that stays under 200 lines because it `@`-imports the team's four shared standards instead of inlining them. Three path-scoped rule files under `.claude/rules/` activate per surface: the React rule for components, the API rule for handlers, the test rule that cross-cuts both trees. A `.claude/commands/review.md` slash command runs the team's PR checklist read-only and the same way for everyone. A `.claude/skills/deploy-check/SKILL.md` runs pre-deployment validation in a forked sub-agent and returns one structured verdict. And a `docs/plan-mode-vs-direct-execution.md` decision doc names the right mode for four shapes of work, with examples drawn from this repo's actual files.

The included Python validator (`ecommerce-team-config`) and its 35-test suite certify each piece as you build it, so you're never guessing whether a config is correct.

### How the Project Unfolds

The project comes together in four exercises. Each one picks up where the last left off, and by the end of Exercise 4 you have the full configuration passing all 35 tests.

| # | Exercise | What you add to the team's configuration |
|---|---|---|
| 1 | Compose Modular Claude Code Configuration | The `CLAUDE.md` hierarchy with `@`-imports plus path-scoped `.claude/rules/` for API and tests (the React rule is the provided worked example). |
| 2 | Author the Project-Scoped `/review` Slash Command | `.claude/commands/review.md` with read-only `allowed-tools`, an interview pattern, a must-report-vs-skip taxonomy, bundling guidance, and two worked I/O examples. |
| 3 | Author the Forked `/deploy-check` Skill | `.claude/skills/deploy-check/SKILL.md` with `context: fork`, read-only `allowed-tools`, three checks (each Detect / Pass / Fail), and a skill-vs-`CLAUDE.md` rubric. |
| 4 | Document the Plan-Mode / Direct-Execution / Explore Decision Framework | `docs/plan-mode-vs-direct-execution.md` with the Knight-Webb citation and four worked examples drawn from this repo's real files. |

Each exercise leaves the project runnable with its tests green, so you're never far from something that works.

### What You'll Have at the End

- A version-controlled, modular `CLAUDE.md` hierarchy your team picks up automatically on clone.
- Three path-scoped rule files that load conventions only for the files Claude is editing.
- A `/review` slash command everyone runs the same way, read-only and with explicit criteria.
- A `/deploy-check` skill that runs in a forked sub-agent so its verbose output never crowds your main session.
- A team decision doc tying plan mode, direct execution, and the Explore sub-agent to real shapes of work, with the Knight-Webb anchor talk cited correctly.
- A working Python validator and 35-test suite that lets you drift-check the configuration over time.

### Resources

- Exercise 1 starter: `01-compose-modular-claude-code-configuration/starter/`
- The `/memory` slash command, which shows exactly which configuration files actually loaded for your session — your first stop whenever a convention isn't taking effect.

> 🖼️ **Figure:** Module 3, Project 3: Configure Claude Code for a Multi-Surface Monorepo Team

## 2. Modular Claude Code Configuration

### Key takeaways

- The root `CLAUDE.md` ships in version control and loads automatically
  for every teammate. Keep it short by composing, not inlining.
- `@.claude/standards/frontend.md` is a bare import directive on its own
  line — an `@` immediately followed by the path, with no `import`
  keyword and no space. It pulls in always-loaded standards so the entry
  point stays scannable. The Markdown-link form (`[name](path)`) renders
  but does *not* import.
- `.claude/rules/*.md` files carry YAML frontmatter with a `paths:` glob
  list and load *only* when Claude is editing a matching file. That's
  the difference between always-loaded standards and path-scoped rules.
- Globs cross-cut directories. A test rule with
  `paths: ["**/*.test.tsx", "**/*.test.ts"]` matches test files
  anywhere, so a file under `src/components/` can pick up the React rule
  *and* the test rule at once — something a directory-scoped `CLAUDE.md`
  can't express.
- When a convention isn't being followed, run `/memory` first. It shows
  which configuration files actually loaded.

### A small worked example

Here's the structure you'll build in the next exercise: a root `CLAUDE.md`
that imports the shared standards, and two rule files whose `paths:`
globs decide when they activate. Notice how the test glob cross-cuts
both directory trees.

```markdown
<!-- CLAUDE.md (root of repo) -->
@.claude/standards/frontend.md
@.claude/standards/api.md
@.claude/standards/database.md
@.claude/standards/testing.md
```

```yaml
# .claude/rules/react.md frontmatter (the provided worked example)
---
description: Conventions for React components and pages
paths:
  - "src/components/**/*"
  - "src/pages/**/*"
---
```

```yaml
# .claude/rules/tests.md frontmatter (cross-cuts both directory trees)
---
description: Conventions for co-located test files
paths:
  - "**/*.test.tsx"
  - "**/*.test.ts"
---
```

> 💭 **Reflection R1:** A teammate suggests dropping a `CLAUDE.md` into `src/api/` instead of using a path-scoped rule file, arguing it's simpler. What can the path-scoped `.claude/rules/` approach express that a directory-scoped `CLAUDE.md` cannot — and what's the one example in this codebase that makes the difference concrete?
>
> *Derived answer: see "Exercise & Reflection Review" below (R1).*

## 3. Exercise: Compose Modular Claude Code Configuration

Picking up from the demo: the team's monorepo scaffold is already in
place — React frontend, Node API, Postgres data layer, tests co-located
throughout. But the Claude Code configuration is empty. The first thing
you'll add is the foundation everything else in this project depends on.

This is Exercise 1. The bootstrap scaffold gives you the validator
package, the test suite, the `src/` tree, and one worked example rule
file. You write the `CLAUDE.md` hierarchy and two more rule files.

### The idea in one breath

The root `CLAUDE.md` loads for every session automatically. The `@`-import
directive composes modular standards from `.claude/standards/` so the
entry point stays scannable. And path-scoped `.claude/rules/*.md` files
with YAML frontmatter add conventions per file Claude is editing.

The mental model that's easy to get wrong is scope. Without a side-by-side
comparison, it's easy to conflate user-level (`~/.claude/`, personal,
never shared) with directory-level (a subdirectory's `CLAUDE.md`, scoped
narrower than the whole repo). The scope-distinction table you'll write in
`CLAUDE.md` exists to make that contrast explicit, so a teammate doesn't
accidentally put a team-shared convention in their personal config.

And here's the moment that makes path-scoped rules click: a test file like
`src/components/Cart/Cart.test.tsx` sits under `src/components/`, so the
React rule matches it, *and* it matches `**/*.test.tsx`, so the test rule
matches it too. **The same file picks up two rules at once.** Your
`tests.md` file is what makes that cross-cut real.

### What you'll build

A working `CLAUDE.md` at the repo root that imports the team's four shared
standards modularly, plus two path-scoped rule files
(`.claude/rules/api.md` and `.claude/rules/tests.md`) with YAML
frontmatter `paths:` globs that activate for the right files. The third
rule file (`.claude/rules/react.md`) is provided as the worked example.

### Requirements

- The root `CLAUDE.md` contains at least one `@`-import directive (a line
  where `@` is immediately followed by the path, e.g.
  `@.claude/standards/frontend.md`) referencing a file under
  `.claude/standards/`, and every `@`-import path resolves to an existing
  file (no dangling references).
- The root `CLAUDE.md` includes a side-by-side scope-distinction block
  naming project-level, user-level, and directory-level scope, explicitly
  stating that user-level settings are NOT shared with teammates via
  version control, and giving one concrete example of content that belongs
  at user-level (e.g. preferred commit message style).
- The root `CLAUDE.md` is under 200 lines (modular, not monolithic).
- The root `CLAUDE.md` includes a troubleshooting one-liner pointing
  teammates at the `/memory` slash command for diagnosing why a `CLAUDE.md`
  instruction isn't taking effect.
- `.claude/rules/api.md` exists with YAML frontmatter declaring
  `paths: ["src/api/**/*"]` (or semantically equivalent), plus at least
  one concrete API convention in the body.
- `.claude/rules/tests.md` exists with YAML frontmatter declaring
  `paths: ["**/*.test.tsx", "**/*.test.ts"]` (or equivalent — the glob
  must cross-cut both the React and API trees), plus at least one concrete
  testing convention.
- For a React file at `src/components/Cart/Cart.tsx`, `react.md` matches
  and `api.md` + `tests.md` do not.
- For an API file at `src/api/orders/handler.ts`, `api.md` matches and
  `react.md` + `tests.md` do not.
- For a test file at `src/components/Cart/Cart.test.tsx`, **both**
  `react.md` and `tests.md` match (the cross-cut).

### Where things live

- Starter code:
  `01-compose-modular-claude-code-configuration/starter/`
- The four standards files under `.claude/standards/` are already
  complete — read `frontend.md` and `api.md` to get a feel for the
  always-loaded layer your import block pulls in.
- `.claude/rules/react.md` is the worked example for the path-scoped layer.

**Task checklist** — Work through these in order. Each names the goal, not the keystrokes.

- [ ] In `CLAUDE.md`, write a side-by-side table distinguishing project-level (`./CLAUDE.md`, `.claude/`) from user-level (`~/.claude/`) from directory-level (subdir `CLAUDE.md`) scope. State explicitly that user-level settings are NOT shared with teammates via version control, and name one concrete example of content that belongs at user-level.
- [ ] In `CLAUDE.md`, write the import block — one bare `@`-import directive per line for each of the four standards files (`frontend.md`, `api.md`, `database.md`, `testing.md`). The directive is `@path` (the `@` immediately followed by the path, e.g. `@.claude/standards/frontend.md`), not the Markdown-link form `[name](path)`.
- [ ] In `CLAUDE.md`, write a one-line troubleshooting note telling teammates that if a convention isn't taking effect, they should run `/memory` to see which files actually loaded.
- [ ] In `.claude/rules/api.md`, write YAML frontmatter with a `paths:` glob that matches files under `src/api/`, plus at least one concrete API convention in the body (handler-signature shape, error-throwing convention, or repository-import boundary).
- [ ] In `.claude/rules/tests.md`, write YAML frontmatter with a `paths:` glob that matches `**/*.test.tsx` and `**/*.test.ts`, plus at least one concrete testing convention (an assertion-style rule, a forbidden pattern like snapshot tests, or a test-data builder requirement).
- [ ] Run the verify command. Iterate until all 13 tests pass.

*On completion:* Every task complete. Run the verify command to confirm the validator agrees.

> 🖥️ *Workspace opens at* `/workspace/Configure Claude Code for a Multi-Surface Monorepo Team/01-compose-modular-claude-code-configuration`

### Verify

```bash
pytest -q tests/test_us01_claude_md_hierarchy.py tests/test_us02_path_scoped_rules.py
```

Expected: **13 passed**.

### Troubleshooting

- **`paths: src/components/**/*` is being parsed wrong.** YAML treats a
  bare string after `paths:` as a single value, not a list. Write it as a
  YAML list — `paths: ["src/components/**/*"]` — or as a block sequence:
  ```yaml
  paths:
    - "src/components/**/*"
  ```
  The validator gives a clear error when this is wrong; if you see a
  complaint about the glob pattern, this is where to look.
- **The import renders but doesn't import.** If you wrote
  `[frontend](.claude/standards/frontend.md)` you used Markdown-link
  syntax. The directive form is `@.claude/standards/frontend.md`
  (an `@` immediately followed by the path — no `import` keyword) on its
  own line.
- **`/memory` says my standards file didn't load.** Check that the
  `@`-import line is on its own line (no leading text) and that the path
  resolves from the repo root.

### Going further (optional)

- Add a fourth rule file `.claude/rules/db.md` with
  `paths: ["src/db/**/*"]` and one concrete repository-pattern
  convention. Confirm the validator picks it up.
- Add a directory-level `CLAUDE.md` somewhere under `src/` and run
  `/memory` from a file in that directory to see how the three scopes
  layer.

## 4. Solution: Compose Modular Claude Code Configuration

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

This video, we're going to set up the shared Claude code configuration for the whole team's monorepo. The idea is simple. Instead of everyone configuring Claude their own way, they put the teams conventions in version control. They load automatically the moment someone clones the repo. We'll do it in two parts.

First, a CLAUDE.md that pulls in our shared standards, and then a couple of rules that switch on depending on which file CLAUDE is editing. It's all in the starter you have with you. Let's start with CLAUDE.md. Here's our CLAUDE.md file. The first thing we want is a small table that spells out where each of setting belongs.

Let me drop that in. The row that matters most here is the User-level 1. Anything a teammate puts in their own home directory, stays on their laptop and never reaches the rest of the team. This little table quietly prevents the most common mistake, putting a team convention somewhere only you can see it. Next is the part that makes this modular.

Instead of one jared file, we keep the real conventions in separate standards and put them in with input. Let me add those. One thing to watch here is each import is a bare line on its own. It is not a markdown link with brackets and parentheses. A link would look great, but it wouldn't actually pull the file in.

This is what keeps our entry point short and the real conventions in focused files. The last piece in here is the troubleshooting node. Let me add it. This one line saves so much time when a convention isn't loading the way you expect, a teammate just runs memory and sees exactly which files are in play instead of guessing. Now let's open the first rule, which is the API markdown file.

This is where the real trick is. The front matter at the top has a path and globe, and that glob is what makes the rule load only when claude is editing a matching file. Let me fill this in. That one glob at the beginning, here in the source API directory, and everything under it is the whole trigger. When claude opens the API handler, this rule loads.

When it's working somewhere else, the rule just stays quiet. The body is one of our team's API conventions, always throwing an API error instead of hand returning a status shape. The reference has a few more, but one solid convention is all you really need here. Let's now continue to the second rule, which is the tests markdown file, and this is one of my favorite because of its glob. Let me add it.

See the double star at the front. That means test files anywhere in the tree, not just in one folder. Here's the nice part. A test file sitting right next to a react component picks up both rules at once. The react rule and this test rule.

You couldn't do that by dropping a CLAUDE.md in one folder. That's what makes these path scoped rules so much more flexible. Now let's make sure all of this holds together. The status ships a set of checks for exactly this work, and they run offline. Let me open the terminal and run them.

Thirteen checks all green, they confirm the import parts really resolve, the scope table is there and each rules glob is valid. If you run the full valid data right now, it'll say the review command and the deploy check still are missing. That's expected because those are the next two exercises. Let's step back for a second. In just a few small files, we've given the whole team one shared setup.

A standards pulled in modularly with import and rules that load themselves based on the file in front of you. Next, we'll build the team's review command, so everyone reviews a pull request the same way.

</details>

### Key Takeaways

* Scope is something you *declare* — the three-row scope-distinction table
  is what stops a teammate from putting a shared standard in `~/.claude/`
  where nobody else sees it.
* The `@`-import directive is the composition mechanism. A bare `@path`,
  one per line. It's why the entry point is 48 lines instead of 800.
* The `/memory` troubleshooting one-liner makes `CLAUDE.md`
  self-documenting: the answer to "why isn't this loading?" sits right
  where someone would look for it.
* Path-scoped rules with cross-cutting globs are what directory-scoped
  `CLAUDE.md` files can't express. A test file under `src/components/`
  picks up both `react.md` and `tests.md` at once.

### Step-by-Step Solution

**1. The scope-distinction table.** A three-row table in `CLAUDE.md`
mapping each scope to its path and purpose. The user-level row explicitly
says "Not shared via version control" and gives an example like
"preferred commit message style." This single block prevents the most
common teammate misstep — putting shared team standards in `~/.claude/`
where teammates will never see them. This is the **modular-composition
half of the objective**: scope is something you declare, not something you
stumble into.

**2. The import block.** Four bare-directive lines under a
`## Shared standards` heading:

```markdown
- @.claude/standards/frontend.md
- @.claude/standards/api.md
- @.claude/standards/database.md
- @.claude/standards/testing.md
```

The bullet form is fine — Claude Code parses the `@`-import directive
regardless of the preceding bullet. The important part: each is on its own
line, a bare `@` immediately followed by the path (no `import` keyword, no
space). **This is the composition mechanism the objective names.**

**3. The `/memory` troubleshooting one-liner.** Two sentences under a
`## Troubleshooting` heading: "If Claude isn't following a convention you
expect, run `/memory` to see which files actually loaded." You can't reason
about configuration scope without a way to inspect what actually loaded.

**4. `.claude/rules/api.md`.** Frontmatter declares `paths: ["src/api/**/*"]`
and the body holds at least one concrete API convention. The reference uses
several (handler signature shape, `ApiError`-throwing pattern,
repository-import boundary, request validation), but one substantive
convention satisfies the requirement. **This is the path-scoped-rules half
of the objective**: the rule activates ONLY when Claude edits a file under
`src/api/`.

**5. `.claude/rules/tests.md`.** Frontmatter declares
`paths: ["**/*.test.tsx", "**/*.test.ts"]`. The cross-cutting `**/` prefix
is the moment it clicks: a test file under `src/components/` is matched by
BOTH `react.md` (because of `src/components/**/*`) AND `tests.md` (because
of `**/*.test.tsx`). The same file picks up two rules. You couldn't express
"test files everywhere" with a directory-scoped `CLAUDE.md`.

End-of-solution check:
`pytest -q tests/test_us01_claude_md_hierarchy.py tests/test_us02_path_scoped_rules.py`
returns 13 passed. Compare your work to the full solution in
`01-compose-modular-claude-code-configuration/solution/`.

> 🖥️ *Workspace opens at* `/workspace/Configure Claude Code for a Multi-Surface Monorepo Team/01-compose-modular-claude-code-configuration`

### Common Mistakes to Avoid (Optional)

- **Putting team-shared standards in `~/.claude/CLAUDE.md` by mistake.**
  Anything there stays on your laptop and never reaches teammates. A team
  convention lives in `./CLAUDE.md` or under `.claude/standards/`.
- **Forgetting the `**/` prefix on the test glob.**
  `paths: ["*.test.tsx"]` only matches test files at the repo root, not
  the co-located ones spread through the tree. The cross-cutting power of
  path-scoped rules depends on the `**/`.
- **Citing `@`-import paths that don't resolve.** The validator catches
  dangling imports. Verify each path against the actual file before saving.

### ✅ Checkpoint Q1 (select all that apply)

You just composed the team's `CLAUDE.md` hierarchy with `@`-imports and path-scoped rules.

Which of the following are true about why this configuration is shaped the way it is?

- **A.** A test file at `src/components/Cart/Cart.test.tsx` is matched by both `react.md` and `tests.md` at once.
- **B.** Using `@`-imports to pull in standards keeps the always-loaded entry point scannable instead of an 800-line monolith.
- **C.** Putting a team-shared convention in `~/.claude/CLAUDE.md` is the right way to share it with teammates.
- **D.** A directory-scoped `CLAUDE.md` in a subfolder could express "test files everywhere" just as cleanly as the cross-cutting test glob.

## 5. Project-Scoped Slash Commands

### Key takeaways

- A slash command is a markdown file at `.claude/commands/<name>.md`
  (project-scoped, shared) or `~/.claude/commands/<name>.md` (personal,
  never shared).
- The YAML frontmatter declares behavior: `description` (what it does),
  `argument-hint` (how to pass a target), and `allowed-tools` (the tools
  it may use). Anything not on `allowed-tools` is denied for the duration
  of the command.
- Granular `Bash(git diff:*)` allows a read-only git operation without
  unlocking the full shell. `Bash(git diff:*)` permits any `git diff` but
  denies `git commit`, `git push`, and so on. That's how a read-only
  command stays read-only by construction.
- The body shapes the *output*: an explicit must-report-vs-skip taxonomy
  beats "be thorough," two concrete I/O examples anchor the format, and an
  interview step asks before committing to a verdict when intent is
  ambiguous.

### A small worked example

Here's the frontmatter shape for a read-only review command — the boundary
layer you'll author in the next exercise. Notice what's deliberately
*absent*.

```yaml
---
description: Run the team's PR review checklist against a pull request or local diff
argument-hint: <pr-number | "HEAD~1..HEAD" | path/to/file>
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash(git diff:*)
  - Bash(git log:*)
  - Bash(git status:*)
  - Bash(gh pr view:*)
  - Bash(gh pr checks:*)
---
```

There's no `Edit`, no `Write`, no `NotebookEdit`, and no unrestricted
`Bash`. A read-only command stays read-only because the tools that could
change anything were never granted.

> 💭 **Reflection R2:** "Be thorough" and a named must-report taxonomy (bugs, security, convention violations, breaking changes, migration safety) are both ways to instruct a review command. Why does the second one make two teammates' reviews of the same PR line up, while the first doesn't — and what role do the two worked I/O examples play on top of the taxonomy?
>
> *Derived answer: see "Exercise & Reflection Review" below (R2).*

## 6. Exercise: Author the Project-Scoped /review Slash Command

Picking up from Exercise 1: your `CLAUDE.md` hierarchy and path-scoped
rules are in place, so every teammate's session now loads the right
conventions automatically. This exercise adds the `/review` slash command
that codifies the team's PR-review checklist — so two teammates running it
against the same PR reach the same verdict.

### The idea in one breath

A project-scoped slash command is a markdown file with YAML frontmatter
that restricts tools and shapes behavior. The frontmatter declares
`description`, `argument-hint`, and a read-only `allowed-tools` allowlist;
the body declares the criteria, examples, and patterns the agent applies
when invoked.

Four iterative-refinement levers separate a consistent command from a
wildly inconsistent one:

- **Explicit criteria over vague instructions.** "Be thorough" produces a
  different review every time. Naming a must-report taxonomy and a skip
  list pins the output.
- **Concrete I/O examples.** Two worked examples in the body — one
  independent finding, one interacting bundle — let the agent see what
  good output looks like before producing its own. Without examples, even
  explicit criteria leave too much room.
- **The interview pattern.** When the author's intent is ambiguous (a
  refactor PR with no tests, a dependency change with no justification),
  the agent asks BEFORE committing to a verdict. Without this step it
  commits to a confidently-wrong "needs test coverage" finding when the
  behavior was already covered upstream — and the author has to argue
  against it.
- **Interacting-vs-independent bundling.** Findings that share a single fix
  (missing await + missing transaction wrapper on the same function)
  bundle into ONE detailed message. Findings that don't share a fix (a 404
  shape in one handler, a raw SQL call in another) report SEQUENTIALLY as
  discrete items.

On the granular Bash question — which `Bash(...)` sub-commands are "safe"?
The canonical pattern is `Bash(git diff:*)`, `Bash(git log:*)`,
`Bash(gh pr view:*)` and similar read-only operations. The granular form
lets the command run read-only git operations without unlocking the full
shell.

### What you'll build

A `.claude/commands/review.md` file with read-only `allowed-tools`
frontmatter, an interview-pattern subsection naming concrete ambiguity
triggers, an explicit must-report-vs-skip taxonomy, interacting-vs-
independent bundling guidance, and two worked I/O examples (one
independent, one interacting).

### Requirements

- Valid YAML frontmatter parseable by the validator.
- Frontmatter declares `description` (≥10 characters) and `argument-hint`
  describing how to pass a target.
- Frontmatter declares `allowed-tools` containing only read-oriented
  entries — `Read`, `Grep`, `Glob`, and granular `Bash(git diff:*)`-style
  entries. **No `Edit`, `Write`, `NotebookEdit`, or unrestricted `Bash`.**
- Body includes an "Interview pattern" subsection telling the reviewer
  agent to ask clarifying questions BEFORE reporting findings when intent
  is ambiguous.
- Body includes an explicit must-report-vs-skip taxonomy distinguishing the
  categories the reviewer always reports (bugs, security, convention
  violations, breaking changes, migration safety) from the categories it
  always skips (formatting, naming bikeshed, etc.).
- Body includes interacting-vs-independent bundling guidance with a
  heuristic for telling them apart.
- Body includes at least 2 concrete input/output examples in the format the
  command produces.
- The file is project-scoped (`.claude/commands/`, not
  `~/.claude/commands/`).

### Where things live

- Starter code:
  `02-author-project-scoped-review-command/starter/`
- The starter skeleton has the intro paragraph, the Phase 4 output format,
  and the Notes section pre-written. Your TODOs are the frontmatter,
  Phase 1, Phase 2, Phase 3, and the two examples in `## Examples`.

> 🖥️ *Workspace opens at* `/workspace/Configure Claude Code for a Multi-Surface Monorepo Team/02-author-project-scoped-review-command`

**Task checklist** — Work through these in order. Each names the goal, not the keystrokes.

- [ ] Write the frontmatter. Declare `description`, `argument-hint`, and an `allowed-tools` list containing only read-oriented entries. Use granular `Bash(git diff:*)`-style entries to allow read-only git operations without unlocking the full shell.
- [ ] Write Phase 1 — the interview-pattern subsection. Name at least three concrete trigger conditions where the reviewer should ask clarifying questions instead of reporting findings (dependency changes, public-API shape changes, refactors without test changes, or multi-surface diffs are all good candidates).
- [ ] Write Phase 2 — the must-report taxonomy and the skip list. Each category should be a one-line description so the reviewer knows what fits.
- [ ] Write Phase 3 — the interacting-vs-independent bundling guidance. Include a one-line heuristic ("if fixing A changes the code B references, they are interacting").
- [ ] Write Example 1 in `## Examples` — an independent finding. Show a diff with two unrelated convention violations and report each as a separate `[convention]` finding ending in a verdict.
- [ ] Write Example 2 in `## Examples` — an interacting finding. Show a diff with multiple problems that share a single fix (e.g. missing awaits + missing transaction wrapper) and bundle them into ONE `[bug]` finding.
- [ ] Run the verify command. Iterate until pytest reports 21 passed.

*On completion:* Every task complete. Run the verify command to confirm the validator agrees.

### Verify

```bash
pytest -q tests/test_us01_claude_md_hierarchy.py tests/test_us02_path_scoped_rules.py tests/test_us03_review_command.py
```

Expected: **21 passed**.

### Troubleshooting

- **Frontmatter fails to load.** Quote any value that contains a colon.
  `argument-hint: <pr-number | "HEAD~1..HEAD" | path/to/file>` is fine
  because the `<` prevents YAML mapping interpretation, but
  `argument-hint: PR number: required` parses as a nested mapping and
  breaks. Quote it.
- **Validator says my `allowed-tools` includes write-capable entries.**
  Granular `Bash(git diff:*)` is fine; bare `Bash` is not. Same for
  `Edit`, `Write`, `NotebookEdit`. The validator is strict about this on
  purpose — a "read-only" command with `Edit` in the allowlist isn't
  read-only.

### Going further (optional)

- Add a third example demonstrating a `[security]` finding (e.g. a raw SQL
  call with user input). The validator only requires 2 examples; a third
  with a different severity sharpens the format for the agent.
- Add an `Interview transcript` snippet inside the Phase 1 subsection
  showing what the reviewer should say verbatim when triggering the
  pattern.

## 7. Solution: Author the Project-Scoped /review Slash Command

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

In the last exercise, we set up the team's rules and standards. Now let's give the team a shade command, a review command. That reviews a pull request the same way, no matter who runs it. It all lives in one file in the Cloud directory commands in the review markdown file. Let's build it up piece by piece.

Right at the top of this file is the front matter, and the important part here is the list of tools this command is allowed to use. Let me add it. Notice every tool here is read only. We don't allow edit or write, and we don't allow plain bash either. Instead, we spell out exactly which git commands are okay, like git diff and git log.

The review command can look at everything, but it can never change a file or push anything. It's read only by design. Next is the interview pattern. This is the part that stops a confidently wrong review. Let me add it.

Instead of guessing the author's intent, the command asks first, take that third one, factor with no test changes. Without this, the review might flag no test coverage when the behavior was already covered upstream. It asks a question instead of committing to a wrong verdict. Now, the review criteria. This is where we get specific.

Here I've just added it. You can notice here, there's a must report list and a skip list. The must report side names real categories, like a handler returning a status shape instead of throwing an API error. Similarly, the skip side matters just as much. If the command neat picks formatting or argues about names, people stop trusting it.

Teammates running this on the same PR should land on the same word. Then we have a short rule for how to group the findings. Let me add this, and the heuristic is simple. If fixing one thing changes the code, the other thing points at, they are connected. Bundle them together, otherwise, report them separately.

The author can land each fix on its own. The last piece is the one that really makes reviews consistent. A couple of worked examples. The output format is already in the starter, so let me add the two examples here. Here, the first example shows two unrelated problems in one file, reported separately.

We have the second example that shows three problems that share a single fix, bundled into one finding, showing the command, what good output actually looks like is what keeps everyone's reviews looking the same. We've done with building this file, so let check this. Let me open the terminal and run the tests to check what we've built so far. All 21 tests passed. On top of last exercises checks.

These new ones confirm the command is read only. The interview and criteria sections are there, and we have at least two worked examples. Step back a moment. We just turned review this PR from a vague request into a repeatable team work flow. Read only by design with explicit criteria and real examples.

Everyone's review comes out the same shape. Next, we'll build a deploy check skill, which runs in a forged subagent to keep its noisy output out of your main session.

</details>

### Key Takeaways

* The `allowed-tools` block keeps the command read-only *by construction* —
  ten read-only entries, and no `Edit`, `Write`, or bare `Bash` anywhere.
* The Phase 1 interview pattern is a learned move: asking a clarifying
  question on ambiguous intent prevents the confidently-wrong review.
* The Phase 2 must-report-vs-skip taxonomy turns "be thorough" into
  repeatable output two teammates can match.
* The two worked examples are the lever that pins the *format*. Without
  them, even explicit criteria leave the agent too much room.

> 🖥️ *Workspace opens at* `/workspace/Configure Claude Code for a Multi-Surface Monorepo Team/02-author-project-scoped-review-command`

### Step-by-Step Solution

**1. Frontmatter — granular `allowed-tools`.** The frontmatter declares
`description`, `argument-hint`, and an `allowed-tools` list of ten
read-only entries: `Read`, `Grep`, `Glob`, and seven granular `Bash(...)`
forms (`git diff:*`, `git log:*`, `git show:*`, `git status:*`,
`gh pr diff:*`, `gh pr view:*`, `gh pr checks:*`). This **demonstrates the
tool-restriction half of the objective**: a project-scoped command stays
read-only by construction. If a future maintainer tries to add `Edit`, the
team's own `/review` command would catch it.

**2. Phase 1 — interview pattern.** Four concrete triggers: dependency
changes (`package.json` / `pyproject.toml` diffs), public-API or DB-column
shape changes, refactors with no test changes, and multi-surface diffs
(API + components + DB together). Each is paired with a verbatim question
the reviewer asks. The interview pattern is a *learned skill* (asking
before deciding), not a default. The concrete failure mode — a
confidently-wrong review on a covered refactor — is what makes the section
land.

**3. Phase 2 — must-report vs. skip taxonomy.** Must-report: bugs,
security, convention violations, breaking changes, migration safety, each
named with a one-line example pulled from this codebase. Skip: minor
formatting, naming bikeshed, untracked-style preferences, TODO-with-ticket.
**This is the explicit-criteria lever**: vague "be thorough" instructions
produce wildly varying output; this taxonomy pins it down.

**4. Phase 3 — interacting vs. independent bundling.** One-line heuristic:
"if fixing finding A changes the code that finding B references, they are
interacting; otherwise they are independent." Interacting findings bundle;
independent findings report sequentially.

**5. Two worked examples.** Example 1 is an independent pair (a 404 shape
AND a raw-SQL call in the same handler — different fixes, reported
separately). Example 2 is an interacting bundle (three issues on
`refundOrder`: missing awaits, no transaction wrapper, wrong ordering of
`paymentService` and DB writes — one fix changes the same three lines,
reported as one finding). **This is the concrete-examples lever**: the
agent sees what good output looks like before producing its own.

End-of-solution check:
`pytest -q tests/test_us01_claude_md_hierarchy.py tests/test_us02_path_scoped_rules.py tests/test_us03_review_command.py`
returns 21 passed. Compare your work to the full solution in
`02-author-project-scoped-review-command/solution/`.

### Common Mistakes to Avoid (Optional)

- **Bare `Bash` in `allowed-tools`.** A read-only command must use the
  granular form (`Bash(git diff:*)`). Bare `Bash` unlocks the full shell —
  a command meant for review could then write files, push to remotes, or
  run migrations.
- **"Be thorough" as a criterion.** Replace any vague instruction with a
  concrete category and an observable signal: "Flag every API handler that
  returns `{ status: 4xx }` instead of throwing `ApiError`."
- **Reporting interacting issues sequentially.** Three findings on the same
  function, each its own item, makes the author fix them one at a time and
  probably in the wrong order. Bundle them so the fix lands as a unit.
- **Reporting independent issues in one wall of text.** Five unrelated
  findings in one message is hard to triage. Sequential reporting lets the
  author land each fix as its own commit.

### ✅ Checkpoint Q2 (select all that apply)

You just authored the team's read-only `/review` command.

Which of the following are true about how the command stays consistent and safe?

- **A.** Listing only `Read`, `Grep`, `Glob`, and granular `Bash(git diff:*)`-style entries keeps the command read-only by construction.
- **B.** A must-report-vs-skip taxonomy plus two worked examples makes two teammates' reviews of the same PR line up.
- **C.** The interview pattern fires before reporting so the agent doesn't commit to a confidently-wrong verdict on ambiguous intent.
- **D.** Adding bare `Bash` to `allowed-tools` is fine as long as the body tells the agent not to write files.

## 8. Forked Skills with context: fork

### Key takeaways

- A skill is a markdown file at `.claude/skills/<name>/SKILL.md`. Unlike
  `CLAUDE.md`, which always loads, a skill is *on-demand* — you invoke it
  when you need it.
- Frontmatter requires `name` and `description`, optionally `argument-hint`
  and `allowed-tools`, plus `context: fork` for forked skills. Quote any
  value containing a colon to avoid a YAML nested-mapping error.
- `context: fork` runs the skill in a forked sub-agent. Verbose
  intermediate output stays in the fork; only the structured return value
  reaches the main session. It's the skill-layer analog of the Architect's
  Playbook *Branching Reality* pattern (`fork_session` at the session
  layer).
- Keep `allowed-tools` read-only — a pre-deployment check should never
  write files. Listing only `Read`, `Grep`, `Glob`, and granular
  `Bash(git status:*)`-style entries keeps it read-only by construction.
- The skill-vs-`CLAUDE.md` rubric is what prevents the 600-line monolith:
  on-demand + forked + task-specific → skill; always-loaded + universal →
  `CLAUDE.md`.

### A small worked example

Here's the frontmatter shape for a forked pre-deployment-check skill, and
the small, structured verdict it returns to the main session. The fork is
what keeps everything *between* invocation and verdict out of your
conversation.

```yaml
---
name: deploy-check
description: Run read-only pre-deployment validation in a forked sub-agent and report a single pass/fail summary
context: fork
argument-hint: "[target-branch] (defaults to main)"
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash(git status:*)
  - Bash(git diff:*)
  - Bash(gh pr view:*)
  - Bash(gh pr checks:*)
---
```

```yaml
verdict: pass | fail
checks:
  - name: uncommitted-changes
    status: pass | fail
    detail: <one line or empty>
  - name: migrations
    status: pass | fail
    detail: <one line or empty>
  - name: ci
    status: pass | fail | skipped
    detail: <one line or empty>
```

> 💭 **Reflection R3:** A teammate wants to add the pre-deployment check as a section in the root `CLAUDE.md` instead of writing it as a forked skill. Using the skill-vs-`CLAUDE.md` rubric (on-demand / forked / task-specific vs. always-loaded / universal), what goes wrong with the `CLAUDE.md` approach — and what specifically does `context: fork` buy you that an always-loaded section can't?
>
> *Derived answer: see "Exercise & Reflection Review" below (R3).*

## 9. Exercise: Author the Forked /deploy-check Skill

Picking up from Exercise 2: the team's `/review` slash command is in
place, PR reviews are consistent, and the agent stays read-only. Now
you'll add the `/deploy-check` skill that runs the team's pre-deployment
validation in a forked sub-agent — so its verbose output never lands in
the calling session.

### The idea in one breath

A skill is an on-demand, task-specific markdown file at
`.claude/skills/<name>/SKILL.md`. Frontmatter declares `name`,
`description`, `context`, optional `argument-hint`, and `allowed-tools`.
When `context: fork` is set, the skill runs in a forked sub-agent: only
the structured return value reaches the main session, while verbose
intermediate output (file enumeration, diff parsing, CI lookups) stays in
the fork.

The mental model that's easy to skip is the **skill-vs-CLAUDE.md decision
rubric.** Without a concrete contrast, the default failure mode is dumping
everything into `CLAUDE.md` until it's a 600-line monolith that loads on
every session. The rubric is:

- **Skill** — on-demand, forked, task-specific. Use when the workload is
  verbose, the output has no value once the summary is known, and the
  workflow is triggered by a specific need (e.g. "right before a deploy").
- **CLAUDE.md** — always-loaded, universal. Use for conventions every
  session needs to see (e.g. "tests are co-located", "throw `ApiError`
  for validation failures").

The `context: fork` rationale ties to the Architect's Playbook *Branching
Reality* pattern at a higher level: both isolate verbose work so the
parent context stays clean. `fork_session` operates at the session layer;
`context: fork` operates at the skill-invocation layer. The exam guide is
the authoritative source for the skill-frontmatter schema; the IDE LSP may
lag.

### What you'll build

A `.claude/skills/deploy-check/SKILL.md` file with frontmatter declaring
`name: deploy-check`, a description, `context: fork`, a properly-quoted
`argument-hint`, and a read-only `allowed-tools` allowlist. The body must
include a skill-vs-`CLAUDE.md` rubric, a `context: fork` rationale
(explicitly naming main-session isolation AND the Branching-Reality
analogy), three checks (each with Detect / Pass / Fail), and a
personal-customization note.

### Requirements

- Valid YAML frontmatter parseable by the validator.
- Frontmatter declares `name: deploy-check`, a `description`, and
  `context: fork`.
- Frontmatter declares `allowed-tools` containing only read-only entries
  (no `Edit`, `Write`, `NotebookEdit`, or unrestricted `Bash`).
- Body declares at least three pre-deployment checks, each naming how to
  **detect** the condition, what a **pass** looks like, and what a **fail**
  looks like.
- Body includes a rationale paragraph justifying `context: fork` that
  (a) explicitly states the goal is to keep verbose intermediate output
  OUT OF the main session/conversation, AND (b) notes that `context: fork`
  is conceptually analogous to the Architect's Playbook *Branching Reality*
  pattern but operates at the skill-invocation layer.
- Body includes a 2-3 line **skill-vs-CLAUDE.md decision rubric**
  contrasting on-demand/forked/task-specific against always-loaded/
  universal.
- Body includes a short personalization note identifying the pattern for a
  teammate who wants a stricter variant
  (`~/.claude/skills/deploy-check-strict/`).

### Where things live

- Starter code:
  `03-author-forked-deploy-check-skill/starter/`
- The starter has the intro paragraph, the Output Format section, and the
  "What this skill deliberately does not do" section pre-written. Your
  TODOs are the frontmatter, the skill-vs-`CLAUDE.md` rubric, the
  `context: fork` rationale, the three checks, and the personalization
  note.

> 🖥️ *Workspace opens at* `/workspace/Configure Claude Code for a Multi-Surface Monorepo Team/03-author-forked-deploy-check-skill`

**Task checklist** — Work through these in order. Each names the goal, not the keystrokes.

- [ ] Write the frontmatter. Declare `name: deploy-check`, a one-line `description`, `context: fork`, a quoted `argument-hint` (quote it because the value contains a colon), and a read-only `allowed-tools` allowlist (`Read`, `Grep`, `Glob`, and granular `Bash(git status:*)`-style entries).
- [ ] Write the "Why this is a skill (not a CLAUDE.md addition)" rubric. Contrast on-demand/forked/task-specific against always-loaded/universal in 2-3 lines.
- [ ] Write the "Why `context: fork`" rationale. State explicitly that the goal is to keep verbose intermediate output OUT OF the main session, and name the Branching-Reality analogy.
- [ ] Write three checks (uncommitted changes, migrations up-to-date, CI checks green are the canonical ones — substitute equivalents if you prefer). For each, name how to Detect, what Pass looks like, and what Fail looks like.
- [ ] Write the personalization note. Identify the `~/.claude/skills/deploy-check-strict/` pattern for personal variants.
- [ ] Run the verify command. Iterate until pytest reports 28 passed and the CLI prints `OK`.

*On completion:* Every task complete. Run the verify command to confirm the validator agrees.

### Verify

```bash
pytest -q tests/test_us01_claude_md_hierarchy.py tests/test_us02_path_scoped_rules.py tests/test_us03_review_command.py tests/test_us04_deploy_check_skill.py
ecommerce-team-config .
```

Expected: **28 passed** + `OK`.

### Troubleshooting

- **IDE LSP warns that `context` or `allowed-tools` is not a recognized
  skill-frontmatter key.** The current Claude Code skill-frontmatter schema
  in the LSP (2026-05) lists only `argument-hint`, `compatibility`,
  `description`, `disable-model-invocation`, `license`, `metadata`, `name`,
  `user-invokable`. The exam guide is the authoritative source for
  `context: fork` and `allowed-tools`; the LSP is lagging the product spec.
  Proceed. If the warning is blocking, a temporary workaround is to nest
  the fields under `metadata` — but the canonical exam-correct form is the
  top-level fields.
- **Frontmatter fails to load with a "nested mapping" error.** YAML treats
  a colon inside an unquoted value as a nested mapping.
  `argument-hint: <target-branch>: optional` breaks the file. Quote it:
  `argument-hint: "[target-branch] (defaults to main)"`.

### Going further (optional)

- Add a fourth check that fires when the diff exceeds a threshold (e.g.
  >500 lines without a PR description longer than 200 chars).
- Add a `metadata:` block recording the version of the deploy check, so the
  team can track which version produced a given verdict.

## 10. Solution: Author the Forked /deploy-check Skill

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

We've already given the team their rules and a shade review command. Now let's add a skill, a deploy check that runs the team's pre deploy checks. That special thing about this one is that it runs in a forged sub-agent. All of its noisy output stays out of your main conversation. It's all in one file in skill.md.

Let's build it. Right at the top here is the formatter. This is where the magic lives. Let me add it. The key line here is the context: fork.

That's what tells CLAUDE code to run this skill off to the side in its own sub-agent. Just like our review command, the tools are all read only, so no edit, no write, no plain bash. This skill can never change a file or deploy anything. On another small thing. Notice the argument hint here.

This is in quotes because its value has a colon in it. If you leave these quotes off, the file quietly breaks. Next here is a short note on why this is a skill and not just more CLAUDE.md. Let me add this. Here, the rule of thumb is simple.

If something is on demand and it spits out a lot of throwaway output, it's a skill. If it's always on, it's a universal guidance every session needs. It belongs in CLAUDE.md. These skills is what stops your CLAUDE.md from turning into a 600 line monster. Then the reason for the fork, so let me add this.

A deploy check walks the whole working tree, reads diffs runs check after check. That's a lot of output, and none of it matters once you know whether to ship. We run it in the fork and only the final verdict comes back to your main session. We then have the checks themselves. There are three checks, and for each one, we say how to detect it.

What passes and what fails. Let me add them. The three checks here are; is the working tree clean, and are the migrations in step with the code, and finally, is CI green on the pull request. Notice when something fails, it reports just enough to act on like the first few uncommented files, not a wall of output. The output format below is already in there.

A small verdict block, pass or fail plus the three checks. The tight block is the only thing that comes back from the fork. The last piece is the short note on personalizing it. Let me add this. Because this skill is project scoped, the whole team gets the same checks.

But if you want a stricter version just for yourself, you can drop a deploy check strict in your own home folder and it won't touch anyone else's set up. Now that we have built the skill completely, let me run the tests, and this time we'll run the valid data too. Let me open the terminal and run the tests and the valid data, so 28 checks pass, and now the valid data says okay, which means the core of team's configuration is complete. There's just one piece left. Step back a second.

We gave the team a deploy check that does the work, but stays out of the way. Read-only fork, and it hands back just a verdict. For the last exercise, we'll write a short decision doc on when to use plan mode, when to just execute, and when to send in explorer subagent.

</details>

### Key Takeaways

* `context: fork` runs the verbose enumeration in a sub-agent, so only the
  structured verdict block lands in the calling session's history.
* The read-only `allowed-tools` allowlist makes "this skill never modifies
  files" true *by construction*, not by author discipline.
* The skill-vs-`CLAUDE.md` rubric is what stops the next config decision
  from defaulting to "just add it to `CLAUDE.md`" until the entry point
  sprawls.
* Each of the three checks names Detect / Pass / Fail, so the verdict is
  unambiguous and the same every run.

> 🖥️ *Workspace opens at* `/workspace/Configure Claude Code for a Multi-Surface Monorepo Team/03-author-forked-deploy-check-skill`

### Step-by-Step Solution

**1. Frontmatter.** Five fields:

```yaml
name: deploy-check
description: Run read-only pre-deployment validation in a forked sub-agent and report a single pass/fail summary back to the main session
context: fork
argument-hint: "[target-branch] (defaults to main)"
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash(git status:*)
  - Bash(git diff:*)
  - Bash(git log:*)
  - Bash(git rev-parse:*)
  - Bash(git ls-files:*)
  - Bash(gh pr view:*)
  - Bash(gh pr checks:*)
```

`argument-hint` is quoted because its value contains both a `[` and
parentheses — quoting is the safe pattern for any value that could carry a
colon. `allowed-tools` is the granular form: read-only git and `gh`
operations are explicitly allowed; `Edit`, `Write`, `NotebookEdit`, and
bare `Bash` are not. **This demonstrates the skill-authoring half of the
objective.**

**2. Skill-vs-CLAUDE.md rubric.** Two contrast rows:
- **Skill** — on-demand, forked, task-specific. You only need it right
  before a deploy, and the verbose intermediate output (file lists, diff
  parsing, check traces) has no value once the summary is known.
- **CLAUDE.md** — always-loaded, universal. Conventions every session needs
  to see (e.g. "tests are co-located", "throw `ApiError` for validation
  failures").

Rule of thumb: on-demand / forked / task-specific → skill; always-loaded /
universal → `CLAUDE.md`. **This is what prevents the 600-line `CLAUDE.md`
failure mode.**

**3. `context: fork` rationale.** One paragraph naming the
main-session-isolation goal: a deploy check walks the working tree,
inspects diffs, runs enumeration passes — none of that intermediate output
has any value to the calling session once we know whether to ship. By
running in a forked sub-agent, only the structured summary returns; the
megabytes of file lists and `git status` output stay in the fork. Then the
Branching-Reality analogy: `context: fork` is the skill-invocation-layer
equivalent of the Playbook's session-level `fork_session`. **This is the
isolation-rationale half of the objective.**

**4. Three checks (each Detect / Pass / Fail).**
- *Uncommitted changes:* `git status --porcelain` returns empty → pass.
  Any output → fail; list the first 10 paths in the verdict.
- *Migrations up-to-date with code:* glob `src/db/migrations/*.sql` for
  the highest sequence; grep for new repository imports in the diff. New
  repo import without a matching migration → fail; report the orphan
  reference.
- *CI checks green on the open PR:* `gh pr view --json statusCheckRollup`
  returns all required checks as `SUCCESS` → pass. Any
  `FAILURE`/`CANCELLED`/`PENDING-on-ready` → fail; report the check names.

**5. Personalization note.** A teammate who wants a stricter variant can
create `~/.claude/skills/deploy-check-strict/` — say, one that additionally
fails when the diff is >500 lines without a long-enough PR description. The
personal variant stays on their laptop and never reaches teammates.

End-of-solution check:
`pytest -q tests/test_us01_claude_md_hierarchy.py tests/test_us02_path_scoped_rules.py tests/test_us03_review_command.py tests/test_us04_deploy_check_skill.py`
returns 28 passed; `ecommerce-team-config .` prints `OK`. Compare your work
to the full solution in
`03-author-forked-deploy-check-skill/solution/`.

### Common Mistakes to Avoid (Optional)

- **Citing the Architect's Playbook as the source for `context: fork`.**
  The Playbook documents *Branching Reality* at the session layer
  (`fork_session`); the skill-frontmatter `context: fork` is a real,
  documented Claude Code feature — a top-level SKILL.md frontmatter field
  (alongside `agent:` and `allowed-tools`) in the official Claude Code
  skills docs, also summarized in the exam guide. Cite both — Playbook for
  the pattern analogy, the skills docs for the schema — but don't claim the
  Playbook documents `context: fork` directly.
- **Dumping a 600-line `CLAUDE.md`.** Anything on-demand and verbose
  belongs in a skill, not in `CLAUDE.md`. The rubric is what keeps the
  entry point scannable.
- **Bare `Bash` in `allowed-tools`.** Same trap as the `/review` command —
  a read-only skill must use the granular form.
- **Unquoted `argument-hint` containing a colon.** YAML interprets it as a
  nested mapping and breaks the file. Quote anything with a colon in the
  value.

### ✅ Checkpoint Q3 (select all that apply)

You just authored the forked `/deploy-check` skill.

Which of the following are true about why it's built as a forked skill rather than a `CLAUDE.md` section?

- **A.** `context: fork` keeps the verbose enumeration (file lists, diff parsing, CI lookups) in the sub-agent, so only the structured verdict reaches the main session.
- **B.** A read-only `allowed-tools` allowlist makes "never modifies files" true by construction, not by trusting the author.
- **C.** A pre-deployment check is on-demand, verbose, and only matters right before a deploy — the textbook case for a skill over an always-loaded `CLAUDE.md` section.
- **D.** The Architect's Playbook documents `context: fork` directly, so it's the authoritative source for the skill-frontmatter schema.

## 11. Plan Mode and the Explore Sub-Agent

### Key takeaways

- **Plan mode** investigates and proposes before changing anything. Use it
  for large-scale, multi-file, or architecturally-debatable changes. Its
  value is *preventing costly rework*.
- **Direct execution** edits immediately. Use it for simple, well-scoped
  changes — the bar is that you already know what the diff looks like
  before invoking Claude.
- **The Explore sub-agent** isolates verbose discovery ("where is this
  called?"). Only a structured summary returns; the file enumeration stays
  in the sub-agent. The **scratchpad pattern** writes findings to a file
  (e.g. `tmp/refund-callsites.md`) so the inventory survives the session.
- **The combined workflow** uses plan mode for the discovery part (where
  you don't yet know the scope) and direct execution for the mechanical
  part (once the scope is known) — like the `findById` → `getById` rename.
- The framing comes from the Knight-Webb anchor talk, *"SWE Is Becoming
  Plan and Review"*, cited via the **Module 8 curriculum doc's anchor-talks
  table** — NOT the Architect's Playbook, which has zero plan-mode content.

### A small worked example

Here's the skeleton of the decision doc you'll author in the next
exercise. Notice the citation lives right at the top — and notice where
it's sourced from.

```markdown
# Plan mode vs. direct execution — team decision guide

> Anchor talk: Knight-Webb, "SWE Is Becoming Plan and Review."
> Cited in the Module 8 curriculum doc's anchor-talks table as the framing
> for this decision. (Not in the Architect's Playbook — it has no
> plan-mode content.)

## 1. Plan mode — <multi-file restructuring example>
## 2. Direct execution — <one-function example>
## 3. Explore sub-agent — <discovery example + scratchpad pattern>
## 4. Combined workflow — <investigate-then-mechanical example>
```

> 💭 **Reflection R4:** A teammate treats the choice as binary — plan mode for big tasks, direct execution for small ones. The `ordersRepo.findById` → `getById` rename doesn't fit either box cleanly. Which mode (or combination) fits it, and what does that reveal about choosing on the *shape* of a problem rather than its size?
>
> *Derived answer: see "Exercise & Reflection Review" below (R4).*

## 12. Exercise: Document the Plan-Mode vs Direct-Execution vs Explore Decision Framework

Picking up from Exercise 3: the team's `/deploy-check` skill is in place,
pre-deployment validation runs in a forked sub-agent, and you get a clean
verdict back. The last piece is a decision doc that tells teammates when to
use plan mode, direct execution, the Explore sub-agent, or the combined
workflow on the kinds of tasks they hit every day.

### The idea in one breath

Each mode is for a *shape* of problem, not a *size*. Plan mode prevents
costly rework on large-scale, multi-file, or architecturally-debatable
changes by investigating and proposing before editing. Direct execution is
right when you can describe the change in one sentence and predict the
diff. The Explore sub-agent isolates verbose discovery output — it returns
a structured summary while the file enumeration stays in the sub-agent —
and uses the scratchpad pattern so the inventory survives the main
session's context window. The combined workflow uses plan mode for the
discovery part of a task (where you don't yet know the full scope) and
direct execution for the mechanical part once the scope is clear.

The mental model that's hard to internalize: the combined workflow is the
most subtle of the four. It's tempting to see plan mode and direct
execution as binary and miss that the right move for a rename like
`ordersRepo.findById` → `getById` is plan mode to *find* the call sites
(catching any dynamic references grep would miss), then direct execution to
apply the rename now that the list is known. That rename is the anchor
example for the combined-workflow lever.

One citation note, and it's load-bearing. The Knight-Webb anchor talk,
*"SWE Is Becoming Plan and Review"*, frames the decision — and it lives in
the **Module 8 curriculum doc's anchor-talks table**, NOT in the
Architect's Playbook. The Playbook contains zero plan-mode content. Citing
the Playbook for plan mode would be a fabrication the validator (and a
careful reviewer) would catch.

### What you'll build

A `docs/plan-mode-vs-direct-execution.md` decision doc with a Knight-Webb
citation, four worked examples (plan mode / direct execution / Explore
sub-agent / combined workflow), and a quick-reference table.

### Requirements

- File exists at `docs/plan-mode-vs-direct-execution.md`.
- Includes a citation of the Knight-Webb *"SWE Is Becoming Plan and
  Review"* anchor talk, sourced via the **Module 8 curriculum doc's
  anchor-talks table** (NOT the Architect's Playbook).
- Includes a "plan mode" example: a restructuring task touching at least 3
  files (e.g. extracting a shared cart-state hook used by `Cart.tsx`,
  `Checkout.tsx`, and `MiniCart.tsx`) with reasoning mapped to Task 3.4
  knowledge ("large-scale changes, multiple valid approaches, architectural
  decisions, multi-file modifications") **and explicitly citing "prevent
  costly rework"** (or equivalent) as the value of planning before
  committing.
- Includes a "direct execution" example: a well-scoped change targeting one
  function (e.g. adding a `min: 0` validation to one quantity field in
  `src/api/orders/handler.ts`) with reasoning mapped to Task 3.4 knowledge
  ("simple, well-scoped changes").
- Includes an "Explore subagent" example: a discovery task (e.g. "find
  every place we call `processRefund`") with reasoning mapped to Task 3.4
  knowledge ("isolating verbose discovery output and returning summaries to
  preserve main conversation context"). **Must also reference the
  scratchpad pattern** — the discovery agent writes findings to a scratchpad
  file so they survive the main session's context window.
- Includes a "combined workflow" example demonstrating plan mode for
  investigation followed by direct execution for implementation on a single
  task (e.g. plan a small repository-pattern rename, then execute it
  directly).
- Every backtick-wrapped file path in the doc must resolve to a file that
  exists in the scaffold (no fabricated references).

### Where things live

- Starter code:
  `04-plan-mode-and-explore-decision-doc/starter/`
- The starter has the intro paragraph, the four section dividers, and the
  Quick Reference table pre-written. Your TODOs are the Knight-Webb citation
  and the four worked examples.
- The Module 8 curriculum doc's anchor-talks table is the authoritative
  source for the Knight-Webb citation.

> 🖥️ *Workspace opens at* `/workspace/Configure Claude Code for a Multi-Surface Monorepo Team/04-plan-mode-and-explore-decision-doc`

**Task checklist** — Work through these in order. Each names the goal, not the keystrokes.

- [ ] Write the Knight-Webb citation block. Cite *"SWE Is Becoming Plan and Review"* and explicitly source it via the **Module 8 curriculum doc's anchor-talks table**.
- [ ] Write Section 1 — the plan-mode example. Touch at least 3 files. Map the reasoning to Task 3.4 vocabulary. Explicitly say "prevent costly rework" (or equivalent).
- [ ] Write Section 2 — the direct-execution example. Target one function. Map the reasoning to Task 3.4 vocabulary. Convey the bar: "if you can describe the change in one sentence and predict the patch, skip planning."
- [ ] Write Section 3 — the Explore sub-agent example. Use a real discovery task in this scaffold. Map the reasoning to Task 3.4 vocabulary. Reference the scratchpad pattern by name.
- [ ] Write Section 4 — the combined-workflow example. A real change where investigation should precede mechanical edits (the `findById` → `getById` rename in `src/db/orders.ts` is the natural anchor). Map the reasoning to Task 3.4 vocabulary.
- [ ] Run the verify command. Iterate until pytest reports 35 passed and the CLI prints `OK`.

*On completion:* Every task complete. Run the verify command to confirm the validator agrees.

### Verify

```bash
pytest -q && ecommerce-team-config .
```

Expected: **35 passed** + `OK`.

### Troubleshooting

- **Validator says my doc cites a file path that doesn't exist.** Backtick
  form (`src/hooks/`) requires the file to exist in the scaffold. For
  hypothetical or future-state paths, use prose form (no backticks): "into
  a new file under src/hooks/."

### Going further (optional)

- Add a fifth example showing the wrong choice for each shape (e.g.
  plan-moding a one-line fix, direct-executing a multi-file refactor) and
  what specifically went wrong.
- Add a section linking the four shapes to the team's `/review` and
  `/deploy-check` workflows, so a teammate can map "I'm about to deploy" →
  "I'm about to review" → "what mode am I in?" automatically.

## 13. Solution: Document the Plan-Mode vs Direct-Execution vs Explore Decision Framework

<details><summary>🎬 Video transcript (auto-generated captions, lightly cleaned)</summary>

We've already built the Team's rules, the review command, and the deploy check skill. For this last piece, we're not writing configure at all. We're writing a short decision doc, and it answers a question every developer hits. When should I use plan mode? When should I just let Cloud execute, and when should I send in Explore sub-agent?

It lifts in the docs folders plan mode versus direct execution markdown file. Let's fill this in. Near the top, there is a citation for the dock that frames this whole idea. Let me add this. One thing to get right here, this stock lives in the Module eight curriculum, not in the architect's playbook.

The playbook has nothing on plan mode. Citing it would just be wrong. The first example here is when plan mode really earns its keep. Let me add this. Here, let's say we want to pull a shade use card hook out of three components that all duplicate the same logic.

Three files change, and there are real design choices, like what the shape the hooks API should be, so we plan first and avoid having to redo it later. Notice the hooks folder here is in plain words, not bats because that file doesn't exist yet. The second example is just the opposite case. Let me add this. Here, we're just adding a mint check to one function.

A client can't send a negative quantity, one function, one rule, no design debate. The bar is simple. If you can describe the change in one sentence and already picture the diff, then skip planning and just do it. The third is when you need an inventory, not a fix. Let me add this.

Here, let's say Finance asks where we call process refund. Finding the answer means opening a lot of files and reading around each one, and none of that clutter is worth keeping in your main session. We send the Explore sub agent and it comes back with just the list. It even writes its notes to a scratch pad file, the inventory survives for the next question, and we then have the fourth that shows the two modes working together. Let me add this.

Here, let's say we want to rename a database function. But we don't know yet every place it's called or whether any of them are dynamic. Plan mode investigates first and proposes the full set of changes. We approve it, and then direct execution makes the mechanical rename and runs the tests. Plan to find the scope, then execute, to do the work.

Let's run the full check now because this is the last piece, and we can run all the tests and the valid datum. All 35 checks have passed and the validator says. That means the whole team configuration is now complete and matches the reference. Let's take a step back and look at the whole thing. The team now has one shared setup, standards and rules that load on their own, a review command, everyone runs the same way, a forged deploy check that stays out of the way and a decision dock for how to approach a task.

That's the module. You've built the kind of configuration a senior engineer would normally spend a week assembling. Nice work.

</details>

### Key Takeaways

* Naming the four shapes is what lets the team converge — a junior engineer
  recognizes "multi-file with design debate" as plan mode instead of
  guessing; a senior stops wasting time planning a one-line fix.
* The Knight-Webb citation is sourced from the Module 8 curriculum's
  anchor-talks table, *not* the Architect's Playbook. Source attribution is
  part of getting it right.
* The Explore sub-agent and plan mode solve *different* problems —
  isolate-verbose-discovery vs. propose-before-edit. The scratchpad pattern
  is what makes a discovery survive the session.
* The combined workflow is the closer: plan to investigate, direct-execute
  to apply. The modes compose for real tasks, not toy ones.

> 🖥️ *Workspace opens at* `/workspace/Configure Claude Code for a Multi-Surface Monorepo Team/04-plan-mode-and-explore-decision-doc`

### Step-by-Step Solution

**1. Knight-Webb citation.** A short blockquote near the top: *"Anchor
talk: Knight-Webb, 'SWE Is Becoming Plan and Review.' Cited in the Module 8
curriculum's anchor-talks table as the framing for this decision."* The
source attribution matters — this talk lives in the curriculum doc's
anchor-talks table, NOT in the Architect's Playbook. **This demonstrates
the framing half of the objective**: plan mode isn't a generic technique,
it's a decision framework with a named anchor.

**2. Section 1 — plan mode.** Three components currently duplicate the
cart-state pattern: `src/components/Cart/Cart.tsx`,
`src/components/Checkout/Checkout.tsx`,
`src/components/MiniCart/MiniCart.tsx`. The example walks through what the
agent reads and how it proposes one hook shape with justification. The
"prevent costly rework" phrasing is explicit: if you direct-executed and
the chosen API didn't suit `MiniCart`'s lighter needs, you'd refactor
twice. **This is the plan-mode half of the objective.**

**3. Section 2 — direct execution.** One function (`handle` in
`src/api/orders/handler.ts`) gets a `min: 0` validation. The reasoning maps
to "simple, well-scoped changes." The bar at the end: "I already know what
the diff looks like before invoking Claude. If you can describe the change
in one sentence and predict the patch, skip planning." **This is the
direct-execution half of the objective.**

**4. Section 3 — Explore sub-agent.** Finance asks where the codebase
initiates a refund ahead of a payment-provider migration. The naive answer
(`grep -R processRefund src/` in the main session) works, but the
*exploration around the answer* — file opens, surrounding-context reads,
test-file checks — has no value once the inventory is in hand and crowds
the context window. The Explore sub-agent isolates that verbose discovery
and returns a structured summary. The **scratchpad pattern** is named
explicitly: the agent writes findings to `tmp/refund-callsites.md` so the
inventory survives the main session's context window. **This is the
Explore-isolation half of the objective.**

**5. Section 4 — combined workflow.** Rename `ordersRepo.findById` →
`ordersRepo.getById` in `src/db/orders.ts`. Plan mode answers the
investigation question ("are any of the call sites dynamic?"). Once the
plan returns "4 files, all static," approve and direct-execute the rename.
The three-step flow (plan → approve → execute) is what makes the combined
workflow concrete. **This closes the loop — the modes compose for real
tasks.**

End-of-solution check: `pytest -q` returns 35 passed; `ecommerce-team-config .`
prints `OK`. Compare your work to the full solution in
`04-plan-mode-and-explore-decision-doc/solution/`
— this is also the complete project module reference state.

### Common Mistakes to Avoid (Optional)

- **Citing the Architect's Playbook as the source for the Knight-Webb
  anchor talk.** The talk lives in the Module 8 curriculum doc's
  anchor-talks table. The Playbook contains zero plan-mode content; citing
  it for plan-mode framing would be a fabrication.
- **Putting hypothetical file paths in backticks.** Backtick form
  (`src/hooks/`) requires the file to exist in the scaffold. For paths that
  don't yet exist — the extraction target of a plan-mode example, say — use
  prose form ("into a new file under src/hooks/") so the validator doesn't
  flag a dangling reference.
- **Treating combined workflow as "plan mode for big tasks, direct
  execution for small tasks."** That misses the point. Combined workflow is
  for tasks where the *investigation* needs plan mode (you don't know the
  full scope yet) and the *execution* doesn't (once you know it, the edit is
  mechanical). The `findById` → `getById` rename is the canonical anchor.
- **Conflating the Explore sub-agent with plan mode.** They solve different
  problems — propose-before-edit vs. isolate-verbose-discovery. A task can
  need one, the other, both (combined workflow), or neither (direct
  execution).

### ✅ Checkpoint Q4 (select all that apply)

You just wrote the team's decision doc naming four shapes of work.

Which of the following are true about the framework and how it's documented?

- **A.** The combined workflow uses plan mode to find the call sites and direct execution to apply the rename once the list is known.
- **B.** The Explore sub-agent isolates verbose discovery and uses the scratchpad pattern so the inventory survives the session.
- **C.** The Knight-Webb anchor talk should be cited from the Architect's Playbook, the authoritative source for plan-mode content.
- **D.** Plan mode's value on a multi-file, multiple-valid-approach change is preventing costly rework by proposing before committing.

## 14. Configuration Foundations Review

In this lesson, we learned how to:

* Compose modular Claude Code configuration for a team monorepo — a `CLAUDE.md` hierarchy with `@`-imported standards and path-scoped `.claude/rules/` files whose globs can cross-cut directory trees
* Author a project-scoped slash command with read-only `allowed-tools` and the four iterative-refinement levers — explicit criteria, worked I/O examples, an interview pattern, and interacting-vs-independent bundling
* Author a forked skill with `context: fork` and read-only `allowed-tools` so verbose pre-deployment output stays out of the main session
* Document a decision framework for plan mode, direct execution, and the Explore sub-agent, choosing the mode by the *shape* of the task and citing sources correctly

You now have a version-controlled configuration the whole team picks up on clone, and a clear sense of why each piece — the hierarchy, the command, the forked skill, the decision doc — lives where it does. Check your understanding with the four questions below.

### ✅ Checkpoint Q5 (choose one)

A teammate is setting up the team's path-scoped rules and writes this frontmatter for the test rule:

```yaml
---
description: Conventions for test files
paths:
  - "*.test.tsx"
  - "*.test.ts"
---
```

They report that the React rule and the test rule never both fire on `src/components/Cart/Cart.test.tsx`. The kept conventions in the body are fine. Which statement is most accurate?

- **A.** The globs are missing the `**/` prefix, so they only match test files at the repo root and never the co-located one under `src/components/`.
- **B.** A file can only ever match one rule at a time, so the cross-cut the teammate wants is impossible by design.
- **C.** Test conventions belong in the always-loaded `CLAUDE.md`, not in a path-scoped rule, so the rule never loads.
- **D.** The `description` field is required to be unique across rule files, and a duplicate is suppressing the rule.

### ✅ Checkpoint Q6 (choose one)

Two engineers ship the team's `/review` command. They differ in one detail of the frontmatter `allowed-tools`:

**Engineer A:** lists `Read`, `Grep`, `Glob`, and granular `Bash(git diff:*)`, `Bash(gh pr view:*)` entries.

**Engineer B:** lists the same entries plus a bare `Bash` "so the command can run whatever git subcommand it needs."

Both bodies are identical — same taxonomy, same examples, same interview pattern. Why is Engineer A's command the correct one?

- **A.** Engineer A's command is read-only by construction; Engineer B's bare `Bash` unlocks the full shell, so the "review" command could write files or push to a remote.
- **B.** Both are equally safe — the body never instructs the command to write anything, so bare `Bash` makes no practical difference.
- **C.** Engineer B's command is better because bare `Bash` lets it run more git subcommands, making reviews more thorough.
- **D.** The difference is only stylistic; the validator treats bare `Bash` and `Bash(git diff:*)` identically.

### ✅ Checkpoint Q7 (choose one)

A teammate proposes moving the pre-deployment check out of its forked skill and into a `## Pre-deploy checklist` section of the root `CLAUDE.md`, arguing "it's one less file, and everyone sees it automatically."

The check walks the working tree, parses diffs, and queries CI before returning a pass/fail verdict. What is the most accurate response?

- **A.** The teammate is right — fewer files is simpler, and an always-loaded checklist means nobody forgets to run it.
- **B.** It belongs in a forked skill — it's on-demand and verbose, and `context: fork` keeps its intermediate output out of the main session, which a `CLAUDE.md` section cannot do.
- **C.** Either location works identically; `context: fork` and an always-loaded section produce the same effect on the conversation.
- **D.** It belongs in `CLAUDE.md`, but only if the section is under 50 lines so it doesn't bloat the entry point.

### ✅ Checkpoint Q8 (choose one)

A new engineer needs to rename `ordersRepo.findById` to `ordersRepo.getById` across the codebase. They don't yet know every call site, and some references might be dynamic (built from a string), which a plain `grep` would miss. The rename itself, once the sites are known, is mechanical.

Which approach best fits this task, and why?

- **A.** Direct execution — it's just a rename, so predict the diff and apply it immediately.
- **B.** Combined workflow — plan mode to find every call site (catching dynamic references), then direct execution to apply the mechanical rename once the list is known.
- **C.** The Explore sub-agent alone — it isolates verbose discovery, and discovery is all this task needs.
- **D.** Plan mode alone — investigate and propose, then leave the rename for a follow-up task.

That's the full configuration — the `CLAUDE.md` hierarchy, the `/review`
command, the forked `/deploy-check` skill, and the decision doc — built,
tested, and version-controlled. You can carry this same pattern into any
team adopting Claude Code: compose standards modularly, scope rules to the
files they apply to, standardize workflows as read-only commands and forked
skills, and name the decision framework so the whole team converges on the
right mode for each shape of work.

---

## Exercise & Reflection Review

*Study notes written for this kit. They explain the exercises step by step, give the reasoning behind each design choice, list the pitfalls, and offer **derived** answers to the reflection prompts (the course gives no official answers for reflections).*

This lesson is a **cumulative 4-exercise build**. You write configuration, not algorithms. A Python validator (`ecommerce-team-config`) plus **35 tests** certify each piece (13 → 21 → 28 → 35). It is **System 3 of the final project**.

**The scenario:** a 12-person retail team, one monorepo (React frontend, Node API, Postgres, co-located tests).

### Where each piece lives, and why there

| Artifact | Path | Loads | Why this location |
|---|---|---|---|
| Root context | `./CLAUDE.md` (< 200 lines) | Always, for every teammate (version-controlled) | Universal conventions only |
| Shared standards | `.claude/standards/*.md` pulled in with `@`-imports | Always (through the import) | Keeps the entry point short: 48 lines instead of 800 |
| Path-scoped rules | `.claude/rules/*.md` with a `paths:` glob | **Only when Claude edits a matching file** | Per-surface conventions; globs can cut across directories |
| Slash command | `.claude/commands/review.md` | When you type `/review` | A standardized team workflow |
| Forked skill | `.claude/skills/deploy-check/SKILL.md` + `context: fork` | On demand, **in a sub-agent** | Verbose work stays out of the main session |
| Decision doc | `docs/plan-mode-vs-direct-execution.md` | Read by humans | Shared vocabulary for choosing a mode |
| Personal | `~/.claude/...` | Only on your machine | **Never shared** with teammates |

---

### Exercise 1: Compose the modular configuration (13 tests)

**What to write**

1. **A scope-distinction table** in `CLAUDE.md`:

   | Scope | Path | Shared? | Example |
   |---|---|---|---|
   | Project | `./CLAUDE.md`, `.claude/` | ✅ via git | "Throw `ApiError` for validation failures" |
   | User | `~/.claude/` | ❌ **NOT shared via version control** | Preferred commit-message style |
   | Directory | `src/api/CLAUDE.md` | ✅ via git, narrower scope | Subtree-only notes |

2. **An import block.** One bare directive per line: `@.claude/standards/frontend.md` (also `api.md`, `database.md`, `testing.md`). The `@` comes **immediately** before the path, with no `import` keyword and no space. A Markdown link `[x](path)` renders but **does not import**. A leading bullet (`- @path`) is fine. Every path must resolve.
3. **A `/memory` troubleshooting one-liner.** `/memory` shows which configuration files actually loaded, so it's the first diagnostic to reach for.
4. **`.claude/rules/api.md`** with `paths: ["src/api/**/*"]` and at least one concrete convention (handler signature, `ApiError` throwing, repository-import boundary).
5. **`.claude/rules/tests.md`** with `paths: ["**/*.test.tsx", "**/*.test.ts"]` and at least one concrete convention (assertion style, no snapshot tests, test-data builders).

**The matching matrix the tests check**

| File | `react.md` | `api.md` | `tests.md` |
|---|---|---|---|
| `src/components/Cart/Cart.tsx` | ✅ | ❌ | ❌ |
| `src/api/orders/handler.ts` | ❌ | ✅ | ❌ |
| `src/components/Cart/Cart.test.tsx` | ✅ | ❌ | ✅ **(the cross-cut)** |

**Derived answer — Reflection R1.** A path-scoped rule can **cut across directory trees**. A directory `CLAUDE.md` applies to one subtree, but the glob `**/*.test.tsx` matches test files *everywhere*. The concrete case is `src/components/Cart/Cart.test.tsx`, which picks up **both** the React rule and the test rule at once. "Test files everywhere" can't be expressed with directory-scoped files short of copying the convention into every folder.

**Traps:** `paths: src/components/**/*` written as a bare string instead of a YAML **list**; `*.test.tsx` without the `**/` prefix (matches only at the repo root); team standards placed in `~/.claude/`; dangling `@` paths.

---

### Exercise 2: The project-scoped `/review` slash command (21 tests)

**Frontmatter: read-only by construction**

```yaml
---
description: Run the team's PR review checklist against a pull request or local diff
argument-hint: <pr-number | "HEAD~1..HEAD" | path/to/file>
allowed-tools: [Read, Grep, Glob, "Bash(git diff:*)", "Bash(git log:*)", "Bash(git show:*)",
  "Bash(git status:*)", "Bash(gh pr diff:*)", "Bash(gh pr view:*)", "Bash(gh pr checks:*)"]
---
```

The solution lists ten entries. **Anything not on the list is denied for the duration of the command.** `Bash(git diff:*)` allows any `git diff` but not `git commit` or `git push`. **Bare `Bash`, `Edit`, `Write`, and `NotebookEdit` are forbidden.** A body instruction like "don't write files" is *not* a safety control; only the allowlist is (Checkpoint Q6).

**The four iterative-refinement levers (the body)**

| Lever | What you write | Failure without it |
|---|---|---|
| **Explicit criteria** | Must-report: bugs, security, convention violations, breaking changes, migration safety. Skip: minor formatting, naming bikeshed, untracked style preferences, TODO-with-ticket | "Be thorough" gives a different review every run |
| **2 worked I/O examples** | Ex. 1 *independent*: a 404 shape plus a raw-SQL call reported as two `[convention]` findings. Ex. 2 *interacting*: `refundOrder` missing awaits, no transaction, and wrong write order bundled as **one** `[bug]` | Criteria alone still leave the output format loose |
| **Interview pattern** (Phase 1) | Triggers: dependency changes, public-API or DB-column shape changes, refactors with no test changes, multi-surface diffs. Each has a verbatim question | A confidently wrong "needs tests" verdict on behavior that's already covered |
| **Bundling heuristic** (Phase 3) | "If fixing A changes the code B references, they're interacting." Interacting findings are **bundled**; independent ones are reported **sequentially** | Fixes land piecemeal and in the wrong order, or as an untriageable wall of text |

**Derived answer — Reflection R2.** "Be thorough" leaves each run to decide *what counts*, so two teammates get two different reviews. A named must-report and skip taxonomy fixes **what** gets reported. The two worked examples fix **how** it's reported (format, tags, bundling, verdict line), because the agent sees good output before producing its own. Criteria pin the content and examples pin the shape. You need both for reviews to line up.

**YAML trap:** `argument-hint: PR number: required` parses as a nested mapping. **Quote any value containing a colon.**

---

### Exercise 3: The forked `/deploy-check` skill (28 tests + `OK`)

**Frontmatter (5 fields):** `name: deploy-check`, `description`, **`context: fork`**, a **quoted** `argument-hint: "[target-branch] (defaults to main)"`, and a read-only `allowed-tools` (Read, Grep, Glob, plus granular `git status / diff / log / rev-parse / ls-files` and `gh pr view / checks`).

**The body has four required parts**

1. **The skill-vs-CLAUDE.md rubric:** *on-demand / forked / task-specific → skill; always-loaded / universal → `CLAUDE.md`.* It prevents the 600-line `CLAUDE.md`.
2. **The `context: fork` rationale:** (a) keep the verbose intermediate output (file lists, diff parsing, CI lookups) **out of the main session**, so only the structured verdict returns; (b) it's the **skill-invocation-layer analog** of the Architect's Playbook *Branching Reality* pattern (`fork_session` at the session layer).
3. **Three checks, each with Detect / Pass / Fail:**

   | Check | Detect | Pass | Fail |
   |---|---|---|---|
   | Uncommitted changes | `git status --porcelain` | Empty | Any output (list the first 10 paths) |
   | Migrations up to date | Glob `src/db/migrations/*.sql` for the highest sequence; grep the diff for new repository imports | Every new repo import has a migration | Orphan reference (report it) |
   | CI green | `gh pr view --json statusCheckRollup` | All required checks `SUCCESS` | `FAILURE` / `CANCELLED` / `PENDING`-on-ready (report the names) |

4. **A personalization note:** stricter personal variants go in `~/.claude/skills/deploy-check-strict/`, which never reaches teammates.

**Output contract:** a small YAML verdict, `verdict: pass|fail` plus `checks[]` with `name`, `status`, and `detail`.

**Derived answer — Reflection R3.** As a `CLAUDE.md` section, the checklist is **paid for on every session** even though it's needed only before a deploy, and when it runs, all the tree walks, diffs, and CI output **land in the main conversation** and crowd the context. `context: fork` buys **isolation**: the verbose work happens in a sub-agent and only the compact verdict comes back. An always-loaded section can't do that (Checkpoint Q7).

**Source-attribution trap:** don't claim the Playbook documents `context: fork`. The Playbook gives the *pattern analogy*. The Claude Code skills docs and exam guide give the *schema*. **IDE LSP warning:** the LSP schema (as of 2026-05) may flag `context` or `allowed-tools` as unknown keys. The course says to proceed, because the top-level fields are the exam-correct form.

---

### Exercise 4: The plan-mode / direct / Explore decision doc (35 tests + `OK`)

**Choose by the shape of the work, not its size**

| Mode | Shape | Anchor example in this repo | The rationale to state |
|---|---|---|---|
| **Plan mode** | Large-scale, multi-file, several valid approaches, architectural | Extract a shared cart-state hook from `Cart.tsx`, `Checkout.tsx`, `MiniCart.tsx` | **Prevents costly rework.** The wrong hook API for `MiniCart` would mean refactoring twice |
| **Direct execution** | Simple, well scoped, one function | Add `min: 0` validation in `handle` in `src/api/orders/handler.ts` | "If you can describe the change in one sentence and predict the patch, skip planning" |
| **Explore sub-agent** | Verbose discovery | "Where do we call `processRefund`?" | Isolates the discovery output and returns a summary. **Scratchpad pattern:** write findings to `tmp/refund-callsites.md` so they survive the session |
| **Combined workflow** | Unknown scope, then a mechanical edit | Rename `ordersRepo.findById` → `getById` in `src/db/orders.ts` | Plan to find every call site (catch dynamic references grep would miss) → approve → direct-execute |

**Derived answer — Reflection R4.** The rename is "small" (mechanical) but has **unknown scope**: dynamic string-built references could hide from grep. Neither box fits alone. Direct execution risks an incomplete rename, and plan mode alone leaves the work undone. The right answer is the **combined workflow**: plan → "4 files, all static" → approve → execute. The lesson is that the deciding variable is the **shape**: do you know the diff yet, and is the approach debatable?

**Citation rule.** Cite Knight-Webb, *"SWE Is Becoming Plan and Review"*, **through the Module 8 curriculum doc's anchor-talks table**, NOT the Architect's Playbook (which has no plan-mode content). **Path rule:** backticked paths must exist in the scaffold. Write hypothetical paths in plain prose ("a new file under src/hooks/").

> 📌 **Certification link:** this lesson explicitly maps to the exam guide's **Task 3.4** vocabulary ("large-scale changes, multiple valid approaches, architectural decisions, multi-file modifications"; "isolating verbose discovery output…") and calls the exam guide "the authoritative source" for the skill frontmatter schema. If you're preparing for the Claude Certified Architect exam, this lesson lines up directly with it.

---

## Answer Key

**Status: OFFICIAL.** Taken from the `is_correct` flags in the course's quiz data. Letters match the option order shown above.

| # | Page | Type | Answer | Correct option text |
|---|---|---|---|---|
| Q1 | Solution: Compose Modular Claude Code Configuration | Multi-select | **A, B** | A test file at `src/components/Cart/Cart.test.tsx` is matched by both `react.md` and `tests.md` at once. / Using `@`-imports to pull in standards keeps the always-loaded entry point scannable instead of an 800-line monolith. |
| Q2 | Solution: Author the Project-Scoped /review Slash Command | Multi-select | **A, B, C** | Listing only `Read`, `Grep`, `Glob`, and granular `Bash(git diff:*)`-style entries keeps the command read-only by construction. / A must-report-vs-skip taxonomy plus two worked examples makes two teammates' reviews of the same PR line up. / The interview pattern fires before reporting so the agent doesn't commit to a confidently-wrong verdict on ambiguous intent. |
| Q3 | Solution: Author the Forked /deploy-check Skill | Multi-select | **A, B, C** | `context: fork` keeps the verbose enumeration (file lists, diff parsing, CI lookups) in the sub-agent, so only the structured verdict reaches the main session. / A read-only `allowed-tools` allowlist makes "never modifies files" true by construction, not by trusting the author. / A pre-deployment check is on-demand, verbose, and only matters right before a deploy — the textbook case for a skill over an always-loaded `CLAUDE.md` section. |
| Q4 | Solution: Document the Plan-Mode vs Direct-Execution vs Explore Decision Framework | Multi-select | **A, B, D** | The combined workflow uses plan mode to find the call sites and direct execution to apply the rename once the list is known. / The Explore sub-agent isolates verbose discovery and uses the scratchpad pattern so the inventory survives the session. / Plan mode's value on a multi-file, multiple-valid-approach change is preventing costly rework by proposing before committing. |
| Q5 | Configuration Foundations Review | Single | **A** | The globs are missing the `**/` prefix, so they only match test files at the repo root and never the co-located one under `src/components/`. |
| Q6 | Configuration Foundations Review | Single | **A** | Engineer A's command is read-only by construction; Engineer B's bare `Bash` unlocks the full shell, so the "review" command could write files or push to a remote. |
| Q7 | Configuration Foundations Review | Single | **B** | It belongs in a forked skill — it's on-demand and verbose, and `context: fork` keeps its intermediate output out of the main session, which a `CLAUDE.md` section cannot do. |
| Q8 | Configuration Foundations Review | Single | **B** | Combined workflow — plan mode to find every call site (catching dynamic references), then direct execution to apply the mechanical rename once the list is known. |

### Feedback for every option (official)

**Q1** — You just composed the team's `CLAUDE.md` hierarchy with `@`-imports and path-scoped rules.  Which of the following are true about why this configuration is shaped the way it is?
- ✅ **A.** A test file at `src/components/Cart/Cart.test.tsx` is matched by both `react.md` and `tests.md` at once. — It sits under `src/components/` (so `react.md` matches) and ends in `.test.tsx` (so `tests.md` matches). That cross-cut is the whole point.
- ✅ **B.** Using `@`-imports to pull in standards keeps the always-loaded entry point scannable instead of an 800-line monolith. — Composition is exactly why the entry point stays short while the standards still load every session.
- ❌ **C.** Putting a team-shared convention in `~/.claude/CLAUDE.md` is the right way to share it with teammates. — User-level config stays on your laptop and never reaches teammates. Shared standards belong in `./CLAUDE.md` or `.claude/standards/`.
- ❌ **D.** A directory-scoped `CLAUDE.md` in a subfolder could express "test files everywhere" just as cleanly as the cross-cutting test glob. — It can't — a directory-scoped file is tied to one tree. Only a cross-cutting `**/*.test.tsx` glob matches test files across every directory.

**Q2** — You just authored the team's read-only `/review` command.  Which of the following are true about how the command stays consistent and safe?
- ✅ **A.** Listing only `Read`, `Grep`, `Glob`, and granular `Bash(git diff:*)`-style entries keeps the command read-only by construction. — With no `Edit`, `Write`, or bare `Bash` granted, the command cannot modify anything no matter what it's asked to do.
- ✅ **B.** A must-report-vs-skip taxonomy plus two worked examples makes two teammates' reviews of the same PR line up. — Explicit categories and concrete I/O examples are exactly what pins the output across people.
- ✅ **C.** The interview pattern fires before reporting so the agent doesn't commit to a confidently-wrong verdict on ambiguous intent. — Asking a clarifying question first is what prevents the "needs test coverage" finding on an already-covered refactor.
- ❌ **D.** Adding bare `Bash` to `allowed-tools` is fine as long as the body tells the agent not to write files. — No — bare `Bash` unlocks the full shell. Read-only must be enforced by the allowlist, not by an instruction the agent could ignore.

**Q3** — You just authored the forked `/deploy-check` skill.  Which of the following are true about why it's built as a forked skill rather than a `CLAUDE.md` section?
- ✅ **A.** `context: fork` keeps the verbose enumeration (file lists, diff parsing, CI lookups) in the sub-agent, so only the structured verdict reaches the main session. — That isolation of intermediate output is exactly what the fork buys you.
- ✅ **B.** A read-only `allowed-tools` allowlist makes "never modifies files" true by construction, not by trusting the author. — With no write tools granted, the skill cannot modify anything regardless of what it's asked.
- ✅ **C.** A pre-deployment check is on-demand, verbose, and only matters right before a deploy — the textbook case for a skill over an always-loaded `CLAUDE.md` section. — That's precisely the skill-vs-`CLAUDE.md` rubric: on-demand / forked / task-specific is a skill.
- ❌ **D.** The Architect's Playbook documents `context: fork` directly, so it's the authoritative source for the skill-frontmatter schema. — No — the Playbook documents `fork_session` at the session layer. The exam guide is the source for the `context: fork` schema; the Playbook is only the pattern analogy.

**Q4** — You just wrote the team's decision doc naming four shapes of work.  Which of the following are true about the framework and how it's documented?
- ✅ **A.** The combined workflow uses plan mode to find the call sites and direct execution to apply the rename once the list is known. — That plan-then-execute flow is exactly the combined workflow — investigation needs plan mode, the mechanical edit doesn't.
- ✅ **B.** The Explore sub-agent isolates verbose discovery and uses the scratchpad pattern so the inventory survives the session. — Returning a summary while the enumeration stays in the sub-agent — and writing findings to a scratchpad file — is the Explore half.
- ❌ **C.** The Knight-Webb anchor talk should be cited from the Architect's Playbook, the authoritative source for plan-mode content. — No — the Playbook has zero plan-mode content. The talk is sourced from the Module 8 curriculum doc's anchor-talks table.
- ✅ **D.** Plan mode's value on a multi-file, multiple-valid-approach change is preventing costly rework by proposing before committing. — That's the core reason to plan first — investigate and propose so you don't refactor twice.

**Q5** — A teammate is setting up the team's path-scoped rules and writes this frontmatter for the test rule:   --- description: Conventions for test files paths:   - "*.test.tsx"   - "*.test.ts" ---   They report th…
- ✅ **A.** The globs are missing the `**/` prefix, so they only match test files at the repo root and never the co-located one under `src/components/`.
- ❌ **B.** A file can only ever match one rule at a time, so the cross-cut the teammate wants is impossible by design. — No — a file can match multiple rules. That's the whole point of path-scoped rules: `Cart.test.tsx` should match both `react.md` and `tests.md`. The blocker here is the root-anchored glob.
- ❌ **C.** Test conventions belong in the always-loaded `CLAUDE.md`, not in a path-scoped rule, so the rule never loads. — Path-scoped rules do load for matching files — the issue is purely that these globs don't match the nested test file. Moving conventions to `CLAUDE.md` would lose the per-surface scoping.
- ❌ **D.** The `description` field is required to be unique across rule files, and a duplicate is suppressing the rule. — Descriptions don't need to be unique, and that isn't what gates activation. The glob shape is the problem.

**Q6** — Two engineers ship the team's `/review` command. They differ in one detail of the frontmatter `allowed-tools`:  **Engineer A:** lists `Read`, `Grep`, `Glob`, and granular `Bash(git diff:*)`, `Bash(gh pr view:*)` entri…
- ✅ **A.** Engineer A's command is read-only by construction; Engineer B's bare `Bash` unlocks the full shell, so the "review" command could write files or push to a remote.
- ❌ **B.** Both are equally safe — the body never instructs the command to write anything, so bare `Bash` makes no practical difference. — Read-only must be enforced by the allowlist, not by hoping the body's instructions are followed. Bare `Bash` makes write operations *possible*, which is exactly what a read-only command must rule out.
- ❌ **C.** Engineer B's command is better because bare `Bash` lets it run more git subcommands, making reviews more thorough. — The granular entries already cover the read-only git operations a review needs. The extra reach bare `Bash` provides is write capability, which a review command should not have.
- ❌ **D.** The difference is only stylistic; the validator treats bare `Bash` and `Bash(git diff:*)` identically. — The validator is strict here on purpose: bare `Bash` is rejected in a read-only command precisely because it is *not* equivalent to the granular forms.

**Q7** — A teammate proposes moving the pre-deployment check out of its forked skill and into a `## Pre-deploy checklist` section of the root `CLAUDE.md`, arguing "it's one less file, and everyone sees it automatically."  The …
- ❌ **A.** The teammate is right — fewer files is simpler, and an always-loaded checklist means nobody forgets to run it. — An always-loaded checklist is paid for on every session, and a check that walks the tree and parses diffs would dump its verbose output into every conversation. The rubric says on-demand + verbose + task-specific belongs in a forked skill.
- ✅ **B.** It belongs in a forked skill — it's on-demand and verbose, and `context: fork` keeps its intermediate output out of the main session, which a `CLAUDE.md` section cannot do.
- ❌ **C.** Either location works identically; `context: fork` and an always-loaded section produce the same effect on the conversation. — They don't. A `CLAUDE.md` section is always loaded and its execution output lands in the main session; a forked skill runs on demand and isolates that output. The difference is the whole reason for `context: fork`.
- ❌ **D.** It belongs in `CLAUDE.md`, but only if the section is under 50 lines so it doesn't bloat the entry point. — Length isn't the issue — load timing and output isolation are. Even a short section is always-loaded and can't fork its verbose check output away from the main conversation.

**Q8** — A new engineer needs to rename `ordersRepo.findById` to `ordersRepo.getById` across the codebase. They don't yet know every call site, and some references might be dynamic (built from a string), which a plain `grep` w…
- ❌ **A.** Direct execution — it's just a rename, so predict the diff and apply it immediately. — You can't predict the diff yet: you don't know every call site, and dynamic references could be missed. Direct-executing risks an incomplete rename. The investigation has to come first.
- ✅ **B.** Combined workflow — plan mode to find every call site (catching dynamic references), then direct execution to apply the mechanical rename once the list is known.
- ❌ **C.** The Explore sub-agent alone — it isolates verbose discovery, and discovery is all this task needs. — Discovery is only half the task. The Explore sub-agent could help enumerate call sites, but the task also needs the rename applied — and plan mode's propose-then-approve step is the natural fit for verifying the call-site list before editing.
- ❌ **D.** Plan mode alone — investigate and propose, then leave the rename for a follow-up task. — Plan mode handles the investigation, but stopping there leaves the rename undone. The point of the combined workflow is that you direct-execute the mechanical edit once the plan resolves the scope.

### Reflection prompts

| # | Page | Answer status |
|---|---|---|
| R1 | Modular Claude Code Configuration | Derived (see the Exercise & Reflection Review above) |
| R2 | Project-Scoped Slash Commands | Derived (see the Exercise & Reflection Review above) |
| R3 | Forked Skills with context: fork | Derived (see the Exercise & Reflection Review above) |
| R4 | Plan Mode and the Explore Sub-Agent | Derived (see the Exercise & Reflection Review above) |
