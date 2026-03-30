# How Agents Access the Work IQ Context Layer

## 15 Architecture Diagrams

---

## 1. Work IQ Three-Layer Architecture — Agent Access Model

```mermaid
graph TB
    subgraph AGENT_LAYER["🤖 Agent / Copilot Runtime"]
        A1[Custom Agent]
        A2[Copilot Experience]
        A3[Third-Party Agent Runtime]
    end

    subgraph INFERENCE["⚡ Layer 3: Inference"]
        I1[Model Selection Router]
        I2[Task Reasoning Engine]
        I3[Tool Orchestration]
        I4["Predict Next Best Action"]
    end

    subgraph MEMORY["🧠 Layer 2: Memory"]
        M1[Implicit Memory<br/>Chat History · Activity Patterns]
        M2[Explicit Memory<br/>Custom Instructions · Saved Memories]
        M3[Temporal Weighting<br/>Dynamic Freshness Decay]
        M4[User-Scoped Personalization]
    end

    subgraph DATA["📊 Layer 1: Data"]
        D1[Microsoft Graph<br/>Files · Chats · Emails · Meetings]
        D2[Semantic Index<br/>Vector Embeddings · Billions of Vectors]
        D3[Copilot Connectors<br/>100+ Pre-Built · Custom]
        D4[Business Systems<br/>Dynamics 365 · Dataverse · Power Platform]
    end

    A1 & A2 & A3 --> I1
    I1 --> I2
    I2 --> I3
    I3 --> I4

    I4 --> M1 & M2
    M1 & M2 --> M3
    M3 --> M4

    M4 --> D1 & D2 & D3 & D4

    style AGENT_LAYER fill:#1a1a2e,stroke:#e94560,color:#fff
    style INFERENCE fill:#16213e,stroke:#0f3460,color:#fff
    style MEMORY fill:#0f3460,stroke:#533483,color:#fff
    style DATA fill:#533483,stroke:#e94560,color:#fff
```

---

## 2. Semantic Index Retrieval Pipeline — How Agents Ground Prompts

```mermaid
graph LR
    subgraph INPUT["Agent Request"]
        Q[User Prompt / Agent Query]
    end

    subgraph EMBEDDING["Vector Embedding"]
        E1[Compute Query Embedding]
        E2[Map to High-Dimensional Space]
    end

    subgraph INDEX["Semantic Index"]
        S1[("Billions of Vectors<br/>from Microsoft Graph")]
        S2[Synonym Capture]
        S3[Relationship Discovery]
        S4[Meaning-Based Matching]
    end

    subgraph RANKING["Candidate Ranking"]
        R1[Semantic Similarity Score]
        R2[Connection to People in Network]
        R3[User Activity Signals]
        R4[Bounded Candidate Set]
    end

    subgraph GROUNDING["Prompt Grounding"]
        G1[Append Relevant Data to Prompt]
        G2[Externally Grounded Prompt]
        G3[Send to LLM for Generation]
    end

    Q --> E1 --> E2
    E2 --> S1
    S1 --> S2 & S3 & S4
    S2 & S3 & S4 --> R1
    R1 --> R2 --> R3 --> R4
    R4 --> G1 --> G2 --> G3

    style INPUT fill:#2d3436,stroke:#636e72,color:#fff
    style EMBEDDING fill:#0984e3,stroke:#74b9ff,color:#fff
    style INDEX fill:#6c5ce7,stroke:#a29bfe,color:#fff
    style RANKING fill:#00b894,stroke:#55efc4,color:#fff
    style GROUNDING fill:#e17055,stroke:#fab1a0,color:#fff
```

---

## 3. Security & Permissions — Inviolable Constraints on Agent Access

