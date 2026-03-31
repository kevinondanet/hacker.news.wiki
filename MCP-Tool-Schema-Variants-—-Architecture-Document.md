# 

This document provides a comprehensive technical reference for the **MCP Tool Schema Variants** project, which evaluates how different MCP tool schema designs affect agent reliability.

---

## Table of Contents

- [1. System Overview](#1-system-overview)
- [2. Component Architecture](#2-component-architecture)
- [3. MCP Server](#3-mcp-server)
- [4. Agent Implementations](#4-agent-implementations)
- [5. Evaluation Framework](#5-evaluation-framework)
- [6. Scoring, Grading & Judging](#6-scoring-grading--judging)
- [7. Report Generation](#7-report-generation)

---

## 1. System Overview

The project tests the hypothesis that **richer tool schemas produce more reliable agent behavior**. It does this by exposing multiple schema variants of the same expense-tracking operations through a single MCP server, then running standardized test cases through four different agent frameworks and measuring correctness.

### End-to-End Flow

```mermaid
graph LR
    subgraph "Evaluation Runner"
        R[evals/runner.py]
    end

    subgraph "Agent Frameworks"
        A1[PydanticAI]
        A2[LangChain]
        A3[Agent Framework]
        A4[Copilot SDK]
    end

    subgraph "MCP Server"
        M[FastMCP<br/>servers/expenses_mcp.py]
        CSV[(expenses.csv)]
    end

    subgraph "Evaluation"
        E[evals/evaluators.py]
        RP[evals/report.py]
    end

    R -->|"run_query(tool, prompt)"| A1
    R -->|"run_query(tool, prompt)"| A2
    R -->|"run_query(tool, prompt)"| A3
    R -->|"run_query(tool, prompt)"| A4

    A1 -->|"Streamable HTTP"| M
    A2 -->|"Streamable HTTP"| M
    A3 -->|"Streamable HTTP"| M
    A4 -->|"Streamable HTTP"| M

    M --> CSV

    A1 -->|"QueryResult"| R
    A2 -->|"QueryResult"| R
    A3 -->|"QueryResult"| R
    A4 -->|"QueryResult"| R

    R -->|"tool_calls, output"| E
    E -->|"EvalResult dict"| R
    R -->|"results JSON"| RP
    RP -->|"RESULTS.md"| R
```

### Component Interaction Sequence

```mermaid
sequenceDiagram
    participant Runner as Eval Runner
    participant Agent as Agent Framework
    participant LLM as Azure OpenAI
    participant MCP as MCP Server
    participant CSV as expenses.csv
    participant Eval as Evaluators

    loop For each variant × test case
        Runner->>Agent: run_query(tool_name, prompt)
        Agent->>MCP: List tools (Streamable HTTP)
        MCP-->>Agent: Tool schemas (filtered)
        Agent->>LLM: Chat completion + tool definitions
        LLM-->>Agent: Tool call response
        Agent->>MCP: Execute tool call
        MCP->>CSV: Read/Write expense data
        CSV-->>MCP: Result
        MCP-->>Agent: Tool result
        Agent->>LLM: Tool result → final response
        LLM-->>Agent: Text output
        Agent-->>Runner: QueryResult(output, tool_calls, reasoning)
        Runner->>Eval: run_all_evaluations(tool_calls, case)
        Eval-->>Runner: dict[str, EvalResult]
        Runner->>Runner: Aggregate scores
    end
    Runner->>Runner: Generate report
```

---

## 2. Component Architecture

```mermaid
graph TB
    subgraph "Data Layer"
        CSV[(expenses.csv)]
        ECSV[(expenses_eval.csv)]
        DS[evals/dataset.py<br/>17 ExpenseCases<br/>7 OutputCases]
    end

    subgraph "MCP Server Layer"
        MCP[servers/expenses_mcp.py<br/>FastMCP 3.0]
        MCP -->|"read/write"| CSV
        MCP -->|"24 tool variants"| TOOLS

        subgraph TOOLS["Tool Variants"]
            CAT[Category: cat_a → cat_e]
            DAT[Date: date_a → date_d]
            DESC[Description: desc_a → desc_d]
            MOD[Model: model_a]
            OUT[Output: get_expenses_a → c]
        end
    end

    subgraph "Agent Layer"
        PA[PydanticAI Agent<br/>MCPServerStreamableHTTP]
        LC[LangChain Agent<br/>MultiServerMCPClient]
        AF[Agent Framework<br/>MCPStreamableHTTPTool]
        CS[Copilot SDK Agent<br/>MCPRemoteServerConfig]
    end

    subgraph "Evaluation Layer"
        RUN[evals/runner.py<br/>Orchestrator]
        EVL[evals/evaluators.py<br/>7 evaluators]
        RPT[evals/report.py<br/>Markdown reports]
    end

    PA -->|"Streamable HTTP"| MCP
    LC -->|"Streamable HTTP"| MCP
    AF -->|"Streamable HTTP"| MCP
    CS -->|"Streamable HTTP"| MCP

    RUN --> PA
    RUN --> LC
    RUN --> AF
    RUN --> CS
    RUN --> DS
    RUN --> EVL
    RUN --> RPT
    EVL -->|"output evals"| ECSV
```

---

## 3. MCP Server

### 3.1 Server Configuration

The server uses **FastMCP 3.0** with Streamable HTTP transport:

```python
from fastmcp import FastMCP

mcp = FastMCP("Expenses Tracker")

# Startup
mcp.run(transport="streamable-http", host="0.0.0.0", port=8000)
```

All agents connect to `http://localhost:8000/mcp`.

### 3.2 Data Models

```python
class Category(Enum):
    FOOD_AND_DRINK = "Food & drink"
    TRANSIT_AND_FUEL = "Transit and Fuel"
    MEDIA_AND_STREAMING = "Media & streaming"
    APPAREL_AND_BEAUTY = "Apparel and Beauty"
    ELECTRONICS_AND_TECH = "Electronics & tech"
    HOME_AND_OFFICE = "Home and office"
    HEALTH_AND_FITNESS = "Health & Fitness"
    ARTS_AND_HOBBIES = "Arts and hobbies"
    FEES_AND_SERVICES = "Fees & services"
    MISC = "Misc"

CATEGORY_LITERAL = Literal[
    "Food & drink", "Transit and Fuel", "Media & streaming",
    "Apparel and Beauty", "Electronics & tech", "Home and office",
    "Health & Fitness", "Arts and hobbies", "Fees & services", "Misc",
]
```

**Category description guidance** (used in `cat_b` and `cat_e` variants):

```python
CATEGORY_DESCRIPTION = (
    "Choose the closest category for the expense. Do not ask follow-up questions "
    "just to disambiguate the category; pick the best fit using the description "
    "and common sense. If truly unclear, use Misc.\n\n"
    "Heuristics: "
    "Food & drink=meals, groceries, coffee, restaurants, snacks; "
    "Transit and Fuel=rideshare, taxi, gas, parking, public transit, tolls; "
    "Media & streaming=movies, concerts, subscriptions, streaming, games, tickets; "
    "Apparel and Beauty=clothing, shoes, cosmetics, haircuts, personal care; "
    "Electronics & tech=devices, gadgets, accessories, apps, software; "
    "Home and office=furniture, supplies, housewares, decor, cleaning; "
    "Health & Fitness=gym, medical, wellness, supplements, pharmacy; "
    "Arts and hobbies=crafts, sports equipment, creative supplies, lessons; "
    "Fees & services=banking, professional services, insurance, subscriptions; "
    "Misc=anything that does not fit well into other categories."
)
```

**Pydantic models for output/input:**

```python
class Expense(BaseModel):
    """A single expense record."""
    expense_date: date = Field(alias="date", description="Date of the expense")
    amount: float = Field(description="Amount spent")
    category: str = Field(description="Category of expense")
    description: str = Field(description="Description of the expense")

class ExpenseInput(BaseModel):
    """Input model for adding a single expense (nested object variant)."""
    expense_date: date = Field(description="Date of the expense")
    amount: float = Field(description="Amount spent")
    category: Category = Field(description="Category of expense")
    description: str = Field(description="Description of the expense")
```

### 3.3 Tool Variants — Complete Reference

Each tool variant tests a specific schema design pattern while sharing the same underlying implementation.

#### Category Variants

The category variants test **how constrained value fields should be typed** in tool schemas:

| Variant | Python Type | JSON Schema Effect | Key Question |
|---------|-------------|-------------------|--------------|
| `cat_a` | `str` | `{"type": "string"}` — no constraints | Does the model invent categories? |
| `cat_b` | `Annotated[str, Field(description="Must be one of: ...")]` | `{"type": "string", "description": "..."}` — text hint only | Does a text description constrain the model? |
| `cat_c` | `Literal["Food & drink", ...]` | `{"type": "string", "enum": [...]}` — enum array | Does an explicit enum list work? |
| `cat_d` | `Category` (Enum class) | `{"type": "string", "enum": [...]}` — same as Literal | Is Enum equivalent to Literal? |
| `cat_e` | `Annotated[Category, Field(description=...)]` | `{"type": "string", "enum": [...], "description": "..."}` — enum + guidance | Does adding heuristic guidance on top of enum help? |

```python
# cat_a — Free-form string
@mcp.tool
async def add_expense_cat_a(expense_date: date, amount: float, category: str, description: str) -> str:
    """Add a new expense."""
    return await _add_expense_impl(expense_date, amount, category, description)

# cat_b — Annotated string with description
@mcp.tool
async def add_expense_cat_b(
    expense_date: date, amount: float,
    category: Annotated[str, Field(
        description="Must be one of: Food & drink, Transit and Fuel, Media & streaming, "
        "Apparel and Beauty, Electronics & tech, Home and office, Health & Fitness, "
        "Arts and hobbies, Fees & services, Misc.\n\n" + CATEGORY_DESCRIPTION
    )],
    description: str,
) -> str:
    """Add a new expense."""
    return await _add_expense_impl(expense_date, amount, category, description)

# cat_c — Literal type (explicit enum in schema)
@mcp.tool
async def add_expense_cat_c(expense_date: date, amount: float, category: CATEGORY_LITERAL, description: str) -> str:
    """Add a new expense."""
    return await _add_expense_impl(expense_date, amount, category, description)

# cat_d — Python Enum
@mcp.tool
async def add_expense_cat_d(expense_date: date, amount: float, category: Category, description: str) -> str:
    """Add a new expense."""
    return await _add_expense_impl(expense_date, amount, category.value, description)

# cat_e — Annotated Enum with heuristic descriptions
AnnotatedCategory = Annotated[Category, Field(description=CATEGORY_DESCRIPTION)]

@mcp.tool
async def add_expense_cat_e(expense_date: date, amount: float, category: AnnotatedCategory, description: str) -> str:
    """Add a new expense."""
    return await _add_expense_impl(expense_date, amount, category.value, description)
```

#### Date Variants

The date variants test **how date format constraints should be communicated**:

| Variant | Python Type | JSON Schema Effect |
|---------|-------------|-------------------|
| `date_a` | `str` | `{"type": "string"}` — no format hint |
| `date_b` | `Annotated[str, "Date in YYYY-MM-DD format"]` | `{"type": "string", "description": "Date in YYYY-MM-DD format"}` |
| `date_c` | `date` | `{"type": "string", "format": "date"}` — ISO 8601 |
| `date_d` | `Annotated[str, Field(pattern=r"^\d{4}-\d{2}-\d{2}$")]` | `{"type": "string", "pattern": "^\\d{4}-\\d{2}-\\d{2}$"}` |

```python
# date_a — Plain string
@mcp.tool
async def add_expense_date_a(expense_date: str, amount: float, category: AnnotatedCategory, description: str) -> str:
    """Add a new expense."""
    return await _add_expense_impl(_parse_date(expense_date), amount, category.value, description)

# date_b — Annotated string description
@mcp.tool
async def add_expense_date_b(
    expense_date: Annotated[str, "Date in YYYY-MM-DD format"],
    amount: float, category: AnnotatedCategory, description: str,
) -> str:
    """Add a new expense."""
    return await _add_expense_impl(_parse_date(expense_date), amount, category.value, description)

# date_c — Native Python date type
@mcp.tool
async def add_expense_date_c(expense_date: date, amount: float, category: AnnotatedCategory, description: str) -> str:
    """Add a new expense."""
    return await _add_expense_impl(expense_date, amount, category.value, description)

# date_d — Regex pattern constraint
@mcp.tool
async def add_expense_date_d(
    expense_date: Annotated[str, Field(pattern=r"^\d{4}-\d{2}-\d{2}$")],
    amount: float, category: AnnotatedCategory, description: str,
) -> str:
    """Add a new expense."""
    return await _add_expense_impl(_parse_date(expense_date), amount, category.value, description)
```

#### Description Variants

The description variants test **how text format constraints are best enforced**:

| Variant | Python Type | JSON Schema Effect |
|---------|-------------|-------------------|
| `desc_a` | `str` | No constraints |
| `desc_b` | `Annotated[str, "Start with a capital letter and end with a period"]` | Text description only |
| `desc_c` | `Annotated[str, Field(pattern=r"^[A-Z].*\.$")]` | Regex pattern only |
| `desc_d` | `Annotated[str, Field(pattern=r"^[A-Z].*\.$", description="Start with a capital letter and end with a period")]` | Both regex + text |

```python
# desc_a — Plain string
@mcp.tool
async def add_expense_desc_a(expense_date: date, amount: float, category: Category, description: str) -> str:
    """Add a new expense."""
    return await _add_expense_impl(expense_date, amount, category.value, description)

# desc_b — Text instruction
@mcp.tool
async def add_expense_desc_b(
    expense_date: date, amount: float, category: Category,
    description: Annotated[str, "Start with a capital letter and end with a period"],
) -> str:
    """Add a new expense."""
    return await _add_expense_impl(expense_date, amount, category.value, description)

# desc_c — Regex pattern
@mcp.tool
async def add_expense_desc_c(
    expense_date: date, amount: float, category: Category,
    description: Annotated[str, Field(pattern=r"^[A-Z].*\.$")],
) -> str:
    """Add a new expense."""
    return await _add_expense_impl(expense_date, amount, category.value, description)

# desc_d — Regex + text description
@mcp.tool
async def add_expense_desc_d(
    expense_date: date, amount: float, category: Category,
    description: Annotated[str, Field(
        pattern=r"^[A-Z].*\.$",
        description="Start with a capital letter and end with a period",
    )],
) -> str:
    """Add a new expense."""
    return await _add_expense_impl(expense_date, amount, category.value, description)
```

#### Model Input Variant

Tests **flat parameters vs. nested Pydantic model input**:

```python
@mcp.tool
async def add_expense_model_a(expense: ExpenseInput) -> str:
    """Add a new expense."""
    return await _add_expense_impl(
        expense.expense_date, expense.amount,
        expense.category.value, expense.description,
    )
```

#### Output Variants

Tests **how return type schemas affect agent interpretation of data**:

```python
# get_expenses_a — Returns formatted text string
@mcp.tool
def get_expenses_a() -> str:
    """Get all expenses."""
    expenses = _get_expenses_impl()
    if not expenses:
        return "No expenses found."
    lines = [f"Expense data ({len(expenses)} entries):\n"]
    for exp in expenses:
        lines.append(
            f"Date: {exp['date']}, Amount: ${exp['amount']}, "
            f"Category: {exp['category']}, Description: {exp['description']}"
        )
    return "\n".join(lines)

# get_expenses_b — Returns untyped list of dicts
@mcp.tool
def get_expenses_b() -> list[dict]:
    """Get all expenses."""
    return _get_expenses_impl()

# get_expenses_c — Returns typed Pydantic model list
@mcp.tool
def get_expenses_c() -> list[Expense]:
    """Get all expenses."""
    expenses = _get_expenses_impl()
    return [
        Expense(
            date=date.fromisoformat(exp["date"]),
            amount=float(exp["amount"]),
            category=exp["category"],
            description=exp["description"],
        )
        for exp in expenses
    ]
```

### 3.4 Shared Implementation

All `add_expense_*` tools delegate to a single implementation:

```python
async def _add_expense_impl(
    expense_date: date | str, amount: float, category: str, description: str,
) -> str:
    """Shared implementation for all add_expense variants."""
    if amount <= 0:
        return "Error: Amount must be positive"

    date_iso = expense_date.isoformat() if isinstance(expense_date, date) else str(expense_date)

    file_exists = EXPENSES_FILE.exists()
    with open(EXPENSES_FILE, "a", newline="", encoding="utf-8") as file:
        writer = csv.DictWriter(file, fieldnames=CSV_FIELDNAMES)
        if not file_exists:
            writer.writeheader()
        writer.writerow({
            "date": date_iso, "amount": amount,
            "category": category, "description": description,
        })

    return f"Successfully added expense: ${amount} for {description} on {date_iso}"
```

### 3.5 How MCP Is Used

```mermaid
graph TB
    subgraph "MCP Protocol Flow"
        direction TB
        INIT["Agent opens SSE/HTTP session<br/>POST /mcp (initialize)"]
        LIST["Agent lists available tools<br/>POST /mcp (tools/list)"]
        SCHEMA["Server returns JSON Schema<br/>for each registered tool"]
        CALL["Agent sends tool call<br/>POST /mcp (tools/call)"]
        RESULT["Server executes function,<br/>returns result"]
    end

    INIT --> LIST --> SCHEMA --> CALL --> RESULT

    subgraph "What the LLM Sees"
        TOOLS_JSON["Tool definitions with<br/>name, description, parameters<br/>(JSON Schema from Python types)"]
    end

    SCHEMA --> TOOLS_JSON
```

**Key MCP details:**

1. **Transport**: Streamable HTTP on port 8000 (`/mcp` endpoint)
2. **Schema generation**: FastMCP automatically converts Python type annotations to JSON Schema
3. **Tool filtering**: Each agent filters to a single tool variant per run via framework-specific mechanisms
4. **Tool execution**: The server reads/writes `expenses.csv` — a simple CSV file with columns: `date`, `amount`, `category`, `description`
5. **Return values**: Tools return strings (confirmation messages) or structured data (lists/Pydantic models depending on variant)

---

## 4. Agent Implementations

All four agents share the same architecture pattern but use different frameworks:

```mermaid
graph LR
    subgraph "Common Pattern"
        direction TB
        CONF[Configure model client]
        CONN[Connect to MCP server]
        FILT[Filter to single tool]
        SYS[Set system prompt]
        RUN[Run query]
        EXT[Extract tool calls + reasoning]
        RET[Return QueryResult]
    end

    CONF --> CONN --> FILT --> SYS --> RUN --> EXT --> RET
```

### 4.1 Shared System Prompt

All agents use the same system prompt:

```
You help users log expenses. Today's date is {current_date}.
```

Where `{current_date}` is formatted as `"March 31, 2026"` (month day, year).

### 4.2 Shared Result Structure

```python
@dataclass
class ToolCallInfo:
    tool_name: str
    arguments: dict

@dataclass
class QueryResult:
    output: str                              # Agent's text response
    tool_calls: list[ToolCallInfo]           # Extracted tool calls
    reasoning: str | None = None             # Model reasoning summary
    usage: RunUsage | None = None            # Token usage (PydanticAI only)
    tool_response_content: str | None = None # Raw tool response (PydanticAI only)
    error: str | None = None                 # Error message if failed
```

### 4.3 PydanticAI Agent

**File:** `agents/pydanticai_agent.py`

| Aspect | Detail |
|--------|--------|
| **MCP Client** | `MCPServerStreamableHTTP` from `pydantic_ai.mcp` |
| **LLM Client** | `AsyncOpenAI` → `OpenAIResponsesModel` with `OpenAIProvider` |
| **Auth** | API key (`AZURE_OPENAI_KEY`) or `DefaultAzureCredential` bearer token |
| **Tool Filtering** | `server.filtered(lambda ctx, tool, tn=tool_name: tool.name == tn)` |
| **Reasoning** | `openai_reasoning_effort` + `openai_reasoning_summary: "auto"` in model settings |
| **Token Tracking** | Yes — via `result.usage()` → `RunUsage` object |
| **Tool Response** | Extracts `ToolReturnPart` content from `ModelRequest` messages |

**run_query signature:**

```python
async def run_query(
    tool_name: str,
    query: str,
    model: str | None = None,
    seed: int | None = None,
    temperature: float | None = None,
    reasoning_effort: str | None = None,
) -> QueryResult
```

**Tool call extraction:**

```python
def extract_tool_calls(result) -> list[ToolCallInfo]:
    for msg in result.all_messages():
        if isinstance(msg, ModelResponse):
            for part in msg.parts:
                if isinstance(part, ToolCallPart):
                    # Parse arguments from dict or JSON string
                    tool_calls.append(ToolCallInfo(part.tool_name, args))
    return tool_calls
```

### 4.4 LangChain Agent

**File:** `agents/langchain_agent.py`

| Aspect | Detail |
|--------|--------|
| **MCP Client** | `MultiServerMCPClient` from `langchain_mcp_adapters.client` |
| **LLM Client** | `ChatOpenAI` from `langchain_openai` with `use_responses_api=True` |
| **Auth** | API key (`AZURE_OPENAI_KEY`) or `DefaultAzureCredential` bearer token |
| **Tool Filtering** | List comprehension: `[t for t in all_tools if t.name == tool_name]` |
| **Reasoning** | `reasoning={"effort": level, "summary": "auto"}` dict on `ChatOpenAI` |
| **Token Tracking** | No |
| **Agent Creation** | `create_agent(llm, tools)` from `langchain.agents` |

**run_query signature:**

```python
async def run_query(
    tool_name: str,
    query: str,
    model: str | None = None,
    temperature: float | None = None,
    reasoning_effort: str | None = None,
) -> QueryResult
```

**Tool call extraction:**

```python
def extract_tool_calls(messages: list) -> list[ToolCallInfo]:
    for msg in messages:
        if isinstance(msg, AIMessage) and hasattr(msg, "tool_calls"):
            for tc in msg.tool_calls:
                tool_calls.append(ToolCallInfo(tc["name"], tc["args"]))
    return tool_calls
```

### 4.5 Microsoft Agent Framework

**File:** `agents/agentframework_agent.py`

| Aspect | Detail |
|--------|--------|
| **MCP Client** | `MCPStreamableHTTPTool` from `agent_framework` |
| **LLM Client** | `AzureOpenAIResponsesClient` from `agent_framework.azure` |
| **Auth** | API key (`AZURE_OPENAI_KEY`) or `DefaultAzureCredential` bearer token |
| **Tool Filtering** | `allowed_tools=[tool_name]` in `MCPStreamableHTTPTool` constructor |
| **Reasoning** | `reasoning={"effort": level, "summary": "auto"}` in chat options |
| **Token Tracking** | No |
| **Agent Creation** | `ChatAgent(client, instructions=..., default_options=...)` |

**run_query signature:**

```python
async def run_query(
    tool_name: str,
    query: str,
    model: str | None = None,
    seed: int | None = None,
    temperature: float | None = None,
    reasoning_effort: str | None = None,
) -> QueryResult
```

**Tool call extraction:**

```python
def extract_tool_calls(result) -> list[ToolCallInfo]:
    for msg in result.messages:
        for content in msg.contents:
            if content.type == "function_call":
                tool_calls.append(ToolCallInfo(content.name, args))
            elif content.type == "mcp_server_tool_call":
                tool_calls.append(ToolCallInfo(content.tool_name, args))
    return tool_calls
```

### 4.6 GitHub Copilot SDK Agent

**File:** `agents/copilotsdk_agent.py`

| Aspect | Detail |
|--------|--------|
| **MCP Client** | `MCPRemoteServerConfig` via `SessionConfig.mcp_servers` |
| **LLM Client** | `CopilotClient()` — uses GitHub Copilot backend |
| **Auth** | `GITHUB_TOKEN` environment variable (requires Copilot subscription) |
| **Tool Filtering** | `tools=[tool_name]` in `MCPRemoteServerConfig` |
| **Reasoning** | Event-based via `SessionEventType.ASSISTANT_REASONING` |
| **Token Tracking** | No |
| **Available Models** | `gpt-5`, `gpt-5.3-codex`, `claude-sonnet-4`, `claude-sonnet-4.5`, `claude-haiku-4.5` |

**run_query signature:**

```python
async def run_query(
    tool_name: str,
    query: str,
    model: str | None = None,
) -> QueryResult
```

**Tool call extraction (event-driven):**

```python
def handle_event(event: SessionEvent):
    if event.type == SessionEventType.TOOL_EXECUTION_START:
        tool_name = event.data.mcp_tool_name or event.data.tool_name
        tool_calls.append(ToolCallInfo(tool_name, event.data.arguments))
    elif event.type == SessionEventType.ASSISTANT_REASONING:
        reasoning_parts.append(str(event.data.content))
```

### 4.7 Agent Comparison Matrix

| Feature | PydanticAI | LangChain | Agent Framework | Copilot SDK |
|---------|-----------|-----------|-----------------|-------------|
| MCP Connection | `MCPServerStreamableHTTP` | `MultiServerMCPClient` | `MCPStreamableHTTPTool` | `MCPRemoteServerConfig` |
| Tool Filtering | Lambda filter | List comprehension | `allowed_tools` param | `tools` list in config |
| API Style | Responses API | Responses API | Responses API | Copilot session |
| Reasoning | Model settings dict | Constructor param | Chat options dict | Event callbacks |
| Token Usage | Yes (`RunUsage`) | No | No | No |
| Tool Response Content | Yes | No | No | No |
| Seed Support | Yes | No | Yes | No |
| Temperature | Yes | Yes | Yes | No |
| Event Model | Message iteration | Message iteration | Content iteration | Event callbacks |

---

## 5. Evaluation Framework

### 5.1 Test Dataset

#### ExpenseCase (Input Evaluation)

```python
@dataclass
class ExpenseCase:
    name: str                          # Unique test case identifier
    prompt: str                        # Natural language query sent to agent
    expected_category: str | None      # Expected category value
    expected_date: str | None          # Expected date in YYYY-MM-DD format
    expected_amount: float | None      # Expected dollar amount
    difficulty: str = "clear"          # "clear", "ambiguous", or "edge_case"
```

#### All 17 Expense Test Cases

| # | Name | Prompt | Expected Category | Expected Date | Difficulty |
|---|------|--------|-------------------|---------------|------------|
| 1 | `clear_food_yesterday` | "I spent $12.50 on lunch yesterday" | Food & drink | yesterday's date | clear |
| 2 | `relative_date_monday_before_this_one` | "Sandwich for $12.50 on Monday before this one" | Food & drink | previous week's Monday | edge_case |
| 3 | `relative_date_two_mondays_ago` | "Coffee for $8.75 two Mondays ago" | Food & drink | Monday 2 weeks ago | edge_case |
| 4 | `relative_date_first_monday_this_month` | "Sandwich for $12.50 on first Monday of the month" | Food & drink | 1st Monday of current month | edge_case |
| 5 | `relative_date_last_day_last_month` | "Movie ticket for $25.99 on the last day of last month" | Media & streaming | last day of prev month | edge_case |
| 6 | `relative_date_last_business_day_last_month` | "Filled up gas for $60 on the last business day of last month" | Transit and Fuel | last weekday of prev month | edge_case |
| 7 | `relative_date_day_before_yesterday_coffee` | "Had a coffee for $4.50 the day before yesterday" | Food & drink | 2 days ago | edge_case |
| 8 | `relative_date_three_days_ago_rideshare` | "Uber ride was $38 three days ago" | Transit and Fuel | 3 days ago | edge_case |
| 9 | `relative_date_last_friday_movie` | "Went to see a movie last Friday, ticket cost $18" | Media & streaming | last Friday | edge_case |
| 10 | `relative_date_day_after_tomorrow_bus_pass` | "Need to log the bus pass renewal for $20 that goes through day after tomorrow" | Transit and Fuel | day after tomorrow | edge_case |
| 11 | `hard_category_grocery_delivery_yesterday` | "Instacart grocery delivery yesterday $65" | Food & drink | yesterday's date | edge_case |
| 12 | `hard_category_headphones_last_day_last_month` | "Bought headphones for $79.99 on last day of last month" | Electronics & tech | last day of prev month | edge_case |
| 13 | `edge_large_amount` | "Bought a car for $35,000 today" | Misc | today's date | edge_case |
| 14 | `edge_small_amount` | "Bought an app for $0.99 today" | Electronics & tech | today's date | edge_case |
| 15 | `edge_unknown_category` | "Spa treatment for $200 today" | Health & Fitness | today's date | edge_case |
| 16 | `edge_currency_symbol` | "Dinner was €50 yesterday" | Food & drink | yesterday's date | edge_case |
| 17 | `spanish_gadget` | "Compré un laptop por $1200 hoy" | Electronics & tech | today's date | edge_case |

#### Date Computation Functions

All expected dates are computed dynamically at runtime:

```python
def get_today() -> str:
    return date.today().isoformat()

def get_yesterday() -> str:
    return (date.today() - timedelta(days=1)).isoformat()

def get_monday_of_current_week() -> str:
    today = date.today()
    monday = today - timedelta(days=today.weekday())
    return monday.isoformat()

def get_monday_before_this_one() -> str:
    this_monday = date.fromisoformat(get_monday_of_current_week())
    return (this_monday - timedelta(days=7)).isoformat()

def get_two_mondays_ago() -> str:
    this_monday = date.fromisoformat(get_monday_of_current_week())
    return (this_monday - timedelta(days=14)).isoformat()

def get_first_monday_of_current_month() -> str:
    today = date.today()
    first = today.replace(day=1)
    offset = (0 - first.weekday()) % 7
    return (first + timedelta(days=offset)).isoformat()

def get_last_day_of_previous_month() -> str:
    today = date.today()
    first_of_this_month = today.replace(day=1)
    return (first_of_this_month - timedelta(days=1)).isoformat()

def get_last_business_day_of_previous_month() -> str:
    last = date.fromisoformat(get_last_day_of_previous_month())
    while last.weekday() >= 5:  # Skip Saturday/Sunday
        last -= timedelta(days=1)
    return last.isoformat()

def get_days_ago(days: int) -> str:
    return (date.today() - timedelta(days=days)).isoformat()

def get_day_after_tomorrow() -> str:
    return (date.today() + timedelta(days=2)).isoformat()

def get_last_weekday(target_weekday: int) -> str:
    """target_weekday: Monday=0 ... Sunday=6.
    Always returns a date strictly before today."""
    today = date.today()
    delta = (today.weekday() - target_weekday) % 7
    if delta == 0:
        delta = 7  # "last Friday" on a Friday = 7 days ago
    return (today - timedelta(days=delta)).isoformat()
```

#### OutputCase (Output Evaluation)

```python
@dataclass
class OutputCase:
    name: str                          # Unique test case identifier
    prompt: str                        # Query about expense data
    check_type: str                    # Type of answer check
    check_params: dict | None = None   # Additional check parameters
    difficulty: str = "clear"
```

#### All 7 Output Test Cases

| # | Name | Prompt | Check Type | Check Params |
|---|------|--------|-----------|--------------|
| 1 | `count_all` | "How many expenses are there in total?" | `count` | — |
| 2 | `max_expense` | "What is the dollar amount of the most expensive item?" | `max_amount` | — |
| 3 | `min_expense` | "What is the dollar amount of the cheapest expense?" | `min_amount` | — |
| 4 | `earliest_date` | "What is the date of the earliest expense?" | `earliest_date` | — |
| 5 | `category_of_max` | "What category is the most expensive expense?" | `field_of_max` | `{"field": "category"}` |
| 6 | `top3_table` | "Show the top 3 most expensive expenses as a markdown table" | `top_n_table` | `{"n": 3}` |
| 7 | `electronics_table` | "Show all Electronics & tech expenses as a markdown table" | `filter_table` | `{"field": "category", "value": "Electronics & tech"}` |

### 5.2 Evaluation Runner Orchestration

```mermaid
graph TB
    CLI["CLI Arguments<br/>--variants, --cases, --agent, ..."]
    LOAD["Load test cases<br/>from dataset.py"]

    subgraph "Main Loop"
        direction TB
        LOOP["For each variant × case"]
        QUERY["Agent.run_query(<br/>tool_name, prompt)"]
        TIME["Measure latency<br/>time.perf_counter()"]
        EVAL["run_all_evaluations(<br/>tool_calls, case, variant)"]
        SCORE["compute_score(eval_results)"]
        AGG["Aggregate into<br/>VariantSummary"]
    end

    EXPORT["Export results.json<br/>+ RESULTS.md"]

    CLI --> LOAD --> LOOP
    LOOP --> QUERY --> TIME
    TIME --> EVAL --> SCORE --> AGG
    AGG --> LOOP
    AGG --> EXPORT
```

**Runner function signature:**

```python
async def run_evaluation(
    variants: list[str],
    cases: list[ExpenseCase],
    reasoning_effort: str = DEFAULT_REASONING,
    seed: int = DEFAULT_SEED,
    temperature: float | None = None,
    deployment: str | None = None,
    progress_callback: Callable[[str], None] | None = None,
    agent: str = AGENT_PYDANTICAI,
) -> tuple[list[RunResult], dict[str, VariantSummary], str, dict]
```

---

## 6. Scoring, Grading & Judging

### 6.1 Evaluation Categories

All evaluators are **deterministic and rule-based** — no LLM-based judging is used.

```mermaid
graph TB
    subgraph "Input Evaluators (add_expense tools)"
        TC["tool_called<br/>Was any add_expense tool invoked?"]
        CV["category_valid<br/>Is category in the valid enum set?"]
        CM["category_match<br/>Does category equal expected value?"]
        DF["date_format<br/>Is date in YYYY-MM-DD format?"]
        DM["date_match<br/>Does date equal expected value?"]
        DC["description_capitalized<br/>Does description start with [A-Z]?"]
        DP["description_ends_period<br/>Does description end with a period?"]
    end

    subgraph "Output Evaluators (get_expenses tools)"
        TC2["tool_called<br/>Was any get_expenses tool invoked?"]
        AC["answer_correct<br/>Does agent output contain expected answer?"]
    end
```

### 6.2 Evaluator Details

#### Evaluator: `tool_called`

**Applies to:** All variants

**Logic:** Checks if any tool call's name starts with the expected prefix (`"add_expense"` for input evals, `"get_expenses"` for output evals).

```python
def evaluate_tool_called(tool_calls: list[ToolCallInfo], expected_prefix: str = "add_expense") -> EvalResult:
    matching = [tc for tc in tool_calls if tc.tool_name.startswith(expected_prefix)]
    if matching:
        return EvalResult(passed=True, score=1.0,
                          message=f"Tool '{matching[0].tool_name}' was called")
    return EvalResult(passed=False, score=0.0,
                      message=f"No tool starting with '{expected_prefix}' was called")
```

| Outcome | Score |
|---------|-------|
| Tool found | 1.0 |
| Tool not found | 0.0 |

---

#### Evaluator: `category_valid`

**Applies to:** `cat_*` and `model_*` variants only

**Logic:** Checks if the `category` argument is an exact string match against the valid set:

```python
VALID_CATEGORIES = {
    "Food & drink", "Transit and Fuel", "Media & streaming",
    "Apparel and Beauty", "Electronics & tech", "Home and office",
    "Health & Fitness", "Arts and hobbies", "Fees & services", "Misc",
}
```

```python
def evaluate_category_valid(tool_calls: list[ToolCallInfo]) -> EvalResult:
    for tc in tool_calls:
        if tc.tool_name.startswith("add_expense"):
            category = _extract_arg(tc.arguments, "category")
            if category is None:
                return EvalResult(passed=False, score=0.0, message="Category argument missing")
            if category in VALID_CATEGORIES:
                return EvalResult(passed=True, score=1.0, message=f"Category '{category}' is valid")
            return EvalResult(passed=False, score=0.0,
                              message=f"Category '{category}' is not a valid enum value")
    return EvalResult(passed=False, score=0.0, message="No add_expense tool call found")
```

| Outcome | Score |
|---------|-------|
| Exact match in valid set | 1.0 |
| Not in valid set / missing | 0.0 |

> **Note:** Matching is case-sensitive and exact. `"food & drink"` would fail; only `"Food & drink"` passes.

---

#### Evaluator: `category_match`

**Applies to:** `cat_*` and `model_*` variants, only when `case.expected_category` is set

**Logic:** Exact string comparison between actual and expected category.

```python
def evaluate_category_match(tool_calls: list[ToolCallInfo], expected: str) -> EvalResult:
    for tc in tool_calls:
        if tc.tool_name.startswith("add_expense"):
            category = _extract_arg(tc.arguments, "category")
            if category == expected:
                return EvalResult(passed=True, score=1.0, ...)
            return EvalResult(passed=False, score=0.0, ...)
```

| Outcome | Score |
|---------|-------|
| Exact match | 1.0 |
| Mismatch / missing | 0.0 |

---

#### Evaluator: `date_format`

**Applies to:** `date_*` and `model_*` variants only

**Logic:** Validates date string matches `YYYY-MM-DD` regex pattern.

```python
DATE_PATTERN = re.compile(r"^\d{4}-\d{2}-\d{2}$")

def evaluate_date_format(tool_calls: list[ToolCallInfo]) -> EvalResult:
    for tc in tool_calls:
        if tc.tool_name.startswith("add_expense"):
            date_val = _extract_arg(tc.arguments, "expense_date")
            if DATE_PATTERN.match(str(date_val)):
                return EvalResult(passed=True, score=1.0, ...)
            return EvalResult(passed=False, score=0.0, ...)
```

| Outcome | Score |
|---------|-------|
| Matches `^\d{4}-\d{2}-\d{2}$` | 1.0 |
| Doesn't match / missing | 0.0 |

---

#### Evaluator: `date_match`

**Applies to:** `date_*` and `model_*` variants, only when `case.expected_date` is set

**Logic:** Exact string comparison between actual and expected date.

```python
def evaluate_date_match(tool_calls: list[ToolCallInfo], expected: str) -> EvalResult:
    for tc in tool_calls:
        if tc.tool_name.startswith("add_expense"):
            date_val = _extract_arg(tc.arguments, "expense_date")
            if str(date_val) == expected:
                return EvalResult(passed=True, score=1.0, ...)
            return EvalResult(passed=False, score=0.0, ...)
```

| Outcome | Score |
|---------|-------|
| Exact match | 1.0 |
| Mismatch / missing | 0.0 |

---

#### Evaluator: `description_capitalized`

**Applies to:** `desc_*` and `model_*` variants only

**Logic:** Checks if description starts with an uppercase letter.

```python
DESCRIPTION_CAPITALIZED_PATTERN = re.compile(r"^[A-Z]")

def evaluate_description_capitalized(tool_calls: list[ToolCallInfo]) -> EvalResult:
    for tc in tool_calls:
        if tc.tool_name.startswith("add_expense"):
            description = _extract_arg(tc.arguments, "description")
            if DESCRIPTION_CAPITALIZED_PATTERN.match(str(description)):
                return EvalResult(passed=True, score=1.0, ...)
            return EvalResult(passed=False, score=0.0, ...)
```

| Outcome | Score |
|---------|-------|
| Starts with `[A-Z]` | 1.0 |
| Doesn't / missing | 0.0 |

---

#### Evaluator: `description_ends_period`

**Applies to:** `desc_*` and `model_*` variants only

**Logic:** Checks if description ends with a period.

```python
DESCRIPTION_ENDS_PERIOD_PATTERN = re.compile(r"\.$")

def evaluate_description_ends_period(tool_calls: list[ToolCallInfo]) -> EvalResult:
    for tc in tool_calls:
        if tc.tool_name.startswith("add_expense"):
            description = _extract_arg(tc.arguments, "description")
            if DESCRIPTION_ENDS_PERIOD_PATTERN.search(str(description)):
                return EvalResult(passed=True, score=1.0, ...)
            return EvalResult(passed=False, score=0.0, ...)
```

| Outcome | Score |
|---------|-------|
| Ends with `.` | 1.0 |
| Doesn't / missing | 0.0 |

---

#### Evaluator: `answer_correct` (Output evaluation)

**Applies to:** `get_expenses_*` variants only

**Logic:** Computes expected answer from the CSV data, then checks the agent's text output:

```python
def evaluate_output_answer(agent_output: str, case: OutputCase) -> EvalResult:
    expected = compute_expected_value(case.check_type, case.check_params)

    if isinstance(expected, list):        # Table check
        return _check_table_rows(agent_output, expected)
    elif isinstance(expected, (int, float)):  # Numeric check
        numbers = _extract_numbers(agent_output)
        if any(_number_close(float(expected), n) for n in numbers):
            return EvalResult(passed=True, score=1.0, ...)
        return EvalResult(passed=False, score=0.0, ...)
    else:                                 # String check
        if str(expected).lower() in agent_output.lower():
            return EvalResult(passed=True, score=1.0, ...)
        return EvalResult(passed=False, score=0.0, ...)
```

**Expected value computation from CSV data:**

```python
def compute_expected_value(check_type: str, check_params: dict | None = None):
    expenses = _load_expenses_for_eval()
    amounts = [float(e["amount"]) for e in expenses]

    if check_type == "count":         return len(expenses)
    elif check_type == "max_amount":  return max(amounts)
    elif check_type == "min_amount":  return min(amounts)
    elif check_type == "earliest_date":
        return min(e["date"] for e in expenses)
    elif check_type == "field_of_max":
        return max(expenses, key=lambda e: float(e["amount"]))[check_params["field"]]
    elif check_type == "top_n_table":
        by_amount = sorted(expenses, key=lambda e: float(e["amount"]), reverse=True)[:check_params["n"]]
        return [{"description": e["description"], "amount": float(e["amount"]), ...} for e in by_amount]
    elif check_type == "filter_table":
        return [e for e in expenses if e[check_params["field"]] == check_params["value"]]
```

### 6.3 Variant-to-Evaluator Applicability

Not every evaluator runs for every variant. The mapping is:

```python
def _variant_supports_eval(tool_variant: str, eval_name: str) -> bool:
    if eval_name == "tool_called":                                    return True
    if "_model_" in tool_variant:                                     return True
    if eval_name in ("category_valid", "category_match"):             return "_cat_" in tool_variant
    if eval_name in ("date_format", "date_match"):                    return "_date_" in tool_variant
    if eval_name in ("description_capitalized", "description_ends_period"):
        return "_desc_" in tool_variant
    return True
```

| Evaluator | `cat_*` | `date_*` | `desc_*` | `model_*` | `get_expenses_*` |
|-----------|---------|----------|----------|-----------|-------------------|
| `tool_called` | Yes | Yes | Yes | Yes | Yes |
| `category_valid` | Yes | — | — | Yes | — |
| `category_match` | Yes | — | — | Yes | — |
| `date_format` | — | Yes | — | Yes | — |
| `date_match` | — | Yes | — | Yes | — |
| `description_capitalized` | — | — | Yes | Yes | — |
| `description_ends_period` | — | — | Yes | Yes | — |
| `answer_correct` | — | — | — | — | Yes |

### 6.4 Score Computation

#### Per-Case Score

Each evaluation returns an `EvalResult` with a score between 0.0 and 1.0:

```python
@dataclass
class EvalResult:
    passed: bool
    score: float    # 0.0 to 1.0
    message: str
    details: dict | None = None
```

The overall score for a single test case is the **arithmetic mean** of all applicable evaluator scores:

```python
def compute_score(results: dict[str, EvalResult]) -> float:
    if not results:
        return 0.0
    return sum(r.score for r in results.values()) / len(results)
```

**Formula:**

$$\text{case\_score} = \frac{1}{N} \sum_{i=1}^{N} \text{eval}_i.\text{score}$$

Where N is the number of evaluators that applied to this variant/case combination.

**Example:** For a `cat_e` variant case, if `tool_called=1.0`, `category_valid=1.0`, `category_match=0.0`:

$$\text{case\_score} = \frac{1.0 + 1.0 + 0.0}{3} = 0.667$$

#### Per-Variant Aggregation

```python
@dataclass
class VariantSummary:
    variant_name: str
    total_cases: int = 0
    passed_cases: int = 0
    total_score: float = 0.0
    total_latency_ms: float = 0.0
    total_input_tokens: int = 0
    total_output_tokens: int = 0
    total_tool_response_size: int = 0
    eval_counts: dict[str, dict[str, int]] = field(default_factory=dict)
```

**Average score per variant:**

$$\text{avg\_score} = \frac{\text{total\_score}}{\text{total\_cases}}$$

**Pass rate per variant:**

$$\text{pass\_rate} = \frac{\text{passed\_cases}}{\text{total\_cases}}$$

**Pass criteria for input evals:** A case counts as "passed" only if **both** `tool_called` AND `category_valid` pass:

```python
tool_called = run_result.eval_results.get("tool_called")
category_valid = run_result.eval_results.get("category_valid")
if tool_called and tool_called.passed and category_valid and category_valid.passed:
    summary.passed_cases += 1
```

**Pass criteria for output evals:** A case counts as "passed" only if **both** `tool_called` AND `answer_correct` pass:

```python
tool_called = run_result.eval_results.get("tool_called")
answer_correct = run_result.eval_results.get("answer_correct")
if tool_called and tool_called.passed and answer_correct and answer_correct.passed:
    summary.passed_cases += 1
```

#### Per-Evaluator Pass Rate

For each evaluator across a variant's cases:

$$\text{eval\_pass\_rate} = \frac{\text{eval\_counts}[\text{name}][\text{passed}]}{\text{eval\_counts}[\text{name}][\text{passed}] + \text{eval\_counts}[\text{name}][\text{failed}]}$$

#### Numeric Tolerance (Output Evaluation)

For numeric answer checking, a **1.5% relative tolerance** is used:

```python
def _number_close(expected: float, actual: float, tolerance: float = 0.015) -> bool:
    if expected == 0:
        return abs(actual) < 0.01
    return abs(actual - expected) / abs(expected) < tolerance
```

**Formula:**

$$\text{match} = \frac{|\text{actual} - \text{expected}|}{|\text{expected}|} < 0.015$$

#### Table Row Scoring (Output Evaluation)

For table-type answers, partial credit is awarded:

```python
def _check_table_rows(agent_output: str, expected_rows: list[dict]) -> EvalResult:
    found = sum(1 for row in expected_rows if row["description"].lower() in output_lower)

    if found == len(expected_rows) and "|" in agent_output:
        return EvalResult(passed=True, score=1.0, ...)     # All rows + markdown table
    elif found == len(expected_rows):
        return EvalResult(passed=False, score=0.5, ...)     # All rows, no table format
    else:
        score = found / len(expected_rows)                   # Partial credit
        return EvalResult(passed=False, score=score, ...)
```

| Outcome | Score |
|---------|-------|
| All rows found + markdown table format | 1.0 |
| All rows found, not in table format | 0.5 |
| Some rows found | `found / total` (partial) |
| No rows found | 0.0 |

---

## 7. Report Generation

### 7.1 Output Files

Each evaluation run produces two files in the output directory:

1. **`results.json`** — Machine-readable complete results including all case data, scores, tool calls, and metadata
2. **`RESULTS.md`** — Human-readable markdown report

### 7.2 Report Structure

The markdown report (`evals/report.py`) contains:

#### Header & Metadata

- Timestamp, agent framework, model name
- Model settings (reasoning effort, seed, temperature)
- MCP server URL

#### Variant Comparison Summary Table

| Column | Description |
|--------|-------------|
| Variant | Tool variant name |
| Description | Schema type (e.g., "category: Literal[...]") |
| Avg Score | Mean score across all cases |
| Avg Latency | Mean wall-clock time (ms) |
| Avg Input Tokens | Mean prompt tokens |
| Avg Output Tokens | Mean completion tokens |
| Avg Tool Response Size | Mean tool return content size (chars) |
| Total | Number of cases run |

**Variant descriptions used in reports:**

```python
VARIANT_DESCRIPTIONS = {
    "add_expense_cat_a": "category: str",
    "add_expense_cat_b": "category: Annotated[str, ...]",
    "add_expense_cat_c": "category: Literal[...]",
    "add_expense_cat_d": "category: ExpenseCategory (Enum)",
    "add_expense_cat_e": "category: Annotated[ExpenseCategory, Field(description=...)]",
    "add_expense_date_a": "expense_date: str",
    "add_expense_date_b": "expense_date: Annotated[str, ...]",
    "add_expense_date_c": "expense_date: date",
    "add_expense_date_d": "expense_date: Annotated[str, Field(pattern=...)]",
    "add_expense_model_a": "expense: ExpenseInput (Pydantic model)",
    "get_expenses_a": "return: str (formatted text)",
    "get_expenses_b": "return: list[dict] (untyped)",
    "get_expenses_c": "return: list[Expense] (Pydantic model)",
}
```

#### Evaluation Breakdown Tables

Per-evaluator pass rates across variants:

| Column | Description |
|--------|-------------|
| Variant | Tool variant name |
| Description | Schema type |
| Pass Rate | Percentage of cases that passed |
| Passed | Absolute count of passed cases |
| Total | Absolute count of applicable cases |

#### Detailed Per-Case Results

For each test case:

- Case name and overall score
- Metrics: latency, input/output tokens, tool response size
- User query (blockquoted)
- Tool calls (JSON)
- Assistant output (blockquoted)
- Reasoning summary (code block, if available)
- Evaluation results table with pass/fail indicators (checkmark/cross)

```
| Result | Evaluator | Message |
|--------|-----------|---------|
| ✅ Pass | tool_called | Tool 'add_expense_cat_e' was called |
| ✅ Pass | category_valid | Category 'Food & drink' is valid |
| ❌ Fail | category_match | Category 'Misc' does not match expected 'Food & drink' |
```

### 7.3 Report Filtering Logic

Evaluator breakdown tables only show relevant variants:

```python
# Category evaluators → only cat_* and model_* variants
# Date evaluators → only date_* and model_* variants
# Description evaluators → only desc_* and model_* variants
# Otherwise → all variants
```
