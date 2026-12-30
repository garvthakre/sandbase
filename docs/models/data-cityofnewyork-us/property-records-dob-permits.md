# NYC Open Data Property Records Dob Permits API: pricing, parameters and code examples

`data-cityofnewyork-us/property-records-dob-permits` · data API · NYC Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nyc-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cityofnewyork-us%2Fproperty-records-dob-permits#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Construction, alteration, plumbing or demolition permit history for a building once you have its BIN (from `resolve_address`).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cityofnewyork-us%2Fproperty-records-dob-permits#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cityofnewyork-us%2Fproperty-records-dob-permits#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cityofnewyork-us/property-records-dob-permits", "bin": "1015862"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cityofnewyork-us/property-records-dob-permits', {'bin': '1015862'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cityofnewyork-us/property-records-dob-permits", {
  "bin": "1015862"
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
	result, err := c.Run(ctx, "data-cityofnewyork-us/property-records-dob-permits", sandbase.Params{
		"bin": "1015862",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cityofnewyork-us/property-records-dob-permits` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `bin` | string | yes | 7-digit DOB Building Identification Number, e.g. `1015862` (first digit is the borough 1-5). Get it from `resolve_address`. Pattern: ^[1-5][0-9]{6}$.  |
| `limit` | number |  | Permits per page (1-100, default 25).  |
| `cursor` | string |  | Row offset to resume from: the `next_cursor` of the previous page. Pattern: ^[0-9]{1,9}$.  |

## Details

This API retrieves historical building permits issued by the New York City Department of Buildings (DOB) for a specific property using its 7-digit Building Identification Number (BIN). It covers construction, plumbing, equipment, and demolition permits filed through the legacy Building Information System (BIS) dating back to 1989. Records are returned in reverse chronological order based on job and sequence numbers.

### Use cases

- Reviewing the construction and major alteration history of a building prior to acquisition or lease.
- Verifying past general contractor licenses and permit filers associated with specific renovation jobs.
- Checking whether historical plumbing or equipment work was properly permitted and renewed.
- Cross-referencing building alteration codes (A1, A2, DM) against physical building modifications during due diligence.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cityofnewyork-us/property-records-dob-permits" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"bin": "1015862"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bin` | string | Yes | 7-digit DOB Building Identification Number, e.g. `1015862` (first digit is the borough 1-5). Get it from `resolve_address`. Pattern: ^[1-5][0-9]{6}$. |
| `cursor` | string | No | Row offset to resume from: the `next_cursor` of the previous page. Pattern: ^[0-9]{1,9}$. |
| `limit` | number | No | Permits per page (1-100, default 25). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bin": "1015862",
  "count": 25,
  "data_last_modified": "Mon, 28 Dec 2026 00:11:08 GMT",
  "limit": 25,
  "next_cursor": "25",
  "observed_at_ms": 1798441471725,
  "offset": 0,
  "permits": [
    {
      "bbl": "1008350041",
      "block": "00835",
      "borough": "MANHATTAN",
      "dob_run_date": "2026-12-27T00:00:00.000",
      "expiration_date": "2022-11-12",
      "fields": {
        "bbl": "1008350041",
        "bin__": "1015862",
        "bldg_type": "2",
        "block": "00835",
        "borough": "MANHATTAN",
        "community_board": "105",
        "dobrundate": "2026-12-27T00:00:00.000",
        "expiration_date": "11/12/2022",
        "filing_date": "11/01/2021",
        "filing_status": "RENEWAL",
        "gis_census_tract": "76",
        "gis_council_district": "04",
        "gis_latitude": "40.747878",
        "gis_longitude": "-73.984979",
        "gis_nta_name": "Midtown South-Flatiron-Union Square",
        "house__": "350",
        "issuance_date": "11/01/2021",
        "job__": "140976889",
        "job_doc___": "01",
        "job_start_date": "12/07/2020",
        "job_type": "A2",
        "lot": "00041",
        "non_profit": "N",
        "owner_s_business_name": "EMPIRE STATE REALTY TRUST",
        "owner_s_business_type": "PARTNERSHIP",
        "permit_sequence__": "02",
        "permit_si_no": "3878792",
        "permit_status": "ISSUED",
        "permit_subtype": "OT",
        "permit_type": "EW",
        "permittee_s_business_name": "MDB DEVELOPMENT CORP",
        "permittee_s_license__": "0007620",
        "permittee_s_license_type": "GC",
        "self_cert": "Y",
        "site_fill": "NOT APPLICABLE",
        "special_district_1": "MID",
        "street_name": "FIFTH AVENUE",
        "work_type": "OT",
        "zip_code": "10118"
      },
      "filing_date": "2021-11-01",
      "filing_status": "RENEWAL",
      "house_number": "350",
      "issuance_date": "2021-11-01",
      "job_doc_number": "01",
      "job_number": "140976889",
      "job_start_date": "2020-12-07",
      "job_type": "A2",
      "lot": "00041",
      "non_profit": false,
      "owner_business_name": "EMPIRE STATE REALTY TRUST",
      "owner_business_type": "PARTNERSHIP",
      "permit_sequence": "02",
      "permit_si_no": "3878792",
      "permit_status": "ISSUED",
      "permit_subtype": "OT",
      "permit_type": "EW",
      "permittee_business_name": "MDB DEVELOPMENT CORP",
      "permittee_license_type": "GC",
      "self_cert": true,
      "street_name": "FIFTH AVENUE",
      "work_type": "OT",
      "zip_code": "10118"
    }
  ],
  "source_urls": [
    "https://data.cityofnewyork.us/resource/ipu4-2q9a.json?bin__=1015862&%24order=job__+DESC%2Cpermit_sequence__+DESC%2Cpermit_si_no+DESC&%24limit=25&%24offset=0"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `permits[].job_number` | The 9-digit DOB job identifier assigned to the filing, formatted as a string. |
| `permits[].job_type` | The classification code representing the type of work filed, such as A2 for minor alterations or NB for new buildings. |
| `permits[].permit_type` | The two-letter category code for the issued permit, such as EW for equipment work or PL for plumbing. |
| `permits[].permit_status` | The current status of the permit, such as ISSUED. |
| `permits[].filing_status` | Indicates whether the record represents an INITIAL filing or a RENEWAL of an existing permit. |
| `permits[].issuance_date` | The date the permit was granted, formatted as an ISO 8601 date string (YYYY-MM-DD). |
| `permits[].permittee_business_name` | The commercial name of the licensed contractor or company authorized to perform the work. |
| `permits[].fields` | An object containing the complete, unparsed key-value pairs as exported from the original SODA record. |
| `next_cursor` | The pagination cursor string to pass into the subsequent request to retrieve the next page of results. |

### Notes

- Requires a valid 7-digit BIN starting with a borough digit 1 through 5; use [Property Records Resolve Address](property-records-resolve-address.md) to convert a street address to a BIN.
- Pagination is managed via `limit` (between 1 and 100, defaulting to 25) and `cursor` (mapped to row offsets via `next_cursor`).
- If a building has no BIS permits, an internal cross-check against DOB and ECB violations verifies the BIN exists and returns an empty list rather than an error.
- Contains BIS permit filings dating back to 1989; newer jobs filed through the post-2020 DOB NOW system are not included.
- Data comes from NYC Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cityofnewyork-us/property-records-dob-permits.json`](../../../catalog/models/data-cityofnewyork-us/property-records-dob-permits.json) · Store page: https://www.sandbase.ai/model/data-cityofnewyork-us/property-records-dob-permits
