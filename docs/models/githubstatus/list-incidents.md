# GitHub Status List Incidents API: pricing, parameters and code examples

`githubstatus/list-incidents` · data API · GitHub Status · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/github-status.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=githubstatus%2Flist-incidents#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reviewing recent GitHub outages, checking active incidents, or filtering incidents by keyword, impact, or status.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=githubstatus%2Flist-incidents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=githubstatus%2Flist-incidents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "githubstatus/list-incidents"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('githubstatus/list-incidents', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("githubstatus/list-incidents", {});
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
	result, err := c.Run(ctx, "githubstatus/list-incidents", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/githubstatus/list-incidents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum incidents to return (default 10).  |
| `query` | string |  | Optional case-insensitive substring filter on incident name or latest change.  |
| `impact` | string |  | Optional incident impact filter.  |
| `status` | string |  | Optional incident status filter.  |
| `unresolved_only` | boolean |  | If true, fetch only currently unresolved incidents (default false).  |

## Details

This API returns recent or active GitHub service incidents, including status details, severity levels, timestamps, and the latest incident notes. Requests take optional filter parameters such as impact level, status, substring query, unresolved status toggle, and item limit.

### Use cases

- Detect ongoing GitHub outages when automated builds or deployments fail.
- Filter historical incidents by keyword to investigate recurring service problems.
- Monitor how quickly GitHub investigates and resolves platform disruptions.
- Review critical impact incidents to assess recent service reliability.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/githubstatus/list-incidents" \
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
      "created_at": "2026-12-22T16:30:56.522Z",
      "id": "m2td10j57zfm",
      "impact": "critical",
      "latest_update": "This incident has been resolved. Thank you for your patience and understanding as we addressed this issue. A detailed root cause analysis will be shared as s...",
      "name": "Missing Code Scanning/Quality runs on some PRs",
      "resolved_at": "2026-12-22T16:43:37.452Z",
      "shortlink": "https://stspg.io/zcn5640kpqlf",
      "status": "resolved",
      "updated_at": "2026-12-22T16:43:37.480Z",
      "updates_count": 4
    }
  ],
  "returned": 10,
  "total_matched": 50,
  "url": "https://www.githubstatus.com/api/v2/incidents.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].id` | Unique alphanumeric identifier for the incident. |
| `items[].name` | Title or headline describing the incident. |
| `items[].status` | Current lifecycle state of the incident, such as "resolved" or "investigating". |
| `items[].impact` | Assessed severity level of the incident, such as "none" or "critical". |
| `items[].latest_update` | Text of the most recent message posted to the incident. |
| `items[].created_at` | ISO 8601 timestamp recording when the incident was first opened. |
| `items[].resolved_at` | ISO 8601 timestamp recording when the incident was marked resolved. |
| `items[].updates_count` | Total number of status updates posted for the incident. |
| `returned` | Number of incident items included in the response. |
| `total_matched` | Total count of incidents matching the filter criteria across the full history. |

### Notes

- Set unresolved_only to true to retrieve only active, ongoing incidents.
- The limit parameter controls the number of results returned and defaults to 10.
- The query parameter performs a case-insensitive substring search across the incident name and its latest update text.
- For high-level system health or planned downtime, check [githubstatus/get-summary](get-summary.md) and [githubstatus/list-maintenances](list-maintenances.md).
- Data comes from GitHub Status and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/githubstatus/list-incidents.json`](../../../catalog/models/githubstatus/list-incidents.json) · Store page: https://www.sandbase.ai/model/githubstatus/list-incidents
