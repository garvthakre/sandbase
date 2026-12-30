# Prisjagt Denmark Search Products API: pricing, parameters and code examples

`prisjagt-dk/search-products` · data API · Prisjagt Denmark · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/prisjagt-denmark.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=prisjagt-dk%2Fsearch-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Prisjagt.dk product listings by text query and brand. Get product cards with lowest DKK prices, merchant offer counts, user ratings, and facets.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=prisjagt-dk%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=prisjagt-dk%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "prisjagt-dk/search-products", "query": "philips airfryer"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('prisjagt-dk/search-products', {'query': 'philips airfryer'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("prisjagt-dk/search-products", {
  "query": "philips airfryer"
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
	result, err := c.Run(ctx, "prisjagt-dk/search-products", sandbase.Params{
		"query": "philips airfryer",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/prisjagt-dk/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Page size, 1-50.  |
| `query` | string | yes | Free-text search, e.g. `philips airfryer` or a model number.  |
| `offset` | number |  | Zero-based result offset; return next_offset from the previous page.  |
| `brand_id` | number |  | Restrict to one brand id from filters.brands (Philips = 12).  |

## Details

This API searches Prisjagt.dk product listings by free-text query or model number. It returns matching product cards containing the lowest current price in DKK, total offer counts, user ratings, and facet filters. Requests accept a search query along with optional pagination and brand filter parameters.

### Use cases

- Look up Prisjagt product IDs by product title or model number.
- Check the lowest available Danish market price and active merchant offer counts for an item.
- Extract category taxonomy paths associated with specific search terms.
- Discover query spelling corrections using the did-you-mean suggestions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/prisjagt-dk/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "philips airfryer"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `brand_id` | number | No | Restrict to one brand id from filters.brands (Philips = 12). |
| `limit` | number | No | Page size, 1-50. |
| `offset` | number | No | Zero-based result offset; return next_offset from the previous page. |
| `query` | string | Yes | Free-text search, e.g. `philips airfryer` or a model number. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand_id": null,
  "currency": "DKK",
  "did_you_mean": [
    "philips air fryer"
  ],
  "filters": {
    "brands": [],
    "categories": []
  },
  "keyword_suggestions": [],
  "limit": 20,
  "market": "DK",
  "next_offset": 20,
  "observed_at_ms": 1798474886810,
  "offers": [],
  "offset": 0,
  "pages": 6,
  "products": [
    {
      "alternative_price": 847,
      "category_path": [
        {
          "id": "502",
          "name": "Hjem & Husholdning"
        }
      ],
      "id": 14127380,
      "lowest_price": 847,
      "name": "Philips Air Fryer 3000 Series NA332/00 6.2L",
      "offer_count": 12,
      "rating": null,
      "url": "https://prisjagt.dk/product.php?p=14127380"
    }
  ],
  "query": "philips airfryer",
  "total": 108
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | The total number of matching products found for the search query. |
| `next_offset` | The offset value to pass into the next request to retrieve the following page of results. |
| `currency` | Three-letter currency code for all returned price values, typically DKK. |
| `did_you_mean[]` | Alternative search terms suggested when common typos or variants are detected. |
| `products[].id` | Unique integer identifier for the product on Prisjagt.dk. |
| `products[].name` | The full display title of the product. |
| `products[].lowest_price` | The lowest current price for the product expressed as a numeric value in DKK. |
| `products[].offer_count` | The total number of merchant store listings currently offering this product. |
| `products[].category_path[].name` | The display name of each category level in the product's breadcrumb path. |
| `products[].rating.score` | The average user review score for the product, or null if unrated. |

### Notes

- Paginate results by passing `offset` with the value returned in `next_offset`, keeping `limit` between 1 and 50.
- Filter results to a specific manufacturer using `brand_id` obtained from the brands facet.
- To retrieve the complete list of store offers for a matching item, pass `products[].id` to [prisjagt-dk/get-product](get-product.md).
- Data comes from Prisjagt Denmark and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/prisjagt-dk/search-products.json`](../../../catalog/models/prisjagt-dk/search-products.json) · Store page: https://www.sandbase.ai/model/prisjagt-dk/search-products
