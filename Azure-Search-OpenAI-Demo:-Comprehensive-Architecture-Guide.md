# Azure Search OpenAI Demo: Comprehensive Architecture Guide

This document provides a deep-dive architectural reference for developers working on or extending the [Azure Search OpenAI Demo](https://github.com/Azure-Samples/azure-search-openai-demo). It covers the full stack: backend, frontend, RAG pipeline, data ingestion, authentication, infrastructure, and extension patterns.

> **Audience:** Developers who need to understand the internals of this system in order to modify, extend, or debug it. This is not a getting-started guide; see the main [README](../README.md) for setup instructions.

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Backend Architecture](#2-backend-architecture)
3. [RAG Pipeline Deep Dive](#3-rag-pipeline-deep-dive)
4. [Frontend Architecture](#4-frontend-architecture)
5. [Data Ingestion Pipeline](#5-data-ingestion-pipeline)
6. [Authentication and Access Control](#6-authentication-and-access-control)
7. [Infrastructure and Deployment](#7-infrastructure-and-deployment)
8. [Extension Guide](#8-extension-guide)

---

## 1. System Overview

### What This Application Does

This is a Retrieval Augmented Generation (RAG) chat application that lets users interact with their own documents using Azure OpenAI and Azure AI Search. Users ask questions in natural language, and the system retrieves relevant document chunks from a search index, then uses a large language model to synthesize an answer grounded in those sources, with inline citations.

### Technology Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, TypeScript, Vite, Fluent UI |
| Backend | Python 3.10+, Quart (async), Azure SDK |
| LLM | Azure OpenAI (GPT-4o-mini, GPT-4o, o1, o3, o4-mini, gpt-5) |
| Search | Azure AI Search (hybrid: full-text + vector + semantic ranking) |
| Embeddings | text-embedding-ada-002 / text-embedding-3-small/large |
| Storage | Azure Blob Storage, Azure Data Lake Storage Gen2 |
| Auth | Microsoft Entra ID (MSAL.js + OBO flow) |
| Ingestion | prepdocs CLI or Azure Functions (cloud pipeline) |
| Hosting | Azure Container Apps (default) or Azure App Service |
| Telemetry | Azure Monitor / Application Insights + OpenTelemetry |
| IaC | Bicep, deployed via Azure Developer CLI (`azd`) |

### System Architecture

```mermaid
graph TB
    subgraph "Client"
        Browser["Browser<br/>(React/TypeScript)"]
    end

    subgraph "Backend (Quart)"
        API["app.py<br/>Routes & setup_clients()"]
        CRR["ChatReadRetrieveRead<br/>Approach"]
        PM["PromptManager<br/>(Jinja2 templates)"]
        Auth["AuthenticationHelper<br/>(JWT + OBO)"]
        BM["BlobManager"]
    end

    subgraph "Azure AI Services"
        OpenAI["Azure OpenAI<br/>Chat + Embeddings"]
        Search["Azure AI Search<br/>Vector + Semantic"]
        KB["Knowledge Base<br/>(Agentic Retrieval)"]
        DocIntel["Document Intelligence"]
        Vision["Azure AI Vision"]
        Speech["Azure Speech"]
    end

    subgraph "Storage"
        Blob["Blob Storage<br/>(documents)"]
        ADLS["ADLS Gen2<br/>(user uploads)"]
        Cosmos["Cosmos DB<br/>(chat history)"]
    end

    subgraph "Data Ingestion"
        PrepDocs["prepdocs.py CLI"]
        Functions["Azure Functions<br/>(cloud pipeline)"]
    end

    subgraph "Platform"
        ContainerApps["Container Apps<br/>/ App Service"]
        AppInsights["Application Insights"]
        Entra["Microsoft Entra ID"]
    end

    Browser -- "POST /chat/stream" --> API
    API --> Auth
    API --> CRR
    CRR --> PM
    CRR -- "query rewrite + answer" --> OpenAI
    CRR -- "vector/text search" --> Search
    CRR -- "agentic retrieval" --> KB
    API --> BM
    BM --> Blob
    BM --> ADLS

    PrepDocs -- "parse, chunk, embed, index" --> Search
    PrepDocs --> DocIntel
    PrepDocs --> OpenAI
    Functions --> Search
    Functions --> DocIntel

    ContainerApps --> API
    API --> AppInsights
    Browser --> Entra
    Auth --> Entra
    API --> Cosmos

    classDef client fill:#e1f5fe,stroke:#0288d1
    classDef backend fill:#f3e5f5,stroke:#7b1fa2
    classDef azure fill:#e8f5e9,stroke:#388e3c
    classDef storage fill:#fff3e0,stroke:#f57c00
    classDef platform fill:#fce4ec,stroke:#c62828
    classDef ingestion fill:#f1f8e9,stroke:#558b2f

    class Browser client
    class API,CRR,PM,Auth,BM backend
    class OpenAI,Search,KB,DocIntel,Vision,Speech azure
    class Blob,ADLS,Cosmos storage
    class ContainerApps,AppInsights,Entra platform
    class PrepDocs,Functions ingestion
```

### Repository Structure

```mermaid
graph LR
    Root["azure-search-openai-demo/"]

    Root --> App["app/"]
    App --> BE["backend/<br/>Quart API + approaches"]
    App --> FE["frontend/<br/>React SPA"]
    App --> Func["functions/<br/>Azure Functions<br/>(cloud ingestion)"]

    Root --> Infra["infra/<br/>Bicep IaC templates"]
    Root --> Scripts["scripts/<br/>Auth, ingestion,<br/>deployment helpers"]
    Root --> Tests["tests/<br/>Unit, integration,<br/>e2e (Playwright)"]
    Root --> Docs["docs/<br/>Architecture, guides"]

    BE --> Approaches["approaches/<br/>RAG strategies + prompts"]
    BE --> Prepdocslib["prepdocslib/<br/>Ingestion library"]
    BE --> Core["core/<br/>Auth + session helpers"]

    classDef dir fill:#e3f2fd,stroke:#1565c0
    class Root,App,BE,FE,Func,Infra,Scripts,Tests,Docs,Approaches,Prepdocslib,Core dir
```

---

## 2. Backend Architecture

### Application Factory and Startup

The backend is a Quart application (async Flask). The entry point is `create_app()` in `app/backend/app.py`.

**`create_app()`** does the following:
1. Creates the `Quart` app instance
2. Registers the main blueprint (`bp`) containing all routes
3. Registers the Cosmos DB chat history blueprint
4. Configures Azure Monitor / OpenTelemetry instrumentation (if `APPLICATIONINSIGHTS_CONNECTION_STRING` is set)
5. Sets up CORS (if `ALLOWED_ORIGIN` is set)
6. Configures logging levels

Before the first request is served, the `@bp.before_app_serving` hook `setup_clients()` initializes all Azure SDK clients and stores them in `current_app.config`.

### Startup Sequence

```mermaid
sequenceDiagram
    participant App as create_app()
    participant BP as Blueprint
    participant Setup as setup_clients()
    participant Cred as Azure Credential
    participant Clients as Azure SDK Clients
    participant Approach as ChatReadRetrieveRead

    App->>BP: register_blueprint(bp)
    App->>App: Configure telemetry, CORS, logging
    Note over App: App ready, waiting for first request

    BP->>Setup: @before_app_serving
    Setup->>Cred: ManagedIdentityCredential (Azure)<br/>or AzureDeveloperCliCredential (local)
    Setup->>Clients: SearchClient(endpoint, index)
    Setup->>Clients: KnowledgeBaseRetrievalClient(endpoint, kb_name)
    Setup->>Clients: BlobManager(storage_endpoint)
    Setup->>Clients: AuthenticationHelper(search_index, config)
    Setup->>Clients: setup_openai_client(host, credential)
    Setup->>Clients: PromptManager()

    opt USE_USER_UPLOAD
        Setup->>Clients: AdlsBlobManager + UploadUserFileStrategy
    end

    Setup->>Approach: ChatReadRetrieveReadApproach(<br/>search_client, openai_client,<br/>knowledgebase_client, prompt_manager, ...)
    Setup->>App: Store all in current_app.config[CONFIG_*]
```

### Route Map

| Method | Path | Decorator | Description |
|--------|------|-----------|-------------|
| GET | `/` | - | Serve `index.html` (React SPA) |
| GET | `/redirect` | - | Empty page for MSAL redirect |
| GET | `/favicon.ico` | - | Favicon |
| GET | `/assets/<path>` | - | Static assets |
| GET | `/content/<path>` | `@authenticated_path` | Serve blob content (with ACL checks) |
| POST | `/chat` | `@authenticated` | Non-streaming chat (JSON response) |
| POST | `/chat/stream` | `@authenticated` | Streaming chat (NDJSON SSE) |
| GET | `/auth_setup` | - | MSAL.js configuration for client |
| GET | `/config` | - | Feature flags for frontend UI |
| POST | `/speech` | - | Text-to-speech synthesis |
| POST | `/upload` | `@authenticated` | Upload user document |
| POST | `/delete_uploaded` | `@authenticated` | Delete user document |
| GET | `/list_uploaded` | `@authenticated` | List user documents |

### Route Diagram

```mermaid
graph TD
    Routes["Backend Routes"]

    Routes --> Static["Static Assets"]
    Static --> Index["GET /"]
    Static --> Redirect["GET /redirect"]
    Static --> Favicon["GET /favicon.ico"]
    Static --> Assets["GET /assets/*"]

    Routes --> Chat["Chat Endpoints"]
    Chat --> ChatSync["POST /chat<br/>@authenticated"]
    Chat --> ChatStream["POST /chat/stream<br/>@authenticated"]

    Routes --> Content["Content"]
    Content --> ContentFile["GET /content/<path><br/>@authenticated_path"]

    Routes --> Config["Configuration"]
    Config --> AuthSetup["GET /auth_setup"]
    Config --> ConfigRoute["GET /config"]

    Routes --> UserFiles["User Files<br/>(requires upload enabled)"]
    UserFiles --> Upload["POST /upload<br/>@authenticated"]
    UserFiles --> Delete["POST /delete_uploaded<br/>@authenticated"]
    UserFiles --> List["GET /list_uploaded<br/>@authenticated"]

    Routes --> SpeechRoute["POST /speech"]

    classDef auth fill:#ffcdd2,stroke:#c62828
    classDef open fill:#c8e6c9,stroke:#2e7d32
    classDef authPath fill:#ffe0b2,stroke:#ef6c00

    class ChatSync,ChatStream,Upload,Delete,List auth
    class Index,Redirect,Favicon,Assets,AuthSetup,ConfigRoute,SpeechRoute open
    class ContentFile authPath
```

### Class Hierarchy

```mermaid
classDiagram
    class Approach {
        <<abstract>>
        +SearchClient search_client
        +AsyncOpenAI openai_client
        +PromptManager prompt_manager
        +GPT_REASONING_MODELS dict
        +search() list~Document~
        +rewrite_query() RewriteQueryResult
        +run_agentic_retrieval() AgenticRetrievalResults
        +create_chat_completion() Awaitable
        +compute_text_embedding() VectorizedQuery
        +get_sources_content() DataPoints
        +run()* dict
        +run_stream()* AsyncGenerator
    }

    class ChatReadRetrieveReadApproach {
        +KnowledgeBaseRetrievalClient knowledgebase_client
        +run_until_final_call() tuple
        +run_search_approach() ExtraInfo
        +run_agentic_retrieval_approach() ExtraInfo
        +run_without_streaming() dict
        +run_with_streaming() AsyncGenerator
    }

    class PromptManager {
        +Environment env
        +build_system_prompt() SystemMessage
        +build_user_prompt() UserMessage
        +build_conversation() list~Message~
        +load_tools() list~ToolParam~
    }

    class AuthenticationHelper {
        +bool use_authentication
        +bool enforce_access_control
        +get_auth_claims_if_enabled() dict
        +check_path_auth() bool
        +validate_access_token() void
    }

    class BlobManager {
        +upload_blob() str
        +download_blob() tuple
        +remove_blob() void
    }

    class AdlsBlobManager {
        +upload_blob() str
        +download_blob() tuple
        +remove_blob() void
        +list_blobs() list
    }

    Approach <|-- ChatReadRetrieveReadApproach
    ChatReadRetrieveReadApproach --> PromptManager : uses
    ChatReadRetrieveReadApproach --> BlobManager : downloads images
    BlobManager <|-- AdlsBlobManager
```

### Key Code: `@authenticated` Decorator

The `@authenticated` decorator (from `app/backend/decorators.py`) extracts and validates the JWT token from the request, then passes the resulting auth claims to the route handler:

```python
# app/backend/decorators.py

def authenticated(route_fn: _C) -> _C:
    """
    Decorator for routes that might require access control.
    Unpacks Authorization header information into an auth_claims dictionary.
    """
    @wraps(route_fn)
    async def auth_handler(*args, **kwargs):
        auth_helper = current_app.config[CONFIG_AUTH_CLIENT]
        try:
            auth_claims = await auth_helper.get_auth_claims_if_enabled(request.headers)
        except AuthError:
            abort(403)
        return await route_fn(auth_claims, *args, **kwargs)
    return cast(_C, auth_handler)
```

### Key Code: `/chat/stream` Route

The streaming chat endpoint demonstrates the SSE pattern. The response is an NDJSON stream where each line is a JSON object:

```python
# app/backend/app.py (lines 235-264)

@bp.route("/chat/stream", methods=["POST"])
@authenticated
async def chat_stream(auth_claims: dict[str, Any]):
    if not request.is_json:
        return jsonify({"error": "request must be json"}), 415
    request_json = await request.get_json()
    context = request_json.get("context", {})
    context["auth_claims"] = auth_claims
    try:
        approach: Approach = cast(Approach, current_app.config[CONFIG_CHAT_APPROACH])
        session_state = request_json.get("session_state")
        if session_state is None:
            session_state = create_session_id(
                current_app.config[CONFIG_CHAT_HISTORY_COSMOS_ENABLED],
                current_app.config[CONFIG_CHAT_HISTORY_BROWSER_ENABLED],
            )
        result = await approach.run_stream(
            request_json["messages"],
            context=context,
            session_state=session_state,
        )
        response = await make_response(format_as_ndjson(result))
        response.timeout = None
        response.mimetype = "application/json-lines"
        return response
    except Exception as error:
        return error_response(error, "/chat")
```

### Key Code: `format_as_ndjson()` Streaming Helper

Each chunk from the approach's async generator is serialized as a JSON line:

```python
# app/backend/app.py (lines 197-203)

async def format_as_ndjson(r: AsyncGenerator[dict, None]) -> AsyncGenerator[str, None]:
    try:
        async for event in r:
            yield json.dumps(event, ensure_ascii=False, cls=JSONEncoder) + "\n"
    except Exception as error:
        logging.exception("Exception while generating response stream: %s", error)
        yield json.dumps(error_dict(error))
```

---

## 3. RAG Pipeline Deep Dive

The heart of the application is the `ChatReadRetrieveReadApproach` class. It implements two retrieval strategies that can be selected at runtime via the `use_agentic_knowledgebase` override.

### Standard Search Flow

The classic RAG pattern: query rewrite, search, answer generation.

```mermaid
sequenceDiagram
    participant User
    participant API as /chat/stream
    participant CRR as ChatReadRetrieveRead
    participant LLM as Azure OpenAI
    participant Search as Azure AI Search
    participant Blob as Blob Storage

    User->>API: POST {messages, context}
    API->>CRR: run_stream(messages, context)
    CRR->>CRR: run_until_final_call()

    Note over CRR: STEP 1: Query Rewrite
    CRR->>LLM: chat.completions.create(<br/>query_rewrite.system.jinja2 prompt,<br/>tools=[search_query])
    LLM-->>CRR: tool_call: {search_query: "optimized query"}

    Note over CRR: STEP 2: Search
    opt Vector Search enabled
        CRR->>LLM: embeddings.create(query)
        LLM-->>CRR: vector [1536 dims]
    end
    CRR->>Search: search(text + vectors,<br/>semantic_ranker, filters)
    Search-->>CRR: Documents with scores

    Note over CRR: STEP 3: Build prompt
    CRR->>CRR: get_sources_content() -> DataPoints
    CRR->>CRR: PromptManager.build_conversation(<br/>system=chat_answer.system.jinja2,<br/>user=chat_answer.user.jinja2)

    Note over CRR: STEP 4: Generate answer
    CRR->>LLM: chat.completions.create(<br/>system + history + user+sources,<br/>stream=True)
    LLM-->>CRR: Streaming chunks
    CRR-->>API: AsyncGenerator[dict]
    API-->>User: NDJSON stream
```

### Agentic Retrieval Flow

Uses Azure AI Search's Knowledge Base API for multi-step, reasoning-driven retrieval. The knowledge base agent autonomously plans queries, executes them across configured sources (search index, web, SharePoint), and optionally synthesizes an answer.

```mermaid
sequenceDiagram
    participant User
    participant CRR as ChatReadRetrieveRead
    participant KB as KnowledgeBase<br/>Retrieval Client
    participant LLM as Azure OpenAI

    User->>CRR: run_until_final_call()
    CRR->>CRR: run_agentic_retrieval_approach()
    CRR->>CRR: _select_knowledgebase_client()<br/>(index / index+web / index+sp / all)

    opt Minimal reasoning effort
        CRR->>LLM: rewrite_query() -> optimized query
        LLM-->>CRR: search_query
        CRR->>CRR: Build intents from rewritten query
    end
    opt Low/Medium reasoning effort
        CRR->>CRR: Build KnowledgeBaseMessages<br/>from conversation history
    end

    CRR->>KB: retrieve(KnowledgeBaseRetrievalRequest)
    Note over KB: Agent plans activities,<br/>executes searches across sources,<br/>optionally synthesizes answer
    KB-->>CRR: KnowledgeBaseRetrievalResponse<br/>(activities, references, response)

    CRR->>CRR: Extract documents, web results,<br/>SharePoint results from references
    CRR->>CRR: get_sources_content() -> DataPoints

    alt Answer already synthesized (web source)
        CRR->>CRR: Replace [ref_id:X] tokens with citations
        CRR-->>User: Return synthesized answer directly
    else No synthesized answer
        CRR->>CRR: build_conversation() with sources
        CRR->>LLM: chat.completions.create()
        LLM-->>CRR: Generated answer
        CRR-->>User: Stream/return answer
    end
```

### `run_until_final_call` Decision Tree

This is the central orchestration method that decides which retrieval path to take:

```mermaid
flowchart TD
    Start["run_until_final_call()"] --> CheckAgentic{"use_agentic_knowledgebase<br/>override?"}

    CheckAgentic -- Yes --> Agentic["run_agentic_retrieval_approach()"]
    CheckAgentic -- No --> Standard["run_search_approach()"]

    Standard --> QueryRewrite["LLM: Rewrite query"]
    QueryRewrite --> VectorSearch{"Vector search<br/>enabled?"}
    VectorSearch -- Yes --> ComputeEmb["Compute text/image embeddings"]
    VectorSearch -- No --> TextSearch["Text-only search"]
    ComputeEmb --> Search["Azure AI Search: hybrid search"]
    TextSearch --> Search
    Search --> Sources["Extract DataPoints from results"]
    Sources --> BuildPrompt

    Agentic --> SelectClient["Select KB client<br/>(index / web / sp combinations)"]
    SelectClient --> KBRetrieve["KnowledgeBase.retrieve()"]
    KBRetrieve --> ExtractRefs["Extract documents, web, SP references"]
    ExtractRefs --> CheckAnswer{"Answer already<br/>synthesized?"}
    CheckAnswer -- Yes --> ReturnDirect["Return answer directly<br/>(skip LLM call)"]
    CheckAnswer -- No --> BuildPrompt

    BuildPrompt["PromptManager.build_conversation()<br/>system + history + user + sources"]
    BuildPrompt --> FinalCall["create_chat_completion()<br/>(streaming or non-streaming)"]

    classDef decision fill:#fff3e0,stroke:#ef6c00
    classDef action fill:#e3f2fd,stroke:#1565c0
    classDef terminal fill:#e8f5e9,stroke:#2e7d32

    class CheckAgentic,VectorSearch,CheckAnswer decision
    class QueryRewrite,ComputeEmb,TextSearch,Search,Sources,SelectClient,KBRetrieve,ExtractRefs,BuildPrompt,FinalCall action
    class ReturnDirect terminal
```

### Prompt Template System

The `PromptManager` uses Jinja2 templates to construct the messages array sent to the LLM. Templates are stored in `app/backend/approaches/prompts/`.

```mermaid
graph LR
    subgraph "Templates"
        QR["query_rewrite.system.jinja2"]
        CS["chat_answer.system.jinja2"]
        CU["chat_answer.user.jinja2"]
        Tools["chat_query_rewrite_tools.json"]
    end

    subgraph "PromptManager"
        BSP["build_system_prompt()"]
        BUP["build_user_prompt()"]
        BC["build_conversation()"]
        LT["load_tools()"]
    end

    subgraph "Output: messages array"
        Sys["{'role': 'system', 'content': ...}"]
        Hist["...past messages (history)..."]
        Usr["{'role': 'user', 'content': query + sources}"]
    end

    QR --> BSP
    CS --> BSP
    CU --> BUP
    Tools --> LT

    BSP --> BC
    BUP --> BC
    BC --> Sys
    BC --> Hist
    BC --> Usr

    classDef template fill:#e8eaf6,stroke:#283593
    classDef manager fill:#fce4ec,stroke:#880e4f
    classDef output fill:#e0f2f1,stroke:#004d40

    class QR,CS,CU,Tools template
    class BSP,BUP,BC,LT manager
    class Sys,Hist,Usr output
```

### Reasoning Model Support

The `Approach` base class maintains a registry of GPT reasoning models with their capabilities:

| Model | Streaming | Minimal Effort |
|-------|-----------|----------------|
| o1 | No | No |
| o3 | Yes | No |
| o3-mini | Yes | No |
| o4-mini | Yes | No |
| gpt-5 | Yes | Yes |
| gpt-5-nano | Yes | Yes |
| gpt-5-mini | Yes | Yes |

For reasoning models, the system:
- Uses `max_completion_tokens` instead of `max_tokens`
- Sets `reasoning_effort` parameter (minimal, low, medium, high)
- Uses a higher default token limit (8192 vs 1024)
- Omits `temperature` parameter

### Key Code: Query Rewrite Template

This Jinja2 template instructs the LLM to convert a conversational question into a search query:

```
{# app/backend/approaches/prompts/query_rewrite.system.jinja2 #}

Below is a history of the conversation so far, and a new question asked
by the user that needs to be answered by searching in a knowledge base.
You have access to Azure AI Search index with 100's of documents.
Generate a search query based on the conversation and the new question.
Do not include cited source filenames and document names e.g. info.txt
or doc.pdf in the search query terms.
Do not include any text inside [] or <<>> in the search query terms.
Do not include any special characters like '+'.
If the question is not in English, translate the question to English
before generating the search query.
If you cannot generate a search query, return just the number 0.

Generate search query for: How did crypto do last year?
Search query: Summarize Cryptocurrency Market Dynamics from last year

Generate search query for: What are my health plans?
Search query: Show available health plans

{% if past_messages %}
Conversation history:
{% for message in past_messages %}
{{ message["role"] }}:
{{ message["content"] }}
{% endfor %}
{% endif %}

Generate search query for: {{ user_query }}
```

### Key Code: Answer System Prompt

```
{# app/backend/approaches/prompts/chat_answer.system.jinja2 #}

{% if override_prompt %}
{{ override_prompt }}
{% else %}
Assistant helps the company employees with their questions about
internal documents. Be brief in your answers.
Answer ONLY with the facts listed in the list of sources below.
If there isn't enough information below, say you don't know.
Do not generate answers that don't use the sources below.
If asking a clarifying question to the user would help, ask the question.
If the question is not in English, answer in the language used
in the question.
Each source has a name followed by colon and the actual information,
always include the source name for each fact you use in the response.
Use square brackets to reference the source, for example [info1.txt].
Don't combine sources, list each source separately,
for example [info1.txt][info2.pdf].

Possible citations for current question:
{% for citation in citations %} [{{ citation }}] {% endfor %}
{{ injected_prompt }}
{% endif %}

{% if include_follow_up_questions %}
Generate 3 very brief follow-up questions that the user would
likely ask next.
Enclose the follow-up questions in double angle brackets. Example:
<<Are there exclusions for prescriptions?>>
<<Which pharmacies can be ordered from?>>
<<What is the limit for over-the-counter medication?>>
Do not repeat questions that have already been asked.
Make sure the last question ends with ">>".
{% endif %}
```

### Key Code: Answer User Prompt

The user message includes the original question and all retrieved text sources:

```
{# app/backend/approaches/prompts/chat_answer.user.jinja2 #}

{{ user_query }}

{% if text_sources is defined and text_sources %}
Sources:
{% for text_source in text_sources %}
{{ text_source }}
{% endfor %}
{% endif %}
```

### Key Code: `run_until_final_call()`

This is the central orchestration method (simplified for clarity):

```python
# app/backend/approaches/chatreadretrieveread.py (lines 252-336)

async def run_until_final_call(self, messages, overrides, auth_claims, should_stream=False):
    use_agentic = True if overrides.get("use_agentic_knowledgebase") else False
    original_user_query = messages[-1]["content"]

    if use_agentic:
        extra_info = await self.run_agentic_retrieval_approach(messages, overrides, auth_claims)
    else:
        extra_info = await self.run_search_approach(messages, overrides, auth_claims)

    if extra_info.answer:
        # Agentic retrieval already provided an answer; skip LLM call
        async def return_answer() -> ChatCompletion:
            return ChatCompletion(id="no-final-call", ...)
        return (extra_info, return_answer())

    # Build the final conversation with sources injected
    messages = self.prompt_manager.build_conversation(
        system_template_path="chat_answer.system.jinja2",
        system_template_variables={...},  # citations, follow-up config
        user_template_path="chat_answer.user.jinja2",
        user_template_variables={
            "user_query": original_user_query,
            "text_sources": extra_info.data_points.text,
        },
        user_image_sources=extra_info.data_points.images,
        past_messages=messages[:-1],
    )

    chat_coroutine = self.create_chat_completion(
        self.chatgpt_deployment, self.chatgpt_model,
        messages, overrides,
        self.get_response_token_limit(self.chatgpt_model, 1024),
        should_stream,
    )
    return (extra_info, chat_coroutine)
```

### Key Code: `search()` Method

The base `Approach.search()` method handles both semantic and non-semantic search paths:

```python
# app/backend/approaches/approach.py (lines 294-363)

async def search(self, top, query_text, filter, vectors,
                 use_text_search, use_vector_search,
                 use_semantic_ranker, use_semantic_captions,
                 minimum_search_score=None, minimum_reranker_score=None,
                 use_query_rewriting=None, access_token=None) -> list[Document]:
    search_text = query_text if use_text_search else ""
    search_vectors = vectors if use_vector_search else []

    if use_semantic_ranker:
        results = await self.search_client.search(
            search_text=search_text,
            filter=filter, top=top,
            query_caption="extractive|highlight-false" if use_semantic_captions else None,
            query_rewrites="generative" if use_query_rewriting else None,
            vector_queries=search_vectors,
            query_type=QueryType.SEMANTIC,
            query_language=self.query_language,
            semantic_configuration_name="default",
            semantic_query=query_text,
            x_ms_query_source_authorization=access_token,
        )
    else:
        results = await self.search_client.search(
            search_text=search_text,
            filter=filter, top=top,
            vector_queries=search_vectors,
            x_ms_query_source_authorization=access_token,
        )

    documents = []
    async for page in results.by_page():
        async for document in page:
            documents.append(Document(
                id=document.get("id"),
                content=document.get("content"),
                sourcepage=document.get("sourcepage"),
                ...
            ))
        # Filter by minimum scores
        qualified_documents = [
            doc for doc in documents
            if (doc.score or 0) >= (minimum_search_score or 0)
            and (doc.reranker_score or 0) >= (minimum_reranker_score or 0)
        ]
    return qualified_documents
```

---

## 4. Frontend Architecture

### Stack

- **React 18** with functional components and hooks
- **TypeScript** for type safety
- **Vite** for bundling and dev server (port 5173)
- **Fluent UI** (`@fluentui/react`) for UI components
- **react-i18next** for internationalization (10 languages: da, en, es, fr, it, ja, nl, pl, ptBR, tr)
- **MSAL.js** for Entra ID authentication
- Build output goes to `app/backend/static/` and is served by the Quart backend

### Component Tree

```mermaid
graph TD
    App["App<br/>(index.tsx)"]
    App --> Layout["Layout<br/>(header, nav)"]
    Layout --> Chat["Chat<br/>(main page)"]

    Chat --> ExampleList["ExampleList<br/>(suggested questions)"]
    Chat --> QuestionInput["QuestionInput<br/>(text + speech input)"]
    Chat --> UserMsg["UserChatMessage"]
    Chat --> Answer["Answer<br/>(markdown + citations)"]
    Chat --> AnswerLoading["AnswerLoading"]
    Chat --> AnswerError["AnswerError"]
    Chat --> AnalysisPanel["AnalysisPanel"]
    Chat --> Settings["Settings"]
    Chat --> HistoryPanel["HistoryPanel"]
    Chat --> LanguagePicker["LanguagePicker"]

    AnalysisPanel --> ThoughtProcess["ThoughtProcess"]
    AnalysisPanel --> SupportingContent["SupportingContent"]
    AnalysisPanel --> AgentPlan["AgentPlan"]

    Settings --> VectorSettings["VectorSettings"]

    HistoryPanel --> HistoryItem["HistoryItem"]

    Answer --> MarkdownViewer["MarkdownViewer"]
    Answer --> SpeechOutputBrowser["SpeechOutputBrowser"]
    Answer --> SpeechOutputAzure["SpeechOutputAzure"]

    QuestionInput --> SpeechInput["SpeechInput"]

    Layout --> LoginButton["LoginButton<br/>(MSAL)"]
    Layout --> UploadFile["UploadFile"]

    classDef page fill:#e3f2fd,stroke:#1565c0
    classDef component fill:#f3e5f5,stroke:#7b1fa2
    classDef sub fill:#e8f5e9,stroke:#2e7d32

    class Chat page
    class App,Layout,ExampleList,QuestionInput,UserMsg,Answer,AnswerLoading,AnswerError,AnalysisPanel,Settings,HistoryPanel,LanguagePicker,LoginButton,UploadFile component
    class ThoughtProcess,SupportingContent,AgentPlan,VectorSettings,HistoryItem,MarkdownViewer,SpeechOutputBrowser,SpeechOutputAzure,SpeechInput sub
```

### Chat Message Flow

```mermaid
sequenceDiagram
    participant User
    participant QI as QuestionInput
    participant Chat as Chat.tsx
    participant API as chatApi()
    participant Stream as NDJSON Parser
    participant Answer as Answer Component

    User->>QI: Type question + submit
    QI->>Chat: onSend(question)
    Chat->>Chat: Build ChatAppRequest<br/>(messages + overrides)
    Chat->>API: chatApi(request, shouldStream)

    alt Streaming enabled
        API->>Stream: fetch("/chat/stream")
        loop For each NDJSON line
            Stream->>Chat: Parse JSON chunk
            Chat->>Answer: Update delta content<br/>(progressive render)
        end
        Stream->>Chat: Final chunk with context<br/>(thoughts, data_points)
    else Non-streaming
        API->>Chat: Full JSON response
        Chat->>Answer: Render complete answer
    end

    Answer->>Answer: Render markdown with citations
    User->>Answer: Click citation [file.pdf]
    Answer->>Chat: Open AnalysisPanel<br/>or fetch /content/<path>
```

### Key TypeScript Types

These types (from `app/frontend/src/api/models.ts`) define the API contract between frontend and backend:

```typescript
// app/frontend/src/api/models.ts

export type ChatAppRequest = {
    messages: ResponseMessage[];
    context?: ChatAppRequestContext;
    session_state: any;
};

export type ChatAppRequestOverrides = {
    retrieval_mode?: RetrievalMode;  // "hybrid" | "vectors" | "text"
    semantic_ranker?: boolean;
    semantic_captions?: boolean;
    query_rewriting?: boolean;
    reasoning_effort?: string;
    top?: number;
    temperature?: number;
    minimum_search_score?: number;
    minimum_reranker_score?: number;
    prompt_template?: string;
    suggest_followup_questions?: boolean;
    send_text_sources: boolean;
    send_image_sources: boolean;
    search_text_embeddings: boolean;
    search_image_embeddings: boolean;
    language: string;
    use_agentic_knowledgebase: boolean;
    use_web_source?: boolean;
    use_sharepoint_source?: boolean;
    // ... additional overrides
};

export type ChatAppResponse = {
    message: ResponseMessage;
    delta: ResponseMessage;
    context: ResponseContext;
    session_state: any;
};

export type Config = {
    showMultimodalOptions: boolean;
    showSemanticRankerOption: boolean;
    showQueryRewritingOption: boolean;
    showReasoningEffortOption: boolean;
    streamingEnabled: boolean;
    showVectorOption: boolean;
    showUserUpload: boolean;
    showLanguagePicker: boolean;
    showAgenticRetrievalOption: boolean;
    // ... feature flags
};
```

### Feature Flag-Driven UI

The frontend fetches `GET /config` at startup. The returned `Config` object determines which UI elements (settings toggles, upload buttons, speech controls) are visible. This allows the backend to control the frontend experience based on which Azure services are provisioned.

### API Client Layer

Key API functions in `app/frontend/src/api/api.ts`:

| Function | Endpoint | Description |
|----------|----------|-------------|
| `configApi()` | `GET /config` | Load feature flags |
| `chatApi(request, shouldStream)` | `POST /chat` or `/chat/stream` | Send chat request |
| `getCitationFilePath(citation)` | `GET /content/<path>` | Fetch document for citation |
| `uploadFileApi(formData)` | `POST /upload` | Upload user document |
| `deleteUploadedFileApi(filename)` | `POST /delete_uploaded` | Delete user document |
| `listUploadedFilesApi()` | `GET /list_uploaded` | List user documents |
| `getSpeechApi(text)` | `POST /speech` | Text-to-speech |

---

## 5. Data Ingestion Pipeline

Documents must be parsed, chunked, embedded, and indexed into Azure AI Search before they can be used by the RAG pipeline. There are three ingestion strategies.

### Strategy Overview

| Strategy | Class | Use Case |
|----------|-------|----------|
| **FileStrategy** | `filestrategy.py` | Local CLI ingestion via `prepdocs.py` |
| **IntegratedVectorizerStrategy** | `integratedvectorizerstrategy.py` | Uses Search's built-in vectorizer |
| **CloudIngestionStrategy** | `cloudingestionstrategy.py` | Azure Functions pipeline for cloud |

### Local Ingestion Sequence

```mermaid
sequenceDiagram
    participant CLI as prepdocs.py
    participant BM as BlobManager
    participant FP as FileProcessor<br/>(PDF/HTML/CSV/JSON/TXT)
    participant TP as TextProcessor
    participant Split as SentenceTextSplitter
    participant Emb as OpenAIEmbeddings
    participant SM as SearchManager
    participant Search as Azure AI Search

    CLI->>CLI: Parse arguments,<br/>setup credentials + services
    CLI->>SM: create_index()<br/>(fields, vector config, semantic config)

    loop For each file
        CLI->>BM: upload_blob(file)
        CLI->>FP: parser.parse(content)
        FP-->>CLI: list[Page]

        opt Figures in pages
            CLI->>CLI: process_page_image()<br/>(upload, describe, embed)
        end

        CLI->>TP: process_text(pages, file, splitter)
        TP->>Split: split_pages(pages)
        Split-->>TP: list[Chunk]
        TP-->>CLI: list[Section]

        CLI->>SM: update_content(sections)
        SM->>Emb: create_embeddings(texts)
        Emb-->>SM: list[vector]
        SM->>Search: upload_documents(documents)
    end
```

### Cloud Ingestion Pipeline

When using Azure Functions for cloud-native ingestion, an Azure Search indexer orchestrates three custom WebApi skills:

```mermaid
graph LR
    Blob["Blob Storage<br/>(source documents)"]

    subgraph "Azure Search Indexer"
        Indexer["Indexer<br/>(triggers on blob changes)"]
    end

    subgraph "Azure Functions (Custom Skills)"
        DE["document_extractor<br/>Parse PDF/HTML/CSV/JSON/TXT<br/>Extract pages + figures"]
        FP["figure_processor<br/>Upload images to blob<br/>Generate descriptions<br/>Compute image embeddings"]
        Shaper["Shaper Skill<br/>(built-in)<br/>Consolidate outputs"]
        TextProc["text_processor<br/>Merge text + enriched figures<br/>Chunk text<br/>Generate text embeddings"]
    end

    subgraph "Output"
        Index["Azure AI Search Index<br/>(index projection)"]
    end

    Blob --> Indexer
    Indexer --> DE
    DE -- "pages[]" --> Shaper
    DE -- "figures[]" --> FP
    FP -- "enriched figures[]" --> Shaper
    Shaper -- "consolidated document" --> TextProc
    TextProc -- "chunks with embeddings" --> Index

    classDef source fill:#e3f2fd,stroke:#1565c0
    classDef skill fill:#f3e5f5,stroke:#7b1fa2
    classDef output fill:#e8f5e9,stroke:#2e7d32

    class Blob source
    class DE,FP,Shaper,TextProc skill
    class Index output
```

### Text Splitting Strategy

The `SentenceTextSplitter` (in `app/backend/prepdocslib/textsplitter.py`) uses a sophisticated multi-pass strategy:

```mermaid
flowchart TD
    Input["Input: list[Page]"]

    Input --> ExtractBlocks["For each page:<br/>Extract text blocks and<br/>atomic figure blocks"]

    ExtractBlocks --> ProcessBlocks{"Block type?"}

    ProcessBlocks -- "Text block" --> SplitSentences["Split into sentence spans<br/>(at . ! ? and CJK endings)"]
    ProcessBlocks -- "Figure block" --> FigureHandler["Treat as atomic<br/>(never split figures)"]

    SplitSentences --> Accumulate["Accumulate spans in ChunkBuilder<br/>until char limit (1000) or<br/>token limit (500) exceeded"]
    Accumulate --> Flush["Flush as Chunk"]

    FigureHandler --> AppendFigure{"Builder has<br/>content?"}
    AppendFigure -- Yes --> FigureWithText["Append figure to text<br/>(allow overflow) and flush"]
    AppendFigure -- No --> FigureStandalone["Emit figure as<br/>standalone Chunk"]

    Flush --> CrossPage{"Next page<br/>continues mid-sentence?"}
    CrossPage -- Yes --> Merge["Merge fragment across<br/>page boundary"]
    CrossPage -- No --> NoMerge["Start fresh"]

    Merge --> Overlap["Apply semantic overlap<br/>(10% of max_section_length)"]
    NoMerge --> Overlap
    FigureWithText --> Overlap
    FigureStandalone --> Overlap

    Overlap --> Output["Output: Generator[Chunk]"]

    classDef decision fill:#fff3e0,stroke:#ef6c00
    classDef action fill:#e3f2fd,stroke:#1565c0

    class ProcessBlocks,AppendFigure,CrossPage decision
    class SplitSentences,Accumulate,Flush,FigureHandler,FigureWithText,FigureStandalone,Merge,NoMerge,Overlap action
```

**Key parameters:**
- `max_section_length`: 1000 characters (roughly 400-500 tokens for English)
- `max_tokens_per_section`: 500 tokens
- `semantic_overlap_percent`: 10% (appended to end of previous chunk)
- Figure-aware: `<figure>` blocks are never split and stay with preceding headings

### Search Index Schema

The `SearchManager.create_index()` method defines the following schema:

```mermaid
graph LR
    subgraph "Index Fields"
        id["id (Edm.String, key)"]
        content["content (Edm.String, searchable)"]
        category["category (Edm.String, filterable)"]
        sourcepage["sourcepage (Edm.String, filterable)"]
        sourcefile["sourcefile (Edm.String, filterable)"]
        storageUrl["storageUrl (Edm.String, filterable)"]
        embedding["embedding (Collection(Single),<br/>vector, hidden, stored=false)"]
    end

    subgraph "Optional ACL Fields"
        oids["oids (Collection(String),<br/>permissionFilter: USER_IDS)"]
        groups["groups (Collection(String),<br/>permissionFilter: GROUP_IDS)"]
    end

    subgraph "Optional Image Fields"
        images["images (ComplexType)"]
        imgEmb["images/embedding (vector, 1024d)"]
        imgUrl["images/url (String)"]
        imgDesc["images/description (String)"]
        imgBbox["images/boundingbox (Collection(Double))"]
    end

    subgraph "Vector Search Config"
        HNSW["HNSW Algorithm<br/>(metric: cosine)"]
        BQ["Binary Quantization<br/>(truncation: 1024d,<br/>rescoring: enabled,<br/>oversampling: 10x)"]
        Profile["Vector Search Profile<br/>(HNSW + BQ + vectorizer)"]
    end

    subgraph "Semantic Search Config"
        SemanticConfig["Configuration: 'default'"]
        TitleField["title_field: sourcepage"]
        ContentField["content_fields: content"]
    end

    embedding --> Profile
    Profile --> HNSW
    Profile --> BQ

    classDef field fill:#e3f2fd,stroke:#1565c0
    classDef optional fill:#fff3e0,stroke:#ef6c00
    classDef config fill:#e8f5e9,stroke:#2e7d32

    class id,content,category,sourcepage,sourcefile,storageUrl,embedding field
    class oids,groups,images,imgEmb,imgUrl,imgDesc,imgBbox optional
    class HNSW,BQ,Profile,SemanticConfig,TitleField,ContentField config
```

### Key Code: Index Field Definitions

```python
# app/backend/prepdocslib/searchmanager.py (excerpt from create_index)

fields = [
    SimpleField(name="id", type="Edm.String", key=True),
    SearchableField(name="content", type="Edm.String",
                    analyzer_name=self.search_analyzer_name),
    SimpleField(name="category", type="Edm.String",
                filterable=True, facetable=True),
    SimpleField(name="sourcepage", type="Edm.String",
                filterable=True, facetable=True),
    SimpleField(name="sourcefile", type="Edm.String",
                filterable=True, facetable=True),
    SimpleField(name="storageUrl", type="Edm.String",
                filterable=True, facetable=False),
]

# Vector field with HNSW + binary quantization
embedding_field = SearchField(
    name=self.field_name_embedding,
    type=SearchFieldDataType.Collection(SearchFieldDataType.Single),
    hidden=True, searchable=True, stored=False,
    vector_search_dimensions=self.embedding_dimensions,
    vector_search_profile_name=f"{self.field_name_embedding}-profile",
)

text_vector_algorithm = HnswAlgorithmConfiguration(
    name="hnsw_config",
    parameters=HnswParameters(metric="cosine"),
)
text_vector_compression = BinaryQuantizationCompression(
    compression_name=f"{self.field_name_embedding}-compression",
    truncation_dimension=1024,
    rescoring_options=RescoringOptions(
        enable_rescoring=True,
        default_oversampling=10,
        rescore_storage_method=VectorSearchCompressionRescoreStorageMethod
            .PRESERVE_ORIGINALS,
    ),
)
```

---

## 6. Authentication and Access Control

### Three Auth Modes

| Mode | `AZURE_USE_AUTHENTICATION` | `AZURE_ENFORCE_ACCESS_CONTROL` | Behavior |
|------|---------------------------|-------------------------------|----------|
| Disabled | false | - | No login required. All documents accessible. |
| Enabled (no ACL) | true | false | Login required. All documents accessible to authenticated users. |
| Enabled with ACL | true | true | Login required. Documents filtered by user OID/groups via OBO token. |

### Full Authentication Sequence

```mermaid
sequenceDiagram
    participant Browser
    participant MSAL as MSAL.js
    participant Entra as Microsoft Entra ID
    participant API as Backend API
    participant AuthHelper as AuthenticationHelper
    participant Search as Azure AI Search

    Note over Browser: User clicks login
    Browser->>MSAL: loginPopup()
    MSAL->>Entra: Authorization request
    Entra-->>MSAL: Authorization code
    MSAL->>Entra: Exchange code for tokens
    Entra-->>MSAL: ID token + access token
    MSAL-->>Browser: Store tokens in localStorage

    Note over Browser: User sends chat message
    Browser->>API: POST /chat<br/>Authorization: Bearer {access_token}
    API->>AuthHelper: get_auth_claims_if_enabled(headers)
    AuthHelper->>AuthHelper: get_token_auth_header()<br/>Extract Bearer token
    AuthHelper->>Entra: Fetch JWKS keys
    Entra-->>AuthHelper: JSON Web Key Set
    AuthHelper->>AuthHelper: validate_access_token()<br/>Verify signature, issuer, audience

    Note over AuthHelper: On-Behalf-Of Flow
    AuthHelper->>Entra: acquire_token_on_behalf_of(<br/>user_assertion=token,<br/>scopes=["https://search.azure.com/.default"])
    Entra-->>AuthHelper: OBO token + id_token_claims

    AuthHelper-->>API: auth_claims = {<br/>oid: user_object_id,<br/>access_token: obo_token<br/>}

    API->>Search: search(...,<br/>x_ms_query_source_authorization=obo_token)
    Note over Search: Search filters results<br/>by oids/groups fields<br/>matching the user's token
    Search-->>API: Filtered results
```

### Access Control Decision Tree

```mermaid
flowchart TD
    Request["Incoming Request"]

    Request --> AuthEnabled{"AZURE_USE_AUTHENTICATION<br/>= true?"}

    AuthEnabled -- No --> AllowAll["Allow access<br/>(no auth required)"]

    AuthEnabled -- Yes --> HasToken{"Authorization header<br/>present?"}

    HasToken -- No --> UnauthAllowed{"ENABLE_UNAUTHENTICATED<br/>_ACCESS = true?"}
    UnauthAllowed -- Yes --> AllowNoAuth["Allow access<br/>(empty auth_claims)"]
    UnauthAllowed -- No --> Deny403["403 Forbidden"]

    HasToken -- Yes --> ValidateToken["Validate JWT<br/>(signature, issuer, audience)"]
    ValidateToken --> TokenValid{"Token valid?"}
    TokenValid -- No --> Deny403

    TokenValid -- Yes --> OBOFlow["On-Behalf-Of exchange<br/>Get search access token"]
    OBOFlow --> OBOSuccess{"OBO succeeded?"}
    OBOSuccess -- No --> UnauthAllowed

    OBOSuccess -- Yes --> EnforceACL{"AZURE_ENFORCE_<br/>ACCESS_CONTROL = true?"}
    EnforceACL -- No --> AllowAuth["Allow access<br/>(auth_claims.oid set)"]
    EnforceACL -- Yes --> ACLSearch["Pass OBO token to Search<br/>x_ms_query_source_authorization"]
    ACLSearch --> FilteredResults["Search filters by<br/>oids/groups fields"]

    classDef decision fill:#fff3e0,stroke:#ef6c00
    classDef allow fill:#e8f5e9,stroke:#2e7d32
    classDef deny fill:#ffcdd2,stroke:#c62828
    classDef action fill:#e3f2fd,stroke:#1565c0

    class AuthEnabled,HasToken,UnauthAllowed,TokenValid,OBOSuccess,EnforceACL decision
    class AllowAll,AllowNoAuth,AllowAuth,FilteredResults allow
    class Deny403 deny
    class ValidateToken,OBOFlow,ACLSearch action
```

### Key Code: `get_auth_claims_if_enabled()`

The core authentication method that validates the token and performs the OBO exchange:

```python
# app/backend/core/authentication.py (lines 138-174)

async def get_auth_claims_if_enabled(self, headers: dict) -> dict[str, Any]:
    if not self.use_authentication:
        return {}
    try:
        # Read and validate the authentication token
        auth_token = AuthenticationHelper.get_token_auth_header(headers)
        await self.validate_access_token(auth_token)

        # On-Behalf-Of flow to get Azure Search token
        search_resource_access_token = self.confidential_client \
            .acquire_token_on_behalf_of(
                user_assertion=auth_token,
                scopes=[self.scope]  # "https://search.azure.com/.default"
            )
        if "error" in search_resource_access_token:
            raise AuthError(error=str(search_resource_access_token),
                            status_code=401)

        id_token_claims = search_resource_access_token["id_token_claims"]
        auth_claims = {"oid": id_token_claims["oid"]}

        # Only pass access token when ACL enforcement is enabled
        if self.enforce_access_control:
            auth_claims["access_token"] = \
                search_resource_access_token["access_token"]
        return auth_claims
    except AuthError as e:
        if not self.enable_unauthenticated_access:
            raise
        return {}
```

---

## 7. Infrastructure and Deployment

### `azd up` Lifecycle

The Azure Developer CLI (`azd`) orchestrates the full deployment. The lifecycle includes hooks defined in `azure.yaml`:

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant AZD as azd CLI
    participant Hook as Hook Scripts
    participant Bicep as Bicep Engine
    participant Azure as Azure

    Dev->>AZD: azd up

    Note over AZD: Phase 1: Pre-provision
    AZD->>Hook: preprovision<br/>scripts/auth_init.sh
    Note over Hook: Register Entra ID app registrations<br/>(server + client apps)
    Hook-->>AZD: App IDs set in azd env

    Note over AZD: Phase 2: Provision
    AZD->>Bicep: Deploy infra/main.bicep
    Bicep->>Azure: Create resource group,<br/>OpenAI, Search, Storage,<br/>Container Apps, etc.
    Azure-->>AZD: Resource outputs

    Note over AZD: Phase 3: Post-provision
    AZD->>Hook: postprovision<br/>scripts/auth_update.sh
    Note over Hook: Update app registrations<br/>with deployed URIs
    AZD->>Hook: postprovision<br/>scripts/prepdocs.sh
    Note over Hook: Run prepdocs.py to ingest<br/>sample documents

    Note over AZD: Phase 4: Deploy
    AZD->>Hook: prebuild (service hook)<br/>npm install && npm run build
    AZD->>Azure: Build & push container image<br/>Deploy to Container Apps

    Note over AZD: Phase 5: Post-deploy
    AZD->>Hook: postdeploy<br/>scripts/setup_cloud_ingestion.sh
    Note over Hook: Configure cloud ingestion<br/>(if enabled)
```

### Azure Resource Graph

```mermaid
graph TB
    subgraph "Resource Group"
        subgraph "Compute"
            CA["Container Apps<br/>Environment"]
            CAApp["Container App<br/>(backend)"]
        end

        subgraph "AI Services"
            OpenAI["Azure OpenAI<br/>- GPT deployment<br/>- Embedding deployment"]
            Search["Azure AI Search<br/>- Index<br/>- Knowledge Base"]
            DocIntel["Document Intelligence<br/>(optional)"]
            AIVision["Azure AI Vision<br/>(optional, multimodal)"]
            SpeechSvc["Azure Speech<br/>(optional)"]
        end

        subgraph "Storage"
            StorageAcct["Storage Account<br/>- blob container (docs)<br/>- blob container (images)"]
            ADLSAcct["ADLS Gen2 Account<br/>(optional, user uploads)"]
            CosmosAcct["Cosmos DB Account<br/>(optional, chat history)"]
        end

        subgraph "Identity & Security"
            MI["Managed Identity<br/>(user-assigned)"]
            KV["Key Vault"]
        end

        subgraph "Monitoring"
            AppInsights2["Application Insights"]
            LogAnalytics["Log Analytics<br/>Workspace"]
        end

        subgraph "Functions (optional)"
            FuncApp["Function App<br/>- document_extractor<br/>- figure_processor<br/>- text_processor"]
        end
    end

    MI -- "RBAC roles" --> OpenAI
    MI -- "RBAC roles" --> Search
    MI -- "RBAC roles" --> StorageAcct
    MI -- "RBAC roles" --> ADLSAcct
    MI -- "RBAC roles" --> CosmosAcct
    CAApp --> MI
    FuncApp --> MI

    CAApp --> OpenAI
    CAApp --> Search
    CAApp --> StorageAcct
    CAApp --> ADLSAcct
    CAApp --> CosmosAcct
    CAApp --> AppInsights2
    AppInsights2 --> LogAnalytics

    FuncApp --> Search
    FuncApp --> StorageAcct
    FuncApp --> OpenAI
    FuncApp --> DocIntel

    classDef compute fill:#e3f2fd,stroke:#1565c0
    classDef ai fill:#e8f5e9,stroke:#2e7d32
    classDef storage fill:#fff3e0,stroke:#ef6c00
    classDef security fill:#fce4ec,stroke:#c62828
    classDef monitor fill:#f3e5f5,stroke:#7b1fa2

    class CA,CAApp compute
    class OpenAI,Search,DocIntel,AIVision,SpeechSvc ai
    class StorageAcct,ADLSAcct,CosmosAcct storage
    class MI,KV security
    class AppInsights2,LogAnalytics monitor
    class FuncApp compute
```

### Hosting Options

| Option | Config | Notes |
|--------|--------|-------|
| **Azure Container Apps** (default) | `host: containerapp` in `azure.yaml` | Serverless, auto-scaling, remote Docker build |
| **Azure App Service** | `host: appservice` in `azure.yaml` | Traditional PaaS, uncomment in `azure.yaml` |

### RBAC and Managed Identities

The application uses a **user-assigned managed identity** for keyless authentication to all Azure services. RBAC role assignments are configured in the Bicep templates:

- **Azure OpenAI**: Cognitive Services OpenAI User
- **Azure AI Search**: Search Index Data Contributor, Search Service Contributor
- **Blob Storage**: Storage Blob Data Contributor
- **ADLS Gen2**: Storage Blob Data Contributor (for user uploads)
- **Cosmos DB**: Cosmos DB Built-in Data Contributor (for chat history)

For local development, `AzureDeveloperCliCredential` is used instead (requires `azd auth login`).

### Key Code: `azure.yaml` Hooks

```yaml
# azure.yaml (hooks section)

hooks:
    preprovision:
      posix:
        shell: sh
        run: ./scripts/auth_init.sh       # Register Entra app IDs
        interactive: true
    postprovision:
      posix:
        shell: sh
        run: ./scripts/auth_update.sh;./scripts/prepdocs.sh
        interactive: true                   # Update apps + ingest docs
    postdeploy:
      posix:
        shell: sh
        run: ./scripts/setup_cloud_ingestion.sh
        interactive: true                   # Setup cloud ingestion pipeline
```

Service-level hooks build the frontend before deployment:

```yaml
services:
  backend:
    project: ./app/backend
    language: py
    host: containerapp
    docker:
      remoteBuild: true
    hooks:
      prebuild:
        posix:
          shell: sh
          run: cd ../frontend;npm install;npm run build
```

---

## 8. Extension Guide

### Adding a New Developer Setting

To add a new toggle/option that appears in the Settings panel and affects the RAG pipeline:

```mermaid
flowchart LR
    A["1. models.ts<br/>Add to<br/>ChatAppRequestOverrides"]
    B["2. Settings.tsx<br/>Add UI control<br/>(toggle/dropdown)"]
    C["3. locales/*.json<br/>Add label strings<br/>(all 10 languages)"]
    D["4. Chat.tsx<br/>Wire state to<br/>overrides object"]
    E["5. chatreadretrieveread.py<br/>Read from overrides<br/>dict in approach"]
    F["6. app.py /config<br/>(optional) Add<br/>server-side default"]

    A --> B --> C --> D --> E --> F

    classDef frontend fill:#e3f2fd,stroke:#1565c0
    classDef backend fill:#f3e5f5,stroke:#7b1fa2

    class A,B,C,D frontend
    class E,F backend
```

**Step-by-step:**

1. **`app/frontend/src/api/models.ts`** -- Add the field to `ChatAppRequestOverrides`:
   ```typescript
   export type ChatAppRequestOverrides = {
       // ... existing fields
       my_new_setting?: boolean;
   };
   ```

2. **`app/frontend/src/components/Settings.tsx`** -- Add a toggle or dropdown control.

3. **`app/frontend/src/locales/*/translation.json`** -- Add the label string in all 10 language files (da, en, es, fr, it, ja, nl, pl, ptBR, tr). Note in the PR which translations were AI-generated.

4. **`app/frontend/src/pages/chat/Chat.tsx`** -- Add state variable and wire it to the overrides object that gets sent in the `ChatAppRequest`.

5. **`app/backend/approaches/chatreadretrieveread.py`** -- Read the setting from the overrides dict:
   ```python
   my_new_setting = overrides.get("my_new_setting", False)
   ```

6. **`app/backend/app.py`** (optional) -- If the setting needs a server-side default or visibility flag, add it to the `/config` route response and the corresponding `CONFIG_*` constant in `config.py`.

### Adding a New `azd` Environment Variable

When adding a new environment variable that flows from `azd` into the deployed app:

| Step | File | What to Do |
|------|------|-----------|
| 1 | `infra/main.parameters.json` | Map azd env var to Bicep parameter |
| 2 | `infra/main.bicep` | Add parameter, pass to `appEnvVariables` |
| 3 | `.github/workflows/azure-dev.yml` | Add to GitHub Actions env |
| 4 | `.azdo/pipelines/azure-dev.yml` | Add to Azure DevOps pipeline env |
| 5 | `app/backend/app.py` or `scripts/prepdocs.py` | Read with `os.getenv()` |

### Adding New UI Strings (i18n)

All user-visible strings must be translated. Update the `translation.json` file in each locale directory:

```
app/frontend/src/locales/
  da/translation.json   (Danish)
  en/translation.json   (English)
  es/translation.json   (Spanish)
  fr/translation.json   (French)
  it/translation.json   (Italian)
  ja/translation.json   (Japanese)
  nl/translation.json   (Dutch)
  pl/translation.json   (Polish)
  ptBR/translation.json (Brazilian Portuguese)
  tr/translation.json   (Turkish)
```

In your PR, note which translations were done by AI and which by native speakers.

### Customizing Prompt Templates

Prompt templates live in `app/backend/approaches/prompts/`. You can:

1. **Override the entire system prompt** by setting `prompt_template` in the overrides (replaces the template content entirely).

2. **Inject into the existing prompt** by prefixing with `>>>`:
   ```
   >>>Always respond in formal English and include a summary at the end.
   ```
   This gets inserted via the `{{ injected_prompt }}` variable in the template.

3. **Modify the Jinja2 templates directly** for permanent changes:
   - `query_rewrite.system.jinja2` -- Controls how user questions become search queries
   - `chat_answer.system.jinja2` -- Controls the system message for answer generation
   - `chat_answer.user.jinja2` -- Controls how sources are formatted in the user message

4. **Add new templates** by placing `.jinja2` files in the `prompts/` directory and referencing them via `PromptManager.build_system_prompt()` or `build_conversation()`.

---

## Appendix: Key Data Structures

### Document (search result)

```python
@dataclass
class Document:
    id: Optional[str] = None
    ref_id: Optional[str] = None       # Agentic retrieval reference ID
    content: Optional[str] = None
    category: Optional[str] = None
    sourcepage: Optional[str] = None
    sourcefile: Optional[str] = None
    oids: Optional[list[str]] = None    # ACL: user object IDs
    groups: Optional[list[str]] = None  # ACL: group IDs
    captions: Optional[list[QueryCaptionResult]] = None
    score: Optional[float] = None
    reranker_score: Optional[float] = None
    activity: Optional[ActivityDetail] = None
    images: Optional[list[dict]] = None
```

### ExtraInfo (pipeline output)

```python
@dataclass
class ExtraInfo:
    data_points: DataPoints     # text sources, images, citations
    thoughts: list[ThoughtStep] # reasoning steps for transparency
    followup_questions: Optional[list[Any]] = None
    answer: Optional[str] = None  # Pre-synthesized (agentic + web)
```

### DataPoints (sources for the frontend)

```python
@dataclass
class DataPoints:
    text: Optional[list[str]] = None        # "file.pdf: content..."
    images: Optional[list] = None           # base64 data URIs
    citations: Optional[list[str]] = None   # ["file.pdf", "doc.txt"]
    external_results_metadata: Optional[list[dict]] = None  # Web/SP results
    citation_activity_details: Optional[dict] = None  # Agentic activity info
```

### ThoughtStep (reasoning transparency)

```python
@dataclass
class ThoughtStep:
    title: str                          # e.g. "Prompt to generate search query"
    description: Optional[Any]          # Messages, search results, etc.
    props: Optional[dict[str, Any]]     # Model, deployment, token_usage
```
