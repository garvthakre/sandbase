# Trading Economics Get Market History API: pricing, parameters and code examples

`tradingeconomics/get-market-history` · data API · Trading Economics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/trading-economics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tradingeconomics%2Fget-market-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull historical market price series, closing values, and percentage changes by instrument symbol or page URL, interval, and span.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tradingeconomics%2Fget-market-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tradingeconomics%2Fget-market-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tradingeconomics/get-market-history", "interval": "1d", "span": "1m", "symbol": "co1:com"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tradingeconomics/get-market-history', {'interval': '1d', 'span': '1m', 'symbol': 'co1:com'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tradingeconomics/get-market-history", {
  "interval": "1d",
  "span": "1m",
  "symbol": "co1:com"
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
	result, err := c.Run(ctx, "tradingeconomics/get-market-history", sandbase.Params{
		"interval": "1d",
		"span": "1m",
		"symbol": "co1:com",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tradingeconomics/get-market-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Market page URL, e.g. https://tradingeconomics.com/commodity/brent-crude-oil or https://tradingeconomics.com/euro-area/currency; the page names the instrument. Alternative to symbol.  |
| `span` | string |  | Span.  |
| `symbol` | string |  | Market symbol {ticker}:{type}, e.g. spx:ind, cl1:com. Alternative to url. Pattern: ^[A-Za-z0-9._-]+:[A-Za-z]+$.  |
| `interval` | string |  | Bar interval: 1d daily, 1w weekly, 1m monthly (not one-minute bars). Spans 25y and max only have monthly bars, so 1d or 1w there is refused. Default 1d, or 1m for spans 25y and max.  |

## Details

This API returns historical price series for market instruments, including stock indices, commodities, bond yields, and currency pairs. Each request accepts either a formatted market symbol or a direct Trading Economics market page URL along with interval and span settings. It provides time-series points containing closing values, period changes, and percentage changes alongside instrument metadata.

### Use cases

- Track daily closing prices and day-over-day price fluctuations for commodities like Brent crude oil.
- Retrieve weekly or monthly historical trends for major currency pairs like EUR/USD.
- Chart long-term equity index performance by passing a Trading Economics market URL.
- Monitor historical bond yields over multi-year spans using monthly bar aggregates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tradingeconomics/get-market-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"interval": "1d", "span": "1m", "symbol": "co1:com"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `interval` | string | No | Bar interval: 1d daily, 1w weekly, 1m monthly (not one-minute bars). Spans 25y and max only have monthly bars, so 1d or 1w there is refused. Default 1d, or 1m for spans 25y and max. |
| `span` | string | No | Span. |
| `symbol` | string | No | Market symbol {ticker}:{type}, e.g. spx:ind, cl1:com. Alternative to url. Pattern: ^[A-Za-z0-9._-]+:[A-Za-z]+$. |
| `url` | string | No | Market page URL, e.g. https://tradingeconomics.com/commodity/brent-crude-oil or https://tradingeconomics.com/euro-area/currency; the page names the instrument. Alternative to symbol. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": [
    {
      "change": null,
      "change_pct": null,
      "date": "2026-11-30",
      "timestamp": 1795996800,
      "value": 90.44
    }
  ],
  "decimals": 3,
  "full_name": "Brent Oil",
  "interval": "1d",
  "name": "Brent",
  "observed_at_ms": 1798478576443,
  "shortname": "Brent",
  "source_url": "https://d3ii0wo49og5mi.cloudfront.net/markets/co1:com?interval=1d&span=1m&ohlc=0",
  "span": "1m",
  "symbol": "co1:com",
  "type": "commodity",
  "unit": "USD/Bbl"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data[].date` | Trading date for the bar in YYYY-MM-DD format. |
| `data[].timestamp` | Unix epoch timestamp in seconds corresponding to the start of the date. |
| `data[].value` | Closing market price or yield for the given date. |
| `data[].change` | Absolute price change from the preceding bar, or null for the initial bar in the series. |
| `data[].change_pct` | Percentage price change from the preceding bar, or null for the initial bar in the series. |
| `full_name` | Full descriptive name of the market instrument. |
| `symbol` | Market ticker identifier formatted as {ticker}:{type}. |
| `unit` | Unit of measurement or currency denomination for the values, such as USD/Bbl. |
| `decimals` | Standard number of decimal places used when displaying values for this instrument. |

### Notes

- You must specify either `symbol` (formatted as `{ticker}:{type}`, such as `spx:ind` or `co1:com`) or `url`; if the symbol is unknown, find it using [tradingeconomics/search](search.md).
- The `interval` parameter supports `1d` (daily), `1w` (weekly), and `1m` (monthly); `1m` is monthly, not one-minute.
- When `span` is set to `25y` or `max`, only monthly bars (`1m`) are supported, and `1d` or `1w` requests are rejected.
- Data comes from Trading Economics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tradingeconomics/get-market-history.json`](../../../catalog/models/tradingeconomics/get-market-history.json) · Store page: https://www.sandbase.ai/model/tradingeconomics/get-market-history
