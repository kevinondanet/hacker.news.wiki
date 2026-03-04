# Agentic Engineering Patterns - Mermaid Diagrams for GitHub Wiki

These diagrams are GitHub Wiki-ready Mermaid blocks.

## 1) Agentic engineering overview

```mermaid
flowchart TD
    A[Idea or bug] --> B[Spec or plan]
    B --> C[Human review]
    C --> D[Agent implementation]
    D --> E[Lint and type checks]
    E --> F[Tests and evals]
    F --> G[Human checkpoint]
    G --> H[Small PR]
    H --> I[Merge]
    I --> J[Update docs and rules]
```

## 2) Spec or plan first

```mermaid
flowchart LR
    A[Problem statement] --> B[Draft feature spec]
    B --> C[Constraints]
    B --> D[Acceptance criteria]
    B --> E[Non goals]
    C --> F[Implementation plan]
    D --> F
    E --> F
    F --> G[Review plan]
    G --> H{Clear enough?}
    H -- No --> B
    H -- Yes --> I[Implement]
```

## 3) Numbered task tree

```mermaid
flowchart TD
    A[Feature request] --> B[1.0 Export customer data]
    B --> C[1.1 Define output schema]
    B --> D[1.2 Add API endpoint]
    B --> E[1.3 Add UI button]
    B --> F[1.4 Add verification]
    D --> G[1.2.1 Authentication check]
    D --> H[1.2.2 Streaming response]
    F --> I[1.4.1 Unit tests]
    F --> J[1.4.2 Integration test]
```

## 4) Red and green TDD loop

```mermaid
flowchart TD
    A[Write or update test] --> B[Run test]
    B --> C{Fails first?}
    C -- No --> D[Rewrite test]
    D --> A
    C -- Yes --> E[Implement minimal change]
    E --> F[Run full checks]
    F --> G{All green?}
    G -- No --> E
    G -- Yes --> H[Refactor]
    H --> I[Run checks again]
    I --> J[Commit small diff]
```

## 5) Harness driven development

```mermaid
flowchart TD
    A[Agent proposes change] --> B[Compile]
    B -- Fail --> A
    B -- Pass --> C[Lint]
    C -- Fail --> A
    C -- Pass --> D[Unit tests]
    D -- Fail --> A
    D -- Pass --> E[Integration or UI tests]
    E -- Fail --> A
    E -- Pass --> F[Benchmarks or evals]
    F -- Fail --> A
    F -- Pass --> G[Candidate PR]
```

## 6) Review upstream instead of downstream

```mermaid
flowchart LR
    subgraph OldFlow[Late review workflow]
        A1[Large code diff] --> A2[Late human review]
        A2 --> A3[Archaeology]
        A3 --> A4[Major rework]
    end

    subgraph NewFlow[Upstream review workflow]
        B1[Spec and plan review] --> B2[Guided implementation]
        B2 --> B3[Small targeted review]
        B3 --> B4[Fast approval]
    end
```

## 7) Small atomic PRs

```mermaid
flowchart TD
    A[Feature request] --> B[Slice into independent tasks]
    B --> C1[Schema change]
    B --> C2[API change]
    B --> C3[UI change]
    B --> C4[Docs change]
    C1 --> D1[PR 1]
    C2 --> D2[PR 2]
    C3 --> D3[PR 3]
    C4 --> D4[PR 4]
    D1 --> E[Independent review and merge]
    D2 --> E
    D3 --> E
    D4 --> E
```

## 8) Human checkpoints at decision forks

```mermaid
sequenceDiagram
    participant Eng as Engineer
    participant Agent as Agent
    participant Harness as Harness

    Eng->>Agent: Define task, constraints, and risk areas
    Agent->>Eng: Propose plan
    Eng->>Agent: Approve or revise plan
    Agent->>Harness: Run checks during implementation
    Harness-->>Agent: Failures and signals
    Agent->>Eng: Ask for decision at architecture fork
    Eng->>Agent: Confirm chosen path
    Agent->>Eng: Submit small PR with evidence
```

## 9) Externalize tacit repo knowledge

```mermaid
flowchart LR
    A[Senior engineer knowledge] --> B[AGENTS.md]
    A --> C[Architecture docs]
    A --> D[Spec templates]
    A --> E[Good code examples]
    B --> F[Agent context]
    C --> F
    D --> F
    E --> F
    F --> G[More consistent output]
```

## 10) Separate roles or passes

```mermaid
flowchart LR
    A[Planner] --> B[Implementer]
    B --> C[Reviewer]
    C --> D[QA]
    D --> E[Security]
    E --> F[Human approver]

    C -- Reject --> B
    D -- Fail --> B
    E -- Risk found --> B
```

## 11) Review the tests, not just the code

```mermaid
flowchart TD
    A[New test] --> B{Fails before the fix?}
    B -- No --> X[Reject or rewrite]
    B -- Yes --> C{Fails when behavior regresses?}
    C -- No --> X
    C -- Yes --> D{Too brittle or tautological?}
    D -- Yes --> Y[Refine assertions]
    Y --> A
    D -- No --> E[Keep test]
```

## 12) Guardrail stack

```mermaid
flowchart TD
    A[Proposed change] --> B[Repo rules]
    B --> C[Static typing]
    C --> D[Lint rules]
    D --> E[Custom policy checks]
    E --> F[Test suite]
    F --> G[Per PR environment]
    G --> H[Logs and traces]
    H --> I[Merge gate]
```

## 13) Parallel agent orchestration with a merge gate

```mermaid
flowchart TD
    A[Backlog] --> B1[Task A]
    A --> B2[Task B]
    A --> B3[Task C]

    B1 --> C1[Agent 1]
    B2 --> C2[Agent 2]
    B3 --> C3[Agent 3]

    C1 --> D1[Checks]
    C2 --> D2[Checks]
    C3 --> D3[Checks]

    D1 --> E[Human integration review]
    D2 --> E
    D3 --> E

    E --> F[Merge]
```

## 14) Anti pattern: giant unreviewed PR

```mermaid
flowchart TD
    A[Loose prompt] --> B[Agent writes a huge diff]
    B --> C[Single giant PR]
    C --> D[Reviewer bottleneck]
    D --> E[Shallow review]
    E --> F[Hidden bugs and drift]
    F --> G[Long lived tech debt]
```

## 15) Continuous improvement from review feedback

```mermaid
flowchart TD
    A[PR review comments] --> B[Find repeated issue]
    B --> C[Turn issue into rule or example]
    C --> D[Update AGENTS.md and templates]
    D --> E[Agent uses better context]
    E --> F[Higher quality next PR]
    F --> G[Lower review friction]
```
