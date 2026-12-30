# City of New Orleans Building Permits Get Permit API: pricing, parameters and code examples

`data-nola/building-permits-get-permit` · data API · City of New Orleans · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/city-of-new-orleans.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-nola%2Fbuilding-permits-get-permit#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a New Orleans permit number (from search_permits, a code case's last_permit_number, a city page or a document) and need its full record: applicant, zoning, historic district, fees, the next step in its workflow.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-nola%2Fbuilding-permits-get-permit#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-nola%2Fbuilding-permits-get-permit#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-nola/building-permits-get-permit", "permit_number": "22-01937-NEWC"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-nola/building-permits-get-permit', {'permit_number': '22-01937-NEWC'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-nola/building-permits-get-permit", {
  "permit_number": "22-01937-NEWC"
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
	result, err := c.Run(ctx, "data-nola/building-permits-get-permit", sandbase.Params{
		"permit_number": "22-01937-NEWC",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-nola/building-permits-get-permit` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `permit_number` | string | yes | Permit number including its type code, e.g. 22-01937-NEWC; case-insensitive.  |

## Details

This API retrieves a single City of New Orleans building permit by its permit number. It returns both normalized permit details—such as structured contractor information, standardized dates, and valuation—and the raw city record containing local zoning, fees, and workflow metrics. The only required input is the permit number string.

### Use cases

- Look up full zoning, fee totals, and workflow status for a permit identifier found via [data-nola/building-permits-search-permits](building-permits-search-permits.md).
- Inspect contractor and property owner details linked to a violation's associated permit found in [data-nola/code-enforcement-get-code-case](code-enforcement-get-code-case.md).
- Verify project valuation, square footage, and bedroom and bathroom counts for residential real estate due diligence.
- Check inspection counts and whether outstanding fees remain unpaid before property transactions or closings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-nola/building-permits-get-permit" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"permit_number": "22-01937-NEWC"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `permit_number` | string | Yes | Permit number including its type code, e.g. 22-01937-NEWC; case-insensitive. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "1405 Carondelet St",
  "applicant": "Bo Pennington",
  "applied_date": "2022-01-19",
  "city": "New Orleans",
  "completed_date": "2023-05-26",
  "contractors": [
    {
      "company": "Pentek Design Build, LLC",
      "license_number": null,
      "name": "Mark Schroder,Architect,Aia",
      "phone": null,
      "role": "contractor"
    }
  ],
  "description": "New construction of construction of a 3 story home for CSTR",
  "expires_date": null,
  "housing_units": null,
  "issued_date": "2022-07-06",
  "latitude": 29.9404455395573,
  "license": {
    "attribution": "City of New Orleans, Department of Safety and Permits",
    "name": "Creative Commons 1.0 Universal (Public Domain Dedication)",
    "url": "http://creativecommons.org/publicdomain/zero/1.0/legalcode"
  },
  "longitude": -90.07645610393209,
  "observed_at_ms": 1798473897575,
  "owner": "1400 Baronne LLC",
  "parcel_id": "101107101, 101107130, 101107129",
  "permit_class": "Single Family",
  "permit_number": "22-01937-NEWC",
  "permit_type": "New Construction",
  "raw": {
    "address": "1405 Carondelet St",
    "applicant": "Bo Pennington",
    "basementar": "0.0",
    "baths": "5.0",
    "beds": "5.0",
    "bldgarea": "3000.0",
    "bondamount": "0.0",
    "code": "NEWC",
    "constrval": "500000.0",
    "contractors": "Pentek Design Build, LLC, Mark Schroder,Architect,Aia",
    "councildist": "B",
    "currentstatus": "Certificate of Occupancy",
    "currentstatusdate": "2023-05-26T12:03:13.000",
    "daysissued": "324.0",
    "daysopen": "491.0",
    "description": "New construction of construction of a 3 story home for CSTR",
    "division": "SP",
    "exitreason": "Finaled",
    "filingdate": "2022-01-19T12:42:13.000",
    "isclosed": "True",
    "issuedate": "2022-07-06T10:35:21.000",
    "landuse": "Single Family",
    "landuseshort": "RSFD",
    "leadagency": "City of New Orleans",
    "location_1": {
      "latitude": "29.9404455395573",
      "longitude": "-90.07645610393209"
    },
    "m_s": "M",
    "numstring": "22-01937-NEWC",
    "opencomments": "1.0",
    "owner": "1400 Baronne LLC",
    "pin": "101107101, 101107130, 101107129",
    "secondfloo": "0.0",
    "subdivision": "Central City",
    "totalfees": "3060.0",
    "totalinspections": "6.0",
    "type": "New Construction",
    "unpaidfees": "0.0",
    "zoning": "MU-2"
  },
  "source_url": "https://data.nola.gov/resource/rcm3-fn58.json?numstring=22-01937-NEWC",
  "square_feet": 3000,
  "state": "LA",
  "status": "Certificate of Occupancy",
  "status_date": "2023-05-26",
  "valuation_usd": 500000,
  "work_class": null,
  "zip": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `permit_number` | The standard permit identifier containing the year, sequence number, and permit type code (e.g., 22-01937-NEWC). |
| `status` | The current normalized processing status of the permit, such as Certificate of Occupancy. |
| `valuation_usd` | The estimated construction valuation of the project expressed in whole US dollars. |
| `contractors[].name` | The primary individual contact or architect associated with the contracting entity. |
| `contractors[].company` | The legal name of the contracting business assigned to the permit. |
| `raw.zoning` | The municipal zoning classification code designated for the property (e.g., MU-2). |
| `raw.totalfees` | Total permit assessment fees in US dollars as reported in the raw municipal dataset. |
| `raw.unpaidfees` | Remaining unpaid balance of municipal permit fees in US dollars. |
| `raw.totalinspections` | The total count of inspections conducted on the property under this permit. |
| `raw.daysopen` | The total number of days elapsed between permit filing and final disposition. |

### Notes

- The permit_number parameter is case-insensitive but must include the complete type suffix (for example, 22-01937-NEWC).
- Querying a permit number that does not exist returns a not_found error status.
- To discover permit numbers across specific addresses or date ranges, query [data-nola/building-permits-search-permits](building-permits-search-permits.md).
- Data comes from City of New Orleans and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-nola/building-permits-get-permit.json`](../../../catalog/models/data-nola/building-permits-get-permit.json) · Store page: https://www.sandbase.ai/model/data-nola/building-permits-get-permit
