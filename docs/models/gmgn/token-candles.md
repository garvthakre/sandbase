# GMGN Token Candles API: pricing, parameters and code examples

`gmgn/token-candles` · data API · GMGN · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gmgn.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gmgn%2Ftoken-candles#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Price or market-cap history of a token at 1s to 1d resolution.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Ftoken-candles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Ftoken-candles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gmgn/token-candles", "address_param": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gmgn/token-candles', {'address_param': '9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gmgn/token-candles", {
  "address_param": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump"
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
	result, err := c.Run(ctx, "gmgn/token-candles", sandbase.Params{
		"address_param": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gmgn/token-candles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `chain` | string |  | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol.  |
| `limit` | number |  | Number of candles.  |
| `metric` | string |  | price: USD price candles; market_cap: USD market-cap candles.  |
| `resolution` | string |  | Resolution.  |
| `address_param` | string | yes | Token contract/mint address on `chain`: base58 for sol/tron, 0x-prefixed hex for EVM chains. Pattern: ^(0x[0-9a-fA-F]{40}\|[1-9A-HJ-NP-Za-km-z]{32,44})$.  |

## Details

This API returns historical OHLCV candlestick data for a specific token based on either USD price or USD market capitalization. It requires a token contract address and accepts optional parameters for the blockchain network, resolution interval, metric type, and candle limit.

### Use cases

- Rendering interactive price and volume charts on trading dashboards.
- Backtesting automated trading strategies against historical multi-timeframe candle data.
- Monitoring historical market capitalization growth trends for recently launched tokens.
- Calculating volatility and momentum indicators across intervals ranging from one second to one day.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gmgn/token-candles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"address_param": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | Yes | Token contract/mint address on `chain`: base58 for sol/tron, 0x-prefixed hex for EVM chains. Pattern: ^(0x[0-9a-fA-F]{40}/[1-9A-HJ-NP-Za-km-z]{32,44})$. |
| `chain` | string | No | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol. |
| `limit` | number | No | Number of candles. |
| `metric` | string | No | price: USD price candles; market_cap: USD market-cap candles. |
| `resolution` | string | No | Resolution. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump",
  "candles": [
    {
      "amount": 150.61320899,
      "close": 0.064461153,
      "high": 0.06463811,
      "low": 0.064439446,
      "open": 0.064439446,
      "time_ms": 1798465260000,
      "volume": 9.73388736
    }
  ],
  "chain": "sol",
  "count": 100,
  "metric": "price",
  "observed_at_ms": 1798474560428,
  "resolution": "1m",
  "source_url": "https://gmgn.ai/sol/token/9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `address` | The token contract or mint address on the target blockchain. |
| `candles[].time_ms` | The start timestamp of the candle in Unix epoch milliseconds. |
| `candles[].open` | The opening USD price or market capitalization value for the interval. |
| `candles[].high` | The peak USD price or market capitalization value reached during the interval. |
| `candles[].low` | The lowest USD price or market capitalization value reached during the interval. |
| `candles[].close` | The closing USD price or market capitalization value for the interval. |
| `candles[].volume` | The total trade volume in USD transacted within the candle duration. |
| `candles[].amount` | The total quantity of base tokens transacted within the candle duration. |
| `metric` | The valuation metric applied to the candle values, indicating either price or market_cap. |
| `resolution` | The time duration represented by each candle, such as 1m. |

### Notes

- The address_param requires a base58 format string for Solana and Tron, or a 0x-prefixed 40-character hex string for EVM networks like Ethereum, Base, and BSC.
- Candles are returned in chronological order, with the oldest candle first and the newest candle last, up to the requested limit.
- Pair this endpoint with [gmgn/token-detail](token-detail.md) for liquidity and supply statistics, or [gmgn/token-trades](token-trades.md) for individual swap transactions.
- Data comes from GMGN and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gmgn/token-candles.json`](../../../catalog/models/gmgn/token-candles.json) · Store page: https://www.sandbase.ai/model/gmgn/token-candles
