# DealSea Product Search API: pricing, parameters and code examples

`dealsea/search-deals` · data API · DealSea · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dealsea.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dealsea%2Fsearch-deals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When the user names a product, brand or kind of item.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dealsea%2Fsearch-deals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dealsea%2Fsearch-deals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dealsea/search-deals", "query": "laptop"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dealsea/search-deals', {'query': 'laptop'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dealsea/search-deals", {
  "query": "laptop"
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
	result, err := c.Run(ctx, "dealsea/search-deals", sandbase.Params{
		"query": "laptop",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dealsea/search-deals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number.  |
| `query` | string | yes | Search words, as typed into the site's search box.  |

## Details

This API searches DealSea listings using keyword queries and returns matching deal details, including prices, item descriptions, and direct links. It requires a text query and accepts an optional 1-based page number. Responses include up to 10 deal records per page along with the total count of matching listings.

### Use cases

- Find active discounts when a shopper searches for a specific product model or brand.
- Monitor discount availability across different retailers for broad item types like laptops or monitors.
- Retrieve deal IDs to inspect full listing details and terms.
- Build a search interface for discount deals that supports paginated results.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dealsea/search-deals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "laptop"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page number. |
| `query` | string | Yes | Search words, as typed into the site's search box. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "count": 10,
  "deals": [
    {
      "comments_count": 0,
      "coupon_code": null,
      "deal_id": "2000237",
      "description": "Lenovo IdeaPad Slim 3 15\" WUXGA Touch Laptop (Ryzen 5 125 8GB 512GB). Walmart $379",
      "image_url": "https://i.dealsea.com/images/prod/26/12/1796651007955.jpg",
      "price": 379,
      "price_text": "$379",
      "store": null,
      "title": "Lenovo IdeaPad Slim 3 15\" WUXGA Touch Laptop (Ryzen 5 125 8GB 512GB)",
      "url": "https://dealsea.com/view-deal/2000237"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798473902359,
  "page": 1,
  "query": "laptop",
  "source_url": "https://dealsea.com/search?q=laptop&search_mode=Deals",
  "title": null,
  "total_count": 20025
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of deals matching the search query across all pages. |
| `page` | Current 1-based page index returned in the response. |
| `next_page` | Next 1-based page number to request, or null if there are no further results. |
| `deals[].deal_id` | Unique identifier for the deal listing. |
| `deals[].title` | Headline title describing the product and key specifications. |
| `deals[].description` | Full text description of the deal, often including merchant names and item specifications. |
| `deals[].price` | Numeric item price as an integer or float. |
| `deals[].price_text` | Display price formatted with currency symbols. |
| `deals[].url` | Canonical web URL to view the deal on DealSea. |
| `observed_at_ms` | Timestamp in milliseconds since the Unix epoch when the search was executed. |

### Notes

- Pagination uses 1-based indexing via the `page` parameter, returning up to 10 deals per page.
- When a query produces no matches, the API returns an empty `deals` array and a `total_count` of 0.
- To view full item details for a specific listing, pass `deal_id` to [dealsea/get-deal](get-deal.md).
- Data comes from DealSea and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dealsea/search-deals.json`](../../../catalog/models/dealsea/search-deals.json) · Store page: https://www.sandbase.ai/model/dealsea/search-deals
