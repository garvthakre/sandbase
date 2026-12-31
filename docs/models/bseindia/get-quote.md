# BSE India Equity Quotes API: pricing, parameters and code examples

`bseindia/get-quote` · data API · BSE India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bse-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bseindia%2Fget-quote#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a scrip code and need the current quote, identity or fundamentals of a listed equity.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bseindia%2Fget-quote#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bseindia%2Fget-quote#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bseindia/get-quote", "scripcode": "500325"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bseindia/get-quote', {'scripcode': '500325'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bseindia/get-quote", {
  "scripcode": "500325"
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
	result, err := c.Run(ctx, "bseindia/get-quote", sandbase.Params{
		"scripcode": "500325",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bseindia/get-quote` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `scripcode` | string | yes | 6-digit BSE scrip code, e.g. 500325 (Reliance Industries). Get it from search_securities. Pattern: ^[0-9]{6}$.  |

## Details

This API returns the current trading quote, security master details, price ranges, and valuation ratios for an equity listed on the BSE. It requires a single 6-digit numeric BSE scrip code as input.

### Use cases

- Display current last traded prices, day OHLC, and daily net change on portfolio tracking screens.
- Monitor daily delivery volume and deliverable percentage to assess market participant interest.
- Retrieve standalone and consolidated valuation multiples such as PE, PB, and EPS for stock screening.
- Verify security reference metadata including ISIN, industry classification, face value, and index membership.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bseindia/get-quote" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"scripcode": "500325"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `scripcode` | string | Yes | 6-digit BSE scrip code, e.g. 500325 (Reliance Industries). Get it from search_securities. Pattern: ^[0-9]{6}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "Listed",
  "currency": "INR",
  "delivery": {
    "deliverable_pct": 45.28,
    "deliverable_qty": 119615,
    "qty_traded": 264181,
    "trade_date": "28 Dec 2026 |16:00"
  },
  "face_value": 10,
  "group": "A",
  "index": "BSE SENSEX",
  "industry": "Refineries & Marketing",
  "isin": "INE002A01018",
  "name": "Reliance Industries Ltd",
  "observed_at_ms": 1798474665248,
  "price": {
    "as_of": "28 Dec 26 | 16:00",
    "change": -0.65,
    "high": 1237.8,
    "low": 1221.45,
    "ltp": 1227.15,
    "open": 1228,
    "pct_change": -0.05,
    "prev_close": 1227.8
  },
  "price_band": {
    "date": "28 Dec 2026",
    "lower": 1104.45,
    "pct_lower": 10,
    "pct_upper": 10,
    "upper": 1349.85
  },
  "range": {
    "month_high": 1390.9,
    "month_low": 1219.5,
    "week52_high": 1611.2,
    "week52_high_date": "05/01/2026",
    "week52_low": 1152.3,
    "week52_low_date": "13/10/2026",
    "week_high": 1237.8,
    "week_low": 1221.45
  },
  "ratios": {
    "cash_eps": 45.92,
    "consolidated": {
      "cash_eps": 114.89,
      "eps": 70.66,
      "pb": null,
      "pe": 17.37,
      "roe": null
    },
    "eps": 33.58,
    "npm_pct": 8.79,
    "opm_pct": 15.05,
    "pb": 3.17,
    "pe": 36.54,
    "roe": 8.67
  },
  "scripcode": "500325",
  "sector": "Energy",
  "security_id": "RELIANCE",
  "settlement_type": "T+1",
  "trading": {
    "circuit_limit": "2,64,181.00/1,104.45",
    "ex_date": "05 Jun 2026",
    "market_cap_free_float_cr": 817462.71,
    "market_cap_full_cr": 1660645.49,
    "traded_qty_lakh": 2.64,
    "turnover_cr": 32.48,
    "two_week_avg_qty_lakh": 5.77,
    "wap": 1229.64
  },
  "url": "https://www.bseindia.com/stock-share-price/reliance-industries-ltd/reliance/500325/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `price.ltp` | Last traded price of the security in INR. |
| `price.change` | Absolute price change relative to the previous closing price in INR. |
| `delivery.deliverable_pct` | Percentage of total traded quantity that resulted in physical delivery. |
| `price_band.upper` | Maximum price boundary permitted for the security during the trading session in INR. |
| `range.week52_high` | Highest traded price recorded over the past 52 weeks in INR. |
| `ratios.pe` | Standalone price-to-earnings ratio. |
| `ratios.consolidated.pe` | Consolidated price-to-earnings ratio. |
| `trading.market_cap_full_cr` | Full market capitalization of the company in crores INR. |
| `trading.wap` | Volume-weighted average price for the session in INR. |

### Notes

- The `scripcode` parameter must be a 6-digit numeric string formatted according to the pattern `^[0-9]{6}$`.
- You can look up unknown scrip codes by company name or ticker using [bseindia/search-securities](search-securities.md).
- To access historical daily price movements rather than intraday snapshots, use [bseindia/get-price-history](get-price-history.md).
- Data comes from BSE India and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bseindia/get-quote.json`](../../../catalog/models/bseindia/get-quote.json) · Store page: https://www.sandbase.ai/model/bseindia/get-quote
