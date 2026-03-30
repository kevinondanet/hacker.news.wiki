# Work IQ — 15 Mermaid Diagrams

---

## 1. Work IQ Layered Architecture

```mermaid
graph TB
    subgraph Experiences["Experiences Layer"]
        M365["M365 Copilots"]
        D365["Dynamics 365"]
        OwnAgents["Custom Agents"]
        GHCopilot["GitHub Copilot"]
    end

    subgraph SkillsTools["Skills & Tools Layer"]
        FTModels["Fine-Tuned Models"]
        MCP["MCP Servers"]
        APIs["APIs & Plugins"]
        PowerAuto["Power Automate"]
    end

    subgraph Context["Context Layer"]
        Memory["Memory\n(Implicit + Explicit)"]
        Activity["Activity Signals"]
        BizUnderstanding["Business Understanding"]
    end

    subgraph Data["Data Layer"]
        M365Data["M365 Data"]
        D365Data["Dynamics 365 Data"]
        PowerApps["Power Apps / Dataverse"]
        PowerBI["Power BI"]
        Connectors["Copilot Connectors"]
    end

    Experiences --> SkillsTools
    SkillsTools --> Context
    Context --> Data
```

---

## 2. Evolution from Graph API to Semantic Index

```mermaid
flowchart LR
    subgraph Before["Traditional Approach"]
        GraphAPI["Microsoft Graph API"] --> Keyword["Keyword / Lexical Search"]
        Keyword --> LimitedResults["Limited Results\n(exact match only)"]
    end

    subgraph After["Semantic Approach"]
        DataChunks["Data Chunks"] --> Embeddings["High-Dimensional\nVector Embeddings"]
        Embeddings --> SemanticIndex["Semantic Index"]
        Query["Natural Language Query"] --> QueryEmbed["Query Embedding"]
        QueryEmbed --> NearestNeighbor["Nearest Neighbor\nSearch"]
        SemanticIndex --> NearestNeighbor
        NearestNeighbor --> MeaningMatch["Meaning-Based\nResults"]
    end

    Before -.->|"evolved into"| After
```

---

## 3. M365 Data Sources Feeding Work IQ

```mermaid
mindmap
  root((Work IQ\nData Estate))
    M365
      Email / Exchange
      SharePoint Documents
      OneDrive Files
      Teams Chats
      Meeting Transcripts
      Spreadsheets
    Dynamics 365
      Sales
      Customer Service
      Inventory
    Power Platform
      Power Apps
      Power BI
      Dataverse
    Connectors
      Hundreds of\nCopilot Connectors
    Identity
      Entra ID
      Org Chart
      Manager Relationships
```

---

## 4. Data Permission & Sensitivity Enforcement Flow

```mermaid
flowchart TD
    UserRequest["User / Agent Request"] --> WorkIQ["Work IQ"]
    WorkIQ --> PermCheck{"Permission\nCheck"}
    PermCheck -->|Authorized| SensCheck{"Sensitivity\nLabel Check"}
    PermCheck -->|Denied| Blocked["Access Denied"]
    SensCheck --> Retrieve["Retrieve Data"]
    Retrieve --> Generate["Generate Output"]
    Generate --> LabelInherit["Output Inherits\nSensitivity Label"]
    LabelInherit --> Response["Response to User"]

    style Blocked fill:#f44,color:#fff
    style LabelInherit fill:#f90,color:#fff
```

---

## 5. Implicit vs Explicit Memory

```mermaid
flowchart TB
    subgraph Implicit["Implicit Memory (Auto-Built)"]
        ChatHist["Chat History"]
        Activities["User Activities"]
        Meetings["Meeting Participation"]
        Collaborators["Collaborator Patterns"]
        DocInteractions["Document Interactions"]
        TaskPatterns["Task Patterns"]
    end

    subgraph Explicit["Explicit Memory (User-Configured)"]
        CustomInstr["Custom Instructions"]
        SavedPrefs["Saved Preferences\ne.g. 'brief factual responses'"]
        RememberCmd["'Remember I like X'\nCommands"]
    end

    Implicit --> MemoryStore["Unified Memory Store"]
    Explicit --> MemoryStore
    MemoryStore --> Inference["Contextual Inference\nfor Agents"]
```

