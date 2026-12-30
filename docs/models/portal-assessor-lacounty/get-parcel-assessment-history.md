# Los Angeles County Assessor Portal Get Parcel Assessment History API: pricing, parameters and code examples

`portal-assessor-lacounty/get-parcel-assessment-history` · data API · Los Angeles County Assessor Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/los-angeles-county-assessor-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=portal-assessor-lacounty%2Fget-parcel-assessment-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Year-by-year assessed values and the reasons they changed (transfer, new construction, CPI, decline in value).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=portal-assessor-lacounty%2Fget-parcel-assessment-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=portal-assessor-lacounty%2Fget-parcel-assessment-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "portal-assessor-lacounty/get-parcel-assessment-history", "ain": "3061012028"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('portal-assessor-lacounty/get-parcel-assessment-history', {'ain': '3061012028'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("portal-assessor-lacounty/get-parcel-assessment-history", {
  "ain": "3061012028"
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
	result, err := c.Run(ctx, "portal-assessor-lacounty/get-parcel-assessment-history", sandbase.Params{
		"ain": "3061012028",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/portal-assessor-lacounty/get-parcel-assessment-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ain` | string | yes | 10-digit Assessor Identification Number (AIN), e.g. `3061012028`, or the same number as a 4-3-3 APN with hyphens or spaces (`3061-012-028`). Hyphens and spaces are stripped before the call; the portal API only accepts…  |
| `limit` | number |  | Maximum rows to return, most recent first (1-500). Default: all rows.  |

## Details

This API retrieves historical assessment roll records for a single parcel in Los Angeles County using its 10-digit Assessor Identification Number (AIN). It returns annual records sorted newest to oldest, detailing land and improvement values, base years, exemption amounts, tax bill status, and associated transfer documents. It also includes pending roll-preparation years that may not yet have issued bills.

### Use cases

- Track historical property valuation growth and annual tax roll adjustments across multiple years.
- Determine base-year values established by property transfers or reassessments under California Proposition 13.
- Audit historical tax bill metadata, bill types, and active billing statuses for a parcel.
- Examine applied exemptions such as homeowner or personal property exemptions for past tax years.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/portal-assessor-lacounty/get-parcel-assessment-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ain": "3061012028"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ain` | string | Yes | 10-digit Assessor Identification Number (AIN), e.g. `3061012028`, or the same number as a 4-3-3 APN with hyphens or spaces (`3061-012-028`). Hyphens and spaces are stripped before the call; the portal API only accepts the 10-digit form. Pattern: ^[0-9]{4}[- ]?[0-9]{3}[- ]?[0-9]{3}$. |
| `limit` | number | No | Maximum rows to return, most recent first (1-500). Default: all rows. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "ain": "3061012028",
  "apn": "3061-012-028",
  "assessments": [
    {
      "bill_number": null,
      "bill_status_code": null,
      "bill_status_description": null,
      "bill_type": null,
      "bill_type_description": null,
      "cpi": null,
      "date_created": null,
      "date_to_auditor": null,
      "document_number": "1673762",
      "document_reason_code": "A",
      "document_reason_description": "Good Transfer - Typical Change in Ownership",
      "document_type": "Y",
      "document_type_description": "Sale for Consideration - Full DTT",
      "exemption_key": null,
      "exemption_status": "None",
      "fixture_exemption": null,
      "fixture_value": null,
      "homeowner_exemption": 0,
      "improvement_added_value": null,
      "improvement_appraisal_date": "11/20/2005",
      "improvement_base_year": "2006",
      "improvement_reason_code": "T",
      "improvement_reason_description": "Change in Ownership (Transfer)",
      "improvement_valuation_date": "07/15/2005",
      "improvement_value": 1411,
      "land_added_value": null,
      "land_appraisal_date": "11/20/2005",
      "land_base_year": "2006",
      "land_reason_code": "T",
      "land_reason_description": "Change in Ownership (Transfer)",
      "land_valuation_date": "07/15/2005",
      "land_value": 224634,
      "new_construction_date": null,
      "new_construction_type": null,
      "new_construction_type_description": null,
      "ownership_code_1": "3",
      "ownership_code_1_description": "Review Not Required",
      "ownership_code_2": "5",
      "ownership_code_2_description": "Reappraisable",
      "percent_interest": "00%-0"
    }
  ],
  "count": 50,
  "observed_at_ms": 1798473528557,
  "portal_url": "https://portal.assessor.lacounty.gov/parceldetail/3061012028",
  "source_url": "https://portal.assessor.lacounty.gov/api/parcel_assessmenthistory?ain=3061012028",
  "total_count": 50,
  "truncated": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `ain` | The 10-digit Los Angeles County Assessor Identification Number for the parcel. |
| `assessments[].tax_year` | The 4-digit tax year corresponding to the assessment record. |
| `assessments[].land_value` | The assessed value of the land in whole US dollars. |
| `assessments[].improvement_value` | The assessed value of structural improvements on the parcel in whole US dollars. |
| `assessments[].land_base_year` | The 4-digit base year establishing the Proposition 13 assessment baseline for the land. |
| `assessments[].document_number` | The recording document number of the deed or transfer instrument underlying the assessment. |
| `assessments[].document_reason_description` | A text description of the transfer or filing reason, such as a change in ownership. |
| `assessments[].bill_status_description` | The processing status of the property tax bill, such as 'Active or Auditor', or null for future roll-preparation years. |
| `assessments[].tax_rate_area` | The numeric tax rate area (TRA) code assigning applicable municipal and district tax rates. |
| `total_count` | The total number of annual assessment roll records available for this parcel. |

### Notes

- The `ain` parameter accepts either a 10-digit numeric string or a 4-3-3 hyphenated/spaced format (`3061-012-028`), which is normalized automatically before querying.
- Use the `limit` parameter (1 to 500) to restrict the number of assessment records returned, with records ordered from most recent to oldest.
- If the requested AIN does not exist, the API returns a `not_found` error, which can be verified against [portal-assessor-lacounty/get-parcel](get-parcel.md).
- To review deed conveyances and recorded ownership changes corresponding to assessment base years, use [portal-assessor-lacounty/get-parcel-ownership-history](get-parcel-ownership-history.md).
- Data comes from Los Angeles County Assessor Portal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/portal-assessor-lacounty/get-parcel-assessment-history.json`](../../../catalog/models/portal-assessor-lacounty/get-parcel-assessment-history.json) · Store page: https://www.sandbase.ai/model/portal-assessor-lacounty/get-parcel-assessment-history
