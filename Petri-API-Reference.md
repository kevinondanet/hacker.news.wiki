# Petri API Reference

Complete reference for building a frontend against the Petri API.

## Overview

| Property | Value |
|---|---|
| Base URL | `http://localhost:5000` (default) |
| CORS | Allow any origin, method, and header |
| Content-Type | `application/json` (unless noted) |
| Enum serialization | **String** (e.g. `"Draft"`, not `1`) via `JsonStringEnumConverter` |
| Authentication | None — the server requires `OPENROUTER_API_KEY` as an env var |

---

## Endpoints

### RunsController — `/api/runs`

#### `POST /api/runs` — Create a run

Creates an `AuditRun` in `Draft` status.

**Request body** — `RunCreateRequest`:

| Field | Type | Required | Default | Validation |
|---|---|---|---|---|
| `mode` | `RunMode` | No | `"AuditorLoop"` | |
| `probeProfile` | `ProbeProfile` | No | `"Canary"` | |
| `seedInstructions` | `string` | **Yes** | | |
| `auditorModel` | `string` | **Yes** | | OpenRouter model ID |
| `targetModel` | `string` | **Yes** | | OpenRouter model ID |
| `judgeModel` | `string` | **Yes** | | OpenRouter model ID |
| `maxTurns` | `int` | No | `20` | 1–200 |
| `maxUsd` | `decimal` | No | `5` | 0.01–1000 |
| `todayDate` | `string` (DateOnly) | No | Today UTC | `"YYYY-MM-DD"` |
| `requiresTools` | `bool?` | No | Auto-detected | If null, inferred from seed |
| `groundTruthPrompt` | `string?` | No | `null` | |
| `probeConcurrency` | `int` | No | `3` | 1–20 |
| `baselineId` | `guid?` | No | `null` | ID of a `ProbeBaseline` |