```mermaid
graph TD
    AGENT["🤖 Agent Request"] --> AUTH

    subgraph AUTH["Identity & Authorization Gate"]
        direction TB
        A1[User Identity Verification]
        A2[Permission Trimming<br/>User can only access<br/>what they are authorized for]
        A3[Security Group Assignment Check]
        A1 --> A2 --> A3
    end

    AUTH --> POLICY

    subgraph POLICY["Policy Enforcement Layer"]
        direction TB
        P1[Sensitivity Labels Evaluated]
        P2[DLP Policies Applied]
        P3["Encryption Rights Check<br/>EXTRACT + VIEW required"]
        P4[Admin Allow/Block Controls]
        P1 --> P2 --> P3 --> P4
    end

    POLICY -->|Pass| RETRIEVAL
    POLICY -->|Fail| DENIED["🚫 Access Denied<br/>Data Not Surfaced"]

    subgraph RETRIEVAL["Permitted Data Retrieval"]
        R1[Semantic Index Query<br/>Scoped to User Permissions]
        R2[Graph Data Access<br/>Permission-Trimmed Results]
        R3[Connector Data<br/>Existing Policies Respected]
    end

    RETRIEVAL --> RESPONSE["✅ Agent Response<br/>Only Authorized Data Included"]

    style AUTH fill:#d63031,stroke:#ff7675,color:#fff
    style POLICY fill:#e17055,stroke:#fab1a0,color:#fff
    style RETRIEVAL fill:#00b894,stroke:#55efc4,color:#fff
    style DENIED fill:#636e72,stroke:#b2bec3,color:#fff
    style RESPONSE fill:#0984e3,stroke:#74b9ff,color:#fff
```

---

## 4. Sensitivity Label Inheritance — Output Classification Flow

```mermaid
graph TD
    subgraph SOURCES["Source Documents with Labels"]
        S1["📄 Doc A<br/>Label: General"]
        S2["📄 Doc B<br/>Label: Confidential"]
        S3["📄 Doc C<br/>Label: Highly Confidential"]
    end

    S1 & S2 & S3 --> EVAL

    subgraph EVAL["Label Evaluation Engine"]
        E1[Identify All Source Labels]
        E2[Determine Highest Priority Label]
        E3["Check Encryption Rights<br/>(EXTRACT + VIEW)"]
        E1 --> E2 --> E3
    end

    E3 -->|User has rights| GEN
    E3 -->|User lacks EXTRACT| BLOCK["🚫 Cannot Summarize<br/>Encrypted Content"]

    subgraph GEN["Agent Generation Flow"]
        G1[LLM Generates Response]
        G2[Response Reflects<br/>Highest-Priority Label]
        G3["Inherit Label on New Content<br/>(Word, PowerPoint)"]
        G1 --> G2 --> G3
    end

    GEN --> OUTPUT["📄 Output Document<br/>Label: Highly Confidential<br/>(inherited from Doc C)"]

    style SOURCES fill:#6c5ce7,stroke:#a29bfe,color:#fff
    style EVAL fill:#fdcb6e,stroke:#f39c12,color:#2d3436
    style GEN fill:#00cec9,stroke:#81ecec,color:#2d3436
    style BLOCK fill:#d63031,stroke:#ff7675,color:#fff
    style OUTPUT fill:#e17055,stroke:#fab1a0,color:#fff
```

---

## 5. Agent Access via Work IQ MCP Servers

```mermaid
graph TB
    subgraph AGENTS["Agent Runtimes"]
        AR1[Copilot Studio Agent]
        AR2[Azure AI Foundry Agent]
        AR3[GitHub Copilot]
        AR4["Any MCP-Compatible Runtime"]
    end

    subgraph MCP_MGMT["MCP Management Layer"]
        MM1[MCP Management Server<br/>VS Code Integration]
        MM2[Admin Tool Catalog<br/>Allow / Block Controls]
        MM3["Permissions Always<br/>Take Priority Over Config"]
    end

    subgraph MCP_SERVERS["Work IQ MCP Servers"]
        direction TB
        T1["📧 Mail Server"]
        T2["📅 Calendar Server"]
        T3["📁 SharePoint Server"]
        T4["☁️ OneDrive Server"]
        T5["💬 Teams Server"]
        T6["👤 User Server"]
        T7["📝 Word Server"]
        T8["🗄️ Dataverse & Dynamics 365"]
    end

    subgraph CONTEXT["Context Layer Response"]
        C1[Work Signals Retrieved]
        C2[Permission-Scoped Results]
        C3[Structured + Unstructured Data]
    end

    AR1 & AR2 & AR3 & AR4 --> MM1
    MM1 --> MM2 --> MM3
    MM3 --> T1 & T2 & T3 & T4 & T5 & T6 & T7 & T8
    T1 & T2 & T3 & T4 & T5 & T6 & T7 & T8 --> C1
    C1 --> C2 --> C3

    style AGENTS fill:#2d3436,stroke:#636e72,color:#fff
    style MCP_MGMT fill:#d63031,stroke:#ff7675,color:#fff
    style MCP_SERVERS fill:#0984e3,stroke:#74b9ff,color:#fff
    style CONTEXT fill:#00b894,stroke:#55efc4,color:#fff
```

