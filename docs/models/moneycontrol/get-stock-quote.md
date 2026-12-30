# Moneycontrol Get Stock Quote API: pricing, parameters and code examples

`moneycontrol/get-stock-quote` · data API · Moneycontrol · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/moneycontrol.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=moneycontrol%2Fget-stock-quote#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Current price and valuation snapshot of one Indian stock.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=moneycontrol%2Fget-stock-quote#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=moneycontrol%2Fget-stock-quote#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "moneycontrol/get-stock-quote", "sc_id": "RI"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('moneycontrol/get-stock-quote', {'sc_id': 'RI'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("moneycontrol/get-stock-quote", {
  "sc_id": "RI"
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
	result, err := c.Run(ctx, "moneycontrol/get-stock-quote", sandbase.Params{
		"sc_id": "RI",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/moneycontrol/get-stock-quote` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sc_id` | string | yes | Moneycontrol stock id from `search` (`id`), e.g. `RI` for Reliance Industries.  |
| `exchange` | string |  | Exchange.  |

## Details

This API returns real-time quotes, trading ranges, and key valuation metrics for Indian equities listed on the NSE or BSE. It requires a Moneycontrol stock identifier (`sc_id`) and an optional exchange code. The response provides current pricing, intraday and 52-week extremes, market capitalization, and fundamental ratios.

### Use cases

- Displaying live stock prices and intraday price changes on a financial tracking dashboard.
- Evaluating equity valuations using consolidated P/E, P/B, and dividend yield metrics.
- Alerting users when a stock trades near its 52-week high or low range.
- Resolving company ticker symbols to official exchange identifiers such as ISIN and BSE code.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/moneycontrol/get-stock-quote" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"sc_id": "RI"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `exchange` | string | No | Exchange. |
| `sc_id` | string | Yes | Moneycontrol stock id from `search` (`id`), e.g. `RI` for Reliance Industries. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "book_value_per_share": 433.71,
  "bse_code": "500325",
  "change": 1.6,
  "change_percent": 0.1302,
  "display_id": "RI",
  "dividend_yield_percent": 0.49,
  "eps_ttm_consolidated": 60.68,
  "exchange": "NSE",
  "face_value": 10,
  "high": 1237.7,
  "industry": "Refineries",
  "industry_pe": 16.83,
  "isin": "INE002A01018",
  "last_updated": "2026-12-28 15:59:51",
  "low": 1220.1,
  "market_cap_cr": 1665043.56,
  "market_state": "CLOSED",
  "name": "Reliance Industries",
  "nse_symbol": "RELIANCE",
  "observed_at_ms": 1798474614878,
  "open": 1228,
  "pb_consolidated": 1.77,
  "pe_consolidated": 20.28,
  "pe_standalone": 36.64,
  "previous_close": 1228.8,
  "price": 1230.4,
  "sc_id": "RI",
  "sector": "Oil & Gas",
  "source_url": "https://www.moneycontrol.com/india/stockpricequote/refineries/relianceindustries/RI",
  "volume": 7298496,
  "week_52_high": 1611.8,
  "week_52_low": 1152.2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `price` | The latest traded price of the stock in INR. |
| `change_percent` | The percentage price movement relative to the previous trading session's close. |
| `market_cap_cr` | The total market capitalization of the company in INR crore. |
| `volume` | Total number of shares traded during the current or most recent trading session. |
| `pe_consolidated` | The consolidated trailing twelve-month price-to-earnings ratio. |
| `pb_consolidated` | The consolidated price-to-book value ratio. |
| `dividend_yield_percent` | The annual dividend yield represented as a percentage of the current share price. |
| `isin` | The 12-character International Securities Identification Number assigned to the stock. |
| `last_updated` | Timestamp indicating when the quote data was last updated, in YYYY-MM-DD HH:MM:SS format. |

### Notes

- The required `sc_id` can be identified using the [moneycontrol/search](search.md) endpoint.
- Specify `exchange` as `nse` or `bse` to target data from a specific exchange.
- Detailed historical balance sheets and profit/loss statements can be retrieved via [moneycontrol/get-stock-financials](get-stock-financials.md).
- Data comes from Moneycontrol and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/moneycontrol/get-stock-quote.json`](../../../catalog/models/moneycontrol/get-stock-quote.json) · Store page: https://www.sandbase.ai/model/moneycontrol/get-stock-quote
