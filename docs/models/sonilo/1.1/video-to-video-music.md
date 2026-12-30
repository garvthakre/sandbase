# Sonilo 1.1 Video to Video Music API: pricing, parameters and code examples

`sonilo/1.1/video-to-video-music` · video generation model · Sonilo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../../docs/platforms/sonilo.md) · [Browse by type](../../../../docs/INDEX.md#video) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sonilo%2F1.1%2Fvideo-to-video-music#inspect)

**Price:** variable (reference: $0.27) · **Modes:** async

Sonilo 1.1 Video to Video Music scores a video with a matching music track and returns the video with the new soundtrack, optionally keeping the original speech.

## Pricing

- Depends on parameters (`params.duration`, `params.start_offset`, `params.video`, `usage.duration`).

Formula: `Math.ceil(usage.duration ?? params.duration ?? ((media_duration(params.video) ?? 600.0) - (params.start_offset ?? 0.0))) * 0.009`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sonilo%2F1.1%2Fvideo-to-video-music#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sonilo%2F1.1%2Fvideo-to-video-music#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: async (default `async`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sonilo/1.1/video-to-video-music", "prompt": "Gentle morning folk with nylon-string guitar and a soft wooden flute", "prompt_influence": 0.7, "video": "https://static.sandbase.ai/examples/8db7f007-6d69-4f20-a280-9cdda4f54cd5/input/36fbf9c6-dbd0-43ac-924f-2fc92dee96fe.mp4"}'
```

**Python** ([sdk/python](../../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sonilo/1.1/video-to-video-music', {'prompt': 'Gentle morning folk with nylon-string guitar and a soft wooden flute', 'prompt_influence': 0.7, 'video': 'https://static.sandbase.ai/examples/8db7f007-6d69-4f20-a280-9cdda4f54cd5/input/36fbf9c6-dbd0-43ac-924f-2fc92dee96fe.mp4'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sonilo/1.1/video-to-video-music", {
  "prompt": "Gentle morning folk with nylon-string guitar and a soft wooden flute",
  "prompt_influence": 0.7,
  "video": "https://static.sandbase.ai/examples/8db7f007-6d69-4f20-a280-9cdda4f54cd5/input/36fbf9c6-dbd0-43ac-924f-2fc92dee96fe.mp4"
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
	result, err := c.Run(ctx, "sonilo/1.1/video-to-video-music", sandbase.Params{
		"prompt": "Gentle morning folk with nylon-string guitar and a soft wooden flute",
		"prompt_influence": 0.7,
		"video": "https://static.sandbase.ai/examples/8db7f007-6d69-4f20-a280-9cdda4f54cd5/input/36fbf9c6-dbd0-43ac-924f-2fc92dee96fe.mp4",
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
| `video` | string | yes | Source video file or URL to score.  |
| `prompt` | string |  | Optional music style. If omitted, a prompt is generated from the video.  |
| `duration` | number |  | Optional length in seconds (1–600) of the segment to score, starting at start_offset. Defaults to the rest of the video. range 1–600 |
| `start_offset` | number |  | Optional offset in seconds (0–600) to start scoring from. start_offset + duration must not exceed the video length. range 0–600 |
| `prompt_influence` | number |  | How closely the music follows the prompt (0–1). default `0.5`; range 0–1 |
| `keep_speech_vocal` | boolean |  | Keep the original speech and vocals, mixed over the new music with automatic ducking. When off, the original soundtrack is replaced. default `false` |

## Details

Sonilo 1.1 Video to Video Music writes a soundtrack that follows a video's pacing and scene changes and returns the video with the new music.
### Fields
| Field | Type | Default | Notes |
|---|---|---|---|
| `video` | video file or URL, required | — | Video to score. |
| `prompt` | string | — | Optional style; generated from the video when empty. |
| `duration` | number 1–600 | — | Length of the segment to score; defaults to the rest of the video. |
| `start_offset` | number 0–600 | — | Where scoring starts, in seconds. |
| `keep_speech_vocal` | boolean | false | Keep the original speech over the new music, with automatic ducking. Off replaces the original soundtrack. |
| `prompt_influence` | number 0–1 | 0.5 | Higher follows the prompt more. |
### Billing
$0.009 per started second of output video. The quote uses `duration`, or the video length minus `start_offset`; the final charge uses the output length.
| Video length | Price |
|---|---|
| 5 s | $0.045 |
| 30 s | $0.27 |
| 120 s | $1.08 |
Failed runs are not charged.
### Prompting
- Name genre and mood; leave `prompt` empty to let Sonilo read the video.
- Turn on `keep_speech_vocal` for talking-head or vlog footage.
### Also on SandBase
Related: [`sonilo/1.1/video-to-music`](video-to-music.md) (music track only), [`sonilo/1.1/text-to-music`](text-to-music.md), [`sonilo/1.1/video-to-sound-effects`](video-to-sound-effects.md).

---
Machine-readable: [`catalog/models/sonilo/1.1/video-to-video-music.json`](../../../../catalog/models/sonilo/1.1/video-to-video-music.json) · Store page: https://www.sandbase.ai/model/sonilo/1.1/video-to-video-music
