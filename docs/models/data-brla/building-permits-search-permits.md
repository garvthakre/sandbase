# East Baton Rouge Parish open data Building Permits Search Permits API: pricing, parameters and code examples

`data-brla/building-permits-search-permits` · data API · East Baton Rouge Parish open data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/east-baton-rouge-parish-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-brla%2Fbuilding-permits-search-permits#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for permits at an address or in a ZIP, subdivision or community, work by a contractor, or new activity: to poll for new permits, pass issued_since a week or two before your last check (most permits appear the…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-brla%2Fbuilding-permits-search-permits#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-brla%2Fbuilding-permits-search-permits#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-brla/building-permits-search-permits"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-brla/building-permits-search-permits', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-brla/building-permits-search-permits", {});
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
	result, err := c.Run(ctx, "data-brla/building-permits-search-permits", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-brla/building-permits-search-permits` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | Five-digit ZIP of the site (70815). Pattern: ^[0-9]{5}$.  |
| `city` | string |  | USPS community words (zachary, baker, central, greenwell springs).  |
| `sort` | string |  | issued_desc: newest issued first; applied_desc: newest application first; valuation_desc: largest projectvalue first. Ties break on newest permit id.  |
| `limit` | number |  | Rows per page (1-100).  |
| `cursor` | string |  | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$.  |
| `contractor` | string |  | Contractor company or person name words, case-insensitive (pelican roofing, d.r. horton).  |
| `description` | string |  | Words of the work description (solar panels, cell tower).  |
| `permit_type` | string |  | Words of permit type or designation: new building, re-roof, solar, demolition, occupancy, swimming pool, generator; add (c) or (r) for commercial or residential types (new building permit (c)).  |
| `subdivision` | string |  | Subdivision name words (forest oaks).  |
| `issued_since` | string |  | Only permits issued on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issued_until` | string |  | Only permits issued on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `permit_class` | string |  | Residential or Commercial (designation).  |
| `address_param` | string |  | Site address words in order, case-insensitive (2135 shady oaks, perkins rd).  |
| `applied_since` | string |  | Only permits applied for on or after this day (creationdate), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `applied_until` | string |  | Only permits applied for on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `min_valuation` | number |  | Only permits whose projectvalue is at least this many USD.  |

## Details

This API searches building permits issued in East Baton Rouge Parish since 2011. It accepts optional filters including site address, ZIP code, municipality, contractor name, permit category, valuation thresholds, and application or issuance date windows. Results default to sorting by newest issue date, returning permit details alongside site coordinates and contractor assignments.

### Use cases

- Monitor newly issued building permits across East Baton Rouge Parish by polling with an issue date filter.
- Retrieve the permitting history, reported valuation, and scope of work for a specific street address.
- Track residential and commercial construction volume within designated subdivisions or ZIP codes.
- Audit active and past construction projects associated with a specific contractor company or individual.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-brla/building-permits-search-permits" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | Site address words in order, case-insensitive (2135 shady oaks, perkins rd). |
| `applied_since` | string | No | Only permits applied for on or after this day (creationdate), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `applied_until` | string | No | Only permits applied for on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `city` | string | No | USPS community words (zachary, baker, central, greenwell springs). |
| `contractor` | string | No | Contractor company or person name words, case-insensitive (pelican roofing, d.r. horton). |
| `cursor` | string | No | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$. |
| `description` | string | No | Words of the work description (solar panels, cell tower). |
| `issued_since` | string | No | Only permits issued on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issued_until` | string | No | Only permits issued on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Rows per page (1-100). |
| `min_valuation` | number | No | Only permits whose projectvalue is at least this many USD. |
| `permit_class` | string | No | Residential or Commercial (designation). |
| `permit_type` | string | No | Words of permit type or designation: new building, re-roof, solar, demolition, occupancy, swimming pool, generator; add (c) or (r) for commercial or residential types (new building permit (c)). |
| `sort` | string | No | issued_desc: newest issued first; applied_desc: newest application first; valuation_desc: largest projectvalue first. Ties break on newest permit id. |
| `subdivision` | string | No | Subdivision name words (forest oaks). |
| `zip` | string | No | Five-digit ZIP of the site (70815). Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "7fq7-8j7r",
    "name": "EBR Building Permits",
    "portal": "data.brla.gov",
    "updated_at": "2026-12-28T11:42:00Z",
    "url": "https://data.brla.gov/d/7fq7-8j7r"
  },
  "jurisdiction": {
    "county": "East Baton Rouge Parish",
    "name": "East Baton Rouge Parish",
    "state": "LA"
  },
  "license": {
    "attribution": "Permits and Inspections, City of Baton Rouge-Parish of East Baton Rouge",
    "name": "Public Domain",
    "url": "https://data.brla.gov/d/7fq7-8j7r"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798473780605,
  "records": [
    {
      "address": "2915 HIGHLAND RD",
      "applied_date": "2026-12-24",
      "city": "BATON ROUGE",
      "completed_date": null,
      "contractors": [],
      "description": "I am a new tenant trying to swap utilities from the previous tenant; Suite 300; BRFD",
      "expires_date": null,
      "housing_units": null,
      "issued_date": "2026-12-24",
      "latitude": 30.4216729848944,
      "license": {
        "attribution": "Permits and Inspections, City of Baton Rouge-Parish of East Baton Rouge",
        "name": "Public Domain",
        "url": "https://data.brla.gov/d/7fq7-8j7r"
      },
      "longitude": -91.1780705750068,
      "lot": "1-A",
      "parcel_id": null,
      "permit_class": "Commercial",
      "permit_number": "189224",
      "permit_type": "Occupancy Permit (C)",
      "source_url": "https://data.brla.gov/resource/7fq7-8j7r.json?permitnumber=189224",
      "square_feet": 0,
      "state": "LA",
      "status": null,
      "subdivision": "SOUTH BATON ROUGE",
      "valuation_usd": 0,
      "work_class": null,
      "zip": "70802"
    }
  ],
  "source_url": "https://data.brla.gov/resource/7fq7-8j7r.json?%24order=issueddate+DESC%2C+permitid+DESC%2C+%3Aid&%24limit=25"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of permit records returned in the current page. |
| `next_cursor` | Opaque pagination token to pass into the cursor parameter to retrieve the next page of results. |
| `records[].permit_number` | Unique identifier assigned to the permit by East Baton Rouge Parish. |
| `records[].permit_type` | Category of the permit, often indicating commercial (C) or residential (R) scope. |
| `records[].permit_class` | Designation specifying whether the project is Commercial or Residential. |
| `records[].issued_date` | Date the permit was officially issued, formatted as YYYY-MM-DD. |
| `records[].valuation_usd` | Estimated project value declared for the permit, expressed in whole US dollars. |
| `records[].contractors[].company` | Business name of the contractor registered to the permit. |
| `records[].latitude` | Geographic latitude of the site location in decimal degrees. |
| `records[].longitude` | Geographic longitude of the site location in decimal degrees. |

### Notes

- Date parameters ('applied_since', 'applied_until', 'issued_since', 'issued_until') require 'YYYY-MM-DD' format.
- To poll for recent permits, set 'issued_since' one to two weeks prior to your previous poll and deduplicate on 'permit_number', as some records enter the system with a delay.
- The underlying parish dataset does not track permit status, parcel IDs, completion dates, or expiration dates, so those response fields always return null.
- For single permit lookups by number, use [data-brla/building-permits-get-permit](building-permits-get-permit.md), or analyze contractor permit volumes with [data-brla/building-permits-contractor-activity](building-permits-contractor-activity.md).
- Data comes from East Baton Rouge Parish open data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-brla/building-permits-search-permits.json`](../../../catalog/models/data-brla/building-permits-search-permits.json) · Store page: https://www.sandbase.ai/model/data-brla/building-permits-search-permits
