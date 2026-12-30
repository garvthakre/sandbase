# Virginia SCC Clerk's Information System Get Entity Agent History API: pricing, parameters and code examples

`cis-scc-virginia/get-entity-agent-history` · data API · Virginia SCC Clerk's Information System · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/virginia-scc-clerk-s-information-system.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cis-scc-virginia%2Fget-entity-agent-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see past and current registered agents of an entity.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cis-scc-virginia%2Fget-entity-agent-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cis-scc-virginia%2Fget-entity-agent-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cis-scc-virginia/get-entity-agent-history", "business_id": "205321"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cis-scc-virginia/get-entity-agent-history', {'business_id': '205321'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cis-scc-virginia/get-entity-agent-history", {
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
	result, err := c.Run(ctx, "cis-scc-virginia/get-entity-agent-history", sandbase.Params{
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

Same call via the path form: `POST /v1/api/cis-scc-virginia/get-entity-agent-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `business_id` | string | yes | The site's internal numeric business id from search_entities. Pattern: ^[0-9]+$.  |

## Details

This API retrieves the historical record of registered agents for a business entity filed with the Virginia State Corporation Commission. It requires the site's internal numeric business identifier as an input. The response provides the entity's SCC identifier, corporate name, and a list of past agent appointments.

### Use cases

- Auditing past registered agent changes and appointments for compliance due diligence.
- Checking whether a specific agent or service company previously represented an entity.
- Verifying historical registered office locations and jurisdictions within Virginia.
- Investigating corporate governance records during litigation or chain-of-custody reviews.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cis-scc-virginia/get-entity-agent-history" \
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
  "agents": [],
  "business_id": "205321",
  "entity_id": "F1725607",
  "entity_name": "Capital One Agency Corporation",
  "observed_at_ms": 1798473579111,
  "source_url": "https://cis.scc.virginia.gov/EntitySearch/BusinessAgentHistory"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `agents` | List of historical registered agent records associated with the business entity. |
| `business_id` | The internal numeric identifier assigned to the entity by the Virginia SCC system. |
| `entity_id` | The official alphanumeric Virginia State Corporation Commission entity identification number. |
| `entity_name` | The registered legal name of the entity. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the record was retrieved from the source. |
| `source_url` | The source webpage URL on the Virginia SCC portal for the entity's agent history. |

### Notes

- The input `business_id` must be a numeric string matching `^[0-9]+$`, which can be retrieved using [cis-scc-virginia/search-entities](search-entities.md).
- An empty `agents` array is common and indicates that the state portal holds no historical agent log for the entity; current agent information is available via [cis-scc-virginia/get-entity](get-entity.md).
- Supplying an unknown or invalid `business_id` returns a not found response.
- Data comes from Virginia SCC Clerk's Information System and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cis-scc-virginia/get-entity-agent-history.json`](../../../catalog/models/cis-scc-virginia/get-entity-agent-history.json) · Store page: https://www.sandbase.ai/model/cis-scc-virginia/get-entity-agent-history
