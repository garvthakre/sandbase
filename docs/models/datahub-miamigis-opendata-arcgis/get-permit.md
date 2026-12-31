# City of Miami Open Data Permit Details API: pricing, parameters and code examples

`datahub-miamigis-opendata-arcgis/get-permit` · data API · City of Miami Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/city-of-miami-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=datahub-miamigis-opendata-arcgis%2Fget-permit#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A permit number from search_permits or a City document, when every published detail is needed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=datahub-miamigis-opendata-arcgis%2Fget-permit#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=datahub-miamigis-opendata-arcgis%2Fget-permit#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "datahub-miamigis-opendata-arcgis/get-permit", "permit_number": "BD21013681001B001"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('datahub-miamigis-opendata-arcgis/get-permit', {'permit_number': 'BD21013681001B001'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("datahub-miamigis-opendata-arcgis/get-permit", {
  "permit_number": "BD21013681001B001"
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
	result, err := c.Run(ctx, "datahub-miamigis-opendata-arcgis/get-permit", sandbase.Params{
		"permit_number": "BD21013681001B001",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/datahub-miamigis-opendata-arcgis/get-permit` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `permit_number` | string | yes | City of Miami permit number, case-insensitive (BD21013681001B001). Pattern: ^[A-Za-z]{2}[0-9]{8}[0-9A-Za-z]{0,12}$.  |

## Details

This API retrieves a single City of Miami building permit record by its permit number. It returns a normalized permit object alongside the complete raw record as published by the city. Requesting an unrecognized permit number results in a not_found error.

### Use cases

- Look up full inspection, certificate, and zoning details for a specific building permit.
- Verify whether a construction project used a private provider for plan reviews and inspections.
- Extract total plan review duration and milestone timestamps for development timeline analysis.
- Check the valuation, square footage, and contractor name associated with a finalized permit.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/datahub-miamigis-opendata-arcgis/get-permit" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"permit_number": "BD21013681001B001"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `permit_number` | string | Yes | City of Miami permit number, case-insensitive (BD21013681001B001). Pattern: ^[A-Za-z]{2}[0-9]{8}[0-9A-Za-z]{0,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "2900 BISCAYNE BLVD",
  "applied_date": "2021-06-17",
  "city": "Miami",
  "completed_date": "2025-09-08",
  "contractors": [
    {
      "company": "STILES MCHUGH LLC",
      "license_number": null,
      "name": null,
      "phone": null,
      "role": "contractor"
    }
  ],
  "description": null,
  "expires_date": null,
  "housing_units": null,
  "issued_date": "2022-12-30",
  "latitude": 25.8044928934784,
  "license": {
    "attribution": "City of Miami, Department of Innovation and Technology, GIS Team: Building Permits Since 2014 (City of Miami Building Department), https://datahub-miamigis.o...",
    "name": "Creative Commons Attribution 4.0 International (CC BY 4.0)",
    "url": "https://creativecommons.org/licenses/by/4.0/"
  },
  "longitude": -80.1895248448728,
  "observed_at_ms": 1798473877705,
  "parcel_id": "0132300131220",
  "permit_class": "Commercial",
  "permit_number": "BD21013681001B001",
  "permit_type": "NEW CONSTRUCTION",
  "process_number": "BD21013681001",
  "raw": {
    "AdditionSQFT": 942759,
    "ApplicationNumber": "BD21013681",
    "BuildingFinalLastInspDate": 1757323980000,
    "BuildingFinalLastInspResult": null,
    "BuildingPermitStatusDescription": "Final",
    "BuildingPermitStatusReasonDescription": "All Inspections are finalized.",
    "Certificatecode": "CO",
    "Certificatedate": "2025-09-08 09:33:00",
    "CompanyCity": "FORT LAUDERDALE ",
    "CompanyName": "STILES MCHUGH LLC",
    "CompanyZip": 33301,
    "DaysInCity": null,
    "DaysInCityNumeric": null,
    "DeliveryAddress": "2900 BISCAYNE BLVD",
    "FirstSubmissionDate": null,
    "FolioNumber": 132300131220,
    "ID": 103539,
    "IsPermitFinal": "YES",
    "IsPrivateProvider": "True",
    "IssuedDate": 1672404960000,
    "Latitude": 25.8044928934784,
    "Longitude": -80.1895248448728,
    "Miami21Zone": "T6-36A-O",
    "NewAdditionCost": "164982826",
    "ObjectId": 103623,
    "PermitNumber": "BD21013681001B001",
    "PlanAcceptedDate": 1632819840000,
    "PlanCreatedDate": 1623951240000,
    "ProcessNumber": "BD21013681001",
    "PropertyType": "Commercial",
    "RemSQFT": 0,
    "RemodelingCost": "0",
    "RequiredCertificate": "CO",
    "ScopeofWork": "NEW CONSTRUCTION",
    "Statusdate": 1757323980000,
    "TotalCost": "164982826",
    "TotalDaysInPlanReview": "458 Day(s) 3 Hour(s) 52 Minute(s) ",
    "TotalDaysInPlanReviewNumeric": 458,
    "TotalSQFT": 942759,
    "WorkItems": "MULTI-FAMILY (CONDO)|GENERAL COMMERCIAL"
  },
  "source_url": "https://services1.arcgis.com/CvuPhqcTQpZPT9qY/arcgis/rest/services/Building_Permits_Since_2014/FeatureServer/0/query?where=PermitNumber+%3D+%27BD21013681001B...",
  "square_feet": 942759,
  "state": "FL",
  "status": "Final",
  "status_date": "2025-09-08",
  "status_reason": "All Inspections are finalized.",
  "valuation_usd": 164982826,
  "work_class": "MULTI-FAMILY (CONDO)|GENERAL COMMERCIAL",
  "zip": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `permit_number` | The official City of Miami building permit number identifier. |
| `status` | Current processing status of the permit, such as Final. |
| `valuation_usd` | Estimated project valuation in US dollars. |
| `square_feet` | Total affected area for the permit in square feet. |
| `contractors[].company` | Business name of the contractor assigned to the permit. |
| `raw.Miami21Zone` | City of Miami 21 zoning classification code for the property. |
| `raw.IsPrivateProvider` | String flag indicating whether plan review or inspections were handled by a private provider. |
| `raw.TotalDaysInPlanReviewNumeric` | Total integer count of days spent in plan review. |
| `raw.Certificatecode` | Code representing the certificate required or issued, such as CO for Certificate of Occupancy. |

### Notes

- The permit_number parameter is case-insensitive and matches the regex pattern ^[A-Za-z]{2}[0-9]{8}[0-9A-Za-z]{0,12}$.
- To look up permits by an application or process number instead of a permit number, use [datahub-miamigis-opendata-arcgis/search-permits](search-permits.md).
- Contractor street addresses are withheld by the data publisher, though contractor city and ZIP code are included in the raw object.
- Data comes from City of Miami Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/datahub-miamigis-opendata-arcgis/get-permit.json`](../../../catalog/models/datahub-miamigis-opendata-arcgis/get-permit.json) · Store page: https://www.sandbase.ai/model/datahub-miamigis-opendata-arcgis/get-permit
