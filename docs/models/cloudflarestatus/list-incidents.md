# Cloudflare System Status List Incidents API: pricing, parameters and code examples

`cloudflarestatus/list-incidents` · data API · Cloudflare System Status · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cloudflare-system-status.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cloudflarestatus%2Flist-incidents#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reviewing recent Cloudflare outages, investigating ongoing incidents, or filtering incidents by keyword, impact, or status.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cloudflarestatus%2Flist-incidents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cloudflarestatus%2Flist-incidents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cloudflarestatus/list-incidents"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cloudflarestatus/list-incidents', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cloudflarestatus/list-incidents", {});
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
	result, err := c.Run(ctx, "cloudflarestatus/list-incidents", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cloudflarestatus/list-incidents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum incidents to return (default 10).  |
| `query` | string |  | Optional case-insensitive substring filter on incident name or latest change.  |
| `impact` | string |  | Optional incident impact filter.  |
| `status` | string |  | Optional incident status filter.  |
| `unresolved_only` | boolean |  | If true, fetch only currently unresolved incidents (default false).  |

## Details

This API retrieves recent or currently unresolved incidents reported by Cloudflare, including incident severity, status, and timeline updates. All request parameters are optional, allowing you to filter results by impact, status keyword, or unresolved status.

### Use cases

- Monitor active Cloudflare outages to trigger internal incident response workflows.
- Filter historical incidents by keyword to evaluate past disruptions to specific services like the dashboard.
- Display recent Cloudflare service incident reports directly within internal operations dashboards.
- Audit recurring disruptions categorized by severity level over recent reporting periods.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cloudflarestatus/list-incidents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `impact` | string | No | Optional incident impact filter. |
| `limit` | number | No | Maximum incidents to return (default 10). |
| `query` | string | No | Optional case-insensitive substring filter on incident name or latest change. |
| `status` | string | No | Optional incident status filter. |
| `unresolved_only` | boolean | No | If true, fetch only currently unresolved incidents (default false). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "created_at": "2026-12-28T15:27:09.890Z",
      "id": "4m4ump8uy66q",
      "impact": "minor",
      "latest_update": "This incident has been resolved.",
      "name": "AI Search Billing",
      "resolved_at": "2026-12-28T15:35:37.116Z",
      "shortlink": "https://www.cloudflarestatus.com/incidents/4m4ump8uy66q",
      "status": "resolved",
      "updated_at": "2026-12-28T15:35:37.116Z",
      "updates_count": 2
    }
  ],
  "returned": 10,
  "total_matched": 50,
  "url": "https://www.cloudflarestatus.com/api/v2/incidents.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].id` | Unique alphanumeric identifier for the incident. |
| `items[].name` | Title or brief summary describing the incident. |
| `items[].status` | Current state of the incident, such as 'investigating' or 'resolved'. |
| `items[].impact` | Assessed severity level of the incident, such as 'none' or 'minor'. |
| `items[].created_at` | ISO 8601 timestamp indicating when the incident was initially logged. |
| `items[].resolved_at` | ISO 8601 timestamp indicating when the incident was marked resolved, or null if still open. |
| `items[].latest_update` | Text message from the most recent status update posted for the incident. |
| `items[].updates_count` | Total number of status updates published for the incident. |
| `returned` | Number of incident items included in the current response. |
| `total_matched` | Total count of incidents matching the applied filter criteria. |

### Notes

- The default response returns up to 10 incidents, which can be modified using the 'limit' parameter.
- Setting 'unresolved_only' to true restricts results to currently ongoing incidents and queries the unresolved status endpoint.
- Use 'query' to perform a case-insensitive substring search across the incident name and latest update message.
- To inspect overall system health or scheduled maintenance windows instead, see [cloudflarestatus/get-summary](get-summary.md) and [cloudflarestatus/list-maintenances](list-maintenances.md).
- Data comes from Cloudflare System Status and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cloudflarestatus/list-incidents.json`](../../../catalog/models/cloudflarestatus/list-incidents.json) · Store page: https://www.sandbase.ai/model/cloudflarestatus/list-incidents
