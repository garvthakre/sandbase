# hotukdeals Search Deals API: pricing, parameters and code examples

`hotukdeals/search-deals` · data API · hotukdeals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hotukdeals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hotukdeals%2Fsearch-deals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search hotukdeals threads using keywords or merchant IDs. Retrieve deal posts with community ratings, merchant metadata, and match counts across pages.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hotukdeals%2Fsearch-deals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hotukdeals%2Fsearch-deals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hotukdeals/search-deals", "query": "AirPods"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hotukdeals/search-deals', {'query': 'AirPods'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hotukdeals/search-deals", {
  "query": "AirPods"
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
	result, err := c.Run(ctx, "hotukdeals/search-deals", sandbase.Params{
		"query": "AirPods",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hotukdeals/search-deals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of 30 threads.  |
| `query` | string |  | Search words. Unquoted words match threads containing any of them (PS5 Pro: 408 threads, mostly PS5 games); wrap an exact phrase in double quotes to require it ("PS5 Pro": 45 threads, the consoles and their…  |
| `merchant_id` | string |  | hotukdeals merchant id (merchant.id in results). Pattern: ^[1-9][0-9]*$.  |

## Details

This API searches hotukdeals discussion threads by text query, merchant identifier, or both. It returns up to 30 deal threads per page along with match counts, current price details, merchant metadata, and community ratings. You can look up general keywords or enclose phrases in double quotes for exact matching.

### Use cases

- Track price drops and community posts for specific products like "AirPods Max" or "PS5 Pro".
- List all deals associated with a single retailer using its merchant ID.
- Filter search results locally by expiration status and temperature to surface active, popular discounts.
- Monitor newly posted competitor promotions by querying brand names across UK retailers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hotukdeals/search-deals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "AirPods"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `merchant_id` | string | No | hotukdeals merchant id (merchant.id in results). Pattern: ^[1-9][0-9]*$. |
| `page` | number | No | 1-based page of 30 threads. |
| `query` | string | No | Search words. Unquoted words match threads containing any of them (PS5 Pro: 408 threads, mostly PS5 games); wrap an exact phrase in double quotes to require it ("PS5 Pro": 45 threads, the consoles and their accessories). Typographic quotes are normalised to ASCII. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 30,
  "deals": [
    {
      "author": "igotdealz",
      "comment_count": 1,
      "deal_id": "5075528",
      "discount_percent": null,
      "ends_at": "2026-12-31T23:59:00Z",
      "group": {
        "name": "Electronics",
        "slug": "electronics"
      },
      "image_url": "https://images.hotukdeals.com/threads/raw/VWUft/5075528_1/re/300x300/qt/60/5075528_1.jpg",
      "is_expired": false,
      "is_hot": true,
      "is_local": false,
      "link_host": "www.amazon.co.uk",
      "merchant": {
        "id": "1650",
        "name": "Amazon",
        "slug": "amazon-uk"
      },
      "next_best_price": null,
      "posted_at": "2026-12-27T17:08:14Z",
      "price": 179,
      "share_url": "https://www.hotukdeals.com/share-deal/5075528",
      "shipping_free": true,
      "shipping_price": null,
      "starts_at": "2026-12-27T00:01:00Z",
      "temperature": 181.88,
      "temperature_level": "Hot2",
      "title": "Apple AirPods Pro 3 Wireless Earbuds",
      "type": "deal",
      "updated_at": "2026-12-27T17:10:04Z",
      "url": "https://www.hotukdeals.com/deals/apple-airpods-pro-3-wireless-earbuds-5075528",
      "voucher_code": null
    }
  ],
  "group": null,
  "last_page": 13,
  "listing": "search",
  "merchant_id": null,
  "next_page": 2,
  "observed_at_ms": 1798478605820,
  "page": 1,
  "query": "AirPods",
  "total_count": 363
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | The total number of deal threads matching the query across all pages. |
| `deals[].deal_id` | Unique string identifier for the deal thread. |
| `deals[].title` | The title of the deal thread as submitted by the user. |
| `deals[].price` | The advertised price of the deal as an integer or float in GBP. |
| `deals[].is_expired` | Boolean flag indicating whether the deal is marked as expired. |
| `deals[].merchant.id` | Unique numeric string identifier for the retailer. |
| `deals[].merchant.name` | Display name of the retailer offering the deal. |
| `deals[].temperature` | Community rating score where higher numbers indicate warmer community consensus. |
| `deals[].shipping_free` | Boolean flag indicating whether the deal includes free delivery. |
| `deals[].posted_at` | Timestamp when the thread was created, in ISO 8601 UTC format. |

### Notes

- Unquoted search terms match threads containing any of the words; enclose terms in double quotes (e.g., "PS5 Pro") to match exact phrases.
- Results are paginated at 30 items per page using the 1-based `page` parameter, with the next page number indicated by `next_page`.
- If a query returns no matching threads, `deals` is an empty list and `total_count` is 0.
- You can fetch full comments and discussion metadata for a specific thread using [hotukdeals/get-deal](get-deal.md), or discover retailer IDs via [hotukdeals/list-deals](list-deals.md).
- Data comes from hotukdeals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hotukdeals/search-deals.json`](../../../catalog/models/hotukdeals/search-deals.json) · Store page: https://www.sandbase.ai/model/hotukdeals/search-deals
