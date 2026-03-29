# Enterprise Work Boundary Mermaid Diagrams

## 01 Enterprise Work Stack

Shows how a company decomposes from enterprise-scale work down to case, task, decision, and machine-run action.

```mermaid
flowchart TB
    Market[Market demand, capital, talent, regulation] --> Enterprise[Enterprise]
    Enterprise --> BU[Business unit or P and L]
    BU --> VS[Value stream]
    VS --> Capability[Capability]
    Capability --> Function[Function]
    Function --> Team[Team]
    Team --> Role[Role]
    Role --> Workflow[Workflow]
    Workflow --> Case[Case or transaction]
    Case --> Task[Task]
    Case --> Decision[Decision]
    Case --> Machine[Machine or AI action]
    Task --> Output[Artifact, state change, or outcome]
    Decision --> Output
    Machine --> Output
```

## 02 Canonical Unit of Work

A unit of work is a bounded transformation: triggered, processed, governed, and handed to the next owner with evidence.

```mermaid
flowchart LR
    Trigger[Trigger] --> Input[Input object]

    subgraph Boundary[Unit of work boundary]
        Input --> Actor[Actor or mechanism]
        Actor --> Method[Transformation method]
        Method --> Decision{Decision logic}
        Decision --> Output[Output]
    end

    Systems[Systems and data] -. inform .-> Method
    Systems -. constrain .-> Decision
    Output --> Consumer[Next owner or consumer]
    Output --> Evidence[Controls and evidence]
    Evidence --> Feedback[Feedback loop]
    Feedback -. improves .-> Trigger
```

## 03 Boundary Taxonomy

The enterprise is shaped by several boundary families, not just process steps.

```mermaid
flowchart TB
    B[Enterprise work boundaries] --> EX[External exchange]
    B --> ST[Structural]
    B --> FL[Flow]
    B --> DI[Digital and information]
    B --> CT[Control and temporal]

    EX --> EX1[Customer and market]
    EX --> EX2[Supplier and partner]
    EX --> EX3[Regulatory and legal]
    EX --> EX4[Capital and owner]
    EX --> EX5[Talent and labor market]

    ST --> ST1[Legal entity]
    ST --> ST2[Business unit]
    ST --> ST3[Product or service]
    ST --> ST4[Channel]
    ST --> ST5[Geography]
    ST --> ST6[Function, team, role]

    FL --> FL1[Intake and qualification]
    FL --> FL2[Prioritization and assignment]
    FL --> FL3[Handoff and approval]
    FL --> FL4[Queue and completion]
    FL --> FL5[Exception and feedback]

    DI --> DI1[Applications]
    DI --> DI2[Data domains]
    DI --> DI3[Identity and access]
    DI --> DI4[Trust zones]
    DI --> DI5[Knowledge and integrations]
    DI --> DI6[Human, automation, and AI]

    CT --> CT1[Budget]
    CT --> CT2[Quality]
    CT --> CT3[Risk and compliance]
    CT --> CT4[Segregation of duties]
    CT --> CT5[SLA, planning, shift, release, close]
```

## 04 External Exchange Boundaries

External boundaries are where demand, money, obligations, and capacity enter or leave the firm.

```mermaid
flowchart LR
    Customer[Customer and market] --> Demand[Intake and demand sensing]
    Delivery[Delivery and service] --> Customer

    Supplier[Supplier and partner] --> Ops[Operations]
    Ops --> Supplier

    Regulator[Regulatory and legal environment] --> Governance[Compliance and governance]
    Governance --> Regulator

    Capital[Capital and owner] --> Strategy[Strategy and allocation]
    Strategy --> Capital

    Labor[Talent and labor market] --> Talent[Talent acquisition and workforce]
    Talent --> Labor

    subgraph Enterprise[Enterprise]
        Demand --> Ops
        Ops --> Delivery
        Strategy --> Ops
        Talent --> Ops
        Governance --> Ops
    end
```

## 05 Structural Boundaries

A single work unit is framed by several structural axes at the same time.

```mermaid
flowchart TB
    WU[Work unit] --> LE[Legal entity]
    WU --> BU[Business unit or P and L]
    WU --> RM[Revenue model]
    WU --> PF[Portfolio or initiative]
    WU --> PS[Product or service]
    WU --> CH[Channel]
    WU --> SE[Customer segment]
    WU --> GEO[Geography]
    WU --> FN[Function]
    WU --> TM[Team]
    WU --> RL[Role]
```

