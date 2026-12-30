# Taiwan Stock Exchange Ex Dividends API: pricing, parameters and code examples

`twse-com-tw/ex-dividends` · data API · Taiwan Stock Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/taiwan-stock-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twse-com-tw%2Fex-dividends#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Dividend and rights events with the exchange's reference prices; filter by stock_no for one security.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twse-com-tw%2Fex-dividends#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twse-com-tw%2Fex-dividends#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twse-com-tw/ex-dividends", "end_date": "2025-11-10", "start_date": "2025-11-01"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twse-com-tw/ex-dividends', {'end_date': '2025-11-10', 'start_date': '2025-11-01'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twse-com-tw/ex-dividends", {
  "end_date": "2025-11-10",
  "start_date": "2025-11-01"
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
	result, err := c.Run(ctx, "twse-com-tw/ex-dividends", sandbase.Params{
		"end_date": "2025-11-10",
		"start_date": "2025-11-01",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twse-com-tw/ex-dividends` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `end_date` | string | yes | Inclusive; at most 366 days after start_date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `stock_no` | string |  | Optional client-side filter; the exchange has no per-security parameter. Pattern: ^[0-9A-Za-z]{4,6}$.  |
| `start_date` | string | yes | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns ex-dividend and ex-rights reference price calculations for Taiwan Stock Exchange (TWSE) securities across a specified date range. It provides closing prices prior to the event, reference prices, price limits, dividend values, and the latest reported NAV and EPS. Requests require a start and end date formatted as YYYY-MM-DD, with an optional stock identifier to filter results.

### Use cases

- Adjusting historical price charts and return metrics for cash dividends and rights offerings.
- Setting trading boundary checks using the exchange's ex-date opening reference and price limits.
- Tracking cash dividend payout amounts and capital distribution values across TWSE-listed equities and ETFs.
- Cross-referencing corporate action events with the security's latest reported earnings per share and net asset value.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twse-com-tw/ex-dividends" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"end_date": "2025-11-10", "start_date": "2025-11-01"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `end_date` | string | Yes | Inclusive; at most 366 days after start_date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `start_date` | string | Yes | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `stock_no` | string | No | Optional client-side filter; the exchange has no per-security parameter. Pattern: ^[0-9A-Za-z]{4,6}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 8,
  "currency": "TWD",
  "end_date": "2025-11-10",
  "events": [
    {
      "close_before": 14.58,
      "code": "00939",
      "date": "2025-11-03",
      "detail_key": "00939,20251103",
      "dividend_value": 0.072,
      "ex_dividend_reference": 14.5,
      "kind": "息",
      "latest_eps": null,
      "latest_nav_per_share": 20.26,
      "latest_report": "115年12月28日(https://mops.twse.com.tw/mops/web/t78sb35)",
      "limit_down": 13.05,
      "limit_up": 15.95,
      "name": "統一台灣高息動能",
      "opening_reference": 14.5,
      "reference_price": 14.5
    }
  ],
  "exchange": "TWSE",
  "notes": [
    "股利資料自民國92年5月5日起開始提供"
  ],
  "observed_at_ms": 1798477775960,
  "source_url": "https://www.twse.com.tw/rwd/zh/exRight/TWT49U?startDate=20251101&endDate=20251110&response=json",
  "start_date": "2025-11-01",
  "stock_no": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of ex-dividend or ex-rights events returned for the requested date range. |
| `currency` | The currency denomination of all price and dividend figures, typically TWD. |
| `events[].code` | The stock or ETF ticker code. |
| `events[].date` | The effective date of the ex-dividend or ex-rights event in YYYY-MM-DD format. |
| `events[].kind` | The type of corporate action distribution, such as cash dividend (息) or rights and dividend combined (權息). |
| `events[].close_before` | The closing price of the security on the last trading day prior to the ex-dividend date. |
| `events[].dividend_value` | The distributed dividend value or rights adjustment amount per share. |
| `events[].reference_price` | The theoretical ex-dividend reference price calculated by the exchange. |
| `events[].opening_reference` | The adjusted benchmark price used for opening auction pricing on the ex-dividend date. |
| `events[].limit_up` | The upper trading price limit allowed for the security on the ex-dividend date. |

### Notes

- Both start_date and end_date must follow the YYYY-MM-DD pattern, and the span between them cannot exceed 366 days.
- The stock_no parameter filters results for a single security using a 4-to-6 character alphanumeric symbol.
- To review upcoming announcements prior to ex-date execution, refer to [twse-com-tw/upcoming-corporate-actions](upcoming-corporate-actions.md).
- Data comes from Taiwan Stock Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twse-com-tw/ex-dividends.json`](../../../catalog/models/twse-com-tw/ex-dividends.json) · Store page: https://www.sandbase.ai/model/twse-com-tw/ex-dividends
