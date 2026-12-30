# 10jqka China Stock Fundamentals Get Financial Statement API: pricing, parameters and code examples

`www-10jqka-com-cn/get-financial-statement` · data API · 10jqka China Stock Fundamentals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/10jqka-china-stock-fundamentals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=www-10jqka-com-cn%2Fget-financial-statement#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Inspecting line-item balance sheet, income statement, or cash flow statement data for a mainland China A-share stock.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=www-10jqka-com-cn%2Fget-financial-statement#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=www-10jqka-com-cn%2Fget-financial-statement#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "www-10jqka-com-cn/get-financial-statement", "code": "600519", "statement": "debt"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('www-10jqka-com-cn/get-financial-statement', {'code': '600519', 'statement': 'debt'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("www-10jqka-com-cn/get-financial-statement", {
  "code": "600519",
  "statement": "debt"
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
	result, err := c.Run(ctx, "www-10jqka-com-cn/get-financial-statement", sandbase.Params{
		"code": "600519",
		"statement": "debt",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/www-10jqka-com-cn/get-financial-statement` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code` | string | yes | 6-digit mainland China A-share stock code (e.g. '600519'). Pattern: ^[0-9]{6}$.  |
| `period` | string |  | Reporting cadence: 'report' (cumulative), 'year' (annual), or 'simple' (single-quarter).  |
| `statement` | string | yes | Financial statement type: 'debt' (balance sheet), 'benefit' (income statement), or 'cash' (cash flow statement).  |
| `metrics_limit` | number |  | Maximum line items to return.  |
| `periods_limit` | number |  | Number of most recent reporting periods to include per line item.  |

## Details

This API retrieves line-item financial statement data for mainland China A-share stocks across reporting periods. It accepts a 6-digit stock code and statement type—balance sheet ('debt'), income statement ('benefit'), or cash flow statement ('cash')—with optional parameters to configure reporting cadence and item limits. The response provides structured metrics, measurement units, and period-by-period values.

### Use cases

- Extracting historical balance sheet items like total assets, liabilities, and equity for solvency analysis.
- Auditing revenue and net profit line items from income statements for fundamental valuation modeling.
- Tracking operating, investing, and financing cash flows across consecutive quarterly reporting cycles.
- Evaluating multi-year capital structure and balance trends before making equity investment decisions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/www-10jqka-com-cn/get-financial-statement" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "600519", "statement": "debt"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | Yes | 6-digit mainland China A-share stock code (e.g. '600519'). Pattern: ^[0-9]{6}$. |
| `metrics_limit` | number | No | Maximum line items to return. |
| `period` | string | No | Reporting cadence: 'report' (cumulative), 'year' (annual), or 'simple' (single-quarter). |
| `periods_limit` | number | No | Number of most recent reporting periods to include per line item. |
| `statement` | string | Yes | Financial statement type: 'debt' (balance sheet), 'benefit' (income statement), or 'cash' (cash flow statement). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "code": "600519",
  "metrics": [
    {
      "name": "*所有者权益（或股东权益）合计",
      "unit": "元",
      "values": [
        {
          "period": "2026-09-30",
          "value": "2804.22亿"
        }
      ]
    }
  ],
  "period": "report",
  "periods": [
    "2026-09-30"
  ],
  "returned": 40,
  "source_url": "https://basic.10jqka.com.cn/api/stock/finance/600519_debt.json",
  "statement": "debt"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | The 6-digit mainland China A-share stock code. |
| `statement` | The financial statement type returned ('debt' for balance sheet, 'benefit' for income statement, or 'cash' for cash flow statement). |
| `period` | The reporting cadence of the statement, such as 'report' (cumulative), 'year' (annual), or 'simple' (single-quarter). |
| `periods[]` | A list of reporting period end dates in YYYY-MM-DD format included in the statement data. |
| `returned` | The total number of financial line-item metrics included in the response. |
| `source_url` | The underlying URL location of the raw financial statement document. |
| `metrics[].name` | The name of the accounting line item or heading in Chinese. |
| `metrics[].unit` | The currency or scale unit applied to the metric, such as Chinese Yuan (元). |
| `metrics[].values[].period` | The end date of the reporting period for the specific value in YYYY-MM-DD format. |
| `metrics[].values[].value` | The reported financial value as a string, often including Chinese unit suffixes such as 亿 (hundred million). |

### Notes

- Stock codes must be exactly 6 numeric digits matching the regex pattern ^[0-9]{6}$.
- Reported amounts in the values array are returned as formatted strings containing Chinese scale suffixes (such as 亿) rather than raw numbers.
- The output size can be tuned by passing 'metrics_limit' for maximum line items and 'periods_limit' for historical period count.
- For standardized financial ratios and calculated metrics instead of full line items, use [www-10jqka-com-cn/get-financial-indicators](get-financial-indicators.md).
- Data comes from 10jqka China Stock Fundamentals and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/www-10jqka-com-cn/get-financial-statement.json`](../../../catalog/models/www-10jqka-com-cn/get-financial-statement.json) · Store page: https://www.sandbase.ai/model/www-10jqka-com-cn/get-financial-statement
