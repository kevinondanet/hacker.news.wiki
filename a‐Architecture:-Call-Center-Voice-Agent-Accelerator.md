# Architecture: Call Center Voice Agent Accelerator

## 1. Introduction

The Call Center Voice Agent Accelerator is a real-time speech-to-speech voice agent built on **Azure Voice Live API** and **Azure Communication Services (ACS)**. It enables natural, low-latency conversations between callers and an AI agent through two client paths:

- **Phone calls** — Callers dial an ACS phone number; audio is streamed bidirectionally via PSTN and ACS WebSockets.
- **Web browser** — Users click "Start" on a web page; microphone audio is captured via the Web Audio API and streamed over a WebSocket.

### Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.12 |
| Web framework | Quart (async Flask) |
| Package manager | uv |
| Voice AI | Azure Voice Live SDK (`azure-ai-voicelive`) |
| Telephony | Azure Communication Services |
| Infrastructure | Bicep, Azure Container Apps |
| Deployment | Azure Developer CLI (`azd`), Docker |
| CI/CD | GitHub Actions |

---

## 2. System Overview

```mermaid
graph LR
    subgraph Clients
        Phone["Phone Caller"]
        Browser["Web Browser"]
    end

    subgraph Azure Cloud
        PSTN["PSTN"]
        ACS["Azure Communication Services"]
        EG["EventGrid"]
        VoiceLive["Azure Voice Live API"]
    end

    subgraph Container App
        Quart["Quart Server<br/>server.py"]
    end

    Phone -->|Dial| PSTN --> ACS
    ACS -->|IncomingCall event| EG --> Quart
    ACS <-->|Bidirectional audio WS| Quart
    Browser <-->|WebSocket /web/ws| Quart
    Quart <-->|Voice Live SDK| VoiceLive
```

Both client paths converge at the Quart server, which acts as a bridge between the caller's audio stream and the Azure Voice Live API. The Voice Live API handles speech recognition, LLM reasoning, and text-to-speech generation in a single real-time session.

---

## 3. Component Architecture

```mermaid
graph TD
    Server["server.py<br/>Quart endpoints"]
    AcsEvent["AcsEventHandler<br/>acs_event_handler.py"]
    AcsMedia["ACSMediaHandler<br/>acs_media_handler.py"]
    Ambient["AmbientMixer<br/>ambient_mixer.py"]
    WebClient["index.html + audio-processor.js<br/>Web client"]

    Server --> AcsEvent
    Server --> AcsMedia
    AcsMedia --> Ambient
    Server --> WebClient
```

| Component | File | Responsibility |
|---|---|---|
| **Quart Server** | `server/server.py` | HTTP/WS endpoints, config loading, app entry point |
| **AcsEventHandler** | `server/app/handler/acs_event_handler.py` | Processes EventGrid webhooks, answers incoming ACS calls with `MediaStreamingOptions` |
| **ACSMediaHandler** | `server/app/handler/acs_media_handler.py` | Core audio pipeline — connects to Voice Live SDK, handles bidirectional audio, TTS buffering, ambient mixing |
| **AmbientMixer** | `server/app/handler/ambient_mixer.py` | DSP-based background noise mixing, WAV loading, seamless looping, soft clipping |
| **Web Client** | `server/static/index.html` | Browser UI, mic capture via ScriptProcessor, WebSocket client, AudioWorklet playback |
| **AudioWorklet** | `server/static/audio-processor.js` | Ring-buffer AudioWorkletProcessor for gapless TTS playback |

---

## 4. ACS Phone Call Flow

