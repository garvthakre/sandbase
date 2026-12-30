# Cboe Get Index History API: pricing, parameters and code examples

`cboe/get-index-history` · data API · Cboe · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cboe.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cboe%2Fget-index-history#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Retrieving latest or historical daily OHLC/close readings for Cboe VIX and related volatility indices.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cboe%2Fget-index-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cboe%2Fget-index-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cboe/get-index-history", "index": "VIX"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cboe/get-index-history', {'index': 'VIX'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cboe/get-index-history", {
  "index": "VIX"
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
	result, err := c.Run(ctx, "cboe/get-index-history", sandbase.Params{
		"index": "VIX",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cboe/get-index-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `index` | string | yes | Cboe index symbol (VIX, VXN, VVIX, VIX9D, VIX3M, or SKEW).  |
| `limit` | number |  | Maximum trading days to return, newest first (default 30, max 250).  |
| `end_date` | string |  | Optional inclusive end date in YYYY-MM-DD format. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `start_date` | string |  | Optional inclusive start date in YYYY-MM-DD format. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns historical daily price data, including open, high, low, and close values, for Cboe volatility and benchmark indices. It requires an index symbol such as VIX, VXN, or VVIX. You can optionally filter results by a specific date range and set the number of returned trading days.

### Use cases

- Plotting historical volatility trends using daily OHLC values for the VIX or VVIX.
- Backtesting options trading strategies that depend on historical implied volatility benchmarks.
- Comparing short-term and medium-term market expectations using VIX9D and VIX3M time series.
- Tracking tail-risk market sentiment over time using historical SKEW index readings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cboe/get-index-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"index": "VIX"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `end_date` | string | No | Optional inclusive end date in YYYY-MM-DD format. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `index` | string | Yes | Cboe index symbol (VIX, VXN, VVIX, VIX9D, VIX3M, or SKEW). |
| `limit` | number | No | Maximum trading days to return, newest first (default 30, max 250). |
| `start_date` | string | No | Optional inclusive start date in YYYY-MM-DD format. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "index": "VIX",
  "latest_close": 14.82,
  "latest_date": "2026-12-24",
  "observations": [
    {
      "close": 14.82,
      "date": "2026-12-24",
      "high": 15.69,
      "low": 14.69,
      "open": 15.68
    }
  ],
  "source_url": "https://cdn.cboe.com/api/global/us_indices/daily_prices/VIX_History.csv",
  "total_observations": 9345
}
```

### Response fields

| Field | Meaning |
|---|---|
| `index` | The requested Cboe index symbol. |
| `latest_close` | The closing index level for the most recent recorded trading day. |
| `latest_date` | The date of the most recent recorded observation in YYYY-MM-DD format. |
| `observations[]` | List of daily trading records returned in reverse chronological order. |
| `observations[].date` | The trading date for the observation in YYYY-MM-DD format. |
| `observations[].open` | The index opening level for the trading day. |
| `observations[].high` | The highest recorded index level during the trading day. |
| `observations[].low` | The lowest recorded index level during the trading day. |
| `observations[].close` | The index closing or settlement level for the trading day. |
| `total_observations` | The total count of historical daily observations available for the requested index. |

### Notes

- Supported symbols are VIX, VXN, VVIX, VIX9D, VIX3M, and SKEW.
- Date filters (start_date and end_date) must be formatted as YYYY-MM-DD strings.
- The limit parameter controls the maximum number of recent trading days returned, defaulting to 30 with a maximum of 250.
- For exchange-wide volume and trading metrics, use [cboe/get-daily-market-stats](get-daily-market-stats.md).
- Data comes from Cboe and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cboe/get-index-history.json`](../../../catalog/models/cboe/get-index-history.json) · Store page: https://www.sandbase.ai/model/cboe/get-index-history
