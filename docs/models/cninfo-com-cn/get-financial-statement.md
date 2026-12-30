# Cninfo Get Financial Statement API: pricing, parameters and code examples

`cninfo-com-cn/get-financial-statement` · data API · Cninfo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cninfo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cninfo-com-cn%2Fget-financial-statement#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Multi-year revenue, profit, asset or cash-flow figures for a Chinese listed company without opening the PDFs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cninfo-com-cn%2Fget-financial-statement#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cninfo-com-cn%2Fget-financial-statement#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cninfo-com-cn/get-financial-statement", "statement": "income", "stock_code": "600519"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cninfo-com-cn/get-financial-statement', {'statement': 'income', 'stock_code': '600519'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cninfo-com-cn/get-financial-statement", {
  "statement": "income",
  "stock_code": "600519"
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
	result, err := c.Run(ctx, "cninfo-com-cn/get-financial-statement", sandbase.Params{
		"statement": "income",
		"stock_code": "600519",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cninfo-com-cn/get-financial-statement` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `statement` | string | yes | Statement.  |
| `stock_code` | string | yes | Security code as cninfo uses it: 6-digit A share (600519, 000001, 300750) or 5-digit Hong Kong code (00700). Pattern: ^[0-9A-Za-z]{4,8}$.  |

## Details

This API retrieves multi-year financial statements for Chinese listed companies by stock code and statement type. It returns line items structured across four reporting timeframes: annual, half-year, first quarter, and cumulative third quarter. Monetary values are reported in 万元 (10,000 CNY) across up to five fiscal years.

### Use cases

- Extract historical annual revenue and operating costs for trend analysis without downloading PDF reports.
- Compare quarterly revenue progression between Q1, half-year, and Q3 cumulative statements.
- Ingest income statement, balance sheet, or cash-flow statement data into automated financial modeling pipelines.
- Track year-over-year operating profit growth across consecutive fiscal periods.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cninfo-com-cn/get-financial-statement" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"statement": "income", "stock_code": "600519"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `statement` | string | Yes | Statement. |
| `stock_code` | string | Yes | Security code as cninfo uses it: 6-digit A share (600519, 000001, 300750) or 5-digit Hong Kong code (00700). Pattern: ^[0-9A-Za-z]{4,8}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "annual": [
    {
      "label": "营业总收入",
      "values": [
        {
          "period": "2025",
          "value": 17205417.19
        }
      ]
    }
  ],
  "currency": "CNY",
  "half_year": [
    {
      "label": "营业总收入",
      "values": [
        {
          "period": "2026",
          "value": 9227807.21
        }
      ]
    }
  ],
  "name": "贵州茅台",
  "observed_at_ms": 1798474748106,
  "q1": [
    {
      "label": "营业总收入",
      "values": [
        {
          "period": "2026",
          "value": 5470291.24
        }
      ]
    }
  ],
  "q3": [
    {
      "label": "营业总收入",
      "values": [
        {
          "period": "2026",
          "value": 13328365.25
        }
      ]
    }
  ],
  "source_url": "https://www.cninfo.com.cn/data20/financialData/getIncomeStatement?scode=600519&sign=1",
  "statement": "income",
  "statement_template": 1,
  "stock_code": "600519",
  "unit": "万元"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `stock_code` | The security code of the issuer, such as a 6-digit A-share or 5-digit Hong Kong stock ticker. |
| `name` | The Chinese corporate name of the listed company. |
| `statement` | The requested financial statement category, such as income, balance sheet, or cash flow. |
| `currency` | The currency unit used for the figures, typically CNY. |
| `unit` | The scale multiplier for all financial values, specifically 万元 (10,000 CNY). |
| `annual[].label` | The standard Chinese financial accounting line item name for the annual statement. |
| `annual[].values[].period` | The reporting fiscal year associated with the stated value. |
| `annual[].values[].value` | The financial amount recorded for the specified fiscal period, expressed in 万元. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the statement record was collected. |
| `source_url` | The direct source URL where the underlying data table was accessed. |

### Notes

- The `stock_code` parameter must be an alphanumeric identifier between 4 and 8 characters, typically a 6-digit mainland A-share code (like 600519) or a 5-digit Hong Kong code.
- Reported metrics represent cumulative totals for interim periods (Q1, half-year, and Q3) rather than isolated quarterly increments.
- For per-share metrics, profitability ratios, and operational multiples rather than raw statement line items, use [cninfo-com-cn/get-key-indicators](get-key-indicators.md).
- Data comes from Cninfo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cninfo-com-cn/get-financial-statement.json`](../../../catalog/models/cninfo-com-cn/get-financial-statement.json) · Store page: https://www.sandbase.ai/model/cninfo-com-cn/get-financial-statement
