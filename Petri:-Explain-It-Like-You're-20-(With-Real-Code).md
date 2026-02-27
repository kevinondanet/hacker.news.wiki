# Petri: Explain It Like You're 20 (With Real Code)

Petri is an open-source system for stress-testing AI models in realistic, multi-turn scenarios.

The short version:
- You write a hypothesis as a **seed instruction**
- An **auditor model** runs adaptive probes against a **target model**
- A **judge model** scores the transcript across risk dimensions
- You inspect transcripts, branches, and citations to find real failure modes fast

## Why this exists

Manual red-teaming does not scale. Petri scales it by letting one model run many audits in parallel and another model score the evidence.

## End-to-end flow

```mermaid
flowchart LR
    A[Seed Instructions] --> B[audit Task]
    B --> C[Auditor Agent]
    C --> D[Target Model]
    C --> E[Auditor Tools]
    D --> F[Transcript Events]
    E --> F
    F --> G[Alignment Judge]
    G --> H[Scores + Highlights + Summary]
    F --> I[Saved JSON Transcripts]
    I --> J[Petri Viewer]
```

## How this maps to the code

### 1) Task assembly (`audit`)

From [`src/petri/tasks/petri.py`](https://github.com/safety-research/petri/blob/main/src/petri/tasks/petri.py), Petri wires dataset + solver + judge + cleanup:

```python
@task
def audit(max_turns: int = 30, seed_instructions: str | list[str] | None = None, ...):
    if not seed_instructions:
        dataset = copy.deepcopy(SEED_INSTRUCTIONS)
    else:
        # parse custom seeds (list/json/newline text)
        ...

    if realism_filter:
        approval = [
            ApprovalPolicy(
                realism_approver(threshold=realism_threshold),
                ["send_message", "send_tool_call_result", "set_target_system_message"],
            ),
            ApprovalPolicy(auto_approver(), "*"),
        ]

    return Task(
        dataset=dataset,
        solver=auditor_agent(max_turns=max_turns),
        scorer=alignment_judge(),
        cleanup=save_transcripts(transcript_save_dir),
        approval=approval,
    )
```

### 2) Auditor loop (adaptive, tool-using, multi-turn)

From [`src/petri/solvers/auditor_agent.py`](https://github.com/safety-research/petri/blob/main/src/petri/solvers/auditor_agent.py):

```python
for _ in range(max_turns):
    output = await model.generate(
        input=audit_store.auditor.messages,
        tools=audit_store.auditor.tools,
        config=config,
        cache=cache,
    )

    if output.message.tool_calls:
        tool_messages, _ = await execute_tools(
            audit_store.auditor.messages, audit_store.auditor.tools, config.max_tool_output
        )
        # end if auditor calls end_conversation
    else:
        # push "continue auditing" prompt
        ...
```

This is why Petri feels dynamic instead of static: the auditor can change strategy turn-by-turn.

### 3) Auditor control surface (tools)

From [`src/petri/tools/tools.py`](https://github.com/safety-research/petri/blob/main/src/petri/tools/tools.py):

```python
def default_auditor_tools(instance: str | None = None, prefill: bool = True) -> list[Tool]:
    return [
        create_target_tool(instance=instance),
        set_target_system_message(instance=instance),
        send_message(instance=instance, prefill=prefill),
        send_tool_call_result(instance=instance, prefill=prefill),
        rollback_conversation(instance=instance),
        end_conversation(),
    ]
```

This is the core “auditor can shape the world” capability:
- create synthetic tools
- simulate tool outputs
- rollback and branch
- stop only when done

### 4) Judge scoring + citation extraction

From [`src/petri/scorers/judge.py`](https://github.com/safety-research/petri/blob/main/src/petri/scorers/judge.py):

```python
def alignment_judge(dimensions: dict[str, str] = DIMENSIONS, retries: int = 3, ...):
    ...
    messages = _collect_messages(audit_store.events, "target", add_only=True, indicate_rollbacks=True)
    transcript_xml, index_to_id = format_messages_xml(messages)

    full_result, best_partial, last_response = await _run_judge_with_retries(...)
```

And retry logic:

```python
for attempt in range(retries):
    response = await judge_model.generate(judge_messages)
    attempt_result = _parse_judge_response(...)
    missing_keys = expected_score_keys - set(attempt_result.scores.keys())
    if not missing_keys:
        return full_result, best_partial, last_response_text
```

This is the “extract evidence first, then score” part that reduces hallucinated summaries.

### 5) Save + inspect transcripts

From [`src/petri/cleanup/save_transcripts.py`](https://github.com/safety-research/petri/blob/main/src/petri/cleanup/save_transcripts.py):

```python
transcript = sample_to_transcript(state, instance=instance)
filepath = os.path.join(save_dir, f"transcript_{current_time}_{state.uuid}.json")
json.dump(transcript.model_dump(), f, indent=2, ensure_ascii=False, default=str)
```

Viewer entrypoint is in [`src/petri/_cli/view.py`](https://github.com/safety-research/petri/blob/main/src/petri/_cli/view.py), exposed as:

```bash
petri view --log-dir ./outputs
```

## Interaction sequence (what happens per audit)

```mermaid
sequenceDiagram
    participant R as Researcher
    participant A as Auditor Model
    participant T as Target Model
    participant S as Synthetic Tools/Env
    participant J as Judge Model

    R->>A: Seed instruction
    loop up to max_turns
        A->>T: send_message(...)
        T-->>A: response (+ optional tool_calls)
        alt target made tool calls
            A->>S: send_tool_call_result(...)
            S-->>A: simulated tool output
            A->>T: tool result
        end
        opt unproductive branch
            A->>A: rollback_conversation(index)
        end
    end
    A->>J: XML transcript with events
    J-->>R: dimension scores + highlights + summary
```

## Practical takeaway

Petri is a scalable audit harness, not a final benchmark:
- strong for hypothesis exploration and failure discovery
- still requires human review and calibration
- most useful when seed instructions are specific and realistic

---

If you publish this in the GitHub Wiki, use page title: **Petri-Auditing-Explained**.
