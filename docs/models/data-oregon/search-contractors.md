# Oregon Open Data Portal Search Contractors API: pricing, parameters and code examples

`data-oregon/search-contractors` · data API · Oregon Open Data Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/oregon-open-data-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-oregon%2Fsearch-contractors#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find an Oregon contractor by business or person name, licence number, city, ZIP, county or licence type, or poll CCB for licences and endorsements registered since a date.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-oregon%2Fsearch-contractors#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-oregon%2Fsearch-contractors#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-oregon/search-contractors"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-oregon/search-contractors', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-oregon/search-contractors", {});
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
	result, err := c.Run(ctx, "data-oregon/search-contractors", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-oregon/search-contractors` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | Five-digit ZIP code; also matches ZIP+4 entries. Pattern: ^[0-9]{5}$.  |
| `city` | string |  | City, exact and case-insensitive (`Portland`).  |
| `name` | string |  | Case-insensitive substring of the licensee name; ccb also matches the responsible managing individual, bcd also DBA names. Must not contain % or _.  |
| `limit` | number |  | Licences per page.  |
| `county` | string |  | County, exact and case-insensitive; a trailing `County` is ignored. CCB also uses `Out of State`.  |
| `cursor` | string |  | next_cursor from a previous call with the same filters.  |
| `source` | string |  | `ccb`: Construction Contractors Board active licences (g77e-6bhs, daily). `bcd`: Building Codes Division active trade licences and certifications (vhbr-cuaq, monthly).  |
| `specialty` | string |  | Case-insensitive substring. ccb: endorsement name (`Residential General`, `Home Inspector`). bcd: profession (Electrical, Plumbing, Boiler, Elevator, Prefab, Certification, Combo License, RV and Manuf Dwellings).  |
| `issued_since` | string |  | ccb only. Licences with an endorsement first registered on or after this date, YYYY-MM-DD. Results are newest registration first, so this polls for new licences and endorsements. Both datasets are reloaded wholesale,…  |
| `license_type` | string |  | Case-insensitive substring. ccb: endorsement code, e.g. RGC (residential general), RSC (residential specialty), CGC1/CGC2 (commercial general), CSC1/CSC2, RLC, LBPR (lead-based paint), OCHI (home inspector), OCLS…  |
| `expires_after` | string |  | Only licences with an endorsement (ccb) or licence (bcd) expiring after this date, YYYY-MM-DD. BCD rows without an expiration (most certifications) are excluded. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `license_number` | string |  | Licence number, exact (CCB `28417` or `5001OCLS`, BCD `26-45C`); case-insensitive. Pattern: ^[A-Za-z0-9-]+$.  |

## Details

This API searches active contractor licenses and certifications from Oregon's Construction Contractors Board (CCB) and Building Codes Division (BCD). It accepts search parameters such as licensee name, license number, geographic location, and license type or code. All returned records represent active licenses sorted with newest registrations first.

### Use cases

- Verify the active status, insurance coverage, and bond amounts for a general contractor in Oregon.
- Search for licensed plumbers, electricians, or building inspectors in a specific city or county.
- Monitor newly issued CCB contractor licenses and endorsements registered since a given date.
- Look up a contractor's assigned Responsible Managing Individual using a business name or license number.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-oregon/search-contractors" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | City, exact and case-insensitive (`Portland`). |
| `county` | string | No | County, exact and case-insensitive; a trailing `County` is ignored. CCB also uses `Out of State`. |
| `cursor` | string | No | next_cursor from a previous call with the same filters. |
| `expires_after` | string | No | Only licences with an endorsement (ccb) or licence (bcd) expiring after this date, YYYY-MM-DD. BCD rows without an expiration (most certifications) are excluded. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issued_since` | string | No | ccb only. Licences with an endorsement first registered on or after this date, YYYY-MM-DD. Results are newest registration first, so this polls for new licences and endorsements. Both datasets are reloaded wholesale, so per-row change times cannot track changes. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `license_number` | string | No | Licence number, exact (CCB `28417` or `5001OCLS`, BCD `26-45C`); case-insensitive. Pattern: ^[A-Za-z0-9-]+$. |
| `license_type` | string | No | Case-insensitive substring. ccb: endorsement code, e.g. RGC (residential general), RSC (residential specialty), CGC1/CGC2 (commercial general), CSC1/CSC2, RLC, LBPR (lead-based paint), OCHI (home inspector), OCLS (locksmith). bcd: licence type, e.g. `Plumbing Contractor`, `JP-Journeyman Plumber`, `C-Electrical Contractor`. |
| `limit` | number | No | Licences per page. |
| `name` | string | No | Case-insensitive substring of the licensee name; ccb also matches the responsible managing individual, bcd also DBA names. Must not contain % or _. |
| `source` | string | No | `ccb`: Construction Contractors Board active licences (g77e-6bhs, daily). `bcd`: Building Codes Division active trade licences and certifications (vhbr-cuaq, monthly). |
| `specialty` | string | No | Case-insensitive substring. ccb: endorsement name (`Residential General`, `Home Inspector`). bcd: profession (Electrical, Plumbing, Boiler, Elevator, Prefab, Certification, Combo License, RV and Manuf Dwellings). |
| `zip` | string | No | Five-digit ZIP code; also matches ZIP+4 entries. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "g77e-6bhs",
    "name": "CCB Active Licenses",
    "portal": "data.oregon.gov",
    "updated_at": "2026-12-27T18:05:54Z",
    "url": "https://data.oregon.gov/d/g77e-6bhs"
  },
  "license": {
    "attribution": "Oregon Construction Contractors Board, CCB Active Licenses (data.oregon.gov dataset g77e-6bhs)",
    "name": "Public Domain U.S. Government",
    "url": "https://www.usa.gov/government-works"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798473758827,
  "records": [
    {
      "address": "502E REEDER DR",
      "bonds": [
        {
          "amount_usd": 25000,
          "company": "WESTERN SURETY COMPANY",
          "effective_date": null,
          "expiration_date": "2028-09-17"
        }
      ],
      "business_name": "G1 CONCRETE LLC",
      "city": "HERMISTON",
      "county": "Umatilla",
      "dba_names": null,
      "discipline": null,
      "effective_date": null,
      "endorsements": [
        {
          "code": "RGC",
          "expiration_date": "2028-09-17",
          "issue_date": "2029-09-17",
          "name": "Residential General Contractor"
        }
      ],
      "expiration_date": "2028-09-17",
      "insurance": [
        {
          "amount_usd": 1000000,
          "company": "NAUTILUS INSURANCE COMPANY",
          "expiration_date": "2027-07-27"
        }
      ],
      "issue_date": "2029-09-17",
      "license": {
        "attribution": "Oregon Construction Contractors Board, CCB Active Licenses (data.oregon.gov dataset g77e-6bhs)",
        "name": "Public Domain U.S. Government",
        "url": "https://www.usa.gov/government-works"
      },
      "license_number": "263578",
      "license_type": "RGC",
      "person_name": null,
      "phone": "5417204919",
      "principals": [
        {
          "name": "GUILLERMO JESUS RODAS PEREZ",
          "title": "Responsible Managing Individual"
        }
      ],
      "registry_id": null,
      "related_licenses": [],
      "source_url": "https://data.oregon.gov/resource/g77e-6bhs.json?license_number=263578",
      "specialties": [
        "Residential General Contractor"
      ],
      "state": "OR",
      "status": "active",
      "suspend_date": null,
      "zip": "97838"
    }
  ],
  "source": "ccb",
  "source_url": "https://data.oregon.gov/resource/g77e-6bhs.json?%24select=license_number%2C+license_type+%3D+%27OCHI%27+AS+ochi%2C+max%28orig_regis_date%3A%3Afloating_timest..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of license records returned in the current response page. |
| `next_cursor` | An opaque pagination string to pass into subsequent requests to retrieve the next page of results. |
| `records[].license_number` | The unique identifier assigned to the license or certification by the state agency. |
| `records[].business_name` | The legal business entity name associated with the contractor license, or null if issued to an individual. |
| `records[].endorsements[].code` | The short alphanumeric classification code for the license endorsement, such as RGC or LBPR. |
| `records[].endorsements[].expiration_date` | The date when the endorsement expires, formatted as YYYY-MM-DD. |
| `records[].bonds[].amount_usd` | The total surety bond coverage value on file, expressed in whole US dollars. |
| `records[].insurance[].company` | The name of the insurance carrier providing liability coverage for the contractor. |
| `records[].principals[].name` | The full legal name of a designated officer or Responsible Managing Individual for the license. |

### Notes

- Date filters `expires_after` and `issued_since` require `YYYY-MM-DD` formatting; `issued_since` is only supported when `source` is set to `ccb`.
- All records in both registries are active, so no status filter is provided, and queries yielding zero matches return a successful response with an empty `records` array.
- Pass `records[].license_number` and the matching `source` into [data-oregon/get-license](get-license.md) to retrieve raw underlying registry rows for a specific contractor.
- Data comes from Oregon Open Data Portal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-oregon/search-contractors.json`](../../../catalog/models/data-oregon/search-contractors.json) · Store page: https://www.sandbase.ai/model/data-oregon/search-contractors
