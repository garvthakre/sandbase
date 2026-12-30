# Virginia SCC Clerk's Information System Get Entity Name History API: pricing, parameters and code examples

`cis-scc-virginia/get-entity-name-history` · data API · Virginia SCC Clerk's Information System · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/virginia-scc-clerk-s-information-system.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cis-scc-virginia%2Fget-entity-name-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see former and fictitious names of an entity.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cis-scc-virginia%2Fget-entity-name-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cis-scc-virginia%2Fget-entity-name-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cis-scc-virginia/get-entity-name-history", "business_id": "205321"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cis-scc-virginia/get-entity-name-history', {'business_id': '205321'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cis-scc-virginia/get-entity-name-history", {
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
	result, err := c.Run(ctx, "cis-scc-virginia/get-entity-name-history", sandbase.Params{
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

Same call via the path form: `POST /v1/api/cis-scc-virginia/get-entity-name-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `business_id` | string | yes | The site's internal numeric business id from search_entities. Pattern: ^[0-9]+$.  |

## Details

This API retrieves the business name history for an entity registered with the Virginia State Corporation Commission Clerk's Information System. It accepts a single internal numeric business ID and returns current legal names, prior names, and fictitious names along with their effective date ranges.

### Use cases

- Verify previous legal names of a Virginia business entity during corporate due diligence.
- Confirm the date range a company operated under a former name for contract and litigation reviews.
- Identify fictitious or trade names registered by a specific corporation.
- Trace entity continuity when reviewing historical regulatory filings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cis-scc-virginia/get-entity-name-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"business_id": "205321"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `business_id` | string | Yes | The site's internal numeric business id from search_entities. Pattern: ^[0-9]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "business_id": "205321",
  "entity_id": "F1725607",
  "entity_name": "Capital One Agency Corporation",
  "names": [
    {
      "effective_end_date": null,
      "effective_start_date": "2008-08-07",
      "name": "CAPITAL ONE AGENCY CORPORATION",
      "name_type": "Legal Name"
    }
  ],
  "observed_at_ms": 1798473580671,
  "source_url": "https://cis.scc.virginia.gov/EntitySearch/BusinessNameHistory"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `business_id` | The internal numeric identifier assigned to the entity by the Virginia SCC system. |
| `entity_id` | The official state entity registration number, typically starting with an alphanumeric prefix. |
| `entity_name` | The current primary legal name on file for the entity. |
| `names[]` | A list of name history entries associated with the entity. |
| `names[].name` | The recorded business or fictitious name. |
| `names[].name_type` | The category of the name record, such as 'Legal Name' or 'Former Name'. |
| `names[].effective_start_date` | The date when the name became active, formatted as YYYY-MM-DD. |
| `names[].effective_end_date` | The date when the name was retired in YYYY-MM-DD format, or null if the name is currently in effect. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the name history record was retrieved. |

### Notes

- The input `business_id` must be an integer string matching the pattern `^[0-9]+$`, obtainable via [cis-scc-virginia/search-entities](search-entities.md).
- Entities with no historical or alternate name changes return a valid response where `names` is an empty array.
- Querying a nonexistent or invalid `business_id` results in a not-found status.
- To view general entity registration details and current standing, use [cis-scc-virginia/get-entity](get-entity.md).
- Data comes from Virginia SCC Clerk's Information System and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cis-scc-virginia/get-entity-name-history.json`](../../../catalog/models/cis-scc-virginia/get-entity-name-history.json) · Store page: https://www.sandbase.ai/model/cis-scc-virginia/get-entity-name-history
