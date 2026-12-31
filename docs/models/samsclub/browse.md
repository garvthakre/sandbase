# Sam's Club Category Products API: pricing, parameters and code examples

`samsclub/browse` · data API · Sam's Club · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sam-s-club.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=samsclub%2Fbrowse#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Walk a category (id from a product's `category_path` URL, a breadcrumb or a `/browse/` link) page by page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=samsclub%2Fbrowse#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=samsclub%2Fbrowse#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "samsclub/browse", "cat_id": "1465"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('samsclub/browse', {'cat_id': '1465'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("samsclub/browse", {
  "cat_id": "1465"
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
	result, err := c.Run(ctx, "samsclub/browse", sandbase.Params{
		"cat_id": "1465",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/samsclub/browse` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page (45 primary tiles per page).  |
| `sort` | string |  | Sort order as the site's `sort` parameter spells it. Only these three are honoured by samsclub.com (others fall back to relevance).  |
| `limit` | number |  | Maximum number of items returned from this page after de-duplication.  |
| `cat_id` | string | yes | Numeric category id, e.g. `1465` (Snack Bars). Pattern: ^[0-9]+$.  |
| `max_price` | number |  | Upper price bound in USD (`max_price`).  |
| `min_price` | number |  | Lower price bound in USD (`min_price`).  |

## Details

This API returns product tiles, category metadata, and breadcrumb navigation for a specific Sam's Club category. It requires a numeric category ID (`cat_id`) and accepts optional parameters for pagination, price filtering, and sorting. Output product records share the same schema as category search results.

### Use cases

- Paginating through an entire product category to build a localized catalog index.
- Mapping department hierarchies using the parent categories listed in the breadcrumb path.
- Filtering category listings by minimum and maximum price bounds to track inventory segments.
- Harvesting item identifiers (`product_id` and `us_item_id`) to feed into detail page lookups.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/samsclub/browse" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"cat_id": "1465"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cat_id` | string | Yes | Numeric category id, e.g. `1465` (Snack Bars). Pattern: ^[0-9]+$. |
| `limit` | number | No | Maximum number of items returned from this page after de-duplication. |
| `max_price` | number | No | Upper price bound in USD (`max_price`). |
| `min_price` | number | No | Lower price bound in USD (`min_price`). |
| `page` | number | No | Result page (45 primary tiles per page). |
| `sort` | string | No | Sort order as the site's `sort` parameter spells it. Only these three are honoured by samsclub.com (others fall back to relevance). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "breadcrumbs": [
    {
      "id": "100001",
      "name": "All Departments",
      "url": "https://www.samsclub.com/all-departments"
    }
  ],
  "category": {
    "id": "1465",
    "name": "Snack Bars"
  },
  "items": [
    {
      "availability": "IN_STOCK",
      "availability_text": "In stock",
      "brand": null,
      "class_type": "REGULAR",
      "fulfillment_types": [
        "DELIVERY"
      ],
      "has_options": false,
      "image_url": "https://i5.samsclubimages.com/asr/9b7e6b26-e004-42ad-bc0b-c41dedd7e2da.3575ff3782d2d5d5ce3e7def025066d9.jpeg?odnHeight=180&odnWidth=180&odnBg=FFFFFF",
      "name": "Nutri-Grain Breakfast Bars Variety Pack, 1.3 oz., 36 pk.",
      "price": {
        "currency": "USD",
        "current": 9.98,
        "display": "$9.98",
        "min": null,
        "range": null,
        "savings": null,
        "unit_price": null,
        "was": null
      },
      "product_id": "17QDE6FYTOMV",
      "product_type": "Breakfast Bars & Cereal Bars",
      "rating": 4.6941,
      "review_count": 6019,
      "sales_unit": "EACH",
      "seller_id": "FEBD61A8B53543578C96FBA3D54195F3",
      "seller_name": null,
      "sponsored": true,
      "stack": "Snack Bars",
      "url": "https://www.samsclub.com/ip/Nutri-Grain-Breakfast-Bars-Variety-Pack-1-3-oz-36-pk/3800091499",
      "us_item_id": "3800091499",
      "variant_options": []
    }
  ],
  "location": {
    "club_id": "8173"
  },
  "max_page": 3,
  "observed_at_ms": 1798474302717,
  "page": 1,
  "page_count": 49,
  "query": null,
  "related_searches": [],
  "search_redirect": null,
  "sort": "relevance",
  "source_url": "https://www.samsclub.com/browse/category/1465",
  "spelling_correction": null,
  "title": "Results for \"Snacks\"",
  "total_count": 97
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category.name` | Display name of the queried category. |
| `breadcrumbs[].id` | Numeric category identifier for an ancestor in the catalog hierarchy. |
| `items[].product_id` | Unique alphanumeric identifier for the product. |
| `items[].us_item_id` | Numeric item identifier corresponding to the product's canonical URL. |
| `items[].price.current` | Current sale price of the item in USD. |
| `items[].availability` | Inventory status code for the item, such as 'IN_STOCK'. |
| `items[].rating` | Average customer review score out of 5 stars. |
| `page` | Current page number returned in the response. |
| `max_page` | Maximum page number available for the query. |
| `total_count` | Total count of items matching the category and filter parameters. |

### Notes

- The `cat_id` parameter requires a string of digits matching `^[0-9]+$`.
- Each page defaults to approximately 45 primary items; navigate through results by incrementing `page` up to `max_page`.
- Unsupported sort parameters automatically fall back to default relevance ordering.
- To look up products by keyword rather than category ID, use [samsclub/search](search.md), or fetch comprehensive product specifications via samsclub/product.
- Data comes from Sam's Club and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/samsclub/browse.json`](../../../catalog/models/samsclub/browse.json) · Store page: https://www.sandbase.ai/model/samsclub/browse
