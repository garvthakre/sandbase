# StockX Price Levels API: pricing, parameters and code examples

`stockx/get-price-levels` · data API · StockX · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/stockx.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=stockx%2Fget-price-levels#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Market depth for a product or one size variant.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=stockx%2Fget-price-levels#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=stockx%2Fget-price-levels#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "stockx/get-price-levels", "id": "019f14f1-e446-70d3-b6e6-ab3eda37e02e"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('stockx/get-price-levels', {'id': '019f14f1-e446-70d3-b6e6-ab3eda37e02e'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("stockx/get-price-levels", {
  "id": "019f14f1-e446-70d3-b6e6-ab3eda37e02e"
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
	result, err := c.Run(ctx, "stockx/get-price-levels", sandbase.Params{
		"id": "019f14f1-e446-70d3-b6e6-ab3eda37e02e",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/stockx/get-price-levels` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | Product urlKey (the slug in https://stockx.com/{urlKey}) or product UUID. Pattern: ^[a-z0-9][a-z0-9-]{1,199}$.  |
| `page` | number |  | 1-based page index.  |
| `limit` | number |  | Levels per page (the web app asks for 20).  |
| `country` | string |  | StockX market: US (prices in USD) or GB (prices in GBP). Other markets exist upstream but were not verified.  |
| `variant_id` | string |  | Size variant UUID from get_product; restricts the levels to that size. Pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$.  |
| `transaction_type` | string |  | Transaction type.  |

## Details

The StockX Get Price Levels API retrieves the active order book for a product or specific size variant, detailing open asks (sell offers) or bids (buy offers) along with order counts at each tier. It requires a product identifier (UUID or URL slug) and supports optional filters for transaction type, country market, and size variant UUID.

### Use cases

- Analyzing market depth and order concentration across different price points for a product.
- Evaluating supply liquidity for a specific shoe or apparel size prior to setting listing prices.
- Tracking open buy bids to identify immediate liquidity and calculate potential margins.
- Identifying how many units at each price level qualify for expedited StockX Flex fulfillment.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/stockx/get-price-levels" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "019f14f1-e446-70d3-b6e6-ab3eda37e02e"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | StockX market: US (prices in USD) or GB (prices in GBP). Other markets exist upstream but were not verified. |
| `id` | string | Yes | Product urlKey (the slug in https://stockx.com/{urlKey}) or product UUID. Pattern: ^[a-z0-9][a-z0-9-]{1,199}$. |
| `limit` | number | No | Levels per page (the web app asks for 20). |
| `page` | number | No | 1-based page index. |
| `transaction_type` | string | No | Transaction type. |
| `variant_id` | string | No | Size variant UUID from get_product; restricts the levels to that size. Pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "country": "US",
  "currency": "USD",
  "levels": [
    {
      "amount": 249,
      "available_for_flex": true,
      "count": 4,
      "size": "8",
      "variant_id": "019f14f2-199c-70dc-af3f-15b4ba10571e"
    }
  ],
  "limit": 20,
  "next_page": 2,
  "observed_at_ms": 1797262258740,
  "page": 1,
  "product_id": "019f14f1-e446-70d3-b6e6-ab3eda37e02e",
  "resolved_id": "019f14f1-e446-70d3-b6e6-ab3eda37e02e",
  "transaction_type": "ASK",
  "variant_id": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `country` | Two-letter market country code determining the regional catalog and currency (e.g., US). |
| `currency` | Three-letter ISO currency code corresponding to the price amounts (e.g., USD). |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the price level snapshot was taken. |
| `transaction_type` | Order book side displayed, either ASK for sell orders or BID for buy orders. |
| `levels[].amount` | The listing or bidding price at this specific order book level in the returned currency. |
| `levels[].count` | Number of open orders available at this exact price level and size. |
| `levels[].size` | The product size label associated with this price level. |
| `levels[].variant_id` | UUID identifying the specific product size variant. |
| `levels[].available_for_flex` | Boolean indicating whether items at this price level qualify for StockX Flex fulfillment. |
| `next_page` | 1-based index for the subsequent page of price levels, or null if on the final page. |

### Notes

- Pass a product UUID or URL slug in id; to limit results to one size, supply variant_id retrieved from [stockx/get-product](get-product.md).
- Set transaction_type to ASK for listing/sell depth or BID for offer/buy depth.
- Paginate using the page parameter and continue requesting while next_page is non-null.
- The country parameter defaults to US (pricing in USD), with GB supported for GBP pricing.
- Data comes from StockX and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/stockx/get-price-levels.json`](../../../catalog/models/stockx/get-price-levels.json) · Store page: https://www.sandbase.ai/model/stockx/get-price-levels
