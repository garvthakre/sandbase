# Coinglass Funding Rate History API: pricing, parameters and code examples

`coinglass/funding-rate-history` · data API · Coinglass · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coinglass.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coinglass%2Ffunding-rate-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Historical funding rate comparison across exchanges for a coin.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coinglass%2Ffunding-rate-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coinglass%2Ffunding-rate-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coinglass/funding-rate-history", "symbol": "BTC"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coinglass/funding-rate-history', {'symbol': 'BTC'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coinglass/funding-rate-history", {
  "symbol": "BTC"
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
	result, err := c.Run(ctx, "coinglass/funding-rate-history", sandbase.Params{
		"symbol": "BTC",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coinglass/funding-rate-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A coinglass.com coin page URL, alternative to `symbol`.  |
| `limit` | number |  | Keep only the most recent N points.  |
| `symbol` | string |  | Coin ticker, e.g. `BTC`. Pattern: ^[A-Za-z0-9._-]{1,20}$.  |
| `interval` | string |  | Bucket size; `h8` is what the site's chart uses and the only value verified live.  |
| `margin_type` | string |  | Margin type.  |

## Details

This API returns historical funding rate series across multiple exchanges alongside matching asset prices for a single cryptocurrency. Requests require either a coin `symbol` or a Coinglass coin page `url`, with optional parameters to configure bucket intervals, record limits, and contract margin types.

### Use cases

- Comparing funding rate differentials across exchanges to identify basis arbitrage opportunities.
- Correlating funding rate spikes with underlying price changes to evaluate market positioning.
- Tracking historical holding costs for perpetual contracts across stablecoin-margined or coin-margined markets.
- Backtesting algorithmic trading strategies that factor in multi-exchange funding payments.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coinglass/funding-rate-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "BTC"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `interval` | string | No | Bucket size; `h8` is what the site's chart uses and the only value verified live. |
| `limit` | number | No | Keep only the most recent N points. |
| `margin_type` | string | No | Margin type. |
| `symbol` | string | No | Coin ticker, e.g. `BTC`. Pattern: ^[A-Za-z0-9._-]{1,20}$. |
| `url` | string | No | A coinglass.com coin page URL, alternative to `symbol`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "interval": "h8",
  "margin_type": "U",
  "observed_at_ms": 1798477698734,
  "prices": [
    60427
  ],
  "series": [
    {
      "exchange": "Binance",
      "values": [
        0.008067
      ]
    }
  ],
  "symbol": "BTC",
  "timestamps_ms": [
    1795651200000
  ],
  "total_points": 544,
  "url": "https://www.coinglass.com/FundingRate/BTC"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of data points returned in the response arrays. |
| `interval` | Bucket duration for each data point, such as h8 for 8-hour intervals. |
| `margin_type` | Contract margin type, where U indicates USDT/USD-margined contracts and C indicates coin-margined contracts. |
| `observed_at_ms` | Unix timestamp in milliseconds when the snapshot was recorded. |
| `prices[]` | Coin price at each interval, aligned index-by-index with timestamps_ms. |
| `series[].exchange` | Name of the derivatives exchange providing the funding rate series. |
| `series[].values[]` | Historical funding rate values for the exchange, aligned index-by-index with timestamps_ms. |
| `timestamps_ms[]` | Array of Unix timestamps in milliseconds representing the start of each interval bucket. |
| `total_points` | Total historical data points available for the coin before applying limit. |

### Notes

- Provide either `symbol` (1 to 20 characters) or `url` to identify the coin; `symbol` takes priority if both are supplied.
- The `interval` parameter defaults to `h8` (8-hour intervals), which aligns with the standard funding cycle across major derivative exchanges.
- Set `margin_type` to `U` for stablecoin-margined contracts or `C` for coin-margined contracts.
- For underlying contract volume metrics, refer to [coinglass/open-interest-history](open-interest-history.md).
- Data comes from Coinglass and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coinglass/funding-rate-history.json`](../../../catalog/models/coinglass/funding-rate-history.json) · Store page: https://www.sandbase.ai/model/coinglass/funding-rate-history
