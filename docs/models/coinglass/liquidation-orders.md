# Coinglass Liquidation Orders API: pricing, parameters and code examples

`coinglass/liquidation-orders` · data API · Coinglass · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coinglass.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coinglass%2Fliquidation-orders#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Recent large liquidations for a coin or exchange.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coinglass%2Fliquidation-orders#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coinglass%2Fliquidation-orders#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coinglass/liquidation-orders"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coinglass/liquidation-orders', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coinglass/liquidation-orders", {});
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
	result, err := c.Run(ctx, "coinglass/liquidation-orders", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coinglass/liquidation-orders` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `symbol` | string |  | Coin ticker; omit for all coins. Pattern: ^[A-Za-z0-9._-]{1,20}$.  |
| `exchange` | string |  | Exchange display name, e.g. `Binance`; omit for all exchanges. Pattern: ^[A-Za-z0-9. _-]{1,40}$.  |
| `page_size` | number |  | Page size.  |
| `min_vol_usd` | number |  | Only orders at or above this USD size.  |

## Details

This API returns a stream of individual cryptocurrency futures liquidation orders, ordered from newest to oldest. Requests can return global market liquidations or be filtered by exchange name, coin ticker, and minimum order size in USD. Results are paginated using page numbers and page size limits.

### Use cases

- Detecting large liquidation events above a set USD threshold in real time.
- Tracking liquidation cascades for a specific coin across all supported exchanges.
- Monitoring exchange-specific margin liquidations during periods of high volatility.
- Correlating individual forced liquidations with sudden price drops or spikes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coinglass/liquidation-orders" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `exchange` | string | No | Exchange display name, e.g. `Binance`; omit for all exchanges. Pattern: ^[A-Za-z0-9. _-]{1,40}$. |
| `min_vol_usd` | number | No | Only orders at or above this USD size. |
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |
| `symbol` | string | No | Coin ticker; omit for all coins. Pattern: ^[A-Za-z0-9._-]{1,20}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "has_next_page": true,
  "next_page": 2,
  "observed_at_ms": 1798474650594,
  "orders": [
    {
      "amount": 0.0793,
      "exchange": "Bitget",
      "instrument_id": "BTCUSDT_UMCBL",
      "price": 48314.4,
      "quote_currency": "USDT",
      "side": 1,
      "symbol": "BTC",
      "time_ms": 1798474612352,
      "vol_usd": 3831.33192
    }
  ],
  "page": 1,
  "page_size": 50
}
```

### Response fields

| Field | Meaning |
|---|---|
| `has_next_page` | Boolean indicating whether more liquidation records are available on subsequent pages. |
| `observed_at_ms` | Unix timestamp in milliseconds when the liquidation feed snapshot was captured. |
| `orders[].exchange` | Display name of the derivatives exchange where the liquidation occurred. |
| `orders[].instrument_id` | Exchange-specific contract identifier or trading pair symbol. |
| `orders[].symbol` | Base coin ticker of the liquidated contract, such as BTC. |
| `orders[].side` | Numeric code representing the side of the liquidated order. |
| `orders[].price` | Execution price at which the liquidation order was filled. |
| `orders[].amount` | Quantity of the base cryptocurrency liquidated in the order. |
| `orders[].vol_usd` | Notional value of the liquidated order in USD. |
| `orders[].time_ms` | Unix timestamp in milliseconds when the liquidation order was executed. |

### Notes

- Pagination is controlled by `page` and `page_size`; the API does not provide a total count, so check `has_next_page` to determine if more orders exist.
- Filter orders by setting `min_vol_usd` to exclude small liquidations, or specify `symbol` and `exchange` to target a single asset or platform.
- To view aggregate historical liquidation volumes by time interval rather than individual order events, use [coinglass/liquidation-history](liquidation-history.md).
- Data comes from Coinglass and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coinglass/liquidation-orders.json`](../../../catalog/models/coinglass/liquidation-orders.json) · Store page: https://www.sandbase.ai/model/coinglass/liquidation-orders
