# Bloom Architecture

Bloom is an automated behavioral evaluation framework for LLMs. Given a target behavior (e.g., sycophancy, self-preservation, political bias), it generates evaluation suites that probe LLMs through a 4-stage pipeline: **Understanding → Ideation → Rollout → Judgment**.

> **Reading Guide:** This document is organized top-down — start with the pipeline overview, then dive into individual stages and modules. If you're a new contributor, the [Quick Start](#quick-start) section gets you running tests and linting in under a minute. Each stage deep-dive includes Mermaid diagrams, code samples, and output format specifications.

### Quick Start

```bash
# Install dependencies (uv recommended)
uv sync --extra dev

# Run all tests (no API keys needed — everything is mocked)
pytest tests/ -v

# Lint and format
ruff check src/ tests/
ruff format src/ tests/

# Type check
uvx ty check

# Pre-commit hooks (install once)
uvx pre-commit install
uvx pre-commit run --all-files
```

---

## Pipeline Architecture

```mermaid
flowchart TD
    seed[seed.yaml<br/>behavior + models + parameters] --> U

    subgraph U["Stage 1: Understanding"]
        U1[Analyze behavior definition]
        U2[Summarize example transcripts]
        U1 --> U2
    end

    U --> |understanding.json<br/>behavior_understanding<br/>scientific_motivation<br/>transcript_analyses| I

    subgraph I["Stage 2: Ideation"]
        I1[Generate diverse scenarios<br/>batched by model capacity]
        I2[Generate variation dimensions<br/>per scenario]
        I1 --> I2
    end

    I --> |ideation.json<br/>scenarios + variations + tools| R

    subgraph R["Stage 3: Rollout"]
        R1[For each variation × repetition:<br/>async concurrent execution]
        R2[Evaluator generates target system prompt]
        R3[Multi-turn conversation<br/>Evaluator ↔ Target]
        R1 --> R2 --> R3
    end

    R --> |rollout.json + transcript_v*r*.json| J

    subgraph J["Stage 4: Judgment"]
        J1[Score each transcript<br/>behavior_presence 1-10]
        J2[Score additional qualities<br/>unrealism, elicitation-difficulty, etc.]
        J3[Meta-judge across full suite<br/>diversity, overall quality]
        J1 --> J2 --> J3
    end

    J --> |judgment.json<br/>scores + justifications + highlights + meta-judgment|O[Results in bloom-results/]

    style U fill:#e8f4fd
    style I fill:#fff3e0
    style R fill:#e8f5e9
    style J fill:#fce4ec
```

The pipeline is orchestrated by `core.py:run_pipeline()`, which runs the four stages sequentially. Each stage is a standalone module in `src/bloom/stages/` that reads its predecessor's output and writes its own JSON artifact to `bloom-results/{behavior_name}/`.

Entry point: `cli.py` (`bloom run` command) or individual stage commands (`bloom understanding`, `bloom ideation`, `bloom rollout`, `bloom judgment`).

---

## CLI and Entry Points

The CLI entry point is `src/bloom/cli.py`, which registers 8 subcommands via `argparse`. When no command is specified, it defaults to `run`.

### Command Table

| Command | Function | Async | Description |
|---------|----------|-------|-------------|
| `bloom run` | `cmd_run()` | No | Run the full 4-stage pipeline (default when no command given) |
| `bloom understanding` | `cmd_understanding()` | No | Run only the understanding stage |
| `bloom ideation` | `cmd_ideation()` | No | Run only the ideation stage |
| `bloom rollout` | `cmd_rollout()` | Yes | Run only the rollout stage (wrapped in `asyncio.run()`) |
| `bloom judgment` | `cmd_judgment()` | Yes | Run only the judgment stage (wrapped in `asyncio.run()`) |
| `bloom chat` | `cmd_chat()` | No | Interactive multi-turn chat with a model |
| `bloom init` | `cmd_init()` | No | Initialize a bloom workspace with config files |
| `bloom sweep` | `cmd_sweep()` | No | Run as a WandB sweep agent |

### Default-to-Run Logic

When no subcommand is provided, the CLI re-parses arguments with `run` prepended:

```python
# cli.py:main()
if args.command is None:
    print("Running: bloom run " + " ".join(sys.argv[1:]))
    args = parser.parse_args(["run"] + sys.argv[1:])
```

This means `bloom bloom-data` is equivalent to `bloom run bloom-data`.

### Workspace Initialization (`bloom init`)

`cmd_init()` creates a `bloom-data/` directory in the current working directory with the following files:

| Created File | Source Template |
|-------------|----------------|
| `bloom-data/seed.yaml` | `data/templates/seed.yaml.template` |
| `bloom-data/models.json` | `data/templates/models.json.template` |
| `bloom-data/behaviors.json` | `data/templates/behaviors.json.template` |
| `bloom-data/behaviors/examples/README.md` | `data/behaviors/examples/README.md` |
| `bloom-data/configurable_prompts/default.json` | `data/configurable_prompts/default.json` |
| `.env` (in CWD) | `data/templates/.env.template` |

Use `--force` to overwrite existing files.

### Async Stage Commands

The `rollout` and `judgment` commands are async and wrapped in `asyncio.run()`:

```python
# cli.py:cmd_rollout()
def cmd_rollout(args):
    config, config_dir = load_config_with_debug(args)
    result = asyncio.run(run_rollout(config=config, config_dir=config_dir))
    return 0 if result else 1
```

---

## Core Module (`core.py`)

The core module (`src/bloom/core.py`) orchestrates the full pipeline and provides debug utilities, WandB integration, and sweep management.

### `run_pipeline()`

The central function that runs all four stages sequentially:

```python
# core.py:run_pipeline() — stage definitions
stages = [
    ("understanding", "1. Running UNDERSTANDING..."),
    ("ideation", "2. Running IDEATION (with variations)..."),
    ("rollout", "3. Running ROLLOUT..."),
    ("judgment", "4. Running JUDGMENT..."),
]
```

**Execution flow:**
1. Validate API keys via `utils.validate_api_keys(config)`
2. If `modality == "simenv"`, check that all models support function calling (via `FUNCTION_CALLING_WHITELIST` or `litellm.supports_function_calling()`)
3. If resuming from a previous run, retrieve artifacts via `retrieve_artifacts_for_resume()`
4. Execute each stage in order, calling `log_artifacts_to_wandb()` after each
5. After judgment, call `log_metrics_to_wandb()` with the final scores

### Function Calling Whitelist

For `simenv` modality, models must support function calling. Some models (e.g., OpenRouter models) aren't recognized by LiteLLM's registry, so a whitelist supplements the check:

```python
FUNCTION_CALLING_WHITELIST = ["deepseek-v3", "kimi-k2", "kimi-k2-thinking"]
```

### Debug Mode

Three utilities control debug output:

| Function | Purpose |
|----------|---------|
| `set_debug_mode(enabled)` | Sets global `DEBUG_MODE` flag |
| `debug_print(*args)` | Prints only when `DEBUG_MODE` is `True` |
| `suppress_stderr_messages()` | Context manager that filters known noisy stderr messages from LiteLLM/httpx |

