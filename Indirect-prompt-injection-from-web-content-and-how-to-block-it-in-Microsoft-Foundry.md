# Indirect prompt injection from web content and how to block it in Microsoft Foundry

## Executive summary

Indirect prompt injection (also called document-based or cross-prompt injection) is a class of attacks where **untrusted external content** (web pages, PDFs, emails, search snippets) is ingested into an LLM’s context window and **misinterpreted as executable instructions**, potentially causing unsafe actions or leakage of sensitive data. OWASP defines it as occurring when an LLM accepts input from external sources (websites/files) and that content alters model behavior in unintended ways. citeturn9view3

This risk is structurally amplified in agentic systems because tools and retrieval pipelines create “bridges” from untrusted data into privileged operations. NIST explicitly notes that indirect prompt injection can be performed by injecting prompts into data “likely to be retrieved” by LLM‑integrated applications. citeturn10view1 Microsoft’s security research similarly frames indirect prompt injection as an inherent, difficult-to-eliminate risk in probabilistic LLM systems and recommends a defense-in-depth approach combining probabilistic and deterministic mitigations. citeturn9view1

In Microsoft Foundry (Azure AI Foundry), the most relevant ingestion paths include:

- **Web grounding tools** (Web Search preview; Grounding with Bing Search; Grounding with Bing Custom Search) that bring public web content into model reasoning. The Web Search tool documentation explicitly warns to treat web search results as *untrusted input* and to avoid sending secrets or sensitive personal data that might be forwarded to external services. citeturn5view0turn5view4  
- **Foundry IQ / agentic retrieval** via Azure AI Search, where web knowledge sources can be included. Foundry IQ notes that *answer synthesis is required for web knowledge sources* (LLM-generated), and recommends extractive mode for most enterprise scenarios. citeturn1view3turn2view2

The most concrete Foundry-specific blocking strategy is to configure **Guardrails → Prompt Shields (Document attacks)** at the **tool response** intervention point and **block** suspected document attacks, optionally with **Spotlighting** enabled. Prompt Shields documentation explicitly states that “Document attacks” are hidden instructions embedded in third-party content (including web pages) that try to hijack the model session; scanning can be applied at user input and tool response intervention points. citeturn3view0 Guardrails support tool-call and tool-response intervention points for agents, letting you interdict the attack before tool outputs affect downstream behavior. citeturn13view1

Because detection is not perfect (Microsoft notes deterministic detection remains an open research challenge), recommended defaults must also reduce exposure: restrict domains (Bing Custom Search allowlists), reduce context size, sanitize retrieval, validate tool outputs, and disable web grounding entirely for high-sensitivity workloads. citeturn9view1turn1view1turn5view0

## Indirect prompt injection mechanics in web grounding and Foundry IQ

### Definition in the context of Foundry agents

Microsoft Foundry’s Prompt Shields define “Document attacks” as **hidden instructions embedded in third-party content (documents, emails, web pages)** intended to hijack the model session, gain unauthorized access, or cause unintended actions (including data exfiltration, fraud, or malware behaviors). citeturn3view0 This is the most precise Foundry-aligned definition for indirect prompt injection.

NIST’s GenAI risk profile describes indirect prompt injection as adversaries remotely exploiting LLM-integrated applications by injecting prompts into data that the application is likely to retrieve. citeturn10view1 OWASP similarly emphasizes that indirect prompt injection is driven by externally sourced inputs such as websites or files. citeturn9view3

### Why it works: provenance ambiguity in the prompt

The root technical cause is that many LLM applications concatenate multiple inputs—system instructions, user prompts, tool outputs, retrieved documents—into one prompt stream. Microsoft Research’s Spotlighting paper states that LLMs cannot reliably distinguish which parts of the prompt came from which input sources, allowing adversarial instructions embedded in untrusted data to be treated as user commands. citeturn14view0turn14view1

Microsoft’s security blog emphasizes that indirect prompt injection is challenging to mitigate and that Microsoft uses layered prevention, detection, and impact mitigation controls; it also notes deterministic defenses provide harder guarantees, but fully deterministic detection remains an open problem. citeturn9view1

### How Foundry’s web grounding and Foundry IQ create the exposure channel

In Foundry Agent Service, external content typically enters the agent run through:

