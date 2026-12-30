# NYC Open Data Building Permits Contractor Activity API: pricing, parameters and code examples

`data-cityofnewyork-us/building-permits-contractor-activity` · data API · NYC Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nyc-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cityofnewyork-us%2Fbuilding-permits-contractor-activity#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Which contractors pull the most permits (or the largest jobs) in a borough, ZIP or trade over a period; or one contractor's permit totals (contractor filter).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cityofnewyork-us%2Fbuilding-permits-contractor-activity#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cityofnewyork-us%2Fbuilding-permits-contractor-activity#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cityofnewyork-us/building-permits-contractor-activity"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cityofnewyork-us/building-permits-contractor-activity', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cityofnewyork-us/building-permits-contractor-activity", {});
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
	result, err := c.Run(ctx, "data-cityofnewyork-us/building-permits-contractor-activity", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cityofnewyork-us/building-permits-contractor-activity` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | 5-digit ZIP code of the building. Pattern: ^[0-9]{5}$.  |
| `sort` | string |  | permits_desc (default): most permits first. valuation_desc (dob_now only): largest total estimated job cost first.  |
| `limit` | number |  | Rows per page.  |
| `cursor` | string |  | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$.  |
| `source` | string |  | dob_now (default): DOB NOW: Build – Approved Permits (rbx6-tga4), every permit issued through DOB NOW since 2016 except electrical, elevator and limited alteration, about 1 million rows. bis: DOB Permit Issuance…  |
| `borough` | string |  | Manhattan, Bronx, Brooklyn, Queens or Staten Island, case-insensitive.  |
| `contractor` | string |  | Case-insensitive substring of the business name or the licensee's first and last name, to look up one contractor's totals.  |
| `permit_type` | string |  | Case-insensitive substring over permit type and class, as in search_permits (plumbing, sidewalk shed, new building).  |
| `issued_since` | string |  | Count only permits issued on or after this day, YYYY-MM-DD. Omit for the whole dataset. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issued_until` | string |  | Count only permits issued on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This endpoint ranks New York City Department of Buildings (DOB) licensed contractors by permit volume or estimated project cost within a specified date window. Users can filter results by borough, 5-digit ZIP code, permit type, contractor name, or data source (DOB NOW or legacy BIS). It returns contractor identification details, permit counts, job filing counts, total valuation, and active date ranges.

### Use cases

- Identify the most active general contractors or scaffolding companies in a specific borough over the past year.
- Rank contractors across New York City by total estimated job valuation in DOB NOW records.
- Look up an individual contractor's permit counts and filing volume using a name substring search.
- Analyze contractor market share for specific permit types, such as plumbing or new buildings, within a targeted ZIP code.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cityofnewyork-us/building-permits-contractor-activity" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `borough` | string | No | Manhattan, Bronx, Brooklyn, Queens or Staten Island, case-insensitive. |
| `contractor` | string | No | Case-insensitive substring of the business name or the licensee's first and last name, to look up one contractor's totals. |
| `cursor` | string | No | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$. |
| `issued_since` | string | No | Count only permits issued on or after this day, YYYY-MM-DD. Omit for the whole dataset. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issued_until` | string | No | Count only permits issued on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Rows per page. |
| `permit_type` | string | No | Case-insensitive substring over permit type and class, as in search_permits (plumbing, sidewalk shed, new building). |
| `sort` | string | No | permits_desc (default): most permits first. valuation_desc (dob_now only): largest total estimated job cost first. |
| `source` | string | No | dob_now (default): DOB NOW: Build – Approved Permits (rbx6-tga4), every permit issued through DOB NOW since 2016 except electrical, elevator and limited alteration, about 1 million rows. bis: DOB Permit Issuance (ipu4-2q9a), legacy BIS permits since 1989, about 4 million rows, still updated for permits that stay in BIS. |
| `zip` | string | No | 5-digit ZIP code of the building. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "contractors": [
    {
      "company": "SUNRUN INSTALLATION SVC",
      "first_issued": "2023-11-27",
      "job_filings": 4036,
      "last_issued": "2026-12-24",
      "license": {
        "attribution": "NYC Department of Buildings (DOB), via NYC Open Data",
        "name": "NYC Open Data Terms of Use",
        "url": "https://opendata.cityofnewyork.us/overview/#termsofuse"
      },
      "license_number": "613329",
      "license_type": "GC",
      "name": "PAUL JOYCE",
      "permits": 4036,
      "role": "Permittee (General Contractor)",
      "source_url": "https://data.cityofnewyork.us/resource/rbx6-tga4.json?applicant_license=613329",
      "valuation_usd": 145389792
    }
  ],
  "count": 25,
  "dataset": {
    "id": "rbx6-tga4",
    "name": "DOB NOW: Build – Approved Permits",
    "portal": "data.cityofnewyork.us",
    "updated_at": "2026-12-27T19:49:41Z",
    "url": "https://data.cityofnewyork.us/d/rbx6-tga4"
  },
  "jurisdiction": {
    "county": null,
    "name": "New York City",
    "state": "NY"
  },
  "license": {
    "attribution": "NYC Department of Buildings (DOB), via NYC Open Data",
    "name": "NYC Open Data Terms of Use",
    "url": "https://opendata.cityofnewyork.us/overview/#termsofuse"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798441473367,
  "source_url": "https://data.cityofnewyork.us/resource/rbx6-tga4.json?%24query=SELECT+applicant_license+AS+license_number%2C+permittee_s_license_type+AS+license_type%2C+appl...",
  "window": {
    "issued_since": null,
    "issued_until": null
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `contractors[].company` | Business name associated with the contractor license. |
| `contractors[].name` | Full name of the individual licensee. |
| `contractors[].license_number` | Department of Buildings license identification number. |
| `contractors[].license_type` | Code representing the contractor license classification, such as GC for general contractor. |
| `contractors[].permits` | Total count of distinct permits issued to the contractor under the selected criteria. |
| `contractors[].job_filings` | Total number of distinct job filings associated with the issued permits. |
| `contractors[].valuation_usd` | Sum of estimated initial job costs in US dollars across all counted filings, populated only for DOB NOW data. |
| `contractors[].first_issued` | Earliest permit issue date for the contractor in the query window, in YYYY-MM-DD format. |
| `contractors[].last_issued` | Most recent permit issue date for the contractor in the query window, in YYYY-MM-DD format. |
| `next_cursor` | Pagination token to provide in the cursor parameter of the next request to fetch the following page. |

### Notes

- Date filters issued_since and issued_until require the YYYY-MM-DD format.
- The valuation_usd metric and valuation_desc sort option are only supported when source is set to dob_now.
- Pagination is handled via next_cursor, which should be passed into the cursor parameter alongside identical filter values.
- To look up the underlying individual permit records for a contractor, use [data-cityofnewyork-us/building-permits-search-permits](building-permits-search-permits.md).
- Data comes from NYC Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cityofnewyork-us/building-permits-contractor-activity.json`](../../../catalog/models/data-cityofnewyork-us/building-permits-contractor-activity.json) · Store page: https://www.sandbase.ai/model/data-cityofnewyork-us/building-permits-contractor-activity
