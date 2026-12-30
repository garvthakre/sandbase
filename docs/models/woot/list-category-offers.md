# Woot List Category Offers API: pricing, parameters and code examples

`woot/list-category-offers` · data API · Woot · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/woot.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=woot%2Flist-category-offers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse what Woot currently sells in a department, or its biggest discounts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=woot%2Flist-category-offers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=woot%2Flist-category-offers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "woot/list-category-offers", "category": "all"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('woot/list-category-offers', {'category': 'all'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("woot/list-category-offers", {
  "category": "all"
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
	result, err := c.Run(ctx, "woot/list-category-offers", sandbase.Params{
		"category": "all",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/woot/list-category-offers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number, 24 offers per page.  |
| `sort` | string |  | Sort.  |
| `category` | string | yes | Category.  |
| `in_stock_only` | boolean |  | Drop sold-out offers (default true).  |

## Details

This API returns paginated lists of current product deals from a designated Woot category or across all categories. Requests accept a category name, sorting option, page index, and a filter for in-stock inventory. Responses contain product titles, review metrics, pricing, inventory status, and expiration dates.

### Use cases

- Display active items in a specific department such as electronics or tools.
- Sort inventory across the site by discount percentage to find clearance items.
- Filter out sold-out merchandise to build an in-stock deal catalog.
- Track upcoming expiration timestamps for active deals to notify shoppers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/woot/list-category-offers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "all"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | Yes | Category. |
| `in_stock_only` | boolean | No | Drop sold-out offers (default true). |
| `page` | number | No | Page number, 24 offers per page. |
| `sort` | string | No | Sort. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "all",
  "count": 24,
  "in_stock_only": true,
  "next_page": 2,
  "observed_at_ms": 1798474270956,
  "offers": [
    {
      "category": "Personal Care",
      "condition": "New",
      "discount_percent": 50,
      "ends_at": "2027-01-01T05:59:00Z",
      "image_url": "https://d3gqasl9vmjfd8.cloudfront.net/72dab1a8-4852-4c57-a422-3373f757a231.png",
      "is_woot_off": false,
      "item_count": 1,
      "list_price": 3.97,
      "offer_id": "b424ff87-248b-4107-9dc0-9116d43ae3ac",
      "percent_remaining": null,
      "rating": 4.6,
      "review_count": 556,
      "sale_price": 1.99,
      "sale_price_max": 1.99,
      "site": "sellout.woot.com",
      "slug": "gillette-tgs-series-shave-gel-7",
      "sold_out": false,
      "title": "Gillette TGS Series Shave Gel",
      "url": "https://sellout.woot.com/offers/gillette-tgs-series-shave-gel-7"
    }
  ],
  "page": 1,
  "query": null,
  "total_count": 11933
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of offers matching the category and filter criteria. |
| `next_page` | Page number to use for the subsequent page of results, or null if on the final page. |
| `offers[].offer_id` | Unique UUID assigned to the offer listing. |
| `offers[].discount_percent` | Calculated percentage savings relative to the list price, or null if no list price exists. |
| `offers[].ends_at` | Deal expiration date and time represented as an ISO 8601 UTC timestamp. |
| `offers[].sale_price` | Current purchase price of the item in US dollars. |
| `offers[].sold_out` | Boolean indicating whether the offer has exhausted its available stock. |
| `offers[].rating` | Average customer rating score out of 5, or null if the item has no reviews. |

### Notes

- Pagination is fixed at 24 offers per page.
- Valid category options include electronics, computers, home, sport, tools, grocery, shirt, clearance, and all.
- Use woot/get-offer with an offer_id to retrieve complete details for a specific item, or [woot/search-offers](search-offers.md) to query products by keyword.
- Data comes from Woot and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/woot/list-category-offers.json`](../../../catalog/models/woot/list-category-offers.json) · Store page: https://www.sandbase.ai/model/woot/list-category-offers
