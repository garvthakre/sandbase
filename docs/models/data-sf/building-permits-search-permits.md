# DataSF open data portal Building Permits Search Permits API: pricing, parameters and code examples

`data-sf/building-permits-search-permits` · data API · DataSF open data portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/datasf-open-data-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-sf%2Fbuilding-permits-search-permits#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for the permit history of a San Francisco address or parcel, a contractor's SF permits, new construction or demolitions in a period, or to poll for new and changed permits: pass updated_since (the time of your last…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-sf%2Fbuilding-permits-search-permits#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-sf%2Fbuilding-permits-search-permits#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-sf/building-permits-search-permits"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-sf/building-permits-search-permits', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-sf/building-permits-search-permits", {});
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
	result, err := c.Run(ctx, "data-sf/building-permits-search-permits", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-sf/building-permits-search-permits` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | ZIP code of the address (94110). Pattern: ^[0-9]{5}$.  |
| `sort` | string |  | issued_desc: newest issued first (unissued last); applied_desc: newest filed first; updated_desc: most recently added or changed first; valuation_desc: largest cost estimate first.  |
| `limit` | number |  | Records per page.  |
| `cursor` | string |  | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]{1,7}$.  |
| `status` | string |  | Case-insensitive substring of the status: issued, complete, filed, expired, cancelled.  |
| `parcel_id` | string |  | Assessor block and lot, exact: 3600/103, 3600-103 or the blklot 3600103 (block 4 digits plus optional letter, lot 3 digits plus optional letter).  |
| `contractor` | string |  | Case-insensitive substring of the firm or person name of any contact on the permit (contractor, architect, engineer, agent ...): Skyline, Stricklin.  |
| `permit_type` | string |  | Case-insensitive substring of the permit type or the building's proposed (else existing) use: new construction, demolition, otc alterations, sign, apartments, office.  |
| `issued_since` | string |  | Only permits issued on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issued_until` | string |  | Only permits issued on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `address_param` | string |  | Case-insensitive substring of the site address, street number and name (1940 Broadway, 3865 19th St). Anything after a comma and units (#2, Unit 2) are ignored; Street, Avenue, Boulevard and similar become DBI's St,…  |
| `applied_since` | string |  | Only permits filed on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `applied_until` | string |  | Only permits filed on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `min_valuation` | number |  | Only permits whose DBI cost estimate is at least this many USD.  |
| `updated_since` | string |  | YYYY-MM-DD (midnight UTC) or RFC 3339 timestamp: only permits DataSF added or changed at or after it (Socrata :updated_at). Poll with the time of your last check and sort updated_desc. Pattern:…  |
| `contractor_license` | string |  | Exact licence number of a contact, as in contractors[].license_number or contractor_activity (a CSLB number such as 727637). Pattern: ^[A-Za-z0-9]+$.  |

## Details

This API searches San Francisco Department of Building Inspection (DBI) building permit records from DataSF dataset i98e-djp9. It accepts filters such as street address, parcel identifier, contractor name or license, permit status, dates, and minimum estimated valuation. Each record returns permit details, estimated costs, property coordinates, and associated contacts including contractors, architects, and engineers.

### Use cases

- Retrieve the historical building and alteration permits for a specific San Francisco street address or parcel.
- List all permits associated with a specific contractor's name or California state license number.
- Monitor newly issued or filed construction permits within a specified date window.
- Poll for daily record changes and status updates using the updated_since timestamp filter.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-sf/building-permits-search-permits" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | Case-insensitive substring of the site address, street number and name (1940 Broadway, 3865 19th St). Anything after a comma and units (#2, Unit 2) are ignored; Street, Avenue, Boulevard and similar become DBI's St, Av, Bl, and 3rd becomes 03rd. Searches every address of a permit. |
| `applied_since` | string | No | Only permits filed on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `applied_until` | string | No | Only permits filed on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `contractor` | string | No | Case-insensitive substring of the firm or person name of any contact on the permit (contractor, architect, engineer, agent ...): Skyline, Stricklin. |
| `contractor_license` | string | No | Exact licence number of a contact, as in contractors[].license_number or contractor_activity (a CSLB number such as 727637). Pattern: ^[A-Za-z0-9]+$. |
| `cursor` | string | No | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]{1,7}$. |
| `issued_since` | string | No | Only permits issued on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issued_until` | string | No | Only permits issued on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Records per page. |
| `min_valuation` | number | No | Only permits whose DBI cost estimate is at least this many USD. |
| `parcel_id` | string | No | Assessor block and lot, exact: 3600/103, 3600-103 or the blklot 3600103 (block 4 digits plus optional letter, lot 3 digits plus optional letter). |
| `permit_type` | string | No | Case-insensitive substring of the permit type or the building's proposed (else existing) use: new construction, demolition, otc alterations, sign, apartments, office. |
| `sort` | string | No | issued_desc: newest issued first (unissued last); applied_desc: newest filed first; updated_desc: most recently added or changed first; valuation_desc: largest cost estimate first. |
| `status` | string | No | Case-insensitive substring of the status: issued, complete, filed, expired, cancelled. |
| `updated_since` | string | No | YYYY-MM-DD (midnight UTC) or RFC 3339 timestamp: only permits DataSF added or changed at or after it (Socrata :updated_at). Poll with the time of your last check and sort updated_desc. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}([Tt ][0-9]{2}:[0-9]{2}:[0-9]{2}(\.[0-9]+)?([Zz]/[+-][0-9]{2}:[0-9]{2}))?$. |
| `zip` | string | No | ZIP code of the address (94110). Pattern: ^[0-9]{5}$. |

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
  "observed_at_ms": 1798473388799,
  "records": [
    {
      "address": "597 Lincoln Wy",
      "applied_date": "2026-11-06",
      "city": "San Francisco",
      "completed_date": null,
      "contractors": [
        {
          "company": "Owner Builder",
          "license_number": "OWN",
          "name": "Owner Owner",
          "phone": null,
          "role": "contractor"
        }
      ],
      "description": "unit 2 lv 4: remove chimney chase above deck and combine front balconies. no change to building height foot print or unit count. (e)guardrail remains",
      "expires_date": null,
      "housing_units": 0,
      "issued_date": "2026-12-24",
      "latitude": 37.765880978,
      "license": {
        "attribution": "City and County of San Francisco, Department of Building Inspection: Building Permits (https://data.sf.gov/d/i98e-djp9) and Building Permits Contacts (https:...",
        "name": "Open Data Commons Public Domain Dedication and License",
        "url": "http://opendatacommons.org/licenses/pddl/1.0/"
      },
      "longitude": -122.464127007,
      "parcel_id": "1744/028",
      "permit_class": "2 family dwelling",
      "permit_number": "202611060516",
      "permit_type": "otc alterations permit",
      "source_url": "https://data.sf.gov/resource/i98e-djp9.json?permit_number=202611060516",
      "square_feet": null,
      "state": "CA",
      "status": "issued",
      "valuation_usd": 5000,
      "work_class": null,
      "zip": "94122"
    }
  ],
  "source_url": "https://data.sf.gov/resource/i98e-djp9.json?%24query=SELECT+*+WHERE+primary_address_flag+%3D+%27Y%27+ORDER+BY+issued_date+DESC+NULL+LAST%2C+%3Aid+LIMIT+25"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].permit_number` | The unique identifier assigned to the permit application by the Department of Building Inspection. |
| `records[].parcel_id` | The Assessor block and lot identifier for the property, such as 1744/028. |
| `records[].valuation_usd` | The estimated project cost calculated by the Department of Building Inspection, expressed in US dollars. |
| `records[].status` | The current processing stage of the permit, such as issued, filed, complete, or cancelled. |
| `records[].housing_units` | The net change in housing units resulting from the permitted work, or null if not applicable. |
| `records[].contractors[].role` | The project role of the associated contact, such as contractor, engineer, designer, or project contact. |
| `records[].contractors[].license_number` | The professional license identifier for the contact, such as a CSLB license number or state engineering board registration. |
| `records[].issued_date` | The date the permit was officially granted, formatted as YYYY-MM-DD. |
| `next_cursor` | Pagination token used to retrieve the subsequent page of records when passed into the cursor parameter. |

### Notes

- Filter dates using the YYYY-MM-DD format for applied and issued ranges, or RFC 3339 timestamps for the updated_since field.
- Pagination is controlled using limit and next_cursor, which should be passed back along with identical search parameters on subsequent requests.
- An empty records array is returned when no permits match the supplied search criteria.
- For direct lookups of single permits by their record identifier, use [data-sf/building-permits-get-permit](building-permits-get-permit.md).
- Data comes from DataSF open data portal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-sf/building-permits-search-permits.json`](../../../catalog/models/data-sf/building-permits-search-permits.json) · Store page: https://www.sandbase.ai/model/data-sf/building-permits-search-permits
