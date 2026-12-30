# Taiwan Stock Exchange Upcoming Corporate Actions API: pricing, parameters and code examples

`twse-com-tw/upcoming-corporate-actions` · data API · Taiwan Stock Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/taiwan-stock-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twse-com-tw%2Fupcoming-corporate-actions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

What corporate actions are scheduled next; no parameters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twse-com-tw%2Fupcoming-corporate-actions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twse-com-tw%2Fupcoming-corporate-actions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twse-com-tw/upcoming-corporate-actions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twse-com-tw/upcoming-corporate-actions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twse-com-tw/upcoming-corporate-actions", {});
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
	result, err := c.Run(ctx, "twse-com-tw/upcoming-corporate-actions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twse-com-tw/upcoming-corporate-actions` with the body above minus `model`.

## Details

This API returns upcoming corporate actions scheduled on the Taiwan Stock Exchange (TWSE), combining forward-looking ex-dividend/ex-rights schedules and ETF split or reverse-split announcements. It takes no request parameters and provides future event dates, split ratios, trading halt windows, and dividend notes.

### Use cases

- Tracking upcoming ex-dividend dates for TWSE-listed stocks and ETFs.
- Identifying upcoming ETF split and reverse-split events along with their halt and resumption schedules.
- Alerting portfolio management systems to forthcoming dividend adjustments and rights issues.
- Preparing trade execution algorithms for scheduled trading suspensions caused by ETF splits.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twse-com-tw/upcoming-corporate-actions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "TWD",
  "etf_splits": [
    {
      "action": "分割",
      "action_type": "split",
      "code": "0053",
      "detail_key": "20261208,0053",
      "halt_date": "2026-12-02",
      "name": "元大科技市值",
      "ratio": 8,
      "resume_date": "2026-12-08"
    }
  ],
  "etf_splits_count": 1,
  "ex_rights": [
    {
      "cash_dividend": null,
      "cash_dividend_note": "待公告實際收益分配金額",
      "code": "00400A",
      "detail_key": "00400A,20270107",
      "ex_date": "2027-01-07",
      "kind": "息",
      "latest_eps": null,
      "latest_nav_per_share": 0,
      "latest_report": null,
      "name": "主動國泰動能高息",
      "rights_issue_price": 0,
      "rights_issue_ratio": 0,
      "stock_dividend_ratio": 0
    }
  ],
  "ex_rights_count": 17,
  "exchange": "TWSE",
  "observed_at_ms": 1798474894322,
  "source_urls": [
    "https://www.twse.com.tw/rwd/zh/exRight/TWT48U?response=json"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `currency` | The currency used for the reported financial metrics, which is TWD. |
| `etf_splits[].code` | The security symbol or ticker identifier of the ETF undergoing a split or reverse split. |
| `etf_splits[].action_type` | The normalized action type for the ETF, such as 'split'. |
| `etf_splits[].ratio` | The split ratio applied to the ETF shares as a numeric factor. |
| `etf_splits[].halt_date` | The date when trading halts for the split process, formatted as YYYY-MM-DD. |
| `etf_splits[].resume_date` | The date when trading resumes post-split, formatted as YYYY-MM-DD. |
| `ex_rights[].code` | The stock or ETF ticker code scheduled for an ex-rights or ex-dividend event. |
| `ex_rights[].ex_date` | The scheduled ex-dividend or ex-rights date, formatted as YYYY-MM-DD. |
| `ex_rights[].cash_dividend` | The cash dividend amount per share, or null if the dividend amount is pending announcement. |
| `ex_rights[].latest_nav_per_share` | The most recently reported net asset value per share in TWD. |

### Notes

- This endpoint requires no parameters and returns all currently announced future corporate action schedules.
- Numerical fields like `cash_dividend` and `latest_eps` return `null` when values have not yet been finalized by the issuer.
- For historical corporate distributions or historical ETF split events, see [twse-com-tw/ex-dividends](ex-dividends.md) and [twse-com-tw/etf-splits](etf-splits.md).
- Data comes from Taiwan Stock Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twse-com-tw/upcoming-corporate-actions.json`](../../../catalog/models/twse-com-tw/upcoming-corporate-actions.json) · Store page: https://www.sandbase.ai/model/twse-com-tw/upcoming-corporate-actions
