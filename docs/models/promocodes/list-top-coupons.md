# Promocodes.com coupons and promo codes List Top Coupons API: pricing, parameters and code examples

`promocodes/list-top-coupons` · data API · Promocodes.com coupons and promo codes · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/promocodes-com-coupons-and-promo-codes.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=promocodes%2Flist-top-coupons#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For trending or popular promo codes without a specific store.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=promocodes%2Flist-top-coupons#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=promocodes%2Flist-top-coupons#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "promocodes/list-top-coupons"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('promocodes/list-top-coupons', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("promocodes/list-top-coupons", {});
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
	result, err := c.Run(ctx, "promocodes/list-top-coupons", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/promocodes/list-top-coupons` with the body above minus `model`.

## Details

This API returns curated top, featured, and trending promotional codes across various retail stores from Promocodes.com. Each entry includes the discount code, savings amount, store metadata, verification status, and homepage section placement. The endpoint requires no input parameters.

### Use cases

- Displaying trending and featured discount codes on an e-commerce deals homepage.
- Monitoring platform-exclusive and verified promo codes across major retailers.
- Surfacing high-value discount codes with explicit percentage or dollar savings.
- Discovering active merchant slugs to query store-specific coupon catalogs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/promocodes/list-top-coupons" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 111,
  "coupons": [
    {
      "code": "PCODES32",
      "copied_today": 1,
      "created_at": null,
      "description": "Promocodes.com Exclusive! Reveal this Dutch Pet promo code to receive 32% off your purchase.",
      "exclusions": null,
      "exclusive": true,
      "expires_at": "2026-12-31",
      "free_shipping": null,
      "id": 5410921,
      "savings": 32,
      "savings_is_range": false,
      "section": "featured",
      "starts_at": null,
      "store": {
        "id": 35434,
        "name": "Dutch Pet",
        "slug": "dutch-pet",
        "url": "https://www.promocodes.com/dutch-pet-coupons"
      },
      "title": "32% off Exclusive Code",
      "type": "code",
      "verified": true
    }
  ],
  "observed_at_ms": 1798473899672,
  "source_url": "https://www.promocodes.com/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of coupons returned in the response list. |
| `coupons[].code` | Alphanumeric promo code string submitted at checkout to redeem the offer. |
| `coupons[].description` | Full text summary of the deal and its redemption requirements. |
| `coupons[].savings` | Numeric discount value, representing either a flat amount or percentage off. |
| `coupons[].section` | Category rail where the coupon appears, such as 'featured'. |
| `coupons[].expires_at` | Expiration date of the offer in YYYY-MM-DD format, or null if no date is set. |
| `coupons[].exclusive` | Boolean indicating whether the promotion is exclusive to Promocodes.com. |
| `coupons[].verified` | Boolean indicating whether the coupon code has been validated as working. |
| `coupons[].store.name` | Display name of the merchant offering the promotion. |
| `coupons[].store.slug` | URL-friendly identifier for the merchant store. |

### Notes

- This endpoint takes an empty JSON object as the request body and does not support pagination or filtering parameters.
- Optional attributes like expires_at, exclusions, and free_shipping return null when details are not specified by the merchant.
- To search for coupons by a specific merchant rather than retrieving sitewide top deals, use [promocodes/search-stores](search-stores.md).
- Data comes from Promocodes.com coupons and promo codes and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/promocodes/list-top-coupons.json`](../../../catalog/models/promocodes/list-top-coupons.json) · Store page: https://www.sandbase.ai/model/promocodes/list-top-coupons
