# Marketstack Corporate Actions Dividends API: pricing, parameters and code examples

`marketstack/corporate-actions-dividends` · data API · Marketstack · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/marketstack.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=marketstack%2Fcorporate-actions-dividends#inspect)

**Price:** variable (reference: $0.02) · **Modes:** sync

Read the dividend history of one stock ticker: amount, ex-dividend, record, payment, and declaration dates, and frequency.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.02)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=marketstack%2Fcorporate-actions-dividends#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=marketstack%2Fcorporate-actions-dividends#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "marketstack/corporate-actions-dividends", "symbols": "AAPL"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('marketstack/corporate-actions-dividends', {'symbols': 'AAPL'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("marketstack/corporate-actions-dividends", {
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
	result, err := c.Run(ctx, "marketstack/corporate-actions-dividends", sandbase.Params{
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

Same call via the path form: `POST /v1/api/marketstack/corporate-actions-dividends` with the body above minus `model`.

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

This API returns historical dividend records for a single equity ticker, including payout amounts, distribution frequency, and key corporate action dates. Requests accept a single stock symbol along with optional date filters, sorting order, and pagination parameters. Results are returned with newest events first by default.

### Use cases

- Calculate historical dividend yield trends for a stock across multiple fiscal years.
- Track upcoming payout timelines using ex-dividend, record, and payment dates.
- Audit historical cash distributions for corporate accounting or tax reporting.
- Adjust historical portfolio return calculations alongside stock split events.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/marketstack/corporate-actions-dividends" \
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
      "date": "2026-11-12",
      "declaration_date": "2026-11-02 00:00:00",
      "distr_freq": "q",
      "dividend": 0.27,
      "payment_date": "2026-11-16 05:00:00",
      "record_date": "2026-11-12 05:00:00",
      "symbol": "AAPL"
    }
  ],
  "pagination": {
    "count": 94,
    "limit": 100,
    "offset": 0,
    "total": 94
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data[].date` | The ex-dividend date formatted as YYYY-MM-DD. |
| `data[].declaration_date` | The timestamp when the dividend distribution was announced by the company. |
| `data[].distr_freq` | The distribution frequency code, such as 'q' for quarterly payouts. |
| `data[].dividend` | The cash dividend payout per share denominated in the security's trading currency. |
| `data[].payment_date` | The timestamp when the dividend is disbursed to eligible shareholders. |
| `data[].record_date` | The timestamp determining which shareholders are officially eligible to receive the dividend. |
| `data[].symbol` | The stock ticker symbol associated with the dividend record. |
| `pagination.count` | The number of dividend records returned in the current response page. |
| `pagination.limit` | The maximum number of records requested per page, ranging between 1 and 100. |
| `pagination.total` | The total number of historical dividend records available for the given query. |

### Notes

- The `symbols` parameter accepts only one ticker symbol at a time; comma-separated lists are not supported, and share classes must use a hyphen (e.g., BRK-B).
- Pagination is controlled using `limit` (up to 100 rows per request) and `offset` to page through results.
- To adjust price series for corporate actions or review stock splits, refer to [marketstack/corporate-actions-splits](corporate-actions-splits.md) and [marketstack/prices-eod](prices-eod.md).
- Data comes from Marketstack and is returned as the source publishes it.

### Pricing

$0.02 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/marketstack/corporate-actions-dividends.json`](../../../catalog/models/marketstack/corporate-actions-dividends.json) · Store page: https://www.sandbase.ai/model/marketstack/corporate-actions-dividends
