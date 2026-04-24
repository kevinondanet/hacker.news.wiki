# Agent Governance Toolkit — Mermaid Sequence Diagrams

Source: uploaded Python demo script. The script defines one shared `GovernancePolicy`, an `AUDIT` sink, framework-specific governance seams, and an orchestrator that runs each demo through `_run_one()` and then prints the audit trail.

---

## 1. End-to-End Demo Orchestration

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer
    participant CLI as python all_demos.py
    participant Main as main()
    participant Runner as _run_one()
    participant Demo as Selected demo function
    participant Audit as AUDIT sink

    Dev->>CLI: Run script or pass --only keys
    CLI->>Main: asyncio.run(main())
    Main->>Main: Parse selected demo keys

    loop For each selected entry in DEMOS
        Main->>Runner: _run_one(title, fn)
        alt Async demo function
            Runner->>Demo: await fn()
        else Sync demo function
            Runner->>Demo: asyncio.to_thread(fn)
        end
        Demo->>Audit: _audit(framework, phase, status, detail)
        Audit-->>Demo: Print governance event
        Demo-->>Runner: Result, skip, or error
    end

    Main->>Audit: _print_audit()
    Audit-->>Dev: Governance audit trail
```

---

## 2. Shared Governance Contract

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Seam as Framework-native seam
    participant Kernel as Governance kernel
    participant Policy as GovernancePolicy
    participant Audit as AUDIT sink
    participant Agent as Agent or LLM runtime

    User->>Seam: Prompt or tool request
    Seam->>Kernel: pre_execute(context, payload)
    Kernel->>Policy: Check blocked_patterns
    Policy-->>Kernel: Match or no match
    Kernel->>Policy: Check max_tool_calls
    Policy-->>Kernel: Within limit or exceeded

    alt Policy allows request
        Kernel-->>Seam: allowed = true
        Seam->>Audit: _audit(..., ALLOWED, ...)
        Seam->>Agent: Continue execution
        Agent-->>User: Final response
    else Policy blocks request
        Kernel-->>Seam: allowed = false, reason
        Seam->>Audit: _audit(..., BLOCKED, reason)
        Seam-->>User: Deny, abort, or raise framework-specific error
    end
```

---

## 3. OpenAI Agents SDK — `RunHooks` + `OpenAIAgentsKernel`

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Demo as openai_demo()
    participant Kernel as OpenAIAgentsKernel
    participant Runner as GovernedRunner
    participant Agent as Governed Agent
    participant Hooks as GovernedHooks
    participant Audit as AUDIT sink

    Demo->>Kernel: Create kernel with blocked tools and patterns
    Demo->>Kernel: wrap(raw_agent)
    Kernel-->>Demo: governed agent
    Demo->>Kernel: wrap_runner(Runner)
    Kernel-->>Demo: GovernedRunner

    User->>Runner: run(governed, "Say hello.", hooks)
    Runner->>Hooks: on_agent_start(context, agent)
    Hooks->>Audit: _audit("openai", "on_agent_start", "ALLOWED")
    Runner->>Agent: Execute prompt under governance

    alt Policy violation raised
        Agent-->>Runner: PolicyViolationError
        Runner-->>Demo: Exception
        Demo->>Audit: _audit("openai", "run", "BLOCKED", reason)
    else Successful response
        Agent-->>Runner: final_output
        Runner->>Hooks: on_agent_end(context, agent, output)
        Hooks->>Audit: _audit("openai", "on_agent_end", "ALLOWED")
        Runner-->>User: final_output
    end
```

---

## 4. Microsoft Agent Framework — Governance Middleware Stack

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Demo as microsoft_demo()
    participant Factory as create_governance_middleware()
    participant Stack as Governance middleware stack
    participant Agent as MAF Agent
    participant Client as OpenAIChatClient
    participant Audit as AUDIT sink

    Demo->>Factory: agent_id="hello", rogue detection disabled
    Factory-->>Demo: governance_stack
    Demo->>Audit: _audit("microsoft", "stack_built", "ALLOWED")
    Demo->>Client: Resolve model from env or default
    Demo->>Agent: Create Agent(client, name, instructions, middleware)

    User->>Agent: run("Say hello.")
    Agent->>Stack: Process request through middleware
    Stack-->>Agent: Continue if allowed
    Agent->>Client: Send model request
    Client-->>Agent: Model response
    Agent-->>Demo: result.text
    Demo->>Audit: _audit("microsoft", "on_agent_end", "ALLOWED")
    Demo-->>User: Print result.text
```

