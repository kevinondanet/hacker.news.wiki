# Claude Opus 4.6 Agent Teams Experimental Feature

## Search plan and scope

**Exact search queries used (verbatim):**

1. "Claude Opus 4.6 teams multi-agent experimental feature"  
2. "site:docs.anthropic.com teams multi-agent API"  
3. "Claude Opus 4.6 release notes Anthropic"  
4. "Anthropic teams feature experimental multi-agent "teams""  
5. "site:platform.claude.com/docs "agent teams""  
6. "site:code.claude.com "agent teams" permissions mailbox task list"  
7. "claude-agent-sdk multi agent teams"  
8. "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS settings.json"  
9. "site:code.claude.com "agent teams" plan"  
10. "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS current plan warning"  
11. "agent teams claude code availability Max Team Enterprise"  
12. "site:code.claude.com sandboxing isolates bash commands network filesystem Claude Code"  
13. "site:code.claude.com permissions mode acceptEdits bypassPermissions dangerously-skip-permissions"  
14. "site:code.claude.com data retention conversations saved locally resume feature"  
15. "site:code.claude.com monitoring usage OTEL_RESOURCE_ATTRIBUTES team.id"  
16. "site:github.com/anthropics/claude-code issues "agent teams""  
17. "site:github.com/anthropics/claude-agent-sdk issues "team""  
18. "site:github.com/anthropics/claude-code "TeammateIdle" hook"  
19. "r/ClaudeCode agent teams issues tmux messages"  
20. "Claude Opus 4.6 system card pdf"  
21. "site:anthropic.com "Opus 4.6" system card"  
22. "site:platform.claude.com "Opus 4.6" "system card""  
23. "site:docs.anthropic.com /v1/messages anthropic api"  
24. "site:docs.anthropic.com authentication x-api-key anthropic-version"  
25. "site:docs.anthropic.com rate limits"  
26. "site:platform.claude.com/docs messages api reference"

**Sites prioritized (highest to lowest):**

- Official docs and release notes from entity["company","Anthropic","ai company, san francisco"]: `anthropic.com` (News + Engineering), `code.claude.com` (Claude Code Docs), `docs.anthropic.com` / `platform.claude.com` (Claude API + platform docs). citeturn25view0turn23search25turn27view0turn21view0turn0search0  
- Official open-source repos and issue trackers (for changelogs, bugs, and community DX signals), primarily on entity["company","GitHub","code hosting platform"]. citeturn27view0turn23search2turn23search4turn23search17  
- Reputable secondary sources: technical writeups and forum threads (e.g., GitHub issues, practitioner blogs, and Reddit) to capture real-world behavior and gaps. citeturn23search28turn23search33turn23search3  

**Scope choice (important clarification):** In the sources, the multi-agent/teams capability linked to "Claude Opus 4.6" is exposed primarily as **"agent teams" inside Claude Code** (a product/tooling environment), described as a **research preview / experimental** feature, rather than a standalone public "Teams API" endpoint. citeturn24view2turn23search25turn27view0  

**Limitations encountered:** The Opus 4.6 system card is referenced from several official pages, but the PDF itself could not be retrieved in this environment from the CDN URL; details that are only in that PDF are marked **unspecified** unless corroborated elsewhere. citeturn25view0turn24view2  

## Executive summary and maturity assessment

**What it is:** "Agent teams" are a multi-agent coordination feature introduced alongside Claude Opus 4.6 that lets you spin up **multiple Claude Code sessions** and have them work in parallel "as a team," with **shared tasks**, **inter-agent messaging**, and a **central team lead**. citeturn23search25turn24view2  

**What it's for:** Official guidance emphasizes that agent teams are "best for tasks that split into independent, read-heavy work like codebase reviews," and Claude Code provides mechanisms to take over control of a subagent/teammate interactively (e.g., keyboard navigation and tmux integration are explicitly mentioned). citeturn24view2turn18view0  

**Maturity / stability level:** The feature is explicitly labeled as both **"research preview"** (in the Opus 4.6 announcement) and **"experimental and disabled by default"** (in Claude Code documentation), with "known limitations around session resumption, task coordination, and shutdown behavior." Therefore, maturity = **experimental / research preview** (not GA). citeturn24view2turn23search25turn27view0  

```mermaid
---
title: "Diagram 1 — Feature Maturity Lifecycle"
---
graph LR
    A["🔬 Research Preview<br/><i>Feb 5 2026</i>"] --> B["🧪 Experimental<br/><i>Disabled by default</i>"]
    B --> C["⚠️ Known Limitations<br/><i>Session resumption,<br/>task coordination,<br/>shutdown behavior</i>"]
    C -.-> D["🚀 GA<br/><i>Not yet reached</i>"]

    style A fill:#4a90d9,stroke:#2c5f8a,color:#fff
    style B fill:#e8a838,stroke:#b07a1a,color:#fff
    style C fill:#d94a4a,stroke:#a02c2c,color:#fff
    style D fill:#888,stroke:#666,color:#fff,stroke-dasharray: 5 5
```

## Official feature description and interfaces

### Key attributes and dimensions at a glance

| Dimension | What sources say | Status |
|---|---|---|
| Feature name | "agent teams" / "Agent teams" in Claude Code | Specified citeturn24view2turn23search25 |
| "Version" framing | Introduced alongside "Claude Opus 4.6" and Claude Code release v2.1.32 notes | Partially specified (model + Claude Code version) citeturn25view0turn27view0 |
| Release date(s) | Opus 4.6 announcement: Feb 5, 2026; Claude Code v2.1.32 release entry: "05 Feb" timestamp (time zone unspecified) | Specified (date), time zone unspecified citeturn25view0turn27view0 |
| Maturity level | "research preview," "experimental," disabled by default | Specified citeturn24view2turn23search25turn27view0 |
| Access model | Requires enabling via `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` (settings/environment). Any plan gating beyond that is not explicitly documented; a Claude Code changelog mentions fixing warnings about "not being available on your current plan." | Enable-flag specified; plan gating otherwise unspecified citeturn27view0turn18view2 |
| Core primitives | Shared tasks, inter-agent messaging/mailbox, team lead + teammates | Specified at high level; low-level schemas partly unspecified in accessible docs citeturn23search25turn3view1 |
| API endpoints for "teams" | No official public REST endpoint for "create team" is documented in the Claude API reference; agent teams appear to be a Claude Code feature. | Unspecified / not documented citeturn23search25turn0search0 |

### Official descriptions with quoted passages (source + date)

