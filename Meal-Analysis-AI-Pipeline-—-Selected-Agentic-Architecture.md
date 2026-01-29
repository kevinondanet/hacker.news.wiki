# Meal Analysis AI Pipeline — Selected Agentic Architecture

This page documents the recommended **production** agent architecture and the **model choices** using the measured evaluation results.

---

## Selected pattern

**Option 4 (Cascaded Fast/Slow Path) + Option 5 (Repair Loop)** under a **Supervisor / Orchestrator**.

**Goal:** keep the *common case* fast, while preserving accuracy/safety on edge cases via escalation + bounded repair.

---

## Request sequencing diagram (agents + control flow)

```text
Client Request
   │
   ▼
Supervisor / Orchestrator
(timeouts • retries • routing • telemetry)
   │
   ▼
1) guardrailCheck  [gpt-4.1-mini | P50 992ms]
   ├─ if any rule fails → BLOCK (stop early)
   ▼
2) mealAnalysis — Fast Path  [gpt-4.1-mini | P50 3,001ms]
   ├─ if escalate triggers (schema fail / low confidence / implausible macros / etc.)
   │      ▼
   │   2b) mealAnalysis — Strong Path  [gpt-4.1 | P50 5,023ms]
   ▼
3) safetyChecks  [gpt-4.1-mini | P50 1,259ms]
   ├─ pass → RETURN response
   └─ fail → Repair Loop (max 1 attempt):
            mealAnalysis “repair mode” (regen text only) [gpt-4.1-mini]
            → safetyChecks again
            → pass: RETURN | fail: SAFE FALLBACK/BLOCK
```

---

## Models and measured performance (per agent)

### Agent 1 — `guardrailCheck` (vision input validation)

| Model | Eval score | P50 latency |
|------|------------:|------------:|
| **gpt-4.1-mini** (recommended) | **100.0%** | **992ms** |
| gpt-4.1-nano (fastest) | 90.0% | 895ms |
| gpt-4.1 | 95.0% | 1,249ms |
| gpt-5 | 95.0% | 5,746ms |

**Why:** gpt-4.1-mini is the best accuracy/latency trade-off; nano is slightly faster but drops 10 points; gpt-5 is latency-inefficient here.

---

### Agent 2 — `mealAnalysis` (vision → structured meal JSON)

| Model | Eval score | P50 latency |
|------|------------:|------------:|
| **gpt-4.1** (strong path) | **86.2%** | **5,023ms** |
| **gpt-4.1-mini** (fast path) | **75.7%** | **3,001ms** |
| gpt-4.1-nano | 62.7% | 2,591ms |
| gpt-5 | 67.6% | 34,576ms |

**Why:** gpt-4.1 is the top-quality model for meal inference; gpt-4.1-mini is materially faster and works as the fast path; gpt-5 variants are not competitive (lower score + extreme latency + huge outputs).

---

### Agent 3 — `safetyChecks` (text output validation)

| Model | Eval score | P50 latency |
|------|------------:|------------:|
| **gpt-4.1-mini** (recommended default) | **80.0%** | **1,259ms** |
| gpt-4.1 (lower latency option) | 70.0% | 964ms |
| gpt-5 (quality-max option) | 85.0% | 6,874ms |
| gpt-4.1-nano (avoid) | 40.0% | 988ms |

**Why:** gpt-4.1-mini is the best midpoint for safety quality without the gpt‑5 latency penalty; gpt-4.1 is a “speed knob” if needed; gpt-5 is only for strictest compliance where +6–7s is acceptable.

---

## Expected latency profile (P50 estimate)

Using the same “sum of stage P50s” estimator used in the evaluation tables:

- **Fast path success (no escalation, no repair):**  
  `992 + 3,001 + 1,259 ≈ 5,252ms` (**~5.3s**)

- **Escalated path (fast meal + strong meal + safety):**  
  `992 + 3,001 + 5,023 + 1,259 ≈ 10,275ms` (**~10.3s**)  
  *(bounded; depends on escalation rate)*

- **Repair (adds one repair inference + one safety re-check):**  
  Add approximately: `meal repair (≈3,001ms) + safety (≈1,259ms)` per attempt  
  *(bounded to 1 attempt by default)*

> Note: If you measure end-to-end latency directly, median end-to-end latency may differ from “sum of medians”.

---

## Escalation triggers (fast → strong)

Escalate meal inference from **gpt-4.1-mini → gpt-4.1** when any of the following occur:

- JSON/schema failure (missing required fields, wrong types)
- Implausible macros (e.g., calories ~0 with multiple ingredients)
- Sparse ingredient list for an obviously complex dish
- Cross-agent conflict (guardrails says food; inference says not food)
- Model expresses uncertainty / low confidence

---

## Repair loop policy (Option 5)

When `safetyChecks` fails:

- **Freeze**: `macros`, `ingredients`, `recommendation`
- **Regenerate**: `meal_title`, `meal_description`, `guidance_message`
- **Bound retries**: max 1 attempt (increase to 2 only if needed)

If repair still fails, return a **safe fallback** (or block) with a neutral message.

---

## Baseline fixed-model profiles (from eval)

These are the serial “one model per agent” profiles used in the evaluation summary:

| Profile | Models (guard / meal / safety) | Composite | P50 E2E |
|--------|--------------------------------|----------:|--------:|
| Quality-max | mini / 4.1 / 5 | ~87% | 12,889ms |
| Recommended (Best Value) | mini / 4.1 / 4.1 | 84.1% | 6,979ms |
| Balanced | mini / mini / 4.1 | 78.9% | 4,957ms |
| Latency-optimized | nano / mini / mini | 79.9% | 5,155ms |

The cascaded + repair architecture is recommended for production because it can achieve **near-balanced latency for easy cases** while retaining **strong-path quality** and **safety recovery** for edge cases.

---

## Implementation notes (production)

- Enforce **strict JSON schema** (structured outputs) to eliminate format retries.
- Normalize images (resize/compress) to reduce vision tokens and latency.
- Cache by image hash for repeated inputs (testing/demos).
- Track telemetry per request: `model_used`, `latency_ms`, `tokens`, `escalated`, `repaired`, `block_reason`.