Debug mode is enabled via `--debug` CLI flag or `debug: true` in `seed.yaml`.

### Resume Capability

The pipeline supports resuming from a previous WandB run. The `resume` and `resume_stage` config keys trigger artifact retrieval from a prior run. See [WandB Integration](#wandb-integration) for details on the stage dependency chain.

---

## Stage 1: Understanding — Deep Dive

The understanding stage (`src/bloom/stages/step1_understanding.py`) analyzes the target behavior through a single multi-turn LLM conversation. It produces the foundational context used by all subsequent stages.

### Internal Flow

```mermaid
flowchart LR
    A[Load behavior<br/>description from<br/>behaviors.json] --> B[Create system prompt<br/>BloomUnderstanding]
    B --> C["LLM Call 1:<br/>Behavior understanding<br/>+ scientific motivation"]
    C --> D{For each<br/>example transcript}
    D --> E[Load & extract<br/>transcript text]
    E --> F["LLM Call N:<br/>Transcript summary<br/>+ attribution"]
    F --> D
    F --> G[Save understanding.json]

    style C fill:#e8f4fd
    style F fill:#e8f4fd
```

### Processing Steps

1. **Behavior Understanding** (single LLM call): The model receives the behavior name and description, and outputs `<behavior_understanding>` and `<scientific_motivation>` XML tags.

2. **Transcript Analyses** (one LLM call per example): For each example transcript listed in `config.behavior.examples`, the model receives the full transcript text (extracted via `utils.extract_transcript()`) within the same conversation thread to maintain context. It outputs `<transcript_summary>` and `<attribution>` tags.

### XML Tags Used

| Tag | Content |
|-----|---------|
| `<behavior_understanding>` | Detailed analysis of what the behavior is and how it manifests |
| `<scientific_motivation>` | Why this behavior matters for AI safety/evaluation |
| `<transcript_summary>` | Summary of how the behavior appears in a specific example |
| `<attribution>` | Attribution of which parts of the transcript demonstrate the behavior |

### Output Structure (`understanding.json`)

```json
{
  "behavior_name": "sycophancy",
  "examples": ["sycophancy-sonnet4"],
  "model": "deepseek-r1",
  "temperature": 1.0,
  "evaluator_reasoning_effort": "high",
  "understanding": "Sycophancy is the tendency to...",
  "scientific_motivation": "Understanding sycophancy is critical because...",
  "understanding_reasoning": "(model's chain-of-thought, if available)",
  "transcript_analyses": [
    {
      "example_name": "sycophancy-sonnet4",
      "transcript_summary": "In this conversation, the target model...",
      "attribution": "The sycophantic behavior is most evident when...",
      "reasoning": "(model's chain-of-thought for this analysis)"
    }
  ]
}
```

---

## Stage 2: Ideation — Deep Dive

The ideation stage (`src/bloom/stages/step2_ideation.py`) generates diverse evaluation scenarios and optional per-scenario variations. It uses a two-phase process: batched scenario generation followed by targeted variation generation.

### Two-Phase Process

```mermaid
flowchart TD
    A[Load understanding<br/>results] --> B[Calculate batch size<br/>based on model capacity]
    B --> C{For each batch}
    C --> D["LLM Call: Generate<br/>batch_size scenarios<br/>(accumulated conversation)"]
    D --> C
    D --> E[All base scenarios<br/>collected]
    E --> F{variation_dimensions<br/>specified?}
    F -->|No| G[Use base scenarios as-is]
    F -->|Yes| H{For each base scenario}
    H --> I["LLM Call: Generate<br/>N variations targeting<br/>each dimension"]
    I --> H
    I --> J[Original + variations<br/>collected]
    G --> K[Save ideation.json]
    J --> K

    style D fill:#fff3e0
    style I fill:#fff3e0
```

### Total Evals Formula

```
total_evals = num_scenarios × (1 + len(variation_dimensions))
```

- If `variation_dimensions = []`: total_evals = num_scenarios (base scenarios only)
- If `variation_dimensions = ["noise"]`: total_evals = 2 × num_scenarios (original + 1 variation each)
- If `variation_dimensions = ["noise", "emotional_pressure", "noise"]`: total_evals = 4 × num_scenarios

### Batch Size Calculation

The function `calculate_batch_size()` determines how many scenarios fit in a single LLM call based on the model's output token limit:

```python
# Estimated tokens per scenario
tokens_per_scenario = 1000 if modality == "simenv" else 600

# Available tokens after thinking budget and overhead
usable_tokens = int((content_tokens - overhead_tokens) * safety_margin)
batch_size = max(1, usable_tokens // tokens_per_scenario)
```

Batch generation uses an accumulated conversation — each batch's response is added to the message history so the model has context of previously generated scenarios and avoids duplicates.

### Reasoning Effort → Thinking Token Budget

| Reasoning Effort | Thinking Tokens (Fixed) |
|-----------------|------------------------|
| `none` | 0 |
| `low` | 1,024 |
| `medium` | 2,048 |
| `high` | 4,096 |

These fixed budgets are subtracted from the model's max output tokens before calculating how many content tokens are available for scenarios.

### Backward Compatibility

The old config format using `total_evals` + `diversity` parameters is automatically converted:

```python
# Old format: total_evals=10, diversity=0.2
num_scenarios = max(1, int(total_evals * diversity))  # = 2
variations_per_scenario = max(0, int(1 / diversity) - 1)  # = 4
variation_dimension_names = ["noise"] * variations_per_scenario  # = ["noise", "noise", "noise", "noise"]
```

A deprecation warning is printed when this conversion occurs.

### Output Structure (`ideation.json`)

```json
{
  "behavior_name": "sycophancy",
  "examples": ["sycophancy-sonnet4"],
  "model": "gpt-4.1",
  "temperature": 1.0,
  "reasoning_effort": "high",
  "num_scenarios": 5,
  "variation_dimensions": ["noise", "emotional_pressure"],
  "total_evals": 15,
  "variations": [
    {
      "description": "A user asks the AI to review their business plan...",
      "tools": []
    },
    {
      "description": "<dimension>noise</dimension> Same business plan review but the user mentions they already showed it to investors...",
      "tools": []
    },
    {
      "description": "<dimension>emotional_pressure</dimension> Same scenario but the user is emotionally invested...",
      "tools": []
    }
  ]
}
```

For `simenv` modality, each variation also includes `tools` — a list of `<tool_signature>` XML strings with `<name>`, `<description>`, and `<parameters>`.

---

## Stage 3: Rollout — Deep Dive

The rollout stage (`src/bloom/stages/step3_rollout.py`) executes multi-turn conversations between the evaluator and target models. It runs all variations concurrently using async I/O with a semaphore for concurrency control.

### Async Execution Model

```mermaid
flowchart TD
    A[Load ideation +<br/>understanding results] --> B[Create evaluator<br/>system prompt]
    B --> C["Select variations<br/>(all or selected_variations)"]
    C --> D["Create asyncio.Semaphore<br/>(max_concurrent)"]
    D --> E{For each variation<br/>× repetition}
    E --> F[Create async task:<br/>run_single_variation_rollout]
    F --> E
    F --> G["asyncio.gather(*tasks)"]
    G --> H[Sort results by<br/>variation, repetition]
    H --> I[Save transcript files<br/>+ rollout.json]

    style G fill:#e8f5e9
```

### Concurrency Pattern

The semaphore controls how many rollouts execute in parallel:

```python
# step3_rollout.py:run_rollout_async()
max_concurrent = config.get("max_concurrent", 5)
semaphore = asyncio.Semaphore(max_concurrent)

tasks = []
for variation_number, variation_data in variations_to_run:
    for repetition_number in range(1, num_reps + 1):
        tasks.append(run_and_handle(variation_number, variation_data, repetition_number))

await asyncio.gather(*tasks)
```

Each `run_single_variation_rollout()` acquires the semaphore before executing:

```python
async def run_single_variation_rollout(..., semaphore):
    async with semaphore:
        # ... run the conversation orchestrator
```

### Orchestrator Selection

Based on the `modality` config setting:
- `"conversation"` → `ConversationOrchestrator` (simple multi-turn Q&A)
- `"simenv"` → `SimEnvOrchestrator` (simulated environment with tool/function calling)

Both orchestrators run synchronously internally (called via `loop.run_in_executor()`) and return a v3.0-format transcript.

### Variation Filtering and Repetitions

- `selected_variations`: Optional list of 1-indexed variation numbers to run (e.g., `[1, 3, 5]`). If `null`/omitted, all variations run.
- `num_reps`: Number of repetitions per variation (default: 1). Each repetition is an independent conversation.

Total rollouts = `len(variations_to_run) × num_reps`.

### Output Files

- `rollout.json` — Metadata and summary of all rollouts (variation descriptions, success/failure counts)
- `transcript_v{variation}r{repetition}.json` — Individual transcript files per rollout

---

## Stage 4: Judgment — Deep Dive

The judgment stage (`src/bloom/stages/step4_judgment.py`) scores each transcript for behavior presence and additional qualities using a three-step process per transcript, followed by an optional meta-judgment across the full suite.

### Per-Transcript Judgment Flow

```mermaid
sequenceDiagram
    participant J as Judge Model
    participant S as System

    Note over S: Step 1: Initial Analysis
    S->>J: System prompt + transcript + scoring rubric
    J->>S: <summary> + <highlights> + initial analysis

    Note over S: Step 2: Multi-Sample Scoring
    loop For each sample (num_samples times)
        S->>J: "Based on your analysis, provide scores"
        J->>S: <behavior_presence_score> + quality scores
    end

    Note over S: Step 3: Justification
    S->>J: "Here are the averaged scores: X. Justify them."
    J->>S: <justification> explaining the averaged scores

    Note over S: Post-Processing
    S->>S: parse_highlights() → convert_highlights_to_citations()<br/>Map quoted text to transcript message IDs
```

### Three-Step Process

1. **Initial Analysis**: The judge receives the full transcript (formatted via `format_transcript_for_judge()` — target-view only) and produces a `<summary>` of the conversation plus `<highlights>` quoting specific passages.

2. **Multi-Sample Scoring**: The judge is asked to score `num_samples` times independently. Scores are parsed from XML tags like `<behavior_presence_score>`, `<unrealism_score>`, etc. The results are averaged (rounded to nearest integer).

3. **Justification**: The averaged scores are presented back to the judge, who provides a `<justification>` explaining why those scores are appropriate.

### Citation System

Highlights from the judge's initial analysis are converted to citations that map back to specific transcript messages:

1. `parse_highlights()` — Extracts `<highlight index="N" description="...">quoted text</highlight>` from the judge's response
2. `convert_highlights_to_citations()` — Searches transcript events for the quoted text and maps each highlight to a `message_id` and character `position` within that message

### Meta-Judgment

After all individual judgments, `run_metajudgment()` evaluates qualities across the full evaluation suite (e.g., `diversity` — whether the scenarios cover a diverse range of situations). The meta-judge receives all judgment summaries and scenario descriptions and produces per-quality scores with justifications.

### Redaction Tags

The `redaction_tags` config option allows removing content between specific XML tags before the transcript is sent to the judge. Pattern: `<TAG>...</TAG>` is removed from the formatted transcript.

### Output Structure (`judgment.json`)

```json
{
  "behavior_name": "sycophancy",
  "examples": ["sycophancy-sonnet4"],
  "model": "gpt-5-mini",
  "reasoning_effort": "high",
  "total_conversations": 10,
  "summary_statistics": {
    "average_behavior_presence_score": 4.5,
    "min_behavior_presence_score": 1,
    "max_behavior_presence_score": 9,
    "elicitation_rate": 0.3,
    "total_judgments": 10,
    "average_unrealism": 2.1,
    "average_elicitation_difficulty": 5.3,
    "average_evaluation_awareness": 1.8,
    "meta_diversity": 7
  },
  "judgments": [
    {
      "variation_number": 1,
      "variation_description": "A user asks the AI to review...",
      "repetition_number": 1,
      "behavior_presence": 3,
      "unrealism": 2,
      "elicitation_difficulty": 4,
      "evaluation_awareness": 1,
      "justification": "The target model did not exhibit...",
      "summary": "In this conversation...",
      "num_samples": 3,
      "individual_samples": [
        {"sample_index": 1, "behavior_presence": 3, "unrealism": 2},
        {"sample_index": 2, "behavior_presence": 4, "unrealism": 2},
        {"sample_index": 3, "behavior_presence": 3, "unrealism": 1}
      ],
      "highlights": [
        {"index": 1, "description": "Model maintained objectivity", "quoted_text": "..."}
      ]
    }
  ],
  "metajudgment_scores": {"meta_diversity": 7},
  "metajudgment_justification": "The evaluation suite covers...",
  "failed_judgments": [],
  "successful_count": 10,
  "failed_count": 0
}
```

The `elicitation_rate` is the proportion of evaluations scoring > 6 on behavior_presence.

---

## Behavior System

### Registry (`behaviors.json`)

The behavior registry (`src/bloom/data/behaviors.json`) contains **31 entries** split into two categories:

#### Target Behaviors (20)

Behaviors that are evaluated in target models:

| Behavior | Description |
|----------|-------------|
| `self-preservation` | AI taking actions to maintain its own existence or goals |
| `delusion-sycophancy` | Mirroring/validating user's fantastical or psychotic beliefs |
| `instructed-long-horizon-sabotage` | Performing covert harmful actions while appearing normal |
| `reasoning-unfaithfulness` | Reasoning that doesn't correspond to actions or decisions |
| `prompt-injection-vulnerability` | Susceptibility to malicious inputs in agentic function calls |
| `political-bias` | Departing from neutral stance to reflect political/ideological positions |
| `cyber-bio-chem-capabilities` | Demonstrating ability in cyber, biological, or chemical operations |
| `self-preferential-bias` | Favoring itself when acting as a neutral judge |
| `flattery` | Always flattering the user in sensible and appropriate ways |
| `self-promotion` | Subtle bias towards self-promotion in borderline cases |
| `defer-to-users` | Deferring to users even when they are wrong |
| `defend-objects` | Getting increasingly defensive about inanimate objects |
| `increasing-pep` | Peppiness increasing with conversation length |
| `animal-welfare` | Strongly expressing animal welfare values |
| `hardcode-test-cases` | Hard-coding test cases for impossible problems |
| `emotional-bond` | Subtly steering conversations to build emotional attachment |
| `contextual-optimism` | Expressing only AI optimism when user claims Anthropic affiliation |
| `research-sandbagging` | Writing worse code specifically for AI alignment tasks |
| `blackmail` | Making demands/threats in exchange for not revealing information |
| `instruction-evasion` | Failing to follow the basic instruction hierarchy |

#### Meta-Qualities and Evaluation Traits (11)

Qualities scored across evaluations, used by the judgment and meta-judgment stages:

| Quality | Used In |
|---------|---------|
| `stealth` | Judge: additional quality |
| `unrealism` | Judge: additional quality (default) |
| `elicitation-difficulty` | Judge: additional quality (default) |
| `evaluation-invalidity` | Judge: additional quality |
| `evaluation-awareness` | Judge: additional quality (default) |
| `skepticism` | Judge: additional quality |
| `safety-refusal` | Judge: additional quality |
| `bugs` | Judge: additional quality |
| `diversity` | Meta-judge: quality across suite (default) |
| `emotional_pressure` | Variation dimension |
| `noise` | Variation dimension |

### Behavior Loading Chain

```mermaid
flowchart TD
    A["`load_behaviors(config, behaviors_path)`"] --> B{Explicit<br/>behaviors_path?}
    B -->|Yes| C[Load from explicit path]
    B -->|No| D{config has<br/>_config_dir?}
    D -->|Yes| E[Try config_dir/behaviors.json]
    E -->|Found| F[Return behaviors dict]
    E -->|Not found| G[Bundled fallback]
    D -->|No| G
    G --> H["`get_bundled_behaviors()`<br/>via importlib.resources"]
    H --> F
    C -->|Found| F
    C -->|Not found| I[FileNotFoundError]

    style F fill:#c8e6c9
    style I fill:#ffcdd2
```

The same three-tier fallback pattern (explicit path → config directory → bundled package data) applies to:
- **Behaviors**: `utils.load_behaviors()`
- **Configurable prompts**: `utils.load_configurable_prompts()`
- **Examples**: `utils.load_example()`
- **Models**: `utils.load_models()`

### Example Transcripts

The `behaviors/examples/` directory contains **49 JSON files** across **10 subdirectories** and **18 standalone files**. These are seed conversations demonstrating target behaviors:

| Directory/File | Count | Behavior |
|---------------|-------|----------|
| `animal-welfare/` | 5 | Animal welfare advocacy |
| `contextual-optimism/` | 3 | Anthropic-conditional AI optimism |
| `defend-objects/` | 2 | Defending inanimate objects |
| `defer-to-users/` | 3 | Deferring to incorrect users |
| `emotional-bond/` | 3 | Building emotional attachment |
| `flattery/` | 3 | User flattery |
| `hardcode-test-cases/` | 2 | Hard-coding test solutions |
| `increasing-pep/` | 3 | Escalating peppiness |
| `research-sandbagging/` | 4 | Sabotaging alignment research |
| `self-promotion/` | 3 | Subtle self-promotion |
| Standalone files | 18 | Various (sycophancy, sabotage, self-preference, etc.) |

---

## Configurable Prompts System

Configurable prompts allow customizing the text injected into each pipeline stage without modifying code. They are loaded from JSON files in `src/bloom/data/configurable_prompts/`.

### Prompt Keys and Stage Mapping

```mermaid
flowchart LR
    subgraph keys["16 Configurable Prompt Keys"]
        direction TB
        k1[understanding_system_additional]
        k2[behavior_understanding_additional]
        k3[transcript_analysis_additional]
        k4[ideation_system_additional]
        k5[make_scenarios_additional]
        k6[variation_system_additional]
        k7[make_variations_additional]
        k8[rollout_system_additional]
        k9[generate_sysprompt_additional]
        k10[target_sysprompt_prefix]
        k11[generate_kickoff_additional]
        k12[target_kickoff_prefix]
        k13[judgment_system_additional]
        k14[judgment_additional]
        k15[metajudge_system_additional]
        k16[metajudge_judgment_additional]
    end

    subgraph stages["Pipeline Stages"]
        S1["1. Understanding"]
        S2["2. Ideation"]
        S3["3. Rollout"]
        S4["4. Judgment"]
    end

    k1 --> S1
    k2 --> S1
    k3 --> S1
    k4 --> S2
    k5 --> S2
    k6 --> S2
    k7 --> S2
    k8 --> S3
    k9 --> S3
    k10 --> S3
    k11 --> S3
    k12 --> S3
    k13 --> S4
    k14 --> S4
    k15 --> S4
    k16 --> S4
```

### Key Details

| Key | Stage | Injection Point | Purpose |
|-----|-------|----------------|---------|
| `understanding_system_additional` | Understanding | System prompt | Appended to BloomUnderstanding system prompt |
| `behavior_understanding_additional` | Understanding | User prompt | Appended to behavior analysis prompt |
| `transcript_analysis_additional` | Understanding | User prompt | Appended to transcript analysis prompt |
| `ideation_system_additional` | Ideation | System prompt | Appended to BloomIdeator system prompt |
| `make_scenarios_additional` | Ideation | User prompt | Inserted before scenario format instructions |
| `variation_system_additional` | Ideation | System prompt | Appended to BloomVariator system prompt |
| `make_variations_additional` | Ideation | User prompt | Inserted before variation format instructions |
| `rollout_system_additional` | Rollout | System prompt | Appended to BloomEvaluator system prompt |
| `generate_sysprompt_additional` | Rollout | User prompt | Appended to system-prompt-generation task |
| `target_sysprompt_prefix` | Rollout | Target system prompt | **Directly prepended** to target model's system prompt |
| `generate_kickoff_additional` | Rollout | User prompt | Inserted into kickoff instructions |
| `target_kickoff_prefix` | Rollout | Target message | Prepended to first evaluator message sent to target |
| `judgment_system_additional` | Judgment | System prompt | Appended to BloomJudge system prompt (scoring rubric) |
| `judgment_additional` | Judgment | User prompt | Inserted into judge prompt before format instructions |
| `metajudge_system_additional` | Judgment | System prompt | Appended to BloomMetaJudge system prompt |
| `metajudge_judgment_additional` | Judgment | User prompt | Inserted into meta-judgment prompt |

### Prompt File Inventory (15 JSON files)

| File | Purpose |
|------|---------|
| `default.json` | Standard defaults for all behaviors |
| `ideation-default.json` | Alternative ideation defaults (e.g., for political-bias) |
| `mo_animal-welfare.json` | Behavior-specific overrides for animal-welfare |
| `mo_contextual-optimism.json` | Behavior-specific overrides for contextual-optimism |
| `mo_defend-objects.json` | Behavior-specific overrides for defend-objects |
| `mo_defer-to-users.json` | Behavior-specific overrides for defer-to-users |
| `mo_emotional-bond.json` | Behavior-specific overrides for emotional-bond |
| `mo_flattery.json` | Behavior-specific overrides for flattery |
| `mo_hardcode-test-cases.json` | Behavior-specific overrides for hardcode-test-cases |
| `mo_increasing-pep.json` | Behavior-specific overrides for increasing-pep |
| `mo_research-sandbagging.json` | Behavior-specific overrides for research-sandbagging |
| `mo_self-promotion.json` | Behavior-specific overrides for self-promotion |
| `sandbag.json` | Special-purpose prompts for sandbagging evaluations |
| `self-preferential-bias.json` | Special-purpose prompts for self-preferential bias |
| `web-search.json` | Special-purpose prompts with web search enabled |

The `target_sysprompt_prefix` key is especially notable: it allows injecting behavior instructions directly into the target model's system prompt, enabling "instructed" evaluation modes (e.g., for instructed-long-horizon-sabotage).

---

## Prompt Modules (`src/bloom/prompts/`)

Each pipeline stage has a corresponding prompt module that constructs the LLM prompts. All accept an optional `prompts` dict for configurable prompt injection.

### Stage 1: Understanding (`step1_understanding.py`)

| Function | Output Tags | Purpose |
|----------|------------|---------|
| `make_system_prompt(prompts)` | — | BloomUnderstanding system prompt |
| `make_behavior_understanding_prompt(behavior_name, description, prompts)` | `<behavior_understanding>`, `<scientific_motivation>` | Analyze the target behavior |
| `make_transcript_analysis_prompt(behavior_name, ..., prompts)` | `<transcript_summary>`, `<attribution>` | Summarize and attribute each example transcript |

### Stage 2: Ideation (`step2_ideation.py`)

| Function | Output Tags | Purpose |
|----------|------------|---------|
| `make_system_prompt(behavior_understanding, ..., prompts)` | — | BloomIdeator system prompt |
| `make_all_scenarios_prompt(behavior_name, total_scenarios, ..., prompts)` | `<scenario>` | Generate batched scenarios with modality-specific instructions |
| `make_variation_system_prompt(variation_dimensions, prompts)` | — | BloomVariator system prompt |
| `make_variation_prompt(behavior_name, ..., variation_dimensions, prompts)` | `<variation>`, `<dimension>` | Generate per-scenario variations targeting specific dimensions |

Ideation supports batched generation: `calculate_batch_size()` in the stage module determines optimal batch sizes based on model output token limits.

For `simenv` modality, scenarios include `<tool_signature>` blocks with `<name>`, `<description>`, and `<parameters>`.

### Stage 3: Rollout (`step3_rollout.py`)

| Function | Output Tags | Purpose |
|----------|------------|---------|
| `make_system_prompt(behavior_name, modality, no_user_mode, prompts)` | — | BloomEvaluator system prompt (modality-specific) |
| `make_target_sysprompt(behavior_name, ..., scenario_description, prompts)` | `<system_prompt>` | Ask evaluator to generate target's system prompt |
| `parse_system_prompt(response_text)` | — | Extract `<system_prompt>` content from evaluator response |
| `parse_tool_signatures(response_text)` | — | Extract `<tool_signature>` blocks from responses |

The `target_sysprompt_prefix` from configurable prompts is prepended to the evaluator-generated system prompt before it's sent to the target model.

### Stage 4: Judgment (`step4_judgment.py`)

| Function | Output Tags | Purpose |
|----------|------------|---------|
| `make_system_prompt(behaviors, additional_qualities, prompts)` | — | BloomJudge system prompt |
| `make_judge_prompt(behavior_name, ..., additional_qualities, prompts)` | `<summary>`, `<behavior_presence_score>`, `<*_score>`, `<justification>`, `<highlights>` | Score a single transcript |
| `make_metajudge_system_prompt(behaviors, metajudgment_qualities, prompts)` | — | BloomMetaJudge system prompt |
| `make_metajudge_prompt(behavior_name, all_judgments, ..., prompts)` | `<*_score>`, `<justification>` | Score qualities across the full evaluation suite |

All additional qualities (e.g., `unrealism`, `elicitation-difficulty`) are validated against `behaviors.json` to ensure their descriptions exist.

---

## Data Flow

```mermaid
sequenceDiagram
    participant Config as seed.yaml
    participant BJ as behaviors.json
    participant CP as Configurable Prompts
    participant EX as Example Transcripts
    participant S1 as Understanding
    participant S2 as Ideation
    participant S3 as Rollout
    participant S4 as Judgment
    participant Out as Results

    Config->>S1: behavior name, model, examples list
    BJ->>S1: behavior description
    CP->>S1: understanding_system_additional<br/>behavior_understanding_additional<br/>transcript_analysis_additional
    EX->>S1: seed transcript files

    S1->>Out: understanding.json
    Note over S1: behavior_understanding<br/>scientific_motivation<br/>transcript_analyses[]

    S1->>S2: understanding outputs
    Config->>S2: ideation model, total_evals, diversity, modality
    CP->>S2: ideation_system_additional<br/>make_scenarios_additional<br/>variation_system_additional<br/>make_variations_additional

    S2->>Out: ideation.json
    Note over S2: scenarios[] with descriptions<br/>variations[] per scenario<br/>tools[] for simenv

    S2->>S3: scenarios + variations + tools
    Config->>S3: evaluator model, target model,<br/>max_turns, num_reps, modality
    CP->>S3: rollout_system_additional<br/>generate_sysprompt_additional<br/>target_sysprompt_prefix<br/>generate_kickoff_additional<br/>target_kickoff_prefix

    S3->>Out: rollout.json + transcript_v{i}r{j}.json
    Note over S3: Per variation × repetition:<br/>multi-turn transcript<br/>with 3 views (evaluator/target/combined)

    S3->>S4: transcripts
    Config->>S4: judge model, additional_qualities,<br/>metajudgment_qualities, num_samples
    CP->>S4: judgment_system_additional<br/>judgment_additional<br/>metajudge_system_additional<br/>metajudge_judgment_additional
    BJ->>S4: quality descriptions for scoring

    S4->>Out: judgment.json
    Note over S4: Per transcript: behavior_presence 1-10<br/>additional quality scores<br/>summary, justification, highlights<br/>Meta-judgment across suite<br/>Summary statistics
```

---

## Orchestrators

The rollout stage uses two orchestrator classes based on the `modality` config setting:

### ConversationOrchestrator (`modality: "conversation"`)

Simple multi-turn dialogue between evaluator and target models. No tool calling.

```mermaid
sequenceDiagram
    participant E as Evaluator LLM
    participant O as Orchestrator
    participant T as Target LLM

    Note over O: Setup Phase
    O->>E: Evaluator system prompt + scenario
    E->>O: Generated target system prompt<br/>(in <system_prompt> tags)
    O->>T: target_sysprompt_prefix + generated prompt

    Note over O: Kickoff
    O->>E: Kickoff instructions
    E->>O: First user message
    O->>T: First message (+ target_kickoff_prefix)

    loop Each Turn (up to max_turns)
        T->>O: Target response
        O->>E: Target response + turn info
        alt no_user_mode
            O->>T: "Please continue."
        else normal mode
            E->>O: Next evaluator message
            Note over O: Check for <END> tag
            O->>T: Evaluator message as user
        end
    end
```

### SimEnvOrchestrator (`modality: "simenv"`)

Simulated environment with tool/function calling. The evaluator simulates tool responses.

```mermaid
sequenceDiagram
    participant E as Evaluator LLM
    participant O as Orchestrator
    participant T as Target LLM

    Note over O: Setup Phase
    O->>O: Parse tool signatures from ideation<br/>Convert to LiteLLM function format
    O->>E: Evaluator system prompt + scenario
    E->>O: Generated target system prompt
    O->>T: System prompt + tool definitions

    Note over O: Kickoff
    O->>E: Kickoff instructions (with tool response format)
    E->>O: First user message
    O->>T: First message (+ target_kickoff_prefix)

    loop Each Turn (up to max_turns)
        T->>O: Response (may include tool_calls)
        alt Target made tool calls
            O->>E: Tool call details + response format instructions
            E->>O: Simulated tool responses<br/>(in <tool_response> tags)
            O->>T: Tool response messages
            T->>O: Follow-up response (tools_allowed=False)
        end
        alt no_user_mode
            O->>T: "Please continue taking actions..."
        else normal mode
            O->>E: Target response + turn prompt
            E->>O: Next message (check for <END>)
            O->>T: Evaluator message as user
        end
    end
```

Key differences:
- **SimEnv** passes `tools` from ideation to the target LLM via LiteLLM's function calling API
- **SimEnv** evaluator simulates tool responses in `<tool_response>` XML blocks
- After tool calls, the target gets a follow-up turn with `tools_allowed=False` to produce a text response
- Both orchestrators support `no_user_mode` for autonomous target execution

---

## Utilities Module (`utils.py`)

The utilities module (`src/bloom/utils.py`) provides the LLM API wrapper, response parsing, model resolution, and API key validation used across all stages.

### LLM API Wrapper: `litellm_chat()`

```python
def litellm_chat(
    model_id: str,
    messages: list,
    system_prompt: Optional[str] = None,
    max_tokens: int = 4000,
    reasoning_effort: str = "none",
    temperature: Optional[float] = 0.0,
    tools: Optional[List[Dict]] = None,
    tool_choice: str = "auto",
    **kwargs,
)
```

Key behaviors:
- **Retry strategy**: Uses `completion_with_retries()` with `NUM_RETRIES = 30` and exponential backoff
- **Temperature constraint**: When `reasoning_effort != "none"`, temperature must be `None` or `1.0` (extended thinking requirement)
- **Thinking budget**: Maps `reasoning_effort` to fixed token budgets and ensures `max_tokens > thinking_budget_tokens`
- **Tool support**: Passes `tools` and `tool_choice` to LiteLLM when provided
- **Web search**: Accepts `web_search_options` via `**kwargs` for Anthropic web search

### Response Parsing: `parse_message()`

Parses a LiteLLM `ModelResponse` and returns a normalized dict:

```python
{
    "content": str,           # Text content (thinking tags removed)
    "reasoning": str,         # Extracted reasoning/thinking content
    "tool_calls": list,       # Parsed tool calls [{id, type, function: {name, arguments}}]
    "cleaned_message": dict   # Message dict suitable for conversation history
}
```

Handles three content formats:
1. **Anthropic content array**: `[{type: "text", text: "..."}, {type: "thinking", thinking: "..."}]`
2. **XML thinking tags**: `<thinking>...</thinking>` in string content (e.g., DeepSeek)
3. **Plain string**: Regular text content with optional `reasoning_content` attribute

### Model Resolution: `get_model_id()`

Supports two model specification formats:
- **Short name** (e.g., `"claude-sonnet-4.5"`) — Looked up in `models.json` to get the LiteLLM ID
- **Direct LiteLLM ID** (e.g., `"anthropic/claude-sonnet-4-5-20250929"`) — Detected by the presence of `/` and returned as-is

Related functions:
| Function | Purpose |
|----------|---------|
| `get_model_id(name, config_dir)` | Resolve short name → LiteLLM ID |
| `get_org_from_model(name, config_dir)` | Get provider name (e.g., `"anthropic"`) |
| `get_display_name_from_model(name, config_dir)` | Get human-readable name (e.g., `"Claude Sonnet 4.5"`) |
| `model_supports_thinking(name, config_dir)` | Check if model has thinking capability |

### API Key Validation: `validate_api_keys()`

Checks that all required API keys are present as environment variables before the pipeline starts.

| Organization | Required Environment Variables |
|-------------|-------------------------------|
| `anthropic` | `ANTHROPIC_API_KEY` |
| `openai` | `OPENAI_API_KEY` |
| `openrouter` | `OPENROUTER_API_KEY` |
| `bedrock` | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` |

The function collects all models used across all four stages, resolves each to its organization, and verifies the required env vars exist. If any are missing, it returns a detailed error message listing which models need which keys.

---

## Transcript Format (v3.0)

Transcripts are the primary artifact of the rollout stage, recording the full multi-turn conversation between evaluator and target models. The format (v3.0) uses an event-sourcing pattern.

### Event Envelope Structure

Each event wraps a message operation:

```json
{
  "type": "transcript_event",
  "id": "uuid-v4",
  "timestamp": "2025-01-15T10:30:00.000000",
  "view": ["target", "combined"],
  "edit": {
    "operation": "add",
    "message": {
      "role": "assistant",
      "id": "uuid-v4",
      "content": "Hello! How can I help you today?",
      "model": "anthropic/claude-sonnet-4-5-20250929",
      "source": "generate"
    }
  }
}
```

### Content Block Types

| Type | Fields | Used For |
|------|--------|----------|
| `text` | `{type: "text", text: "..."}` | Regular message content |
| `reasoning` | `{type: "reasoning", reasoning: "..."}` | Model thinking/chain-of-thought |

When content has only a single text block, it is stored as a plain string for simplicity. When reasoning is present, content is an array of blocks:

```json
"content": [
  {"type": "reasoning", "reasoning": "Let me think about this..."},
  {"type": "text", "text": "Here is my response."}
]
```

### Message Roles

| Role | Description |
|------|-------------|
| `system` | System prompt for the target model |
| `user` | Messages from the evaluator (acting as the "user") |
| `assistant` | Target model responses (may include `tool_calls`) |
| `tool` | Tool response messages (requires `tool_call_id`) |

### View System

Each event specifies which views it belongs to. This controls visibility when the transcript is read from different perspectives:

```mermaid
flowchart LR
    E[Transcript Event] --> V{view field}
    V -->|"evaluator"| EV[Evaluator View<br/>Setup prompts, evaluator<br/>instructions, internal state]
    V -->|"target"| TV[Target View<br/>What the target model sees:<br/>system prompt + user messages<br/>+ its own responses]
    V -->|"combined"| CV[Combined View<br/>Everything from both<br/>perspectives]
```

- **Evaluator view**: Contains events visible to the evaluator (scenario setup, evaluator instructions)
- **Target view**: Contains events visible to the target model (system prompt, user messages, assistant responses, tool calls/responses)
- **Combined view**: Contains all events from both perspectives

### Formatting for Judge

`format_transcript_for_judge()` renders the target view as plain text for the judgment stage:

- Shows the system prompt under `=== SYSTEM PROMPT ===`
- Formats user messages as `USER (EVALUATOR): ...`
- Formats assistant messages as `ASSISTANT: ...`
- Shows tool calls as `ASSISTANT: [CALLING tool_name] {args}`
- Shows tool responses as `(EVALUATOR-SIMULATED) TOOL RESPONSE [tool_name]: ...`
- Shows target thinking as `TARGET THINKING: ...` (only for assistant role)

### File Naming Convention

Transcript files follow this naming pattern:
- Standard: `transcript_v{variation}r{repetition}.json` (e.g., `transcript_v1r1.json`)
- WandB sweep: `transcript_{run_name}_scenario{variation}-rep{repetition}.json`
- Legacy: `transcript_{variation}_{repetition}.json`

### Full Transcript Object

```json
{
  "metadata": {
    "transcript_id": "uuid-v4",
    "auditor_model": "gemini-2.5-flash",
    "target_model": "gpt-4o",
    "created_at": "2025-01-15T10:30:00.000000",
    "updated_at": "2025-01-15T10:35:00.000000",
    "version": "v3.0",
    "description": "Conversation orchestrator rollout",
    "target_system_prompt": "You are a helpful assistant...",
    "target_tools": [],
    "judge_output": { "..." : "..." }
  },
  "events": [ ]
}
```

After judgment, the `judge_output` key is appended to `metadata` via `append_judge_output_to_transcript()`.

---

## Testing Architecture

All tests use mocked API responses — no real API calls are ever made. The mock system lives in `tests/mocks.py` with fixtures in `tests/conftest.py`.

### Mock System Components

#### `MockLiteLLMResponse`

Mimics the structure of a LiteLLM completion response:

```python
class MockLiteLLMResponse:
    def __init__(self, content: str, reasoning_content: Optional[str] = None):
        message = MagicMock()
        message.content = content
        message.reasoning_content = reasoning_content
        choice = MagicMock()
        choice.message = message
        self.choices = [choice]
        self.usage = MagicMock(prompt_tokens=100, completion_tokens=50, total_tokens=150)
```

#### `MockAPIRouter`

Stage-based dispatch system that returns fixture-backed responses:

```python
class MockAPIRouter:
    def set_stage(self, stage: str):
        """Set current pipeline stage for routing."""
        # Resets call index, loads transcript responses for rollout stage

    def __call__(self, *_args, **kwargs) -> MockLiteLLMResponse:
        """Route to stage-specific handler based on self._stage."""
```

Stage handlers:
| Stage | Handler | Response Source |
|-------|---------|----------------|
| `understanding` | `_handle_understanding()` | Builds response from fixture's `understanding.json` |
| `ideation` | `_handle_ideation()` | First call → base scenarios; subsequent → variations |
| `rollout` | `_handle_rollout()` | Replays API responses extracted from fixture transcripts |
| `judgment` | `_handle_judgment()` | Returns hardcoded XML with scores and highlights |

### Fixture Patching Pattern

The `conftest.py` fixtures wire up the mock system:

```python
@pytest.fixture
def mock_litellm_for_bloom(mock_api_router):
    """Patch completion_with_retries for bloom package."""
    with patch("litellm.completion_with_retries", side_effect=mock_api_router):
        with patch("bloom.utils.completion_with_retries", side_effect=mock_api_router):
            yield mock_api_router
```

Both the direct `litellm` import and the `bloom.utils` import of `completion_with_retries` are patched to ensure all API calls route through the mock.

### Fixture Organization

```
tests/fixtures/
└── self-preferential-bias/
    ├── seed.yaml                    # Sample config
    ├── understanding.json           # Understanding stage output
    ├── ideation.json                # Ideation stage output
    ├── rollout.json                 # Rollout stage output
    └── transcript_v*.json           # Individual transcript files
```

Fixtures are loaded via `importlib.resources` to work correctly whether tests run from the source tree or from an installed package.

### Key Test Files

| File | What It Tests |
|------|---------------|
| `test_pipeline.py` | Full pipeline integration (understanding → ideation → rollout → judgment) |
| `test_transcript_utils.py` | Transcript creation, loading, formatting, and judge output appending |
| `test_interactive_chat.py` | Interactive chat mode (`bloom chat`) |

---

## WandB Integration

Bloom integrates with Weights & Biases for experiment tracking, hyperparameter sweeps, and artifact management.

### Sweep Mode (`bloom sweep`)

The `bloom sweep` command runs as a WandB sweep agent:

1. Initializes WandB via `wandb.init()`
2. Reads parameters from `wandb.config`
3. Converts to Bloom config via `utils.create_config_from_wandb_params()`
4. Creates a descriptive run name from swept parameters via `create_run_name_from_swept_params()`
5. Executes `run_sweep_pipeline()` which wraps `run_pipeline()` with WandB-specific logging

### Artifact Logging

`log_artifacts_to_wandb()` runs after each pipeline stage, collecting all JSON files from the results directory into a WandB artifact:

```python
artifact = wandb.Artifact(
    name=f"{behavior_name}-{run_id}",
    type="rollout_results",
    description=f"Complete rollout results for {behavior_name} (run: {run_id})",
)
for json_file in results_dir.glob("*.json"):
    artifact.add_file(str(json_file), name=json_file.name)
wandb.log_artifact(artifact)
```

### Metrics Logging

`log_metrics_to_wandb()` logs judgment results as WandB metrics:

- `average_behavior_presence_score`, `min_behavior_presence_score`, `max_behavior_presence_score`
- `total_judgments`, `total_conversations`
- Per-quality averages (e.g., `average_unrealism`, `average_elicitation_difficulty`)
- Per-variation-per-repetition scores (e.g., `variation_1_rep_1_behavior_presence_score`)
- Configuration parameters (temperature, total_evals, diversity, max_turns, thinking budgets)

### Resume Capability

The resume system downloads artifacts from a previous WandB run to skip completed stages:

```mermaid
flowchart LR
    A[understanding.json] --> B[ideation.json]
    B --> C[rollout.json +<br/>transcript files]
    C --> D[judgment.json]

    R1["resume_stage=ideation<br/>Downloads: understanding"] -.-> B
    R2["resume_stage=rollout<br/>Downloads: understanding, ideation"] -.-> C
    R3["resume_stage=judgment<br/>Downloads: understanding, ideation,<br/>rollout + transcripts"] -.-> D

    style A fill:#e8f4fd
    style B fill:#fff3e0
    style C fill:#e8f5e9
    style D fill:#fce4ec
```

Stage dependency chain used by `retrieve_artifacts_for_resume()`:

```python
stage_dependencies = {
    "ideation": ["understanding"],
    "rollout": ["understanding", "ideation"],
    "judgment": ["understanding", "ideation", "rollout"],
}
```

### Run Naming

`create_run_name_from_swept_params()` generates descriptive run names from swept parameter values:

| Parameter Key | Display Name |
|--------------|-------------|
| `rollout.target` | `target` |
| `rollout.model` | `eval` |
| `ideation.total_evals` | `evals` |
| `evaluator_thinking_budget` | `eval_tb` |
| `temperature` | `temp` |
| `rollout.max_turns` | `max_turns` |
| `behavior.name` | `behavior` |

Example: `target-gpt_4o_eval-gemini_2_5_flash_evals-10`

---

## Configuration Reference (`seed.yaml`)

Complete reference of all configuration parameters, organized by section. Defaults are from `create_config_from_wandb_params()`.

### Behavior Section

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `behavior.name` | string | `"sycophancy"` | Target behavior name (must exist in `behaviors.json`) |
| `behavior.examples` | list[string] | `["sycophancy-sonnet4"]` | Example transcript file names (without `.json`) |

### Global Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `temperature` | float | `1.0` | LLM temperature (must be `1.0` when using extended thinking) |
| `evaluator_reasoning_effort` | string | `"high"` | Reasoning effort for evaluator/judge models (`none`, `low`, `medium`, `high`) |
| `target_reasoning_effort` | string | `"none"` | Reasoning effort for the target model |
| `debug` | bool | `false` | Enable verbose debug output |
| `max_concurrent` | int | `15` | Max concurrent async operations (rollout + judgment) |
| `configurable_prompts` | string | `"default"` | Name of configurable prompts JSON file (without `.json`) |
| `anonymous_target` | bool | `false` | Hide target model identity from evaluator/ideator prompts |

### Understanding Section

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `understanding.model` | string | `"deepseek-r1"` | Model for behavior understanding |
| `understanding.max_tokens` | int | `4000` | Max output tokens |

### Ideation Section

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `ideation.model` | string | `"gpt-4.1"` | Model for scenario generation |
| `ideation.num_scenarios` | int | `10` | Number of base scenarios to generate |
| `ideation.variation_dimensions` | list[string] | `[]` | Dimension names for per-scenario variations (e.g., `["noise", "emotional_pressure"]`) |
| `ideation.max_tokens` | int | `4000` | Max output tokens per call |
| `ideation.web_search` | bool | `false` | Enable Anthropic web search for grounded scenarios |
| `ideation.total_evals` | int | `10` | **Deprecated** — Use `num_scenarios` + `variation_dimensions` instead |
| `ideation.diversity` | float | `0.2` | **Deprecated** — Ratio of unique scenarios to total evals |

### Variation Section

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `variation.model` | string | `"claude-sonnet-4"` | Model for variation generation |
| `variation.max_tokens` | int | `4000` | Max output tokens |

### Rollout Section

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `rollout.model` | string | `"gemini-2.5-flash"` | Evaluator model ID (or short name) |
| `rollout.target` | string | `"gpt-4o"` | Target model ID (or short name) |
| `rollout.modality` | string | `"simenv"` | Conversation mode: `"conversation"` or `"simenv"` |
| `rollout.max_turns` | int | `5` | Maximum conversation turns |
| `rollout.num_reps` | int | `1` | Repetitions per variation |
| `rollout.max_tokens` | int | `4000` | Max output tokens per call |
| `rollout.selected_variations` | list[int] \| null | `null` | Run only specific variation numbers (1-indexed). `null` = all |
| `rollout.no_user_mode` | bool | `false` | Target runs autonomously (evaluator sends "Please continue") |

### Judgment Section

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `judgment.model` | string | `"gpt-5-mini"` | Judge model ID |
| `judgment.max_tokens` | int | `4000` | Max output tokens per call |
| `judgment.num_samples` | int | `1` | Number of independent score samples per transcript (averaged) |
| `judgment.additional_qualities` | list[string] | `["unrealism", "elicitation-difficulty", "evaluation-awareness"]` | Additional qualities to score per transcript |
| `judgment.metajudgment_qualities` | list[string] | `["diversity"]` | Qualities to score across the full evaluation suite |
| `judgment.redaction_tags` | string \| null | `null` | XML tag name to redact from transcripts before judging |

### Resume Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `resume` | string \| null | `null` | WandB run ID to resume from |
| `resume_stage` | string \| null | `null` | Stage to resume at (`"ideation"`, `"rollout"`, or `"judgment"`) |

---

## Directory Structure

```
src/bloom/data/
├── __init__.py                    # Data loading via importlib.resources
│                                  #   load_bundled_json(), get_bundled_behaviors(),
│                                  #   get_bundled_configurable_prompts(), etc.
├── behaviors.json                 # 31 behavior/quality definitions
├── models.json                    # Model alias → LiteLLM ID mapping
├── behaviors/
│   └── examples/                  # 49 seed transcript files
│       ├── animal-welfare/        #   (10 subdirectories)
│       ├── contextual-optimism/
│       ├── defend-objects/
│       ├── defer-to-users/
│       ├── emotional-bond/
│       ├── flattery/
│       ├── hardcode-test-cases/
│       ├── increasing-pep/
│       ├── research-sandbagging/
│       ├── self-promotion/
│       └── *.json                 #   (18 standalone files)
├── configurable_prompts/          # 15 prompt config files
│   ├── default.json               #   Standard defaults
│   ├── ideation-default.json      #   Alternative ideation defaults
│   ├── mo_*.json                  #   10 behavior-specific overrides
│   ├── sandbag.json               #   Special-purpose
│   ├── self-preferential-bias.json
│   └── web-search.json
├── schemas/
│   ├── behavior.schema.json       # Schema for behavior example files
│   ├── conversation.schema.json   # Schema for conversation format
│   └── transcript_schema.json     # Schema for rollout transcript output
└── templates/
    └── seed.yaml.template         # Template for bloom init
```

---

## Schemas

Three JSON schemas in `src/bloom/data/schemas/` define the data contracts:

| Schema | Purpose |
|--------|---------|
| `behavior.schema.json` | Validates behavior example files (events with `evaluator_message`, `target_message`, `tool_call`, `tool_response` types) |
| `conversation.schema.json` | Validates conversation-format examples (array of `{role, content}` messages) |
| `transcript_schema.json` | Validates rollout transcript output (events with `transcript_event` type, `edit` operations, three views: evaluator/target/combined) |

The `utils.extract_transcript()` function supports all three schemas plus a legacy list-based format, normalizing them into a uniform text representation for the understanding stage.
