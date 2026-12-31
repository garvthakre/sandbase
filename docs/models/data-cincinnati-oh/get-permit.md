# City of Cincinnati Open Data Permit Details API: pricing, parameters and code examples

`data-cincinnati-oh/get-permit` · data API · City of Cincinnati Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/city-of-cincinnati-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cincinnati-oh%2Fget-permit#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A permit number from search_permits, a CAGIS ezTrak link or a document, when every work item, status and contractor is needed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cincinnati-oh%2Fget-permit#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cincinnati-oh%2Fget-permit#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cincinnati-oh/get-permit", "permit_number": "2018P03673"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cincinnati-oh/get-permit', {'permit_number': '2018P03673'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cincinnati-oh/get-permit", {
  "permit_number": "2018P03673"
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
	result, err := c.Run(ctx, "data-cincinnati-oh/get-permit", sandbase.Params{
		"permit_number": "2018P03673",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cincinnati-oh/get-permit` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `permit_number` | string | yes | Cincinnati permit number: year, P, five digits, for example 2026P04108 or 2018P03673. Pattern: ^[0-9]{4}[Pp][0-9]{5}$.  |

## Details

Returns a single building permit record from the City of Cincinnati by permit number. The response includes aggregated permit details, individual work items for combination permits, and listed licensed contractors. It requires a valid Cincinnati permit number format.

### Use cases

- Look up all associated trade work items and valuations for a specific permit number discovered via [data-cincinnati-oh/search-permits](search-permits.md).
- Verify the final status and certificate of occupancy completion date for a property renovation.
- Identify licensed contractors and trade roles associated with past construction projects applied between 2012 and 2019.
- Retrieve parcel identifiers and geographic coordinates tied to a specific building permit.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cincinnati-oh/get-permit" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"permit_number": "2018P03673"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `permit_number` | string | Yes | Cincinnati permit number: year, P, five digits, for example 2026P04108 or 2018P03673. Pattern: ^[0-9]{4}[Pp][0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "303 SEITZ ST",
  "applied_date": "2018-05-01",
  "city": "CINCINNATI",
  "completed_date": "2024-05-03",
  "contacts_dataset": {
    "id": "vmk6-gy84",
    "name": "Cincinnati Building Permits Contacts",
    "portal": "data.cincinnati-oh.gov",
    "updated_at": "2026-12-28T13:08:05Z",
    "url": "https://data.cincinnati-oh.gov/d/vmk6-gy84"
  },
  "contacts_source_url": "https://data.cincinnati-oh.gov/resource/vmk6-gy84.json?%24select=number_key%2C+name%2C+relationship%2C+applied_date&%24where=number_key+%3D+%272018P03673%27+...",
  "contractors": [
    {
      "company": "AURA PARTNERS LLC",
      "license_number": null,
      "name": null,
      "phone": null,
      "role": "contractor"
    }
  ],
  "dataset": {
    "id": "uhjb-xac9",
    "name": "Cincinnati Building Permits",
    "portal": "data.cincinnati-oh.gov",
    "updated_at": "2026-12-28T13:02:20Z",
    "url": "https://data.cincinnati-oh.gov/d/uhjb-xac9"
  },
  "description": "Alteration; HVAC",
  "expires_date": "2024-10-29",
  "housing_units": 4,
  "issued_date": "2019-03-21",
  "jurisdiction": {
    "county": "Hamilton County",
    "name": "City of Cincinnati",
    "state": "OH"
  },
  "latitude": 39.11550587791559,
  "license": {
    "attribution": "City of Cincinnati: Cincinnati Building Permits (https://data.cincinnati-oh.gov/d/uhjb-xac9)",
    "name": "Public Domain",
    "url": "https://data.cincinnati-oh.gov/d/uhjb-xac9"
  },
  "longitude": -84.511793359578,
  "neighborhood": "MT. AUBURN",
  "observed_at_ms": 1798473618081,
  "parcel_id": "009400060015",
  "permit_class": "OBC",
  "permit_number": "2018P03673",
  "permit_type": "Building; HVAC",
  "raw": {
    "applieddate": "2018-05-01T00:00:00.000",
    "coissueddate": "2024-05-03T00:00:00.000",
    "companyname": "\"AURA PARTNERS LLC\"",
    "completeddate": "2024-05-03T00:00:00.000",
    "description": "Alteration",
    "estprojectcostdec": "475000",
    "expiresdate": "2024-10-29T00:00:00.000",
    "fee": "7723.88",
    "issueddate": "2019-03-21T00:00:00.000",
    "jurisdiction": "CINCINNATI",
    "latitude": "39.11550587791559",
    "link": "http://cagis.hamilton-co.org/opal/apd.aspx?QSPerm=2018P03673",
    "longitude": "-84.511793359578",
    "neighborhood": "MT. AUBURN",
    "originaladdress1": "303 SEITZ ST",
    "originalcity": "CINCINNATI",
    "originalstate": "OH",
    "originalzip": "45202",
    "permitclass": "OBC",
    "permitnum": "2018P03673",
    "permittype": "CBPCBCP",
    "permittypemapped": "Building",
    "pin": "\"009400060015\"",
    "proposeduse": "\"R-2\"",
    "statuscurrent": "CLOSED",
    "statuscurrentmapped": "Permit Finaled",
    "totalsqft": "4696",
    "units": "4",
    "workclass": "CALTR",
    "workclassmapped": "Existing"
  },
  "source_url": "http://cagis.hamilton-co.org/opal/apd.aspx?QSPerm=2018P03673",
  "square_feet": 4696,
  "state": "OH",
  "status": "Permit Finaled",
  "valuation_usd": 515000,
  "work_class": "Existing",
  "work_items": [
    {
      "certificate_of_occupancy_date": "2024-05-03",
      "completed_date": "2024-05-03",
      "description": "Alteration",
      "expires_date": "2024-10-29",
      "fee_usd": 7723.88,
      "housing_units": 4,
      "issued_date": "2019-03-21",
      "permit_class": "OBC",
      "permit_type": "Building",
      "permit_type_code": "CBPCBCP",
      "proposed_use": "R-2",
      "raw": {
        "applieddate": "2018-05-01T00:00:00.000",
        "coissueddate": "2024-05-03T00:00:00.000",
        "companyname": "\"AURA PARTNERS LLC\"",
        "completeddate": "2024-05-03T00:00:00.000",
        "description": "Alteration",
        "estprojectcostdec": "475000",
        "expiresdate": "2024-10-29T00:00:00.000",
        "fee": "7723.88",
        "issueddate": "2019-03-21T00:00:00.000",
        "jurisdiction": "CINCINNATI",
        "latitude": "39.11550587791559",
        "link": "http://cagis.hamilton-co.org/opal/apd.aspx?QSPerm=2018P03673",
        "longitude": "-84.511793359578",
        "neighborhood": "MT. AUBURN",
        "originaladdress1": "303 SEITZ ST",
        "originalcity": "CINCINNATI",
        "originalstate": "OH",
        "originalzip": "45202",
        "permitclass": "OBC",
        "permitnum": "2018P03673",
        "permittype": "CBPCBCP",
        "permittypemapped": "Building",
        "pin": "\"009400060015\"",
        "proposeduse": "\"R-2\"",
        "statuscurrent": "CLOSED",
        "statuscurrentmapped": "Permit Finaled",
        "totalsqft": "4696",
        "units": "4",
        "workclass": "CALTR",
        "workclassmapped": "Existing"
      },
      "square_feet": 4696,
      "status": "Permit Finaled",
      "status_code": "CLOSED",
      "valuation_usd": 475000,
      "work_class": "Existing",
      "work_class_code": "CALTR"
    }
  ],
  "zip": "45202"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `permit_number` | The unique City of Cincinnati permit identifier formatted as a four-digit year, letter P, and five digits. |
| `status` | Current aggregated progress status of the permit, such as 'Permit Finaled'. |
| `valuation_usd` | Total estimated project cost in US dollars aggregated across all work items. |
| `parcel_id` | Hamilton County parcel identification number (PIN) for the property. |
| `contractors[].company` | Business or trade company name recorded for the contractor on the permit. |
| `contractors[].role` | Relationship code or designated trade role for the contractor on the project. |
| `work_items[].permit_type` | Specific classification of the individual work item, such as 'Building' or 'HVAC'. |
| `work_items[].valuation_usd` | Estimated project valuation in US dollars allocated to that specific work item. |
| `work_items[].certificate_of_occupancy_date` | ISO 8601 date (YYYY-MM-DD) when the Certificate of Occupancy was issued for the work item, or null if none. |

### Notes

- The `permit_number` parameter must match the pattern `^[0-9]{4}[Pp][0-9]{5}$` (e.g., `2018P03673`).
- Querying a non-existent permit number returns a `not_found` error.
- Contacts are restricted to contractors; owners, neighbors, and mailing contacts are excluded.
- To locate permit numbers for a specific parcel or address, use [data-cincinnati-oh/search-permits](search-permits.md).
- Data comes from City of Cincinnati Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cincinnati-oh/get-permit.json`](../../../catalog/models/data-cincinnati-oh/get-permit.json) · Store page: https://www.sandbase.ai/model/data-cincinnati-oh/get-permit
