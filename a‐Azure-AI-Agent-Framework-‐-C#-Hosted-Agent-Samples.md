# Azure AI Agent Framework - C# Hosted Agent Samples

This wiki provides a comprehensive overview of the six C# sample projects under the `AgentFramework/` directory. Each project demonstrates a different pattern for building hosted AI agents using the **Azure AI Agent Framework SDK** (`Azure.AI.AgentServer.AgentFramework`) and the **Microsoft Agents AI** libraries.

Hosted agents run as containerized services deployed to Azure AI Agent Server, exposing an OpenAI-compatible Responses protocol endpoint. The framework handles HTTP transport, thread management, and tool orchestration so you can focus on agent logic.

---

## Table of Contents

- [High-Level Architecture Overview](#high-level-architecture-overview)
- [Azure Services Used](#azure-services-used)
- [AgentsInWorkflows](#agentsinworkflows)
- [AgentThreadAndHITL](#agentthreadandhitl)
- [AgentWithHostedMCP](#agentwithostedmcp)
- [AgentWithLocalTools](#agentwithLocaltools)
- [AgentWithTextSearchRag](#agentwithtextsearchrag)
- [AgentWithTools](#agentwithtools)
- [Common Patterns](#common-patterns)

---

## High-Level Architecture Overview

```mermaid
flowchart TB
    subgraph Workflow["Workflow"]
        AIW[AgentsInWorkflows]
    end

    subgraph Tools["Tool Integration"]
        AMCP[AgentWithHostedMCP]
        AWT[AgentWithTools]
        ALT[AgentWithLocalTools]
    end

    subgraph RAG["Retrieval-Augmented Generation"]
        ATSR[AgentWithTextSearchRag]
    end

    subgraph HITL["Human-in-the-Loop"]
        ATH[AgentThreadAndHITL]
    end

    subgraph Foundation["Shared Infrastructure"]
        AOAI[Azure OpenAI Service]
        AID[Azure Identity / Entra ID]
        AAS[Azure AI Agent Server]
    end

    AIW --> AOAI
    AMCP --> AOAI
    AWT --> AOAI
    ALT --> AOAI
    ATSR --> AOAI
    ATH --> AOAI

    AIW --> AAS
    AMCP --> AAS
    AWT --> AAS
    ALT --> AAS
    ATSR --> AAS
    ATH --> AAS

    AIW --> AID
    AMCP --> AID
    AWT --> AID
    ALT --> AID
    ATSR --> AID
    ATH --> AID
```

### Project Comparison

| Project | Pattern | Model | .NET Version | Key Feature |
|---------|---------|-------|-------------|-------------|
| AgentsInWorkflows | Workflow Pipeline | gpt-4o-mini | 9.0 | Sequential multi-agent orchestration |
| AgentThreadAndHITL | Human-in-the-Loop | gpt-4o | 9.0 | Function call approval workflow |
| AgentWithHostedMCP | MCP Integration | gpt-4o-mini | 9.0 | Hosted MCP server tools |
| AgentWithLocalTools | Local Tools | gpt-4.1-mini | 10.0 | Server-side C# function execution |
| AgentWithTextSearchRag | RAG | gpt-4o-mini | 9.0 | Pre-invocation search injection |
| AgentWithTools | Foundry Tools | gpt-4o-mini | 9.0 | MCP connections + Code Interpreter |

---

## Azure Services Used

```mermaid
flowchart LR
    subgraph Client["Client"]
        USER[User / HTTP Client]
    end

    subgraph AgentServer["Azure AI Agent Server"]
        RUNTIME[Agent Runtime]
        THREADS[Thread Management]
    end

    subgraph AzureAI["Azure AI"]
        AOAI[Azure OpenAI Service]
        FOUNDRY[Azure AI Foundry / Projects]
        MCP_SRV[Microsoft Learn MCP Server]
    end

    subgraph Identity["Identity"]
        ENTRA[Azure Entra ID]
        CRED[DefaultAzureCredential]
    end

    subgraph Deployment["Deployment"]
        ACI[Azure Container Instances]
        DOCKER[Dockerfile]
    end

    USER -->|HTTP POST /responses| RUNTIME
    RUNTIME --> THREADS
    RUNTIME -->|Chat Completions| AOAI
    RUNTIME -->|MCP Tool Calls| MCP_SRV
    RUNTIME -->|Project Connection| FOUNDRY
    RUNTIME -->|Auth| ENTRA
    CRED --> ENTRA
    DOCKER -->|Deploy| ACI
    ACI --> RUNTIME
```

### Services

| Service | Used By | Purpose |
|---------|---------|---------|
| **Azure OpenAI Service** | All projects | LLM inference (GPT-4o, GPT-4o-mini, GPT-4.1-mini) |
| **Azure AI Agent Server** | All projects | Hosting runtime for containerized agents |
| **Azure Identity / Entra ID** | All projects | Authentication via `DefaultAzureCredential` or `AzureCliCredential` |
| **Azure AI Foundry (Projects)** | AgentWithLocalTools | Project connection discovery for OpenAI endpoints |
| **Microsoft Learn MCP Server** | AgentWithHostedMCP, AgentWithTools | External MCP tool server for documentation search |
| **Azure Container Instances** | All projects (deployment) | Container hosting target via Dockerfile |

---

## AgentsInWorkflows

### Description

Demonstrates how to compose multiple AI agents into a sequential **workflow pipeline**. Three translation agents are chained together: English to French, French to Spanish, and Spanish back to English. This showcases the `WorkflowBuilder` API for orchestrating multi-agent pipelines where each agent's output feeds into the next.

**Key concepts:** `WorkflowBuilder`, `WorkflowAgentFactory`, `ChatClientAgent`, sequential agent composition.

### Architecture

```mermaid
flowchart LR
    USER[User Input<br/>English Text] --> FRENCH[French Agent<br/>Translate to French]
    FRENCH --> SPANISH[Spanish Agent<br/>Translate to Spanish]
    SPANISH --> ENGLISH[English Agent<br/>Translate to English]
    ENGLISH --> OUTPUT[Final Output<br/>English Text]

    subgraph WorkflowBuilder
        FRENCH
        SPANISH
        ENGLISH
    end
```

### Source Code

```csharp
// Copyright (c) Microsoft. All rights reserved.

// This sample demonstrates how to integrate AI agents into a workflow pipeline.
// Three translation agents are connected sequentially to create a translation chain:
// English → French → Spanish → English, showing how agents can be composed as workflow executors.

using Azure.AI.AgentServer.AgentFramework;
using Azure.AI.AgentServer.AgentFramework.Extensions;
using Azure.AI.OpenAI;
using Azure.Identity;
using Microsoft.Agents.AI;
using Microsoft.Agents.AI.Workflows;
using Microsoft.Extensions.AI;

// Set up the Azure OpenAI client
var endpoint = Environment.GetEnvironmentVariable("AZURE_OPENAI_ENDPOINT") ?? throw new InvalidOperationException("AZURE_OPENAI_ENDPOINT is not set.");
var deploymentName = Environment.GetEnvironmentVariable("AZURE_OPENAI_DEPLOYMENT_NAME") ?? "gpt-4o-mini";

IChatClient chatClient = new AzureOpenAIClient(new Uri(endpoint), new DefaultAzureCredential())
    .GetChatClient(deploymentName)
    .AsIChatClient();

// Create agents
AIAgent frenchAgent = GetTranslationAgent("French", chatClient);
AIAgent spanishAgent = GetTranslationAgent("Spanish", chatClient);
AIAgent englishAgent = GetTranslationAgent("English", chatClient);

WorkflowAgentFactory factory = () =>
{
    // Build the workflow and turn it into an agent
    AIAgent agent = new WorkflowBuilder(frenchAgent)
        .AddEdge(frenchAgent, spanishAgent)
        .AddEdge(spanishAgent, englishAgent)
        .Build()
        .AsAgent();
    return Task.FromResult(agent);
};

await factory.RunWorkflowAgentAsync(telemetrySourceName: "Agents");

static ChatClientAgent GetTranslationAgent(string targetLanguage, IChatClient chatClient) =>
    new(chatClient, $"You are a translation assistant that translates the provided text to {targetLanguage}.");
```

### Configuration

**agent.yaml**

```yaml
name: AgentsInWorkflows
displayName: "Translation Chain Workflow Agent"
description: >
  A workflow agent that performs sequential translation through multiple languages.
  The agent translates text from English to French, then to Spanish, and finally back
  to English, leveraging AI-powered translation capabilities in a pipeline workflow.
metadata:
  authors:
    - Microsoft Agent Framework Team
  tags:
    - Azure AI AgentServer
    - Microsoft Agent Framework
    - Workflows
template:
  kind: hosted
  name: AgentsInWorkflows
  protocols:
    - protocol: responses
      version: v1
  environment_variables:
    - name: AZURE_OPENAI_ENDPOINT
      value: ${AZURE_OPENAI_ENDPOINT}
    - name: AZURE_OPENAI_DEPLOYMENT_NAME
      value: "{{chat}}"
resources:
  - name: chat
    kind: model
    id: gpt-4o-mini
```

**Environment Variables**

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `AZURE_OPENAI_ENDPOINT` | Yes | - | Azure OpenAI service endpoint URL |
| `AZURE_OPENAI_DEPLOYMENT_NAME` | No | `gpt-4o-mini` | Model deployment name |

### NuGet Dependencies

| Package | Version |
|---------|---------|
| Azure.AI.AgentServer.AgentFramework | 1.0.0-beta.8 |
| Azure.AI.OpenAI | 2.5.0-beta.1 |
| Azure.Identity | 1.17.0 |
| Microsoft.Agents.AI.Workflows | 1.0.0-preview.251125.1 |
| Microsoft.Extensions.AI.OpenAI | 10.0.1-preview.1.25571.5 |

### How to Run

```bash
cd AgentsInWorkflows
export AZURE_OPENAI_ENDPOINT="https://<your-resource>.openai.azure.com/"
dotnet run
# Agent listens on http://localhost:8088
# POST to /responses with a JSON body containing your text
```

---

## AgentThreadAndHITL

### Description

Demonstrates a **Human-in-the-Loop (HITL)** pattern where function tool calls require explicit user approval before execution. The agent uses a weather lookup tool wrapped in `ApprovalRequiredAIFunction`, which pauses execution and prompts the user to approve or reject each tool invocation. Thread state is persisted using `InMemoryAgentThreadRepository`.

**Key concepts:** `ApprovalRequiredAIFunction`, `InMemoryAgentThreadRepository`, `AzureCliCredential`, function call gating.

### Architecture

```mermaid
sequenceDiagram
    participant User
    participant Agent
    participant Model as Azure OpenAI
    participant Tool as GetWeather

    User->>Agent: "What's the weather in Seattle?"
    Agent->>Model: Chat completion request
    Model-->>Agent: Function call: GetWeather("Seattle")
    Agent-->>User: Approval required: GetWeather("Seattle")
    User->>Agent: "approve"
    Agent->>Tool: Execute GetWeather("Seattle")
    Tool-->>Agent: "Cloudy, high of 15°C"
    Agent->>Model: Tool result
    Model-->>Agent: Final response
    Agent-->>User: "The weather in Seattle is cloudy..."
```

### Source Code

```csharp
// Copyright (c) Microsoft. All rights reserved.

using System.ComponentModel;
using Azure.AI.AgentServer.AgentFramework.Extensions;
using Azure.AI.AgentServer.AgentFramework.Persistence;
using Azure.AI.OpenAI;
using Azure.Identity;
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;
using OpenAI;

namespace AgengThreadAndHITL;

public partial class Program
{
    public static async Task Main()
    {
        var endpoint = Environment.GetEnvironmentVariable("AZURE_OPENAI_ENDPOINT") ?? throw new InvalidOperationException("AZURE_OPENAI_ENDPOINT is not set.");
        var deploymentName = Environment.GetEnvironmentVariable("AZURE_OPENAI_DEPLOYMENT_NAME") ?? "gpt-4o-mini";

        // Create a sample function tool that the agent can use.
        [Description("Get the weather for a given location.")]
        static string GetWeather([Description("The location to get the weather for.")] string location)
            => $"The weather in {location} is cloudy with a high of 15°C.";

        // Create the chat client and agent.
        // Note that we are wrapping the function tool with ApprovalRequiredAIFunction to require user approval before invoking it.
        // user should reply with 'approve' or 'reject' when prompted.

        AIAgent agent = new AzureOpenAIClient(
            new Uri(endpoint),
            new AzureCliCredential())
            .GetChatClient(deploymentName)
            .CreateAIAgent(
                instructions: "You are a helpful assistant",
                tools: [new ApprovalRequiredAIFunction(AIFunctionFactory.Create(GetWeather))]
            );

        var threadRespository = new InMemoryAgentThreadRepository(agent);
        await agent.RunAIAgentAsync(telemetrySourceName: "Agents", threadRepository: threadRespository);
    }
}
```

### Configuration

**agent.yaml**

```yaml
name: AgentThreadAndHITL
displayName: "Weather Assistant Agent"
description: >
  A Weather Assistant Agent that provides weather information and forecasts. It
  demonstrates how to use Azure AI AgentServer with Human-in-the-Loop (HITL)
  capabilities to get human approval for funtional calls.

metadata:
  authors:
    - Hosted Agent Team
  tags:
    - Azure AI AgentServer
    - Microsoft Agent Framework
    - Human-in-the-Loop
template:
  kind: hosted
  name: AgentThreadAndHITL
  protocols:
    - protocol: responses
      version: v1
  environment_variables:
    - name: AZURE_OPENAI_ENDPOINT
      value: ${AZURE_OPENAI_ENDPOINT}
    - name: AZURE_OPENAI_DEPLOYMENT_NAME
      value: "{{chat}}"
resources:
  - name: chat
    kind: model
    id: gpt-4o
```

**Environment Variables**

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `AZURE_OPENAI_ENDPOINT` | Yes | - | Azure OpenAI service endpoint URL |
| `AZURE_OPENAI_DEPLOYMENT_NAME` | No | `gpt-4o-mini` | Model deployment name |

### NuGet Dependencies

| Package | Version |
|---------|---------|
| Azure.AI.AgentServer.AgentFramework | 1.0.0-beta.8 |
| Azure.AI.OpenAI | 2.5.0-beta.1 |
| Azure.Identity | 1.17.0 |
| Microsoft.Agents.AI.OpenAI | 1.0.0-preview.251125.1 |
| Microsoft.Extensions.AI.OpenAI | 10.0.1-preview.1.25571.5 |

### How to Run

```bash
cd AgentThreadAndHITL
export AZURE_OPENAI_ENDPOINT="https://<your-resource>.openai.azure.com/"
dotnet run
# Agent listens on http://localhost:8088
# Send a message, then approve/reject tool calls when prompted
```

---

## AgentWithHostedMCP

### Description

Shows how to use a **Hosted MCP (Model Context Protocol) server** as an agent tool. The agent connects to the Microsoft Learn MCP server and uses the `microsoft_docs_search` tool to answer questions by searching documentation. MCP tools are invoked server-side by the Azure OpenAI Responses service, not by the agent framework itself. The `ApprovalMode` is set to `NeverRequire` for automatic tool execution.

**Key concepts:** `HostedMcpServerTool`, `GetOpenAIResponseClient`, MCP tool approval modes, server-side tool invocation.

### Architecture

```mermaid
sequenceDiagram
    participant User
    participant Agent
    participant Responses as Azure OpenAI<br/>Responses API
    participant MCP as Microsoft Learn<br/>MCP Server

    User->>Agent: "How do I create an Azure Function?"
    Agent->>Responses: Create response (with MCP tool)
    Responses->>MCP: microsoft_docs_search("Azure Function")
    MCP-->>Responses: Search results
    Responses-->>Agent: Generated answer with citations
    Agent-->>User: Response with Microsoft Learn content
```

### Source Code

```csharp
// Copyright (c) Microsoft. All rights reserved.

// This sample shows how to create and use a simple AI agent with OpenAI Responses as the backend, that uses a Hosted MCP Tool.
// In this case the OpenAI responses service will invoke any MCP tools as required. MCP tools are not invoked by the Agent Framework.
// The sample demonstrates how to use MCP tools with auto approval by setting ApprovalMode to NeverRequire.

using Azure.AI.AgentServer.AgentFramework.Extensions;
using Azure.AI.OpenAI;
using Azure.Identity;
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;
using OpenAI;

var endpoint = Environment.GetEnvironmentVariable("AZURE_OPENAI_ENDPOINT") ?? throw new InvalidOperationException("AZURE_OPENAI_ENDPOINT is not set.");
var deploymentName = Environment.GetEnvironmentVariable("AZURE_OPENAI_DEPLOYMENT_NAME") ?? "gpt-4o-mini";

// Create an MCP tool that can be called without approval.
AITool mcpTool = new HostedMcpServerTool(serverName: "microsoft_learn", serverAddress: "https://learn.microsoft.com/api/mcp")
{
    AllowedTools = ["microsoft_docs_search"],
    ApprovalMode = HostedMcpServerToolApprovalMode.NeverRequire
};

// Create an agent with the MCP tool using Azure OpenAI Responses.
AIAgent agent = new AzureOpenAIClient(
    new Uri(endpoint),
    new DefaultAzureCredential())
    .GetOpenAIResponseClient(deploymentName)
    .CreateAIAgent(
        instructions: "You answer questions by searching the Microsoft Learn content only.",
        name: "MicrosoftLearnAgent",
        tools: [mcpTool]);

await agent.RunAIAgentAsync();
```

### Configuration

**agent.yaml**

```yaml
name: AgentWithHostedMCP
displayName: "Microsoft Learn Response Agent with MCP"
description: >
  An AI agent that uses Azure OpenAI Responses with a Hosted Model Context Protocol (MCP) server.
  The agent answers questions by searching Microsoft Learn documentation using MCP tools.
  This demonstrates how MCP tools can be integrated with Azure OpenAI Responses where the service
  itself handles tool invocation.
metadata:
  authors:
    - Microsoft Agent Framework Team
  tags:
    - Azure AI AgentServer
    - Microsoft Agent Framework
    - Model Context Protocol
    - MCP
    - Tool Call Approval
template:
  kind: hosted
  name: AgentWithHostedMCP
  protocols:
    - protocol: responses
      version: v1
  environment_variables:
    - name: AZURE_OPENAI_ENDPOINT
      value: ${AZURE_OPENAI_ENDPOINT}
    - name: AZURE_OPENAI_DEPLOYMENT_NAME
      value: "{{chat}}"
resources:
  - name: chat
    kind: model
    id: gpt-4o-mini
```

**Environment Variables**

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `AZURE_OPENAI_ENDPOINT` | Yes | - | Azure OpenAI service endpoint URL |
| `AZURE_OPENAI_DEPLOYMENT_NAME` | No | `gpt-4o-mini` | Model deployment name |

### NuGet Dependencies

| Package | Version |
|---------|---------|
| Azure.AI.AgentServer.AgentFramework | 1.0.0-beta.8 |
| Azure.AI.OpenAI | 2.5.0-beta.1 |
| Azure.Identity | 1.17.0 |
| Microsoft.Agents.AI.OpenAI | 1.0.0-preview.251125.1 |
| Microsoft.Extensions.AI.OpenAI | 10.0.1-preview.1.25571.5 |

### How to Run

```bash
cd AgentWithHostedMCP
export AZURE_OPENAI_ENDPOINT="https://<your-resource>.openai.azure.com/"
dotnet run
# Agent listens on http://localhost:8088
# Ask questions about Microsoft Learn documentation
```

---

## AgentWithLocalTools

### Description

A **Seattle Hotel Agent** that demonstrates local C# function execution as agent tools. The agent uses a `GetAvailableHotels` function with simulated hotel data to help users find accommodations. Unlike MCP or Foundry tools that execute remotely, this tool runs server-side within the agent process. The project also shows how to use `AIProjectClient` to discover Azure OpenAI connections from an Azure AI Foundry project.

**Key concepts:** `ChatClientAgent`, `AIFunctionFactory.Create`, `AIProjectClient`, project connection discovery, local tool execution, OpenTelemetry integration.

### Architecture

```mermaid
sequenceDiagram
    participant User
    participant Agent as SeattleHotelAgent
    participant Model as Azure OpenAI
    participant Tool as GetAvailableHotels<br/>(Local C# Function)
    participant Project as AIProjectClient

    Note over Agent,Project: Startup: Discover OpenAI endpoint
    Agent->>Project: GetConnection(AzureOpenAIClient)
    Project-->>Agent: OpenAI endpoint URI

    User->>Agent: "Find hotels for Dec 20-25"
    Agent->>Model: Chat completion
    Model-->>Agent: Function call: GetAvailableHotels(...)
    Agent->>Tool: Execute locally (in-process)
    Tool-->>Agent: Filtered hotel list
    Agent->>Model: Tool result
    Model-->>Agent: Formatted response
    Agent-->>User: Hotel recommendations
```

### Source Code

```csharp
// Seattle Hotel Agent - A simple agent with a tool to find hotels in Seattle.
// Uses Microsoft Agent Framework with Azure AI Foundry.
// Ready for deployment to Foundry Hosted Agent service.

using System.ComponentModel;
using System.Globalization;
using System.Text;
using System.ClientModel.Primitives;
using Azure.AI.AgentServer.AgentFramework.Extensions;
using Azure.AI.OpenAI;
using Azure.AI.Projects;
using Azure.Identity;
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

// Get configuration from environment variables
var endpoint = Environment.GetEnvironmentVariable("AZURE_AI_PROJECT_ENDPOINT")
    ?? throw new InvalidOperationException("AZURE_AI_PROJECT_ENDPOINT is not set.");
var deploymentName = Environment.GetEnvironmentVariable("MODEL_DEPLOYMENT_NAME") ?? "gpt-4.1-mini";
Console.WriteLine($"Project Endpoint: {endpoint}");
Console.WriteLine($"Model Deployment: {deploymentName}");
// Simulated hotel data for Seattle
var seattleHotels = new[]
{
    new Hotel("Contoso Suites", 189, 4.5, "Downtown"),
    new Hotel("Fabrikam Residences", 159, 4.2, "Pike Place Market"),
    new Hotel("Alpine Ski House", 249, 4.7, "Seattle Center"),
    new Hotel("Margie's Travel Lodge", 219, 4.4, "Waterfront"),
    new Hotel("Northwind Inn", 139, 4.0, "Capitol Hill"),
    new Hotel("Relecloud Hotel", 99, 3.8, "University District"),
};

[Description("Get available hotels in Seattle for the specified dates. This simulates a call to a hotel availability API.")]
string GetAvailableHotels(
    [Description("Check-in date in YYYY-MM-DD format")] string checkInDate,
    [Description("Check-out date in YYYY-MM-DD format")] string checkOutDate,
    [Description("Maximum price per night in USD (optional, defaults to 500)")] int maxPrice = 500)
{
    try
    {
        // Parse dates
        if (!DateTime.TryParseExact(checkInDate, "yyyy-MM-dd", CultureInfo.InvariantCulture, DateTimeStyles.None, out var checkIn))
        {
            return $"Error parsing check-in date. Please use YYYY-MM-DD format.";
        }

        if (!DateTime.TryParseExact(checkOutDate, "yyyy-MM-dd", CultureInfo.InvariantCulture, DateTimeStyles.None, out var checkOut))
        {
            return $"Error parsing check-out date. Please use YYYY-MM-DD format.";
        }

        // Validate dates
        if (checkOut <= checkIn)
        {
            return "Error: Check-out date must be after check-in date.";
        }

        var nights = (checkOut - checkIn).Days;

        // Filter hotels by price
        var availableHotels = seattleHotels.Where(h => h.PricePerNight <= maxPrice).ToList();

        if (availableHotels.Count == 0)
        {
            return $"No hotels found in Seattle within your budget of ${maxPrice}/night.";
        }

        // Build response
        var result = new StringBuilder();
        result.AppendLine($"Available hotels in Seattle from {checkInDate} to {checkOutDate} ({nights} nights):");
        result.AppendLine();

        foreach (var hotel in availableHotels)
        {
            var totalCost = hotel.PricePerNight * nights;
            result.AppendLine($"**{hotel.Name}**");
            result.AppendLine($"   Location: {hotel.Location}");
            result.AppendLine($"   Rating: {hotel.Rating}/5");
            result.AppendLine($"   ${hotel.PricePerNight}/night (Total: ${totalCost})");
            result.AppendLine();
        }

        return result.ToString();
    }
    catch (Exception ex)
    {
        return $"Error processing request. Details: {ex.Message}";
    }
}

// Create chat client using AIProjectClient to get the OpenAI connection from the project
var credential = new DefaultAzureCredential();
AIProjectClient projectClient = new AIProjectClient(new Uri(endpoint), credential);

// Get the OpenAI connection from the project
ClientConnection connection = projectClient.GetConnection(typeof(AzureOpenAIClient).FullName!);

if (!connection.TryGetLocatorAsUri(out Uri? openAiEndpoint) || openAiEndpoint is null)
{
    throw new InvalidOperationException("Failed to get OpenAI endpoint from project connection.");
}
openAiEndpoint = new Uri($"https://{openAiEndpoint.Host}");
Console.WriteLine($"OpenAI Endpoint: {openAiEndpoint}");

var chatClient = new AzureOpenAIClient(openAiEndpoint, credential)
    .GetChatClient(deploymentName)
    .AsIChatClient()
    .AsBuilder()
    .UseOpenTelemetry(sourceName: "Agents", configure: cfg => cfg.EnableSensitiveData = false)
    .Build();

var agent = new ChatClientAgent(chatClient,
    name: "SeattleHotelAgent",
    instructions: """
        You are a helpful travel assistant specializing in finding hotels in Seattle, Washington.

        When a user asks about hotels in Seattle:
        1. Ask for their check-in and check-out dates if not provided
        2. Ask about their budget preferences if not mentioned
        3. Use the GetAvailableHotels tool to find available options
        4. Present the results in a friendly, informative way
        5. Offer to help with additional questions about the hotels or Seattle

        Be conversational and helpful. If users ask about things outside of Seattle hotels,
        politely let them know you specialize in Seattle hotel recommendations.
        """,
    tools: [AIFunctionFactory.Create(GetAvailableHotels)])
    .AsBuilder()
    .UseOpenTelemetry(sourceName: "Agents", configure: cfg => cfg.EnableSensitiveData = false)
    .Build();

Console.WriteLine("Seattle Hotel Agent Server running on http://localhost:8088");
await agent.RunAIAgentAsync(telemetrySourceName: "Agents");

// Hotel record for simulated data
record Hotel(string Name, int PricePerNight, double Rating, string Location);
```

### Configuration

**agent.yaml**

```yaml
# Unique identifier/name for this agent
name: seattle-hotel-agent
# Brief description of what this agent does
description: >
  A travel assistant agent that helps users find hotels in Seattle.
  Demonstrates local C# tool execution - a key advantage of code-based
  hosted agents over prompt agents.
metadata:
  # Categorization tags for organizing and discovering agents
  authors:
    - Microsoft
  tags:
    - Azure AI AgentServer
    - Microsoft Agent Framework
    - Local Tools
    - Travel Assistant
    - Hotel Search
template:
  name: seattle-hotel-agent
  kind: hosted
  protocols:
    - protocol: responses
      version: v1
  environment_variables:
    - name: AZURE_AI_PROJECT_ENDPOINT
      value: ${AZURE_AI_PROJECT_ENDPOINT}
    - name: MODEL_DEPLOYMENT_NAME
      value: "{{chat}}"
resources:
  - kind: model
    id: gpt-4.1-mini
    name: chat
```

**Environment Variables**

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `AZURE_AI_PROJECT_ENDPOINT` | Yes | - | Azure AI Foundry project endpoint URL |
| `MODEL_DEPLOYMENT_NAME` | No | `gpt-4.1-mini` | Model deployment name |

### NuGet Dependencies

| Package | Version |
|---------|---------|
| Azure.AI.AgentServer.AgentFramework | 1.0.0-beta.6 |
| Azure.AI.Projects | 1.2.0-beta.5 |
| Azure.AI.OpenAI | 2.8.0-beta.1 |
| Azure.Identity | 1.17.1 |
| Microsoft.Extensions.AI.OpenAI | 10.2.0-preview.1.26063.2 |

### How to Run

```bash
cd AgentWithLocalTools
export AZURE_AI_PROJECT_ENDPOINT="https://<your-project>.services.ai.azure.com/"
dotnet run
# Agent listens on http://localhost:8088
# Ask about Seattle hotels with check-in/check-out dates
```

---

## AgentWithTextSearchRag

### Description

Demonstrates **Retrieval-Augmented Generation (RAG)** using the `TextSearchProvider`. Before each model invocation, the provider runs a search against an external knowledge base and injects relevant results into the model context. This sample uses a mock search function simulating a Contoso Outdoors knowledge base covering return policies, shipping guides, and product care instructions.

**Key concepts:** `TextSearchProvider`, `TextSearchProviderOptions`, `AIContextProviderFactory`, pre-invocation context injection, rolling conversation window.

### Architecture

```mermaid
sequenceDiagram
    participant User
    participant Agent
    participant Search as TextSearchProvider<br/>(Mock Knowledge Base)
    participant Model as Azure OpenAI

    User->>Agent: "What is the return policy?"
    Agent->>Search: MockSearchAsync("return policy")
    Search-->>Agent: Contoso Return Policy document
    Agent->>Model: Chat completion<br/>(user message + injected search results)
    Model-->>Agent: Answer citing return policy
    Agent-->>User: "Items may be returned within 30 days..."
```

### Source Code

```csharp
// Copyright (c) Microsoft. All rights reserved.

// This sample shows how to use TextSearchProvider to add retrieval augmented generation (RAG)
// capabilities to an AI agent. The provider runs a search against an external knowledge base
// before each model invocation and injects the results into the model context.

using Azure.AI.AgentServer.AgentFramework.Extensions;
using Azure.AI.OpenAI;
using Azure.Identity;
using Microsoft.Agents.AI;
using Microsoft.Agents.AI.Data;
using Microsoft.Extensions.AI;
using OpenAI;

var endpoint = Environment.GetEnvironmentVariable("AZURE_OPENAI_ENDPOINT") ?? throw new InvalidOperationException("AZURE_OPENAI_ENDPOINT is not set.");
var deploymentName = Environment.GetEnvironmentVariable("AZURE_OPENAI_DEPLOYMENT_NAME") ?? "gpt-4o-mini";

TextSearchProviderOptions textSearchOptions = new()
{
    // Run the search prior to every model invocation and keep a short rolling window of conversation context.
    SearchTime = TextSearchProviderOptions.TextSearchBehavior.BeforeAIInvoke,
    RecentMessageMemoryLimit = 6,
};

AIAgent agent = new AzureOpenAIClient(
    new Uri(endpoint),
    new DefaultAzureCredential())
    .GetChatClient(deploymentName)
    .CreateAIAgent(new ChatClientAgentOptions
    {
        Instructions = "You are a helpful support specialist for Contoso Outdoors. Answer questions using the provided context and cite the source document when available.",
        AIContextProviderFactory = ctx => new TextSearchProvider(MockSearchAsync, ctx.SerializedState, ctx.JsonSerializerOptions, textSearchOptions)
    });

await agent.RunAIAgentAsync();

static Task<IEnumerable<TextSearchProvider.TextSearchResult>> MockSearchAsync(string query, CancellationToken cancellationToken)
{
    // The mock search inspects the user's question and returns pre-defined snippets
    // that resemble documents stored in an external knowledge source.
    List<TextSearchProvider.TextSearchResult> results = new();

    if (query.Contains("return", StringComparison.OrdinalIgnoreCase) || query.Contains("refund", StringComparison.OrdinalIgnoreCase))
    {
        results.Add(new()
        {
            SourceName = "Contoso Outdoors Return Policy",
            SourceLink = "https://contoso.com/policies/returns",
            Text = "Customers may return any item within 30 days of delivery. Items should be unused and include original packaging. Refunds are issued to the original payment method within 5 business days of inspection."
        });
    }

    if (query.Contains("shipping", StringComparison.OrdinalIgnoreCase))
    {
        results.Add(new()
        {
            SourceName = "Contoso Outdoors Shipping Guide",
            SourceLink = "https://contoso.com/help/shipping",
            Text = "Standard shipping is free on orders over $50 and typically arrives in 3-5 business days within the continental United States. Expedited options are available at checkout."
        });
    }

    if (query.Contains("tent", StringComparison.OrdinalIgnoreCase) || query.Contains("fabric", StringComparison.OrdinalIgnoreCase))
    {
        results.Add(new()
        {
            SourceName = "TrailRunner Tent Care Instructions",
            SourceLink = "https://contoso.com/manuals/trailrunner-tent",
            Text = "Clean the tent fabric with lukewarm water and a non-detergent soap. Allow it to air dry completely before storage and avoid prolonged UV exposure to extend the lifespan of the waterproof coating."
        });
    }

    return Task.FromResult<IEnumerable<TextSearchProvider.TextSearchResult>>(results);
}
```

### Configuration

**agent.yaml**

```yaml
name: AgentWithTextSearchRag
displayName: "Text Search RAG Agent"
description: >
  An AI agent that uses TextSearchProvider for retrieval augmented generation (RAG) capabilities.
  The agent runs searches against an external knowledge base before each model invocation and
  injects the results into the model context. It can answer questions about Contoso Outdoors
  policies and products, including return policies, refunds, shipping options, and product care
  instructions such as tent maintenance.
metadata:
  authors:
    - Microsoft Agent Framework Team
  tags:
    - Azure AI AgentServer
    - Microsoft Agent Framework
    - Retrieval-Augmented Generation
    - RAG
template:
  kind: hosted
  name: AgentWithTextSearchRag
  protocols:
    - protocol: responses
      version: v1
  environment_variables:
    - name: AZURE_OPENAI_ENDPOINT
      value: ${AZURE_OPENAI_ENDPOINT}
    - name: AZURE_OPENAI_DEPLOYMENT_NAME
      value: "{{chat}}"
resources:
  - name: chat
    kind: model
    id: gpt-4o-mini
```

**Environment Variables**

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `AZURE_OPENAI_ENDPOINT` | Yes | - | Azure OpenAI service endpoint URL |
| `AZURE_OPENAI_DEPLOYMENT_NAME` | No | `gpt-4o-mini` | Model deployment name |

### NuGet Dependencies

| Package | Version |
|---------|---------|
| Azure.AI.AgentServer.AgentFramework | 1.0.0-beta.8 |
| Azure.AI.OpenAI | 2.5.0-beta.1 |
| Azure.Identity | 1.17.0 |
| Microsoft.Agents.AI.OpenAI | 1.0.0-preview.251125.1 |
| Microsoft.Extensions.AI.OpenAI | 10.0.1-preview.1.25571.5 |

### How to Run

```bash
cd AgentWithTextSearchRag
export AZURE_OPENAI_ENDPOINT="https://<your-resource>.openai.azure.com/"
dotnet run
# Agent listens on http://localhost:8088
# Ask about Contoso Outdoors return policies, shipping, or tent care
```

---

## AgentWithTools

### Description

Demonstrates using **Foundry Tools** — server-managed tool connections including MCP servers and Code Interpreter. The agent connects to tools via a `TOOL_CONNECTION_ID` using the `.UseFoundryTools()` middleware, which registers both an MCP connection (for Microsoft Learn documentation) and a Code Interpreter. Unlike `AgentWithHostedMCP`, tools are configured via Foundry project connections rather than inline MCP server definitions.

**Key concepts:** `.UseFoundryTools()` middleware, Foundry tool connections, MCP via project connection, Code Interpreter, OpenTelemetry.

### Architecture

```mermaid
sequenceDiagram
    participant User
    participant Agent as AgentWithTools
    participant Middleware as UseFoundryTools<br/>Middleware
    participant Model as Azure OpenAI
    participant MCP as MCP Server<br/>(via Connection)
    participant Code as Code Interpreter

    User->>Agent: "Summarize this Azure doc"
    Agent->>Middleware: Intercept request
    Middleware->>Model: Chat completion (with tool definitions)
    Model-->>Middleware: Tool call: microsoft_docs_fetch(url)
    Middleware->>MCP: Execute via project connection
    MCP-->>Middleware: Document content
    Middleware->>Model: Tool result
    Model-->>Middleware: Tool call: code_interpreter(...)
    Middleware->>Code: Execute code
    Code-->>Middleware: Code output
    Middleware->>Model: Tool result
    Model-->>Agent: Final response
    Agent-->>User: Summary with code examples
```

### Source Code

```csharp
using Azure.AI.AgentServer.AgentFramework.Extensions;
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;
using Azure.AI.OpenAI;
using Azure.Identity;

// Get configuration from environment variables
var openAiEndpoint = Environment.GetEnvironmentVariable("AZURE_OPENAI_ENDPOINT") ?? throw new InvalidOperationException("AZURE_OPENAI_ENDPOINT is not set.");
var deploymentName = Environment.GetEnvironmentVariable("AZURE_OPENAI_DEPLOYMENT_NAME") ?? "gpt-4o-mini";
var toolConnectionId = Environment.GetEnvironmentVariable("TOOL_CONNECTION_ID") ?? throw new InvalidOperationException("TOOL_CONNECTION_ID is not set.");

var credential = new DefaultAzureCredential();

// Create chat client
var chatClient = new AzureOpenAIClient(new Uri(openAiEndpoint), credential)
    .GetChatClient(deploymentName)
    .AsIChatClient()
    .AsBuilder()
    .UseFoundryTools(new { type = "mcp", project_connection_id = toolConnectionId }, new { type = "code_interpreter" })
    .UseOpenTelemetry(sourceName: "Agents", configure: (cfg) => cfg.EnableSensitiveData = true)
    .Build();


var agent = new ChatClientAgent(chatClient,
      name: "AgentWithTools",
      instructions: @"You are a helpful assistant with access to tools for fetching Microsoft documentation.

  IMPORTANT: When the user asks about Microsoft Learn articles or documentation:
  1. You MUST use the microsoft_docs_fetch tool to retrieve the actual content
  2. Do NOT rely on your training data
  3. Always fetch the latest information from the provided URL

  Available tools:
  - microsoft_docs_fetch: Fetches and converts Microsoft Learn documentation
  - microsoft_docs_search: Searches Microsoft/Azure documentation
  - microsoft_code_sample_search: Searches for code examples")
      .AsBuilder()
      .UseOpenTelemetry(sourceName: "Agents", configure: (cfg) => cfg.EnableSensitiveData = true)
      .Build();

// Run agent with tool support using ToolDefinition objects
await agent.RunAIAgentAsync(telemetrySourceName: "Agents");
```

### Configuration

**agent.yaml**

```yaml
name: AgentWithTools
displayName: "Agent with Tools"
description: >
  An AI agent that uses Foundry tools (MCP and code interpreter) with Azure OpenAI Responses.
  The agent can fetch Microsoft Learn documentation and run code when needed.
metadata:
  authors:
    - Microsoft Agent Framework Team
  tags:
    - Azure AI AgentServer
    - Microsoft Agent Framework
    - Tools
    - MCP
    - Code Interpreter
template:
  kind: hosted
  name: AgentWithTools
  protocols:
    - protocol: responses
      version: v1
  environment_variables:
    - name: AZURE_OPENAI_ENDPOINT
      value: ${AZURE_OPENAI_ENDPOINT}
    - name: AZURE_OPENAI_DEPLOYMENT_NAME
      value: "{{chat}}"
    - name: TOOL_CONNECTION_ID
      value: ${TOOL_CONNECTION_ID}
resources:
  - name: chat
    kind: model
    id: gpt-4o-mini
```

**Environment Variables**

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `AZURE_OPENAI_ENDPOINT` | Yes | - | Azure OpenAI service endpoint URL |
| `AZURE_OPENAI_DEPLOYMENT_NAME` | No | `gpt-4o-mini` | Model deployment name |
| `TOOL_CONNECTION_ID` | Yes | - | Foundry project tool connection identifier |

### NuGet Dependencies

| Package | Version |
|---------|---------|
| Azure.AI.AgentServer.AgentFramework | 1.0.0-beta.8 |
| Microsoft.Agents.AI.OpenAI | 1.0.0-preview.251125.1 |
| Azure.AI.OpenAI | 2.5.0-beta.1 |
| Azure.Identity | 1.17.0 |
| Microsoft.Extensions.AI.OpenAI | 10.0.1-preview.1.25571.5 |

### How to Run

```bash
cd AgentWithTools
export AZURE_OPENAI_ENDPOINT="https://<your-resource>.openai.azure.com/"
export TOOL_CONNECTION_ID="<your-foundry-tool-connection-id>"
dotnet run
# Agent listens on http://localhost:8088
# Ask about Microsoft Learn documentation or request code execution
```

---

## Common Patterns

### Authentication

All projects use Azure Identity for authentication. Two credential types are used:

| Credential | Projects | Use Case |
|------------|----------|----------|
| `DefaultAzureCredential` | AgentsInWorkflows, AgentWithHostedMCP, AgentWithLocalTools, AgentWithTextSearchRag, AgentWithTools | Production-ready credential chain (managed identity, CLI, environment, etc.) |
| `AzureCliCredential` | AgentThreadAndHITL | Development-only, requires `az login` |

### Agent Creation

Two primary patterns for creating agents:

**1. Extension method on chat/response client** — Used when you want the framework to manage the agent lifecycle:

```csharp
// Via Chat Completions
agent = azureOpenAIClient.GetChatClient(deployment).CreateAIAgent(instructions: "...", tools: [...]);

// Via Responses API (supports hosted MCP)
agent = azureOpenAIClient.GetOpenAIResponseClient(deployment).CreateAIAgent(instructions: "...", tools: [...]);
```

**2. `ChatClientAgent` constructor** — Used when you need more control over the `IChatClient` pipeline (middleware, telemetry):

```csharp
var chatClient = azureOpenAIClient.GetChatClient(deployment)
    .AsIChatClient()
    .AsBuilder()
    .UseFoundryTools(...)
    .UseOpenTelemetry(...)
    .Build();

var agent = new ChatClientAgent(chatClient, name: "...", instructions: "...", tools: [...]);
```

### Tool Integration

| Pattern | Example Project | How It Works |
|---------|----------------|-------------|
| **Local C# functions** | AgentWithLocalTools | `AIFunctionFactory.Create(method)` wraps a local method as a tool. Executed in-process. |
| **Approval-gated functions** | AgentThreadAndHITL | `ApprovalRequiredAIFunction` wraps a tool to require human approval before execution. |
| **Hosted MCP server** | AgentWithHostedMCP | `HostedMcpServerTool` defines an MCP server URL. The Responses API invokes tools server-side. |
| **Foundry tool connections** | AgentWithTools | `.UseFoundryTools()` middleware registers tools via Foundry project connection IDs. |
| **RAG context injection** | AgentWithTextSearchRag | `TextSearchProvider` runs a search callback before each model invocation and injects results. |

### Deployment

All projects follow the same deployment pattern:

1. **Dockerfile** — Multi-stage build (SDK image for build, ASP.NET runtime image for production)
2. **agent.yaml** — Agent metadata, protocol configuration, environment variables, and model resource declarations
3. **Azure Developer CLI (`azd`)** — Deploy using `azd up` which reads the `agent.yaml` manifest

The `agent.yaml` `template.protocols` section declares the API protocol (all samples use `responses v1`), and the `resources` section maps model aliases used in environment variable placeholders (`{{chat}}`) to actual model deployment IDs.