```mermaid
sequenceDiagram
    participant Caller as Phone Caller
    participant ACS as ACS / PSTN
    participant EG as EventGrid
    participant Server as Quart Server
    participant VL as Voice Live API

    Caller->>ACS: Dial phone number
    ACS->>EG: Microsoft.Communication.IncomingCall
    EG->>Server: POST /acs/incomingcall
    Server->>ACS: answer_call(MediaStreamingOptions)
    ACS->>Server: CallConnected callback
    ACS->>Server: MediaStreamingStarted callback
    ACS<<->>Server: Bidirectional WebSocket /acs/ws

    Server->>VL: voicelive_connect() + session.update()
    VL-->>Server: SESSION_CREATED
    VL-->>Server: SESSION_UPDATED
    Server->>VL: conversation.item.create (greeting)
    Server->>VL: response.create()
    VL-->>Server: RESPONSE_AUDIO_DELTA (TTS greeting)
    Server-->>ACS: AudioData JSON (greeting audio)
    ACS-->>Caller: Plays greeting

    loop Conversation
        Caller->>ACS: Speech audio
        ACS->>Server: AudioData JSON (base64 PCM)
        Server->>VL: input_audio_buffer.append()
        VL-->>Server: INPUT_AUDIO_BUFFER_SPEECH_STARTED
        Server-->>ACS: StopAudio (barge-in)
        VL-->>Server: RESPONSE_AUDIO_DELTA (reply)
        Server-->>ACS: AudioData JSON
        ACS-->>Caller: Plays reply
    end

    Caller->>ACS: Hang up
    ACS->>Server: CallDisconnected callback
    Server->>VL: Close connection
```

### MediaStreamingOptions Configuration

From `server/app/handler/acs_event_handler.py`:

```python
media_streaming_options = MediaStreamingOptions(
    transport_url=websocket_url,
    transport_type=StreamingTransportType.WEBSOCKET,
    content_type=MediaStreamingContentType.AUDIO,
    audio_channel_type=MediaStreamingAudioChannelType.MIXED,
    start_media_streaming=True,
    enable_bidirectional=True,
    audio_format=AudioFormat.PCM24_K_MONO,
)

result = await self.acs_client.answer_call(
    incoming_call_context=incoming_call_context,
    operation_context="incomingCall",
    callback_url=callback_uri,
    media_streaming=media_streaming_options,
)
```

---

## 5. Web Client Flow

```mermaid
sequenceDiagram
    participant User as Browser User
    participant AW as AudioWorklet
    participant WS as Quart /web/ws
    participant VL as Voice Live API

    User->>User: Click "Start Talking to Agent"
    User->>User: getUserMedia (mic access)
    User->>WS: Open WebSocket (wss://.../web/ws)
    WS->>VL: voicelive_connect() + session.update()
    VL-->>WS: SESSION_UPDATED
    WS->>VL: conversation.item.create (greeting)
    VL-->>WS: RESPONSE_AUDIO_DELTA (greeting)
    WS-->>AW: Raw PCM binary
    AW-->>User: Plays greeting via RingBufferProcessor

    loop Conversation
        User->>User: ScriptProcessor captures 4096 samples
        User->>User: float32 → int16 conversion
        User->>WS: Send Int16Array.buffer (raw binary)
        WS->>VL: base64 encode → input_audio_buffer.append()
        VL-->>WS: INPUT_AUDIO_BUFFER_SPEECH_STARTED
        WS-->>AW: JSON StopAudio (barge-in)
        AW-->>AW: Clear ring buffer
        VL-->>WS: RESPONSE_AUDIO_DELTA
        WS-->>AW: Raw PCM binary
        AW-->>User: Plays reply
    end

    User->>WS: Click "Stop" → socket.close()
    WS->>VL: Close connection
```

### Microphone Capture

From `server/static/index.html`:

```javascript
async function startMicrophone() {
  mediaStream = await navigator.mediaDevices.getUserMedia({
    audio: {
      echoCancellation: true,
      noiseSuppression: true,
      autoGainControl: true
    }
  });
  source = audioContext.createMediaStreamSource(mediaStream);
  processor = audioContext.createScriptProcessor(4096, 1, 1);

  processor.onaudioprocess = (event) => {
    const input = event.inputBuffer.getChannelData(0);
    const pcm = float32ToInt16(input);
    if (socket?.readyState === WebSocket.OPEN) {
      socket.send(pcm.buffer);
    }
  };

  source.connect(processor);
  processor.connect(audioContext.destination);
}
```

### Key Differences from ACS Path

| Aspect | Web Client | ACS Client |
|---|---|---|
| Audio encoding | Raw binary `Int16Array` | Base64-encoded JSON `AudioData` |
| Echo cancellation | Browser-side (`getUserMedia` constraints) | Server-side (Voice Live `AudioEchoCancellation`) |
| Noise suppression | Browser-side (`noiseSuppression: true`) | Server-side (Azure Deep Noise Suppression) |
| Playback | AudioWorklet `RingBufferProcessor` | ACS handles playback to phone |
| Transport framing | Raw binary (PCM bytes) | JSON wrapper (`{Kind: "AudioData", ...}`) |

