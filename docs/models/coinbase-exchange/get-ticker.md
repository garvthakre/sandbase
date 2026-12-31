# Coinbase Exchange Product Ticker API: pricing, parameters and code examples

`coinbase-exchange/get-ticker` · data API · Coinbase Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coinbase-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coinbase-exchange%2Fget-ticker#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Current price and 24h range of a pair; poll it instead of the order book when you only need best bid/ask.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coinbase-exchange%2Fget-ticker#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coinbase-exchange%2Fget-ticker#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coinbase-exchange/get-ticker", "product_id": "BTC-USD"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coinbase-exchange/get-ticker', {'product_id': 'BTC-USD'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coinbase-exchange/get-ticker", {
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
	result, err := c.Run(ctx, "coinbase-exchange/get-ticker", sandbase.Params{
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

Same call via the path form: `POST /v1/api/coinbase-exchange/get-ticker` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `product_id` | string | yes | Trading pair id `BASE-QUOTE` as listed by `list_products`, e.g. `BTC-USD`, `USELESS-USD`. Case-insensitive; the canonical upper-case id is returned. Pattern: ^[A-Za-z0-9]{1,20}-[A-Za-z0-9]{1,20}$.  |

## Details

This endpoint returns a market snapshot and historical statistics for a single trading pair, including the last executed trade, best bid and ask prices, and rolling 24-hour and 30-day metrics. It requires a `product_id` parameter specifying the trading pair, such as `BTC-USD`.

### Use cases

- Checking current best bid and ask quotes without fetching the full order book.
- Displaying the latest trade price and transaction timestamp on a market ticker UI.
- Monitoring 24-hour high and low price ranges to track daily market volatility.
- Tracking 30-day cumulative trading volumes for market liquidity comparisons.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coinbase-exchange/get-ticker" \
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
  "ask": "47193.42",
  "bid": "47193.41",
  "observed_at_ms": 1797263032711,
  "price": "47193.42",
  "product_id": "BTC-USD",
  "rfq_volume": "37.730579",
  "size": "0.00000275",
  "source_url": "https://api.exchange.coinbase.com/products/BTC-USD/ticker",
  "stats": {
    "high": "48126.32",
    "last": "47136.25",
    "low": "46564.96",
    "open": "47828.94",
    "rfq_volume_24hour": "37.730579",
    "rfq_volume_30day": "16253.476144",
    "volume": "7082.39358221",
    "volume_30day": "588143.48148288"
  },
  "stats_url": "https://api.exchange.coinbase.com/products/BTC-USD/stats",
  "time": "2026-12-14T15:43:52.133479696Z",
  "trade_id": 1185704904,
  "volume": "7093.57678089"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `price` | Price of the latest trade execution represented as a decimal string in the quote currency. |
| `size` | Quantity executed in the latest trade represented as a decimal string in the base currency. |
| `bid` | Highest current buy order price on the order book as a decimal string in the quote currency. |
| `ask` | Lowest current sell order price on the order book as a decimal string in the quote currency. |
| `time` | Timestamp of the latest executed trade formatted as an ISO 8601 UTC string. |
| `trade_id` | Unique integer identifier for the latest executed trade. |
| `stats.high` | Highest price reached during the rolling 24-hour window as a decimal string in the quote currency. |
| `stats.low` | Lowest price reached during the rolling 24-hour window as a decimal string in the quote currency. |
| `stats.volume` | Total trading volume executed during the rolling 24-hour window in base currency units. |
| `stats.volume_30day` | Total trading volume executed over the past 30 days in base currency units. |

### Notes

- The `product_id` parameter is case-insensitive and requires standard `BASE-QUOTE` notation, matching product IDs available from [coinbase-exchange/list-products](list-products.md).
- All monetary quantities, prices, and volumes are returned as strings to prevent floating-point precision loss.
- If you need market depth beyond the top bid and ask prices, use [coinbase-exchange/get-order-book](get-order-book.md).
- Data comes from Coinbase Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coinbase-exchange/get-ticker.json`](../../../catalog/models/coinbase-exchange/get-ticker.json) · Store page: https://www.sandbase.ai/model/coinbase-exchange/get-ticker
