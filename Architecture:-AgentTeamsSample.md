# Architecture: AgentTeamsSample

A multi-agent coordination demo built on .NET 9 where a lead agent orchestrates teammate agents working on a shared task board with dependency-aware scheduling. Each agent calls the Claude Code CLI as a subprocess for live AI responses, communicates via channel-based messaging, and operates concurrently using `Task`-based parallelism with lock-based synchronization.

**Tech stack:** .NET 9, C# 13, zero external NuGet dependencies. All concurrency handled with BCL primitives (`lock`, `System.Threading.Channels`, `Task.WhenAll`).

---

## Project Structure

```
AgentTeamsSample/
├── Program.cs                          # Entry point, task definitions, wiring
├── Agents/
│   ├── LeadAgent.cs                    # Orchestrator: kickoff, progress, synthesis
│   └── Teammate.cs                     # Autonomous worker: claim, execute, report
├── Infrastructure/
│   ├── TeamBoard.cs                    # Thread-safe task board with two-phase claiming
│   ├── Mailbox.cs                      # Channel-based async messaging
│   ├── ClaudeCodeClient.cs             # Claude Code CLI subprocess wrapper
│   └── ConsoleLog.cs                   # Thread-safe colored console output
└── Models/
    ├── TeamTaskItem.cs                 # Task entity with state and ownership
    ├── TeamMessage.cs                  # Inter-agent message record
    ├── TaskState.cs                    # Pending / InProgress / Completed enum
    └── BoardMetrics.cs                 # Board statistics record
```

---

## Component Architecture

```mermaid
classDiagram
    class Program {
        +BuildDemoTasks() IEnumerable~TeamTaskItem~
    }

    class LeadAgent {
        -TeamBoard _board
        -Mailbox _mailbox
        -ClaudeCodeClient _claude
        -IReadOnlyList~Teammate~ _teammates
        +RunAsync(CancellationToken) Task
        -ReportProgressAsync(CancellationToken) Task
        -PrintSummary() void
        -SynthesizeAsync(CancellationToken) Task
    }

    class Teammate {
        -TeamBoard _board
        -Mailbox _mailbox
        -ClaudeCodeClient _claude
        -IReadOnlyList~string~ _peerNames
        +Name : string
        +Specialty : string
        +RunAsync(CancellationToken) Task
        -DrainInbox() void
        -ExecuteTaskAsync(TeamTaskItem, CancellationToken) Task
        -PickPeer() string?
        -Truncate(string, int) string
    }

    class TeamBoard {
        -object _sync
        -Dictionary~int, TeamTaskItem~ _tasks
        +AllCompleted : bool
        +TryClaimNext(string) TeamTaskItem?
        +TryComplete(int, string, out string) bool
        +Snapshot() IReadOnlyList~TeamTaskItem~
        +GetMetrics() BoardMetrics
        -FindNextClaimable(string, bool) TeamTaskItem?
        -IsBlocked(TeamTaskItem) bool
    }

    class Mailbox {
        -ConcurrentDictionary~string, Channel~ _inboxes
        +Register(string) void
        +SendAsync(string, string, string, CancellationToken) Task
        +TryRead(string, out TeamMessage?) bool
        +ReadAsync(string, TimeSpan, CancellationToken) Task~TeamMessage?~
    }

    class ClaudeCodeClient {
        -string _model
        +AskAsync(string, string, CancellationToken) Task~string~
    }

    class ConsoleLog {
        -object Sync$
        +Write(string, string, ConsoleColor) void$
    }

    class TeamTaskItem {
        +Id : int
        +Title : string
        +Description : string
        +OwnerHint : string?
        +DependsOn : IReadOnlyList~int~
        +State : TaskState
        +ClaimedBy : string?
        +ClaimedAt : DateTimeOffset?
        +CompletedAt : DateTimeOffset?
        +Clone() TeamTaskItem
    }

    class TeamMessage {
        <<record>>
        +Timestamp : DateTimeOffset
        +From : string
        +To : string
        +Body : string
    }

    class BoardMetrics {
        <<record>>
        +Pending : int
        +Blocked : int
        +InProgress : int
        +Completed : int
    }

    class TaskState {
        <<enumeration>>
        Pending
        InProgress
        Completed
    }

    Program --> LeadAgent : creates
    Program --> Teammate : creates
    Program --> TeamBoard : creates
    Program --> Mailbox : creates
    Program --> ClaudeCodeClient : creates

    LeadAgent --> TeamBoard : reads board state
    LeadAgent --> Mailbox : sends/reads messages
    LeadAgent --> ClaudeCodeClient : synthesis call
    LeadAgent --> Teammate : spawns as parallel Tasks

    Teammate --> TeamBoard : claims/completes tasks
    Teammate --> Mailbox : sends/reads messages
    Teammate --> ClaudeCodeClient : analysis calls

    TeamBoard --> TeamTaskItem : manages
    TeamBoard --> BoardMetrics : produces
    Mailbox --> TeamMessage : routes

    TeamTaskItem --> TaskState : uses
```

