# Honey coupons Stores On Sale API: pricing, parameters and code examples

`joinhoney/stores-on-sale` · data API · Honey coupons · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/honey-coupons.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=joinhoney%2Fstores-on-sale#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discovering which stores have broad sales right now, then pulling details with store_coupons.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=joinhoney%2Fstores-on-sale#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=joinhoney%2Fstores-on-sale#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "joinhoney/stores-on-sale"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('joinhoney/stores-on-sale', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("joinhoney/stores-on-sale", {});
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
	result, err := c.Run(ctx, "joinhoney/stores-on-sale", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/joinhoney/stores-on-sale` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Stores per page.  |
| `country` | string |  | Two-letter country code (US, CA, GB, AU, ...). Default US.  |
| `continuation` | string |  | Cursor from a previous call's continuation.  |

## Details

This API returns a list of merchant stores currently running active sales, sorted by popularity. Each entry includes markdown statistics such as the maximum discount, typical discount, and the percentage of the store catalog on sale. It accepts optional parameters for filtering by two-letter country code, setting page limits, and handling pagination.

### Use cases

- Building a curated deal discovery feed highlighting retailers offering the highest percentage markdowns.
- Tracking retailer discounting depth and sales coverage over time across different regions.
- Identifying merchants with active sales to select which store identifiers to query for coupon codes.
- Targeting high-inventory sale events to feature in shopping newsletters and affiliate portals.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/joinhoney/stores-on-sale" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Cursor from a previous call's continuation. |
| `country` | string | No | Two-letter country code (US, CA, GB, AU, ...). Default US. |
| `limit` | number | No | Stores per page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "country": "US",
  "observed_at_ms": 1798473954805,
  "offset": 0,
  "source_url": "https://d.joinhoney.com/v3?operationName=web_search_storeSales&variables=%7B%22meta%22%3A%7B%22limit%22%3A20%2C%22offset%22%3A0%2C%22sort%22%3A%22POPULARITY%...",
  "stores": [
    {
      "discounted_items_percent": 0.2,
      "label": "charles-tyrwhitt",
      "max_discount_percent": 62,
      "name": "Charles Tyrwhitt US",
      "shop_url": "https://www.joinhoney.com/shop/charles-tyrwhitt",
      "store_id": "7394089822097634672",
      "typical_discount_percent": 41
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of store records returned in the current response. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the sale data was recorded. |
| `stores[].store_id` | Unique numeric string identifying the store. |
| `stores[].name` | Public display name of the retailer. |
| `stores[].label` | URL-safe slug representing the store. |
| `stores[].max_discount_percent` | The highest percentage discount found among items currently on sale at the store. |
| `stores[].typical_discount_percent` | The average or most common percentage discount across sale items at the store. |
| `stores[].discounted_items_percent` | Percentage of the store's total tracked inventory that is currently discounted. |
| `stores[].shop_url` | Direct URL to the store's profile page on Honey. |

### Notes

- Set the country parameter to an ISO two-letter country code (for example, US, CA, or GB); it defaults to US when omitted.
- Paginate through subsequent sets of results by supplying the continuation cursor from a previous call along with the limit parameter.
- To find stores by name rather than active sales status, use [joinhoney/search-stores](search-stores.md), or use [joinhoney/top-stores](top-stores.md) for general popularity rankings.
- Data comes from Honey coupons and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/joinhoney/stores-on-sale.json`](../../../catalog/models/joinhoney/stores-on-sale.json) · Store page: https://www.sandbase.ai/model/joinhoney/stores-on-sale