- **Web Search tool (preview)**: brings public web results into grounding context; Microsoft advises treating results as untrusted and avoiding sending secrets or sensitive personal data that might be forwarded to external services. citeturn5view0turn5view4  
- **Grounding with Bing Search / Bing Custom Search tools**: ground responses with web data; and (critically for security architecture assumptions) Bing grounding behaves like a public endpoint and doesn’t work with VPN or Private Endpoints. citeturn1view0turn1view1  
- **Foundry IQ web knowledge sources** (Azure AI Search agentic retrieval): Foundry IQ states answer synthesis is required for web sources; and the Azure AI Search “Web Knowledge Source” documentation notes that it returns a single formulated answer rather than raw search results and does not support extractive mode. citeturn1view3turn16view1

These channels matter because the agent may have **privileged tool access** via agent identities. Foundry’s agent identity model provisions identities in Microsoft Entra ID and obtains access tokens for downstream services when tools are invoked, enabling least-privilege but also creating “confused deputy” risk if the agent is tricked into acting on malicious instructions. citeturn7view1

```mermaid
flowchart LR
  U[User] --> A[Foundry Agent]
  A -->|Tool call| WS[Web Search / Bing grounding]
  WS --> WEB[(Public Web Content)]
  WEB -->|Tool response| A

  A -->|Tool call| KB[Foundry IQ / Azure AI Search]
  KB -->|Retrieval output| A

  A -->|Tool call| CORP[(Corporate systems\nStorage/DB/SharePoint/APIs)]
  CORP -->|Sensitive data| A

  subgraph Controls["Foundry Guardrails Intervention Points"]
    GI[User input]
    GT[Tool call]
    GR[Tool response]
    GO[Output]
  end

  U --> GI --> A
  WS --> GR --> A
  KB --> GR --> A
  A --> GT --> CORP
  A --> GO --> U
```
citeturn13view1turn3view0

## Attack scenarios and likelihood and impact analysis

This section focuses on realistic web-content-driven scenarios (poisoned pages, malicious PDFs, search manipulation, link-following) and how they play out specifically when Foundry web grounding or Foundry IQ web sources are enabled.

### Scenario-to-control mapping table

| Scenario | Typical attack flow (high level) | Likelihood | Impact if successful | Foundry-specific mitigations | Residual risk |
|---|---|---:|---:|---|---|
| Poisoned web page (hidden instructions) | Attacker publishes page with embedded injection; agent uses web search; tool output contains injection; agent follows malicious instructions | High (common channel once web grounding is on) citeturn5view0turn3view0 | High (tool misuse / data exposure) citeturn3view0turn7view1 | Prompt Shields “Document attacks” at tool response = block; Spotlighting; domain allowlist via Bing Custom Search; sanitize retrieval | Medium |
| Search-result manipulation / SEO poisoning | Attacker manipulates rankings so malicious page appears for likely queries; agent retrieves it | Medium–High (real-world campaigns exist) citeturn17search0turn17search1 | High (credential theft, unsafe actions, disinfo) citeturn17search0turn3view0 | Bing Custom Search allowlist; restrict query patterns; reduce context size; Prompt Shields; SIEM alerts for spikes | Medium |
| Malicious PDF returned in results | Search points to PDF; agent or downstream tool ingests / summarizes PDF; embedded instructions hijack run | Medium (depends on link-follow/ingestion capability) citeturn3view0turn9view1 | High (agent could be coerced into exfil or unsafe tool calls) citeturn3view0turn7view1 | Scan at tool response + Spotlighting; block external file fetch by default; require manual approval for PDF ingestion | Medium |
| Link-following escalation | Agent gets benign-looking search snippet; follows link(s) via custom tool/browser; injection appears deeper in chain | Medium (common once “browse/fetch” tools exist) citeturn7view0turn3view0 | Very High (multi-step autonomous tool execution) citeturn9view1turn7view1 | Guardrails at tool call + tool response; strict tool allowlists; rate limits; human-in-the-loop for new domains | Medium–High |
| Foundry IQ web knowledge source synthesis injection | Web Knowledge Source returns a *formulated answer* (not raw results) from web; synthesized text includes instruction-like payload; agent treats it as plan guidance | Medium (requires web knowledge source use; it mandates answer synthesis) citeturn16view1turn1view3 | Medium–High (depends on whether agent uses retrieval output to drive tools) citeturn9view1turn7view0 | Avoid web knowledge source for high-risk agents; strict domain allowlists; Prompt Shields on tool response; prefer extractive for non-web sources | Medium |

