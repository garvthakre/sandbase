# Kaspi.kz marketplace Merchant API: pricing, parameters and code examples

`kaspi-kz/merchant` · data API · Kaspi.kz marketplace · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kaspi-kz-marketplace.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kaspi-kz%2Fmerchant#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Check who a seller from `offers` or `search_products` is and how Kaspi rates them.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kaspi-kz%2Fmerchant#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kaspi-kz%2Fmerchant#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kaspi-kz/merchant", "merchant_id": "12258010"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kaspi-kz/merchant', {'merchant_id': '12258010'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kaspi-kz/merchant", {
  "merchant_id": "12258010"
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
	result, err := c.Run(ctx, "kaspi-kz/merchant", sandbase.Params{
		"merchant_id": "12258010",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kaspi-kz/merchant` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `merchant_id` | string | yes | Kaspi merchant id: numeric (12258010) or alphanumeric (Krepyzh). Pattern: ^[A-Za-z0-9_.-]{1,64}$.  |

## Details

This API retrieves detailed seller profile information and operational quality metrics for a merchant on Kaspi.kz. It requires a single `merchant_id`, which can be numeric or alphanumeric. The response contains registration details, legal address, contact schedule, sales volume tier, and fulfillment metrics including cancellation and late delivery rates.

### Use cases

- Verify the legal entity name and registered physical address of a marketplace seller.
- Evaluate vendor fulfillment reliability using Kaspi cancellation, return, and late-delivery percentages.
- Display merchant operating hours, logo, review counts, and store rating next to product listings.
- Audit seller status and quality grade changes over time across marketplace competitors.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kaspi-kz/merchant" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"merchant_id": "12258010"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `merchant_id` | string | Yes | Kaspi merchant id: numeric (12258010) or alphanumeric (Krepyzh). Pattern: ^[A-Za-z0-9_.-]{1,64}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "active": true,
  "country": "KZ",
  "created_at": "2022-05-06T01:35:01.438",
  "legal_address": "Казахстан, Атырауская область, Атырау Г.А., Атырау, МИКРОРАЙОН АВАНГАРД-4, 4А, 69",
  "logo_url": "https://resources.cdn-kaspi.kz/img/cnt/mc/l/36062d50-d56b-412e-90c0-406dde4f361b/logo?format=merchant_logo",
  "merchant_id": "12258010",
  "name": "Ресанта Атырау",
  "observed_at_ms": 1798473997964,
  "opening_hours": [
    {
      "closes": "19:00",
      "opens": "09:00",
      "weekday": 1
    }
  ],
  "quality": {
    "cancelled_percentage": 7.69,
    "late_delivery_percentage": 0,
    "novice": false,
    "orders_segment": "1000",
    "rating_percentage": 3,
    "returned_percentage": 10,
    "score": 3,
    "state": "TERRIBLE"
  },
  "rating": 4.8,
  "reviews_count": 6,
  "sales_count": 1000,
  "url": "https://kaspi.kz/shop/m/12258010/products"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `merchant_id` | Unique Kaspi merchant identifier as provided in the request. |
| `created_at` | Account registration timestamp in ISO 8601 format. |
| `legal_address` | Full legal address registered for the merchant entity. |
| `opening_hours[].weekday` | Day of the week for the specified business hours, represented as an integer where 1 is Monday. |
| `quality.cancelled_percentage` | Share of total orders cancelled by the merchant, expressed as a percentage. |
| `quality.late_delivery_percentage` | Share of orders delivered after the promised deadline, expressed as a percentage. |
| `quality.state` | Kaspi quality tier evaluation assigned to the seller, such as TERRIBLE. |
| `rating` | Average buyer rating on a 5-point scale. |
| `sales_count` | Total completed orders milestone segment achieved by the merchant. |

### Notes

- The `merchant_id` parameter accepts alphanumeric and numeric strings matching the pattern `^[A-Za-z0-9_.-]{1,64}$`.
- Invalid or unregistered merchant identifiers return a not_found error response.
- Merchant IDs can be extracted from seller offer lists via [kaspi-kz/offers](offers.md) or [kaspi-kz/search-products](search-products.md).
- Data comes from Kaspi.kz marketplace and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kaspi-kz/merchant.json`](../../../catalog/models/kaspi-kz/merchant.json) · Store page: https://www.sandbase.ai/model/kaspi-kz/merchant
