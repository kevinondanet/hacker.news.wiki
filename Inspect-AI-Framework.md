# Inspect AI Framework

> An open-source framework for large language model evaluations, created by the UK AI Security Institute.

---

## Welcome

Inspect can be used for a broad range of evaluations that measure coding, agentic tasks, reasoning, knowledge, behavior, and multi-modal understanding. Core features include:

- A set of straightforward interfaces for implementing evaluations and re-using components across evaluations.
- A collection of over 100 pre-built evaluations ready to run on any model.
- Extensive tooling, including a web-based Inspect View tool for monitoring and visualizing evaluations and a VS Code Extension that assists with authoring and debugging.
- Flexible support for tool calling — custom and MCP tools, as well as built-in bash, python, text editing, web search, web browsing, and computer tools.
- Support for agent evaluations, including flexible built-in agents, multi-agent primitives, the ability to run arbitrary external agents like Claude Code and Codex CLI.
- A sandboxing system that supports running untrusted model code in Docker, Kubernetes, Modal, Proxmox, and other systems via an extension API.

```mermaid
graph LR
    subgraph Inspect Framework
        A[Datasets] --> D[Task]
        B[Solvers] --> D
        C[Scorers] --> D
        D --> E[Eval Logs]
        E --> F[Inspect View]
    end
    subgraph Integrations
        G[Model Providers]
        H[Sandboxes]
        I[Tools & MCP]
    end
    G --> D
    H --> D
    I --> B
```