---

## Execution Flow

The full lifecycle from startup through lead orchestration, teammate work loops, and final synthesis:

```mermaid
sequenceDiagram
    participant P as Program.cs
    participant L as LeadAgent
    participant MB as Mailbox
    participant TB as TeamBoard
    participant T1 as ux-researcher
    participant T2 as architecture-engineer
    participant T3 as devils-advocate
    participant C as ClaudeCodeClient

    P->>TB: new TeamBoard(8 tasks)
    P->>MB: new Mailbox()
    P->>C: new ClaudeCodeClient("sonnet")
    P->>L: new LeadAgent(board, mailbox, claude, teammates)
    P->>L: RunAsync()

    L->>MB: Register("lead")
    L->>MB: Register(each teammate)
    L->>MB: SendAsync("lead", "all", "Kickoff...")

    par Spawn parallel teammate Tasks
        L->>T1: RunAsync()
        L->>T2: RunAsync()
        L->>T3: RunAsync()
    end

    par Lead also starts progress reporting
        L->>L: ReportProgressAsync() [every 3s]
    end

    Note over T1,T3: Each teammate enters its work loop

    T1->>MB: SendAsync(name, "lead", "Online.")
    T1->>T1: DrainInbox() — reads kickoff
    T1->>TB: TryClaimNext("ux-researcher")
    TB-->>T1: Task #3 (owner hint match)
    T1->>MB: SendAsync(name, "lead", "Claimed #3")
    T1->>C: AskAsync(systemPrompt, userPrompt)
    C-->>T1: analysis text
    T1->>MB: SendAsync(name, peer, "Re task #3...")
    T1->>TB: TryComplete(3, "ux-researcher")
    T1->>MB: SendAsync(name, "lead", "Completed #3")

    Note over T1,T3: Loop continues until AllCompleted

    L->>L: PrintSummary()
    L->>C: AskAsync(synthesisPrompt)
    C-->>L: final synthesis
    L->>L: Print synthesis
```

---

## Task Dependency Graph

The 8 demo tasks form a DAG with three roots (Tasks 1, 2, 3) converging to a single leaf (Task 8):

```mermaid
flowchart TD
    T1["#1 Enable experimental teams<br/><i>architecture-engineer</i>"]
    T2["#2 Compare subagents vs teams<br/><i>devils-advocate</i>"]
    T3["#3 Pick display mode<br/><i>ux-researcher</i>"]
    T4["#4 Define teammate role prompts<br/><i>ux-researcher</i>"]
    T5["#5 Design shared task list<br/><i>architecture-engineer</i>"]
    T6["#6 Add quality gates<br/><i>devils-advocate</i>"]
    T7["#7 Troubleshooting checklist<br/><i>architecture-engineer</i>"]
    T8["#8 Synthesize final guidance<br/><i>unassigned</i>"]

    T2 --> T4
    T4 --> T5
    T5 --> T6
    T5 --> T7
    T1 --> T7
    T3 --> T7
    T6 --> T8
    T7 --> T8

    style T1 fill:#4a9eff,color:#fff
    style T2 fill:#ff6b6b,color:#fff
    style T3 fill:#51cf66,color:#fff
    style T4 fill:#51cf66,color:#fff
    style T5 fill:#4a9eff,color:#fff
    style T6 fill:#ff6b6b,color:#fff
    style T7 fill:#4a9eff,color:#fff
    style T8 fill:#868e96,color:#fff
```

Tasks 1, 2, and 3 are immediately claimable. Task 8 is the final convergence point requiring both 6 and 7.

---

## Task Lifecycle

Tasks transition through three states managed by `TeamBoard`:

```mermaid
stateDiagram-v2
    [*] --> Pending : Task created
    Pending --> InProgress : TryClaimNext() succeeds
    InProgress --> Completed : TryComplete() succeeds
    Pending --> Pending : Blocked by dependencies

    note right of Pending
        Task is unblocked when all
        DependsOn tasks are Completed
    end note

    note right of InProgress
        ClaimedBy, ClaimedAt set
        Only the claimer can complete
    end note

    note right of Completed
        CompletedAt set
        May unblock downstream tasks
    end note
```

