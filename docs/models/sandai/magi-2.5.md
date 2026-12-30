# MAGI-2.5 API: pricing, parameters and code examples

`sandai/magi-2.5` · video generation model · Sand AI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sand-ai.md) · [Browse by type](../../../docs/INDEX.md#video) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sandai%2Fmagi-2.5#inspect)

**Price:** variable (reference: $0.4) · **Modes:** async

MAGI-2.5 by Sand AI turns text, a first and last frame, or reference images, videos and audio into a 1080p video of 4 to 30 seconds with native audio. Call it from this page, through /v1/run, or with the Volcengine Ark compatible API that Sand AI documents for MAGI-2.

## Pricing

- Depends on parameters (`params.duration`, `params.videos`).

Formula: `(params.duration ?? 5) * 0.08 + (len(params.videos ?? []) > 0 ? (media_duration(params.videos) ?? 30.0) : 0.0) * 0.048`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sandai%2Fmagi-2.5#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sandai%2Fmagi-2.5#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: async (default `async`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sandai/magi-2.5", "duration": 4, "prompt": "A red kite climbs over a windy green hill, camera tilts up to follow it. Sound: wind and fluttering fabric."}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sandai/magi-2.5', {'duration': 4, 'prompt': 'A red kite climbs over a windy green hill, camera tilts up to follow it. Sound: wind and fluttering fabric.'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sandai/magi-2.5", {
  "duration": 4,
  "prompt": "A red kite climbs over a windy green hill, camera tilts up to follow it. Sound: wind and fluttering fabric."
});
console.log(result.output ?? result.outputs ?? result);
```

**Go** · [Set up the Go module](../../../sdk/go) and save as `main.go`. Run with `go run .`.

```go
package main

import (
	"context"
	"encoding/json"
	"log"
	"os"
	"time"

	sandbase "github.com/sandbaseai/sandbase/sdk/go"
)