## 06 Flow Boundaries State Machine

This captures the real lifecycle of a work object, including waiting, approval, exception, and learning.

```mermaid
stateDiagram-v2
    [*] --> Intake
    Intake --> Qualification
    Qualification --> Rejected: invalid or out of scope
    Qualification --> Prioritized: valid

    Prioritized --> Assigned

    state "In progress" as In_Progress
    state "Approval pending" as Approval_Pending

    Assigned --> In_Progress
    In_Progress --> Waiting: dependency or queue
    Waiting --> In_Progress: resumed
    In_Progress --> Approval_Pending: decision needed
    Approval_Pending --> In_Progress: approved
    Approval_Pending --> Exception: rejected or missing data
    In_Progress --> Completed
    Completed --> Closed: evidence captured
    Exception --> Rework
    Rework --> In_Progress
    Closed --> Learning
    Learning --> [*]
```

## 07 Digital and Information Boundaries

Work crosses system, data, access, trust, documentation, and integration boundaries as it moves through the enterprise.

```mermaid
flowchart TB
    WO[Work object] --> APP[Application or system]
    APP --> DATA[Authoritative data domain]
    APP --> IAM[Identity and access]
    APP --> ZONE[Security and trust zone]
    APP --> DOCS[Knowledge and documentation]
    APP --> API[Integration and API boundary]
    APP --> EXEC[Human, automation, and AI execution]

    DATA --> API
    IAM --> EXEC
    DOCS --> EXEC
    ZONE --> API
```

## 08 Control and Temporal Gates

Operational flow is continuously shaped by financial, quality, risk, timing, and contractual constraints.

```mermaid
flowchart LR
    Demand[Demand or request] --> Budget{Budget authority}
    Budget --> Quality{Quality gate}
    Quality --> Risk{Risk and compliance}
    Risk --> SoD{Segregation of duties}
    SoD --> SLA[Service level clock]
    SLA --> Plan[Planning cadence]
    Plan --> Shift[Shift or time zone handoff]
    Shift --> Release[Release or schedule window]
    Release --> Close[Period close or lifecycle checkpoint]
    Close --> Contract[Contract term or renewal boundary]
```

## 09 Enterprise Work Class Taxonomy

Core production work is only part of the operating load; hidden but essential work classes often dominate delay and cost.

```mermaid
flowchart TB
    Work[Enterprise work] --> Core[Core value creation]
    Work --> Hidden[Non obvious but essential]

    Core --> Sensing[Sensing and interpretation]
    Core --> Commit[Commitment and allocation]
    Core --> Demand[Demand generation]
    Core --> Commercial[Commercial conversion]
    Core --> Create[Creation and change]
    Core --> Fulfill[Fulfillment and service delivery]
    Core --> Enable[Support and enablement]

    Hidden --> Coord[Coordination and orchestration]
    Hidden --> Control[Control and assurance]
    Hidden --> Recover[Exception and recovery]
    Hidden --> Learn[Learning and improvement]
    Hidden --> Maintain[Asset and platform maintenance]
    Hidden --> Relate[Relationship and governance]
    Hidden --> AI[AI and automation execution]
```

## 10 Real Operating Model Beyond the Happy Path

This overlay shows why the true operating model includes coordination, controls, exceptions, learning, maintenance, and AI.

```mermaid
flowchart TB
    Trigger[Demand or trigger] --> Core1[Core processing]
    Core1 --> Core2[Fulfillment or delivery]
    Core2 --> Decision{Exception or defect}
    Decision -->|No| Core3[Closure]
    Decision -->|Yes| Recovery[Recovery and rework]
    Recovery --> Core2

    Coordination[Coordination and orchestration] -. spans .-> Core1
    Coordination -. spans .-> Core2
    Coordination -. spans .-> Core3

    Control[Control and assurance] --> Gate[Quality, security, and compliance gates]
    Gate --> Core2

    Maintain[Asset and platform maintenance] -. enables .-> Core1
    AI[AI and automation] -. routes or accelerates .-> Core1
    Relate[Relationship and governance] -. informs .-> Trigger

    Core3 --> Learning[Learning and improvement]
    Learning --> Standards[Updated rules, SOPs, and automation]
    Standards --> Core1
```

