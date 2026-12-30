# San José Open Data Planning Permits Search Planning Permits API: pricing, parameters and code examples

`data-sanjoseca/planning-permits-search-planning-permits` · data API · San José Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/san-jos-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-sanjoseca%2Fplanning-permits-search-planning-permits#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for land-use decisions in San José: what the city approved recently (issued_since the last day you checked, period last_30_days), development or conditional use permits for a project (permit_type Development…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-sanjoseca%2Fplanning-permits-search-planning-permits#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-sanjoseca%2Fplanning-permits-search-planning-permits#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-sanjoseca/planning-permits-search-planning-permits"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-sanjoseca/planning-permits-search-planning-permits', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-sanjoseca/planning-permits-search-planning-permits", {});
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
	result, err := c.Run(ctx, "data-sanjoseca/planning-permits-search-planning-permits", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-sanjoseca/planning-permits-search-planning-permits` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | 5-digit ZIP code (95131). Pattern: ^[0-9]{5}$.  |
| `sort` | string |  | issued_desc: newest issued first; issued_asc: oldest first.  |
| `limit` | number |  | Rows per page.  |
| `cursor` | string |  | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$.  |
| `period` | string |  | Which published list to read: any (default, both), last_30_days or days_60_to_180.  |
| `zoning` | string |  | Case-insensitive substring of the zoning district (IP, PD, CG).  |
| `applicant` | string |  | Case-insensitive substring of the applicant as published, company or contact (Kimco, Summerhill, Eden Housing).  |
| `parcel_id` | string |  | Santa Clara County APN, 23046055 or 230-46-055; matches any parcel a permit lists. Pattern: ^[0-9]{3}-?[0-9]{2}-?[0-9]{3}$.  |
| `description` | string |  | Case-insensitive substring of the folder name, often a project title (BOFA ATM, franchise).  |
| `file_number` | string |  | Planning file number, exact and case-insensitive (H26-008, PD25-004, AD26-686). Pattern: ^[A-Za-z0-9-]+$.  |
| `permit_type` | string |  | Case-insensitive substring over folder type, subtype and work: Development Permit, Conditional Use, Site Development, Planned Development, Permit Adjustment, Sign Permit, Tree Removal, Zoning Verification,…  |
| `issued_since` | string |  | Only permits issued on or after this day, YYYY-MM-DD. To poll for new permits, pass the last day you checked. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issued_until` | string |  | Only permits issued on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `address_param` | string |  | Street line (988 Rock Avenue, 1123 Coleman Ave). Text after a comma is ignored and a trailing Avenue, Street, Drive, Court, Way, Boulevard, Circle, Expressway and similar becomes the city's abbreviation (AV, ST, DR,…  |
| `permit_number` | string |  | Folder number, exact (2026-107638-DEV). Pattern: ^[0-9]{4}-[0-9]{3,8}-[A-Za-z]{1,6}$.  |

## Details

This API searches City of San José planning and land-use permits published on San José Open Data across the last 30 days and 60 to 180 days. It returns permit details including planning file numbers, folder numbers, zoning districts, and applicant names. Queries can be filtered by address, parcel APN, file or folder number, applicant, zoning, permit type, and issue-date ranges.

### Use cases

- Monitor recently approved land-use and development projects by polling for permits issued since a specific date.
- Check historical planning and zoning verification approvals for a specific Santa Clara County parcel ID.
- Track conditional use or site development applications filed by a particular developer or applicant.
- Look up zoning codes and folder statuses associated with a specific planning file number.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-sanjoseca/planning-permits-search-planning-permits" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | Street line (988 Rock Avenue, 1123 Coleman Ave). Text after a comma is ignored and a trailing Avenue, Street, Drive, Court, Way, Boulevard, Circle, Expressway and similar becomes the city's abbreviation (AV, ST, DR, CT, WY, BL, CL, EX). A line starting with a house number matches from the start of the address, so 988 Rock AV does not match 1988 Rock AV; directional prefixes are part of the line (1024 S De Anza Blvd). |
| `applicant` | string | No | Case-insensitive substring of the applicant as published, company or contact (Kimco, Summerhill, Eden Housing). |
| `cursor` | string | No | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$. |
| `description` | string | No | Case-insensitive substring of the folder name, often a project title (BOFA ATM, franchise). |
| `file_number` | string | No | Planning file number, exact and case-insensitive (H26-008, PD25-004, AD26-686). Pattern: ^[A-Za-z0-9-]+$. |
| `issued_since` | string | No | Only permits issued on or after this day, YYYY-MM-DD. To poll for new permits, pass the last day you checked. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issued_until` | string | No | Only permits issued on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Rows per page. |
| `parcel_id` | string | No | Santa Clara County APN, 23046055 or 230-46-055; matches any parcel a permit lists. Pattern: ^[0-9]{3}-?[0-9]{2}-?[0-9]{3}$. |
| `period` | string | No | Which published list to read: any (default, both), last_30_days or days_60_to_180. |
| `permit_number` | string | No | Folder number, exact (2026-107638-DEV). Pattern: ^[0-9]{4}-[0-9]{3,8}-[A-Za-z]{1,6}$. |
| `permit_type` | string | No | Case-insensitive substring over folder type, subtype and work: Development Permit, Conditional Use, Site Development, Planned Development, Permit Adjustment, Sign Permit, Tree Removal, Zoning Verification, Environmental Review, Residential, Mixed Use. |
| `sort` | string | No | issued_desc: newest issued first; issued_asc: oldest first. |
| `zip` | string | No | 5-digit ZIP code (95131). Pattern: ^[0-9]{5}$. |
| `zoning` | string | No | Case-insensitive substring of the zoning district (IP, PD, CG). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "711a7de0-217c-4bd7-98b9-e1b1d02ea187,a6df12fb-ca4b-49e8-8cde-d444b112877b",
    "name": "Last 30 days Planning Permits + Last 60-180 days Planning Permits",
    "portal": "data.sanjoseca.gov",
    "updated_at": "2026-12-28T10:00:25Z",
    "url": "https://data.sanjoseca.gov/organization/planning-building-code-enforcement"
  },
  "jurisdiction": {
    "county": "Santa Clara",
    "name": "San Jose",
    "state": "CA"
  },
  "license": {
    "attribution": "City of San José Planning, Building and Code Enforcement, via San José Open Data (data.sanjoseca.gov)",
    "name": "Creative Commons CCZero",
    "url": "https://creativecommons.org/publicdomain/zero/1.0/"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798473468021,
  "records": [
    {
      "address": "3047 ORCHARD PY",
      "applied_date": null,
      "city": "SAN JOSE",
      "completed_date": null,
      "contractors": [
        {
          "company": "Studio G Architects, Inc.",
          "license_number": null,
          "name": "Alex Smith",
          "phone": null,
          "role": "applicant"
        }
      ],
      "description": "AD26-925",
      "expires_date": null,
      "file_number": "AD26-925",
      "housing_units": null,
      "issued_date": "2026-12-23",
      "latitude": null,
      "license": {
        "attribution": "City of San José Planning, Building and Code Enforcement, via San José Open Data (data.sanjoseca.gov)",
        "name": "Creative Commons CCZero",
        "url": "https://creativecommons.org/publicdomain/zero/1.0/"
      },
      "longitude": null,
      "parcel_id": "10129002",
      "period": "last_30_days",
      "permit_class": "Permit Adjustment",
      "permit_number": "2026-153384-CO",
      "permit_type": "Over the Counter",
      "source_url": "https://data.sanjoseca.gov/api/3/action/datastore_search?resource_id=711a7de0-217c-4bd7-98b9-e1b1d02ea187&filters=%7B%22FOLDERNUMBER%22%3A%222026-153384-CO%2...",
      "square_feet": null,
      "state": "CA",
      "status": "Issued",
      "valuation_usd": null,
      "work_class": "Other",
      "zip": null,
      "zoning": "IP"
    }
  ],
  "source_url": "https://data.sanjoseca.gov/api/3/action/datastore_search?resource_id=711a7de0-217c-4bd7-98b9-e1b1d02ea187&fields=Status%2Cgx_location%2CASSESSORS_PARCEL_NUMB..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].permit_number` | The city's internal folder identifier for the permit, formatted like 2026-153384-CO. |
| `records[].file_number` | The planning file number assigned to the land-use project, such as AD26-925. |
| `records[].issued_date` | The date the planning permit was officially issued, in YYYY-MM-DD format. |
| `records[].parcel_id` | The Santa Clara County Assessor's Parcel Number (APN) tied to the permit location. |
| `records[].zoning` | The zoning district abbreviation assigned to the property, such as IP or CIC. |
| `records[].permit_class` | The specific classification of the planning action, such as Permit Adjustment or ABC License Verification. |
| `records[].contractors[].company` | The company name of the applicant or associated entity on file, or null if an individual. |
| `records[].period` | The published dataset bucket the permit falls into: either last_30_days or days_60_to_180. |
| `next_cursor` | An integer cursor string to supply in the subsequent request to fetch the next page of results. |

### Notes

- The underlying data source does not publish permits issued 31 to 59 days ago, nor permits older than 180 days; poll at least once every 30 days to ensure complete coverage.
- Paginate by setting the cursor parameter to the value returned in next_cursor while keeping other filter parameters identical.
- For building, electrical, or structural construction permits rather than land-use approvals, use [data-sanjoseca/building-permits-search-permits](building-permits-search-permits.md).
- Data comes from San José Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-sanjoseca/planning-permits-search-planning-permits.json`](../../../catalog/models/data-sanjoseca/planning-permits-search-planning-permits.json) · Store page: https://www.sandbase.ai/model/data-sanjoseca/planning-permits-search-planning-permits
