# Security Boundaries in Microsoft Foundry / Agent Service Agentic Workflows

> **Note:** This reference maps the main security boundaries in Microsoft Foundry / Agent Service-style agentic workflows — covering agents, models, instructions, tools (incl. MCP), RAG/agentic retrieval, databases/state, memory, observability, and governance. Multiple features noted below are currently in **preview**.

---

## Table of Contents

- [1. End-to-End Runtime: Primary Trust Boundaries](#1-end-to-end-runtime-primary-trust-boundaries)
- [2. Identity Boundary: User vs Agent Identity](#2-identity-boundary-user-vs-agent-identity)
- [3. Data & Network Boundary: Setup Modes](#3-data--network-boundary-setup-modes)
- [4. RAG Boundary: Foundry IQ + Agentic Retrieval](#4-rag-boundary-foundry-iq--agentic-retrieval)
- [5. Tool Boundary: MCP Servers + Tool Catalog](#5-tool-boundary-mcp-servers--tool-catalog)
- [6. Memory Boundary (Preview)](#6-memory-boundary-preview)
- [7. Safety, Security Monitoring & Evaluations](#7-safety-security-monitoring--evaluations)
- [8. Publish Boundary: Dev → Agent Application](#8-publish-boundary-dev--agent-application)
- [9. Governance / Control Plane Boundary](#9-governance--control-plane-boundary)
- [Reusable Boundary Labels](#reusable-boundary-labels)

---

## 1. End-to-End Runtime: Primary Trust Boundaries

**Client ↔ Agent Runtime ↔ Tools/Data ↔ Model**

Agent Service connects models, tools, orchestration, identity, networking, and observability into a runtime that manages conversations and tool calls.

```mermaid
flowchart LR
  subgraph TB0["Trust Boundary A — Caller / Client"]
    U[User]
    C[Client app / UI]
    U --> C
  end

  subgraph TB1["Trust Boundary B — Foundry Project / Agent Runtime"]
    AS[Foundry Agent Service runtime\n orchestrates tools, conversations]
    A[Agent\n= Instructions + Model + Tools]
    I[Instructions\n system/developer prompts]
    WF[Workflow orchestration - optional\n UI workflows]
    TS[Thread storage / conversation state]
    FS[File storage]
    IDX[Search indexes / vector stores]
    C --> AS --> A
    A --- I
    A --- WF
    AS --- TS
    AS --- FS
    AS --- IDX
  end

  subgraph TB2["Trust Boundary C — Model provider boundary"]
    M[Model deployment\n e.g. Azure OpenAI]
  end

  subgraph TB3["Trust Boundary D — Tool & data boundary"]
    T1[First/connected tools\n SharePoint, Search, etc.]
    MCP[MCP tools - remote servers]
    DB[(Databases / state stores\n e.g. Cosmos DB)]
    KB[Knowledge base - Foundry IQ\n optional]
  end

  subgraph TB4["Trust Boundary E — Observability & governance plane"]
    AI[Application Insights / tracing & eval signals]
    SEC[Defender / Purview signals]
    GOV[RBAC / policies / quota mgmt]
  end

  A --> M
  A --> T1
  A --> MCP
  TS --> DB
  A --> KB
  AS --> AI
  AI --> SEC
  GOV --- AS
```

### Boundary Takeaways

- **Project boundary** is a core isolation unit: agents in a project share project storage, threads, and indexes, while **data is isolated between projects**.
- **Tools/data are separate trust zones**: once tool calls leave the Agent Service runtime, data handling and auth depend on the tool endpoint (especially for non-Microsoft endpoints).

---

## 2. Identity Boundary: User vs Agent Identity

Foundry uses **Microsoft Entra agent identities** for tool auth. **Unpublished agents use a shared project identity**, while **published agents get a distinct identity** — and you must reassign permissions.

```mermaid
flowchart LR
  subgraph ID0["Caller identity boundary"]
    EndUser[End user\n Microsoft Entra identity]
    Client[Client app]
    EndUser --> Client
  end

  subgraph ID1["Foundry Project boundary - dev/unpublished"]
    ProjEP[Project endpoint]
    SharedID[Shared project agent identity\n default in project]
    DevAgent[Unpublished agent]
    Client --> ProjEP --> DevAgent
    DevAgent --- SharedID
  end

  subgraph ID2["Agent Application boundary - published"]
    AppEP[Agent Application endpoint\n stable]
    AppID[Distinct agent identity\n per application]
    PubAgent[Published agent deployment\n references agent version]
    Client --> AppEP --> PubAgent
    PubAgent --- AppID
  end

  subgraph ID3["Downstream resources boundary - RBAC scoped"]
    Storage[(Storage)]
    Search[(Azure AI Search)]
    Tools[(Tools / MCP servers)]
  end

  SharedID -->|token for audience| Tools
  AppID -->|token for audience| Tools
  SharedID -->|RBAC| Storage
  SharedID -->|RBAC| Search
  AppID -->|RBAC - must reassign after publish| Storage
  AppID -->|RBAC - must reassign after publish| Search
```

### Key Security Boundary Points

- Publishing creates an **Agent Application resource** with **its own identity** and governance surface.
- Tool auth can use **AgenticIdentityToken** with an explicit **audience** (resource identifier) for the downstream service.

---

## 3. Data & Network Boundary: Setup Modes

Agent Service setup modes change **where customer data (files, threads, vector stores) lives** and how tightly you can **isolate network egress**.

```mermaid
flowchart TB
  subgraph ENV["Agent Service environment boundary choices"]
    subgraph B["Basic setup\n platform-managed storage"]
      BAgent[Agent runtime]
      BState[(Built-in state stores)]
      BAgent --> BState
    end

    subgraph S["Standard setup - public networking\n customer-owned resources"]
      SAgent[Agent runtime]
      SBlob[(Azure Storage\n files)]
      SCosmos[(Azure Cosmos DB\n threads/state)]
      SSearch[(Azure AI Search\n vector/index)]
      SAgent --> SBlob
      SAgent --> SCosmos
      SAgent --> SSearch
    end

    subgraph V["Standard + BYO VNet\n private network isolation for outbound"]
      VAgent[Agent runtime]
      VNet[(Customer VNet boundary)]
      VBlob[(Azure Storage)]
      VCosmos[(Cosmos DB)]
      VSearch[(Azure AI Search)]
      VAgent --> VNet --> VBlob
      VAgent --> VNet --> VCosmos
      VAgent --> VNet --> VSearch
    end
  end

  Note[Project-level isolation:\nAgents in same project share\nfiles/threads/indexes;\nprojects isolate data] --- ENV
```

### Boundary Takeaways

- **Standard setup** explicitly supports storing files, threads, and vector stores in **your own** Storage/Cosmos/Search resources.
- **BYO VNet** is the boundary for "keep outbound traffic confined" style controls (network isolation as part of Agent Service enterprise controls).

---

## 4. RAG Boundary: Foundry IQ + Agentic Retrieval

Foundry IQ is a **knowledge base** layer that uses **agentic retrieval** (multi-query pipeline) over **knowledge sources** (indexed or remote). It enforces **permission enforcement** and honors **Purview sensitivity labels** at query time.

```mermaid
flowchart LR
  subgraph KB0["Trust Boundary — Foundry Agent Service"]
    Agent[Agent]
    KBC[Foundry IQ knowledge base\n config + parameters]
    Agent --> KBC
  end

  subgraph KB1["Trust Boundary — Agentic retrieval pipeline - Azure AI Search"]
    Plan[LLM query planning\n decompose to subqueries]
    Exec[Parallel subquery execution\n keyword/vector/hybrid]
    Rank[Semantic reranking + merge\n return citations + plan]
    Plan --> Exec --> Rank
  end

  subgraph KB2["Trust Boundary — Knowledge sources"]
    subgraph Indexed["Indexed sources - Search index-backed"]
      Blob[Azure Blob - indexed]
      SPi[SharePoint - indexed]
      OneLake[OneLake - indexed]
      SI[Existing Search index - wrapped]
    end
    subgraph Remote["Remote sources - queried at runtime"]
      SPo[SharePoint - remote]
      Bing[Web - Bing]
    end
  end

  subgraph KB3["Trust Boundary — Access control & labeling"]
    Entra[Microsoft Entra identity\n caller identity enforcement]
    ACL[ACL sync / permission-aware retrieval]
    SL[Purview sensitivity labels\n honored at query time]
  end

  KBC --> Plan
  Exec --> Blob & SPi & OneLake & SI
  Exec --> SPo & Bing
  Entra --> ACL --> Rank
  SL --> Rank
```

### Security Boundary Highlights

- A knowledge source can be **indexed** (search index-backed) or **remote** (Bing/remote SharePoint), but results are merged/reranked in the pipeline.
- Foundry IQ runs queries under the caller's Entra identity and enforces ACLs; it can also honor Purview sensitivity labels.

---

## 5. Tool Boundary: MCP Servers + Tool Catalog

MCP provides a standard interface for agents to call external services. Agent Service connects to **publicly accessible MCP endpoints**. A common pattern is: Agent Service → MCP server (Azure Functions) → internal APIs, with auth/least-privilege guidance and optional registration in an organizational tool catalog (Azure API Center).

```mermaid
flowchart LR
  subgraph MCP0["Trust Boundary — Foundry Agent Service"]
    Agent[Agent]
    ToolDef[MCP tool definition\n server URL + auth + audience]
  end

  subgraph MCP1["Trust Boundary — Public MCP endpoint"]
    MCPServer[MCP Server\n e.g. Azure Functions]
    Logs[Server logs/monitoring]
    MCPServer --- Logs
  end

  subgraph MCP2["Trust Boundary — Internal enterprise systems"]
    InternalAPI[Internal API/service]
    Data[(Internal data stores)]
    InternalAPI --> Data
  end

  subgraph MCP3["Governance - optional"]
    APIC[Azure API Center\n org tool catalog]
  end

  Agent --> ToolDef --> MCPServer --> InternalAPI
  APIC -.register/discover.-> MCPServer
```

### Security Boundary Notes

- Agent Service connects only to **publicly accessible** MCP server endpoints.
- Agent identity auth for MCP uses an explicit **audience** and RBAC on target resources, reducing the need for long-lived secrets in prompts/config.

---

## 6. Memory Boundary (Preview)

Memory in Foundry Agent Service is a managed **long-term memory store** with phases: extraction, consolidation, and retrieval. The documentation explicitly calls out **prompt injection / memory corruption** as a security risk and suggests mitigations.

```mermaid
flowchart TB
  subgraph MEM0["Trust Boundary — Conversation runtime"]
    User[User input]
    Agent[Agent]
    User --> Agent
  end

  subgraph MEM1["Trust Boundary — Memory system - managed store"]
    Extract[Extraction\n distill key facts/preferences]
    Consolidate[Consolidation\n merge + conflict resolution]
    Store[(Memory store items)]
    Retrieve[Retrieval\n search relevant memories]
    Extract --> Consolidate --> Store --> Retrieve
  end

  subgraph MEM2["Threat boundary"]
    PI[Prompt injection / indirect injection]
    MC[Memory corruption\n bad data stored, influences future]
  end

  subgraph MEM3["Mitigation boundary"]
    CS[Azure AI Content Safety\n + prompt injection detection]
    Test[Adversarial testing / red teaming]
  end

  Agent --> Extract
  Retrieve --> Agent
  PI --> MC
  CS -.validate inputs/outputs.-> MEM1
  Test -.stress-test.-> MEM0
```

---

## 7. Safety, Security Monitoring & Evaluations

Multiple guardrail layers: **Prompt Shields** (user prompt + document attacks), **content filtering**, **Defender for Cloud alerts** for AI apps/agents, plus **evaluations/observability** (including AI red teaming agent and human evaluation).

```mermaid
flowchart LR
  subgraph S0["Runtime boundary"]
    In[User prompt / tool outputs / docs]
    Agent[Agent Service + Agent]
    Out[Model + agent outputs]
    In --> Agent --> Out
  end

  subgraph S1["Pre-response input defenses"]
    PSu[Prompt Shields\n User prompt attack detection/block]
    PSd[Prompt Shields\n Document/indirect attack detection]
  end

  subgraph S2["Model/content defenses"]
    CF[Content filtering\n prompt + completion categories]
  end

  subgraph S3["Detection & response boundary"]
    DfC[Defender for Cloud alerts\n for AI apps/agents]
    Reco[Security recommendations\n posture improvements]
  end

  subgraph S4["Quality/safety measurement boundary"]
    Obs[Observability - traces/metrics/evals\n Application Insights]
    RT[AI Red Teaming Agent scans]
    HE[Human evaluation - template-based]
  end

  In --> PSu --> Agent
  In --> PSd --> Agent
  Agent --> CF --> Out
  Agent --> Obs --> DfC
  DfC --> Reco
  Obs --> RT
  Obs --> HE
```

---

## 8. Publish Boundary: Dev → Agent Application

Publishing promotes an agent into an Azure resource (**Agent Application**) with a dedicated endpoint, independent identity, and governance surface. The OpenAI-compatible API surface is restricted (notably **POST /responses only**; conversation state must be client-managed for multi-turn).

```mermaid
flowchart TB
  subgraph P0["Foundry project boundary - development"]
    Dev[Agent - editable\n + versions created over time]
    SharedID[Shared project agent identity]
    Dev --- SharedID
  end

  subgraph P1["Publish boundary"]
    Pub[Publish action\n creates Agent Application + deployment]
  end

  subgraph P2["Agent Application boundary - distribution/production"]
    App[Agent Application resource\n stable endpoint]
    Dep[Deployment references agent version]
    DistinctID[Distinct agent identity]
    API[Application protocol surface\n OpenAI-compatible Responses]
    App --> Dep --> API
    Dep --- DistinctID
  end

  Dev --> Pub --> App
```

---

## 9. Governance / Control Plane Boundary

The Foundry Control Plane is a unified management interface for agents/models/tools, integrating with Defender, Purview, and Entra. Management center/admin surfaces cover quotas and access management.

```mermaid
flowchart LR
  subgraph G0["Control plane boundary - Operate/Admin/Management Center"]
    Inv[Asset inventory\n agents/models/tools]
    Pol[Policy & guardrails\n Azure Policy integration]
    Quota[Quota/usage mgmt]
    Access[User mgmt + RBAC assignment]
  end

  subgraph G1["Security & compliance systems boundary"]
    Entra[Microsoft Entra\n agent identities, CA, governance]
    Purview[Purview\n labels, DSPM signals]
    Defender[Defender\n alerts & recommendations]
  end

  subgraph G2["Runtime boundary"]
    Projects[Projects\n isolated workspaces]
    Agents[Agents + workflows + tools]
  end

  Inv --> Projects
  Pol --> Projects
  Quota --> Projects
  Access --> Projects

  Entra --> Access
  Purview --> Pol
  Defender --> Inv
```

---

## Reusable Boundary Labels

When creating your own security boundary diagrams for Foundry workflows, use these consistent labels:

| Boundary | Scope |
|---|---|
| **Identity boundary** | User vs agent identities; shared project vs application identity |
| **Project boundary** | Data + state sharing inside; isolation across projects |
| **Tool boundary** | MCP servers are external; require explicit auth model + audience; public endpoint constraint |
| **Knowledge/RAG boundary** | Agentic retrieval + knowledge sources + ACL/labels enforcement |
| **Safety & monitoring boundary** | Prompt Shields / content filters + evaluations + Defender / Purview signals |

> **Tip:** If you're diagramming a specific workflow pattern (single agent, multi-agent, or workflow UI orchestration), these boundaries can be "zoomed in" to show the relevant trust boundaries for that pattern.