---

## 6. Memory Relevance Sliding Window

```mermaid
gantt
    title Memory Relevance Over Time
    dateFormat  YYYY-MM-DD
    axisFormat  %b

    section High Relevance
    This week's tasks & meetings    :active, a1, 2025-06-23, 7d
    Recent project docs             :active, a2, 2025-06-16, 14d

    section Medium Relevance
    Last month's collaboration      :b1, 2025-05-26, 28d
    Recurring project patterns      :b2, 2025-05-01, 53d

    section Low Relevance (Retained)
    Older meeting history           :c1, 2025-03-01, 114d
    Archived project context        :c2, 2025-01-01, 173d
```

---

## 7. Semantic Index & Embedding Pipeline

```mermaid
flowchart LR
    RawData["Raw Data\n(docs, chats, emails)"] --> Chunking["Chunking"]
    Chunking --> EmbedModel["Embedding Model"]
    EmbedModel --> Vectors["High-Dimensional\nVectors"]
    Vectors --> SemanticIdx[("Semantic Index")]

    UserQuery["User Query\n(natural language)"] --> QueryEmbed["Query\nEmbedding"]
    QueryEmbed --> ANN["Approximate\nNearest Neighbor"]
    SemanticIdx --> ANN
    ANN --> RankedResults["Ranked Results\n(by meaning proximity)"]
```

---

## 8. Context Inference — What Work IQ "Knows"

```mermaid
graph TD
    WorkIQ["Work IQ Context Engine"]

    WorkIQ --> People["People Graph"]
    WorkIQ --> Projects["Project Mapping"]
    WorkIQ --> Priority["Priority Signals"]
    WorkIQ --> Skills["Skill Detection"]
    WorkIQ --> Rhythm["Rhythm of Business"]

    People --> A1["Who collaborates with whom"]
    People --> A2["Org chart / manager chain"]

    Projects --> B1["Which docs belong to which project"]
    Projects --> B2["Meeting ↔ Document ↔ Chat links"]

    Priority --> C1["Most-discussed topics = high priority"]
    Priority --> C2["Meeting frequency signals urgency"]

    Skills --> D1["Work patterns reveal expertise"]
    Skills --> D2["Who to suggest for a topic"]

    Rhythm --> E1["Recurring workflows"]
    Rhythm --> E2["Seasonal / cyclical patterns"]
```

---

## 9. Agentic Subprocess — Fine-Tuned Model Specialization

```mermaid
flowchart TD
    AgentTask["Agent Task"] --> Router{"Task Router"}

    Router -->|"Deep retrieval"| FT1["Fine-Tuned Model:\nDeep Search Retrieval"]
    Router -->|"Create Office doc"| FT2["Fine-Tuned Model:\nHigh-Fidelity Doc Generation"]
    Router -->|"Schedule meeting"| FT3["Fine-Tuned Model:\nCalendar Operations"]
    Router -->|"Quick Q&A"| FT4["Fine-Tuned Model:\nFast Interaction"]

    FT1 --> Output["High-Fidelity Output"]
    FT2 --> Output
    FT3 --> Output
    FT4 --> Output
```

---

## 10. Work IQ API — Internal vs External Consumption

```mermaid
flowchart TB
    subgraph Native["Native M365 Experiences"]
        Chat["Copilot Chat"]
        Outlook["Outlook Copilot"]
        PPT["PowerPoint Copilot"]
        Word["Word Copilot"]
    end

    subgraph External["External / Custom"]
        GHCop["GitHub Copilot CLI"]
        CopStudio["Copilot Studio Agents"]
        MSFoundry["Microsoft Foundry"]
        CustomApp["Your Own Apps"]
    end

    WorkIQAPI[("Work IQ API")]

    Native -->|"automatic"| WorkIQAPI
    External -->|"via API"| WorkIQAPI

    WorkIQAPI --> DataLayer["Data + Context + Skills"]
```

---

## 11. Calendar Conflict Resolution — Agent Workflow