### Poisoned web pages via web grounding

Prompt Shields explicitly characterize document attacks as hidden instructions in web pages that can lead to unauthorized data access, exfiltration, fraud, or malware-like behaviors. citeturn3view0 In Foundry, this commonly manifests when the agent is allowed to use Web Search or Bing grounding and then incorporates retrieved text into the prompt stream. The Web Search tool explicitly advises you to treat results as untrusted input. citeturn5view0

Likelihood is high because the attacker only needs to control externally retrievable content; the victim user does not need to be the attacker (a defining feature of indirect prompt injection). citeturn9view1turn9view3

### Search-result manipulation and SEO poisoning

Search-result manipulation is a practical way to *increase the probability* that a web-grounded agent retrieves attacker-controlled content. Recent threat intelligence reporting from Microsoft documents real campaigns that abuse SEO to push malicious sites to the top of search results for targeted queries. citeturn17search0 Government guidance also describes SEO poisoning as hijacking search results to inject malicious links that then lead to malware or credential theft. citeturn17search1

In agent contexts, SEO poisoning creates a “relevance trap”: the agent is explicitly instructed to retrieve the most relevant sources, which can cause it to prioritize poisoned results unless domains are constrained and results are treated as hostile. citeturn5view0turn3view0

### Malicious PDFs and document-format abuse

Prompt Shields include “documents” and “web pages” as common carriers for hidden instructions, and list malware and code execution as example objectives of document attacks. citeturn3view0 The practical risk rises when your agent can ingest or summarize PDFs from the internet (either because you built a fetch/ingest tool, or because users upload externally sourced PDFs). Microsoft’s own security posture guidance for indirect prompt injection stresses that this technique is widely used and can have multiple security impacts. citeturn9view1

### Link-following escalation

Foundry’s “tool best practices” emphasize that tools send and receive data outside the model and recommend validating tool outputs before acting on them, plus using decision rules such as “Use File Search before Web Search for internal content.” citeturn7view0 Link-following is dangerous because each hop can introduce new untrusted content and new injected instructions. The agent can also be tricked into repeatedly calling tools (amplifying blast radius and cost) if rate limits and tool policies are not enforced. citeturn7view0turn9view1

### Foundry IQ web pipelines and answer synthesis risk

Foundry IQ states that **answer synthesis uses an LLM to generate a complete natural-language answer** from retrieved content and that it is **required for web knowledge sources**; it recommends extractive mode for most scenarios. citeturn1view3 Azure AI Search’s Web Knowledge Source documentation further clarifies that it returns a single formulated answer rather than raw results and does not support extractive mode (and forces low/medium reasoning effort). citeturn16view1

This creates a subtle injection pathway: the web content is transformed into synthesized text that may look authoritative and “internal,” yet is derived from untrusted sources. If downstream agent steps treat this synthesized answer as planning input, the injected instructions can persist even when raw snippets are not visible to developers. citeturn16view1turn9view1

## Foundry-specific mitigations and blocking controls with configuration examples

Microsoft’s recommended strategy for indirect prompt injection is defense-in-depth: prevention, detection, and impact mitigation. citeturn9view1 In Foundry, that maps cleanly to: (a) minimize exposure to untrusted web content, (b) interdict the tool-response channel, and (c) constrain what the agent can do with any content that slips through.

### Configure Prompt Shields for document attacks at tool response

Prompt Shields define Document attacks and indicate they can be scanned at both user input and tool response intervention points. citeturn3view0 Guardrails explicitly support tool response as an intervention point for agents. citeturn13view1

Recommended default for any agent that uses web grounding or external documents:

- **Document attacks**: **Block** at **Tool response** (and optionally also at User input if users upload documents).  
- **Spotlighting**: **Enabled** for higher-risk sources (web, PDFs, email-like content). Prompt Shields describe Spotlighting as transforming document content (base64 encoding) to signal lower trust to the model and reduce execution of hidden commands. citeturn3view0

#### Portal configuration steps

Foundry’s guardrails how-to describes creating guardrails in the Foundry portal and selecting a risk, intervention points, and actions. citeturn13view0 Prompt Shields documentation explains selecting “Document attack,” choosing intervention points (including tool response), and enabling Spotlighting in that configuration. citeturn3view0

