# GitHub Status Maintenance Windows API: pricing, parameters and code examples

`githubstatus/list-maintenances` · data API · GitHub Status · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/github-status.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=githubstatus%2Flist-maintenances#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking planned or recent GitHub maintenance windows.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=githubstatus%2Flist-maintenances#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=githubstatus%2Flist-maintenances#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "githubstatus/list-maintenances"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('githubstatus/list-maintenances', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("githubstatus/list-maintenances", {});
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
	result, err := c.Run(ctx, "githubstatus/list-maintenances", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/githubstatus/list-maintenances` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum maintenances to return (default 10).  |
| `query` | string |  | Optional case-insensitive substring filter on maintenance name or latest change.  |
| `upcoming_only` | boolean |  | If true, fetch only upcoming scheduled maintenances (default false).  |

## Details

This API retrieves scheduled and upcoming maintenance windows for GitHub services, including start and end times, current status, and status update messages. It accepts optional parameters to filter by text, limit the number of returned entries, or restrict results to upcoming events only. An empty request body returns the most recent scheduled maintenance records with default settings.

### Use cases

- Alerting DevOps teams about future scheduled downtime before running critical deployments.
- Displaying upcoming GitHub maintenance windows on internal developer status dashboards.
- Correlating automated build failures with planned maintenance periods for specific services like Codespaces.
- Auditing past scheduled maintenance frequency and duration across GitHub components.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/githubstatus/list-maintenances" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum maintenances to return (default 10). |
| `query` | string | No | Optional case-insensitive substring filter on maintenance name or latest change. |
| `upcoming_only` | boolean | No | If true, fetch only upcoming scheduled maintenances (default false). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "created_at": "2025-05-29T21:01:34.877Z",
      "id": "nwjwwhj118sf",
      "impact": "maintenance",
      "latest_update": "The scheduled maintenance has been completed.",
      "name": "Codespaces Scheduled Maintenance",
      "resolved_at": "2025-05-31T04:30:21.135Z",
      "scheduled_for": "2025-05-29T21:30:00.000Z",
      "scheduled_until": "2025-05-31T04:30:00.000Z",
      "shortlink": "https://stspg.io/p98lyhp53nzj",
      "status": "completed",
      "updated_at": "2025-05-31T04:30:21.150Z"
    }
  ],
  "returned": 10,
  "total_matched": 34,
  "url": "https://www.githubstatus.com/api/v2/scheduled-maintenances.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | A list of scheduled maintenance objects matching the query parameters. |
| `items[].id` | The unique alphanumeric identifier for the maintenance window. |
| `items[].name` | The title describing the maintenance window, such as the affected service. |
| `items[].status` | The execution status of the maintenance window, such as 'completed'. |
| `items[].scheduled_for` | The planned start time for the maintenance in ISO 8601 UTC format. |
| `items[].scheduled_until` | The planned completion time for the maintenance in ISO 8601 UTC format. |
| `items[].latest_update` | The text message of the most recent progress note posted for the maintenance window. |
| `items[].shortlink` | A public URL redirecting to the status page incident report. |
| `returned` | The count of maintenance records included in the current response. |
| `total_matched` | The total number of maintenance events matching the search criteria before limits were applied. |

### Notes

- Set 'upcoming_only' to true to exclude completed or past maintenance events and view only planned windows.
- The 'limit' parameter defaults to 10 if omitted in the request.
- For unplanned service disruptions and active system outages, use [githubstatus/list-incidents](list-incidents.md) or check overall status with [githubstatus/get-summary](get-summary.md).
- Data comes from GitHub Status and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/githubstatus/list-maintenances.json`](../../../catalog/models/githubstatus/list-maintenances.json) · Store page: https://www.sandbase.ai/model/githubstatus/list-maintenances
