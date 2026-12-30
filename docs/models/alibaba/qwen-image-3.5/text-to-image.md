# Qwen Image 3.5 Text to Image API: pricing, parameters and code examples

`alibaba/qwen-image-3.5/text-to-image` · image generation model · Alibaba · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../../docs/platforms/alibaba.md) · [Browse by type](../../../../docs/INDEX.md#image) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=alibaba%2Fqwen-image-3.5%2Ftext-to-image#inspect)

**Price:** $0.011307–$0.067842 per run in these examples (actual price may fall outside this range) · **Modes:** async

Qwen Image 3.5 by Alibaba generates images from Chinese or English text prompts, with preset aspect ratios and up to six images per request.

## Pricing

- Depends on parameters (`params.num_images`).

| parameters | USD |
|---|---|
| num_images=1 | 0.011307 |
| num_images=6 | 0.067842 |

Formula: `(params.num_images ?? 1) * 0.011307`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=alibaba%2Fqwen-image-3.5%2Ftext-to-image#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=alibaba%2Fqwen-image-3.5%2Ftext-to-image#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: async (default `async`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "alibaba/qwen-image-3.5/text-to-image", "aspect_ratio": "16:9", "prompt": "A vintage travel poster for a seaside town at golden hour. Bold headline at the top reads \"SUMMER IN LISBON\", with a smaller line below reading \"Trams · Tiles · Sunsets\". A yellow tram climbs a steep cobbled street toward the sea, terracotta rooftops and blue azulejo tiles on the buildings. Warm orange and teal palette, clean flat-graphic print style, crisp typography."}'
```

**Python** ([sdk/python](../../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('alibaba/qwen-image-3.5/text-to-image', {'aspect_ratio': '16:9', 'prompt': 'A vintage travel poster for a seaside town at golden hour. Bold headline at the top reads "SUMMER IN LISBON", with a smaller line below reading "Trams · Tiles · Sunsets". A yellow tram climbs a steep cobbled street toward the sea, terracotta rooftops and blue azulejo tiles on the buildings. Warm orange and teal palette, clean flat-graphic print style, crisp typography.'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("alibaba/qwen-image-3.5/text-to-image", {
  "aspect_ratio": "16:9",
  "prompt": "A vintage travel poster for a seaside town at golden hour. Bold headline at the top reads \"SUMMER IN LISBON\", with a smaller line below reading \"Trams · Tiles · Sunsets\". A yellow tram climbs a steep cobbled street toward the sea, terracotta rooftops and blue azulejo tiles on the buildings. Warm orange and teal palette, clean flat-graphic print style, crisp typography."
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
	result, err := c.Run(ctx, "alibaba/qwen-image-3.5/text-to-image", sandbase.Params{
		"aspect_ratio": "16:9",
		"prompt": "A vintage travel poster for a seaside town at golden hour. Bold headline at the top reads \"SUMMER IN LISBON\", with a smaller line below reading \"Trams · Tiles · Sunsets\". A yellow tram climbs a steep cobbled street toward the sea, terracotta rooftops and blue azulejo tiles on the buildings. Warm orange and teal palette, clean flat-graphic print style, crisp typography.",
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
| `seed` | integer |  | Random seed for reproducibility (0-2147483647).  |
| `prompt` | string | yes | Text prompt describing the desired image. Supports Chinese and English. default `"A vintage travel poster for a seaside town at golden hour. Bold headline at the top reads \"SUMMER IN LISBON\", with a smaller line below reading \"Trams · Tiles · Sunsets\". A yellow tram climbs a steep cobbled street toward the sea, terracotta rooftops and blue azulejo tiles on the buildings. Warm orange and teal palette, clean flat-graphic print style, crisp typography."` |
| `num_images` | integer |  | Number of images to generate (1-6). default `1`; range 1–6 |
| `aspect_ratio` | string |  | The aspect ratio of the generated image. one of: `21:9`, `16:9`, `3:2`, `4:3`, `5:4`, `1:1`, `4:5`, `3:4`, `2:3`, `9:16`; default `"1:1"` |

## Details

Generate images from Chinese or English prompts with Qwen Image 3.5, Alibaba's newest Qwen image model, served through Alibaba Model Studio. One request returns up to six images.

### Fields

| Field | Type | Default | Notes |
|---|---|---|---|
| `prompt` | string, required | — | Chinese or English. |
| `aspect_ratio` | `21:9` / `16:9` / `3:2` / `4:3` / `5:4` / `1:1` / `4:5` / `3:4` / `2:3` / `9:16` | `1:1` | Output shape. |
| `num_images` | integer 1–6 | `1` | Images per request. |
| `seed` | integer | random | Fix it to compare prompt changes. |

### Billing

$0.011307 per output image (Alibaba Cloud Model Studio list price, 1K tier; every preset aspect ratio is in the 1K tier).

| Images | Price |
|---|---|
| 1 | $0.011307 |
| 4 | $0.045228 |
| 6 | $0.067842 |

Failed runs are not charged.

### Prompting

- Describe the subject, layout, lighting, and style in one brief.
- Put any visible text in quotes exactly as it should appear.

### Also on SandBase

Related: [`alibaba/qwen-image-3.5/edit`](edit.md), [`alibaba/qwen-image-3/pro/text-to-image`](../qwen-image-3/pro/text-to-image.md).

---
Machine-readable: [`catalog/models/alibaba/qwen-image-3.5/text-to-image.json`](../../../../catalog/models/alibaba/qwen-image-3.5/text-to-image.json) · Store page: https://www.sandbase.ai/model/alibaba/qwen-image-3.5/text-to-image
