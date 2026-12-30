# City of Miami Open Data Search Permits API: pricing, parameters and code examples

`datahub-miamigis-opendata-arcgis/search-permits` · data API · City of Miami Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/city-of-miami-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=datahub-miamigis-opendata-arcgis%2Fsearch-permits#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Permits at a Miami address or folio, one contractor's Miami permits, new construction or roofing activity, or polling for what changed: pass updated_since (the last day you checked) with sort updated_desc.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=datahub-miamigis-opendata-arcgis%2Fsearch-permits#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=datahub-miamigis-opendata-arcgis%2Fsearch-permits#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "datahub-miamigis-opendata-arcgis/search-permits"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('datahub-miamigis-opendata-arcgis/search-permits', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("datahub-miamigis-opendata-arcgis/search-permits", {});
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
	result, err := c.Run(ctx, "datahub-miamigis-opendata-arcgis/search-permits", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/datahub-miamigis-opendata-arcgis/search-permits` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | issued_desc: newest issue date first; applied_desc: newest application first; updated_desc: most recent status change first; valuation_desc: largest total cost first.  |
| `limit` | number |  | Records per page.  |
| `cursor` | string |  | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$.  |
| `status` | string |  | Case-insensitive substring over status (Active, Final, Expired, Revoked, Hold) and its reason (stop work order).  |
| `parcel_id` | string |  | Miami-Dade folio number, 13 digits with or without dashes (0141220010740 or 01-4122-001-0740). Exact match. Pattern: ^[0-9][0-9 .-]{10,15}[0-9]$.  |
| `contractor` | string |  | Case-insensitive substring of the contractor company name (power design, roofing).  |
| `permit_type` | string |  | Case-insensitive substring over scope of work (new construction, roofing, electrical, demolition), property type (residential, commercial) and work items (single family residence, pool, flat roof).  |
| `issued_since` | string |  | Only permits issued on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issued_until` | string |  | Only permits issued on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `address_param` | string |  | Street address or part of it, matched case-insensitively as a substring of the site address. It is converted to the City's spelling first: ordinals become numbers, street types and directions are abbreviated (Avenue to…  |
| `applied_since` | string |  | Only permits whose application was created (PlanCreatedDate) on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `applied_until` | string |  | Only permits whose application was created on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `min_valuation` | number |  | Only permits whose total cost is at least this many USD.  |
| `updated_since` | string |  | YYYY-MM-DD or RFC 3339 timestamp: only permits whose status date is on or after that day. The status date moves when a permit is issued, finalized, expires, is revoked, put on hold or reactivated; edits that keep the…  |
| `application_number` | string |  | City application number (BD26009977) or process number (BD26009977001): every permit filed under it, such as the building, electrical, plumbing and mechanical permits of one job. Pattern:…  |

## Details

Returns City of Miami building department permits issued from 2014 onward, including scope of work, project valuation, status, and contractor details. Queries can filter by street address, Miami-Dade folio, contractor name, application or process number, dates, and permit classifications. Results default to sorting by newest issue date, but can also be ordered by application date, status change, or valuation.

### Use cases

- Look up historical and active building permits associated with a specific street address or Miami-Dade parcel folio.
- Track all permits filed or completed by a specific contractor company.
- Monitor new construction or roofing permits that meet a minimum valuation threshold.
- Poll for recent permit status changes by filtering on updated_since with descending status sort order.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/datahub-miamigis-opendata-arcgis/search-permits" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | Street address or part of it, matched case-insensitively as a substring of the site address. It is converted to the City's spelling first: ordinals become numbers, street types and directions are abbreviated (Avenue to AV, Northwest to NW), and unit, city, state and ZIP are dropped, so the match covers the whole building. |
| `application_number` | string | No | City application number (BD26009977) or process number (BD26009977001): every permit filed under it, such as the building, electrical, plumbing and mechanical permits of one job. Pattern: ^[A-Za-z]{2}[0-9]{8}([0-9]{3})?$. |
| `applied_since` | string | No | Only permits whose application was created (PlanCreatedDate) on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `applied_until` | string | No | Only permits whose application was created on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `contractor` | string | No | Case-insensitive substring of the contractor company name (power design, roofing). |
| `cursor` | string | No | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$. |
| `issued_since` | string | No | Only permits issued on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issued_until` | string | No | Only permits issued on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Records per page. |
| `min_valuation` | number | No | Only permits whose total cost is at least this many USD. |
| `parcel_id` | string | No | Miami-Dade folio number, 13 digits with or without dashes (0141220010740 or 01-4122-001-0740). Exact match. Pattern: ^[0-9][0-9 .-]{10,15}[0-9]$. |
| `permit_type` | string | No | Case-insensitive substring over scope of work (new construction, roofing, electrical, demolition), property type (residential, commercial) and work items (single family residence, pool, flat roof). |
| `sort` | string | No | issued_desc: newest issue date first; applied_desc: newest application first; updated_desc: most recent status change first; valuation_desc: largest total cost first. |
| `status` | string | No | Case-insensitive substring over status (Active, Final, Expired, Revoked, Hold) and its reason (stop work order). |
| `updated_since` | string | No | YYYY-MM-DD or RFC 3339 timestamp: only permits whose status date is on or after that day. The status date moves when a permit is issued, finalized, expires, is revoked, put on hold or reactivated; edits that keep the status do not move it. The time part is ignored because the layer records Miami local times. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}([Tt ][0-9]{2}:[0-9]{2}:[0-9]{2}(\.[0-9]+)?([Zz]/[+-][0-9]{2}:[0-9]{2}))?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "1d6fc60b087c4bcaa22345f429a2ec5a_0",
    "name": "Building Permits Since 2014",
    "portal": "datahub-miamigis.opendata.arcgis.com",
    "updated_at": "2026-12-28T14:02:00Z",
    "url": "https://datahub-miamigis.opendata.arcgis.com/datasets/MiamiGIS::building-permits-since-2014"
  },
  "jurisdiction": {
    "county": "Miami-Dade County",
    "name": "City of Miami",
    "state": "FL"
  },
  "license": {
    "attribution": "City of Miami, Department of Innovation and Technology, GIS Team: Building Permits Since 2014 (City of Miami Building Department), https://datahub-miamigis.o...",
    "name": "Creative Commons Attribution 4.0 International (CC BY 4.0)",
    "url": "https://creativecommons.org/licenses/by/4.0/"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798473877937,
  "records": [
    {
      "address": "3810 LOQUAT AV",
      "applied_date": "2026-12-27",
      "city": "Miami",
      "completed_date": null,
      "contractors": [
        {
          "company": "Cool Air USA Inc.",
          "license_number": null,
          "name": null,
          "phone": null,
          "role": "contractor"
        }
      ],
      "description": null,
      "expires_date": null,
      "housing_units": null,
      "issued_date": "2026-12-27",
      "latitude": 25.723305750152,
      "license": {
        "attribution": "City of Miami, Department of Innovation and Technology, GIS Team: Building Permits Since 2014 (City of Miami Building Department), https://datahub-miamigis.o...",
        "name": "Creative Commons Attribution 4.0 International (CC BY 4.0)",
        "url": "https://creativecommons.org/licenses/by/4.0/"
      },
      "longitude": -80.2548770879665,
      "parcel_id": "0141200160260",
      "permit_class": "Residential",
      "permit_number": "BD26029500001MA001",
      "permit_type": "MECHANICAL",
      "process_number": "BD26029500001",
      "source_url": "https://services1.arcgis.com/CvuPhqcTQpZPT9qY/arcgis/rest/services/Building_Permits_Since_2014/FeatureServer/0/query?where=PermitNumber+%3D+%27BD26029500001M...",
      "square_feet": 0,
      "state": "FL",
      "status": "Active",
      "status_date": "2026-12-27",
      "status_reason": "Permit is Active. Ready for Inspections.",
      "valuation_usd": 8214.99,
      "work_class": "REPLACE SAME LOCATION CENTRAL AC / HEATING SYSTEM",
      "zip": null
    }
  ],
  "source_url": "https://services1.arcgis.com/CvuPhqcTQpZPT9qY/arcgis/rest/services/Building_Permits_Since_2014/FeatureServer/0/query?where=1%3D1&outFields=PermitNumber%2CPro..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].permit_number` | Unique identification code assigned to the individual permit by the City of Miami. |
| `records[].process_number` | Parent job or process identifier grouping related trade permits under a single application. |
| `records[].address` | Site address formatted in the City of Miami's standard abbreviated street spelling. |
| `records[].parcel_id` | The 13-digit Miami-Dade County property folio identifier. |
| `records[].valuation_usd` | Estimated total job cost declared for the permit, expressed in US dollars. |
| `records[].square_feet` | Total affected area covered by the permit, measured in square feet. |
| `records[].contractors[].company` | Business name of the licensed contractor responsible for the permitted work. |
| `records[].status` | Current lifecycle state of the permit, such as Active, Final, Expired, or Hold. |
| `records[].status_date` | Calendar date when the permit's current status was recorded, in YYYY-MM-DD format. |
| `next_cursor` | Pagination token to pass into the cursor parameter to retrieve the next set of matching records. |

### Notes

- Addresses passed to address_param are automatically normalized: ordinals become numbers, directions and street types are abbreviated, and unit/city details are stripped to match against the full building.
- Dates must be provided in YYYY-MM-DD format (or RFC 3339 for updated_since), with times ignored due to local Miami time reporting.
- Use [datahub-miamigis-opendata-arcgis/get-permit](get-permit.md) to fetch all published attributes for a specific permit, or [datahub-miamigis-opendata-arcgis/contractor-activity](contractor-activity.md) to analyze and rank contractor permit volumes.
- Data comes from City of Miami Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/datahub-miamigis-opendata-arcgis/search-permits.json`](../../../catalog/models/datahub-miamigis-opendata-arcgis/search-permits.json) · Store page: https://www.sandbase.ai/model/datahub-miamigis-opendata-arcgis/search-permits
