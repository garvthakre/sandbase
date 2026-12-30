# Texas Comptroller Get Sales Tax Permit Holder API: pricing, parameters and code examples

`comptroller-texas/get-sales-tax-permit-holder` · data API · Texas Comptroller · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/texas-comptroller.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=comptroller-texas%2Fget-sales-tax-permit-holder#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Confirm the sales tax permit record behind a taxpayer_id from any search; use list_sales_tax_locations for the permitted outlets.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=comptroller-texas%2Fget-sales-tax-permit-holder#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=comptroller-texas%2Fget-sales-tax-permit-holder#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "comptroller-texas/get-sales-tax-permit-holder", "taxpayer_id": "19121977292"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('comptroller-texas/get-sales-tax-permit-holder', {'taxpayer_id': '19121977292'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("comptroller-texas/get-sales-tax-permit-holder", {
  "taxpayer_id": "19121977292"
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
	result, err := c.Run(ctx, "comptroller-texas/get-sales-tax-permit-holder", sandbase.Params{
		"taxpayer_id": "19121977292",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/comptroller-texas/get-sales-tax-permit-holder` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `taxpayer_id` | string | yes | Texas 11-digit taxpayer number, with or without the 1-8-2 dashes. Pattern: ^[0-9]{11}$\|^[0-9]-[0-9]{8}-[0-9]{2}$.  |

## Details

This API retrieves details for a single Texas sales and use tax permit holder using an 11-digit Texas taxpayer number. It returns the entity's legal or individual name, federal employer identification number (FEIN), mailing address, and current permit status. Use it to verify sales tax account standings for a known taxpayer ID.

### Use cases

- Verify the active sales tax permit status of a Texas vendor before processing payments.
- Retrieve the registered mailing address and business legal name tied to a specific Texas taxpayer ID.
- Extract a business entity's FEIN using their state tax registration number for tax reporting.
- Confirm permit holder identity before querying associated physical retail locations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/comptroller-texas/get-sales-tax-permit-holder" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"taxpayer_id": "19121977292"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `taxpayer_id` | string | Yes | Texas 11-digit taxpayer number, with or without the 1-8-2 dashes. Pattern: ^[0-9]{11}$/^[0-9]-[0-9]{8}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798442605279,
  "permit_holder": {
    "business_name": "TESLA, INC.",
    "city": "DRAPER",
    "fei_number": "912197729",
    "first_name": null,
    "foreign_country": null,
    "foreign_postal_code": null,
    "foreign_province": null,
    "individual_name": null,
    "last_name": null,
    "middle_name": null,
    "name_prefix": null,
    "name_suffix": null,
    "state": "UT",
    "status": "ACTIVE",
    "street": "12832 S FRONTRUNNER BLVD STE 100",
    "taxpayer_id": "19121977292",
    "zip": "84020",
    "zip4": "5499"
  },
  "source_url": "https://comptroller.texas.gov/taxes/sales/taxpayer-search.php"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the record was retrieved. |
| `permit_holder.taxpayer_id` | The 11-digit Texas taxpayer identification number corresponding to the permit holder. |
| `permit_holder.business_name` | The registered corporate or business legal name on file, or null if registered under an individual. |
| `permit_holder.fei_number` | The nine-digit Federal Employer Identification Number (FEIN) associated with the taxpayer. |
| `permit_holder.status` | The current operational status of the sales tax permit, such as ACTIVE. |
| `permit_holder.street` | The street address line of the permit holder's official mailing address. |
| `permit_holder.city` | The city for the permit holder's official mailing address. |
| `permit_holder.state` | The two-letter US state postal code for the mailing address. |
| `permit_holder.zip` | The five-digit standard postal ZIP code for the mailing address. |
| `source_url` | The Texas Comptroller web page URL corresponding to the public taxpayer record. |

### Notes

- The taxpayer_id parameter accepts an 11-digit string provided either as contiguous digits or formatted with 1-8-2 dashes (e.g., '1-91219772-92').
- Individual name fields (first_name, last_name, middle_name) return null when the permit holder is registered as a corporation or legal business entity.
- To view physical outlet addresses associated with this permit holder, use [comptroller-texas/list-sales-tax-locations](list-sales-tax-locations.md).
- Data comes from Texas Comptroller and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/comptroller-texas/get-sales-tax-permit-holder.json`](../../../catalog/models/comptroller-texas/get-sales-tax-permit-holder.json) · Store page: https://www.sandbase.ai/model/comptroller-texas/get-sales-tax-permit-holder