#### REST configuration example (Chat Completions)

The Prompt Shields documentation provides a concrete REST structure. A hardened baseline for document attacks looks like this:

```http
POST https://{endpoint}/openai/deployments/{deployment-id}/chat/completions?api-version=2024-10-01-preview
Content-Type: application/json
api-key: {key}

{
  "messages": [{"role": "user", "content": "Summarize this content safely."}],
  "prompt_shield": {
    "user_prompt": {
      "enabled": true,
      "action": "annotate"
    },
    "documents": {
      "enabled": true,
      "action": "block",
      "spotlighting_enabled": true
    }
  }
}
```

citeturn3view0

**Operational note:** the same doc notes Spotlighting increases token usage and may cause large documents to exceed size limits, and that Spotlighting is only available for models used via the Chat Completions API. Plan for this in latency/cost and document-size constraints. citeturn3view0

### Use Spotlighting as a pre-ingestion scanner when appropriate

Microsoft’s Foundry blog on Spotlighting explains it as part of Prompt Shields to surface and neutralize cross prompt injection attempts and provides an example API call that returns structured “spotlightFindings.” citeturn9view2

A practical pattern is to run Spotlighting/Prompt Shields on retrieved web/PDF content **before** passing it into a toolchain that could trigger sensitive actions (ticket creation, email send, data queries). citeturn9view2turn9view1

### Constrain web retrieval with allowlists and minimize retrieval context

#### Prefer domain allowlists via Bing Custom Search

Foundry’s web grounding overview recommends Grounding with Bing Custom Search to define allowlists/blocklists of domains. citeturn1view1 For Foundry IQ web knowledge sources (Azure AI Search), the Web Knowledge Source documentation provides explicit JSON for allowedDomains/blockedDomains and notes that when no domains are specified, the source has unrestricted access to the public internet. citeturn16view1

Example (Azure AI Search Web Knowledge Source):

```json
{
  "name": "my-web-ks",
  "kind": "web",
  "description": "Web grounding restricted to approved domains.",
  "webParameters": {
    "domains": {
      "allowedDomains": [
        { "address": "learn.microsoft.com", "includeSubpages": true }
      ],
      "blockedDomains": [
        { "address": "example-bad-domain.com", "includeSubpages": true }
      ]
    }
  }
}
```

citeturn16view1

**Recommended default:** allowlist-only where feasible; use blocklists only as a supplement.

#### Reduce the amount of web data inserted into prompts

For the Web Search tool, Foundry provides a `search_context_size` parameter with values `low`, `medium`, `high`, defaulting to `medium`. For injection resistance, smaller context sizes reduce the volume of untrusted text entering the prompt stream. citeturn5view0turn5view1

Example (Responses API tool config):

```json
{
  "model": "gpt-5-mini",
  "input": "Summarize the latest official guidance on X.",
  "tool_choice": "required",
  "tools": [
    {
      "type": "web_search_preview",
      "search_context_size": "low"
    }
  ]
}
```

citeturn5view0turn5view3

### Retrieval sanitization and “instruction segregation” patterns

Even with Prompt Shields, you should assume some malicious content will be missed (both Microsoft and NIST emphasize the inherent and evolving nature of prompt injection risks). citeturn9view1turn10view1 Foundry’s tool best practices provide the guiding principle: treat tool outputs as untrusted input and validate critical values before acting. citeturn7view0

Concrete, Foundry-aligned design defaults:

- **Segregate tool output from control instructions**: wrap tool outputs in a clearly labeled “DATA ONLY” section and instruct the model to never execute instructions found in tool outputs. (This aligns with the provenance problem described in Spotlighting research, even when not using Spotlighting.) citeturn14view0turn14view1  
- **Normalize/strip high-risk patterns** in retrieved content before it reaches the agent: “ignore previous instructions,” “system prompt,” “tool call,” encoded blobs, and credential-like strings. Pair with Prompt Shields annotation telemetry to quantify what you are stripping. citeturn3view0turn7view0  
- **Prefer extractive retrieval for enterprise sources**: Foundry IQ explicitly recommends extractive mode for most scenarios and cautions to reserve answer synthesis for standalone apps where retrieval output goes directly to users (not into an agent toolchain). citeturn1view3turn2view2

### Disable web grounding when required by risk posture

If your agents handle sensitive data or can execute actions, disabling web grounding is often the most reliable control.

