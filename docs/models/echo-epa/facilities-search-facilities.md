# US EPA ECHO Facilities Search Facilities API: pricing, parameters and code examples

`echo-epa/facilities-search-facilities` · data API · US EPA ECHO · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-epa-echo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=echo-epa%2Ffacilities-search-facilities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find facilities near a place or in an industry and screen their environmental compliance; resolve a company's plants to FRS registry ids before facility_report.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=echo-epa%2Ffacilities-search-facilities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=echo-epa%2Ffacilities-search-facilities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "echo-epa/facilities-search-facilities", "city": "FAIRFIELD", "state": "OH"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('echo-epa/facilities-search-facilities', {'city': 'FAIRFIELD', 'state': 'OH'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("echo-epa/facilities-search-facilities", {
  "city": "FAIRFIELD",
  "state": "OH"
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
	result, err := c.Run(ctx, "echo-epa/facilities-search-facilities", sandbase.Params{
		"city": "FAIRFIELD",
		"state": "OH",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/echo-epa/facilities-search-facilities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sic` | string |  | SIC code or prefix, 2 to 4 digits. Pattern: ^[0-9]{2,4}$.  |
| `zip` | string |  | Five-digit ZIP code. Pattern: ^[0-9]{5}$.  |
| `city` | string |  | City name as ECHO stores it, e.g. `FAIRFIELD`.  |
| `name` | string |  | Words in the facility name, matched anywhere in the name (case-insensitive), e.g. `honda`.  |
| `page` | number |  | Page.  |
| `sort` | string |  | `name` (A to Z), or descending by `penalties` (5 years), `noncompliance_quarters`, `last_inspection` or `formal_actions`.  |
| `limit` | number |  | Limit.  |
| `naics` | array |  | NAICS codes or prefixes of 2 to 6 digits, any of which may match; ["31", "32", "33"] is all manufacturing. A facility matches when any of its program records carries a matching code.  |
| `state` | string |  | Two-letter state or territory code (OH, TX, PR, GU, VI, AS, MP). Pattern: ^[A-Za-z]{2}$.  |
| `county` | string |  | County name; needs `state`.  |
| `program` | string |  | Only facilities regulated under this program.  |
| `latitude` | number |  | Centre of a radius search; needs `longitude`.  |
| `longitude` | number |  | Longitude.  |
| `compliance` | string |  | `in_violation`: currently in noncompliance; `significant_noncompliance`: one or more programs in SNC or high priority violation; `snc_in_multiple_programs`: more than one.  |
| `major_only` | boolean |  | Only major facilities.  |
| `program_id` | string |  | A program system id (NPDES permit, ICIS-Air id, RCRA handler id, TRI id, SDWA PWSID) or FRS id. Pattern: ^[A-Za-z0-9_-]{3,40}$.  |
| `active_only` | boolean |  | Only facilities with an active permit.  |
| `registry_id` | string |  | 12-digit FRS registry id. Pattern: ^[0-9]{12}$.  |
| `radius_miles` | number |  | Radius around latitude/longitude, up to 100 miles.  |
| `tri_reporter` | boolean |  | Only current Toxics Release Inventory reporters.  |
| `penalty_within_months` | number |  | A penalty within this many months.  |
| `inspected_within_years` | number |  | Inspected within this many years.  |
| `formal_action_within_years` | number |  | A formal enforcement action within this many years.  |
| `min_noncompliance_quarters` | number |  | At least this many of the last 12 quarters in noncompliance.  |

## Details

This API searches EPA's Enforcement and Compliance History Online (ECHO) registry of regulated facilities and returns facility profiles, coordinates, environmental program identifiers, and multi-year enforcement histories. Searches require criteria such as a facility name, geographic boundary (city, state, ZIP, or radius coordinates), industry code (NAICS or SIC), or specific compliance status flags. Each matching record provides active permit statuses, inspection and penalty counts, three-year quarterly compliance records, and aggregate summary metrics.

### Use cases

- Identify facilities in significant noncompliance within a specific city, county, or radius.
- Resolve industrial company names and addresses to 12-digit EPA Facility Registry Service (FRS) IDs.
- Screen facilities under specific NAICS manufacturing codes for recent environmental inspections and formal actions.
- Assess five-year civil penalty totals and federal enforcement cases across regulated sites in a geographic region.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/echo-epa/facilities-search-facilities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"city": "FAIRFIELD", "state": "OH"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `active_only` | boolean | No | Only facilities with an active permit. |
| `city` | string | No | City name as ECHO stores it, e.g. `FAIRFIELD`. |
| `compliance` | string | No | `in_violation`: currently in noncompliance; `significant_noncompliance`: one or more programs in SNC or high priority violation; `snc_in_multiple_programs`: more than one. |
| `county` | string | No | County name; needs `state`. |
| `formal_action_within_years` | number | No | A formal enforcement action within this many years. |
| `inspected_within_years` | number | No | Inspected within this many years. |
| `latitude` | number | No | Centre of a radius search; needs `longitude`. |
| `limit` | number | No | Limit. |
| `longitude` | number | No | Longitude. |
| `major_only` | boolean | No | Only major facilities. |
| `min_noncompliance_quarters` | number | No | At least this many of the last 12 quarters in noncompliance. |
| `naics` | array<string> | No | NAICS codes or prefixes of 2 to 6 digits, any of which may match; ["31", "32", "33"] is all manufacturing. A facility matches when any of its program records carries a matching code. |
| `name` | string | No | Words in the facility name, matched anywhere in the name (case-insensitive), e.g. `honda`. |
| `page` | number | No | Page. |
| `penalty_within_months` | number | No | A penalty within this many months. |
| `program` | string | No | Only facilities regulated under this program. |
| `program_id` | string | No | A program system id (NPDES permit, ICIS-Air id, RCRA handler id, TRI id, SDWA PWSID) or FRS id. Pattern: ^[A-Za-z0-9_-]{3,40}$. |
| `radius_miles` | number | No | Radius around latitude/longitude, up to 100 miles. |
| `registry_id` | string | No | 12-digit FRS registry id. Pattern: ^[0-9]{12}$. |
| `sic` | string | No | SIC code or prefix, 2 to 4 digits. Pattern: ^[0-9]{2,4}$. |
| `sort` | string | No | `name` (A to Z), or descending by `penalties` (5 years), `noncompliance_quarters`, `last_inspection` or `formal_actions`. |
| `state` | string | No | Two-letter state or territory code (OH, TX, PR, GU, VI, AS, MP). Pattern: ^[A-Za-z]{2}$. |
| `tri_reporter` | boolean | No | Only current Toxics Release Inventory reporters. |
| `zip` | string | No | Five-digit ZIP code. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "facilities": [
    {
      "active": false,
      "city": "FAIRFIELD",
      "compliance": {
        "by_program": [],
        "history_3yr": null,
        "programs_in_snc": 0,
        "quarters_in_noncompliance_3yr": null,
        "significant_noncompliance": false,
        "status": null
      },
      "county": "BUTLER",
      "dfr_url": "https://echo.epa.gov/detailed-facility-report?fid=110008638251",
      "epa_region": "05",
      "federal_case_penalties_5yr": null,
      "federal_cases_5yr": null,
      "federal_facility": false,
      "formal_actions_5yr": 0,
      "ghg_reporter": false,
      "informal_actions_5yr": 0,
      "inspections_5yr": 0,
      "last_federal_case_date": null,
      "last_formal_action_date": null,
      "last_inspection_date": null,
      "last_penalty_amount": 0,
      "last_penalty_date": null,
      "latitude": 40.884987,
      "longitude": -80.68794,
      "major": false,
      "naics": [],
      "name": "ABC LAND CO INC",
      "penalties_5yr": 0,
      "penalty_count_5yr": null,
      "program_ids": {
        "air": [],
        "camd": [],
        "eis": [],
        "ghg": [],
        "npdes": [],
        "rcra": [],
        "rmp": [],
        "sdwa": [],
        "sems": [],
        "tri": [],
        "tsca": []
      },
      "registry_id": "110008638251",
      "sic": [],
      "state": "OH",
      "street": "44640 ST RTE 517",
      "tri_reporter": false,
      "zip": "44408"
    }
  ],
  "limit": 20,
  "next_page": 2,
  "observed_at_ms": 1798442295834,
  "page": 1,
  "summary": {
    "caa_facilities": 62,
    "current_cwa_sdwa_violations": 5,
    "cwa_facilities": 9,
    "formal_actions_5yr": 4,
    "indian_country_facilities": 0,
    "informal_actions_5yr": 12,
    "inspected_5yr": 17,
    "noncompliance_3yr": 10,
    "penalties_5yr_total": 92030,
    "rcra_facilities": 201,
    "significant_violators": 2,
    "tri_facilities": 8
  },
  "total": 370
}
```

### Response fields

| Field | Meaning |
|---|---|
| `facilities[].registry_id` | Twelve-digit EPA Facility Registry Service (FRS) identification number. |
| `facilities[].name` | Operating or legal business name of the regulated facility. |
| `facilities[].compliance.status` | Current overall compliance status description, such as 'No Violation Identified' or null if unassessed. |
| `facilities[].compliance.quarters_in_noncompliance_3yr` | Number of quarters out of the last 12 quarters that the facility was in noncompliance. |
| `facilities[].program_ids.rcra[]` | Resource Conservation and Recovery Act (RCRA) hazardous waste handler identification strings. |
| `facilities[].penalties_5yr` | Total dollar amount of civil penalties assessed against the facility over the past five years. |
| `facilities[].dfr_url` | Web link to the EPA Detailed Facility Report for the facility. |
| `summary.significant_violators` | Total count of matching facilities across all pages categorized as significant violators or high-priority noncompliers. |
| `total` | Total number of facility records matching the search query. |

### Notes

- Searches that match more than approximately 100,000 facilities fail with an invalid_input error and error code too_broad; narrow queries using specific geography, industry codes, or program filters.
- Geographic parameters have co-dependencies: county requires state, and latitude radius searches require longitude.
- Results paginate using the page and limit parameters, with next_page indicating the next page index when additional results remain.
- Use the returned registry_id to retrieve in-depth enforcement and permit documents via [echo-epa/facilities-facility-report](facilities-facility-report.md).
- Data comes from US EPA ECHO and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/echo-epa/facilities-search-facilities.json`](../../../catalog/models/echo-epa/facilities-search-facilities.json) · Store page: https://www.sandbase.ai/model/echo-epa/facilities-search-facilities