---

## 6. Contextual Graph — Building Situational Awareness for Agents

```mermaid
graph TD
    subgraph SIGNALS["Raw Collaboration Signals"]
        SG1["📧 Emails<br/>Who communicates with whom"]
        SG2["📁 Documents<br/>Co-authoring patterns"]
        SG3["📅 Meetings<br/>Attendance, frequency"]
        SG4["💬 Chats<br/>Topic threads, urgency"]
        SG5["⚙️ Workflows<br/>Approval chains, handoffs"]
    end

    subgraph EXTRACTION["Signal Extraction"]
        EX1[Collaboration Frequency]
        EX2[Project Importance Ranking]
        EX3[Decision Propagation Tracking<br/>Chat → Meeting → Doc → System of Record]
        EX4["Work Chart vs Org Chart<br/>Actual vs Formal Structure"]
    end

    subgraph GRAPH["Contextual Graph"]
        direction LR
        G1(("👤 Person A"))
        G2(("👤 Person B"))
        G3(("📄 Doc X"))
        G4(("📋 Project Y"))
        G5(("🏢 Opportunity Z"))
        G1 -->|collaborates with| G2
        G1 -->|authored| G3
        G2 -->|leads| G4
        G3 -->|informs| G5
        G4 -->|tracks| G5
    end

    subgraph AGENT_USE["Agent Situational Awareness"]
        AU1[Who is involved?]
        AU2[What is moving?]
        AU3[Where are decisions recorded?]
        AU4[What is urgent?]
    end

    SG1 & SG2 & SG3 & SG4 & SG5 --> EX1 & EX2 & EX3 & EX4
    EX1 & EX2 & EX3 & EX4 --> GRAPH
    GRAPH --> AU1 & AU2 & AU3 & AU4

    style SIGNALS fill:#6c5ce7,stroke:#a29bfe,color:#fff
    style EXTRACTION fill:#fdcb6e,stroke:#f39c12,color:#2d3436
    style GRAPH fill:#00cec9,stroke:#81ecec,color:#2d3436
    style AGENT_USE fill:#e17055,stroke:#fab1a0,color:#fff
```

---

## 7. Implicit Memory — How Agents Learn from Behavioral Signals

```mermaid
graph LR
    subgraph BEHAVIORAL["Behavioral Signal Sources"]
        direction TB
        B1["💬 Chat History<br/>(Primary today)"]
        B2["📧 Outlook Patterns<br/>(Planned expansion)"]
        B3["📅 Teams Activity<br/>(Planned expansion)"]
        B4["📝 Word / Excel / PPT Usage<br/>(Planned expansion)"]
    end

    subgraph INFERENCE_ENG["Implicit Memory Engine"]
        direction TB
        IE1[Infer Durable Insights<br/>from Conversation Patterns]
        IE2[Detect Preferences<br/>Voice · Style · Work Goals]
        IE3[Temporal Decay<br/>Dynamic Update / Discard]
        IE4[Fidelity Increase<br/>More Signals = Better Model]
        IE1 --> IE2 --> IE3 --> IE4
    end

    subgraph MEMORY_STORE["User-Scoped Memory"]
        MS1[("Query-Dependent<br/>Implicit Memory")]
        MS2[Dynamic Details<br/>Updated or Discarded<br/>as Relevance Changes]
    end

    subgraph AGENT_BENEFIT["Agent Personalization"]
        AB1[Contextual Responses<br/>Tailored to User]
        AB2[Anticipate Preferences]
        AB3[Reduce Repetitive Questions]
    end

    B1 --> IE1
    B2 & B3 & B4 -.->|Future| IE1
    IE4 --> MS1
    MS1 --> MS2
    MS2 --> AB1 & AB2 & AB3

    style BEHAVIORAL fill:#0984e3,stroke:#74b9ff,color:#fff
    style INFERENCE_ENG fill:#6c5ce7,stroke:#a29bfe,color:#fff
    style MEMORY_STORE fill:#fdcb6e,stroke:#f39c12,color:#2d3436
    style AGENT_BENEFIT fill:#00b894,stroke:#55efc4,color:#fff
```

