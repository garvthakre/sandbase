# San José Open Data Building Permits Get Permit API: pricing, parameters and code examples

`data-sanjoseca/building-permits-get-permit` · data API · San José Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/san-jos-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-sanjoseca%2Fbuilding-permits-get-permit#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_permits, or when you have a San José building permit number, to read every published column and its current state.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-sanjoseca%2Fbuilding-permits-get-permit#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-sanjoseca%2Fbuilding-permits-get-permit#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-sanjoseca/building-permits-get-permit", "permit_number": "2013-127537-CI"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-sanjoseca/building-permits-get-permit', {'permit_number': '2013-127537-CI'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-sanjoseca/building-permits-get-permit", {
  "permit_number": "2013-127537-CI"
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
	result, err := c.Run(ctx, "data-sanjoseca/building-permits-get-permit", sandbase.Params{
		"permit_number": "2013-127537-CI",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-sanjoseca/building-permits-get-permit` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `permit_number` | string | yes | San José folder number, e.g. 2026-128769-CI or 2013-127537-CI (case-insensitive). Pattern: ^[0-9]{4}-[0-9]{3,8}-[A-Za-z]{1,6}$.  |

## Details

This API retrieves detailed records for a single City of San José building permit using its folder number. It checks active, expired, and recently finaled permit datasets to return standardized permit metadata along with the complete published datastore row. A valid San José folder number is required for the lookup.

### Use cases

- Look up full construction specifications, square footage, and valuation after running [data-sanjoseca/building-permits-search-permits](building-permits-search-permits.md).
- Verify the contractor name and recorded trade approvals associated with an expired or active commercial permit.
- Inspect the current status of a building project to check if it is active, expired, under inspection, or finaled.
- Audit historical permit records and assessor parcel numbers for commercial property due diligence.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-sanjoseca/building-permits-get-permit" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"permit_number": "2013-127537-CI"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `permit_number` | string | Yes | San José folder number, e.g. 2026-128769-CI or 2013-127537-CI (case-insensitive). Pattern: ^[0-9]{4}-[0-9]{3,8}-[A-Za-z]{1,6}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "1123 COLEMAN AV",
  "applied_date": null,
  "city": "SAN JOSE",
  "completed_date": null,
  "contractors": [
    {
      "company": "DEVCON CONSTRUCTION INC",
      "license_number": null,
      "name": "PAMELA WARREN",
      "phone": null,
      "role": "contractor"
    }
  ],
  "dataset": {
    "id": "df4b8461-0c7a-4d16-b85d-ff7f71c5fed5",
    "name": "Expired Building Permits",
    "portal": "data.sanjoseca.gov",
    "updated_at": "2026-12-28T10:00:30Z",
    "url": "https://data.sanjoseca.gov/dataset/expired-building-permits"
  },
  "description": "EARTHQUAKES (BEPM 80%) NEW STADIUM",
  "expires_date": null,
  "housing_units": 0,
  "issued_date": "2013-10-29",
  "jurisdiction": {
    "county": "Santa Clara",
    "name": "San Jose",
    "state": "CA"
  },
  "latitude": null,
  "license": {
    "attribution": "City of San José Planning, Building and Code Enforcement, via San José Open Data (data.sanjoseca.gov)",
    "name": "Creative Commons CCZero",
    "url": "https://creativecommons.org/publicdomain/zero/1.0/"
  },
  "list": "expired",
  "longitude": null,
  "observed_at_ms": 1798473468364,
  "parcel_id": "23046055",
  "permit_class": "Assembly",
  "permit_number": "2013-127537-CI",
  "permit_type": "Commercial/Industrial",
  "raw": {
    "APPLICANT": "DEVCON CONSTRUCTION INC  PAMELA WARREN",
    "ASSESSORS_PARCEL_NUMBER": "23046055",
    "CONTRACTOR": "DEVCON CONSTRUCTION INC  PAMELA WARREN",
    "DWELLINGUNITS": "0",
    "FINALDATE": null,
    "FOLDERDESC": "Commercial/Industrial",
    "FOLDERNAME": "EARTHQUAKES (BEPM 80%) NEW STADIUM",
    "FOLDERNUMBER": "2013-127537-CI",
    "FOLDERRSN": "1553350",
    "ISSUEDATE": "10/29/2013 12:00:00 AM",
    "PERMITAPPROVALS": "B-4. Complete, E-4. Complete, P-4. Complete, M-4. Complete",
    "PERMITVALUATION": "40000000",
    "SQUAREFOOTAGE": "220670",
    "SUBTYPEDESCRIPTION": "Assembly",
    "Status": "Expired",
    "WORKDESCRIPTION": "New Construction",
    "gx_location": "1123  COLEMAN AV  , SAN JOSE CA "
  },
  "source_url": "https://data.sanjoseca.gov/api/3/action/datastore_search?resource_id=df4b8461-0c7a-4d16-b85d-ff7f71c5fed5&filters=%7B%22FOLDERNUMBER%22%3A%222013-127537-CI%2...",
  "square_feet": 220670,
  "state": "CA",
  "status": "Expired",
  "valuation_usd": 40000000,
  "work_class": "New Construction",
  "zip": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `permit_number` | The San José permit folder identifier, matching the pattern of year, numeric ID, and permit type suffix. |
| `status` | The current processing state of the permit, such as Active, Under Inspection, Expired, or Finaled. |
| `contractors[].company` | The business name of the contractor assigned to the permit. |
| `list` | The source municipal register where the permit was located, such as expired or active. |
| `valuation_usd` | The estimated total valuation of the permitted construction work in US dollars. |
| `square_feet` | The total floor area covered by the permit in square feet. |
| `parcel_id` | The Santa Clara County Assessor's Parcel Number (APN) for the property. |
| `raw.PERMITAPPROVALS` | A string listing the individual departmental sign-offs and trade approvals, such as building, electrical, plumbing, and mechanical. |

### Notes

- The permit_number parameter is case-insensitive and requires the standard folder pattern format (for example, 2013-127537-CI).
- Permits finaled more than 30 days ago, unknown numbers, or planning records will return a not_found error; search planning records via [data-sanjoseca/planning-permits-search-planning-permits](planning-permits-search-planning-permits.md).
- The raw object contains all columns from the open data portal datastore row, excluding property owner personal names.
- Data comes from San José Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-sanjoseca/building-permits-get-permit.json`](../../../catalog/models/data-sanjoseca/building-permits-get-permit.json) · Store page: https://www.sandbase.ai/model/data-sanjoseca/building-permits-get-permit
