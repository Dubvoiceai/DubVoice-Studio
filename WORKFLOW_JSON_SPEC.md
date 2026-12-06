# Workflow JSON Specification

The **Workflow** page in DubVoice Studio saves node graphs as JSON files. This page describes that format, so you can write workflows by hand, generate them from scripts, or have an AI agent build them.

![Workflow editor](docs/screenshots/workflow.png)

## Top level

```json
{
  "nodes":  [ /* node objects, in order */ ],
  "edges":  [ /* connections */ ],
  "groups": []
}
```

| Field | Type | Notes |
|---|---|---|
| `nodes` | array | The nodes. **Their order matters**: edges point to nodes by their position in this array |
| `edges` | array | Connections from an output socket to an input socket |
| `groups` | array | Reserved; save it as `[]` |

## Node object

```json
{
  "id": 2,
  "type": "generate",
  "title": "Generate Image",
  "x": -200.0, "y": -60.0, "w": 240, "h": 220,
  "disabled": false,
  "inputs": ["Prompt", "Image", "Image"],
  "outputs": ["Image"],
  "values": {"model": "nano-banana-2", "ratio": "16:9", "resolution": "1K"}
}
```

| Field | Type | Notes |
|---|---|---|
| `id` | int | Node id. Keep it unique; edges do **not** use it |
| `type` | string | One of the node types below. Unknown types are skipped when the file loads |
| `title` | string | Display title. On load, the app uses its own title in the current language |
| `x`, `y` | number | Position on the canvas |
| `w`, `h` | number | Size; the app recalculates it on load |
| `disabled` | bool | Reserved; save it as `false` |
| `inputs`, `outputs` | string[] | Socket labels, for reading only. The node type defines the real sockets |
| `values` | object | Field values; see each node type. Missing fields use their defaults |

## Edge object

```json
{"start_node": 0, "start_socket": 0, "end_node": 1, "end_socket": 0}
```

| Field | Notes |
|---|---|
| `start_node` | **Position** (0-based) of the source node in `nodes` |
| `start_socket` | Index of the output socket on the source node |
| `end_node` | **Position** (0-based) of the target node in `nodes` |
| `end_socket` | Index of the input socket on the target node |

An edge must join sockets of the same data type: `prompt` to `prompt`, `image` to `image`, `video` to `video`. Edges that point outside the arrays are ignored on load.

## Node types

### `prompt`: text

| Sockets | |
|---|---|
| Outputs | 0: `prompt` |

| Value | Default | Notes |
|---|---|---|
| `prompt` | `""` | The prompt text |

### `reference`: image file

| Sockets | |
|---|---|
| Outputs | 0: `image` |

| Value | Default | Notes |
|---|---|---|
| `file_path` | `""` | Absolute path to an image on this computer |

### `generate`: generate image

| Sockets | |
|---|---|
| Inputs | 0: `prompt` · 1: `image` · 2: `image` (optional reference images) |
| Outputs | 0: `image` |

| Value | Default | Options |
|---|---|---|
| `model` | `nano-banana-2` | `nano-banana-2`, `nano-banana-2-lite`, `nano-banana-pro`, `gpt-image-2`, `google-pics`, `meta-muse`, `meta`, `grok-image` |
| `ratio` | `1:1` | An aspect ratio the model supports |
| `resolution` | `1K` | `1K`, `2K`, `4K` |

### `video_generate`: generate video

| Sockets | |
|---|---|
| Inputs | 0: `prompt` · 1: `image` (start frame) · 2: `image` (end frame) |
| Outputs | 0: `video` |

| Value | Default | Options |
|---|---|---|
| `model` | `veo-3.1-fast` | Any video model id from [the integration guide](WEBHOOK_INTEGRATION.en.md#52-video--post-apivideogenerate) |
| `ratio` | `16:9` | `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `21:9` |
| `resolution` | `720p` | `720p`, `1080p`, `480p`, `4K` |
| `mode` | `frame` | `frame` (start/end frame) or `reference` (images as references) |

### `frame_extract`: frame from a video

| Sockets | |
|---|---|
| Inputs | 0: `video` |
| Outputs | 0: `image` |

| Value | Default | Options |
|---|---|---|
| `when` | `last` | `last` or `first` |

Use it to chain clips: the last frame of one video becomes the start frame of the next.

## Example: prompt → image → video

```json
{
  "nodes": [
    {"id": 1, "type": "prompt", "title": "Prompt", "x": -560, "y": -60, "w": 260, "h": 200,
     "disabled": false, "inputs": [], "outputs": ["Prompt"],
     "values": {"prompt": "A cinematic shot of a futuristic city at sunset"}},
    {"id": 2, "type": "generate", "title": "Generate Image", "x": -200, "y": -60, "w": 240, "h": 220,
     "disabled": false, "inputs": ["Prompt", "Image", "Image"], "outputs": ["Image"],
     "values": {"model": "nano-banana-2", "ratio": "16:9", "resolution": "1K"}},
    {"id": 3, "type": "video_generate", "title": "Generate Video", "x": 160, "y": -60, "w": 240, "h": 260,
     "disabled": false, "inputs": ["Prompt", "Start", "End"], "outputs": ["Video"],
     "values": {"model": "veo-3.1-lite", "ratio": "16:9", "resolution": "720p", "mode": "frame"}}
  ],
  "edges": [
    {"start_node": 0, "start_socket": 0, "end_node": 1, "end_socket": 0},
    {"start_node": 0, "start_socket": 0, "end_node": 2, "end_socket": 0},
    {"start_node": 1, "start_socket": 0, "end_node": 2, "end_socket": 1}
  ],
  "groups": []
}
```

The prompt (position 0) feeds the image node (position 1) and the video node (position 2). The generated image becomes the video's start frame.

## Rules for generated files

- Keep the order of `nodes` stable: edges refer to positions, not ids.
- Leave out a socket you don't need. A missing reference image is fine; a missing prompt makes that node fail when the workflow runs.
- The app checks model limits when the workflow runs. For example, a ratio a model does not support fails that node with a clear message in the log.
- Running a workflow spends dubvoice.ai credits for each generating node.

---

[DubVoice Studio](README.md) · [Integration guide](WEBHOOK_INTEGRATION.en.md)
