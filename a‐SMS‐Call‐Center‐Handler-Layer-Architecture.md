# Handler Layer Architecture

Deep-dive into the `server/app/handler/` package — the core runtime layer of the Call Center Voice Agent Accelerator. This document covers every class, method, dependency, SDK call, data flow, and DSP routine in detail.

---

## Table of Contents

1. [Package Overview](#1-package-overview)
2. [Dependency Map](#2-dependency-map)
3. [AcsEventHandler — Call Lifecycle Management](#3-acseventhandler--call-lifecycle-management)
4. [ACSMediaHandler — Voice Live Bridge & Audio Pipeline](#4-acsmediahandler--voice-live-bridge--audio-pipeline)
5. [AmbientMixer — DSP & Background Audio](#5-ambientmixer--dsp--background-audio)
6. [Inter-Handler Relationships](#6-inter-handler-relationships)
7. [Voice Live SDK API Reference](#7-voice-live-sdk-api-reference)
8. [ACS Call Automation SDK API Reference](#8-acs-call-automation-sdk-api-reference)
9. [WebSocket Protocol Contracts](#9-websocket-protocol-contracts)
10. [Audio Format & Constants](#10-audio-format--constants)
11. [Error Handling & Resilience](#11-error-handling--resilience)
12. [Database](#12-database)
13. [Configuration Injection](#13-configuration-injection)
14. [Extending the Handlers](#14-extending-the-handlers)

---

## 1. Package Overview

```
server/app/handler/
├── acs_event_handler.py    # ACS EventGrid + Call Automation SDK
├── acs_media_handler.py    # Voice Live SDK bridge, audio pipeline, TTS buffering
└── ambient_mixer.py        # DSP mixing engine, WAV loading, noise generation

server/app/audio/
├── office.wav              # "office" preset ambient audio
├── callcenter.wav          # "call_center" preset ambient audio
└── README.md               # Audio file requirements
```

There is no `__init__.py`; the handlers are imported directly by `server.py` using explicit paths:

```python
from app.handler.acs_event_handler import AcsEventHandler
from app.handler.acs_media_handler import ACSMediaHandler
```

### Handler Responsibilities at a Glance

```mermaid
graph TD
    subgraph "server.py (Quart App)"
        EP_IN["POST /acs/incomingcall"]
        EP_CB["POST /acs/callbacks/:id"]
        EP_ACS["WS /acs/ws"]
        EP_WEB["WS /web/ws"]
    end

    subgraph "handler/"
        AEH["AcsEventHandler<br/><i>acs_event_handler.py</i>"]
        AMH["ACSMediaHandler<br/><i>acs_media_handler.py</i>"]
        AM["AmbientMixer<br/><i>ambient_mixer.py</i>"]
    end

    subgraph "External Services"
        ACS["ACS Call Automation"]
        EG["Azure EventGrid"]
        VL["Azure Voice Live API"]
    end

    EP_IN --> AEH
    EP_CB --> AEH
    AEH -->|answer_call| ACS
    AEH -->|parse events| EG

    EP_ACS --> AMH
    EP_WEB --> AMH
    AMH -->|voicelive_connect| VL
    AMH -->|audio mixing| AM
    AMH -->|send audio/JSON| EP_ACS
    AMH -->|send audio/JSON| EP_WEB
```

---

## 2. Dependency Map

### External Package Dependencies

```mermaid
graph LR
    subgraph "acs_event_handler.py"
        AEH_ACS["azure-communication-callautomation"]
        AEH_EG["azure-eventgrid"]
        AEH_Q["quart"]
    end

    subgraph "acs_media_handler.py"
        AMH_VL["azure-ai-voicelive"]
        AMH_AZ["azure-core"]
        AMH_ID["azure-identity"]
        AMH_NP["numpy"]
        AMH_WS["websockets"]
    end

    subgraph "ambient_mixer.py"
        AM_NP["numpy"]
        AM_WV["wave (stdlib)"]
    end
```

#### Detailed Import Table

| File | Import | Package | Version | Purpose |
|---|---|---|---|---|
| `acs_event_handler.py` | `CallAutomationClient` | `azure-communication-callautomation` | `>=1.4.0` | Answer calls, query call properties |
| `acs_event_handler.py` | `MediaStreamingOptions`, `AudioFormat`, `StreamingTransportType`, `MediaStreamingContentType`, `MediaStreamingAudioChannelType` | `azure-communication-callautomation` | `>=1.4.0` | Configure bidirectional media streaming |
| `acs_event_handler.py` | `EventGridEvent`, `SystemEventNames` | `azure-eventgrid` | `>=4.22.0` | Parse EventGrid webhook payloads |
| `acs_event_handler.py` | `Response` | `quart` | `>=0.20.0` | HTTP response construction |
| `acs_media_handler.py` | `voicelive_connect` | `azure-ai-voicelive` | `>=1.2.0b4` | Establish Voice Live WebSocket session |
| `acs_media_handler.py` | `RequestSession`, `ServerEventType`, `ServerVad`, `Modality`, `MessageItem`, `InputTextContentPart`, `AudioEchoCancellation`, `AudioNoiseReduction`, `InputAudioFormat`, `OutputAudioFormat` | `azure-ai-voicelive` | `>=1.2.0b4` | Session configuration and event type enums |
| `acs_media_handler.py` | `AzureKeyCredential` | `azure-core` | `>=1.34.0` | API key authentication for model mode |
| `acs_media_handler.py` | `ManagedIdentityCredential` | `azure-identity` | `>=1.23.0` | UAMI authentication for agent mode |
| `acs_media_handler.py` | `numpy` | `numpy` | `>=1.24.0` | Float32/int16 conversion, additive mixing, clipping |
| `acs_media_handler.py` | `Data` | `websockets` | `>=15.0.0` | Type hint for WebSocket send data |
| `ambient_mixer.py` | `numpy` | `numpy` | `>=1.24.0` | Audio buffer storage, DSP operations |
| `ambient_mixer.py` | `wave` | stdlib | — | Read WAV file headers and PCM data |

#### Standard Library Imports

| File | Modules |
|---|---|
| `acs_event_handler.py` | `json`, `logging`, `uuid`, `urllib.parse` |
| `acs_media_handler.py` | `asyncio`, `base64`, `json`, `logging`, `typing` |
| `ambient_mixer.py` | `logging`, `pathlib`, `wave` |

---

## 3. AcsEventHandler — Call Lifecycle Management

**File:** `server/app/handler/acs_event_handler.py`
**Class:** `AcsEventHandler`

Handles the ACS phone call lifecycle: receiving EventGrid webhooks, answering incoming calls with media streaming, and processing callback events throughout the call.

### 3.1 Class Diagram

```mermaid
classDiagram
    class AcsEventHandler {
        -acs_client: CallAutomationClient
        +__init__(config: dict)
        +process_incoming_call(events, host_url, config) Response
        +process_callback_events(context_id, raw_events, config) Response
    }

    AcsEventHandler --> CallAutomationClient : creates via from_connection_string()
    AcsEventHandler --> EventGridEvent : parses incoming events
    AcsEventHandler --> MediaStreamingOptions : configures media streaming
```

### 3.2 Constructor

```python
class AcsEventHandler:
    def __init__(self, config):
        self.acs_client = CallAutomationClient.from_connection_string(
            config["ACS_CONNECTION_STRING"]
        )
```

- **Instantiated once** at module level in `server.py` (line 51) as a singleton: `acs_handler = AcsEventHandler(app.config)`
- The `CallAutomationClient` is the primary SDK client for the ACS Call Automation API.

### 3.3 `process_incoming_call()` — Answering Phone Calls

This is the most critical method — it receives an EventGrid webhook and answers the incoming phone call with bidirectional audio streaming.

#### Sequence Diagram

```mermaid
sequenceDiagram
    participant EG as EventGrid
    participant Handler as AcsEventHandler
    participant ACS as ACS Call Automation

    EG->>Handler: POST /acs/incomingcall (JSON array)

    alt EventGrid Subscription Validation
        Handler->>Handler: Parse EventGridEvent
        Handler-->>EG: 200 {"validationResponse": code}
    end

    alt Microsoft.Communication.IncomingCall
        Handler->>Handler: Extract caller ID (phone or rawId)
        Handler->>Handler: Generate UUID for callback context
        Handler->>Handler: Build callback URI & WebSocket URL
        Handler->>Handler: Create MediaStreamingOptions
        Handler->>ACS: answer_call(context, callback_url, media_streaming)
        ACS-->>Handler: AnswerCallResult (call_connection_id)
        Handler-->>EG: 200 OK
    end
```

#### Full Method Code

```python
async def process_incoming_call(self, events: list, host_url, config):
    for event_dict in events:
        event = EventGridEvent.from_dict(event_dict)

        # Handle EventGrid subscription validation handshake
        if event.event_type == SystemEventNames.EventGridSubscriptionValidationEventName:
            validation_code = event.data["validationCode"]
            return Response(
                response=json.dumps({"validationResponse": validation_code}),
                status=200,
            )

        if event.event_type == "Microsoft.Communication.IncomingCall":
            # Extract caller identity
            caller_info = event.data["from"]
            caller_id = (
                caller_info["phoneNumber"]["value"]
                if caller_info["kind"] == "phoneNumber"
                else caller_info["rawId"]
            )

            incoming_call_context = event.data["incomingCallContext"]
            query_parameters = urlencode({"callerId": caller_id})
            guid = uuid.uuid4()

            # Build callback URL (use DevTunnel for local dev)
            callback_events_uri = (
                f"{config['ACS_DEV_TUNNEL']}/acs/callbacks"
                if config["ACS_DEV_TUNNEL"]
                else f"{host_url}/acs/callbacks"
            )
            callback_uri = f"{callback_events_uri}/{guid}?{query_parameters}"

            # Derive WebSocket URL from callback URL
            parsed_url = urlparse(callback_events_uri)
            websocket_url = urlunparse(
                ("wss", parsed_url.netloc, "/acs/ws", "", "", "")
            )

            # Configure bidirectional media streaming
            media_streaming_options = MediaStreamingOptions(
                transport_url=websocket_url,
                transport_type=StreamingTransportType.WEBSOCKET,
                content_type=MediaStreamingContentType.AUDIO,
                audio_channel_type=MediaStreamingAudioChannelType.MIXED,
                start_media_streaming=True,
                enable_bidirectional=True,
                audio_format=AudioFormat.PCM24_K_MONO,
            )

            # Answer the call — ACS will open a WebSocket to /acs/ws
            result = await self.acs_client.answer_call(
                incoming_call_context=incoming_call_context,
                operation_context="incomingCall",
                callback_url=callback_uri,
                media_streaming=media_streaming_options,
            )

            return Response(status=200)

    return Response(status=400)
```

#### SDK Calls Made

| SDK Call | Parameters | Description |
|---|---|---|
| `EventGridEvent.from_dict(event_dict)` | Raw event JSON dict | Parses EventGrid event envelope |
| `self.acs_client.answer_call(...)` | `incoming_call_context`, `operation_context`, `callback_url`, `media_streaming` | Answers the incoming call and starts bidirectional audio streaming via WebSocket |

#### MediaStreamingOptions Explained

| Parameter | Value | Description |
|---|---|---|
| `transport_url` | `wss://<host>/acs/ws` | WebSocket endpoint for ACS to stream audio to |
| `transport_type` | `WEBSOCKET` | Use WebSocket transport (vs HTTP) |
| `content_type` | `AUDIO` | Stream audio content |
| `audio_channel_type` | `MIXED` | Single mixed channel (vs separate channels) |
| `start_media_streaming` | `True` | Begin streaming immediately upon call answer |
| `enable_bidirectional` | `True` | Allow server to send audio back to the caller |
| `audio_format` | `PCM24_K_MONO` | 24kHz, 16-bit, mono PCM |

### 3.4 `process_callback_events()` — Call Lifecycle Events

Handles ACS callback events delivered to `POST /acs/callbacks/<context_id>`.

```python
async def process_callback_events(self, context_id: str, raw_events: list, config):
    for event in raw_events:
        event_data = event["data"]
        call_connection_id = event_data["callConnectionId"]
        # ... event type handling ...
    return Response(status=200)
```

#### Events Handled

| Event Type | Action |
|---|---|
| `Microsoft.Communication.CallConnected` | Logs connection; queries `get_call_properties()` to verify media streaming subscription |
| `Microsoft.Communication.MediaStreamingStarted` | Logs streaming content type, status, and status details |
| `Microsoft.Communication.MediaStreamingStopped` | Logs streaming stopped (same fields as Started) |
| `Microsoft.Communication.MediaStreamingFailed` | Logs error code, subcode, and message from `resultInformation` |
| `Microsoft.Communication.CallDisconnected` | Logs disconnection |

#### SDK Call on CallConnected

```python
properties = await self.acs_client.get_call_connection(
    call_connection_id
).get_call_properties()
```

This retrieves the `media_streaming_subscription` to confirm the bidirectional audio WebSocket is active.

---

## 4. ACSMediaHandler — Voice Live Bridge & Audio Pipeline

**File:** `server/app/handler/acs_media_handler.py`
**Class:** `ACSMediaHandler`

The central handler — manages the real-time Voice Live SDK connection, routes audio bidirectionally between clients and the LLM, handles TTS buffering, ambient mixing, and barge-in.

### 4.1 Class Diagram

```mermaid
classDiagram
    class ACSMediaHandler {
        -endpoint: str
        -api_key: str
        -model: str
        -mode: str
        -agent_name: str
        -agent_version: str
        -project_name: str
        -managed_identity_client_id: str
        -voicelive_conn: VoiceLiveConnection
        -_conn_manager: AsyncContextManager
        -_connected: asyncio.Event
        -_connection_dead: bool
        -send_task: Task
        -incoming_websocket: WebSocket
        -is_raw_audio: bool
        -_tts_output_buffer: bytearray
        -_tts_buffer_lock: asyncio.Lock
        -_max_buffer_size: int
        -_buffer_warning_logged: bool
        -_tts_playback_started: bool
        -_min_buffer_to_start: int
        -_ambient_mixer: Optional~AmbientMixer~
        +__init__(config: dict)
        +connect()
        +init_incoming_websocket(socket, is_raw_audio)
        +audio_to_voicelive(audio_b64: str)
        +acs_to_voicelive(stream_data)
        +web_to_voicelive(audio_bytes)
        +send_message(message: Data)
        +voicelive_to_acs(base64_data)
        +stop_audio()
        +stop_audio_output()
        -_receiver_loop()
        -_send_continuous_audio(chunk_size: int)
    }

    ACSMediaHandler --> AmbientMixer : optional composition
    ACSMediaHandler --> VoiceLiveConnection : SDK connection
    ACSMediaHandler --> AzureKeyCredential : model mode auth
    ACSMediaHandler --> ManagedIdentityCredential : agent mode auth
```

### 4.2 Constructor — Instance State

A **new `ACSMediaHandler` is created per WebSocket connection** (one per call/session). This is critical — it is not a singleton.

```python
# In server.py — a new handler per connection:
handler = ACSMediaHandler(app.config)
await handler.init_incoming_websocket(websocket, is_raw_audio=False)  # ACS
# or
handler = ACSMediaHandler(app.config)
await handler.init_incoming_websocket(websocket, is_raw_audio=True)   # Web
```

#### Instance Variables

| Variable | Type | Default | Description |
|---|---|---|---|
| `endpoint` | `str` | from config | Voice Live API endpoint URL |
| `api_key` | `str` | `""` | API key (model mode only) |
| `model` | `str` | `"gpt-4o-mini"` | Model deployment name |
| `mode` | `str` | `"model"` | `"model"` or `"agent"` |
| `agent_name` | `str` | `""` | Foundry Agent name (agent mode) |
| `agent_version` | `str` | `""` | Foundry Agent version (agent mode) |
| `project_name` | `str` | `""` | Foundry project name (agent mode) |
| `managed_identity_client_id` | `str` | `""` | UAMI client ID (agent mode) |
| `voicelive_conn` | `VoiceLiveConnection` | `None` | Active Voice Live SDK connection |
| `_conn_manager` | `AsyncContextManager` | `None` | Connection context manager for cleanup |
| `_connected` | `asyncio.Event` | unset | Signals when SDK connection is ready |
| `_connection_dead` | `bool` | `False` | True if connection has fatally failed |
| `incoming_websocket` | `WebSocket` | `None` | Client-facing WebSocket (Quart) |
| `is_raw_audio` | `bool` | `True` | `True` = web (raw binary), `False` = ACS (JSON) |
| `_tts_output_buffer` | `bytearray` | empty | Accumulates TTS audio for ambient mixing |
| `_tts_buffer_lock` | `asyncio.Lock` | — | Protects concurrent buffer access |
| `_max_buffer_size` | `int` | `480000` | Max buffer = 10 seconds of audio |
| `_tts_playback_started` | `bool` | `False` | Whether TTS playback has begun |
| `_min_buffer_to_start` | `int` | `9600` | 200ms minimum buffer before TTS starts |
| `_ambient_mixer` | `Optional[AmbientMixer]` | `None` | Ambient mixer instance (if enabled) |

### 4.3 `connect()` — Voice Live SDK Connection

This method establishes the Voice Live session. It branches based on `mode`:

```mermaid
flowchart TD
    Start["connect()"] --> Mode{self.mode}

    Mode -->|"model"| KeyCred["credential = AzureKeyCredential(self.api_key)"]
    KeyCred --> ModelConn["voicelive_connect(<br/>endpoint=self.endpoint,<br/>credential=credential,<br/>model=self.model)"]

    Mode -->|"agent"| MICred["credential = ManagedIdentityCredential(<br/>client_id=self.managed_identity_client_id)"]
    MICred --> AgentConf["agent_config = {<br/>agent_name, agent_version, project_name}"]
    AgentConf --> AgentConn["voicelive_connect(<br/>endpoint=self.endpoint,<br/>credential=credential,<br/>agent_config=agent_config)"]

    ModelConn --> Enter["voicelive_conn = await _conn_manager.__aenter__()"]
    AgentConn --> Enter

    Enter --> Session{mode?}
    Session -->|"model"| FullConfig["RequestSession(<br/>modalities=[TEXT, AUDIO],<br/>input/output PCM16,<br/>ServerVad(threshold=0.5,<br/>prefix_padding_ms=300,<br/>silence_duration_ms=500),<br/>AudioEchoCancellation(),<br/>AudioNoiseReduction(azure_deep_noise_suppression))"]
    Session -->|"agent"| MinConfig["RequestSession(<br/>input/output PCM16 only)"]

    FullConfig --> Update["voicelive_conn.session.update(session=config)"]
    MinConfig --> Update
    Update --> Signal["_connected.set()"]
    Signal --> Receiver["asyncio.create_task(_receiver_loop())"]
```

#### Voice Live SDK Calls in `connect()`

| Call | Mode | Description |
|---|---|---|
| `voicelive_connect(endpoint, credential, model)` | model | Opens WebSocket to Voice Live with API key + model name |
| `voicelive_connect(endpoint, credential, agent_config)` | agent | Opens WebSocket to Voice Live with managed identity + agent definition |
| `conn.__aenter__()` | both | Enters async context manager, completes WebSocket handshake |
| `conn.session.update(session=RequestSession(...))` | both | Sends session configuration (audio formats, VAD, echo cancellation) |

#### Model Mode Session Config (Full)

```python
session_config = RequestSession(
    modalities=[Modality.TEXT, Modality.AUDIO],
    input_audio_format=InputAudioFormat.PCM16,
    output_audio_format=OutputAudioFormat.PCM16,
    turn_detection=ServerVad(
        threshold=0.5,           # VAD sensitivity (0-1)
        prefix_padding_ms=300,   # Audio to keep before speech onset
        silence_duration_ms=500, # Silence before end-of-turn
    ),
    input_audio_echo_cancellation=AudioEchoCancellation(),
    input_audio_noise_reduction=AudioNoiseReduction(
        type="azure_deep_noise_suppression"
    ),
)
```

#### Agent Mode Session Config (Minimal)

```python
session_config = RequestSession(
    input_audio_format=InputAudioFormat.PCM16,
    output_audio_format=OutputAudioFormat.PCM16,
)
# Voice, instructions, tools are controlled by the Foundry Agent definition
```

### 4.4 `_receiver_loop()` — Voice Live Event Processing

An infinite async iterator that processes all server-sent events from the Voice Live SDK. Runs as a background `asyncio.Task`.

```python
async def _receiver_loop(self):
    async for event in self.voicelive_conn:
        event_type = event.type
        match event_type:
            case ServerEventType.SESSION_CREATED: ...
            case ServerEventType.SESSION_UPDATED: ...
            # ... etc
```

#### Complete Event Handling Table

| Event | Handler Logic | SDK Calls Made | Client Messages Sent |
|---|---|---|---|
| `SESSION_CREATED` | Log session ID from `event.session.id` | None | None |
| `SESSION_UPDATED` | Trigger proactive greeting | `conversation.item.create(item=MessageItem(...))` + `response.create()` | None (greeting audio comes via `RESPONSE_AUDIO_DELTA`) |
| `INPUT_AUDIO_BUFFER_CLEARED` | Log | None | None |
| `INPUT_AUDIO_BUFFER_SPEECH_STARTED` | Log VAD start time; trigger barge-in | None | `{"Kind": "StopAudio", ...}` via `stop_audio()` |
| `INPUT_AUDIO_BUFFER_SPEECH_STOPPED` | Log | None | None |
| `CONVERSATION_ITEM_INPUT_AUDIO_TRANSCRIPTION_COMPLETED` | Log user transcript | None | None |
| `CONVERSATION_ITEM_INPUT_AUDIO_TRANSCRIPTION_FAILED` | Log error | None | None |
| `RESPONSE_AUDIO_DELTA` | Decode audio; route to buffer or direct send | None | Audio bytes or JSON (see below) |
| `RESPONSE_AUDIO_TRANSCRIPT_DONE` | Log AI transcript | None | `{"Kind": "Transcription", "Text": "..."}` |
| `RESPONSE_DONE` | Log response ID | None | None |
| `ERROR` | Log error | None | None |

#### Greeting — SDK Conversation API

```python
# Create a system message telling the model to greet the user
await self.voicelive_conn.conversation.item.create(
    item=MessageItem(
        role="system",
        content=[InputTextContentPart(text="Say something to welcome the user.")],
    )
)
# Trigger the model to generate a response (audio greeting)
await self.voicelive_conn.response.create()
```

#### RESPONSE_AUDIO_DELTA — Audio Output Routing

```mermaid
flowchart TD
    Delta["RESPONSE_AUDIO_DELTA event"] --> Decode{delta type?}
    Decode -->|str| B64Dec["base64.b64decode(delta)"]
    Decode -->|bytes| Raw["Use delta directly"]

    B64Dec --> AmbientCheck{Ambient mixer<br/>enabled?}
    Raw --> AmbientCheck

    AmbientCheck -->|Yes| Buffer["Append to _tts_output_buffer<br/>(consumed by _send_continuous_audio)"]
    Buffer --> SizeCheck{buffer > 480KB?}
    SizeCheck -->|Yes| Warn["Log buffer size warning"]
    SizeCheck -->|No| Done

    AmbientCheck -->|No| RawCheck{is_raw_audio?}
    RawCheck -->|Yes / Web| SendRaw["send_message(audio_bytes)<br/>Raw binary PCM"]
    RawCheck -->|No / ACS| SendACS["voicelive_to_acs(b64)<br/>JSON AudioData wrapper"]

    Warn --> Done[" "]
    SendRaw --> Done
    SendACS --> Done
```

### 4.5 `audio_to_voicelive()` — Sending Audio to Voice Live

```python
async def audio_to_voicelive(self, audio_b64: str):
    await self._connected.wait()  # Block until SDK connection is ready
    if self.voicelive_conn and not self._connection_dead:
        await self.voicelive_conn.input_audio_buffer.append(audio=audio_b64)
```

**SDK Call:** `voicelive_conn.input_audio_buffer.append(audio=audio_b64)` — Sends a base64-encoded PCM audio chunk to Voice Live's input buffer. The SDK handles framing and transport.

### 4.6 `acs_to_voicelive()` — ACS Audio Ingestion

Processes incoming JSON messages from the ACS WebSocket:

```python
async def acs_to_voicelive(self, stream_data):
    data = json.loads(stream_data)
    if data.get("kind") == "AudioData":
        audio_data = data.get("audioData", {})
        incoming_data = audio_data.get("data", "")

        if incoming_data:
            incoming_bytes = base64.b64decode(incoming_data)
            chunk_size = len(incoming_bytes)
        else:
            chunk_size = DEFAULT_CHUNK_SIZE  # 4800 bytes

        # Always send ambient audio back (if enabled)
        await self._send_continuous_audio(chunk_size)

        # Only forward non-silent audio to Voice Live
        if not audio_data.get("silent", True):
            await self.audio_to_voicelive(audio_data.get("data"))
```

Key details:
- ACS sends both **silent** (no speech) and **non-silent** frames.
- Silent frames still trigger `_send_continuous_audio()` to maintain continuous ambient output.
- Only non-silent frames are forwarded to Voice Live.

### 4.7 `web_to_voicelive()` — Web Client Audio Ingestion

```python
async def web_to_voicelive(self, audio_bytes):
    chunk_size = len(audio_bytes)
    await self._send_continuous_audio(chunk_size)  # Ambient output
    audio_b64 = base64.b64encode(audio_bytes).decode("ascii")
    await self.audio_to_voicelive(audio_b64)
```

Web clients send raw binary `Int16Array` buffers. The handler base64-encodes them before forwarding to Voice Live. Unlike ACS, there is no silent/non-silent distinction — all frames are forwarded.

### 4.8 `_send_continuous_audio()` — Ambient + TTS Mixing Engine

This is the real-time audio output path. Called on **every incoming audio frame** to ensure continuous output to the caller.

```mermaid
flowchart TD
    Entry["_send_continuous_audio(chunk_size)"] --> Enabled{Ambient enabled?}
    Enabled -->|No| Return["return (no-op)"]
    Enabled -->|Yes| Lock["async with _tts_buffer_lock"]
    Lock --> GetAmbient["ambient_bytes = _ambient_mixer.get_ambient_only_chunk(chunk_size)"]

    GetAmbient --> Started{_tts_playback_started?}

    Started -->|Yes| FullBuf{"buffer >= chunk_size?"}
    FullBuf -->|Yes| FullMix["Extract chunk_size bytes from buffer<br/>Mix: ambient + TTS<br/>np.clip(-0.95, 0.95)"]
    FullBuf -->|No| AnyBuf{"buffer > 0?"}
    AnyBuf -->|Yes| PartialMix["Extract remaining bytes<br/>Mix partial TTS into ambient<br/>np.clip(-0.95, 0.95)<br/>Reset _tts_playback_started"]
    AnyBuf -->|No| AmbientOnly1["output = ambient_bytes<br/>Reset _tts_playback_started"]

    Started -->|No| Threshold{"buffer >= _min_buffer_to_start?<br/>(9600 bytes / 200ms)"}
    Threshold -->|Yes| StartPlay["Set _tts_playback_started = True"]
    StartPlay --> FullMix
    Threshold -->|No| AmbientOnly2["output = ambient_bytes"]

    FullMix --> Send
    PartialMix --> Send
    AmbientOnly1 --> Send
    AmbientOnly2 --> Send

    Send{is_raw_audio?}
    Send -->|Yes / Web| SendBin["send_message(output_bytes)<br/>Raw binary"]
    Send -->|No / ACS| SendJSON["send_message(JSON)<br/>{Kind: AudioData, AudioData: {Data: b64}}"]
```

#### Mixing Math (Full Chunk)

```python
# Convert int16 PCM → float32 normalized [-1.0, 1.0]
ambient = np.frombuffer(ambient_bytes, dtype=np.int16).astype(np.float32) / 32768.0
tts = np.frombuffer(tts_chunk, dtype=np.int16).astype(np.float32) / 32768.0

# Additive mixing
mixed = ambient + tts

# Hard clip at 95% to prevent distortion
mixed = np.clip(mixed, -0.95, 0.95)

# Convert back to int16 PCM bytes
output_bytes = (mixed * 32767).astype(np.int16).tobytes()
```

#### Partial Chunk Mixing (Buffer Drain)

When the TTS buffer has fewer bytes than `chunk_size` (end of utterance):

```python
ambient = np.frombuffer(ambient_bytes, dtype=np.int16).astype(np.float32) / 32768.0
tts_samples = len(tts_chunk) // 2  # bytes → samples
tts = np.frombuffer(tts_chunk, dtype=np.int16).astype(np.float32) / 32768.0

# Only mix TTS into the first portion of the ambient chunk
ambient[:tts_samples] += tts
mixed = np.clip(ambient, -0.95, 0.95)
output_bytes = (mixed * 32767).astype(np.int16).tobytes()
```

### 4.9 `stop_audio()` — Barge-In Handling

Called when `INPUT_AUDIO_BUFFER_SPEECH_STARTED` is received (user started speaking while AI is talking):

```python
async def stop_audio(self):
    # Tell client to stop playing current audio
    stop_audio_data = {"Kind": "StopAudio", "AudioData": None, "StopAudio": {}}
    await self.send_message(json.dumps(stop_audio_data))

    # Clear the TTS buffer so stale audio isn't mixed into future output
    if self._ambient_mixer is not None:
        async with self._tts_buffer_lock:
            self._tts_output_buffer.clear()
            self._tts_playback_started = False
```

### 4.10 `voicelive_to_acs()` — ACS Output Framing

Wraps audio bytes in the JSON envelope that ACS expects:

```python
async def voicelive_to_acs(self, base64_data):
    data = {
        "Kind": "AudioData",
        "AudioData": {"Data": base64_data},
        "StopAudio": None,
    }
    await self.send_message(json.dumps(data))
```

### 4.11 `stop_audio_output()` — Connection Cleanup

Called in the `finally` block of both WebSocket endpoints:

```python
async def stop_audio_output(self):
    if self.send_task:
        self.send_task.cancel()
    if self._conn_manager:
        await self._conn_manager.__aexit__(None, None, None)
        self.voicelive_conn = None
```

Properly exits the Voice Live SDK async context manager, closing the WebSocket.

---

## 5. AmbientMixer — DSP & Background Audio

**File:** `server/app/handler/ambient_mixer.py`
**Class:** `AmbientMixer`

A synchronous DSP engine that loads WAV files, loops them seamlessly, and provides audio chunks for mixing with TTS output. No external DSP libraries — pure numpy.

### 5.1 Class Diagram

```mermaid
classDiagram
    class AmbientMixer {
        +PRESETS: dict$
        -preset: str
        -_noise_buffer: Optional~np.ndarray~
        -_noise_position: int
        -_ambient_gain: float
        +__init__(preset: str)
        +is_enabled() bool
        +get_ambient_only_chunk(chunk_size_bytes: int) bytes
        -_load_noise(preset: str) np.ndarray
        -_generate_synthetic_noise(duration_sec: float) np.ndarray
        -_get_noise_chunk(num_samples: int) np.ndarray
        -_soft_clip(audio: np.ndarray, threshold: float) np.ndarray
    }
```

### 5.2 Preset Configuration

```python
PRESETS = {
    "none":        {"file": None},
    "office":      {"file": "office.wav"},
    "call_center": {"file": "callcenter.wav"},
}
```

Audio files are stored in `server/app/audio/` and must be:
- **Format:** WAV (uncompressed PCM)
- **Sample rate:** 24,000 Hz
- **Bit depth:** 16-bit signed
- **Channels:** Mono
- **Duration:** 30-60 seconds (loops seamlessly)

### 5.3 `_load_noise()` — WAV File Loading Pipeline

```mermaid
flowchart TD
    Start["_load_noise(preset)"] --> FindFile["audio_dir = Path(__file__).parent.parent / 'audio'<br/>audio_path = audio_dir / PRESETS[preset]['file']"]
    FindFile --> Exists{File exists?}
    Exists -->|No| Synth["_generate_synthetic_noise()"]
    Exists -->|Yes| Open["wave.open(audio_path, 'rb')"]
    Open --> Read["Read all frames as raw bytes"]
    Read --> BitDepth{Sample width?}
    BitDepth -->|2 bytes| Int16["np.frombuffer(dtype=int16) / 32768.0"]
    BitDepth -->|1 byte| Uint8["(np.frombuffer(dtype=uint8) - 128) / 128.0"]
    BitDepth -->|other| Error["raise ValueError"]
    Int16 --> Channels{Stereo?}
    Uint8 --> Channels
    Channels -->|Yes| Mono["reshape(-1, 2).mean(axis=1)"]
    Channels -->|No| Resample
    Mono --> Resample{Rate != 24kHz?}
    Resample -->|Yes| Interp["np.interp() to resample"]
    Resample -->|No| Normalize
    Interp --> Normalize["Normalize to -40dB RMS<br/>target = 10^(-40/20) = 0.01"]
    Normalize --> Return["return audio.astype(np.float32)"]
    Synth --> Return
```

#### RMS Normalization

```python
rms = np.sqrt(np.mean(audio**2))
target_rms = 10 ** (-40 / 20)  # -40dB ≈ 0.01
if rms > 1e-10:
    audio = audio * (target_rms / rms)
```

This normalizes all ambient audio to a consistent -40dB RMS level, ensuring quiet background regardless of source file levels.

### 5.4 `_generate_synthetic_noise()` — Brown Noise Fallback

When WAV files are missing, generates synthetic brown noise:

```python
def _generate_synthetic_noise(self, duration_sec: float = 30.0) -> np.ndarray:
    num_samples = int(SAMPLE_RATE * duration_sec)  # 720,000 samples
    rng = np.random.default_rng(seed=42)            # Deterministic seed

    # Brown noise via cumulative random walk
    noise = rng.standard_normal(num_samples).astype(np.float32)
    for i in range(1, len(noise)):
        noise[i] = 0.98 * noise[i - 1] + 0.02 * noise[i]

    # Normalize to peak amplitude 0.1
    noise = noise / (np.max(np.abs(noise)) + 1e-10) * 0.1
    return noise
```

The brown noise is generated with a simple IIR filter: `y[n] = 0.98 * y[n-1] + 0.02 * x[n]`. This produces a low-frequency-heavy spectrum that sounds more natural than white noise.

### 5.5 `_get_noise_chunk()` — Seamless Looping

```python
def _get_noise_chunk(self, num_samples: int) -> np.ndarray:
    chunk = np.zeros(num_samples, dtype=np.float32)
    remaining = num_samples
    offset = 0

    while remaining > 0:
        available = len(self._noise_buffer) - self._noise_position
        to_copy = min(available, remaining)
        chunk[offset:offset + to_copy] = self._noise_buffer[
            self._noise_position:self._noise_position + to_copy
        ]
        self._noise_position += to_copy
        offset += to_copy
        remaining -= to_copy

        if self._noise_position >= len(self._noise_buffer):
            self._noise_position = 0  # Seamless loop

    return chunk
```

Maintains a `_noise_position` cursor that wraps around the buffer, producing seamless looping without clicks or pops.

### 5.6 `get_ambient_only_chunk()` — Public Output Method

The primary method called by `ACSMediaHandler._send_continuous_audio()`:

```python
def get_ambient_only_chunk(self, chunk_size_bytes: int) -> bytes:
    if not self.is_enabled():
        return b'\x00' * chunk_size_bytes  # Silence

    num_samples = chunk_size_bytes // BYTES_PER_SAMPLE  # bytes → samples
    noise = self._get_noise_chunk(num_samples)
    output = noise * self._ambient_gain                 # Apply gain (0.20)
    output = self._soft_clip(output)                    # Prevent clipping
    return (output * 32767).astype(np.int16).tobytes()  # float32 → int16 PCM
```

### 5.7 `_soft_clip()` — Distortion Prevention

```python
def _soft_clip(self, audio: np.ndarray, threshold: float = 0.95) -> np.ndarray:
    return np.tanh(audio / threshold) * threshold
```

Uses `tanh` for soft saturation instead of hard clipping. Samples approaching the threshold are gradually compressed rather than abruptly cut off, preventing audible distortion artifacts.

---

## 6. Inter-Handler Relationships

```mermaid
sequenceDiagram
    participant Server as server.py
    participant AEH as AcsEventHandler
    participant AMH as ACSMediaHandler
    participant AM as AmbientMixer
    participant VL as Voice Live SDK

    Note over Server: App startup
    Server->>AEH: __init__(config) — singleton

    Note over Server: Incoming phone call
    Server->>AEH: process_incoming_call()
    AEH->>AEH: answer_call() → ACS opens WS to /acs/ws

    Note over Server: ACS WebSocket connects
    Server->>AMH: __init__(config) — per connection
    AMH->>AM: AmbientMixer(preset) — if enabled
    Server->>AMH: init_incoming_websocket(ws, is_raw_audio=False)
    Server->>AMH: connect() — background task

    AMH->>VL: voicelive_connect()
    AMH->>VL: session.update()
    AMH->>AMH: _receiver_loop() — background task

    loop Every ACS audio frame
        Server->>AMH: acs_to_voicelive(msg)
        AMH->>AM: get_ambient_only_chunk() — ambient output
        AMH->>VL: input_audio_buffer.append() — if not silent
    end

    loop Voice Live responses
        VL-->>AMH: RESPONSE_AUDIO_DELTA
        AMH->>AMH: Buffer TTS or send directly
        AMH->>AM: get_ambient_only_chunk() — for mixing
    end
```

### Lifecycle Summary

| Phase | AcsEventHandler | ACSMediaHandler | AmbientMixer |
|---|---|---|---|
| App startup | Created once (singleton) | — | — |
| Incoming call | `process_incoming_call()` → answers call | — | — |
| WebSocket open | — | Created (per connection) | Created (per handler, if enabled) |
| Session setup | — | `connect()` → Voice Live SDK | — |
| Audio streaming | `process_callback_events()` (logging) | `acs_to_voicelive()` / `web_to_voicelive()` | `get_ambient_only_chunk()` |
| Barge-in | — | `stop_audio()` clears buffer | — |
| Disconnect | `process_callback_events()` (logging) | `stop_audio_output()` closes SDK | Garbage collected with handler |

---

## 7. Voice Live SDK API Reference

All SDK calls made by `ACSMediaHandler`, documented by method:

### Connection

| SDK Call | Method | Description |
|---|---|---|
| `voicelive_connect(endpoint, credential, model)` | `connect()` | Open model-mode connection |
| `voicelive_connect(endpoint, credential, agent_config)` | `connect()` | Open agent-mode connection |
| `conn_manager.__aenter__()` | `connect()` | Enter async context, complete handshake |
| `conn_manager.__aexit__(None, None, None)` | `stop_audio_output()` | Close connection cleanly |

### Session

| SDK Call | Method | Description |
|---|---|---|
| `voicelive_conn.session.update(session=RequestSession(...))` | `connect()` | Configure audio formats, VAD, echo cancellation |

### Audio Input

| SDK Call | Method | Description |
|---|---|---|
| `voicelive_conn.input_audio_buffer.append(audio=b64)` | `audio_to_voicelive()` | Send base64 PCM audio to Voice Live |

### Conversation

| SDK Call | Method | Description |
|---|---|---|
| `voicelive_conn.conversation.item.create(item=MessageItem(...))` | `_receiver_loop()` | Create a conversation item (system message for greeting) |
| `voicelive_conn.response.create()` | `_receiver_loop()` | Trigger the model to generate a response |

### Events (received via `async for event in voicelive_conn`)

| Event Type | Key Fields | Description |
|---|---|---|
| `SESSION_CREATED` | `event.session.id` | Session established |
| `SESSION_UPDATED` | — | Session config applied |
| `INPUT_AUDIO_BUFFER_CLEARED` | — | Input buffer was cleared |
| `INPUT_AUDIO_BUFFER_SPEECH_STARTED` | `event.audio_start_ms` | VAD detected speech onset |
| `INPUT_AUDIO_BUFFER_SPEECH_STOPPED` | — | VAD detected speech end |
| `CONVERSATION_ITEM_INPUT_AUDIO_TRANSCRIPTION_COMPLETED` | `event.transcript` | User speech transcribed |
| `CONVERSATION_ITEM_INPUT_AUDIO_TRANSCRIPTION_FAILED` | `event.error` | Transcription failed |
| `RESPONSE_AUDIO_DELTA` | `event.delta` (str or bytes) | Incremental TTS audio chunk |
| `RESPONSE_AUDIO_TRANSCRIPT_DONE` | `event.transcript` | Complete AI response text |
| `RESPONSE_DONE` | `event.response.id` | Response generation complete |
| `ERROR` | full event | Error from Voice Live |

---

## 8. ACS Call Automation SDK API Reference

All SDK calls made by `AcsEventHandler`:

| SDK Call | Method | Description |
|---|---|---|
| `CallAutomationClient.from_connection_string(conn_str)` | `__init__()` | Create ACS client from connection string |
| `EventGridEvent.from_dict(event_dict)` | `process_incoming_call()` | Parse EventGrid event payload |
| `acs_client.answer_call(context, operation_context, callback_url, media_streaming)` | `process_incoming_call()` | Answer incoming call with media streaming config |
| `acs_client.get_call_connection(id).get_call_properties()` | `process_callback_events()` | Query active call properties (verify streaming) |

---

## 9. WebSocket Protocol Contracts

### 9.1 ACS WebSocket (`/acs/ws`)

#### Inbound (ACS → Server)

```json
{
  "kind": "AudioData",
  "audioData": {
    "data": "<base64-encoded PCM bytes>",
    "silent": true
  }
}
```

- `silent: true` — No speech detected; ambient output still sent back.
- `silent: false` — Speech present; audio forwarded to Voice Live.

#### Outbound (Server → ACS)

**Audio data:**
```json
{
  "Kind": "AudioData",
  "AudioData": { "Data": "<base64-encoded PCM bytes>" },
  "StopAudio": null
}
```

**Barge-in signal:**
```json
{
  "Kind": "StopAudio",
  "AudioData": null,
  "StopAudio": {}
}
```

### 9.2 Web WebSocket (`/web/ws`)

#### Inbound (Browser → Server)

Raw binary: `ArrayBuffer` containing `Int16Array` PCM samples at 24kHz mono.

#### Outbound (Server → Browser)

**Audio data:** Raw binary PCM bytes (16-bit signed, 24kHz, mono).

**Barge-in signal (JSON string):**
```json
{"Kind": "StopAudio"}
```

**Transcript (JSON string):**
```json
{"Kind": "Transcription", "Text": "Hello, how can I help you today?"}
```

---

## 10. Audio Format & Constants

| Constant | Value | Location | Description |
|---|---|---|---|
| `DEFAULT_CHUNK_SIZE` | `4800` | `acs_media_handler.py:32` | Bytes per 100ms chunk (24000 &times; 0.1 &times; 2) |
| `SAMPLE_RATE` | `24000` | `ambient_mixer.py:11` | 24kHz sample rate |
| `BYTES_PER_SAMPLE` | `2` | `ambient_mixer.py:12` | 16-bit = 2 bytes per sample |
| `CHANNELS` | `1` | `ambient_mixer.py:13` | Mono audio |
| `_max_buffer_size` | `480000` | `acs_media_handler.py:58` | Max TTS buffer = 10 seconds |
| `_min_buffer_to_start` | `9600` | `acs_media_handler.py:61` | Min buffer before TTS playback = 200ms |
| `_ambient_gain` | `0.20` | `ambient_mixer.py:47` | Ambient volume multiplier |

### Audio Pipeline Data Types

| Stage | Type | Range | Format |
|---|---|---|---|
| ACS input | `str` (base64) | — | Base64-encoded int16 PCM |
| Web input | `bytes` | — | Raw int16 PCM |
| Voice Live input | `str` (base64) | — | Base64-encoded int16 PCM |
| Voice Live output (`event.delta`) | `str` or `bytes` | — | Base64 string or raw bytes |
| Mixing (internal) | `np.float32` | `[-1.0, 1.0]` | Normalized floating point |
| Clipped output | `np.float32` | `[-0.95, 0.95]` | After `np.clip` |
| Final output | `np.int16` | `[-32767, 32767]` | Back to PCM int16 |

---

## 11. Error Handling & Resilience

### Connection Failure

```python
# In connect()
except Exception:
    logger.exception("[VoiceLiveACSHandler] Failed to connect")
    self._connection_dead = True
    self._connected.set()  # Unblock waiting callers
```

Once `_connection_dead` is set, `audio_to_voicelive()` silently drops all subsequent audio:

```python
async def audio_to_voicelive(self, audio_b64: str):
    await self._connected.wait()
    if self.voicelive_conn and not self._connection_dead:
        # ... send audio
```

### Connection Loss During Streaming

```python
# In audio_to_voicelive()
except Exception:
    if not self._connection_dead:
        self._connection_dead = True
        logger.exception("[VoiceLiveACSHandler] Connection lost")
```

The flag ensures the error is logged only once, preventing log spam.

### TTS Buffer Overflow Protection

```python
if len(self._tts_output_buffer) > self._max_buffer_size:
    if not self._buffer_warning_logged:
        logger.warning(f"TTS buffer large: {len(self._tts_output_buffer)} bytes.")
        self._buffer_warning_logged = True
elif self._buffer_warning_logged and len(self._tts_output_buffer) < self._max_buffer_size // 2:
    self._buffer_warning_logged = False  # Reset once buffer drains
```

The buffer is capped at 480KB (10 seconds). A warning is logged once when exceeded, and the flag resets when the buffer drops below 50%.

### WAV File Loading Fallback

```python
# In _load_noise()
if not audio_path.exists():
    return self._generate_synthetic_noise()
# ...
except Exception as e:
    logger.error(f"Failed to load {audio_path}: {e}, using synthetic noise")
    return self._generate_synthetic_noise()
```

Any failure in WAV loading (missing file, corrupt data, unsupported format) gracefully falls back to synthetic brown noise.

---

## 12. Database

This project does **not use a database**. All state is held in-memory within handler instances:

- **`AcsEventHandler`** — Stateless beyond the `CallAutomationClient` instance. No call state is persisted; ACS manages call state internally.
- **`ACSMediaHandler`** — Per-connection state (TTS buffer, connection status, mixer) lives for the duration of a single WebSocket session and is garbage collected on disconnect.
- **`AmbientMixer`** — Holds the loaded audio buffer and playback position in memory. Reloaded fresh for each new connection.

Call metadata (caller ID, connection IDs, correlation IDs) is logged but not stored. There is no session persistence, conversation history, or user data storage.

---

## 13. Configuration Injection

All handlers receive configuration via a `config` dictionary (Quart's `app.config`), injected at construction time:

```python
# server.py
app.config["AZURE_VOICE_LIVE_ENDPOINT"] = os.getenv("AZURE_VOICE_LIVE_ENDPOINT")
app.config["VOICE_LIVE_MODE"] = os.getenv("VOICE_LIVE_MODE", "model")
# ... etc

acs_handler = AcsEventHandler(app.config)       # singleton
handler = ACSMediaHandler(app.config)            # per connection
```

### Config Keys Used by Each Handler

| Config Key | AcsEventHandler | ACSMediaHandler | AmbientMixer |
|---|---|---|---|
| `ACS_CONNECTION_STRING` | Yes | — | — |
| `ACS_DEV_TUNNEL` | Yes (via process_incoming_call) | — | — |
| `AZURE_VOICE_LIVE_ENDPOINT` | — | Yes | — |
| `AZURE_VOICE_LIVE_API_KEY` | — | Yes (model mode) | — |
| `VOICE_LIVE_MODEL` | — | Yes | — |
| `VOICE_LIVE_MODE` | — | Yes | — |
| `VOICE_LIVE_AGENT_NAME` | — | Yes (agent mode) | — |
| `VOICE_LIVE_AGENT_VERSION` | — | Yes (agent mode) | — |
| `VOICE_LIVE_PROJECT_NAME` | — | Yes (agent mode) | — |
| `AZURE_USER_ASSIGNED_IDENTITY_CLIENT_ID` | — | Yes (agent mode) | — |
| `AMBIENT_PRESET` | — | Yes (passed to AmbientMixer) | Yes (via constructor) |

---

## 14. Extending the Handlers

### Adding a New Ambient Preset

1. Place a WAV file (24kHz, 16-bit, mono) in `server/app/audio/`.
2. Add the preset to `AmbientMixer.PRESETS`:

```python
PRESETS = {
    "none": {"file": None},
    "office": {"file": "office.wav"},
    "call_center": {"file": "callcenter.wav"},
    "cafe": {"file": "cafe.wav"},  # new preset
}
```

3. Set `AMBIENT_PRESET=cafe` in `.env`.

### Adding a New Voice Live Event Handler

Add a new `case` to the `match` statement in `_receiver_loop()`:

```python
case ServerEventType.RATE_LIMITS_UPDATED:
    limits = event.get("rate_limits", [])
    logger.info("Rate limits: %s", limits)
```

### Supporting a New Client Transport

Create a new method following the pattern of `acs_to_voicelive()` / `web_to_voicelive()`:

```python
async def custom_to_voicelive(self, raw_data):
    """Process audio from a custom client."""
    chunk_size = len(raw_data)
    await self._send_continuous_audio(chunk_size)
    audio_b64 = base64.b64encode(raw_data).decode("ascii")
    await self.audio_to_voicelive(audio_b64)
```

Wire it up with a new WebSocket endpoint in `server.py` and call `init_incoming_websocket(ws, is_raw_audio=True/False)` accordingly.
