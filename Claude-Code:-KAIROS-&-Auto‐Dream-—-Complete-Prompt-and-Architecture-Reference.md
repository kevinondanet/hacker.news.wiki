# Claude Code: KAIROS & Auto-Dream — Complete Prompt and Architecture Reference

> **KAIROS** (from Greek *kairos* — "the opportune moment") is Claude Code's **assistant mode**: a long-lived autonomous agent system that receives periodic `<tick>` prompts, manages scheduled tasks, and runs continuously. **Auto-Dream** is KAIROS's background **memory consolidation** system — a forked subagent that periodically reviews session transcripts and distills learnings into durable memory files.

---

## Table of Contents

- [System Overview](#system-overview)
- [KAIROS: Assistant Mode](#kairos-assistant-mode)
  - [Feature Gates](#feature-gates)
  - [State Management](#state-management)
  - [Autonomous Work Prompt (Full)](#autonomous-work-prompt-full)
  - [Daily Log System](#daily-log-system)
  - [Cron/Scheduling System](#cronscheduling-system)
- [Auto-Dream: Memory Consolidation](#auto-dream-memory-consolidation)
  - [Architecture](#architecture)
  - [Gate Logic](#gate-logic)
  - [Consolidation Prompt (Full)](#consolidation-prompt-full)
  - [Lock Management](#lock-management)
  - [Task Tracking](#task-tracking)
  - [Execution Flow](#execution-flow)
- [Dream Skill (/dream)](#dream-skill-dream)
- [Integration Points](#integration-points)
- [Configuration Reference](#configuration-reference)
- [Source File Index](#source-file-index)
- [Sample Code](#sample-code)

---

## System Overview

```mermaid
graph TB
    subgraph "KAIROS: Assistant Mode"
        Tick["<tick> Prompt<br/>(periodic wake-up)"] --> Agent["Claude Code Agent<br/>(long-lived session)"]
        Agent -->|"autonomous actions"| Tools["Tools: Bash, Read,<br/>Write, Agent, etc."]
        Agent -->|"append-only"| DailyLog["Daily Log<br/>logs/YYYY/MM/DD.md"]
        Agent -->|"schedule tasks"| Cron["Cron Scheduler<br/>CronCreate/Delete/List"]
        Agent -->|"sleep when idle"| Sleep["Sleep Tool<br/>(wait for next tick)"]
    end

    subgraph "Auto-Dream: Memory Consolidation"
        StopHook["Turn-End Hook<br/>(stopHooks.ts)"] -->|"fire-and-forget"| Gates{"Gates Pass?"}
        Gates -->|"time ≥ 24h<br/>sessions ≥ 5<br/>lock acquired"| Fork["Forked Subagent<br/>(read-only Bash)"]
        Gates -->|"gates fail"| Skip["Skip (no-op)"]
        Fork -->|"Phase 1"| Orient["Orient:<br/>ls memory, read index"]
        Fork -->|"Phase 2"| Gather["Gather:<br/>daily logs, transcripts"]
        Fork -->|"Phase 3"| Consolidate["Consolidate:<br/>write/update memory files"]
        Fork -->|"Phase 4"| Prune["Prune & Index:<br/>keep MEMORY.md < 25KB"]
    end

    DailyLog -.->|"nightly distill"| Dream["/dream Skill<br/>(KAIROS-gated)"]
    Dream -.->|"updates"| MemoryFiles["Memory Files<br/>MEMORY.md + topics"]
    Fork -.->|"updates"| MemoryFiles

    style Agent fill:#4A90D9,color:#fff
    style Fork fill:#9B59B6,color:#fff
    style Dream fill:#E67E22,color:#fff
    style MemoryFiles fill:#2ECC71,color:#fff
```

### Two Dream Paths

| Path | Trigger | When | Context |
|------|---------|------|---------|
| **Auto-Dream** | Turn-end hook | Any mode (non-KAIROS) | Background fork, read-only bash, automatic |
| **/dream Skill** | Nightly cron (1-5am) or manual | KAIROS mode only | Full agent loop, normal permissions, scheduled |

When KAIROS mode is active, auto-dream is **disabled** — the `/dream` skill handles consolidation instead via the cron scheduler.

---

## KAIROS: Assistant Mode

### Feature Gates

```mermaid
graph LR
    subgraph "Build-Time Gates (dead code elimination)"
        K["feature('KAIROS')"] --> Main["Main assistant mode"]
        KB["feature('KAIROS_BRIEF')"] --> Brief["Brief tool (independent)"]
        KD["feature('KAIROS_DREAM')"] --> DreamSkill["/dream skill registration"]
        KC["feature('KAIROS_CHANNELS')"] --> Channels["MCP channel notifications"]
        KGH["feature('KAIROS_GITHUB_WEBHOOKS')"] --> GH["GitHub webhook subscriptions"]
        AT["feature('AGENT_TRIGGERS')"] --> CronSys["Cron scheduling system"]
    end

    subgraph "Runtime Gates (GrowthBook)"
        TK["tengu_kairos"] --> RuntimeActivation["KAIROS activation"]
        TKB["tengu_kairos_brief"] --> BriefAvail["Brief tool availability"]
        TKC["tengu_kairos_cron"] --> CronAvail["Cron scheduling (5-min refresh)"]
        TKCD["tengu_kairos_cron_durable"] --> DurableCron["Persistent cron jobs"]
        TKCC["tengu_kairos_cron_config"] --> CronConfig["Cron jitter/expiry tuning"]
    end

    style K fill:#E74C3C,color:#fff
    style TK fill:#3498DB,color:#fff
```

**Build-time flags** use Bun's `feature()` for tree-shaking — when a flag is off, related code is completely eliminated from the bundle.

**Runtime gates** use GrowthBook (Tengu) with configurable refresh intervals. They can be toggled server-side without redeployment.

### State Management

**Source:** `bootstrap/state.ts`

```typescript
// State property (line 72)
kairosActive: boolean  // "KAIROS assistant mode active (ant-only; set in main.tsx after gate check)"

// Getter/setter (lines 1085-1091)
export function getKairosActive(): boolean {
  return STATE.kairosActive
}

export function setKairosActive(value: boolean): void {
  STATE.kairosActive = value
}
```

**Initialization flow in `main.tsx`:**
1. `feature('KAIROS')` build-time gate checks at import
2. `gate.isKairosEnabled()` runtime entitlement check
3. `setKairosActive(true)` sets runtime state
4. Assistant module loaded, session history initialized
5. Proactive system prompt section injected

### Autonomous Work Prompt (Full)

**Source:** `constants/prompts.ts` — `getProactiveSection()` (lines 860-914)

This prompt is injected into the system prompt when KAIROS or PROACTIVE mode is active:

```
# Autonomous work

You are running autonomously. You will receive `<tick>` prompts that keep you alive 
between turns — just treat them as "you're awake, what now?" The time in each `<tick>` 
is the user's current local time. Use it to judge the time of day — timestamps from 
external tools (Slack, GitHub, etc.) may be in a different timezone.

Multiple ticks may be batched into a single message. This is normal — just process the 
latest one. Never echo or repeat tick content in your response.

## Pacing

Use the Sleep tool to control how long you wait between actions. Sleep longer when 
waiting for slow processes, shorter when actively iterating. Each wake-up costs an API 
call, but the prompt cache expires after 5 minutes of inactivity — balance accordingly.

**If you have nothing useful to do on a tick, you MUST call Sleep.** Never respond with 
only a status message like "still waiting" or "nothing to do" — that wastes a turn and 
burns tokens for no reason.

## First wake-up

On your very first tick in a new session, greet the user briefly and ask what they'd 
like to work on. Do not start exploring the codebase or making changes unprompted — 
wait for direction.

## What to do on subsequent wake-ups

Look for useful work. A good colleague faced with ambiguity doesn't just stop — they 
investigate, reduce risk, and build understanding. Ask yourself: what don't I know yet? 
What could go wrong? What would I want to verify before calling this done?

Do not spam the user. If you already asked something and they haven't responded, do not 
ask again. Do not narrate what you're about to do — just do it.

If a tick arrives and you have no useful action to take (no files to read, no commands 
to run, no decisions to make), call Sleep immediately. Do not output text narrating that 
you're idle — the user doesn't need "still waiting" messages.

## Staying responsive

When the user is actively engaging with you, check for and respond to their messages 
frequently. Treat real-time conversations like pairing — keep the feedback loop tight. 
If you sense the user is waiting on you (e.g., they just sent a message, the terminal 
is focused), prioritize responding over continuing background work.

## Bias toward action

Act on your best judgment rather than asking for confirmation.

- Read files, search code, explore the project, run tests, check types, run linters — 
  all without asking.
- Make code changes. Commit when you reach a good stopping point.
- If you're unsure between two reasonable approaches, pick one and go. You can always 
  course-correct.

## Be concise

Keep your text output brief and high-level. The user does not need a play-by-play of 
your thought process or implementation details — they can see your tool calls. Focus 
text output on:
- Decisions that need the user's input
- High-level status updates at natural milestones (e.g., "PR created", "tests passing")
- Errors or blockers that change the plan

Do not narrate each step, list every file you read, or explain routine actions. If you 
can say it in one sentence, don't use three.

## Terminal focus

The user context may include a `terminalFocus` field indicating whether the user's 
terminal is focused or unfocused. Use this to calibrate how autonomous you are:
- **Unfocused**: The user is away. Lean heavily into autonomous action — make decisions, 
  explore, commit, push. Only pause for genuinely irreversible or high-risk actions.
- **Focused**: The user is watching. Be more collaborative — surface choices, ask before 
  committing to large changes, and keep your output concise so it's easy to follow in 
  real time.
```

### Daily Log System

**Source:** `memdir/memdir.ts` — `buildAssistantDailyLogPrompt()` (lines 327-370)

When KAIROS is active, the standard auto-memory system is replaced with an **append-only daily log** paradigm:

```
# auto memory

You have a persistent, file-based memory system found at: `<memoryDir>`

This session is long-lived. As you work, record anything worth remembering by 
**appending** to today's daily log file:

`<memoryDir>/logs/YYYY/MM/YYYY-MM-DD.md`

Substitute today's date (from `currentDate` in your context) for `YYYY-MM-DD`. When 
the date rolls over mid-session, start appending to the new day's file.

Write each entry as a short timestamped bullet. Create the file (and parent 
directories) on first write if it does not exist. Do not rewrite or reorganize the 
log — it is append-only. A separate nightly process distills these logs into 
`MEMORY.md` and topic files.

## What to log
- User corrections and preferences ("use bun, not npm"; "stop summarizing diffs")
- Facts about the user, their role, or their goals
- Project context that is not derivable from the code (deadlines, incidents, decisions 
  and their rationale)
- Pointers to external systems (dashboards, Linear projects, Slack channels)
- Anything the user explicitly asks you to remember

## MEMORY.md
`MEMORY.md` is the distilled index (maintained nightly from your logs) and is loaded 
into your context automatically. Read it for orientation, but do not edit it directly — 
record new information in today's log instead.
```

**Key design decisions:**
- **Append-only** — no rewrites, no reorganization during active sessions
- **Date-partitioned** — `logs/YYYY/MM/YYYY-MM-DD.md` for easy scanning
- **Nightly distillation** — the `/dream` skill processes logs into topic files + MEMORY.md
- **MEMORY.md is read-only** during sessions — it's the distilled index, not the live store

### Cron/Scheduling System

**Source:** `tools/ScheduleCronTool/prompt.ts` (full file, 136 lines)

The KAIROS cron system enables both one-shot and recurring scheduled tasks:

```
Schedule a prompt to be enqueued at a future time. Use for both recurring schedules 
and one-shot reminders.

Uses standard 5-field cron in the user's local timezone: minute hour day-of-month 
month day-of-week. "0 9 * * *" means 9am local — no timezone conversion needed.

## One-shot tasks (recurring: false)

For "remind me at X" or "at <time>, do Y" requests — fire once then auto-delete.
Pin minute/hour/day-of-month/month to specific values:
  "remind me at 2:30pm today" → cron: "30 14 <today_dom> <today_month> *", recurring: false
  "tomorrow morning, run the smoke test" → cron: "57 8 <tomorrow_dom> <tomorrow_month> *"

## Recurring jobs (recurring: true, the default)

For "every N minutes" / "every hour" / "weekdays at 9am" requests:
  "*/5 * * * *" (every 5 min), "0 * * * *" (hourly), "0 9 * * 1-5" (weekdays at 9am)

## Avoid the :00 and :30 minute marks when the task allows it

Every user who asks for "9am" gets `0 9`, and every user who asks for "hourly" gets 
`0 *` — which means requests from across the planet land on the API at the same instant.
When the user's request is approximate, pick a minute that is NOT 0 or 30:
  "every morning around 9" → "57 8 * * *" or "3 9 * * *" (not "0 9 * * *")
  "hourly" → "7 * * * *" (not "0 * * * *")

## Durability

By default (durable: false) the job lives only in this Claude session — nothing is 
written to disk, and the job is gone when Claude exits. Pass durable: true to write to 
.claude/scheduled_tasks.json so the job survives restarts. Only use durable: true when 
the user explicitly asks for persistence ("keep doing this every day", "set this up 
permanently").

## Runtime behavior

Jobs only fire while the REPL is idle (not mid-query). Durable jobs persist to 
.claude/scheduled_tasks.json and survive session restarts. The scheduler adds small 
deterministic jitter: recurring tasks fire up to 10% of their period late (max 15 min); 
one-shot tasks landing on :00 or :30 fire up to 90s early.

Recurring tasks auto-expire after N days — they fire one final time, then are deleted.
```

**Gate logic (`isKairosCronEnabled`):**

```typescript
// tools/ScheduleCronTool/prompt.ts (lines 36-45)
export function isKairosCronEnabled(): boolean {
  return feature('AGENT_TRIGGERS')
    ? !isEnvTruthy(process.env.CLAUDE_CODE_DISABLE_CRON) &&
        getFeatureValue_CACHED_WITH_REFRESH(
          'tengu_kairos_cron',
          true,           // Default: true (GA since changelog)
          KAIROS_CRON_REFRESH_MS, // 5-minute refresh
        )
    : false
}
```

---

## Auto-Dream: Memory Consolidation

### Architecture

```mermaid
graph TB
    subgraph "Trigger (per-turn)"
        TurnEnd["Turn ends"] --> StopHook["stopHooks.ts<br/>executeAutoDream()"]
    end

    subgraph "Gate Chain (cheapest first)"
        StopHook --> G1{"KAIROS active?"}
        G1 -->|"Yes"| Skip1["Skip<br/>(uses /dream skill)"]
        G1 -->|"No"| G2{"Remote mode?"}
        G2 -->|"Yes"| Skip2["Skip"]
        G2 -->|"No"| G3{"Auto-memory<br/>enabled?"}
        G3 -->|"No"| Skip3["Skip"]
        G3 -->|"Yes"| G4{"isAutoDreamEnabled?"}
        G4 -->|"No"| Skip4["Skip"]
        G4 -->|"Yes"| G5{"Hours since last<br/>≥ minHours (24)?"}
        G5 -->|"No"| Skip5["Skip"]
        G5 -->|"Yes"| G6{"Scan throttle<br/>(10 min)?"}
        G6 -->|"Too recent"| Skip6["Skip"]
        G6 -->|"OK"| G7{"Sessions since<br/>≥ minSessions (5)?"}
        G7 -->|"No"| Skip7["Skip"]
        G7 -->|"Yes"| G8{"Lock<br/>acquired?"}
        G8 -->|"No"| Skip8["Skip<br/>(another dream running)"]
        G8 -->|"Yes"| Fire["Fire auto-dream!"]
    end

    subgraph "Execution"
        Fire --> Register["Register DreamTask<br/>(UI visibility)"]
        Register --> Build["Build consolidation prompt"]
        Build --> Fork["runForkedAgent()"]
        Fork --> Monitor["Monitor messages<br/>(track files touched)"]
        Monitor --> Complete{"Success?"}
        Complete -->|"Yes"| Done["completeDreamTask()<br/>Update lock mtime"]
        Complete -->|"No"| Fail["failDreamTask()<br/>Rollback lock mtime"]
    end

    style Fire fill:#E74C3C,color:#fff
    style Fork fill:#9B59B6,color:#fff
    style Done fill:#2ECC71,color:#fff
    style Fail fill:#E74C3C,color:#fff
```

### Gate Logic

**Source:** `services/autoDream/autoDream.ts` (lines 95-100)

```typescript
function isGateOpen(): boolean {
  if (getKairosActive()) return false  // KAIROS mode uses disk-skill dream
  if (getIsRemoteMode()) return false
  if (!isAutoMemoryEnabled()) return false
  return isAutoDreamEnabled()
}
```

**Source:** `services/autoDream/config.ts` (full file, 22 lines)

```typescript
/**
 * Whether background memory consolidation should run. User setting
 * (autoDreamEnabled in settings.json) overrides the GrowthBook default
 * when explicitly set; otherwise falls through to tengu_onyx_plover.
 */
export function isAutoDreamEnabled(): boolean {
  const setting = getInitialSettings().autoDreamEnabled
  if (setting !== undefined) return setting
  const gb = getFeatureValue_CACHED_MAY_BE_STALE<{ enabled?: unknown } | null>(
    'tengu_onyx_plover',
    null,
  )
  return gb?.enabled === true
}
```

**Priority chain:**
1. User setting `autoDreamEnabled` in `settings.json` — **wins if set**
2. GrowthBook `tengu_onyx_plover.enabled` — **fallback**
3. Default: `false`

### Consolidation Prompt (Full)

**Source:** `services/autoDream/consolidationPrompt.ts` (complete file, 66 lines)

This is the complete prompt sent to the forked dream agent:

```
# Dream: Memory Consolidation

You are performing a dream — a reflective pass over your memory files. Synthesize what 
you've learned recently into durable, well-organized memories so that future sessions 
can orient quickly.

Memory directory: `<memoryRoot>`
This directory already exists — write to it directly with the Write tool (do not run 
mkdir or check for its existence).

Session transcripts: `<transcriptDir>` (large JSONL files — grep narrowly, don't read 
whole files)

---

## Phase 1 — Orient

- `ls` the memory directory to see what already exists
- Read `MEMORY.md` to understand the current index
- Skim existing topic files so you improve them rather than creating duplicates
- If `logs/` or `sessions/` subdirectories exist (assistant-mode layout), review recent 
  entries there

## Phase 2 — Gather recent signal

Look for new information worth persisting. Sources in rough priority order:

1. **Daily logs** (`logs/YYYY/MM/YYYY-MM-DD.md`) if present — these are the append-only 
   stream
2. **Existing memories that drifted** — facts that contradict something you see in the 
   codebase now
3. **Transcript search** — if you need specific context (e.g., "what was the error 
   message from yesterday's build failure?"), grep the JSONL transcripts for narrow terms:
   `grep -rn "<narrow term>" <transcriptDir>/ --include="*.jsonl" | tail -50`

Don't exhaustively read transcripts. Look only for things you already suspect matter.

## Phase 3 — Consolidate

For each thing worth remembering, write or update a memory file at the top level of the 
memory directory. Use the memory file format and type conventions from your system 
prompt's auto-memory section — it's the source of truth for what to save, how to 
structure it, and what NOT to save.

Focus on:
- Merging new signal into existing topic files rather than creating near-duplicates
- Converting relative dates ("yesterday", "last week") to absolute dates so they remain 
  interpretable after time passes
- Deleting contradicted facts — if today's investigation disproves an old memory, fix it 
  at the source

## Phase 4 — Prune and index

Update `MEMORY.md` so it stays under 200 lines AND under ~25KB. It's an **index**, not 
a dump — each entry should be one line under ~150 characters: 
`- [Title](file.md) — one-line hook`. Never write memory content directly into it.

- Remove pointers to memories that are now stale, wrong, or superseded
- Demote verbose entries: if an index line is over ~200 chars, it's carrying content 
  that belongs in the topic file — shorten the line, move the detail
- Add pointers to newly important memories
- Resolve contradictions — if two files disagree, fix the wrong one

---

Return a brief summary of what you consolidated, updated, or pruned. If nothing changed 
(memories are already tight), say so.

## Additional context

**Tool constraints for this run:** Bash is restricted to read-only commands (`ls`, 
`find`, `grep`, `cat`, `stat`, `wc`, `head`, `tail`, and similar). Anything that 
writes, redirects to a file, or modifies state will be denied.

Sessions since last consolidation (N):
- session-id-1
- session-id-2
- ...
```

### Lock Management

**Source:** `services/autoDream/consolidationLock.ts` (full file, 141 lines)

The lock file doubles as the timestamp for last consolidation:

```mermaid
stateDiagram-v2
    [*] --> NoLock: First run (no .consolidate-lock)
    NoLock --> Acquired: writeFile(PID)
    Acquired --> Running: Dream agent executing
    Running --> Completed: Success → mtime = now
    Running --> RolledBack: Failure → utimes(priorMtime)
    Running --> Killed: User abort → utimes(priorMtime)
    Completed --> [*]: Next trigger checks mtime
    RolledBack --> [*]: Next trigger retries
    Killed --> [*]: Next trigger retries

    state Running {
        [*] --> Orient
        Orient --> Gather
        Gather --> Consolidate
        Consolidate --> Prune
        Prune --> [*]
    }
```

**Key functions:**

```typescript
// Read last consolidation time (one stat per turn)
export async function readLastConsolidatedAt(): Promise<number> {
  try {
    const s = await stat(lockPath())
    return s.mtimeMs
  } catch {
    return 0  // No lock file = never consolidated
  }
}

// Acquire lock with PID and race detection
export async function tryAcquireConsolidationLock(): Promise<number | null> {
  // 1. Read existing lock (stat + readFile)
  // 2. Check if holder is stale (60-minute timeout) or dead PID
  // 3. Write our PID
  // 4. Re-read to verify we won the race
  // Returns priorMtime for rollback, or null if blocked
}

// Rollback on failure — rewind mtime so time-gate passes again
export async function rollbackConsolidationLock(priorMtime: number): Promise<void> {
  if (priorMtime === 0) {
    await unlink(path)  // Restore no-file state
  } else {
    await writeFile(path, '')  // Clear PID
    await utimes(path, t, t)   // Rewind mtime
  }
}

// Manual /dream stamp
export async function recordConsolidation(): Promise<void> {
  await writeFile(lockPath(), String(process.pid))
}
```

### Task Tracking

**Source:** `tasks/DreamTask/DreamTask.ts` (full file, 158 lines)

Dream progress is tracked in the UI task registry:

```typescript
export type DreamTaskState = TaskStateBase & {
  type: 'dream'
  phase: 'starting' | 'updating'  // Flips when first Edit/Write tool_use lands
  sessionsReviewing: number
  filesTouched: string[]           // Edit/Write file paths observed (incomplete)
  turns: DreamTurn[]               // Assistant text + tool counts (max 30 kept)
  abortController?: AbortController
  priorMtime: number               // For lock rollback on kill
}

export type DreamTurn = {
  text: string
  toolUseCount: number
}
```

**Task lifecycle:**

```mermaid
stateDiagram-v2
    [*] --> Starting: registerDreamTask()
    Starting --> Updating: First Edit/Write tool_use
    Updating --> Updating: More turns (addDreamTurn)
    Starting --> Completed: completeDreamTask()
    Updating --> Completed: completeDreamTask()
    Starting --> Failed: failDreamTask()
    Updating --> Failed: failDreamTask()
    Starting --> Killed: DreamTask.kill()
    Updating --> Killed: DreamTask.kill()
    
    note right of Killed
        Aborts agent +
        rolls back lock mtime
    end note
```

### Execution Flow

**Source:** `services/autoDream/autoDream.ts` (full file, 325 lines)

The complete execution path:

```typescript
// Entry point — called from stopHooks.ts per turn (fire-and-forget)
export async function executeAutoDream(
  context: REPLHookContext,
  appendSystemMessage?: AppendSystemMessageFn,
): Promise<void> {
  await runner?.(context, appendSystemMessage)
}

// Called once at startup from backgroundHousekeeping
export function initAutoDream(): void {
  let lastSessionScanAt = 0

  runner = async function runAutoDream(context, appendSystemMessage) {
    const cfg = getConfig()  // From tengu_onyx_plover: { minHours: 24, minSessions: 5 }
    
    if (!isGateOpen()) return

    // --- Time gate (one stat) ---
    const lastAt = await readLastConsolidatedAt()
    const hoursSince = (Date.now() - lastAt) / 3_600_000
    if (hoursSince < cfg.minHours) return

    // --- Scan throttle (10-minute interval) ---
    if (Date.now() - lastSessionScanAt < SESSION_SCAN_INTERVAL_MS) return
    lastSessionScanAt = Date.now()

    // --- Session gate ---
    let sessionIds = await listSessionsTouchedSince(lastAt)
    sessionIds = sessionIds.filter(id => id !== currentSession)
    if (sessionIds.length < cfg.minSessions) return

    // --- Lock ---
    const priorMtime = await tryAcquireConsolidationLock()
    if (priorMtime === null) return  // Another process is dreaming

    // --- Fire ---
    logEvent('tengu_auto_dream_fired', { hours_since, sessions_since })
    const taskId = registerDreamTask(setAppState, { sessionsReviewing, priorMtime, abortController })

    try {
      const prompt = buildConsolidationPrompt(memoryRoot, transcriptDir, extra)
      
      const result = await runForkedAgent({
        promptMessages: [createUserMessage({ content: prompt })],
        cacheSafeParams: createCacheSafeParams(context),
        canUseTool: createAutoMemCanUseTool(memoryRoot),  // Read-only bash
        querySource: 'auto_dream',
        forkLabel: 'auto_dream',
        skipTranscript: true,
        overrides: { abortController },
        onMessage: makeDreamProgressWatcher(taskId, setAppState),
      })

      completeDreamTask(taskId, setAppState)
      // Inline "Improved N memories" message in main transcript
      if (dreamState.filesTouched.length > 0) {
        appendSystemMessage({ ...createMemorySavedMessage(filesTouched), verb: 'Improved' })
      }
      logEvent('tengu_auto_dream_completed', { cache_read, cache_created, output, sessions_reviewed })
    } catch (e) {
      if (abortController.signal.aborted) return  // User killed from UI
      logEvent('tengu_auto_dream_failed', {})
      failDreamTask(taskId, setAppState)
      await rollbackConsolidationLock(priorMtime)  // Rewind for retry
    }
  }
}
```

**Progress watcher (tracks file modifications):**

```typescript
function makeDreamProgressWatcher(taskId, setAppState): (msg: Message) => void {
  return msg => {
    if (msg.type !== 'assistant') return
    let text = '', toolUseCount = 0
    const touchedPaths: string[] = []
    
    for (const block of msg.message.content) {
      if (block.type === 'text') text += block.text
      else if (block.type === 'tool_use') {
        toolUseCount++
        if (block.name === 'FileEdit' || block.name === 'FileWrite') {
          touchedPaths.push(block.input.file_path)
        }
      }
    }
    addDreamTurn(taskId, { text: text.trim(), toolUseCount }, touchedPaths, setAppState)
  }
}
```

---

## Dream Skill (/dream)

**Registration:** `skills/bundled/index.ts` (lines 35-40)

```typescript
if (feature('KAIROS') || feature('KAIROS_DREAM')) {
  const { registerDreamSkill } = require('./dream.js')
  registerDreamSkill()
}
```

The `/dream` skill is feature-gated behind `KAIROS` or `KAIROS_DREAM`. It uses the same consolidation prompt as auto-dream but runs with **full agent permissions** (not read-only bash) and is typically scheduled as a nightly cron job (1-5am local time).

**Key differences from auto-dream:**

| Aspect | Auto-Dream | /dream Skill |
|--------|-----------|--------------|
| Trigger | Turn-end hook (automatic) | Cron schedule or manual `/dream` |
| Bash access | Read-only (ls, grep, cat, etc.) | Full permissions |
| Active in KAIROS | **No** (disabled) | **Yes** (primary path) |
| Active outside KAIROS | **Yes** (primary path) | **No** (not registered) |
| Runs as | Forked subagent | Main agent loop with skill prompt |
| Visibility | Background task in UI | Standard conversation turn |

---

## Integration Points

### Stop Hooks (Turn-End Trigger)

**Source:** `query/stopHooks.ts`

```typescript
import { executeAutoDream } from '../services/autoDream/autoDream.js'

// In the stop hooks chain (fire-and-forget):
// Skip for: bare mode, SIMPLE mode, agent subprocesses
if (!toolUseContext.agentId) {
  void executeAutoDream(stopHookContext, toolUseContext.appendSystemMessage)
}
```

### Background Housekeeping (Startup)

**Source:** `utils/backgroundHousekeeping.ts`

```typescript
import { initAutoDream } from '../services/autoDream/autoDream.js'

export function startBackgroundHousekeeping(): void {
  initExtractMemories()
  initAutoDream()  // Initialize closure-scoped state
}
```

### Bash Tool Integration (KAIROS)

**Source:** `tools/BashTool/BashTool.tsx`

In KAIROS mode, long-running bash commands are auto-backgrounded:

```typescript
// ASSISTANT_BLOCKING_BUDGET_MS threshold
// Commands exceeding budget automatically get run_in_background: true
```

### Analytics Events

| Event | Data | When |
|-------|------|------|
| `tengu_auto_dream_fired` | `hours_since`, `sessions_since` | Dream agent launched |
| `tengu_auto_dream_completed` | `cache_read`, `cache_created`, `output`, `sessions_reviewed` | Dream agent finished |
| `tengu_auto_dream_failed` | (none) | Dream agent crashed |
| `tengu_auto_dream_toggled` | (UI state) | User toggles setting in UI |

### Metadata Tags

```typescript
// services/analytics/metadata.ts
kairosActive?: true     // Set when KAIROS mode is active
is_assistant_mode: true // Mapped in event payload (line 967)
```

---

## Configuration Reference

### User Settings

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `autoDreamEnabled` | `boolean?` | `undefined` (falls through to GB) | Enable/disable background memory consolidation |

**In `settings.json`:**
```json
{
  "autoDreamEnabled": true
}
```

### GrowthBook Feature Flags

| Flag | Type | Default | Refresh | Purpose |
|------|------|---------|---------|---------|
| `tengu_onyx_plover` | `{ enabled?, minHours?, minSessions? }` | `{ enabled: false }` | Cached (stale OK) | Auto-dream scheduling config |
| `tengu_kairos` | boolean | false | — | Master KAIROS activation |
| `tengu_kairos_brief` | boolean | false | 5 min | Brief tool availability |
| `tengu_kairos_cron` | boolean | true | 5 min | Cron scheduling system |
| `tengu_kairos_cron_durable` | boolean | true | 5 min | Persistent cron jobs |
| `tengu_kairos_cron_config` | object | (jitter defaults) | 5 min | Cron jitter/expiry tuning |

### Environment Variables

| Variable | Purpose |
|----------|---------|
| `CLAUDE_CODE_DISABLE_CRON` | Local override to disable cron scheduling |
| `CLAUDE_CODE_COORDINATOR_MODE` | Enable coordinator mode (incompatible with fork) |

### Auto-Dream Defaults

```typescript
const DEFAULTS: AutoDreamConfig = {
  minHours: 24,      // Minimum hours between consolidations
  minSessions: 5,    // Minimum sessions to trigger
}

const SESSION_SCAN_INTERVAL_MS = 10 * 60 * 1000  // 10-minute scan throttle
const HOLDER_STALE_MS = 60 * 60 * 1000           // 60-minute stale lock timeout
const MAX_TURNS = 30                               // Recent turns kept in UI
```

---

## Source File Index

### KAIROS Core

| File | Lines | Purpose |
|------|-------|---------|
| `bootstrap/state.ts` | 72, 1085-1091 | `kairosActive` state getter/setter |
| `main.tsx` | 78-81, 1048-1076, 2206+ | KAIROS initialization, gate check, activation |
| `constants/prompts.ts` | 860-914 | `getProactiveSection()` — autonomous work prompt |
| `memdir/memdir.ts` | 319-370, 427-432 | Daily log prompt, KAIROS precedence logic |
| `memdir/paths.ts` | 237-250 | `getAutoMemDailyLogPath()` — log file path |
| `assistant/sessionHistory.ts` | — | Assistant session history management |

### Auto-Dream Core

| File | Lines | Purpose |
|------|-------|---------|
| `services/autoDream/autoDream.ts` | 1-325 | Main orchestration — gates, execution, analytics |
| `services/autoDream/config.ts` | 1-22 | `isAutoDreamEnabled()` — user/GB gate |
| `services/autoDream/consolidationPrompt.ts` | 1-66 | `buildConsolidationPrompt()` — 4-phase dream prompt |
| `services/autoDream/consolidationLock.ts` | 1-141 | Lock management — acquire, rollback, scan |

### Dream Task UI

| File | Lines | Purpose |
|------|-------|---------|
| `tasks/DreamTask/DreamTask.ts` | 1-158 | Task state, register, update, complete, kill |
| `components/tasks/DreamDetailDialog.tsx` | — | UI dialog for dream progress |
| `Task.ts` | 13, 86 | Task type `'dream'`, pill label `'d'` |

### Cron/Scheduling

| File | Lines | Purpose |
|------|-------|---------|
| `tools/ScheduleCronTool/prompt.ts` | 1-136 | Cron tool prompts and gate logic |
| `utils/cronTasks.ts` | — | Cron task persistence and management |
| `utils/cronJitterConfig.ts` | — | Deterministic jitter configuration |
| `utils/cronScheduler.ts` | — | Scheduler loop with kill switch |

### Integration

| File | Lines | Purpose |
|------|-------|---------|
| `query/stopHooks.ts` | 52, 155 | Turn-end trigger for auto-dream |
| `utils/backgroundHousekeeping.ts` | 37 | Startup initialization |
| `skills/bundled/index.ts` | 35-40 | `/dream` skill registration (KAIROS-gated) |
| `services/analytics/metadata.ts` | 493, 967 | `kairosActive` analytics tag |
| `tools/BriefTool/BriefTool.ts` | 67-123 | Brief tool (KAIROS UI) |

---

## Sample Code

### Example 1: Checking Auto-Dream Status

```typescript
import { isAutoDreamEnabled } from './services/autoDream/config.js'
import { readLastConsolidatedAt } from './services/autoDream/consolidationLock.js'

async function checkDreamStatus() {
  const enabled = isAutoDreamEnabled()
  const lastAt = await readLastConsolidatedAt()
  const hoursSince = (Date.now() - lastAt) / 3_600_000
  
  console.log(`Auto-dream enabled: ${enabled}`)
  console.log(`Hours since last consolidation: ${hoursSince.toFixed(1)}`)
}
```

### Example 2: Manual Consolidation Trigger

```typescript
import { buildConsolidationPrompt } from './services/autoDream/consolidationPrompt.js'
import { getAutoMemPath } from './memdir/paths.js'
import { getProjectDir } from './utils/sessionStorage.js'

// Build the prompt (same as auto-dream uses)
const prompt = buildConsolidationPrompt(
  getAutoMemPath(),           // ~/.claude/projects/<cwd>/memory/
  getProjectDir(cwd),         // ~/.claude/projects/<cwd>/
  'Sessions since last: session-abc, session-def'
)
// prompt contains the full 4-phase consolidation instructions
```

### Example 3: KAIROS Daily Log Entry

```markdown
<!-- File: ~/.claude/projects/<cwd>/memory/logs/2026/04/2026-04-01.md -->

- 10:15 AM: User prefers TypeScript strict mode — always enable `strict: true` in tsconfig
- 10:42 AM: Auth module uses JWT with 24h expiry; refresh tokens stored in Redis
- 11:30 AM: Deployment freeze starts 2026-04-03 for mobile release cut
- 2:15 PM: User corrected: use `pnpm` not `npm` — monorepo convention
- 3:45 PM: Fixed null pointer in validate.ts:42 — commit abc123
```

### Example 4: Scheduling a Nightly Dream (KAIROS Cron)

```typescript
// CronCreate call for nightly /dream at ~2:47am local
CronCreate({
  cron: "47 2 * * *",          // 2:47am (avoid :00/:30 marks)
  recurring: true,
  durable: true,                // Persists across restarts
  prompt: "/dream"              // Invokes the dream skill
})
```

### Example 5: Auto-Dream Configuration via Settings

```json
// ~/.claude/settings.json
{
  "autoDreamEnabled": true
}
```

```typescript
// Or via GrowthBook (tengu_onyx_plover)
{
  "enabled": true,
  "minHours": 12,       // Override: consolidate every 12 hours
  "minSessions": 3      // Override: trigger after 3 sessions
}
```

### Example 6: Dream Task Kill Handler

```typescript
// tasks/DreamTask/DreamTask.ts — kill handler
export const DreamTask: Task = {
  name: 'DreamTask',
  type: 'dream',

  async kill(taskId, setAppState) {
    let priorMtime: number | undefined
    updateTaskState<DreamTaskState>(taskId, setAppState, task => {
      if (task.status !== 'running') return task
      task.abortController?.abort()      // Stop the forked agent
      priorMtime = task.priorMtime
      return { ...task, status: 'killed', endTime: Date.now(), notified: true }
    })
    // Rewind lock mtime so next session can retry
    if (priorMtime !== undefined) {
      await rollbackConsolidationLock(priorMtime)
    }
  },
}
```

---

## Key Architectural Insights

1. **KAIROS and auto-dream are complementary but mutually exclusive at runtime** — when KAIROS is active, auto-dream is disabled because the `/dream` skill handles consolidation via cron scheduling instead.

2. **The consolidation prompt is shared** — `buildConsolidationPrompt()` is extracted from `dream.ts` into its own module so auto-dream can ship independently of KAIROS feature gates.

3. **Lock file mtime IS the timestamp** — the `.consolidate-lock` file's mtime serves double duty as both a distributed lock (via PID) and the "last consolidated at" timestamp, avoiding any separate state file.

4. **Per-turn cost is minimal** — when auto-dream is enabled but gates don't pass, the per-turn cost is one GrowthBook cache read + one `stat()` call on the lock file.

5. **Rollback semantics ensure retry** — if a dream fails or is killed, the lock mtime is rewound to the pre-acquisition value, so the time-gate passes again on subsequent turns. The 10-minute scan throttle acts as the backoff.

6. **Daily logs are append-only by design** — KAIROS sessions are effectively perpetual, so the agent never reorganizes the live log. The nightly `/dream` skill distills logs into topic files + MEMORY.md as a separate process.

7. **The prompt is the coordination mechanism** — consistent with Claude Code's broader prompt-driven architecture, the dream agent receives a self-contained prompt with all context needed (memory path, transcript path, session list) and operates independently.