func main() {
	c, err := sandbase.NewClient("")
	if err != nil {
		log.Fatal(err)
	}
	ctx, cancel := context.WithTimeout(context.Background(), 15*time.Minute)
	defer cancel()
	result, err := c.Run(ctx, "sandai/magi-2.5", sandbase.Params{
		"duration": 4,
		"prompt": "A red kite climbs over a windy green hill, camera tilts up to follow it. Sound: wind and fluttering fabric.",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

With plain HTTP, async runs return `{"id", "status": "pending"}`. Poll until `completed` or `failed`:

```bash
curl https://api.sandbase.ai/v1/run/$RUN_ID -H "Authorization: Bearer $SANDBASE_API_KEY"
```

## Parameters

| name | type | required | description |
|---|---|---|---|
| `seed` | integer |  | Random seed for reproducibility (0-4294967295). Omit for a random seed. range 0–4294967295 |
| `image` | string |  | Optional first frame (upload or public HTTPS URL). Cannot be combined with reference images, videos or audio.  |
| `audios` | array |  | Up to 10 WAV/MP3 files or URLs, 2-30 s each and 30 s in total, up to 15 MB each.  |
| `images` | array |  | Up to 50 reference images (upload or public HTTPS URL), each under 30 MB. Cannot be combined with a first or last frame.  |
| `prompt` | string |  | Describe the scene, motion and sound. Up to 20,000 characters. Required when no image, video or audio is given.  |
| `videos` | array |  | Up to 10 MP4/MOV files or URLs, 2-30 s each and 30 s in total, up to 200 MB each. Input video is billed at $0.048 per second.  |
| `duration` | integer |  | Output video duration in seconds (4-30). Billed per second. default `5`; range 4–30 |
| `end_image` | string |  | Optional last frame; requires a first frame.  |
| `watermark` | boolean |  | Add a visible watermark to the video. default `false` |
| `resolution` | string |  | Output resolution. MAGI-2.5 renders 1080p only. one of: `1080p`; default `"1080p"` |
| `aspect_ratio` | string |  | Output aspect ratio. one of: `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `21:9`; default `"16:9"` |
| `enhance_prompt` | boolean |  | Turn prompt enhancement on or off. Omit to use the model default.  |
| `generate_audio` | boolean |  | Generate a native audio track with the video. Included in the price. default `true` |
| `omni_reference_task_type` | string |  | Optional. Only auto is supported. one of: `auto` |

## Details

MAGI-2.5 by [Sand AI](https://sand.ai/) generates a 1080p video of 4 to 30 seconds from text, a first and last frame, or reference images, videos and audio, with dialogue, sound effects and music generated together with the picture.

Call it on `/v1/run` with the flat fields below. The form on this page sends the same request.
### Inputs
Pick one way to guide the video:
- **Text only**: a prompt.
- **First and last frame**: `image`, optionally `end_image`, with an optional prompt.
- **References**: up to 50 `images`, 10 `videos` and 10 `audios` (videos and audio 2 to 30 seconds each and 30 seconds in total), with an optional prompt. Refer to them in the prompt as @Image1, @Video1, @Audio1.

Frames and references cannot be combined in one request.
| Field | Type | Default | Notes |
|---|---|---|---|
| `prompt` | string | — | Scene, motion and sound. Up to 20,000 characters. Required for text only. |
| `image` | image | — | First frame. |
| `end_image` | image | — | Last frame. Requires `image`. |
| `images` | image list, up to 50 | — | Reference images. |
| `videos` | video list, up to 10 | — | Reference videos, MP4 or MOV. |
| `audios` | audio list, up to 10 | — | Reference audio, WAV or MP3. |
| `duration` | integer 4–30 | 5 | Output length in seconds. Billed per second. |
| `aspect_ratio` | `21:9` / `16:9` / `4:3` / `1:1` / `3:4` / `9:16` | 16:9 | Output aspect ratio. |
| `resolution` | `1080p` | 1080p | MAGI-2.5 renders 1080p only. |
| `generate_audio` | boolean | true | Native audio track, included in the price. |
| `seed` | integer 0–4294967295 | random | Fix the seed for reproducible results. |
| `enhance_prompt` | boolean | model default | Turn prompt enhancement on or off. |
| `watermark` | boolean | false | `true` adds a visible watermark. |
| `omni_reference_task_type` | `auto` | — | Optional. |
### Quickstart: /v1/run
Set `model` to `sandai/magi-2.5`. The fields you send pick the input: `prompt` alone, `image` with an optional `end_image`, or `images`, `videos` and `audios` as references.
```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "sandai/magi-2.5",
    "prompt": "The camera moves from a clear dawn shore to sunset.",
    "image": "https://example.com/first.jpg",
    "end_image": "https://example.com/last.jpg",
    "duration": 5,
    "aspect_ratio": "16:9"
  }'
```
The response contains an `id`. Poll the run every 10 seconds until `status` is `completed`, then download `outputs[0].url`:
```bash
curl https://api.sandbase.ai/v1/run/$RUN_ID \
  -H "Authorization: Bearer $SANDBASE_API_KEY"
```
`pending` and `running` mean keep polling. Stop when `status` is `failed` and read `error`.
### Billing
$0.08 per second of output video, with native audio included in the price, plus $0.048 per second of reference video you send in `videos`. Reference images and audio are free (images for a limited time). Resolution is fixed at 1080p. Failed runs are not billed.
| Output length | Price |
|---|---|
| 4s | $0.32 |
| 5s (default) | $0.40 |
| 10s | $0.80 |
| 30s | $2.40 |
| 5s output + 10s of reference video | $0.88 |
### Other MAGI-2.5 modes
- [MAGI-2.5 Text to Video](magi-2.5/text-to-video.md)
- [MAGI-2.5 Image to Video](magi-2.5/image-to-video.md)
- [MAGI-2.5 Reference to Video](magi-2.5/reference-to-video.md)
- [MAGI-2](magi-2.md): the previous generation, also on the Ark compatible and Sand AI native APIs.

---
Machine-readable: [`catalog/models/sandai/magi-2.5.json`](../../../catalog/models/sandai/magi-2.5.json) · Store page: https://www.sandbase.ai/model/sandai/magi-2.5
