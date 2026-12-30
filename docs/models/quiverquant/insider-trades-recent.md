# Quiver Quantitative Insider Trades Recent API: pricing, parameters and code examples

`quiverquant/insider-trades-recent` · data API · Quiver Quantitative · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/quiver-quantitative.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=quiverquant%2Finsider-trades-recent#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Market-wide 'what did insiders buy or sell today'.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=quiverquant%2Finsider-trades-recent#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=quiverquant%2Finsider-trades-recent#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "quiverquant/insider-trades-recent"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('quiverquant/insider-trades-recent', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("quiverquant/insider-trades-recent", {});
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
	result, err := c.Run(ctx, "quiverquant/insider-trades-recent", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/quiverquant/insider-trades-recent` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of transactions to return (default 100).  |
| `ticker` | string |  | Ticker as Quiver spells it (NVDA, BRK.B). Case-insensitive. Pattern: ^[A-Za-z0-9.\-]{1,12}$.  |
| `transaction` | string |  | Transaction.  |

## Details

This API provides the latest SEC Form 4 insider trading transactions across all US publicly traded companies from a rolling window of roughly 1,000 recent filings. It accepts optional filter parameters for stock ticker, transaction type, and a maximum count of returned records.

### Use cases

- Monitoring broad market sentiment by tracking executive and director purchases across all US companies.
- Screening for large-dollar insider purchases filed within the past few trading days.
- Checking recent insider transactions executed by corporate officers at a specific company.
- Feeding real-time transaction feeds into quantitative trading strategies or alert bots.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/quiverquant/insider-trades-recent" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of transactions to return (default 100). |
| `ticker` | string | No | Ticker as Quiver spells it (NVDA, BRK.B). Case-insensitive. Pattern: ^[A-Za-z0-9.\-]{1,12}$. |
| `transaction` | string | No | Transaction. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "filters": {
    "ticker": null,
    "transaction": null
  },
  "matched": 1000,
  "observed_at_ms": 1798474618517,
  "returned": 100,
  "source_url": "https://www.quiverquant.com/insiders/",
  "total_recent": 1000,
  "trades": [
    {
      "filed_at": "Dec 28, 2026 (11:44 AM)",
      "filed_date": "2026-12-28",
      "owner": "YZILabs Management Ltd.",
      "owner_cik": "2098271",
      "owner_net_worth_estimate_usd": null,
      "price": 3.03,
      "shares": 267651,
      "stock_url": "https://www.quiverquant.com/stock/BNC/",
      "ticker": "BNC",
      "title": null,
      "transaction": "Purchase",
      "transaction_date": "2026-12-22",
      "value_usd": 809965.46
    }
  ],
  "window": "1000 most recent Form 4 transactions shown on the page"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matched` | Total number of transactions in the recent window matching the query filters. |
| `returned` | Number of transaction records included in the current response. |
| `trades[].ticker` | Company equity ticker symbol. |
| `trades[].owner` | Name of the insider, reporting owner, or management entity. |
| `trades[].title` | Corporate title or relationship of the insider to the company, or null if omitted. |
| `trades[].transaction` | Type of transaction executed, such as Purchase or Sale. |
| `trades[].transaction_date` | Date when the transaction took place, formatted as YYYY-MM-DD. |
| `trades[].price` | Execution price per share in US dollars. |
| `trades[].shares` | Number of shares traded. |
| `trades[].value_usd` | Total gross value of the transaction in US dollars. |

### Notes

- Results are restricted to a fixed sliding window of the ~1,000 most recent transactions across the market; for full historical records of a single company, use [quiverquant/stock-insider-trades](stock-insider-trades.md).
- The `ticker` parameter is case-insensitive and accepts standard US symbols up to 12 characters, including dotted share classes like BRK.B.
- The `limit` parameter controls how many records are returned (default 100), but standard offset pagination is not supported.
- Data comes from Quiver Quantitative and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/quiverquant/insider-trades-recent.json`](../../../catalog/models/quiverquant/insider-trades-recent.json) · Store page: https://www.sandbase.ai/model/quiverquant/insider-trades-recent
