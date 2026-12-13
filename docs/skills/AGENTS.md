# Deepdub Platform — Agent Instructions

## Project Structure

This is a monorepo containing Deepdub's platform services:

- `projects/deepdub-rest-api` — Go REST API for TTS, voice management, infrastructure
- `projects/stream-generation-eks` — WebSocket streaming TTS service
- `projects/gender-detection` — Python FastAPI gender classification from audio
- `projects/qc_management` — Quality control management service
- `libs/` — Shared Python libraries
- `tools/` — Migration scripts and utilities

## Deepdub API Reference

### Base URLs

Every API runs in two regions. The EU host is the US host with `.eu` inserted before `.deepdub.ai`.

| API | US (default) | EU |
|-----|--------------|-----|
| REST | `https://restapi.deepdub.ai/api/v1` | `https://restapi.eu.deepdub.ai/api/v1` |
| Generate Audio Streamed | `wss://wsgw.deepdub.ai/open` | `wss://wsgw.eu.deepdub.ai/open` |
| LLM Integration / Voice Agents | `wss://wss.deepdub.ai/ws` | `wss://wss.eu.deepdub.ai/ws` |
| Real-time speech-to-text | `wss://wsgw.deepdub.ai/transcribe-websocket` | `wss://wsgw.eu.deepdub.ai/transcribe-websocket` |

An API key is bound to one region.

### Authentication

All requests require `x-api-key` header. Key format: `dd-{random}{checksum}`.

Free trial key (rate-limited by IP): `dd-00000000000000000000000065c9cbfe`

Store production keys in a secrets manager, never in code.

### Default Model

`dd-etts-4.0` — always use this unless specified otherwise.

### Default transport

Use WebSocket for text-to-speech by default. It is the fastest path: open one connection, keep it open, and send every request on it. Audio streams back in chunks while it is generated.

- With the SDK: Python `conn.async_tts()` inside `client.async_connect()`, or JavaScript `deepdub.asyncTts()` after `deepdub.connect()`.
- Without the SDK: the raw Generate Audio Streamed API at `wss://wsgw.deepdub.ai/open` (see below).
- Text arriving token by token from an LLM (voice agents): LLM Integration / Voice Agents at `wss://wss.deepdub.ai/ws`.

Use the REST endpoint (`POST /tts`) or Python `client.tts()` only for testing and one-off files where latency does not matter.

### REST Endpoints

#### POST /tts — REST endpoint for testing

Second choice for text-to-speech; prefer the WebSocket API. Returns audio stream (MP3 by default).

```json
{
  "model": "dd-etts-4.0",
  "targetText": "Hello world",
  "locale": "en-US",
  "voicePromptId": "bd1b00bb-be1c-4679-8eaa-0fcbfd4ff773"
}
```

Optional fields: `generationId`, `targetDuration` (mutually exclusive with `tempo`), `tempo` (0–2), `variance` (0.0–1.0), `temperature` (0.0–1.0), `sampleRate` (8000/16000/22050/24000/32000/36000/44100/48000), `format` (mp3/opus/mulaw/wav), `promptBoost`, `superStretch`, `realtime`, `cleanAudio`, `autoGain`, `publish`, `voiceReference` (base64 for instant cloning), `accentControl` (`accentBaseLocale`, `accentLocale`, `accentRatio` 0.0–1.0), `performanceReferencePromptId`, `targetGender` (male/female — language-specific handling such as Hebrew diacritics).

#### Voice endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | /voice | List voice prompts (`?limit=N`) |
| POST | /voice | Upload voice sample (base64, max 20 MB) |
| PUT | /voice | Update voice prompt metadata |
| GET | /voice/{prompt_id} | Get voice prompt by ID |
| DELETE | /voice/{prompt_id} | Delete voice prompt |

#### Issues endpoints

Report and manage TTS quality issues (mispronunciations, artifacts, etc.).

