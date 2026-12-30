# Subtitles API: pricing, parameters and code examples

`veed/subtitles` · video generation model · VEED · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/veed.md) · [Browse by type](../../../docs/INDEX.md#video) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=veed%2Fsubtitles#inspect)

**Price:** variable (reference: $0.1) · **Modes:** async

Subtitles is VEED's video-to-video AI model. Transform, enhance, and edit video content using text prompts - from style changes to object manipulation and scene modification.

## Pricing

- Depends on parameters (`params.preset`, `params.video`, `usage.duration`, `usage.height`, `usage.width`).

Formula: `Math.max(1.0, Math.ceil((usage.duration ?? media_duration(params.video) ?? 60.0) / 60.0)) * 0.10 * ((params.preset ?? "simple") in ["glass","whisper","glide2","fusion","glide","terminal","handwritten","backdrop","backdrop2"] ? 2.0 : 1.0) * (Math.max(usage.width ?? 0.0, usage.height ?? 0.0) > 1920.0 ? 2.0 : 1.0)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=veed%2Fsubtitles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=veed%2Fsubtitles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: async (default `async`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "veed/subtitles", "language": "en-GB", "preset": "glide", "video": "https://static.sandbase.ai/examples/dffa67d8-0c75-402a-a93e-cb45e529f8ed/input/cd62aab6-db9b-4535-ac71-76d510c95feb.mp4"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('veed/subtitles', {'language': 'en-GB', 'preset': 'glide', 'video': 'https://static.sandbase.ai/examples/dffa67d8-0c75-402a-a93e-cb45e529f8ed/input/cd62aab6-db9b-4535-ac71-76d510c95feb.mp4'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("veed/subtitles", {
  "language": "en-GB",
  "preset": "glide",
  "video": "https://static.sandbase.ai/examples/dffa67d8-0c75-402a-a93e-cb45e529f8ed/input/cd62aab6-db9b-4535-ac71-76d510c95feb.mp4"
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
	result, err := c.Run(ctx, "veed/subtitles", sandbase.Params{
		"language": "en-GB",
		"preset": "glide",
		"video": "https://static.sandbase.ai/examples/dffa67d8-0c75-402a-a93e-cb45e529f8ed/input/cd62aab6-db9b-4535-ac71-76d510c95feb.mp4",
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
| `video` | string | yes | Video file or URL (MP4, MOV, WebM) to add animated captions to.  |
| `preset` | string | yes | Caption style. Basic styles (simple … vegas) cost 1x; dynamic styles (glass, whisper, glide2, fusion, glide, terminal, handwritten, backdrop, backdrop2) cost 2x. one of: `simple`, `plain`, `beans`, `corpo`, `boo`, `shadeplay`, `casper`, `capri`, `lowkey`, `vinta`, `diego`, `ali` …; default `"simple"` |
| `language` | string |  | Improves transcription accuracy, and should match the source audio (not output subtitles). one of: `af-ZA`, `am-ET`, `ar-AE`, `ar-BH`, `ar-DZ`, `ar-EG`, `ar-IL`, `ar-IQ`, `ar-JO`, `ar-KW`, `ar-LB`, `ar-MA` … |
| `srt_content` | string |  | Paste raw SRT subtitle text. Alternative to srt_file_url. When provided, transcription is skipped.  |
| `srt_file_url` | string |  | Upload or paste a URL to your .srt subtitles file. When provided, transcription is skipped.  |

## Details

VEED Subtitles transcribes the speech in a video and burns styled, animated captions into it. Pick one of 30 caption styles; the spoken language is detected, or you can set it for better accuracy. If you already have subtitles, pass them as SRT and transcription is skipped.

### Highlights

- **Captions from the speech.** Speech is transcribed and timed to the words, then rendered into the video.
- **30 caption styles.** 21 basic styles (`simple`, `plain`, `beans`, `corpo`, …) and 9 dynamic styles (`glass`, `whisper`, `glide`, `glide2`, `fusion`, `terminal`, `handwritten`, `backdrop`, `backdrop2`) with richer, context-aware animation.
- **Over 100 spoken languages.** `language` should match the audio, for example `en-GB`, `it-IT` or `fr-FR`.
- **Bring your own subtitles.** `srt_content` or `srt_file_url` renders existing subtitles instead of transcribing.

### Pricing

| Billing | Price |
|---|---:|
| Per started minute of video, basic style | $0.10 |
| Dynamic style | 2x |
| Output above 1080p | 2x |
| Billing formula | `Math.max(1.0, Math.ceil(duration / 60.0)) * 0.10 * (dynamic style ? 2.0 : 1.0) * (above 1080p ? 2.0 : 1.0)`, where duration is `usage.duration ?? media_duration(params.video) ?? 60.0` |
| Catalog base price (1 minute, basic style) | $0.10 |

### When to Use

| Scenario | Why it fits |
|---|---|
| **Sound-off social video** | Burned-in captions keep a talking-head clip readable without audio. |
| **Consistent captions across a series** | One preset gives every episode the same look. |
| **Styling subtitles you already have** | Pass an SRT to get animated captions without a new transcript. |

### Example Request

```json
{
  "video": "https://example.com/harbour-interview.mp4",
  "preset": "glide",
  "language": "en-GB"
}
```

### Technical Specs

| Specification | Details |
|---|---|
| Model ID | `veed/subtitles` |
| Execution mode | `async` |
| `video` | `string` · required · video file or URL |
| `preset` | `string` · required · default `simple` · 21 basic and 9 dynamic styles |
| `language` | `string` · optional · spoken language code (over 100) |
| `srt_content` | `string` · optional · raw SRT text, skips transcription |
| `srt_file_url` | `string` · optional · URL of an `.srt` file, skips transcription |

---
Machine-readable: [`catalog/models/veed/subtitles.json`](../../../catalog/models/veed/subtitles.json) · Store page: https://www.sandbase.ai/model/veed/subtitles
