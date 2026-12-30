# Cninfo Get Key Indicators API: pricing, parameters and code examples

`cninfo-com-cn/get-key-indicators` · data API · Cninfo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cninfo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cninfo-com-cn%2Fget-key-indicators#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Per-share and ratio metrics over five years for a Chinese listed company.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cninfo-com-cn%2Fget-key-indicators#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cninfo-com-cn%2Fget-key-indicators#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cninfo-com-cn/get-key-indicators", "stock_code": "600519"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cninfo-com-cn/get-key-indicators', {'stock_code': '600519'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cninfo-com-cn/get-key-indicators", {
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
	result, err := c.Run(ctx, "cninfo-com-cn/get-key-indicators", sandbase.Params{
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

Same call via the path form: `POST /v1/api/cninfo-com-cn/get-key-indicators` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `stock_code` | string | yes | Security code as cninfo uses it: 6-digit A share (600519, 000001, 300750) or 5-digit Hong Kong code (00700). Pattern: ^[0-9A-Za-z]{4,8}$.  |

## Details

This API retrieves historical financial indicators for a specified Chinese listed company, organized across annual, semi-annual, Q1, and Q3 reporting periods. It returns standardized metrics including earnings per share, book value per share, profit margins, and growth rates, as well as the underlying raw data codes. The endpoint requires a single security code parameter.

### Use cases

- Track historical profitability trends by analyzing earnings per share and weighted return on equity across multiple years.
- Monitor leverage and capital structure changes over time using debt-to-assets percentages and book value per share.
- Assess quarterly operating momentum by comparing revenue and net profit growth rates between Q1, half-year, and Q3 periods.
- Extract specific unmapped disclosure variables using the raw F-series indicator codes for quantitative financial modeling.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cninfo-com-cn/get-key-indicators" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"stock_code": "600519"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `stock_code` | string | Yes | Security code as cninfo uses it: 6-digit A share (600519, 000001, 300750) or 5-digit Hong Kong code (00700). Pattern: ^[0-9A-Za-z]{4,8}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "annual": [
    {
      "bvps": 195.3554,
      "capital_reserve_per_share": 0.0013,
      "debt_to_assets_pct": 16.415,
      "end_date": "2025-12-31",
      "eps": 65.66,
      "gross_margin_pct": 91.18,
      "net_profit_growth_pct": -4.532,
      "raw": {
        "ENDDATE": "2025-12-31",
        "F004N": 65.66,
        "F008N": 195.3554,
        "F010N": 0.0013,
        "F011N": 67.999,
        "F016N": 27.313,
        "F017N": 48.757,
        "F022N": 15645.296,
        "F023N": 0.257,
        "F025N": 0.56,
        "F026N": 7.612,
        "F029N": 0.67,
        "F041N": 16.415,
        "F042N": 5.09,
        "F043N": 3.852,
        "F052N": -1.206,
        "F053N": -4.532,
        "F054N": 4.947,
        "F056N": 1.636,
        "F058N": -4.077,
        "F067N": 32.53,
        "F078N": 91.18
      },
      "revenue_growth_pct": -1.206,
      "roe_weighted_pct": 32.53
    }
  ],
  "half_year": [
    {
      "bvps": 200.9898,
      "capital_reserve_per_share": 0.0013,
      "debt_to_assets_pct": 15.193,
      "end_date": "2026-06-30",
      "eps": 35.57,
      "gross_margin_pct": 89.56,
      "net_profit_growth_pct": -1.952,
      "raw": {
        "ENDDATE": "2026-06-30",
        "F004N": 35.57,
        "F008N": 200.9898,
        "F010N": 0.0013,
        "F011N": 67.706,
        "F016N": 14.527,
        "F017N": 49.08,
        "F022N": 57047.089,
        "F023N": 0.154,
        "F025N": 0.296,
        "F026N": 4.057,
        "F029N": 0.353,
        "F041N": 15.193,
        "F042N": 5.59,
        "F043N": 4.275,
        "F052N": 1.47,
        "F053N": -1.952,
        "F054N": 2.704,
        "F056N": 1.717,
        "F058N": -2.163,
        "F067N": 16.75,
        "F078N": 89.56
      },
      "revenue_growth_pct": 1.47,
      "roe_weighted_pct": 16.75
    }
  ],
  "name": "贵州茅台",
  "observed_at_ms": 1798474748537,
  "q1": [
    {
      "bvps": 216.3223,
      "capital_reserve_per_share": 0.0013,
      "debt_to_assets_pct": 12.123,
      "end_date": "2026-03-31",
      "eps": 21.76,
      "gross_margin_pct": 89.76,
      "net_profit_growth_pct": 1.471,
      "raw": {
        "ENDDATE": "2026-03-31",
        "F004N": 21.76,
        "F008N": 216.3223,
        "F010N": 0.0013,
        "F011N": 69.63,
        "F016N": 8.735,
        "F017N": 50.534,
        "F022N": 3084.615,
        "F023N": 0.09,
        "F025N": 0.173,
        "F026N": 2.416,
        "F029N": 0.206,
        "F041N": 12.123,
        "F042N": 7.061,
        "F043N": 5.482,
        "F052N": 6.538,
        "F053N": 1.471,
        "F054N": 10.733,
        "F056N": 5.294,
        "F058N": 1.351,
        "F067N": 10.57,
        "F078N": 89.76
      },
      "revenue_growth_pct": 6.538,
      "roe_weighted_pct": 10.57
    }
  ],
  "q3": [
    {
      "bvps": 216.9496,
      "capital_reserve_per_share": 0.0013,
      "debt_to_assets_pct": 11.902,
      "end_date": "2026-09-30",
      "eps": 51.53,
      "gross_margin_pct": 89.58,
      "net_profit_growth_pct": -0.247,
      "raw": {
        "ENDDATE": "2026-09-30",
        "F004N": 51.53,
        "F008N": 216.9496,
        "F010N": 0.0013,
        "F011N": 67.939,
        "F016N": 20.724,
        "F017N": 49.223,
        "F022N": 713.45,
        "F023N": 0.222,
        "F025N": 0.421,
        "F026N": 5.912,
        "F029N": 0.502,
        "F041N": 11.902,
        "F042N": 7.187,
        "F043N": 5.55,
        "F052N": 1.959,
        "F053N": -0.247,
        "F054N": 10.86,
        "F056N": 4.762,
        "F058N": -0.57,
        "F067N": 24.47,
        "F078N": 89.58
      },
      "revenue_growth_pct": 1.959,
      "roe_weighted_pct": 24.47
    }
  ],
  "source_url": "https://www.cninfo.com.cn/data20/financialData/getMainIndicators?scode=600519&sign=1",
  "statement_template": 1,
  "stock_code": "600519"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The official registered name of the listed company in Chinese characters. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the indicator snapshot was captured. |
| `annual[].end_date` | The closing date of the financial reporting period in YYYY-MM-DD format. |
| `annual[].eps` | Basic earnings per share for the period in Chinese yuan. |
| `annual[].bvps` | Book value (net assets) per share for the period in Chinese yuan. |
| `annual[].gross_margin_pct` | Gross profit margin for the period expressed as a percentage. |
| `annual[].roe_weighted_pct` | Weighted average return on equity for the period expressed as a percentage. |
| `annual[].debt_to_assets_pct` | Ratio of total liabilities to total assets expressed as a percentage. |
| `annual[].net_profit_growth_pct` | Year-over-year net profit growth rate expressed as a percentage. |
| `annual[].raw` | Key-value map containing the unparsed source indicator codes (such as F004N, F008N, and F041N) and report date. |

### Notes

- The `stock_code` parameter accepts 6-digit A-share symbols (e.g., 600519, 000001) or 5-digit Hong Kong stock symbols (e.g., 00700).
- Responses group historical data by period type across separate arrays: `annual`, `half_year`, `q1`, and `q3`.
- For complete line-item disclosures beyond key ratios, use [cninfo-com-cn/get-financial-statement](get-financial-statement.md).
- Data comes from Cninfo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cninfo-com-cn/get-key-indicators.json`](../../../catalog/models/cninfo-com-cn/get-key-indicators.json) · Store page: https://www.sandbase.ai/model/cninfo-com-cn/get-key-indicators
