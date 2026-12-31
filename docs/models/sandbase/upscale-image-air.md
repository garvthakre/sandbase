# Image Upscale Air (RealPLKSR 4x) API: pricing, parameters and code examples

`sandbase/upscale-image-air` · image generation model · SandBase · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sandbase.md) · [Browse by type](../../../docs/INDEX.md#image) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sandbase%2Fupscale-image-air#inspect)

**Price:** $0.002 per run · **Modes:** async

Fast, deterministic photo restoration and super-resolution up to 4K powered by 4xNomosWebPhoto_RealPLKSR. Ideal for high-throughput, low-latency image upscaling with JPEG, PNG, or WebP output.

## Pricing

- **$0.002 per run** (USD)
- Formula: `0.002`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sandbase%2Fupscale-image-air#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sandbase%2Fupscale-image-air#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: async (default `async`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sandbase/upscale-image-air", "input_url": "https://static.sandbase.ai/examples/4b08891a-9ad8-44f6-a9c9-5a05ea3b20fd/input/dc4bd332-baa0-455f-815c-3e577919c55d.jpg", "output_format": "jpg", "output_quality": 95, "target_resolution": "4k", "upscale_mode": "target"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sandbase/upscale-image-air', {'input_url': 'https://static.sandbase.ai/examples/4b08891a-9ad8-44f6-a9c9-5a05ea3b20fd/input/dc4bd332-baa0-455f-815c-3e577919c55d.jpg', 'output_format': 'jpg', 'output_quality': 95, 'target_resolution': '4k', 'upscale_mode': 'target'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sandbase/upscale-image-air", {
  "input_url": "https://static.sandbase.ai/examples/4b08891a-9ad8-44f6-a9c9-5a05ea3b20fd/input/dc4bd332-baa0-455f-815c-3e577919c55d.jpg",
  "output_format": "jpg",
  "output_quality": 95,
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
	result, err := c.Run(ctx, "sandbase/upscale-image-air", sandbase.Params{
		"input_url": "https://static.sandbase.ai/examples/4b08891a-9ad8-44f6-a9c9-5a05ea3b20fd/input/dc4bd332-baa0-455f-815c-3e577919c55d.jpg",
		"output_format": "jpg",
		"output_quality": 95,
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
| `input_url` | string | yes | Source image file or public HTTP(S) URL (JPEG, PNG, or WebP, up to 64 MiB and 64 MP).  |
| `upscale_mode` | string |  | Sizing mode: 'factor' scales by upscale_factor; 'target' scales the shorter side to target_resolution. When omitted, defaults to 'target' if only target_resolution is provided, otherwise 'factor'. one of: `factor`, `target`; default `"factor"` |
| `output_format` | string |  | Output image encoding format. one of: `jpg`, `png`, `webp`; default `"jpg"` |
| `output_quality` | integer |  | Compression quality (1–100) for JPEG and WebP outputs. default `95`; range 1–100 |
| `upscale_factor` | number |  | Scale multiplier applied when upscale_mode is 'factor' (output capped at 4096x4096 pixels and 8192 px per side). default `2`; range 0.01–16 |
| `target_resolution` | string |  | Target shorter-side resolution tier used when upscale_mode is 'target' (2k maps to 1440p; 4k maps to 2160p). one of: `720p`, `1080p`, `1440p`, `2k`, `2160p`, `4k`; default `"1080p"` |

## Details

Submit an image file or accessible URL for fast, deterministic photo restoration and super-resolution up to 4K powered by `4xNomosWebPhoto_RealPLKSR` (CC-BY-4.0, Philip Hofmann). Runs asynchronously with sub-second steady-state GPU inference and preserves alpha transparency.

### Request

```json
{
  "model": "sandbase/upscale-image-air",
  "input_url": "https://example.org/photo.jpg",
  "upscale_mode": "target",
  "target_resolution": "4k",
  "output_format": "jpg",
  "output_quality": 95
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

### Result

Poll `GET /v1/run/{id}` until a terminal status. On success, download `outputs[0].url`, check `outputs[0].content_type`, and read `outputs[0].meta` for `width`, `height`, `inference_s`, and `total_s`.

### Limits

- One image per request; maximum input 64 MiB / 64 MP.
- Output dimensions are even-aligned and capped at 16.78 MP (`4096x4096`) and 8192 px per side.

### Billing

$0.002 per image.

| Request | Price |
|---|---|
| One image | $0.002 |

Failed runs are not charged.

### Also on SandBase

Related: [`sandbase/upscale-image-pro`](upscale-image-pro.md) (SeedVR2-3B diffusion restoration), [`bytedance/seedvr/upscale/image`](../bytedance/seedvr/upscale/image.md), [`topaz/upscale/image`](../topaz/upscale/image.md).

---
Machine-readable: [`catalog/models/sandbase/upscale-image-air.json`](../../../catalog/models/sandbase/upscale-image-air.json) · Store page: https://www.sandbase.ai/model/sandbase/upscale-image-air
