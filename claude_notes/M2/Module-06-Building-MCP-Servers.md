# Module 06 · Building MCP Servers

*MCP in Action (Course 2 of 4) · AI Engineering with Claude Nanodegree*

**At a glance:** 3 pages · 0 videos (0 with transcript) · 1 exercise · 0 checkpoints · 0 reflections · answers: n/a

## Contents

| # | Screen | Est. time | Checkpoint |
|---|---|---|---|
| 6.1 | [Calculator Server Exercise](#61-calculator-server-exercise) | ~2 min |  |
| 6.2 | [Exercise: Calculator Server](#62-exercise-calculator-server) | ~2 min |  |
| 6.3 | [Solution: Calculator Server](#63-solution-calculator-server) | ~6 min |  |
| | [Exercise & Reflection Review](#exercise--reflection-review) | | |
| | [Answer Key](#answer-key) | | |

*Estimated times assume ~200 words/min. The export has no official screen times.*

---

## 6.1 Calculator Server Exercise

##### Exercise Code Repository

All of the code for the course can be found in the workspaces throughout the course, as well as this GitHub repository: [https://github.com/udacity/cd14712-exercises](https://github.com/udacity/cd14712-exercises)

In this exercise, you're building a **calculator as a service** that any AI application can use. Think about that for a second. When you're done, your custom chatbot or any MCP client will be able to:

* Ask "What's 15% of 230?" and get the answer
* Request "Show me the value of pi" and access your resource
* Say "Help me solve this word problem" and get a structured prompt

**Write the logic once, use it anywhere.** You write the calculator logic once, and any MCP-enabled application can use it. No REST APIs to design, no GraphQL schemas to write, no authentication layers to build. Just clean, simple tools exposed through a standardized protocol.

#### What You're Building

##### Part 1: Basic Math Tools

You'll start with the fundamentals:

* Addition, subtraction, multiplication, division
* Error handling (can't divide by zero!)
* Clear, user-friendly responses

But these aren't just Python functions anymore. Each one becomes an **MCP tool** that:

* Has a standardized interface defined by its schema
* Can be discovered by any MCP client
* Includes documentation that LLMs can read
* Handles errors gracefully

##### Part 2: Advanced Capabilities

Then you'll add sophistication:

* Power and square root calculations
* Percentage operations
* Input validation

This is where you'll see the value of MCP's type system. The protocol handles passing the right types of arguments, so you can focus on the math.

##### Part 3: Resources - Math Constants

You'll expose mathematical constants as **MCP resources**:

* `constants://math` - All constants in one place
* `constants://pi` - Just π
* `constants://e` - Just Euler's number

Think about what this means. Any AI application working on a math problem can simply access `constants://pi` and get the accurate value. No hardcoding, no approximations, just direct access to your authoritative resource.

##### Part 4: Prompts - Calculation Assistance

Finally, you'll create **prompts** that help users interact with your calculator:

* A "solve equation" prompt for word problems
* A "calculation help" prompt for learning

You're not just providing calculation capabilities—you're providing **guidance on how to use them**. An LLM can grab your prompt, fill it with context, and help users solve problems using your simple tools.

## 6.2 Exercise: Calculator Server

**Note:** Please refer to the instructions available at `Exercises-Calculator-Server/exercises/exercise_3a/instructions.md` for this lesson.

##### Build a Calculator MCP Server Steps:

##### 1. Set Up Project Structure and Dependencies

- Create a new uv project directory called `calculator-mcp`
- Install FastMCP: `uv add mcp`
- Create the main server file: `calculator_server.py`

##### 2. Implement Core Calculator Functions

- Create basic math functions: add, subtract, multiply, divide
- Create advanced functions: power, square root, percentage
- Add helper functions for validation and error handling

##### 3. Convert Functions to MCP Tools

- Use `@mcp.tool()` decorator to expose each function
- Define clear docstrings with argument descriptions
- Add input validation and error handling

##### 4. Add Resources

- Create a resource for math constants (pi, e, golden ratio)
- Add a calculation history resource

##### 5. Implement Prompts

- Create "solve equation" prompt for word problems
- Add "calculation help" prompt for math assistance

##### Common Mistakes to Avoid

Let me save you some debugging time by highlighting what trips up students:

##### Mistake 1: Forgetting the Docstring

```python
@mcp.tool()
def add(a: float, b: float) -> str:
    # No docstring? The LLM won't know what this tool does!
    return f"{a + b}"
```

The docstring isn't optional—it's how AI models understand your tool. Think of it as your tool's user manual for AI.

##### Mistake 2: Wrong Return Types

```python
@mcp.tool()
def add(a: float, b: float) -> float:  # Returns float
    return a + b  # But LLMs work better with strings!
```

MCP tools can return any type, but returning formatted strings makes the results easier for LLMs to interpret and users to read.

##### Mistake 3: No Error Handling

```python
@mcp.tool()
def divide(a: float, b: float) -> str:
    return f"{a / b}"  # Boom! Division by zero crashes
```

Always validate inputs. Division by zero, negative square roots—handle these gracefully.

##### Mistake 4: Vague Resource URIs

```python
@mcp.resource("pi")  # Too generic
def get_pi():
    return "3.14159"
```

Use clear, namespaced URIs like `constants://pi`. It makes your resources discoverable and avoids naming conflicts.

## 6.3 Solution: Calculator Server

**Note:** Please refer to the code available at `Exercises-Calculator-Server/exercises/exercise_3a/solution/calculator-mcp` for this lesson. This code will help you better understand the concepts covered and follow along with the lesson step by step.

Let's walk through the calculator solution and highlight the key patterns you'll use in every MCP server you build.

This solution highlights all three MCP primitives working together:

* **7 Tools** for mathematical operations
* **4 Resources** exposing mathematical constants
* **2 Prompts** guiding users in calculations

But more importantly, it shows you the **FastMCP pattern** that makes MCP server development so straightforward.

#### Setup: Three Lines That Matter

```python
import math
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("calculator")
```

That's it. You import FastMCP, create an instance with a name, and you're ready to build. Everything else is just decorating functions.

**Key Insight:** The server name ("calculator") is how clients will identify your server. Make it descriptive.

#### Pattern 1: Tools Are Just Functions

Look at the `add` tool (lines 17-26):

```python
@mcp.tool()
def add(a: float, b: float) -> str:
    """Add two numbers together.

    Args:
        a: First number
        b: Second number
    """
    result = a + b
    return f"{a} + {b} = {result}"
```

**Three things make this a great MCP tool:**

1. **Clear type hints** - `a: float, b: float` tells MCP what inputs to expect
1. **Descriptive docstring** - The LLM reads this to understand what the tool does
1. **Formatted output** - Returning a readable string instead of just the number

Notice we return `"2 + 3 = 5"` not just `5`. Why? Because when an LLM shows this to a user, the context matters.

#### Pattern 2: Error Handling Is Required

Look at the `divide` tool (lines 50-61):

```python
@mcp.tool()
def divide(a: float, b: float) -> str:
    """Divide first number by second number."""
    if b == 0:
        return "Error: Cannot divide by zero"
    result = a / b
    return f"{a} ÷ {b} = {result}"
```

**Critical detail:** We check for division by zero BEFORE attempting the calculation.

Same pattern in `square_root` (line 81-82) checking for negative numbers. This isn't optional—your tools must handle edge cases gracefully because they'll be called by AI agents that might not validate inputs.

#### Pattern 3: Resources Use URI Schemes

Check out the resources (lines 103-124):

```python
@mcp.resource("constants://math")
def get_math_constants() -> str:
    """Access common mathematical constants."""
    # Returns all constants

@mcp.resource("constants://pi")
def get_pi() -> str:
    """Get the value of pi (π)."""
    return f"π = {MATH_CONSTANTS['pi']}"
```

**Key pattern:** Resources use URI-style naming with schemes:

* `constants://math` - Returns collection of all constants
* `constants://pi` - Returns just π
* `constants://e` - Returns just e

This creates a **logical hierarchy**. Think of it like a file system:

* `constants://` is the "directory"
* `math`, `pi`, `e` are the "files"

**Pro tip:** Notice how `get_math_constants()` loops through the `MATH_CONSTANTS` dictionary (lines 6-11). We define constants once at the top, then reference them in resources. Keep data separate from access methods.

#### Pattern 4: Prompts Are Templates

Look at `solve_equation` (lines 130-141):

```python
@mcp.prompt()
def solve_equation(equation: str) -> str:
    """Help solve a mathematical equation or word problem."""
    return f"""Please help me solve this mathematical problem:

{equation}

Break down the solution step by step and use the calculator tools
available to perform the calculations. Show your work clearly."""
```

**What's happening here:**

* The prompt takes user input (`equation`)
* Returns a **formatted instruction** for the LLM
* Explicitly tells the LLM to use the calculator tools

This is what makes prompts useful. You're not just passing data—you're providing **context and instructions** that help the LLM use your tools effectively.

#### The Subtle Details That Matter

##### Detail 1: Consistent Return Format

Every tool returns a formatted string:

* `"2 + 3 = 5"`
* `"√16 = 4.0"`
* `"25 is 50.0% of 50"`

This consistency makes it easy for LLMs to parse and present results.

##### Detail 2: Clear Arg Documentation

Look at the `percentage` tool (lines 87-97):

```python
def percentage(value: float, total: float) -> str:
    """Calculate what percentage one number is of another.

    Args:
        value: The value to calculate percentage for
        total: The total amount (100%)
    """
```

The Args section isn't just good documentation—FastMCP uses this to create the tool schema. The LLM reads these descriptions to understand **what each parameter means**.

##### Detail 3: Transport Configuration

The last line (line 159):

```python
if __name__ == "__main__":
    mcp.run(transport="streamable-http")
```

This makes your server accessible over HTTP. For local development, you could use `stdio`. The transport choice depends on your deployment:

* `stdio` for local, always-running processes
* `streamable-http` for network-accessible services

#### Common Questions About This Solution

**Q: Why use math.sqrt() instead of ** 0.5?**
A: Clarity. `math.sqrt(n)` is more readable and handles edge cases better than `n ** 0.5`.

**Q: Why return strings instead of floats?**
A: User experience. When an LLM shows `"2 + 3 = 5"` it's immediately clear. If it just shows `5`, the user loses context about what calculation was performed.

**Q: Why separate constants into their own resources?**
A: Flexibility. Sometimes you want all constants, sometimes just π. By providing both `constants://math` and `constants://pi`, you let clients choose the appropriate granularity.

**Q: Could I combine all tools into one "calculate" tool?**
A: Technically yes, but don't. Separate tools mean:

* Better discovery (LLM sees "add" and "subtract" as distinct operations)
* Clearer error handling (each tool validates its specific inputs)
* Simpler testing (test one operation at a time)

#### The Pattern You'll Reuse

Here's the template you've just learned:

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("your-server-name")

# Define your data
DATA = {...}

# Create tools
@mcp.tool()
def your_tool(arg: type) -> str:
    """Clear description."""
    # Validate inputs
    # Perform operation
    # Return formatted result

# Expose resources
@mcp.resource("scheme://identifier")
def your_resource() -> str:
    """What this resource provides."""
    return formatted_data

# Provide prompts
@mcp.prompt()
def your_prompt(context: str) -> str:
    """Guidance for using your tools."""
    return f"Instructions with {context}"

if __name__ == "__main__":
    mcp.run(transport="your-choice")
```

This exact pattern works for:

* Database servers (tools = queries, resources = schemas)
* File servers (tools = operations, resources = directories)
* API servers (tools = endpoints, resources = data)

#### What Makes This Solution "Good"

Five things make this a quality MCP server:

1. **Clear naming** - `add`, `subtract`, `divide` are unambiguous
1. **Error handling** - Division by zero, negative roots handled gracefully
1. **Consistent returns** - All tools return formatted strings
1. **Good documentation** - Every function has a docstring
1. **Logical organization** - Tools, resources, and prompts clearly separated

#### Testing This Solution

Want to see it in action? Run:

```bash
uv run server calculator_server.py
```

Then open MCP Inspector and you'll see:

* 7 tools in the tools panel
* 4 resources in the resources panel
* 2 prompts in the prompts panel

Try calling `add(2, 3)`. You'll get back `"2 + 3 = 5"`. That's your MCP server responding through the protocol!

---

## Exercise & Reflection Review

### Exercise: Calculator Server (screens 6.1–6.3)

**Goal.** Build a FastMCP server called `calculator` that any MCP client can use. It has math **tools**, constant **resources**, and guidance **prompts**. The reference solution ships 7 tools, 4 resources, and 2 prompts.

**What to build, step by step, and why**

| Step | What | Why (course reasoning) |
|---|---|---|
| 1 | `uv` project, `uv add mcp`, `calculator_server.py`, `mcp = FastMCP("calculator")` | The server name is how clients identify you, so make it descriptive. |
| 2 | One function per operation (add, subtract, multiply, divide, power, square root, percentage), each with `@mcp.tool()` | Separate tools are easier to discover, validate, and test than one catch-all `calculate` tool. |
| 3 | Type hints plus a docstring with an `Args:` section | FastMCP builds the input schema from these. The LLM reads the docstring to decide when to call the tool. |
| 4 | Return a formatted string (`"2 + 3 = 5"`) | The result keeps its context when the LLM shows it to a user. |
| 5 | Validate first (divide by zero, negative square root) and return an error string instead of crashing | Agents may send bad inputs, so the tool has to handle edge cases itself. |
| 6 | Resources at `constants://math`, `constants://pi`, `constants://e` | Namespaced URIs make a browsable hierarchy and avoid name clashes. Define the data once (`MATH_CONSTANTS`) and read it from each resource. |
| 7 | Prompts `solve_equation` and a calculation-help prompt | Prompts are templates that tell the LLM *how* to use your tools. |
| 8 | `mcp.run(transport="streamable-http")` | Streamable HTTP makes the server reachable over the network. Use `stdio` for local processes. |

**Key code (pattern from the solution)**

```python
from mcp.server.fastmcp import FastMCP
mcp = FastMCP("calculator")

@mcp.tool()
def divide(a: float, b: float) -> str:
    """Divide first number by second number."""
    if b == 0:
        return "Error: Cannot divide by zero"
    return f"{a} ÷ {b} = {a / b}"

@mcp.resource("constants://pi")
def get_pi() -> str:
    """Get the value of pi (π)."""
    return f"π = {MATH_CONSTANTS['pi']}"
```

**Verify.** The course says to run `uv run server calculator_server.py`, then open MCP Inspector. You should see **7 tools, 4 resources, 2 prompts**, and calling `add(2, 3)` should return `"2 + 3 = 5"`. *That run command looks unusual; check it against `exercise_3a/instructions.md` in the repo.*

**Common bugs and fixes**

| Bug | Fix |
|---|---|
| No docstring, so the LLM doesn't know what the tool does | Add a docstring with an `Args:` section to every tool |
| Returning a bare `float` | Return a readable string |
| `a / b` with no check, so it crashes on zero | Check the input before computing |
| Resource named `"pi"` | Use a namespaced URI: `constants://pi` |

**Connection to the project.** PriceScout's `starter_server.py` is the same FastMCP pattern. `scrape_websites` and `extract_scraped_info` are `@mcp.tool()` functions whose docstrings Claude reads. Just like `divide`, they must handle failures (a bad URL, a missing metadata file) without crashing.

---

## Answer Key

This lesson has no quiz questions.
