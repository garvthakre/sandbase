# Auto-Data.net Automotive Specifications Get Brand Models API: pricing, parameters and code examples

`auto-data/get-brand-models` · data API · Auto-Data.net Automotive Specifications · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/auto-data-net-automotive-specifications.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=auto-data%2Fget-brand-models#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Get all vehicle models for an automotive manufacturer using a brand slug or URL. Filter results by text query and limit the returned model catalog.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=auto-data%2Fget-brand-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=auto-data%2Fget-brand-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "auto-data/get-brand-models", "brand_slug": "abarth-brand-200"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('auto-data/get-brand-models', {'brand_slug': 'abarth-brand-200'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("auto-data/get-brand-models", {
  "brand_slug": "abarth-brand-200"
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
	result, err := c.Run(ctx, "auto-data/get-brand-models", sandbase.Params{
		"brand_slug": "abarth-brand-200",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/auto-data/get-brand-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full Auto-Data.net brand URL (e.g. https://www.auto-data.net/en/porsche-brand-64).  |
| `limit` | number |  | Maximum models to return (default 50).  |
| `query` | string |  | Optional case-insensitive filter on model name or slug.  |
| `brand_slug` | string |  | Brand path slug (e.g. porsche-brand-64) from list_brands.  |

## Details

This API retrieves all vehicle models for a specified automotive brand. It accepts a brand slug or a full brand URL, with optional text filtering and result limit parameters.

### Use cases

- Fetch model slugs to query generations using the model generations endpoint.
- Display an automotive catalog of all models under a specific manufacturer.
- Filter a brand's lineup to identify active models currently in production.
- Check available body styles and powertrain configurations across a brand's historical lineup.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/auto-data/get-brand-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"brand_slug": "abarth-brand-200"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `brand_slug` | string | No | Brand path slug (e.g. porsche-brand-64) from list_brands. |
| `limit` | number | No | Maximum models to return (default 50). |
| `query` | string | No | Optional case-insensitive filter on model name or slug. |
| `url` | string | No | Full Auto-Data.net brand URL (e.g. https://www.auto-data.net/en/porsche-brand-64). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand": "Abarth",
  "brand_id": 200,
  "matched": 8,
  "models": [
    {
      "body_types": [
        "Cabriolet"
      ],
      "generations_count": 2,
      "image_url": "https://www.auto-data.net/images/f49/Abarth-124-GT_thumb.jpg",
      "in_production": false,
      "model_id": 2152,
      "name": "Abarth 124 Spider",
      "powertrains": [
        "ICE"
      ],
      "slug": "abarth-124-spider-model-2152",
      "url": "https://www.auto-data.net/en/abarth-124-spider-model-2152",
      "years": "2016 – 2019"
    }
  ],
  "returned": 8,
  "total": 8,
  "url": "https://www.auto-data.net/en/abarth-brand-200"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `brand` | The name of the vehicle manufacturer. |
| `brand_id` | The numeric identifier assigned to the brand. |
| `models[].name` | The commercial name of the vehicle model. |
| `models[].slug` | The URL-friendly identifier for the model, required by downstream endpoints. |
| `models[].in_production` | Boolean flag indicating whether the model is currently being produced. |
| `models[].years` | Production year range as a string, such as '2016 – 2019' or '2008 –' for ongoing production. |
| `models[].body_types[]` | List of body styles available for the model, such as 'Cabriolet' or 'Hatchback'. |
| `models[].powertrains[]` | List of powertrain technologies used across the model's variants, such as 'ICE' or 'BEV'. |
| `models[].generations_count` | The total number of vehicle generations recorded under this model. |
| `total` | The total number of models listed under this brand. |

### Notes

- Provide either `brand_slug` (obtainable from [auto-data/list-brands](list-brands.md)) or a full Auto-Data.net brand `url`.
- Use the `query` parameter to perform a case-insensitive search across model names or slugs.
- The `limit` parameter sets the maximum number of models returned, defaulting to 50.
- The returned `models[].slug` values are used as inputs for [auto-data/get-model-generations](get-model-generations.md).
- Data comes from Auto-Data.net Automotive Specifications and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/auto-data/get-brand-models.json`](../../../catalog/models/auto-data/get-brand-models.json) · Store page: https://www.sandbase.ai/model/auto-data/get-brand-models