---

## 6. Audio Pipeline

### 6.1 Audio Format Specification

| Property | Value |
|---|---|
| Sample rate | 24,000 Hz |
| Bit depth | 16-bit signed integer (PCM) |
| Channels | 1 (mono) |
| Bytes per 100ms chunk | 4,800 (24000 &times; 0.1 &times; 2) |
| SDK format enum | `InputAudioFormat.PCM16` / `OutputAudioFormat.PCM16` |
| ACS format enum | `AudioFormat.PCM24_K_MONO` |

### 6.2 Audio Data Flow

```mermaid
flowchart LR
    subgraph Input Path
        CI[Client Audio] --> B64[Base64 Encode]
        B64 --> VLIn["input_audio_buffer.append()"]
    end

    subgraph Voice Live
        VLIn --> LLM[Speech→Text→LLM→TTS]
        LLM --> Delta["RESPONSE_AUDIO_DELTA"]
    end

    subgraph Output Path
        Delta --> Decode[Base64 Decode]
        Decode --> Buffer[TTS Output Buffer]
        Buffer --> Mix{Ambient Enabled?}
        Mix -->|Yes| Mixer[Ambient + TTS Mix → Soft Clip]
        Mix -->|No| Direct[Direct Send]
        Mixer --> Client[Client WebSocket]
        Direct --> Client
    end
```

### 6.3 Ambient Mixing Pipeline

```mermaid
flowchart TD
    Start["_send_continuous_audio(chunk_size)"] --> Enabled{Ambient enabled?}
    Enabled -->|No| Skip[Return]
    Enabled -->|Yes| GetAmbient[Get ambient chunk from AmbientMixer]
    GetAmbient --> CheckPlayback{TTS playback started?}

    CheckPlayback -->|Yes| HasChunk{Buffer >= chunk_size?}
    HasChunk -->|Yes| FullMix["Mix: ambient + TTS<br/>np.clip(-0.95, 0.95)"]
    HasChunk -->|No| HasAny{Buffer > 0?}
    HasAny -->|Yes| PartialMix["Mix partial TTS with ambient<br/>Reset playback flag"]
    HasAny -->|No| AmbientOnly1["Send ambient only<br/>Reset playback flag"]

    CheckPlayback -->|No| ThresholdCheck{"Buffer >= min_buffer_to_start?<br/>(9600 bytes / 200ms)"}
    ThresholdCheck -->|Yes| StartPlayback["Set playback started<br/>→ Full Mix"]
    ThresholdCheck -->|No| AmbientOnly2[Send ambient only]

    FullMix --> Encode[Encode for client type]
    PartialMix --> Encode
    AmbientOnly1 --> Encode
    AmbientOnly2 --> Encode
    StartPlayback --> FullMix
    Encode --> Send[send_message]
```

### Core Mixing Math

From `server/app/handler/acs_media_handler.py`:

```python
# Convert int16 PCM to float32 normalized [-1.0, 1.0]
ambient = np.frombuffer(ambient_bytes, dtype=np.int16).astype(np.float32) / 32768.0
tts = np.frombuffer(tts_chunk, dtype=np.int16).astype(np.float32) / 32768.0

# Additive mixing with soft clipping at 95%
mixed = ambient + tts
mixed = np.clip(mixed, -0.95, 0.95)

# Convert back to int16 PCM
output_bytes = (mixed * 32767).astype(np.int16).tobytes()
```

### 6.4 Ambient Presets

| Preset | Audio Source | Description |
|---|---|---|
| `none` | (disabled) | No ambient mixing; audio passes through directly |
| `office` | `server/app/audio/office.wav` | Office background sounds |
| `call_center` | `server/app/audio/callcenter.wav` | Call center background sounds |
| (fallback) | Synthetic brown noise | Generated when WAV files are missing; 30s loop, seed 42 |

