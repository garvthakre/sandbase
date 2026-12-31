# Fly.io System Status API: pricing, parameters and code examples

`fly/get-status` · data API · Fly.io · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fly-io.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fly%2Fget-status#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Checking whether Fly.io services, machines, or dashboard are operational.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fly%2Fget-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fly%2Fget-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fly/get-status"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fly/get-status', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fly/get-status", {});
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
	result, err := c.Run(ctx, "fly/get-status", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fly/get-status` with the body above minus `model`.

## Details

This endpoint returns the current operational status of the Fly.io platform, including high-level health indicators, component-level states, and active incident details. It requires no query parameters or request body.

### Use cases

- Checking whether core Fly.io services like the Machines API or Dashboard are operational prior to running deployment scripts.
- Displaying live infrastructure health indicators inside internal developer dashboards.
- Triggering automated alerts when platform component statuses change from operational.
- Distinguishing application-level failures from underlying Fly.io platform outages during incidents.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fly/get-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "active_incident_count": 0,
  "active_incidents": [],
  "component_count": 53,
  "components": [
    {
      "id": "01KZSP42XPZ10ERVAF4MWDQ0ND",
      "name": "Customer Applications",
      "status": "operational",
      "updated_at": "2026-08-12T00:31:57Z"
    }
  ],
  "description": "All Systems Operational",
  "indicator": "none",
  "updated_at": "2026-11-12T23:33:48Z",
  "url": "https://status.flyio.net/api/v2/summary.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `active_incident_count` | The total number of ongoing platform incidents. |
| `component_count` | The total number of monitored platform components. |
| `components[].name` | The display name of the monitored service or subsystem, such as 'Machines API'. |
| `components[].status` | The operational state of the component, such as 'operational'. |
| `components[].updated_at` | The ISO 8601 UTC timestamp showing when the component state was last modified. |
| `description` | A human-readable summary of the overall platform state, such as 'All Systems Operational'. |
| `indicator` | A severity indicator for overall platform health, such as 'none'. |
| `updated_at` | The ISO 8601 UTC timestamp indicating when the status summary was generated. |

### Notes

- No input parameters or authentication bodies are required to query this endpoint.
- When there are no ongoing outages, `active_incident_count` is 0 and `active_incidents` is an empty array.
- To review past platform issues and postmortems, consult [fly/list-incidents](list-incidents.md).
- Data comes from Fly.io and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fly/get-status.json`](../../../catalog/models/fly/get-status.json) · Store page: https://www.sandbase.ai/model/fly/get-status
