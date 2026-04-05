# Microsoft Foundry — Prompt Injection Defenses & Security Boundaries
## 10 Mermaid Diagrams

---

## 1. Defense-in-Depth Layer Model

```mermaid
graph TB
    subgraph L1["Layer 1 — Instruction & Context Integrity"]
        PS[Prompt Shields]
        SP[Spotlighting]
        PST[Prompt Structuring]
    end

    subgraph L2["Layer 2 — Agent & Tool Governance"]
        TA[Task Adherence]
        TG[Tool-Level Guardrails]
        GW[AI Gateway Mediation]
        AID[Identity-Scoped Tool Auth]
    end

    subgraph L3["Layer 3 — Data & Network Isolation"]
        PE[Private Endpoints]
        DD[Deny-by-Default Egress]
        ENC[Encryption & CMK]
        SM[Secrets Management]
    end

    subgraph L4["Layer 4 — Fleet Governance & Detection"]
        GP[Guardrail Policies]
        CP[Compliance / Control Plane]
        AM[Abuse Monitoring]
        DEF[Defender Threat Protection]
    end

    ATK((Prompt Injection<br/>Attempt)) --> L1
    L1 -->|if bypassed| L2
    L2 -->|if bypassed| L3
    L3 -->|if bypassed| L4

    style ATK fill:#e74c3c,color:#fff,stroke:#c0392b
    style L1 fill:#f0f4ff,stroke:#3498db
    style L2 fill:#fff8e1,stroke:#f39c12
    style L3 fill:#e8f5e9,stroke:#27ae60
    style L4 fill:#fce4ec,stroke:#e91e63
```

---

## 2. Prompt & Data Flow with Security Boundaries

```mermaid
flowchart LR
    subgraph CUST["Customer Environment"]
        U[End User]
        APP[App / UI]
    end

    subgraph GOV["Governance & Mediation"]
        GW[AI Gateway<br/>APIM]
    end

    subgraph FOUNDRY["Foundry Resource Boundary"]
        subgraph PRJ["Project Boundary"]
            GR_IN[Guardrails:<br/>Input Scan]
            MD[Model<br/>Deployment]
            AG[Agent Runtime<br/>Managed Compute]
            GR_OUT[Guardrails:<br/>Output Scan]
        end
    end

    subgraph KNOW["Knowledge & Tools"]
        IQ[Foundry IQ /<br/>Azure AI Search]
        DS[(Enterprise<br/>Data Sources)]
        MCP[MCP Tools /<br/>External APIs]
    end

    U --> APP --> GW --> GR_IN --> MD --> AG
    AG -->|retrieve| IQ --> DS
    AG -->|tool call| MCP
    MCP -->|tool response| AG
    AG --> GR_OUT --> APP --> U
```

---

## 3. Three Prompt Injection Attack Goals vs. Defensive Layers

```mermaid
flowchart TB
    subgraph ATTACKS["Attack Goals"]
        A1["1 — Instruction Override<br/>/ Jailbreak"]
        A2["2 — Indirect Injection<br/>Context Hijack"]
        A3["3 — Data Exfil /<br/>Harmful Tool Action"]
    end

    subgraph DEFENSES["Primary Defensive Layers"]
        PS[Prompt Shields<br/>User Prompt Attack]
        SP[Spotlighting<br/>Base64 Tagging]
        PSD[Prompt Shields<br/>Document Attack]
        TA[Task Adherence]
        RBAC[Azure RBAC<br/>Least Privilege]
        AID[Agent Identity<br/>Scoped Tokens]
        NET[Network Isolation<br/>Deny-by-Default]
        DLP[Foundry Tools<br/>DLP Egress Allowlist]
        PAR[Permission-Aware<br/>Retrieval]
    end

    A1 --> PS
    A2 --> SP
    A2 --> PSD
    A2 --> TA
    A3 --> RBAC
    A3 --> AID
    A3 --> NET
    A3 --> DLP
    A3 --> PAR

    style A1 fill:#e74c3c,color:#fff
    style A2 fill:#e67e22,color:#fff
    style A3 fill:#8e44ad,color:#fff
```

---

## 4. Guardrail Intervention Points in Agentic Workflows

