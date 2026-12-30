# Honey coupons Top Stores API: pricing, parameters and code examples

`joinhoney/top-stores` · data API · Honey coupons · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/honey-coupons.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=joinhoney%2Ftop-stores#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Which stores Honey members shop most right now, or a starting list of popular stores to pull coupons for.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=joinhoney%2Ftop-stores#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=joinhoney%2Ftop-stores#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "joinhoney/top-stores"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('joinhoney/top-stores', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("joinhoney/top-stores", {});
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
	result, err := c.Run(ctx, "joinhoney/top-stores", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/joinhoney/top-stores` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Stores to return.  |
| `country` | string |  | Two-letter country code (US, CA, GB, AU, ...). Default US.  |

## Details

This API returns a ranked list of the most-shopped stores on Honey for a given country. Each store entry provides recent shopper activity counts for the last 24 hours and 30 days, alongside savings estimates. Requests accept an optional two-letter country code and a numerical limit on results.

### Use cases

- Identify the highest-traffic retail domains to target for coupon data collection.
- Track trending merchants by comparing 24-hour shopper activity against 30-day totals.
- Benchmark top e-commerce store rankings across different country markets.
- Populate a directory of popular online merchants sorted by active consumer interest.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/joinhoney/top-stores" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Two-letter country code (US, CA, GB, AU, ...). Default US. |
| `limit` | number | No | Stores to return. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "country": "US",
  "observed_at_ms": 1798473954562,
  "source_url": "https://d.joinhoney.com/v3?operationName=web_getTopStores&variables=%7B%22country%22%3A%22US%22%2C%22limit%22%3A20%7D",
  "stores": [
    {
      "avg_savings_30d_usd": 0,
      "domain": "chatgpt.com",
      "label": "chatgpt",
      "name": "ChatGPT US",
      "rank": 1,
      "savings_found_24h": 0,
      "savings_found_30d": 0,
      "shop_url": "https://www.joinhoney.com/shop/chatgpt",
      "shoppers_24h": 777744,
      "shoppers_30d": 4629302,
      "store_id": "622802793770236201",
      "url": "https://chatgpt.com/paypal/checkout"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of store records included in the response. |
| `country` | The two-letter country code applied to the rankings, such as US. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the ranking data was recorded. |
| `stores[].rank` | The store's relative popularity position, starting at 1 for the most-shopped store. |
| `stores[].name` | The display name of the merchant. |
| `stores[].domain` | The primary website domain for the merchant. |
| `stores[].store_id` | Unique numeric string identifier for the store. |
| `stores[].shoppers_24h` | The count of distinct Honey members who shopped at the store in the last 24 hours. |
| `stores[].shoppers_30d` | The count of distinct Honey members who shopped at the store in the last 30 days. |
| `stores[].avg_savings_30d_usd` | Average savings per member over the past 30 days, denominated in US dollars. |

### Notes

- The `country` parameter takes a two-letter country code (for example, US, CA, GB) and defaults to US if not provided.
- The `limit` parameter defines the maximum number of store objects returned in the `stores` array.
- To look up specific merchants by keyword or domain rather than top popularity, use [joinhoney/search-stores](search-stores.md).
- To view stores with active discounts and sales, see [joinhoney/stores-on-sale](stores-on-sale.md).
- Data comes from Honey coupons and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/joinhoney/top-stores.json`](../../../catalog/models/joinhoney/top-stores.json) · Store page: https://www.sandbase.ai/model/joinhoney/top-stores
