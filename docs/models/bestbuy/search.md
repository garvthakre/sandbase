# Best Buy Product Search API: pricing, parameters and code examples

`bestbuy/search` · data API · Best Buy · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/best-buy.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bestbuy%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Fetch one search page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bestbuy%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bestbuy%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bestbuy/search", "query": "iphone 16"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bestbuy/search', {'query': 'iphone 16'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bestbuy/search", {
  "query": "iphone 16"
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
	result, err := c.Run(ctx, "bestbuy/search", sandbase.Params{
		"query": "iphone 16",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bestbuy/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `query` | string | yes | Query.  |

## Details

The Best Buy Search API returns a paginated list of product search results matching a keyword query. It requires a search query string and accepts an optional page number for pagination. Each result includes basic product identifiers, pricing, review stats, and product URLs.

### Use cases

- Search the Best Buy catalog to find product SKUs matching specific keyword queries.
- Monitor competitor pricing and discount amounts across matching product categories.
- Aggregate customer review scores and ratings for specific product lines.
- Track product catalog additions and page-level inventory by iterating through search result pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bestbuy/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "iphone 16"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page. |
| `query` | string | Yes | Query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 17,
  "country": "US",
  "has_more": true,
  "next_page": 2,
  "observed_at_ms": 1797150530160,
  "page": 1,
  "query": "iphone 16",
  "results": [
    {
      "brand": "Apple",
      "image_url": "https://pisces.bbystatic.com/image2/BestBuy_US/images/products/f572179b-1779-4618-8eed-605a8b700e72.jpg",
      "price": {
        "currency": "USD",
        "current": 1299.99,
        "regular": 1299.99,
        "restricted_message": null
      },
      "rating": 4.8,
      "review_count": 76,
      "sku": "6473191",
      "title": "Apple - iPhone 18 Pro Max 256GB - Burgundy (Verizon)",
      "url": "https://www.bestbuy.com/product/apple-iphone-18-pro-max-256gb-burgundy-verizon/JCQ6HQT4JT"
    }
  ],
  "unavailable_skus": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of product items returned on the current results page. |
| `has_more` | A boolean indicating whether additional pages of results are available for the query. |
| `next_page` | The page index number to request for the next set of search results. |
| `results[].sku` | The unique Best Buy stock keeping unit (SKU) identifier as a string. |
| `results[].title` | The complete listing title and product description string. |
| `results[].rating` | The average customer review rating score on a scale up to 5.0. |
| `results[].review_count` | The total number of customer reviews submitted for the product. |
| `results[].url` | The direct web URL to the product listing on Best Buy. |

### Notes

- Paginate sequentially through results by passing the integer from `next_page` into subsequent requests while `has_more` is true.
- The `observed_at_ms` field provides an epoch millisecond timestamp indicating when the search result snapshot was taken.
- To retrieve detailed specifications or store inventory for a returned SKU, use [bestbuy/product](product.md) or [bestbuy/availability](availability.md).
- Data comes from Best Buy and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bestbuy/search.json`](../../../catalog/models/bestbuy/search.json) · Store page: https://www.sandbase.ai/model/bestbuy/search
