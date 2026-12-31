# Mercari US listings Product Search API: pricing, parameters and code examples

`mercari-us/search` · data API · Mercari US listings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mercari-us-listings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mercari-us%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find listings, compare asking prices, or read sold prices (status sold).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mercari-us%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mercari-us%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mercari-us/search", "keyword": "nintendo switch"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mercari-us/search', {'keyword': 'nintendo switch'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mercari-us/search", {
  "keyword": "nintendo switch"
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
	result, err := c.Run(ctx, "mercari-us/search", sandbase.Params{
		"keyword": "nintendo switch",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mercari-us/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted www.mercari.com/search/ URL; its keyword, sortBy, itemStatuses (or the older status=on_sale\|sold_out), itemConditions, categoryIds, brandIds, minPrice and maxPrice (cents) are read. Combine only with cursor.  |
| `sort` | string |  | Result order. Default best_match.  |
| `cursor` | string |  | next_cursor from the previous page of the same search. Pattern: ^[0-9]{1,6}:-?[0-9]{1,6}:-?[0-9]{1,6}$.  |
| `status` | string |  | any (default: the site's mix of on-sale listings with a few sold ones), on_sale, or sold (sale pending or completed: realized prices).  |
| `keyword` | string |  | Free-text query, e.g. "nintendo switch". Required unless category_ids or brand_ids is given.  |
| `brand_ids` | array |  | Mercari brand ids (from items[].brand.id), e.g. [4591] for Nintendo.  |
| `max_price` | number |  | Maximum price in USD.  |
| `min_price` | number |  | Minimum price in USD.  |
| `conditions` | array |  | Only these item conditions.  |
| `category_ids` | array |  | Mercari category ids (from items[].category.id or a mercari.com URL), e.g. [796] for Video games > Games.  |

## Details

This API searches product listings on Mercari US using keywords, category IDs, brand IDs, or raw search URLs. It returns a paginated list of matching items containing pricing, product condition, item status, and seller identifiers. Results can be filtered by price range, item condition, or listing status to find active products or historical sold prices.

### Use cases

- Track realized sold prices for specific electronics or collectibles by searching with status set to sold.
- Monitor newly listed items for a brand or category ID to identify competitive pricing opportunities.
- Gather listing URLs and item identifiers to queue up detailed product data retrieval.
- Import search queries directly from Mercari US web URLs without manually parsing parameters.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mercari-us/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "nintendo switch"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `brand_ids` | array<number> | No | Mercari brand ids (from items[].brand.id), e.g. [4591] for Nintendo. |
| `category_ids` | array<number> | No | Mercari category ids (from items[].category.id or a mercari.com URL), e.g. [796] for Video games > Games. |
| `conditions` | array<string> | No | Only these item conditions. |
| `cursor` | string | No | next_cursor from the previous page of the same search. Pattern: ^[0-9]{1,6}:-?[0-9]{1,6}:-?[0-9]{1,6}$. |
| `keyword` | string | No | Free-text query, e.g. "nintendo switch". Required unless category_ids or brand_ids is given. |
| `max_price` | number | No | Maximum price in USD. |
| `min_price` | number | No | Minimum price in USD. |
| `sort` | string | No | Result order. Default best_match. |
| `status` | string | No | any (default: the site's mix of on-sale listings with a few sold ones), on_sale, or sold (sale pending or completed: realized prices). |
| `url` | string | No | A pasted www.mercari.com/search/ URL; its keyword, sortBy, itemStatuses (or the older status=on_sale/sold_out), itemConditions, categoryIds, brandIds, minPrice and maxPrice (cents) are read. Combine only with cursor. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand_ids": [],
  "category_ids": [],
  "conditions": [],
  "count": 30,
  "currency": "USD",
  "cursor": null,
  "items": [
    {
      "brand": {
        "id": 4591,
        "name": "Nintendo"
      },
      "category": {
        "id": 796,
        "name": "Games"
      },
      "category_path": [
        "Electronics"
      ],
      "condition": "New",
      "id": "m71193799913",
      "image_url": "https://u-mercari-images.mercdn.net/photos/m71193799913_1.jpg?1785021194",
      "listed_at": "2026-07-25T23:13:14Z",
      "name": "Pokemon Violet Nintendo Switch New",
      "original_price": 59,
      "price": 59,
      "seller_id": 152470088,
      "size": null,
      "sold": false,
      "status": "on_sale",
      "thumbnail_url": "https://u-mercari-images.mercdn.net/photos/m71193799913_1.jpg?1785021194&width=200&height=200",
      "url": "https://www.mercari.com/us/item/m71193799913/"
    }
  ],
  "keyword": "nintendo switch",
  "max_price": null,
  "min_price": null,
  "next_cursor": "29:1:-1",
  "observed_at_ms": 1798476427955,
  "sort": "best_match",
  "status": "any",
  "total": 20000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].id` | The unique alphanumeric identifier for the Mercari item listing. |
| `items[].name` | The title of the product listing as provided by the seller. |
| `items[].price` | Current listing or final sale price in USD. |
| `items[].status` | Availability state of the listing, such as 'on_sale' or 'sold'. |
| `items[].condition` | Condition of the item, such as 'New', 'Like new', or 'Good'. |
| `items[].category_path[]` | Array of strings representing the hierarchical category taxonomy from broadest to narrowest. |
| `items[].seller_id` | The numeric account identifier of the user who created the listing. |
| `next_cursor` | Pagination token used as the 'cursor' parameter to retrieve the next page of results. |
| `total` | Estimated total number of listings matching the search criteria. |

### Notes

- A 'keyword' query is required unless at least one entry in 'category_ids' or 'brand_ids' is provided.
- Each page yields up to 30 items; pass 'next_cursor' into the 'cursor' parameter to fetch subsequent pages.
- Setting 'status' to 'sold' allows filtering for completed sales and pending transactions to view realized prices.
- To retrieve full item descriptions, shipping details, and all product images, supply 'items[].id' to [mercari-us/item](item.md).
- Data comes from Mercari US listings and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mercari-us/search.json`](../../../catalog/models/mercari-us/search.json) · Store page: https://www.sandbase.ai/model/mercari-us/search
