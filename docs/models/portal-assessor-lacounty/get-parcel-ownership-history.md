# Los Angeles County Assessor Portal Get Parcel Ownership History API: pricing, parameters and code examples

`portal-assessor-lacounty/get-parcel-ownership-history` · data API · Los Angeles County Assessor Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/los-angeles-county-assessor-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=portal-assessor-lacounty%2Fget-parcel-ownership-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Sales and transfer dates and prices for a parcel; find when the current base year was set.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=portal-assessor-lacounty%2Fget-parcel-ownership-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=portal-assessor-lacounty%2Fget-parcel-ownership-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "portal-assessor-lacounty/get-parcel-ownership-history", "ain": "3061012028"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('portal-assessor-lacounty/get-parcel-ownership-history', {'ain': '3061012028'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("portal-assessor-lacounty/get-parcel-ownership-history", {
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
	result, err := c.Run(ctx, "portal-assessor-lacounty/get-parcel-ownership-history", sandbase.Params{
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

Same call via the path form: `POST /v1/api/portal-assessor-lacounty/get-parcel-ownership-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ain` | string | yes | 10-digit Assessor Identification Number (AIN), e.g. `3061012028`, or the same number as a 4-3-3 APN with hyphens or spaces (`3061-012-028`). Hyphens and spaces are stripped before the call; the portal API only accepts…  |

## Details

This API returns the recorded ownership transfer history for a single Los Angeles County parcel identified by its Assessor Identification Number (AIN). Each entry includes recording dates, document numbers, transfer reason descriptions, documentary transfer tax (DTT) implied sale prices, and reassessment indicators. Grantor and grantee names are not provided.

### Use cases

- Verify the historical sale dates and DTT-implied transaction prices for a parcel.
- Identify when a property's Proposition 13 base year was established or reassessed.
- Determine whether historical deed recordings were excluded from reappraisal under rules like parent-to-child transfers.
- Retrieve document numbers and sequence codes to request official county recorder instruments.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/portal-assessor-lacounty/get-parcel-ownership-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ain": "3061012028"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ain` | string | Yes | 10-digit Assessor Identification Number (AIN), e.g. `3061012028`, or the same number as a 4-3-3 APN with hyphens or spaces (`3061-012-028`). Hyphens and spaces are stripped before the call; the portal API only accepts the 10-digit form. Pattern: ^[0-9]{4}[- ]?[0-9]{3}[- ]?[0-9]{3}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "ain": "3061012028",
  "apn": "3061-012-028",
  "count": 6,
  "observed_at_ms": 1798473529155,
  "portal_url": "https://portal.assessor.lacounty.gov/parceldetail/3061012028",
  "source_url": "https://portal.assessor.lacounty.gov/api/parcel_ownershiphistory?ain=3061012028",
  "transfers": [
    {
      "assessed_value": 159000,
      "document_number": "1673762",
      "document_reason_code": "A",
      "document_reason_description": "Good Transfer - Typical Change in Ownership",
      "document_type": "Y",
      "document_type_description": "Sale for Consideration - Full DTT",
      "dtt_sale_price": 420004,
      "is_reassessed": true,
      "number_of_parcels": 1,
      "ownership_code_1": "3",
      "ownership_code_1_description": "Review Not Required",
      "ownership_code_2": "5",
      "ownership_code_2_description": "Reappraisable",
      "percent_interest": "00%-0",
      "recording_date": "07/15/2005",
      "sale_number": 1,
      "sequence_number": "50",
      "verification_code": "K",
      "verification_code_description": "PCOR-Single Parcel"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `ain` | The 10-digit Assessor Identification Number of the queried parcel. |
| `count` | Total number of recorded transfer records returned in the transfers list. |
| `transfers[].recording_date` | Date the deed or transfer instrument was recorded, in MM/DD/YYYY format. |
| `transfers[].document_number` | The recorder's official document registration number. |
| `transfers[].document_type_description` | Description of the document type and whether full or no Documentary Transfer Tax was paid. |
| `transfers[].document_reason_description` | Explanation of the transfer classification, such as a typical change in ownership or an excluded transfer. |
| `transfers[].dtt_sale_price` | Sale price in whole USD calculated from the paid Documentary Transfer Tax, or null if exempt. |
| `transfers[].assessed_value` | Total assessed valuation of the parcel in whole USD at the time of the transfer. |
| `transfers[].is_reassessed` | Boolean indicating whether the transfer triggered a property tax reassessment. |

### Notes

- The `ain` parameter accepts either a 10-digit string or a formatted 4-3-3 APN with spaces or hyphens (such as `3061-012-028`).
- An unknown AIN returns a `not_found` error, whereas a verified parcel with no transfer records returns an empty `transfers` array.
- Grantor and grantee names are not published by the Assessor portal and are omitted from all records.
- To view current parcel attributes and assessment breakdowns, use [portal-assessor-lacounty/get-parcel](get-parcel.md).
- Data comes from Los Angeles County Assessor Portal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/portal-assessor-lacounty/get-parcel-ownership-history.json`](../../../catalog/models/portal-assessor-lacounty/get-parcel-ownership-history.json) · Store page: https://www.sandbase.ai/model/portal-assessor-lacounty/get-parcel-ownership-history
