# Trading Economics Indicator Overview API: pricing, parameters and code examples

`tradingeconomics/get-indicator` · data API · Trading Economics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/trading-economics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tradingeconomics%2Fget-indicator#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read the latest print, the next release date and the recent consensus/actual pairs for one indicator; use the returned symbol with get_indicator_history for the full series, or with get_market_history when it is a…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tradingeconomics%2Fget-indicator#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tradingeconomics%2Fget-indicator#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tradingeconomics/get-indicator", "country": "united-states", "indicator": "inflation-cpi"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tradingeconomics/get-indicator', {'country': 'united-states', 'indicator': 'inflation-cpi'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tradingeconomics/get-indicator", {
  "country": "united-states",
  "indicator": "inflation-cpi"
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
	result, err := c.Run(ctx, "tradingeconomics/get-indicator", sandbase.Params{
		"country": "united-states",
		"indicator": "inflation-cpi",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tradingeconomics/get-indicator` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Indicator page URL, e.g. https://tradingeconomics.com/united-states/inflation-cpi. Alternative to country + indicator.  |
| `country` | string |  | Country slug as in the URL, e.g. united-states, euro-area, united-kingdom. Pattern: ^[a-z0-9-]+$.  |
| `indicator` | string |  | Indicator slug as in the URL, e.g. inflation-cpi, non-farm-payrolls, gdp-growth. Pattern: ^[a-z0-9-]+$.  |

## Details

This API retrieves metadata, high-level historical summary metrics, and recent calendar release dates for a specified economic indicator or market page. It requires either a country slug and indicator slug pair or a direct page URL.

### Use cases

- Check the latest reported value against consensus estimates for an economic indicator.
- Retrieve the next scheduled release date and time for planning calendar events.
- Obtain historical high, low, and date-range summary figures for an indicator.
- Extract the chart symbol needed to fetch full time-series data from historical endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tradingeconomics/get-indicator" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"country": "united-states", "indicator": "inflation-cpi"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Country slug as in the URL, e.g. united-states, euro-area, united-kingdom. Pattern: ^[a-z0-9-]+$. |
| `indicator` | string | No | Indicator slug as in the URL, e.g. inflation-cpi, non-farm-payrolls, gdp-growth. Pattern: ^[a-z0-9-]+$. |
| `url` | string | No | Indicator page URL, e.g. https://tradingeconomics.com/united-states/inflation-cpi. Alternative to country + indicator. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "Inflation Rate",
  "country": "united-states",
  "country_name": "United States",
  "definition": "In the United States, unadjusted Consumer Price Index for All Urban Consumers is based on the prices of a market basket of: Food (14% of total weight); Energ...",
  "frequency": "Monthly",
  "indicator": "inflation-cpi",
  "last_update": "2026-12-10T13:43:37",
  "next_event_id": "422232",
  "observed_at_ms": 1798478568660,
  "releases": [
    {
      "actual": "3.7%",
      "consensus": "3.6%",
      "date": "2026-10-14",
      "event": "Inflation Rate YoY",
      "event_id": "399075",
      "previous": "3.4%",
      "reference": "Sep",
      "te_forecast": "3.6%",
      "time_gmt": "12:30 PM"
    }
  ],
  "summary": {
    "actual": 3.7,
    "dates": "1914 - 2026",
    "frequency": "Monthly",
    "highest": 23.7,
    "lowest": -15.8,
    "note": "NSA",
    "previous": 3.7,
    "unit": "percent"
  },
  "symbol": "cpi yoy",
  "title": "United States Inflation Rate",
  "url": "https://tradingeconomics.com/united-states/inflation-cpi"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `symbol` | Identifier used to plot the chart or query full time-series data. |
| `summary.actual` | Most recent recorded numeric value for the indicator. |
| `summary.highest` | Highest numeric value recorded across the tracked date range. |
| `summary.lowest` | Lowest numeric value recorded across the tracked date range. |
| `summary.unit` | Unit of measurement for the summary values, such as percent. |
| `releases[].date` | Calendar date of the release event in YYYY-MM-DD format. |
| `releases[].actual` | Reported value for the release period as a string with unit suffixes, or null if upcoming. |
| `releases[].consensus` | Market consensus forecast value for the release event, or null if unavailable. |
| `next_event_id` | Identifier corresponding to the next upcoming scheduled release. |

### Notes

- Provide either both `country` and `indicator` slugs (lowercase letters, numbers, and hyphens) or the full `url` string.
- Market pages (such as currencies, bonds, and commodities) return an empty `releases` array and a `{ticker}:{type}` formatted `symbol`.
- Use the returned `symbol` with [tradingeconomics/get-indicator-history](get-indicator-history.md) for economic data or [tradingeconomics/get-market-history](get-market-history.md) for market assets.
- Invalid or unrecognized indicator slugs return HTTP 200 with generic fallback content or a not_found indication.
- Data comes from Trading Economics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tradingeconomics/get-indicator.json`](../../../catalog/models/tradingeconomics/get-indicator.json) · Store page: https://www.sandbase.ai/model/tradingeconomics/get-indicator
