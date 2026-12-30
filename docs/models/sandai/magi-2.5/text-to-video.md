# MAGI-2.5 Text to Video API: pricing, parameters and code examples

`sandai/magi-2.5/text-to-video` · video generation model · Sand AI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../../docs/platforms/sand-ai.md) · [Browse by type](../../../../docs/INDEX.md#video) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sandai%2Fmagi-2.5%2Ftext-to-video#inspect)

**Price:** $0.32–$2.4 per run in these examples (actual price may fall outside this range) · **Modes:** async

MAGI-2.5 by Sand AI turns a text prompt into a 1080p video of 4 to 30 seconds with native audio, with strong instruction following, complex composition and long-shot stability.

## Pricing

- Depends on parameters (`params.duration`).

| parameters | USD |
|---|---|
| duration=4 | 0.32 |
| duration=5 | 0.4 |
| duration=30 | 2.4 |

Formula: `(params.duration ?? 5) * 0.08`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sandai%2Fmagi-2.5%2Ftext-to-video#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sandai%2Fmagi-2.5%2Ftext-to-video#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: async (default `async`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sandai/magi-2.5/text-to-video", "duration": 4, "prompt": "At dawn, waves break gently against the rocks as the camera slowly moves forward. Sound: surf and seagulls."}'
```

**Python** ([sdk/python](../../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sandai/magi-2.5/text-to-video', {'duration': 4, 'prompt': 'At dawn, waves break gently against the rocks as the camera slowly moves forward. Sound: surf and seagulls.'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sandai/magi-2.5/text-to-video", {
  "duration": 4,
  "prompt": "At dawn, waves break gently against the rocks as the camera slowly moves forward. Sound: surf and seagulls."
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
	result, err := c.Run(ctx, "sandai/magi-2.5/text-to-video", sandbase.Params{
		"duration": 4,
		"prompt": "At dawn, waves break gently against the rocks as the camera slowly moves forward. Sound: surf and seagulls.",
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
| `prompt` | string | yes | Describe the scene, motion and sound. Up to 20,000 characters.  |
| `duration` | integer |  | Output video duration in seconds (4-30). Billed per second. default `5`; range 4–30 |
| `resolution` | string |  | Output resolution. MAGI-2.5 renders 1080p only. one of: `1080p`; default `"1080p"` |
| `aspect_ratio` | string |  | Output aspect ratio. one of: `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `21:9`; default `"16:9"` |
| `generate_audio` | boolean |  | Generate a native audio track with the video. Included in the price. default `true` |

## Details

MAGI-2.5 text-to-video API by Sand AI: describe a scene and get a 1080p video of 4 to 30 seconds with dialogue, sound effects and music generated together with the picture. Use it through SandBase with one API key and pay per second of output.
### Quickstart
```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "sandai/magi-2.5/text-to-video",
    "prompt": "A barista slides a latte across the counter and says: \"One oat latte, extra hot.\" Slow push-in, warm morning light. Sound: espresso machine hiss and soft cafe chatter.",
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
| `prompt` | string, required | — | Describe the scene, motion and sound. Up to 20,000 characters. |
| `duration` | integer 4–30 | 5 | Output video duration in seconds (4-30). Billed per second. |
| `aspect_ratio` | `16:9` / `9:16` / `1:1` / `4:3` / `3:4` / `21:9` | 16:9 | Output aspect ratio. |
| `resolution` | `1080p` | 1080p | Output resolution. MAGI-2.5 renders 1080p only. |
| `generate_audio` | boolean | true | Generate a native audio track with the video. Included in the price. |
| `seed` | integer 0–4294967295 | random | Random seed for reproducibility (0-4294967295). Omit for a random seed. |
### Prompt tips
- Describe the subject, the action, the camera move and the sound, in that order.
- Put spoken lines in quotes, for example `she says: "Best noodles in town!"`. MAGI-2.5 lip-syncs the dialogue.
- Keep one or two actions and one camera move per shot. Too many competing actions blur the result.
- For several shots in one clip, write them in order: `Shot 1: ... Hard cut to Shot 2: ...`. You can also give the time of each cut, for example `hard cut at 2.5s`.
- End with a sound line, such as `Sound: rain on the awning and distant traffic`, so the audio matches the picture to the last frame.
### Billing
$0.08 per second of output video, with native audio included in the price. Resolution is fixed at 1080p. Failed runs are not billed.
| Output length | Price |
|---|---|
| 4s | $0.32 |
| 5s (default) | $0.40 |
| 10s | $0.80 |
| 30s | $2.40 |
### FAQ
#### How long can a MAGI-2.5 video be?
Any whole number of seconds from 4 to 30, set with `duration`. The video is rendered at 1080p and 25 fps in one of six aspect ratios: 16:9, 9:16, 1:1, 4:3, 3:4 or 21:9.
#### Does MAGI-2.5 generate sound?
Yes. Dialogue, sound effects, ambience and music are generated together with the picture. Set `generate_audio` to `false` for a silent video; the price is the same.
#### How is MAGI-2.5 billed?
$0.08 per second of output video, from your SandBase balance. A 5-second clip costs $0.40 and a 30-second clip $2.40. Failed runs, including ones rejected by content moderation, are not billed.
### Other MAGI-2.5 modes
- [MAGI-2.5 Image to Video](image-to-video.md)
- [MAGI-2.5 Reference to Video](reference-to-video.md)
- [MAGI-2.5, all inputs](../magi-2.5.md)
- [MAGI-2](../magi-2.md): the previous generation, also on the Ark compatible and Sand AI native APIs.

---
Machine-readable: [`catalog/models/sandai/magi-2.5/text-to-video.json`](../../../../catalog/models/sandai/magi-2.5/text-to-video.json) · Store page: https://www.sandbase.ai/model/sandai/magi-2.5/text-to-video
