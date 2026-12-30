# Virginia SCC Clerk's Information System Get Entity API: pricing, parameters and code examples

`cis-scc-virginia/get-entity` · data API · Virginia SCC Clerk's Information System · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/virginia-scc-clerk-s-information-system.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cis-scc-virginia%2Fget-entity#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_entities, to read the full record and current status of one entity.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cis-scc-virginia%2Fget-entity#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cis-scc-virginia%2Fget-entity#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cis-scc-virginia/get-entity", "business_id": "205321"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cis-scc-virginia/get-entity', {'business_id': '205321'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cis-scc-virginia/get-entity", {
  "business_id": "205321"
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
	result, err := c.Run(ctx, "cis-scc-virginia/get-entity", sandbase.Params{
		"business_id": "205321",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cis-scc-virginia/get-entity` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `business_id` | string | yes | The site's internal numeric business id from search_entities (e.g. 820120, 205321, 228610), not the SCC entity id. Pattern: ^[0-9]+$.  |

## Details

This API retrieves full corporate registry details for a business registered with the Virginia State Corporation Commission (SCC). It requires an internal numeric business ID, typically obtained from search results, to return official filing data, status reasons, addresses, and officer rosters. Fields that do not apply to a given entity type are returned as null.

### Use cases

- Verify the active standing and historical status reason of a Virginia corporation or LLC.
- Extract service-of-process contact details from the registered agent block.
- Identify current corporate officers and directors along with their reported addresses.
- Check registration fees, annual report deadlines, and authorized total shares for stock corporations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cis-scc-virginia/get-entity" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"business_id": "205321"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `business_id` | string | Yes | The site's internal numeric business id from search_entities (e.g. 820120, 205321, 228610), not the SCC entity id. Pattern: ^[0-9]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "additional_details": {},
  "annual_report_due_date": "2008-10-31",
  "business_id": "205321",
  "charter_fee": "$50.00",
  "entity_id": "F1725607",
  "entity_name": "Capital One Agency Corporation",
  "entity_type": "Stock Corporation",
  "formation_date": null,
  "industry_code": "35 - Insurance Agencies",
  "jurisdiction": "NY",
  "observed_at_ms": 1798473578865,
  "period_of_duration": "Perpetual",
  "principal_office_address": "265 BROADHOLLOW RD, MELVILLE, NY, 11747 - 0000, USA",
  "principals": [
    {
      "address": "265 BROADHOLLOW RD, MELVILLE, NY, 11747 - 0000, USA",
      "director": false,
      "last_updated": "2007-12-21",
      "name": "MATTHEW MURPHY",
      "title": "President"
    }
  ],
  "registered_agent": {
    "locality": "RICHMOND CITY",
    "name": "CORPORATION SERVICE COMPANY",
    "qualification": "BUSINESS ENTITY THAT IS AUTHORIZED TO TRANSACT BUSINESS IN VIRGINIA",
    "ra_type": "Entity",
    "registered_office_address": "100 SHOCKOE SLIP, 2ND FLOOR, RICHMOND, VA, 23219 - 0000, USA"
  },
  "registration_fee_due_date": "2008-10-31",
  "series_llc": null,
  "source_url": "https://cis.scc.virginia.gov/EntitySearch/BusinessInformation?businessId=205321&source=FromEntityResult&isSeries=false",
  "status": "Inactive",
  "status_date": "2008-08-07",
  "status_reason": "Merged",
  "total_shares": "200",
  "va_qualification_date": "2007-10-19"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `entity_id` | The official Virginia SCC alphanumeric identification number assigned to the entity. |
| `status` | The current registration status of the business, such as Active or Inactive. |
| `status_reason` | The specific administrative or legal reason associated with the current status, such as Merged. |
| `principal_office_address` | The primary business street address on file with the state registry. |
| `registered_agent.name` | The full legal name of the registered agent authorized to receive legal notices. |
| `registered_agent.registered_office_address` | The physical Virginia street address where the registered agent can be served. |
| `principals[].title` | The corporate title or role held by the principal officer, such as President or VP/DTR. |
| `principals[].director` | Boolean indicating whether the principal sits on the board of directors. |
| `total_shares` | The total number of authorized stock shares for stock corporations, as a string. |
| `va_qualification_date` | The date the foreign or domestic business was authorized to transact in Virginia, in YYYY-MM-DD format. |

### Notes

- The business_id parameter requires the site's internal numeric identifier found via [cis-scc-virginia/search-entities](search-entities.md), not the SCC entity_id.
- An invalid or unknown business_id returns a not_found error status.
- For additional historical entity filings, query [cis-scc-virginia/get-entity-filings](get-entity-filings.md).
- Data comes from Virginia SCC Clerk's Information System and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cis-scc-virginia/get-entity.json`](../../../catalog/models/cis-scc-virginia/get-entity.json) · Store page: https://www.sandbase.ai/model/cis-scc-virginia/get-entity
