# Bybit Klines API: pricing, parameters and code examples

`bybit/klines` · data API · Bybit · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bybit.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bybit%2Fklines#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Price history for a derivatives symbol.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bybit%2Fklines#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bybit%2Fklines#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bybit/klines", "symbol": "SOXLUSDT"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bybit/klines', {'symbol': 'SOXLUSDT'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bybit/klines", {
  "symbol": "SOXLUSDT"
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
	result, err := c.Run(ctx, "bybit/klines", sandbase.Params{
		"symbol": "SOXLUSDT",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bybit/klines` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `to` | number |  | Window end, unix seconds (default: now).  |
| `from` | number |  | Window start, unix seconds (default: 200 bars before `to`).  |
| `kind` | string |  | Kind.  |
| `symbol` | string | yes | Bybit derivatives symbol name as the site states it, e.g. KORUUSDT, SOXLUSDT, BTCUSDT (USDT perpetual), BTCPERP (USDC perpetual), BTCUSD (inverse). Pattern: ^[A-Z0-9]{2,30}$.  |
| `resolution` | string |  | Bar size in minutes, or D/W/M.  |

## Details

This API returns historical candlestick (OHLCV) data for a single Bybit derivatives contract. It requires a contract symbol and can return traded market candles, mark prices, or index prices at a specified resolution over a unix timestamp range. By default, it returns the last 200 bars ending at the current time.

### Use cases

- Backtesting algorithmic trading strategies against historical derivatives price action.
- Displaying interactive charting candles with volume and turnover for perpetual contracts.
- Comparing traded market close prices against mark or index price series to track basis spreads.
- Calculating historical volatility and technical indicators on custom timeframe resolutions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bybit/klines" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "SOXLUSDT"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `from` | number | No | Window start, unix seconds (default: 200 bars before `to`). |
| `kind` | string | No | Kind. |
| `resolution` | string | No | Bar size in minutes, or D/W/M. |
| `symbol` | string | Yes | Bybit derivatives symbol name as the site states it, e.g. KORUUSDT, SOXLUSDT, BTCUSDT (USDT perpetual), BTCPERP (USDC perpetual), BTCUSD (inverse). Pattern: ^[A-Z0-9]{2,30}$. |
| `to` | number | No | Window end, unix seconds (default: now). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 200,
  "from": 1797754645,
  "kind": "market",
  "klines": [
    {
      "close": "43.88",
      "high": "44.36",
      "low": "43.8",
      "open": "44.31",
      "time_ms": 1797757200000,
      "turnover": "4817725.2155",
      "volume": "109335.3"
    }
  ],
  "observed_at_ms": 1798474645727,
  "resolution": "60",
  "source_url": "https://www.bybit.com/x-api/contract/v5/public/instrument/kline/market?contract_type=2&symbol=SOXLUSDT&resolution=60&from=1797754645&to=1798474645&_sp_catego...",
  "symbol": "SOXLUSDT",
  "time_now_ms": 1798474645592,
  "to": 1798474645
}
```

### Response fields

| Field | Meaning |
|---|---|
| `symbol` | The derivatives contract identifier queried, matching the requested symbol. |
| `kind` | The price series type returned, such as market, mark, or index. |
| `resolution` | The candlestick interval resolution, specified in minutes (e.g. '60') or time periods like D, W, or M. |
| `count` | The total number of candlestick bars returned in the response array. |
| `klines[].time_ms` | The opening timestamp of the candlestick bar, represented in Unix milliseconds. |
| `klines[].open` | The opening price of the bar as a decimal string. |
| `klines[].high` | The highest price reached during the bar as a decimal string. |
| `klines[].low` | The lowest price reached during the bar as a decimal string. |
| `klines[].close` | The closing price of the bar as a decimal string. |
| `klines[].volume` | The total base asset volume traded during the bar period as a decimal string. |

### Notes

- The time window inputs `from` and `to` are defined in Unix seconds; if omitted, `to` defaults to the current time and `from` defaults to 200 bars prior.
- An invalid or unknown symbol returns a not_found error, while a valid symbol with no trading activity in the given window returns an empty list for `klines`.
- Valid contract symbols can be discovered using the [bybit/derivatives-symbols](derivatives-symbols.md) API, or use [bybit/spot-klines](spot-klines.md) for non-derivative spot markets.
- Data comes from Bybit and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bybit/klines.json`](../../../catalog/models/bybit/klines.json) · Store page: https://www.sandbase.ai/model/bybit/klines