### TryClaimNext — Claiming a task

```csharp
// TeamBoard.cs — Two-phase claim with owner hint preference
public TeamTaskItem? TryClaimNext(string teammate)
{
    lock (_sync)
    {
        // Phase 1: prefer tasks hinted for this teammate
        var task = FindNextClaimable(teammate, respectOwnerHint: true)
            // Phase 2: fall back to any unclaimed, unblocked task
            ?? FindNextClaimable(teammate, respectOwnerHint: false);

        if (task is null)
            return null;

        task.State = TaskState.InProgress;
        task.ClaimedBy = teammate;
        task.ClaimedAt = DateTimeOffset.Now;
        return task.Clone();   // return a snapshot, not the live object
    }
}
```

### TryComplete — Completing a task

```csharp
// TeamBoard.cs — Validates ownership before allowing completion
public bool TryComplete(int taskId, string teammate, out string error)
{
    lock (_sync)
    {
        if (!_tasks.TryGetValue(taskId, out var task))
        {
            error = "task does not exist.";
            return false;
        }
        if (task.State != TaskState.InProgress)
        {
            error = "task is not currently in progress.";
            return false;
        }
        if (!string.Equals(task.ClaimedBy, teammate, StringComparison.OrdinalIgnoreCase))
        {
            error = $"task is claimed by '{task.ClaimedBy}', not '{teammate}'.";
            return false;
        }

        task.State = TaskState.Completed;
        task.CompletedAt = DateTimeOffset.Now;
        error = string.Empty;
        return true;
    }
}
```

---

## Two-Phase Claiming Algorithm

The claiming algorithm ensures teammates get tasks they're best suited for (via `OwnerHint`) while preventing starvation when preferred tasks are all blocked or completed.

```mermaid
flowchart TD
    Start([TryClaimNext called]) --> Lock[Acquire lock]
    Lock --> P1["Phase 1: FindNextClaimable<br/>respectOwnerHint = true"]
    P1 --> P1Check{Found a task<br/>hinted for this teammate?}
    P1Check -->|Yes| Claim
    P1Check -->|No| P2["Phase 2: FindNextClaimable<br/>respectOwnerHint = false"]
    P2 --> P2Check{Found any<br/>unclaimed task?}
    P2Check -->|Yes| Claim[Set State = InProgress<br/>Set ClaimedBy = teammate<br/>Set ClaimedAt = now]
    P2Check -->|No| ReturnNull[Return null]
    Claim --> ReturnClone[Return task.Clone]

    style P1 fill:#4a9eff,color:#fff
    style P2 fill:#ff922b,color:#fff
    style Claim fill:#51cf66,color:#fff
```

### FindNextClaimable — The inner filter

```csharp
// TeamBoard.cs — Iterates tasks in ID order, skipping non-candidates
private TeamTaskItem? FindNextClaimable(string teammate, bool respectOwnerHint)
{
    foreach (var task in _tasks.Values.OrderBy(task => task.Id))
    {
        if (task.State != TaskState.Pending)
            continue;
        if (IsBlocked(task))
            continue;
        if (respectOwnerHint &&
            task.OwnerHint is not null &&
            !task.OwnerHint.Equals(teammate, StringComparison.OrdinalIgnoreCase))
            continue;

        return task;
    }
    return null;
}
```

The `IsBlocked` check walks the task's `DependsOn` list and returns `true` if any dependency is not yet `Completed` (or doesn't exist).

---

## Concurrency Model

All shared state uses `lock`-based synchronization. The `Mailbox` uses `System.Threading.Channels` for async message passing. Each agent runs as a separate `Task`.

```mermaid
flowchart TB
    subgraph MainThread["Main Thread (Program.cs)"]
        Entry["await lead.RunAsync()"]
    end

    subgraph LeadTask["LeadAgent Task"]
        LeadLoop["Message polling loop<br/>(350ms timeout reads)"]
    end

    subgraph ProgressTask["Progress Reporter Task"]
        ProgressLoop["Periodic board metrics<br/>(every 3 seconds)"]
    end

    subgraph WorkerTasks["Parallel Teammate Tasks (Task.WhenAll)"]
        W1["ux-researcher<br/>RunAsync()"]
        W2["architecture-engineer<br/>RunAsync()"]
        W3["devils-advocate<br/>RunAsync()"]
    end

    subgraph SharedState["Shared State (lock-synchronized)"]
        TB["TeamBoard<br/>lock(_sync)"]
        CL["ConsoleLog<br/>lock(Sync)"]
    end

    subgraph Channels["Channel-Based Messaging"]
        MB["Mailbox<br/>ConcurrentDictionary +<br/>Channel&lt;TeamMessage&gt; per agent"]
    end

    Entry --> LeadTask
    Entry --> ProgressTask
    LeadTask -->|"Task.WhenAll"| WorkerTasks

    W1 & W2 & W3 -->|"TryClaimNext / TryComplete"| TB
    W1 & W2 & W3 -->|"SendAsync / TryRead"| MB
    W1 & W2 & W3 -->|"Write()"| CL

    LeadLoop -->|"ReadAsync"| MB
    LeadLoop -->|"Write()"| CL
    ProgressLoop -->|"GetMetrics()"| TB
    ProgressLoop -->|"Write()"| CL
```

