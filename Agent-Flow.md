# Agentic Architecture: Optimizing Accuracy and Latency

This guide presents five orchestration strategies for a three-agent meal analysis system: **Input Guardrails → Meal Inference → Output Safety**. Each option represents a different point on the accuracy-latency spectrum, with clear guidance on when to choose each approach.

---

## Table of Contents

- [Foundational Architecture](#foundational-architecture)
- [Option A: Strict Sequential Gate](#option-a-strict-sequential-gate)
- [Option B: Two-Call Single Image Pass](#option-b-two-call-single-image-pass)
- [Option C: Speculative Parallelism](#option-c-speculative-parallelism)
- [Option D: Cascade with Bounded Repair](#option-d-cascade-with-bounded-repair) ⭐ Recommended
- [Option E: Conditional Ensemble](#option-e-conditional-ensemble)
- [Comparison Summary](#comparison-summary)
- [Decision Tree](#decision-tree)
- [Production Checklist](#production-checklist)

---

## Foundational Architecture

Before diving into orchestration options, let's establish the common components that all architectures share. The key insight is to keep agents as **stateless workers** while centralizing all sequencing, error handling, and observability in a **Supervisor layer**.

```mermaid
flowchart TB
    subgraph Client Layer
        C[Client Application]
    end
    
    subgraph Gateway Layer
        GW[API Gateway<br/>Auth • Rate Limits • Request ID]
    end
    
    subgraph Processing Layer
        IN[Image Normalizer<br/>Resize • Compress • Hash]
        OS[Object Storage<br/>Original + Thumbnail]
    end
    
    subgraph Orchestration Layer
        SUP[Supervisor / Orchestrator<br/>Sequencing • Retries • Timeouts • Metrics]
    end
    
    subgraph Agent Layer
        G[🛡️ Input Guardrails<br/>Image Validation]
        M[🍽️ Meal Inference<br/>Vision → Structured JSON]
        S[✅ Output Safety<br/>Content Validation]
    end
    
    subgraph Observability
        OBS[Telemetry<br/>Latency • Tokens • Cache Hits]
    end
    
    C --> GW
    GW --> IN
    IN --> OS
    IN --> SUP
    SUP --> G
    SUP --> M
    SUP --> S
    SUP --> OBS
```

### Why This Structure Matters

The Supervisor pattern gives you flexibility to swap orchestration modes without rewriting agent prompts. Each agent focuses solely on its domain (validation, inference, or safety), while the Supervisor handles the messy reality of production systems: retries, timeouts, circuit breakers, and metrics collection. This separation also makes testing dramatically easier since you can evaluate each agent in isolation.

---

## Option A: Strict Sequential Gate

**Profile:** Lowest wasted compute • Highest p95 latency • Simplest to debug

This is the most straightforward approach where each agent runs only after the previous one succeeds. The guardrail must pass before any inference begins, ensuring you never waste compute on invalid inputs.

```mermaid
sequenceDiagram
    participant C as 📱 Client
    participant S as 🎯 Supervisor
    participant G as 🛡️ Guardrails
    participant M as 🍽️ Meal Analysis
    participant O as ✅ Safety Check

    C->>S: Upload meal image
    S->>G: Validate image
    
    alt ❌ Guardrails Fail
        G-->>S: Rejection reason
        S-->>C: Blocked response
    else ✅ Guardrails Pass
        G-->>S: Valid image
        S->>M: Analyze meal (image)
        M-->>S: Meal JSON
        S->>O: Validate output
        alt ❌ Safety Fail
            O-->>S: Safety violation
            S-->>C: Safe fallback
        else ✅ Safety Pass
            O-->>S: Approved
            S-->>C: Return meal JSON
        end
    end
```

### Latency Formula

```
Total Latency = T_guardrails + T_inference + T_safety
```

### Trade-offs

| Advantages | Disadvantages |
|------------|---------------|
| Zero wasted inference on rejected images | Worst p95 latency (all calls are serial) |
| Simplest failure modes to debug | No parallelization opportunity |
| Deterministic, predictable control flow | Each millisecond of agent latency adds directly to total |
| Lowest cost when rejection rate is high | |

### When to Use Option A

This option shines when your guardrail rejection rate is meaningful (greater than 15-20%), when cost control matters more than p95 latency, or when you're in early development and want the simplest debugging experience. The predictability of serial execution makes it much easier to reason about failures and trace issues through the system.

---

## Option B: Two-Call Single Image Pass

**Profile:** Fewest API calls • Optimal for clean inputs • Fast path winner

Here's a key insight: the image is the expensive part. By combining guardrails and meal inference into a single multimodal API call, you eliminate one entire image-processing round trip. The output safety check remains separate since it only needs text.

```mermaid
sequenceDiagram
    participant C as 📱 Client
    participant S as 🎯 Supervisor
    participant GM as 🛡️🍽️ Combined<br/>Guardrails + Inference
    participant O as ✅ Safety Check

    C->>S: Upload meal image
    Note over S,GM: Single image pass
    S->>GM: Validate + Analyze (image)
    
    alt ❌ Guardrails Fail
        GM-->>S: Rejection (no inference)
        S-->>C: Blocked response
    else ✅ Valid + Analyzed
        GM-->>S: Meal JSON
        S->>O: Validate output (text only)
        alt ❌ Safety Fail
            O-->>S: Safety violation
            S-->>C: Safe fallback
        else ✅ Safety Pass
            O-->>S: Approved
            S-->>C: Return meal JSON
        end
    end
```

### Latency Formula

```
Total Latency = T_combined_image_call + T_safety_text_only
```

### Trade-offs

| Advantages | Disadvantages |
|------------|---------------|
| Only ONE image-processing call (major latency win) | Pays inference cost even when guardrails would fail |
| Reduced network payload (image sent once) | Combined prompt is more complex to maintain |
| Maintains independent safety validation | Less granular observability per concern |
| Simpler than parallel approaches | |

### Decision Rule for Option B

If `rejection_rate × inference_cost` is small relative to your latency SLO pressure, Option B is usually the best default. This works particularly well when most images are valid food photos and your primary concern is reducing response time rather than minimizing cost on rejected inputs.

---

## Option C: Speculative Parallelism

**Profile:** Best p95 latency • Maximum parallelization • Higher waste on rejects

This approach treats guardrails as a speculative gate: start both guardrails and inference concurrently, then cancel or ignore the inference result if guardrails fail. This mirrors "optimistic execution" patterns commonly used in modern agentic systems where you assume success and recover gracefully from failure.

```mermaid
sequenceDiagram
    participant C as 📱 Client
    participant S as 🎯 Supervisor
    participant G as 🛡️ Guardrails
    participant M as 🍽️ Meal Analysis
    participant O as ✅ Safety Check

    C->>S: Upload meal image
    
    par Parallel Execution
        S->>G: Validate image
        S->>M: Analyze meal (speculative)
    end
    
    G-->>S: Validation result
    
    alt ❌ Guardrails Fail
        Note over S,M: Cancel/ignore inference
        S-->>C: Blocked response
    else ✅ Guardrails Pass
        M-->>S: Meal JSON (awaited)
        S->>O: Validate output
        alt ❌ Safety Fail
            S-->>C: Safe fallback
        else ✅ Safety Pass
            S-->>C: Return meal JSON
        end
    end
```

### Latency Formula

```
Total Latency = max(T_guardrails, T_inference) + T_safety
```

### Trade-offs

| Advantages | Disadvantages |
|------------|---------------|
| Best p50/p95 latency for valid inputs | Wasted inference on all rejected images |
| Same agent interfaces (orchestration change only) | Requires cancellation semantics |
| Guardrails don't block the critical path | More complex async orchestration |
| | Two image processing calls |

### When to Use Option C

This option makes sense when you have tight p95 SLOs (say, under 500ms), your rejection rate is very low (less than 5%), and you can tolerate wasted inference cost in exchange for the latency benefit. The orchestration complexity is real, so make sure your team is comfortable with async patterns and cancellation semantics before committing to this approach.

---

## Option D: Cascade with Bounded Repair

**Profile:** ⭐ Recommended • Best production balance • Fast path + quality recovery

This is typically the winning architecture in real production because it preserves a fast path while adding bounded recovery for edge cases. The key insight is that most requests are straightforward, but a small percentage need extra attention. Rather than over-engineering every request, we add a single escalation/repair step that only triggers when needed.

```mermaid
flowchart TB
    C[📱 Client Upload] --> G[🛡️ Input Guardrails]
    
    G -->|❌ Fail| BLK[🚫 Blocked Response]
    G -->|✅ Pass| M1[🍽️ Meal Analysis<br/>Fast Model]
    
    M1 --> VAL{Local Validation<br/>Schema • Plausibility}
    
    VAL -->|✅ Valid| S1[✅ Safety Check]
    VAL -->|❌ Issues| ESC[⬆️ Escalate to<br/>Stronger Model]
    
    ESC --> S1
    
    S1 -->|✅ Pass| RET[📤 Return JSON]
    S1 -->|❌ Fail| REP[🔧 Repair Text<br/>Keep Macros Frozen]
    
    REP --> S2[✅ Re-check Safety<br/>Once Only]
    
    S2 -->|✅ Pass| RET
    S2 -->|❌ Still Fail| FALL[🛟 Safe Fallback]
```

### Escalation Triggers

The local validation step checks for patterns that predict accuracy issues:

| Trigger | What It Catches |
|---------|-----------------|
| 📊 Implausible macros | Calories that don't match visible portions |
| 🥗 Sparse ingredients | Fewer than 2 items detected in a complex dish |
| 📷 Low image quality | Blur, poor exposure, or unusual angles |
| ⚠️ Safety flags | Tone or content issues in generated text |

### Trade-offs

| Advantages | Disadvantages |
|------------|---------------|
| Fast for the common case (no escalation needed) | More logic states to test |
| High accuracy where it matters (edge cases get attention) | Requires defining escalation triggers |
| Bounded worst-case behavior (N=1 escalation limit) | Slightly higher p95 on escalated requests |
| Clean evaluation (schemas stay stable) | |

### Key Implementation Detail

The repair step rewrites **only text fields** (guidance, descriptions) while keeping macros and ingredients frozen. This prevents the repair from introducing new numerical errors while fixing tone or safety issues. Think of it as a targeted surgical fix rather than regenerating the entire response.

### Why This Option Usually Wins

Most production systems have a bimodal distribution of request difficulty: the vast majority are straightforward (clear food photo, recognizable dishes), while a small tail involves ambiguity (unusual cuisines, complex multi-dish plates, poor lighting). Option D optimizes for the common case while still handling the tail gracefully. The bounded nature of the escalation (exactly one retry) means your worst-case latency remains predictable.

---

## Option E: Conditional Ensemble

**Profile:** Accuracy-first • Maximum robustness • Higher cost on routed cases

For high-value requests or when confidence is low, run inference multiple times (potentially with different models or seeds) and aggregate results. This guards against one-shot hallucinations but comes at significant cost.

```mermaid
flowchart TB
    C[📱 Client Upload] --> G[🛡️ Guardrails]
    G -->|❌ Fail| BLK[🚫 Blocked]
    G -->|✅ Pass| CONF{Confidence<br/>Assessment}
    
    CONF -->|High Confidence| M1[🍽️ Single Inference]
    CONF -->|Low Confidence| PAR[Parallel Ensemble]
    
    subgraph PAR [Ensemble Execution]
        MA[Model A<br/>Inference]
        MB[Model B<br/>Inference]
    end
    
    MA --> AGG[🔄 Aggregate<br/>Vote • Average • Union]
    MB --> AGG
    
    M1 --> S[✅ Safety Check]
    AGG --> S
    
    S -->|✅ Pass| RET[📤 Return JSON]
    S -->|❌ Fail| FALL[🛟 Fallback]
```

### Aggregation Strategy

| Field Type | Aggregation Method |
|------------|-------------------|
| 🗳️ Glycemic color | Majority vote |
| 📊 Macro values | Arithmetic average |
| 🥗 Ingredients | Set union |
| ✍️ Guidance text | Select highest-quality response |

### Trade-offs

| Advantages | Disadvantages |
|------------|---------------|
| Maximum robustness against hallucinations | 2x+ cost on routed requests |
| Statistical averaging improves macro accuracy | Higher latency (even with parallelism) |
| Can leverage different model strengths | Aggregation logic adds complexity |

### When to Use Option E

Reserve this for scenarios where accuracy is non-negotiable and cost is secondary, such as premium user tiers, medical-adjacent applications, or when building ground-truth datasets for future model fine-tuning. For most production workloads, the cost and latency overhead isn't justified.

---

## Comparison Summary

| Option | Typical Calls | Image Passes | p95 Latency | Cost on Rejects | Complexity |
|--------|---------------|--------------|-------------|-----------------|------------|
| **A:** Serial Gate | 1–3 | 1–2 | 🔴 Worst | 🟢 Lowest | 🟢 Low |
| **B:** Two-Call Combined | 2 | 1 | 🟢 Very Good | 🟡 Higher | 🟡 Medium |
| **C:** Speculative Parallel | 2–3 | 2 | 🟢 Best | 🟡 Higher | 🔴 High |
| **D:** Cascade + Repair ⭐ | 3 (+1 on fail) | 1–2 | 🟢 Very Good | 🟡 Medium | 🟡 High |
| **E:** Conditional Ensemble | 3+ (conditional) | 2+ | 🟡 Variable | 🟡 Medium/High | 🔴 High |

---

## Decision Tree

Use this flowchart to select the right option for your use case:

```mermaid
flowchart TB
    START[What's your priority?] --> Q1{Rejection rate<br/>> 15%?}
    
    Q1 -->|Yes| A[Option A<br/>Serial Gate]
    Q1 -->|No| Q2{Tight p95 SLO<br/>< 500ms?}
    
    Q2 -->|Yes| Q3{Can tolerate<br/>wasted inference?}
    Q3 -->|Yes| C[Option C<br/>Speculative Parallel]
    Q3 -->|No| B[Option B<br/>Two-Call Combined]
    
    Q2 -->|No| Q4{Need accuracy<br/>on edge cases?}
    
    Q4 -->|Yes| D[Option D<br/>Cascade + Repair ⭐]
    Q4 -->|Critical| E[Option E<br/>Conditional Ensemble]
    Q4 -->|No| B
```

---

## Production Checklist

Regardless of which option you choose, these items are critical for production success.

### Must Have

These are non-negotiable for a production deployment:

| Item | Why It Matters |
|------|----------------|
| **Strict JSON Schema enforcement** | Prevents schema drift and eliminates retry loops from malformed outputs |
| **Safety checks cover ALL returned fields** | Including macros, ingredient names, and text—not just the obvious guidance field |
| **Timeouts + retries at Supervisor level** | Individual agent calls can hang; the Supervisor needs to handle this gracefully |
| **Image normalization** | Resize and compress before inference to reduce latency and improve consistency |
| **Per-stage telemetry and tracing** | You can't optimize what you can't measure—track latency, tokens, and cache hits per agent |

### Optimization Levers

These can provide significant gains once the basics are solid:

| Lever | Expected Impact |
|-------|-----------------|
| **Prompt caching** | Structure prompts so static instructions form a stable prefix; can reduce latency by 30-50% |
| **Image hash caching** | Skip re-analysis for duplicate images; especially valuable for repeat uploads |
| **Verbosity control** | Set output verbosity to "low" for production payloads to reduce token count |
| **Reasoning effort tuning** | If using reasoning models, start with low effort and only escalate when needed |

### Model Selection Guidelines

| Agent | Recommended Tier | Rationale |
|-------|------------------|-----------|
| Input Guardrails | Fast/small model | Classification-like task with clear binary outputs |
| Meal Inference | Strong multimodal model | Requires vision understanding and structured generation |
| Output Safety | Fast/small model | Text-only classification with safety rubric |
| Escalation Model | Premium tier | Only invoked on edge cases; accuracy justifies cost |

---

## Next Steps

Once you've selected an architecture option, consider these follow-up activities:

1. **Define your escalation triggers** if using Option D—start with the four listed above and refine based on observed failure patterns
2. **Set up A/B testing infrastructure** to compare options in production with real traffic
3. **Establish baseline metrics** for latency percentiles, accuracy scores, and cost per request before making changes
4. **Create runbooks** for common failure scenarios (agent timeout, safety rejection spike, model degradation)

The architecture you choose today doesn't need to be permanent. Many teams start with Option A for simplicity, graduate to Option B for latency gains, and eventually adopt Option D as they identify specific edge cases that need attention. The Supervisor pattern makes these transitions relatively straightforward since the agents themselves don't need to change.
