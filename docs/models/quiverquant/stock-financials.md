# Quiver Quantitative Stock Financials API: pricing, parameters and code examples

`quiverquant/stock-financials` · data API · Quiver Quantitative · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/quiver-quantitative.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=quiverquant%2Fstock-financials#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Fundamentals for a company; pass `statement` to get one statement only.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=quiverquant%2Fstock-financials#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=quiverquant%2Fstock-financials#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "quiverquant/stock-financials", "ticker": "NVDA"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('quiverquant/stock-financials', {'ticker': 'NVDA'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("quiverquant/stock-financials", {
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
	result, err := c.Run(ctx, "quiverquant/stock-financials", sandbase.Params{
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

Same call via the path form: `POST /v1/api/quiverquant/stock-financials` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ticker` | string | yes | Ticker as Quiver spells it (NVDA, BRK.B). Case-insensitive. Pattern: ^[A-Za-z0-9.\-]{1,12}$.  |
| `statement` | string |  | Return one statement only.  |

## Details

This API provides quarterly financial statement records—including income statements, balance sheets, and cash flow reports—for roughly seven recent quarters of a given stock ticker. Requests require a ticker symbol and accept an optional statement parameter to isolate a specific report type.

### Use cases

- Analyzing historical quarterly revenue and cost of revenue trends across recent quarters.
- Tracking quarterly changes in basic earnings per share (EPS).
- Extracting historical financial metrics for valuation and fundamental modeling.
- Monitoring depreciation expenses and operating line items over sequential earnings cycles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/quiverquant/stock-financials" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"statement": "income", "ticker": "NVDA"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `statement` | string | No | Return one statement only. |
| `ticker` | string | Yes | Ticker as Quiver spells it (NVDA, BRK.B). Case-insensitive. Pattern: ^[A-Za-z0-9.\-]{1,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "USD",
  "observed_at_ms": 1798477692704,
  "source_url": "https://www.quiverquant.com/stock/NVDA/",
  "statements": [
    {
      "periods": [
        {
          "end_date": "2026-10-25",
          "period_id": "Q3 2027"
        }
      ],
      "rows": [
        {
          "metric": "Cost of Revenue",
          "row_type": "normal",
          "values": [
            {
              "period_id": "Q3 2027",
              "value": 29168000000
            }
          ]
        }
      ],
      "statement": "income"
    }
  ],
  "ticker": "NVDA"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `currency` | Three-letter currency code for the financial values, such as USD. |
| `observed_at_ms` | Unix timestamp in milliseconds when the data was retrieved or recorded. |
| `ticker` | Stock ticker symbol matching the request. |
| `statements[].statement` | The name of the financial report, such as income. |
| `statements[].periods[].period_id` | Identifier for the fiscal reporting quarter and year, such as Q3 2027. |
| `statements[].periods[].end_date` | Calendar end date of the fiscal period in YYYY-MM-DD format. |
| `statements[].rows[].metric` | Name of the reported financial line item, such as Cost of Revenue or EPS (Basic). |
| `statements[].rows[].row_type` | Category of the line item, such as normal or adjusted. |
| `statements[].rows[].values[].value` | Numeric reported figure for the metric during the corresponding period. |

### Notes

- The ticker parameter is case-insensitive and accepts symbols 1 to 12 characters long, including letters, numbers, dots, and hyphens (e.g., BRK.B).
- Use the optional statement parameter (e.g., income) to retrieve only one statement type rather than all available statements.
- To pair financial statement metrics with pricing data, combine this endpoint with [quiverquant/stock-quote](stock-quote.md) or [quiverquant/stock-price-history](stock-price-history.md).
- Data comes from Quiver Quantitative and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/quiverquant/stock-financials.json`](../../../catalog/models/quiverquant/stock-financials.json) · Store page: https://www.sandbase.ai/model/quiverquant/stock-financials
