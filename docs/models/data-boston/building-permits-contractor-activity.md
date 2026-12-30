# Analyze Boston Building Permits Contractor Activity API: pricing, parameters and code examples

`data-boston/building-permits-contractor-activity` · data API · Analyze Boston · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/analyze-boston.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-boston%2Fbuilding-permits-contractor-activity#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use to find the most active contractors in Boston, a ZIP or a trade (solar, roof, erect) for a period, or to size one contractor's activity; then search_permits with contractor for the permits themselves.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-boston%2Fbuilding-permits-contractor-activity#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-boston%2Fbuilding-permits-contractor-activity#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-boston/building-permits-contractor-activity", "issued_since": "2025-01-01"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-boston/building-permits-contractor-activity', {'issued_since': '2025-01-01'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-boston/building-permits-contractor-activity", {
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
	result, err := c.Run(ctx, "data-boston/building-permits-contractor-activity", sandbase.Params{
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

Same call via the path form: `POST /v1/api/data-boston/building-permits-contractor-activity` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | 5-digit ZIP code (02127). Pattern: ^[0-9]{5}$.  |
| `sort` | string |  | permits_desc: most permits first; valuation_desc: largest total declared valuation first.  |
| `limit` | number |  | Rows per page.  |
| `cursor` | string |  | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$.  |
| `contractor` | string |  | Case-insensitive substring of the applicant name, to find one contractor's groups.  |
| `permit_type` | string |  | Case-insensitive substring over permit type, work type code, work subtype and occupancy type (solar, roof, electrical, erect/new).  |
| `issued_since` | string | yes | Count permits issued on or after this day, YYYY-MM-DD (data starts 2006-09-26). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issued_until` | string |  | Count permits issued on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API aggregates Boston building permit records by applicant name and ranks contractors by total permits issued or declared valuation. It accepts date window filters, geographic constraints like ZIP codes, work or permit type keywords, and applicant name substrings.

### Use cases

- Identify the highest-volume general contractors in a specific Boston ZIP code over the past year.
- Rank trade contractors by total project valuation for specific work types like roofing or solar installations.
- Track historical permit volume and parcel counts for a specific contractor using applicant name filtering.
- Benchmark contractor activity levels across the city before querying individual records using [data-boston/building-permits-search-permits](building-permits-search-permits.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-boston/building-permits-contractor-activity" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"issued_since": "2025-01-01"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `contractor` | string | No | Case-insensitive substring of the applicant name, to find one contractor's groups. |
| `cursor` | string | No | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$. |
| `issued_since` | string | Yes | Count permits issued on or after this day, YYYY-MM-DD (data starts 2006-09-26). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issued_until` | string | No | Count permits issued on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Rows per page. |
| `permit_type` | string | No | Case-insensitive substring over permit type, work type code, work subtype and occupancy type (solar, roof, electrical, erect/new). |
| `sort` | string | No | permits_desc: most permits first; valuation_desc: largest total declared valuation first. |
| `zip` | string | No | 5-digit ZIP code (02127). Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "6ddcd912-32a0-43df-9908-63574f8c7e77",
    "name": "Approved Building Permits",
    "portal": "data.boston.gov",
    "updated_at": "2026-12-28T15:00:11Z",
    "url": "https://data.boston.gov/dataset/approved-building-permits"
  },
  "issued_since": "2025-01-01",
  "issued_until": null,
  "jurisdiction": {
    "county": "Suffolk",
    "name": "Boston",
    "state": "MA"
  },
  "license": {
    "attribution": "City of Boston Inspectional Services Department, via Analyze Boston (data.boston.gov)",
    "name": "Open Data Commons Public Domain Dedication and License (PDDL)",
    "url": "https://opendatacommons.org/licenses/pddl/1-0/"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798473926940,
  "records": [
    {
      "first_issued_date": "2025-01-07",
      "last_issued_date": "2026-12-24",
      "license": {
        "attribution": "City of Boston Inspectional Services Department, via Analyze Boston (data.boston.gov)",
        "name": "Open Data Commons Public Domain Dedication and License (PDDL)",
        "url": "https://opendatacommons.org/licenses/pddl/1-0/"
      },
      "name": "Shaun Mellett",
      "parcels": 184,
      "permits": 845,
      "source_url": "https://data.boston.gov/api/3/action/datastore_search_sql?sql=SELECT+permitnumber%2C+worktype%2C+permittypedescr%2C+description%2C+comments%2C+applicant%2C+d...",
      "total_valuation_usd": 106838993
    }
  ],
  "source_url": "https://data.boston.gov/api/3/action/datastore_search_sql?sql=SELECT+max%28applicant%29+AS+applicant%2C+count%28DISTINCT+permitnumber%29+AS+permits%2C+sum%28..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of aggregated contractor records returned in the current page. |
| `next_cursor` | An integer string cursor used to retrieve the next page of results. |
| `records[].name` | The name of the applicant or contractor of record as listed on the issued permits. |
| `records[].permits` | Total count of distinct building permits issued to the contractor within the filtered period. |
| `records[].parcels` | Total count of unique property parcels associated with the contractor's permits. |
| `records[].total_valuation_usd` | The sum of all declared project valuations across the contractor's permits, in US dollars. |
| `records[].first_issued_date` | The earliest permit issue date recorded for this contractor in the selected window, formatted as YYYY-MM-DD. |
| `records[].last_issued_date` | The most recent permit issue date recorded for this contractor in the selected window, formatted as YYYY-MM-DD. |
| `records[].source_url` | A direct URL to execute the data portal query that lists the underlying individual permits for this contractor. |

### Notes

- Date filters `issued_since` and `issued_until` require YYYY-MM-DD format, with data starting from 2006-09-26.
- Results can be sorted by total permit count using `permits_desc` or total declared valuation using `valuation_desc`.
- Applicant names are grouped case-insensitively, but separate rows are maintained for spelling variants or alternate entity names.
- Use the contractor name found in this endpoint with [data-boston/building-permits-search-permits](building-permits-search-permits.md) to inspect specific permit details.
- Data comes from Analyze Boston and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-boston/building-permits-contractor-activity.json`](../../../catalog/models/data-boston/building-permits-contractor-activity.json) · Store page: https://www.sandbase.ai/model/data-boston/building-permits-contractor-activity
