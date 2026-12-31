# Mistral AI Model Catalog API: pricing, parameters and code examples

`mistral/list-models` · data API · Mistral AI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mistral-ai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mistral%2Flist-models#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering available Mistral AI models or finding a model slug to pass to get_model.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mistral%2Flist-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mistral%2Flist-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mistral/list-models"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mistral/list-models', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mistral/list-models", {});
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
	result, err := c.Run(ctx, "mistral/list-models", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mistral/list-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum models to return (default 25, max 100).  |
| `query` | string |  | Optional case-insensitive filter matched against model slug, name, or description (e.g. mistral-large, codestral, ocr).  |
| `offset` | number |  | Zero-based pagination offset (default 0).  |

## Details

This API returns a paginated list of Mistral AI models with their unique slugs, display names, descriptions, and documentation links. All request parameters are optional, accepting an optional keyword query alongside limit and offset values for pagination.

### Use cases

- Find a model slug to pass to [mistral/get-model](get-model.md) for detailed specifications.
- Search for specialized models by submitting terms like 'codestral' or 'ocr' in the query parameter.
- Fetch direct URLs to official web documentation and markdown files for each model.
- Populate a dynamic dropdown menu of available Mistral models in an application interface.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mistral/list-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum models to return (default 25, max 100). |
| `offset` | number | No | Zero-based pagination offset (default 0). |
| `query` | string | No | Optional case-insensitive filter matched against model slug, name, or description (e.g. mistral-large, codestral, ocr). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 25,
  "items": [
    {
      "description": "Our first cutting-edge language model for coding and FIM, released under the MNPL license.",
      "doc_url": "https://docs.mistral.ai/models/codestral-24-05",
      "markdown_url": "https://docs.mistral.ai/models/codestral-24-05.md",
      "name": "Codestral 24.05",
      "slug": "codestral-24-05"
    }
  ],
  "limit": 25,
  "offset": 0,
  "source_url": "https://docs.mistral.ai/llms.txt",
  "total": 91
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | The number of model records returned in the current response page. |
| `items[].slug` | The unique identifier string for the model, used in model-specific endpoints. |
| `items[].name` | The human-readable display name of the model. |
| `items[].description` | A summary of the model's architecture, target use cases, and licensing. |
| `items[].doc_url` | The absolute HTTPS URL to the model's documentation page on docs.mistral.ai. |
| `items[].markdown_url` | The absolute HTTPS URL to the raw markdown file for the model's documentation. |
| `limit` | The maximum number of models requested per page, ranging from 1 to 100 with a default of 25. |
| `offset` | The zero-based index of the first record returned relative to the complete dataset. |
| `total` | The total count of models matching the query across all pages. |

### Notes

- Pagination is configured via `offset` (default 0) and `limit` (default 25, maximum 100).
- The `query` parameter performs a case-insensitive search across the model slug, name, and description fields.
- You can pass any returned `items[].slug` to [mistral/get-model](get-model.md) to inspect details for a specific model.
- Data comes from Mistral AI and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mistral/list-models.json`](../../../catalog/models/mistral/list-models.json) · Store page: https://www.sandbase.ai/model/mistral/list-models
