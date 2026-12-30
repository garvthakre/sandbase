# San José Open Data Building Permits Search Permits API: pricing, parameters and code examples

`data-sanjoseca/building-permits-search-permits` · data API · San José Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/san-jos-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-sanjoseca%2Fbuilding-permits-search-permits#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for permits at a San José address or parcel, a contractor's permits, large or new-construction projects, or new permits since a day: pass status issued_last_30_days with issued_since set to the last day you checked…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-sanjoseca%2Fbuilding-permits-search-permits#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-sanjoseca%2Fbuilding-permits-search-permits#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-sanjoseca/building-permits-search-permits"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-sanjoseca/building-permits-search-permits', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-sanjoseca/building-permits-search-permits", {});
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
	result, err := c.Run(ctx, "data-sanjoseca/building-permits-search-permits", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-sanjoseca/building-permits-search-permits` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | 5-digit ZIP code (95131). Pattern: ^[0-9]{5}$.  |
| `sort` | string |  | issued_desc: newest issued first; valuation_desc: largest declared valuation first.  |
| `limit` | number |  | Rows per page.  |
| `cursor` | string |  | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$.  |
| `status` | string |  | Which published list to read. any (default): Active, Expired and permits issued in the last 30 days, each permit once. active: issued and not finaled or expired (includes under inspection); under_inspection: active…  |
| `parcel_id` | string |  | Santa Clara County APN, 23046055 or 230-46-055; matches any parcel a permit lists. Pattern: ^[0-9]{3}-?[0-9]{2}-?[0-9]{3}$.  |
| `contractor` | string |  | Contractor or applicant as published, company or contact (Sunrun, Devcon, Swenson). Case-insensitive; pass whole words: every plain word must appear as a whole word in the permit (Sunrun matches, Sunr does not), and…  |
| `description` | string |  | Permit title (FOLDERNAME): stadium, pool, Microsoft, Block A. Case-insensitive; pass whole words (stadium, not stad): every plain word must appear as a whole word in the permit, and the text must be a substring of the…  |
| `permit_type` | string |  | Folder type, occupancy subtype or work type: New Construction, Solar, ReRoof, Tenant Improvement, Data Center, ADU, Single-Family, Demolition. Case-insensitive; pass whole words (Solar, not Sol): every plain word must…  |
| `issued_since` | string |  | Only permits issued on or after this day, YYYY-MM-DD. To poll for new permits, pass the last day you checked. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issued_until` | string |  | Only permits issued on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `address_param` | string |  | Street line (988 Rock Avenue, 1123 Coleman Ave). Text after a comma is ignored and a trailing Avenue, Street, Drive, Court, Way, Boulevard, Circle, Expressway and similar becomes the city's abbreviation (AV, ST, DR,…  |
| `min_valuation` | number |  | Only permits whose declared valuation is at least this many USD.  |

## Details

This API searches City of San José building permits published across active, expired, and recent 30-day lists. It accepts queries filtered by street address, Santa Clara County APN, contractor name, ZIP code, permit classification, issuance date ranges, or valuation thresholds. Responses provide a paginated list of permits containing site locations, contractor assignments, project descriptions, and current inspection statuses.

### Use cases

- Find all recent and active building permits associated with a specific parcel APN or street address.
- Monitor newly issued permits across San José by polling with a status of issued_last_30_days and an issued_since date.
- Identify high-value construction or commercial renovation projects by setting a minimum valuation filter.
- Review historical or active jobs tied to a specific general contractor or applicant name.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-sanjoseca/building-permits-search-permits" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | Street line (988 Rock Avenue, 1123 Coleman Ave). Text after a comma is ignored and a trailing Avenue, Street, Drive, Court, Way, Boulevard, Circle, Expressway and similar becomes the city's abbreviation (AV, ST, DR, CT, WY, BL, CL, EX). A line starting with a house number matches from the start of the address, so 988 Rock AV does not match 1988 Rock AV; directional prefixes are part of the line (1024 S De Anza Blvd). Pass whole words (988 Rock, not 988 Ro): every plain word must appear as a whole word in the permit. |
| `contractor` | string | No | Contractor or applicant as published, company or contact (Sunrun, Devcon, Swenson). Case-insensitive; pass whole words: every plain word must appear as a whole word in the permit (Sunrun matches, Sunr does not), and the text must be a substring of the contractor or applicant. |
| `cursor` | string | No | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$. |
| `description` | string | No | Permit title (FOLDERNAME): stadium, pool, Microsoft, Block A. Case-insensitive; pass whole words (stadium, not stad): every plain word must appear as a whole word in the permit, and the text must be a substring of the title. |
| `issued_since` | string | No | Only permits issued on or after this day, YYYY-MM-DD. To poll for new permits, pass the last day you checked. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issued_until` | string | No | Only permits issued on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Rows per page. |
| `min_valuation` | number | No | Only permits whose declared valuation is at least this many USD. |
| `parcel_id` | string | No | Santa Clara County APN, 23046055 or 230-46-055; matches any parcel a permit lists. Pattern: ^[0-9]{3}-?[0-9]{2}-?[0-9]{3}$. |
| `permit_type` | string | No | Folder type, occupancy subtype or work type: New Construction, Solar, ReRoof, Tenant Improvement, Data Center, ADU, Single-Family, Demolition. Case-insensitive; pass whole words (Solar, not Sol): every plain word must appear as a whole word in the permit, and the text must be a substring of one of those fields. |
| `sort` | string | No | issued_desc: newest issued first; valuation_desc: largest declared valuation first. |
| `status` | string | No | Which published list to read. any (default): Active, Expired and permits issued in the last 30 days, each permit once. active: issued and not finaled or expired (includes under inspection); under_inspection: active permits with inspections under way; expired; issued_last_30_days: every permit issued in the last 30 days whatever its state, the list to poll for new permits. Finaled permits older than 30 days are not published. |
| `zip` | string | No | 5-digit ZIP code (95131). Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "761b7ae8-3be1-4ad6-923d-c7af6404a904,df4b8461-0c7a-4d16-b85d-ff7f71c5fed5,045b3678-e923-4002-b696-300955bc6d06",
    "name": "Active Building Permits + Expired Building Permits + Last 30 days building permits",
    "portal": "data.sanjoseca.gov",
    "updated_at": "2026-12-28T10:00:26Z",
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
  "observed_at_ms": 1798473469250,
  "records": [
    {
      "address": "3636 PENITENCIA CREEK RD",
      "applied_date": null,
      "city": "SAN JOSE",
      "completed_date": null,
      "contractors": [
        {
          "company": "CASTILLO,ANTHONI",
          "license_number": null,
          "name": "Sergio Castillo",
          "phone": null,
          "role": "contractor"
        }
      ],
      "description": "(P) RPIP-G/P",
      "expires_date": null,
      "housing_units": 0,
      "issued_date": "2026-12-26",
      "latitude": null,
      "license": {
        "attribution": "City of San José Planning, Building and Code Enforcement, via San José Open Data (data.sanjoseca.gov)",
        "name": "Creative Commons CCZero",
        "url": "https://creativecommons.org/publicdomain/zero/1.0/"
      },
      "list": "active",
      "longitude": null,
      "parcel_id": "59924059",
      "permit_class": "Single-Family",
      "permit_number": "2026-153494-RS",
      "permit_type": "1 & 2 Family Detached Dwellings",
      "source_url": "https://data.sanjoseca.gov/api/3/action/datastore_search?resource_id=761b7ae8-3be1-4ad6-923d-c7af6404a904&filters=%7B%22FOLDERNUMBER%22%3A%222026-153494-RS%2...",
      "square_feet": 0,
      "state": "CA",
      "status": "Under Inspection",
      "valuation_usd": 0,
      "work_class": "Sub-Trades Only",
      "zip": "95132"
    }
  ],
  "source_url": "https://data.sanjoseca.gov/api/3/action/datastore_search?resource_id=761b7ae8-3be1-4ad6-923d-c7af6404a904&fields=FOLDERNUMBER%2CFOLDERRSN%2CISSUEDATE&limit=2..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of permit records returned in the current response page. |
| `next_cursor` | An opaque string token passed as the cursor parameter to retrieve the next page of results. |
| `records[].permit_number` | The unique City of San José permit folder identifier, such as 2026-153494-RS. |
| `records[].parcel_id` | The 8-digit Santa Clara County Assessor's Parcel Number (APN) associated with the job site. |
| `records[].status` | The current processing or inspection state of the permit, such as Under Inspection. |
| `records[].issued_date` | The date the permit was officially issued, formatted as YYYY-MM-DD. |
| `records[].valuation_usd` | The declared valuation of the permitted work in US dollars. |
| `records[].contractors[].company` | The business or entity name of the contractor or applicant associated with the permit. |
| `records[].list` | The originating dataset list for the record: active, expired, or issued_last_30_days. |

### Notes

- The dataset only retains permits that are active, expired, or issued within the last 30 days; permits completed more than 30 days ago are excluded.
- Text filters like address_param, contractor, and description require full words, as partial word stems do not return substring matches.
- Use next_cursor in subsequent requests with identical filter parameters to page through full result sets.
- For complete details on a single permit record, use [data-sanjoseca/building-permits-get-permit](building-permits-get-permit.md), or analyze company volumes with [data-sanjoseca/building-permits-contractor-activity](building-permits-contractor-activity.md).
- Data comes from San José Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-sanjoseca/building-permits-search-permits.json`](../../../catalog/models/data-sanjoseca/building-permits-search-permits.json) · Store page: https://www.sandbase.ai/model/data-sanjoseca/building-permits-search-permits
