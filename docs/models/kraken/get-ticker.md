# Kraken Spot Tickers API: pricing, parameters and code examples

`kraken/get-ticker` · data API · Kraken · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kraken.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kraken%2Fget-ticker#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Checking live spot prices, spreads, or 24-hour trading volume on Kraken.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kraken%2Fget-ticker#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kraken%2Fget-ticker#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kraken/get-ticker", "pair": "XBTUSD"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kraken/get-ticker', {'pair': 'XBTUSD'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kraken/get-ticker", {
  "pair": "XBTUSD"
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
	result, err := c.Run(ctx, "kraken/get-ticker", sandbase.Params{
		"pair": "XBTUSD",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kraken/get-ticker` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `pair` | string | yes | Comma-separated Kraken pair codes (e.g. XBTUSD, ETHUSD, SOLUSD, XBTUSD,ETHUSD).  |

## Details

This API returns real-time spot market ticker metrics for one or more Kraken trading pairs, including current bid and ask levels, recent trade execution prices, volume-weighted average prices, and rolling 24-hour trading statistics. It requires a comma-separated string of trading pair symbols as its input parameter.

### Use cases

- Monitor real-time best bid and ask spreads to calculate immediate execution costs.
- Track rolling 24-hour high and low ranges to detect short-term market volatility.
- Compare current spot prices against the 24-hour volume-weighted average price (VWAP).
- Evaluate market liquidity by checking the 24-hour total trade counts and base asset volume.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kraken/get-ticker" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"pair": "XBTUSD"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `pair` | string | Yes | Comma-separated Kraken pair codes (e.g. XBTUSD, ETHUSD, SOLUSD, XBTUSD,ETHUSD). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "pair_query": "XBTUSD",
  "source_url": "https://api.kraken.com/0/public/Ticker?pair=XBTUSD",
  "tickers": [
    {
      "ask_lot_volume": 1,
      "ask_price": 48542,
      "bid_lot_volume": 1,
      "bid_price": 48541.9,
      "high_24h": 50355.5,
      "high_today": 49425.5,
      "last_lot_volume": 0.00185,
      "last_price": 48541.9,
      "low_24h": 47647.3,
      "low_today": 47647.3,
      "open_price": 49244.1,
      "pair": "XXBTZUSD",
      "trades_24h": 146525,
      "trades_today": 102039,
      "volume_24h": 4986.36776845,
      "volume_today": 3211.93897555,
      "vwap_24h": 48860.96615,
      "vwap_today": 48437.81299
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `pair_query` | The raw trading pair string submitted in the query parameters. |
| `tickers[].pair` | The standardized Kraken system pair identifier for the asset combination, such as XXBTZUSD. |
| `tickers[].ask_price` | The current lowest ask price available in the order book, in quote currency units. |
| `tickers[].bid_price` | The current highest bid price available in the order book, in quote currency units. |
| `tickers[].last_price` | The execution price of the most recent completed trade on the pair. |
| `tickers[].volume_24h` | Total quantity of the base currency traded over the rolling 24-hour period. |
| `tickers[].vwap_24h` | Volume-weighted average price over the rolling 24-hour period, in quote currency units. |
| `tickers[].trades_24h` | Total number of discrete trades completed over the rolling 24-hour period. |
| `tickers[].open_price` | The market opening price for the current trading day, in quote currency units. |

### Notes

- Multiple trading pairs can be retrieved in a single request by separating codes with commas (e.g., XBTUSD,ETHUSD).
- The returned pair identifier in tickers[].pair may use legacy Kraken naming conventions (such as XXBTZUSD instead of XBTUSD); use [kraken/get-asset-pairs](get-asset-pairs.md) to look up valid pair formats.
- Historical price action and bar intervals can be fetched using [kraken/get-ohlc](get-ohlc.md).
- Data comes from Kraken and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kraken/get-ticker.json`](../../../catalog/models/kraken/get-ticker.json) · Store page: https://www.sandbase.ai/model/kraken/get-ticker
