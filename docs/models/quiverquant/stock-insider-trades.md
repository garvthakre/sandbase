# Quiver Quantitative Stock Insider Trades API: pricing, parameters and code examples

`quiverquant/stock-insider-trades` · data API · Quiver Quantitative · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/quiver-quantitative.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=quiverquant%2Fstock-insider-trades#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who inside a company bought or sold its stock.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=quiverquant%2Fstock-insider-trades#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=quiverquant%2Fstock-insider-trades#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "quiverquant/stock-insider-trades", "ticker": "NVDA"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('quiverquant/stock-insider-trades', {'ticker': 'NVDA'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("quiverquant/stock-insider-trades", {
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
	result, err := c.Run(ctx, "quiverquant/stock-insider-trades", sandbase.Params{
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

Same call via the path form: `POST /v1/api/quiverquant/stock-insider-trades` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of transactions to return (default 100).  |
| `ticker` | string | yes | Ticker as Quiver spells it (NVDA, BRK.B). Case-insensitive. Pattern: ^[A-Za-z0-9.\-]{1,12}$.  |

## Details

This API returns SEC Form 4 insider trading records for a specified public company. It details share purchases and sales by company executives, directors, and major holders, requiring a ticker symbol and an optional limit.

### Use cases

- Tracking open-market stock purchases and sales by corporate executives and directors.
- Monitoring changes in post-transaction equity holdings for key insiders.
- Calculating the aggregate dollar volume of insider dispositions and acquisitions over time.
- Auditing insider trading frequency prior to major corporate earnings or announcements.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/quiverquant/stock-insider-trades" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ticker": "NVDA"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of transactions to return (default 100). |
| `ticker` | string | Yes | Ticker as Quiver spells it (NVDA, BRK.B). Case-insensitive. Pattern: ^[A-Za-z0-9.\-]{1,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798477693406,
  "returned": 100,
  "source_url": "https://www.quiverquant.com/stock/NVDA/",
  "ticker": "NVDA",
  "total": 1676,
  "trades": [
    {
      "filed_at": "2026-12-16T18:04:49",
      "owner": "Teter Timothy S.",
      "owner_cik": "1696841",
      "owner_net_worth_estimate_usd": 668478380.9787999,
      "price": 129.1612,
      "shares": 9134,
      "shares_held_after": 2657660,
      "title": "EVP, General Counsel and Sec",
      "transaction": "Sale",
      "transaction_date": "2026-12-14",
      "value_usd": 1179758.4008000002
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `ticker` | The stock ticker symbol associated with the query. |
| `total` | The total number of historical insider transactions recorded for the ticker. |
| `trades[].owner` | The full name of the reporting corporate insider. |
| `trades[].title` | The officer title or corporate role of the reporting insider. |
| `trades[].transaction` | The classification of the trade, such as Sale or Buy. |
| `trades[].shares` | The quantity of shares bought or sold in the transaction. |
| `trades[].price` | The execution price per share in USD. |
| `trades[].shares_held_after` | The total number of shares owned by the insider following the transaction. |
| `trades[].transaction_date` | The date the trade took place, formatted as YYYY-MM-DD. |
| `trades[].filed_at` | The timestamp when the Form 4 was filed with the SEC, in ISO 8601 format. |

### Notes

- The ticker parameter is case-insensitive and supports letters, numbers, periods, and hyphens up to 12 characters (e.g., BRK.B).
- Results are capped by the limit parameter, which defaults to 100 transactions.
- To view recent trades across all market tickers rather than a specific company, use [quiverquant/insider-trades-recent](insider-trades-recent.md).
- Data comes from Quiver Quantitative and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/quiverquant/stock-insider-trades.json`](../../../catalog/models/quiverquant/stock-insider-trades.json) · Store page: https://www.sandbase.ai/model/quiverquant/stock-insider-trades
