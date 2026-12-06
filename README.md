<p align="center">
  <img src="docs/logo.png" width="120" alt="DubVoice Studio logo">
</p>

<h1 align="center">DubVoice Studio</h1>

<p align="center">
  Desktop app for batch AI voice, image, video and music generation with your <a href="https://www.dubvoice.ai">DubVoice</a> API key.<br>
  Queue hundreds of jobs, run them in parallel, chain them in workflows, and drive everything from AI agents over MCP or from your own scripts over REST.
</p>

<p align="center">
  <a href="https://github.com/Dubvoiceai/DubVoice-Studio/releases/latest/download/DubVoice-Windows.zip"><img src="https://img.shields.io/badge/Download-Windows%20(x64)-6d5dfc?style=for-the-badge&logo=windows&logoColor=white" alt="Download for Windows"></a>
  <a href="#download"><img src="https://img.shields.io/badge/Download-macOS%20(ARM%20%7C%20Intel)-111827?style=for-the-badge&logo=apple&logoColor=white" alt="Download for macOS"></a>
  <a href="https://github.com/Dubvoiceai/DubVoice-Studio/releases/latest"><img src="https://img.shields.io/github/v/release/Dubvoiceai/DubVoice-Studio?style=for-the-badge&color=22d3c5&label=Latest" alt="Latest release"></a>
  <a href="WEBHOOK_INTEGRATION.en.md"><img src="https://img.shields.io/badge/API-REST%20%2B%20MCP-ff7a3d?style=for-the-badge" alt="REST and MCP API"></a>
</p>

<p align="center">
  <a href="WEBHOOK_INTEGRATION.en.md">Integration guide (EN)</a> ·
  <a href="WEBHOOK_INTEGRATION.tr.md">Entegrasyon rehberi (TR)</a> ·
  <a href="WORKFLOW_JSON_SPEC.md">Workflow JSON spec</a> ·
  <a href="https://www.dubvoice.ai/docs">DubVoice API docs</a>
</p>

## Download

