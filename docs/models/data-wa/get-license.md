# Washington L&I contractor registrations Get License API: pricing, parameters and code examples

`data-wa/get-license` · data API · Washington L&I contractor registrations · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/washington-l-i-contractor-registrations.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-wa%2Fget-license#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Verify a contractor before hiring or before trusting a permit's contractor: status, expiry, insurance and who owns or signs for the business.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-wa%2Fget-license#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-wa%2Fget-license#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-wa/get-license", "license_number": "MCKINCL942DW"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-wa/get-license', {'license_number': 'MCKINCL942DW'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-wa/get-license", {
  "license_number": "MCKINCL942DW"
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
	result, err := c.Run(ctx, "data-wa/get-license", sandbase.Params{
		"license_number": "MCKINCL942DW",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-wa/get-license` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `license_number` | string | yes | L&I registration number, case-insensitive (e.g. MCKINCL942DW); search_contractors returns it. Pattern: ^[A-Za-z0-9*]{6,20}$.  |

## Details

This API retrieves a complete Washington State Department of Labor & Industries (L&I) contractor record by registration number. It returns the contractor's status, expiration dates, general liability insurance policies, authorized permit signers, and historical list of business principals.

### Use cases

- Verify that a general or specialty contractor holds an active license before signing a contract.
- Validate general liability insurance coverage amounts and policy expiration dates for compliance.
- Confirm that an individual pulling building permits is authorized to sign under the contractor's license.
- Review current and former company principals to audit business ownership history.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-wa/get-license" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"license_number": "MCKINCL942DW"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `license_number` | string | Yes | L&I registration number, case-insensitive (e.g. MCKINCL942DW); search_contractors returns it. Pattern: ^[A-Za-z0-9*]{6,20}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "PO BOX 24567",
  "authorized_signers": [],
  "bonds": null,
  "business_name": "MCKINSTRY CO LLC",
  "business_type": "Limited Liability Company",
  "city": "Seattle",
  "county": null,
  "datasets": [
    {
      "id": "m8qx-ubtq",
      "license": {
        "attribution": "Washington State Department of Labor & Industries (L&I), published on data.wa.gov",
        "name": "Open Data Commons Public Domain Dedication and License (PDDL)",
        "url": "http://opendatacommons.org/licenses/pddl/1.0/"
      },
      "name": "L&I Contractor License Data - General",
      "portal": "data.wa.gov",
      "rows": 1,
      "updated_at": "2026-12-28T01:36:23Z",
      "url": "https://data.wa.gov/d/m8qx-ubtq"
    }
  ],
  "discipline": null,
  "effective_date": "2006-03-16",
  "expiration_date": "2028-03-16",
  "insurance": [
    {
      "agency": "HUB INTERNATIONAL Bothell",
      "amount_usd": 2000000,
      "cancel_date": null,
      "company": "Travelers Indemnity Company Th",
      "effective_date": "2025-01-31",
      "expiration_date": "2027-03-01",
      "policy_number": "VTC2K-CO-5643B901-IN"
    }
  ],
  "issue_date": null,
  "license": {
    "attribution": "Washington State Department of Labor & Industries (L&I), published on data.wa.gov",
    "name": "Open Data Commons Public Domain Dedication and License (PDDL)",
    "url": "http://opendatacommons.org/licenses/pddl/1.0/"
  },
  "license_number": "MCKINCL942DW",
  "license_type": "CONSTRUCTION CONTRACTOR",
  "observed_at_ms": 1798441790059,
  "person_name": "ALLEN, DEAN CHARLES",
  "phone": "2067623311",
  "principals": [
    {
      "end_date": null,
      "name": "Hagar, Joseph Donald",
      "start_date": "2018-03-09",
      "title": null
    }
  ],
  "raw": {
    "authorized_signers": [],
    "general": {
      "address1": "PO BOX 24567",
      "businessname": "MCKINSTRY CO LLC",
      "businesstypecode": "L",
      "businesstypecodedesc": "Limited Liability Company",
      "city": "Seattle",
      "contractorlicensenumber": "MCKINCL942DW",
      "contractorlicensestatus": "ACTIVE",
      "contractorlicensetypecode": "CC",
      "contractorlicensetypecodedesc": "CONSTRUCTION CONTRACTOR",
      "licenseeffectivedate": "2006-03-16T00:00:00.000",
      "licenseexpirationdate": "2028-03-16T00:00:00.000",
      "phonenumber": "2067623311",
      "primaryprincipalname": "ALLEN, DEAN CHARLES",
      "specialtycode1": "01",
      "specialtycode1desc": "GENERAL",
      "state": "WA",
      "statuscode": "A",
      "ubi": "602569922",
      "zip": "98124"
    },
    "insurance": [
      {
        "businessname": "MCKINSTRY CO LLC",
        "contractorlicensenumber": "MCKINCL942DW",
        "contractorlicensetypecode": "CC",
        "contractorlicensetypecodedesc": "CONSTRUCTION CONTRACTOR",
        "createdate": "2024-11-14T00:00:00.000",
        "createdby_waoic_id": "165571",
        "effectivedate": "2025-01-31T00:00:00.000",
        "expirationdate": "2027-03-01T00:00:00.000",
        "insuranceagencyname": "HUB INTERNATIONAL Bothell",
        "insuranceamt": "2000000.0000",
        "insurancecompany": "Travelers Indemnity Company Th",
        "insurancepolicyno": "VTC2K-CO-5643B901-IN",
        "lastupdatedate": "2026-01-05T00:00:00.000",
        "licensestatus": "A",
        "licensestatusdesc": "ACTIVE",
        "ubi": "602569922",
        "updatedby_waoic_id": "165571"
      }
    ],
    "principals": [
      {
        "businessname": "MCKINSTRY CO LLC",
        "businesstypecode": "L",
        "businesstypecodedesc": "Limited Liability Company",
        "contractorlicensenumber": "MCKINCL942DW",
        "contractorlicensetypecode": "CC",
        "contractorlicensetypecodedesc": "CONSTRUCTION CONTRACTOR",
        "principalname": "Hagar, Joseph Donald",
        "startdate": "2018-03-09T00:00:00.000",
        "ubi": "602569922"
      }
    ]
  },
  "registry_id": "602569922",
  "source_url": "https://secure.lni.wa.gov/verify/Detail.aspx?LIC=MCKINCL942DW",
  "specialties": [
    "GENERAL"
  ],
  "state": "WA",
  "status": "ACTIVE",
  "suspend_date": null,
  "zip": "98124"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `license_number` | The official Washington L&I contractor registration number. |
| `status` | Current registration standing, such as 'ACTIVE'. |
| `expiration_date` | The registration expiration date in YYYY-MM-DD format. |
| `registry_id` | The Washington State Unified Business Identifier (UBI) assigned to the business. |
| `insurance[].amount_usd` | The liability insurance policy coverage limit in US dollars. |
| `insurance[].policy_number` | The policy identifier assigned by the insurance carrier. |
| `principals[].name` | The legal name of a current or historical business principal. |
| `principals[].end_date` | The date a principal ceased involvement with the business in YYYY-MM-DD format, or null if still active. |
| `authorized_signers` | An array of individuals officially registered to sign and pull permits under the license. |

### Notes

- The `license_number` parameter is case-insensitive and accepts strings between 6 and 20 alphanumeric characters or asterisks.
- If you do not have the registration number, locate it using [data-wa/search-contractors](search-contractors.md).
- Contractor surety bond data is not provided by this endpoint and always returns as null.
- Data comes from Washington L&I contractor registrations and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-wa/get-license.json`](../../../catalog/models/data-wa/get-license.json) · Store page: https://www.sandbase.ai/model/data-wa/get-license
