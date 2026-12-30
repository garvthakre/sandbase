# GitHub Status List Components API: pricing, parameters and code examples

`githubstatus/list-components` · data API · GitHub Status · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/github-status.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=githubstatus%2Flist-components#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking the live operational status of specific GitHub services.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=githubstatus%2Flist-components#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=githubstatus%2Flist-components#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "githubstatus/list-components"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('githubstatus/list-components', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("githubstatus/list-components", {});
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
	result, err := c.Run(ctx, "githubstatus/list-components", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/githubstatus/list-components` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum components to return (default 50).  |
| `query` | string |  | Optional case-insensitive substring filter on component name or description.  |
| `status` | string |  | Optional component status filter.  |

## Details

This API returns the operational status and details of individual GitHub service components, such as Git Operations, Webhooks, and API Requests. All request parameters are optional, allowing you to filter components by status, run substring searches on names and descriptions, or cap result counts.

### Use cases

- Verify that Git Operations and API services are operational before triggering automated deployment pipelines.
- Monitor webhook subsystem health to diagnose delayed or missing GitHub event notifications.
- Populate an internal developer dashboard with live status indicators for specific GitHub services.
- Filter for degraded or offline components to trigger alerts during third-party infrastructure incidents.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/githubstatus/list-components" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum components to return (default 50). |
| `query` | string | No | Optional case-insensitive substring filter on component name or description. |
| `status` | string | No | Optional component status filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "description": "Performance of git clones, pulls, pushes, and associated operations",
      "id": "8l4ygp009s5s",
      "name": "Git Operations",
      "status": "operational",
      "updated_at": "2026-11-25T16:25:34.166Z"
    }
  ],
  "returned": 12,
  "total_matched": 12,
  "url": "https://www.githubstatus.com/api/v2/components.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of GitHub service components matching the filter criteria. |
| `items[].id` | Unique alphanumeric identifier for the component. |
| `items[].name` | Name of the GitHub service or component. |
| `items[].description` | Explanation of what the service component covers, or null if omitted. |
| `items[].status` | Current health state of the component, such as operational. |
| `items[].updated_at` | ISO 8601 timestamp indicating when the component status was last modified. |
| `returned` | Number of component records included in this response. |
| `total_matched` | Total number of components matching the supplied query and status filters. |
| `url` | Status page endpoint URL from which the component data originated. |

### Notes

- The `limit` parameter defines the maximum number of items to return and defaults to 50.
- The `query` parameter executes a case-insensitive substring search across both component names and descriptions.
- To view overall system status alongside active incidents and components together, use [githubstatus/get-summary](get-summary.md).
- To inspect planned downtime rather than current component health, use [githubstatus/list-maintenances](list-maintenances.md).
- Data comes from GitHub Status and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/githubstatus/list-components.json`](../../../catalog/models/githubstatus/list-components.json) · Store page: https://www.sandbase.ai/model/githubstatus/list-components