| Your computer | GitHub | Google Drive | Notes |
|---|---|---|---|
| 🪟 **Windows 10/11 (64-bit)** | [Windows](https://github.com/Dubvoiceai/DubVoice-Studio/releases/latest/download/DubVoice-Windows.zip) | — | Any Windows PC |
| 🍎 **Mac with Apple chip (M1/M2/M3/M4)** | [macOS ARM](https://github.com/Dubvoiceai/DubVoice-Studio/releases/latest/download/DubVoice-macOS-ARM.zip) | [macOS ARM](https://drive.google.com/file/d/1tKGS-2R0NLhBGHrvJ9Js--dKFVxPkv3j/view?usp=sharing) | Macs from late 2020 onward |
| 🍎 **Mac with Intel chip** | [macOS Intel](https://github.com/Dubvoiceai/DubVoice-Studio/releases/latest/download/DubVoice-macOS-Intel.zip) | [macOS Intel](https://drive.google.com/file/d/1kUj7pc2la60-8e1VFkUbqNgd65CaOxug/view?usp=sharing) | Older Macs (before 2020) |

GitHub and Google Drive have the same files.

Not sure which Mac you have? Open  → **About This Mac**. "Chip: Apple M…" means ARM; "Processor: Intel…" means Intel.

![DubVoice Studio — Text to Speech](docs/screenshots/tts.png)

## What it does

| Area | Pages | Models / providers |
|---|---|---|
| **Audio** | Text to Speech, Dialogue, Speech Tools, Sound Effects, Music | ElevenLabs (v4, v3, Multilingual v2, Turbo, Flash), Minimax, Edge, Vbee, Fish Audio · Speech to text · Voice changer · Auto dubbing · Suno · Flow Music (Lyria) |
| **Image** | Nano Banana, GPT Image, Google Pics, Meta Muse, Meta AI, Grok | Nano Banana 2.1 / 2 Lite / Pro, GPT Image 2, Google Pics, Meta Muse, Meta AI, Grok Image |
| **Video** | Veo 3.1, Google Vids, Omni, Seedance · MAGI, Meta Muse, Grok, Meta AI | Veo 3.1 (Fast, Lite, Quality), Google Vids, Omni 1.2 / Flash, Seedance 2.0 / 2.5, MAGI 2, Meta Muse, Grok Imagine, Meta AI Video |
| **Tools** | Translate, Stock Video, Workflow, Characters, MCP & REST API | 36 languages · stock-footage edits from a script · node workflows · reusable `@character` references |

Every page works the same way:

- **Batch queue.** Paste or import prompts from TXT/Excel. Split them per line, per blank line or as one job. Add them to the queue, then press **START NOW**.
- **Parallel runs.** Set how many rows run at once and a random wait between rows. Pause, stop, retry failed rows or run only the selected rows.
- **Cost before you start.** The stats strip shows the estimated credits for the queue next to your balance.
- **Organised output.** Files are saved to one folder, a folder per session or a folder per model, with readable file names.
- **References.** Drag in start/end frames or reference images. You can also call a saved character with `@name` in a prompt.

| Image | Video |
|---|---|
| ![Nano Banana page](docs/screenshots/img_flow.png) | ![Seedance page](docs/screenshots/vid_seedance.png) |
| **Music** | **Workflow** |
| ![Music page](docs/screenshots/music.png) | ![Workflow editor](docs/screenshots/workflow.png) |

## MCP & REST API for agents and automations

DubVoice Studio runs a local server at `http://127.0.0.1:8770`. You can connect it to:

- **AI agents** (Claude Code, Codex, Cursor, Claude Desktop) through the **MCP** endpoint `/mcp`.
- **Automations** (n8n, Make, Zapier, scripts) through **REST** endpoints such as `POST /api/image/generate` and `GET /api/status/{task_id}`.

The app checks requests before it spends any credits. A wrong aspect ratio, duration or model is refused with a named error such as `INVALID_ASPECT_RATIO`.

![MCP & REST API page](docs/screenshots/api.png)

Read the full reference in the **[integration guide](WEBHOOK_INTEGRATION.en.md)** ([Türkçe](WEBHOOK_INTEGRATION.tr.md)).

## Install

**Windows**

1. Download the Windows zip from the [table above](#download).
2. Extract the whole folder, for example to `C:\DubVoice`. Keep `DubVoice.exe` next to its `_internal` folder.
3. Run `DubVoice.exe`. If Windows SmartScreen appears, choose **More info → Run anyway**.

**macOS** (11 Big Sur or newer)

1. Download the zip for your Mac from the [table above](#download) and open it.
2. Drag **DubVoice.app** into **Applications**.
3. First launch only: right-click **DubVoice.app → Open → Open**. The app is not signed with an Apple certificate, so macOS asks once. If macOS says the app is damaged, run `xattr -dr com.apple.quarantine /Applications/DubVoice.app` in Terminal and open it again.

**Then, on both:** open **Settings**, paste your DubVoice API key (`sk_live_…`) from [dubvoice.ai](https://www.dubvoice.ai), and choose an output folder.

You need an internet connection. Generations use the credits of your dubvoice.ai account.

## Updating

Download the new zip and extract it over the old folder, or into a new folder. Settings, API keys and the character library are kept outside the app folder (`%APPDATA%\DubVoice` on Windows, `~/DubVoice` on macOS), so they carry over.

## Privacy

- Your DubVoice API key stays on your computer, in the app's `config.json`. It is sent only to `dubvoice.ai`.
- The local server listens on `127.0.0.1` only and needs its own key. Requests from web pages on other origins are refused.

## Support

- Website and account: [dubvoice.ai](https://www.dubvoice.ai)
- API documentation: [dubvoice.ai/docs](https://www.dubvoice.ai/docs)
- Bugs and feature requests: [GitHub Issues](https://github.com/Dubvoiceai/DubVoice-Studio/issues)
