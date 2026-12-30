# NYC Open Data Building Permits Search Permits API: pricing, parameters and code examples

`data-cityofnewyork-us/building-permits-search-permits` · data API · NYC Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nyc-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cityofnewyork-us%2Fbuilding-permits-search-permits#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Permits at an NYC address, building (bin) or lot (parcel_id); permits pulled by a contractor; new permits in a ZIP or borough; or polling: pass updated_since (the newest updated_at you saw) with sort updated_desc for…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cityofnewyork-us%2Fbuilding-permits-search-permits#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cityofnewyork-us%2Fbuilding-permits-search-permits#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cityofnewyork-us/building-permits-search-permits"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cityofnewyork-us/building-permits-search-permits', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cityofnewyork-us/building-permits-search-permits", {});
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
	result, err := c.Run(ctx, "data-cityofnewyork-us/building-permits-search-permits", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cityofnewyork-us/building-permits-search-permits` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `bin` | string |  | Building Identification Number, exact (resolve_address returns it). Pattern: ^[1-5][0-9]{6}$.  |
| `zip` | string |  | 5-digit ZIP code of the building. Pattern: ^[0-9]{5}$.  |
| `sort` | string |  | issued_desc (default): newest issue date first. applied_desc (bis): newest filing first. updated_desc (dob_now): most recently added or changed first. valuation_desc (dob_now): largest estimated job cost first.  |
| `limit` | number |  | Rows per page.  |
| `cursor` | string |  | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$.  |
| `source` | string |  | dob_now (default): DOB NOW: Build – Approved Permits (rbx6-tga4), every permit issued through DOB NOW since 2016 except electrical, elevator and limited alteration, about 1 million rows. bis: DOB Permit Issuance…  |
| `status` | string |  | Case-insensitive substring of the permit status: issued, signed-off (DOB NOW); issued, re-issued, in process, revoked (BIS).  |
| `borough` | string |  | Manhattan, Bronx, Brooklyn, Queens or Staten Island, case-insensitive.  |
| `parcel_id` | string |  | Borough-Block-Lot, exact: 10 digits (1008350041) or borough-block-lot (1-835-41). resolve_address returns it as bbl.  |
| `contractor` | string |  | Case-insensitive substring of the permittee's business name or of their first and last name (giron contracting, daniel kaykov).  |
| `permit_type` | string |  | Case-insensitive substring over the permit type and permit class. DOB NOW: work type and filing reason (plumbing, sidewalk shed, demolition, solar, renewal). BIS: decoded permit type, subtype and job type (plumbing,…  |
| `issued_since` | string |  | Only permits issued on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issued_until` | string |  | Only permits issued on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `address_param` | string |  | House number and street words in order, case-insensitive, matched against DOB's text (423 Dean Street, 50 E 76th St). Ordinals match DOB's bare numbers (76th finds 76 STREET) and a leading house number is matched…  |
| `applied_since` | string |  | source bis only: permits filed on or after this day, YYYY-MM-DD (DOB NOW posts no application date). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `applied_until` | string |  | source bis only: permits filed on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `min_valuation` | number |  | source dob_now only: estimated job cost of at least this many USD.  |
| `updated_since` | string |  | source dob_now only: rows a daily load added or changed at or after this time (Socrata :updated_at), YYYY-MM-DD (midnight UTC) or RFC 3339. Use it with sort updated_desc to poll for new and changed permits; each…  |
| `contractor_license` | string |  | DOB licence number of the permittee, exact, with or without leading zeros or a type prefix (603349, 0603349, GC-603349); from a record's contractors or from contractor_activity.  |

## Details

This API searches New York City building permits issued by the Department of Buildings across modern DOB NOW records and legacy BIS filings. It accepts filters such as property identifiers, contractor names or license numbers, geographic areas, permit classifications, and date ranges. Results are returned sorted chronologically or by job valuation.

### Use cases

- Find all active and historic building permits issued for a specific address, BIN, or tax lot.
- Track recent construction permits filed or obtained by a specific contractor using their license number.
- Monitor new building or renovation activity within a target ZIP code or borough.
- Poll for newly issued or modified DOB NOW permits using an update timestamp watermark.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cityofnewyork-us/building-permits-search-permits" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | House number and street words in order, case-insensitive, matched against DOB's text (423 Dean Street, 50 E 76th St). Ordinals match DOB's bare numbers (76th finds 76 STREET) and a leading house number is matched exactly, but spelled-out streets differ (BIS writes FIFTH AVENUE where DOB NOW writes 5 AVENUE). Leave out the borough, city and ZIP (use borough and zip). For an exact building, pass bin from resolve_address. |
| `applied_since` | string | No | source bis only: permits filed on or after this day, YYYY-MM-DD (DOB NOW posts no application date). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `applied_until` | string | No | source bis only: permits filed on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `bin` | string | No | Building Identification Number, exact (resolve_address returns it). Pattern: ^[1-5][0-9]{6}$. |
| `borough` | string | No | Manhattan, Bronx, Brooklyn, Queens or Staten Island, case-insensitive. |
| `contractor` | string | No | Case-insensitive substring of the permittee's business name or of their first and last name (giron contracting, daniel kaykov). |
| `contractor_license` | string | No | DOB licence number of the permittee, exact, with or without leading zeros or a type prefix (603349, 0603349, GC-603349); from a record's contractors or from contractor_activity. |
| `cursor` | string | No | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$. |
| `issued_since` | string | No | Only permits issued on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issued_until` | string | No | Only permits issued on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Rows per page. |
| `min_valuation` | number | No | source dob_now only: estimated job cost of at least this many USD. |
| `parcel_id` | string | No | Borough-Block-Lot, exact: 10 digits (1008350041) or borough-block-lot (1-835-41). resolve_address returns it as bbl. |
| `permit_type` | string | No | Case-insensitive substring over the permit type and permit class. DOB NOW: work type and filing reason (plumbing, sidewalk shed, demolition, solar, renewal). BIS: decoded permit type, subtype and job type (plumbing, new building, sidewalk shed, alteration type 1), the codes themselves (EW, A2), or filing status (renewal). |
| `sort` | string | No | issued_desc (default): newest issue date first. applied_desc (bis): newest filing first. updated_desc (dob_now): most recently added or changed first. valuation_desc (dob_now): largest estimated job cost first. |
| `source` | string | No | dob_now (default): DOB NOW: Build – Approved Permits (rbx6-tga4), every permit issued through DOB NOW since 2016 except electrical, elevator and limited alteration, about 1 million rows. bis: DOB Permit Issuance (ipu4-2q9a), legacy BIS permits since 1989, about 4 million rows, still updated for permits that stay in BIS. |
| `status` | string | No | Case-insensitive substring of the permit status: issued, signed-off (DOB NOW); issued, re-issued, in process, revoked (BIS). |
| `updated_since` | string | No | source dob_now only: rows a daily load added or changed at or after this time (Socrata :updated_at), YYYY-MM-DD (midnight UTC) or RFC 3339. Use it with sort updated_desc to poll for new and changed permits; each record's updated_at is the watermark for the next poll. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}([Tt ][0-9]{2}:[0-9]{2}:[0-9]{2}(\.[0-9]+)?([Zz]/[+-][0-9]{2}:[0-9]{2}))?$. |
| `zip` | string | No | 5-digit ZIP code of the building. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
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
  "observed_at_ms": 1798441472753,
  "records": [
    {
      "address": "2032 BEDFORD AVENUE",
      "applied_date": null,
      "bin": "3115971",
      "city": "Brooklyn",
      "completed_date": null,
      "contractors": [
        {
          "company": "AIG DEVELOPERS INC",
          "license_number": "619152",
          "name": "BERNARD WEINGARTEN",
          "phone": null,
          "role": "Permittee (General Contractor)"
        }
      ],
      "description": "UNDERPINNING WORKTYPE FILED IN CONJUNCTION WITH NB B01363430-I1",
      "expires_date": "2027-05-23",
      "housing_units": null,
      "issued_date": "2026-12-24",
      "job_number": "B01363430-S9",
      "latitude": 40.655501,
      "license": {
        "attribution": "NYC Department of Buildings (DOB), via NYC Open Data",
        "name": "NYC Open Data Terms of Use",
        "url": "https://opendata.cityofnewyork.us/overview/#termsofuse"
      },
      "longitude": -73.956359,
      "parcel_id": "3050550059",
      "permit_class": "Initial Permit",
      "permit_number": "B01363430-S9-FO",
      "permit_type": "Foundation",
      "sequence": 1,
      "source": "dob_now",
      "source_url": "https://data.cityofnewyork.us/resource/rbx6-tga4.json?work_permit=B01363430-S9-FO&sequence_number=1&work_type=Foundation",
      "square_feet": null,
      "state": "NY",
      "status": "Permit Issued",
      "updated_at": "2026-12-25T19:42:47.349Z",
      "valuation_usd": 0,
      "work_class": null,
      "zip": "11226"
    }
  ],
  "source_url": "https://data.cityofnewyork.us/resource/rbx6-tga4.json?%24select=*%2C+%3Aupdated_at&%24where=issued_date+IS+NOT+NULL+AND+work_permit+IS+NOT+NULL+AND+work_perm..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of permit records returned in the current response page. |
| `next_cursor` | The pagination token to supply in the cursor parameter of the subsequent request to fetch the next page of results. |
| `records[].permit_number` | The unique identifier assigned to the permit filing. |
| `records[].bin` | The 7-digit Building Identification Number assigned by the NYC Department of City Planning. |
| `records[].parcel_id` | The 10-digit Borough-Block-Lot (BBL) identifier for the property parcel. |
| `records[].issued_date` | The date the permit was approved and issued, formatted as YYYY-MM-DD. |
| `records[].valuation_usd` | The estimated total cost of the permitted work expressed in US dollars. |
| `records[].contractors[].license_number` | The Department of Buildings license number associated with the permittee or contractor. |
| `records[].status` | The current processing or operational status of the permit, such as Permit Issued. |
| `records[].updated_at` | The ISO 8601 UTC timestamp indicating when the permit record was last created or modified in the database. |

### Notes

- When street name spelling is uncertain, resolve the location using [resolve-address](property-records-resolve-address.md) to obtain an exact bin or parcel_id.
- Switch the source parameter to bis to search legacy permits filed between 1989 and 2016 or to filter by applied_since and applied_until dates.
- To poll for incremental updates in dob_now, supply the newest updated_at timestamp into updated_since and set sort to updated_desc.
- Pass next_cursor from the response into the cursor parameter to paginate through matching records; an empty records array is a valid result when no matches exist.
- Data comes from NYC Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cityofnewyork-us/building-permits-search-permits.json`](../../../catalog/models/data-cityofnewyork-us/building-permits-search-permits.json) · Store page: https://www.sandbase.ai/model/data-cityofnewyork-us/building-permits-search-permits
