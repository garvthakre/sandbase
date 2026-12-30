# n8n Workflow Templates List Collections API: pricing, parameters and code examples

`n8n/list-collections` · data API · n8n Workflow Templates · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/n8n-workflow-templates.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=n8n%2Flist-collections#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Browsing official curated n8n template bundles such as n8n Key Concepts or Advanced AI.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=n8n%2Flist-collections#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=n8n%2Flist-collections#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "n8n/list-collections"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('n8n/list-collections', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("n8n/list-collections", {});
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
	result, err := c.Run(ctx, "n8n/list-collections", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/n8n/list-collections` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Optional case-insensitive filter on collection name.  |

## Details

This API returns curated n8n workflow template collections, including their display ranks and the IDs of all workflows they contain. It accepts an optional text query to filter collections by name.

### Use cases

- Browse official curated template collections such as n8n Key Concepts or Advanced AI.
- Retrieve collections of workflow IDs to inspect or download template configurations.
- Build a categorized workflow explorer interface inside an automation dashboard.
- Filter available template bundles by keyword to locate relevant domain-specific collections.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/n8n/list-collections" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Optional case-insensitive filter on collection name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "created_at": "2022-07-06T14:51:53.250Z",
      "id": 7,
      "name": "n8n Key Concepts",
      "rank": 0,
      "total_views": 0,
      "workflow_ids": [
        1700
      ]
    }
  ],
  "source_url": "https://api.n8n.io/api/templates/collections"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of curated workflow template collections. |
| `items[].id` | Unique integer identifier for the collection. |
| `items[].name` | Name of the template collection. |
| `items[].created_at` | Timestamp when the collection was created, formatted as an ISO 8601 string in UTC. |
| `items[].rank` | Integer indicating the display order or priority of the collection. |
| `items[].total_views` | Total view count for the collection, or null if view tracking is unavailable. |
| `items[].workflow_ids[]` | Integer identifier for an individual workflow template included in this collection. |
| `source_url` | Upstream URL providing the collection metadata. |

### Notes

- The optional `query` parameter applies a case-insensitive filter against collection names.
- Individual templates referenced in `items[].workflow_ids` can be retrieved using [n8n/get-template](get-template.md).
- The response returns all matching collections in a single array without pagination tokens.
- Data comes from n8n Workflow Templates and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/n8n/list-collections.json`](../../../catalog/models/n8n/list-collections.json) · Store page: https://www.sandbase.ai/model/n8n/list-collections
