# OpenArt AI Art & Prompt Catalog Model Search API: pricing, parameters and code examples

`openart/list-models` · data API · OpenArt AI Art & Prompt Catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openart-ai-art-prompt-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openart%2Flist-models#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Search AI models across OpenArt's catalog with query and limit filters. Get model display names, canonical URLs, unique slugs, and directory rankings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openart%2Flist-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openart%2Flist-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openart/list-models"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openart/list-models', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openart/list-models", {});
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
	result, err := c.Run(ctx, "openart/list-models", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openart/list-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of models to return (default 20).  |
| `query` | string |  | Optional case-insensitive filter matched against model name and slug (e.g. 'flux', 'kling', 'video').  |

## Details

This API lists AI image, video, and audio models cataloged in OpenArt's model directory. It accepts an optional search query to filter models by name or slug, alongside a limit parameter to control response size. Responses include model display names, canonical URLs, unique slugs, and catalog ranking positions.

### Use cases

- Populating a model selector dropdown for tools supporting multi-model AI generation.
- Looking up canonical model slugs to fetch complete specifications with [openart/get-model](get-model.md).
- Searching the catalog for specific model families such as FLUX, Kling, or Ideogram.
- Auditing newly added generative media models available in OpenArt's directory.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openart/list-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of models to return (default 20). |
| `query` | string | No | Optional case-insensitive filter matched against model name and slug (e.g. 'flux', 'kling', 'video'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "name": "Muse Image 2",
      "position": 1,
      "slug": "muse-image-2",
      "url": "https://openart.ai/ai-model/muse-image-2/"
    }
  ],
  "query": null,
  "returned": 20,
  "total_matched": 54,
  "url": "https://openart.ai/ai-model/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | Array of model entries matching the request parameters. |
| `items[].name` | Display name of the AI model. |
| `items[].position` | One-based integer ranking of the model within the catalog listing. |
| `items[].slug` | URL-safe unique identifier for the model. |
| `items[].url` | Canonical OpenArt directory URL for the model profile. |
| `query` | Search string applied to the query, or null if no filter was provided. |
| `returned` | Number of model objects returned in the current response array. |
| `total_matched` | Total count of models in the directory that match the filter criteria. |
| `url` | Source URL of the directory page corresponding to the listing. |

### Notes

- The `query` parameter performs a case-insensitive match against both the model name and slug.
- The `limit` parameter defaults to 20 models if omitted.
- Model slugs from `items[].slug` can be passed to [openart/get-model](get-model.md) to retrieve full model details.
- Data comes from OpenArt AI Art & Prompt Catalog and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openart/list-models.json`](../../../catalog/models/openart/list-models.json) · Store page: https://www.sandbase.ai/model/openart/list-models
