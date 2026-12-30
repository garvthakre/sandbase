# Analyze Boston Building Permits Get Permit API: pricing, parameters and code examples

`data-boston/building-permits-get-permit` · data API · Analyze Boston · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/analyze-boston.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-boston%2Fbuilding-permits-get-permit#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_permits, or when you have a Boston permit number (also the parent permit number of a zoning appeal), to see every published column.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-boston%2Fbuilding-permits-get-permit#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-boston%2Fbuilding-permits-get-permit#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-boston/building-permits-get-permit", "permit_number": "ERT1719099"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-boston/building-permits-get-permit', {'permit_number': 'ERT1719099'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-boston/building-permits-get-permit", {
  "permit_number": "ERT1719099"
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
	result, err := c.Run(ctx, "data-boston/building-permits-get-permit", sandbase.Params{
		"permit_number": "ERT1719099",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-boston/building-permits-get-permit` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `permit_number` | string | yes | ISD permit number, letters then digits (ERT1719099); case-insensitive. Pattern: ^[A-Za-z0-9]+$.  |

## Details

Returns a single approved City of Boston building permit record matching the provided permit number. It provides standardized permit metadata, applicant details, geographic coordinates, external reference links, and the complete raw municipal datastore row. The endpoint requires an Inspectional Services Department (ISD) permit number as input.

### Use cases

- Retrieve complete fee breakdowns and project valuations for a specific Boston building permit.
- Look up the underlying building permit details referenced in a municipal zoning appeal case.
- Inspect the full datastore row and state-plane coordinates after identifying a permit via search.
- Verify the applicant name, work description, and approval status for construction at a known address.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-boston/building-permits-get-permit" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"permit_number": "ERT1719099"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `permit_number` | string | Yes | ISD permit number, letters then digits (ERT1719099); case-insensitive. Pattern: ^[A-Za-z0-9]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "840 Columbus AV",
  "applied_date": null,
  "city": "Boston",
  "completed_date": null,
  "contractors": [
    {
      "company": null,
      "license_number": null,
      "name": "Joseph Cameron",
      "phone": null,
      "role": "applicant"
    }
  ],
  "dataset": {
    "id": "6ddcd912-32a0-43df-9908-63574f8c7e77",
    "name": "Approved Building Permits",
    "portal": "data.boston.gov",
    "updated_at": "2026-12-28T15:00:11Z",
    "url": "https://data.boston.gov/dataset/approved-building-permits"
  },
  "description": "Erect a new 23-story, 275 foot tall, 445,366 sf high-rise mixed use student residential tower on newly created 34,064 SF lot. Tower includes 323 suite style ...",
  "expires_date": null,
  "housing_units": null,
  "issued_date": "2025-08-28",
  "jurisdiction": {
    "county": "Suffolk",
    "name": "Boston",
    "state": "MA"
  },
  "latitude": 42.335848390092764,
  "license": {
    "attribution": "City of Boston Inspectional Services Department, via Analyze Boston (data.boston.gov)",
    "name": "Open Data Commons Public Domain Dedication and License (PDDL)",
    "url": "https://opendatacommons.org/licenses/pddl/1-0/"
  },
  "longitude": -71.08777655442123,
  "observed_at_ms": 1798473926225,
  "parcel_id": "0902704010",
  "permit_class": "Multi",
  "permit_finder_url": "https://permitfinder.boston.gov/permit?id=ERT1719099",
  "permit_number": "ERT1719099",
  "permit_type": "Erect/New Construction",
  "property_id": "437272",
  "raw": {
    "address": "840 Columbus AV",
    "applicant": "Joseph Cameron",
    "city": "Boston",
    "comments": "Erect a new 23-story, 275 foot tall, 445,366 sf high-rise mixed use student residential tower on newly created 34,064 SF lot. Tower includes 323 suite style ...",
    "declared_valuation": "$237,364,095.00",
    "description": "Erect",
    "expiration_date": null,
    "gpsx": "767621.8534653932",
    "gpsy": "2947681.075367734",
    "issued_date": "2025-08-28T17:07:18",
    "occupancytype": "Multi",
    "parcel_id": "902704010",
    "permitnumber": "ERT1719099",
    "permittypedescr": "Erect/New Construction",
    "property_id": "437272",
    "sq_feet": "445366",
    "state": "MA",
    "status": "Open",
    "total_fees": "$2,418,060.00",
    "ward": "9",
    "worktype": "ERECT",
    "x_longitude": "-71.08777655442123",
    "y_latitude": "42.335848390092764",
    "zip": "02120"
  },
  "source_url": "https://data.boston.gov/api/3/action/datastore_search?resource_id=6ddcd912-32a0-43df-9908-63574f8c7e77&filters=%7B%22permitnumber%22%3A%22ERT1719099%22%7D",
  "square_feet": 445366,
  "state": "MA",
  "status": "Open",
  "valuation_usd": 237364095,
  "work_class": "Erect",
  "zip": "02120"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `permit_number` | The official Boston Inspectional Services Department permit identifier, consisting of letters and digits. |
| `issued_date` | The date the permit was issued, represented as an ISO 8601 date string (YYYY-MM-DD). |
| `valuation_usd` | The total declared project valuation converted into an integer in US dollars. |
| `square_feet` | The total floor area covered by the permit, expressed as an integer in square feet. |
| `contractors[].name` | The full name of an individual applicant or contractor associated with the permit. |
| `permit_finder_url` | A direct URL to view the permit record on the City of Boston Permit Finder web portal. |
| `raw.total_fees` | The total permit fees assessed by the city as reported in the raw datastore, formatted as a currency string. |
| `raw.ward` | The Boston municipal ward number where the permitted property is located. |
| `raw.gpsx` | The Massachusetts State Plane X coordinate for the permit location, formatted as a string. |

### Notes

- The `permit_number` parameter is case-insensitive and accepts alphanumeric strings matching the pattern `^[A-Za-z0-9]+$`.
- This dataset tracks issued permits only; requests for pending applications or invalid permit numbers will return a not found response.
- To find permit numbers by address or contractor, query [data-boston/building-permits-search-permits](building-permits-search-permits.md) first.
- You can use the parent permit numbers found in [data-boston/zoning-appeals-search-zoning-appeals](zoning-appeals-search-zoning-appeals.md) to retrieve underlying building permit records.
- Data comes from Analyze Boston and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-boston/building-permits-get-permit.json`](../../../catalog/models/data-boston/building-permits-get-permit.json) · Store page: https://www.sandbase.ai/model/data-boston/building-permits-get-permit