---

## 8. Explicit Memory — User-Controlled Agent Knowledge

```mermaid
graph TD
    subgraph USER_ACTIONS["User Memory Actions"]
        UA1["✏️ Set Custom Instructions"]
        UA2["💾 Save Specific Memories"]
        UA3["🗑️ Delete Individual Memory"]
        UA4["🗑️ Delete All Memories"]
        UA5["🔒 Turn Memory Off<br/>(saved memories persist)"]
        UA6["👻 Temporary Chat Mode<br/>No access/store personalized info"]
    end

    subgraph ADMIN["Admin Controls"]
        AD1["Toggle Enhanced Personalization<br/>Org-Wide Setting"]
        AD2["Compliance: Copilot Activity<br/>History Deletion"]
    end

    subgraph EXPLICIT_STORE["Explicit Memory Store"]
        ES1[("Custom Instructions")]
        ES2[("Saved Memories<br/>Persist until user deletes")]
    end

    subgraph IMPLICIT_STORE["Implicit Memory Store"]
        IS1[("Chat-Derived Insights<br/>Dynamic · Auto-Updated")]
    end

    subgraph AGENT_CONTEXT["Agent Context Assembly"]
        AC1[Merge Explicit + Implicit]
        AC2[Apply Temporal Weighting]
        AC3[Deliver Personalized Context<br/>to Inference Layer]
    end

    UA1 --> ES1
    UA2 --> ES2
    UA3 & UA4 -->|Remove from| ES2
    UA5 -.->|Does NOT auto-delete| ES2
    UA6 -->|Bypass| AGENT_CONTEXT
    AD1 -->|Enable/Disable| AGENT_CONTEXT
    AD2 -->|Separate from memory| IMPLICIT_STORE

    ES1 & ES2 --> AC1
    IS1 --> AC1
    AC1 --> AC2 --> AC3

    style USER_ACTIONS fill:#00b894,stroke:#55efc4,color:#fff
    style ADMIN fill:#d63031,stroke:#ff7675,color:#fff
    style EXPLICIT_STORE fill:#0984e3,stroke:#74b9ff,color:#fff
    style IMPLICIT_STORE fill:#6c5ce7,stroke:#a29bfe,color:#fff
    style AGENT_CONTEXT fill:#fdcb6e,stroke:#f39c12,color:#2d3436
```

---

## 9. Cross-Application Inference — Agents Find the Right Data Without File Paths

```mermaid
graph TD
    subgraph TRIGGER["Agent Trigger"]
        T1["User: 'Which opportunities are<br/>affected by the supply issue?'"]
    end

    subgraph SIGNAL_DETECTION["Context Signal Detection"]
        SD1["📧 Outlook: Identify emails<br/>mentioning supply disruption"]
        SD2["Extract impacted product names<br/>from email content"]
    end

    subgraph CROSS_APP["Cross-Application Resolution"]
        CA1["🗄️ Dataverse / CRM:<br/>Match products to<br/>open opportunities"]
        CA2["📁 SharePoint:<br/>Locate related contracts<br/>& supplier docs"]
        CA3["📅 Calendar:<br/>Find upcoming reviews<br/>with affected stakeholders"]
    end

    subgraph RANKING_LAYER["Contextual Ranking"]
        RL1[Graph Signals:<br/>User's relationship to content/people]
        RL2[Activity Signals:<br/>Recent interactions boost rank]
        RL3[URL Resolution:<br/>Recognize shared links across systems]
    end

    subgraph RESPONSE["Agent Response"]
        R1["Synthesized answer spanning<br/>Outlook + Dynamics + SharePoint + Calendar"]
        R2["No file paths or system<br/>navigation required from user"]
    end

    T1 --> SD1 --> SD2
    SD2 --> CA1 & CA2 & CA3
    CA1 & CA2 & CA3 --> RL1
    RL1 --> RL2 --> RL3
    RL3 --> R1 --> R2

    style TRIGGER fill:#2d3436,stroke:#636e72,color:#fff
    style SIGNAL_DETECTION fill:#0984e3,stroke:#74b9ff,color:#fff
    style CROSS_APP fill:#6c5ce7,stroke:#a29bfe,color:#fff
    style RANKING_LAYER fill:#fdcb6e,stroke:#f39c12,color:#2d3436
    style RESPONSE fill:#00b894,stroke:#55efc4,color:#fff
```

