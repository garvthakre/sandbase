# mydealz Merchant Vouchers API: pricing, parameters and code examples

`mydealz-de/merchant-vouchers` · data API · mydealz · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mydealz.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mydealz-de%2Fmerchant-vouchers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For German Gutscheincodes, Rabattcodes or promo codes at one store (amazon-de, otto-de, zalando-de, wolt.com).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mydealz-de%2Fmerchant-vouchers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mydealz-de%2Fmerchant-vouchers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mydealz-de/merchant-vouchers", "merchant": "otto-de"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mydealz-de/merchant-vouchers', {'merchant': 'otto-de'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mydealz-de/merchant-vouchers", {
  "merchant": "otto-de"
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
	result, err := c.Run(ctx, "mydealz-de/merchant-vouchers", sandbase.Params{
		"merchant": "otto-de",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mydealz-de/merchant-vouchers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A mydealz.de/gutscheine/<slug> URL.  |
| `merchant` | string |  | Gutschein page slug as in /gutscheine/<slug>: usually the store domain with a hyphen (otto-de, zalando-de), sometimes the domain itself (wolt.com, temu.com). Pattern: ^[A-Za-z0-9][A-Za-z0-9.-]*$.  |

## Details

This API retrieves active vouchers, discount codes, and promotion details from a specified mydealz merchant voucher page. It accepts either a merchant slug identifier or a direct mydealz voucher page URL.

### Use cases

- Check for available coupon codes and discounts before finalizing an online checkout at a German store.
- Track ongoing merchant promotions and discount percentages across specific German retailers.
- Display verified merchant voucher codes and activation requirements in shopping comparison tools.
- Monitor voucher expiration dates and usage terms for affiliate or deal aggregation platforms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mydealz-de/merchant-vouchers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"merchant": "otto-de"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `merchant` | string | No | Gutschein page slug as in /gutscheine/<slug>: usually the store domain with a hyphen (otto-de, zalando-de), sometimes the domain itself (wolt.com, temu.com). Pattern: ^[A-Za-z0-9][A-Za-z0-9.-]*$. |
| `url` | string | No | A mydealz.de/gutscheine/<slug> URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "active_count": 17,
  "code_count": 1,
  "count": 17,
  "expired_count": 1232,
  "merchant": {
    "name": "OTTO",
    "slug": "otto-de",
    "url": "https://www.mydealz.de/gutscheine/otto-de"
  },
  "observed_at_ms": 1798478564650,
  "offers": [
    {
      "code": null,
      "code_note": "Coupon auf der Seite aktivieren",
      "description": null,
      "discount": "20% Sparen",
      "editors_pick": false,
      "evergreen": false,
      "exclusive": false,
      "expires_at": "2027-01-03T22:59:59.000Z",
      "last_used_at": "2026-12-28T17:02:14.868Z",
      "offer_id": "25baa510-ce61-4c68-8b42-4164cc6a4edc",
      "starts_at": "2026-12-21T23:01:55.000Z",
      "terms": "Gilt für OTTO Up Mitglieder. Pro Artikel kann nur ein Rabatt berücksichtigt werden. Wenn für einen Artikel mehrere Rabatte verfügbar sind, wird automatisch d...",
      "title": "Mind. 20% auf Wohnen mit diesem OTTO Rabattcode",
      "type": "code",
      "verified": true,
      "verified_at": "2026-12-22T09:50:22.198Z"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `active_count` | Total number of currently active vouchers and offers listed for the merchant. |
| `expired_count` | Total count of past vouchers for this merchant that are no longer valid. |
| `merchant.slug` | The URL slug identifier for the merchant on mydealz. |
| `offers[].code` | The coupon code string required at checkout, or null if no code is needed or activation instructions apply. |
| `offers[].code_note` | Instructions for activating or obtaining the discount when a static text code is not directly provided. |
| `offers[].discount` | The primary headline saving or discount value (e.g., percentage or currency amount). |
| `offers[].terms` | The terms, restrictions, and eligibility conditions associated with the offer. |
| `offers[].verified` | Boolean flag indicating whether the voucher has been verified as working. |
| `offers[].expires_at` | The expiration timestamp for the offer in ISO 8601 UTC format. |
| `offers[].last_used_at` | ISO 8601 UTC timestamp recording when a user last triggered or accessed the offer. |

### Notes

- Pass either the `merchant` slug (such as `otto-de` or `wolt.com`) or the full `url` pointing to a `/gutscheine/<slug>` path.
- Offers where `code` is null often contain operational instructions in `code_note`, such as on-page coupon activations.
- To search general user-submitted product deals instead of store-level voucher pages, use [mydealz-de/search-deals](search-deals.md).
- Data comes from mydealz and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mydealz-de/merchant-vouchers.json`](../../../catalog/models/mydealz-de/merchant-vouchers.json) · Store page: https://www.sandbase.ai/model/mydealz-de/merchant-vouchers
