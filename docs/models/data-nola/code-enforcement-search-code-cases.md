# City of New Orleans Code Enforcement Search Code Cases API: pricing, parameters and code examples

`data-nola/code-enforcement-search-code-cases` · data API · City of New Orleans · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/city-of-new-orleans.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-nola%2Fcode-enforcement-search-code-cases#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Code enforcement or blight history of a New Orleans address, open cases awaiting hearing or judgment, new cases filed in a ZIP, or polling for cases whose status changed since a day (updated_since with sort…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-nola%2Fcode-enforcement-search-code-cases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-nola%2Fcode-enforcement-search-code-cases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-nola/code-enforcement-search-code-cases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-nola/code-enforcement-search-code-cases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-nola/code-enforcement-search-code-cases", {});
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
	result, err := c.Run(ctx, "data-nola/code-enforcement-search-code-cases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-nola/code-enforcement-search-code-cases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | Five-digit ZIP code of the geocoded address. Pattern: ^[0-9]{5}$.  |
| `sort` | string |  | filed_desc: newest filed first; updated_desc: latest status change first. Ties break on case_id.  |
| `limit` | number |  | Rows per page.  |
| `stage` | string |  | Words of the stage or the status sentence: inspection, title research, hearing, judgment, in compliance, guilty, blight, dismissed.  |
| `cursor` | string |  | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$.  |
| `geopin` | string |  | Exact GEOPIN as in records' geopin, e.g. 41077432. Pattern: ^[0-9A-Za-z]+$.  |
| `status` | string |  | Open or closed cases.  |
| `filed_since` | string |  | Only cases filed on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `filed_until` | string |  | Only cases filed on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `address_param` | string |  | Address words matched against the entered and the geocoded address. Case-insensitive; the words must appear in this order, so "2317 Anthony" finds 2317 St Anthony St and 2315-2317 St Anthony St. A leading house number…  |
| `updated_since` | string |  | YYYY-MM-DD or RFC 3339 timestamp: only cases whose status date (statdate) is on or after that day; the time is dropped. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}([Tt…  |

## Details

This API searches property maintenance and blight code enforcement cases filed with the City of New Orleans since 2008. It accepts optional filters including street address, ZIP code, GEOPIN, open or closed status, stage keywords, and filing or status-change date ranges. Responses return case identifiers, current enforcement stages, key inspection and hearing dates, and recent permit data for the parcel.

### Use cases

- Look up active blight or maintenance enforcement actions on a specific New Orleans property.
- Identify open code enforcement cases in a neighborhood that are awaiting initial inspections or hearings.
- Track new property maintenance cases filed within a specific ZIP code over a date range.
- Poll daily for cases that experienced a status change using the status update filter.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-nola/code-enforcement-search-code-cases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | Address words matched against the entered and the geocoded address. Case-insensitive; the words must appear in this order, so "2317 Anthony" finds 2317 St Anthony St and 2315-2317 St Anthony St. A leading house number matches whole, never inside a longer number: "317 Anthony" does not find 2317 St Anthony St. |
| `cursor` | string | No | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$. |
| `filed_since` | string | No | Only cases filed on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `filed_until` | string | No | Only cases filed on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `geopin` | string | No | Exact GEOPIN as in records' geopin, e.g. 41077432. Pattern: ^[0-9A-Za-z]+$. |
| `limit` | number | No | Rows per page. |
| `sort` | string | No | filed_desc: newest filed first; updated_desc: latest status change first. Ties break on case_id. |
| `stage` | string | No | Words of the stage or the status sentence: inspection, title research, hearing, judgment, in compliance, guilty, blight, dismissed. |
| `status` | string | No | Open or closed cases. |
| `updated_since` | string | No | YYYY-MM-DD or RFC 3339 timestamp: only cases whose status date (statdate) is on or after that day; the time is dropped. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}([Tt ][0-9]{2}:[0-9]{2}:[0-9]{2}(\.[0-9]+)?([Zz]/[+-][0-9]{2}:[0-9]{2}))?$. |
| `zip` | string | No | Five-digit ZIP code of the geocoded address. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "u6yx-v2tw",
    "name": "Code Enforcement All Cases",
    "portal": "data.nola.gov",
    "updated_at": "2026-12-28T05:05:25Z",
    "url": "https://data.nola.gov/d/u6yx-v2tw"
  },
  "jurisdiction": {
    "county": "Orleans Parish",
    "name": "City of New Orleans",
    "state": "LA"
  },
  "license": {
    "attribution": "City of New Orleans, Code Enforcement",
    "name": "Creative Commons 1.0 Universal (Public Domain Dedication)",
    "url": "http://creativecommons.org/publicdomain/zero/1.0/legalcode"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798473898571,
  "records": [
    {
      "address": "5530 New England Dr",
      "case_id": 339938,
      "case_number": "26-13709-MPM",
      "city": "New Orleans",
      "filed_date": "2026-12-23",
      "geo_address": "5530 New England Dr",
      "geopin": "41118048",
      "initial_inspection_date": null,
      "initial_inspection_result": null,
      "last_hearing_date": null,
      "last_hearing_result": null,
      "last_permit_filed_date": "2015-08-05",
      "last_permit_number": "15-23373-HVAC",
      "last_permit_status": "Certificate of Completion",
      "last_permit_type": "Mechanical HVAC",
      "license": {
        "attribution": "City of New Orleans, Code Enforcement",
        "name": "Creative Commons 1.0 Universal (Public Domain Dedication)",
        "url": "http://creativecommons.org/publicdomain/zero/1.0/legalcode"
      },
      "next_hearing_date": null,
      "recordation_date": null,
      "source_url": "https://data.nola.gov/resource/u6yx-v2tw.json?caseid=339938",
      "stage": "1 - Inspection",
      "state": "LA",
      "status": "Open",
      "status_date": "2026-12-23",
      "status_detail": "The case was filed on 12/23/2026 and the property is awaiting inspection to proceed further.",
      "title_research_date": null,
      "zip": "70129"
    }
  ],
  "source_url": "https://data.nola.gov/resource/u6yx-v2tw.json?%24order=casefiled+DESC%2C+caseid+DESC&%24limit=25"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].case_id` | Unique integer identifier for the code enforcement case. |
| `records[].case_number` | The official city case reference string, such as '26-13709-MPM'. |
| `records[].address` | The street address of the property as originally entered into the case record. |
| `records[].geopin` | The municipal parcel identifier (GEOPIN) assigned to the property. |
| `records[].status` | The high-level state of the case, typically 'Open' or 'Closed'. |
| `records[].stage` | The current procedural stage of enforcement, such as '1 - Inspection'. |
| `records[].status_detail` | A descriptive sentence explaining the current state and pending actions for the case. |
| `records[].filed_date` | The date the case was initiated, formatted as YYYY-MM-DD. |
| `records[].last_permit_number` | The reference number of the most recent permit associated with the property address. |
| `next_cursor` | An opaque numeric string used in the 'cursor' parameter to retrieve the next page of results. |

### Notes

- Address matching via 'address_param' is case-insensitive and checks words in order; leading street numbers must match the entire number rather than a substring.
- Pagination is managed by passing the returned 'next_cursor' value into the 'cursor' query parameter while keeping all other filters identical.
- An empty 'records' array represents a valid query where no enforcement cases met the search criteria.
- To retrieve comprehensive violations, detailed inspections, and hearing logs for a single case, use [data-nola/code-enforcement-get-code-case](code-enforcement-get-code-case.md).
- Data comes from City of New Orleans and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-nola/code-enforcement-search-code-cases.json`](../../../catalog/models/data-nola/code-enforcement-search-code-cases.json) · Store page: https://www.sandbase.ai/model/data-nola/code-enforcement-search-code-cases
