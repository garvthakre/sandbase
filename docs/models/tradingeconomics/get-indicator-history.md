# Trading Economics Get Indicator History API: pricing, parameters and code examples

`tradingeconomics/get-indicator-history` · data API · Trading Economics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/trading-economics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tradingeconomics%2Fget-indicator-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get the time series of an indicator, its TE forecast path, or the history of consensus-vs-actual for one release series (US CPI: 'cpi yoy', US payrolls: 'nfp tch').

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tradingeconomics%2Fget-indicator-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tradingeconomics%2Fget-indicator-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tradingeconomics/get-indicator-history", "span": "1y", "symbol": "cpi yoy"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tradingeconomics/get-indicator-history', {'span': '1y', 'symbol': 'cpi yoy'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tradingeconomics/get-indicator-history", {
  "span": "1y",
  "symbol": "cpi yoy"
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
	result, err := c.Run(ctx, "tradingeconomics/get-indicator-history", sandbase.Params{
		"span": "1y",
		"symbol": "cpi yoy",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tradingeconomics/get-indicator-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `to` | string |  | End date YYYY-MM-DD; requires from. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `from` | string |  | Start date YYYY-MM-DD; requires to. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `span` | string |  | Lookback window (default 5y). Ignored when from/to are given.  |
| `symbol` | string |  | Chart symbol, e.g. 'cpi yoy', 'nfp tch', 'unitedstaconpriindcp' (case-insensitive). Alternative to country + indicator.  |
| `country` | string |  | Country slug; with indicator, the symbol is read from the indicator page. Pattern: ^[a-z0-9-]+$.  |
| `indicator` | string |  | Pattern: ^[a-z0-9-]+$.  |
| `include_forecast` | boolean |  | Include Trading Economics model forecasts.  |
| `include_consensus` | boolean |  | Include the pre-release consensus per reference period and the consensus_vs_actual join.  |

## Details

This API returns historical time series data for a single economic indicator, including reported actual values, model forecasts, and pre-release market consensus figures. Requests require either an indicator chart symbol or a combined country and indicator slug. The time window is determined either by a relative span or by explicit start and end dates.

### Use cases

- Track long-term macroeconomic trends by plotting historical releases for indicators like inflation or employment.
- Measure economic surprise effects by comparing pre-release consensus expectations against actual reported numbers.
- Project medium-term economic conditions using vendor model forecast series.
- Backtest quantitative trading algorithms against historical macroeconomic release data.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tradingeconomics/get-indicator-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"span": "1y", "symbol": "cpi yoy"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Country slug; with indicator, the symbol is read from the indicator page. Pattern: ^[a-z0-9-]+$. |
| `from` | string | No | Start date YYYY-MM-DD; requires to. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `include_consensus` | boolean | No | Include the pre-release consensus per reference period and the consensus_vs_actual join. |
| `include_forecast` | boolean | No | Include Trading Economics model forecasts. |
| `indicator` | string | No | Pattern: ^[a-z0-9-]+$. |
| `span` | string | No | Lookback window (default 5y). Ignored when from/to are given. |
| `symbol` | string | No | Chart symbol, e.g. 'cpi yoy', 'nfp tch', 'unitedstaconpriindcp' (case-insensitive). Alternative to country + indicator. |
| `to` | string | No | End date YYYY-MM-DD; requires from. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "Inflation Rate",
  "consensus": [
    {
      "date": "2025-11-01",
      "value": 3.1
    }
  ],
  "consensus_vs_actual": [
    {
      "actual": 2.7,
      "consensus": 3.1,
      "date": "2025-11-01"
    }
  ],
  "country": "United States",
  "data": [
    {
      "date": "2025-11-01",
      "value": 2.7
    }
  ],
  "forecast": [
    {
      "date": "2026-12-01",
      "value": 3.4
    }
  ],
  "frequency": "monthly",
  "from": null,
  "name": "US Inflation Rate",
  "observed_at_ms": 1798478572942,
  "page_url": "https://tradingeconomics.com/",
  "raw_symbol": "cpi yoy:te",
  "shortname": "US Inflation Rate",
  "source": "U.S. Bureau of Labor Statistics",
  "source_url": "https://d3ii0wo49og5mi.cloudfront.net/economics/cpi%20yoy?span=1y&forecast=true&calendarforecast=true",
  "span": "1y",
  "symbol": "cpi yoy",
  "to": null,
  "unit": "percent"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | Broad economic classification of the indicator, such as 'Inflation Rate'. |
| `unit` | Measurement unit for the indicator values, such as 'percent'. |
| `frequency` | Reporting interval for the time series, such as 'monthly'. |
| `data[]` | Array of reported historical values and their corresponding reference dates. |
| `data[].date` | Reference date for the data point in YYYY-MM-DD format. |
| `data[].value` | Reported numeric value for the reference date. |
| `consensus[]` | Array of pre-release market consensus estimates with their reference dates. |
| `consensus_vs_actual[]` | Joined array pairing actual reported outcomes with corresponding market consensus estimates by date. |
| `forecast[]` | Array of future projected values generated by the Trading Economics model. |

### Notes

- You must identify the series using either `symbol` (case-insensitive) or both `country` and `indicator` slugs.
- To define a custom date range, both `from` and `to` must be supplied in YYYY-MM-DD format; setting these overrides the `span` parameter.
- Forecast and consensus data are optional and controlled via the `include_forecast` and `include_consensus` boolean flags.
- Valid symbols and indicator slugs can be discovered using [tradingeconomics/search](search.md) or [tradingeconomics/get-indicator](get-indicator.md).
- Data comes from Trading Economics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tradingeconomics/get-indicator-history.json`](../../../catalog/models/tradingeconomics/get-indicator-history.json) · Store page: https://www.sandbase.ai/model/tradingeconomics/get-indicator-history
