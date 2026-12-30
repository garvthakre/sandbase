# DealNews Store Deals API: pricing, parameters and code examples

`dealnews/store-deals` · data API · DealNews · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dealnews.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dealnews%2Fstore-deals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull active deals, expiration dates, and metadata for a single retailer by providing a store name, ID, or URL, with optional sort order.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dealnews%2Fstore-deals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dealnews%2Fstore-deals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dealnews/store-deals", "store": "HP All-In Plan"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dealnews/store-deals', {'store': 'HP All-In Plan'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dealnews/store-deals", {
  "store": "HP All-In Plan"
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
	result, err := c.Run(ctx, "dealnews/store-deals", sandbase.Params{
		"store": "HP All-In Plan",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dealnews/store-deals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | hot (DealNews popularity) or newest first.  |
| `store` | string | yes | Store id (313 or s313), a dealnews.com store URL (https://www.dealnews.com/s313/Amazon/), or a store name matched against the store directory (Amazon, Best Buy).  |

## Details

This API retrieves active deals listed on DealNews for a single retailer. It requires a store identifier—such as a store name, store ID, or DealNews store URL—and accepts an optional sort order. Responses include deal titles, prices, expiration dates, and metadata about the matched store.

### Use cases

- Displaying all active discounts and promotions for a specific retailer like Amazon or Target.
- Tracking newly posted sales for a merchant by sorting deals by recency.
- Building a store-specific deals page or alert feed inside a shopping application.
- Extracting expiration dates and coupon codes for a particular brand or vendor.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dealnews/store-deals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"store": "HP All-In Plan"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `sort` | string | No | hot (DealNews popularity) or newest first. |
| `store` | string | Yes | Store id (313 or s313), a dealnews.com store URL (https://www.dealnews.com/s313/Amazon/), or a store name matched against the store directory (Amazon, Best Buy). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 3,
  "deals": [
    {
      "category": "Printers & Scanners",
      "coupon_code": null,
      "deal_type": "deal",
      "expires_at": "2027-01-05T23:01:00-05:00",
      "id": "22256244",
      "image_url": "https://d.dlnws.com/64599/1787124135-hp-inkjet-printer-ink-bottles-bpc6.avif?h=141&w=250",
      "list_price": null,
      "posted_at": "2026-10-08T00:01:00-04:00",
      "price": 7.99,
      "price_text": "$7.99",
      "staff_pick": false,
      "store": "HP All-In Plan",
      "summary": "HP’s All-In Plan offers hassle-free printing from $7.99 per month, with a new HP printer, automatic ink delivery, continuous printer coverage, and shipping i...",
      "title": "HP All-In Printer Plan for From $7.99 per month + free shipping",
      "url": "https://www.dealnews.com/HP-All-In-Printer-Plan-for-From-7-99-per-month-free-shipping/22256244.html"
    }
  ],
  "observed_at_ms": 1798474007683,
  "sort": "hot",
  "source_url": "https://www.dealnews.com/s62091/HP-All-In-Plan/?rss=1&sort=hotness",
  "store": {
    "id": "62091",
    "name": "HP All In Plan",
    "slug": "HP-All-In-Plan",
    "url": "https://www.dealnews.com/s62091/HP-All-In-Plan/"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of deals returned in the response. |
| `deals[].id` | Unique string identifier for the individual deal. |
| `deals[].title` | Headline description of the product or offer, including headline pricing terms. |
| `deals[].price` | Current sale price as a numeric float, or null if the deal is variable or unpriced. |
| `deals[].expires_at` | Expiration date and time of the deal in ISO 8601 format with UTC offset. |
| `deals[].staff_pick` | Boolean indicating whether the deal was selected as an editorial staff pick. |
| `deals[].coupon_code` | Promotional coupon code needed to claim the discount, or null if no code is required. |
| `store.id` | Numeric identifier assigned to the retailer on DealNews. |
| `store.name` | Official display name of the matched merchant. |

### Notes

- The store parameter accepts a plain retailer name, a DealNews store ID (such as '313' or 's313'), or a direct store page URL.
- If an unrecognized store identifier is provided, the API returns a not found error, whereas an existing store with no active deals returns an empty deals array.
- Use [dealnews/find-stores](find-stores.md) to discover valid store names and IDs before querying specific merchant deals.
- Data comes from DealNews and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dealnews/store-deals.json`](../../../catalog/models/dealnews/store-deals.json) · Store page: https://www.sandbase.ai/model/dealnews/store-deals
