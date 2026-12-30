# Woot Search Offers API: pricing, parameters and code examples

`woot/search-offers` · data API · Woot · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/woot.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=woot%2Fsearch-offers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Woot offers by keyword. Retrieve matching items with pricing, discount rates, condition, and reviews using category and inventory filters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=woot%2Fsearch-offers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=woot%2Fsearch-offers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "woot/search-offers", "query": "headphones"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('woot/search-offers', {'query': 'headphones'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("woot/search-offers", {
  "query": "headphones"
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
	result, err := c.Run(ctx, "woot/search-offers", sandbase.Params{
		"query": "headphones",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/woot/search-offers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number, 24 offers per page.  |
| `sort` | string |  | Sort.  |
| `query` | string | yes | Query.  |
| `category` | string |  | Limit to one Woot category; default all.  |
| `in_stock_only` | boolean |  | Drop sold-out offers (default true).  |

## Details

This API searches Woot offers by keyword and returns matching products with pricing, discount rates, condition, and review metrics. It requires a search query string and supports optional parameters to filter by category, exclude sold-out items, sort results, and paginate.

### Use cases

- Find current deals for specific consumer electronics brands such as Sennheiser or Dyson.
- Search for seasonal merchandise like Halloween decorations across available Woot store sections.
- Monitor discount percentages and inventory status for specific product keywords.
- Feed active discount data into price-comparison tools and shopping alert bots.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/woot/search-offers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "headphones"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Limit to one Woot category; default all. |
| `in_stock_only` | boolean | No | Drop sold-out offers (default true). |
| `page` | number | No | Page number, 24 offers per page. |
| `query` | string | Yes | Query. |
| `sort` | string | No | Sort. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "all",
  "count": 24,
  "in_stock_only": true,
  "next_page": 2,
  "observed_at_ms": 1798474270431,
  "offers": [
    {
      "category": "Headphones",
      "condition": "New",
      "discount_percent": 35,
      "ends_at": "2027-01-30T05:59:00Z",
      "image_url": "https://d3gqasl9vmjfd8.cloudfront.net/29241ff5-c000-4e79-825f-9db79e52a3cc.png",
      "is_woot_off": false,
      "item_count": 1,
      "list_price": 1999.95,
      "offer_id": "daed4efd-ba13-4466-a7ae-d4783c5ff2e1",
      "percent_remaining": null,
      "rating": 4.4,
      "review_count": 529,
      "sale_price": 1299.95,
      "sale_price_max": 1299.95,
      "site": "electronics.woot.com",
      "slug": "new-sennheiser-hd-800-s-over-the-ear-audiophile-reference-headphones-3",
      "sold_out": false,
      "title": "(NEW) Sennheiser HD 800 S Over-the-Ear Audiophile Reference Headphones",
      "url": "https://electronics.woot.com/offers/new-sennheiser-hd-800-s-over-the-ear-audiophile-reference-headphones-3"
    }
  ],
  "page": 1,
  "query": "headphones",
  "total_count": 38
}
```

### Response fields

| Field | Meaning |
|---|---|
| `offers[].offer_id` | Unique identifier for the Woot offer. |
| `offers[].title` | Full title of the product listing. |
| `offers[].sale_price` | Current promotional purchase price in USD. |
| `offers[].list_price` | Original manufacturer or standard retail price in USD. |
| `offers[].discount_percent` | Percentage saved compared to the list price. |
| `offers[].condition` | Physical condition of the item, such as New or Refurbished. |
| `offers[].rating` | Average customer review rating on a 5-point scale. |
| `offers[].ends_at` | Expiration timestamp for the offer in ISO 8601 UTC format. |
| `total_count` | Total number of offers matching the search query across all pages. |
| `next_page` | Next page number to request, or null if there are no more results. |

### Notes

- Results return 24 offers per page; use the `page` parameter to navigate through subsequent sets.
- By default, `in_stock_only` is true and filters out items that are already sold out.
- To view full details or variant inventory for an individual deal, pass the `offer_id` to woot/get-offer.
- To browse listings by department without entering a search keyword, use [woot/list-category-offers](list-category-offers.md).
- Data comes from Woot and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/woot/search-offers.json`](../../../catalog/models/woot/search-offers.json) · Store page: https://www.sandbase.ai/model/woot/search-offers