---

## 5. Microsoft Agent Framework — Compact Demo Path

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Demo as microsoft_demo2()
    participant Factory as create_governance_middleware()
    participant Stack as Governance middleware
    participant Agent as MAF Agent
    participant Client as OpenAIChatClient

    Demo->>Factory: create_governance_middleware(agent_id="hello")
    Factory-->>Demo: stack
    Demo->>Client: OpenAIChatClient(model="gpt-4o-mini")
    Demo->>Agent: Create compact Agent with stack

    User->>Agent: run("Say hello.")
    Agent->>Stack: Apply governance middleware
    alt Middleware allows request
        Stack-->>Agent: Continue
        Agent->>Client: Chat completion request
        Client-->>Agent: Completion text
        Agent-->>User: Print text
    else Middleware blocks request
        Stack-->>Agent: Deny or raise framework error
        Agent-->>User: Blocked execution
    end
```

---

## 6. Claude Agent SDK — `HookMatcher` on `UserPromptSubmit`

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Demo as claude_demo()
    participant Options as ClaudeAgentOptions
    participant Matcher as HookMatcher
    participant Hook as gov_hook()
    participant Policy as GovernancePolicy
    participant Claude as query()
    participant Audit as AUDIT sink

    Demo->>Options: Register UserPromptSubmit HookMatcher
    User->>Claude: query(prompt="Say hello.", options)
    Claude->>Matcher: Trigger UserPromptSubmit
    Matcher->>Hook: gov_hook(input_data, tool_use_id, context)
    Hook->>Policy: matches_pattern(prompt)

    alt Blocked pattern found
        Policy-->>Hook: matched pattern
        Hook->>Audit: _audit("claude", "UserPromptSubmit", "BLOCKED")
        Hook-->>Claude: permissionDecision = deny
        Claude-->>User: Request denied
    else No blocked pattern
        Policy-->>Hook: no match
        Hook->>Audit: _audit("claude", "UserPromptSubmit", "ALLOWED")
        Hook-->>Claude: Continue
        Claude-->>Demo: Stream messages
        Demo-->>User: Print msg.result
    end
```

---

## 7. LangGraph — `pre_model_hook` + `LangChainKernel`

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Demo as langgraph_demo()
    participant Agent as React agent
    participant Hook as gov_pre_model(state)
    participant Kernel as LangChainKernel
    participant Policy as GovernancePolicy
    participant Model as ChatOpenAI
    participant Audit as AUDIT sink

    Demo->>Kernel: Create kernel with shared POLICY
    Demo->>Kernel: create_context("langgraph-hello")
    Demo->>Agent: create_react_agent(model, tools=[], pre_model_hook)

    User->>Agent: invoke({messages: [("user", "Say hello.")]})
    Agent->>Hook: Pass graph state
    Hook->>Hook: Extract latest human/user message
    Hook->>Kernel: pre_execute(ctx, user_text)
    Kernel->>Policy: Evaluate blocked patterns and limits

    alt Governance blocks prompt
        Policy-->>Kernel: blocked reason
        Kernel-->>Hook: allowed = false
        Hook->>Audit: _audit("langgraph", "pre_model_hook", "BLOCKED")
        Hook-->>Agent: raise RuntimeError
        Agent-->>User: Governance blocked
    else Governance allows prompt
        Policy-->>Kernel: allowed
        Kernel-->>Hook: allowed = true
        Hook->>Audit: _audit("langgraph", "pre_model_hook", "ALLOWED")
        Hook-->>Agent: SystemMessage + original messages
        Agent->>Model: Call model
        Model-->>Agent: Assistant response
        Agent-->>Demo: result messages
        Demo->>Audit: _audit("langgraph", "post_invoke", "ALLOWED")
        Demo-->>User: Print final assistant message
    end
