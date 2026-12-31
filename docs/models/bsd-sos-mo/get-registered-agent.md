# Missouri Secretary of State Registered Agent Details API: pricing, parameters and code examples

`bsd-sos-mo/get-registered-agent` · data API · Missouri Secretary of State · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/missouri-secretary-of-state.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bsd-sos-mo%2Fget-registered-agent#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a reg_agent_id from search_entities or get_entity and need the agent's address or the list of entities it represents.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bsd-sos-mo%2Fget-registered-agent#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bsd-sos-mo%2Fget-registered-agent#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bsd-sos-mo/get-registered-agent", "reg_agent_id": "8740334"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bsd-sos-mo/get-registered-agent', {'reg_agent_id': '8740334'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bsd-sos-mo/get-registered-agent", {
  "reg_agent_id": "8740334"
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
	result, err := c.Run(ctx, "bsd-sos-mo/get-registered-agent", sandbase.Params{
		"reg_agent_id": "8740334",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bsd-sos-mo/get-registered-agent` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of the represented-entities grid (20 rows per page).  |
| `reg_agent_id` | string | yes | The registry's RegAgentID (digits), or a pasted RegisteredAgentDetail.aspx URL carrying RegAgentID=.  |

## Details

This API retrieves registered agent profile details and represented entities from the Missouri Secretary of State registry. It requires a registry agent ID or source URL, with optional pagination for navigating the list of associated businesses. The response includes the agent's full name, address, standing status, and a 20-record slice of the entities they represent.

### Use cases

- Look up the official mailing address and standing of a registered agent operating in Missouri.
- Identify all business entities represented by a specific registered agent.
- Monitor corporate filing networks by tracing businesses sharing the same registered agent.
- Retrieve charter numbers and internal entity IDs for secondary lookups from an agent record.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bsd-sos-mo/get-registered-agent" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"reg_agent_id": "8740334"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page of the represented-entities grid (20 rows per page). |
| `reg_agent_id` | string | Yes | The registry's RegAgentID (digits), or a pasted RegisteredAgentDetail.aspx URL carrying RegAgentID=. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address_lines": [
    "221 Bolivar St"
  ],
  "count": 20,
  "entities": [
    {
      "business_entity_id": "733518",
      "charter_number": "LP0013885",
      "created": "10/29/2002",
      "created_iso": "2002-10-29",
      "detail_url": "https://bsd.sos.mo.gov/BusinessEntity/BusinessEntityDetail.aspx?page=beSearch&ID=733518",
      "entity_type": "Limited Partnership (Domestic)",
      "name": "1204 WASHINGTON, L.P.",
      "status": "Canceled"
    }
  ],
  "items_from": 1,
  "items_to": 20,
  "name": "BCRA CO.",
  "observed_at_ms": 1798473405327,
  "page": 1,
  "page_count": 58,
  "reg_agent_id": "8740334",
  "represented_as_of": "12/28/2026 9:56 AM",
  "source_url": "https://bsd.sos.mo.gov/BusinessEntity/RegisteredAgentDetail.aspx?RegAgentID=8740334&page=beSearch",
  "status": "Good Standing",
  "total": 1143
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The legal name of the registered agent as recorded by the registry. |
| `address_lines[]` | Street and location lines comprising the registered agent's physical or service address. |
| `status` | Current administrative status of the registered agent, such as Good Standing. |
| `total` | The total number of business entities represented by this registered agent. |
| `page` | The current 1-based page index of the represented entities list. |
| `entities[].business_entity_id` | The state registry's internal numerical identifier for the represented entity. |
| `entities[].charter_number` | The state-issued charter or registration number assigned to the business entity. |
| `entities[].created_iso` | The creation or filing date of the represented entity in ISO 8601 YYYY-MM-DD format. |
| `entities[].status` | The current filing status of the represented entity, such as Active or Canceled. |

### Notes

- The `reg_agent_id` parameter accepts either numeric ID digits or a complete `RegisteredAgentDetail.aspx` URL containing the `RegAgentID=` parameter.
- The entities grid is paginated with fixed page sizes of 20 records per page, configured via the 1-based `page` parameter.
- Requests for invalid or unassigned agent IDs return a `not_found` error when the registry redirects back to its search form.
- Agent IDs can be discovered by looking up businesses using [bsd-sos-mo/search-entities](search-entities.md) or [bsd-sos-mo/get-entity](get-entity.md).
- Data comes from Missouri Secretary of State and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bsd-sos-mo/get-registered-agent.json`](../../../catalog/models/bsd-sos-mo/get-registered-agent.json) · Store page: https://www.sandbase.ai/model/bsd-sos-mo/get-registered-agent
