# NSE India Quote API: pricing, parameters and code examples

`nseindia/quote` · data API · NSE India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nse-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nseindia%2Fquote#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

One known NSE symbol.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nseindia%2Fquote#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nseindia%2Fquote#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nseindia/quote", "symbol": "RELIANCE"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nseindia/quote', {'symbol': 'RELIANCE'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nseindia/quote", {
  "symbol": "RELIANCE"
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
	result, err := c.Run(ctx, "nseindia/quote", sandbase.Params{
		"symbol": "RELIANCE",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nseindia/quote` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `series` | string |  | Trading series such as EQ (default), BE, T0. `quote` lists `active_series`. Pattern: ^[A-Za-z0-9]+$.  |
| `symbol` | string | yes | NSE ticker symbol, e.g. RELIANCE, TCS, M&M, BAJAJ-AUTO (case-insensitive). Pattern: ^[A-Za-z0-9&\-]+$.  |

## Details

Returns current quote data, price ranges, trading volumes, delivery statistics, and listing metadata for a single equity on the National Stock Exchange of India. It requires an NSE ticker symbol and accepts an optional trading series code.

### Use cases

- Displaying current equity prices, daily percentage change, and intraday ranges on a stock dashboard.
- Evaluating trading conviction by reviewing delivery volume and delivery percentage.
- Checking 52-week price extremes and volatility metrics for market risk assessments.
- Validating instrument metadata such as ISIN, active trading series, and F&O eligibility.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nseindia/quote" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "RELIANCE"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `series` | string | No | Trading series such as EQ (default), BE, T0. `quote` lists `active_series`. Pattern: ^[A-Za-z0-9]+$. |
| `symbol` | string | Yes | NSE ticker symbol, e.g. RELIANCE, TCS, M&M, BAJAJ-AUTO (case-insensitive). Pattern: ^[A-Za-z0-9&\-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "active_series": [
    "EQ"
  ],
  "basic_industry": "Refineries & Marketing",
  "board": "Main",
  "company_name": "Reliance Industries Limited",
  "country": "IN",
  "currency": "INR",
  "exchange": "NSE",
  "identifier": "RELIANCEEQN",
  "index_list": [
    "NIFTY 50"
  ],
  "industry": "Petroleum Products",
  "is_fno": true,
  "is_suspended": false,
  "isin": "INE002A01018",
  "last_update_time": "28-Dec-2026 16:00:00",
  "listing_date": "1995-11-29",
  "macro_sector": "Energy",
  "market_type": "N",
  "observed_at_ms": 1798474537974,
  "order_book": {
    "asks": [
      {
        "price": 0,
        "quantity": 0
      }
    ],
    "bids": [
      {
        "price": 0,
        "quantity": 0
      }
    ],
    "total_buy_quantity": 0,
    "total_sell_quantity": 0
  },
  "price": {
    "annual_volatility": 28.47,
    "average_price": 1230.61,
    "base_price": 1228.8,
    "change": 1.6,
    "close": 1230.4,
    "daily_volatility": 1.49,
    "high": 1237.7,
    "indicative_close": 0,
    "last": 1230.4,
    "low": 1220.1,
    "open": 1228,
    "percent_change": 0.13,
    "previous_close": 1228.8,
    "price_band": "1106.00-1351.60",
    "tick_size": 0.1,
    "year_high": 1611.8,
    "year_high_date": "2026-01-05",
    "year_low": 1152.2,
    "year_low_date": "2026-10-13"
  },
  "primary_index": "Nifty 50",
  "sector": "Oil Gas & Consumable Fuels",
  "sector_pe": 17.39,
  "series": "EQ",
  "status": "Listed",
  "symbol": "RELIANCE",
  "symbol_pe": 17.39,
  "symbol_status": "NM",
  "trade": {
    "applicable_margin": 12.85,
    "delivery_percent": 51.41,
    "delivery_quantity": 3752286,
    "face_value": 10,
    "free_float_market_cap": 8204502163358.67,
    "impact_cost": 0.01,
    "issued_size": 13532538722,
    "market_cap": 16650435643548.8,
    "value": 8981602162.56,
    "volume": 7298496
  },
  "trading_segment": "Normal Market",
  "url": "https://www.nseindia.com/get-quotes/equity?symbol=RELIANCE"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `symbol` | NSE ticker symbol for the security. |
| `price.last` | Last traded price in INR. |
| `price.percent_change` | Percentage price change relative to the previous trading day's close. |
| `price.year_high` | Highest traded price in the trailing 52 weeks in INR. |
| `trade.volume` | Total quantity of shares traded during the trading session. |
| `trade.delivery_percent` | Percentage of total traded volume marked for physical delivery. |
| `trade.market_cap` | Total market capitalization of the equity in INR. |
| `isin` | International Securities Identification Number for the equity. |
| `is_fno` | Boolean indicating if the equity is eligible for Futures and Options trading. |
| `last_update_time` | Timestamp of the price update formatted as DD-Mon-YYYY HH:MM:SS. |

### Notes

- If the symbol is unknown, use [nseindia/search](search.md) to locate the exact ticker.
- The `series` parameter defaults to `EQ` when omitted; alternate series can be identified using the returned `active_series` array.
- Prices are edge-cached for several seconds, with freshness recorded in `last_update_time` and epoch milliseconds in `observed_at_ms`.
- Data comes from NSE India and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nseindia/quote.json`](../../../catalog/models/nseindia/quote.json) · Store page: https://www.sandbase.ai/model/nseindia/quote
