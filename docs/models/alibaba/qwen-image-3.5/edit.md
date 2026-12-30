# Qwen Image 3.5 Edit API: pricing, parameters and code examples

`alibaba/qwen-image-3.5/edit` · image generation model · Alibaba · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../../docs/platforms/alibaba.md) · [Browse by type](../../../../docs/INDEX.md#image) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=alibaba%2Fqwen-image-3.5%2Fedit#inspect)

**Price:** $0.018374–$0.074909 per run in these examples (actual price may fall outside this range) · **Modes:** async

Qwen Image 3.5 by Alibaba edits images from a text instruction, using one to ten reference images.

## Pricing

- Depends on parameters (`params.images`, `params.num_images`).

| parameters | USD |
|---|---|
| num_images=1 | 0.018374 |
| num_images=6 | 0.074909 |

Formula: `(params.num_images ?? 1) * 0.011307 + len(params.images ?? []) * 0.007067`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=alibaba%2Fqwen-image-3.5%2Fedit#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=alibaba%2Fqwen-image-3.5%2Fedit#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: async (default `async`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "alibaba/qwen-image-3.5/edit", "aspect_ratio": "4:3", "images": ["https://static.sandbase.ai/examples/d5519888-4095-4d8b-bf2d-1d84a5236808/input/7b4d72f5-c658-4b1e-918d-7e7ad34f5428.jpg"], "prompt": "Change the sign text from \"FRESH BREAD\" to \"FRESH FLOWERS\" in the same cream serif lettering, and replace the baguettes in the window with buckets of tulips and peonies. Keep the building, light and camera angle unchanged."}'
```

**Python** ([sdk/python](../../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('alibaba/qwen-image-3.5/edit', {'aspect_ratio': '4:3', 'images': ['https://static.sandbase.ai/examples/d5519888-4095-4d8b-bf2d-1d84a5236808/input/7b4d72f5-c658-4b1e-918d-7e7ad34f5428.jpg'], 'prompt': 'Change the sign text from "FRESH BREAD" to "FRESH FLOWERS" in the same cream serif lettering, and replace the baguettes in the window with buckets of tulips and peonies. Keep the building, light and camera angle unchanged.'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("alibaba/qwen-image-3.5/edit", {
  "aspect_ratio": "4:3",
  "images": [
    "https://static.sandbase.ai/examples/d5519888-4095-4d8b-bf2d-1d84a5236808/input/7b4d72f5-c658-4b1e-918d-7e7ad34f5428.jpg"
  ],
  "prompt": "Change the sign text from \"FRESH BREAD\" to \"FRESH FLOWERS\" in the same cream serif lettering, and replace the baguettes in the window with buckets of tulips and peonies. Keep the building, light and camera angle unchanged."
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
	result, err := c.Run(ctx, "alibaba/qwen-image-3.5/edit", sandbase.Params{
		"aspect_ratio": "4:3",
		"images": []any{"https://static.sandbase.ai/examples/d5519888-4095-4d8b-bf2d-1d84a5236808/input/7b4d72f5-c658-4b1e-918d-7e7ad34f5428.jpg"},
		"prompt": "Change the sign text from \"FRESH BREAD\" to \"FRESH FLOWERS\" in the same cream serif lettering, and replace the baguettes in the window with buckets of tulips and peonies. Keep the building, light and camera angle unchanged.",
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
| `images` | array | yes | Images to edit, as files or URLs. Supports 1 to 10 images. To control which image is edited, pass a single image.  |
| `prompt` | string | yes | The editing instruction. Refer to reference images by their order (image 1, image 2, ...). default `"Change the sign text from \"FRESH BREAD\" to \"FRESH FLOWERS\" in the same cream serif lettering, and replace the baguettes in the window with buckets of tulips and peonies. Keep the building, light and camera angle unchanged."` |
| `num_images` | integer |  | Number of images to generate (1-6). default `1`; range 1–6 |
| `aspect_ratio` | string |  | The aspect ratio of the generated image. one of: `21:9`, `16:9`, `3:2`, `4:3`, `5:4`, `1:1`, `4:5`, `3:4`, `2:3`, `9:16`; default `"4:3"` |

## Details

Edit images with a text instruction using Qwen Image 3.5, Alibaba's newest Qwen image model. Pass one to ten reference images and refer to them by order in the prompt.

### Fields

| Field | Type | Default | Notes |
|---|---|---|---|
| `prompt` | string, required | — | The edit instruction. Refer to images as image 1, image 2, and so on. |
| `images` | image URL[] (≤10), required | — | With several images the model picks the base image itself; pass one image to fix the edit target. |
| `aspect_ratio` | `21:9` / `16:9` / `3:2` / `4:3` / `5:4` / `1:1` / `4:5` / `3:4` / `2:3` / `9:16` | `4:3` | Output shape. |
| `num_images` | integer 1–6 | `1` | Images per request. |
| `seed` | integer | random | Fix it to compare prompt changes. |

### Billing

$0.011307 per output image plus $0.007067 per input image (Alibaba Cloud Model Studio list price, 1K tier).

| Input images | 1 output image |
|---|---|
| 1 | $0.018374 |
| 2 | $0.025441 |
| 3 | $0.032508 |
| 10 | $0.081977 |

Failed runs are not charged.

### Prompting

- Say which image is the edit target and what each other image contributes, for example "keep the layout of image 1 and use the palette of image 2".
- List what must stay unchanged: layout, faces, printed text.
- Quote replacement text exactly.

### Limits

- Up to 10 input images, each at most 10 MiB.

### Also on SandBase

Related: [`alibaba/qwen-image-3.5/text-to-image`](text-to-image.md), [`alibaba/qwen-image-3/pro/edit`](../qwen-image-3/pro/edit.md).

---
Machine-readable: [`catalog/models/alibaba/qwen-image-3.5/edit.json`](../../../../catalog/models/alibaba/qwen-image-3.5/edit.json) · Store page: https://www.sandbase.ai/model/alibaba/qwen-image-3.5/edit
