# AgentMesh: The Complete Beginner's Guide

> **What is this?** AgentMesh is like a security system for AI agents. Just like a bouncer checks IDs at a club, AgentMesh checks that AI agents are who they say they are and only lets them do what they're allowed to do. This guide explains everything from scratch — no coding experience needed to understand the concepts, and just basic Python knowledge needed to run the examples.

---

## Table of Contents

1. [The Problem AgentMesh Solves](#1-the-problem-agentmesh-solves)
2. [How AgentMesh Works (The Big Picture)](#2-how-agentmesh-works-the-big-picture)
3. [Core Concepts Explained Simply](#3-core-concepts-explained-simply)
4. [The Trust Score System](#4-the-trust-score-system)
5. [How Agents Talk to Each Other](#5-how-agents-talk-to-each-other)
6. [Policies: The Rules Agents Must Follow](#6-policies-the-rules-agents-must-follow)
7. [Setting Up AgentMesh](#7-setting-up-agentmesh)
8. [Your First Agent (Step by Step)](#8-your-first-agent-step-by-step)
9. [Running the MCP Proxy (Securing AI Tools)](#9-running-the-mcp-proxy-securing-ai-tools)
10. [Real-World Examples](#10-real-world-examples)
11. [Architecture Deep Dive](#11-architecture-deep-dive)
12. [FAQ and Troubleshooting](#12-faq-and-troubleshooting)

---

## 1. The Problem AgentMesh Solves

### Imagine This Scenario

You hire 50 new employees at your company. On their first day, you hand each of them:
- A master key to every room in the building
- The company credit card with no spending limit
- Admin access to every computer system
- No supervision whatsoever

That sounds insane, right? But that's essentially what happens today with AI agents.

### What Are AI Agents?

AI agents are programs powered by AI (like ChatGPT) that can **take actions** on your behalf — read your files, query databases, call APIs, send emails, even write and run code. They're incredibly useful, but they come with a big problem: **there's no security layer controlling what they can do**.

```mermaid
graph LR
    A[You] -->|"Hey, summarize my files"| B[AI Agent]
    B -->|"Read /etc/passwd ?"| C[Your Computer]
    B -->|"DROP TABLE users ?"| D[Your Database]
    B -->|"Send email to everyone ?"| E[Email Server]
    
    style B fill:#ff6b6b,stroke:#333,color:#fff
    style C fill:#ffd93d,stroke:#333
    style D fill:#ffd93d,stroke:#333
    style E fill:#ffd93d,stroke:#333
```

**Without AgentMesh:** The AI agent has unrestricted access. One mistake (or one clever prompt injection attack) and it could read sensitive files, delete your database, or send emails pretending to be you.

### What AgentMesh Does

AgentMesh acts as a **security layer** that sits between AI agents and the things they can access. Think of it as "SSL for AI Agents" — just like SSL encrypts your web traffic, AgentMesh secures agent actions.

```mermaid
graph LR
    A[You] -->|Request| B[AI Agent]
    B -->|"Read /data/report.csv"| C{AgentMesh}
    C -->|"✅ Allowed"| D[Your Computer]
    B -->|"Read /etc/passwd"| C
    C -->|"❌ Blocked"| B
    B -->|"DROP TABLE"| C
    C -->|"❌ Blocked + Alert"| B
    
    style C fill:#6BCB77,stroke:#333,color:#fff
    style B fill:#4D96FF,stroke:#333,color:#fff
```

**With AgentMesh:** Every action is checked against rules. Dangerous actions are blocked. Everything is logged. You're in control.

---

## 2. How AgentMesh Works (The Big Picture)

AgentMesh has four main layers, like floors in a building. Each layer handles a different part of security:

```mermaid
graph TB
    subgraph "Layer 4: Reward Engine"
        R1[Trust Scoring]
        R2[Behavioral Analysis]
        R3[Score Decay Over Time]
    end
    
    subgraph "Layer 3: Governance"
        G1[Policy Rules]
        G2[Compliance Checks]
        G3[Audit Logs]
    end
    
    subgraph "Layer 2: Trust Bridge"
        T1[Agent-to-Agent Verification]
        T2[Protocol Translation]
        T3[Handshake System]
    end
    
    subgraph "Layer 1: Identity"
        I1[Agent IDs]
        I2[Cryptographic Keys]
        I3[Human Sponsor Link]
    end
    
    R1 --> G1
    G1 --> T1
    T1 --> I1
    
    style R1 fill:#FF6B6B,stroke:#333,color:#fff
    style R2 fill:#FF6B6B,stroke:#333,color:#fff
    style R3 fill:#FF6B6B,stroke:#333,color:#fff
    style G1 fill:#4ECDC4,stroke:#333,color:#fff
    style G2 fill:#4ECDC4,stroke:#333,color:#fff
    style G3 fill:#4ECDC4,stroke:#333,color:#fff
    style T1 fill:#45B7D1,stroke:#333,color:#fff
    style T2 fill:#45B7D1,stroke:#333,color:#fff
    style T3 fill:#45B7D1,stroke:#333,color:#fff
    style I1 fill:#96CEB4,stroke:#333,color:#fff
    style I2 fill:#96CEB4,stroke:#333,color:#fff
    style I3 fill:#96CEB4,stroke:#333,color:#fff
```

| Layer | What It Does | Real-World Analogy |
|-------|-------------|-------------------|
| **Identity** | Gives each agent a unique, unforgeable ID | A government-issued passport |
| **Trust Bridge** | Verifies agents when they meet each other | A handshake + showing your badge |
| **Governance** | Enforces rules about what agents can do | Company policies and HR rules |
| **Reward Engine** | Tracks how well agents behave over time | A credit score that goes up or down |

---

## 3. Core Concepts Explained Simply

### 3.1 Agent Identity (The Passport)

Every agent in AgentMesh gets a **DID** (Decentralized Identifier) — think of it as a digital passport number. It looks like this:

```
did:mesh:a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4
```

This ID is:
- **Unique** — no two agents share the same one
- **Unforgeable** — it's generated using cryptography (math that's practically impossible to fake)
- **Permanent** — once created, it never changes

**The Human Sponsor:** Every agent must have a real human responsible for it — like a parent co-signing a loan for their kid. If the agent misbehaves, there's a real person accountable. This is stored as a sponsor email:

```python
identity = AgentIdentity.create(
    name="data-analyst",
    sponsor="alice@company.com",  # A real human is accountable
)
```

### 3.2 Cryptographic Keys (The Signature)

Each agent gets a pair of cryptographic keys:
- **Private key** — kept secret, used to "sign" messages (like your handwritten signature)
- **Public key** — shared with everyone, used to verify signatures

This means when Agent A sends a message to Agent B, Agent B can mathematically prove the message actually came from Agent A and wasn't tampered with.

```mermaid
sequenceDiagram
    participant A as Agent A (Sender)
    participant B as Agent B (Receiver)
    
    Note over A: Has private key 🔑
    Note over B: Has Agent A's public key 🔓
    
    A->>A: Signs message with private key
    A->>B: Sends message + signature
    B->>B: Verifies signature with public key
    Note over B: ✅ "This really came from Agent A"
```

### 3.3 Capabilities (The Permissions List)

Each agent has a list of things it's allowed to do, written in a simple format:

```
action:resource:qualifier
```

Examples:
| Capability | Meaning |
|-----------|---------|
| `read:data` | Can read data |
| `write:reports` | Can create reports |
| `query:database:customers` | Can query the customers database |
| `call:api:weather` | Can call the weather API |

An agent **cannot** do anything outside its capability list. A data-analyst agent with `read:data` permission cannot suddenly start `write:database` — it would be blocked.

### 3.4 Credentials (The Expiring Badge)

Agent credentials **expire every 15 minutes** by default. This is like a visitor badge at an office that stops working after a set time. Even if someone steals an agent's credentials, they'll stop working very quickly.

```mermaid
timeline
    title Credential Lifecycle (15-minute rotation)
    0 min : New credential issued
    5 min : Agent working normally
    10 min : ⚠️ Auto-rotation triggered
    14 min : New credential ready
    15 min : Old credential expires, new one active
    30 min : Cycle repeats
```

---

## 4. The Trust Score System

### How It Works

Every agent has a **trust score** from 0 to 1000. Think of it like a credit score — it starts at a default level and goes up when you behave well, down when you misbehave.

### The Five Dimensions

Trust isn't just one number — it's calculated from five different aspects of behavior:

```mermaid
pie title Trust Score Dimensions
    "Policy Compliance (25%)" : 25
    "Security Posture (25%)" : 25
    "Output Quality (20%)" : 20
    "Resource Efficiency (15%)" : 15
    "Collaboration Health (15%)" : 15
```

| Dimension | Weight | What It Measures | Example |
|-----------|--------|-----------------|---------|
| **Policy Compliance** | 25% | Does the agent follow the rules? | Agent tried to access a blocked file = score drops |
| **Security Posture** | 25% | Does it handle credentials safely? | Agent rotated keys on time = score stays high |
| **Output Quality** | 20% | Is the agent's work actually good? | Other agents accepted its output = score goes up |
| **Resource Efficiency** | 15% | Does it use resources wisely? | Agent used 500 tokens when budgeted 2000 = efficient |
| **Collaboration Health** | 15% | Does it work well with other agents? | Handoffs to other agents completed successfully = good |

### Trust Tiers

Based on the score, agents fall into different tiers with different privileges:

```mermaid
graph LR
    subgraph "Trust Tiers (0-1000)"
        A["🔴 Untrusted\n0-299\nCREDENTIALS REVOKED"]
        B["🟠 Probationary\n300-499\nLimited + Warnings"]
        C["🟡 Standard\n500-699\nNormal Operations"]
        D["🟢 Trusted\n700-899\nFull Access"]
        E["🔵 Verified Partner\n900-1000\nMaximum Privileges"]
    end
    
    A --> B --> C --> D --> E
    
    style A fill:#ff4444,stroke:#333,color:#fff
    style B fill:#ff8800,stroke:#333,color:#fff
    style C fill:#ffcc00,stroke:#333,color:#000
    style D fill:#44bb44,stroke:#333,color:#fff
    style E fill:#4488ff,stroke:#333,color:#fff
```

### Trust Is Asymmetric: Hard to Earn, Easy to Lose

This is a key design choice. One bad action drops your score by about 8 points, but it takes around 5 good actions to earn those 8 points back. This is intentional — in security, you want to be cautious.

```mermaid
graph TD
    A[Agent starts at 500] -->|5 good actions| B[Score: ~540]
    A -->|1 bad action| C[Score: ~460]
    C -->|"Need ~5 good actions to recover"| A
    
    style A fill:#ffcc00,stroke:#333
    style B fill:#44bb44,stroke:#333,color:#fff
    style C fill:#ff4444,stroke:#333,color:#fff
```

### Trust Decay

If an agent goes quiet and doesn't do anything, its score slowly drops — 2 points per hour. This prevents "zombie agents" from sitting around with high trust indefinitely. The score never drops below 100 from decay alone.

---

## 5. How Agents Talk to Each Other

### The Trust Handshake

Before two agents can work together, they perform a **trust handshake** — a three-step verification process that takes less than 200 milliseconds (faster than a blink):

```mermaid
sequenceDiagram
    participant A as Agent A
    participant B as Agent B
    
    Note over A,B: Phase 1: Challenge
    A->>B: "Hey, prove you're really Agent B"
    A->>B: Sends random challenge (nonce)
    
    Note over A,B: Phase 2: Response
    B->>B: Signs challenge with private key
    B->>A: Sends signed response + trust score + capabilities
    
    Note over A,B: Phase 3: Verify
    A->>A: Checks signature with B's public key
    A->>A: Checks trust score ≥ 700
    A->>A: Checks capabilities match needs
    
    alt All checks pass
        A->>B: ✅ Handshake complete — let's work!
    else Any check fails
        A->>B: ❌ Access denied
    end
```

This is like meeting someone at a business conference:
1. You ask for their business card (challenge)
2. They hand it over (response)
3. You verify it's real by checking the company directory (verification)

### Delegation Chains (Passing Work Down)

When a supervisor agent delegates work to a specialist agent, the specialist can only get **fewer** permissions, never more. This prevents a chain of agents from gradually escalating privileges.

```mermaid
graph TD
    A["Supervisor Agent\nCapabilities: read, write, delete\nTrust Score: 850"] 
    -->|"Delegates with: read, write only"| B["Specialist Agent\nCapabilities: read, write\nTrust Score: ≤ 850"]
    B -->|"Delegates with: read only"| C["Sub-Agent\nCapabilities: read\nTrust Score: ≤ 850"]
    C -->|"❌ Cannot delegate further\n(max depth reached)"| D["Blocked"]
    
    style A fill:#4488ff,stroke:#333,color:#fff
    style B fill:#44bb44,stroke:#333,color:#fff
    style C fill:#ffcc00,stroke:#333
    style D fill:#ff4444,stroke:#333,color:#fff
```

Key rules:
- Capabilities can only **narrow** (never expand)
- Child trust score can never exceed the parent's starting score
- Maximum delegation depth: 5 levels (configurable, strict mode = 1)

---

## 6. Policies: The Rules Agents Must Follow

### What Are Policies?

Policies are simple YAML files that define what agents can and can't do. Think of them like the rules posted on the wall at a swimming pool.

### A Simple Policy Example

```yaml
# policies/default.yaml — The basic rules every agent must follow

name: default-trust-policy
version: "1.0"
description: "Basic safety rules for all agents"

rules:
  # Rule 1: Block agents with very low trust
  - name: block-untrusted-agents
    description: "If your trust score is below 200, you can't do anything"
    condition: "trust_score < 200"
    action: deny
    priority: 10

  # Rule 2: Warn about agents with low-ish trust
  - name: warn-low-trust
    description: "If your trust score is below 500, log a warning"
    condition: "trust_score < 500"
    action: warn
    priority: 20

  # Rule 3: No dangerous SQL queries
  - name: prevent-dangerous-sql
    description: "Block any SQL that tries to DROP or DELETE tables"
    condition: "tool_name == 'database_query' and ('DROP' in args or 'DELETE' in args)"
    action: deny
    priority: 5

  # Rule 4: Rate limiting — no more than 100 API calls per hour
  - name: api-rate-limit
    description: "Prevent agents from hammering APIs"
    condition: "tool_name == 'api_call'"
    action: allow
    limit: "100/hour"

defaults:
  min_trust_score: 500
  max_delegation_depth: 3
```

### Policy Actions Explained

| Action | What Happens | When to Use |
|--------|-------------|-------------|
| `allow` | Let the action proceed | Safe, expected actions |
| `deny` | Block the action entirely | Dangerous or unauthorized actions |
| `warn` | Allow but log a warning | Suspicious but not critical actions |
| `require_approval` | Pause and ask a human | High-impact actions needing human review |
| `log` | Allow and create an audit record | Actions you want to track |

### A Filesystem Security Policy

Here's a more specific example that controls which files agents can access:

```yaml
# policies/filesystem.yaml — Control file access

name: filesystem-security
version: "1.0"
description: "Rules for file system access"

rules:
  # Block access to sensitive system files
  - name: block-sensitive-paths
    description: "Never let agents read password files, SSH keys, etc."
    condition: >
      tool_name == 'filesystem_read' and 
      any(path in args.get('path', '') 
          for path in ['/etc/passwd', '/etc/shadow', '/.ssh/', '.env'])
    action: deny
    priority: 1

  # Allow reading from the data directory
  - name: allow-data-directory
    description: "Agents can read files in /data/"
    condition: "tool_name == 'filesystem_read' and args.get('path', '').startswith('/data/')"
    action: allow
    priority: 10

  # Block all write operations
  - name: no-writes
    description: "Read-only — agents cannot modify files"
    condition: "tool_name == 'filesystem_write'"
    action: deny
    priority: 1
```

---

## 7. Setting Up AgentMesh

### What You Need

- **Python 3.10 or newer** (check with `python3 --version`)
- **pip** (Python's package manager — comes with Python)
- A terminal/command line (Terminal on Mac, Command Prompt or WSL on Windows)

### Installation

```bash
# Step 1: Install AgentMesh
pip install agentmesh-platform

# Step 2: Verify it installed correctly
agentmesh --version
```

That's it. Two commands and you're ready.

### Quick Verification

```bash
# Check that everything is working
agentmesh status
```

You should see output showing AgentMesh is installed and ready.

### Installing from Source (For Development)

If you want to work with the source code (e.g., to contribute or experiment):

```bash
# Clone the repository
git clone https://github.com/microsoft/agent-governance-toolkit.git
cd agent-governance-toolkit

# Install the agent-mesh package in development mode
pip install -e "packages/agent-mesh[dev]"

# Run the tests to make sure everything works
cd packages/agent-mesh
pytest tests/ -x -q
```

---

## 8. Your First Agent (Step by Step)

### Step 1: Initialize Your Agent

The `agentmesh init` command creates the folder structure and config files for a new agent:

```bash
agentmesh init --name my-first-agent --sponsor your-email@example.com
```

This creates:

```
my-first-agent/
├── agentmesh.yaml          # Agent configuration
├── policies/
│   └── default.yaml         # Default security rules
└── README.md
```

### Step 2: Understand the Configuration

Open the generated `agentmesh.yaml`:

```yaml
agent:
  name: "my-first-agent"
  version: "0.1.0"
  did: "did:agentmesh:my-first-agent"

# YOU are responsible for this agent
sponsor:
  email: "your-email@example.com"

# Credentials expire every 15 minutes
identity:
  ttl_minutes: 15
  auto_rotate: true

# Only trust agents with scores above 500
trust:
  protocols:
    - "mcp"
    - "iatp"
  min_peer_score: 500

# Enable policy enforcement and audit logging
governance:
  policies_dir: "policies/"
  audit_enabled: true

# How to weight different trust dimensions
reward:
  dimensions:
    policy_compliance: 0.25
    resource_efficiency: 0.15
    output_quality: 0.20
    security_posture: 0.25
    collaboration_health: 0.15
```

### Step 3: Create Your Agent in Python

Here's a complete, runnable example that creates an agent, gives it an identity, and performs basic operations:

```python
#!/usr/bin/env python3
"""
My First AgentMesh Agent
========================
This script demonstrates the core AgentMesh workflow:
1. Create an agent identity
2. Set up governance policies
3. Perform a trust handshake
4. Execute a governed action
"""

# Copyright (c) Microsoft Corporation.
# Licensed under the MIT License.

import asyncio
from agentmesh.identity import AgentIdentity, IdentityRegistry
from agentmesh.trust import TrustBridge
from agentmesh.governance import PolicyEngine, AuditLog
from agentmesh.reward import RewardEngine


async def main():
    # ── Step 1: Create Your Agent's Identity ──────────────────────
    print("Creating agent identity...")
    
    my_agent = AgentIdentity.create(
        name="my-first-agent",
        sponsor="your-email@example.com",
        capabilities=["read:data", "write:reports"],
        organization="my-team",
    )
    
    print(f"  Agent DID:    {my_agent.did}")
    print(f"  Sponsor:      {my_agent.sponsor_email}")
    print(f"  Capabilities: {my_agent.capabilities}")
    print(f"  Public Key:   {my_agent.public_key[:32]}...")
    print()

    # ── Step 2: Register It ───────────────────────────────────────
    print("Registering agent...")
    
    registry = IdentityRegistry()
    registry.register(my_agent)
    
    print(f"  Registered: {my_agent.did}")
    print()

    # ── Step 3: Set Up Governance ─────────────────────────────────
    print("Setting up governance...")
    
    # Create a policy engine with simple rules
    policy_engine = PolicyEngine()
    policy_engine.load_yaml("""
    name: my-first-policy
    version: "1.0"
    rules:
      - name: block-low-trust
        condition: "trust_score < 300"
        action: deny
        priority: 10
      - name: allow-reads
        condition: "action_type == 'read'"
        action: allow
        priority: 20
    """)
    
    # Create an audit log (records everything that happens)
    audit_log = AuditLog()
    
    print("  Policy engine: loaded")
    print("  Audit log: active")
    print()

    # ── Step 4: Set Up Trust Scoring ──────────────────────────────
    print("Initializing trust scoring...")
    
    reward_engine = RewardEngine()
    
    # Record some positive behavior
    reward_engine.record_policy_compliance(
        agent_did=str(my_agent.did),
        compliant=True,
        policy_name="my-first-policy",
    )
    
    score = reward_engine.get_agent_score(str(my_agent.did))
    print(f"  Current trust score: {score.overall_score}/1000")
    print(f"  Trust tier: {score.tier}")
    print()

    # ── Step 5: Create a Second Agent and Do a Handshake ──────────
    print("Creating a peer agent for trust handshake...")
    
    peer_agent = AgentIdentity.create(
        name="peer-agent",
        sponsor="colleague@example.com",
        capabilities=["read:data"],
        organization="my-team",
    )
    registry.register(peer_agent)
    
    # Set up trust bridge
    bridge = TrustBridge(
        agent_did=str(my_agent.did),
        registry=registry,
    )
    
    # Verify the peer
    print("  Performing trust handshake...")
    result = await bridge.verify_peer(
        peer_did=str(peer_agent.did),
        required_trust_score=500,
    )
    
    print(f"  Handshake result: {'VERIFIED' if result.verified else 'FAILED'}")
    if result.verified:
        print(f"  Peer trust score: {result.trust_score}")
        print(f"  Peer capabilities: {result.capabilities}")
    print()

    # ── Step 6: Check the Audit Log ───────────────────────────────
    print("Audit log entries:")
    for entry in audit_log.get_recent(limit=5):
        print(f"  [{entry.timestamp}] {entry.action}: {entry.description}")
    
    print()
    print("Done! Your first agent is up and running.")


# Run it
if __name__ == "__main__":
    asyncio.run(main())
```

### Step 4: Run It

```bash
python my_first_agent.py
```

Expected output:

```
Creating agent identity...
  Agent DID:    did:mesh:a1b2c3d4e5f6...
  Sponsor:      your-email@example.com
  Capabilities: ['read:data', 'write:reports']
  Public Key:   MCowBQYDK2VwAyEA...

Registering agent...
  Registered: did:mesh:a1b2c3d4e5f6...

Setting up governance...
  Policy engine: loaded
  Audit log: active

Initializing trust scoring...
  Current trust score: 510/1000
  Trust tier: standard

Creating a peer agent for trust handshake...
  Performing trust handshake...
  Handshake result: VERIFIED
  Peer trust score: 500
  Peer capabilities: ['read:data']

Done! Your first agent is up and running.
```

---

## 9. Running the MCP Proxy (Securing AI Tools)

### What Is MCP?

MCP (Model Context Protocol) is a standard created by Anthropic that lets AI assistants (like Claude) use external tools — read files, query databases, call APIs. It's incredibly powerful but has no built-in security.

### The Problem with Raw MCP

```mermaid
graph LR
    A[Claude Desktop] -->|MCP| B[File System Server]
    A -->|MCP| C[Database Server]
    A -->|MCP| D[API Server]
    
    B -->|"Can read ANY file\n(including passwords)"| E[Your Files]
    C -->|"Can run ANY query\n(including DROP TABLE)"| F[Your Database]
    D -->|"Can call ANY endpoint\n(including internal APIs)"| G[Your APIs]
    
    style A fill:#4D96FF,stroke:#333,color:#fff
    style B fill:#ff6b6b,stroke:#333,color:#fff
    style C fill:#ff6b6b,stroke:#333,color:#fff
    style D fill:#ff6b6b,stroke:#333,color:#fff
```

### The AgentMesh MCP Proxy Solution

AgentMesh sits between the AI and the MCP servers, checking every action:

```mermaid
graph LR
    A[Claude Desktop] -->|MCP| P{AgentMesh Proxy}
    
    P -->|"✅ read /data/report.csv"| B[File System]
    P -->|"❌ read /etc/passwd"| B
    P -->|"✅ SELECT * FROM orders"| C[Database]
    P -->|"❌ DROP TABLE users"| C
    P -->|"✅ GET api.weather.com"| D[APIs]
    P -->|"❌ POST internal.company.com"| D
    
    P -->|"Every action logged"| L[Audit Log]
    
    style P fill:#6BCB77,stroke:#333,color:#fff
    style A fill:#4D96FF,stroke:#333,color:#fff
    style L fill:#9B59B6,stroke:#333,color:#fff
```

### Setting It Up (10 Seconds)

```bash
# Step 1: Install AgentMesh
pip install agentmesh-platform

# Step 2: Auto-configure for Claude Desktop
agentmesh init-integration --claude

# Step 3: Restart Claude Desktop
# That's it!
```

### Running the Proxy Manually

You can also run the proxy directly with different security levels:

```bash
# STRICT — Deny by default, only explicitly allowed actions pass
agentmesh proxy --policy strict \
  --target npx -y @modelcontextprotocol/server-filesystem /Users/me/safe-folder

# MODERATE — Most read operations allowed, writes restricted
agentmesh proxy --policy moderate \
  --target npx -y @modelcontextprotocol/server-filesystem /Users/me

# PERMISSIVE — Most operations allowed, only dangerous ones blocked
agentmesh proxy --policy permissive \
  --target npx -y @modelcontextprotocol/server-filesystem /Users/me
```

### How the Proxy Works Internally

```mermaid
sequenceDiagram
    participant C as Claude Desktop
    participant P as AgentMesh Proxy
    participant S as MCP Server (Filesystem)
    
    C->>P: "Read file /data/report.csv"
    
    Note over P: Step 1: Check identity
    P->>P: Verify agent credentials
    
    Note over P: Step 2: Check policy
    P->>P: Is "read /data/*" allowed? → YES
    
    Note over P: Step 3: Check trust score
    P->>P: Score 750 ≥ threshold 500? → YES
    
    P->>S: Forward: Read /data/report.csv
    S->>P: File contents
    
    Note over P: Step 4: Sanitize output
    P->>P: Scrub secrets, add verification footer
    
    Note over P: Step 5: Audit log
    P->>P: Log: "read /data/report.csv → allowed"
    
    P->>C: Sanitized file contents + verification
```

### Writing Custom Proxy Policies

Create a file called `my-proxy-policy.yaml`:

```yaml
name: my-custom-policy
version: "1.0"
description: "Custom rules for my MCP proxy"

rules:
  # Allow reading CSV and JSON files in /data/
  - name: allow-data-reads
    condition: >
      tool_name == 'read_file' and 
      args.get('path', '').startswith('/data/') and
      args.get('path', '').endswith(('.csv', '.json'))
    action: allow
    priority: 10

  # Block everything else by default
  - name: deny-by-default
    condition: "true"
    action: deny
    priority: 100

  # Log all database queries
  - name: audit-db-queries
    condition: "tool_name == 'query'"
    action: log
    priority: 5
```

Run the proxy with your custom policy:

```bash
agentmesh proxy --policy-file my-proxy-policy.yaml \
  --target npx -y @modelcontextprotocol/server-filesystem /data
```

---

## 10. Real-World Examples

### Example 1: Multi-Agent Customer Service

A supervisor agent receives customer tickets and delegates to specialist agents, each with narrowed permissions:

```python
# Copyright (c) Microsoft Corporation.
# Licensed under the MIT License.

"""
Multi-Agent Customer Service System
====================================
A supervisor agent routes customer tickets to specialists.
Each specialist only has the capabilities it needs.
"""

import asyncio
from agentmesh.identity import AgentIdentity, IdentityRegistry
from agentmesh.trust import TrustBridge
from agentmesh.governance import PolicyEngine


async def run_customer_service():
    registry = IdentityRegistry()
    
    # ── Create the Supervisor (broad capabilities) ────────────
    supervisor = AgentIdentity.create(
        name="supervisor",
        sponsor="manager@company.com",
        capabilities=[
            "read:tickets",
            "write:tickets",
            "read:customer-data",
            "read:billing",
            "write:refunds",
            "escalate:human",
        ],
        organization="support-team",
    )
    registry.register(supervisor)
    
    # ── Create Specialists (narrow capabilities) ──────────────
    
    # Billing specialist — can only see billing info and issue refunds
    billing_agent = AgentIdentity.create(
        name="billing-specialist",
        sponsor="manager@company.com",
        capabilities=["read:billing", "write:refunds"],
        organization="support-team",
    )
    billing_agent.parent_did = str(supervisor.did)
    billing_agent.delegation_depth = 1
    registry.register(billing_agent)
    
    # Tech support — can only read tickets and customer data
    tech_agent = AgentIdentity.create(
        name="tech-support",
        sponsor="manager@company.com",
        capabilities=["read:tickets", "read:customer-data"],
        organization="support-team",
    )
    tech_agent.parent_did = str(supervisor.did)
    tech_agent.delegation_depth = 1
    registry.register(tech_agent)
    
    # ── Set Up Trust ──────────────────────────────────────────
    bridge = TrustBridge(
        agent_did=str(supervisor.did),
        registry=registry,
    )
    
    # ── Simulate Routing a Ticket ─────────────────────────────
    ticket = {
        "id": "TICKET-1234",
        "type": "billing",
        "customer": "jane@example.com",
        "issue": "Charged twice for subscription",
    }
    
    print(f"New ticket: {ticket['id']} — {ticket['issue']}")
    print(f"Type: {ticket['type']}")
    print()
    
    # Supervisor verifies the billing specialist
    result = await bridge.verify_peer(
        peer_did=str(billing_agent.did),
        required_trust_score=500,
    )
    
    if result.verified:
        print(f"Delegating to {billing_agent.name}...")
        print(f"  Verified: trust score = {result.trust_score}")
        print(f"  Delegated capabilities: {result.capabilities}")
        print(f"  Note: Billing agent CANNOT access tech support data")
    else:
        print("Billing specialist failed verification — escalating to human")


asyncio.run(run_customer_service())
```

The architecture looks like this:

```mermaid
graph TD
    T[Customer Ticket] --> S[Supervisor Agent]
    
    S -->|"Billing ticket\nDelegates: read:billing, write:refunds"| B[Billing Specialist]
    S -->|"Tech ticket\nDelegates: read:tickets, read:customer-data"| TC[Tech Support]
    S -->|"Complex ticket\nDelegates: escalate:human"| H[Human Escalation]
    
    B --> R1[Process Refund]
    TC --> R2[Troubleshoot Issue]
    H --> R3[Human Agent Takes Over]
    
    style S fill:#4D96FF,stroke:#333,color:#fff
    style B fill:#6BCB77,stroke:#333,color:#fff
    style TC fill:#6BCB77,stroke:#333,color:#fff
    style H fill:#FFD93D,stroke:#333
```

### Example 2: MCP Tool Server with Policy Enforcement

A governed MCP server that checks every tool call against policies:

```python
# Copyright (c) Microsoft Corporation.
# Licensed under the MIT License.

"""
Governed MCP Tool Server
========================
An MCP server that enforces policies on every tool call.
Demonstrates: rate limiting, path blocking, SQL injection prevention.
"""

import asyncio
from agentmesh.integrations.mcp import TrustGatedMCPServer, MCPTool
from agentmesh.identity import AgentIdentity, IdentityRegistry
from agentmesh.governance import PolicyEngine, AuditLog


async def run_governed_server():
    # ── Setup ─────────────────────────────────────────────────
    registry = IdentityRegistry()
    audit_log = AuditLog()
    
    server_identity = AgentIdentity.create(
        name="mcp-tool-server",
        sponsor="devops@company.com",
        capabilities=["tool:filesystem:read", "tool:database:query"],
    )
    registry.register(server_identity)
    
    # ── Create the Governed Server ────────────────────────────
    server = TrustGatedMCPServer(
        identity=server_identity,
        registry=registry,
        audit_log=audit_log,
    )
    
    # ── Register Tools ────────────────────────────────────────
    
    # A file reading tool — governed by filesystem policies
    @server.tool(
        name="read_file",
        description="Read a file from the filesystem",
        required_capability="tool:filesystem:read",
        min_trust_score=500,
    )
    async def read_file(path: str) -> str:
        with open(path, encoding="utf-8") as f:
            return f.read()
    
    # A database query tool — governed by SQL policies
    @server.tool(
        name="query_db",
        description="Run a SQL query",
        required_capability="tool:database:query",
        min_trust_score=700,  # Higher trust needed for DB access
    )
    async def query_db(sql: str) -> str:
        # In production, this would connect to a real database
        return f"Results for: {sql}"
    
    # ── Load Policies ─────────────────────────────────────────
    server.load_policy_file("policies/default.yaml")
    server.load_policy_file("policies/filesystem.yaml")
    
    # ── Start the Server ──────────────────────────────────────
    print("Starting governed MCP server...")
    print("  Tools: read_file (trust ≥ 500), query_db (trust ≥ 700)")
    print("  Policies: filesystem blocking, SQL injection prevention")
    print("  Audit: all actions logged to hash-chain")
    print()
    
    await server.start()


asyncio.run(run_governed_server())
```

### Example 3: Trust Score Monitoring Dashboard

AgentMesh includes a Streamlit dashboard for visualizing agent trust scores in real-time:

```bash
# Install Streamlit if needed
pip install streamlit plotly

# Run the dashboard
cd packages/agent-mesh/examples/06-trust-score-dashboard/
streamlit run trust_dashboard.py
```

The dashboard shows:

```mermaid
graph TB
    subgraph "Trust Score Dashboard"
        A[Agent Leaderboard\nRanked by trust score] 
        B[Trust Radar Chart\n5 dimensions per agent]
        C[Score History\nHow scores change over time]
        D[Credential Monitor\nExpiration countdown]
        E[Compliance Status\nPolicy violations]
        F[Network Graph\nWhich agents trust each other]
    end
    
    style A fill:#4D96FF,stroke:#333,color:#fff
    style B fill:#6BCB77,stroke:#333,color:#fff
    style C fill:#FFD93D,stroke:#333
    style D fill:#FF6B6B,stroke:#333,color:#fff
    style E fill:#9B59B6,stroke:#333,color:#fff
    style F fill:#FF8C00,stroke:#333,color:#fff
```

---

## 11. Architecture Deep Dive

### The Complete Flow: From Request to Response

Here is what happens when an AI agent tries to perform an action through AgentMesh:

```mermaid
flowchart TD
    A[Agent sends request\n'Read /data/sales.csv'] --> B{Identity Check}
    
    B -->|"No valid credentials"| C[❌ REJECTED\nReason: No identity]
    B -->|"Credentials valid"| D{Trust Score Check}
    
    D -->|"Score < threshold"| E[❌ REJECTED\nReason: Insufficient trust]
    D -->|"Score ≥ threshold"| F{Capability Check}
    
    F -->|"Missing required capability"| G[❌ REJECTED\nReason: No permission]
    F -->|"Has required capability"| H{Policy Evaluation}
    
    H -->|"Policy says DENY"| I[❌ REJECTED\nReason: Policy violation]
    H -->|"Policy says WARN"| J[⚠️ ALLOWED\nWarning logged]
    H -->|"Policy says ALLOW"| K[✅ Action Executed]
    
    J --> L[Update Trust Score]
    K --> L
    I --> L
    
    L --> M[Write to Audit Log]
    M --> N[Return Result to Agent]
    
    style B fill:#45B7D1,stroke:#333,color:#fff
    style D fill:#FF6B6B,stroke:#333,color:#fff
    style F fill:#4ECDC4,stroke:#333,color:#fff
    style H fill:#96CEB4,stroke:#333,color:#fff
    style C fill:#333,stroke:#333,color:#fff
    style E fill:#333,stroke:#333,color:#fff
    style G fill:#333,stroke:#333,color:#fff
    style I fill:#333,stroke:#333,color:#fff
```

### How the Audit Log Works

Every action creates an entry in a **hash-chain audit log** — each entry contains a hash of the previous entry, making it impossible to tamper with old records without detection (the same technology used in blockchain):

```mermaid
graph LR
    A["Entry 1\nhash: abc123\nprev: 000000"] --> B["Entry 2\nhash: def456\nprev: abc123"]
    B --> C["Entry 3\nhash: ghi789\nprev: def456"]
    C --> D["Entry 4\nhash: jkl012\nprev: ghi789"]
    
    style A fill:#4D96FF,stroke:#333,color:#fff
    style B fill:#4D96FF,stroke:#333,color:#fff
    style C fill:#4D96FF,stroke:#333,color:#fff
    style D fill:#4D96FF,stroke:#333,color:#fff
```

If someone tries to change Entry 2, its hash would change, and Entry 3's "prev" hash wouldn't match anymore. The entire chain breaks, and the tampering is detected.

### Multi-Protocol Support

AgentMesh works with multiple agent communication protocols through a unified Trust Bridge:

```mermaid
graph TB
    subgraph "Your Application"
        APP[Your Code]
    end
    
    subgraph "AgentMesh Trust Bridge"
        TB[Unified Trust Layer]
    end
    
    subgraph "Protocols"
        MCP["MCP\n(Anthropic)\nTool binding"]
        A2A["A2A\n(Google)\nAgent coordination"]
        IATP["IATP\n(Microsoft)\nTrust handshakes"]
        SPIFFE["SPIFFE\nWorkload identity"]
    end
    
    APP --> TB
    TB --> MCP
    TB --> A2A
    TB --> IATP
    TB --> SPIFFE
    
    style TB fill:#6BCB77,stroke:#333,color:#fff
    style APP fill:#4D96FF,stroke:#333,color:#fff
    style MCP fill:#FF8C00,stroke:#333,color:#fff
    style A2A fill:#FF8C00,stroke:#333,color:#fff
    style IATP fill:#FF8C00,stroke:#333,color:#fff
    style SPIFFE fill:#FF8C00,stroke:#333,color:#fff
```

You write your code once using AgentMesh, and it handles security regardless of which protocol is used underneath. Like how HTTPS secures all web traffic regardless of whether you're using Chrome, Firefox, or Safari.

### SDKs: Use AgentMesh in Any Language

AgentMesh isn't just Python. The same security concepts work in four languages:

| Language | Package | Install Command |
|----------|---------|----------------|
| **Python** | `agentmesh-platform` | `pip install agentmesh-platform` |
| **TypeScript** | `@agentmesh/sdk` | `npm install @agentmesh/sdk` |
| **Rust** | `agentmesh` | Add to `Cargo.toml` |
| **Go** | `agentmesh` | `go get github.com/microsoft/agent-governance-toolkit/packages/agent-mesh/sdks/go` |

**TypeScript example:**

```typescript
import { AgentMeshClient } from '@agentmesh/sdk';

// Create a governed agent client
const client = AgentMeshClient.create('my-agent', {
  sponsor: 'dev@company.com',
  capabilities: ['data.read'],
  policyRules: [
    { action: 'data.read', effect: 'allow' },
    { action: 'data.write', effect: 'deny' },
  ],
});

// Every action goes through governance
const result = await client.executeWithGovernance('data.read', {
  path: '/data/report.csv',
});

console.log(result.allowed);     // true
console.log(result.trustScore);  // 750
console.log(result.auditId);     // "audit-abc123"
```

**Go example:**

```go
package main

import (
    "fmt"
    "github.com/microsoft/agent-governance-toolkit/packages/agent-mesh/sdks/go/agentmesh"
)

func main() {
    // Create a governed client
    client, _ := agentmesh.NewClient(
        agentmesh.WithName("my-agent"),
        agentmesh.WithSponsor("dev@company.com"),
        agentmesh.WithCapabilities("data.read"),
    )

    // Execute with governance
    result, _ := client.ExecuteWithGovernance("data.read", map[string]string{
        "path": "/data/report.csv",
    })

    fmt.Printf("Allowed: %v, Trust: %d\n", result.Allowed, result.TrustScore)
}
```

---

## 12. FAQ and Troubleshooting

### Frequently Asked Questions

**Q: Does AgentMesh slow down my AI agents?**
A: Barely. Policy evaluation takes less than 5 milliseconds, and trust handshakes complete in under 200ms. For comparison, a typical API call takes 100-500ms.

**Q: What happens if AgentMesh goes down?**
A: AgentMesh follows a **fail-closed** design. If it can't evaluate a policy, the action is blocked. This means a failure makes things *more* secure, not less.

**Q: Can I use AgentMesh with ChatGPT / Claude / Gemini?**
A: Yes. AgentMesh works with any agent framework. There are specific integrations for LangChain, LangGraph, CrewAI, OpenAI Swarm, and more. For Claude specifically, the MCP proxy integration is the fastest way to get started.

**Q: Is AgentMesh free?**
A: Yes, it's open source under the MIT License.

**Q: Do I need a database to run AgentMesh?**
A: No. For development and small deployments, AgentMesh uses in-memory storage. For production, you can optionally connect Redis or PostgreSQL for persistence.

### Common Issues

**"agentmesh: command not found"**
```bash
# Make sure it's installed
pip install agentmesh-platform

# If using a virtual environment, activate it first
source venv/bin/activate
```

**"Trust handshake failed"**
- Check that both agents are registered in the same registry
- Verify the peer's trust score meets your threshold
- Make sure credentials haven't expired (15-min TTL)

**"Policy evaluation error"**
- Validate your YAML syntax: `agentmesh policy validate my-policy.yaml`
- Check that condition expressions use valid syntax
- Remember: evaluation errors result in DENY (fail-closed)

### CLI Quick Reference

```bash
# Initialize a new agent project
agentmesh init --name <name> --sponsor <email>

# Register your agent with the mesh
agentmesh register

# Check agent status (identity, trust score, credential TTL)
agentmesh status

# Validate a policy file
agentmesh policy validate <policy-file.yaml>

# View audit logs (real-time)
agentmesh audit --follow

# View audit logs for a specific agent
agentmesh audit --agent did:mesh:abc123

# Run the MCP proxy
agentmesh proxy --policy <strict|moderate|permissive> --target <command>

# Set up Claude Desktop integration
agentmesh init-integration --claude
```

---

## Summary

AgentMesh gives you control over AI agents by providing:

| Feature | What It Does | Why It Matters |
|---------|-------------|---------------|
| **Identity** | Unique, unforgeable ID for each agent | Know exactly who is doing what |
| **Trust Scoring** | Behavioral reputation score (0-1000) | Bad actors get restricted automatically |
| **Policies** | Declarative rules in simple YAML | Define what agents can/can't do in plain language |
| **Audit Logs** | Tamper-proof record of every action | Full accountability and compliance |
| **MCP Proxy** | Security layer for AI tool access | Protect your files, databases, and APIs |
| **Delegation** | Controlled permission passing | Agents can only give away fewer permissions, never more |
| **Credential Rotation** | Auto-expiring, auto-renewing keys | Stolen credentials become useless in 15 minutes |

Think of it this way: you wouldn't give every employee at a company unlimited access to everything. AgentMesh makes sure AI agents play by the same rules humans do.

---

*Built by Microsoft. Open source under MIT License. Part of the [Agent Governance Toolkit](https://github.com/microsoft/agent-governance-toolkit).*
