# Arizona Registrar of Contractors License Details API: pricing, parameters and code examples

`azroc-my-site/get-license` · data API · Arizona Registrar of Contractors · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/arizona-registrar-of-contractors.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=azroc-my-site%2Fget-license#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_contractors, with a license's license_id, to verify status, bonding and complaint history.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=azroc-my-site%2Fget-license#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=azroc-my-site%2Fget-license#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "azroc-my-site/get-license", "license_id": "a0ot0000000NcO3AAK"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('azroc-my-site/get-license', {'license_id': 'a0ot0000000NcO3AAK'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("azroc-my-site/get-license", {
  "license_id": "a0ot0000000NcO3AAK"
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
	result, err := c.Run(ctx, "azroc-my-site/get-license", sandbase.Params{
		"license_id": "a0ot0000000NcO3AAK",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/azroc-my-site/get-license` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `license_id` | string | yes | Salesforce License__c id (15 or 18 characters, e.g. a0ot0000000NcO3AAK) from search_contractors, or the detail page URL carrying ?licenseId=.  |

## Details

This API retrieves complete license details for a specific Arizona Registrar of Contractors (ROC) record. It requires a Salesforce license ID or a full contractor search detail URL containing the ID parameter. The response provides contractor licensing status, registered personnel, active surety bonds, and public complaint records.

### Use cases

- Verify that a contractor's Arizona ROC license is active and check its expiration date.
- Inspect surety bond coverage, active bond amounts, and underwriting surety companies.
- Review public disciplinary records and complaint outcomes associated with a contractor.
- Confirm designated personnel, officers, and qualifying party exemption status.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/azroc-my-site/get-license" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"license_id": "a0ot0000000NcO3AAK"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `license_id` | string | Yes | Salesforce License__c id (15 or 18 characters, e.g. a0ot0000000NcO3AAK) from search_contractors, or the detail page URL carrying ?licenseId=. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "Peoria, AZ, 85345",
  "bonds": [
    {
      "allotted_amount": 25000,
      "available_amount": 25000,
      "bond_amount": 0,
      "bond_number": "BD408130",
      "cancellation_date": null,
      "effective_date": "2014-11-05",
      "record": "CBND.BD408130",
      "status": "Active",
      "surety": "Nationwide",
      "total_payout": 0,
      "total_repayment": 0,
      "type": "Surety"
    }
  ],
  "business_name": "Sunstate Plumbing Inc",
  "classification_description": "Specialty Commercial C-37 Plumbing",
  "complaints": {
    "disciplined_count": 0,
    "items": [],
    "open_count": 0,
    "resolved_count": 0
  },
  "dba_name": null,
  "entity_type": "Corporation",
  "issued_date": "1989-11-24",
  "license_id": "a0ot0000000NcO3AAK",
  "license_number": "ROC 084810",
  "observed_at_ms": 1798437752686,
  "personnel": [
    {
      "name": "Bonnie Wilson",
      "other_positions": "OFFICER",
      "record": "ACX-00776620",
      "title": "Officer"
    }
  ],
  "phone": "(623) 937-4258",
  "qp_exempt": true,
  "renewal_through": "2028-10-31",
  "source_url": "https://azroc.my.site.com/AZRoc/s/contractor-search?licenseId=a0ot0000000NcO3AAK",
  "status": "Active",
  "status_changed_date": "2018-10-17"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `license_number` | The official Arizona ROC license number assigned to the contractor. |
| `status` | The current licensing status, such as Active or Suspended. |
| `renewal_through` | The expiration date through which the license remains valid, formatted as YYYY-MM-DD. |
| `classification_description` | The trade classification category and scope allowed under the license. |
| `bonds[].allotted_amount` | The total monetary amount allocated for the surety bond in USD. |
| `bonds[].surety` | The name of the insurance or surety company underwriting the bond. |
| `personnel[].name` | The full legal name of an officer or qualifying party tied to the license. |
| `complaints.open_count` | The total number of ongoing, unresolved public complaints against the contractor. |
| `qp_exempt` | Boolean flag indicating whether the entity is exempt from standard Qualifying Party requirements. |

### Notes

- Obtain the required `license_id` from the [azroc-my-site/search-contractors](search-contractors.md) endpoint or supply a full contractor search detail URL containing the `licenseId` parameter.
- If the provided `license_id` is invalid or cannot be found in the registry, the endpoint returns a `not_found` error.
- Public complaint summaries exclude complainant identities to protect reporting party privacy.
- Data comes from Arizona Registrar of Contractors and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/azroc-my-site/get-license.json`](../../../catalog/models/azroc-my-site/get-license.json) · Store page: https://www.sandbase.ai/model/azroc-my-site/get-license