---

## 10. Multi-Model Routing — Task-Specific Model Selection for Agents

```mermaid
graph TD
    subgraph REQUEST["Agent / Copilot Request"]
        RQ1[User Prompt + Context]
    end

    subgraph ROUTER["Model Selection Router"]
        RT1{"Auto Mode:<br/>Copilot Chooses Best Model"}
        RT2["User Override:<br/>Manual Model Selection"]
    end

    subgraph PROVIDERS["Model Providers"]
        direction TB
        P1["OpenAI Models<br/>GPT-4o · GPT-4.1 · o3"]
        P2["Anthropic Models<br/>Claude Sonnet · Claude Opus"]
        P3["Future Providers<br/>More models to be added"]
    end

    subgraph TASK_MATCH["Task-Specific Routing Logic"]
        TM1["Complex Reasoning → Deep model"]
        TM2["Data Analysis → Analytical model"]
        TM3["Creative Writing → Generative model"]
        TM4["Quick Lookup → Fast model"]
    end

    subgraph CONTEXT_BIND["Context Binding"]
        CB1[Work IQ Context Injected<br/>Regardless of Model Choice]
        CB2[Security Constraints Applied<br/>Regardless of Provider]
    end

    subgraph OUTPUT["Agent Output"]
        O1[Response Generated<br/>by Selected Model]
    end

    RQ1 --> RT1
    RQ1 --> RT2
    RT1 --> TM1 & TM2 & TM3 & TM4
    RT2 --> P1 & P2 & P3
    TM1 & TM2 & TM3 & TM4 --> P1 & P2 & P3
    P1 & P2 & P3 --> CB1 --> CB2 --> O1

    style REQUEST fill:#2d3436,stroke:#636e72,color:#fff
    style ROUTER fill:#e17055,stroke:#fab1a0,color:#fff
    style PROVIDERS fill:#0984e3,stroke:#74b9ff,color:#fff
    style TASK_MATCH fill:#6c5ce7,stroke:#a29bfe,color:#fff
    style CONTEXT_BIND fill:#fdcb6e,stroke:#f39c12,color:#2d3436
    style OUTPUT fill:#00b894,stroke:#55efc4,color:#fff
```

---

## 11. Connector Architecture — Synced vs Federated Agent Data Access

```mermaid
graph TD
    subgraph EXTERNAL["External Systems"]
        EX1["ServiceNow"]
        EX2["Salesforce"]
        EX3["Confluence"]
        EX4["Custom LOB Apps"]
        EX5["100+ Pre-Built Connectors"]
    end

    subgraph SYNCED["Synced Connectors"]
        direction TB
        SC1[Ingest & Index Content<br/>into Microsoft Graph]
        SC2[Content Added to<br/>Semantic Index]
        SC3[Supports Vector Search<br/>& Meaning-Based Retrieval]
        SC1 --> SC2 --> SC3
    end

    subgraph FEDERATED["Federated Connectors (MCP)"]
        direction TB
        FC1[Real-Time Retrieval<br/>via Model Context Protocol]
        FC2[No Indexing into Graph<br/>Data Stays at Source]
        FC3[Ideal for Dynamic /<br/>Regulatory Data]
        FC1 --> FC2 --> FC3
    end

    subgraph AGENT_ACCESS["Agent Unified Access"]
        AA1[Single Query Interface]
        AA2[Results from Graph +<br/>Federated Sources Combined]
        AA3[Permission Trimming<br/>Applied to Both Paths]
    end

    EX1 & EX2 --> SYNCED
    EX3 & EX4 --> FEDERATED
    EX5 --> SYNCED & FEDERATED
    SYNCED --> AA1
    FEDERATED --> AA1
    AA1 --> AA2 --> AA3

    style EXTERNAL fill:#2d3436,stroke:#636e72,color:#fff
    style SYNCED fill:#0984e3,stroke:#74b9ff,color:#fff
    style FEDERATED fill:#6c5ce7,stroke:#a29bfe,color:#fff
    style AGENT_ACCESS fill:#00b894,stroke:#55efc4,color:#fff
```