### Synchronization primitives

| Resource | Primitive | Scope |
|---|---|---|
| `TeamBoard._tasks` | `lock (_sync)` | All reads and writes to the task dictionary |
| `ConsoleLog` | `lock (Sync)` | All console output (prevents interleaved lines) |
| `Mailbox._inboxes` | `ConcurrentDictionary` | Thread-safe inbox registration/lookup |
| Each inbox channel | `Channel<TeamMessage>` | Lock-free async producer/consumer per agent |

---

## Message Flow

Agents communicate through the `Mailbox` using direct messages and broadcasts:

```mermaid
sequenceDiagram
    participant L as LeadAgent
    participant MB as Mailbox
    participant T1 as ux-researcher
    participant T2 as architecture-engineer
    participant T3 as devils-advocate

    Note over L,T3: Phase 1 — Kickoff (broadcast)
    L->>MB: SendAsync("lead", "all", "Kickoff...")
    MB-->>T1: TeamMessage{From:"lead", To:"ux-researcher", Body:"Kickoff..."}
    MB-->>T2: TeamMessage{From:"lead", To:"architecture-engineer", Body:"Kickoff..."}
    MB-->>T3: TeamMessage{From:"lead", To:"devils-advocate", Body:"Kickoff..."}

    Note over L,T3: Phase 2 — Online notifications (direct)
    T1->>MB: SendAsync("ux-researcher", "lead", "Online. Specialty: UX Research")
    T2->>MB: SendAsync("architecture-engineer", "lead", "Online. Specialty: Architecture")
    T3->>MB: SendAsync("devils-advocate", "lead", "Online. Specialty: Devil's Advocate")

    Note over L,T3: Phase 3 — Task claim notifications (direct)
    T1->>MB: SendAsync(name, "lead", "Claimed task #3")
    MB-->>L: TeamMessage{From:"ux-researcher", Body:"Claimed task #3"}

    Note over L,T3: Phase 4 — Peer cross-review (direct)
    T1->>MB: SendAsync(name, randomPeer, "Re task #3 — my take: ... — thoughts?")
    MB-->>T2: TeamMessage{From:"ux-researcher", Body:"Re task #3..."}

    Note over L,T3: Phase 5 — Completion reports (direct)
    T1->>MB: SendAsync(name, "lead", "Completed task #3")
    MB-->>L: TeamMessage{From:"ux-researcher", Body:"Completed task #3"}

    Note over L,T3: Phase 6 — Idle (direct)
    T1->>MB: SendAsync(name, "lead", "No more work available; going idle.")
```

### Broadcast vs direct messaging

When `to` is `"all"`, `Mailbox.SendAsync` iterates all registered inboxes (excluding the sender) and writes a copy to each channel. Otherwise, it writes a single message to the named recipient's channel.

```csharp
// Mailbox.cs — Broadcast logic
if (to.Equals("all", StringComparison.OrdinalIgnoreCase))
{
    foreach (var (recipient, inbox) in _inboxes)
    {
        if (recipient.Equals(from, StringComparison.OrdinalIgnoreCase))
            continue;

        var broadcast = new TeamMessage(DateTimeOffset.Now, from, recipient, body);
        await inbox.Writer.WriteAsync(broadcast, cancellationToken);
    }
    return;
}
```

---

## Claude Code CLI Integration

Each agent calls Claude through the Claude Code CLI (`claude -p`) as a subprocess. The `ClaudeCodeClient` manages process lifecycle and environment cleanup.

