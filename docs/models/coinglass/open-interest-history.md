# Coinglass Open Interest History API: pricing, parameters and code examples

`coinglass/open-interest-history` · data API · Coinglass · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coinglass.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coinglass%2Fopen-interest-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Historical open interest by exchange for a coin.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coinglass%2Fopen-interest-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coinglass%2Fopen-interest-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coinglass/open-interest-history", "symbol": "BTC"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coinglass/open-interest-history', {'symbol': 'BTC'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coinglass/open-interest-history", {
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
	result, err := c.Run(ctx, "coinglass/open-interest-history", sandbase.Params{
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

Same call via the path form: `POST /v1/api/coinglass/open-interest-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A coinglass.com coin page URL, alternative to `symbol`.  |
| `limit` | number |  | Limit.  |
| `symbol` | string |  | Pattern: ^[A-Za-z0-9._-]{1,20}$.  |

## Details

This API returns historical daily futures open interest denominated in USD for a specified cryptocurrency, broken down per exchange alongside matching price points. It requires either an asset ticker via `symbol` or a Coinglass coin page `url`, and accepts an optional `limit` to control the number of returned records.

### Use cases

- Tracking open interest market share migration across different derivatives exchanges over time.
- Correlating total futures positioning build-ups and unwinds with underlying spot price changes.
- Analyzing historical market leverage levels leading into major volatility events.
- Backtesting trading strategies that use open interest expansion or contraction as a sentiment indicator.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coinglass/open-interest-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "BTC"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `symbol` | string | No | Pattern: ^[A-Za-z0-9._-]{1,20}$. |
| `url` | string | No | A coinglass.com coin page URL, alternative to `symbol`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "currency": "USD",
  "observed_at_ms": 1798477703734,
  "prices": [
    81144
  ],
  "series": [
    {
      "exchange": "Aster",
      "values": [
        473505385
      ]
    }
  ],
  "symbol": "BTC",
  "timestamps_ms": [
    1789948800000
  ],
  "total_points": 2490,
  "url": "https://www.coinglass.com/open-interest/BTC"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of data points returned in the current response. |
| `currency` | The fiat currency denomination for price and open interest values, typically USD. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the response data was captured. |
| `prices[]` | Historical asset prices in USD, indexed to match each timestamp in timestamps_ms. |
| `series[].exchange` | The name of the cryptocurrency derivatives exchange. |
| `series[].values[]` | Historical open interest values in USD for the exchange, matching the indexes in timestamps_ms. |
| `timestamps_ms[]` | Unix epoch timestamps in milliseconds corresponding to each data point. |
| `total_points` | The total number of historical daily data points available in the source dataset. |

### Notes

- You must provide either `symbol` (1 to 20 alphanumeric characters, periods, underscores, or hyphens) or a valid Coinglass `url`.
- Array elements in `timestamps_ms`, `prices`, and each exchange's `series[].values` are index-aligned to the same dates.
- The `limit` parameter defines how many of the most recent points to retrieve out of `total_points`.
- To analyze complementary derivatives metrics, compare this data with [coinglass/funding-rate-history](funding-rate-history.md) and [coinglass/liquidation-history](liquidation-history.md).
- Data comes from Coinglass and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coinglass/open-interest-history.json`](../../../catalog/models/coinglass/open-interest-history.json) · Store page: https://www.sandbase.ai/model/coinglass/open-interest-history