```mermaid
flowchart TB
    UI["🧑 User Input"] --> SCAN_IN["🛡️ Scan: User Input<br/><i>Prompt Shields — user prompt attack</i><br/><i>Prompt Shields — document attack</i><br/><i>Content filters</i>"]
    SCAN_IN --> CORE["🤖 Model / Agent Reasoning"]
    CORE --> SCAN_TC["🛡️ Scan: Tool Call<br/><i>Task Adherence</i><br/><i>Content filters — agents preview</i>"]
    SCAN_TC --> TOOL["🔧 Tool Execution"]
    TOOL --> SCAN_TR["🛡️ Scan: Tool Response<br/><i>Prompt Shields — document attack</i><br/><i>Content filters — agents preview</i>"]
    SCAN_TR --> CORE
    CORE --> SCAN_OUT["🛡️ Scan: Output<br/><i>Content filters</i><br/><i>Guardrail actions</i>"]
    SCAN_OUT --> USER["🧑 Return to User"]

    style SCAN_IN fill:#dbeafe,stroke:#2563eb
    style SCAN_TC fill:#fef3c7,stroke:#d97706
    style SCAN_TR fill:#fef3c7,stroke:#d97706
    style SCAN_OUT fill:#dbeafe,stroke:#2563eb
```

---

## 5. Foundry Resource → Project → Agent Boundary Hierarchy

```mermaid
graph TB
    TENANT["Azure Tenant<br/><i>Identity & cross-customer isolation</i>"]

    subgraph RES["Foundry Resource<br/><i>Admin / security boundary</i>"]
        direction TB
        GOV["Governance: Networking,<br/>Deployments, Guardrail Policies"]

        subgraph P1["Project A — Dev"]
            AG1[Agent 1]
            FILES1[Files]
            EVAL1[Evaluations]
        end

        subgraph P2["Project B — Prod"]
            AG2[Agent 2]
            FILES2[Files]
            EVAL2[Evaluations]
        end
    end

    TENANT --> RES
    GOV -.->|enforces baseline| P1
    GOV -.->|enforces baseline| P2

    style TENANT fill:#f3e8ff,stroke:#7c3aed
    style RES fill:#eff6ff,stroke:#3b82f6
    style P1 fill:#ecfdf5,stroke:#10b981
    style P2 fill:#ecfdf5,stroke:#10b981
```

---

## 6. Prompt Shields + Spotlighting Detail

```mermaid
flowchart LR
    subgraph INPUT["Incoming Content"]
        UP[User Prompt]
        DOC[Retrieved Document /<br/>Tool Response]
    end

    subgraph SHIELDS["Prompt Shields"]
        UPA["User Prompt Attack<br/>Detection"]
        DA["Document Attack<br/>Detection"]
    end

    subgraph SPOT["Spotlighting"]
        B64["Base64 Encoding +<br/>Low-Trust Tagging"]
    end

    subgraph ACTIONS["Enforcement"]
        ANN[Annotate]
        BLK[Block]
    end

    UP --> UPA
    DOC --> B64 --> DA
    DOC --> DA
    UPA -->|detected| ANN
    UPA -->|detected| BLK
    DA -->|detected| ANN
    DA -->|detected| BLK
    UPA -->|clean| MODEL["Model Inference"]
    DA -->|clean| MODEL

    style SHIELDS fill:#dbeafe,stroke:#2563eb
    style SPOT fill:#fef9c3,stroke:#ca8a04
    style BLK fill:#fecaca,stroke:#dc2626
```

---

## 7. Agent Identity & Tool Authentication Flow

```mermaid
sequenceDiagram
    participant U as End User
    participant AG as Agent Runtime
    participant EID as Entra ID
    participant TOOL as Downstream Tool / API
    participant KV as Key Vault

    U->>AG: Request (user auth token)
    AG->>EID: Request agent access token<br/>(managed identity / identity blueprint)
    EID-->>AG: Scoped OAuth token
    AG->>TOOL: Tool call + bearer token<br/>(least-privilege scope)
    TOOL-->>AG: Tool response
    Note over AG,KV: Secrets stored in Key Vault,<br/>never embedded in prompts
    AG->>U: Response (filtered by guardrails)
```

---

## 8. Network Isolation & Egress Control Architecture

