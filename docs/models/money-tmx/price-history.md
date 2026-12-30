# TMX Money Price History API: pricing, parameters and code examples

`money-tmx/price-history` · data API · TMX Money · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tmx-money.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=money-tmx%2Fprice-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need historical daily prices for a TSX/TSXV symbol.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=money-tmx%2Fprice-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=money-tmx%2Fprice-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "money-tmx/price-history", "start": "2026-09-01", "symbol": "SHOP"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('money-tmx/price-history', {'start': '2026-09-01', 'symbol': 'SHOP'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("money-tmx/price-history", {
  "start": "2026-09-01",
  "symbol": "SHOP"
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
	result, err := c.Run(ctx, "money-tmx/price-history", sandbase.Params{
		"start": "2026-09-01",
		"symbol": "SHOP",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/money-tmx/price-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `end` | string |  | Last day, YYYY-MM-DD; defaults to today. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `limit` | number |  | Maximum number of bars returned by the site (newest first).  |
| `start` | string | yes | First day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `symbol` | string | yes | Symbol as shown on money.tmx.com: TSX/TSXV ticker (SHOP, RY, BAM.A), `:US` for a US listing (SHOP:US), `^` for an index (^TSX), `$` for FX ($CADUSD). Pattern: ^[A-Za-z0-9.^$/:-]{1,24}$.  |

## Details

This API returns historical daily price bars, including open, high, low, close, volume, and VWAP, for a given instrument over a specified date range. It requires a symbol parameter and accepts optional start and end dates as well as a bar limit. Prices are adjusted and returned in reverse chronological order.

### Use cases

- Plotting historical candlestick and volume charts for TSX- and TSXV-listed equities.
- Backtesting trading models against daily open, high, low, and close data.
- Calculating historical volatility and volume-weighted average prices for risk evaluation.
- Tracking historical performance for Canadian market indices and currency pairs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/money-tmx/price-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"end": "2026-09-05", "start": "2026-09-01", "symbol": "SHOP"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `end` | string | No | Last day, YYYY-MM-DD; defaults to today. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Maximum number of bars returned by the site (newest first). |
| `start` | string | Yes | First day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `symbol` | string | Yes | Symbol as shown on money.tmx.com: TSX/TSXV ticker (SHOP, RY, BAM.A), `:US` for a US listing (SHOP:US), `^` for an index (^TSX), `$` for FX ($CADUSD). Pattern: ^[A-Za-z0-9.^$/:-]{1,24}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "adjusted": true,
  "bars": [
    {
      "change": -0.2,
      "change_percent": -0.1,
      "close": 200.76,
      "date": "2026-09-04",
      "high": 206.91,
      "low": 200.4,
      "open": 200.4,
      "trade_value": 225527926.01,
      "trades": 7056,
      "volume": 1112041,
      "vwap": 202.8126
    }
  ],
  "count": 4,
  "end": "2026-09-05",
  "observed_at_ms": 1798477683785,
  "source_url": "https://money.tmx.com/en/quote/SHOP",
  "start": "2026-09-01",
  "symbol": "SHOP"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `adjusted` | Indicates whether the returned historical prices are adjusted for corporate actions such as stock splits. |
| `bars[].date` | Trading session date in YYYY-MM-DD format. |
| `bars[].close` | Final traded price at the end of the session. |
| `bars[].volume` | Total number of shares or units traded during the session. |
| `bars[].trade_value` | Total monetary value of trades executed during the session. |
| `bars[].trades` | Total count of completed transactions during the session. |
| `bars[].vwap` | Volume-weighted average price for the day. |
| `bars[].change_percent` | Percentage change in the closing price relative to the previous trading day. |
| `count` | Total number of daily price bars included in the response. |

### Notes

- Date parameters `start` and `end` require the `YYYY-MM-DD` format; `end` defaults to today if omitted.
- Symbols accept standard TSX/TSXV tickers (e.g., `SHOP`), US tickers with `:US`, indices prefixed with `^` (e.g., `^TSX`), and FX pairs prefixed with `$` (e.g., `$CADUSD`).
- Queries for valid symbols with no trading data in the specified range return an empty `bars` list, whereas unrecognized symbols return a `not_found` error.
- Use [money-tmx/search-symbols](search-symbols.md) to find ticker identifiers and [money-tmx/quotes](quotes.md) for current real-time quotes.
- Data comes from TMX Money and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/money-tmx/price-history.json`](../../../catalog/models/money-tmx/price-history.json) · Store page: https://www.sandbase.ai/model/money-tmx/price-history
