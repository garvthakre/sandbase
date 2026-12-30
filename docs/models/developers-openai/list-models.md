# OpenAI developer docs List Models API: pricing, parameters and code examples

`developers-openai/list-models` · data API · OpenAI developer docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openai-developer-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=developers-openai%2Flist-models#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see which OpenAI models exist, find a model ID, or pick a recommended model before calling get_model.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=developers-openai%2Flist-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=developers-openai%2Flist-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "developers-openai/list-models"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('developers-openai/list-models', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("developers-openai/list-models", {});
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
	result, err := c.Run(ctx, "developers-openai/list-models", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/developers-openai/list-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Case-insensitive substring of id, name or description, e.g. gpt-6 or embedding.  |
| `limit` | number |  | Maximum models returned (default 200).  |
| `featured_only` | boolean |  | Only the featured models.  |

## Details

This API returns the OpenAI model catalog, including model IDs, display names, short descriptions, documentation links, and featured status indicators. It requires no parameters by default, but accepts optional filters for text search, featured-only filtering, and a custom return limit.

### Use cases

- Discovering valid OpenAI model IDs to configure automated completions and chat pipelines.
- Filtering for specific model families like reasoning or embedding models using keyword search.
- Retrieving the recommended starting models designated by OpenAI documentation.
- Obtaining documentation and markdown URLs for individual models prior to fetching deeper details.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/developers-openai/list-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `featured_only` | boolean | No | Only the featured models. |
| `limit` | number | No | Maximum models returned (default 200). |
| `q` | string | No | Case-insensitive substring of id, name or description, e.g. gpt-6 or embedding. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 43,
  "featured": [
    "gpt-6.3-astra"
  ],
  "matched": 43,
  "models": [
    {
      "description": "Latest Instant model used in ChatGPT",
      "featured": false,
      "id": "chat-latest",
      "markdown_url": "https://developers.openai.com/api/docs/models/chat-latest.md",
      "name": "Chat Latest",
      "url": "https://developers.openai.com/api/docs/models/chat-latest"
    }
  ],
  "observed_at_ms": 1798475010840,
  "source_url": "https://developers.openai.com/api/docs/models",
  "total": 43
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of models available in the catalog. |
| `matched` | Count of models matching the query filters before applying the limit. |
| `count` | Number of model records returned in the current response. |
| `featured[]` | Array of model IDs highlighted by OpenAI as recommended starting models. |
| `models[].id` | Unique model identifier string used when calling OpenAI endpoints. |
| `models[].name` | Human-readable display name of the model. |
| `models[].description` | One-line catalog summary describing the model's capabilities or purpose. |
| `models[].featured` | Boolean flag indicating if this model is listed as a featured model. |
| `models[].url` | Direct URL to the model's official documentation page. |
| `observed_at_ms` | Timestamp in milliseconds since the Unix epoch recording when the catalog data was captured. |

### Notes

- The q parameter evaluates a case-insensitive substring against model IDs, display names, and descriptions.
- The limit parameter controls the maximum number of returned models, defaulting to 200.
- After finding a model ID, inspect its specific documentation using [developers-openai/get-model](get-model.md) or review cost details via [developers-openai/model-pricing](model-pricing.md).
- Data comes from OpenAI developer docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/developers-openai/list-models.json`](../../../catalog/models/developers-openai/list-models.json) · Store page: https://www.sandbase.ai/model/developers-openai/list-models