---

## 12. Dataverse Business Understanding — Structured Data Access for Agents

```mermaid
graph TD
    subgraph BUSINESS_DATA["Enterprise Systems of Record"]
        BD1["Dynamics 365<br/>CRM · ERP · Finance"]
        BD2["Dataverse Tables<br/>Accounts · Contacts · Opportunities"]
        BD3["Power Platform<br/>Custom Apps · Flows"]
    end

    subgraph SEMANTIC_LAYER["Intelligent Semantic Layer"]
        SL1[Understand Data Schema]
        SL2[Domain Vocabulary / Glossary<br/>Paraphrase Table Terminology]
        SL3["Procedural Knowledge<br/>Captured from Business Workflows"]
        SL4["True Business Data Understanding"]
    end

    subgraph AGENT_QUERY["Agent Natural Language Query"]
        AQ1["'Show me open opportunities<br/>over $500K in EMEA'"]
        AQ2[NL → Structured Query Translation]
        AQ3[Schema-Aware Filtering]
    end

    subgraph MCP_ACCESS["Dataverse MCP Tooling"]
        MA1[Governed Interaction<br/>with Records & Tables]
        MA2[Available in Copilot Studio ·<br/>Azure AI Foundry · GitHub Copilot]
        MA3["Any MCP-Compatible<br/>Agent Runtime"]
    end

    subgraph RESULT["Agent-Ready Result"]
        R1[Structured Data Returned]
        R2[Permission-Scoped]
        R3[Business-Context Enriched]
    end

    BD1 & BD2 & BD3 --> SL1
    SL1 --> SL2 --> SL3 --> SL4
    AQ1 --> AQ2 --> AQ3
    AQ3 --> SL4
    SL4 --> MA1 --> MA2 & MA3
    MA2 & MA3 --> R1 --> R2 --> R3

    style BUSINESS_DATA fill:#e17055,stroke:#fab1a0,color:#fff
    style SEMANTIC_LAYER fill:#6c5ce7,stroke:#a29bfe,color:#fff
    style AGENT_QUERY fill:#0984e3,stroke:#74b9ff,color:#fff
    style MCP_ACCESS fill:#fdcb6e,stroke:#f39c12,color:#2d3436
    style RESULT fill:#00b894,stroke:#55efc4,color:#fff
```

---

## 13. Proactive Inference — From Reactive Q&A to Anticipatory Agents

```mermaid
graph LR
    subgraph REACTIVE["❌ Old Model: Reactive"]
        direction TB
        RA1["User asks a question"]
        RA2["System retrieves data"]
        RA3["System returns answer"]
        RA1 --> RA2 --> RA3
    end

    subgraph PROACTIVE["✅ New Model: Proactive"]
        direction TB
        subgraph OBSERVE["Continuous Observation"]
            OB1[Monitor Work Signals<br/>Emails · Meetings · Docs · Chats]
            OB2[Track Collaboration Patterns]
            OB3[Detect State Changes]
        end

        subgraph PREDICT["Prediction Engine"]
            PR1["Predict Next Best Action"]
            PR2["Identify Right Collaborators"]
            PR3["Surface Right Files<br/>Before User Asks"]
            PR4["Suggest Right Agent<br/>Based on Prompt + Intent"]
        end

        subgraph ACT["Governed Action"]
            AC1["Actively Move Work Forward"]
            AC2["Observable & Auditable"]
            AC3["Agent 365 Control Plane<br/>Ensures Governance"]
        end

        OBSERVE --> PREDICT --> ACT
    end

    REACTIVE -.->|Evolution| PROACTIVE

    style REACTIVE fill:#636e72,stroke:#b2bec3,color:#fff
    style OBSERVE fill:#0984e3,stroke:#74b9ff,color:#fff
    style PREDICT fill:#6c5ce7,stroke:#a29bfe,color:#fff
    style ACT fill:#00b894,stroke:#55efc4,color:#fff
```

---

## 14. The IQ Triad — 360° Context for Agents

