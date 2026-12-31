# Sam's Club Product Search API: pricing, parameters and code examples

`samsclub/search` · data API · Sam's Club · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sam-s-club.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=samsclub%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find Sam's Club products by keyword and pick a `us_item_id` for `product` or `reviews`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=samsclub%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=samsclub%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "samsclub/search", "query": "versace pour homme"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('samsclub/search', {'query': 'versace pour homme'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("samsclub/search", {
  "query": "versace pour homme"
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
	result, err := c.Run(ctx, "samsclub/search", sandbase.Params{
		"query": "versace pour homme",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/samsclub/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page (45 primary tiles per page).  |
| `sort` | string |  | Sort order as the site's `sort` parameter spells it. Only these three are honoured by samsclub.com (others fall back to relevance).  |
| `limit` | number |  | Maximum number of items returned from this page after de-duplication.  |
| `query` | string | yes | Search keywords, e.g. `versace pour homme`.  |
| `max_price` | number |  | Upper price bound in USD (`max_price`).  |
| `min_price` | number |  | Lower price bound in USD (`min_price`).  |

## Details

This API searches Sam's Club products by keyword with optional price boundaries and sort controls. It returns a page of matching items containing product names, pricing in USD, ratings, fulfillment availability, and item identifiers. Prices and stock availability reflect the default store location reported in the response.

### Use cases

- Find product identifiers like `us_item_id` to fetch detailed item data or reviews.
- Monitor stock status and fulfillment availability like delivery or club pickup for product keywords.
- Filter product search results by minimum and maximum price thresholds.
- Extract current product prices and customer ratings across search result sets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/samsclub/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "versace pour homme"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of items returned from this page after de-duplication. |
| `max_price` | number | No | Upper price bound in USD (`max_price`). |
| `min_price` | number | No | Lower price bound in USD (`min_price`). |
| `page` | number | No | Result page (45 primary tiles per page). |
| `query` | string | Yes | Search keywords, e.g. `versace pour homme`. |
| `sort` | string | No | Sort order as the site's `sort` parameter spells it. Only these three are honoured by samsclub.com (others fall back to relevance). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "breadcrumbs": [],
  "category": null,
  "items": [
    {
      "availability": "IN_STOCK",
      "availability_text": "In stock",
      "brand": null,
      "class_type": "BVSHELL",
      "fulfillment_types": [
        "DELIVERY"
      ],
      "has_options": true,
      "image_url": "https://i5.samsclubimages.com/asr/2d9ffff5-3208-4574-9098-733e94828cca.7fd69b1f5b30efb999a0e3eba53131ea.jpeg",
      "name": "Versace Pour Homme Eau de Toilette",
      "price": {
        "currency": "USD",
        "current": 44.98,
        "display": "$44.98",
        "min": null,
        "range": null,
        "savings": null,
        "unit_price": null,
        "was": null
      },
      "product_id": "3IO0BHAYQJNP",
      "product_type": "Colognes",
      "rating": 4.7,
      "review_count": 85,
      "sales_unit": "EACH",
      "seller_id": null,
      "seller_name": null,
      "sponsored": false,
      "stack": "versace pour homme",
      "url": "https://www.samsclub.com/ip/Versace-Pour-Homme-Eau-de-Toilette/13575373496",
      "us_item_id": "13575373496",
      "variant_options": []
    }
  ],
  "location": {
    "club_id": "6434"
  },
  "max_page": 1,
  "observed_at_ms": 1798474307608,
  "page": 1,
  "page_count": 20,
  "query": "versace pour homme",
  "related_searches": [],
  "search_redirect": null,
  "sort": "relevance",
  "source_url": "https://www.samsclub.com/search?q=versace+pour+homme",
  "spelling_correction": null,
  "title": "Results for \"versace pour homme\"",
  "total_count": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].us_item_id` | Unique numerical identifier for the item on Sam's Club. |
| `items[].name` | Title of the product. |
| `items[].price.current` | Current purchase price in USD as a decimal number. |
| `items[].availability` | Inventory status code, such as IN_STOCK. |
| `items[].fulfillment_types[]` | Supported fulfillment methods for the item, such as DELIVERY or PICKUP. |
| `items[].rating` | Average user rating on a 5-point scale, or null if unrated. |
| `items[].stack` | Grouping category for the item result, distinguishing direct query matches from recommendation sections like 'You might also like'. |
| `location.club_id` | Store identifier used to calculate item pricing and inventory availability. |
| `total_count` | Total number of primary products found matching the search query. |

### Notes

- Each request returns up to 45 primary product tiles along with supplemental recommendation sets.
- Stock availability and price values are tied directly to the default store specified in `location.club_id`.
- Item identifiers (`us_item_id`) can be passed to samsclub/product for full item details or [samsclub/reviews](reviews.md) for customer reviews.
- Data comes from Sam's Club and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/samsclub/search.json`](../../../catalog/models/samsclub/search.json) · Store page: https://www.sandbase.ai/model/samsclub/search
