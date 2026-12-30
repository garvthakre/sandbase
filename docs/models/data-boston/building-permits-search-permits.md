# Analyze Boston Building Permits Search Permits API: pricing, parameters and code examples

`data-boston/building-permits-search-permits` · data API · Analyze Boston · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/analyze-boston.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-boston%2Fbuilding-permits-search-permits#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for permits at a Boston address or parcel, a contractor's permits, or new permits since a date: pass issued_since (the last day you checked); the dataset has no application date or row change time, and ISD reloads…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-boston%2Fbuilding-permits-search-permits#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-boston%2Fbuilding-permits-search-permits#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-boston/building-permits-search-permits"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-boston/building-permits-search-permits', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-boston/building-permits-search-permits", {});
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
	result, err := c.Run(ctx, "data-boston/building-permits-search-permits", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-boston/building-permits-search-permits` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | 5-digit ZIP code (02127). Pattern: ^[0-9]{5}$.  |
| `sort` | string |  | issued_desc: newest issued first; valuation_desc: largest declared valuation first.  |
| `limit` | number |  | Rows per page.  |
| `cursor` | string |  | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$.  |
| `status` | string |  | Case-insensitive substring of the status: open, closed, issued, stop work.  |
| `parcel_id` | string |  | Boston parcel id (PID), as in records' parcel_id or the Assessing Department's data (0504219000); exact. Pattern: ^[0-9]{9,10}$.  |
| `contractor` | string |  | Case-insensitive substring of the applicant name (Sunrun, Mellett).  |
| `permit_type` | string |  | Case-insensitive substring over permit type, work type code, work subtype and occupancy type: short form, electrical, solar, roof, demolition, certificate of occupancy, multi. erect matches every permit with work type…  |
| `issued_since` | string |  | Only permits issued on or after this day, YYYY-MM-DD. Use the last day you checked to poll for new permits. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issued_until` | string |  | Only permits issued on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `neighborhood` | string |  | Case-insensitive substring of the neighborhood or mailing city as published (Dorchester, East Boston, Jamaica Plain); central neighborhoods are mostly written Boston.  |
| `address_param` | string |  | Street line, case-insensitive substring (50 Cromwell Road, 840 Columbus Ave). Text after a comma is ignored; a trailing Street, Avenue, Road, Boulevard, Place and similar becomes ISD's abbreviation (ST, AV, RD, BL,…  |
| `min_valuation` | number |  | Only permits whose declared valuation is at least this many USD.  |

## Details

This endpoint searches approved building permits issued by the City of Boston Inspectional Services Department since 2006. Queries can be filtered by street address, parcel identifier, contractor name, permit or work type, status, minimum valuation, and issuance date ranges. It returns consolidated permit records containing project descriptions, applicant details, geographic coordinates, and official permit links.

### Use cases

- Look up active or historic building permits associated with a specific Boston parcel ID or street address.
- Poll for newly issued permits across Boston by setting the issued_since parameter to the last check date.
- Audit recent construction permits and declared project valuations tied to a specific contractor name.
- Track major new construction projects citywide by filtering for high minimum valuations and specific permit types.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-boston/building-permits-search-permits" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | Street line, case-insensitive substring (50 Cromwell Road, 840 Columbus Ave). Text after a comma is ignored; a trailing Street, Avenue, Road, Boulevard, Place and similar becomes ISD's abbreviation (ST, AV, RD, BL, PL). Ranges are written 140-148 Brookline AV, so a number inside a range does not match. |
| `contractor` | string | No | Case-insensitive substring of the applicant name (Sunrun, Mellett). |
| `cursor` | string | No | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$. |
| `issued_since` | string | No | Only permits issued on or after this day, YYYY-MM-DD. Use the last day you checked to poll for new permits. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issued_until` | string | No | Only permits issued on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Rows per page. |
| `min_valuation` | number | No | Only permits whose declared valuation is at least this many USD. |
| `neighborhood` | string | No | Case-insensitive substring of the neighborhood or mailing city as published (Dorchester, East Boston, Jamaica Plain); central neighborhoods are mostly written Boston. |
| `parcel_id` | string | No | Boston parcel id (PID), as in records' parcel_id or the Assessing Department's data (0504219000); exact. Pattern: ^[0-9]{9,10}$. |
| `permit_type` | string | No | Case-insensitive substring over permit type, work type code, work subtype and occupancy type: short form, electrical, solar, roof, demolition, certificate of occupancy, multi. erect matches every permit with work type ERECT (new building permits, their foundation permits and certificates of occupancy); erect/new matches only the Erect/New Construction permit type. |
| `sort` | string | No | issued_desc: newest issued first; valuation_desc: largest declared valuation first. |
| `status` | string | No | Case-insensitive substring of the status: open, closed, issued, stop work. |
| `zip` | string | No | 5-digit ZIP code (02127). Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "6ddcd912-32a0-43df-9908-63574f8c7e77",
    "name": "Approved Building Permits",
    "portal": "data.boston.gov",
    "updated_at": "2026-12-28T15:00:11Z",
    "url": "https://data.boston.gov/dataset/approved-building-permits"
  },
  "jurisdiction": {
    "county": "Suffolk",
    "name": "Boston",
    "state": "MA"
  },
  "license": {
    "attribution": "City of Boston Inspectional Services Department, via Analyze Boston (data.boston.gov)",
    "name": "Open Data Commons Public Domain Dedication and License (PDDL)",
    "url": "https://opendatacommons.org/licenses/pddl/1-0/"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798473926704,
  "records": [
    {
      "address": "250-252 Roslindale AV",
      "applied_date": null,
      "city": "Roslindale",
      "completed_date": null,
      "contractors": [],
      "description": "Work at 252 Roslindale only. Replace existing direct-vent gas fireplace with Heat & Glo SlimLine SL-5F-IFT (MA Approval #P1-0620-407). Install new DVP ventin...",
      "expires_date": "2027-06-26",
      "housing_units": null,
      "issued_date": "2026-12-26",
      "latitude": 42.27956699982347,
      "license": {
        "attribution": "City of Boston Inspectional Services Department, via Analyze Boston (data.boston.gov)",
        "name": "Open Data Commons Public Domain Dedication and License (PDDL)",
        "url": "https://opendatacommons.org/licenses/pddl/1-0/"
      },
      "longitude": -71.13953400132753,
      "parcel_id": "2000844000",
      "permit_class": "1-2FAM",
      "permit_finder_url": "https://permitfinder.boston.gov/permit?id=G1928875",
      "permit_number": "G1928875",
      "permit_type": "Gas Permit",
      "property_id": "118675",
      "source_url": "https://data.boston.gov/api/3/action/datastore_search?resource_id=6ddcd912-32a0-43df-9908-63574f8c7e77&filters=%7B%22permitnumber%22%3A%22G1928875%22%7D",
      "square_feet": 0,
      "state": "MA",
      "status": "Open",
      "valuation_usd": 2950,
      "work_class": "Gas",
      "zip": "02131"
    }
  ],
  "source_url": "https://data.boston.gov/api/3/action/datastore_search_sql?sql=SELECT+permitnumber%2C+worktype%2C+permittypedescr%2C+description%2C+comments%2C+applicant%2C+d..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of permit records returned in the current response page. |
| `next_cursor` | The row offset string to pass into the cursor parameter to fetch the next page of results. |
| `records[].permit_number` | The unique alphanumeric identifier assigned to the permit by the Inspectional Services Department. |
| `records[].address` | The standardized street address for the permitted site, including Boston street abbreviation rules. |
| `records[].parcel_id` | The 10-digit Boston parcel identifier (PID) matching municipal assessing department records. |
| `records[].valuation_usd` | The estimated project cost declared on the permit application, represented as an integer in USD. |
| `records[].issued_date` | The date the permit was granted and approved, formatted as YYYY-MM-DD. |
| `records[].contractors[].name` | The full name of an applicant or licensed contractor associated with the permit. |
| `records[].permit_finder_url` | The direct URL to inspect the permit record on the City of Boston's Permit Finder portal. |
| `records[].status` | The current operational status of the permit, such as Open or Closed. |

### Notes

- Date filters (issued_since and issued_until) require YYYY-MM-DD strings, while address queries drop text after a comma and abbreviate roadway suffixes into ISD standards (e.g., Road becomes RD).
- Pagination relies on passing the string from next_cursor into cursor alongside your original filters; an empty records list is a valid empty result.
- For complete column details on a single record, pass permit_number to [data-boston/building-permits-get-permit](building-permits-get-permit.md), or cross-reference parcel enforcement using [data-boston/code-violations-search-violations](code-violations-search-violations.md).
- Data comes from Analyze Boston and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-boston/building-permits-search-permits.json`](../../../catalog/models/data-boston/building-permits-search-permits.json) · Store page: https://www.sandbase.ai/model/data-boston/building-permits-search-permits
