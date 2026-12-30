# Quiver Quantitative Stock Quote API: pricing, parameters and code examples

`quiverquant/stock-quote` · data API · Quiver Quantitative · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/quiver-quantitative.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=quiverquant%2Fstock-quote#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A quick quote; for history use stock_price_history.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=quiverquant%2Fstock-quote#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=quiverquant%2Fstock-quote#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "quiverquant/stock-quote", "ticker": "NVDA"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('quiverquant/stock-quote', {'ticker': 'NVDA'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("quiverquant/stock-quote", {
  "ticker": "NVDA"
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
	result, err := c.Run(ctx, "quiverquant/stock-quote", sandbase.Params{
		"ticker": "NVDA",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/quiverquant/stock-quote` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ticker` | string | yes | Ticker as Quiver spells it (NVDA, BRK.B). Case-insensitive. Pattern: ^[A-Za-z0-9.\-]{1,12}$.  |

## Details

This API returns the current stock price, daily price change, and market status for a specified equity. It requires a single `ticker` symbol in the request body.

### Use cases

- Displaying snapshot market quotes on an asset tracking dashboard.
- Checking whether the market is currently open before triggering downstream alerts.
- Calculating intraday portfolio valuation using current stock prices and daily change values.
- Presenting current pricing alongside alternative data feeds like insider or congressional trades.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/quiverquant/stock-quote" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ticker": "NVDA"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ticker` | string | Yes | Ticker as Quiver spells it (NVDA, BRK.B). Case-insensitive. Pattern: ^[A-Za-z0-9.\-]{1,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "USD",
  "current_price": 140.74,
  "market_status": "open",
  "observed_at_ms": 1798477696298,
  "price_update_time": "12:08 UTC-05:00",
  "source_url": "https://www.quiverquant.com/stock/NVDA/",
  "ticker": "NVDA",
  "todays_change": -1.1,
  "todays_change_pct": -0.78
}
```

### Response fields

| Field | Meaning |
|---|---|
| `currency` | Three-letter currency code for the quoted price, such as USD. |
| `current_price` | Latest observed trading price for the stock as a numeric value. |
| `market_status` | Current trading session state, such as 'open'. |
| `observed_at_ms` | Unix timestamp in milliseconds marking when the quote was retrieved. |
| `price_update_time` | Human-readable time string for the price update, formatted with a UTC offset. |
| `source_url` | Web URL for the stock's profile page on Quiver Quantitative. |
| `ticker` | Stock ticker symbol corresponding to the quote. |
| `todays_change` | Absolute price change since the prior close in the quoted currency. |
| `todays_change_pct` | Percentage price change since the prior close. |

### Notes

- The `ticker` parameter is case-insensitive and supports up to 12 alphanumeric characters, dots, and hyphens (e.g., NVDA or BRK.B).
- This endpoint provides only a real-time snapshot; for multi-day open, high, low, and close prices, use [quiverquant/stock-price-history](stock-price-history.md).
- Data comes from Quiver Quantitative and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/quiverquant/stock-quote.json`](../../../catalog/models/quiverquant/stock-quote.json) · Store page: https://www.sandbase.ai/model/quiverquant/stock-quote