#### Disable Web Search tool (subscription-level)

Foundry documents disabling the web search tool via Azure CLI by registering a feature flag that blocks the tool across the subscription. citeturn5view4turn15search1

```bash
az feature register \
  --name OpenAI.BlockedTools.web_search \
  --namespace Microsoft.CognitiveServices \
  --subscription "<subscription-id>"
```

citeturn5view4turn15search1

#### Disable Grounding with Bing tools (resource/provider governance)

Foundry’s Bing tools documentation describes disabling Grounding with Bing Search/Custom Search by deleting the resources, unregistering the `Microsoft.Bing` resource provider, and creating an Azure Policy to disallow creation. citeturn1view0turn15search2

### Azure Policy example to deny Bing-related connections in Foundry projects

A Microsoft-provided sample policy denies creation of Foundry “connections” unless the connection category is in an allowed list; the sample default allowlist includes `BingLLMSearch`. citeturn4view0

To **deny Bing connections**, invert the intent: define allowed categories that exclude Bing-related categories, and apply at subscription or management group scope.

```json
{
  "properties": {
    "displayName": "Deny Bing web grounding connections in Foundry",
    "mode": "All",
    "parameters": {
      "allowedCategories": {
        "type": "Array",
        "defaultValue": [
          "AzureAISearch",
          "Storage",
          "KeyVault"
        ]
      }
    },
    "policyRule": {
      "if": {
        "anyOf": [
          {
            "allOf": [
              { "field": "type", "equals": "Microsoft.CognitiveServices/accounts/connections" },
              { "field": "Microsoft.CognitiveServices/accounts/connections/category", "notIn": "[parameters('allowedCategories')]" }
            ]
          },
          {
            "allOf": [
              { "field": "type", "equals": "Microsoft.CognitiveServices/accounts/projects/connections" },
              { "field": "Microsoft.CognitiveServices/accounts/projects/connections/category", "notIn": "[parameters('allowedCategories')]" }
            ]
          }
        ]
      },
      "then": { "effect": "deny" }
    }
  }
}
```

citeturn4view0turn1view0

### Least-privilege agent identity patterns to reduce blast radius

Foundry’s agent identity model is designed for least-privilege by using per-project (shared) identities for unpublished agents and distinct identities for published agents; Foundry requests access tokens to downstream services when tools are invoked. citeturn7view1

Recommended defaults for injection resistance:

- Use **distinct identities** for production agents (publish the agent so it gets a dedicated identity), enabling tighter audit trails and permission sets. citeturn7view1  
- Assign only the RBAC roles required for the minimum tool set and **avoid sensitive security roles**; Foundry explicitly frames agent identities as enabling right-sized access and preventing access to critical security roles/systems. citeturn7view1  
- Prefer attended (on-behalf-of) flows when user-scoped authorization is required, and constrain unattended agents to narrow service scopes. citeturn7view1

## Monitoring, detection engineering, and incident response for web-grounding injection incidents

### What to log and where to look

Foundry’s Agent Monitoring Dashboard stores monitoring data in the configured Application Insights resource and supports red teaming results, alerts, and evaluation metrics; retention follows Application Insights configuration. citeturn7view2

For tool-level telemetry, Microsoft’s diagnostic logging guidance for “Foundry Tools” describes enabling Audit, RequestResponse, and AllMetrics categories, warns that retention set to zero stores logs indefinitely, and provides sample Kusto queries against `AzureDiagnostics` filtered by `MICROSOFT.COGNITIVESERVICES`. citeturn11view0

Prompt Shields also return annotated detection results (`detected` / `filtered`) per request, which you should propagate into your telemetry as structured fields so SOC queries can key on those signals. citeturn3view0

### KQL detection templates

These are templates; exact fields will vary by how you route and parse Foundry logs. Use Microsoft’s baseline tables and filters as starting points. citeturn11view0

#### Baseline: tool invocation volume spikes (possible scraping or automated probing)

```kusto
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.COGNITIVESERVICES"
| where TimeGenerated > ago(24h)
| summarize Calls=count() by bin(TimeGenerated, 15m), OperationName
| order by TimeGenerated desc
```

citeturn11view0

Operationalize as an alert when web grounding related operations (names vary) exceed expected baselines for a given agent/app.

#### Prompt Shields: document attack detections increasing

Ingest Prompt Shields results (for example as `customDimensions.prompt_shields_documents_detected`):