```mermaid
flowchart LR
    subgraph DotNetProcess[".NET Process"]
        Agent["Teammate / LeadAgent"]
        Client["ClaudeCodeClient"]
    end

    subgraph SubProcess["claude CLI Subprocess"]
        CLI["claude -p --model sonnet<br/>--output-format text<br/>--system-prompt '...'<br/>--no-session-persistence"]
    end

    Agent -->|"AskAsync(system, user)"| Client
    Client -->|"Process.Start()"| CLI
    Client -->|"stdin.WriteLineAsync(userPrompt)"| CLI
    CLI -->|"stdout → ReadToEndAsync()"| Client
    CLI -->|"stderr → ReadToEndAsync()"| Client
    Client -->|"WaitForExitAsync()"| CLI
    Client -->|"return output.Trim()"| Agent
```

### AskAsync — Full subprocess wrapper

```csharp
// ClaudeCodeClient.cs
public async Task<string> AskAsync(
    string systemPrompt, string userPrompt, CancellationToken cancellationToken = default)
{
    var startInfo = new ProcessStartInfo
    {
        FileName = "claude",
        RedirectStandardInput = true,
        RedirectStandardOutput = true,
        RedirectStandardError = true,
        UseShellExecute = false,
        CreateNoWindow = true
    };

    startInfo.ArgumentList.Add("-p");
    startInfo.ArgumentList.Add("--model");
    startInfo.ArgumentList.Add(_model);
    startInfo.ArgumentList.Add("--output-format");
    startInfo.ArgumentList.Add("text");
    startInfo.ArgumentList.Add("--system-prompt");
    startInfo.ArgumentList.Add(systemPrompt);
    startInfo.ArgumentList.Add("--no-session-persistence");

    // Remove keys so Claude Code uses Max plan auth, not API billing.
    // Also unset CLAUDECODE to allow subprocess invocation.
    startInfo.Environment.Remove("ANTHROPIC_API_KEY");
    startInfo.Environment.Remove("CLAUDECODE");

    using var process = Process.Start(startInfo)
        ?? throw new InvalidOperationException("Failed to start claude CLI process.");

    await process.StandardInput.WriteLineAsync(userPrompt);
    process.StandardInput.Close();

    var output = await process.StandardOutput.ReadToEndAsync(cancellationToken);
    var error = await process.StandardError.ReadToEndAsync(cancellationToken);
    await process.WaitForExitAsync(cancellationToken);

    if (process.ExitCode != 0)
        throw new InvalidOperationException(
            $"claude CLI exited with code {process.ExitCode}: {error}");

    return output.Trim();
}
```

### Environment cleanup

Two environment variables are stripped before launching the subprocess:

| Variable | Why it's removed |
|---|---|
| `ANTHROPIC_API_KEY` | Forces the CLI to use Max plan authentication instead of direct API billing |
| `CLAUDECODE` | Allows the subprocess to run without parent-process restrictions |

---

## Error Handling

The application uses graceful degradation throughout, ensuring one failing component doesn't crash the system.

| Category | Location | Behavior | Code |
|---|---|---|---|
| **Claude CLI failure** | `Teammate.ExecuteTaskAsync` | Catches any exception, substitutes a fallback analysis string, and continues the work loop | `catch (Exception ex) { analysis = $"(Claude unavailable: {ex.Message})"; }` |
| **Claude CLI non-zero exit** | `ClaudeCodeClient.AskAsync` | Throws `InvalidOperationException` with the exit code and stderr content | `throw new InvalidOperationException($"claude CLI exited with code {process.ExitCode}: {error}")` |
| **Process start failure** | `ClaudeCodeClient.AskAsync` | Throws `InvalidOperationException` if `Process.Start` returns null | `Process.Start(startInfo) ?? throw new InvalidOperationException("Failed to start claude CLI process.")` |
| **Task completion rejected** | `Teammate.ExecuteTaskAsync` | Logs the error and reports to the lead via mailbox; does not crash | `await _mailbox.SendAsync(Name, "lead", $"Could not complete task #{task.Id}: {error}")` |
| **Unregistered mailbox recipient** | `Mailbox.SendAsync` | Throws `InvalidOperationException` with the unregistered name | `throw new InvalidOperationException($"Mailbox recipient '{to}' is not registered.")` |
| **Mailbox read timeout** | `Mailbox.ReadAsync` | Returns `null` after the timeout elapses (uses linked `CancellationTokenSource`) | `catch (OperationCanceledException) { return null; }` |
| **Synthesis failure** | `LeadAgent.SynthesizeAsync` | Catches any exception and logs to console; does not prevent the summary from printing | `catch (Exception ex) { ConsoleLog.Write("lead", $"Synthesis failed: {ex.Message}"); }` |
| **No tasks available** | `Teammate.RunAsync` | Returns `null` from `TryClaimNext`, teammate sleeps 500ms and retries | `await Task.Delay(500, cancellationToken)` |
