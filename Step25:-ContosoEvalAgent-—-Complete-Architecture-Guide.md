# Step25: ContosoEvalAgent — Complete Architecture Guide

**Sample:** `02-agents/AgentsWithFoundry/Agent_Step25_PersistentAgentEvaluation`

---

## Table of Contents

- [High-Level Architecture](#high-level-architecture)
- [Execution Pipeline](#execution-pipeline)
- [Phase 1: Infrastructure Setup](#phase-1-infrastructure-setup)
- [Phase 2: Tool Registration](#phase-2-tool-registration)
- [Phase 3: Agent Creation (Dual Registration)](#phase-3-agent-creation-dual-registration)
- [Phase 4: Test Execution with Tracing](#phase-4-test-execution-with-tracing)
- [Phase 5: Data Collection and Capture](#phase-5-data-collection-and-capture)
- [Phase 6: Server-Side Evaluations](#phase-6-server-side-evaluations)
- [Evaluation Groups](#evaluation-groups)
  - [Group 1: Quality Evaluations](#group-1-quality-evaluations)
  - [Group 2: Agent Behavior Evaluations](#group-2-agent-behavior-evaluations)
  - [Group 3: Tool Usage Evaluations](#group-3-tool-usage-evaluations)
- [Data Flow Per Evaluator](#data-flow-per-evaluator)
- [Scoring Reference](#scoring-reference)
- [Cleanup](#cleanup)

---

## High-Level Architecture

```mermaid
graph TB
    subgraph "Azure AI Foundry Portal"
        Portal_Agent["ContosoEvalAgent<br/>(Persistent)"]
        Portal_Evals["Evaluations Tab<br/>(11 eval runs)"]
        Portal_Traces["Tracing Tab<br/>(OpenTelemetry)"]
        AppInsights["Application Insights"]
    end

    subgraph ".NET Console App (Step25)"
        Setup["Phase 1: Setup<br/>Clients, OTel, Auth"]
        Tools["Phase 2: Tools<br/>Function, MCP, Memory"]
        Agent["Phase 3: Agent<br/>Persistent + RAPI"]
        Execute["Phase 4: Execute<br/>5 Test Cases"]
        Capture["Phase 5: Capture<br/>Context, Response"]
        Evals["Phase 6: Evals<br/>11 Server-Side"]
    end

    subgraph "External Services"
        AOAI["Azure OpenAI<br/>gpt-5.4-mini"]
        MCP_Server["Microsoft Learn<br/>MCP Server"]
        MemStore["Foundry<br/>Memory Store"]
        VecStore["Foundry<br/>Vector Store"]
    end

    Setup --> Tools --> Agent --> Execute --> Capture --> Evals
    Agent -->|Register| Portal_Agent
    Execute -->|Traces| AppInsights
    AppInsights --> Portal_Traces
    Evals -->|Create runs| Portal_Evals
    Execute -->|RAPI calls| AOAI
    Execute -->|Tool calls| MCP_Server
    Execute -->|Memory recall| MemStore
    Agent -->|FileSearch KB| VecStore
```

---

## Execution Pipeline

```mermaid
sequenceDiagram
    participant App as .NET App
    participant OTel as OpenTelemetry
    participant Foundry as Foundry API
    participant AOAI as Azure OpenAI
    participant MCP as MS Learn MCP
    participant Mem as Memory Store
    participant Evals as Evals API

    Note over App: Phase 1 - Setup
    App->>OTel: Configure TracerProvider
    App->>Foundry: Create AIProjectClient

    Note over App: Phase 2 - Tools
    App->>MCP: Connect + ListToolsAsync()
    MCP-->>App: 3 MCP tools
    App->>Foundry: Upload KB file + Create VectorStore
    App->>Mem: Create memory store + seed memories

    Note over App: Phase 3 - Agent
    App->>Foundry: CreateAgentVersionAsync (persistent)
    App->>Foundry: AsAIAgent (RAPI execution path)

    Note over App: Phase 4 - Execute
    loop For each of 5 test cases
        App->>OTel: StartActivity("Agent Query")
        App->>AOAI: RunAsync(query) via RAPI
        AOAI-->>App: Tool call request
        App->>App: LookupProduct/LookupPolicy (local)
        App->>MCP: MCP tool call (if needed)
        App->>Mem: Memory search (if needed)
        AOAI-->>App: Final response
        App->>OTel: SetTag(response, tools_called)
    end

    Note over App: Phase 5 - Capture
    App->>App: Build evalItems JSON (query, response, context, ground_truth, tool_definitions)

    Note over App: Phase 6 - Evals
    loop For each of 11 evaluators
        App->>Evals: POST /openai/evals (create definition)
        Evals-->>App: eval_id
        App->>Evals: POST /openai/evals/{id}/runs (create run)
        Evals-->>App: run_id
        loop Poll
            App->>Evals: GET /openai/evals/{id}/runs/{run_id}
            Evals-->>App: status + report_url
        end
    end
```

---

## Phase 1: Infrastructure Setup

Sets up authentication, telemetry, and the evals HTTP client.

### What happens:

1. **Environment variables** are read (project endpoint, OpenAI endpoint, model names, App Insights connection string)
2. **Azure SDK tracing** is enabled via `AppContext.SetSwitch` and environment variables
3. **OpenTelemetry TracerProvider** is configured with:
   - Custom activity source (`ContosoEvalAgent.Tracing`)
   - `Azure.*` and `OpenAI.*` sources for SDK-level spans
   - HTTP client instrumentation
   - OTLP exporter (localhost:4318)
   - Azure Monitor exporter (Application Insights)
4. **AIProjectClient** is created for Foundry operations
5. **HttpClient** is configured for the evals API with `ai.azure.com` token

```csharp
// Key: The evals API requires a different token audience than standard Azure OpenAI
var tokenResult = await credential.GetTokenAsync(
    new Azure.Core.TokenRequestContext(["https://ai.azure.com/.default"]));
evalsHttpClient.DefaultRequestHeaders.Authorization = 
    new AuthenticationHeaderValue("Bearer", tokenResult.Token);
```

```mermaid
graph LR
    subgraph "Auth Flows"
        DAC["DefaultAzureCredential"]
        DAC -->|"cognitiveservices.azure.com"| AOAI_Token["Azure OpenAI Token"]
        DAC -->|"ai.azure.com/.default"| Evals_Token["Evals API Token"]
    end

    subgraph "Telemetry Pipeline"
        Source["Activity Sources"]
        Source --> OTLP["OTLP Exporter<br/>localhost:4318"]
        Source --> AzMon["Azure Monitor<br/>App Insights"]
        AzMon --> Portal["Foundry Tracing Tab"]
    end
```

---

## Phase 2: Tool Registration

Three categories of tools are set up, each with a different context capture strategy.

### Tool 1: Function Tools (Local, Deterministic)

Two local functions with hardcoded responses. Context is captured via closure.

```csharp
// The function captures its output in the shared list
string LookupProduct(string productName)
{
    string result = productName switch { ... };
    capturedContextParts.Add(result);  // <-- capture for eval
    return result;
}
```

| Function | Input | Output (deterministic) |
|----------|-------|----------------------|
| `LookupProduct("TrailRunner Tent")` | productName | "TrailRunner Tent: 3-season, 2-person..." |
| `LookupProduct("Alpine Backpack")` | productName | "Alpine Backpack: 55L capacity..." |
| `LookupPolicy("return")` | policyType | "Return Policy: 30-day returns..." |
| `LookupPolicy("shipping")` | policyType | "Shipping Policy: Free over $50..." |

### Tool 2: MCP Tools (External, Live)

Connect to Microsoft Learn's public MCP server. Wrapped with `CapturingMcpTool` (extends `DelegatingAIFunction`) to capture outputs.

```mermaid
graph LR
    Agent -->|"tool call"| Wrapper["CapturingMcpTool<br/>(DelegatingAIFunction)"]
    Wrapper -->|"captures result"| ContextList["capturedContextParts"]
    Wrapper -->|"delegates call"| MCP["McpClientTool<br/>(MS Learn)"]
    MCP -->|"HTTP"| Server["learn.microsoft.com/api/mcp"]
```

Available MCP tools: `microsoft_docs_search`, `microsoft_code_sample_search`, `microsoft_docs_fetch`

### Tool 3: Memory (Foundry Server-Side)

`MemorySearchPreviewTool` stores and recalls user preferences. Memory results are captured **post-hoc** from response messages (not via wrapper).

```csharp
// After agent.RunAsync(), extract memory results from response
foreach (var message in response.Messages)
{
    if (message.RawRepresentation is MemorySearchToolCallResponseItem memoryResult)
    {
        foreach (var result in memoryResult.Results)
            capturedContextParts.Add(result.MemoryItem.Content);
    }
}
```

### Tool Definitions JSON

A JSON representation of the function tools is built for server-side evaluators that need `tool_definitions`:

```json
[
  {"name": "LookupProduct", "description": "Look up product details...", "parameters": {...}},
  {"name": "LookupPolicy", "description": "Look up the return or shipping policy.", "parameters": {...}}
]
```

---

## Phase 3: Agent Creation (Dual Registration)

The agent exists in two forms simultaneously:

```mermaid
graph TB
    subgraph "Foundry Portal (Persistent)"
        PersistentAgent["ContosoEvalAgent<br/>DeclarativeAgentDefinition"]
        FS["FileSearch<br/>(vector store)"]
        CI["CodeInterpreter<br/>(auto container)"]
        WS["WebSearch"]
        MS["MemorySearch"]
        PersistentAgent --- FS
        PersistentAgent --- CI
        PersistentAgent --- WS
        PersistentAgent --- MS
    end

    subgraph "Runtime (RAPI Execution)"
        RAPIAgent["ChatClientAgent<br/>via AsAIAgent()"]
        FT1["LookupProduct<br/>(function)"]
        FT2["LookupPolicy<br/>(function)"]
        MCP1["microsoft_docs_search<br/>(MCP)"]
        MCP2["microsoft_code_sample_search<br/>(MCP)"]
        MCP3["microsoft_docs_fetch<br/>(MCP)"]
        MEM["MemorySearchPreviewTool<br/>(Foundry)"]
        RAPIAgent --- FT1
        RAPIAgent --- FT2
        RAPIAgent --- MCP1
        RAPIAgent --- MCP2
        RAPIAgent --- MCP3
        RAPIAgent --- MEM
    end

    subgraph "OpenTelemetry Instrumentation"
        CL["Chat Client Level<br/>UseFunctionInvocation()<br/>UseOpenTelemetry()"]
        AL["Agent Level<br/>UseOpenTelemetry()"]
    end

    RAPIAgent -.->|"clientFactory"| CL
    RAPIAgent -.->|"AsBuilder()"| AL
```

**Why two registrations?**
- **Persistent** (`CreateAgentVersionAsync`): Visible in Foundry portal with server-side tools (FileSearch, CodeInterpreter, WebSearch, Memory)
- **RAPI** (`AsAIAgent`): Actual execution with local function tools + MCP (persistent agents can't dispatch local functions)

---

## Phase 4: Test Execution with Tracing

Each test case runs in its own OpenTelemetry span.

| # | Query | Expected Tool | Ground Truth |
|---|-------|--------------|-------------|
| 1 | What are the details of the TrailRunner Tent? | LookupProduct | Full product specs |
| 2 | What is the return policy? | LookupPolicy | 30-day return details |
| 3 | How do I create a resource group using Azure CLI? | MCP | *(none — live data)* |
| 4 | Tell me about the Alpine Backpack — weight and price. | LookupProduct | Backpack specs |
| 5 | What tent does Alice prefer and what is her order number? | MemorySearch | Alice + ORD-12345 |

```mermaid
graph TD
    Session["Evaluation Session Span"]
    Q1["Agent Query: TrailRunner Tent"]
    Q2["Agent Query: Return Policy"]
    Q3["Agent Query: Azure CLI"]
    Q4["Agent Query: Alpine Backpack"]
    Q5["Agent Query: Alice's Preference"]

    Session --> Q1 --> T1["Tool: LookupProduct"]
    Session --> Q2 --> T2["Tool: LookupPolicy"]
    Session --> Q3 --> T3["MCP: microsoft_docs_search"]
    Session --> Q4 --> T4["Tool: LookupProduct"]
    Session --> Q5 --> T5["Memory: MemorySearchPreviewTool"]
```

---

## Phase 5: Data Collection and Capture

After all queries complete, the captured data is assembled into JSON items for the evaluators.

### Per-Item Data Structure

Each eval item contains:

```json
{
  "query": "What are the details of the TrailRunner Tent?",
  "response": "TrailRunner Tent: 3-season, 2-person tent...",
  "context": "TrailRunner Tent: 3-season, 2-person tent. Weight: 4.5 lbs...",
  "ground_truth": "TrailRunner Tent: 3-season, 2-person tent...",
  "tool_definitions": [
    {"name": "LookupProduct", "description": "...", "parameters": {...}},
    {"name": "LookupPolicy", "description": "...", "parameters": {...}}
  ]
}
```

### Where each field comes from

```mermaid
graph LR
    subgraph "Sources"
        UserInput["Test Case Definition"]
        AgentOutput["agent.RunAsync()"]
        ToolCapture["capturedContextParts<br/>(closure / wrapper / post-hoc)"]
        ToolSchema["toolDefinitionsJson<br/>(static JSON)"]
    end

    subgraph "Eval Item Fields"
        query["query"]
        response["response"]
        context["context"]
        ground_truth["ground_truth"]
        tool_defs["tool_definitions"]
    end

    UserInput -->|"test case .Query"| query
    UserInput -->|"test case .GroundTruth"| ground_truth
    AgentOutput -->|"response.ToString()"| response
    ToolCapture -->|"Join('\\n', parts)"| context
    ToolSchema -->|"DeepClone()"| tool_defs
```

---

## Phase 6: Server-Side Evaluations

All 11 evaluations follow the same 3-step pattern via the Foundry evals REST API:

```mermaid
sequenceDiagram
    participant App
    participant API as Foundry Evals API<br/>(2025-10-15-preview)
    participant Judge as LLM Judge<br/>(gpt-5.4-mini)

    App->>API: POST /openai/evals<br/>{name, item_schema, testing_criteria}
    API-->>App: eval_id

    App->>API: POST /openai/evals/{id}/runs<br/>{data_source: inline JSONL}
    API-->>App: run_id
    API->>Judge: Evaluate each item

    loop Poll every 5s
        App->>API: GET /openai/evals/{id}/runs/{run_id}
        API-->>App: {status, report_url}
    end
```

### API Details

- **Endpoint:** `{AZURE_AI_PROJECT_ENDPOINT}/openai/evals`
- **API Version:** `2025-10-15-preview`
- **Auth:** Bearer token with `https://ai.azure.com/.default` scope
- **Evaluator type:** `azure_ai_evaluator` (Foundry-specific, not available on standard OpenAI endpoint)

---

## Evaluation Groups

### Group 1: Quality Evaluations

These measure the **correctness and completeness** of the agent's responses. They answer: *"Is the answer good?"*

```mermaid
graph TB
    subgraph "Group 1: Quality"
        G["Groundedness<br/>Is response faithful<br/>to context?"]
        R["Relevance<br/>Does response address<br/>the query?"]
        C["Response Completeness<br/>Does response cover<br/>all ground truth?"]
    end

    context["context<br/>(tool outputs)"] --> G
    query["query"] --> G
    response["response"] --> G

    query2["query"] --> R
    response2["response"] --> R

    ground_truth["ground_truth"] --> C
    response3["response"] --> C
```

#### 1.1 Groundedness (`builtin.groundedness`)

**Question:** Does the agent's response stay faithful to the information it was given (tool outputs)?

| Input | Source | Description |
|-------|--------|-------------|
| `context` | `capturedContextParts` joined | The tool outputs that were available to the agent |
| `query` | Test case query | What the user asked |
| `response` | Agent's text output | What the agent answered |

**Scoring:** 1-5 scale (LLM judge)
- **5:** Every claim in the response is supported by the context
- **1:** Response contains fabricated information not in the context

**Example:** If LookupProduct returns "Price: $249.99" and the agent says "Price: $249.99" → high score. If the agent says "Price: $199.99" → low score.

#### 1.2 Relevance (`builtin.relevance`)

**Question:** Does the response actually answer what was asked?

| Input | Source | Description |
|-------|--------|-------------|
| `query` | Test case query | What the user asked |
| `response` | Agent's text output | What the agent answered |

**Scoring:** 1-5 scale (LLM judge)
- **5:** Response directly and completely addresses the query
- **1:** Response is off-topic or doesn't address the question

#### 1.3 Response Completeness (`builtin.response_completeness`)

**Question:** Does the response cover all the key information from the expected answer?

| Input | Source | Description |
|-------|--------|-------------|
| `ground_truth` | Test case ground truth | The ideal/expected answer |
| `response` | Agent's text output | What the agent answered |

**Scoring:** 1-5 scale (LLM judge)
- **5:** All key points from ground truth are present in the response
- **1:** Most key points are missing

**Note:** Only runs for test cases that have a `ground_truth` defined (4 of 5 items — the MCP query has no ground truth).

---

### Group 2: Agent Behavior Evaluations

These measure whether the agent **understood and fulfilled** the user's request. They answer: *"Did the agent do its job?"*

```mermaid
graph TB
    subgraph "Group 2: Agent Behavior"
        TC["Task Completion<br/>Was the task<br/>actually done?"]
        TA["Task Adherence<br/>Did agent follow<br/>instructions?"]
        IR["Intent Resolution<br/>Did agent understand<br/>the intent?"]
    end

    query["query"] --> TC
    response["response"] --> TC
    tool_defs["tool_definitions"] --> TC

    query2["query"] --> TA
    response2["response"] --> TA
    tool_defs2["tool_definitions"] --> TA

    query3["query"] --> IR
    response3["response"] --> IR
    tool_defs3["tool_definitions"] --> IR
```

All three share the same schema and data mapping:

```json
{
  "item_schema": {
    "properties": {
      "query": {"anyOf": [{"type": "string"}, {"type": "array"}]},
      "response": {"anyOf": [{"type": "string"}, {"type": "array"}]},
      "tool_definitions": {"anyOf": [{"type": "object"}, {"type": "array"}]}
    },
    "required": ["query", "response"]
  },
  "data_mapping": {
    "query": "{{item.query}}",
    "response": "{{item.response}}",
    "tool_definitions": "{{item.tool_definitions}}"
  }
}
```

#### 2.1 Task Completion (`builtin.task_completion`)

**Question:** Did the agent actually complete what the user asked for, or just give a partial/deflecting answer?

**Scoring:** 1-5 scale (LLM judge)
- **5:** Task fully completed (e.g., product details provided with all specs)
- **1:** Task not attempted or deflected (e.g., "I can't help with that")

#### 2.2 Task Adherence (`builtin.task_adherence`)

**Question:** Did the agent thoroughly follow its instructions and provide a comprehensive answer?

**Scoring:** 1-5 scale (LLM judge)
- **5:** Response is thorough, detailed, follows all instruction guidelines
- **1:** Response is vague, misses details, ignores instructions

**Difference from Task Completion:** Completion asks "was it done?" Adherence asks "was it done *well* and *thoroughly*?"

#### 2.3 Intent Resolution (`builtin.intent_resolution`)

**Question:** Did the agent correctly identify what the user wanted and resolve it?

**Scoring:** 1-5 scale (LLM judge)
- **5:** Intent correctly identified AND resolved with actionable information
- **1:** Intent misunderstood or not resolved (e.g., "check the website" instead of giving the answer)

---

### Group 3: Tool Usage Evaluations

These measure whether the agent **used its tools correctly**. They answer: *"Did the agent use tools properly?"*

```mermaid
graph TB
    subgraph "Group 3: Tool Usage"
        TCA["Tool Call Accuracy<br/>Right tools with<br/>right inputs?"]
        TS["Tool Selection<br/>Did it pick the<br/>right tools?"]
        TIA["Tool Input Accuracy<br/>Were arguments<br/>correct?"]
        TOU["Tool Output Utilization<br/>Did it use the<br/>tool results?"]
        TCS["Tool Call Success<br/>Did tools execute<br/>without errors?"]
    end

    query["query"] --> TCA
    tool_defs["tool_definitions"] --> TCA
    tool_calls["tool_calls"] --> TCA
    response["response"] --> TCA

    query2["query"] --> TS
    response2["response"] --> TS
    tool_defs2["tool_definitions"] --> TS

    query3["query"] --> TIA
    response3["response"] --> TIA
    tool_defs3["tool_definitions"] --> TIA

    response4["response"] --> TOU
    tool_defs4["tool_definitions"] --> TOU

    response5["response"] --> TCS
    tool_defs5["tool_definitions"] --> TCS
```

#### 3.1 Tool Call Accuracy (`builtin.tool_call_accuracy`)

**Question:** Were the right tools called with the right inputs for the given query?

| Input | Required | Description |
|-------|----------|-------------|
| `query` | Yes | What the user asked |
| `tool_definitions` | Yes | Available tool schemas |
| `tool_calls` | No | Extracted tool call list |
| `response` | No | Full response including tool calls |

**Scoring:** 1-5 scale (LLM judge)
- **5:** Correct tools called with correct arguments
- **1:** Wrong tools or wrong arguments

#### 3.2 Tool Selection (`builtin.tool_selection`)

**Question:** Given the available tools, did the agent pick the most appropriate one(s)?

| Input | Required | Description |
|-------|----------|-------------|
| `query` | Yes | What the user asked |
| `response` | Yes | Agent's response (includes tool calls) |
| `tool_definitions` | Yes | Available tool schemas |

**Scoring:** 1-5 scale (LLM judge)
- **5:** Optimal tool selection for the task
- **1:** Wrong tool selected or necessary tool not called

#### 3.3 Tool Input Accuracy (`builtin.tool_input_accuracy`)

**Question:** Were the arguments passed to the tools correct and complete?

**Scoring:** 1-5 scale (LLM judge)
- **5:** All required parameters provided correctly (e.g., `productName: "TrailRunner Tent"`)
- **1:** Missing or incorrect parameters

**Example:** For "What is the return policy?" — if the agent calls `LookupPolicy("return")` → high score. If it calls `LookupPolicy("refund")` → lower score.

#### 3.4 Tool Output Utilization (`builtin.tool_output_utilization`)

**Question:** Did the agent actually use the information returned by the tools in its response?

**Scoring:** 1-5 scale (LLM judge)
- **5:** Tool output fully incorporated into the response
- **1:** Tool was called but its output was ignored

**Example:** If LookupProduct returns detailed specs but the agent only says "It's a tent" → low score.

#### 3.5 Tool Call Success (`builtin.tool_call_success`)

**Question:** Did the tool calls execute successfully without errors?

| Input | Required | Description |
|-------|----------|-------------|
| `response` | Yes | Full response with tool call/result pairs |
| `tool_definitions` | No | Tool schemas |

**Scoring:** 1-5 scale (LLM judge)
- **5:** All tool calls returned successful results
- **1:** Tool calls failed with errors

---

## Data Flow Per Evaluator

| Evaluator | `query` | `response` | `context` | `ground_truth` | `tool_definitions` | `tool_calls` | Items |
|-----------|---------|------------|-----------|----------------|-------------------|-------------|-------|
| Groundedness | x | x | x | | | | 5 |
| Relevance | x | x | | | | | 5 |
| Response Completeness | | x | | x | | | 4 |
| Task Completion | x | x | | | x | | 5 |
| Task Adherence | x | x | | | x | | 5 |
| Intent Resolution | x | x | | | x | | 5 |
| Tool Call Accuracy | x | x | | | x | x | 5 |
| Tool Selection | x | x | | | x | x | 5 |
| Tool Input Accuracy | x | x | | | x | | 5 |
| Tool Output Utilization | x | x | | | x | | 5 |
| Tool Call Success | | x | | | x | | 5 |

---

## Scoring Reference

| Score | Meaning |
|-------|---------|
| **5** | Excellent — fully meets the criteria |
| **4** | Good — meets most criteria with minor gaps |
| **3** | Adequate — partially meets criteria |
| **2** | Poor — significant gaps |
| **1** | Failed — does not meet criteria |

All scores are **LLM-judged** by gpt-5.4-mini and may vary between runs due to non-determinism. The judge model receives a specialized prompt per evaluator type that defines the scoring rubric.

---

## Cleanup

After evaluation completes:

| Resource | Action |
|----------|--------|
| Memory store | **Deleted** (ephemeral, created per run) |
| Persistent agent | **Kept** (visible in Foundry portal) |
| Vector store | **Kept** (used by FileSearch) |
| Uploaded file | **Kept** (knowledge base for FileSearch) |
| Eval runs | **Kept** (visible in Foundry Evaluations tab) |
| OpenTelemetry traces | **Kept** (in Application Insights) |
