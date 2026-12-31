# Zappos Product Search API: pricing, parameters and code examples

`zappos/search` · data API · Zappos · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/zappos.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=zappos%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find Zappos products and their prices or ratings, or get a product_id for product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=zappos%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=zappos%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "zappos/search", "query": "running shoes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('zappos/search', {'query': 'running shoes'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("zappos/search", {
  "query": "running shoes"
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
	result, err := c.Run(ctx, "zappos/search", sandbase.Params{
		"query": "running shoes",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/zappos/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number.  |
| `query` | string | yes | Search keywords, e.g. running shoes.  |

## Details

This API searches Zappos for products matching a specified keyword query. It returns paginated results containing product IDs, style IDs, brand names, prices, discount percentages, and media URLs. Requests require a search term and accept an optional 1-based page number.

### Use cases

- Retrieve product IDs to fetch detailed product specifications in downstream calls.
- Compare current and original prices to identify discounted footwear and apparel.
- Track brand catalog coverage and search rank positioning for specific query terms.
- Audit customer review counts and rating scores across matching product categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/zappos/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "running shoes"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page number. |
| `query` | string | Yes | Search keywords, e.g. running shoes. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "USD",
  "next_page": 2,
  "observed_at_ms": 1798474222115,
  "page": 1,
  "query": "running shoes",
  "results": [
    {
      "brand": "Brooks",
      "color": "Black/Silver Cloud/Cornflower",
      "image": "https://m.media-amazon.com/images/I/81E8j7fRy-L._AC_SR768,1024_.jpg",
      "name": "Ghost Trail 2",
      "on_sale": false,
      "original_price": 149.95,
      "percent_off": 0,
      "price": 149.95,
      "product_id": "10073436",
      "rating": null,
      "review_count": 0,
      "style_id": "6746772",
      "url": "https://www.zappos.com/p/brooks-ghost-trail-2-black-silver-cloud-cornflower/product/10073436/color/1148200"
    }
  ],
  "source_url": "https://www.zappos.com/search?term=running+shoes",
  "total_pages": 22,
  "total_results": 2112
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].product_id` | Unique numeric identifier for the product on Zappos. |
| `results[].style_id` | Identifier for the specific color and style variant displayed. |
| `results[].price` | Current listing price in the currency indicated by the top-level currency field (e.g., USD). |
| `results[].original_price` | Original retail price before discounts in the specified currency. |
| `results[].percent_off` | Discount percentage applied to the original price, formatted as an integer. |
| `results[].rating` | Average customer star rating, or null if no reviews exist. |
| `results[].review_count` | Total count of customer reviews submitted for the product. |
| `total_results` | Total count of products matching the search query across all pages. |
| `next_page` | The 1-based index of the next page of results, or null if no further pages exist. |

### Notes

- Pagination is 1-based, with up to 100 items returned per page.
- When a product has no customer ratings, the `rating` field returns null and `review_count` returns 0.
- You can pass the `product_id` to [zappos/product](product.md) to look up full item details and available sizes.
- Data comes from Zappos and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/zappos/search.json`](../../../catalog/models/zappos/search.json) · Store page: https://www.sandbase.ai/model/zappos/search
