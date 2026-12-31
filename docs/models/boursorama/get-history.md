# Boursorama Price History API: pricing, parameters and code examples

`boursorama/get-history` · data API · Boursorama · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/boursorama.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=boursorama%2Fget-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Time series for a symbol from search_instruments / list_bonds.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=boursorama%2Fget-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=boursorama%2Fget-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "boursorama/get-history", "symbol": "1rPFRCASA010886"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('boursorama/get-history', {'symbol': '1rPFRCASA010886'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("boursorama/get-history", {
  "symbol": "1rPFRCASA010886"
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
	result, err := c.Run(ctx, "boursorama/get-history", sandbase.Params{
		"symbol": "1rPFRCASA010886",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/boursorama/get-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `days` | number |  | Lookback window in days for daily candles (the service returns the trading days inside it).  |
| `symbol` | string | yes | Boursorama instrument symbol, e.g. 1rPFRCASA010886 (bond), 1rPTTE (equity), 1rAIKRA (ETF), 0P0001L535 (fund). Get it from search_instruments, suggest_instruments or list_bonds, or from a boursorama.com quote URL.…  |
| `interval` | string |  | `daily` (end of day, one candle per trading day) or `intraday` (current session, one candle per minute).  |

## Details

This API returns historical price candles (OHLCV) for financial instruments tracked by Boursorama, including equities, bonds, ETFs, and funds. It requires a Boursorama instrument symbol and accepts optional parameters to choose between daily or intraday intervals and define a lookback window in days.

### Use cases

- Fetch daily historical OHLCV data over a custom lookback window for charting and technical analysis.
- Retrieve 1-minute intraday bars for the active trading session to track price movement throughout the day.
- Track historical trading volume trends for specific securities such as bonds or equities.
- Construct baseline time-series datasets following symbol discovery from search or listing endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/boursorama/get-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "1rPFRCASA010886"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `days` | number | No | Lookback window in days for daily candles (the service returns the trading days inside it). |
| `interval` | string | No | `daily` (end of day, one candle per trading day) or `intraday` (current session, one candle per minute). |
| `symbol` | string | Yes | Boursorama instrument symbol, e.g. 1rPFRCASA010886 (bond), 1rPTTE (equity), 1rAIKRA (ETF), 0P0001L535 (fund). Get it from search_instruments, suggest_instruments or list_bonds, or from a boursorama.com quote URL. Pattern: ^[A-Za-z0-9._$-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "candles": [
    {
      "close": 92.7,
      "date": "2026-05-22",
      "high": 93.54,
      "low": 92.7,
      "open": 93.54,
      "time": null,
      "volume": 81200
    }
  ],
  "count": 152,
  "days": 365,
  "first_date": "2026-05-22",
  "interval": "daily",
  "last_date": "2026-12-24",
  "name": "CREDIT AGRICOLE 0% 08/04/36 EUR",
  "observed_at_ms": 1798474670660,
  "source_url": "https://www.boursorama.com/bourse/action/graph/ws/GetTicksEOD?symbol=1rPFRCASA010886&length=365&period=0&guid=",
  "symbol": "1rPFRCASA010886"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `symbol` | The Boursorama identifier for the requested financial instrument. |
| `name` | The full descriptive name of the financial instrument. |
| `interval` | The candle resolution returned, either `daily` for end-of-day bars or `intraday` for minute-by-minute bars. |
| `days` | The lookback window length in days used for the historical query. |
| `count` | The total number of candle records returned in the response. |
| `first_date` | The calendar date of the earliest candle in the returned dataset, formatted as YYYY-MM-DD. |
| `last_date` | The calendar date of the most recent candle in the returned dataset, formatted as YYYY-MM-DD. |
| `candles[].date` | The trading date for the specific bar in YYYY-MM-DD format. |
| `candles[].close` | The closing price recorded for the candle period. |
| `candles[].volume` | The total traded volume recorded during the candle period. |

### Notes

- Symbol values can be found via [boursorama/search-instruments](search-instruments.md) or [boursorama/list-bonds](list-bonds.md).
- When `interval` is set to `daily`, only actual trading days within the requested `days` window are included.
- The `time` field within `candles[]` is null for daily records and populates when using the `intraday` interval.
- Data comes from Boursorama and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/boursorama/get-history.json`](../../../catalog/models/boursorama/get-history.json) · Store page: https://www.sandbase.ai/model/boursorama/get-history
