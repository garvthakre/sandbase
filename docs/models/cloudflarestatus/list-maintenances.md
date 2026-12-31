# Cloudflare System Status Maintenance Windows API: pricing, parameters and code examples

`cloudflarestatus/list-maintenances` · data API · Cloudflare System Status · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cloudflare-system-status.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cloudflarestatus%2Flist-maintenances#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking planned Cloudflare PoP or service maintenance windows.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cloudflarestatus%2Flist-maintenances#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cloudflarestatus%2Flist-maintenances#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cloudflarestatus/list-maintenances"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cloudflarestatus/list-maintenances', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cloudflarestatus/list-maintenances", {});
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
	result, err := c.Run(ctx, "cloudflarestatus/list-maintenances", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cloudflarestatus/list-maintenances` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum maintenances to return (default 10).  |
| `query` | string |  | Optional case-insensitive substring filter on maintenance name or latest change.  |
| `upcoming_only` | boolean |  | If true, fetch only upcoming scheduled maintenances (default false).  |

## Details

This API returns scheduled and historical maintenance windows for Cloudflare services and regional data centers. Requests accept optional parameters to adjust the return limit, filter records by name or status update text, and restrict results to upcoming events only.

### Use cases

- Checking planned data center maintenance that may temporarily reroute regional traffic.
- Alerting engineering teams ahead of scheduled changes in specific facility locations.
- Correlating past network performance anomalies with recorded maintenance intervals.
- Displaying scheduled Cloudflare platform maintenance on internal infrastructure dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cloudflarestatus/list-maintenances" \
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
      "created_at": "2026-12-04T10:11:41.973Z",
      "id": "owtsaao1bc35",
      "impact": "maintenance",
      "latest_update": "We will be performing scheduled maintenance in IAD (Ashburn) datacenter on 2027-01-26 between 07:00 and 11:00 UTC.\n\nTraffic might be re-routed from this loca...",
      "name": "IAD (Ashburn) on 2027-01-26",
      "resolved_at": null,
      "scheduled_for": "2027-01-26T07:00:00.000Z",
      "scheduled_until": "2027-01-26T11:00:00.000Z",
      "shortlink": "https://www.cloudflarestatus.com/incidents/owtsaao1bc35",
      "status": "scheduled",
      "updated_at": "2026-12-14T14:33:32.765Z"
    }
  ],
  "returned": 10,
  "total_matched": 50,
  "url": "https://www.cloudflarestatus.com/api/v2/scheduled-maintenances.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].id` | Unique alphanumeric identifier for the scheduled maintenance event. |
| `items[].name` | Title of the maintenance window, typically indicating the airport code of the data center and the date. |
| `items[].status` | Current state of the maintenance event, such as scheduled or completed. |
| `items[].impact` | Classification of operational impact caused by the event, such as maintenance. |
| `items[].scheduled_for` | Planned start time for the maintenance window in ISO 8601 UTC format. |
| `items[].scheduled_until` | Planned completion time for the maintenance window in ISO 8601 UTC format. |
| `items[].latest_update` | Most recent text description detailing the scope and traffic routing changes of the maintenance. |
| `items[].shortlink` | Web URL pointing to the public status page incident report. |
| `returned` | Number of maintenance items returned in the current response payload. |
| `total_matched` | Total number of maintenance items that match the request parameters. |

### Notes

- All date-time fields use ISO 8601 format in UTC.
- Set upcoming_only to true to filter out completed or past maintenance records.
- For unplanned service outages rather than scheduled changes, use [cloudflarestatus/list-incidents](list-incidents.md).
- Data comes from Cloudflare System Status and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cloudflarestatus/list-maintenances.json`](../../../catalog/models/cloudflarestatus/list-maintenances.json) · Store page: https://www.sandbase.ai/model/cloudflarestatus/list-maintenances
