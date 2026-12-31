# TipRanks Stock Analyst Ratings API: pricing, parameters and code examples

`tipranks/get-stock` · data API · TipRanks · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tipranks.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tipranks%2Fget-stock#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Answer what analysts think of a stock: rating, price target, Smart Score.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tipranks%2Fget-stock#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tipranks%2Fget-stock#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tipranks/get-stock", "ticker": "AAPL"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tipranks/get-stock', {'ticker': 'AAPL'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tipranks/get-stock", {
  "ticker": "AAPL"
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
	result, err := c.Run(ctx, "tipranks/get-stock", sandbase.Params{
		"ticker": "AAPL",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tipranks/get-stock` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A tipranks.com stock or ETF page URL, e.g. https://www.tipranks.com/stocks/aapl/forecast or https://www.tipranks.com/etf/spy. Give exactly one of ticker or url.  |
| `ticker` | string |  | TipRanks ticker, e.g. AAPL, BRK.B, or an exchange-prefixed listing such as GB:0LQQ or DE:VODI (as returned by search_stocks). Give exactly one of ticker or url.  |

## Details

Returns detailed TipRanks metrics for a stock or ETF, including Wall Street analyst consensus ratings, 12-month price targets, Smart Score ratings, and factor sentiment signals. It also provides core financial data such as price quotes, P/E ratio, market cap, and recent or upcoming earnings estimates. The request requires either a valid ticker symbol or a tipranks.com page URL.

### Use cases

- Display analyst consensus ratings and price targets on an equity research dashboard.
- Screen assets using quantitative factor signals such as hedge fund trends, insider actions, and news sentiment.
- Monitor upcoming earnings dates and EPS estimates alongside current price multiples.
- Retrieve current market quotes and 52-week trading ranges for a given ticker.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tipranks/get-stock" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ticker": "AAPL"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ticker` | string | No | TipRanks ticker, e.g. AAPL, BRK.B, or an exchange-prefixed listing such as GB:0LQQ or DE:VODI (as returned by search_stocks). Give exactly one of ticker or url. |
| `url` | string | No | A tipranks.com stock or ETF page URL, e.g. https://www.tipranks.com/stocks/aapl/forecast or https://www.tipranks.com/etf/spy. Give exactly one of ticker or url. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "analyst_consensus": {
    "buy": 15,
    "hold": 7,
    "rating": "buy",
    "score": 4,
    "sell": 6,
    "total": 28
  },
  "dividend": 0.27,
  "dividend_yield_percent": 0.31,
  "exchange_mic": "XNAS",
  "high_52_weeks": 360.83,
  "isin": "US0378331005",
  "last_earnings": {
    "date": null,
    "eps_estimate": 1.989,
    "eps_reported": 2.1,
    "period_ending": null
  },
  "low_52_weeks": 243.42,
  "market_cap": 5023339422849,
  "name": "Apple",
  "next_earnings": {
    "date": "2027-02-04",
    "eps_estimate": 2.899,
    "eps_reported": null,
    "period_ending": "Dec 2026"
  },
  "observed_at_ms": 1798477665268,
  "pe_ratio": 38.365,
  "price_target": 344.2930769230769,
  "price_target_upside_percent": 0.05,
  "quote": {
    "after_hours": null,
    "change": -1.55,
    "change_percent": -0.45,
    "currency": "USD",
    "day_high": 347.99,
    "day_low": 342.7,
    "eps": 8.98,
    "is_market_open": true,
    "last_trade": "2026-12-28T17:07:21Z",
    "market_cap": "5,023.34B",
    "open": 346.92,
    "pe": 38.365,
    "pre_market": null,
    "price": 344.115,
    "volume": "7.99M"
  },
  "sector": "Technology",
  "sentiment": {
    "analyst_consensus": "ModerateBuy",
    "blogger_bullish_percent": null,
    "blogger_consensus": "Neutral",
    "hedge_fund_trend": "Sell",
    "insider_trend": "Sell",
    "investor_sentiment": "Negative",
    "news_bullish_percent": null,
    "news_sentiment": "Bullish",
    "technical_sma": null
  },
  "smart_score": 6,
  "ticker": "AAPL",
  "top_analyst_consensus": {
    "buy": 11,
    "hold": 5,
    "rating": "buy",
    "score": 4,
    "sell": 5,
    "total": 21
  },
  "top_analyst_price_target": 341.98,
  "type": "stock",
  "url": "https://www.tipranks.com/stocks/aapl/forecast"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `analyst_consensus.rating` | Overall analyst consensus recommendation, such as 'buy', 'hold', or 'sell'. |
| `price_target` | Average 12-month price target predicted across all tracked analysts in the quote currency. |
| `price_target_upside_percent` | Projected percentage gain or loss from the current price to the average target price. |
| `smart_score` | TipRanks quantitative score ranking the stock from 1 (underperform) to 10 (outperform). |
| `sentiment.insider_trend` | Directional transaction trend of corporate insiders, such as 'Buy' or 'Sell'. |
| `quote.price` | Latest traded share price in the currency indicated by quote.currency. |
| `next_earnings.date` | Estimated or scheduled date for the next earnings release formatted as YYYY-MM-DD. |
| `top_analyst_consensus.score` | Numerical rating score calculated exclusively from top-performing analysts. |

### Notes

- You must provide exactly one parameter: either 'ticker' (e.g., 'AAPL' or exchange-prefixed like 'DE:VODI') or a full 'url'.
- If you only have a company name rather than a valid symbol, locate the ticker using [tipranks/search-stocks](search-stocks.md) first.
- Fields such as earnings dates or specific sentiment metrics evaluate to null when data is unavailable or not applicable for the asset type.
- Data comes from TipRanks and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tipranks/get-stock.json`](../../../catalog/models/tipranks/get-stock.json) · Store page: https://www.sandbase.ai/model/tipranks/get-stock
