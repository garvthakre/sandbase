# Midjourney V8.2 API: pricing, parameters and code examples

`midjourney/midjourney-v8.2` · image generation model · Midjourney · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/midjourney.md) · [Browse by type](../../../docs/INDEX.md#image) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=midjourney%2Fmidjourney-v8.2#inspect)

**Price:** $0.089–$0.133 per run in these examples (actual price may fall outside this range) · **Modes:** async

Midjourney V8.2 text-to-image and image-prompt generation with native Midjourney prompt parameters.

## Pricing

- Depends on parameters (`params.quality`).

| parameters | USD |
|---|---|
| quality="standard" | 0.089 |
| quality="hd" | 0.133 |

Formula: `(params.quality ?? "standard") == "hd" ? 0.133 : 0.089`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=midjourney%2Fmidjourney-v8.2#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=midjourney%2Fmidjourney-v8.2#sdk) first. Choose one example. Live calls may use quota or credits.

**Input combinations**

- Do not combine speed=draft with quality=hd.

Modes: async (default `async`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "midjourney/midjourney-v8.2", "prompt": "A sunlit botanical greenhouse cafe in Copenhagen, marble tables, hanging ferns, editorial interior photograph --ar 16:9 --s 250 --q 4", "quality": "hd"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('midjourney/midjourney-v8.2', {'prompt': 'A sunlit botanical greenhouse cafe in Copenhagen, marble tables, hanging ferns, editorial interior photograph --ar 16:9 --s 250 --q 4', 'quality': 'hd'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("midjourney/midjourney-v8.2", {
  "prompt": "A sunlit botanical greenhouse cafe in Copenhagen, marble tables, hanging ferns, editorial interior photograph --ar 16:9 --s 250 --q 4",
  "quality": "hd"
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
	result, err := c.Run(ctx, "midjourney/midjourney-v8.2", sandbase.Params{
		"prompt": "A sunlit botanical greenhouse cafe in Copenhagen, marble tables, hanging ferns, editorial interior photograph --ar 16:9 --s 250 --q 4",
		"quality": "hd",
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
| `speed` | string |  | draft returns 24 small 0.5K sketches for the same price; fast returns 4 images. one of: `draft`, `fast`; default `"fast"` |
| `prompt` | string | yes | Text prompt with native Midjourney parameters such as --ar 16:9 --s 500 --q 3. Put image URLs at the start for image prompts. Text beyond 1024 characters (image URLs not counted) is trimmed from the end of the…  |
| `quality` | string |  | hd renders native 2K. Not available with draft speed. one of: `standard`, `hd`; default `"standard"` |

## Details

Midjourney V8.2 text-to-image and image-prompt generation with native Midjourney prompt parameters.

### Fields

| Field | Type | Default | Notes |
|---|---|---|---|
| `prompt` | string, required | — | Up to 2,048 characters. Text prompt with native Midjourney parameters such as --ar 16:9 --s 500 --q 3. Put image URLs at the start for image prompts. |
| `speed` | `draft` / `fast` | `fast` | draft returns 24 small 0.5K sketches for the same price; fast returns 4 images. |
| `quality` | `standard` / `hd` | `standard` | hd renders native 2K. Not available with draft speed. |

### Billing

Billed per request, not per image.

| Mode | Price |
|---|---|
| Draft (24 sketches) | $0.089 |
| Fast, standard | $0.089 |
| Fast, HD | $0.133 |

Failed runs are not charged.

### Prompting

- Write native Midjourney syntax in the prompt: `--ar 16:9`, `--s 500`, `--chaos 15`, `--sref <url>`, `--seed`.
- Image prompts: put public image URLs at the start of the prompt. One image needs text after it.
- `--q 1`-`--q 4` sets the detail level at no extra cost. `--oref` and `--cref` are not supported on V8.2.
- Use Draft to explore composition, then render the chosen idea with Fast + HD.
- Speed and quality are request fields; `--v`, `--niji`, `--fast`, `--hd` in the prompt are ignored.

### Limits

- Output: 4 images per request (24 sketches in Draft). Midjourney moderates each image, so you may receive fewer; the run is still billed if at least one image passes.
- Output links are valid for 7 days. Save results you want to keep.

### Also on SandBase

- [`midjourney/midjourney-v8.2/variation`](midjourney-v8.2/variation.md): Midjourney V8.2 Variation
- [`midjourney/midjourney-v8.2/remix`](midjourney-v8.2/remix.md): Midjourney V8.2 Remix
- [`midjourney/midjourney-v8.2/edit`](midjourney-v8.2/edit.md): Midjourney V8.2 Canvas Edit
- [`midjourney/midjourney-v8.2/retexture`](midjourney-v8.2/retexture.md): Midjourney V8.2 Retexture
- [`midjourney/midjourney-v8.2/upload-paint`](midjourney-v8.2/upload-paint.md): Midjourney V8.2 Upload Paint
- [`midjourney/midjourney-v8.2/remove-bg`](midjourney-v8.2/remove-bg.md): Midjourney V8.2 Remove Background

---
Machine-readable: [`catalog/models/midjourney/midjourney-v8.2.json`](../../../catalog/models/midjourney/midjourney-v8.2.json) · Store page: https://www.sandbase.ai/model/midjourney/midjourney-v8.2
