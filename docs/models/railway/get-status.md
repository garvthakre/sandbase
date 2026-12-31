# Railway Platform Status API: pricing, parameters and code examples

`railway/get-status` · data API · Railway · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/railway.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=railway%2Fget-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To check whether Railway (API, dashboard, builds, deployments, networking, databases, a specific region) is operational or has an active incident right now.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=railway%2Fget-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=railway%2Fget-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "railway/get-status"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('railway/get-status', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("railway/get-status", {});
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
	result, err := c.Run(ctx, "railway/get-status", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/railway/get-status` with the body above minus `model`.

## Details

Returns the current operational status of the Railway platform, including overall health, individual component statuses across regions and subsystems, active incidents, and scheduled maintenances. It requires no request parameters.

### Use cases

- Monitor whether Railway platform infrastructure or deployment pipelines are experiencing outages.
- Check the operational status of specific workload regions prior to deploying applications.
- Display real-time platform health indicators inside internal developer dashboards.
- Trigger automated alerts when active incidents affect Railway services.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/railway/get-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "affected_count": 0,
  "component_count": 52,
  "components": [
    {
      "description": "Status of this component in US East. Incidents listed here apply to the component’s infrastructure in this region.",
      "group": "Running Workloads",
      "id": "855ae123-f205-4228-89b9-7f38d1912f4b",
      "name": "US East (Virginia, USA)",
      "status": "OPERATIONAL"
    }
  ],
  "incidents": [],
  "maintenances": [],
  "observed_at_ms": 1798475316175,
  "overall_status": "OPERATIONAL",
  "page_url": "https://status.railway.com",
  "source_url": "https://api.railwaystatus.com/status"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `overall_status` | The aggregate health status of the Railway platform, such as OPERATIONAL. |
| `affected_count` | The total number of components currently experiencing degraded performance or an outage. |
| `component_count` | The total number of monitored platform components tracked by the status page. |
| `components[].id` | Unique UUID assigned to the monitored component. |
| `components[].name` | Human-readable name of the component or region. |
| `components[].group` | Category or functional area the component belongs to, such as Running Workloads. |
| `components[].status` | Current operational state of the individual component, such as OPERATIONAL. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the status snapshot was recorded. |
| `incidents` | A list of currently active incidents affecting platform components. |
| `maintenances` | A list of active or scheduled maintenance windows. |

### Notes

- Requires an empty JSON object as the request payload.
- The `incidents` and `maintenances` arrays will be empty when all systems operate normally without planned downtime.
- For historical or detailed outage data, see [railway/list-incidents](list-incidents.md) and [railway/get-incident](get-incident.md).
- Data comes from Railway and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/railway/get-status.json`](../../../catalog/models/railway/get-status.json) · Store page: https://www.sandbase.ai/model/railway/get-status
