# Prisjagt Denmark Suggest API: pricing, parameters and code examples

`prisjagt-dk/suggest` · data API · Prisjagt Denmark · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/prisjagt-denmark.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=prisjagt-dk%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve an ambiguous or partial product name to candidate product ids before search_products or get_product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=prisjagt-dk%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=prisjagt-dk%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "prisjagt-dk/suggest", "query": "philips air"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('prisjagt-dk/suggest', {'query': 'philips air'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("prisjagt-dk/suggest", {
  "query": "philips air"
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
	result, err := c.Run(ctx, "prisjagt-dk/suggest", sandbase.Params{
		"query": "philips air",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/prisjagt-dk/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Partial search text, e.g. `philips air`.  |

## Details

This API returns autocomplete suggestions for partial search terms on Prisjagt Denmark, including category filters, search phrases, and candidate products. It requires a single JSON request body containing a partial text string under the `query` parameter.

### Use cases

- Populating real-time autocomplete dropdowns in search bars.
- Resolving partial or ambiguous product queries to concrete search phrases.
- Discovering relevant Prisjagt category filter IDs based on partial user keywords.
- Finding candidate product identifiers before requesting comprehensive product details.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/prisjagt-dk/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "philips air"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Partial search text, e.g. `philips air`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 8,
  "currency": "DKK",
  "market": "DK",
  "observed_at_ms": 1798474886509,
  "query": "philips air",
  "suggestions": [
    {
      "category": null,
      "category_name": "Airfryers og Frituregryder",
      "filter_id": "classic:502/classic:1671/classic:503/pc:airfryers-og-frituregryder",
      "price": null,
      "product_id": null,
      "product_url": null,
      "shop_id": null,
      "text": "philips 3000",
      "type": "SuggestedCategoryFilter"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of suggestion objects returned in the response array. |
| `currency` | Three-letter ISO currency code used for prices in this market, such as DKK. |
| `market` | Two-letter country code for the target market (e.g., DK). |
| `observed_at_ms` | Unix timestamp in milliseconds when the response was generated. |
| `query` | The search string submitted in the request. |
| `suggestions[].category_name` | Human-readable name of the associated category, or null if not applicable. |
| `suggestions[].filter_id` | Category filter identifier string used to scope search results. |
| `suggestions[].text` | Suggested text phrase or product title matching the partial query. |
| `suggestions[].type` | Type classification of the suggestion, such as SuggestedCategoryFilter or product suggestion. |
| `suggestions[].price` | Lowest price available for product suggestions, or null for category and phrase suggestions. |

### Notes

- The `query` parameter accepts partial search prefixes without wildcard operators.
- Fields such as `product_id`, `price`, and `product_url` return `null` when `type` is not a direct product suggestion.
- Suggested terms and filter identifiers can be passed directly to [prisjagt-dk/search-products](search-products.md), while matching IDs can be queried using [prisjagt-dk/get-product](get-product.md).
- Data comes from Prisjagt Denmark and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/prisjagt-dk/suggest.json`](../../../catalog/models/prisjagt-dk/suggest.json) · Store page: https://www.sandbase.ai/model/prisjagt-dk/suggest