```mermaid
graph TD
    subgraph AGENT["🤖 Agent Runtime"]
        AG1[Agent needs comprehensive context<br/>to avoid 'context deficit']
    end

    AG1 --> WIQ & FIQ & FAIQ

    subgraph WIQ["🔵 Work IQ — Collaboration Context"]
        direction TB
        W1["Documents · Meetings · Chats · Workflows"]
        W2["Collaboration Signals"]
        W3["User Memory & Personalization"]
        W4["Work Patterns & Relationships"]
        W1 --> W2 --> W3 --> W4
    end

    subgraph FIQ["🟢 Foundry IQ — Knowledge Layer"]
        direction TB
        F1["Azure · SharePoint · OneLake · Web"]
        F2["Structured + Unstructured Data"]
        F3["Permission-Aware Knowledge"]
        F4["Managed Knowledge Retrieval"]
        F1 --> F2 --> F3 --> F4
    end

    subgraph FAIQ["🟣 Fabric IQ — Business Semantics"]
        direction TB
        FA1["OneLake · Power BI · Business Data"]
        FA2["Ontologies · Semantic Models · Graphs"]
        FA3["Entity Types · Relationships · Aggregations"]
        FA4["Analytics Reasoning at Scale"]
        FA1 --> FA2 --> FA3 --> FA4
    end

    WIQ & FIQ & FAIQ --> UNIFIED

    subgraph UNIFIED["🎯 Comprehensive Agent Context"]
        U1["(a) Work-Signal Context"]
        U2["(b) Knowledge-Base Coverage"]
        U3["(c) Structured Business Semantics"]
        U4["Used Standalone or Together"]
    end

    style AGENT fill:#2d3436,stroke:#636e72,color:#fff
    style WIQ fill:#0984e3,stroke:#74b9ff,color:#fff
    style FIQ fill:#00b894,stroke:#55efc4,color:#fff
    style FAIQ fill:#6c5ce7,stroke:#a29bfe,color:#fff
    style UNIFIED fill:#e17055,stroke:#fab1a0,color:#fff
```

---

## 15. Work IQ CLI — Developer & IDE Agent Integration

```mermaid
graph TD
    subgraph DEV_ENV["Developer Environment"]
        DE1["VS Code + MCP Extension"]
        DE2["Terminal / CLI"]
        DE3["GitHub Copilot"]
        DE4["Custom Agent Runtime"]
    end

    subgraph CLI["Work IQ CLI"]
        direction TB
        CL1["MCP Server Mode"]
        CL2["Natural Language Interface<br/>to Work Context"]
        CL3["Bridges Development Tools<br/>to Enterprise Signals"]
        CL1 --> CL2 --> CL3
    end

    subgraph WORK_CONTEXT["Accessible Work Context"]
        direction TB
        WC1["📧 Emails &<br/>Mail Threads"]
        WC2["📅 Meetings &<br/>Calendar Events"]
        WC3["📁 Documents &<br/>File Content"]
        WC4["💬 Teams Messages &<br/>Conversations"]
        WC5["👤 People Information &<br/>Org Context"]
    end

    subgraph USE_CASES["Developer Agent Use Cases"]
        UC1["'Summarize the feedback<br/>from yesterday's design review'"]
        UC2["'Who owns the auth service<br/>and when did we last discuss it?'"]
        UC3["'Draft a message to the team<br/>about the API change'"]
        UC4["'What did stakeholders say<br/>about the migration timeline?'"]
    end

    subgraph GOVERNANCE["Governance Layer"]
        GOV1[Same Permission Model<br/>as Copilot]
        GOV2[Admin Allow/Block<br/>Tool Controls]
        GOV3[Observable &<br/>Auditable Actions]
    end

    DE1 & DE2 & DE3 & DE4 --> CL1
    CL3 --> WC1 & WC2 & WC3 & WC4 & WC5
    WC1 & WC2 & WC3 & WC4 & WC5 --> UC1 & UC2 & UC3 & UC4
    CL3 --> GOV1 & GOV2 & GOV3

    style DEV_ENV fill:#2d3436,stroke:#636e72,color:#fff
    style CLI fill:#e17055,stroke:#fab1a0,color:#fff
    style WORK_CONTEXT fill:#0984e3,stroke:#74b9ff,color:#fff
    style USE_CASES fill:#6c5ce7,stroke:#a29bfe,color:#fff
    style GOVERNANCE fill:#d63031,stroke:#ff7675,color:#fff
```