- Opus 4.6 announcement (Feb 5, 2026) explicitly frames teams as research preview: **"We've introduced agent teams in Claude Code as a research preview."** citeturn24view2turn25view0  
- Same announcement describes intended use: **"best for tasks that split into independent, read-heavy work like codebase reviews."** citeturn24view2turn25view0  
- Claude Code documentation introduces the feature at the product level: **"Coordinate multiple Claude Code instances working together as a team, with shared tasks, inter-agent messaging, and centralized management."** (page date unspecified in the doc UI) citeturn23search25  
- Claude Code release v2.1.32 (Feb 5) calls it token-intensive and gated by a flag: **"Added research preview agent teams feature for multi-agent collaboration (token-intensive feature, requires setting CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1)"**. citeturn27view0  

### Official interface surface: endpoints, CLI flags, settings, and configuration

Because "agent teams" are mainly expressed through Claude Code rather than a dedicated public "Teams API," the best-supported **official interface documentation** splits into:

- **Claude API endpoints** (for calling Opus 4.6 and related capabilities). citeturn0search0turn0search21  
- **Claude Code configuration and UX controls** (for enabling and operating agent teams). citeturn23search25turn18view0turn18view1turn27view0  

```mermaid
---
title: "Diagram 2 — Interface Surface Landscape"
---
graph TB
    subgraph "Claude API (Public REST)"
        A1["POST /v1/messages<br/><i>Create message</i>"]
        A2["POST /v1/messages<br/><i>stream: true</i>"]
        A3["POST /v1/messages/count_tokens<br/><i>Token counting</i>"]
    end

    subgraph "Claude Code (CLI / IDE)"
        B1["--teammate-mode<br/><i>auto | in-process | tmux</i>"]
        B2["CLAUDE_CODE_EXPERIMENTAL<br/>_AGENT_TEAMS=1"]
        B3["teammateMode<br/><i>settings.json</i>"]
        B4[".claude/teams/&lt;name&gt;/<br/>team.json"]
    end

    subgraph "No Public Endpoint"
        C1["POST /v1/teams ❌<br/><i>Does not exist</i>"]
    end

    A1 --- |"Underlies all<br/>agent calls"| B1
    B2 --> B1
    B3 --> B1
    B1 --> B4

    style C1 fill:#d94a4a,stroke:#a02c2c,color:#fff,stroke-dasharray: 5 5
    style A1 fill:#4a90d9,stroke:#2c5f8a,color:#fff
    style A2 fill:#4a90d9,stroke:#2c5f8a,color:#fff
    style A3 fill:#4a90d9,stroke:#2c5f8a,color:#fff
    style B2 fill:#e8a838,stroke:#b07a1a,color:#fff
```

#### Official Claude API endpoint table (relevant to Opus 4.6 and tool-using / agentic workflows)

| Capability | Official endpoint / interface | Key parameters / format (as documented) | Notes |
|---|---|---|---|
| Create message | `POST /v1/messages` | JSON body includes e.g. `model`, `messages`, `max_tokens`; supports text and image content | Messages API is described as the primary API. citeturn0search21turn0search10 |
| Streaming messages | `POST /v1/messages` with `stream: true` | Streaming request example uses headers `x-api-key`, `anthropic-version`, JSON includes `stream: true` | Docs show streaming patterns and examples. citeturn0search11turn0search4 |
| Count tokens | `POST /v1/messages/count_tokens` | Counts tokens in a message "including tools, images, and documents" without creating it | Useful for budgeting multi-agent orchestration. citeturn0search18 |
| Authentication headers | HTTP headers include `x-api-key` and `anthropic-version` | cURL examples show both headers plus `content-type: application/json` | Exact header names are shown in official examples. citeturn0search4turn0search1 |
| Rate limits | Policy page describing spend + rate limits | "Spend limits" and "Rate limits" defined; details depend on org tier | Exact numeric quotas vary; consult console / tier docs (not fully captured here). citeturn0search2turn0search20 |

#### Official Claude Code and Agent Teams interface table

| Layer | Interface element | What it does | Where specified |
|---|---|---|---|
| Enablement | `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` | Enables agent teams; described as required and disabled by default | Claude Code release v2.1.32; Claude Code costs page; agent teams doc. citeturn27view0turn18view2turn23search25 |
| Display / UI mode | `--teammate-mode` (`auto`, `in-process`, `tmux`) | Controls how teammates display | CLI reference. citeturn18view0 |
| Persistent display setting | `teammateMode` in settings | Sets teammate display behavior; references agent teams setup | Settings doc. citeturn18view1 |
| Team storage | `.claude/teams/<team_name>/team.json` (and related files) | Persisted configuration for a team | Agent teams management docs. citeturn3view1 |
| Cost guidance | "Agent team token costs" guidance | States token usage scales with active teammates; recommends Sonnet, small teams, focused prompts, cleanup | Costs doc. citeturn18view2 |
| Safety controls | Permission rules + sandboxing | Permission rules apply to tools; sandboxing adds OS-level enforcement for Bash | Permissions + sandboxing docs. citeturn20view1turn20view0 |

## Architecture and design analysis

### What is concretely documented vs. what is unspecified

The official documentation clearly establishes these core properties:

- Agent teams coordinate **multiple Claude Code instances** (sessions) with **shared tasks**, **messaging**, and **centralized management**. citeturn23search25  
- Agent teams are **separate instances** with their own context windows (token usage scales with teammates; each runs its own context). citeturn18view2  
- Configuration is **persisted locally** under a project's `.claude/teams/...` directory (file names and exact structure are specified). citeturn3view1  
- The feature is positioned as strongest when work is **parallelizable and read-heavy**, which is also a design hint: coordination overhead + conflict risk rises as concurrent edits increase. citeturn24view2  

However, several low-level technical specifics are not fully spelled out in the accessible official pages, and are therefore treated as **unspecified** unless supported by secondary sources:

- Exact internal message schemas for "mailbox" messages (fields, routing rules, delivery guarantees). **Unspecified** in the cited official excerpts. citeturn23search25turn3view1  
- Exact internal algorithms for task claiming (locks, leases, conflict resolution). **Unspecified** in the cited official excerpts. citeturn23search25  
- Security isolation boundaries between teammates beyond the general Claude Code permission/sandbox model (e.g., per-teammate credential separation). **Unspecified**. citeturn20view2turn20view0  