| Method | Path | Description |
|--------|------|-------------|
| POST | /issues | Create an issue. Required: `generationId`, `generatedText`, `problemWord`, `voicePromptId`. Optional: `type` (hallucinations/glossary, default hallucinations), `additionalComments`, `problemAudioFile` (base64), `problemSeconds`, `phoneticHeard`, `phoneticExpected`, `model` (e.g. `dd-etts-4.0`; ≤64 chars of letters, digits, `.`, `_`, `:`, `/`, `-`, else 400). |
| GET | /issues | List your issues, newest first. Each entry is a summary: `id`, `state`, `rejectionReason`, `createdAt`, `updatedAt`, `generationId`, `type`, `locale`, `model`. Query: `limit` (1–100, default 50), `cursor` (from a previous `nextCursor`), `from`/`to` (YYYY-MM-DD or RFC3339, inclusive). |
| GET | /issues/{id} | Get an issue by ID. Response `state` is one of open, uploaded_for_correction, in_progress, resolved, rejected; `rejectionReason` is set only when rejected. `generatedText`, `problemWord` and `additionalComments` are accepted on write but never returned. |
| PUT | /issues/{id} | Update an issue (all fields optional) |
| PATCH | /issues/{id}/state | Move an issue to a new `state`. `rejectionReason` required when state is `rejected`. |
| DELETE | /issues/{id} | Archive an issue |

#### POST /gender-detection/classify

Classify speaker gender. Send `audio_url` or `audio_base64`. Returns `{ "predicted_gender": "female", "confidence": 0.95 }`.

#### POST /gender-detection/classify/upload

Same but accepts multipart file upload.

### Generate Audio Streamed API (WebSocket)

One complete text per request; audio streams back. Connect to `wss://wsgw.deepdub.ai/open` with `x-api-key` header.

```json
{
  "action": "text-to-speech",
  "model": "dd-etts-4.0",
  "targetText": "Hello",
  "locale": "en-US",
  "voicePromptId": "..."
}
```

`action` must be `text-to-speech`. Takes the same optional fields as `POST /tts`, plus `format` also accepts `wav` and `s16le` here (default `wav`, not `mp3`).

Response: chunked `{ "generationId": "...", "index": 0, "data": "<base64>", "isFinished": false }`, ending with `{ "generationId": "...", "index": N, "data": "", "isFinished": true }`. Audio is in `data`, not `audio`. The first message is an acknowledgement with empty `data`.

Without the SDK (EU host: `wss://wsgw.eu.deepdub.ai/open`):

```python
import asyncio, base64, json
import websockets  # websockets>=14

async def main():
    async with websockets.connect("wss://wsgw.deepdub.ai/open",
                                  additional_headers={"x-api-key": "YOUR_KEY"}) as ws:
        await ws.send(json.dumps({
            "action": "text-to-speech", "model": "dd-etts-4.0", "targetText": "Hello world",
            "locale": "en-US", "voicePromptId": "bd1b00bb-be1c-4679-8eaa-0fcbfd4ff773",
            "format": "wav", "sampleRate": 16000,
        }))
        audio = bytearray()
        while True:
            msg = json.loads(await ws.recv())
            if msg.get("error"):
                raise RuntimeError(msg)
            if msg.get("data"):
                audio += base64.b64decode(msg["data"])
            if msg.get("isFinished"):
                break
    with open("output.wav", "wb") as f:
        f.write(audio)

asyncio.run(main())
```

Errors: `{ "error": "...", "errorType": "InvalidInput" | "RateLimit" | "MaxExceeded" | "InsufficientCredits", "generationId": "..." }`. Errors raised after generation starts carry `error` and `generationId` only, with no `errorType`.

### Real-time speech-to-text

One WebSocket, one audio stream. Connect to `wss://wsgw.deepdub.ai/transcribe-websocket` with `Authorization: Bearer <key>`. Model is `chorus`, which writes numbers as words. The US host also accepts the earlier `stt-egf`, which writes digits; the EU host serves only `chorus`. Languages are Hebrew (`he`), English (`en`), French (`fr`), Spanish (`es`), Russian (`ru`), Portuguese (`pt`), Arabic (`ar`), German (`de`), Italian (`it`), Indonesian (`id`), Korean (`ko`), Japanese (`ja`), Turkish (`tr`), Malay (`ms`), Swedish (`sv`), Danish (`da`), Finnish (`fi`), Polish (`pl`), Czech (`cs`), Greek (`el`), Hungarian (`hu`), and Romanian (`ro`); `stt-egf` handles only `he` and `en` and returns no error for other languages. One code in `language_hints` locks that language; omit it to detect the language per utterance.

First frame is JSON (`model`, `audio_format`, `sample_rate`, `num_channels`, optional `language_hints`), then binary audio in ~100 ms chunks at real-time pace, then an empty text frame `""` to end. Tokens come back with `text` and `is_final`. Concatenate `text` exactly; keep finals and replace provisional tokens from the latest message. `translation` and `enable_speaker_diarization` are rejected. 503 `no_capacity` closes with code 1013. Full page: https://docs.deepdub.ai/api-reference/stt/realtime

