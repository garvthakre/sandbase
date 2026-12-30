# Shenzhen Stock Exchange Get Market Overview API: pricing, parameters and code examples

`szse-cn/get-market-overview` · data API · Shenzhen Stock Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/shenzhen-stock-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=szse-cn%2Fget-market-overview#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Getting a daily snapshot of the Shenzhen Stock Exchange market summary and benchmark index levels.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=szse-cn%2Fget-market-overview#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=szse-cn%2Fget-market-overview#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "szse-cn/get-market-overview"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('szse-cn/get-market-overview', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("szse-cn/get-market-overview", {});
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
	result, err := c.Run(ctx, "szse-cn/get-market-overview", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/szse-cn/get-market-overview` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Optional trading date in YYYY-MM-DD format; defaults to the latest published trading day. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns daily aggregate market metrics for the Shenzhen Stock Exchange, including major benchmark indices, market capitalization, and trading activity. It accepts an optional trading date parameter and defaults to the latest published trading day when omitted.

### Use cases

- Populating executive market dashboards with end-of-day Shenzhen market benchmarks.
- Tracking day-over-day index level and percentage changes for the SZSE Component and ChiNext indices.
- Monitoring total market capitalization and listed company counts across historical trading days.
- Archiving daily aggregate exchange turnover figures for market research.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/szse-cn/get-market-overview" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | Optional trading date in YYYY-MM-DD format; defaults to the latest published trading day. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "metrics": [
    {
      "change_display": "-35.17",
      "change_pct": -0.34,
      "indicator": "深证成指",
      "value": 10274.88,
      "value_display": "10,274.88"
    }
  ],
  "returned": 13,
  "source_url": "https://www.szse.cn/api/report/ShowReport/data?SHOWTYPE=JSON&CATALOGID=1803&TABKEY=tab1",
  "trade_date": "2026-12-28"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `trade_date` | The trading session date associated with the metrics in YYYY-MM-DD format. |
| `returned` | The total number of indicator entries returned in the metrics array. |
| `source_url` | The exchange report endpoint URL corresponding to this dataset. |
| `metrics[]` | List of individual market indicators, index values, and exchange metrics. |
| `metrics[].indicator` | The name or title of the metric or index in simplified Chinese. |
| `metrics[].value` | The numeric value or index level as a floating-point number. |
| `metrics[].value_display` | The formatted text representation of the value, formatted with thousands separators. |
| `metrics[].change_pct` | The percentage change of the metric compared to the previous trading session. |
| `metrics[].change_display` | The formatted net point change of the metric relative to the previous trading session. |

### Notes

- The optional date parameter requires a string matching the YYYY-MM-DD format pattern.
- Omitting the date parameter returns the latest available trading day's statistics.
- To retrieve individual security information or comprehensive index lists, use [szse-cn/list-stocks](list-stocks.md) or [szse-cn/list-indices](list-indices.md).
- Data comes from Shenzhen Stock Exchange and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/szse-cn/get-market-overview.json`](../../../catalog/models/szse-cn/get-market-overview.json) · Store page: https://www.sandbase.ai/model/szse-cn/get-market-overview
