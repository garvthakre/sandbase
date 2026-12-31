# Open Science Framework Node Details API: pricing, parameters and code examples

`osf/get-node` · data API · Open Science Framework · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/open-science-framework.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=osf%2Fget-node#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

When you have an OSF node ID or URL and want its title, description, category, tags, timestamps, and canonical URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=osf%2Fget-node#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=osf%2Fget-node#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "osf/get-node", "node_id": "ezum7"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('osf/get-node', {'node_id': 'ezum7'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("osf/get-node", {
  "node_id": "ezum7"
});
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
	result, err := c.Run(ctx, "osf/get-node", sandbase.Params{
		"node_id": "ezum7",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/osf/get-node` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `node_id` | string | yes | OSF node identifier (e.g. 'ezum7') or full osf.io URL.  |

## Details

The Open Science Framework Get Node API retrieves metadata for a specific public OSF project or component. It requires a single identifier passed as either a short node ID or a full osf.io URL.

### Use cases

- Display project titles, abstracts, and canonical links on an academic aggregation portal.
- Verify whether an OSF project is public or marked as a formal registration.
- Extract associated research tags to classify scientific projects by topic.
- Track the latest update timestamp of a study to monitor ongoing research activity.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/osf/get-node" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"node_id": "ezum7"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `node_id` | string | Yes | OSF node identifier (e.g. 'ezum7') or full osf.io URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "communication",
  "date_created": "2015-07-20T17:42:16.496000",
  "date_modified": "2023-09-28T21:44:51.331736",
  "description": "Reproducibility is a defining feature of science, but the extent to which it characterizes current research is unknown. We conducted replications of 100 expe...",
  "fork": false,
  "id": "ezum7",
  "public": true,
  "registration": false,
  "tags": [
    "effect size"
  ],
  "title": "Estimating the Reproducibility of Psychological Science",
  "url": "https://osf.io/ezum7/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique OSF identifier for the node as a string. |
| `title` | The main display title of the OSF project or component. |
| `description` | A text summary or abstract describing the project's purpose and findings. |
| `category` | The organizational category assigned to the node, such as project, hypothesis, or communication. |
| `public` | A boolean indicating whether the project is visible to the public. |
| `registration` | A boolean flag indicating whether this node represents a frozen, registered study. |
| `date_created` | The project creation timestamp formatted in ISO 8601 UTC. |
| `date_modified` | The timestamp of the most recent update in ISO 8601 UTC format. |
| `tags[]` | An array of keyword strings assigned to categorize the project. |
| `url` | The canonical web URL pointing to the project page on osf.io. |

### Notes

- The input `node_id` accepts either a bare string identifier like `ezum7` or a complete URL like `https://osf.io/ezum7/`.
- To find identifiers for projects before calling this endpoint, use [osf/search-nodes](search-nodes.md).
- To view the storage files and directories contained within the retrieved node, use [osf/list-node-files](list-node-files.md).
- Data comes from Open Science Framework and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/osf/get-node.json`](../../../catalog/models/osf/get-node.json) · Store page: https://www.sandbase.ai/model/osf/get-node