```mermaid
---
title: "Diagram 3 — Documentation Coverage: Specified vs. Unspecified"
---
graph TD
    subgraph "✅ Specified in Official Docs"
        S1["Multiple CC instances<br/>with own context windows"]
        S2["Shared tasks +<br/>inter-agent messaging"]
        S3["Team lead +<br/>teammates model"]
        S4["Local persistence<br/>.claude/teams/..."]
        S5["Best for parallelizable<br/>read-heavy work"]
        S6["Permission rules +<br/>OS sandboxing"]
    end

    subgraph "❓ Unspecified / Not Documented"
        U1["Mailbox message schema<br/>(fields, routing, delivery)"]
        U2["Task claiming algorithm<br/>(locks, leases, conflicts)"]
        U3["Per-teammate security<br/>isolation boundaries"]
        U4["Team resumption +<br/>crash recovery details"]
        U5["Hard concurrency limits<br/>(max teammates, resources)"]
    end

    style S1 fill:#4a9e4a,stroke:#2c6e2c,color:#fff
    style S2 fill:#4a9e4a,stroke:#2c6e2c,color:#fff
    style S3 fill:#4a9e4a,stroke:#2c6e2c,color:#fff
    style S4 fill:#4a9e4a,stroke:#2c6e2c,color:#fff
    style S5 fill:#4a9e4a,stroke:#2c6e2c,color:#fff
    style S6 fill:#4a9e4a,stroke:#2c6e2c,color:#fff
    style U1 fill:#d94a4a,stroke:#a02c2c,color:#fff
    style U2 fill:#d94a4a,stroke:#a02c2c,color:#fff
    style U3 fill:#d94a4a,stroke:#a02c2c,color:#fff
    style U4 fill:#d94a4a,stroke:#a02c2c,color:#fff
    style U5 fill:#d94a4a,stroke:#a02c2c,color:#fff
```

### Conceptual architecture (synthesized from official docs)

Below is a schematic of how the pieces fit together, consistent with the official "multiple instances + shared tasks/messaging + team lead" description. Elements labeled "(unspecified)" indicate implementation details not documented.

```
┌──────────────────────────────────────────────────────────────────┐
│ Human operator (interactive Claude Code session)                  │
│  - config / permissions / sandbox / MCP servers                   │
└───────────────┬──────────────────────────────────────────────────┘
                │
                │ (prompts / commands)
                ▼
┌──────────────────────────────────────────────────────────────────┐
│ Team Lead: Claude Code session (Instance A)                       │
│  - Orchestrates team work                                         │
│  - Reads/writes shared task list                                  │
│  - Sends messages to teammates via mailbox (unspecified transport) │
└───────────────┬─────────────────────────────┬────────────────────┘
                │                             │
                │                             │
     (shared local state)                     │ (spawn teammate sessions)
                │                             │
                ▼                             ▼
┌───────────────────────────────┐   ┌──────────────────────────────┐
│ Shared team state (project FS) │   │ Teammate: Claude Code session │
│  .claude/teams/<team>/...      │   │ (Instance B, C, ...)          │
│   - team.json                  │   │  - Own context window         │
│   - task list (file)           │   │  - Receives mailbox messages   │
│   - mailbox (file/dir?)        │   │  - Works on assigned tasks     │
└───────────────────────────────┘   └──────────────┬───────────────┘
                                                    │
                                                    │ tool calls
                                                    ▼
                                    ┌────────────────────────────────┐
                                    │ Claude Code tool perimeter      │
                                    │  - permissions (Read/Edit/Bash) │
                                    │  - sandboxed Bash (Seatbelt/bwrap)│
                                    └────────────────────────────────┘
                                                    │
                                                    │ API calls
                                                    ▼
                                    ┌────────────────────────────────┐
                                    │ Claude API (Messages endpoint)  │
                                    └────────────────────────────────┘
```

```mermaid
---
title: "Diagram 4 — Agent Teams Conceptual Architecture (Mermaid)"
---
graph TB
    Human["👤 Human Operator<br/><i>Interactive Claude Code session</i>"]

    Human -->|"prompts / commands"| Lead

    subgraph Team["Agent Team"]
        Lead["🎯 Team Lead<br/>Claude Code Instance A<br/><i>Orchestrates work</i>"]
        T1["🤖 Teammate B<br/><i>Own context window</i>"]
        T2["🤖 Teammate C<br/><i>Own context window</i>"]
        T3["🤖 Teammate D<br/><i>Own context window</i>"]
    end

    subgraph SharedState[".claude/teams/&lt;team&gt;/"]
        TJ["team.json"]
        TL["Task list"]
        MB["Mailbox<br/><i>(transport unspecified)</i>"]
    end

    Lead -->|"spawn"| T1
    Lead -->|"spawn"| T2
    Lead -->|"spawn"| T3
    Lead <-->|"read/write"| SharedState
    T1 <-->|"poll messages"| MB
    T2 <-->|"poll messages"| MB
    T3 <-->|"poll messages"| MB

    subgraph Perimeter["Tool Perimeter"]
        Perm["Permissions<br/><i>Read / Edit / Bash</i>"]
        Sand["Sandbox<br/><i>Seatbelt / bwrap</i>"]
    end

    T1 --> Perimeter
    T2 --> Perimeter
    T3 --> Perimeter

    Perimeter -->|"API calls"| API["Claude API<br/>POST /v1/messages"]

    style Human fill:#6b5b95,stroke:#4a3d6e,color:#fff
    style Lead fill:#4a90d9,stroke:#2c5f8a,color:#fff
    style T1 fill:#5ba58b,stroke:#3d7a62,color:#fff
    style T2 fill:#5ba58b,stroke:#3d7a62,color:#fff
    style T3 fill:#5ba58b,stroke:#3d7a62,color:#fff
    style API fill:#e8a838,stroke:#b07a1a,color:#fff
    style MB fill:#d97a4a,stroke:#a05530,color:#fff
```

This diagram reflects three design commitments that appear repeatedly across the sources:

1. **Parallelism by duplication of context windows:** token/cost guidance explicitly says each teammate is its own Claude Code instance, which implies separate context and additive token usage. citeturn18view2turn23search25  
2. **Coordination via shared artifacts and explicit messaging:** the official description centers "shared tasks" and "inter-agent messaging," which (even without low-level spec) implies a shared coordination substrate rather than implicit shared memory. citeturn23search25turn3view1  
3. **Security via a tool-permission boundary:** Claude Code's security posture is built around permission prompts, write-scope restrictions, and optional OS sandboxing for Bash—these controls apply regardless of whether one or many sessions are active. citeturn20view2turn20view0turn20view1  

### Design patterns Anthropic highlights for long-running and multi-agent work

Although not always branded as "agent teams," two official engineering posts provide strong context for how Anthropic thinks about multi-agent and multi-session workflows:

