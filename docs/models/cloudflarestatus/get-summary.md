# Cloudflare System Status Get Summary API: pricing, parameters and code examples

`cloudflarestatus/get-summary` · data API · Cloudflare System Status · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cloudflare-system-status.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cloudflarestatus%2Fget-summary#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Quickly checking whether Cloudflare is experiencing an outage or degraded service and getting a summary of active incidents and maintenances.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cloudflarestatus%2Fget-summary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cloudflarestatus%2Fget-summary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cloudflarestatus/get-summary"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cloudflarestatus/get-summary', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cloudflarestatus/get-summary", {});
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
	result, err := c.Run(ctx, "cloudflarestatus/get-summary", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cloudflarestatus/get-summary` with the body above minus `model`.

## Details

This endpoint returns Cloudflare's overall platform status, component health counts, active incidents, and upcoming scheduled maintenance windows. It provides an immediate overview of infrastructure availability without requiring any query parameters or request body.

### Use cases

- Displaying real-time Cloudflare health status badges on internal engineering dashboards.
- Checking whether upstream network or edge failures correlate with an active Cloudflare incident.
- Automating alerts when platform status shifts away from fully operational.
- Tracking scheduled maintenance in specific regional data centers to anticipate routing changes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cloudflarestatus/get-summary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "active_incidents": [
    {
      "created_at": "2026-12-18T07:25:49.797Z",
      "id": "qknwl1v68721",
      "impact": "minor",
      "name": "Incorrect geo location for some Cloudflare WARP users",
      "shortlink": "https://www.cloudflarestatus.com/incidents/qknwl1v68721",
      "status": "investigating",
      "updated_at": "2026-12-21T15:35:44.060Z"
    }
  ],
  "component_counts": {
    "degraded_performance": 3,
    "major_outage": 0,
    "operational": 423,
    "partial_outage": 27,
    "total": 481,
    "under_maintenance": 28
  },
  "page_id": "yh6f0r4529hb",
  "page_name": "Cloudflare Status",
  "scheduled_maintenances": [
    {
      "id": "r7294z9nt765",
      "impact": "maintenance",
      "name": "YYZ (Toronto) on 2026-12-29",
      "scheduled_for": "2026-12-29T08:00:00.000Z",
      "scheduled_until": "2026-12-29T14:00:00.000Z",
      "shortlink": "https://www.cloudflarestatus.com/incidents/r7294z9nt765",
      "status": "scheduled"
    }
  ],
  "status_description": "Partially Degraded Service",
  "status_indicator": "minor",
  "updated_at": "2026-12-28T16:08:08.500Z",
  "url": "https://www.cloudflarestatus.com/api/v2/summary.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `status_indicator` | High-level severity code for current system health, such as 'minor', 'major', or 'none'. |
| `status_description` | Human-readable summary of the current platform status, such as 'Partially Degraded Service'. |
| `component_counts.operational` | Total count of Cloudflare components currently functioning normally. |
| `component_counts.total` | Total number of monitored components tracked across all status categories. |
| `active_incidents[].name` | Summary title describing the ongoing incident. |
| `active_incidents[].status` | Current workflow state of the incident, such as 'investigating', 'identified', or 'monitoring'. |
| `active_incidents[].created_at` | ISO 8601 UTC timestamp indicating when the incident was created. |
| `scheduled_maintenances[].name` | Title of the maintenance window, often indicating the affected data center airport code and date. |
| `scheduled_maintenances[].scheduled_for` | ISO 8601 UTC timestamp indicating when the maintenance is set to begin. |
| `updated_at` | ISO 8601 UTC timestamp indicating when the summary data was last refreshed. |

### Notes

- This endpoint takes no request parameters or body.
- All date and time fields use the ISO 8601 standard with UTC timezone offsets.
- To view individual component statuses rather than aggregate counts, use [cloudflarestatus/list-components](list-components.md).
- For full historical details and resolved incident entries, query [cloudflarestatus/list-incidents](list-incidents.md).
- Data comes from Cloudflare System Status and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cloudflarestatus/get-summary.json`](../../../catalog/models/cloudflarestatus/get-summary.json) · Store page: https://www.sandbase.ai/model/cloudflarestatus/get-summary
