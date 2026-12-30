# Baidu Daily Keyword Search Index API: pricing, parameters and code examples

`baidu/keyword-search-index` · data API · Baidu · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/baidu.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=baidu%2Fkeyword-search-index#inspect)

**Price:** $0.042857 per call · **Modes:** sync

Look up the Baidu Search Index for a specific keyword on a single calendar day by region and device type.

## Pricing

- **$0.042857 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=baidu%2Fkeyword-search-index#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=baidu%2Fkeyword-search-index#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "baidu/keyword-search-index", "keyword": "人工智能", "date": "2026-12-20", "regionScope": "NATIONAL", "device": "ALL"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('baidu/keyword-search-index', {'keyword': '人工智能', 'date': '2026-12-20', 'regionScope': 'NATIONAL', 'device': 'ALL'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("baidu/keyword-search-index", {
  "keyword": "人工智能",
  "date": "2026-12-20",
  "regionScope": "NATIONAL",
  "device": "ALL"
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
	result, err := c.Run(ctx, "baidu/keyword-search-index", sandbase.Params{
		"keyword": "人工智能",
		"date": "2026-12-20",
		"regionScope": "NATIONAL",
		"device": "ALL",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/baidu/keyword-search-index` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string | yes | One past calendar date in China time (UTC+8), in YYYY-MM-DD format.  |
| `device` | string | yes | One device scope. ALL selects the combined PC and mobile index. one of: `ALL`, `PC`, `MOBILE` |
| `keyword` | string | yes | One keyword of up to 20 characters.  |
| `regionName` | string |  | The Chinese name of one province or city. Required for PROVINCE or CITY. Omit for NATIONAL.  |
| `regionScope` | string | yes | One geographic scope. one of: `NATIONAL`, `PROVINCE`, `CITY` |

## Details

This endpoint returns the daily Baidu Search Index metric for a single search term. Queries require a target keyword, a calendar date in China time (UTC+8), a device category, and a geographic scope. When querying by province or city, the Chinese name of the region must also be supplied.

### Use cases

- Track daily shifts in public interest for brand names across China.
- Compare search demand between desktop and mobile devices for an industry topic.
- Analyze regional search intensity for a target term across specific Chinese provinces or cities.
- Measure search volume spikes following major news events or announcements.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/baidu/keyword-search-index" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "人工智能", "date": "2026-12-20", "regionScope": "NATIONAL", "device": "ALL"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | One keyword of up to 20 characters. |
| `date` | string | Yes | One past calendar date in China time (UTC+8), in YYYY-MM-DD format. |
| `regionScope` | string | Yes | One geographic scope. |
| `regionName` | string | No | The Chinese name of one province or city. Required for PROVINCE or CITY. Omit for NATIONAL. |
| `device` | string | Yes | One device scope. ALL selects the combined PC and mobile index. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "date": "2026-12-20",
  "device": "ALL",
  "keyword": "人工智能",
  "regionName": null,
  "regionScope": "NATIONAL",
  "searchIndex": 1496
}
```

### Response fields

| Field | Meaning |
|---|---|
| `date` | The calendar date of the measurement in YYYY-MM-DD format. |
| `device` | The device scope applied to the metric, such as ALL, PC, or MOBILE. |
| `keyword` | The search term evaluated for search activity. |
| `regionName` | The Chinese name of the queried province or city, or null for national scope. |
| `regionScope` | The geographic scope of the metric, represented as NATIONAL, PROVINCE, or CITY. |
| `searchIndex` | The calculated Baidu Search Index score for the given criteria. |

### Notes

- Dates must be provided in YYYY-MM-DD format reflecting China Standard Time (UTC+8).
- Keywords cannot exceed 20 characters in length.
- The regionName parameter is required when regionScope is PROVINCE or CITY, and should be omitted when regionScope is NATIONAL.
- Comparisons across multiple dates, keywords, or regions require separate requests.

### Pricing

$0.042857 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/baidu/keyword-search-index.json`](../../../catalog/models/baidu/keyword-search-index.json) · Store page: https://www.sandbase.ai/model/baidu/keyword-search-index
