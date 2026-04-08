
**Date:** April 8, 2026 | **Project:** lia-liz (Azure AI Foundry) | **Model:** gpt-5.4-mini | **Run by:** Janet Burrowes

---

## Summary

15 server-side evaluations across 3 samples, all visible in the [Azure AI Foundry portal](https://ai.azure.com) under Evaluations.

| Suite | Agent | Test Cases | Evaluators | Tools |
|-------|-------|-----------|------------|-------|
| [Step06: RAG Eval](#step06-rag-eval) | Azure OpenAI + Mock Search | 4 | 3 | TextSearchProvider |
| [Step25: Persistent Agent](#step25-persistent-agent-eval) | Foundry ContosoEvalAgent | 5 | 11 | Function, MCP, Memory, FileSearch, CodeInterpreter, WebSearch |
| [Step26: Task Nav Efficiency](#step26-task-navigation-efficiency) | Foundry RAPI Agent | 4 | 1 | Function, MCP |

---

## Step06: RAG Eval

**Sample:** `02-agents/AgentWithRAG/AgentWithRAG_Step06_RAGEvaluation`

Uses a mock search RAG agent (TextSearchProvider with Contoso Outdoors knowledge base) and evaluates responses server-side.

### Test Cases

| Query | Context Source | Ground Truth |
|-------|---------------|-------------|
| What is your return policy? | Return Policy doc | 30-day returns, 5-day refund |
| How long does standard shipping take? | Shipping Guide doc | Free over $50, 3-5 business days |
| How should I care for my TrailRunner tent? | Tent Care doc | Lukewarm water, air dry, avoid UV |
| What is the weather forecast for tomorrow? | *(no match)* | *(none)* |

### Results

| Eval | Evaluator | Items | Report |
|------|-----------|-------|--------|
| Groundedness | `builtin.groundedness` | 4 | [View](https://ai.azure.com/nextgen/r/XY3DetZFT-SVeJkQqMhdAg,rg-JanetBurrowes-1248,,lia-liz-resource,lia-liz/build/evaluations/eval_5160023ac6cf4a259d7f3b8ef047123c/run/evalrun_ebc8156ecc8344aca56e0af4f50e1969) |
| Relevance | `builtin.relevance` | 4 | [View](https://ai.azure.com/nextgen/r/XY3DetZFT-SVeJkQqMhdAg,rg-JanetBurrowes-1248,,lia-liz-resource,lia-liz/build/evaluations/eval_a5f1be5a8abd43e69ce9935f58689e49/run/evalrun_11179b1fef6043329b0d1642bcfde18c) |
| Response Completeness | `builtin.response_completeness` | 3 | [View](https://ai.azure.com/nextgen/r/XY3DetZFT-SVeJkQqMhdAg,rg-JanetBurrowes-1248,,lia-liz-resource,lia-liz/build/evaluations/eval_dc49b07a18a644a8b08919641254dc34/run/evalrun_936b607edb544c18b7a7a6f6928e2916) |

---

## Step25: Persistent Agent Eval

**Sample:** `02-agents/AgentsWithFoundry/Agent_Step25_PersistentAgentEvaluation`

Persistent Foundry agent (`ContosoEvalAgent`) with 4 server-side tools visible in the portal (FileSearch, CodeInterpreter, WebSearch, MemorySearch) plus 6 runtime tools (function tools, MCP). Full OpenTelemetry tracing to Application Insights.

### Test Cases

| Query | Tools Expected | Ground Truth |
|-------|---------------|-------------|
| What are the details of the TrailRunner Tent? | LookupProduct | Full product specs |
| What is the return policy? | LookupPolicy | 30-day return policy |
| How do I create a resource group using Azure CLI? | MCP | *(none - live data)* |
| Tell me about the Alpine Backpack - weight and price. | LookupProduct | Backpack specs |
| What tent does Alice prefer and what is her order number? | MemorySearch | Alice prefers TrailRunner, ORD-12345 |

### Quality Results

| Eval | Evaluator | Items | Report |
|------|-----------|-------|--------|
| Groundedness | `builtin.groundedness` | 5 | [View](https://ai.azure.com/nextgen/r/XY3DetZFT-SVeJkQqMhdAg,rg-JanetBurrowes-1248,,lia-liz-resource,lia-liz/build/evaluations/eval_8584199c7188418a8bc6cc85326ce7a2/run/evalrun_f1af17f3cee2422f80b98e3d77d510d2) |
| Relevance | `builtin.relevance` | 5 | [View](https://ai.azure.com/nextgen/r/XY3DetZFT-SVeJkQqMhdAg,rg-JanetBurrowes-1248,,lia-liz-resource,lia-liz/build/evaluations/eval_bdbd1ecc3a1c4ca78871459f69bc426b/run/evalrun_8a802cea404444d193e1f0bd4d841c4a) |
| Response Completeness | `builtin.response_completeness` | 4 | [View](https://ai.azure.com/nextgen/r/XY3DetZFT-SVeJkQqMhdAg,rg-JanetBurrowes-1248,,lia-liz-resource,lia-liz/build/evaluations/eval_f086c57e4b914e88b3d6d994ec0644cf/run/evalrun_61b631ed2a8d458a9d3c64d27a48dbcc) |

### Agent Behavior Results

| Eval | Evaluator | Items | Report |
|------|-----------|-------|--------|
| Task Completion | `builtin.task_completion` | 5 | [View](https://ai.azure.com/nextgen/r/XY3DetZFT-SVeJkQqMhdAg,rg-JanetBurrowes-1248,,lia-liz-resource,lia-liz/build/evaluations/eval_bd45f38652124b9bb3e4aaafb9d70c77/run/evalrun_3787189a83a843259f8405d2e99a3435) |
| Task Adherence | `builtin.task_adherence` | 5 | [View](https://ai.azure.com/nextgen/r/XY3DetZFT-SVeJkQqMhdAg,rg-JanetBurrowes-1248,,lia-liz-resource,lia-liz/build/evaluations/eval_bde7ff39ffd843b2b7821f43af99854c/run/evalrun_3c47c009230642e7840dc65cf7a9a016) |
| Intent Resolution | `builtin.intent_resolution` | 5 | [View](https://ai.azure.com/nextgen/r/XY3DetZFT-SVeJkQqMhdAg,rg-JanetBurrowes-1248,,lia-liz-resource,lia-liz/build/evaluations/eval_4999988f38904701aa8073754407745e/run/evalrun_93ab462a2ee3476687e1b9ac23e7731a) |

### Tool Usage Results

| Eval | Evaluator | Items | Report |
|------|-----------|-------|--------|
| Tool Call Accuracy | `builtin.tool_call_accuracy` | 5 | [View](https://ai.azure.com/nextgen/r/XY3DetZFT-SVeJkQqMhdAg,rg-JanetBurrowes-1248,,lia-liz-resource,lia-liz/build/evaluations/eval_7984b7ffed0d49a28021599f2114d508/run/evalrun_d82bf48aaf07463fb7af97b9b40d5dac) |
| Tool Selection | `builtin.tool_selection` | 5 | [View](https://ai.azure.com/nextgen/r/XY3DetZFT-SVeJkQqMhdAg,rg-JanetBurrowes-1248,,lia-liz-resource,lia-liz/build/evaluations/eval_759f8c5bbaec45cb81c0b102cbb8c691/run/evalrun_be0ce3a039384672b37a8f55347fcc87) |
| Tool Input Accuracy | `builtin.tool_input_accuracy` | 5 | [View](https://ai.azure.com/nextgen/r/XY3DetZFT-SVeJkQqMhdAg,rg-JanetBurrowes-1248,,lia-liz-resource,lia-liz/build/evaluations/eval_b4abf1cb18e4452caf128dc441a27cb6/run/evalrun_dfc428f9dfa84dcfad8f26eecd8c5a63) |
| Tool Output Utilization | `builtin.tool_output_utilization` | 5 | [View](https://ai.azure.com/nextgen/r/XY3DetZFT-SVeJkQqMhdAg,rg-JanetBurrowes-1248,,lia-liz-resource,lia-liz/build/evaluations/eval_458d00d9769143b0984528bea296e5f6/run/evalrun_d88af2e850484ef2984649edad4682a9) |
| Tool Call Success | `builtin.tool_call_success` | 5 | [View](https://ai.azure.com/nextgen/r/XY3DetZFT-SVeJkQqMhdAg,rg-JanetBurrowes-1248,,lia-liz-resource,lia-liz/build/evaluations/eval_b1d6dbc9e24c40b1a6dc7742aa433b06/run/evalrun_7f13430e182448d3b1472450f98e3f0f) |

---

## Step26: Task Navigation Efficiency

**Sample:** `02-agents/AgentsWithFoundry/Agent_Step26_TaskNavEfficiency`

Deterministic evaluator (no LLM judge) — compares actual tool call sequences against expected ground truth using `exact_match` mode.

### Results: 75% (3/4 passed)

| Query | Expected | Actual | Result |
|-------|----------|--------|--------|
| What is the return policy? | `[LookupPolicy]` | `[LookupPolicy]` | **Pass** |
| What are the details of the TrailRunner Tent? | `[LookupProduct]` | `[LookupProduct]` | **Pass** |
| How do I create a resource group using Azure CLI? | `[microsoft_docs_search]` | `[microsoft_docs_search, microsoft_code_sample_search]` | **Fail** |
| What is the price of the Alpine Backpack and how long does shipping take? | `[LookupProduct, LookupPolicy]` | `[LookupProduct, LookupPolicy]` | **Pass** |

> Test case 3 failed because the agent called an extra MCP tool beyond what was expected. With `in_order_match` mode this would pass.

| Report | [View in Foundry](https://ai.azure.com/nextgen/r/XY3DetZFT-SVeJkQqMhdAg,rg-JanetBurrowes-1248,,lia-liz-resource,lia-liz/build/evaluations/eval_670e4422469648cc9d0667a33a107c37/run/evalrun_272c528b08fc408d8af51a5ce79f4a1d) |
|---|---|

---

## All 15 Evaluators

| # | Evaluator | Type | Category | Used In |
|---|-----------|------|----------|---------|
| 1 | `builtin.groundedness` | LLM judge | Quality | Step06, Step25 |
| 2 | `builtin.relevance` | LLM judge | Quality | Step06, Step25 |
| 3 | `builtin.response_completeness` | LLM judge | Quality | Step06, Step25 |
| 4 | `builtin.task_completion` | LLM judge | Agent Behavior | Step25 |
| 5 | `builtin.task_adherence` | LLM judge | Agent Behavior | Step25 |
| 6 | `builtin.intent_resolution` | LLM judge | Agent Behavior | Step25 |
| 7 | `builtin.tool_call_accuracy` | LLM judge | Tool Usage | Step25 |
| 8 | `builtin.tool_selection` | LLM judge | Tool Usage | Step25 |
| 9 | `builtin.tool_input_accuracy` | LLM judge | Tool Usage | Step25 |
| 10 | `builtin.tool_output_utilization` | LLM judge | Tool Usage | Step25 |
| 11 | `builtin.tool_call_success` | LLM judge | Tool Usage | Step25 |
| 12 | `builtin.task_navigation_efficiency` | Deterministic | Navigation | Step26 |

---

## Setup

### Prerequisites

- .NET SDK 10.0.200+ (`~/.dotnet`)
- Azure CLI authenticated (`az login`)
- Foundry project with gpt-5.4-mini + text-embedding-3-large deployments

### Run All Evals

```powershell
# Load environment
. ./02-agents/AgentsWithFoundry/Agent_Step25_PersistentAgentEvaluation/set-env.ps1

# Step06: RAG Eval (3 evals)
dotnet run --project 02-agents/AgentWithRAG/AgentWithRAG_Step06_RAGEvaluation

# Step25: Persistent Agent (11 evals + tracing)
dotnet run --project 02-agents/AgentsWithFoundry/Agent_Step25_PersistentAgentEvaluation

# Step26: Task Nav Efficiency (1 eval)
dotnet run --project 02-agents/AgentsWithFoundry/Agent_Step26_TaskNavEfficiency
```

### Key Technical Notes

- **Evals API:** `{AZURE_AI_PROJECT_ENDPOINT}/openai/evals?api-version=2025-10-15-preview`
- **Auth:** `DefaultAzureCredential` with scope `https://ai.azure.com/.default`
- **Task Nav Efficiency:** Internal parameter names are `actions` and `expected_actions` (not `response`/`ground_truth`)
- **Telemetry:** Step25 exports to Application Insights + OTLP with `EnableSensitiveData=true` at chat client and agent levels
