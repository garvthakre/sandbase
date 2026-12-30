# hotukdeals Merchant Vouchers API: pricing, parameters and code examples

`hotukdeals/merchant-vouchers` · data API · hotukdeals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hotukdeals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hotukdeals%2Fmerchant-vouchers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For UK discount codes, promo codes or voucher codes at one store (amazon-uk, boots.com, currys.co.uk, deliveroo.co.uk).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hotukdeals%2Fmerchant-vouchers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hotukdeals%2Fmerchant-vouchers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hotukdeals/merchant-vouchers", "merchant": "boots.com"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hotukdeals/merchant-vouchers', {'merchant': 'boots.com'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hotukdeals/merchant-vouchers", {
  "merchant": "boots.com"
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
	result, err := c.Run(ctx, "hotukdeals/merchant-vouchers", sandbase.Params{
		"merchant": "boots.com",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hotukdeals/merchant-vouchers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A hotukdeals.com/vouchers/<slug> URL.  |
| `merchant` | string |  | Voucher page slug as in /vouchers/<slug>: usually the store domain (boots.com, currys.co.uk), sometimes a name (amazon-uk, argos). Pattern: ^[A-Za-z0-9][A-Za-z0-9.-]*$.  |

## Details

This API returns all active voucher codes, promotional terms, and discount offers for a specific UK merchant listed on hotukdeals. It requires either a merchant slug (such as a domain like boots.com) or a full hotukdeals voucher URL.

### Use cases

- Retrieve active checkout coupon codes and terms for a specific UK retailer.
- Verify whether a discount code is active, recently used, and validated by editors.
- Filter out deals that require voucher codes versus deals with automatic discounts.
- Track the volume of active and expired promotions available for a merchant.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hotukdeals/merchant-vouchers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"merchant": "boots.com"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `merchant` | string | No | Voucher page slug as in /vouchers/<slug>: usually the store domain (boots.com, currys.co.uk), sometimes a name (amazon-uk, argos). Pattern: ^[A-Za-z0-9][A-Za-z0-9.-]*$. |
| `url` | string | No | A hotukdeals.com/vouchers/<slug> URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "active_count": 23,
  "code_count": 13,
  "count": 23,
  "expired_count": 3193,
  "merchant": {
    "name": "Boots",
    "slug": "boots.com",
    "url": "https://www.hotukdeals.com/vouchers/boots.com"
  },
  "observed_at_ms": 1798478598217,
  "offers": [
    {
      "code": "BABY15",
      "description": null,
      "discount": "15% OFF",
      "editors_pick": false,
      "evergreen": false,
      "exclusive": false,
      "expires_at": "2027-01-04T23:59:59.000Z",
      "last_used_at": "2026-12-28T16:57:04.893Z",
      "offer_id": "90cd8b1c-a492-4999-a073-168a8aa7224d",
      "starts_at": "2026-12-22T00:01:42.000Z",
      "terms": "This code allows all customers to get an uncapped 15% discount on select Baby items at Boots. Qualifying products found on the code's promotional page. Minim...",
      "title": "Enjoy 15% off when you spend £40 on baby using this Boots discount code",
      "type": "code",
      "verified": true,
      "verified_at": "2026-12-22T11:25:02.611Z"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `active_count` | Total count of active promotions currently listed for the merchant. |
| `code_count` | Number of active promotions that require entering a coupon code. |
| `expired_count` | Total number of historical, expired offers on record for the merchant. |
| `merchant.slug` | The URL slug identifier for the merchant, typically its domain name. |
| `offers[].code` | The coupon code string to apply at checkout, or null if no code is required. |
| `offers[].discount` | Headline discount string, such as a percentage or currency savings amount. |
| `offers[].expires_at` | ISO 8601 UTC timestamp indicating when the offer ends. |
| `offers[].last_used_at` | ISO 8601 UTC timestamp showing when the offer was last used. |
| `offers[].terms` | Restrictions, minimum spend rules, and qualification conditions for the deal. |
| `offers[].verified` | Boolean indicating whether the offer has been confirmed working by platform moderators. |

### Notes

- Pass either `merchant` (the slug, typically the retailer's domain) or `url` (the full voucher page link).
- Offers with no required promo code return `null` for `code` and have a corresponding discount or promotion type.
- For community-submitted bargain threads rather than store voucher pages, use [hotukdeals/list-deals](list-deals.md) or [hotukdeals/search-deals](search-deals.md).
- Data comes from hotukdeals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hotukdeals/merchant-vouchers.json`](../../../catalog/models/hotukdeals/merchant-vouchers.json) · Store page: https://www.sandbase.ai/model/hotukdeals/merchant-vouchers
