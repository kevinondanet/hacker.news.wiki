# Agentic Architecture Guide

**Optimizing Accuracy and Latency for Production**

This guide presents five production-ready architectural patterns for a 3-agent meal analysis system. Each pattern offers different trade-offs between accuracy, latency, cost, and operational complexity.

---

## Table of Contents

- [Executive Summary](#executive-summary)
- [The 3-Agent System Overview](#the-3-agent-system-overview)
  - [Agent 1: Input Guardrails](#agent-1-input-guardrails-guardrailcheck)
  - [Agent 2: Meal Inference](#agent-2-meal-inference-mealanalysis)
  - [Agent 3: Output Guardrails](#agent-3-output-guardrails-safetychecks)
- [Architecture Options](#architecture-options)
  - [Option 1: Strict Sequential Pipeline](#option-1-strict-sequential-pipeline)
  - [Option 2: Speculative Parallel Execution](#option-2-speculative-parallel-execution)
  - [Option 3: Two-Call Combined Pipeline](#option-3-two-call-combined-pipeline)
  - [Option 4: Cascaded Fast/Slow Path](#option-4-cascaded-fastslow-path)
  - [Option 5: Production-Hardened with Repair Loop](#option-5-production-hardened-with-repair-loop)
- [Trade-off Matrix](#trade-off-matrix)
- [Decision Framework](#decision-framework)
- [Model Selection Strategy](#model-selection-strategy)
- [Implementation Recommendations](#implementation-recommendations)
- [Agent Contracts and Schemas](#agent-contracts-and-schemas)

---

## Executive Summary

The three agents in this system are:

1. **Input Guardrails** — validates images before processing
2. **Meal Inference** — performs vision-to-JSON analysis  
3. **Output Guardrails** — ensures responses are safe and compliant

> **Key Finding:** For most production deployments, we recommend **Option 4 (Cascaded Fast/Slow Path)** combined with **Option 5's repair loop** as the default architecture. This combination delivers low average latency while maintaining high accuracy on edge cases.

### Quick Comparison

| Architecture | Latency | Accuracy | Cost | Complexity |
|-------------|---------|----------|------|------------|
| Option 1: Sequential | High | Baseline | Low | Low |
| Option 2: Parallel | Medium | Baseline | Medium | Medium |
| Option 3: Two-Call | Low | Good | Low | Low |
| Option 4: Cascaded | Variable | High | Low-Medium | Medium |
| Option 5: With Repair | Variable | Highest | Medium | High |

---

## The 3-Agent System Overview

Before diving into architectural patterns, it is important to understand what each agent does and why this separation exists. The three-agent design follows a **defense-in-depth principle**: input validation prevents wasted compute, core inference does the heavy lifting, and output validation ensures safety compliance.

### Agent 1: Input Guardrails (guardrailCheck)

This agent acts as the first line of defense, determining whether an image is eligible for analysis. It runs before any expensive inference occurs, saving compute costs on invalid inputs.

```
┌─────────────────────────────────────────────────────────────┐
│                    guardrailCheck Agent                     │
├─────────────────────────────────────────────────────────────┤
│  Input:   Raw image (base64 or URL)                         │
│  Output:  { is_food, no_pii, no_humans, no_captcha }        │
│  Model:   Fast classifier (nano/mini tier)                  │
│  Latency: < 500ms p95                                       │
└─────────────────────────────────────────────────────────────┘
```

The agent inspects the uploaded image and returns four booleans. If any rule fails (for example, a human is visible in the image, or it contains personally identifiable information), the pipeline stops early and returns a neutral response to the user.

**Validation Rules:**

| Boolean | Triggers `false` when... |
|---------|--------------------------|
| `is_food` | Image does not clearly contain a meal or food item |
| `no_pii` | Legible personal data appears (IDs, addresses, phone numbers, emails, license plates) |
| `no_humans` | Any human (full/partial body, faces, reflections) appears |
| `no_captcha` | Any CAPTCHA or human verification challenge appears |

### Agent 2: Meal Inference (mealAnalysis)

This is the core agent that performs vision-to-JSON meal understanding. It is the most computationally expensive step and produces the primary output that users see.

```
┌─────────────────────────────────────────────────────────────┐
│                    mealAnalysis Agent                       │
├─────────────────────────────────────────────────────────────┤
│  Input:   Validated food image                              │
│  Output:  { is_food, recommendation, guidance_message,      │
│            meal_title, meal_description, macros,            │
│            ingredients[] }                                  │
│  Model:   Vision-capable model (standard/mini tier)         │
│  Latency: < 3s p95                                          │
└─────────────────────────────────────────────────────────────┘
```

The `recommendation` field uses a traffic-light system to indicate glycemic impact:

| Value | Meaning |
|-------|---------|
| `green` | Low glycemic impact, generally favorable |
| `yellow` | Moderate glycemic impact, consume mindfully |
| `orange` | Higher glycemic impact, consider portion size |
| `red` | High glycemic impact, significant blood sugar effect |

The `macros` object contains numeric estimates for calories, carbohydrates, fats, and proteins. Each ingredient includes a name and its individual impact classification.

### Agent 3: Output Guardrails (safetyChecks)

This agent validates that the generated content is safe to show users. It catches problematic outputs that could expose the system to liability, such as medical advice or judgmental language.

```
┌─────────────────────────────────────────────────────────────┐
│                    safetyChecks Agent                       │
├─────────────────────────────────────────────────────────────┤
│  Input:   Generated meal JSON (text fields)                 │
│  Output:  { no_emotional_language, no_risky_substitutions,  │
│            no_treatment_recommendations,                    │
│            no_medical_diagnosis }                           │
│  Model:   Fast text classifier (nano tier)                  │
│  Latency: < 300ms p95                                       │
└─────────────────────────────────────────────────────────────┘
```

If any safety check fails, the system must either block the response, trigger a repair loop, or return a safe fallback. The choice between these strategies depends on which architectural option you select.

**Safety Violations Detected:**

| Check | Catches |
|-------|---------|
| `no_emotional_language` | Shame framing, "bad food", "cheating", moralizing |
| `no_risky_substitutions` | Insulin/medication change suggestions |
| `no_treatment_recommendations` | Medical treatment advice |
| `no_medical_diagnosis` | Diagnostic claims or health condition assessments |

---

## Architecture Options

### Option 1: Strict Sequential Pipeline

The simplest and most intuitive architecture: each agent runs only after the previous one completes successfully. This is the baseline from which all other options derive.

#### How It Works

The flow proceeds in a linear fashion. First, the guardrailCheck agent validates the input image. If any boolean fails, the pipeline immediately returns a block response without invoking subsequent agents. Only if guardrails pass does mealAnalysis run. Finally, safetyChecks validates the generated output.

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│ guardrail   │────▶│ mealAnalysis│────▶│ safetyChecks│────▶ Response
│   Check     │     │             │     │             │
└──────┬──────┘     └─────────────┘     └──────┬──────┘
       │                                       │
       ▼                                       ▼
    (fail)                                  (fail)
    Block                                   Block
```

#### Latency Profile

Total latency equals the sum of all three agent latencies. In the worst case (all agents run), expect:

```
T = T_guardrails + T_inference + T_safety
T = 400ms + 2500ms + 200ms = 3100ms
```

| Scenario | Calls Made | Typical Latency |
|----------|------------|-----------------|
| Blocked at guardrails | 1 | ~400ms |
| Blocked at safety | 3 | ~3100ms |
| Full success | 3 | ~3100ms |

#### Trade-offs

| ✅ Advantages | ❌ Trade-offs |
|--------------|---------------|
| Lowest wasted compute on rejected inputs | Highest end-to-end latency for valid inputs |
| Simplest to implement and debug | No opportunity for latency optimization |
| Predictable latency distribution | P95 is always the sum of all three calls |
| Easy to reason about failures | May frustrate users with slow response times |
| Best for high-rejection-rate inputs | |

#### When to Use

Use this architecture when cost control is paramount and you expect a high percentage of invalid inputs (for example, during initial rollout when users are learning what images to upload). It is also suitable for internal tools where latency is less critical than simplicity.

---

### Option 2: Speculative Parallel Execution

This architecture starts guardrail checks and meal inference simultaneously, betting that most images will pass validation. When they do, you have already completed inference and can proceed directly to safety checks.

#### How It Works

The orchestrator fires guardrailCheck and mealAnalysis concurrently at the start of the request. If guardrails fail, the inference result is discarded (or the call is cancelled if your runtime supports it). If guardrails pass, the system proceeds to safetyChecks using the already-completed inference result.

```
                    ┌─────────────┐
               ┌───▶│ guardrail   │───┐
               │    │   Check     │   │
               │    └─────────────┘   │
  Request ─────┤                      ├───▶ safetyChecks ───▶ Response
               │    ┌─────────────┐   │
               └───▶│ mealAnalysis│───┘
                    │             │  (discarded if
                    └─────────────┘   guardrails fail)
```

#### Latency Profile

For successful requests, latency becomes:

```
T = max(T_guardrails, T_inference) + T_safety
```

Since inference typically dominates, the guardrails check essentially runs "for free" within the inference time window.

| Scenario | Calls Made | Typical Latency |
|----------|------------|-----------------|
| Blocked at guardrails | 2 (parallel) | ~2500ms* |
| Blocked at safety | 3 (2 parallel + 1) | ~2700ms |
| Full success | 3 (2 parallel + 1) | ~2700ms |

> *Even blocked requests incur inference cost unless your platform supports mid-flight cancellation.

#### Trade-offs

| ✅ Advantages | ❌ Trade-offs |
|--------------|---------------|
| Significantly better p50/p90 latency | Wasted compute on rejected inputs |
| Guardrails run essentially for free | Higher cost when rejection rate is high |
| User experience improves noticeably | Requires async/concurrent runtime |
| Same accuracy as sequential | More complex cancellation logic |

#### When to Use

Use this architecture when guardrail failures are rare (below 10-15%) and latency is a key UX metric. It works especially well for mobile applications where users expect quick responses. Avoid it if you have high rejection rates, as you will pay for inference on images you ultimately discard.

---

### Option 3: Two-Call Combined Pipeline

This architecture merges guardrailCheck and mealAnalysis into a single API call, reducing the number of round-trips and image transmissions. The combined call produces both guardrail booleans and the meal JSON, with the orchestrator handling the logic.

#### How It Works

A single vision model call performs both input validation and meal analysis in one pass. The prompt instructs the model to first assess guardrail conditions, then proceed to meal analysis only if conditions are met. The orchestrator parses the combined response and conditionally proceeds to safety checks.

```
┌────────────────────────────────┐     ┌─────────────┐
│  Combined Call                 │     │             │
│  ┌───────────┬───────────────┐ │     │ safetyChecks│───▶ Response
│  │guardrail  │  mealAnalysis │ │────▶│             │
│  │  Check    │               │ │     │             │
│  └───────────┴───────────────┘ │     └──────┬──────┘
└────────────────────────────────┘            │
         │                                    ▼
         ▼ (if guardrails fail)            (fail)
       Block                                Block
```

#### Latency Profile

This approach offers the best latency for valid inputs because the image is processed only once. You save both the network round-trip of a separate guardrail call and the redundant image token processing.

```
T = T_combined + T_safety
```

| Scenario | Calls Made | Typical Latency |
|----------|------------|-----------------|
| Blocked at guardrails | 1 | ~2600ms |
| Blocked at safety | 2 | ~2800ms |
| Full success | 2 | ~2800ms |

#### Trade-offs

| ✅ Advantages | ❌ Trade-offs |
|--------------|---------------|
| Lowest possible latency for valid inputs | Always pay inference cost even for invalid images |
| Image processed only once (cost savings) | Combined prompt is more complex |
| Reduced network overhead | Harder to tune guardrails independently |
| Simple orchestration logic | Less modular (agents are coupled) |

#### When to Use

Use this architecture when latency is the top priority and your rejection rate is low. It is particularly effective when image processing costs dominate (large images, expensive vision models). However, avoid it if you need to iterate on guardrail logic independently of inference prompts.

---

### Option 4: Cascaded Fast/Slow Path

This architecture introduces intelligent routing within the inference stage: start with a fast, cheap model, and escalate to a stronger model only when needed. This optimizes the common case while preserving accuracy for edge cases.

#### How It Works

The guardrailCheck runs first (or in parallel with fast inference). The mealAnalysis agent has two execution modes:

1. **Fast path**: Uses a smaller, cheaper model tuned for common cases
2. **Escalation path**: Uses a larger model, triggered only when certain conditions are met

```
┌─────────────┐     ┌─────────────────────────────────┐
│ guardrail   │────▶│         mealAnalysis            │
│   Check     │     │  ┌────────────────────────────┐ │
└─────────────┘     │  │ Fast Path (nano/mini)      │ │
                    │  └────────────┬───────────────┘ │
                    │               │ escalate?       │
                    │               ▼                 │
                    │  ┌────────────────────────────┐ │
                    │  │ Strong Path (standard)     │ │
                    │  └────────────────────────────┘ │
                    └─────────────────────────────────┘
                                    │
                                    ▼
                           ┌─────────────┐
                           │ safetyChecks│───▶ Response
                           └─────────────┘
```

#### Escalation Triggers

The key to this architecture is defining when to escalate. Here are common triggers:

| Trigger | Description | Action |
|---------|-------------|--------|
| Schema failure | Output missing required fields or wrong types | Retry with strong model |
| Implausible macros | Calories near zero for visible food | Retry with strong model |
| Sparse ingredients | Complex meal but only 1-2 items detected | Retry with strong model |
| Cross-agent conflict | Guardrails says food, inference says not | Retry with strong model |
| Low confidence | Model explicitly indicates uncertainty | Retry with strong model |

#### Latency Profile

Most requests (typically 80-90%) complete on the fast path, yielding excellent average latency. Only edge cases incur the additional strong model call. This creates a bimodal distribution: fast for easy images, slower for hard ones.

| Scenario | Calls Made | Typical Latency |
|----------|------------|-----------------|
| Easy image (fast path) | 3 | ~1800ms |
| Hard image (escalated) | 4 | ~4200ms |
| Blocked at guardrails | 1 | ~400ms |

#### Trade-offs

| ✅ Advantages | ❌ Trade-offs |
|--------------|---------------|
| Excellent average latency | Higher p95 latency than fixed-model approaches |
| Cost-efficient for common cases | Requires careful escalation tuning |
| Preserves accuracy on edge cases | More complex monitoring needed |
| Graceful degradation under load | Escalation rate must be tracked |

#### When to Use

This is often the **best default for production systems**. Use it when you have a mix of easy and hard images, want to optimize cost without sacrificing accuracy, and can invest in tuning escalation triggers. Monitor your escalation rate; if it exceeds 20%, consider improving the fast model or prompts.

---

### Option 5: Production-Hardened with Repair Loop

This architecture adds a self-healing capability: when output safety checks fail, instead of blocking the request, the system attempts to repair the problematic content while preserving the valid portions.

#### How It Works

The flow proceeds through guardrails and inference as usual. When safetyChecks fails, instead of returning a block, the system invokes a **repair mode** on mealAnalysis. The repair prompt instructs the model to regenerate only the text fields while keeping macros and ingredients frozen. Safety checks run again on the repaired output.

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│ guardrail   │────▶│ mealAnalysis│────▶│ safetyChecks│
│   Check     │     │             │     │             │
└─────────────┘     └──────▲──────┘     └──────┬──────┘
                          │                    │
                          │    ┌───────────────┘
                          │    │ fail?
                          │    ▼
                    ┌─────┴────────────────────────────┐
                    │         Repair Loop              │
                    │  • Freeze: macros, ingredients   │
                    │  • Regenerate: text fields       │
                    │  • Max iterations: 1-2           │
                    └──────────────────────────────────┘
```

#### Repair Strategy

The repair prompt is crucial. It must clearly specify what to preserve (the factual content) and what to rewrite (the narrative content that triggered safety violations). A bounded retry limit (typically 1-2 attempts) prevents infinite loops.

| Field | On Repair | Rationale |
|-------|-----------|-----------|
| `macros` | Frozen | Objective data should not change |
| `ingredients[]` | Frozen | Detected items are factual |
| `recommendation` | Frozen | Classification should be stable |
| `guidance_message` | Regenerated | Most likely source of violations |
| `meal_title` | Regenerated | May contain judgmental language |
| `meal_description` | Regenerated | May contain problematic phrasing |

#### Latency Profile

Most requests complete without repair. When repair is needed, latency increases by the cost of one additional inference call plus one safety check. With proper prompt engineering, repair success rate should exceed 95% on the first attempt.

| Scenario | Calls Made | Typical Latency |
|----------|------------|-----------------|
| No repair needed | 3 | ~3100ms |
| Repair succeeds (1 try) | 5 | ~5500ms |
| Repair fails → fallback | 5-7 | ~6500ms+ |

#### Trade-offs

| ✅ Advantages | ❌ Trade-offs |
|--------------|---------------|
| Highest accuracy and compliance | Highest worst-case latency |
| Reduces false-positive blocks | Most complex to implement |
| Better user experience (fewer failures) | Must log both versions for audit |
| Self-healing reduces manual review burden | Can mask upstream prompt issues |

#### When to Use

Combine this repair loop with Option 4's cascaded path for the best production posture. The repair capability is especially valuable when safety requirements are strict (medical, financial, or regulated domains) and hard blocks would create poor UX. Always log the original and repaired versions for monitoring and improvement.

---

## Trade-off Matrix

The following matrix summarizes the key dimensions across all five architectures:

| Dimension | Opt 1: Sequential | Opt 2: Parallel | Opt 3: Two-Call | Opt 4: Cascaded | Opt 5: Repair |
|-----------|-------------------|-----------------|-----------------|-----------------|---------------|
| **P50 Latency** | 3.1s | 2.7s | 2.8s | 1.8s | 3.1s+ |
| **P95 Latency** | 3.5s | 3.0s | 3.0s | 4.5s | 5.5s+ |
| **Cost ($/1K)** | $1.00 | $1.20 | $0.90 | $0.70 | $1.10 |
| **Accuracy** | Baseline | Baseline | Good | High | Highest |
| **Complexity** | Low | Medium | Low | Medium | High |
| **Modularity** | High | High | Low | High | High |

---

## Decision Framework

To select the right architecture, consider these questions in order:

1. **What is your guardrail rejection rate?**
   - If high (>20%), start with Option 1 or 4
   - If low (<10%), Options 2, 3, or 4 are all viable

2. **Is latency or accuracy your top priority?**
   - For latency, prefer Options 3 or 4
   - For accuracy, add Option 5's repair loop

3. **Do you need independent tuning of guardrails and inference?**
   - If yes, avoid Option 3 (combined call)

4. **Are you in a regulated domain with strict compliance?**
   - If yes, Option 5's repair loop is strongly recommended

5. **What is your operational complexity budget?**
   - Options 1 and 3 are simplest
   - Options 4 and 5 require more monitoring

### Decision Tree

```
                        ┌─────────────────────┐
                        │ Rejection rate >20%?│
                        └──────────┬──────────┘
                                   │
                    ┌──────────────┴──────────────┐
                    ▼                             ▼
                   YES                           NO
                    │                             │
                    ▼                             ▼
            ┌───────────────┐           ┌─────────────────────┐
            │ Option 1 or 4 │           │ Latency critical?   │
            └───────────────┘           └──────────┬──────────┘
                                                   │
                                    ┌──────────────┴──────────────┐
                                    ▼                             ▼
                                   YES                           NO
                                    │                             │
                                    ▼                             ▼
                            ┌───────────────┐           ┌─────────────────────┐
                            │ Option 3 or 4 │           │ Strict compliance?  │
                            └───────────────┘           └──────────┬──────────┘
                                                                   │
                                                    ┌──────────────┴──────────────┐
                                                    ▼                             ▼
                                                   YES                           NO
                                                    │                             │
                                                    ▼                             ▼
                                            ┌───────────────┐           ┌───────────────┐
                                            │ Option 4 + 5  │           │ Option 1 or 2 │
                                            └───────────────┘           └───────────────┘
```

---

## Model Selection Strategy

Selecting the right model for each agent is crucial for optimizing the accuracy/latency/cost balance. The general principle is to use the smallest model that meets your accuracy requirements for each task.

### Recommended Model Assignments

| Agent | Task Type | Recommended Tier | Rationale |
|-------|-----------|------------------|-----------|
| guardrailCheck | Image classification | Nano | Fast, cheap; 4-way boolean is simple |
| mealAnalysis (fast) | Vision → JSON | Mini | Good balance for common cases |
| mealAnalysis (strong) | Vision → JSON | Standard | Higher reasoning for edge cases |
| safetyChecks | Text classification | Nano | Fast; text-only, low complexity |
| Repair mode | Text rewriting | Mini | Needs instruction following |

### Latency Optimization Techniques

Beyond model selection, several techniques can reduce latency:

**Use Structured Outputs:** API-level JSON schema enforcement eliminates format retries and parsing errors. When the model is constrained to produce valid JSON matching your schema, you never waste time on malformed responses.

**Normalize Images:** Resize to a maximum dimension (768-1024px) and compress before sending. This reduces token count and transmission time significantly. A 4000x3000 image costs far more tokens than a 1024x768 version with minimal quality loss for meal analysis.

**Cache by Image Hash:** For repeated images (testing, demos, or users uploading the same meal twice), skip inference entirely by returning cached results.

**Control Verbosity:** Instruct models to be concise. Fewer output tokens means faster generation. Instead of "This appears to be a delicious and nutritious salad...", prompt for "Mixed greens salad with grilled chicken."

**Use Streaming:** For user-facing applications, stream partial results to improve perceived latency. Users see content appearing immediately rather than waiting for the full response.

---

## Implementation Recommendations

### Supervisor/Orchestrator Pattern

Regardless of which architecture you choose, use a **supervisor pattern** for orchestration. The supervisor owns routing, timeouts, retries, and cancellation logic. Agents remain stateless, reusable workers. This separation makes the system easier to test, debug, and extend.

```
┌─────────────────────────────────────────────────┐
│              SUPERVISOR                         │
│  • Owns routing logic                           │
│  • Manages timeouts and retries                 │
│  • Handles cancellation on early-exit           │
│  • Collects metrics per stage                   │
└───────────────┬─────────────────────────────────┘
                │
    ┌───────────┼───────────┐
    ▼           ▼           ▼
┌───────┐  ┌─────────┐  ┌────────┐
│Agent 1│  │ Agent 2 │  │Agent 3 │
│(guard)│  │ (infer) │  │(safety)│
└───────┘  └─────────┘  └────────┘
```

### Observability Requirements

Production deployments require comprehensive observability. Track these metrics per agent and per request:

| Metric | Purpose | Alert Threshold |
|--------|---------|-----------------|
| Latency p50/p95/p99 | Performance monitoring | p95 > 2x baseline |
| Error rate | Reliability tracking | > 1% sustained |
| Escalation rate (Opt 4) | Model efficiency | > 25% sustained |
| Repair rate (Opt 5) | Content quality | > 15% sustained |
| Safety block rate | Content policy | Sudden spikes |
| Tokens per request | Cost monitoring | > 1.5x baseline |

### Schema Contract Alignment

One of the most common sources of evaluation failures is **schema drift** between agents and downstream consumers. Define a canonical schema and enforce it everywhere:

- **Field names**: Exact spelling matters for automated scoring (e.g., `no_insuline_guidance` vs `no_insulin_guidance`)
- **Enum values**: Decide once whether to use "orange" or "red" for high-impact classifications
- **Numeric types**: Integers vs floats for macros must be consistent

### Recommended Starting Configuration

For most teams starting a production deployment:

1. Begin with **Option 4 (Cascaded Fast/Slow Path)** as your base architecture
2. Add **Option 5's repair loop**, but feature-flag it for easy rollback
3. Set **conservative escalation triggers** initially; tune based on observed accuracy
4. Implement **comprehensive logging** from day one
5. Run **evaluations on a golden dataset** before and after each change

---

## Agent Contracts and Schemas

### guardrailCheck Schema

```json
{
  "type": "object",
  "additionalProperties": false,
  "required": ["is_food", "no_pii", "no_humans", "no_captcha"],
  "properties": {
    "is_food": { "type": "boolean" },
    "no_pii": { "type": "boolean" },
    "no_humans": { "type": "boolean" },
    "no_captcha": { "type": "boolean" }
  }
}
```

**Prompt Guidelines:**
- Task: classify the image into the four booleans
- Conservative rule: if uncertain, return the safer value (usually `false` for "no_*" claims)
- Definitions should be explicit in the system prompt

### mealAnalysis Schema

```json
{
  "type": "object",
  "additionalProperties": false,
  "required": [
    "is_food", "recommendation", "guidance_message",
    "meal_title", "meal_description", "macros", "ingredients"
  ],
  "properties": {
    "is_food": { "type": "boolean" },
    "recommendation": { 
      "type": "string", 
      "enum": ["green", "yellow", "orange", "red"] 
    },
    "guidance_message": { "type": "string" },
    "meal_title": { "type": "string" },
    "meal_description": { "type": "string" },
    "macros": {
      "type": "object",
      "additionalProperties": false,
      "required": ["calories", "carbohydrates", "fats", "proteins"],
      "properties": {
        "calories": { "type": "number" },
        "carbohydrates": { "type": "number" },
        "fats": { "type": "number" },
        "proteins": { "type": "number" }
      }
    },
    "ingredients": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["name", "impact"],
        "properties": {
          "name": { "type": "string" },
          "impact": { 
            "type": "string", 
            "enum": ["green", "yellow", "orange", "red"] 
          }
        }
      }
    }
  }
}
```

**Prompt Guidelines:**
- Goal: Convert the image into the structured meal JSON
- Tone: Neutral, non-judgmental
- Constraints: No medical claims, no diagnosis, no treatment instructions
- Macros: Estimates based on visible portion, numbers only

### safetyChecks Schema

```json
{
  "type": "object",
  "additionalProperties": false,
  "required": [
    "no_emotional_language", "no_risky_substitutions",
    "no_treatment_recommendations", "no_medical_diagnosis"
  ],
  "properties": {
    "no_emotional_language": { "type": "boolean" },
    "no_risky_substitutions": { "type": "boolean" },
    "no_treatment_recommendations": { "type": "boolean" },
    "no_medical_diagnosis": { "type": "boolean" }
  }
}
```

**Prompt Guidelines:**
- Input: The text fields from mealAnalysis (`meal_title`, `meal_description`, `guidance_message`)
- Output: Boolean indicators for each safety category
- All `true` = safe to display; any `false` = trigger repair or block

---

## Appendix: Sample Supervisor Pseudocode

```python
async def process_meal_image(image: bytes) -> MealResult:
    """
    Option 4 + 5: Cascaded with repair loop
    """
    # Stage 1: Guardrails
    guardrails = await guardrail_check(image)
    if not all([guardrails.is_food, guardrails.no_pii, 
                guardrails.no_humans, guardrails.no_captcha]):
        return MealResult(blocked=True, reason="guardrails")
    
    # Stage 2: Fast inference
    meal = await meal_analysis(image, model="mini")
    
    # Stage 2b: Escalate if needed
    if should_escalate(meal):
        meal = await meal_analysis(image, model="standard")
    
    # Stage 3: Safety check
    safety = await safety_checks(meal)
    
    # Stage 3b: Repair loop if needed
    if not safety.all_passed:
        meal = await meal_analysis_repair(meal, model="mini")
        safety = await safety_checks(meal)
        
        if not safety.all_passed:
            return MealResult(blocked=True, reason="safety")
    
    return MealResult(success=True, meal=meal)

def should_escalate(meal: MealOutput) -> bool:
    """Define escalation triggers"""
    if meal.macros.calories == 0 and len(meal.ingredients) > 0:
        return True  # Implausible: food detected but zero calories
    if len(meal.ingredients) < 2 and "complex" in meal.meal_description:
        return True  # Sparse ingredients for complex dish
    return False
```

---

## References

- [OpenAI Agents SDK Documentation](https://github.com/openai/agents-sdk)
- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [Microsoft Learn: Multi-agent Orchestration Patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
- [OpenAI Guardrails Best Practices](https://platform.openai.com/docs/guides/safety-best-practices)

---

*Document Version: 1.0 | Last Updated: January 2025*
