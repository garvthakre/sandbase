# Los Angeles Certificates of Occupancy Get Certificate API: pricing, parameters and code examples

`data-lacity/get-certificate` · data API · Los Angeles Certificates of Occupancy · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/los-angeles-certificates-of-occupancy.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-lacity%2Fget-certificate#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_certificates, to see every published column of one certificate, or when you have an LADBS permit number and want its certificate of occupancy and contractor licence.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-lacity%2Fget-certificate#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-lacity%2Fget-certificate#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-lacity/get-certificate", "cofo_number": "269251"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-lacity/get-certificate', {'cofo_number': '269251'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-lacity/get-certificate", {
  "cofo_number": "269251"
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
	result, err := c.Run(ctx, "data-lacity/get-certificate", sandbase.Params{
		"cofo_number": "269251",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-lacity/get-certificate` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cofo_number` | string |  | Certificate of occupancy number from search_certificates, e.g. 269251. Pattern: ^[0-9]{1,9}$.  |
| `permit_number` | string |  | LADBS PCIS permit number, e.g. 24014-20000-00887 (dashes optional): the certificate that closed that permit. Pattern: ^[0-9]{5}-?[0-9]{5}-?[0-9]{5}$.  |

## Details

This API retrieves detailed records for a single City of Los Angeles certificate of occupancy. It returns standardized permit fields alongside raw LADBS filing columns such as zoning codes, floor area definitions, and contractor license metadata. Queries require either a certificate number (`cofo_number`) or the associated LADBS PCIS permit number (`permit_number`).

### Use cases

- Retrieve complete LADBS zoning, lot, and floor area data after locating a record with search-certificates.
- Verify whether a specific building permit has been closed out with an issued certificate of occupancy.
- Inspect the contractor license number, license type, and expiration date associated with completed construction work.
- Check finalized project valuations and square footage for completed structural additions or new builds.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-lacity/get-certificate" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"cofo_number": "269251"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cofo_number` | string | No | Certificate of occupancy number from search_certificates, e.g. 269251. Pattern: ^[0-9]{1,9}$. |
| `permit_number` | string | No | LADBS PCIS permit number, e.g. 24014-20000-00887 (dashes optional): the certificate that closed that permit. Pattern: ^[0-9]{5}-?[0-9]{5}-?[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "9503 N ANDORA PL",
  "applied_date": null,
  "city": "Los Angeles",
  "cofo_number": "269251",
  "completed_date": "2026-10-23",
  "contractors": [
    {
      "company": "SHAPELL HOMES INC",
      "license_number": "1001034",
      "name": null,
      "phone": null,
      "role": "contractor"
    }
  ],
  "description": "NEW ATTACHED 27' X 20'-6\" TRELLIS",
  "expires_date": null,
  "housing_units": null,
  "issued_date": "2026-10-23",
  "latitude": 34.24279,
  "license": {
    "attribution": "Los Angeles Department of Building and Safety (LADBS): Building and Safety Certificate of Occupancy (https://data.lacity.org/d/3f9m-afei)",
    "name": "Creative Commons 1.0 Universal (Public Domain Dedication)",
    "url": "http://creativecommons.org/publicdomain/zero/1.0/legalcode"
  },
  "longitude": -118.62643,
  "observed_at_ms": 1798476625846,
  "parcel_id": "2724-007-004",
  "permit_class": "1 or 2 Family Dwelling",
  "permit_number": "24014-20000-00887",
  "permit_type": "Bldg-Addition",
  "raw": {
    "address_end": "9503",
    "address_start": "9503",
    "assessor_book": "2724",
    "assessor_page": "007",
    "assessor_parcel": "004",
    "census_tract": "1132.37",
    "cofo_issue_date": "2026-10-23T00:00:00.000",
    "cofo_number": "269251",
    "contractor_address": "1140 VIRGINIA DR ATTN: TOLL",
    "contractor_city": "FORT WASHINGTON",
    "contractor_state": "PA",
    "contractors_business_name": "SHAPELL HOMES INC",
    "floor_area_l_a_building_code_definition": "554",
    "floor_area_l_a_zoning_code_definition": "554",
    "initiating_office": "VAN NUYS",
    "issue_date": "2026-10-23T00:00:00.000",
    "latest_status": "CofO Issued",
    "latitude_longitude": {
      "human_address": "{\"address\": \"\", \"city\": \"\", \"state\": \"\", \"zip\": \"\"}",
      "latitude": "34.24279",
      "longitude": "-118.62643"
    },
    "license": "1001034",
    "license_expiration_date": "2025-02-28T00:00:00.000",
    "license_type": "B",
    "lot": "3",
    "of_stories": "0",
    "pcis_permit": "24014-20000-00887",
    "permit_category": "Plan Check",
    "permit_sub_type": "1 or 2 Family Dwelling",
    "permit_type": "Bldg-Addition",
    "reference_old_permit": "24VN03606",
    "status_date": "2026-10-23T00:00:00.000",
    "street_direction": "N",
    "street_name": "ANDORA",
    "street_suffix": "PL",
    "valuation": "25000",
    "work_description": "NEW ATTACHED 27' X 20'-6\" TRELLIS",
    "zip_code": "91311",
    "zone": "(T)(Q)RE20-1-H-K"
  },
  "source_url": "https://data.lacity.org/resource/3f9m-afei.json?cofo_number=269251",
  "square_feet": 554,
  "state": "CA",
  "status": "CofO Issued",
  "valuation_usd": 25000,
  "work_class": null,
  "zip": "91311"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `cofo_number` | The certificate of occupancy identifier issued by LADBS. |
| `permit_number` | The LADBS PCIS permit number that this certificate of occupancy closes. |
| `completed_date` | The date the certificate of occupancy was issued or completed, formatted as YYYY-MM-DD. |
| `contractors[].license_number` | State contractor license number for the contractor assigned to the permit. |
| `parcel_id` | County assessor parcel number formatted as book-page-parcel. |
| `valuation_usd` | Total estimated construction valuation of the permitted work in US dollars. |
| `raw.zone` | City of Los Angeles zoning designation string for the property. |
| `raw.floor_area_l_a_building_code_definition` | Total building area calculated under the Los Angeles Building Code definition, in square feet. |
| `raw.license_expiration_date` | Expiration timestamp for the contractor's license as recorded at the time of issuance. |

### Notes

- Queries accept either a `cofo_number` (1 to 9 digits) or a `permit_number` (15 digits, with optional dashes).
- Requests for non-existent certificate or permit numbers return a `not_found` error.
- If a single `permit_number` links to multiple certificates of occupancy, the API returns an `invalid_input` error listing the matching certificate numbers.
- To find certificate numbers by address, date range, or contractor, query [data-lacity/search-certificates](search-certificates.md) first.
- Data comes from Los Angeles Certificates of Occupancy and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-lacity/get-certificate.json`](../../../catalog/models/data-lacity/get-certificate.json) · Store page: https://www.sandbase.ai/model/data-lacity/get-certificate
