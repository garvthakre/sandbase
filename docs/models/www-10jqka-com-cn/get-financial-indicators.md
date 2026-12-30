# 10jqka China Stock Fundamentals Get Financial Indicators API: pricing, parameters and code examples

`www-10jqka-com-cn/get-financial-indicators` · data API · 10jqka China Stock Fundamentals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/10jqka-china-stock-fundamentals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=www-10jqka-com-cn%2Fget-financial-indicators#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Analyzing fundamental performance and key financial ratios of a mainland China A-share company by 6-digit code.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=www-10jqka-com-cn%2Fget-financial-indicators#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=www-10jqka-com-cn%2Fget-financial-indicators#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "www-10jqka-com-cn/get-financial-indicators", "code": "600519"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('www-10jqka-com-cn/get-financial-indicators', {'code': '600519'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("www-10jqka-com-cn/get-financial-indicators", {
  "code": "600519"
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
	result, err := c.Run(ctx, "www-10jqka-com-cn/get-financial-indicators", sandbase.Params{
		"code": "600519",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/www-10jqka-com-cn/get-financial-indicators` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code` | string | yes | 6-digit mainland China A-share stock code (e.g. '600519', '000001'). Pattern: ^[0-9]{6}$.  |
| `period` | string |  | Reporting cadence: 'report' (cumulative quarterly/annual), 'year' (annual), or 'simple' (single-quarter).  |
| `periods_limit` | number |  | Number of most recent reporting periods to include per metric.  |

## Details

This API retrieves core financial indicators and profitability ratios for mainland China A-share stocks across reporting periods. It takes a 6-digit stock code, reporting cadence ('year', 'report', or 'simple'), and an optional limit on the number of historical periods. Results include metrics such as net profit, YoY growth, revenue, EPS, and cash flow per share.

### Use cases

- Tracking multi-year revenue and net profit trends for a specific Shanghai or Shenzhen listed company.
- Evaluating annual profitability and return ratios like ROE, gross margin, and net margin.
- Comparing quarterly earnings growth across consecutive quarters to detect financial deceleration.
- Building fundamental stock screening pipelines using normalized per-share financial metrics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/www-10jqka-com-cn/get-financial-indicators" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "600519", "period": "year"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | Yes | 6-digit mainland China A-share stock code (e.g. '600519', '000001'). Pattern: ^[0-9]{6}$. |
| `period` | string | No | Reporting cadence: 'report' (cumulative quarterly/annual), 'year' (annual), or 'simple' (single-quarter). |
| `periods_limit` | number | No | Number of most recent reporting periods to include per metric. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "code": "600519",
  "metrics": [
    {
      "name": "净利润",
      "unit": "元",
      "values": [
        {
          "period": "2025",
          "value": "823.20亿"
        }
      ]
    }
  ],
  "period": "year",
  "periods": [
    "2025"
  ],
  "returned": 24,
  "source_url": "https://basic.10jqka.com.cn/api/stock/finance/600519_main.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | The 6-digit mainland China A-share stock code queried (e.g., '600519'). |
| `period` | The reporting cadence returned in the response, matching 'year', 'report', or 'simple'. |
| `periods[]` | List of reporting period identifiers (such as annual years or quarters) included in the metrics, sorted chronologically. |
| `returned` | The total number of financial metric categories returned in the metrics array. |
| `source_url` | The underlying data endpoint URL used to retrieve the indicators. |
| `metrics[].name` | The name of the financial indicator in Chinese (e.g., 净利润 for net profit or 净利润同比增长率 for YoY profit growth rate). |
| `metrics[].unit` | The measurement unit for the metric (e.g., '元'), or null for unitless metrics such as percentages. |
| `metrics[].values[].period` | The reporting period label corresponding to this specific data point (e.g., '2024'). |
| `metrics[].values[].value` | The reported value as a formatted string, which may include Chinese scale characters like '亿' or percentage signs like '%'. |

### Notes

- The `code` parameter strictly requires a 6-digit numeric string matching the regex `^[0-9]{6}$`.
- Numeric metric values are returned as formatted Chinese text strings (e.g., '823.20亿' or '-4.53%') rather than raw floats, requiring parsing for numerical computation.
- Use the `periods_limit` parameter to restrict how many reporting periods are returned per indicator.
- If you need complete balance sheets or cash flow statements instead of summary indicator ratios, use [www-10jqka-com-cn/get-financial-statement](get-financial-statement.md).
- Data comes from 10jqka China Stock Fundamentals and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/www-10jqka-com-cn/get-financial-indicators.json`](../../../catalog/models/www-10jqka-com-cn/get-financial-indicators.json) · Store page: https://www.sandbase.ai/model/www-10jqka-com-cn/get-financial-indicators
