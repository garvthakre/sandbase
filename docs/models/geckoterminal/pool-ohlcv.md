# GeckoTerminal Pool OHLCV API: pricing, parameters and code examples

`geckoterminal/pool-ohlcv` · data API · GeckoTerminal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/geckoterminal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=geckoterminal%2Fpool-ohlcv#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull historical OHLCV candlestick data for DEX pools using network, pool address, and timeframe. Return candles denominated in USD or quote tokens.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=geckoterminal%2Fpool-ohlcv#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=geckoterminal%2Fpool-ohlcv#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "geckoterminal/pool-ohlcv", "network": "solana", "pool_address": "Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp", "timeframe": "minute"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('geckoterminal/pool-ohlcv', {'network': 'solana', 'pool_address': 'Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp', 'timeframe': 'minute'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("geckoterminal/pool-ohlcv", {
  "network": "solana",
  "pool_address": "Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp",
  "timeframe": "minute"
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
	result, err := c.Run(ctx, "geckoterminal/pool-ohlcv", sandbase.Params{
		"network": "solana",
		"pool_address": "Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp",
		"timeframe": "minute",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/geckoterminal/pool-ohlcv` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Candles per call (max 1000).  |
| `network` | string | yes | GeckoTerminal network id, e.g. `solana`, `eth`, `base`, `bsc` (see list_networks). Pattern: ^[A-Za-z0-9_-]+$.  |
| `currency` | string |  | Price currency: `usd` (default) or `token` (the quote token).  |
| `aggregate` | number |  | Candle width in timeframe units: minute 1\|5\|15, hour 1\|4\|12, day 1.  |
| `timeframe` | string | yes | Candle timeframe.  |
| `token_param` | string |  | Which side to chart: `base` (default), `quote`, or a token address in the pool. Pattern: ^[A-Za-z0-9_.:-]+$.  |
| `pool_address` | string | yes | Pool address (bare or `{network}_{address}`). Pattern: ^[A-Za-z0-9_.:-]+$.  |
| `before_timestamp` | number |  | Return candles strictly before this Unix timestamp (seconds); take it from the previous page's `next_before_timestamp`. Omit for the latest candles.  |
| `include_empty_intervals` | boolean |  | Emit zero-trade intervals too.  |

## Details

Returns historical OHLCV (open, high, low, close, volume) candlestick data for a specified decentralized exchange pool. It requires a network identifier, pool address, and timeframe interval such as minute, hour, or day. Candles can be denominated in USD or the quote token and are returned sorted newest first.

### Use cases

- Rendering interactive price and volume charts across custom time intervals for decentralized trading pairs.
- Backtesting trading strategies against historical multi-resolution price and volume intervals.
- Auditing past price spikes and extreme liquidity movements during specific market events.
- Paginating backwards through months of minute-level pool data to build continuous historical datasets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/geckoterminal/pool-ohlcv" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"network": "solana", "pool_address": "Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp", "timeframe": "minute"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `aggregate` | number | No | Candle width in timeframe units: minute 1/5/15, hour 1/4/12, day 1. |
| `before_timestamp` | number | No | Return candles strictly before this Unix timestamp (seconds); take it from the previous page's `next_before_timestamp`. Omit for the latest candles. |
| `currency` | string | No | Price currency: `usd` (default) or `token` (the quote token). |
| `include_empty_intervals` | boolean | No | Emit zero-trade intervals too. |
| `limit` | number | No | Candles per call (max 1000). |
| `network` | string | Yes | GeckoTerminal network id, e.g. `solana`, `eth`, `base`, `bsc` (see list_networks). Pattern: ^[A-Za-z0-9_-]+$. |
| `pool_address` | string | Yes | Pool address (bare or `{network}_{address}`). Pattern: ^[A-Za-z0-9_.:-]+$. |
| `timeframe` | string | Yes | Candle timeframe. |
| `token_param` | string | No | Which side to chart: `base` (default), `quote`, or a token address in the pool. Pattern: ^[A-Za-z0-9_.:-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "aggregate": 1,
  "base": {
    "address": "Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk",
    "coingecko_coin_id": "useless-3",
    "name": "USELESS COIN",
    "symbol": "USELESS"
  },
  "before_timestamp": null,
  "candles": [
    {
      "close": 0.1137177111588386,
      "high": 0.1137177111588386,
      "low": 0.1129652829840022,
      "open": 0.1129652829840022,
      "timestamp": 1798477380,
      "volume": 1628.2283957499424
    }
  ],
  "count": 100,
  "currency": "usd",
  "limit": 100,
  "network": "solana",
  "newest_timestamp": 1798477380,
  "next_before_timestamp": 1798467300,
  "observed_at_ms": 1798477749080,
  "oldest_timestamp": 1798467300,
  "pool_address": "Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp",
  "quote": {
    "address": "So11111111111111111111111111111111111111112",
    "coingecko_coin_id": "wrapped-solana",
    "name": "Wrapped SOL",
    "symbol": "SOL"
  },
  "source_url": "https://api.geckoterminal.com/api/v2/networks/solana/pools/Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp/ohlcv/minute?aggregate=1&limit=100&currency=usd",
  "timeframe": "minute",
  "token": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `candles[].timestamp` | Unix timestamp in seconds marking the start of the candlestick interval. |
| `candles[].open` | Opening price of the token during the interval, priced in USD or the quote token. |
| `candles[].high` | Highest recorded price of the token within the candlestick interval. |
| `candles[].low` | Lowest recorded price of the token within the candlestick interval. |
| `candles[].close` | Closing price of the token at the end of the interval. |
| `candles[].volume` | Total trading volume transacted during the interval, measured in USD or the quote token. |
| `next_before_timestamp` | Unix timestamp in seconds of the oldest returned candle, used as the before_timestamp parameter to fetch the next page. |
| `base.symbol` | Trading ticker symbol of the pool's base asset. |
| `quote.symbol` | Trading ticker symbol of the pool's quote asset. |

### Notes

- Valid `aggregate` candle intervals are 1, 5, or 15 for minute timeframes; 1, 4, or 12 for hour timeframes; and 1 for day timeframes.
- Pagination walks backward in time: pass the returned `next_before_timestamp` value into `before_timestamp` on the subsequent request.
- Up to 1000 candles are returned per call, with candles sorted in reverse chronological order (newest first).
- Pool addresses and network IDs can be verified using [geckoterminal/list-networks](list-networks.md) and [geckoterminal/pool](pool.md).
- Data comes from GeckoTerminal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/geckoterminal/pool-ohlcv.json`](../../../catalog/models/geckoterminal/pool-ohlcv.json) · Store page: https://www.sandbase.ai/model/geckoterminal/pool-ohlcv
