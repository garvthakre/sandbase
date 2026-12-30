# East Baton Rouge Parish open data Building Permits Get Permit API: pricing, parameters and code examples

`data-brla/building-permits-get-permit` · data API · East Baton Rouge Parish open data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/east-baton-rouge-parish-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-brla%2Fbuilding-permits-get-permit#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_permits, or when you have an East Baton Rouge permit number, to see every site and published column of one permit.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-brla%2Fbuilding-permits-get-permit#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-brla%2Fbuilding-permits-get-permit#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-brla/building-permits-get-permit", "permit_number": "179226"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-brla/building-permits-get-permit', {'permit_number': '179226'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-brla/building-permits-get-permit", {
  "permit_number": "179226"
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
	result, err := c.Run(ctx, "data-brla/building-permits-get-permit", sandbase.Params{
		"permit_number": "179226",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-brla/building-permits-get-permit` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `permit_number` | string | yes | Parish permit number from search_permits or a permit card (187575). Pattern: ^\s*[0-9A-Za-z-]+\s*$.  |

## Details

This API retrieves detailed records for a single East Baton Rouge Parish building permit using its permit number. It returns general permit metadata, estimated project valuations, all associated contractors, and every site location covered by the permit. A raw copy of the parish's primary record is also included.

### Use cases

- Verify project scope, square footage, and valuation for a known permit number.
- List all physical addresses covered under umbrella permits, such as multi-location utility or small-cell installations.
- Extract contractor company names and contact persons assigned to a specific construction job.
- Retrieve raw administrative details such as applicant names and assessed permit fees.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-brla/building-permits-get-permit" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"permit_number": "179226"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `permit_number` | string | Yes | Parish permit number from search_permits or a permit card (187575). Pattern: ^\s*[0-9A-Za-z-]+\s*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "13431 PERKINS RD",
  "applied_date": "2026-02-05",
  "city": "BATON ROUGE",
  "completed_date": null,
  "contractors": [
    {
      "company": "Lincoln Builders of Baton Rouge, Inc.",
      "license_number": null,
      "name": "Justin Whittington",
      "phone": null,
      "role": "contractor"
    }
  ],
  "description": "THIS PROJECT CONSISTS OF A NEW TWO-STORY 65,000 SQUARE FOOT EDUCATIONAL BUILDING SERVING PRE-K - 5TH GRADE.THE PROJECT IS ON AN UNDEVELOPED SITE THAT WILL RE...",
  "expires_date": null,
  "housing_units": null,
  "issued_date": "2026-10-01",
  "latitude": 30.3668585906315,
  "license": {
    "attribution": "Permits and Inspections, City of Baton Rouge-Parish of East Baton Rouge",
    "name": "Public Domain",
    "url": "https://data.brla.gov/d/7fq7-8j7r"
  },
  "longitude": -91.0702299058056,
  "lot": "TR. A-1",
  "observed_at_ms": 1798473780001,
  "parcel_id": null,
  "permit_class": "Commercial",
  "permit_number": "179226",
  "permit_type": "New Building Permit (C)",
  "raw": {
    "address": "13431 PERKINS RD BATON ROUGE LA 70810",
    "applicantname": "Cecilia Gomes",
    "city1": "BATON ROUGE",
    "contractoraddress": "11567 Mercantile Drive, Baton Rouge, LA 70809",
    "contractorname": "Lincoln Builders of Baton Rouge, Inc. - Justin Whittington",
    "creationdate": "2026-02-05T00:00:00.000",
    "designation": "Commercial",
    "geolocation": {
      "human_address": "{\"address\": \"\", \"city\": \"\", \"state\": \"\", \"zip\": \"\"}",
      "latitude": "30.3668585906315",
      "longitude": "-91.0702299058056"
    },
    "issueddate": "2026-10-01T00:00:00.000",
    "lat": "30.366858590631502",
    "long": "-91.070229905805604",
    "lotnumber": "TR. A-1",
    "parishname": "East Baton Rouge",
    "permitfee": "0",
    "permitid": "17497414",
    "permitnumber": "179226",
    "permittype": "New Building Permit (C)",
    "projectdescription": "THIS PROJECT CONSISTS OF A NEW TWO-STORY 65,000 SQUARE FOOT EDUCATIONAL BUILDING SERVING PRE-K - 5TH GRADE.THE PROJECT IS ON AN UNDEVELOPED SITE THAT WILL RE...",
    "projectvalue": "22000000",
    "squarefootage": "65000",
    "state1": "LA",
    "streetaddress": "13431 PERKINS RD",
    "subdivision": "NONE",
    "zip": "70810"
  },
  "sites": [
    {
      "address": "13431 PERKINS RD",
      "city": "BATON ROUGE",
      "latitude": 30.3668585906315,
      "longitude": -91.0702299058056,
      "state": "LA",
      "zip": "70810"
    }
  ],
  "source_url": "https://data.brla.gov/resource/7fq7-8j7r.json?permitnumber=179226",
  "square_feet": 65000,
  "state": "LA",
  "status": null,
  "subdivision": "NONE",
  "valuation_usd": 22000000,
  "work_class": null,
  "zip": "70810"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `permit_number` | The unique East Baton Rouge Parish permit identification string. |
| `applied_date` | The date the permit application was filed, formatted as YYYY-MM-DD. |
| `valuation_usd` | The declared valuation of the construction project in whole US dollars. |
| `square_feet` | The total floor area of the project measured in square feet. |
| `contractors[].company` | The registered corporate or business name of the contractor. |
| `contractors[].name` | The individual contractor or representative name associated with the permit. |
| `sites[].address` | The street address for a specific job site covered by the permit. |
| `sites[].latitude` | The WGS84 latitude coordinate of the job site. |
| `raw.applicantname` | The name of the individual or company who submitted the permit application. |
| `raw.permitfee` | The total fee charged for the permit in USD, formatted as a string. |

### Notes

- The `permit_number` parameter accepts alphanumeric strings and hyphens (pattern `^\s*[0-9A-Za-z-]+\s*$`).
- Requesting an unassigned or non-existent permit number returns a `not_found` response.
- Permits covering multiple locations (such as utility installations) aggregate all individual addresses inside the `sites` array.
- To find permit numbers by street address, contractor, or date range, use [data-brla/building-permits-search-permits](building-permits-search-permits.md).
- Data comes from East Baton Rouge Parish open data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-brla/building-permits-get-permit.json`](../../../catalog/models/data-brla/building-permits-get-permit.json) · Store page: https://www.sandbase.ai/model/data-brla/building-permits-get-permit