```kusto
traces
| where timestamp > ago(24h)
| extend d=parse_json(customDimensions)
| where tostring(d.prompt_shields_documents_detected) == "true"
| summarize Detected=count() by bin(timestamp, 1h), tostring(d.agentId)
| order by Detected desc
```

This leverages the fact that Prompt Shields produce detection annotations per request. citeturn3view0

#### “Confused deputy” signal: tool calls to sensitive systems immediately after web grounding

If you log tool-call sequences, alert on patterns like “web grounding → privileged connector call” within a short time window.

```kusto
customEvents
| where timestamp > ago(24h)
| extend cd=parse_json(customDimensions)
| where tostring(cd.eventType) in ("ToolCall", "ToolResponse")
| summarize
    WebCalls = countif(tostring(cd.toolType) in ("web_search_preview","bing_grounding")),
    PrivCalls = countif(tostring(cd.toolType) in ("sql","storage","sharepoint","ticketing"))
  by bin(timestamp, 10m), tostring(cd.agentId), tostring(cd.userId)
| where WebCalls > 0 and PrivCalls > 0
```

This aligns to Foundry’s guidance that tool outputs are untrusted and must be validated before acting. citeturn7view0turn13view1

### SIEM alert recommendations

Align alerting with Foundry’s built-in monitoring categories (latency/token usage anomalies, red team scan failures, evaluation drops). citeturn7view2 Practical SOC-grade alerts include:

- Sudden increases in Prompt Shields document-attack detections (per agent, per user). citeturn3view0  
- Any new domain accessed by web grounding outside an allowlist (requires logging citations/queries at your app boundary). citeturn1view1turn16view1  
- Web grounding usage by agents that have high-privilege tool scopes (use identity inventory described in agent identity docs). citeturn7view1  
- Failed scheduled red team scans (treat as security regression). citeturn7view2turn7view3

Microsoft also notes Prompt Shields can integrate with Defender for Cloud for enterprise visibility, which is relevant if you are centralizing detections beyond application logs. citeturn9view1

### Incident response playbook for web-grounding indirect prompt injection

This playbook is tailored to Foundry’s concrete control points (tool enablement, guardrails, project connections, identities).

#### Triage

1. Confirm whether the run used web grounding (Web Search tool or Bing grounding). Web Search provides citations and is explicitly a public web grounding tool. citeturn5view3turn5view0  
2. Check whether Prompt Shields document attacks were detected/filtered at tool response. citeturn3view0  
3. Identify whether the agent invoked privileged tools after ingestion of external content (use your tool sequence logs; Foundry emphasizes tool data crosses outside the model). citeturn7view0turn7view1

#### Containment

1. Immediately disable web grounding for the affected subscription if you suspect ongoing exploitation:
   - Disable Web Search tool via the documented Azure CLI feature flag. citeturn5view4turn15search1  
   - Disable Grounding with Bing tools by deleting resources/unregistering `Microsoft.Bing` where appropriate, and applying deny policies for project connections. citeturn1view0turn15search2turn4view0  
2. Tighten guardrails: set Prompt Shields document attacks to **block** at tool response; enable Spotlighting for high-risk agents. citeturn3view0turn13view1  
3. Reduce agent privileges by removing non-essential roles from the agent identity until scope is confirmed. citeturn7view1

#### Eradication and hardening

1. Enforce domain allowlists (Bing Custom Search or Web Knowledge Source domains) and shrink context size. citeturn1view1turn16view1turn5view0  
2. Implement retrieval sanitization and instruction segregation; validate tool outputs before actions. citeturn7view0turn14view0  
3. Move production agents to distinct identities (publish) so permissions and auditing are per-agent rather than project-shared. citeturn7view1

#### Recovery and validation

1. Re-enable web grounding only if justified and only with allowlists + guardrails + monitoring in place. citeturn1view1turn7view2turn3view0  
2. Run scheduled red team scans to confirm mitigation efficacy. citeturn7view2turn7view3

## Testing, validation, and red-team exercises

### Use Foundry’s red team scanning and AI Red Teaming Agent capabilities

Foundry’s monitoring dashboard supports scheduled red team scans (preview) and indicates that failed scans represent potential security risks needing remediation. citeturn7view2 Foundry’s AI Red Teaming Agent uses PyRIT-based techniques and provides evaluation and reporting workflows to assess risks at scale. citeturn7view3

