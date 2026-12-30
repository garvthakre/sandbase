# DataSF open data portal Building Permits Contractor Activity API: pricing, parameters and code examples

`data-sf/building-permits-contractor-activity` · data API · DataSF open data portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/datasf-open-data-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-sf%2Fbuilding-permits-contractor-activity#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use to find the most active contractors in San Francisco, in one ZIP or for one kind of work; then pass a license_number to search_permits as contractor_license for that contractor's permits, or check it with the…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-sf%2Fbuilding-permits-contractor-activity#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-sf%2Fbuilding-permits-contractor-activity#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-sf/building-permits-contractor-activity", "issued_since": "2025-01-01"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-sf/building-permits-contractor-activity', {'issued_since': '2025-01-01'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-sf/building-permits-contractor-activity", {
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
	result, err := c.Run(ctx, "data-sf/building-permits-contractor-activity", sandbase.Params{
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

Same call via the path form: `POST /v1/api/data-sf/building-permits-contractor-activity` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | Only permits at addresses in this ZIP code. Pattern: ^[0-9]{5}$.  |
| `limit` | number |  | Records per page.  |
| `cursor` | string |  | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]{1,7}$.  |
| `permit_type` | string |  | Case-insensitive substring of the permit type or the building's proposed (else existing) use: new construction, demolition, otc alterations, sign, apartments, office.  |
| `issued_since` | string | yes | First issue date, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issued_until` | string |  | Last issue date, inclusive (YYYY-MM-DD); open-ended when omitted. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API aggregates and ranks licensed contractors named on building permits issued by the City and County of San Francisco within a specific date range. Results are grouped by California State License Board (CSLB) license number and ordered by total permit count and estimated construction cost. Requests require at least a starting issue date, with optional filters for end date, permit type, building use, and ZIP code.

### Use cases

- Identify the highest-volume residential or commercial general contractors operating in San Francisco over the past year.
- Find active roofing, electrical, or alteration specialists by filtering for specific permit types or use keywords.
- Evaluate contractor market presence within a specific five-digit ZIP code.
- Retrieve a contractor's CSLB license number to look up their individual permits using [data-sf/building-permits-search-permits](building-permits-search-permits.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-sf/building-permits-contractor-activity" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"issued_since": "2025-01-01"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]{1,7}$. |
| `issued_since` | string | Yes | First issue date, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issued_until` | string | No | Last issue date, inclusive (YYYY-MM-DD); open-ended when omitted. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Records per page. |
| `permit_type` | string | No | Case-insensitive substring of the permit type or the building's proposed (else existing) use: new construction, demolition, otc alterations, sign, apartments, office. |
| `zip` | string | No | Only permits at addresses in this ZIP code. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "i98e-djp9",
    "name": "Building Permits",
    "portal": "data.sf.gov",
    "updated_at": "2026-12-28T13:58:24Z",
    "url": "https://data.sf.gov/d/i98e-djp9"
  },
  "issued_since": "2025-01-01",
  "issued_until": null,
  "jurisdiction": {
    "county": "San Francisco County",
    "name": "City and County of San Francisco",
    "state": "CA"
  },
  "license": {
    "attribution": "City and County of San Francisco, Department of Building Inspection: Building Permits (https://data.sf.gov/d/i98e-djp9) and Building Permits Contacts (https:...",
    "name": "Open Data Commons Public Domain Dedication and License",
    "url": "http://opendatacommons.org/licenses/pddl/1.0/"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798473390879,
  "records": [
    {
      "first_issued_date": "2025-01-03",
      "last_issued_date": "2026-09-24",
      "license": {
        "attribution": "City and County of San Francisco, Department of Building Inspection: Building Permits (https://data.sf.gov/d/i98e-djp9) and Building Permits Contacts (https:...",
        "name": "Open Data Commons Public Domain Dedication and License",
        "url": "http://opendatacommons.org/licenses/pddl/1.0/"
      },
      "license_number": "972702",
      "name": "Jemico Llc Dba Renewal By Andersen Of Sf",
      "permits": 348,
      "source_url": "https://data.sf.gov/resource/i98e-djp9.json?%24query=SELECT+*+JOIN+%28SELECT+permit_number+AS+pn+FROM+%403pee-9qhc+WHERE+role+%3D+%27contractor%27+AND+licens...",
      "total_valuation_usd": 4856278
    }
  ],
  "source_url": "https://data.sf.gov/resource/i98e-djp9.json?%24query=SELECT+%40c.lic+AS+license_number%2C+max%28%40c.firm%29+AS+name%2C+count%28*%29+AS+permits%2C+sum%28coal..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of contractor summary records returned on the current page. |
| `next_cursor` | Pagination offset string to provide in the cursor parameter of the next page request, or null if no further records remain. |
| `records[].license_number` | The contractor's California State License Board (CSLB) registration number as a string. |
| `records[].name` | The business or firm name associated with the contractor license. |
| `records[].permits` | The total count of building permits issued to this contractor within the requested date range and filter criteria. |
| `records[].total_valuation_usd` | The cumulative Department of Building Inspection (DBI) estimated construction cost across all matching permits, expressed in whole US dollars. |
| `records[].first_issued_date` | The earliest permit issuance date recorded for this contractor within the query window, formatted as YYYY-MM-DD. |
| `records[].last_issued_date` | The most recent permit issuance date recorded for this contractor within the query window, formatted as YYYY-MM-DD. |
| `records[].source_url` | The underlying DataSF SODA query URL that lists the individual permit records contributing to this contractor's aggregate numbers. |

### Notes

- Dates must be provided in YYYY-MM-DD format using the issued_since and optional issued_until parameters.
- Owner-builders (licenses designated as OWN or OWNER) and contacts without valid license numbers are excluded from the aggregation.
- If no contractors match the supplied criteria, the API returns an HTTP 200 response with an empty records array and a count of 0.
- You can take a retrieved license_number and query [data-sf/building-permits-search-permits](building-permits-search-permits.md) using the contractor_license field to inspect individual permit details.
- Data comes from DataSF open data portal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-sf/building-permits-contractor-activity.json`](../../../catalog/models/data-sf/building-permits-contractor-activity.json) · Store page: https://www.sandbase.ai/model/data-sf/building-permits-contractor-activity
