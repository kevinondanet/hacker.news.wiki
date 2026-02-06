# Azure Foundry Agent Security Architecture

> A visual guide to securing AI agents in Azure Foundry — covering identity, retrieval authorization, content safety, network isolation, monitoring, grounding, evaluation, and governance.

---

## Table of Contents

- [1. End-to-End Request Flow](#1-end-to-end-request-flow)
- [2. Identity & Access Control Layers](#2-identity--access-control-layers)
- [3. Project Sharing vs Agent Application Isolation](#3-project-sharing-vs-agent-application-isolation)
- [4. Permission-Aware Retrieval (RAG) Flow](#4-permission-aware-retrieval-rag-flow)
- [5. Prompt Shields & Content Filtering Pipeline](#5-prompt-shields--content-filtering-pipeline)
- [6. Data Isolation & Network Architecture](#6-data-isolation--network-architecture)
- [7. Defender for Cloud — AI-Specific Monitoring](#7-defender-for-cloud--ai-specific-monitoring)
- [8. Grounding & Reliability Strategies](#8-grounding--reliability-strategies)
- [9. Evaluation Lifecycle](#9-evaluation-lifecycle)
- [10. Foundry Control Plane — Enterprise Governance](#10-foundry-control-plane--enterprise-governance)
- [Defense-in-Depth Checklist](#defense-in-depth-checklist)

---

## 1. End-to-End Request Flow

The complete path a user request takes through authentication, input safety, orchestration, permission-aware retrieval, output safety, and monitoring.

```mermaid
flowchart TD
    subgraph USER["👤 End User"]
        U[Authenticated User]
    end

    subgraph AUTH["🔐 Authentication & Authorization"]
        A1[Microsoft Entra ID]
        A2[RBAC Check<br/>/applications/invoke/action]
    end

    subgraph AGENT_APP["📦 Agent Application Endpoint"]
        EP["POST /responses<br/>(store=false, restricted API surface)"]
    end

    subgraph INPUT_SAFETY["🛡️ Input Filtering"]
        PS[Prompt Shields<br/>User Prompt Attacks]
        XPIA[Prompt Shields<br/>Indirect Attacks / XPIA]
        CF1[Content Filters<br/>Hate · Sexual · Violence · Self-Harm]
    end

    subgraph ORCHESTRATION["🤖 Agent Runtime"]
        ORCH[Foundry Agent Service<br/>Orchestrate Tools & Conversation]
    end

    subgraph RETRIEVAL["🔍 Permission-Aware Retrieval"]
        IQ[Foundry IQ<br/>ACLs · Purview Labels · Caller Identity]
        SEARCH[Azure AI Search<br/>Agentic Retrieval · Semantic Ranker]
    end

    subgraph OUTPUT_SAFETY["🛡️ Output Filtering"]
        GD[Groundedness Detection]
        PII[PII Detection]
        CF2[Content Filters<br/>Harm Categories · Protected Material]
    end

    subgraph MONITORING["📊 Monitoring"]
        DEF[Defender for Cloud<br/>AI-Specific Alerts]
        CP[Control Plane<br/>Guardrails · Red Teaming · Drift]
    end

    U -->|"1 · HTTPS + Entra token"| A1
    A1 -->|"2 · Validate identity"| A2
    A2 -->|"3 · Authorized"| EP
    EP -->|"4 · Prompt"| PS
    PS --> XPIA --> CF1
    CF1 -->|"5 · Clean prompt"| ORCH
    ORCH -->|"6 · Query under caller identity"| IQ
    IQ --> SEARCH
    SEARCH -->|"7 · Authorized chunks only"| ORCH
    ORCH -->|"8 · LLM completion"| GD
    GD --> PII --> CF2
    CF2 -->|"9 · Safe response"| EP
    EP -->|"10 · Response"| U

    PS -.->|alerts| DEF
    CF2 -.->|alerts| DEF
    ORCH -.->|telemetry| CP

    style AUTH fill:#e3f2fd,stroke:#1565c0
    style INPUT_SAFETY fill:#fff3e0,stroke:#e65100
    style OUTPUT_SAFETY fill:#fff3e0,stroke:#e65100
    style RETRIEVAL fill:#e8f5e9,stroke:#2e7d32
    style MONITORING fill:#f3e5f5,stroke:#6a1b9a
    style AGENT_APP fill:#fce4ec,stroke:#c62828
```

**Key takeaway:** The model never sees unauthorized content because retrieval is executed under the caller's identity, and both input and output pass through safety filters before reaching the user.

---

## 2. Identity & Access Control Layers

How Microsoft Entra ID, RBAC roles, and least-privilege principles map to Foundry resources.

```mermaid
flowchart LR
    subgraph IDENTITY["Microsoft Entra ID"]
        direction TB
        ENT[Enterprise Conditional Access]
        RBAC[Role-Based Access Control]
        AUDIT[Audit Logs]
    end

    subgraph ROLES["Permission Model"]
        direction TB
        R1["🔧 Publisher<br/>Can publish agents"]
        R2["🚀 Invoker<br/>/applications/invoke/action"]
        R3["👁️ AI User<br/>Project-level access"]
        R4["🔑 Admin<br/>Control Plane management"]
    end

    subgraph TARGETS["Protected Resources"]
        direction TB
        T1["Agent Application<br/>(dedicated endpoint)"]
        T2["Foundry Project<br/>(shared resources)"]
        T3["Control Plane<br/>(fleet governance)"]
    end

    IDENTITY --> ROLES
    R1 -->|"publish only"| T1
    R2 -->|"invoke only"| T1
    R3 -->|"broad access<br/>⚠️ shared state"| T2
    R4 -->|"admin"| T3

    subgraph PRINCIPLE["🏛️ Least Privilege Principles"]
        LP1["Separate publish ↔ invoke permissions"]
        LP2["No API key auth for agents"]
        LP3["No tokens embedded in code"]
        LP4["Prefer App endpoint over Project endpoint"]
    end

    ROLES ~~~ PRINCIPLE

    style IDENTITY fill:#e3f2fd,stroke:#1565c0
    style ROLES fill:#fff8e1,stroke:#f9a825
    style TARGETS fill:#e8f5e9,stroke:#2e7d32
    style PRINCIPLE fill:#fce4ec,stroke:#c62828
```

**Key takeaway:** Always separate publish and invoke permissions. Prefer Agent Application endpoints over direct project access to avoid broad shared state.

---

## 3. Project Sharing vs Agent Application Isolation

A side-by-side comparison of the shared-project anti-pattern versus the recommended Agent Application model.

```mermaid
flowchart TB
    subgraph DANGER["⚠️ Anti-Pattern: Share the Project"]
        direction TB
        P1[Foundry Project]
        UA1["User A"] -->|"AI User role"| P1
        UB1["User B"] -->|"AI User role"| P1
        UC1["User C"] -->|"AI User role"| P1

        P1 --- SHARED
        subgraph SHARED["Shared Resources (all users see all)"]
            S1[📁 File Storage]
            S2[💬 Thread Storage<br/>Conversation History]
            S3[🔍 Search Indexes]
            S4[🤖 All Agents]
        end
    end

    subgraph SAFE["✅ Recommended: Publish as Agent Application"]
        direction TB
        APP[Agent Application<br/>Dedicated Endpoint · Independent Identity]
        UA2["User A"] -->|"Entra + RBAC"| APP
        UB2["User B"] -->|"Entra + RBAC"| APP
        UC2["User C"] -->|"Entra + RBAC"| APP

        APP --- ISOLATED
        subgraph ISOLATED["Per-User Isolation"]
            I1["🔒 User A data<br/>not visible to B or C"]
            I2["🔒 User B data<br/>not visible to A or C"]
            I3["🔒 User C data<br/>not visible to A or B"]
        end

        APP --- RESTRICTIONS
        subgraph RESTRICTIONS["API Surface Restrictions"]
            R1["✅ POST /responses only"]
            R2["❌ /conversations"]
            R3["❌ /files"]
            R4["❌ /vector_stores"]
            R5["❌ /containers"]
            R6["store=false (no server-side storage)"]
        end
    end

    style DANGER fill:#ffebee,stroke:#c62828
    style SHARED fill:#ffcdd2,stroke:#e53935
    style SAFE fill:#e8f5e9,stroke:#2e7d32
    style ISOLATED fill:#c8e6c9,stroke:#43a047
    style RESTRICTIONS fill:#fff8e1,stroke:#f9a825
```

**Key takeaway:** Publishing as an Agent Application provides per-user data isolation and a minimal API surface. Avoid sharing project access when you only need to share an agent.

---

## 4. Permission-Aware Retrieval (RAG) Flow

How Foundry IQ enforces ACLs and Purview sensitivity labels at query time, ensuring the LLM only receives content the caller is authorized to access.

```mermaid
flowchart TD
    USER["👤 User (Entra Identity)"] -->|"query"| AGENT["🤖 Agent Runtime"]

    AGENT -->|"1 · Pass caller identity<br/>with search request"| IQ["Foundry IQ"]

    subgraph ENFORCEMENT["🔐 Query-Time Permission Enforcement"]
        direction TB
        ACL["ACL Sync<br/>Access Control Lists<br/>from source systems"]
        PURVIEW["Purview Sensitivity Labels<br/>Encrypted items require<br/>EXTRACT right"]
        ENTRA_Q["Entra Identity<br/>Query runs as caller"]
    end

    IQ --> ENFORCEMENT

    ENFORCEMENT -->|"2 · Filter to<br/>authorized docs only"| SEARCH

    subgraph SEARCH["🔍 Azure AI Search — Agentic Retrieval"]
        direction TB
        MQ["Multi-Query Pipeline<br/>Query decomposition"]
        TQ["Text Query<br/>+ Semantic Ranker (L2)"]
        VQ["Vector Query<br/>(parallel similarity search)"]
        MQ --> TQ
        MQ --> VQ
    end

    SEARCH -->|"3 · Ranked, authorized<br/>chunks only"| AGENT

    AGENT -->|"4 · Ground response<br/>on authorized content"| LLM["LLM Completion"]

    LLM -->|"5 · Grounded response"| USER

    subgraph DESIGN["📐 Index Design Best Practices"]
        direction TB
        D1["Chunked human-readable text"]
        D2["Semantic ranker config"]
        D3["Vector fields: stored=false, retrievable=false"]
        D4["Index description for multi-index routing"]
    end

    SEARCH ~~~ DESIGN

    style ENFORCEMENT fill:#e3f2fd,stroke:#1565c0
    style SEARCH fill:#e8f5e9,stroke:#2e7d32
    style DESIGN fill:#fff8e1,stroke:#f9a825
```

**Key takeaway:** The critical principle is that retrieval runs under the caller's identity. If the user doesn't have access to a document, it never reaches the LLM — eliminating the risk of model-side leakage.

---

## 5. Prompt Shields & Content Filtering Pipeline

The input-side and output-side filter stages, showing how attacks are blocked and unsafe outputs are caught before reaching the user.

```mermaid
flowchart LR
    subgraph INPUT["📥 Inbound"]
        UP[User Prompt]
        DOC[Retrieved Documents<br/>from RAG]
    end

    subgraph INPUT_FILTERS["🛡️ Input-Side Filters"]
        direction TB
        PS_USER["Prompt Shields<br/>User Prompt Attacks<br/>(jailbreak / rule-breaking)"]
        PS_INDIRECT["Prompt Shields<br/>Indirect Attacks / XPIA<br/>(cross-domain injection<br/>from documents)"]
        CF_IN["Content Filters<br/>🔴 Hate<br/>🟠 Sexual<br/>🟡 Violence<br/>🔵 Self-Harm"]
    end

    subgraph LLM["🤖 LLM"]
        MODEL[Model Completion]
    end

    subgraph OUTPUT_FILTERS["🛡️ Output-Side Filters"]
        direction TB
        CF_OUT["Content Filters<br/>Harm Categories"]
        GD["Groundedness Detection<br/>(not grounded in sources?)"]
        PII_D["PII Detection<br/>(personal info in output?)"]
        PROT["Protected Material<br/>Detection"]
    end

    subgraph OUTPUT["📤 Outbound"]
        RESP[Safe Response<br/>to User]
    end

    subgraph BLOCKED["🚫 Blocked"]
        BLK["Blocked / Filtered<br/>+ Alert to Defender"]
    end

    UP --> PS_USER
    DOC --> PS_INDIRECT
    PS_USER -->|pass| CF_IN
    PS_INDIRECT -->|pass| CF_IN
    CF_IN -->|pass| MODEL

    PS_USER -->|"⛔ attack detected"| BLK
    PS_INDIRECT -->|"⛔ injection detected"| BLK

    MODEL --> CF_OUT --> GD --> PII_D --> PROT
    PROT -->|pass| RESP

    CF_OUT -->|"⛔ unsafe"| BLK
    GD -->|"⚠️ ungrounded"| BLK
    PII_D -->|"⛔ PII leaked"| BLK

    style INPUT fill:#e3f2fd,stroke:#1565c0
    style INPUT_FILTERS fill:#fff3e0,stroke:#e65100
    style OUTPUT_FILTERS fill:#fff3e0,stroke:#e65100
    style LLM fill:#f3e5f5,stroke:#6a1b9a
    style BLOCKED fill:#ffebee,stroke:#c62828
    style OUTPUT fill:#e8f5e9,stroke:#2e7d32
```

**Key takeaway:** Both user prompts and retrieved documents are scanned for attacks before the LLM sees them. Output is checked for harm, groundedness, PII, and protected material before delivery. Prompts and completions are not stored by the filtering system.

---

## 6. Data Isolation & Network Architecture

Standard Setup vs BYO Virtual Network with private endpoints, plus project-level data isolation boundaries.

```mermaid
flowchart TB
    subgraph OPTION_A["Option A: Standard Setup (BYO Resources)"]
        direction TB
        SA_USER["👤 User"] -->|HTTPS| SA_FOUNDRY["Foundry Agent Service"]
        SA_FOUNDRY <-->|"managed connection"| SA_RESOURCES

        subgraph SA_RESOURCES["☁️ Your Azure Resources"]
            SA_FILES["📁 Files"]
            SA_THREADS["💬 Threads"]
            SA_VECTORS["🔍 Vector Stores"]
        end
    end

    subgraph OPTION_B["Option B: Standard + BYO Virtual Network"]
        direction TB
        SB_USER["👤 User"] -->|"HTTPS<br/>(private endpoint)"| SB_PE["🔒 Private Endpoint"]
        SB_PE --> SB_FOUNDRY

        subgraph VNET["🛡️ Your Virtual Network"]
            SB_FOUNDRY["Foundry Agent Service"]
            SB_FOUNDRY <--> SB_RESOURCES

            subgraph SB_RESOURCES["☁️ Your Azure Resources"]
                SB_FILES["📁 Files"]
                SB_THREADS["💬 Threads"]
                SB_VECTORS["🔍 Vector Stores"]
            end
        end

        subgraph CONTROLS["Network Controls"]
            NC1["✅ All traffic confined to VNet"]
            NC2["✅ Public inbound disabled"]
            NC3["✅ Private endpoint for access"]
            NC4["✅ Prevents data exfiltration"]
        end
    end

    subgraph ISOLATION["🏗️ Project-Level Data Isolation"]
        direction LR
        subgraph PROJ_A["Project A"]
            PA_F["Files A"]
            PA_T["Threads A"]
            PA_I["Indexes A"]
        end
        subgraph PROJ_B["Project B"]
            PB_F["Files B"]
            PB_T["Threads B"]
            PB_I["Indexes B"]
        end
        PROJ_A <-->|"❌ No cross-access"| PROJ_B
    end

    style OPTION_A fill:#e3f2fd,stroke:#1565c0
    style OPTION_B fill:#e8f5e9,stroke:#2e7d32
    style VNET fill:#c8e6c9,stroke:#388e3c
    style CONTROLS fill:#fff8e1,stroke:#f9a825
    style ISOLATION fill:#f3e5f5,stroke:#6a1b9a
    style PROJ_A fill:#e1f5fe,stroke:#0277bd
    style PROJ_B fill:#fce4ec,stroke:#c62828
```

**Key takeaway:** Store customer data in your own Azure resources. For strict data movement control, add a BYO VNet with private endpoints and disable public inbound access. Projects provide hard isolation boundaries between different workloads.

---

## 7. Defender for Cloud — AI-Specific Monitoring

The categories of AI-specific security alerts that Defender for Cloud provides for agent deployments.

```mermaid
flowchart TD
    subgraph SOURCES["Signal Sources"]
        AGENT["🤖 Agent Runtime"]
        MODEL["🧠 Model Deployment"]
        TOOLS["🔧 Tool Invocations"]
        USERS["👤 User Sessions"]
    end

    subgraph DEFENDER["🛡️ Microsoft Defender for Cloud"]
        direction TB
        ENGINE["AI Threat Detection Engine"]

        subgraph ALERTS["Alert Categories"]
            direction TB

            subgraph INJECTION["Prompt Injection"]
                A1["⚠️ Jailbreak Detected"]
                A2["⚠️ Jailbreak Blocked by Prompt Shields"]
                A3["⚠️ ASCII Smuggling Injection"]
            end

            subgraph LEAKAGE["Data Leakage"]
                A4["⚠️ Instruction Prompt Leak Detected"]
                A5["⚠️ Sensitive Data Anomaly"]
            end

            subgraph MALICIOUS["Malicious Activity"]
                A6["⚠️ Malicious URL in Model Response"]
                A7["⚠️ Malicious URL in Tool Output"]
                A8["⚠️ Anomalous Tool Invocation"]
            end

            subgraph ACCESS["Access Anomalies"]
                A9["⚠️ Suspicious User-Agent"]
                A10["⚠️ Wallet Attack Volume Anomaly"]
            end
        end
    end

    subgraph RESPONSE["Response Actions"]
        DASH["📊 Security Dashboard"]
        NOTIFY["📧 Alert Notifications"]
        CPANE["🏛️ Control Plane Integration"]
    end

    AGENT -->|telemetry| ENGINE
    MODEL -->|telemetry| ENGINE
    TOOLS -->|telemetry| ENGINE
    USERS -->|telemetry| ENGINE

    ENGINE --> ALERTS
    ALERTS --> DASH
    ALERTS --> NOTIFY
    ALERTS --> CPANE

    style SOURCES fill:#e3f2fd,stroke:#1565c0
    style DEFENDER fill:#fff3e0,stroke:#e65100
    style ALERTS fill:#fff8e1,stroke:#f9a825
    style INJECTION fill:#ffebee,stroke:#c62828
    style LEAKAGE fill:#fce4ec,stroke:#ad1457
    style MALICIOUS fill:#f3e5f5,stroke:#6a1b9a
    style ACCESS fill:#ede7f6,stroke:#4527a0
    style RESPONSE fill:#e8f5e9,stroke:#2e7d32
```

**Key takeaway:** Defender for Cloud provides purpose-built AI alerts covering prompt injection, data leakage, malicious URLs, and access anomalies. These alerts feed into the Control Plane dashboard for centralized visibility.

---

## 8. Grounding & Reliability Strategies

Four converging strategies to improve answer accuracy: retrieval quality, structured outputs, deterministic tools, and output verification.

```mermaid
flowchart TD
    subgraph GOAL["🎯 Goal: Accurate, Traceable, Reliable Answers"]
        direction TB
    end

    subgraph RETRIEVAL_QUALITY["A · Retrieval Quality"]
        direction TB
        RQ1["Agentic Retrieval<br/>Multi-query pipeline for<br/>complex questions"]
        RQ2["Semantic Ranker (L2)<br/>Re-ranks results by<br/>semantic relevance"]
        RQ3["Hybrid Search<br/>Text + Vector queries<br/>run in parallel"]
        RQ4["Index Design<br/>• Chunked readable text<br/>• Index descriptions<br/>• Vectors not retrievable"]
    end

    subgraph STRUCTURED["B · Structured Outputs"]
        direction TB
        SO1["JSON Schema Mode<br/>Strict output format"]
        SO2["Easier parsing<br/>& validation"]
        SO3["Catches malformed<br/>outputs early"]
    end

    subgraph DETERMINISTIC["C · Deterministic Tools"]
        direction TB
        DT1["Intent Routing Agent<br/>Prioritizes deterministic<br/>behavior"]
        DT2["Exact Q&A Agent<br/>Curated knowledge<br/>sources (CQA)"]
        DT3["Consistent answers<br/>for enterprise use"]
    end

    subgraph DETECTION["D · Output Verification"]
        direction TB
        GD["Groundedness Detection<br/>Flags ungrounded claims"]
        EVAL["Evaluators<br/>• Groundedness Pro<br/>• Retrieval quality<br/>• Relevance"]
    end

    RETRIEVAL_QUALITY -->|"high-quality<br/>context"| LLM["🤖 LLM<br/>Completion"]
    STRUCTURED -->|"constrained<br/>format"| LLM
    DETERMINISTIC -->|"reduce<br/>hallucination"| LLM
    LLM --> DETECTION
    DETECTION -->|"verified<br/>response"| GOAL

    style GOAL fill:#e8f5e9,stroke:#2e7d32
    style RETRIEVAL_QUALITY fill:#e3f2fd,stroke:#1565c0
    style STRUCTURED fill:#fff8e1,stroke:#f9a825
    style DETERMINISTIC fill:#f3e5f5,stroke:#6a1b9a
    style DETECTION fill:#fff3e0,stroke:#e65100
```

**Key takeaway:** Reliability comes from layering — high-quality retrieval provides better context, structured outputs reduce ambiguity, deterministic tools minimize hallucination, and groundedness detection catches what slips through.

---

## 9. Evaluation Lifecycle

The full evaluation loop from pre-production testing through post-production monitoring, with a feedback cycle back to development.

```mermaid
flowchart LR
    subgraph PRE["🧪 Pre-Production"]
        direction TB
        P1["Dataset Testing<br/>Edge cases · Adversarial inputs"]
        P2["Automated Evaluators"]

        subgraph EVAL_METRICS["Evaluation Metrics"]
            direction TB
            EM1["Groundedness / Groundedness Pro"]
            EM2["Retrieval Quality"]
            EM3["Relevance"]
            EM4["Safety"]
        end

        subgraph TOOL_EVAL["Tool Evaluators"]
            direction TB
            TE1["Tool Input Accuracy"]
            TE2["Tool Output Utilization"]
            TE3["Tool Call Success"]
        end

        P3["Human Evaluation"]
        subgraph HUMAN["Human Review Templates"]
            direction TB
            H1["👍👎 Thumbs Up/Down"]
            H2["📊 Slider Scale"]
            H3["☑️ Multiple Choice"]
            H4["✏️ Free-form Feedback"]
        end

        P1 --> P2
        P2 --> EVAL_METRICS
        P2 --> TOOL_EVAL
        P1 --> P3
        P3 --> HUMAN
    end

    subgraph DEPLOY["🚀 Deploy"]
        SHIP["Publish as<br/>Agent Application"]
    end

    subgraph POST["📊 Post-Production"]
        direction TB

        subgraph CONTINUOUS["Continuous Monitoring"]
            C1["Azure Monitor<br/>Alerts & Dashboards"]
            C2["Continuous Evaluation<br/>Sampled production traffic"]
        end

        subgraph SCHEDULED["Scheduled Activities"]
            S1["🔁 Scheduled Evaluation<br/>Periodic quality checks"]
            S2["🔴 Scheduled Red Teaming<br/>Adversarial testing"]
            S3["📉 Drift Monitoring<br/>Quality regression detection"]
        end

        subgraph STORAGE["Data Storage"]
            DS["Application Insights<br/>Evaluation data<br/>(retention policies apply)"]
        end

        CONTINUOUS --> STORAGE
        SCHEDULED --> STORAGE
    end

    PRE -->|"pass gates"| DEPLOY
    DEPLOY --> POST
    POST -->|"issues found<br/>→ iterate"| PRE

    style PRE fill:#e3f2fd,stroke:#1565c0
    style DEPLOY fill:#e8f5e9,stroke:#2e7d32
    style POST fill:#fff3e0,stroke:#e65100
    style EVAL_METRICS fill:#e8eaf6,stroke:#283593
    style TOOL_EVAL fill:#ede7f6,stroke:#4527a0
    style HUMAN fill:#fce4ec,stroke:#ad1457
    style CONTINUOUS fill:#fff8e1,stroke:#f9a825
    style SCHEDULED fill:#ffebee,stroke:#c62828
    style STORAGE fill:#f3e5f5,stroke:#6a1b9a
```

**Key takeaway:** Evaluation is continuous, not one-time. Pre-production catches issues before launch; post-production monitoring, scheduled red teaming, and drift detection catch regressions in the field. The loop feeds back to pre-production for iteration.

---

## 10. Foundry Control Plane — Enterprise Governance

Fleet-wide visibility, guardrail policies, continuous risk assessment, proactive testing, and integrated alerting across all projects.

```mermaid
flowchart TB
    subgraph ADMIN["🏛️ Control Plane — Admin Area"]
        direction TB

        subgraph VISIBILITY["👁️ Enterprise Visibility"]
            V1["All Projects & Owners"]
            V2["Compliance Posture"]
            V3["Connected Resources"]
            V4["User Management<br/>(add/remove per project)"]
        end

        subgraph GUARDRAILS["🛡️ Guardrail Policies"]
            G1["Enterprise-wide<br/>Safety Policies"]
            G2["Compliance Rules"]
            G3["Quality Standards"]
            G4["Bulk Remediation<br/>Across Fleet"]
        end

        subgraph RISK["📊 Continuous Risk Evaluation"]
            R1["Groundedness<br/>Scoring"]
            R2["Sensitive Data<br/>Leakage Detection"]
            R3["Jailbreak / XPIA<br/>Exposure Assessment"]
        end

        subgraph PROACTIVE["🔴 Proactive Testing"]
            PT1["Automated<br/>Red-Teaming Scans"]
            PT2["Drift Monitoring<br/>(quality regression)"]
            PT3["Scheduled<br/>Evaluation Runs"]
        end

        subgraph INTEGRATION["🔗 Alert Integration"]
            I1["Defender for Cloud<br/>Security Alerts"]
            I2["Microsoft Purview<br/>Data Governance Alerts"]
            I3["Unified Dashboard<br/>View"]
        end
    end

    subgraph PROJECTS["Managed Projects"]
        direction LR
        subgraph P1_BOX["Project A"]
            A1["🤖 Agent 1"]
            A2["🤖 Agent 2"]
        end
        subgraph P2_BOX["Project B"]
            B1["🤖 Agent 3"]
        end
        subgraph P3_BOX["Project C"]
            C1["🤖 Agent 4"]
            C2["🤖 Agent 5"]
        end
    end

    ADMIN -->|"policies &<br/>guardrails"| PROJECTS
    PROJECTS -->|"telemetry &<br/>compliance data"| ADMIN

    style ADMIN fill:#e3f2fd,stroke:#1565c0
    style VISIBILITY fill:#e8f5e9,stroke:#2e7d32
    style GUARDRAILS fill:#fff3e0,stroke:#e65100
    style RISK fill:#fff8e1,stroke:#f9a825
    style PROACTIVE fill:#ffebee,stroke:#c62828
    style INTEGRATION fill:#f3e5f5,stroke:#6a1b9a
    style PROJECTS fill:#eceff1,stroke:#455a64
    style P1_BOX fill:#e0f2f1,stroke:#00695c
    style P2_BOX fill:#e0f2f1,stroke:#00695c
    style P3_BOX fill:#e0f2f1,stroke:#00695c
```

**Key takeaway:** The Control Plane provides a single pane of glass for governing all agents across the enterprise — from policy enforcement and risk scoring to automated red teaming and integrated security/compliance alerts.

---

## Defense-in-Depth Checklist

| # | Layer | Action |
|---|-------|--------|
| 1 | **Authentication** | Authenticate users with Entra + RBAC (no API keys) |
| 2 | **Isolation** | Publish as Agent Application for per-user data isolation + reduced API surface |
| 3 | **Retrieval** | Use permission-aware retrieval (Foundry IQ) under caller identity with ACLs/labels |
| 4 | **Content Safety** | Enable Prompt Shields + content filtering for user attacks, indirect/XPIA attacks, groundedness, and PII |
| 5 | **Network** | Use Standard Setup (BYO resources); add BYO VNet + private endpoints for strict data control |
| 6 | **Monitoring** | Turn on Defender for Cloud alerts + Control Plane guardrails, red teaming, drift monitoring |
| 7 | **Evaluation** | Evaluate continuously with human eval + automated evaluators + scheduled red teaming |
