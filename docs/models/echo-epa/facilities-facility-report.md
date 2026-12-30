# US EPA ECHO Facilities Facility Report API: pricing, parameters and code examples

`echo-epa/facilities-facility-report` · data API · US EPA ECHO · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-epa-echo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=echo-epa%2Ffacilities-facility-report#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_facilities, or when a user names a plant or permit: what inspectors found, which penalties were paid, whether it is in significant noncompliance, what it releases.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=echo-epa%2Ffacilities-facility-report#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=echo-epa%2Ffacilities-facility-report#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "echo-epa/facilities-facility-report", "id": "110000382684"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('echo-epa/facilities-facility-report', {'id': '110000382684'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("echo-epa/facilities-facility-report", {
  "id": "110000382684"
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
	result, err := c.Run(ctx, "echo-epa/facilities-facility-report", sandbase.Params{
		"id": "110000382684",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/echo-epa/facilities-facility-report` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | FRS registry id (12 digits) or a program system id such as OH0097039 (NPDES), OHD000817098 (RCRA) or MT0000153 (PWSID). Give id or url. Pattern: ^[A-Za-z0-9_-]{3,40}$.  |
| `url` | string |  | An https://echo.epa.gov/detailed-facility-report?fid=... link. Mutually exclusive with id. Pattern: ^https?://.  |

## Details

Returns the US EPA ECHO Detailed Facility Report for an individual facility, including program permits, compliance histories across environmental statutes, inspection outcomes, enforcement actions, and annual toxic chemical release totals. Requests require either an EPA identifier—such as a 12-digit FRS registry ID or a program ID (NPDES, RCRA, ICIS-Air, SDWA, TRI)—or a direct ECHO report URL.

### Use cases

- Check whether a specific industrial site is currently flagged as a Significant Noncomplier under CAA, RCRA, or CWA rules.
- Review historical state and federal environmental inspections, violation notices, and assessed financial penalties for a targeted permit.
- Inspect multi-year chemical emissions and waste transfer quantities reported to the Toxics Release Inventory (TRI).
- Identify all environmental permits and industry classifications (NAICS and SIC) mapped to a single manufacturing plant.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/echo-epa/facilities-facility-report" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "110000382684"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | FRS registry id (12 digits) or a program system id such as OH0097039 (NPDES), OHD000817098 (RCRA) or MT0000153 (PWSID). Give id or url. Pattern: ^[A-Za-z0-9_-]{3,40}$. |
| `url` | string | No | An https://echo.epa.gov/detailed-facility-report?fid=... link. Mutually exclusive with id. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "city": "COLUMBUS",
  "compliance": [
    {
      "case_penalties_5yr": null,
      "cases_5yr": null,
      "current_status": "No Violation Identified",
      "formal_actions_5yr": 1,
      "informal_actions_5yr": 2,
      "inspections_5yr": 2,
      "last_inspection_date": "2025-09-26",
      "penalties_5yr": 58000,
      "quarters_in_noncompliance_3yr": 1,
      "quarters_in_snc_3yr": 0,
      "statute": "CAA",
      "window": {
        "end": "2026-12-31",
        "start_3yr": "2024-01-01",
        "start_5yr": "2021-12-19"
      }
    }
  ],
  "county": "Franklin County",
  "data_extracted": [
    {
      "date": "2026-12-18",
      "system": "ICIS-Air"
    }
  ],
  "dfr_url": "https://echo.epa.gov/detailed-facility-report?fid=110000382684",
  "enforcement_cases": [
    {
      "activity_id": "3603851338",
      "case_name": null,
      "case_number": "OH000AA17358",
      "case_type": "Administrative - Formal",
      "issue_date": "2024-01-24",
      "law_section": "OTHER",
      "lead_agency": "State",
      "settlements": [
        {
          "compliance_action_cost": 0,
          "cost_recovery": 0,
          "date": "2024-01-24",
          "federal_penalty": 0,
          "penalty_collected": null,
          "sep_cost": 0,
          "state_local_penalty": 58000
        }
      ],
      "source_id": "AIR/OH0000000125041046",
      "statute": "CAA",
      "system": "ICIS-Air"
    }
  ],
  "epa_region": "05",
  "fips_code": "39049",
  "formal_actions": [
    {
      "date": "2024-01-24",
      "lead_agency": "State",
      "penalty": 58000,
      "penalty_description": null,
      "source_id": "OH0000000125041046",
      "statute": "CAA",
      "type": "Administrative Order"
    }
  ],
  "industry": "Plastics and Rubber Products Manufacturing",
  "informal_actions": [
    {
      "date": "2026-10-14",
      "identifier": "019",
      "lead_agency": "State",
      "source_id": "OHD000817098",
      "statute": "RCRA",
      "system": "RCRAInfo",
      "type": "WRITTEN INFORMAL"
    }
  ],
  "inspections": [
    {
      "activity": null,
      "date": "2026-11-05",
      "finding": null,
      "lead_agency": "State",
      "source_id": "OHD000817098",
      "statute": "RCRA",
      "system": "RCRAInfo",
      "type": "Significant Non-Complier"
    }
  ],
  "latitude": 39.9686,
  "longitude": -83.1369,
  "naics": [
    {
      "code": "336110",
      "description": "Automobile and Light Duty Motor Vehicle Manufacturing",
      "source_id": "13428611",
      "system": "EIS"
    }
  ],
  "name": "CORE MOLDING TECHNOLOGIES INC",
  "observed_at_ms": 1798442286668,
  "permits": [
    {
      "areas": "CAAMACT, CAASIP, CAATVP",
      "expiration_date": null,
      "naics": "336111",
      "name": "CORE MOLDING TECHNOLOGIES, INC.",
      "sic": null,
      "source_id": "OH0000000125041046",
      "status": "Operating",
      "statute": "CAA",
      "system": "ICIS-Air",
      "universe": "Major Emissions"
    }
  ],
  "quarterly_status": [
    {
      "quarters": [
        {
          "end": "2024-03-31",
          "start": "2024-01-01",
          "status": "No Violation Identified"
        }
      ],
      "source_id": "OH0000000125041046",
      "statute": "CAA"
    }
  ],
  "registry_id": "110000382684",
  "sic": [
    {
      "code": "3070",
      "description": "Legacy Docket Conv",
      "source_id": "43228NVSTR800MA",
      "system": "TRI"
    }
  ],
  "state": "OH",
  "street": "800 MANOR PARK DR",
  "totals": {
    "enforcement_cases": 1,
    "formal_actions": 1,
    "informal_actions": 10,
    "inspections": 18,
    "tri_release_years": 10,
    "violations": 26
  },
  "tri_releases": [
    {
      "air_emissions_lbs": 25352,
      "off_site_releases_lbs": 24063,
      "on_site_releases_lbs": 25352,
      "releases_and_transfers_lbs": 49415,
      "releases_to_land_lbs": null,
      "source_id": "43228NVSTR800MA",
      "surface_water_discharges_lbs": null,
      "transfers_to_potws_lbs": 0,
      "underground_injections_lbs": null,
      "year": 2024
    }
  ],
  "violations": [
    {
      "agency": "OH",
      "description": "programs CAAMACT, CAASIP, CAATVP; pollutants FACIL",
      "quarters": [
        {
          "end": "2025-03-31",
          "start": "2025-01-01",
          "value": "2025-01-03"
        }
      ],
      "source_id": "OH0000000125041046",
      "statute": "CAA",
      "type": "FRV"
    }
  ],
  "zip": "43228"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `registry_id` | The 12-digit EPA Facility Registry Service (FRS) identification number. |
| `compliance[].statute` | Environmental statute evaluated for compliance, such as CAA (Clean Air Act) or RCRA (Resource Conservation and Recovery Act). |
| `compliance[].quarters_in_snc_3yr` | Number of quarters within the past 3-year monitoring window that the facility was in Significant Noncompliance (SNC). |
| `compliance[].penalties_5yr` | Total civil and administrative penalties assessed against the facility under the given statute over the last 5 years, in whole dollars. |
| `enforcement_cases[].settlements[].state_local_penalty` | Monetary penalty amount assessed or collected by state or local agencies in the enforcement settlement, in dollars. |
| `formal_actions[].type` | Type of formal enforcement action issued, such as Administrative Order or Notice of Determination. |
| `inspections[].finding` | Compliance finding or evaluation result recorded by the inspecting agency for that evaluation date. |
| `tri_releases[].releases_and_transfers_lbs` | Total pounds of toxic chemicals released on-site and transferred off-site as reported under the Toxics Release Inventory for the calendar year. |
| `totals.violations` | Total count of violations recorded for the facility across all tracked periods. |

### Notes

- The 'id' and 'url' parameters are mutually exclusive; provide either a 3-to-40 character registry or program ID (such as an NPDES permit or RCRA handler ID) or a full ECHO DFR URL.
- To locate facility IDs by name, geographic boundary, or industry sector prior to pulling this report, use [echo-epa/facilities-search-facilities](facilities-search-facilities.md).
- Detailed arrays (such as inspections, formal actions, and enforcement cases) truncate to the most recent 20 entries, while violations keep up to 40 entries, with full counts provided under the 'totals' object.
- For further details on federal and administrative actions listed under 'enforcement_cases', query [echo-epa/enforcement-cases-enforcement-case](enforcement-cases-enforcement-case.md) using the case activity ID.
- Data comes from US EPA ECHO and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/echo-epa/facilities-facility-report.json`](../../../catalog/models/echo-epa/facilities-facility-report.json) · Store page: https://www.sandbase.ai/model/echo-epa/facilities-facility-report
