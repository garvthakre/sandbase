# Black Forest Labs Model Pricing API: pricing, parameters and code examples

`bfl/get-pricing` · data API · Black Forest Labs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/black-forest-labs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bfl%2Fget-pricing#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Checking per-image, per-second, or per-resolution salary-as-you-go pricing for Black Forest Labs FLUX models.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bfl%2Fget-pricing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bfl%2Fget-pricing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bfl/get-pricing"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bfl/get-pricing', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bfl/get-pricing", {});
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
	result, err := c.Run(ctx, "bfl/get-pricing", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bfl/get-pricing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Optional pricing URL (defaults to https://bfl.ai/pricing).  |
| `limit` | number |  | Maximum number of model pricing rows to return (default 50).  |
| `query` | string |  | Optional case-insensitive filter matched against model name, category, or description (e.g. 'flux 3.1', 'video', 'klein').  |

## Details

This API returns structured pricing data for Black Forest Labs models, including base rates and tier breakdowns by resolution or usage unit. All request parameters are optional, but users can filter results by model name, category, or description, and adjust the row limit.

### Use cases

- Look up image generation rates for FLUX models across different output resolutions.
- Calculate estimated billing costs for batch image or video generation workflows.
- Monitor official rate adjustments and new pricing tiers published by Black Forest Labs.
- Filter available models by keyword to compare rates between quality and speed variants.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bfl/get-pricing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of model pricing rows to return (default 50). |
| `query` | string | No | Optional case-insensitive filter matched against model name, category, or description (e.g. 'flux 3.1', 'video', 'klein'). |
| `url` | string | No | Optional pricing URL (defaults to https://bfl.ai/pricing). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "models": [
    {
      "category": "AI Image Generation Model",
      "currency": "USD",
      "description": "FLUX 3.1 Image Fast — pay-as-you-go FLUX image generation via the Black Forest Labs API.",
      "name": "FLUX 3.1 Image Fast",
      "starting_price": 0.015,
      "tiers": [
        {
          "currency": "USD",
          "name": "1K image",
          "price": 0.015,
          "unit": "image"
        }
      ]
    }
  ],
  "query": null,
  "returned": 22,
  "total_matched": 22,
  "url": "https://bfl.ai/pricing"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `models[]` | List of models matching the search query. |
| `models[].name` | Name of the model or tool. |
| `models[].category` | Functional category of the model, such as AI Image Generation Model. |
| `models[].currency` | Three-letter ISO currency code used for the model's base rate, such as USD. |
| `models[].starting_price` | Minimum rate for using the model, expressed as a decimal number. |
| `models[].tiers[]` | List of resolution or usage-based pricing tiers available for the model. |
| `models[].tiers[].name` | Label describing the pricing tier, such as output resolution or duration. |
| `models[].tiers[].price` | Unit cost for the specific tier as a decimal number. |
| `models[].tiers[].unit` | Billing unit for the tier, such as image. |
| `total_matched` | Total count of model pricing entries that matched the query. |

### Notes

- The `limit` parameter controls the maximum number of pricing entries returned and defaults to 50.
- The `query` parameter performs a case-insensitive match against model names, categories, and descriptions.
- To retrieve model identifiers and specifications alongside rates, use [bfl/list-models](list-models.md).
- Data comes from Black Forest Labs and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bfl/get-pricing.json`](../../../catalog/models/bfl/get-pricing.json) · Store page: https://www.sandbase.ai/model/bfl/get-pricing
