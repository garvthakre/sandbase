# Savings.com coupons and promo codes List Hot Coupons API: pricing, parameters and code examples

`savings/list-hot-coupons` · data API · Savings.com coupons and promo codes · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/savings-com-coupons-and-promo-codes.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=savings%2Flist-hot-coupons#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For trending or today's best coupon codes without a specific store.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=savings%2Flist-hot-coupons#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=savings%2Flist-hot-coupons#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "savings/list-hot-coupons"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('savings/list-hot-coupons', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("savings/list-hot-coupons", {});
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
	result, err := c.Run(ctx, "savings/list-hot-coupons", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/savings/list-hot-coupons` with the body above minus `model`.

## Details

This API retrieves current featured deals and promotional codes across multiple retailers from Savings.com. It requires no request parameters. Each entry provides store identifiers, discount headlines, promotion types, and engagement counts.

### Use cases

- Populate a trending deals feed on a shopping comparison homepage.
- Identify popular merchant domains to target for deeper store-level coupon lookups.
- Analyze consumer engagement across major retailers using redemption counts.
- Track sitewide retail promotions and flash sales across various merchandise categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/savings/list-hot-coupons" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "count": 13,
  "coupons": [
    {
      "badges": [],
      "category": null,
      "code": null,
      "details": null,
      "discount": null,
      "exclusive": false,
      "expires_at": null,
      "expires_text": null,
      "free_shipping": false,
      "id": "7305351",
      "offer_id": "11872465",
      "store_domain": "homedepot.com",
      "store_name": "Home Depot",
      "title": "Up to 45% Off Home Depot Deal of the Day",
      "top_deal": true,
      "type": "deal",
      "url": "https://www.savings.com/coupons/homedepot.com#d-7305351",
      "used_count": 1705230
    }
  ],
  "observed_at_ms": 1798473993916,
  "source_url": "https://www.savings.com/coupons",
  "title": "Online Coupons and Deals"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of coupon and deal entries returned in the payload. |
| `coupons[].id` | The unique identifier string for the coupon listing. |
| `coupons[].offer_id` | The secondary system identifier string for the promotional offer. |
| `coupons[].store_domain` | The primary website domain of the retailer providing the deal. |
| `coupons[].store_name` | The standard display name of the retailer. |
| `coupons[].title` | The headline describing the discount terms, offer requirement, or percentage off. |
| `coupons[].top_deal` | A boolean indicating whether the offer is highlighted as a top featured deal. |
| `coupons[].type` | The classification of the promotion, such as "deal" or coupon code. |
| `coupons[].used_count` | The total recorded number of times users have accessed or redeemed the promotion. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the data was recorded. |

### Notes

- The request body must be an empty JSON object `{}` as this endpoint accepts no query parameters.
- Fields such as `code`, `discount`, and `expires_at` may return `null` when an offer is an automatic deal rather than a coupon code with a fixed expiration date.
- To retrieve promotions organized by specific merchandise taxonomies rather than overall trending deals, use [savings/list-category-coupons](list-category-coupons.md).
- Data comes from Savings.com coupons and promo codes and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/savings/list-hot-coupons.json`](../../../catalog/models/savings/list-hot-coupons.json) · Store page: https://www.sandbase.ai/model/savings/list-hot-coupons
