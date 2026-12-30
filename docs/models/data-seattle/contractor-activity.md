# City of Seattle Open Data Contractor Activity API: pricing, parameters and code examples

`data-seattle/contractor-activity` · data API · City of Seattle Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/city-of-seattle-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-seattle%2Fcontractor-activity#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who is most active in Seattle for a permit type, area or period; market share of contractors.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-seattle%2Fcontractor-activity#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-seattle%2Fcontractor-activity#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-seattle/contractor-activity", "issued_since": "2025-01-01"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-seattle/contractor-activity', {'issued_since': '2025-01-01'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-seattle/contractor-activity", {
  "issued_since": "2025-01-01"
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
	result, err := c.Run(ctx, "data-seattle/contractor-activity", sandbase.Params{
		"issued_since": "2025-01-01",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-seattle/contractor-activity` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | Only permits at sites in this ZIP code. Pattern: ^[0-9]{5}$.  |
| `kind` | string |  | Which dataset to rank: building (Building Permits; contractor named on about a sixth of permits), trade or electrical (contractor named on most permits).  |
| `limit` | number |  | Records per page.  |
| `cursor` | string |  | The next_cursor of the previous page. Pattern: ^[0-9]{1,7}$.  |
| `permit_type` | string |  | Only permits whose type, class or work type matches these words, for example New, Roof, Furnace, Commercial.  |
| `issued_since` | string | yes | First issue date, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issued_until` | string |  | Last issue date, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API ranks contractors named on City of Seattle permits issued during a specified date range. Results are ordered by total permit count and then by aggregate estimated project valuation. It accepts optional filters for permit category, work type keywords, and ZIP code.

### Use cases

- Identify the highest-volume general or trade contractors operating in Seattle over a specific time window.
- Analyze contractor market share and permit volume within a target ZIP code.
- Benchmark contractor activity levels across specific project classifications such as roofing or commercial HVAC.
- Track the aggregate valuation and activity timelines of top-ranked builders in the municipality.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-seattle/contractor-activity" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"issued_since": "2025-01-01"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | The next_cursor of the previous page. Pattern: ^[0-9]{1,7}$. |
| `issued_since` | string | Yes | First issue date, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issued_until` | string | No | Last issue date, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `kind` | string | No | Which dataset to rank: building (Building Permits; contractor named on about a sixth of permits), trade or electrical (contractor named on most permits). |
| `limit` | number | No | Records per page. |
| `permit_type` | string | No | Only permits whose type, class or work type matches these words, for example New, Roof, Furnace, Commercial. |
| `zip` | string | No | Only permits at sites in this ZIP code. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "76t5-zqzr",
    "name": "Building Permits",
    "portal": "data.seattle.gov",
    "updated_at": "2026-12-28T02:07:09Z",
    "url": "https://data.seattle.gov/d/76t5-zqzr"
  },
  "issued_since": "2025-01-01",
  "issued_until": null,
  "jurisdiction": {
    "county": "King County",
    "name": "City of Seattle",
    "state": "WA"
  },
  "license": {
    "attribution": "City of Seattle, Seattle Department of Construction and Inspections: Building Permits (https://data.seattle.gov/d/76t5-zqzr)",
    "name": "Public Domain",
    "url": "https://data.seattle.gov/stories/s/Terms-of-Use/6ukr-wvup"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798473524386,
  "records": [
    {
      "first_issued_date": "2025-01-02",
      "last_issued_date": "2026-10-09",
      "license": {
        "attribution": "City of Seattle, Seattle Department of Construction and Inspections: Building Permits (https://data.seattle.gov/d/76t5-zqzr)",
        "name": "Public Domain",
        "url": "https://data.seattle.gov/stories/s/Terms-of-Use/6ukr-wvup"
      },
      "name": "VALENTINE ROOFING",
      "permits": 332,
      "source_url": "https://data.seattle.gov/resource/76t5-zqzr.json?%24where=upper%28trim%28contractorcompanyname%29%29+%3D+%27VALENTINE+ROOFING%27+AND+issueddate+%3E%3D+%27202...",
      "total_valuation_usd": 6728430.23
    }
  ],
  "source_url": "https://data.seattle.gov/resource/76t5-zqzr.json?%24select=upper%28trim%28contractorcompanyname%29%29+AS+contractor%2C+count%28*%29+AS+permits%2C+sum%28estpr..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of contractor ranking records returned in the current page. |
| `next_cursor` | The cursor token to pass in the subsequent request to fetch the next page of results. |
| `dataset.name` | The name of the underlying City of Seattle permit dataset queried. |
| `records[].name` | The standardized contractor or company name extracted from the permit records. |
| `records[].permits` | The total number of permits issued to this contractor within the specified parameters. |
| `records[].total_valuation_usd` | The sum of estimated project valuations for this contractor's permits, in US dollars. |
| `records[].first_issued_date` | The earliest permit issuance date recorded for this contractor in the query window (YYYY-MM-DD). |
| `records[].last_issued_date` | The most recent permit issuance date recorded for this contractor in the query window (YYYY-MM-DD). |
| `records[].source_url` | The SODA endpoint URL to retrieve the individual underlying permits for this specific contractor. |

### Notes

- Dates for `issued_since` and `issued_until` must be formatted as YYYY-MM-DD, and the optional `zip` filter requires a 5-digit postal code.
- Pagination is managed via `cursor`, passing the `next_cursor` value from the previous page alongside an optional `limit`.
- Query windows with no matching contractor activity return an HTTP 200 response with a `count` of 0 and an empty `records` array.
- To view individual permit records directly, query [data-seattle/search-permits](search-permits.md) or [data-seattle/get-permit](get-permit.md).
- Data comes from City of Seattle Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-seattle/contractor-activity.json`](../../../catalog/models/data-seattle/contractor-activity.json) · Store page: https://www.sandbase.ai/model/data-seattle/contractor-activity