```mermaid
sequenceDiagram
    participant User
    participant Copilot as Copilot Chat
    participant WIQ as Work IQ
    participant Cal as Calendar Service

    User->>Copilot: "Resolve conflicts in my calendar tomorrow"
    Copilot->>WIQ: Invoke calendar skill
    WIQ->>Cal: Fetch tomorrow's events
    Cal-->>WIQ: Events with overlaps
    WIQ->>WIQ: Analyze priorities & durations
    WIQ->>WIQ: Generate resolution plan
    WIQ-->>Copilot: Recommended changes
    Copilot-->>User: "Move prep time, shorten window,\npartial attendance option"
    User->>Copilot: "Apply these changes"
    Copilot->>WIQ: Execute changes
    WIQ->>Cal: Update events
    Cal-->>User: Calendar updated
```

---

## 12. Multi-Model Strategy

```mermaid
flowchart TD
    Request["Incoming Request"] --> Classify{"Classify\nTask Type"}

    Classify -->|"Long reasoning\n(multi-day)"| ReasonModel["Complex Reasoning\nModel"]
    Classify -->|"Quick interaction"| FastModel["Fast / Lightweight\nModel"]
    Classify -->|"Code generation"| CodeModel["Code-Optimized\nModel"]
    Classify -->|"Document creation"| DocModel["Doc-Fidelity\nModel"]

    subgraph Providers["Model Providers"]
        OpenAI["OpenAI"]
        Anthropic["Anthropic"]
        Others["Others"]
    end

    ReasonModel -.-> Providers
    FastModel -.-> Providers
    CodeModel -.-> Providers
    DocModel -.-> Providers
```

---

## 13. The Three IQs — Complete Organizational Intelligence

```mermaid
flowchart LR
    subgraph WorkIQ["Work IQ"]
        HowWeWork["How We Work\n• Personal memory\n• Collaboration patterns\n• Agent context"]
    end

    subgraph FoundryIQ["Foundry IQ"]
        Institutional["Institutional Knowledge\n• Policies & procedures\n• Domain expertise\n• Organizational memory"]
    end

    subgraph FabricIQ["Fabric IQ"]
        StateOfBiz["State of Business\n• Analytics & reporting\n• Data warehouse\n• Business metrics"]
    end

    WorkIQ --- Center(("360°\nOrganizational\nIntelligence"))
    FoundryIQ --- Center
    FabricIQ --- Center
```

---

## 14. PowerPoint Slide Creation — End-to-End Flow

```mermaid
sequenceDiagram
    participant User
    participant PPTCopilot as PowerPoint Copilot
    participant WIQ as Work IQ
    participant Skills as Fine-Tuned Skills

    User->>PPTCopilot: "Create slide summary of\nmy Word doc about Mars base"
    PPTCopilot->>WIQ: Infer which Word document
    WIQ->>WIQ: Context lookup:\nuser + "Mars base" + Word docs
    WIQ-->>PPTCopilot: Top candidate doc (ranked)
    PPTCopilot-->>User: "Is this the right document?"
    User->>PPTCopilot: Confirms
    PPTCopilot->>WIQ: Retrieve & analyze doc content
    WIQ->>Skills: Invoke high-fidelity slide creation
    Skills-->>PPTCopilot: Generated slide content
    PPTCopilot-->>User: New slide added to deck
```

---

## 15. Agent Autonomy Spectrum — With and Without Work IQ

```mermaid
quadrantChart
    title Agent Capability vs Context Availability
    x-axis "Low Context" --> "Full Work IQ Context"
    y-axis "Simple Tasks" --> "Complex Autonomous Work"

    "Basic Q&A bot": [0.15, 0.10]
    "Keyword search assistant": [0.25, 0.20]
    "RAG-grounded copilot": [0.45, 0.40]
    "M365 Copilot (today)": [0.65, 0.55]
    "Work IQ-powered agent": [0.85, 0.75]
    "Full autonomous workstream": [0.95, 0.95]
```

---

*Diagrams derived from the [Work IQ Overview](https://www.youtube.com/watch?v=gTupe7ou5xI) by John Savill.*
