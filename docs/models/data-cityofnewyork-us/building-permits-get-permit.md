# NYC Open Data Building Permits Get Permit API: pricing, parameters and code examples

`data-cityofnewyork-us/building-permits-get-permit` · data API · NYC Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nyc-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cityofnewyork-us%2Fbuilding-permits-get-permit#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_permits, or with a permit number from a DOB notice, to see the permit's renewals, expiry and every published column.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cityofnewyork-us%2Fbuilding-permits-get-permit#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cityofnewyork-us%2Fbuilding-permits-get-permit#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cityofnewyork-us/building-permits-get-permit", "permit_number": "M01005477-I1-EW-SP"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cityofnewyork-us/building-permits-get-permit', {'permit_number': 'M01005477-I1-EW-SP'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cityofnewyork-us/building-permits-get-permit", {
  "permit_number": "M01005477-I1-EW-SP"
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
	result, err := c.Run(ctx, "data-cityofnewyork-us/building-permits-get-permit", sandbase.Params{
		"permit_number": "M01005477-I1-EW-SP",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cityofnewyork-us/building-permits-get-permit` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `permit_number` | string | yes | DOB permit number from a record: DOB NOW B01110047-S3-ST or S00488778-S1-GC-CX; BIS 123499883-02-EW-MH or 321697053-01-PL. Case-insensitive.  |

## Details

This endpoint returns detailed information for a single New York City building permit using its Department of Buildings (DOB) permit number. It accepts permit identifiers from both DOB NOW and the legacy Building Information System (BIS). Responses include current status and metadata, full issuance and renewal histories, contractor details, and raw municipal filing columns.

### Use cases

- Look up current expiration dates and renewal history for a permit number taken from a physical job site notice.
- Verify whether a specific building permit has reached a signed-off status during property due diligence.
- Retrieve contractor license numbers and applicant details associated with a specific construction job.
- Fetch the Borough-Block-Lot (BBL) and Building Identification Number (BIN) tied to a permit to cross-reference with tax records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cityofnewyork-us/building-permits-get-permit" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"permit_number": "M01005477-I1-EW-SP"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `permit_number` | string | Yes | DOB permit number from a record: DOB NOW B01110047-S3-ST or S00488778-S1-GC-CX; BIS 123499883-02-EW-MH or 321697053-01-PL. Case-insensitive. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "350 FIFTH AVENUE",
  "applied_date": null,
  "bin": "1015862",
  "city": "Manhattan",
  "completed_date": null,
  "contractors": [
    {
      "company": "MACKLER MASTER FIRE INC",
      "license_number": "000481",
      "name": "CARMINE ROCA",
      "phone": null,
      "role": "Permittee (F)"
    }
  ],
  "description": "Sprinkler modifications taking place on the 24th Floor as per plans filed herewith. No change in Use, Egress or Occupancy.",
  "expires_date": "2025-02-09",
  "housing_units": null,
  "issuance_count": 2,
  "issuances": [
    {
      "expires_date": "2025-02-09",
      "issued_date": "2024-11-22",
      "permit_class": "Renewal Permit Without Changes",
      "permit_type": "Sprinklers",
      "sequence": 2,
      "source_url": "https://data.cityofnewyork.us/resource/rbx6-tga4.json?work_permit=M01005477-I1-EW-SP&sequence_number=2",
      "status": "Signed-off"
    }
  ],
  "issued_date": "2024-11-22",
  "job_number": "M01005477-I1",
  "latitude": 40.747878,
  "license": {
    "attribution": "NYC Department of Buildings (DOB), via NYC Open Data",
    "name": "NYC Open Data Terms of Use",
    "url": "https://opendata.cityofnewyork.us/overview/#termsofuse"
  },
  "longitude": -73.984979,
  "observed_at_ms": 1798441471810,
  "parcel_id": "1008350041",
  "permit_class": "Renewal Permit Without Changes",
  "permit_number": "M01005477-I1-EW-SP",
  "permit_type": "Sprinklers",
  "raw": {
    "applicant_business_address": "7216 16TH AVENUE",
    "applicant_business_name": "MACKLER MASTER FIRE INC",
    "applicant_first_name": "CARMINE",
    "applicant_last_name": "ROCA",
    "applicant_license": "000481",
    "approved_date": "2024-03-26T00:00:00.000",
    "bbl": "1008350041",
    "bin": "1015862",
    "block": "835",
    "borough": "Manhattan",
    "c_b_no": "105",
    "census_tract": "76",
    "community_board": "105",
    "council_district": "4",
    "estimated_job_costs": "10000",
    "expired_date": "2025-02-09T05:00:00.000",
    "filing_reason": "Renewal Permit Without Changes",
    "filing_representative_business_name": "JENNY FLORES EXPEDITING",
    "filing_representative_first_name": "BIBI",
    "filing_representative_last_name": "R LALBIHARI",
    "house_no": "350",
    "issued_date": "2024-11-22T00:00:00.000",
    "job_description": "Sprinkler modifications taking place on the 24th Floor as per plans filed herewith. No change in Use, Egress or Occupancy.",
    "job_filing_number": "M01005477-I1",
    "latitude": "40.747878",
    "longitude": "-73.984979",
    "lot": "41",
    "nta": "Midtown South-Flatiron-Union Square",
    "owner_business_name": "PR",
    "permit_status": "Signed-off",
    "permittee_s_license_type": "F",
    "sequence_number": "2",
    "street_name": "FIFTH AVENUE",
    "tracking_number": "929110417",
    "work_on_floor": "Floor Number(s) 024 through 024",
    "work_permit": "M01005477-I1-EW-SP",
    "work_type": "Sprinklers",
    "zip_code": "10118"
  },
  "sequence": 2,
  "source": "dob_now",
  "source_url": "https://data.cityofnewyork.us/resource/rbx6-tga4.json?work_permit=M01005477-I1-EW-SP&sequence_number=2&work_type=Sprinklers",
  "square_feet": null,
  "state": "NY",
  "status": "Signed-off",
  "updated_at": "2026-12-07T19:56:03.429Z",
  "valuation_usd": 10000,
  "work_class": null,
  "zip": "10118"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `permit_number` | The Department of Buildings permit identifier, such as a DOB NOW or BIS permit number. |
| `status` | The current filing status of the latest permit issuance, such as 'Signed-off'. |
| `issued_date` | The date when the latest permit sequence was issued, formatted as YYYY-MM-DD. |
| `expires_date` | The expiration date of the latest permit sequence, formatted as YYYY-MM-DD. |
| `valuation_usd` | The estimated construction cost for the permit job in US dollars. |
| `contractors[].license_number` | The city trade license number held by the registered contractor or permittee. |
| `issuances[]` | Array of all initial and renewal permit filings for this permit number, ordered newest first. |
| `issuances[].sequence` | Integer indicating the issuance sequence number, where 1 represents the initial permit. |
| `parcel_id` | The ten-digit Borough-Block-Lot (BBL) tax parcel identifier for the building. |
| `raw` | Object containing all original published database columns for the latest issuance, excluding personal contact information. |

### Notes

- The `permit_number` parameter is case-insensitive and accepts standard DOB NOW formats (e.g., `B01110047-S3-ST`) as well as BIS formats (e.g., `123499883-02-EW-MH` or `123499883-02-EW MH`).
- Inputs that do not conform to recognized DOB permit number patterns return an `invalid_input` error, while unrecognized permit numbers return `not_found`.
- To locate permit numbers by street address, borough, or block, query [data-cityofnewyork-us/building-permits-search-permits](building-permits-search-permits.md).
- Data comes from NYC Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cityofnewyork-us/building-permits-get-permit.json`](../../../catalog/models/data-cityofnewyork-us/building-permits-get-permit.json) · Store page: https://www.sandbase.ai/model/data-cityofnewyork-us/building-permits-get-permit
