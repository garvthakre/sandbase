# Pixelcut Video Background Removal API: pricing, parameters and code examples

`pixelcut/video-background-removal` · video generation model · Pixelcut · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pixelcut.md) · [Browse by type](../../../docs/INDEX.md#video) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pixelcut%2Fvideo-background-removal#inspect)

**Price:** variable (reference: $0.11) · **Modes:** async

Video Background Removal by Pixelcut - AI-powered video editing and transformation. Apply style transfer, motion control, lip-sync, and visual effects to existing videos with natural language instructions.

## Pricing

- Depends on parameters (`params.video`, `usage.duration`, `usage.fps`).

Formula: `Math.ceil((usage.duration ?? media_duration(params.video) ?? 5.0) * (usage.fps ?? 30.0) / 30.0) * 0.022`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pixelcut%2Fvideo-background-removal#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pixelcut%2Fvideo-background-removal#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: async (default `async`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pixelcut/video-background-removal", "background": "transparent", "video": "https://static.sandbase.ai/examples/bb47a943-f192-440d-80df-9fa39cd46b80/input/cc84eec4-d3e3-442f-addc-92c8f5c39476.mp4"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pixelcut/video-background-removal', {'background': 'transparent', 'video': 'https://static.sandbase.ai/examples/bb47a943-f192-440d-80df-9fa39cd46b80/input/cc84eec4-d3e3-442f-addc-92c8f5c39476.mp4'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pixelcut/video-background-removal", {
  "background": "transparent",
  "video": "https://static.sandbase.ai/examples/bb47a943-f192-440d-80df-9fa39cd46b80/input/cc84eec4-d3e3-442f-addc-92c8f5c39476.mp4"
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
	result, err := c.Run(ctx, "pixelcut/video-background-removal", sandbase.Params{
		"background": "transparent",
		"video": "https://static.sandbase.ai/examples/bb47a943-f192-440d-80df-9fa39cd46b80/input/cc84eec4-d3e3-442f-addc-92c8f5c39476.mp4",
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
| `video` | string | yes | Video file or URL (MP4, MOV, WebM) whose background to remove.  |
| `background` | string |  | Output background: transparent, a named preset color, or 'custom' to use the background_color color picker. one of: `transparent`, `black`, `white`, `green`, `blue`, `magenta`, `custom`; default `"transparent"` |
| `output_format` | string |  | Output video format. Auto-detected if not set (defaults to webm_vp9 for transparent). one of: `webm_vp9`, `mp4_h264`, `mp4_h265`, `mov_proresks`, `mov_h265`, `mkv_h264`, `mkv_h265`, `mkv_vp9`, `gif` |
| `background_color` | string |  | Custom solid background color (only used when background='custom').  |

## Details

Pixelcut's video background removal cuts the subject out of a whole video. By default it returns a transparent WebM, ready to place over any other footage; it can also put the subject on a green screen, a preset color or a custom color.

### Highlights

- **Transparent video by default.** The default `background` is `transparent`, returned as WebM VP9 with an alpha channel.
- **Green screen and solid colors.** `black`, `white`, `green`, `blue` and `magenta` presets, or `custom` with your own `background_color`.
- **Format choice.** `output_format` picks WebM, MP4, MOV, MKV or GIF; when unset it is chosen automatically. Transparency needs `webm_vp9`, `mov_h265`, `mov_proresks` or `mkv_vp9`.
- **Low cost.** Billed per 30 frames, so short clips cost cents.

### Pricing

| Billing | Price |
|---|---:|
| Per 30 frames of video | $0.022 |
| Billing formula | `Math.ceil((usage.duration ?? media_duration(params.video) ?? 5.0) * (usage.fps ?? 30.0) / 30.0) * 0.022` |
| Catalog base price (5 s at 30 fps) | $0.11 |

### When to Use

| Scenario | Why it fits |
|---|---|
| **Overlay a person on other footage** | The transparent WebM drops straight onto a timeline above any background. |
| **Make a green-screen plate** | `green` gives a keyable plate for editors that expect chroma key. |
| **Brand-colored backgrounds** | `custom` with a hex color matches a brand palette. |

### Example Request

```json
{
  "video": "https://example.com/skateboarder.mp4",
  "background": "transparent"
}
```

### Technical Specs

| Specification | Details |
|---|---|
| Model ID | `pixelcut/video-background-removal` |
| Execution mode | `async` |
| `video` | `string` · required · video file or URL |
| `background` | `transparent` (default), `black`, `white`, `green`, `blue`, `magenta`, `custom` |
| `background_color` | `string` · used when `background` is `custom` |
| `output_format` | `webm_vp9`, `mp4_h264`, `mp4_h265`, `mov_proresks`, `mov_h265`, `mkv_h264`, `mkv_h265`, `mkv_vp9`, `gif` · automatic when unset |

---
Machine-readable: [`catalog/models/pixelcut/video-background-removal.json`](../../../catalog/models/pixelcut/video-background-removal.json) · Store page: https://www.sandbase.ai/model/pixelcut/video-background-removal
