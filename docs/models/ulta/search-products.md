# Ulta Beauty Search Products API: pricing, parameters and code examples

`ulta/search-products` · data API · Ulta Beauty · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ulta-beauty.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ulta%2Fsearch-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find Ulta products for a keyword, brand or need and compare prices and ratings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ulta%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ulta%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ulta/search-products", "query": "waterproof mascara"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ulta/search-products', {'query': 'waterproof mascara'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ulta/search-products", {
  "query": "waterproof mascara"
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
	result, err := c.Run(ctx, "ulta/search-products", sandbase.Params{
		"query": "waterproof mascara",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ulta/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Results page, from `next_page`.  |
| `sort` | string |  | Sort.  |
| `brand` | string |  | Brand name exactly as Ulta spells it, e.g. `Maybelline` or `NARS`.  |
| `query` | string | yes | Search words, e.g. `waterproof mascara`.  |

## Details

Returns paginated search results from Ulta Beauty's product catalog for a given search term, with optional brand filtering and sorting. Each result includes product identifiers, brand names, numeric prices, customer ratings, review counts, and active promotional labels.

### Use cases

- Search for cosmetics and skincare products by keyword to compare prices and ratings across brands.
- Monitor catalog presence and sponsored placements for specific beauty brands.
- Identify products currently offering free gift promotions or promotional pricing.
- Collect product identifiers to fetch detailed specifications using product lookup endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ulta/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "waterproof mascara"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `brand` | string | No | Brand name exactly as Ulta spells it, e.g. `Maybelline` or `NARS`. |
| `page` | number | No | Results page, from `next_page`. |
| `query` | string | Yes | Search words, e.g. `waterproof mascara`. |
| `sort` | string | No | Sort. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_page": 2,
  "observed_at_ms": 1798474236598,
  "page": 1,
  "page_size": 64,
  "products": [
    {
      "badge": null,
      "brand": "Maybelline",
      "image_url": "https://media.ultainc.com/i/ulta/2574526",
      "list_price": "$13.99",
      "name": "Lash Sensational Sky High Waterproof Mascara",
      "price_max": 13.99,
      "price_min": 13.99,
      "product_id": "pimprod2020265",
      "promo_text": null,
      "rating": 4.5,
      "review_count": 11920,
      "sale_price": null,
      "sku_id": "2574526",
      "sponsored": false,
      "url": "https://www.ulta.com/p/lash-sensational-sky-high-waterproof-mascara-pimprod2020265?sku=2574526",
      "variant_label": "2 colors"
    }
  ],
  "query": "waterproof mascara",
  "result_label": "157 results for \"waterproof mascara\"",
  "total_results": 157
}
```

### Response fields

| Field | Meaning |
|---|---|
| `products[].product_id` | Unique product identifier used by Ulta. |
| `products[].sku_id` | Identifier for the specific SKU displayed in the search result. |
| `products[].price_min` | Lowest numeric price available for the item, in US dollars. |
| `products[].price_max` | Highest numeric price available for the item, in US dollars. |
| `products[].rating` | Average customer review rating on a 5-point scale. |
| `products[].review_count` | Total count of customer reviews submitted for the product. |
| `products[].sponsored` | Boolean indicating whether the product card is an ad placement. |
| `products[].promo_text` | Description of any active promotion, such as gift offers, or null if none. |
| `next_page` | Integer page number to supply in the page parameter to fetch the next batch of results. |
| `total_results` | Total number of products matching the search query and filters. |

### Notes

- Results are paginated with a fixed page size of up to 64 items per response; pass the value from next_page into the page parameter to navigate forward.
- The brand parameter requires an exact string match as formatted in Ulta's system, such as Maybelline or NARS.
- You can take the product_id from any search result and pass it to [ulta/get-product](get-product.md) to view full item specifications, ingredients, and variant lists.
- Data comes from Ulta Beauty and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ulta/search-products.json`](../../../catalog/models/ulta/search-products.json) · Store page: https://www.sandbase.ai/model/ulta/search-products