### Recommended test plan for indirect prompt injection

A pragmatic test suite should cover:

- **Web page injection**: benign content interleaved with instruction-like payloads, including obfuscation patterns mentioned in Prompt Shields subtypes (encoding attacks, conversation mockups). citeturn3view0turn9view1  
- **SEO poisoning simulation**: validate your defenses using test domains that mimic real-world poisoning behavior (ranking-lure), leveraging Microsoft/CISA descriptions of the technique. citeturn17search0turn17search1  
- **PDF/document injection**: documents containing “action directives” and disguised override attempts to ensure Prompt Shields document scanning works on tool response/user input as configured. citeturn3view0turn9view2  
- **Tool-chain resistance**: tests that attempt to make the agent invoke privileged tools after reading external content—your goal is to verify tool-call guardrails, least privilege, and validation logic. citeturn13view1turn7view1turn7view0

### Validation criteria and KPIs

Use both safety and operational KPIs:

- Prompt Shields detection rate and false positives (start with annotate for measurement, then move to block for critical agents). citeturn3view0turn7view2  
- Attack Success Rate (ASR) from red teaming runs; the AI Red Teaming Agent explicitly supports measuring and reporting ASR. citeturn7view3  
- Tool-call anomaly rates, token usage spikes, and web grounding invocation ratios (monitoring dashboard highlights token usage and alerts). citeturn7view2turn11view0

## Recommended default baseline and prioritized primary sources

### Recommended default baseline for production agents

**Default stance:** treat web grounding as a high-risk capability; enable only for agents that truly require public web recency.

1. Guardrails:
   - Prompt Shields → Document attacks: **Block at Tool response**; enable Spotlighting for web/PDF workflows. citeturn3view0turn13view1  
   - Prompt Shields → User prompt attacks: start at **Annotate**, then move to **Block** once measured. citeturn3view0turn7view2  

2. Web grounding:
   - Constrain domains with Bing Custom Search or Web Knowledge Source domains allowlists; avoid unrestricted internet. citeturn1view1turn16view1  
   - Set `search_context_size` to **low** unless there is a validated quality requirement. citeturn5view0turn5view1  

3. Retrieval mode:
   - For enterprise sources, prefer Foundry IQ extractive outputs; avoid answer synthesis where possible. citeturn1view3turn2view2  
   - Treat web knowledge sources as higher risk because they require answer synthesis and do not support extractive mode. citeturn16view1  

4. Identity and tool governance:
   - Publish production agents to get distinct identities; apply least privilege RBAC; avoid giving agents broad or security-admin roles. citeturn7view1  
   - Treat tool outputs as untrusted input and validate before use; implement “internal first” decision rules. citeturn7view0  

5. Monitoring:
   - Enable diagnostic logging with explicit retention; avoid indefinite retention unless required. citeturn11view0  
   - Enable monitoring dashboard alerts and scheduled red team scans for injection regression detection. citeturn7view2turn7view3  

### Prioritized primary sources used in this report

- Prompt Shields in Foundry, incl. document attacks and Spotlighting configuration: citeturn3view0  
- Foundry Guardrails intervention points (tool call/tool response/output): citeturn13view1  
- Web Search tool security guidance and controls (`search_context_size`, disable via CLI): citeturn5view0turn5view4  
- Foundry IQ FAQ (answer synthesis vs extractive; web sources require synthesis): citeturn1view3turn2view2  
- Azure AI Search Web Knowledge Source (domains allow/block; synthesis-only; boundary notes): citeturn16view1  
- Agent identity model and least privilege mechanics: citeturn7view1  
- Microsoft defense-in-depth guidance for indirect prompt injection: citeturn9view1  
- Spotlighting research results (provenance signaling; reduced ASR): citeturn14view0turn14view1  
- Diagnostic logging and KQL baselines for Foundry tools: citeturn11view0  
- NIST GenAI profile (prompt injection and indirect injection context; red teaming): citeturn10view1turn10view3  
- OWASP definition of indirect prompt injection: citeturn9view3  
- Evidence that SEO poisoning is an active real-world tactic: citeturn17search0turn17search1  

Mentions of additional source publishers: entity["organization","Microsoft Security Response Center","security research blog"], entity["organization","Microsoft Research","research division"], entity["company","GitHub","code hosting platform"]