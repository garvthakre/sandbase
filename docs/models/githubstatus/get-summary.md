# GitHub Status Get Summary API: pricing, parameters and code examples

`githubstatus/get-summary` · data API · GitHub Status · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/github-status.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=githubstatus%2Fget-summary#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Checking whether GitHub is operational or experiencing an outage across its services.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=githubstatus%2Fget-summary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=githubstatus%2Fget-summary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "githubstatus/get-summary"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('githubstatus/get-summary', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("githubstatus/get-summary", {});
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
	result, err := c.Run(ctx, "githubstatus/get-summary", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/githubstatus/get-summary` with the body above minus `model`.

## Details

This API retrieves a high-level overview of GitHub's current operational state, including overall status descriptions, component health breakdowns, active incidents, and upcoming scheduled maintenance windows. It takes no input parameters and delivers an immediate snapshot of platform availability.

### Use cases

- Displaying a real-time GitHub availability badge on an internal operations dashboard.
- Checking platform status before running automated deployment pipelines that depend on GitHub repositories.
- Triggering incident response protocols if GitHub platform performance degrades.
- Auditing upcoming scheduled GitHub maintenance to prevent scheduling conflicts with platform operations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/githubstatus/get-summary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "active_incidents": [],
  "component_counts": {
    "degraded_performance": 0,
    "major_outage": 0,
    "operational": 12,
    "partial_outage": 0,
    "total": 12,
    "under_maintenance": 0
  },
  "page_id": "kctbh9vrtdwd",
  "page_name": "GitHub",
  "scheduled_maintenances": [],
  "status_description": "All Systems Operational",
  "status_indicator": "none",
  "updated_at": "2026-12-28T16:07:33.085Z",
  "url": "https://www.githubstatus.com/api/v2/summary.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `status_indicator` | The overall severity level of any ongoing platform issues (such as "none"). |
| `status_description` | A human-readable text summary of GitHub's current platform status. |
| `component_counts.total` | The total number of tracked system components monitored by the status page. |
| `component_counts.operational` | The count of components currently operating without any reported issues. |
| `component_counts.major_outage` | The count of components experiencing critical, service-disrupting outages. |
| `active_incidents` | A list of currently unresolved incidents affecting GitHub services. |
| `scheduled_maintenances` | A list of planned maintenance events and service disruption schedules. |
| `updated_at` | The ISO 8601 UTC timestamp indicating when the status summary was last refreshed. |

### Notes

- This endpoint requires no request parameters or body.
- When there are no ongoing problems or scheduled work, active_incidents and scheduled_maintenances return as empty arrays.
- For detailed granular component information, query [githubstatus/list-components](list-components.md).
- To inspect historical or detailed event logs, use [githubstatus/list-incidents](list-incidents.md).
- Data comes from GitHub Status and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/githubstatus/get-summary.json`](../../../catalog/models/githubstatus/get-summary.json) · Store page: https://www.sandbase.ai/model/githubstatus/get-summary