## 11 Boundary Failure Modes

Most friction appears between steps, teams, systems, or authorities rather than inside a single task.

```mermaid
flowchart TD
    Failure[Boundary failure modes] --> M1[Artifact created but system state unchanged]
    Failure --> M2[Handoff occurs but context is lost]
    Failure --> M3[Approval exists but threshold or owner is unclear]
    Failure --> M4[Automation handles only the normal path]
    Failure --> M5[Exceptions accumulate in invisible queues]
    Failure --> M6[Functions optimize conflicting metrics]
    Failure --> M7[Shadow processes bypass controls]

    M1 --> C1[Manual follow up and audit risk]
    M2 --> C2[Delay, rework, and ownership confusion]
    M3 --> C3[Escalation and decision latency]
    M4 --> C4[Human backlog outside the dashboard]
    M5 --> C5[Aging work and SLA failure]
    M6 --> C6[Local efficiency but global delay]
    M7 --> C7[Risk exposure and poor traceability]
```

## 12 Human Automation AI Execution Model

Modern enterprises run work through a mix of rules, human judgment, and AI assistance with explicit review and monitoring loops.

```mermaid
flowchart LR
    Event[Event or request] --> Triage{Route}
    Triage -->|Deterministic and low risk| Bot[Workflow bot or rule engine]
    Triage -->|Ambiguous but pattern rich| AI[AI assistant]
    Triage -->|Sensitive or novel| Human[Human owner]

    Bot --> Update[System update]
    AI --> Draft[Recommendation or draft]
    Draft --> Review{Human review}
    Human --> Review

    Review -->|Approve| Update
    Review -->|Reject| Exception[Exception queue]

    Update --> Monitor[Monitoring and evidence]
    Monitor --> Improve[Prompt, rule, and SOP updates]
    Improve --> Triage
```

## 13 Lead to Order Value Stream

A sale is not one unit of work; it is a chain of bounded transformations across multiple functions.

```mermaid
flowchart LR
    subgraph Marketing[Marketing]
        Lead[Lead]
    end

    subgraph Sales[Sales]
        Qualify[Qualify]
        Opportunity[Opportunity]
        Discovery[Discovery]
        Quote[Quote and proposal]
    end

    subgraph Finance_Legal[Finance and legal]
        Approval[Commercial approval]
        Contract[Contract]
    end

    subgraph Order_Management[Order management]
        Order[Booked order]
    end

    Lead --> Qualify --> Opportunity --> Discovery --> Quote --> Approval --> Contract --> Order
    Approval -. rejected .-> Quote
```

## 14 Order to Cash Value Stream

Revenue is only realized after fulfillment, invoicing, payment, and reconciliation cross their own boundaries.

```mermaid
flowchart LR
    subgraph Operations[Operations]
        Order[Booked order]
        Fulfill[Fulfillment]
        Ship[Ship or provision]
    end

    subgraph Finance[Finance]
        Invoice[Invoice]
        Pay[Payment]
        Reconcile[Reconcile]
        Closed[Cash applied and case closed]
    end

    subgraph Recovery[Exception handling]
        Dispute{Dispute}
        Resolve[Dispute resolution]
    end

    Order --> Fulfill --> Ship --> Invoice --> Dispute
    Dispute -->|No| Pay --> Reconcile --> Closed
    Dispute -->|Yes| Resolve --> Pay
```

## 15 Issue to Resolution Value Stream

Exception and recovery work is often the true operating model, especially in service, support, security, and operations.

```mermaid
flowchart LR
    subgraph Intake[Intake]
        Issue[Issue, ticket, or alert]
        Triage[Triage]
    end

    subgraph Analysis[Analysis and action]
        Diagnose[Diagnose]
        Fix[Fix or workaround]
        Validate[Validate]
        Escalate[Escalate to specialist]
    end

    subgraph Communication[Communication and closure]
        Update[Customer or stakeholder update]
        Close[Closure evidence]
    end

    Issue --> Triage --> Diagnose --> Fix --> Validate
    Validate -->|Resolved| Update --> Close
    Validate -->|Not resolved| Escalate --> Diagnose
```