All audio files are normalized to -40dB RMS on load. The ambient gain is fixed at `0.20` for consistent background volume. The `AmbientMixer` uses soft clipping via `np.tanh(audio / threshold) * threshold` with a threshold of `0.95` to prevent harsh distortion.

---

## 7. Voice Live SDK Integration

### 7.1 Connection Modes

```mermaid
flowchart TD
    Start[ACSMediaHandler.connect] --> Mode{VOICE_LIVE_MODE?}

    Mode -->|model| ModelCred[AzureKeyCredential<br/>API key auth]
    ModelCred --> ModelConnect["voicelive_connect(<br/>endpoint, credential, model)"]
    ModelConnect --> ModelSession["RequestSession:<br/>modalities, VAD, echo cancel,<br/>noise reduction, audio formats"]

    Mode -->|agent| AgentCred[ManagedIdentityCredential<br/>UAMI auth]
    AgentCred --> AgentConnect["voicelive_connect(<br/>endpoint, credential, agent_config)"]
    AgentConnect --> AgentSession["RequestSession:<br/>audio formats only<br/>(agent controls voice/instructions)"]

    ModelSession --> Update["session.update()"]
    AgentSession --> Update
    Update --> Receiver["Start _receiver_loop()"]
```

| Aspect | Model Mode | Agent Mode |
|---|---|---|
| Authentication | `AzureKeyCredential` (API key) | `ManagedIdentityCredential` (UAMI) |
| Connection params | `endpoint`, `credential`, `model` | `endpoint`, `credential`, `agent_config` |
| Session config | Full: modalities, VAD thresholds, echo cancellation, noise reduction | Minimal: audio formats only |
| Voice/instructions | Set via session config | Controlled by the Foundry Agent definition |
| Agent config fields | N/A | `agent_name`, `agent_version`, `project_name` |

### RequestSession Configuration (Model Mode)

From `server/app/handler/acs_media_handler.py`:

```python
session_config = RequestSession(
    modalities=[Modality.TEXT, Modality.AUDIO],
    input_audio_format=InputAudioFormat.PCM16,
    output_audio_format=OutputAudioFormat.PCM16,
    turn_detection=ServerVad(
        threshold=0.5,
        prefix_padding_ms=300,
        silence_duration_ms=500,
    ),
    input_audio_echo_cancellation=AudioEchoCancellation(),
    input_audio_noise_reduction=AudioNoiseReduction(
        type="azure_deep_noise_suppression"
    ),
)
await self.voicelive_conn.session.update(session=session_config)
```

### 7.2 Event Loop

The `_receiver_loop()` method processes all server-sent events from the Voice Live SDK:

| Event Type | Action |
|---|---|
| `SESSION_CREATED` | Log session ID |
| `SESSION_UPDATED` | Send proactive greeting via `conversation.item.create` + `response.create` |
| `INPUT_AUDIO_BUFFER_CLEARED` | Log buffer cleared |
| `INPUT_AUDIO_BUFFER_SPEECH_STARTED` | Log VAD start; send `StopAudio` to client (barge-in); clear TTS buffer |
| `INPUT_AUDIO_BUFFER_SPEECH_STOPPED` | Log speech stopped |
| `CONVERSATION_ITEM_INPUT_AUDIO_TRANSCRIPTION_COMPLETED` | Log user transcript |
| `CONVERSATION_ITEM_INPUT_AUDIO_TRANSCRIPTION_FAILED` | Log transcription error |
| `RESPONSE_AUDIO_DELTA` | Decode audio delta; buffer for ambient mixing or send directly to client |
| `RESPONSE_AUDIO_TRANSCRIPT_DONE` | Log AI transcript; send `Transcription` JSON to client |
| `RESPONSE_DONE` | Log response completion |
| `ERROR` | Log error details |

### Greeting Logic

```python
# On SESSION_UPDATED, send a proactive greeting
await self.voicelive_conn.conversation.item.create(
    item=MessageItem(
        role="system",
        content=[InputTextContentPart(text="Say something to welcome the user.")],
    )
)
await self.voicelive_conn.response.create()
```

---

## 8. WebSocket Protocol Reference

### Endpoints

