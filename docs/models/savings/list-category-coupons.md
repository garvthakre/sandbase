# Savings.com coupons and promo codes List Category Coupons API: pricing, parameters and code examples

`savings/list-category-coupons` · data API · Savings.com coupons and promo codes · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/savings-com-coupons-and-promo-codes.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=savings%2Flist-category-coupons#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When the user asks for coupons in a product category rather than a store.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=savings%2Flist-category-coupons#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=savings%2Flist-category-coupons#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "savings/list-category-coupons", "category": "electronics"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('savings/list-category-coupons', {'category': 'electronics'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("savings/list-category-coupons", {
  "category": "electronics"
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
	result, err := c.Run(ctx, "savings/list-category-coupons", sandbase.Params{
		"category": "electronics",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/savings/list-category-coupons` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `category` | string | yes | Category slug as in the site's URLs (electronics, clothing, home-and-garden) or a savings.com category URL.  |

## Details

This API retrieves active coupons and promotional deals across multiple retailers for a specified product category. It requires a category slug or a full category URL as input. The response includes deal details, participating store domains, redemption counts, and offer URLs.

### Use cases

- Populate category-specific deal pages on shopping and discount aggregation websites.
- Compare promotional discount rates across competing retailers within sectors like electronics or apparel.
- Alert users to newly featured promotional offers in specific retail categories.
- Track which retailer promotions receive the highest engagement using redemption counts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/savings/list-category-coupons" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "electronics"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | Yes | Category slug as in the site's URLs (electronics, clothing, home-and-garden) or a savings.com category URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "electronics",
  "count": 20,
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
      "id": "9858094",
      "offer_id": null,
      "store_domain": "walmart.com",
      "store_name": "Walmart",
      "title": "Up to 65% Off Flash Deals",
      "top_deal": true,
      "type": "deal",
      "url": "https://www.savings.com/coupons/walmart.com#d-9858094",
      "used_count": 4762
    }
  ],
  "observed_at_ms": 1798477174497,
  "source_url": "https://www.savings.com/coupons/electronics",
  "title": "Best Electronics Coupons Available December 2026"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | The category slug matching the requested input. |
| `count` | The total number of deals and coupon items returned in the response. |
| `coupons[].id` | The unique identifier string for the coupon or deal. |
| `coupons[].store_name` | The display name of the retailer offering the promotion. |
| `coupons[].store_domain` | The website domain of the retailer. |
| `coupons[].title` | The headline description of the promotional offer. |
| `coupons[].type` | The category of the promotion, such as deal or coupon. |
| `coupons[].top_deal` | A boolean flag indicating whether the item is designated as a top deal in this category. |
| `coupons[].used_count` | The recorded number of times users have redeemed or accessed the offer. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the data was retrieved. |

### Notes

- The category parameter accepts either a standard slug (such as electronics or clothing) or a full Savings.com category URL.
- Offer attributes such as code, discount, and expires_at can return null when an entry represents a direct retailer promotion rather than a voucher code.
- For top site-wide deals across all categories, use [savings/list-hot-coupons](list-hot-coupons.md).
- Data comes from Savings.com coupons and promo codes and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/savings/list-category-coupons.json`](../../../catalog/models/savings/list-category-coupons.json) · Store page: https://www.sandbase.ai/model/savings/list-category-coupons
