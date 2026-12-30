# Marketstack Corporate Actions Splits API: pricing, parameters and code examples

`marketstack/corporate-actions-splits` · data API · Marketstack · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/marketstack.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=marketstack%2Fcorporate-actions-splits#inspect)

**Price:** variable (reference: $0.02) · **Modes:** sync

Read the stock split history of one ticker: the date, the ratio such as 4-for-1, and the numeric factor.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.02)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=marketstack%2Fcorporate-actions-splits#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=marketstack%2Fcorporate-actions-splits#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "marketstack/corporate-actions-splits", "symbols": "AAPL"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('marketstack/corporate-actions-splits', {'symbols': 'AAPL'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("marketstack/corporate-actions-splits", {
  "symbols": "AAPL"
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
	result, err := c.Run(ctx, "marketstack/corporate-actions-splits", sandbase.Params{
		"symbols": "AAPL",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/marketstack/corporate-actions-splits` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Order by date. DESC, newest first, is the default.  |
| `limit` | number |  | Rows per page, from 1 to 100. Default 100. The request costs the same whatever the row count.  |
| `offset` | number |  | Rows to skip for the next page. Default 0.  |
| `date_to` | string |  | Latest date, YYYY-MM-DD.  |
| `symbols` | string | yes | One ticker, such as AAPL. A comma-separated list is not accepted. Use a hyphen for a class share, such as BRK-B.  |
| `date_from` | string |  | Earliest date, YYYY-MM-DD.  |

## Details

This API returns the historical stock split records for a single equity ticker, including the execution date and the numeric split multiplier. Requests require a single stock symbol, with optional parameters for date filtering, sorting, and pagination. Results are sorted with the most recent split events first by default.

### Use cases

- Adjusting raw historical share prices and trading volumes prior to a split event.
- Auditing corporate actions to calculate cost basis and share counts for investment portfolios.
- Verifying historical share multiplier changes when modeling long-term equity performance.
- Updating securities master records after an announced forward or reverse stock split.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/marketstack/corporate-actions-splits" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbols": "AAPL"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `symbols` | string | Yes | One ticker, such as AAPL. A comma-separated list is not accepted. Use a hyphen for a class share, such as BRK-B. |
| `sort` | string | No | Order by date. DESC, newest first, is the default. |
| `date_from` | string | No | Earliest date, YYYY-MM-DD. |
| `date_to` | string | No | Latest date, YYYY-MM-DD. |
| `limit` | number | No | Rows per page, from 1 to 100. Default 100. The request costs the same whatever the row count. |
| `offset` | number | No | Rows to skip for the next page. Default 0. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": [
    {
      "date": "2020-08-31",
      "split_factor": 4,
      "stock_split": null,
      "symbol": "AAPL"
    }
  ],
  "pagination": {
    "count": 5,
    "limit": 100,
    "offset": 0,
    "total": 5
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data[].date` | The effective execution date of the stock split in YYYY-MM-DD format. |
| `data[].split_factor` | The numeric multiplier applied to the share count, such as 4 for a 4-for-1 split. |
| `data[].stock_split` | The textual ratio description of the split, or null if only the numeric factor is provided. |
| `data[].symbol` | The stock ticker symbol associated with the corporate action. |
| `pagination.count` | The number of split records returned in the current response page. |
| `pagination.limit` | The maximum number of records allowed per page, between 1 and 100. |
| `pagination.offset` | The number of records skipped from the beginning of the dataset. |
| `pagination.total` | The total number of recorded split events found for the requested query. |

### Notes

- The symbols parameter accepts only one ticker at a time; comma-separated lists are not supported, and share classes use hyphens (such as BRK-B).
- Pagination is configured using limit (up to 100, default 100) and offset (default 0).
- Date range filters date_from and date_to must be supplied in YYYY-MM-DD format.
- To retrieve cash payout corporate actions, use [marketstack/corporate-actions-dividends](corporate-actions-dividends.md), or fetch split-adjusted historical quotes via [marketstack/prices-eod](prices-eod.md).
- Data comes from Marketstack and is returned as the source publishes it.

### Pricing

$0.02 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/marketstack/corporate-actions-splits.json`](../../../catalog/models/marketstack/corporate-actions-splits.json) · Store page: https://www.sandbase.ai/model/marketstack/corporate-actions-splits
