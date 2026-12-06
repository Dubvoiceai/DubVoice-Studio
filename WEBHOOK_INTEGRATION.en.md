# DubVoice Studio — MCP & REST API Integration Guide

> 🇹🇷 [Türkçe](WEBHOOK_INTEGRATION.tr.md)

DubVoice Studio runs a small server on your computer. Through it, other programs can use the app the way you do in its window:

- **AI agents** (Claude Code, Codex, Cursor, Claude Desktop) connect over **MCP**.
- **Automations and scripts** (n8n, Make, Zapier, Python, Node.js, PowerShell) connect over **REST**.

Every generation runs on the dubvoice.ai account set in **Settings** and spends its credits. Results are saved in your output folders, as if you had made them in the app.

---

## Contents

1. [Quick start](#1-quick-start)
2. [Authentication](#2-authentication)
3. [How a request runs](#3-how-a-request-runs)
4. [Endpoints](#4-endpoints)
5. [Generation endpoints](#5-generation-endpoints)
6. [Task object](#6-task-object)
7. [Errors](#7-errors)
8. [MCP for AI agents](#8-mcp-for-ai-agents)
9. [Examples](#9-examples)
10. [Security](#10-security)
11. [Troubleshooting](#11-troubleshooting)

---

## 1. Quick start

1. Open **DubVoice Studio → MCP & REST API**.
2. Press **Generate** to create a local API key, which starts with `dv_`. Then press **Copy**.
3. Press **Start Server**. The default address is `http://127.0.0.1:8770`. To start the server whenever the app opens, tick **Auto-start**.
4. Check that the server answers:

```bash
curl http://127.0.0.1:8770/api/health
```

```json
{"status": "ok", "server": "DubVoice Studio API", "version": "2.0.0", "uptime": 12,
 "dubvoice_key": true, "tasks_pending": 0, "tasks_running": 0}
```

`dubvoice_key: false` means there is no dubvoice.ai key in **Settings**. Until you add one, generation requests fail with `NO_DUBVOICE_KEY`.

> The local key (`dv_…`) only protects the local server. It is **not** your dubvoice.ai key (`sk_live_…`), which stays inside the app.

---

## 2. Authentication

Every endpoint except `/`, `/api/health` and `/api/files/{name}` needs the local key. Send it in one of these headers:

```
X-API-Key: dv_your_local_key
Authorization: Bearer dv_your_local_key
```

`GET /mcp/setup` also accepts the key as `?key=…`, so that you can paste the link into an agent.

A missing or wrong key returns `401 {"error": "Invalid or missing API key"}`.

---

## 3. How a request runs

Generation is asynchronous:

```
POST /api/{kind}/generate   →  202 {"task_id": "3f9c1a2b", "status": "pending", "poll_url": "/api/status/3f9c1a2b"}
GET  /api/status/3f9c1a2b   →  {"status": "running", "progress": 40, ...}
GET  /api/status/3f9c1a2b   →  {"status": "completed", "results": ["http://127.0.0.1:8770/api/files/....png"], ...}
GET  /api/files/....png     →  the file
```

- The body is checked **before** the task starts. An invalid request returns `400` with a named error and spends no credits.
- Poll every 3–5 seconds for images and audio, and every 10–15 seconds for video and music.
- A task ends as `completed` or `failed`. The server keeps the last 200 finished tasks until the app closes.
- The `/generate` suffix is optional: `POST /api/image` is the same as `POST /api/image/generate`.

---

## 4. Endpoints

| Method | Path | Key | Description |
|---|---|---|---|
| GET | `/` | – | Server name, version and links |
| GET | `/api/health` | – | Server status and task counts |
| GET | `/api/models` | ✓ | All models with their limits. Filter with `?type=image\|video\|tts\|music\|audio\|text` |
| GET | `/api/models/{id}` | ✓ | One model, for example `/api/models/video/veo-3.1-fast` |
| GET | `/api/account` | ✓ | Credit balance of the dubvoice.ai account |
| GET | `/api/characters` | ✓ | The character library (`@name` references) |
| POST | `/api/{kind}/generate` | ✓ | Start a task; see [section 5](#5-generation-endpoints) |
| GET | `/api/status/{task_id}` | ✓ | Task status, progress and results |
| GET | `/api/result/{task_id}` | ✓ | Same as status, but returns only `Task not yet completed` until the task is done |
| GET | `/api/tasks` | ✓ | The 50 most recent tasks |
| POST | `/api/stop/{task_id}` | ✓ | Stop one pending or running task |
| POST | `/api/stop` | ✓ | Stop all pending and running tasks. To stop one, send `{"task_id": "…"}` |
| GET | `/api/files/{name}` | – | Download a result file. The file name is in `results` |
| GET | `/api/file/{task_id}` | ✓ | First file of a task (v1 compatibility) |
| POST | `/mcp` | ✓ | MCP endpoint (Streamable HTTP, JSON-RPC 2.0) |
| GET | `/mcp/setup` | ✓ | Setup instructions for agents, in Markdown |

`/v1/models` is an alias of `/api/models`.

---

## 5. Generation endpoints

`kind` is one of: `image`, `video`, `tts`, `dialogue`, `sound-effect`, `music`, `translate`, `stock-video`, `speech-to-text`, `voice-changer`, `dubbing`.

### Files and references

Where a field takes a file (reference images, start frames, audio), you can send:

| Form | Example |
|---|---|
| Absolute path on this computer | `"C:\\Users\\me\\Pictures\\cat.png"` |
| Public URL | `"https://example.com/cat.png"` |
| Data URI | `"data:image/png;base64,iVBORw0..."` |
| Object | `{"path": "C:\\...\\anna.png", "name": "anna"}` · `{"url": "https://…"}` · `{"data": "data:…"}` |

Small images are sent inline. Large files are uploaded to dubvoice.ai storage first, which the app does for you.

**`@tag` binding.** A prompt such as `"@anna walks her dog @rex"` puts the reference named `anna` first and `rex` second. Characters from the app's library also match by name, unless `"use_characters": false`.

---

### 5.1 Image — `POST /api/image/generate`

| Field | Type | Required | Notes |
|---|---|---|---|
| `prompt` | string | ✓ | |
| `model` | string | | Default `nano-banana-2`. See the table below |
| `aspect_ratio` | string | | Must be one of the model's ratios |
| `resolution` | string | | `1K`, `2K` or `4K` (Nano Banana models only) |
| `count` | int | | 1–4 images; each one is a separate generation |
| `reference_images` | array | | Files or references (see above), up to the model's cap |
| `thinking_level` | string | | Nano Banana 2.1: `high`, `medium` or `low` |
| `quality`, `prompt_mode`, `reasoning`, `web_search` | | | GPT Image 2 only: `high\|medium\|low`, `auto\|direct`, `none…max`, `true\|false` |
| `use_characters` | bool | | Default `true` |

| `model` | Name | Credits | Aspect ratios | Max refs |
|---|---|---|---|---|
| `nano-banana-2` | Nano Banana 2.1 | 1,000 | 16:9, 9:16, 1:1, 4:3, 3:4, 3:2, 2:3, 5:4, 4:5, 21:9, 4:1, 8:1, 1:4, 1:8 | 10 |
| `nano-banana-2-lite` | Nano Banana 2 Lite | 500 | same as above | 10 |
| `nano-banana-pro` | Nano Banana Pro | 3,500 | same as above | 10 |
| `gpt-image-2` | GPT Image 2 | 15,000 | 1:1, 9:16, 16:9, 3:4, 4:3, 2:3, 3:2, 21:9, 4:5 | 15 |
| `google-pics` | Google Pics | 1,000 | 16:9, 9:16, 1:1, 4:3, 3:4, 3:2, 2:3, 5:4, 4:5, 21:9 | 14 |
| `meta-muse` | Meta Muse | 2,000 | same as Google Pics | 10 |
| `meta` | Meta AI | 1,500 | 1:1, 9:16, 16:9 | 1 |
| `grok-image` | Grok Image | 1,000 | 1:1, 9:16, 16:9, 2:3, 3:2, 4:3, 21:9, 5:2 | 5 |

Credits are per image, as shown in the app. `GET /api/models?type=image` always returns the current list.

```json
{"prompt": "@anna in a red coat, snowy street, cinematic", "model": "nano-banana-2",
 "aspect_ratio": "16:9", "resolution": "2K", "count": 2,
 "reference_images": [{"path": "C:\\refs\\anna.png", "name": "anna"}]}
```

---

### 5.2 Video — `POST /api/video/generate`

| Field | Type | Required | Notes |
|---|---|---|---|
| `prompt` | string | ✓ | |
| `model` | string | ✓ | See the table below |
| `aspect_ratio` | string | | Must be one of the model's ratios |
| `resolution` | string | | Must be one of the model's resolutions |
| `duration` | int | | Seconds; must fit the model. `seconds` and `video_length` are also accepted |
| `mode` | string | | `text_to_video`, `frame` or `reference`. Also accepted: `start_image`, `start_end_image`, `first_frame`, `i2v` (frame) and `components`, `ingredients`, `r2v` (reference) |
| `reference_images` | array | | In `frame` mode, the start frame (and end frame). In `reference` mode, the reference images |
| `reference_videos` | array | | Meta Muse only |
| `audio` | bool | | Models that can generate sound |

| `model` | Name | Ratios | Resolutions | Duration (s) | Modes · frames / refs |
|---|---|---|---|---|---|
| `veo-3.1-fast` | Veo 3.1 Fast | 16:9, 9:16 | 720p, 1080p | 8 | frame 2 · reference 3 |
| `veo-3.1-lite-standard` | Veo 3.1 Lite | 16:9, 9:16 | 720p, 1080p | 8 | frame 2 · reference 3 |
| `veo-3.1-lite` | Veo 3.1 Lite Relaxed | 16:9, 9:16 | 720p, 1080p | 8 | frame 2 · reference 3 |
| `veo-3.1` | Veo 3.1 Quality | 16:9, 9:16 | 720p, 1080p | 8 | frame 2 |
| `google-vids` | Google Vids | 16:9, 9:16 | 720p, 1080p | 3–15 | frame 1 · reference 3 |
| `omni-1.2` | Omni 1.2 | 16:9, 9:16 | 360p, 720p, 1080p, 4K | 3–15 | reference 10 |
| `omniflash` | Omni Flash | 16:9, 9:16 | 360p, 720p, 1080p, 4K | 4, 6, 8, 10 | reference 7 |
| `meta-muse` | Meta Muse | 16:9, 9:16, 1:1, 4:3, 3:4, 21:9 | – | 1–60 | frame 1 · reference 14 · videos |
| `seedance-2.0` | Seedance 2.0 | 16:9, 9:16, 1:1, 4:3, 3:4, 21:9 | 480p, 720p, 1080p, 4k | 4–15 | frame 2 · reference 9 |
| `seedance-2.0-fast` | Seedance 2.0 Fast | same | 480p, 720p, 1080p, 2k, 4k | 4–15 | frame 2 · reference 9 |
| `seedance-2.0-mini` | Seedance 2.0 Mini | same | 720p, 1080p, 2k, 4k | 4–15 | frame 2 · reference 9 |
| `seedance-2.5` | Seedance 2.5 | same | 480p, 720p, 1080p, 4k | 4–30 | frame 2 · reference 30 |
| `seedance-2.5-flash` | Seedance 2.5 Flash | same | 480p, 720p | 4–30 | frame 2 · reference 10 |
| `seedance-2.5-draft` | Seedance 2.5 Draft | same | 480p | 4–30 | frame 2 · reference 30 |
| `magi-2` | MAGI 2 | same | 1080p | 4–30 | frame 2 · reference 10 · audio |
| `grok-video` | Grok Imagine | 16:9, 9:16, 1:1, 2:3, 3:2 | 480p, 720p, 1080p | 6, 10, 15 | frame 3 · reference 14 |
| `meta` | Meta AI Video | 16:9, 9:16, 1:1 | 720p, 480p | – | frame 2 |

Video costs depend on model, resolution and duration. The app shows the estimate before you start. `GET /api/models/video/{model}` returns `credits_default` and the current limits.

```json
{"prompt": "the cat jumps onto the table, slow motion", "model": "veo-3.1-fast",
 "aspect_ratio": "16:9", "resolution": "1080p", "mode": "frame",
 "reference_images": ["C:\\frames\\start.png", "C:\\frames\\end.png"]}
```

---

### 5.3 Text to speech — `POST /api/tts/generate`

| Field | Type | Required | Notes |
|---|---|---|---|
| `text` | string | ✓ | |
| `voice_id` | string | ✓ | A voice from the provider. Browse voices on the Text to Speech page or with `GET https://www.dubvoice.ai/api/v1/voices` |
| `provider` | string | | `elevenlabs` (default), `minimax`, `edge`, `vbee` or `fishaudio`. `kokoro` returns `410 PROVIDER_RETIRED` |
| `model_id` | string | | ElevenLabs: `eleven_v4`, `eleven_multilingual_v2`, `eleven_v3`, `eleven_v4_turbo`, `eleven_turbo_v2_5`, `eleven_flash_v2_5` |
| `language` | string | | ISO code or `auto` |
| `speed` | number | | |
| `voice_settings` | object | | ElevenLabs settings such as `stability` and `similarity_boost` |
| `with_transcript` | bool | | Also save an `.srt` subtitle file (job providers) |
| `pronunciation_dictionary_id` | string | | ElevenLabs pronunciation dictionary |
| `rate`, `pitch`, `volume`, `style` | | | Edge only, for example `"+10%"`, `"-5Hz"`, `"cheerful"` |

Credits: about 1,000 per 1,000 characters (Edge: 100 per 1,000).

```json
{"provider": "edge", "voice_id": "en-US-AriaNeural", "text": "Hello from DubVoice Studio.", "rate": "+5%"}
```

---

### 5.4 Dialogue — `POST /api/dialogue/generate`

```json
{"provider": "minimax",
 "segments": [{"voice_id": "VOICE_A", "text": "Did you hear that?"},
              {"voice_id": "VOICE_B", "text": "It came from the attic."}]}
```

`provider` is `minimax` (default) or `edge`. The result is one MP3.

### 5.5 Sound effect — `POST /api/sound-effect/generate`

| Field | Notes |
|---|---|
| `text` | Required, up to 450 characters |
| `duration_seconds` | 0.5–30; leave out for automatic length |
| `quantity` | 1–4 variations |
| `prompt_influence` | 0–1 |
| `loop` | `true` for a seamless loop |
| `model` | `v3` (default) or `v2` |

### 5.6 Music — `POST /api/music/generate`

| `provider` | Fields | Credits |
|---|---|---|
| `suno` (default) | `prompt`, `customMode`, `instrumental`, `style`, `title`, `vocalGender` (`m`/`f`) | 5,000 |
| `flow` | `prompt` (required), `model` (`Lyria 3.5`, `Lyria 3 Pro`), `ghostwriter`, `producer`, `title` | 3,000 |

```json
{"provider": "suno", "prompt": "an upbeat synth-pop song about summer nights", "instrumental": false}
```

### 5.7 Translate — `POST /api/translate/generate`

```json
{"text": "Good morning!", "target_language": "Turkish", "source_language": "English"}
```

`target_language` is a language name such as `English`, `Turkish`, `Spanish` or `German`. `GET /api/models/text/translate` lists all 36. The translation is in `meta.translated_text` and in a saved `.txt` file.

### 5.8 Stock video — `POST /api/stock-video/generate`

```json
{"topic": "ocean life", "text": "Narration script of at least 10 characters...", "audio_path": "C:\\voice\\narration.mp3"}
```

Optional narration: `audio_url` or `audio_path`. Credits: about 500 per 1,000 characters.

### 5.9 Speech to text · Voice changer · Dubbing

| Endpoint | Fields |
|---|---|
| `POST /api/speech-to-text/generate` | `audio_url` (https) or `audio_path` (local file) |
| `POST /api/voice-changer/generate` | `audio_url` / `audio_path`, `target_voice_id` (ElevenLabs voice) |
| `POST /api/dubbing/generate` | `audio_url` / `audio_path`, `target_lang` (`en`, `tr`, `es`, `fr`, `de`, `it`, `pt`, `ru`, `pl`, `ja`, `ko`, `zh`, `ar`, `hi`, `nl`, `sv`, `cs`, `ro`, `uk`, `id`, `vi`), optional `source_lang`, `voice_id`, `num_speakers` |

The app uploads local files for you. Speech to text saves a `.txt` file; the other two save the new audio.

---

## 6. Task object

`GET /api/status/{task_id}`:

```json
{
  "task_id": "3f9c1a2b",
  "type": "image",
  "status": "completed",
  "progress": 100,
  "prompt": "a red fox in the snow",
  "created_at": 1796517013.899,
  "completed_at": 1796517041.217,
  "results": ["http://127.0.0.1:8770/api/files/api_img_a_red_fox_in_the_snow_1a2b3c4d.png"],
  "files": ["C:\\Users\\me\\Documents\\DubVoice\\image_output\\api_img_a_red_fox_in_the_snow_1a2b3c4d.png"],
  "remote_urls": ["https://…"],
  "meta": {"model": "nano-banana-2", "aspect_ratio": "16:9", "credits_estimate": 1000}
}
```

| Field | Notes |
|---|---|
| `status` | `pending` → `running` → `completed` or `failed` |
| `progress` | 0–100 |
| `results` | Download links served by this app |
| `files` | Where the files were saved on this computer |
| `remote_urls` | The original dubvoice.ai links, when there are any |
| `meta` | Extra data for each kind, such as model, credit estimate or translated text |
| `error`, `error_code` | Only when `failed`: for example `"error": "INSUFFICIENT_CREDITS: …"`, `"error_code": 402` |

---

## 7. Errors

### Checked before the task starts (HTTP 4xx, no credits spent)

The response body is `{"error": "CODE: message", "error_code": "CODE"}`.

| Code | HTTP | When |
|---|---|---|
| `MISSING_PROMPT` · `MISSING_TEXT` · `MISSING_MODEL` · `MISSING_VOICE` · `MISSING_FIELD` · `MISSING_SEGMENTS` | 400 | A required field is missing |
| `UNKNOWN_MODEL` · `INVALID_MODEL` · `INVALID_PROVIDER` | 400 | Unknown model or provider |
| `INVALID_ASPECT_RATIO` · `INVALID_RESOLUTION` · `INVALID_DURATION` · `INVALID_MODE` · `INVALID_COUNT` · `INVALID_LANGUAGE` · `INVALID_FIELD` · `INVALID_SEGMENT` | 400 | The value is outside what the model accepts; the message lists the allowed values |
| `MISSING_REFERENCE` · `INVALID_REFERENCE` · `REFERENCE_NOT_FOUND` · `TOO_MANY_REFERENCES` | 400 | A file is missing or unreadable, or there are more references than the model allows |
| `TEXT_TOO_LONG` | 400 | Sound effect text is over 450 characters |
| `INVALID_JSON` · `BAD_REQUEST` | 400 | The body is not a JSON object |
| — | 401 | The local key is missing or wrong |
| `FORBIDDEN_ORIGIN` | 403 | The request came from a web page on another site |
| `NOT_FOUND` | 404 | Unknown endpoint or task |
| `PROVIDER_RETIRED` | 410 | The provider was retired (Kokoro) |
| `PAYLOAD_TOO_LARGE` | 413 | The body is over 50 MB; send file paths instead of base64 |
| `NO_DUBVOICE_KEY` | 503 | No dubvoice.ai key in Settings |

### While the task runs (`status: "failed"`)

| `error` starts with | `error_code` | Meaning |
|---|---|---|
| `INVALID_REQUEST` | 400 | dubvoice.ai refused the request |
| `CONTENT_POLICY` | 400 | The prompt or image was blocked by the provider's safety filter |
| `INVALID_API_KEY` | 401 | The dubvoice.ai key in Settings is invalid |
| `INSUFFICIENT_CREDITS` | 402 | Not enough credits |
| `RETIRED` | 410 | The model or provider is no longer available |
| `RATE_LIMITED` · `QUOTA_EXCEEDED` | 429 | Too many requests, or the daily quota is used up; try again later |
| `STOPPED_BY_CLIENT` | 499 | Stopped with `/api/stop` |
| `INTERNAL_ERROR` | 500 | Unexpected error; the app's Detailed Log has the details |
| `MAINTENANCE` | 503 | dubvoice.ai is under maintenance |
| `TIMEOUT` | 504 | The provider did not finish in time |

---

## 8. MCP for AI agents

**Endpoint:** `POST http://127.0.0.1:8770/mcp`. It uses Streamable HTTP with stateless JSON-RPC 2.0 and supports protocol versions `2025-11-25`, `2025-06-18`, `2025-03-26` and `2024-11-05`.

### The easy way

On the **MCP & REST API** page, choose **Connect to → One prompt (any agent)** and press **Copy**. Then paste the text into your agent. It points the agent to `/mcp/setup?key=…`, which explains how to register the server.

### Manual setup

**Claude Code**

```bash
claude mcp add --transport http --scope user dubvoice-studio http://127.0.0.1:8770/mcp --header "Authorization: Bearer dv_your_local_key"
```

**Codex** (`~/.codex/config.toml`)

```toml
[mcp_servers.dubvoice-studio]
url = "http://127.0.0.1:8770/mcp"
http_headers = { "Authorization" = "Bearer dv_your_local_key" }
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{"mcpServers": {"dubvoice-studio": {"url": "http://127.0.0.1:8770/mcp",
  "headers": {"Authorization": "Bearer dv_your_local_key"}}}}
```

**Claude Desktop** (`claude_desktop_config.json`, needs Node.js)

```json
{"mcpServers": {"dubvoice-studio": {"command": "npx",
  "args": ["-y", "mcp-remote", "http://127.0.0.1:8770/mcp", "--header", "X-API-Key:dv_your_local_key"]}}}
```

### Tools

| Tool | Spends credits | Description |
|---|---|---|
| `list_models` | – | Models and their limits. Optional `type` |
| `get_account` | – | Credit balance |
| `list_characters` | – | The character library (`@name`) |
| `generate_image` | ✓ | Generates images, waits for them, and returns the files |
| `generate_video` | ✓ | Starts a video and returns its `task_id` at once. Check it with `get_task` |
| `text_to_speech` | ✓ | ElevenLabs, Vbee, Fish Audio, Minimax or Edge |
| `generate_music` | ✓ | Suno or Flow Music |
| `sound_effect` | ✓ | Sound effects from a description |
| `translate` | ✓ | Translates text |
| `get_task` | – | Task status. It waits up to `wait_seconds` (40 by default, at most 50) |
| `list_tasks` | – | The 50 most recent tasks |
| `stop_task` | – | Stops a pending or running task |

The generating tools take the same fields as the REST bodies in [section 5](#5-generation-endpoints). If a task is still running when the tool returns, the answer includes a `hint` telling the agent to call `get_task`.

Test the connection without an agent:

```bash
curl -s http://127.0.0.1:8770/mcp -H "Authorization: Bearer dv_your_local_key" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"list_models","arguments":{"type":"image"}}}'
```

---

## 9. Examples

### cURL

```bash
KEY=dv_your_local_key
TASK=$(curl -s -X POST http://127.0.0.1:8770/api/image/generate \
  -H "X-API-Key: $KEY" -H "Content-Type: application/json" \
  -d '{"prompt":"a red fox in the snow","model":"nano-banana-2","aspect_ratio":"16:9"}' | jq -r .task_id)
curl -s http://127.0.0.1:8770/api/status/$TASK -H "X-API-Key: $KEY"
```

### Python

```python
import time, requests

BASE = "http://127.0.0.1:8770"
H = {"X-API-Key": "dv_your_local_key"}

r = requests.post(f"{BASE}/api/video/generate", headers=H, json={
    "prompt": "a paper boat sailing down a rainy street",
    "model": "veo-3.1-fast", "aspect_ratio": "16:9", "resolution": "720p",
})
r.raise_for_status()
task_id = r.json()["task_id"]

while True:
    t = requests.get(f"{BASE}/api/status/{task_id}", headers=H).json()
    print(t["status"], t.get("progress"))
    if t["status"] in ("completed", "failed"):
        break
    time.sleep(10)

if t["status"] == "completed":
    for i, url in enumerate(t["results"]):
        with open(f"result_{i}.mp4", "wb") as f:
            f.write(requests.get(url).content)
else:
    print("failed:", t["error"])
```

### JavaScript (Node 18+)

```js
const BASE = "http://127.0.0.1:8770";
const H = { "X-API-Key": "dv_your_local_key", "Content-Type": "application/json" };

const { task_id } = await (await fetch(`${BASE}/api/tts/generate`, {
  method: "POST", headers: H,
  body: JSON.stringify({ provider: "edge", voice_id: "en-US-AriaNeural", text: "Hello!" }),
})).json();

let t;
do {
  await new Promise(r => setTimeout(r, 3000));
  t = await (await fetch(`${BASE}/api/status/${task_id}`, { headers: H })).json();
} while (t.status === "pending" || t.status === "running");
console.log(t.status, t.results ?? t.error);
```

### PowerShell

```powershell
$h = @{ "X-API-Key" = "dv_your_local_key" }
$body = @{ prompt = "a lighthouse at dawn"; model = "nano-banana-2"; aspect_ratio = "9:16" } | ConvertTo-Json
$t = Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8770/api/image/generate -Headers $h -Body $body -ContentType "application/json"
do { Start-Sleep 4; $s = Invoke-RestMethod -Uri "http://127.0.0.1:8770/api/status/$($t.task_id)" -Headers $h } while ($s.status -in "pending","running")
$s.results
```

### n8n / Make / Zapier

1. **HTTP Request**: `POST http://127.0.0.1:8770/api/image/generate`, header `X-API-Key`, JSON body.
2. **Wait** 5–15 seconds.
3. **HTTP Request**: `GET http://127.0.0.1:8770/api/status/{{task_id}}`. Loop back to step 2 while `status` is `pending` or `running`.
4. **HTTP Request**: download each link in `results`.

The server listens only on `127.0.0.1`, so the automation tool must run on the same computer. For a cloud tool, use a tunnel you trust and keep the key secret.

---

## 10. Security

- The server binds to **127.0.0.1** only. Other computers on the network cannot reach it.
- Every request that spends credits needs the local key. Use **Generate** to replace the key whenever you like.
- Requests from browser pages on other sites (an `Origin` that is not local) are refused with `403`.
- Request bodies are limited to 50 MB.
- Your dubvoice.ai key (`sk_live_…`) never leaves the app through this server.

---

## 11. Troubleshooting

| Problem | Fix |
|---|---|
| `Connection refused` | Start the server on the **MCP & REST API** page, or tick **Auto-start** |
| Port 8770 is busy | Change the port on the page, then update your agent or automation |
| `401 Invalid or missing API key` | Copy the key again from the page. A newly generated key replaces the old one |
| `503 NO_DUBVOICE_KEY` | Add your dubvoice.ai key in **Settings** |
| `INSUFFICIENT_CREDITS` | Top up at [dubvoice.ai](https://www.dubvoice.ai) |
| The agent does not see the tools | Restart the agent after adding the server, and check that the server is running |
| A task stays `running` | Video and music can take several minutes. **Detailed Log** in the app shows each step |

---

[DubVoice Studio](README.md) · [dubvoice.ai](https://www.dubvoice.ai) · [DubVoice API docs](https://www.dubvoice.ai/docs)
