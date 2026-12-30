# City of Cincinnati Open Data Contractor Activity API: pricing, parameters and code examples

`data-cincinnati-oh/contractor-activity` · data API · City of Cincinnati Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/city-of-cincinnati-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cincinnati-oh%2Fcontractor-activity#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who is most active in Cincinnati for a permit type, ZIP or period; contractor market share; finding a contractor's exact published name before searching its permits.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cincinnati-oh%2Fcontractor-activity#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cincinnati-oh%2Fcontractor-activity#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cincinnati-oh/contractor-activity", "issued_since": "2025-01-01"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cincinnati-oh/contractor-activity', {'issued_since': '2025-01-01'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cincinnati-oh/contractor-activity", {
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
	result, err := c.Run(ctx, "data-cincinnati-oh/contractor-activity", sandbase.Params{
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

Same call via the path form: `POST /v1/api/data-cincinnati-oh/contractor-activity` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | Only permits at sites in this ZIP code. Pattern: ^[0-9]{5}$.  |
| `limit` | number |  | Records per page.  |
| `cursor` | string |  | The next_cursor of the previous page. Pattern: ^[0-9]{1,7}$.  |
| `permit_type` | string |  | Only permits whose work type, permit type, code book or class matches these words, for example HVAC, New Building, Wrecking. Commercial means the OBC code book (commercial and 4+ unit buildings), Residential the RCO…  |
| `issued_since` | string | yes | First issue date, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issued_until` | string |  | Last issue date, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API aggregates and ranks contractor companies named on City of Cincinnati building permits issued within a specified date window. Results are ordered by the number of distinct permits and total estimated project valuation. It accepts date range parameters, pagination cursors, and optional filters for ZIP code and permit type.

### Use cases

- Identify the most active building contractors in a specific Cincinnati ZIP code.
- Measure contractor market share and permit volume for specific work types like HVAC or wrecking.
- Retrieve the exact registered company name of a contractor before looking up individual records.
- Track quarterly or annual changes in total project valuation across Cincinnati builders.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cincinnati-oh/contractor-activity" \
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
| `limit` | number | No | Records per page. |
| `permit_type` | string | No | Only permits whose work type, permit type, code book or class matches these words, for example HVAC, New Building, Wrecking. Commercial means the OBC code book (commercial and 4+ unit buildings), Residential the RCO code book (1-3 family homes). |
| `zip` | string | No | Only permits at sites in this ZIP code. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "uhjb-xac9",
    "name": "Cincinnati Building Permits",
    "portal": "data.cincinnati-oh.gov",
    "updated_at": "2026-12-28T13:02:20Z",
    "url": "https://data.cincinnati-oh.gov/d/uhjb-xac9"
  },
  "issued_since": "2025-01-01",
  "issued_until": null,
  "jurisdiction": {
    "county": "Hamilton County",
    "name": "City of Cincinnati",
    "state": "OH"
  },
  "license": {
    "attribution": "City of Cincinnati: Cincinnati Building Permits (https://data.cincinnati-oh.gov/d/uhjb-xac9)",
    "name": "Public Domain",
    "url": "https://data.cincinnati-oh.gov/d/uhjb-xac9"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798473618120,
  "records": [
    {
      "first_issued_date": "2025-01-03",
      "last_issued_date": "2026-12-23",
      "license": {
        "attribution": "City of Cincinnati: Cincinnati Building Permits (https://data.cincinnati-oh.gov/d/uhjb-xac9)",
        "name": "Public Domain",
        "url": "https://data.cincinnati-oh.gov/d/uhjb-xac9"
      },
      "name": "APOLLO HEATING & A/C",
      "permits": 686,
      "source_url": "https://data.cincinnati-oh.gov/resource/uhjb-xac9.json?%24where=companyname+%3D+%27%22APOLLO+HEATING+%26+A%2FC%22%27+AND+issueddate+%3E%3D+%272025-01-01T00%3...",
      "total_valuation_usd": 8401858.65
    }
  ],
  "source_url": "https://data.cincinnati-oh.gov/resource/uhjb-xac9.json?%24select=companyname+AS+contractor%2C+count%28distinct+permitnum%29+AS+permits%2C+sum%28estprojectcos..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of contractor summary records returned in the current page. |
| `next_cursor` | The pagination cursor string to provide in subsequent requests to retrieve the next page of results. |
| `records[].name` | The published company name of the contractor associated with the permits. |
| `records[].permits` | The count of distinct permits issued to this contractor within the requested period. |
| `records[].total_valuation_usd` | The sum of estimated project costs for all permits issued to this contractor, in US dollars. |
| `records[].first_issued_date` | The earliest permit issuance date for this contractor in the selected range, formatted as YYYY-MM-DD. |
| `records[].last_issued_date` | The most recent permit issuance date for this contractor in the selected range, formatted as YYYY-MM-DD. |
| `records[].source_url` | The direct query URL to retrieve the raw permit records for this contractor from the city's open data portal. |

### Notes

- Permits logged without a company name or pulled directly by the property owner ('OWNER') are excluded from aggregated counts.
- Date parameters 'issued_since' and 'issued_until' require inclusive dates in YYYY-MM-DD format.
- If no contractors match the query or date range, the endpoint returns a 200 response with 'count' set to 0 and an empty 'records' array.
- You can look up full details on individual projects using [data-cincinnati-oh/search-permits](search-permits.md) or [data-cincinnati-oh/get-permit](get-permit.md).
- Data comes from City of Cincinnati Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cincinnati-oh/contractor-activity.json`](../../../catalog/models/data-cincinnati-oh/contractor-activity.json) · Store page: https://www.sandbase.ai/model/data-cincinnati-oh/contractor-activity
