# StockX Recent Sales API: pricing, parameters and code examples

`stockx/get-sales` · data API · StockX · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/stockx.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=stockx%2Fget-sales#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Recent sale prices for a product or one size.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=stockx%2Fget-sales#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=stockx%2Fget-sales#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "stockx/get-sales", "id": "air-jordan-1-retro-high-og-royal-2026"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('stockx/get-sales', {'id': 'air-jordan-1-retro-high-og-royal-2026'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("stockx/get-sales", {
  "id": "air-jordan-1-retro-high-og-royal-2026"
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
	result, err := c.Run(ctx, "stockx/get-sales", sandbase.Params{
		"id": "air-jordan-1-retro-high-og-royal-2026",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/stockx/get-sales` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | Product urlKey (the slug in https://stockx.com/{urlKey}) or product UUID. Pattern: ^[a-z0-9][a-z0-9-]{1,199}$.  |
| `first` | number |  | How many recent sales (the web app asks for 20).  |
| `country` | string |  | StockX market: US (prices in USD) or GB (prices in GBP). Other markets exist upstream but were not verified.  |
| `variant_id` | string |  | Size variant UUID from get_product; restricts the sales to that size. Pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$.  |

## Details

This API retrieves a list of the most recent verified completed transactions for a StockX item, including sale amounts, dates, and shoe or clothing sizes. It requires a product identifier—either a URL slug or a product UUID—and can optionally be filtered by a specific size variant UUID and regional market.

### Use cases

- Track real-time market value fluctuations for a specific sneaker or apparel item.
- Evaluate recent transaction prices across different size variants to determine size premiums.
- Display historical transaction feeds on secondary market analysis dashboards.
- Verify recent liquidity and sale volume for a product before making an inventory purchase.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/stockx/get-sales" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "air-jordan-1-retro-high-og-royal-2026"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | StockX market: US (prices in USD) or GB (prices in GBP). Other markets exist upstream but were not verified. |
| `first` | number | No | How many recent sales (the web app asks for 20). |
| `id` | string | Yes | Product urlKey (the slug in https://stockx.com/{urlKey}) or product UUID. Pattern: ^[a-z0-9][a-z0-9-]{1,199}$. |
| `variant_id` | string | No | Size variant UUID from get_product; restricts the sales to that size. Pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "country": "US",
  "currency": "USD",
  "first": 20,
  "observed_at_ms": 1797262259702,
  "product_id": "air-jordan-1-retro-high-og-royal-2026",
  "resolved_id": "019c8c79-5b21-75a2-adb2-591768ff9b7c",
  "sales": [
    {
      "amount": 110,
      "created_at": "2026-12-14T14:12:17.493Z",
      "cursor": "MjAyNi0xMi0xNCAxNDoxMjoxNw==",
      "order_type": "STANDARD",
      "same_fees": false,
      "size": "12",
      "variant_id": "019c8c7c-35a7-7835-8df2-193207c2c1a2"
    }
  ],
  "variant_id": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of sales records included in this response. |
| `currency` | The three-letter currency code corresponding to the requested market, such as USD or GBP. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the sales snapshot was retrieved. |
| `resolved_id` | The canonical internal UUID of the product. |
| `sales[].amount` | The final sale price of the item in the specified currency unit. |
| `sales[].created_at` | The ISO 8601 timestamp representing the date and time when the transaction took place. |
| `sales[].order_type` | The fulfillment or execution type of the order, such as STANDARD. |
| `sales[].size` | The specific product size that was sold. |
| `sales[].variant_id` | The unique UUID associated with the specific size variant of the item. |

### Notes

- You can retrieve product identifiers or size-specific `variant_id` values using [stockx/get-product](get-product.md).
- The endpoint only exposes the most recent batch of sales up to the `first` parameter limit; there is no cursor support to paginate through older historical transactions.
- Market country options determine the returned currency, currently supporting US (USD) and GB (GBP).
- Data comes from StockX and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/stockx/get-sales.json`](../../../catalog/models/stockx/get-sales.json) · Store page: https://www.sandbase.ai/model/stockx/get-sales
