# Image Upscale Pro (SeedVR2-3B) API: pricing, parameters and code examples

`sandbase/upscale-image-pro` · image generation model · SandBase · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sandbase.md) · [Browse by type](../../../docs/INDEX.md#image) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sandbase%2Fupscale-image-pro#inspect)

**Price:** $0.008 per run · **Modes:** async

Restore and upscale images up to 4K with SeedVR2-3B one-step diffusion super-resolution. Preserves fine texture and alpha transparency with factor or target-resolution control.

## Pricing

- **$0.008 per run** (USD)
- Formula: `0.008`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sandbase%2Fupscale-image-pro#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sandbase%2Fupscale-image-pro#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: async (default `async`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sandbase/upscale-image-pro", "input_url": "https://static.sandbase.ai/examples/921a4ac9-a7fd-4cc9-b16d-f1f47cd9a7e6/input/7c05d340-8534-4924-9ab2-13b4707fe7c1.jpg", "output_format": "jpg", "output_quality": 95, "quality": "high", "seed": 42, "target_resolution": "4k", "upscale_mode": "target"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sandbase/upscale-image-pro', {'input_url': 'https://static.sandbase.ai/examples/921a4ac9-a7fd-4cc9-b16d-f1f47cd9a7e6/input/7c05d340-8534-4924-9ab2-13b4707fe7c1.jpg', 'output_format': 'jpg', 'output_quality': 95, 'quality': 'high', 'seed': 42, 'target_resolution': '4k', 'upscale_mode': 'target'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sandbase/upscale-image-pro", {
  "input_url": "https://static.sandbase.ai/examples/921a4ac9-a7fd-4cc9-b16d-f1f47cd9a7e6/input/7c05d340-8534-4924-9ab2-13b4707fe7c1.jpg",
  "output_format": "jpg",
  "output_quality": 95,
  "quality": "high",
  "seed": 42,
  "target_resolution": "4k",
  "upscale_mode": "target"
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
	result, err := c.Run(ctx, "sandbase/upscale-image-pro", sandbase.Params{
		"input_url": "https://static.sandbase.ai/examples/921a4ac9-a7fd-4cc9-b16d-f1f47cd9a7e6/input/7c05d340-8534-4924-9ab2-13b4707fe7c1.jpg",
		"output_format": "jpg",
		"output_quality": 95,
		"quality": "high",
		"seed": 42,
		"target_resolution": "4k",
		"upscale_mode": "target",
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
| `seed` | integer |  | Optional non-negative random seed for SeedVR2 diffusion (defaults to 42 when omitted). range 0– |
| `quality` | string |  | SeedVR2 render budget: 'high' renders up to 4096x4096 px directly; 'balanced' renders up to 2560x1440 px and finishes with GPU resize. one of: `high`, `balanced`; default `"high"` |
| `input_url` | string | yes | Source image file or public HTTP(S) URL (JPEG, PNG, or WebP, up to 64 MiB and 64 MP).  |
| `upscale_mode` | string |  | Sizing mode: 'factor' scales by upscale_factor; 'target' scales the shorter side to target_resolution. When omitted, defaults to 'target' if only target_resolution is provided, otherwise 'factor'. one of: `factor`, `target`; default `"factor"` |
| `output_format` | string |  | Output image encoding format. one of: `jpg`, `png`, `webp`; default `"jpg"` |
| `output_quality` | integer |  | Compression quality (1–100) for JPEG and WebP outputs. default `95`; range 1–100 |
| `upscale_factor` | number |  | Scale multiplier applied when upscale_mode is 'factor' (output capped at 4096x4096 pixels and 8192 px per side). default `2`; range 0.01–16 |
| `target_resolution` | string |  | Target shorter-side resolution tier used when upscale_mode is 'target' (2k maps to 1440p; 4k maps to 2160p). one of: `720p`, `1080p`, `1440p`, `2k`, `2160p`, `4k`; default `"1080p"` |

## Details

Submit an image file or accessible URL to restore and upscale it up to 4K with SeedVR2-3B (`ByteDance-Seed/SeedVR2-3B`, Apache-2.0). The model runs asynchronously and preserves alpha transparency.

### Request

```json
{
  "model": "sandbase/upscale-image-pro",
  "input_url": "https://example.org/photo.jpg",
  "upscale_mode": "target",
  "target_resolution": "4k",
  "output_format": "jpg",
  "output_quality": 95,
  "quality": "high"
}
```

Use `POST /v1/run` and pass model parameters at the top level.

### Parameters

| Field | Type | Default | Notes |
|---|---|---|---|
| `input_url` | image file or URL, required | — | JPEG, PNG, or WebP, up to 64 MiB and 64 MP. |
| `upscale_mode` | `factor` / `target` | inferred | Scales by `upscale_factor` or shorter-side `target_resolution`. |
| `upscale_factor` | number `0.01`–`16` | `2` | Multiplier when `upscale_mode` is `factor`. |
| `target_resolution` | `720p` / `1080p` / `1440p` / `2k` / `2160p` / `4k` | `1080p` | Shorter-side tier when `upscale_mode` is `target`. |
| `output_format` | `jpg` / `png` / `webp` | `jpg` | Output image format. |
| `output_quality` | integer `1`–`100` | `95` | JPEG/WebP compression quality. |
| `quality` | `high` / `balanced` | `high` | `high` renders up to 4096×4096 px directly; `balanced` caps diffusion at 2560×1440 px before GPU resize. |
| `seed` | integer `>= 0` | `42` | Random seed for reproducible diffusion restoration. |

### Result

Poll `GET /v1/run/{id}` until a terminal status. On success, download `outputs[0].url`, check `outputs[0].content_type`, and read `outputs[0].meta` for `width`, `height`, `seed`, `inference_s`, and `total_s`.

### Limits

- One image per request; maximum input 64 MiB / 64 MP.
- Output dimensions are even-aligned and capped at 16.78 MP (`4096x4096`) and 8192 px per side.

### Billing

$0.008 per image.

| Request | Price |
|---|---|
| One image | $0.008 |

Failed runs are not charged.

### Also on SandBase

Related: [`sandbase/upscale-image-air`](upscale-image-air.md) (ultra-fast RealPLKSR 4x), [`bytedance/seedvr/upscale/image`](../bytedance/seedvr/upscale/image.md), [`topaz/upscale/image`](../topaz/upscale/image.md).

---
Machine-readable: [`catalog/models/sandbase/upscale-image-pro.json`](../../../catalog/models/sandbase/upscale-image-pro.json) · Store page: https://www.sandbase.ai/model/sandbase/upscale-image-pro
