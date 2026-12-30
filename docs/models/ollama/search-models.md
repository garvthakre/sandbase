# Ollama model library Search Models API: pricing, parameters and code examples

`ollama/search-models` · data API · Ollama model library · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ollama-model-library.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ollama%2Fsearch-models#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find official and community models; take `namespace` and `model` from a card into model, model_tags and tag.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ollama%2Fsearch-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ollama%2Fsearch-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ollama/search-models", "query": "llama3.1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ollama/search-models', {'query': 'llama3.1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ollama/search-models", {
  "query": "llama3.1"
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
	result, err := c.Run(ctx, "ollama/search-models", sandbase.Params{
		"query": "llama3.1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ollama/search-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; use `next_page` from the previous result.  |
| `sort` | string |  | Order; the site default is `popular`.  |
| `query` | string |  | Free-text query (name or description words).  |
| `capability` | string |  | Restrict to models carrying this capability badge.  |

## Details

This endpoint searches the Ollama model library by free text and capability tags such as vision, tools, or embedding. It accepts an optional query string, capability filter, sorting preference, and page number, returning up to 20 model cards per page. Each result includes model identifiers, parameter sizes, pull statistics, and update timestamps.

### Use cases

- Find models matching specific text queries to retrieve their namespace and model identifier.
- Filter available models by specific features like vision or tool calling.
- Track popular models based on total pull counts and recent updates.
- Browse paginated search listings to discover available parameter sizes for a model family.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ollama/search-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "llama3.1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `capability` | string | No | Restrict to models carrying this capability badge. |
| `page` | number | No | 1-based page; use `next_page` from the previous result. |
| `query` | string | No | Free-text query (name or description words). |
| `sort` | string | No | Order; the site default is `popular`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "capability": null,
  "count": 20,
  "has_more": true,
  "models": [
    {
      "capabilities": [
        "tools"
      ],
      "description": "Llama 3.1 is a new state-of-the-art model from Meta available in 8B, 70B and 405B parameter sizes.",
      "model": "llama3.1",
      "name": "llama3.1",
      "namespace": "library",
      "pulls": 122194435,
      "pulls_text": "122.2M",
      "sizes": [
        "8b"
      ],
      "tag_count": 93,
      "updated_at": "2024-11-30",
      "updated_relative": "2y",
      "url": "https://ollama.com/library/llama3.1"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798478183043,
  "page": 1,
  "query": "llama3.1",
  "sort": "popular",
  "source_url": "https://ollama.com/search?q=llama3.1&o="
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of model items returned in the current page. |
| `has_more` | Boolean flag indicating whether additional pages of results exist. |
| `next_page` | The 1-based index number for the next page of results, or null if no further pages exist. |
| `models[].model` | The unique slug identifier of the model within its namespace. |
| `models[].namespace` | The account or group namespace the model belongs to, such as library for official models. |
| `models[].capabilities[]` | Specific feature badges supported by the model, such as tools or vision. |
| `models[].pulls` | The total number of times this model has been pulled as an integer count. |
| `models[].sizes[]` | Parameter size variants available for the model, such as 8b or 70b. |
| `models[].tag_count` | The total count of distinct tags available for this model. |
| `models[].updated_at` | The date when the model was last modified, in YYYY-MM-DD format. |

### Notes

- Results are paginated with 20 models per page; pass the returned `next_page` value into the `page` parameter to fetch subsequent results.
- The `sort` parameter defaults to popular, and `capability` accepts badge values such as embedding, vision, tools, thinking, or cloud.
- Use the returned `namespace` and `model` fields to query detailed metadata via [ollama/model](model.md) or list specific tags via [ollama/model-tags](model-tags.md).
- Data comes from Ollama model library and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ollama/search-models.json`](../../../catalog/models/ollama/search-models.json) · Store page: https://www.sandbase.ai/model/ollama/search-models
