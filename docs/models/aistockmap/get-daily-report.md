# Aistockmap Get Daily Report API: pricing, parameters and code examples

`aistockmap/get-daily-report` · data API · Aistockmap · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/aistockmap.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aistockmap%2Fget-daily-report#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for the day's featured topic/company.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aistockmap%2Fget-daily-report#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aistockmap%2Fget-daily-report#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aistockmap/get-daily-report"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aistockmap/get-daily-report', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aistockmap/get-daily-report", {});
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
	result, err := c.Run(ctx, "aistockmap/get-daily-report", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aistockmap/get-daily-report` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | YYYY-MM-DD; defaults to the latest report. Pattern: ^\d{4}-\d{2}-\d{2}$.  |

## Details

This API retrieves the daily focus report for a specified date, highlighting a featured stock topic and associated company. It returns market signals, such as price changes, trading volume metrics, and chip distributions, alongside section headings from the extended report. If no date is supplied, it defaults to returning the latest available report.

### Use cases

- Identify the primary stock topic and featured company highlighted for the current trading day.
- Monitor daily institutional sentiment and trading signals for selected focus companies.
- Track historical daily market focus reports by querying specific calendar dates.
- Retrieve preview headings for extended thematic market research reports.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aistockmap/get-daily-report" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | YYYY-MM-DD; defaults to the latest report. Pattern: ^\d{4}-\d{2}-\d{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "access": "public",
  "company_code": "4739",
  "company_name": "康普",
  "date": "2026-12-28",
  "exposure": "高",
  "market_position_level": "🔵 利基專精",
  "observed_at_ms": 1798474688906,
  "paywall_headings": [
    "今天市場為什麼在看電池材料"
  ],
  "role": "正極材料 (LFP/NMC)",
  "signals": {
    "companyChange1D": 10,
    "companyChange1M": 4.44,
    "companyChange1W": 6.56,
    "companyChipNote": "外資大戶買超、投信賣超",
    "companyLimitUp": true,
    "companyRelVolume": 3.07,
    "topicChange1D": 3.04,
    "topicChange1M": 3.43,
    "topicCount": 6,
    "topicMedian1D": 9.87,
    "topicMedian1M": 4.64,
    "topicRisingCount": 2,
    "topicTotalCount": 4,
    "topicUpCount": 2,
    "trustBullCount": 0,
    "trustTotalCount": 6
  },
  "topic_id": "battery-materials",
  "topic_name": "電池材料",
  "url": "https://aistockmap.com/api/daily-report"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `date` | The report date in YYYY-MM-DD format. |
| `company_code` | The stock ticker symbol or identifier of the featured company. |
| `company_name` | The name of the featured company. |
| `topic_id` | The unique slug identifying the featured market topic. |
| `topic_name` | The localized display name of the featured market topic. |
| `paywall_headings[]` | Title of a section heading included in the full paywalled analysis. |
| `signals.companyChange1D` | The one-day percentage price change for the featured company. |
| `signals.companyChipNote` | A summary note describing major investor and institutional trading behavior for the company. |
| `signals.companyLimitUp` | A boolean indicating whether the company reached its maximum allowed daily price increase. |
| `signals.companyRelVolume` | The trading volume of the company relative to its baseline volume. |

### Notes

- The `date` parameter must follow the `YYYY-MM-DD` format; omitting it fetches the most recent report.
- Querying a date that does not have an associated report returns a `not_found` error.
- You can inspect full topic constituents by passing `topic_id` to [aistockmap/list-topic-companies](list-topic-companies.md), or lookup company details using [aistockmap/get-company](get-company.md).
- Data comes from Aistockmap and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aistockmap/get-daily-report.json`](../../../catalog/models/aistockmap/get-daily-report.json) · Store page: https://www.sandbase.ai/model/aistockmap/get-daily-report