- **Artifacts that bridge context windows:** The "Effective harnesses for long-running agents" post frames the core long-running problem as discrete sessions where "each new session begins with no memory of what came before," and proposes an initializer agent plus coding agent that leave durable artifacts (progress file + git history) to hand off between sessions. citeturn22view0  
- **Parallelism + specialization + coordination overhead:** The "Building a C compiler with a team of parallel Claudes" post describes running 16 agents in parallel, using task "locks" to avoid duplication, and highlights that parallelism breaks down when the work becomes one giant shared bottleneck (kernel compilation), requiring new harness strategies. This is directly relevant to agent teams' guidance that they work best on independent, parallelizable tasks. citeturn21view0turn24view2  

```mermaid
---
title: "Diagram 5 — Long-Running Agent Harness Pattern"
---
sequenceDiagram
    participant Init as 🏗️ Initializer Agent
    participant FS as 📁 Durable Artifacts<br/>(progress file + git)
    participant C1 as 🔄 Coding Agent<br/>Session 1
    participant C2 as 🔄 Coding Agent<br/>Session 2
    participant CN as 🔄 Coding Agent<br/>Session N

    Init->>FS: Set up environment<br/>Create progress file<br/>Define feature list
    Init->>FS: git init + initial commit
    Note over Init,FS: Session boundary — no shared memory

    FS->>C1: Read progress file<br/>+ git history
    C1->>C1: Work on next task
    C1->>FS: Commit code<br/>Update progress file
    Note over C1,FS: Session ends

    FS->>C2: Read updated progress<br/>+ git log
    C2->>C2: Continue from where<br/>Session 1 left off
    C2->>FS: Commit code<br/>Update progress file
    Note over C2,FS: Session ends

    FS->>CN: Read latest state
    CN->>CN: Final tasks +<br/>integration
    CN->>FS: Final commits<br/>Mark complete
```

### Images that help visualize architecture and workflows

The sources include diagrams/screenshots in multiple places (official and community). The following searches surface visuals that align with the architecture described above and the "tmux vs in-process" teammate UI modes:

image_group{"layout":"carousel","aspect_ratio":"16:9","query":["Claude Code agent teams tmux teammate mode screenshot","Porting Claude Code Agent Teams Architecture diagram","Building a C compiler with a team of parallel Claudes agent teams diagram"] ,"num_per_query":1}

(Visuals commonly appear in the Claude Code docs and in community deep dives that reverse-engineer the implementation; see the sources list for specific links.) citeturn23search28turn21view0turn18view0  

## API and developer experience

### The "Teams" API surface is mostly product/CLI, not a public REST API

A key finding from the official sources is that:

