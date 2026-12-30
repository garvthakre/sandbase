# Cninfo Get Shareholders API: pricing, parameters and code examples

`cninfo-com-cn/get-shareholders` · data API · Cninfo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cninfo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cninfo-com-cn%2Fget-shareholders#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Ownership evidence at a point in time: who held what at each report date.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cninfo-com-cn%2Fget-shareholders#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cninfo-com-cn%2Fget-shareholders#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cninfo-com-cn/get-shareholders", "stock_code": "600519"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cninfo-com-cn/get-shareholders', {'stock_code': '600519'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cninfo-com-cn/get-shareholders", {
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
	result, err := c.Run(ctx, "cninfo-com-cn/get-shareholders", sandbase.Params{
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

Same call via the path form: `POST /v1/api/cninfo-com-cn/get-shareholders` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `stock_code` | string | yes | Security code as cninfo uses it: 6-digit A share (600519, 000001, 300750) or 5-digit Hong Kong code (00700). Pattern: ^[0-9A-Za-z]{4,8}$.  |
| `report_dates` | number |  | Report dates.  |

## Details

This API retrieves ownership structure and shareholder tables for Chinese A-share and Hong Kong securities listed on cninfo. It accepts a security code and an optional limit on report dates, returning top overall and circulating shareholders, historical share capital adjustments, total shareholder counts, and institutional fund holdings.

### Use cases

- Track changes in major and controlling shareholder equity stakes across quarterly reporting periods.
- Monitor institutional ownership trends by analyzing aggregate mutual fund positions and counts.
- Detect retail sentiment shifts by inspecting percentage changes in total shareholder counts.
- Audit historical share capital restructuring, corporate buybacks, and total outstanding share counts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cninfo-com-cn/get-shareholders" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"stock_code": "600519"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `report_dates` | number | No | Report dates. |
| `stock_code` | string | Yes | Security code as cninfo uses it: 6-digit A share (600519, 000001, 300750) or 5-digit Hong Kong code (00700). Pattern: ^[0-9A-Za-z]{4,8}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "fund_holdings": [
    {
      "end_date": "2026-09-30",
      "fund_count": 1140,
      "shares_held": 43695191
    }
  ],
  "holder_counts": [
    {
      "change_pct": -6.09,
      "end_date": "2026-09-30",
      "holders": 278364
    }
  ],
  "name": "贵州茅台",
  "observed_at_ms": 1798474751841,
  "report_dates": 5,
  "share_structure": [
    {
      "change_date": "2026-06-30",
      "raw": {
        "F002V": "定期报告",
        "F003N": 125008.1601,
        "F021N": 125008.1601,
        "F022N": 125008.1601,
        "F023N": null,
        "F024N": null,
        "F028N": null,
        "VARYDATE": "2026-06-30"
      },
      "reason": "定期报告",
      "total_shares_wan": 125008.1601
    }
  ],
  "shares_unit": "万股",
  "source_url": "https://www.cninfo.com.cn/new/disclosure/stock?stockCode=600519&tabName=data#stockholder",
  "stock_code": "600519",
  "top_circulating_holders": [
    {
      "change": "未变",
      "holder_name": "中国贵州茅台酒厂(集团)有限责任公司",
      "holding_pct": 54.5,
      "rank": 1,
      "report_date": "2026-09-30",
      "share_class": "流通A股",
      "shares_wan": 68128.29
    }
  ],
  "top_circulating_holders_report_dates": [
    "2026-09-30"
  ],
  "top_holders": [
    {
      "change": "未变",
      "holder_name": "中国贵州茅台酒厂(集团)有限责任公司",
      "holding_pct": 54.5,
      "rank": 1,
      "report_date": "2026-09-30",
      "share_class": "流通A股",
      "shares_wan": 68128.29
    }
  ],
  "top_holders_report_dates": [
    "2026-09-30"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `stock_code` | The security ticker symbol requested, such as a 6-digit A-share or 5-digit Hong Kong code. |
| `shares_unit` | The unit of measurement used for share quantities across the tables, typically ten thousand shares (万股). |
| `top_holders[].holder_name` | The legal name of the entity or individual ranked among the top ten overall shareholders. |
| `top_holders[].holding_pct` | The percentage of total issued shares held by the shareholder on the specified report date. |
| `top_holders[].shares_wan` | The volume of shares held by the shareholder expressed in ten thousand shares (万股). |
| `holder_counts[].holders` | The total count of distinct registered shareholders recorded at the close of the reporting date. |
| `holder_counts[].change_pct` | The percentage change in total shareholder count relative to the previous reporting period. |
| `fund_holdings[].shares_held` | The total number of individual shares held by reporting mutual funds at the period end. |
| `share_structure[].total_shares_wan` | The issuer's total outstanding share count following a capital change event, in ten thousand shares (万股). |

### Notes

- The `stock_code` parameter accepts 6-digit mainland A-share codes (e.g., 600519) or 5-digit Hong Kong codes (e.g., 00700).
- The `report_dates` parameter controls the number of historical disclosure dates returned for top holder tables, defaulting to 5.
- Company identifiers and stock codes can be looked up beforehand using [cninfo-com-cn/search-securities](search-securities.md).
- To cross-reference shareholder data with broader issuer background and operational details, use [cninfo-com-cn/get-company-profile](get-company-profile.md).
- Data comes from Cninfo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cninfo-com-cn/get-shareholders.json`](../../../catalog/models/cninfo-com-cn/get-shareholders.json) · Store page: https://www.sandbase.ai/model/cninfo-com-cn/get-shareholders
