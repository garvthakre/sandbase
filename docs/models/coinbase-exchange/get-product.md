# Coinbase Exchange Product Details API: pricing, parameters and code examples

`coinbase-exchange/get-product` · data API · Coinbase Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coinbase-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coinbase-exchange%2Fget-product#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Validate a product id or read its tick sizes before interpreting prices and sizes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coinbase-exchange%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coinbase-exchange%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coinbase-exchange/get-product", "product_id": "BTC-USD"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coinbase-exchange/get-product', {'product_id': 'BTC-USD'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coinbase-exchange/get-product", {
  "product_id": "BTC-USD"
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
	result, err := c.Run(ctx, "coinbase-exchange/get-product", sandbase.Params{
		"product_id": "BTC-USD",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coinbase-exchange/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `product_id` | string | yes | Trading pair id `BASE-QUOTE` as listed by `list_products`, e.g. `BTC-USD`, `USELESS-USD`. Case-insensitive; the canonical upper-case id is returned. Pattern: ^[A-Za-z0-9]{1,20}-[A-Za-z0-9]{1,20}$.  |

## Details

This API returns the configuration and trading rules for a single exchange trading pair, including base and quote currencies, minimum order sizes, and price tick increments. It requires a single trading pair identifier formatted as base-quote currency symbols.

### Use cases

- Verify base and quote tick increments before sizing and submitting limit orders.
- Confirm whether a trading pair is active and accepting trades prior to sending execution requests.
- Read the minimum required order funds before placing market purchase orders.
- Detect special order state requirements such as limit-only, post-only, or cancel-only modes during maintenance windows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coinbase-exchange/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": "BTC-USD"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_id` | string | Yes | Trading pair id `BASE-QUOTE` as listed by `list_products`, e.g. `BTC-USD`, `USELESS-USD`. Case-insensitive; the canonical upper-case id is returned. Pattern: ^[A-Za-z0-9]{1,20}-[A-Za-z0-9]{1,20}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "auction_mode": false,
  "base_currency": "BTC",
  "base_increment": "0.00000001",
  "cancel_only": false,
  "display_name": "BTC-USD",
  "fx_stablecoin": false,
  "high_bid_limit_percentage": null,
  "id": "BTC-USD",
  "limit_only": false,
  "margin_enabled": false,
  "max_slippage_percentage": "0.02000000",
  "min_market_funds": "1",
  "observed_at_ms": 1797263030734,
  "post_only": false,
  "quote_currency": "USD",
  "quote_increment": "0.01",
  "source_url": "https://api.exchange.coinbase.com/products/BTC-USD",
  "status": "online",
  "status_message": null,
  "trading_disabled": false,
  "url": "https://api.exchange.coinbase.com/products/BTC-USD"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Canonical uppercase trading pair identifier formatted as base currency dash quote currency. |
| `base_currency` | Asset code of the underlying currency being bought or sold. |
| `quote_currency` | Asset code of the denomination currency used to value the base asset. |
| `base_increment` | Smallest allowable order size increment for the base currency, expressed as a decimal string. |
| `quote_increment` | Smallest allowable price change increment for the quote currency, expressed as a decimal string. |
| `min_market_funds` | Minimum allowed order value in quote currency units required to place a market order. |
| `status` | Operational state of the trading pair, such as online or offline. |
| `trading_disabled` | Boolean indicator that is true if all trading on this market is currently suspended. |

### Notes

- The `product_id` parameter is case-insensitive, but must match the pattern `^[A-Za-z0-9]{1,20}-[A-Za-z0-9]{1,20}$`.
- Invalid or non-existent trading pair IDs return a `not_found` error response.
- To view every trading pair currently supported by the exchange, use [coinbase-exchange/list-products](list-products.md).
- Once tick precision is validated, live market pricing can be fetched using [coinbase-exchange/get-ticker](get-ticker.md).
- Data comes from Coinbase Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coinbase-exchange/get-product.json`](../../../catalog/models/coinbase-exchange/get-product.json) · Store page: https://www.sandbase.ai/model/coinbase-exchange/get-product