- The **Claude API** is centered on the **Messages API** (`POST /v1/messages`) for model calls. citeturn0search21turn0search10  
- The **agent teams** feature is described as coordination of **Claude Code sessions** and is enabled via a **Claude Code flag** (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`) rather than via a documented REST endpoint like `POST /v1/teams`. citeturn23search25turn27view0turn0search0  

Therefore, any "API endpoints for teams" beyond the general Claude API endpoints are **unspecified** (not documented as public). citeturn0search0turn23search25  

### Claude Code developer experience relevant to multi-agent workflows

#### Enabling and controlling teammate display

Official controls include:

- CLI flag `--teammate-mode` with values `auto`, `in-process`, or `tmux`. citeturn18view0  
- Settings key `teammateMode` with the same semantics. citeturn18view1  
- A research-preview note that you can "take over any subagent directly using Shift+Up/Down or tmux." citeturn24view2  

#### Subagents vs teams (important DX distinction)

The Claude Code docs explicitly distinguish subagents from teams:

- "Subagents work within a single session; agent teams coordinate across separate sessions." citeturn18view3  

This matters for API/DX because subagents can be configured via CLI `--agents` JSON and YAML frontmatter, while teams are configured as multi-session orchestration. citeturn18view0turn18view3turn23search25  

```mermaid
---
title: "Diagram 6 — Subagents vs. Agent Teams"
---
graph LR
    subgraph SingleSession["Single Session (Subagents)"]
        direction TB
        Main["Main Agent<br/><i>Primary context window</i>"]
        Sub1["Subagent 1<br/><i>Spawned within session</i>"]
        Sub2["Subagent 2<br/><i>Spawned within session</i>"]
        Main --> Sub1
        Main --> Sub2
    end

    subgraph MultiSession["Multiple Sessions (Agent Teams)"]
        direction TB
        Lead2["Team Lead<br/><i>Session A — own context</i>"]
        Mate1["Teammate 1<br/><i>Session B — own context</i>"]
        Mate2["Teammate 2<br/><i>Session C — own context</i>"]
        Shared["Shared State<br/><i>Tasks + Mailbox</i>"]
        Lead2 <--> Shared
        Mate1 <--> Shared
        Mate2 <--> Shared
    end

    SingleSession ---|"Scope<br/>boundary"| MultiSession

    style Main fill:#4a90d9,stroke:#2c5f8a,color:#fff
    style Sub1 fill:#7ab8e0,stroke:#4a90d9,color:#fff
    style Sub2 fill:#7ab8e0,stroke:#4a90d9,color:#fff
    style Lead2 fill:#e8a838,stroke:#b07a1a,color:#fff
    style Mate1 fill:#f0c878,stroke:#e8a838,color:#333
    style Mate2 fill:#f0c878,stroke:#e8a838,color:#333
    style Shared fill:#d97a4a,stroke:#a05530,color:#fff
```

### SDK support and maturity table

| SDK / toolchain | Scope | Languages mentioned/visible in sources | Maturity signals |
|---|---|---|---|
| Claude API official SDKs | Direct API integration | The "Get started" docs show examples across cURL, Python, TypeScript, and Java; SDK docs emphasize automatic header management and retries. citeturn0search19turn0search1 | Official and stable (core API surface) citeturn0search21turn0search0 |
| Claude Agent SDK (official) | Agent harness for long-running work | Official engineering post references the Agent SDK and links to a GitHub quickstart. citeturn22view0turn23search1 | Active development; community issues highlight performance + behavior questions (e.g., process spawning latency). citeturn23search1turn23search18 |
| Claude Code (CLI / IDE / web) | Interactive coding agent product | Official docs describe CLI flags, settings, permissions, and agent teams. citeturn18view0turn18view1turn23search25 | Agent teams specifically: experimental / research preview; rapid releases fixing issues. citeturn27view0 |
| Community wrappers and ports | Re-implementations + integrations | Example: a dev.to post describes porting agent teams to another tool and includes an architectural breakdown. citeturn23search28 | Unofficial; useful for understanding gaps, but reliability lower than official docs. citeturn23search28 |

### Example workflows and code snippets

#### Calling Opus 4.6 via the Claude API (official pattern)

The official docs show a canonical cURL pattern that includes `x-api-key` and `anthropic-version` headers and calls `https://api.anthropic.com/v1/messages`. citeturn0search4turn0search10  

```sh
curl https://api.anthropic.com/v1/messages \
  --header "x-api-key: $ANTHROPIC_API_KEY" \
  --header "anthropic-version: 2023-06-01" \
  --header "content-type: application/json" \
  --data '{
    "model": "claude-opus-4-6",
    "max_tokens": 1024,
    "messages": [{"role":"user","content":"Hello"}]
  }'
```

(Shown here as an illustrative excerpt consistent with the official examples; consult the Messages API reference for the full schema.) citeturn0search10turn0search4  

#### Enabling agent teams in Claude Code (officially required setting)

Official sources indicate agent teams are disabled by default and require setting `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`. citeturn27view0turn18view2turn23search25  

**Hypothetical** (clearly labeled): a typical workflow would be:

1. Set the environment variable (or configure it in settings, depending on your deployment approach).  
2. Start Claude Code, then instruct it to create a team and populate tasks.

The exact interactive command names for "create team" are not fully specified in the accessible official excerpts (i.e., whether it is `/team`, `/teams`, a UI picker, or purely natural-language prompting). Therefore, the specific command syntax is **unspecified**. citeturn23search25turn3view1  

#### Hypothetical orchestration using multiple Messages API calls (when you need "teams" outside Claude Code)

If your organization needs multi-agent orchestration in a backend service, the public building blocks that *are* documented are: Messages calls, streaming, rate-limit handling, and token counting. citeturn0search10turn0search11turn0search2turn0search18  

A **hypothetical** orchestrator pattern (not an Anthropic-provided "Teams API") would:

- Create N agent roles (system prompts)  
- Assign tasks in a queue  
- Spawn concurrent Messages API requests per agent  
- Aggregate results and produce a final answer  

This is conceptually aligned with Anthropic's own long-running harness guidance (use artifacts like progress files + git history for continuity) but requires custom engineering. citeturn22view0turn0search21  

```mermaid
---
title: "Diagram 7 — Hypothetical Custom Multi-Agent Orchestration (outside Claude Code)"
---
flowchart TB
    Orch["🎛️ Custom Orchestrator<br/><i>Your backend service</i>"]

    subgraph AgentPool["Concurrent Agent Roles"]
        A1["Agent 1<br/><i>System prompt: Reviewer</i>"]
        A2["Agent 2<br/><i>System prompt: Coder</i>"]
        A3["Agent 3<br/><i>System prompt: Tester</i>"]
    end

    subgraph TaskQueue["Task Queue"]
        T1["Task A"]
        T2["Task B"]
        T3["Task C"]
    end

    API["Claude API<br/>POST /v1/messages"]
    Agg["🔀 Result Aggregator"]
    Out["📋 Final Output"]

    Orch --> TaskQueue
    TaskQueue -->|"assign"| A1
    TaskQueue -->|"assign"| A2
    TaskQueue -->|"assign"| A3
    A1 -->|"concurrent call"| API
    A2 -->|"concurrent call"| API
    A3 -->|"concurrent call"| API
    API --> Agg
    Agg --> Out

    style Orch fill:#6b5b95,stroke:#4a3d6e,color:#fff
    style API fill:#4a90d9,stroke:#2c5f8a,color:#fff
    style Agg fill:#e8a838,stroke:#b07a1a,color:#fff
    style Out fill:#4a9e4a,stroke:#2c6e2c,color:#fff
```

## Use cases, integration patterns, and migration guidance

### Practical use cases (with recommended configuration and pitfalls)

**Use case: Parallel codebase review (officially emphasized)**  
A team lead decomposes review into independent slices (modules, directories, PRs, logs) and delegates read-heavy analysis to teammates, then consolidates results. This is explicitly called out as a best-fit workload. citeturn24view2turn23search25  

Recommended configuration (grounded in official cost + UX guidance):

- Keep the team small and prompts focused (token usage scales with team size; each teammate has its own context). citeturn18view2  
- Prefer teammate models that balance capability/cost ("Use Sonnet for teammates" is explicitly recommended). citeturn18view2  
- Use `tmux` mode if your environment supports it and you want an explicit pane-per-agent UI (officially supported as a teammate display mode). citeturn18view0turn18view1  

Pitfalls:

- Concurrent edits can collide; the Opus 4.6 announcement's "read-heavy" framing implies editing-heavy parallel work is riskier. citeturn24view2  
- Community issues report tmux pane spawning and mailbox processing problems in real usage (see the feedback table below). citeturn23search4turn23search16  

**Use case: Writer/Reviewer split (multi-session quality pattern)**  
Claude Code best practices describe using multiple parallel sessions so one writes and another reviews, leveraging "fresh context" to reduce self-bias. While not strictly "agent teams," this pattern is foundational and maps naturally onto teams. citeturn18view4  

Recommended configuration:

- Use separate sessions/worktrees for strict isolation when needed (Git worktrees are recommended for isolated parallel sessions). citeturn20view3  
- When using agent teams, keep the reviewer agent primarily read-only via permissions (deny edit tools if needed). citeturn20view1turn18view1  

Pitfall:

- If permissions allow writes broadly, "reviewer" agents may start "fixing," which blurs roles; permission rules exist to prevent this. citeturn20view1turn18view1  

**Use case: Long-running autonomous work with handoffs**  
Anthropic's harness guidance explicitly addresses work spanning many sessions: use an initializer agent to set up environment + artifacts, then iterative coding agents that commit progress and update a progress file. citeturn22view0  

Recommended configuration:

- Enforce strong tests and keep outputs concise to avoid "context window pollution." citeturn21view0turn22view0  
- Use durable project artifacts (progress logs, feature lists, git history) to bridge no-memory session boundaries. citeturn22view0  

Pitfall:

- Agents may prematurely declare completion; the harness strategy explicitly designs around this failure mode. citeturn22view0  

### Migration plan: single-agent to agent teams

This plan assumes you already use Claude models via the Messages API or Claude Code, and want to adopt agent teams with controlled risk.

```mermaid
---
title: "Diagram 8 — Migration Path: Single Agent → Agent Teams"
---
graph TB
    subgraph Phase1["Phase 1: Foundation"]
        P1A["Harden single-agent<br/>tool boundaries"]
        P1B["Configure permissions<br/><i>Deny .env, risky network</i>"]
        P1C["Enable OS sandboxing<br/><i>Seatbelt / bwrap</i>"]
        P1A --> P1B --> P1C
    end

    subgraph Phase2["Phase 2: Subagents"]
        P2A["Introduce subagents for<br/>high-volume operations"]
        P2B["Isolate context-heavy<br/>work into child agents"]
        P2C["Validate cost + quality<br/>vs single-agent baseline"]
        P2A --> P2B --> P2C
    end

    subgraph Phase3["Phase 3: Pilot Teams"]
        P3A["Enable experimental flag<br/>AGENT_TEAMS=1"]
        P3B["Pick read-heavy<br/>pilot workload"]
        P3C["Use Sonnet for teammates<br/>Keep teams small"]
        P3A --> P3B --> P3C
    end

    subgraph Phase4["Phase 4: Scale"]
        P4A["Enable OpenTelemetry<br/>resource attributes"]
        P4B["Enforce managed settings<br/>org-wide"]
        P4C["Establish coordination<br/>protocols + rollout checklist"]
        P4A --> P4B --> P4C
    end

    Phase1 ==> Phase2 ==> Phase3 ==> Phase4

    style Phase1 fill:#e8f4e8,stroke:#4a9e4a
    style Phase2 fill:#e8eef4,stroke:#4a90d9
    style Phase3 fill:#fef3e0,stroke:#e8a838
    style Phase4 fill:#f4e8f4,stroke:#6b5b95
```

**Phase: Foundation (single-agent hardening)**  
Adopt a disciplined tool boundary:

- Use Claude Code's permission system (deny sensitive reads like `.env`, deny risky network tools, allowlist safe commands). citeturn18view1turn20view1turn20view2  
- Enable OS sandboxing for Bash where possible to reduce prompt fatigue while maintaining enforcement. citeturn20view0turn20view2  

**Phase: Introduce subagents before teams**  
Subagents isolate high-volume operations into their own context windows, which reduces main-context bloat and is officially recommended as a way to manage cost and context. citeturn18view2turn18view3  

**Phase: Pilot agent teams for "read-heavy" workloads**  
Use the official enablement flag and pick a teammate mode; keep teams small; choose Sonnet for teammates. citeturn27view0turn18view2turn18view0  

**Phase: Scale with observability and governance**  
Enable telemetry and tag deployments by team/cost center using OpenTelemetry resource attributes; the monitoring docs provide explicit environment variable patterns. citeturn20view4  

### Rollout checklist (risk-mitigating)

- Confirm `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` is managed centrally for pilots (managed settings are available for org-wide control, and cannot be overridden by user/project settings). citeturn20view1turn19search4  
- Disable bypass-permissions mode org-wide (`disableBypassPermissionsMode="disable"`) to prevent unsafe autonomous execution. citeturn18view1turn20view1  
- Require sandboxing for Bash in high-risk environments; restrict allowed domains. citeturn18view1turn20view0  
- Establish a coordination protocol: one teammate edits at a time per file/module; others review/test. (This is a best-practice inference consistent with documented parallelism pitfalls in Anthropic's multi-agent engineering writeup and Opus's "read-heavy" guidance.) citeturn21view0turn24view2  

## Performance, scalability, limitations, safety, community feedback, and sources

### Performance and scalability

#### Documented cost scaling (official)

Claude Code's cost guidance states:

- Agent teams "spawn multiple Claude Code instances, each with its own context window," and token usage "scales with the number of active teammates and how long each one runs." citeturn18view2  
- It further quantifies: "Agent teams use approximately **7x more tokens** than standard sessions when teammates run in plan mode," attributing this to each teammate maintaining its own context window as a separate Claude instance. citeturn18view2  

This implies **near-linear token scaling** in the number of concurrently active teammates, with additional overhead from planning artifacts and coordination prompts. citeturn18view2turn23search25  

```mermaid
---
title: "Diagram 9 — Token Cost Scaling Model"
---
xychart-beta
    title "Approximate Token Cost Multiple vs. Team Size"
    x-axis "Team Size (Lead + Teammates)" ["1", "2", "3", "4", "5", "6", "7"]
    y-axis "Cost Multiple (×)" 0 --> 8
    bar [1, 2, 3, 4, 5, 6, 7]
    line [1, 2, 3, 4, 5, 6, 7]
```

#### Documented real-world multi-agent workload (official engineering case study)

The "C compiler" engineering post provides concrete scale and cost numbers for a multi-agent setup using Opus 4.6 and agent teams:

- "16 agents"  
- "nearly 2,000 Claude Code sessions"  
- "$20,000 in API costs"  
- "consumed 2 billion input tokens and generated 140 million output tokens"  
- Produced a "100,000-line compiler" capable of building Linux 6.9 on multiple architectures. citeturn21view0  

These figures are not a general benchmark of agent teams for typical workloads, but do demonstrate that (a) multi-agent orchestration can be pushed to large scales, and (b) the economics and operational risks become material at that scale. citeturn21view0turn18view2  

#### Multi-agent harness uplift mentioned in Opus 4.6 evaluation notes (official)

In evaluation footnotes, Anthropic notes: "Adding a multi-agent harness increased [BrowseComp] scores to 86.8%." This supports the broader idea that multi-agent/multi-process scaffolding can measurably improve outcomes on some tasks, though specifics of the harness are described as being in the system card (PDF access limited here). citeturn24view2turn25view0  

#### Simple visual: relative token/cost intuition (partly hypothetical)

Based on the official statement that each teammate has its own context window and costs scale with active teammates, an intuitive model is:

- **1 lead + N teammates** ⇒ roughly **(N+1)×** base context processing, plus coordination overhead. citeturn18view2turn23search25  

ASCII "cost multiple" sketch (illustrative; the exact multiplier depends on team size, prompts, and plan mode):

```
Team size (including lead): 1   2   3   4   5   6   7
Approx cost multiple:       1x  2x  3x  4x  5x  6x  7x
```

This aligns with Anthropic's explicit "~7x" statement for plan-mode teammate runs (context suggests a team size near 7 total instances, but the doc does not explicitly state the assumed team size). citeturn18view2  

### Limitations and failure modes

#### Officially stated limitations

Claude Code docs state plainly that agent teams are "experimental and disabled by default" and have "known limitations around session resumption, task coordination, and shutdown behavior." citeturn23search25  

Official costs guidance also warns that teammates can continue consuming tokens even when idle: "Active teammates continue consuming tokens even if idle," and recommends "clean up teams when work is done." citeturn18view2  

#### Community-reported limitations (high signal because of recency)

A non-exhaustive selection of notable community issues and threads (all in English) indicates common pain points early in the rollout:

| Category | Thread/issue | What it suggests | Why it matters |
|---|---|---|---|
| tmux spawning race / layout breakage | GitHub issue: "Agent teams should spawn in new tmux window, not split…" (Feb 6, 2026) citeturn23search4 | Teammate panes may disrupt tmux layouts; possible send-keys corruption when many spawn simultaneously | Undermines `tmux` mode reliability for larger teams |
| Teammates not executing initial message | GitHub issue: "teammates stuck at idle prompt in tmux split-pane mode" (Feb 8, 2026) citeturn23search16 | Mailbox message not polled/processed | Breaks core workflow (team doesn't start working) |
| Crash on enablement | GitHub issue: "Agent Teams crashes … (Windows) … v2.1.32" (Feb 5–6, 2026) citeturn23search17 | Feature may crash on certain Windows/npm setups | Pilot risk; suggests environment testing is required |
| Resource consumption | GitHub issue: "Agent Teams causes system freeze and Chrome crash…" (Feb 6–7, 2026) citeturn23search13 | Running many teammates may stress CPU/RAM | Important for workstation sizing and concurrency limits |
| Hooks documentation gaps | GitHub issue: "Hooks reference missing TeammateIdle and TaskCompleted …" (Feb 5, 2026) citeturn23search2 | Multi-agent hook events existed in changelog but lacked documentation | DX friction; affects observability/automation |
| Identity/telemetry gaps | GitHub issue requesting "Expose teammate identity in hook input …" (Feb 10, 2026) citeturn23search6 | Hard to observe which teammate did what | Governance and debugging challenge |
| Shared "memory" concurrency risk | GitHub issue: "Auto memory file is not safe for concurrent agent teams" (Feb 8, 2026) citeturn23search20 | Concurrent writes can overwrite silently | Safety/quality risk; needs locking or conventions |
| UI nuisances | GitHub issue: prompt suggestion issues in non-tmux teams (Feb 9, 2026) citeturn23search0 | Keyboard navigation triggers unwanted prompt suggestion | Small, but affects daily usability |

```mermaid
---
title: "Diagram 10 — Community Issue Severity & Category Map"
---
quadrantChart
    title Community-Reported Issues (Severity vs. Frequency)
    x-axis "Low Frequency" --> "High Frequency"
    y-axis "Low Severity" --> "High Severity"
    quadrant-1 "Critical — Fix Urgently"
    quadrant-2 "Serious — Monitor"
    quadrant-3 "Minor — Low Priority"
    quadrant-4 "Annoying — Improve DX"
    "Teammates stuck idle": [0.55, 0.85]
    "System freeze/crash": [0.45, 0.90]
    "Memory concurrency": [0.60, 0.75]
    "tmux layout breakage": [0.70, 0.60]
    "Windows crash on enable": [0.35, 0.70]
    "Hooks docs missing": [0.50, 0.40]
    "Identity/telemetry gap": [0.40, 0.45]
    "UI prompt suggestions": [0.65, 0.25]
```

Complementary community discussion: a Reddit thread recommends tmux mode, reflecting that many users are experimenting with display modes and nesting behavior. citeturn23search3  

### Safety, privacy, and security considerations

#### What Anthropic documents (directly relevant to multi-agent setups)

Claude Code's security model emphasizes:

- **Permission-based architecture:** strict read-only by default; explicit approval for edits/commands; configurable allowlists. citeturn20view2turn18view1  
- **Sandboxed Bash tool** with filesystem + network isolation; OS-level enforcement uses macOS Seatbelt or Linux/WSL2 bubblewrap; network restrictions enforced via a proxy outside the sandbox. citeturn20view0  
- **Write access restriction:** can only write to the folder where Claude Code started and subfolders; parent directories require explicit permission. citeturn20view2  
- **Prompt-injection safeguards:** command blocklist for tools like `curl`/`wget` by default; web fetch uses a "separate context window" to reduce malicious prompt injection risk. citeturn20view2turn20view1  
- **Privacy safeguards:** mention of "limited retention periods" for sensitive info with reference to a privacy center, plus restricted access to session data and user control over training preferences. Specific retention durations are not included in the cited excerpt, hence exact periods are **unspecified** here. citeturn20view2  

#### Data retention and storage (Claude Code)

The "Common workflows" docs state: "All conversations are automatically saved locally with their full message history," restored on resume along with tool state. That means multi-agent setups can increase the amount of local sensitive transcript data on developer machines. citeturn20view3turn18view4  

#### Recommended best practices for multi-agent teams (grounded + cautious)

- Treat agent teams as **an "internal distributed system" on your laptop**: apply defense-in-depth (permissions + sandboxing), because team scale increases the blast radius of mistakes and prompt injection. citeturn20view1turn20view0turn20view2  
- Prefer **sandboxing over bypassing permissions**: Claude Code best practices warn that bypassing permission checks can lead to data loss/exfiltration; sandboxing is described as safer autonomy within defined boundaries. citeturn18view4turn20view0turn20view2  
- Use **managed settings** to enforce enterprise policies (disable bypass-permissions, restrict hooks, restrict marketplaces, restrict MCP servers). citeturn20view1turn18view1  
- Establish **coordination rules** to prevent concurrent writes to the same files and especially shared state files (community reports highlight concurrency hazards around auto-memory files). citeturn23search20turn21view0  

### Performance benchmarking plan (hypothetical, since no official latency/throughput benchmarks for agent teams were found)

No official sources in scope provide a systematic benchmark of **latency/throughput/concurrency ceilings** specifically for the agent teams feature (beyond cost scaling guidance). Therefore this plan is **hypothetical**.

#### Hypothetical benchmark matrix

| Scenario | Setup | Metrics to collect | Expected outcome (hypothetical) |
|---|---|---|---|
| Parallel read-only review | 1 lead + 3 teammates, read-only permissions | Wall-clock time to produce consolidated report; tokens per teammate; merge/conflict count | Faster wall-clock than single agent; token use ~4× |
| Parallel edit + test loop | 1 lead + 2 implementers + 1 tester | Build time, test time, number of reverted commits, error rate | Higher conflict risk; may not outperform without strict task partitioning |
| tmux vs in-process | Same team size, alternate teammate mode | Teammate spawn success rate; UI errors; stall rate | tmux mode may hit pane/race bugs (as per early issues) |
| Memory contention stress | Teammates write shared memory artifacts | File overwrite incidence; reconciliation time | High risk unless locking/conventions exist |

#### Mock chart (hypothetical) for "time-to-first-draft" vs team size

Assume a task that parallelizes well (codebase review). Mock times:

- 1 agent: 60 minutes  
- 2 agents: 38 minutes  
- 4 agents: 25 minutes  
- 7 agents: 20 minutes  

ASCII chart (hypothetical):

```
Minutes
60 | █████████████████████████████████████████████████████
38 | ████████████████████████████████
25 | ████████████████████
20 | ████████████████
     1 agent   2 agents   4 agents   7 agents
```

This illustrates why Anthropic recommends agent teams for tasks that are "independent" and "read-heavy," but it must be validated in your environment with real prompts and instrumentation. citeturn24view2turn20view4  

### Developer and community feedback synthesis

Across GitHub issues, Reddit, and practitioner writeups, repeated themes emerge:

- **UI/terminal orchestration is fragile early on**, especially in tmux-heavy workflows (pane spawning, mailbox polling). citeturn23search4turn23search16turn23search22  
- **Observability hooks are evolving** (new hook events added; docs lag; requests for teammate identity in hook payloads). citeturn27view0turn23search2turn23search6  
- **Concurrency hazards are real** (shared artifacts like memory files can suffer last-write-wins behavior, per reports). citeturn23search20turn21view0  
- **Agent SDK performance and packaging issues** exist for some environments (process spawning latency, WSL2 binary issues), which matters if you want to build your own multi-agent service rather than relying on Claude Code UI. citeturn23search1turn23search18  

A recent community deep dive describes porting agent teams concepts, including a high-level architecture and component breakdown; it's useful for implementation intuition but should be treated as secondary. citeturn23search28  

### Open questions and research gaps

These remain **unanswered or underspecified** in the accessible official documentation (or require the system card PDF, which was not retrievable here):

1. **Exact mailbox/message schema and delivery guarantees** (ordering, retries, persistence). Unspecified. citeturn23search25  
2. **Task claiming semantics** (locks vs leases vs optimistic concurrency; conflict resolution). Unspecified. citeturn23search25turn3view1  
3. **Team resumption and crash recovery** beyond "known limitations" (what persists, what breaks, how to recover). Partly unspecified; community requests exist. citeturn23search25turn23search7  
4. **Per-teammate customization** (different tool sets, different CLAUDE.md, different MCP configs) is requested by users; current capability appears limited. Official status unspecified; community feature requests exist. citeturn23search23turn23search26  
5. **Hard concurrency limits** (max teammates, CPU/memory footprint guidance) are not formally benchmarked in docs; issues suggest resource pressure at higher concurrency. citeturn23search13turn18view2  
6. **Detailed safety/privacy policy interplay for multi-agent transcripts** (retention durations, access control model) is referenced via privacy center/terms, but exact operational details are not in the cited excerpts. Unspecified. citeturn20view2  

### Appendix: raw notes, key snippets, and search record

**Key release-note snippet (Claude Code v2.1.32, Feb 5):** agent teams introduced as research preview and token-intensive, requiring `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`. citeturn27view0  

**Key release-note snippet (Claude Code v2.1.33, Feb 6):** fixes for tmux teammate messaging; addition of `TeammateIdle` and `TaskCompleted` hook events; memory frontmatter support for agents (user/project/local). citeturn27view0  

**Note on "plans":** A changelog line says warnings about agent teams not being available on a "current plan" were fixed; this suggests some plan-related gating messaging existed, but the actual access policy is not explicitly documented in the cited official docs, so it remains **unspecified**. citeturn27view0  

### Sources and links (annotated for relevance and reliability)

Official sources (highest reliability):

1. Opus 4.6 announcement page (introduces agent teams as research preview; includes positioning and evaluation footnotes). citeturn25view0turn24view2  
2. Claude Code agent teams doc (official definition; states experimental/disabled; shared tasks/messaging/lead). citeturn23search25turn3view1  
3. Claude Code releases page (dated changelog entries for v2.1.32+; concrete enablement flag; hooks events; fixes). citeturn27view0  
4. Claude Code costs doc (token scaling; 7× token statement; cost-control recommendations). citeturn18view2  
5. Claude Code CLI reference (teammate-mode flag; operational CLI options). citeturn18view0  
6. Claude Code security, permissions, and sandboxing docs (threat model, permission architecture, OS-level sandboxing). citeturn20view2turn20view1turn20view0  
7. Claude API Messages reference and overview (official endpoints `POST /v1/messages`, auth headers; primary API). citeturn0search21turn0search10turn0search4  
8. Claude API rate limits doc (spend vs rate limits; policy framing). citeturn0search2  
9. Anthropic engineering: "Building a C compiler…" (real multi-agent scale/cost; workflow lessons). citeturn21view0  
10. Anthropic engineering: "Effective harnesses…" (multi-session long-running agent patterns; initializer/coding agent; artifacts). citeturn22view0  

Reputable secondary sources (useful, lower reliability than official):

11. dev.to deep dive on porting agent teams (community architectural breakdown + diagram; helpful for gaps, but unofficial). citeturn23search28  
12. Practitioner writeup describing agent teams conceptually (useful for "how it feels," but not authoritative). citeturn23search33  

Community feedback sources (highly relevant, uncurated, variable reliability):

13. GitHub issue: tmux spawning/layout corruption (repro steps; signals real defects). citeturn23search4  
14. GitHub issue: teammates stuck idle (mailbox polling failure). citeturn23search16  
15. GitHub issue: Windows crash when enabled (environment-specific). citeturn23search17  
16. GitHub issue: hook docs missing new events (documentation lag). citeturn23search2  
17. GitHub issue: memory file concurrency hazard (multi-agent correctness risk). citeturn23search20  
18. Reddit thread about tmux mode (early adoption tips; anecdotal). citeturn23search3  

### Prioritized reading list (official first)

1. Opus 4.6 announcement (best single overview of what changed and where agent teams fit, plus evaluation footnotes). citeturn25view0turn24view2  
2. Claude Code "agent teams" doc (definition, experimental status, high-level capabilities). citeturn23search25  
3. Claude Code releases/changelog (tracks rapid fixes and newly added multi-agent hook events). citeturn27view0  
4. Claude Code "Manage costs effectively" (practical guidance on token scaling and recommended teammate configurations). citeturn18view2  
5. Claude Code security + sandboxing (foundation for safe multi-agent autonomy). citeturn20view2turn20view0  
6. Claude API overview + Messages API reference (the stable programmatic surface that underlies custom orchestration). citeturn0search21turn0search10  
7. Anthropic engineering: "Effective harnesses for long-running agents" (how to make agents succeed across many context windows). citeturn22view0  
8. Anthropic engineering: "Building a C compiler with a team of parallel Claudes" (extreme-scale multi-agent lessons and limitations). citeturn21view0  
9. GitHub issues tagged around agent teams (fastest view into current defects and workarounds). citeturn23search4turn23search16turn23search17  
10. dev.to porting writeup (helpful mental model for internal components, but verify against official docs and current releases). citeturn23search28