| Endpoint | Direction | Format | Description |
|---|---|---|---|
| `WS /web/ws` | Client → Server | Raw binary (`Int16Array.buffer`) | Microphone PCM audio from browser |
| `WS /web/ws` | Server → Client | Raw binary (PCM bytes) | TTS audio for playback |
| `WS /web/ws` | Server → Client | JSON `{"Kind": "StopAudio"}` | Barge-in signal; client clears playback buffer |
| `WS /web/ws` | Server → Client | JSON `{"Kind": "Transcription", "Text": "..."}` | AI response transcript |
| `WS /acs/ws` | Client → Server | JSON `{"kind": "AudioData", "audioData": {"data": "<b64>", "silent": bool}}` | ACS audio frames (base64 PCM) |
| `WS /acs/ws` | Server → Client | JSON `{"Kind": "AudioData", "AudioData": {"Data": "<b64>"}}` | TTS audio for ACS playback |
| `WS /acs/ws` | Server → Client | JSON `{"Kind": "StopAudio", "StopAudio": {}}` | Barge-in signal to ACS |

### HTTP Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/` | GET | Serves the static web client (`index.html`) |
| `/acs/incomingcall` | POST | EventGrid webhook for incoming ACS phone calls |
| `/acs/callbacks/<context_id>` | POST | ACS call lifecycle event callbacks |

---

## 9. Configuration Reference

| Environment Variable | Required | Default | Description |
|---|---|---|---|
| `AZURE_VOICE_LIVE_ENDPOINT` | Yes | — | Voice Live API endpoint from AI Foundry resource |
| `AZURE_VOICE_LIVE_API_KEY` | Model mode | `""` | API key for Voice Live (not needed in agent mode) |
| `VOICE_LIVE_MODEL` | No | `gpt-4o-mini` | Model deployment name for Voice Live |
| `VOICE_LIVE_MODE` | No | `model` | `model` (direct LLM) or `agent` (Foundry Agent) |
| `VOICE_LIVE_AGENT_NAME` | Agent mode | `""` | Foundry Agent name |
| `VOICE_LIVE_AGENT_VERSION` | Agent mode | `""` | Foundry Agent version |
| `VOICE_LIVE_PROJECT_NAME` | Agent mode | `""` | Foundry project name |
| `ACS_CONNECTION_STRING` | Yes | — | Connection string from Communication Services resource |
| `ACS_DEV_TUNNEL` | No | `""` | DevTunnel URL for local ACS testing |
| `AZURE_USER_ASSIGNED_IDENTITY_CLIENT_ID` | Agent mode | `""` | Client ID of user-assigned managed identity |
| `AMBIENT_PRESET` | No | `none` | Ambient audio preset: `none`, `office`, or `call_center` |

---

## 10. Dependencies

From `server/pyproject.toml` (`requires-python = ">=3.9"`):

| Package | Version Constraint | Purpose |
|---|---|---|
| `quart` | `>=0.20.0` | Async web framework (Flask-compatible) |
| `websockets` | `>=15.0.0` | WebSocket protocol support |
| `httpx` | `>=0.28.0` | Async HTTP client |
| `python-dotenv` | `>=1.1.0` | Load `.env` files into environment |
| `quart-cors` | `>=0.8.0` | CORS support for Quart |
| `azure-core` | `>=1.34.0` | Azure SDK core library |
| `azure-communication-identity` | `>=1.5.0` | ACS identity management |
| `aiohttp` | `>=3.12.14` | Async HTTP client (Azure SDK dependency) |
| `azure-eventgrid` | `>=4.22.0` | EventGrid event parsing |
| `azure-identity` | `>=1.23.0` | Azure authentication (managed identity, etc.) |
| `azure-communication-callautomation` | `>=1.4.0` | ACS Call Automation SDK (answer calls, media streaming) |
| `openai[realtime]` | `>=1.93.0` | OpenAI SDK with realtime support |
| `h2` | `>=4.3.0` | HTTP/2 protocol support |
| `numpy` | `>=1.24.0` | Numerical computing for audio DSP (mixing, clipping) |
| `azure-ai-voicelive` | `>=1.2.0b4` | Azure Voice Live SDK (speech-to-speech sessions) |

---

## 11. Infrastructure & Deployment

### 11.1 Azure Resource Topology