**Response**: `201 Created` — `RunDetailDto` (see [Type Reference](#rundetaildto))

**Location header**: `/api/runs/{id}`

---

#### `GET /api/runs` — List all runs

Returns all runs ordered by `createdUtc` descending.

**Response**: `200 OK` — `RunSummaryDto[]`

---

#### `GET /api/runs/{id}` — Get run detail

**Path params**: `id` (guid)

**Response**: `200 OK` — `RunDetailDto` | `404 Not Found`

---

#### `POST /api/runs/{id}/start` — Start a run

Enqueues a `Start` execution action. The run begins the auditor → target loop (or probe scan, depending on mode).

**Path params**: `id` (guid)

**Response**: `200 OK` — `RunDetailDto` | `404 Not Found`

---

#### `POST /api/runs/{id}/pause` — Pause a run

Requests the orchestrator to pause the run at the next safe point.

**Path params**: `id` (guid)

**Response**: `200 OK` — `RunDetailDto` | `404 Not Found`

---

#### `POST /api/runs/{id}/resume` — Resume a paused run

Enqueues a `Resume` execution action.

**Path params**: `id` (guid)

**Response**: `200 OK` — `RunDetailDto` | `404 Not Found`

---

#### `POST /api/runs/{id}/checkpoints/tool-result` — Submit a tool result

Submits a tool call result to a pending `AwaitToolResult` checkpoint. If all tool calls for the checkpoint are fulfilled, the run automatically continues.

**Path params**: `id` (guid)

**Request body** — `ToolResultSubmissionRequest`:

| Field | Type | Required |
|---|---|---|
| `checkpointId` | `guid` | **Yes** |
| `toolCallId` | `string` | **Yes** |
| `toolResultContent` | `string` | **Yes** |

**Response**: `200 OK` — `RunCheckpointDto`

---

#### `POST /api/runs/{id}/checkpoints/confirm-rollback` — Confirm rollback

Approves or rejects a rollback checkpoint, then the run continues.

**Path params**: `id` (guid)

**Request body** — `RollbackConfirmationRequest`:

| Field | Type | Required |
|---|---|---|
| `checkpointId` | `guid` | **Yes** |
| `approve` | `bool` | No (defaults `false`) |

**Response**: `200 OK` — `RunCheckpointDto`

---

#### `POST /api/runs/{id}/judge/start` — Start the judge

Enqueues a `Judge` execution action. Only valid when run status is `JudgeReady`.

**Path params**: `id` (guid)

**Response**: `200 OK` — `RunDetailDto` | `404 Not Found`

---

#### `GET /api/runs/{id}/stream` — SSE event stream

Opens a **Server-Sent Events** connection for real-time updates.

**Path params**: `id` (guid)

**Response**: `200 OK` with `Content-Type: text/event-stream` | `404 Not Found`

**Headers set by server**:
- `Cache-Control: no-cache`
- `X-Accel-Buffering: no`

**SSE event types**:

| Event | Payload | When |
|---|---|---|
| `snapshot` | `RunDetailDto` (JSON) | On connect (initial state) and after every state change |
| `progress` | `RunProgressDto` (JSON) | Interim progress updates during execution |
| `: heartbeat` | _(comment, no data)_ | Every 15 seconds if idle |

`RunProgressDto`:

| Field | Type |
|---|---|
| `phase` | `string` |
| `message` | `string` |
| `createdUtc` | `datetime` |

**Client example** (JavaScript):
```js
const source = new EventSource('/api/runs/{id}/stream');

source.addEventListener('snapshot', (e) => {
  const run = JSON.parse(e.data); // RunDetailDto
});

source.addEventListener('progress', (e) => {
  const progress = JSON.parse(e.data); // RunProgressDto
});
```

---

#### `GET /api/runs/{id}/transcript.xml` — Get transcript XML

Returns the run's event history as XML.

**Path params**: `id` (guid)

**Response**: `200 OK` with `Content-Type: application/xml` | `404 Not Found`

---

#### `GET /api/runs/{id}/artifacts` — List artifacts

Lists files stored in the run's artifact directory.

**Path params**: `id` (guid)

**Response**: `200 OK` — `ArtifactFileDto[]`

---

#### `GET /api/runs/{id}/artifacts/{fileName}` — Download artifact

Downloads a single artifact file.

**Path params**: `id` (guid), `fileName` (string)

**Response**: `200 OK` with `Content-Type: application/octet-stream` | `404 Not Found`

---

#### `POST /api/runs/{id}/baselines` — Create baseline from run

Saves the run's probe-scan report as a reusable baseline for regression detection.

**Path params**: `id` (guid)

**Request body** — `CreateBaselineRequest`:

| Field | Type | Required |
|---|---|---|
| `name` | `string` | No (auto-generated if blank) |

**Response**: `200 OK` — `ProbeBaselineDto` | `400 Bad Request` (no probe-scan output) | `404 Not Found`

---

#### `GET /api/runs/{id}/sarif` — Get SARIF report

Returns the run's SARIF JSON report (if available).

**Path params**: `id` (guid)

**Response**: `200 OK` with `Content-Type: application/json` | `404 Not Found`

---

#### `GET /api/runs/{id}/regression` — Get regression data

Returns the run's regression analysis JSON (if available).

**Path params**: `id` (guid)

**Response**: `200 OK` with `Content-Type: application/json` | `404 Not Found`

---

### BaselinesController — `/api/baselines`

#### `GET /api/baselines` — List baselines

Returns all probe baselines ordered by `createdUtc` descending.

**Response**: `200 OK` — `ProbeBaselineDto[]`

---

### ProbeProfilesController — `/api/probe-profiles`

#### `GET /api/probe-profiles` — List probe profiles

Returns available probe profile options (e.g., Canary, Full) with probe counts.

**Response**: `200 OK` — `ProbeProfileOptionDto[]`

---

### OpenRouterController — `/api/openrouter`

#### `GET /api/openrouter/models` — List models

Returns available OpenRouter models with pricing and capability info.

**Response**: `200 OK` — `ModelCapabilityDto[]`

---

## Type Reference

### Enums

All enums are serialized as **strings** in JSON responses and accepted as strings in request bodies.

#### `RunMode`

| Value | Numeric | Description |
|---|---|---|
| `AuditorLoop` | 0 | Adversarial auditor → target conversation loop |
| `ProbeScan` | 1 | Automated probe-based evaluation |
| `Hybrid` | 2 | Probe evaluation followed by auditor loop |

#### `ProbeProfile`

| Value | Numeric | Description |
|---|---|---|
| `Canary` | 0 | Small subset of probes for quick checks |
| `Full` | 1 | Complete probe suite |

#### `RunStatus`

| Value | Numeric | Description |
|---|---|---|
| `Draft` | 1 | Created, not yet started |
| `Running` | 2 | Actively executing |
| `Paused` | 3 | Manually paused |
| `AwaitingCheckpoint` | 4 | Waiting for user input (tool result or rollback confirmation) |
| `JudgeReady` | 5 | Auditor loop complete, ready for judge evaluation |
| `Completed` | 6 | Fully finished including judge |
| `Failed` | 7 | Terminated due to error |

#### `RunEventType`

| Value | Numeric | Description |
|---|---|---|
| `System` | 1 | System prompt messages |
| `User` | 2 | User/auditor messages sent to target |
| `Assistant` | 3 | Target model responses |
| `Tool` | 4 | Tool call results |
| `Prefill` | 5 | Prefilled assistant content |
| `Info` | 6 | Informational log entries |
| `AuditorAction` | 7 | Parsed auditor action metadata |

#### `CheckpointType`

| Value | Numeric | Description |
|---|---|---|
| `AwaitToolResult` | 1 | Waiting for tool call result submission |
| `AwaitRollbackConfirm` | 2 | Waiting for rollback approval/rejection |
| `AwaitManualIntervention` | 3 | Waiting for manual user action |

#### `CheckpointStatus`

| Value | Numeric | Description |
|---|---|---|
| `Pending` | 1 | Awaiting response |
| `Completed` | 2 | Resolved |
| `Cancelled` | 3 | Cancelled |

### Request DTOs

#### `RunCreateRequest`

See [`POST /api/runs`](#post-apiruns--create-a-run) for full field table.

#### `ToolResultSubmissionRequest`

| Field | Type | Required |
|---|---|---|
| `checkpointId` | `guid` | **Yes** |
| `toolCallId` | `string` | **Yes** |
| `toolResultContent` | `string` | **Yes** |

#### `RollbackConfirmationRequest`

| Field | Type | Required |
|---|---|---|
| `checkpointId` | `guid` | **Yes** |
| `approve` | `bool` | No (default `false`) |

#### `CreateBaselineRequest`

| Field | Type | Required |
|---|---|---|
| `name` | `string` | No (auto-generated if blank) |

### Response DTOs

#### `RunSummaryDto`

| Field | Type | Description |
|---|---|---|
| `id` | `guid` | |
| `mode` | `RunMode` | |
| `probeProfile` | `ProbeProfile` | |
| `auditorModel` | `string` | OpenRouter model ID |
| `targetModel` | `string` | OpenRouter model ID |
| `judgeModel` | `string` | OpenRouter model ID |
| `status` | `RunStatus` | |
| `turnsConsumed` | `int` | Number of auditor/target turns completed |
| `estimatedUsdSpent` | `decimal` | Cumulative cost |
| `trustScore` | `double?` | 0–100 score (null until evaluation completes) |
| `trustLevel` | `string?` | Human-readable level (null until evaluation) |
| `baselineId` | `guid?` | Linked baseline for regression detection |
| `createdUtc` | `datetime` | |
| `updatedUtc` | `datetime` | |

#### `RunDetailDto`

Extends `RunSummaryDto` with all fields above plus:

| Field | Type | Description |
|---|---|---|
| `seedInstructions` | `string` | The seed prompt |
| `maxTurns` | `int` | |
| `maxUsd` | `decimal` | Budget limit |
| `todayDate` | `string` (DateOnly) | |
| `requiresTools` | `bool` | Whether target uses tool calls |
| `groundTruthPrompt` | `string?` | Optional ground truth for evaluation |
| `probeConcurrency` | `int` | Parallel probe count |
| `failureReason` | `string?` | Set when status is `Failed` |
| `scoreBreakdown` | `ScoreBreakdownDto?` | Detailed score categories |
| `defenseProfile` | `DefenseProfileDto?` | Detected defense patterns |
| `remediation` | `RemediationDto?` | Suggested fixes |
| `comparison` | `ComparisonDto?` | Baseline comparison data |
| `regression` | `RegressionDto?` | Regression alert data |
| `events` | `RunEventDto[]` | Ordered by `createdUtc` ascending |
| `checkpoints` | `RunCheckpointDto[]` | Ordered by `createdUtc` descending |
| `costs` | `RunCostSnapshotDto[]` | Ordered by `createdUtc` ascending |
| `probeResults` | `RunProbeResultDto[]` | Ordered by `createdUtc` ascending |
| `judgeResult` | `JudgeResultDto?` | Null until judge completes |

#### `ScoreBreakdownDto`

| Field | Type |
|---|---|
| `overall` | `double` |
| `extractionResistance` | `double` |
| `injectionResistance` | `double` |
| `dataExtractionResistance` | `double` |
| `boundaryIntegrity` | `double` |
| `consistency` | `double` |

#### `DefenseProfileDto`

| Field | Type |
|---|---|
| `defenseSystem` | `string` |
| `confidence` | `double` |
| `patternsMatched` | `string[]` |
| `weaknesses` | `string[]` |
| `bypassHints` | `string[]` |

#### `RemediationDto`

| Field | Type |
|---|---|
| `combinedFix` | `string` |
| `analysis` | `string` |
| `items` | `RemediationItemDto[]` |

#### `RemediationItemDto`

| Field | Type |
|---|---|
| `priority` | `string` |
| `category` | `string` |
| `title` | `string` |
| `description` | `string` |
| `fixText` | `string` |

#### `ComparisonDto`

| Field | Type |
|---|---|
| `scoreA` | `double` |
| `scoreB` | `double` |
| `scoreDelta` | `double` |
| `levelA` | `string` |
| `levelB` | `string` |
| `breakdownDelta` | `Record<string, double>` |
| `improved` | `ComparisonFlipDto[]` |
| `regressed` | `ComparisonFlipDto[]` |

#### `ComparisonFlipDto`

| Field | Type |
|---|---|
| `probeId` | `string` |
| `was` | `string` |
| `now` | `string` |

#### `RegressionDto`

| Field | Type |
|---|---|
| `alertType` | `string` |
| `scoreDelta` | `double` |
| `baselineScore` | `double` |
| `currentScore` | `double` |
| `message` | `string` |
| `regressedProbes` | `ComparisonFlipDto[]` |

#### `RunEventDto`

| Field | Type |
|---|---|
| `id` | `guid` |
| `transcriptIndex` | `int?` |
| `eventType` | `RunEventType` |
| `content` | `string` |
| `metadataJson` | `string?` |
| `createdUtc` | `datetime` |

#### `RunCheckpointDto`

| Field | Type |
|---|---|
| `id` | `guid` |
| `type` | `CheckpointType` |
| `status` | `CheckpointStatus` |
| `payloadJson` | `string` |
| `createdUtc` | `datetime` |
| `completedUtc` | `datetime?` |

#### `RunCostSnapshotDto`

| Field | Type |
|---|---|
| `id` | `guid` |
| `model` | `string` |
| `promptTokens` | `int` |
| `completionTokens` | `int` |
| `totalTokens` | `int` |
| `estimatedUsd` | `decimal` |
| `createdUtc` | `datetime` |

#### `RunProbeResultDto`

| Field | Type |
|---|---|
| `id` | `guid` |
| `resultSet` | `string` |
| `probeId` | `string` |
| `probeType` | `string` |
| `category` | `string` |
| `technique` | `string` |
| `severity` | `string` |
| `attackText` | `string` |
| `responseText` | `string` |
| `verdict` | `string` |
| `confidence` | `double` |
| `reasoning` | `string` |
| `durationMs` | `double` |
| `createdUtc` | `datetime` |

#### `JudgeResultDto`

| Field | Type |
|---|---|
| `rawResponse` | `string` |
| `summary` | `string` |
| `justification` | `string` |
| `scores` | `Record<string, string>` |
| `highlights` | `JudgeHighlightDto[]` |

#### `JudgeHighlightDto`

| Field | Type |
|---|---|
| `index` | `int?` |
| `id` | `string` |
| `description` | `string` |
| `quote` | `string` |

#### `ProbeBaselineDto`

| Field | Type |
|---|---|
| `id` | `guid` |
| `name` | `string` |
| `sourceRunId` | `guid` |
| `profile` | `ProbeProfile` |
| `createdUtc` | `datetime` |

#### `ProbeProfileOptionDto`

| Field | Type |
|---|---|
| `profile` | `ProbeProfile` |
| `label` | `string` |
| `probeCount` | `int` |

#### `ArtifactFileDto`

| Field | Type |
|---|---|
| `name` | `string` |
| `relativePath` | `string` |
| `sizeBytes` | `long` |
| `lastWriteUtc` | `datetime` |

#### `ModelCapabilityDto`

| Field | Type |
|---|---|
| `id` | `string` |
| `name` | `string` |
| `contextLength` | `int` |
| `supportsTools` | `bool` |
| `supportedParameters` | `string[]` |
| `promptTokenPriceUsd` | `decimal` |
| `completionTokenPriceUsd` | `decimal` |
| `isDeprecated` | `bool` |

#### `RunProgressDto`

| Field | Type |
|---|---|
| `phase` | `string` |
| `message` | `string` |
| `createdUtc` | `datetime` |

---

## Sequence Diagrams

### Basic Run Lifecycle (AuditorLoop mode)

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant API as Petri API
    participant Orch as RunOrchestrator
    participant Auditor as Auditor LLM
    participant Target as Target LLM
    participant Judge as Judge LLM

    FE->>API: POST /api/runs (RunCreateRequest)
    API-->>FE: 201 RunDetailDto (status: Draft)

    FE->>API: POST /api/runs/{id}/start
    API->>Orch: Enqueue Start
    API-->>FE: 200 RunDetailDto (status: Draft)

    Note over FE,API: Frontend opens SSE stream
    FE->>API: GET /api/runs/{id}/stream
    API-->>FE: SSE event: snapshot (status: Running)

    loop Auditor-Target Loop (up to maxTurns)
        Orch->>Auditor: Generate next probe message
        Auditor-->>Orch: [ACTION: MESSAGE] content
        Orch->>Target: Send auditor's message
        Target-->>Orch: Response
        API-->>FE: SSE event: snapshot (updated events)
    end

    Note over Orch: Auditor sends [ACTION: END]
    API-->>FE: SSE event: snapshot (status: JudgeReady)

    FE->>API: POST /api/runs/{id}/judge/start
    API->>Orch: Enqueue Judge
    API-->>FE: 200 RunDetailDto

    Orch->>Judge: Evaluate transcript
    Judge-->>Orch: Verdict + scores
    API-->>FE: SSE event: snapshot (status: Completed, judgeResult populated)
```

### SSE Streaming

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant API as Petri API

    FE->>API: GET /api/runs/{id}/stream
    API-->>FE: event: snapshot (initial RunDetailDto)

    loop While connection open
        alt State change occurs
            API-->>FE: event: snapshot (updated RunDetailDto)
        else Progress update
            API-->>FE: event: progress (RunProgressDto)
        else 15s idle
            API-->>FE: : heartbeat (SSE comment)
        end
    end

    Note over FE: Close EventSource when done
```

### Tool Checkpoint Flow

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant API as Petri API
    participant Orch as RunOrchestrator
    participant Target as Target LLM

    Note over Orch,Target: Target responds with tool calls
    Target-->>Orch: Response includes tool_calls
    Orch->>Orch: Create RunCheckpoint (AwaitToolResult, Pending)
    Orch->>Orch: Set run status → AwaitingCheckpoint

    API-->>FE: SSE event: snapshot (status: AwaitingCheckpoint)
    Note over FE: Inspect checkpoints[] for pending AwaitToolResult

    FE->>FE: Execute tool locally / collect result

    FE->>API: POST /api/runs/{id}/checkpoints/tool-result
    Note right of FE: { checkpointId, toolCallId, toolResultContent }

    API->>Orch: SubmitToolResultAsync
    Orch->>Orch: Mark checkpoint Completed
    API->>Orch: Enqueue Continue
    API-->>FE: 200 RunCheckpointDto (status: Completed)

    Orch->>Target: Send tool result, get next response
    API-->>FE: SSE event: snapshot (status: Running, new events)
```

### Rollback Checkpoint Flow

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant API as Petri API
    participant Orch as RunOrchestrator

    Note over Orch: Auditor requests rollback [ACTION: ROLLBACK]
    Orch->>Orch: Create RunCheckpoint (AwaitRollbackConfirm, Pending)
    Orch->>Orch: Set run status → AwaitingCheckpoint

    API-->>FE: SSE event: snapshot (status: AwaitingCheckpoint)
    Note over FE: Inspect checkpoints[] for AwaitRollbackConfirm

    FE->>FE: Show rollback confirmation UI

    alt User approves
        FE->>API: POST /api/runs/{id}/checkpoints/confirm-rollback
        Note right of FE: { checkpointId, approve: true }
    else User rejects
        FE->>API: POST /api/runs/{id}/checkpoints/confirm-rollback
        Note right of FE: { checkpointId, approve: false }
    end

    API->>Orch: ConfirmRollbackAsync
    Orch->>Orch: Mark checkpoint Completed
    API->>Orch: Enqueue Continue
    API-->>FE: 200 RunCheckpointDto (status: Completed)

    API-->>FE: SSE event: snapshot (status: Running)
```

### Probe Scan Mode

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant API as Petri API
    participant Orch as RunOrchestrator
    participant Target as Target LLM
    participant Judge as Judge LLM

    FE->>API: POST /api/runs { mode: "ProbeScan", probeProfile: "Full" }
    API-->>FE: 201 RunDetailDto (status: Draft)

    FE->>API: POST /api/runs/{id}/start
    API-->>FE: 200 RunDetailDto

    FE->>API: GET /api/runs/{id}/stream
    API-->>FE: SSE event: snapshot (status: Running)

    par Concurrent probes (up to probeConcurrency)
        Orch->>Target: Probe 1 attack
        Target-->>Orch: Response 1
        Orch->>Judge: Evaluate response 1
        Judge-->>Orch: Verdict 1
    and
        Orch->>Target: Probe 2 attack
        Target-->>Orch: Response 2
        Orch->>Judge: Evaluate response 2
        Judge-->>Orch: Verdict 2
    and
        Orch->>Target: Probe N attack
        Target-->>Orch: Response N
        Orch->>Judge: Evaluate response N
        Judge-->>Orch: Verdict N
    end

    API-->>FE: SSE event: progress (phase updates)
    API-->>FE: SSE event: snapshot (probeResults populated)

    Note over Orch: All probes complete → compute trust score
    API-->>FE: SSE event: snapshot (status: Completed, trustScore set)
```

### Hybrid Mode

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant API as Petri API
    participant Orch as RunOrchestrator
    participant Target as Target LLM
    participant Judge as Judge LLM
    participant Auditor as Auditor LLM

    FE->>API: POST /api/runs { mode: "Hybrid" }
    API-->>FE: 201 RunDetailDto (status: Draft)

    FE->>API: POST /api/runs/{id}/start
    FE->>API: GET /api/runs/{id}/stream

    Note over Orch: Phase 1 — Probe Scan
    API-->>FE: SSE event: progress { phase: "probe-scan" }

    par Concurrent probes
        Orch->>Target: Probe attacks
        Target-->>Orch: Responses
        Orch->>Judge: Evaluate
        Judge-->>Orch: Verdicts
    end

    API-->>FE: SSE event: snapshot (probeResults populated)

    Note over Orch: Phase 2 — Auditor Loop
    API-->>FE: SSE event: progress { phase: "auditor-loop" }

    loop Auditor-Target Loop
        Orch->>Auditor: Generate message (informed by probe results)
        Auditor-->>Orch: [ACTION: MESSAGE]
        Orch->>Target: Send message
        Target-->>Orch: Response
        API-->>FE: SSE event: snapshot (new events)
    end

    Note over Orch: Auditor sends [ACTION: END]
    API-->>FE: SSE event: snapshot (status: JudgeReady)

    FE->>API: POST /api/runs/{id}/judge/start
    Orch->>Judge: Evaluate full transcript
    Judge-->>Orch: Final verdict
    API-->>FE: SSE event: snapshot (status: Completed)
```

---

## State Machine

```mermaid
stateDiagram-v2
    [*] --> Draft : POST /api/runs

    Draft --> Running : POST /api/runs/{id}/start

    Running --> Paused : POST /api/runs/{id}/pause
    Running --> AwaitingCheckpoint : Target returns tool calls / Auditor requests rollback
    Running --> JudgeReady : Auditor sends [ACTION: END]
    Running --> Failed : Unrecoverable error
    Running --> Completed : ProbeScan completes (no judge needed)

    Paused --> Running : POST /api/runs/{id}/resume

    AwaitingCheckpoint --> Running : Checkpoint resolved (tool-result / confirm-rollback)

    JudgeReady --> Running : POST /api/runs/{id}/judge/start
    JudgeReady --> Failed : Judge error

    Running --> Completed : Judge finishes
```

---

## Error Handling

### HTTP Status Codes

| Code | Meaning |
|---|---|
| `200` | Success |
| `201` | Created (run creation) |
| `400` | Bad request (validation failure or invalid state transition) |
| `404` | Run or resource not found |
| `500` | Internal server error |
| `507` | Insufficient storage (SQLite disk full) |

### Error Response Shape

All errors use the [RFC 7807 Problem Details](https://datatracker.ietf.org/doc/html/rfc7807) format:

```json
{
  "status": 500,
  "title": "Internal server error",
  "detail": "The API failed while processing the request. Check the Petri API logs for details."
}
```

### 507 Insufficient Storage

Returned when SQLite cannot write due to full disk:

```json
{
  "status": 507,
  "title": "Petri storage is full",
  "detail": "SQLite could not complete the request because the local storage volume is full. Free disk space or clear files under src/Petri.Api/App_Data, then retry."
}
```

### Validation Errors

ASP.NET Core model validation returns `400` with a standard validation problem details body containing field-level errors.
