# Oregon Open Data Portal Contractor License Details API: pricing, parameters and code examples

`data-oregon/get-license` · data API · Oregon Open Data Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/oregon-open-data-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-oregon%2Fget-license#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Check that an Oregon contractor is currently licensed and read its endorsements, bonds, insurance and expiration dates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-oregon%2Fget-license#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-oregon%2Fget-license#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-oregon/get-license", "license_number": "28417"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-oregon/get-license', {'license_number': '28417'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-oregon/get-license", {
  "license_number": "28417"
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
	result, err := c.Run(ctx, "data-oregon/get-license", sandbase.Params{
		"license_number": "28417",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-oregon/get-license` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `source` | string |  | `ccb`: Construction Contractors Board active licences (g77e-6bhs, daily). `bcd`: Building Codes Division active trade licences and certifications (vhbr-cuaq, monthly).  |
| `license_type` | string |  | ccb only. `OCHI` reads the Oregon Certified Home Inspector certificate that can share its number with a contractor licence; any other value, such as a record's license_type, reads the contractor licence. Default: the…  |
| `license_number` | string | yes | Licence number, exact (CCB `28417` or `5001OCLS`, BCD `26-45C`); case-insensitive. Pattern: ^[A-Za-z0-9-]+$.  |

## Details

This API retrieves detailed verification data for a single active Oregon contractor or building trade license using its license number. It queries either the Construction Contractors Board (CCB) or the Building Codes Division (BCD) registry. The response includes business details, active endorsements, surety bonds, liability insurance policies, and responsible managing individuals.

### Use cases

- Verify whether a contractor holds an active Oregon CCB license before executing a construction contract.
- Check surety bond coverage amounts and expiration dates to evaluate contractor compliance.
- Confirm liability insurance policy limits and carrier names for risk management audits.
- Identify the designated Responsible Managing Individual (RMI) tied to a specific contractor license.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-oregon/get-license" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"license_number": "28417"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `license_number` | string | Yes | Licence number, exact (CCB `28417` or `5001OCLS`, BCD `26-45C`); case-insensitive. Pattern: ^[A-Za-z0-9-]+$. |
| `license_type` | string | No | ccb only. `OCHI` reads the Oregon Certified Home Inspector certificate that can share its number with a contractor licence; any other value, such as a record's license_type, reads the contractor licence. Default: the contractor licence when both exist. |
| `source` | string | No | `ccb`: Construction Contractors Board active licences (g77e-6bhs, daily). `bcd`: Building Codes Division active trade licences and certifications (vhbr-cuaq, monthly). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "5500 MEADOWS RD. STE 500",
  "bonds": [
    {
      "amount_usd": 80000,
      "company": "FEDERAL INS CO",
      "effective_date": null,
      "expiration_date": "2028-04-07"
    }
  ],
  "business_name": "HOFFMAN CONSTRUCTION COMPANY OF OREGON",
  "city": "LAKE OSWEGO",
  "county": "Clackamas",
  "dataset": {
    "id": "g77e-6bhs",
    "name": "CCB Active Licenses",
    "portal": "data.oregon.gov",
    "updated_at": "2026-12-27T18:05:54Z",
    "url": "https://data.oregon.gov/d/g77e-6bhs"
  },
  "dba_names": null,
  "discipline": null,
  "effective_date": null,
  "endorsements": [
    {
      "code": "CGC1",
      "expiration_date": "2028-04-07",
      "issue_date": "1979-04-25",
      "name": "Commercial General Contractor Level 1"
    }
  ],
  "expiration_date": "2028-04-07",
  "insurance": [
    {
      "amount_usd": 5000000,
      "company": "RRG - AMERICAN CONTRACTORS INS CO",
      "expiration_date": "2027-06-01"
    }
  ],
  "issue_date": "1979-04-25",
  "license": {
    "attribution": "Oregon Construction Contractors Board, CCB Active Licenses (data.oregon.gov dataset g77e-6bhs)",
    "name": "Public Domain U.S. Government",
    "url": "https://www.usa.gov/government-works"
  },
  "license_number": "28417",
  "license_type": "CGC1, RGC",
  "observed_at_ms": 1798473758192,
  "person_name": null,
  "phone": "5032218811",
  "principals": [
    {
      "name": "LEANNE HOIYEE LEGARE",
      "title": "Responsible Managing Individual"
    }
  ],
  "raw": {
    "rows": [
      {
        "address": "5500 MEADOWS RD. STE 500",
        "bond_amount": "80000",
        "bond_company": "FEDERAL INS CO",
        "bond_exp_date": "04/07/2028",
        "city": "LAKE OSWEGO",
        "county_code": "3",
        "county_name": "Clackamas",
        "endorsement_text": "Commercial General Contractor Level 1",
        "exempt_text": "Nonexempt",
        "full_name": "HOFFMAN CONSTRUCTION COMPANY OF OREGON",
        "ins_amount": "5000000",
        "ins_company": "RRG - AMERICAN CONTRACTORS INS CO",
        "ins_exp_date": "06/01/2027",
        "lic_exp_date": "04/07/2028",
        "license_number": "28417",
        "license_type": "CGC1",
        "orig_regis_date": "04/25/1979",
        "phone_number": "5032218811",
        "rmi_name": "LEANNE HOIYEE LEGARE",
        "state": "OR",
        "zip_code": "97035"
      }
    ]
  },
  "registry_id": null,
  "related_licenses": [],
  "source_url": "https://data.oregon.gov/resource/g77e-6bhs.json?license_number=28417",
  "specialties": [
    "Commercial General Contractor Level 1"
  ],
  "state": "OR",
  "status": "active",
  "suspend_date": null,
  "zip": "97035"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `business_name` | Official registered legal name of the licensed contracting business. |
| `status` | Current state of the license, such as active. |
| `expiration_date` | Contractor license expiration date formatted as YYYY-MM-DD. |
| `issue_date` | Original issuance date of the license formatted as YYYY-MM-DD. |
| `bonds[].amount_usd` | Surety bond coverage amount in USD. |
| `bonds[].expiration_date` | Surety bond expiration date formatted as YYYY-MM-DD. |
| `insurance[].amount_usd` | Liability insurance coverage limit in USD. |
| `endorsements[].code` | Short code identifying the specific endorsement or classification, such as CGC1 or RGC. |
| `principals[].name` | Full name of an associated principal or Responsible Managing Individual (RMI). |
| `source_url` | Direct Socrata API query URL used to retrieve the underlying raw dataset rows. |

### Notes

- The license_number parameter is case-insensitive, accepts alphanumeric values and hyphens, and requires an exact match.
- Only active records are included; expired, lapsed, suspended, or invalid license numbers return a not_found error.
- When querying CCB licenses that share an ID with an inspector credential, set license_type to OCHI to retrieve the inspector record instead of the contractor record.
- To discover license numbers by contractor name or location, use [data-oregon/search-contractors](search-contractors.md).
- Data comes from Oregon Open Data Portal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-oregon/get-license.json`](../../../catalog/models/data-oregon/get-license.json) · Store page: https://www.sandbase.ai/model/data-oregon/get-license
