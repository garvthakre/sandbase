# Sarvam AI Model Catalog API: pricing, parameters and code examples

`sarvam/list-models` · data API · Sarvam AI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sarvam-ai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sarvam%2Flist-models#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering models hosted on Sarvam AI Token Factory, comparing context windows, modalities, and INR token pricing.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sarvam%2Flist-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sarvam%2Flist-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sarvam/list-models"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sarvam/list-models', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sarvam/list-models", {});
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
	result, err := c.Run(ctx, "sarvam/list-models", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sarvam/list-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of models to return (default 50, max 100).  |
| `query` | string |  | Optional keyword filter matching model ID, name, or modalities.  |
| `input_type` | string |  | Optional input modality filter (e.g. 'text', 'image', 'video').  |

## Details

This API returns a list of Sarvam AI and Token Factory open-weight models along with their technical specifications and token cost details. It accepts optional filter parameters for search queries, input modalities, and response size limits. If no filters are provided, it returns default catalog results up to the limit.

### Use cases

- Find models that support specific input modalities like text, image, or video.
- Compare context window lengths across available models.
- Retrieve the exact model ID strings required for API inference requests.
- Look up input and output token rates for cost calculation and budgeting.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sarvam/list-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `input_type` | string | No | Optional input modality filter (e.g. 'text', 'image', 'video'). |
| `limit` | number | No | Maximum number of models to return (default 50, max 100). |
| `query` | string | No | Optional keyword filter matching model ID, name, or modalities. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "input_type": null,
  "items": [
    {
      "context": "128K",
      "docs_url": "https://docs.sarvam.ai/api/token-factory/models/sarvam-105b",
      "input_modalities": "Text",
      "introductory_pricing": true,
      "model_id": "sarvam-105b",
      "model_name": "Sarvam 105B",
      "price_inr_per_1m": "10 / 25 (introductory)",
      "provisioned_throughput": false
    }
  ],
  "query": null,
  "source_url": "https://docs.sarvam.ai/api/token-factory/models.md",
  "total_matches": 21
}
```

### Response fields

| Field | Meaning |
|---|---|
| `input_type` | The input modality filter applied to the request, or null if none was specified. |
| `query` | The search term filter applied to the request, or null if none was specified. |
| `total_matches` | The total number of models matching the given query and filter criteria. |
| `items[].model_id` | The unique identifier string used to call the model via inference endpoints. |
| `items[].model_name` | The display name of the model. |
| `items[].context` | The maximum context window size supported by the model, such as '128K' or '1M'. |
| `items[].input_modalities` | The supported input types, such as 'Text', accepted by the model. |
| `items[].price_inr_per_1m` | The cost formatted as input/output token rates in INR per 1M tokens, including any promotional notes. |
| `items[].introductory_pricing` | A boolean indicating whether the model is currently billed under introductory promotional rates. |
| `items[].docs_url` | Direct URL to the technical documentation for the specific model. |

### Notes

- The 'limit' parameter defaults to 50 models and accepts a maximum value of 100.
- The 'query' string parameter matches against model identifiers, names, and supported modalities.
- For detailed documentation pages referenced in 'docs_url', use [sarvam/get-doc](get-doc.md).
- To search across Sarvam AI developer documentation, use [sarvam/search-docs](search-docs.md).
- Data comes from Sarvam AI and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sarvam/list-models.json`](../../../catalog/models/sarvam/list-models.json) · Store page: https://www.sandbase.ai/model/sarvam/list-models
