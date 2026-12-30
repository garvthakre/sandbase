# NYC Open Data Housing Court Housing Litigations API: pricing, parameters and code examples

`data-cityofnewyork-us/housing-court-housing-litigations` · data API · NYC Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nyc-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cityofnewyork-us%2Fhousing-court-housing-litigations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Has an NYC landlord or building been taken to housing court by HPD or its tenants (repairs, heat, harassment); every case against a building (bbl or bin, from resolve_address) or against an owner name across buildings…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cityofnewyork-us%2Fhousing-court-housing-litigations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cityofnewyork-us%2Fhousing-court-housing-litigations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cityofnewyork-us/housing-court-housing-litigations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cityofnewyork-us/housing-court-housing-litigations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cityofnewyork-us/housing-court-housing-litigations", {});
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
	result, err := c.Run(ctx, "data-cityofnewyork-us/housing-court-housing-litigations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cityofnewyork-us/housing-court-housing-litigations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `bbl` | string |  | Borough-Block-Lot: 10 digits (2033350193) or 2-3335-193. resolve_address returns it.  |
| `bin` | string |  | 7-digit Building Identification Number. resolve_address returns it. Pattern: ^[1-5][0-9]{6}$.  |
| `zip` | string |  | 5-digit ZIP code. Pattern: ^[0-9]{5}$.  |
| `limit` | number |  | Records per page (1-100, default 25).  |
| `cursor` | string |  | next_cursor of the previous page.  |
| `borough` | string |  | Manhattan, Bronx, Brooklyn, Queens or Staten Island, case-insensitive.  |
| `case_type` | string |  | Case type words, case-insensitive substring (tenant action, heat, comprehensive). HPD spells harassment cases Harrassment.  |
| `respondent` | string |  | Owner, officer or agent name words in order, case-insensitive (irason llc).  |
| `case_status` | string |  | Status prefix, case-insensitive: closed, pending, granted, denied.  |
| `opened_since` | string |  | Case opened on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `opened_until` | string |  | Case opened on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `address_param` | string |  | Address words in order over house number and street (119-17 111 Avenue). Numbered streets are written without ordinals (EAST 163 STREET).  |

## Details

This API queries NYC Housing Court litigation records initiated or joined by the Department of Housing Preservation and Development (HPD) against building owners. It accepts geographic and property identifiers like BBL, BIN, address, ZIP, and borough, as well as case attributes including respondent names, case types, status, and date ranges. Results are ordered newest case first and exclusively detail actions against landlords, officers, and agents.

### Use cases

- Track ongoing harassment or repair-related lawsuits against a specific building using its BBL or BIN.
- Identify all housing court litigation associated with a specific property owner or managing agent name.
- Monitor newly filed HPD cases and tenant actions within a targeted ZIP code or borough.
- Screen potential property acquisitions for past judgments, civil penalties, or official harassment findings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cityofnewyork-us/housing-court-housing-litigations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | Address words in order over house number and street (119-17 111 Avenue). Numbered streets are written without ordinals (EAST 163 STREET). |
| `bbl` | string | No | Borough-Block-Lot: 10 digits (2033350193) or 2-3335-193. resolve_address returns it. |
| `bin` | string | No | 7-digit Building Identification Number. resolve_address returns it. Pattern: ^[1-5][0-9]{6}$. |
| `borough` | string | No | Manhattan, Bronx, Brooklyn, Queens or Staten Island, case-insensitive. |
| `case_status` | string | No | Status prefix, case-insensitive: closed, pending, granted, denied. |
| `case_type` | string | No | Case type words, case-insensitive substring (tenant action, heat, comprehensive). HPD spells harassment cases Harrassment. |
| `cursor` | string | No | next_cursor of the previous page. |
| `limit` | number | No | Records per page (1-100, default 25). |
| `opened_since` | string | No | Case opened on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `opened_until` | string | No | Case opened on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `respondent` | string | No | Owner, officer or agent name words in order, case-insensitive (irason llc). |
| `zip` | string | No | 5-digit ZIP code. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "59kj-x8nc",
    "name": "Housing Litigations",
    "portal": "data.cityofnewyork.us",
    "updated_at": "2026-12-01T21:19:16Z",
    "url": "https://data.cityofnewyork.us/d/59kj-x8nc"
  },
  "license": {
    "attribution": "NYC Department of Housing Preservation and Development (HPD), via NYC Open Data",
    "name": "NYC Open Data Terms of Use",
    "url": "https://opendata.cityofnewyork.us/overview/#termsofuse"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798441474547,
  "records": [
    {
      "address": "1775 DAVIDSON AVENUE",
      "bbl": "2028670151",
      "bin": "2008519",
      "borough": "Bronx",
      "building_id": "60439",
      "case_open_date": "2030-10-05",
      "case_status": "CLOSED",
      "case_type": "Tenant Action",
      "finding_date": null,
      "finding_of_harassment": null,
      "judgement": false,
      "latitude": 40.848813,
      "litigation_id": "376899",
      "longitude": -73.912719,
      "nta": "University Heights (South)-Morris Heights",
      "penalty_usd": null,
      "respondent": "A DAVIDSON LLC",
      "zip": "10453"
    }
  ],
  "source_url": "https://data.cityofnewyork.us/resource/59kj-x8nc.json?%24order=caseopendate+DESC+NULL+LAST%2Clitigationid+DESC&%24limit=25&%24offset=0"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].litigation_id` | The unique identifier assigned to the litigation case by HPD. |
| `records[].case_type` | The category of litigation, such as Tenant Action, Heat and Hot Water, or CONH. |
| `records[].case_status` | Current state of the litigation case, such as CLOSED or APPLICATION PENDING. |
| `records[].case_open_date` | The date the case was initiated, formatted as YYYY-MM-DD. |
| `records[].respondent` | The name of the owner entity, officer, or managing agent named as the respondent in the case. |
| `records[].bbl` | The 10-digit Borough-Block-Lot tax identifier for the property. |
| `records[].bin` | The 7-digit Building Identification Number assigned by the Department of Buildings. |
| `records[].judgement` | Boolean flag indicating whether a formal court judgment was entered against the respondent. |
| `records[].penalty_usd` | Total civil penalty amount in USD assessed against the respondent, or null if none. |
| `next_cursor` | Pagination token to pass into the cursor parameter to retrieve the next page of records. |

### Notes

- Standard property identifiers such as BBL and BIN can be resolved from street addresses using [data-cityofnewyork-us/property-records-resolve-address](property-records-resolve-address.md).
- Pagination uses the limit parameter (1 to 100, default 25) and passes the returned next_cursor string into the cursor parameter for subsequent pages.
- When searching harassment cases via case_type, note that HPD data sources use the spelling 'Harrassment'.
- Respondents in this dataset are exclusively landlords, owners, or their agents; tenant defendants in eviction proceedings are tracked separately in [data-cityofnewyork-us/housing-court-evictions](housing-court-evictions.md).
- Data comes from NYC Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cityofnewyork-us/housing-court-housing-litigations.json`](../../../catalog/models/data-cityofnewyork-us/housing-court-housing-litigations.json) · Store page: https://www.sandbase.ai/model/data-cityofnewyork-us/housing-court-housing-litigations
