# MAGI-2.5 Reference to Video API: pricing, parameters and code examples

`sandai/magi-2.5/reference-to-video` · video generation model · Sand AI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../../docs/platforms/sand-ai.md) · [Browse by type](../../../../docs/INDEX.md#video) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sandai%2Fmagi-2.5%2Freference-to-video#inspect)

**Price:** variable (reference: $0.4) · **Modes:** async

MAGI-2.5 by Sand AI creates a 1080p video of 4 to 30 seconds with native audio, guided by up to 10 reference images, 5 video clips and 5 audio clips.

## Pricing

- Depends on parameters (`params.duration`, `params.videos`).

Formula: `(params.duration ?? 5) * 0.08 + (len(params.videos ?? []) > 0 ? (media_duration(params.videos) ?? 30.0) : 0.0) * 0.048`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sandai%2Fmagi-2.5%2Freference-to-video#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sandai%2Fmagi-2.5%2Freference-to-video#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: async (default `async`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sandai/magi-2.5/reference-to-video", "duration": 4, "images": ["https://static.sandbase.ai/examples/94ba4c38-bc28-44a1-bbd9-5db094b2f2ba/input/7776cdf0-68b2-462e-83f6-6310d30cfc91.png"], "prompt": "A hand reaches in and lifts the lemonade bottle from @Image1, ice clinking. Sound: glass clink and fizz."}'
```

**Python** ([sdk/python](../../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sandai/magi-2.5/reference-to-video', {'duration': 4, 'images': ['https://static.sandbase.ai/examples/94ba4c38-bc28-44a1-bbd9-5db094b2f2ba/input/7776cdf0-68b2-462e-83f6-6310d30cfc91.png'], 'prompt': 'A hand reaches in and lifts the lemonade bottle from @Image1, ice clinking. Sound: glass clink and fizz.'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sandai/magi-2.5/reference-to-video", {
  "duration": 4,
  "images": [
    "https://static.sandbase.ai/examples/94ba4c38-bc28-44a1-bbd9-5db094b2f2ba/input/7776cdf0-68b2-462e-83f6-6310d30cfc91.png"
  ],
  "prompt": "A hand reaches in and lifts the lemonade bottle from @Image1, ice clinking. Sound: glass clink and fizz."
});
console.log(result.output ?? result.outputs ?? result);
```

**Go** · [Set up the Go module](../../../../sdk/go) and save as `main.go`. Run with `go run .`.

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
	result, err := c.Run(ctx, "sandai/magi-2.5/reference-to-video", sandbase.Params{
		"duration": 4,
		"images": []any{"https://static.sandbase.ai/examples/94ba4c38-bc28-44a1-bbd9-5db094b2f2ba/input/7776cdf0-68b2-462e-83f6-6310d30cfc91.png"},
		"prompt": "A hand reaches in and lifts the lemonade bottle from @Image1, ice clinking. Sound: glass clink and fizz.",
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
| `audios` | array |  | Up to 10 WAV/MP3 files or URLs, 2-30 s each and 30 s in total, up to 15 MB each.  |
| `images` | array |  | Up to 50 images (upload or public HTTPS URL), each under 30 MB.  |
| `prompt` | string | yes | Describe how to use the references, the scene, motion and sound.  |
| `videos` | array |  | Up to 10 MP4/MOV files or URLs, 2-30 s each and 30 s in total, up to 200 MB each. Input video is billed at $0.048 per second.  |
| `duration` | integer |  | Output video duration in seconds (4-30). Billed per second. default `5`; range 4–30 |
| `resolution` | string |  | Output resolution. MAGI-2.5 renders 1080p only. one of: `1080p`; default `"1080p"` |
| `aspect_ratio` | string |  | Output aspect ratio. one of: `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `21:9`; default `"16:9"` |
| `generate_audio` | boolean |  | Generate a native audio track with the video. Included in the price. default `true` |

## Details

MAGI-2.5 reference-to-video API by Sand AI: guide a 1080p video of 4 to 30 seconds with up to 50 reference images, 10 videos and 10 audio clips, to keep a character, a location, a camera move or a voice consistent. Sound is generated with the picture. Use it through SandBase with one API key and pay per second of output.
### Quickstart
```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "sandai/magi-2.5/reference-to-video",
    "prompt": "Use the woman in image 1 as the lead and keep her face, hair and outfit the same. She walks into a sunlit flower market, picks up white tulips, turns to the camera and says: \"These are for you.\" Slow tracking shot. Sound: soft market chatter and her voice from audio 1.",
    "images": [
      "https://example.com/character.jpg"
    ],
    "audios": [
      "https://example.com/voice.wav"
    ],
    "duration": 5,
    "aspect_ratio": "16:9"
  }'
```
The response contains an `id`. Poll the run every 10 seconds until `status` is `completed`, then download `outputs[0].url`:
```bash
curl https://api.sandbase.ai/v1/run/$RUN_ID \
  -H "Authorization: Bearer $SANDBASE_API_KEY"
```
Stop polling when `status` is `failed` and read the error message. You can also run the same request in the Playground on this page without writing code.
### Fields
| Field | Type | Default | Notes |
|---|---|---|---|
| `prompt` | string, required | — | Describe how to use the references, the scene, motion and sound. |
| `images` | string[] (≤50) | — | Up to 50 images (upload or public HTTPS URL), each under 30 MB. |
| `videos` | string[] (≤10) | — | Up to 10 MP4/MOV files or URLs, 2-30 s each and 30 s in total, up to 200 MB each. |
| `audios` | string[] (≤10) | — | Up to 10 WAV/MP3 files or URLs, 2-30 s each and 30 s in total, up to 15 MB each. |
| `duration` | integer 4–30 | 5 | Output video duration in seconds (4-30). Billed per second. |
| `aspect_ratio` | `16:9` / `9:16` / `1:1` / `4:3` / `3:4` / `21:9` | 16:9 | Output aspect ratio. |
| `resolution` | `1080p` | 1080p | Output resolution. MAGI-2.5 renders 1080p only. |
| `generate_audio` | boolean | true | Generate a native audio track with the video. Included in the price. |
| `seed` | integer 0–4294967295 | random | Random seed for reproducibility (0-4294967295). Omit for a random seed. |
### Prompt tips
- Refer to each reference by type and order: image 1, image 2, video 1, audio 1.
- Say what each reference controls, for example `keep the face and outfit from image 1`, `use the location in image 2`, `follow the camera move in video 1` or `use the voice in audio 1`.
- Use clear, well-lit reference images of the character and the location, and describe them in the prompt as well.
- Keep one or two actions and one camera move per clip, and put spoken lines in quotes.
- References cannot be combined with a first or last frame. To start from a specific image, use [MAGI-2.5 Image to Video](image-to-video.md).
### Billing
$0.08 per second of output video, with native audio included in the price, plus $0.048 per second of reference video you send in `videos`. Reference images and audio are free (images for a limited time). Resolution is fixed at 1080p. Failed runs are not billed.
| Output length | Price |
|---|---|
| 4s | $0.32 |
| 5s (default) | $0.40 |
| 10s | $0.80 |
| 30s | $2.40 |
| 5s output + 10s of reference video | $0.88 |
### FAQ
#### How many reference files can I use?
Up to 50 images, 10 videos and 10 audio clips in one request. Each video or audio clip must be 2 to 30 seconds long, and all clips of one type together at most 30 seconds. Reference videos are billed at $0.048 per second of their total length; reference images and audio are free.
#### Which file formats are supported?
Images: JPEG, PNG, WebP and other common formats under 30 MB. Videos: MP4 or MOV up to 200 MB. Audio: WAV or MP3 up to 15 MB. Upload them in the Playground or pass public HTTPS URLs.
#### How long can a MAGI-2.5 video be?
Any whole number of seconds from 4 to 30, set with `duration`. The video is rendered at 1080p and 25 fps in one of six aspect ratios: 16:9, 9:16, 1:1, 4:3, 3:4 or 21:9.
#### Does MAGI-2.5 generate sound?
Yes. Dialogue, sound effects, ambience and music are generated together with the picture. Set `generate_audio` to `false` for a silent video; the price is the same.
#### How is MAGI-2.5 billed?
$0.08 per second of output video, from your SandBase balance. A 5-second clip costs $0.40 and a 30-second clip $2.40, plus $0.048 per second of reference video. Failed runs, including ones rejected by content moderation, are not billed.
### Other MAGI-2.5 modes
- [MAGI-2.5 Text to Video](text-to-video.md)
- [MAGI-2.5 Image to Video](image-to-video.md)
- [MAGI-2.5, all inputs](../magi-2.5.md)
- [MAGI-2](../magi-2.md): the previous generation, also on the Ark compatible and Sand AI native APIs.

---
Machine-readable: [`catalog/models/sandai/magi-2.5/reference-to-video.json`](../../../../catalog/models/sandai/magi-2.5/reference-to-video.json) · Store page: https://www.sandbase.ai/model/sandai/magi-2.5/reference-to-video
