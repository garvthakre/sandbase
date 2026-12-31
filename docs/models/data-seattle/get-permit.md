# City of Seattle Open Data Permit Details API: pricing, parameters and code examples

`data-seattle/get-permit` · data API · City of Seattle Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/city-of-seattle-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-seattle%2Fget-permit#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A permit number from search_permits, an SDCI link or a document, when every published detail is needed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-seattle%2Fget-permit#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-seattle%2Fget-permit#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-seattle/get-permit", "permit_number": "6545059-CN"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-seattle/get-permit', {'permit_number': '6545059-CN'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-seattle/get-permit", {
  "permit_number": "6545059-CN"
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
	result, err := c.Run(ctx, "data-seattle/get-permit", sandbase.Params{
		"permit_number": "6545059-CN",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-seattle/get-permit` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kind` | string |  | Dataset to look in. Optional: inferred from the permit number suffix (EL electrical; LU and EG land use; FR, RF, ME, CY, BP, SB and FS trade; anything else building).  |
| `permit_number` | string | yes | SDCI permit number, for example 6545059-CN (building), 7163476-EL (electrical), 7168300-FS (trade) or 3044493-LU (land use). Pattern: ^[0-9]{7}-[A-Za-z]{2}(-[0-9]{3})?$.  |

## Details

This API retrieves a single City of Seattle permit record by its Seattle Department of Construction and Inspections (SDCI) permit number. It returns both normalized permit attributes and the raw, unedited columns published by the source dataset. Requests require a permit number, and can optionally specify a dataset kind if it cannot be inferred from the permit suffix.

### Use cases

- Look up full construction, inspection, and review details for a permit discovered via [data-seattle/search-permits](search-permits.md).
- Extract reported project valuations and estimated costs for commercial or residential alterations.
- Identify assigned contractors and license details associated with a specific construction project.
- Audit original dataset columns, such as review cycle metrics and housing unit counts, for a known SDCI permit ID.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-seattle/get-permit" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"permit_number": "6545059-CN"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `kind` | string | No | Dataset to look in. Optional: inferred from the permit number suffix (EL electrical; LU and EG land use; FR, RF, ME, CY, BP, SB and FS trade; anything else building). |
| `permit_number` | string | Yes | SDCI permit number, for example 6545059-CN (building), 7163476-EL (electrical), 7168300-FS (trade) or 3044493-LU (land use). Pattern: ^[0-9]{7}-[A-Za-z]{2}(-[0-9]{3})?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "400 BROAD ST",
  "applied_date": "2016-11-09",
  "city": "SEATTLE",
  "completed_date": "2019-04-26",
  "contractors": [
    {
      "company": "SPACE NEEDLE LLC",
      "license_number": null,
      "name": null,
      "phone": null,
      "role": "contractor"
    }
  ],
  "dataset": {
    "id": "76t5-zqzr",
    "name": "Building Permits",
    "portal": "data.seattle.gov",
    "updated_at": "2026-12-28T02:07:09Z",
    "url": "https://data.seattle.gov/d/76t5-zqzr"
  },
  "description": "Construct substantial alterations to the Space Needle Occupy per plan. (See #6506865 for tower seismic upgrades). Same as original.",
  "expires_date": "2020-07-26",
  "housing_units": 0,
  "issued_date": "2017-07-26",
  "jurisdiction": {
    "county": "King County",
    "name": "City of Seattle",
    "state": "WA"
  },
  "land_use": null,
  "latitude": 47.62049863,
  "license": {
    "attribution": "City of Seattle, Seattle Department of Construction and Inspections: Building Permits (https://data.seattle.gov/d/76t5-zqzr)",
    "name": "Public Domain",
    "url": "https://data.seattle.gov/stories/s/Terms-of-Use/6ukr-wvup"
  },
  "longitude": -122.34931591,
  "observed_at_ms": 1798473520469,
  "parcel_id": null,
  "permit_class": "Commercial",
  "permit_number": "6545059-CN",
  "permit_type": "Building",
  "raw": {
    "applieddate": "2016-11-09T00:00:00.000",
    "completeddate": "2019-04-26T00:00:00.000",
    "contractorcompanyname": "SPACE NEEDLE LLC",
    "daysoutcorrections": "0",
    "dependentbuilding": "0",
    "description": "Construct substantial alterations to the Space Needle  Occupy per plan. (See #6506865 for tower seismic upgrades). Same as original.",
    "estprojectcost": "42000000.0000",
    "expiresdate": "2020-07-26T00:00:00.000",
    "housingcategory": "Commercial Add/Alt",
    "housingunits": "0.0",
    "housingunitsadded": "0.0",
    "housingunitsremoved": "0.0",
    "issueddate": "2017-07-26T00:00:00.000",
    "latitude": "47.62049863",
    "link": {
      "url": "https://services.seattle.gov/portal/customize/LinkToRecord.aspx?altId=6545059-CN"
    },
    "location1": {
      "latitude": "47.62049863",
      "longitude": "-122.34931591"
    },
    "longitude": "-122.34931591",
    "numberreviewcycles": "0",
    "originaladdress1": "400 BROAD ST",
    "originalcity": "SEATTLE",
    "originalstate": "WA",
    "originalzip": "98109",
    "permitclass": "Commercial",
    "permitclassmapped": "Non-Residential",
    "permitnum": "6545059-CN",
    "permittypedesc": "Addition/Alteration",
    "permittypemapped": "Building",
    "statuscurrent": "Completed"
  },
  "source_url": "https://services.seattle.gov/portal/customize/LinkToRecord.aspx?altId=6545059-CN",
  "square_feet": null,
  "state": "WA",
  "status": "Completed",
  "valuation_usd": 42000000,
  "work_class": "Addition/Alteration",
  "zip": "98109"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `permit_number` | The standard SDCI permit identifier string formatted as digits and a type suffix. |
| `status` | The normalized processing status of the permit, such as Completed or Issued. |
| `valuation_usd` | Estimated total cost or valuation of the project in whole US dollars. |
| `applied_date` | The date the permit application was filed, in YYYY-MM-DD format. |
| `issued_date` | The date the permit was approved and issued, in YYYY-MM-DD format. |
| `contractors[].company` | The legal name of the contracting company assigned to the project. |
| `housing_units` | The net number of residential housing units associated with the permitted work. |
| `source_url` | Direct link to the record on the City of Seattle Services portal. |
| `raw` | An object containing every field and column exactly as published in the underlying Seattle Open Data dataset. |

### Notes

- The permit_number must match the pattern ^[0-9]{7}-[A-Za-z]{2}(-[0-9]{3})?$, such as 6545059-CN or 3044493-LU.
- The target dataset is inferred from the permit suffix (e.g., EL for electrical, LU/EG for land use, trade codes for trade permits) unless overridden using the kind parameter.
- If the provided permit number does not exist in the selected dataset, the endpoint returns a not_found error.
- To discover permit numbers by address, date range, or permit status, use [data-seattle/search-permits](search-permits.md).
- Data comes from City of Seattle Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-seattle/get-permit.json`](../../../catalog/models/data-seattle/get-permit.json) · Store page: https://www.sandbase.ai/model/data-seattle/get-permit