### LLM Integration / Voice Agents API (WebSocket)

Use when text is not complete up front (e.g. token-by-token from an LLM). Connect to `wss://wss.deepdub.ai/ws`, send `stream-config` once, then `stream-text` repeatedly, then `end-stream`. See the [full reference](https://docs.deepdub.ai/api-reference/websocket/streaming).

### Error Responses

All errors return `{ "success": false, "message": "..." }`.

| Code | Meaning |
|------|---------|
| 400 | Invalid or missing parameters |
| 401 | Invalid or missing API key |
| 402 | Insufficient credits |
| 403 | Limit reached (e.g., voice prompt limit) |
| 404 | Resource not found |
| 429 | Rate limit exceeded |
| 500 | Internal server error |

Rate limits: 5 concurrent per customer, 3 concurrent per IP.

---

## Python SDK

```bash
pip install deepdub
```

WebSocket streaming (default):

```python
import asyncio

from deepdub import DeepdubClient

client = DeepdubClient(api_key="YOUR_KEY")

async def main():
    audio = bytearray()
    async with client.async_connect() as conn:  # open once, reuse for every request
        async for chunk in conn.async_tts(
            text="Hello world",
            voice_prompt_id="bd1b00bb-be1c-4679-8eaa-0fcbfd4ff773",
            model="dd-etts-4.0",
            locale="en-US",
            format="wav",
            sample_rate=16000,
        ):
            audio.extend(chunk)
    with open("output.wav", "wb") as f:
        f.write(audio)

asyncio.run(main())
```

Streaming in from an LLM: `client.async_stream_connect(...)`, then `async_stream_text()`, `async_stream_end()`, and `async_stream_recv_audio()` until it returns `None`.

One call over REST (second choice, one-off files only): `audio = client.tts(text=..., voice_prompt_id=..., model="dd-etts-4.0", locale=...)`.

Other methods: `client.classify_gender()`, `client.list_voices()`, `client.add_voice()`, `client.delete_voice()`.

Env var: `DEEPDUB_API_KEY`.

## JavaScript SDK

```bash
npm install @deepdub/node
```

```javascript
const { DeepdubClient } = require("@deepdub/node");

const deepdub = new DeepdubClient("YOUR_KEY");
await deepdub.connect(); // WebSocket by default; open once, reuse

// Streaming (default, fastest)
const chunks = [];
for await (const chunk of deepdub.asyncTts("Hello world", {
  locale: "en-US",
  voicePromptId: "bd1b00bb-be1c-4679-8eaa-0fcbfd4ff773",
  model: "dd-etts-4.0",
  format: "wav", // do not pass sampleRate with wav over WebSocket
})) {
  chunks.push(chunk);
}

// Whole clip at once, still over the WebSocket
const buffer = await deepdub.generateToBuffer("Hello world", { locale: "en-US", voicePromptId: "...", model: "dd-etts-4.0" });
await deepdub.generateToFile("./output.wav", "Hello world", { ... });
```

There is no `streamTts` method; the streaming method is `asyncTts`.

HTTP mode for REST calls: `new DeepdubClient("KEY", { protocol: "http" })`, then `.get("/voice")`, `.post("/voice", { json: {...} })`.

Env var: `DEEPDUB_API_KEY`.

## Voice Presets (sample)

| Preset | Locale | Voice Prompt ID |
|--------|--------|-----------------|
| Storyteller (M) | en-US | `bd1b00bb-be1c-4679-8eaa-0fcbfd4ff773` |
| Promo / Commercials (M) | en-US | `50a537cf-1ec8-4714-b07e-c589ab76be4b` |
| Meditation Guide (F) | en-US | `c0866c1c-0731-45b2-9c90-21be974513b4` |
| Sales Agent (F) | en-US | `02215cf5-04af-46f3-a061-48a4c81989bf` |
| News Broadcaster (M) | hi-IN | `731912b7-7e63-4de9-acf6-b16c4bdb0c9e_prompt-V2-Newscaster-Headlines` |
| Storyteller (F) | es-ES | `4202cbc4-5862-4af5-83f4-286ef487d593_reading-neutral` |

Full docs: https://docs.deepdub.ai

## Coding Conventions

- Python: prefer `dict.get()` over `if key in dict`; use `logger.exception()` not `logger.error(f"...{e}")`; write module-level pytest tests, not class-based
- Store secrets in secrets manager, not env vars or code
- Default TTS model is always `dd-etts-4.0`
