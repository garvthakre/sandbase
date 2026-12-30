# City of New Orleans Building Permits Search Permits API: pricing, parameters and code examples

`data-nola/building-permits-search-permits` · data API · City of New Orleans · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/city-of-new-orleans.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-nola%2Fbuilding-permits-search-permits#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Permit questions for New Orleans: what was permitted at an address or parcel, which permits a contractor pulled or an owner filed, new construction, demolition or solar permits in a period, and polling for what…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-nola%2Fbuilding-permits-search-permits#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-nola%2Fbuilding-permits-search-permits#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-nola/building-permits-search-permits"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-nola/building-permits-search-permits', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-nola/building-permits-search-permits", {});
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
	result, err := c.Run(ctx, "data-nola/building-permits-search-permits", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-nola/building-permits-search-permits` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | issued_desc: newest issued first; applied_desc: newest application first; updated_desc: latest status change first; valuation_desc: largest construction value first. Ties break on permit number.  |
| `limit` | number |  | Rows per page.  |
| `owner` | string |  | Property owner name words, case-insensitive, in order.  |
| `cursor` | string |  | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$.  |
| `status` | string |  | Words of the current status: issued, finaled, certificate of occupancy, expired, voided.  |
| `parcel_id` | string |  | Assessor tax bill number (pin) as in records' parcel_id, e.g. 411103321; matches permits that list it alone or among several. Pattern: ^[0-9A-Za-z]+$.  |
| `contractor` | string |  | Contractor company or person name words, as in the contractors column. Case-insensitive; the words must appear in this order, so "Brabol" or "Glynn Woodall".  |
| `description` | string |  | Words of the work description, case-insensitive, in order (solar panels, roof, two story).  |
| `permit_type` | string |  | Words matched against the permit type (New Construction, Demolition, Mechanical HVAC, Solar) and the land use (Single Family, Business Use); a 3-5 letter type code such as NEWC, DEMO, RNVN or HVAC also matches exactly.  |
| `issued_since` | string |  | Only permits issued on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issued_until` | string |  | Only permits issued on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `address_param` | string |  | Site address words. Case-insensitive; the words must appear in this order, so "2500 Thomas" finds 2500 Saint Thomas St and 2500 St Thomas St. A leading house number matches whole (also as part of a range or an address…  |
| `applied_since` | string |  | Only applications filed on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `applied_until` | string |  | Only applications filed on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `min_valuation` | number |  | Only permits whose construction value (constrval) is at least this many USD.  |
| `updated_since` | string |  | YYYY-MM-DD or RFC 3339 timestamp: only permits whose latest workflow event (currentstatusdate) is on or after that day; the time is dropped. Covers newly issued permits and changes such as finaled, expired or voided.…  |

## Details

This API searches building permits issued since 2012 by the City of New Orleans Department of Safety and Permits. It accepts filters for site address, tax parcel ID, contractor, property owner, permit type, description keywords, date ranges, and valuation thresholds. Responses include permit metadata, status updates, construction valuation, contractor details, and geographic coordinates.

### Use cases

- Look up all historical and active building permits associated with a specific address or assessor tax bill parcel ID.
- Track permits recently issued for new construction, demolition, or solar installations across Orleans Parish.
- Monitor workflow status changes such as permit completions, expirations, or revocations using the update date filter.
- Inspect the volume and types of permits associated with a specific contractor or property owner.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-nola/building-permits-search-permits" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | Site address words. Case-insensitive; the words must appear in this order, so "2500 Thomas" finds 2500 Saint Thomas St and 2500 St Thomas St. A leading house number matches whole (also as part of a range or an address list such as 2500-2502 or "..., 2500 Saint Thomas St"), never inside a longer number: "500 Thomas" does not find 2500 Saint Thomas St. |
| `applied_since` | string | No | Only applications filed on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `applied_until` | string | No | Only applications filed on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `contractor` | string | No | Contractor company or person name words, as in the contractors column. Case-insensitive; the words must appear in this order, so "Brabol" or "Glynn Woodall". |
| `cursor` | string | No | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$. |
| `description` | string | No | Words of the work description, case-insensitive, in order (solar panels, roof, two story). |
| `issued_since` | string | No | Only permits issued on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issued_until` | string | No | Only permits issued on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Rows per page. |
| `min_valuation` | number | No | Only permits whose construction value (constrval) is at least this many USD. |
| `owner` | string | No | Property owner name words, case-insensitive, in order. |
| `parcel_id` | string | No | Assessor tax bill number (pin) as in records' parcel_id, e.g. 411103321; matches permits that list it alone or among several. Pattern: ^[0-9A-Za-z]+$. |
| `permit_type` | string | No | Words matched against the permit type (New Construction, Demolition, Mechanical HVAC, Solar) and the land use (Single Family, Business Use); a 3-5 letter type code such as NEWC, DEMO, RNVN or HVAC also matches exactly. |
| `sort` | string | No | issued_desc: newest issued first; applied_desc: newest application first; updated_desc: latest status change first; valuation_desc: largest construction value first. Ties break on permit number. |
| `status` | string | No | Words of the current status: issued, finaled, certificate of occupancy, expired, voided. |
| `updated_since` | string | No | YYYY-MM-DD or RFC 3339 timestamp: only permits whose latest workflow event (currentstatusdate) is on or after that day; the time is dropped. Covers newly issued permits and changes such as finaled, expired or voided. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}([Tt ][0-9]{2}:[0-9]{2}:[0-9]{2}(\.[0-9]+)?([Zz]/[+-][0-9]{2}:[0-9]{2}))?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "rcm3-fn58",
    "name": "Permits",
    "portal": "data.nola.gov",
    "updated_at": "2026-12-28T05:52:55Z",
    "url": "https://data.nola.gov/d/rcm3-fn58"
  },
  "jurisdiction": {
    "county": "Orleans Parish",
    "name": "City of New Orleans",
    "state": "LA"
  },
  "license": {
    "attribution": "City of New Orleans, Department of Safety and Permits",
    "name": "Creative Commons 1.0 Universal (Public Domain Dedication)",
    "url": "http://creativecommons.org/publicdomain/zero/1.0/legalcode"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798473895755,
  "records": [
    {
      "address": "600 Bordeaux St",
      "applicant": "James Joseph Crowley, Jr.",
      "applied_date": "2026-12-10",
      "city": "New Orleans",
      "completed_date": null,
      "contractors": [
        {
          "company": null,
          "license_number": null,
          "name": "James Joseph Crowley, Jr.",
          "phone": null,
          "role": "contractor"
        }
      ],
      "description": "File electrical permits for Mardi Gras Floats PROTEUS",
      "expires_date": null,
      "housing_units": null,
      "issued_date": "2026-12-26",
      "latitude": 29.918150580174583,
      "license": {
        "attribution": "City of New Orleans, Department of Safety and Permits",
        "name": "Creative Commons 1.0 Universal (Public Domain Dedication)",
        "url": "http://creativecommons.org/publicdomain/zero/1.0/legalcode"
      },
      "longitude": -90.10599800750704,
      "owner": "Club La ET Al Crescent",
      "parcel_id": "614106109",
      "permit_class": "Event - N/A",
      "permit_number": "26-36738-EFLO",
      "permit_type": "Float",
      "source_url": "https://data.nola.gov/resource/rcm3-fn58.json?numstring=26-36738-EFLO",
      "square_feet": 0,
      "state": "LA",
      "status": "Permit Issued",
      "status_date": "2026-12-26",
      "valuation_usd": 0,
      "work_class": null,
      "zip": null
    }
  ],
  "source_url": "https://data.nola.gov/resource/rcm3-fn58.json?%24order=issuedate+DESC%2C+numstring+DESC&%24limit=25"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].permit_number` | The unique identifier assigned to the permit by the city, such as 26-36738-EFLO. |
| `records[].address` | The site street address where the permitted work takes place. |
| `records[].parcel_id` | The assessor tax bill number (PIN) linked to the property parcel. |
| `records[].permit_type` | The category of the permit, such as Float, New Construction, or Demolition. |
| `records[].status` | The current workflow status of the permit, such as Permit Issued, Finaled, or Expired. |
| `records[].status_date` | The date when the permit reached its current status, formatted as YYYY-MM-DD. |
| `records[].valuation_usd` | The estimated total construction value of the project in US dollars. |
| `records[].contractors[].name` | The full name of an assigned contractor or applicant associated with the permit. |
| `records[].latitude` | The WGS 84 latitude coordinate of the permit location in decimal degrees. |
| `next_cursor` | An opaque string used as the cursor parameter to fetch the next page of results. |

### Notes

- All text filters are case-insensitive and require matching words to appear in exact sequential order.
- Pagination is handled via the cursor parameter by passing the next_cursor value returned from the previous page.
- To poll for newly changed or finalized permits, query updated_since with sort set to updated_desc rather than filtering on creation timestamps.
- To view all detailed columns for a single record, use [data-nola/building-permits-get-permit](building-permits-get-permit.md), or aggregate contractor volume with [data-nola/building-permits-contractor-activity](building-permits-contractor-activity.md).
- Data comes from City of New Orleans and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-nola/building-permits-search-permits.json`](../../../catalog/models/data-nola/building-permits-search-permits.json) · Store page: https://www.sandbase.ai/model/data-nola/building-permits-search-permits