```mermaid
graph TD
    RG["Resource Group<br/>rg-{env}-{suffix}"]

    RG --> Identity["User Assigned<br/>Managed Identity"]
    RG --> Monitor["Monitoring<br/>Log Analytics + App Insights"]
    RG --> ACR["Container Registry"]
    RG --> AI["AI Services<br/>(swedencentral)"]
    RG --> ACS_R["Communication Services<br/>(global)"]
    RG --> KV["Key Vault"]
    RG --> CA["Container App"]

    Identity -->|"Cognitive Services User"| AI
    Identity -->|"Azure AI User"| AI
    Identity -->|"Reader"| AI
    Identity -->|"Key Vault Secrets User"| KV
    Identity -->|"AcrPull"| ACR
    KV -->|"ACS connection string"| CA
    AI -->|"endpoint"| CA
    ACR -->|"container image"| CA
    Monitor -->|"logs"| CA
```

### 11.2 Container App Specification

| Property | Value |
|---|---|
| CPU | 2.0 vCPU |
| Memory | 4.0 GiB |
| Min replicas | 1 |
| Max replicas | 10 |
| Scaling rule | HTTP — 100 concurrent requests |
| Ingress port | 8000 |
| Transport | Auto (HTTP/1.1 + HTTP/2) |
| Identity | User-assigned managed identity |
| Revision mode | Single |

### 11.3 Deployment Flow

```mermaid
flowchart LR
    AZD["azd up"] --> Provision["azd provision"]
    Provision --> Bicep["Bicep templates"]
    Bicep --> ARM["ARM API"]
    ARM --> Resources["Azure Resources<br/>(identity, registry, AI,<br/>ACS, KV, container app)"]

    AZD --> Deploy["azd deploy"]
    Deploy --> Build["Docker build"]
    Build --> Push["Push to ACR"]
    Push --> Update["Update Container App<br/>revision"]
```

- `azd up` runs both provision and deploy in sequence.
- `azd deploy` can be run independently to redeploy after code changes without reprovisioning infrastructure.

### 11.4 Security

| Mechanism | Details |
|---|---|
| **Managed Identity** | User-assigned identity for AI Services authentication and Container Registry pull; eliminates API keys in production |
| **Key Vault** | ACS connection string stored as a Key Vault secret; Container App references it via `secretRef` |
| **RBAC Roles** | Cognitive Services User, Azure AI User, Reader (on AI Services); Key Vault Secrets User (on Key Vault); AcrPull (on Container Registry) |
| **Local auth disabled** | AI Services resource has `disableLocalAuth: true` by default — enforces identity-based auth |
| **Network** | AI Services allows public access (configurable); Container App ingress is external |

### 11.5 Regional Constraints

| Resource | Location | Reason |
|---|---|---|
| AI Services | `swedencentral` (hardcoded) | Voice Live API regional availability |
| Main deployment | `eastus2` or `swedencentral` | Bicep `@allowed` constraint |
| Communication Services | `global` | ACS is a global resource |

---

## 12. CI/CD

### GitHub Actions Workflows

| Workflow | File | Trigger | Description |
|---|---|---|---|
| **Deploy to Azure** | `.github/workflows/azure-dev.yml` | Push to `main` | Provisions infrastructure with `azd provision` and deploys the app with `azd deploy` |
| **Clean up Azure resources** | `.github/workflows/azure-clean.yml` | Manual (`workflow_dispatch`) | Tears down all Azure resources with `azd down --force --purge` |
| **Template Validation** | `.github/workflows/azure-template-validation.yml` | — | Validates Bicep/ARM templates |
| **CodeQL** | `.github/workflows/codeql.yml` | — | Code security analysis |

### Deploy Workflow Details (`azure-dev.yml`)

- **Authentication**: OIDC federated credentials (secretless Azure login)
- **Permissions**: `id-token: write`, `contents: read`
- **Environment variables** (from GitHub vars/secrets):
  - `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`
  - `AZURE_ENV_NAME`, `AZURE_LOCATION`

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: Azure/setup-azd@v2
  - run: azd auth login --client-id "$AZURE_CLIENT_ID" --federated-credential-provider "github" --tenant-id "$AZURE_TENANT_ID"
  - run: azd provision --no-prompt
  - run: azd deploy --no-prompt
```
