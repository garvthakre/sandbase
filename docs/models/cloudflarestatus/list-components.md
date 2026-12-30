# Cloudflare System Status List Components API: pricing, parameters and code examples

`cloudflarestatus/list-components` · data API · Cloudflare System Status · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cloudflare-system-status.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cloudflarestatus%2Flist-components#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

List Cloudflare products and edge PoP locations with their operational states and change timestamps. Filter results by status, query text, and group.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cloudflarestatus%2Flist-components#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cloudflarestatus%2Flist-components#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cloudflarestatus/list-components"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cloudflarestatus/list-components', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cloudflarestatus/list-components", {});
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
	result, err := c.Run(ctx, "cloudflarestatus/list-components", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cloudflarestatus/list-components` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum components to return (default 50).  |
| `query` | string |  | Optional case-insensitive substring filter on component name or description.  |
| `status` | string |  | Optional component status filter.  |
| `include_groups` | boolean |  | Include parent group entries in addition to leaf components (default false).  |

## Details

This API lists and filters Cloudflare system components, including specific products and edge PoP locations. It accepts optional parameters to filter by component status, match names or descriptions via text query, toggle parent group entries, and limit the total number of returned records. The response includes current operational states, IDs, and update timestamps for each component.

### Use cases

- Verify the operational status of specific Cloudflare products like Workers, DNS, or WAF.
- Monitor regional edge data centers to detect latency or outage issues at specific PoPs.
- Filter for non-operational components to trigger automated alerts during service degradations.
- Search for specific component identifiers and metadata using substring queries on names.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cloudflarestatus/list-components" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_groups` | boolean | No | Include parent group entries in addition to leaf components (default false). |
| `limit` | number | No | Maximum components to return (default 50). |
| `query` | string | No | Optional case-insensitive substring filter on component name or description. |
| `status` | string | No | Optional component status filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "description": null,
      "group": false,
      "group_id": "zqxhg7y54vy8",
      "id": "57ctn3f2qsyj",
      "name": "Amsterdam, Netherlands - (AMS)",
      "status": "operational",
      "updated_at": "2026-12-21T18:22:07.795Z"
    }
  ],
  "returned": 50,
  "total_matched": 481,
  "url": "https://www.cloudflarestatus.com/api/v2/components.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | The list of status component objects returned by the query. |
| `items[].id` | The unique alphanumeric identifier for the Cloudflare component. |
| `items[].name` | The human-readable name of the product or data center location, including airport codes where applicable. |
| `items[].status` | The operational state of the component, such as operational. |
| `items[].group` | A boolean indicating whether the item is a parent group container rather than a leaf component. |
| `items[].group_id` | The identifier of the parent group that this component belongs to, if applicable. |
| `items[].description` | An optional text description of the component, or null if none is provided. |
| `items[].updated_at` | The timestamp indicating when the component status was last updated, formatted in ISO 8601 UTC. |
| `returned` | The number of component records included in this response. |
| `total_matched` | The total count of components matching the specified filter criteria across all pages. |

### Notes

- The limit parameter controls the maximum records returned, defaulting to 50 items.
- Parent group containers are excluded by default unless include_groups is set to true.
- For broader service health details alongside active incidents, refer to [cloudflarestatus/get-summary](get-summary.md) or review scheduled events with [cloudflarestatus/list-maintenances](list-maintenances.md).
- Data comes from Cloudflare System Status and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cloudflarestatus/list-components.json`](../../../catalog/models/cloudflarestatus/list-components.json) · Store page: https://www.sandbase.ai/model/cloudflarestatus/list-components