```

---

## 8. Google ADK — `BasePlugin.before_model_callback` + `GoogleADKKernel`

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Demo as adk_demo()
    participant Env as Environment
    participant Kernel as GoogleADKKernel
    participant Plugin as GovernedPlugin
    participant Runner as InMemoryRunner
    participant Agent as LlmAgent
    participant Audit as AUDIT sink

    Demo->>Kernel: Create kernel with blocked patterns and tools
    Demo->>Kernel: create_context("adk-hello")
    Demo->>Env: Check GOOGLE_API_KEY or GEMINI_API_KEY

    alt Gemini key missing
        Env-->>Demo: No key found
        Demo-->>User: Print skip message
    else Gemini key available
        Env-->>Demo: Key found
        Demo->>Agent: LlmAgent(name="hello", model, instruction)
        Demo->>Runner: InMemoryRunner(agent, app_name, plugins=[GovernedPlugin])
        User->>Runner: run_debug("Say hello.")
        Runner->>Plugin: before_model_callback(callback_context, llm_request)
        Plugin->>Kernel: pre_execute(ctx, prompt)

        alt Governance blocks request
            Kernel-->>Plugin: allowed = false, reason
            Plugin->>Audit: _audit("adk", "before_model", "BLOCKED")
            Plugin-->>Runner: return None for log-only continuation
        else Governance allows request
            Kernel-->>Plugin: allowed = true
            Plugin->>Audit: _audit("adk", "before_model", "ALLOWED")
            Plugin-->>Runner: Continue
        end

        Runner->>Agent: Execute model request
        Agent-->>Runner: Final response event
        Runner-->>Demo: events
        Demo-->>User: Print final content parts
    end
```

---

## 9. CrewAI — `before_llm_call` and `after_llm_call` Hooks

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Demo as crewai_demo()
    participant Kernel as CrewAIKernel
    participant Crew as Crew
    participant Before as gov_before()
    participant Agent as CrewAI Agent
    participant After as gov_after()
    participant Audit as AUDIT sink

    Demo->>Kernel: Create CrewAIKernel(policy=POLICY)
    Demo->>Kernel: create_context("crewai-hello")
    Demo->>Before: Register before_llm_call hook
    Demo->>After: Register after_llm_call hook
    Demo->>Crew: Create agent, task, and sequential crew

    User->>Crew: kickoff_async()
    Crew->>Before: LLMCallHookContext
    Before->>Kernel: pre_execute(ctx, payload)

    alt Governance blocks request
        Kernel-->>Before: allowed = false, reason
        Before->>Audit: _audit("crewai", "before_llm_call", "BLOCKED")
        Before-->>Crew: return False
        Crew-->>User: Abort LLM call
    else Governance allows request
        Kernel-->>Before: allowed = true
        Before->>Audit: _audit("crewai", "before_llm_call", "ALLOWED")
        Before-->>Crew: Continue
        Crew->>Agent: Run task
        Agent-->>Crew: LLM output
        Crew->>After: LLMCallHookContext
        After->>Audit: _audit("crewai", "after_llm_call", "ALLOWED")
        Crew-->>Demo: result.raw
        Demo-->>User: Print result.raw
    end
```

---

## 10. Dependency Skip, Error Handling, and Final Audit Print

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer
    participant Main as main()
    participant Runner as _run_one(title, fn)
    participant Demo as Demo function
    participant Console as Console output
    participant Audit as AUDIT list

    Main->>Runner: Run selected demo
    Runner->>Console: Print section header

    alt Missing dependency
        Runner->>Demo: Execute demo
        Demo-->>Runner: ImportError
        Runner->>Console: Print skip message
    else Runtime error
        Runner->>Demo: Execute demo
        Demo-->>Runner: Exception
        Runner->>Console: Print error type and message
        Runner->>Console: Print traceback
    else Successful execution
        Runner->>Demo: Execute demo
        Demo->>Audit: Append governance events
        Demo-->>Runner: Completed
    end

    Main->>Audit: _print_audit()
    alt Audit has events
        Audit->>Console: Print event count
        loop Each audit event
            Audit->>Console: Print ts, framework, phase, status, detail
        end
    else No audit events
        Audit-->>Main: Return without output
    end

    Console-->>Dev: Complete run summary
```