```mermaid
flowchart TB
    subgraph VNET["Customer VNet"]
        SUBNET["Agent Compute Subnet<br/><i>Container injection</i>"]
        PE_F["Private Endpoint:<br/>Foundry"]
        PE_S["Private Endpoint:<br/>Azure AI Search"]
        PE_ST["Private Endpoint:<br/>Storage"]
    end

    subgraph FOUNDRY_SVC["Foundry Service"]
        AGENT["Agent Runtime"]
        DLP["DLP Egress Allowlist<br/><i>restrictOutboundNetworkAccess=true</i><br/><i>allowedFqdnList</i>"]
    end

    INTERNET((Internet))

    SUBNET --> PE_F --> AGENT
    AGENT --> PE_S
    AGENT --> PE_ST
    AGENT -->|denied by default| INTERNET
    DLP -->|only approved FQDNs| INTERNET

    style INTERNET fill:#fecaca,stroke:#dc2626
    style VNET fill:#ecfdf5,stroke:#10b981
    style DLP fill:#fff7ed,stroke:#ea580c
```

---

## 9. Shared Responsibility Model for Prompt Injection

```mermaid
graph TB
    subgraph MSFT["Microsoft (Platform) Responsibility"]
        M1[Tenant & model-provider isolation]
        M2[Model runtime scanning & VM isolation]
        M3[Prompt Shields & Spotlighting engine]
        M4[Abuse monitoring infrastructure]
        M5[Defender for AI threat protection]
        M6[Guardrail policy enforcement engine]
    end

    subgraph CUST["Customer (Application) Responsibility"]
        C1[Prompt structuring & instruction separation]
        C2[RBAC & least-privilege configuration]
        C3[Network isolation setup]
        C4[Tool selection & permission scoping]
        C5[Guardrail enablement & tuning]
        C6[HITL gates for high-risk actions]
        C7[Red teaming & evaluation pipelines]
        C8[Incident response & log correlation]
    end

    subgraph SHARED["Shared"]
        S1[Permission-aware retrieval config]
        S2[Agent identity provisioning]
        S3[MCP tool governance]
    end

    style MSFT fill:#dbeafe,stroke:#2563eb
    style CUST fill:#fef3c7,stroke:#d97706
    style SHARED fill:#f3e8ff,stroke:#7c3aed
```

---

## 10. Mitigation Effectiveness Heat Map (Boundary vs. Attack Goal)

```mermaid
block-beta
    columns 4
    HEADER["Security Boundary"] GOAL1["Jailbreak /<br/>Override"] GOAL2["Indirect<br/>Injection"] GOAL3["Data Exfil /<br/>Tool Abuse"]

    B1["Prompt Shields"]:1 H1["🟢 HIGH"]:1 H2["🟢 HIGH"]:1 H3["🟡 MED"]:1
    B2["Spotlighting"]:1 S1["🔵 LOW"]:1 S2["🟢 HIGH"]:1 S3["🔵 LOW"]:1
    B3["Task Adherence"]:1 T1["🟡 MED"]:1 T2["🟢 HIGH"]:1 T3["🟢 HIGH"]:1
    B4["Azure RBAC"]:1 R1["🔵 LOW"]:1 R2["🔵 LOW"]:1 R3["🟢 HIGH"]:1
    B5["Agent Identity"]:1 I1["🔵 LOW"]:1 I2["🔵 LOW"]:1 I3["🟢 HIGH"]:1
    B6["Network Isolation"]:1 N1["🔵 LOW"]:1 N2["🔵 LOW"]:1 N3["🟢 HIGH"]:1
    B7["Permission-Aware<br/>Retrieval"]:1 P1["🔵 LOW"]:1 P2["🟡 MED"]:1 P3["🟢 HIGH"]:1
    B8["Guardrail Policies"]:1 G1["🟡 MED"]:1 G2["🟡 MED"]:1 G3["🟡 MED"]:1
    B9["Abuse Monitoring"]:1 A1["🟡 MED"]:1 A2["🟡 MED"]:1 A3["🟡 MED"]:1
    B10["AI Gateway"]:1 W1["🟡 MED"]:1 W2["🔵 LOW"]:1 W3["🟡 MED"]:1
```

---

*Each diagram corresponds to a major section or concept from the report on Prompt Injection Defenses and Security Boundaries in Microsoft Foundry.*