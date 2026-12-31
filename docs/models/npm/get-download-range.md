# npm Download Time Series API: pricing, parameters and code examples

`npm/get-download-range` · data API · npm · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/npm.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=npm%2Fget-download-range#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Chart or trend a package's downloads day by day; periods up to 18 months per request.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=npm%2Fget-download-range#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=npm%2Fget-download-range#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "npm/get-download-range", "package": "express"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('npm/get-download-range', {'package': 'express'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("npm/get-download-range", {
  "package": "express"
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
	result, err := c.Run(ctx, "npm/get-download-range", sandbase.Params{
		"package": "express",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/npm/get-download-range` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `period` | string |  | `last-day`, `last-week`, `last-month`, `last-year`, a single `YYYY-MM-DD` or a `YYYY-MM-DD:YYYY-MM-DD` range (npm caps ranges at 18 months). Counts lag the current day by 1-3 days. Pattern:…  |
| `package` | string | yes | Package name as on npm, e.g. `express` or `@types/node` (scoped names unencoded). Pattern: ^(@[A-Za-z0-9~-][A-Za-z0-9._~-]*/)?[A-Za-z0-9~-][A-Za-z0-9._~-]*$.  |

## Details

The npm Get Download Range API returns daily download metrics and the aggregate total for a specific npm package over a designated timeframe. It requires the package name and can optionally take predefined intervals like `last-month` or custom date spans up to 18 months.

### Use cases

- Plotting daily download trends over time to visualize package adoption.
- Measuring the impact of a new release on day-to-day installation rates.
- Analyzing weekday versus weekend usage patterns for a package.
- Aggregating custom date range totals for multi-month reporting.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/npm/get-download-range" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"package": "express"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `package` | string | Yes | Package name as on npm, e.g. `express` or `@types/node` (scoped names unencoded). Pattern: ^(@[A-Za-z0-9~-][A-Za-z0-9._~-]*/)?[A-Za-z0-9~-][A-Za-z0-9._~-]*$. |
| `period` | string | No | `last-day`, `last-week`, `last-month`, `last-year`, a single `YYYY-MM-DD` or a `YYYY-MM-DD:YYYY-MM-DD` range (npm caps ranges at 18 months). Counts lag the current day by 1-3 days. Pattern: ^(last-day/last-week/last-month/last-year/[0-9]{4}-[0-9]{2}-[0-9]{2}(:[0-9]{4}-[0-9]{2}-[0-9]{2})?)$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "days": [
    {
      "day": "2026-11-13",
      "downloads": 31867467
    }
  ],
  "end": "2026-12-12",
  "observed_at_ms": 1797196964558,
  "package": "express",
  "period": "last-month",
  "source_url": "https://api.npmjs.org/downloads/range/last-month/express",
  "start": "2026-11-13",
  "total": 900586543
}
```

### Response fields

| Field | Meaning |
|---|---|
| `package` | The name of the npm package queried, including scope if applicable. |
| `period` | The requested period identifier or date interval string. |
| `start` | The inclusive start date of the reported download range in YYYY-MM-DD format. |
| `end` | The inclusive end date of the reported download range in YYYY-MM-DD format. |
| `total` | The total number of downloads recorded across the entire queried date range. |
| `days[].day` | The specific calendar date for the daily count in YYYY-MM-DD format. |
| `days[].downloads` | The number of package downloads recorded on that individual day. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the data was retrieved. |
| `source_url` | The canonical npm registry URL providing the underlying download statistics. |

### Notes

- Custom date ranges use the format `YYYY-MM-DD:YYYY-MM-DD` and cannot exceed 18 months per query.
- Download statistics typically lag the current date by 1 to 3 days.
- For summary totals without individual daily breakdowns, consider using [npm/get-downloads](get-downloads.md).
- Data comes from npm and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/npm/get-download-range.json`](../../../catalog/models/npm/get-download-range.json) · Store page: https://www.sandbase.ai/model/npm/get-download-range
