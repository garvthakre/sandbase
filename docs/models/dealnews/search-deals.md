# DealNews Search Deals API: pricing, parameters and code examples

`dealnews/search-deals` · data API · DealNews · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dealnews.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dealnews%2Fsearch-deals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search active deal listings by keyword query. Retrieve prices, merchants, expiration dates, and links with optional sorting and cursor pagination.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dealnews%2Fsearch-deals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dealnews%2Fsearch-deals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dealnews/search-deals", "query": "best buy"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dealnews/search-deals', {'query': 'best buy'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dealnews/search-deals", {
  "query": "best buy"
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
	result, err := c.Run(ctx, "dealnews/search-deals", sandbase.Params{
		"query": "best buy",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dealnews/search-deals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Sort.  |
| `query` | string | yes | Words to search for; must contain a non-whitespace character.  |
| `continuation` | string |  | Cursor from a previous call's continuation.  |

## Details

The DealNews Search Deals API returns current deal listings matching a keyword search query, delivered 20 results per page. Requests require a non-empty query string and support optional sorting and cursor-based pagination. Each result includes details such as price, merchant, expiration timestamp, deal type, and URL.

### Use cases

- Find current discounts on specific consumer electronics and hardware models like laptops or headphones.
- Monitor active sales events and promotions running at a specific retail merchant.
- Track price drops and coupon codes across seasonal product categories like snow blowers.
- Power in-app product discount searches inside shopping and price-tracking tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dealnews/search-deals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "best buy"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Cursor from a previous call's continuation. |
| `query` | string | Yes | Words to search for; must contain a non-whitespace character. |
| `sort` | string | No | Sort. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "deals": [
    {
      "category": "Cell Phone Chargers",
      "coupon_code": null,
      "deal_type": "deal",
      "expires_at": "2026-12-29T00:59:00-05:00",
      "id": "22545480",
      "image_url": "https://d.dlnws.com/64599/1798472329-c34225e8-36dd-4e47-bbf0-2e67d2745360.webp?h=250&w=250",
      "list_price": null,
      "posted_at": "2026-12-28T10:38:55-05:00",
      "price": 19,
      "price_text": "$19",
      "staff_pick": false,
      "store": "Best Buy",
      "summary": "Best Buy has this Nautica Core 45 charging bundle for $19. That's a new all-time low on Amazon. It's a 4-piece set with two 45W USB-C wall chargers and two 6...",
      "title": "Nautica Core 45 2-Pack 45W USB-C Fast Chargers w/ 60W USB-C Cables for $19 + free shipping",
      "url": "https://www.dealnews.com/Nautica-Core-45-2-Pack-45-W-USB-C-Fast-Chargers-w-60-W-USB-C-Cables-for-19-free-shipping/22545480.html"
    }
  ],
  "next_cursor": "20",
  "observed_at_ms": 1798474006359,
  "offset": 0,
  "query": "best buy",
  "sort": "relevance",
  "source_url": "https://www.dealnews.com/?search=best+buy&rss=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of deal records returned in the current response page. |
| `deals[].id` | Unique identifier string for the deal listing. |
| `deals[].title` | Headline summarizing the product, discounted price, and shipping terms. |
| `deals[].price` | Discounted purchase price as a numeric value, or null for general promotional sales. |
| `deals[].price_text` | Formatted price string including currency symbol, or null if not applicable. |
| `deals[].expires_at` | ISO 8601 timestamp with timezone offset indicating when the deal expires. |
| `deals[].store` | Name of the retailer or merchant offering the deal. |
| `deals[].deal_type` | Category of promotion, such as deal for an item discount or sale for a storewide event. |
| `next_cursor` | Cursor string to provide in the continuation parameter of the next request to fetch the next page. |

### Notes

- The query parameter must contain at least one non-whitespace character; searches with zero matches return an empty deals list.
- Pagination returns 20 items per page; supply the value from next_cursor into the continuation parameter to retrieve subsequent pages.
- To view popular deals without specifying a search term, use [dealnews/trending-deals](trending-deals.md), or browse merchant-specific listings with [dealnews/store-deals](store-deals.md).
- Data comes from DealNews and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dealnews/search-deals.json`](../../../catalog/models/dealnews/search-deals.json) · Store page: https://www.sandbase.ai/model/dealnews/search-deals