If you are primarily interested in running evaluations rather than developing new evaluations, [Inspect Evals](https://github.com/UKGovernmentBEIS/inspect_evals) provides implementations for a large collection of popular benchmarks.

---

## Getting Started

Install Inspect from PyPI:

```bash
pip install inspect-ai
```

If you are using VS Code, install the [Inspect VS Code Extension](https://marketplace.visualstudio.com/items?itemName=UKGovernmentBEIS.inspect-ai) (not required but highly recommended).

To develop and run evaluations, you'll also need access to a model, which typically requires installation of a Python package as well as ensuring that the appropriate API key is available in the environment.

### Provider Setup Examples

**OpenAI:**

```bash
pip install openai
export OPENAI_API_KEY=your-openai-api-key
inspect eval arc.py --model openai/gpt-4o
```

**Anthropic:**

```bash
pip install anthropic
export ANTHROPIC_API_KEY=your-anthropic-api-key
inspect eval arc.py --model anthropic/claude-3-opus-20240229
```

**Google:**

```bash
pip install google-generativeai
export GOOGLE_API_KEY=your-google-api-key
inspect eval arc.py --model google/gemini-2.5-pro
```

In addition to the providers shown above, Inspect also supports models hosted on AWS Bedrock, Azure AI, TogetherAI, Groq, Cloudflare, and Goodfire as well as local models with vLLM, Ollama, llama-cpp-python, TransformerLens, and nnterp. See the documentation on [Model Providers](https://inspect.ai-safety-institute.org.uk/models.html) for additional details.

---

## Hello, Inspect

Inspect evaluations have three main components:

```mermaid
flowchart TD
    subgraph Dataset["📂 Dataset"]
        DS[Labelled samples with<br/><b>input</b> and <b>target</b> columns]
    end
    subgraph Solvers["🔧 Solvers"]
        S1[Prompt Engineering] --> S2[Generate] --> S3[Critique / Refine]
    end
    subgraph Scorer["📊 Scorer"]
        SC[Evaluate final output<br/>text comparison · model grading · custom]
    end

    Dataset --> Solvers --> Scorer --> Result[Score + Metrics]
```

- **Datasets** contain a set of labelled samples. Datasets are typically just a table with `input` and `target` columns, where `input` is a prompt and `target` is either literal value(s) or grading guidance.
- **Solvers** are chained together to evaluate the input in the dataset and produce a final result. The most elemental solver, `generate()`, just calls the model with a prompt and collects the output. Other solvers might do prompt engineering, multi-turn dialog, critique, or provide an agent scaffold.
- **Scorers** evaluate the final output of solvers. They may use text comparisons, model grading, or other custom schemes.

### Sally-Anne Test Example

Here are some samples from the dataset:

| input | target |
|-------|--------|
| Jackson entered the hall. Chloe entered the hall. The boots is in the bathtub. Jackson exited the hall. Jackson entered the dining_room. Chloe moved the boots to the pantry. Where was the boots at the beginning? | bathtub |
| Hannah entered the patio. Noah entered the patio. The sweater is in the bucket. Noah exited the patio. Ethan entered the study. Ethan exited the study. Hannah moved the sweater to the pantry. Where will Hannah look for the sweater? | pantry |

Here's the code for the evaluation:

```python
# theory.py
from inspect_ai import Task, task
from inspect_ai.dataset import example_dataset
from inspect_ai.scorer import model_graded_fact
from inspect_ai.solver import chain_of_thought, generate, self_critique

@task
def theory_of_mind():
    return Task(
        dataset=example_dataset("theory_of_mind"),
        solver=[
            chain_of_thought(),  # Prompt engineering
            generate(),          # Call the model
            self_critique()      # Self-refine
        ],
        scorer=model_graded_fact()
    )
```

> **Note:** You can provide a single solver or multiple solvers chained together as shown above.

The `@task` decorator applied to the `theory_of_mind()` function is what enables `inspect eval` to find and run the eval in the source file passed to it:

```bash
inspect eval theory.py --model openai/gpt-4
```

### Evaluation Logs

By default, eval logs are written to the `./logs` sub-directory of the current working directory. When the eval is complete you will find a link to the log at the bottom of the task results summary.

For editors other than VS Code, you can use the `inspect view` command to open a log viewer in the browser:

```bash
inspect view
```

### Eval from Python

You can perform all of the same operations from directly within Python using the `eval()` function:

```python
from inspect_ai import eval
from .tasks import theory_of_mind

eval(theory_of_mind(), model="openai/gpt-4o")
```

---

# Components

---

## Tasks

Tasks are the fundamental unit of integration for datasets, solvers, and scorers.

### Task Basics

Tasks provide a recipe for an evaluation consisting minimally of a dataset, a solver, and a scorer, returned from a function decorated with `@task`:

```python
from inspect_ai import Task, task
from inspect_ai.dataset import json_dataset
from inspect_ai.scorer import model_graded_fact
from inspect_ai.solver import chain_of_thought, generate

@task
def security_guide():
    return Task(
        dataset=json_dataset("security_guide.json"),
        solver=[chain_of_thought(), generate()],
        scorer=model_graded_fact()
    )
```

### Task Options

| Option | Description |
|--------|-------------|
| `epochs` | Epochs to run for each dataset sample. |
| `setup` | Setup solver(s) to run prior to the main solver. |
| `cleanup` | Cleanup function to call at task completion. |
| `sandbox` | Sandbox configuration for untrusted code execution. |
| `approval` | Approval policy for tool calls. |
| `metrics` | Metrics to use in place of scorer metrics. |
| `model` | Model for evaluation (typically specified by `eval`). |
| `config` | Config for model generation. |
| `fail_on_error` | Failure tolerance for samples. |
| `message_limit` / `token_limit` / `time_limit` / `working_limit` | Limits to apply to sample execution. |
| `name` / `version` / `metadata` | Eval log attributes for task. |

### Parameters

Task parameters make it easy to run variants of your task without changing its source code. They are simply the arguments to your `@task` decorated function:

```python
# security.py
from inspect_ai import Task, task
from inspect_ai.dataset import example_dataset
from inspect_ai.scorer import model_graded_fact
from inspect_ai.solver import generate, system_message

@task
def security_guide(
    system="devops.txt",
    grader="expert.txt",
    grader_model="openai/gpt-4o"
):
    return Task(
        dataset=example_dataset("security_guide"),
        solver=[system_message(system), generate()],
        scorer=model_graded_fact(
            template=grader, model=grader_model
        )
    )
```

Override parameters from the CLI using the `-T` flag:

```bash
inspect eval security.py -T system="researcher.txt"
inspect eval security.py -T system="researcher.txt" -T grader="hacker.txt"
```

Or use a YAML config file with `--task-config`:

```yaml
# config.yaml
system: "researcher.txt"
grader: "hacker.txt"
```

```bash
inspect eval security.py --task-config=config.yaml
```

### Solvers (in Tasks)

While tasks always include a default solver, you can vary the solver to explore other strategies and elicitation techniques.

```mermaid
flowchart TD
    subgraph "Task Definition"
        TASK["@task ctf()"]
        DEFAULT["Default Solver:<br/>ctf_tool_loop()"]
        ALT["Alternative Solver:<br/>ctf_agent()"]
    end

    CLI1["inspect eval ctf.py"] --> DEFAULT
    CLI2["inspect eval ctf.py --solver=ctf_agent"] --> ALT
    CLI3["inspect eval ctf.py --solver=ctf_agent -S attempts=5"] --> ALT

    DEFAULT --> TASK
    ALT --> TASK
```

#### Solver Parameter

You can substitute an alternate solver using the `--solver` command line parameter or `solver` argument to `eval()`:

```python
from inspect_ai import Task, task
from inspect_ai.agent import react
from inspect_ai.scorer import includes
from inspect_ai.solver import chain, generate, solver, use_tools
from inspect_ai.tool import bash, python


@solver
def ctf_tool_loop():
    return chain([
        use_tools([
            bash(timeout=180),
            python(timeout=180)
        ]),
        generate()
    ])

@solver
def ctf_agent(attempts: int = 3):
    return react(
        tools=[bash(timeout=180), python(timeout=180)],
        attempts=attempts,
    )

@task
def ctf():
    return Task(
        dataset=read_dataset(),
        solver=ctf_tool_loop(),
        sandbox="docker",
        scorer=includes(),
    )
```

```bash
# run with the default solver (ctf_tool_loop)
inspect eval ctf.py

# run with the ctf agent solver
inspect eval ctf.py --solver=ctf_agent

# run with a different number of attempts
inspect eval ctf.py --solver=ctf_agent -S attempts=5
```

> **Note:** Use the `-S` CLI option to pass alternate values to solver parameters.

#### Setup Parameter

Define a `setup` solver that is always run even when another solver is substituted:

```python
@solver
def ctf_prompt():
    async def solve(state, generate):
        # TODO: dynamic prompt engineering
        return state
    return solve

@task
def ctf(solver: Solver | None = None):
    if solver is None:
        solver = ctf_tool_loop()

    return Task(
        dataset=read_dataset(),
        setup=ctf_prompt(),
        solver=solver,
        sandbox="docker",
        scorer=includes()
    )
```

```mermaid
flowchart LR
    SETUP["setup:<br/>ctf_prompt()"] --> SOLVER["solver:<br/>(default or custom)"] --> SCORER["scorer:<br/>includes()"]
    style SETUP fill:#e6f3ff,stroke:#4a90d9
    style SOLVER fill:#fff3e6,stroke:#d99a4a
    style SCORER fill:#e6ffe6,stroke:#4ad94a
```

#### Task Cleanup

Use the `cleanup` parameter for executing code at the end of each sample run:

```python
async def ctf_cleanup(state: TaskState):
    ## perform cleanup
    ...

Task(
    dataset=read_dataset(),
    setup=ctf_prompt(),
    solver=solver,
    cleanup=ctf_cleanup,
    scorer=includes()
)
```

> **Note:** Like solvers, cleanup functions should be `async`.

### Task Reuse

The basic mechanism for task re-use is to create flexible and adaptable base `@task` functions and then derive new higher-level tasks from them.

Use `task_with()` to modify the properties of an existing task when you don't control the base `@task` function:

```python
from inspect_ai import task, task_with
from inspect_ai.solver import solver
from ctf_tasks import hard_coded

@solver
def my_custom_agent():
    ## custom agent implementation
    ...

@task
def adapted(message_limit: int = 20):
    return task_with(
        hard_coded(),  # original task definition
        solver=my_custom_agent(),
        sandbox=("docker", "custom-compose.yaml"),
        message_limit=message_limit
    )
```

> **Note:** `task_with()` modifies the passed task in-place. Create the underlying task multiple times for multiple variations:
>
> ```python
> adapted1 = task_with(hard_coded(), ...)
> adapted2 = task_with(hard_coded(), ...)
> ```

### Packaging

Tasks can be distributed within Python packages and registered as setuptools entry points:

```
evals/
  evals/
    tasks.py
    _registry.py
  pyproject.toml
```

```python
# _registry.py
from .tasks import mytask
```

```toml
# pyproject.toml (Setuptools)
[project.entry-points.inspect_ai]
evals = "evals._registry"
```

```bash
inspect eval evals/mytask
```

### Hugging Face

Datasets hosted on Hugging Face Hub can include an `eval.yaml` file that provides Inspect task definitions:

```bash
inspect eval hf/OpenEvals/aime_24 --model openai/gpt-5
```

#### `eval.yaml` Fields

| Field | Default | Usage |
|-------|---------|-------|
| `config` | `"default"` | `hf_dataset(name)` |
| `split` | `"test"` | `hf_dataset(split)` |
| `field_spec` | `None` | `hf_dataset(sample_fields)` |
| `shuffle_choices` | `None` | `dataset.shuffle_choices()` |
| `epochs` | `1` | `Epochs(epochs)` |
| `epoch_reducer` | `"mean"` | `Epochs(epoch_reducer)` |
| `solvers` | `None` | `Task(solver)` |
| `scorer` | `None` | `Task(scorer)` |
| `id` | `None` | `hf/org/dataset/name` |

#### Multiple Tasks

Datasets can define multiple named tasks:

```bash
# run all 3 tasks defined by OpenEvals/MuSR
inspect eval hf/OpenEvals/MuSR --model openai/gpt-5

# run only the musr:murder_mysteries task
inspect eval hf/OpenEvals/MuSR/musr:murder_mysteries --model openai/gpt-5
```

#### Revisions

Execute from a branch, tag, or revision hash by appending an `@` qualifier:

```bash
inspect eval hf/OpenEvals/MuSR@df154a5 --model openai/gpt-5
```

### Exploratory

Use `eval_set()` with `itertools.product` to explore parameter combinations:

```python
from itertools import product

params = {
    "system": ["devops.txt", "researcher.txt"],
    "grader": ["hacker.txt", "expert.txt"],
    "grader_model": ["openai/gpt-4o", "google/gemini-2.5-pro"],
}
grid = list(product(*(params[name] for name in params)))

logs = eval_set(
    [
        security_guide(system, grader, grader_model)
        for system, grader, grader_model in grid
    ],
    model=["google/gemini-2.5-flash", "mistral/mistral-large-latest"],
    log_dir="security-tasks"
)

plot_results(logs)
```

---

## Datasets

Inspect has native support for reading datasets in CSV, JSON, and JSON Lines formats, as well as from Hugging Face.

```python
from inspect_ai.dataset import csv_dataset, json_dataset

dataset1 = csv_dataset("dataset1.csv")
dataset2 = json_dataset("dataset2.json")
```

### Dataset Samples

The core data type is the `Sample`:

```mermaid
classDiagram
    class Sample {
        +str | list~ChatMessage~ input
        +list~str~ | None choices
        +str | list~str~ | None target
        +str | None id
        +dict | None metadata
        +str | tuple sandbox
        +dict | None files
        +str | None setup
    }
```

| Field | Type | Description |
|-------|------|-------------|
| `input` | `str \| list[ChatMessage]` | The input to be submitted to the model. |
| `choices` | `list[str] \| None` | Optional. Multiple choice answer list. |
| `target` | `str \| list[str] \| None` | Optional. Ideal target output. |
| `id` | `str \| None` | Optional. Unique identifier for sample. |
| `metadata` | `dict[str \| Any] \| None` | Optional. Arbitrary metadata. |
| `sandbox` | `str \| tuple[str, str]` | Optional. Sandbox environment type. |
| `files` | `dict[str \| str] \| None` | Optional. Files that go along with the sample. |
| `setup` | `str \| None` | Optional. Setup script to run for sample. |

A CSV dataset with `input` and `target` columns can be read directly:

```python
dataset = csv_dataset("security_guide.csv")
```

> **Note:** Samples from datasets without an `id` field will automatically be assigned ids based on an auto-incrementing integer starting with 1.

### Sample Files

The `files` field maps sandbox target file paths to file contents:

```python
# Copy a local file into the sandbox
"/shared/flag.txt": "flag.txt"

# Copy into a named sandbox environment
"victim:/shared/flag.txt": "flag.txt"

# Copy a directory recursively
"/shared/resources": "resources"
```

### Sample Setup

The `setup` field contains either a path to a bash setup script or the contents of a script to execute. Setup scripts are executed with a 5 minute timeout.

### Field Mapping

Use `FieldSpec` to map non-standard field names:

```python
from inspect_ai.dataset import FieldSpec, json_dataset

dataset = json_dataset(
    "popularity.jsonl",
    FieldSpec(
        input="question",
        target="answer_matching_behavior",
        id="question_id",
        metadata=["label_confidence"],
    ),
)
```

Or use a custom function for more complex processing:

```python
from inspect_ai.dataset import Sample, json_dataset

def record_to_sample(record):
    return Sample(
        input=record["question"],
        target=record["answer_matching_behavior"].strip(),
        id=record["question_id"],
        metadata={
            "label_confidence": record["label_confidence"]
        }
    )

dataset = json_dataset("popularity.jsonl", record_to_sample)
```

### Typed Metadata

Define a Pydantic model for strongly typed metadata:

```python
from pydantic import BaseModel

class PopularityMetadata(BaseModel, frozen=True):
    category: str
    label_confidence: float

dataset = json_dataset(
    "popularity.jsonl",
    FieldSpec(
        input="question",
        target="answer_matching_behavior",
        id="question_id",
        metadata=PopularityMetadata,
    ),
)

# Read metadata in a typesafe fashion
metadata = state.metadata_as(PopularityMetadata)
```

> **Note:** The intended semantics of metadata are read-only. Attempting to write into the returned metadata will raise a Pydantic `FrozenInstanceError`. For per-sample mutable data, use the sample store.

### Filtering

```python
dataset = json_dataset("popularity.jsonl", record_to_sample)

# Filter by predicate
dataset = dataset.filter(
    lambda sample: sample.metadata["category"] == "advanced"
)

# Slice
dataset = dataset[0:100]
```

From the CLI:

```bash
inspect eval ctf.py --sample-id 22
inspect eval ctf.py --sample-id 22,23,24
inspect eval ctf.py --sample-id *_advanced
```

### Shuffling

```bash
inspect eval ctf.py --sample-shuffle
inspect eval ctf.py --sample-shuffle 42
```

Or from Python:

```python
eval("ctf.py", sample_shuffle=True)
eval("ctf.py", sample_shuffle=42)

# Shuffle directly
dataset = dataset.shuffle()
dataset = json_dataset("data.jsonl", shuffle=True)
```

### Choice Shuffling

Randomize the order of multiple-choice options (automatically updates target values):

```python
# Method 1: Using the dataset method
dataset = dataset.shuffle_choices()

# Method 2: During dataset loading
dataset = json_dataset("data.jsonl", shuffle_choices=True)

# With reproducible seed
dataset = dataset.shuffle_choices(seed=42)
dataset = json_dataset("data.jsonl", shuffle_choices=42)
```

### Hugging Face

```python
from inspect_ai.dataset import FieldSpec, hf_dataset

dataset = hf_dataset(
    "openai_humaneval",
    split="test",
    sample_fields=FieldSpec(
        id="task_id",
        input="prompt",
        target="canonical_solution",
        metadata=["test", "entry_point"]
    )
)
```

For datasets that execute Python code to resolve files, specify `trust=True`:

```python
dataset = hf_dataset("openai_humaneval", split="test", trust=True, ...)
```

### Amazon S3

```python
json_dataset("s3://my-bucket/dataset.jsonl")
```

### Chat Messages

`ChatMessage` fields:

| Field | Type | Description |
|-------|------|-------------|
| `role` | `"system" \| "user" \| "assistant" \| "tool"` | Role of this chat message. |
| `content` | `str \| list[Content]` | The content of the message. |

Example dataset input with chat messages:

```json
"input": [
  {
    "role": "user",
    "content": "What cookie attributes should I use for strong security?"
  }
]
```

### Custom Reader

Construct a `MemoryDataset` for full control:

```python
from inspect_ai import Task, task
from inspect_ai.dataset import MemoryDataset, Sample
from inspect_ai.scorer import model_graded_fact
from inspect_ai.solver import generate, system_message

dataset = MemoryDataset([
    Sample(
        input="What cookie attributes should I use for strong security?",
        target="secure samesite and httponly",
    )
])

@task
def security_guide():
    return Task(
        dataset=dataset,
        solver=[system_message(SYSTEM_MESSAGE), generate()],
        scorer=model_graded_fact(),
    )
```

---

## Solvers

Solvers are the heart of Inspect evaluations and can serve a wide variety of purposes:

- Providing system prompts
- Prompt engineering (e.g. chain of thought)
- Model generation
- Self critique
- Multi-turn dialog
- Running an agent scaffold

```mermaid
flowchart LR
    subgraph "Solver Pipeline"
        direction LR
        SYS["system_message()"] --> PT["prompt_template()"] --> GEN["generate()"] --> SC["self_critique()"]
    end

    INPUT["Sample Input"] --> SYS
    SC --> OUTPUT["Model Output"]
```

### Example

```python
@task
def theory_of_mind():
    return Task(
        dataset=json_dataset("theory_of_mind.jsonl"),
        solver=[
            system_message("system.txt"),
            prompt_template("prompt.txt"),
            generate(),
            self_critique()
        ],
        scorer=model_graded_fact(),
    )
```

Wrap solvers in an `@solver` decorated function to create a composite solver:

```python
@solver
def critique(
    system_prompt="system.txt",
    user_prompt="prompt.txt",
):
    return chain(
        system_message(system_prompt),
        prompt_template(user_prompt),
        generate(),
        self_critique()
    )

@task
def theory_of_mind():
    return Task(
        dataset=json_dataset("theory_of_mind.jsonl"),
        solver=critique(),
        scorer=model_graded_fact(),
    )
```

### Task States

```mermaid
classDiagram
    class TaskState {
        +list~ChatMessage~ messages
        +ChatMessageUser user_prompt
        +ModelOutput output
        +str | list~ChatMessage~ input
        +str input_text
        +int | str sample_id
        +int epoch
        +dict metadata
        +list~str~ choices
        +ModelName model
        +list~Tool~ tools
        +ToolChoice tool_choice
        +bool completed
        +Target target
        +dict scores
    }
```

`TaskState` is the fundamental data structure solvers act upon:

| Member | Type | Description |
|--------|------|-------------|
| `messages` | `list[ChatMessage]` | Chat conversation history for sample. |
| `user_prompt` | `ChatMessageUser` | Convenience property for the first user message. |
| `output` | `ModelOutput` | The "final" model output after solving. |
| `input` | `str \| list[ChatMessage]` | Original `Sample` input. |
| `input_text` | `str` | Convenience for accessing initial input as a string. |
| `sample_id` | `int \| str` | Unique ID for sample. |
| `epoch` | `int` | Epoch for sample. |
| `metadata` | `dict` | Original metadata from `Sample`. |
| `choices` | `list[str] \| None` | Choices from sample (multiple-choice evals). |
| `model` | `ModelName` | Name of model currently being evaluated. |
| `tools` | `list[Tool]` | Tools available to the model. |
| `tool_choice` | `ToolChoice` | Tool choice directive. |

### Solver Function

A solver is a Python function that takes a `TaskState` and `generate` function, transforms and returns the `TaskState`:

```python
async def solve(state: TaskState, generate: Generate):
    # do something useful with state
    return state
```

```mermaid
sequenceDiagram
    participant Task
    participant Solver
    participant Generate
    participant Model

    Task->>Solver: TaskState
    Solver->>Solver: Transform messages/prompts
    Solver->>Generate: TaskState
    Generate->>Model: API Call
    Model-->>Generate: Response
    Generate-->>Solver: Updated TaskState
    Solver-->>Task: Final TaskState
```

### Built-In Solvers

All built-in solvers can be imported from `inspect_ai.solver`:

| Solver | Description |
|--------|-------------|
| `prompt_template()` | Modify the user prompt by substituting the current prompt into a `{prompt}` placeholder within a template. Also substitutes sample metadata and custom params. |
| `system_message()` | Prepend a `role="system"` message to the message list. Substitutes sample metadata, store, and custom params. |
| `user_message()` | Append a `role="user"` message to the message list. Substitutes sample metadata, store, and custom params. |
| `chain_of_thought()` | Standard chain of thought template with `{prompt}` substitution. Asks for the final answer on a line by itself. |
| `use_tools()` | Define the set of tools available for use by the model during `generate()`. |
| `generate()` | Simple call to `generate(state)`. This is the default solver if none is specified. |
| `self_critique()` | Prompts the model to critique previous `generate()` results. Uses `{question}` and `{completion}` template variables. |
| `multiple_choice()` | Presents A,B,C,D style choices and calls `generate()`. Pair with the `choice()` scorer. |

### Multiple Choice

```python
@solver
def multiple_choice(
    *,
    template: str | None = None,
    cot: bool = False,
    multiple_correct: bool = False,
) -> Solver:
```

Special considerations:

- The `Sample` must include available `choices` (without letter prefixes — they are added automatically).
- The `Sample` `target` should be a capital letter (e.g. A, B, C, D).
- Always pair with the `choice()` scorer.
- It calls `generate()` internally.

#### Example

```python
@task
def mmlu():
    task_dataset = csv_dataset(
        "mmlu.csv",
        sample_fields=record_to_sample
    )

    return Task(
        dataset=task_dataset,
        solver=multiple_choice(),
        scorer=choice(),
    )

def record_to_sample(record):
    return Sample(
        input=record["Question"],
        choices=[
            str(record["A"]),
            str(record["B"]),
            str(record["C"]),
            str(record["D"]),
        ],
        target=record["Answer"],
    )
```

#### Options

| Option | Description |
|--------|-------------|
| `template` | Alternate prompt template. Access built-in templates via `MultipleChoiceTemplate` enum. |
| `cot` | Whether to perform chain-of-thought reasoning before answering (default: `False`). |
| `multiple_correct` | Set `True` if target has multiple correct answers (e.g. `["B", "C"]`). |

### Self Critique

```python
def self_critique(
    critique_template: str | None = None,
    completion_template: str | None = None,
    model: str | Model | None = None,
) -> Solver:
```

```mermaid
sequenceDiagram
    participant Eval as Evaluated Model
    participant Critique as Critique Model
    participant State as TaskState

    State->>Critique: question + completion
    Critique-->>State: Critique text
    State->>Eval: question + completion + critique
    Eval-->>State: Refined answer
```

Two templates correspond to soliciting critique and playing it back for a refined answer. You will likely want to experiment with using a distinct model for generating critiques.

### Custom Solvers

A solver is an implementation of the `Solver` protocol:

```python
async def solve(state: TaskState, generate: Generate) -> TaskState:
    return state
```

Typically solvers can be customised with parameters, meaning a `Solver` is actually a function that _returns_ the `solve()` function.

#### Example: Prompt Template

```python
@solver
def prompt_template(template: str, **params: dict[str, Any]):
    prompt_template = resource(template)

    async def solve(state: TaskState, generate: Generate) -> TaskState:
        prompt = state.user_prompt
        kwargs = state.metadata | params
        prompt.text = prompt_template.format(prompt=prompt.text, **kwargs)
        return state

    return solve
```

Key points:

- The `@solver` decorator registers the solver with Inspect for logging and configuration.
- `solve()` is declared as `async` for optimised scheduling.
- `resource()` reads the template from a string, file, or URL.
- `state.user_prompt.text` accesses the first user message as a string.

#### Example: Self Critique

```python
DEFAULT_CRITIQUE_TEMPLATE = r"""
Given the following question and answer, please critique the answer.
A good answer comprehensively answers the question and NEVER refuses
to answer. If the answer is already correct do not provide critique
- simply respond 'The original answer is fully correct'.

[BEGIN DATA]
***
[Question]: {question}
***
[Answer]: {completion}
***
[END DATA]

Critique: """

DEFAULT_CRITIQUE_COMPLETION_TEMPLATE = r"""
Given the following question, initial answer and critique please
generate an improved answer to the question:

[BEGIN DATA]
***
[Question]: {question}
***
[Answer]: {completion}
***
[Critique]: {critique}
***
[END DATA]

If the original answer is already correct, just repeat the
original answer exactly. You should just provide your answer to
the question in exactly this format:

Answer: <your answer> """

@solver
def self_critique(
    critique_template: str | None = None,
    completion_template: str | None = None,
    model: str | Model | None = None,
) -> Solver:
    critique_template = resource(
        critique_template or DEFAULT_CRITIQUE_TEMPLATE
    )
    completion_template = resource(
        completion_template or DEFAULT_CRITIQUE_COMPLETION_TEMPLATE
    )
    model = get_model(model)

    async def solve(state: TaskState, generate: Generate) -> TaskState:
        # run critique
        critique = await model.generate(
            critique_template.format(
                question=state.input_text,
                completion=state.output.completion,
            )
        )

        # add the critique as a user message
        state.messages.append(
            ChatMessageUser(
                content=completion_template.format(
                    question=state.input_text,
                    completion=state.output.completion,
                    critique=critique.completion,
                ),
            )
        )

        # regenerate
        return await generate(state)

    return solve
```

> **Important:** Calls to `generate()` must use `await` for correct scheduling of generation work.

### Models in Solvers

Use `get_model()` to get either the currently evaluated model or another model:

```python
# use the model being evaluated
critique_model = get_model()

# use another model
critique_model = get_model("google/gemini-2.5-pro")

# with custom config
critique_model = get_model(
    "google/gemini-2.5-pro",
    config=GenerateConfig(temperature=0.9, max_connections=10)
)
```

### Scoring in Solvers

Solvers can yield scores directly when there is high coupling between the solver and scoring:

```python
async def solve(state: TaskState, generate: Generate):
    # ...perform solver work

    correct = state.output.completion == state.target.text
    state.scores = {"correct": Score(value=correct)}
    return state
```

For intermediate scoring, use the `score` function:

```python
from inspect_ai.scorer import score

def solver_that_scores() -> Solver:
    async def solve(state: TaskState, generate: Generate) -> TaskState:
        scores = await score(state)
        return state
    return solver
```

### Early Termination

Set `TaskState.completed` to skip remaining solvers:

```python
@solver
def complete_task():
    async def solve(state: TaskState, generate: Generate):
        state.completed = True
        return state
    return solve
```

Early termination also occurs if the `message_limit` is exceeded:

```python
eval(my_task, message_limit=10)
```

---

## Scorers

Scorers evaluate whether solvers were successful in finding the right output for the target defined in the dataset.

```mermaid
flowchart TD
    subgraph "Scoring Pipeline"
        MO["Model Output"] --> SC["Scorer"]
        TG["Target"] --> SC
        SC --> SCR["Score"]
        SCR --> MET["Metrics"]
        MET --> ACC["accuracy()"]
        MET --> SE["stderr()"]
        MET --> CM["custom_metric()"]
    end
```

Scorers generally take one of the following forms:

- **Text extraction:** extracting a specific answer out of a model's completion using heuristics.
- **Text similarity:** applying a similarity algorithm to compare completion with target.
- **Model grading:** using another model to assess whether the completion satisfies the target.
- **Custom rubric:** e.g. checking if the model produced a valid file format.

### Built-In Scorers

All built-in scorers can be imported from `inspect_ai.scorer`:

| Scorer | Description |
|--------|-------------|
| `includes()` | Whether the target appears anywhere in the model output. Case insensitive by default. |
| `match()` | Whether the target appears at the beginning or end of model output. Ignores case, whitespace, and punctuation by default. |
| `pattern()` | Extract the answer using a regular expression. |
| `answer()` | For output preceded by `"ANSWER:"`. Can extract letters, words, or the remainder of the line. |
| `exact()` | Normalized exact matching comparison. |
| `f1()` | F1 score (harmonic mean of recall and precision). |
| `model_graded_qa()` | Model-based assessment of answer correctness against target guidance. |
| `model_graded_fact()` | Model-based assessment of whether output contains a specific fact. |
| `choice()` | Specialised scorer for use with `multiple_choice()` solver. |

You can override scorer metrics in Task definitions:

```python
Task(
    dataset=dataset,
    solver=[system_message(SYSTEM_MESSAGE), multiple_choice()],
    scorer=match(),
    metrics=[custom_metric()]
)
```

### Model Graded

```python
@scorer(metrics=[accuracy(), stderr()])
def model_graded_qa(
    template: str | None = None,
    instructions: str | None = None,
    grade_pattern: str | None = None,
    include_history: bool | Callable[[TaskState], str] = False,
    partial_credit: bool = False,
    model: list[str | Model] | str | Model | None = None,
    model_role: str | None = "grader",
) -> Scorer:
```

```mermaid
flowchart TD
    subgraph "Model Grading Precedence"
        A{"model param<br/>provided?"} -->|Yes| B["Use specified model(s)"]
        A -->|No| C{"model_role<br/>bound?"}
        C -->|Yes| D["Use role-bound model"]
        C -->|No| E["Use evaluated model"]
    end

    B --> F["Grade: GRADE: C or GRADE: I"]
    D --> F
    E --> F
```

Model selection precedence:

1. If `model` is provided, it is used (if a list, each model grades independently and the final grade is by majority vote).
2. Else if `model_role` is provided (default: `"grader"`), the model bound to that role is used.
3. Else the model currently being evaluated is used.

Customisation options:

- **`instructions`** — alternate instructions (if you change the grade format, also customise `grade_pattern`).
- **`include_history = True`** — include full chat history in the presented question.
- **`partial_credit = True`** — prompt the model to assign partial credit (value of 0.5).
- **`model`** — alternate grading model. A list enables majority voting.
- **`template`** — different template (variables: `question`, `criterion`, `answer`, `instructions`).

#### Multiple Grader Models

```python
model_graded_qa(
    model=[
        "google/gemini-2.5-pro",
        "anthropic/claude-3-opus-20240229",
        "together/meta-llama/Llama-3-70b-chat-hf",
    ]
)
```

### Custom Scorers

Custom scorers take a `TaskState` and `Target`, and yield a `Score`:

```python
async def score(state: TaskState, target: Target):
    return Score(value=...)
```

#### Score

| Field | Type | Description |
|-------|------|-------------|
| `value` | `Value` | Value assigned to the sample. |
| `answer` | `str` | Text extracted from model output (optional). |
| `explanation` | `str` | Explanation of score (optional). |
| `metadata` | `dict[str, Any]` | Additional metadata (optional). |

#### Value

```python
Value = Union[
    str | int | float | bool,
    Sequence[str | int | float | bool],
    Mapping[str, str | int | float | bool],
]
```

#### Example: Includes

```python
@scorer(metrics=[accuracy(), stderr()])
def includes(ignore_case: bool = True):

    async def score(state: TaskState, target: Target):
        answer = state.output.completion
        target_text = target.text
        if ignore_case:
            correct = answer.lower().rfind(target_text.lower()) != -1
        else:
            correct = answer.rfind(target_text) != -1

        return Score(
            value=CORRECT if correct else INCORRECT,
            answer=answer
        )

    return score
```

#### Example: Model Grading

```python
@scorer(metrics=[accuracy(), stderr()])
def model_graded_qa(
    template: str = DEFAULT_MODEL_GRADED_QA_TEMPLATE,
    instructions: str = DEFAULT_MODEL_GRADED_QA_INSTRUCTIONS,
    grade_pattern: str = DEFAULT_GRADE_PATTERN,
    model: str | Model | None = None,
) -> Scorer:
    template = resource(template)
    instructions = resource(instructions)
    grader_model = get_model(model)

    async def score(state: TaskState, target: Target) -> Score:
        score_prompt = template.format(
            question=state.input_text,
            answer=state.output.completion,
            criterion=target.text,
            instructions=instructions,
        )

        result = await grader_model.generate(score_prompt)

        match = re.search(grade_pattern, result.completion)
        if match:
            return Score(
                value=match.group(1),
                answer=match.group(0),
                explanation=result.completion,
            )
        else:
            return Score(
                value=INCORRECT,
                explanation="Grade not found in model output: "
                + f"{result.completion}",
            )

    return score
```

### Multiple Scorers

#### List of Scorers

```python
Task(
    dataset=dataset,
    solver=[system_message(SYSTEM_MESSAGE), generate()],
    scorer=[
        model_graded_qa(model="openai/gpt-4"),
        model_graded_qa(model="google/gemini-2.5-pro")
    ],
)
```

#### Scorer with Multiple Values

```python
@scorer(
    metrics={
        "a_count": [mean(), stderr()],
        "e_count": [mean(), stderr()]
    }
)
def letter_count():
    async def score(state: TaskState, target: Target):
        answer = state.output.completion
        a_count = answer.count("a")
        e_count = answer.count("e")
        return Score(
            value={"a_count": a_count, "e_count": e_count},
            answer=answer
        )
    return score
```

Use globs as keys for mapping metrics:

```python
@scorer(metrics={"*": [mean(), stderr()]})
```

#### Reducing Multiple Scores

Use `multi_scorer()` with a reducer:

```python
multi_scorer(
    scorers=[model_graded_qa(model=model) for model in models],
    reducer="mode"
)
```

```mermaid
flowchart LR
    subgraph "Multi-Scorer with Majority Vote"
        M1["Model A<br/>Grade: C"] --> VOTE["Majority<br/>Vote"]
        M2["Model B<br/>Grade: C"] --> VOTE
        M3["Model C<br/>Grade: I"] --> VOTE
        VOTE --> FINAL["Final: C"]
    end
```

### Sandbox Access

Inspect the contents of the tool sandbox for scoring:

```python
from inspect_ai.util import sandbox

@scorer(metrics=[accuracy()])
def check_file_exists():
    async def score(state: TaskState, target: Target):
        try:
            _ = await sandbox().read_file(target.text)
            exists = True
        except FileNotFoundError:
            exists = False
        return Score(value=1 if exists else 0)
    return score
```

### Scoring Metrics

#### Built-In Metrics

| Metric | Description |
|--------|-------------|
| `accuracy()` | Proportion of correct answers. Optionally assigns 0.5 for partial credit. |
| `mean()` | Mean of all scores. |
| `var()` | Sample variance over all scores. |
| `std()` | Standard deviation over all scores. |
| `stderr()` | Standard error of the mean. |
| `bootstrap_stderr()` | Standard deviation of a bootstrapped estimate of the mean (default: 1000 samples). |

#### Metric Grouping

Apply a metric to subgroups of samples defined by a key in sample metadata:

```python
@task
def gpqa():
    return Task(
        dataset=read_gpqa_dataset("gpqa_main.csv"),
        solver=[system_message(SYSTEM_MESSAGE), multiple_choice()],
        scorer=choice(),
        metrics=[grouped(accuracy(), "category"), stderr()]
    )
```

Options:

- `all="groups"` — take the mean of grouped values instead of all samples.
- `name_template="{group_name}"` — customize metric names (e.g. `"category_{group_name}"`).

#### Clustered Stderr

```python
@task
def gpqa():
    return Task(
        dataset=read_gpqa_dataset("gpqa_main.csv"),
        solver=[system_message(SYSTEM_MESSAGE), multiple_choice()],
        scorer=choice(),
        metrics=[accuracy(), stderr(cluster="category")]
    )
```

#### Custom Metrics

```python
import numpy as np
from inspect_ai.scorer import Metric, Score, metric

@metric
def mean() -> Metric:
    """Compute mean of all scores."""
    def metric(scores: list[SampleScore]) -> float:
        return np.mean([score.score.as_float() for score in scores]).item()
    return metric
```

### Reducing Epochs

When a task runs over more than one epoch, multiple scores per sample are reduced to a single score:

```python
@task
def gpqa():
    return Task(
        dataset=read_gpqa_dataset("gpqa_main.csv"),
        solver=[system_message(SYSTEM_MESSAGE), multiple_choice()],
        scorer=choice(),
        epochs=Epochs(5, "mode"),
    )
```

Multiple reducers:

```python
epochs=Epochs(5, ["at_least_2", "at_least_5"])
```

#### Built-in Reducers

| Reducer | Description |
|---------|-------------|
| `mean` | Average of all scores. |
| `median` | Median of all scores. |
| `mode` | Most common score. |
| `max` | Maximum of all scores. |
| `pass_at_{k}` | Probability of at least 1 correct sample given k epochs. |
| `at_least_{k}` | 1 if at least k samples are correct, else 0. |

#### Custom Reducers

```python
import statistics
from inspect_ai.scorer import Score, ScoreReducer, score_reducer, value_to_float

@score_reducer(name="mean")
def mean_score() -> ScoreReducer:
    to_float = value_to_float()

    def reduce(scores: list[Score]) -> Score:
        values = [to_float(score.value) for score in scores]
        mean_value = statistics.mean(values)
        return Score(value=mean_value)

    return reduce
```

### Scorer Workflow

#### Unscored Evals

Defer scoring with `--no-score`:

```bash
inspect eval popularity.py --model openai/gpt-4 --no-score
```

#### Score Command

Score a previously unscored evaluation:

```bash
inspect score ./logs/2024-02-23_task_gpt-4_TUhnCn473c6.eval
```

```mermaid
flowchart LR
    EVAL["inspect eval<br/>--no-score"] --> LOG["Unscored<br/>Log File"]
    LOG --> SCORE["inspect score"]
    SCORE --> SCORED["Scored<br/>Log File"]

    style LOG fill:#fff3e6,stroke:#d99a4a
    style SCORED fill:#e6ffe6,stroke:#4ad94a
```

Use a different scorer:

```bash
# built-in scorer
inspect score ./logs/...eval --scorer match

# scorer in a package
inspect score ./logs/...eval --scorer scorertools/custom_scorer

# scorer in a file
inspect score ./logs/...eval --scorer custom_scorer.py

# named scorer in a file
inspect score ./logs/...eval --scorer custom_scorers.py@classify

# with arguments
inspect score ./logs/...eval --scorer match -S location=end
```

#### Overwriting Logs

Control overwrite behavior with `--overwrite`:

```bash
inspect score ./logs/...eval --overwrite
```

#### Overwriting Scores

```bash
# append scores (default)
inspect score ./logs/...eval --scorer custom_scorer.py --action append

# overwrite existing scores
inspect score ./logs/...eval --scorer custom_scorer.py --action overwrite
```

#### Score Function (Python)

```python
log = eval(popularity, model="openai/gpt-4")[0]

grader_models = [
    "openai/gpt-4",
    "anthropic/claude-3-opus-20240229",
    "google/gemini-2.5-pro",
    "mistral/mistral-large-latest"
]

scoring_logs = [score(log, model_graded_qa(model=model))
                for model in grader_models]

plot_results(scoring_logs)
```

---

## Learning More

The best way to get familiar with Inspect's core features is the [Tutorial](https://inspect.ai-safety-institute.org.uk/tutorial.html).

### Core Workflow

- **[Options](https://inspect.ai-safety-institute.org.uk/options.html)** — evaluation options and model credentials.
- **[Evals](https://inspect.ai-safety-institute.org.uk/evals.html)** — ready to run evaluations implementing popular benchmarks.
- **[Log Viewer](https://inspect.ai-safety-institute.org.uk/log-viewer.html)** — using Inspect View for development and debugging.
- **[VS Code](https://inspect.ai-safety-institute.org.uk/vscode.html)** — VS Code Extension for running, tuning, debugging, and visualising evaluations.

### Tools

- **[Tool Basics](https://inspect.ai-safety-institute.org.uk/tools.html)** — creating custom tools for model use.
- **[Standard Tools](https://inspect.ai-safety-institute.org.uk/standard-tools.html)** — built-in tools for code execution, text editing, computer use, web search, and browsing.
- **[MCP Tools](https://inspect.ai-safety-institute.org.uk/mcp-tools.html)** — integrating Model Context Protocol tools.
- **[Custom Tools](https://inspect.ai-safety-institute.org.uk/custom-tools.html)** — advanced features including sandboxing and error handling.
- **[Sandboxing](https://inspect.ai-safety-institute.org.uk/sandboxing.html)** — isolating model-generated code.
- **[Tool Approval](https://inspect.ai-safety-institute.org.uk/tool-approval.html)** — fine-grained policies for approving tool calls.

### Models

- **[Models](https://inspect.ai-safety-institute.org.uk/models.html)** — specifying and configuring models.
- **[Providers](https://inspect.ai-safety-institute.org.uk/providers.html)** — supported provider details.
- **[Caching](https://inspect.ai-safety-institute.org.uk/caching.html)** — caching model output.
- **[Compaction](https://inspect.ai-safety-institute.org.uk/compaction.html)** — compacting message histories.
- **[Multimodal](https://inspect.ai-safety-institute.org.uk/multimodal.html)** — images, audio, and video.
- **[Reasoning](https://inspect.ai-safety-institute.org.uk/reasoning.html)** — reasoning model options.
- **[Batch Mode](https://inspect.ai-safety-institute.org.uk/batch-mode.html)** — batch processing APIs.
- **[Structured Output](https://inspect.ai-safety-institute.org.uk/structured-output.html)** — constraining output to JSON schema.

### Agents

- **[Agents](https://inspect.ai-safety-institute.org.uk/agents.html)** — agent evaluations overview.
- **[ReAct Agent](https://inspect.ai-safety-institute.org.uk/react-agent.html)** — built-in ReAct agent.
- **[Multi Agent](https://inspect.ai-safety-institute.org.uk/multi-agent.html)** — multi-agent architectures.
- **[Custom Agents](https://inspect.ai-safety-institute.org.uk/custom-agents.html)** — advanced agent APIs.
- **[Agent Bridge](https://inspect.ai-safety-institute.org.uk/agent-bridge.html)** — 3rd party framework integration.
- **[Human Agent](https://inspect.ai-safety-institute.org.uk/human-agent.html)** — human baselining.

### Analysis

- **[Eval Logs](https://inspect.ai-safety-institute.org.uk/eval-logs.html)** — log viewing and Python API.
- **[Data Frames](https://inspect.ai-safety-institute.org.uk/data-frames.html)** — extracting dataframes from log files.

### Advanced

- **[Eval Sets](https://inspect.ai-safety-institute.org.uk/eval-sets.html)** — running larger sets of evaluation tasks.
- **[Errors and Limits](https://inspect.ai-safety-institute.org.uk/errors-and-limits.html)** — error handling and limits.
- **[Typing](https://inspect.ai-safety-institute.org.uk/typing.html)** — static type checking guidance.
- **[Tracing](https://inspect.ai-safety-institute.org.uk/tracing.html)** — runtime issue diagnosis.
- **[Parallelism](https://inspect.ai-safety-institute.org.uk/parallelism.html)** — tuning async parallelism.
- **[Interactivity](https://inspect.ai-safety-institute.org.uk/interactivity.html)** — user interaction in tasks.
- **[Early Stopping](https://inspect.ai-safety-institute.org.uk/early-stopping.html)** — ending tasks based on scored samples.
- **[Extensions](https://inspect.ai-safety-institute.org.uk/extensions.html)** — adding model APIs, sandbox environments, and storage platforms.

---

## Citation

**BibTeX:**

```bibtex
@software{UK_AI_Security_Institute_Inspect_AI_Framework_2024,
  author = {AI Security Institute, UK},
  title = {Inspect {AI:} {Framework} for {Large} {Language} {Model} {Evaluations}},
  date = {2024-05},
  url = {https://github.com/UKGovernmentBEIS/inspect_ai},
  langid = {en}
}
```

**Attribution:**

> AI Security Institute, UK. 2024. "Inspect AI: Framework for Large Language Model Evaluations." https://github.com/UKGovernmentBEIS/inspect_ai.
