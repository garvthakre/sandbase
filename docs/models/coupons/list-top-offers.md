# Coupons.com List Top Offers API: pricing, parameters and code examples

`coupons/list-top-offers` · data API · Coupons.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coupons-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coupons%2Flist-top-offers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for today's featured or best coupons across stores when no store is named.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coupons%2Flist-top-offers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coupons%2Flist-top-offers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coupons/list-top-offers"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coupons/list-top-offers', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coupons/list-top-offers", {});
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
	result, err := c.Run(ctx, "coupons/list-top-offers", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coupons/list-top-offers` with the body above minus `model`.

## Details

This API returns Coupons.com's curated selection of daily featured offers across multiple retailers. It provides deal titles, discount descriptions, expiration timestamps, and store metadata without requiring any request parameters.

### Use cases

- Populating a daily featured deals section or homepage banner with cross-store promotions.
- Sending daily digest newsletters or push notifications highlighting top discounts.
- Tracking editorially selected promotions across major retail brands.
- Collecting retailer slugs to identify stores for targeted coupon retrieval.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coupons/list-top-offers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "observed_at_ms": 1798473921920,
  "offers": [
    {
      "discount": "FREE EXPRESS",
      "expires_at": "2027-01-06T04:59:00.000Z",
      "id": "02d14118-ed5c-4b9b-be53-c45691321cef",
      "store": {
        "name": "Walmart",
        "retailer_id": "us_26",
        "slug": "walmart",
        "url": "https://www.coupons.com/coupon-codes/walmart"
      },
      "title": "Get a Free First-Time Express Delivery",
      "type": "code"
    }
  ],
  "source_url": "https://www.coupons.com/selection-of-the-day"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of featured offers returned in the response. |
| `observed_at_ms` | Timestamp indicating when the data was collected, in Unix epoch milliseconds. |
| `offers[].id` | Unique UUID assigned to the specific promotional offer. |
| `offers[].title` | The headline text describing the offer or terms of the promotion. |
| `offers[].discount` | The badge text summarizing the discount, such as a dollar amount, percentage, or service perk. |
| `offers[].type` | The format of the promotion, indicating whether it requires a promo code ('code') or applies directly ('deal'). |
| `offers[].expires_at` | The expiration timestamp of the offer in ISO 8601 UTC format. |
| `offers[].store.name` | The public commercial name of the merchant. |
| `offers[].store.slug` | The URL-safe string identifying the store on Coupons.com. |
| `source_url` | The web address where the curated list of daily offers was gathered. |

### Notes

- The request body is empty; this endpoint accepts no query parameters or filtering arguments.
- Actual coupon codes are not included in this response; fetch store coupons using the `store.slug` value to retrieve specific codes.
- To search for additional retailer slugs outside of the daily top offers, query [coupons/search-stores](search-stores.md).
- Data comes from Coupons.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coupons/list-top-offers.json`](../../../catalog/models/coupons/list-top-offers.json) · Store page: https://www.sandbase.ai/model/coupons/list-top-offers
