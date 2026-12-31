# ComfyUI Registry & Documentation Node Catalog API: pricing, parameters and code examples

`comfy/list-nodes` · data API · ComfyUI Registry & Documentation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/comfyui-registry-documentation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=comfy%2Flist-nodes#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Browsing the ComfyUI Registry catalog of published custom nodes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=comfy%2Flist-nodes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=comfy%2Flist-nodes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "comfy/list-nodes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('comfy/list-nodes', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("comfy/list-nodes", {});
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
	result, err := c.Run(ctx, "comfy/list-nodes", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/comfy/list-nodes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `limit` | number |  | Maximum nodes to return per page (default 20, max 50).  |
| `continuation` | string |  | Opaque cursor from a previous list_nodes response.  |

## Details

This API returns a paginated list of custom node packs published to the ComfyUI Registry. It accepts optional pagination parameters including a 1-based page number, item limit, and a continuation token. Each entry includes package metadata such as version numbers, download counts, publisher details, and source repository URLs.

### Use cases

- Indexing the catalog of ComfyUI custom node packs into an internal repository or database.
- Displaying a browsable directory of community extensions inside a custom UI or manager tool.
- Auditing popular node packages by sorting or filtering based on download counts and GitHub stars.
- Tracking new releases and version numbers across the ComfyUI node ecosystem over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/comfy/list-nodes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque cursor from a previous list_nodes response. |
| `limit` | number | No | Maximum nodes to return per page (default 20, max 50). |
| `page` | number | No | 1-based page number (default 1). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "page:2",
  "count": 20,
  "has_more": true,
  "items": [
    {
      "category": null,
      "created_at": "2025-05-30T16:20:50.042652Z",
      "description": "ComfyUI startup optimizer and patcher",
      "downloads": 4088,
      "github_stars": 7,
      "id": "000_ComfyUI-Optim",
      "latest_version": "1.0.0",
      "name": "ComfyUI-Optim",
      "publisher_id": "wildai",
      "publisher_name": "Wildminder",
      "registry_url": "https://registry.comfy.org/nodes/000_ComfyUI-Optim",
      "repository": "https://github.com/wildminder/000_ComfyUI-Optim",
      "tags": []
    }
  ],
  "page": 1,
  "total": 7134,
  "total_pages": 357
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of custom node pack records returned for the current page. |
| `items[].id` | Unique string identifier for the custom node pack in the registry. |
| `items[].latest_version` | Semantic version string of the most recent release. |
| `items[].downloads` | Total count of package downloads recorded by the registry. |
| `items[].github_stars` | Number of stars on the linked GitHub repository. |
| `items[].created_at` | Record creation timestamp in ISO 8601 format. |
| `items[].repository` | URL to the source code repository on GitHub or another host. |
| `continuation` | Opaque cursor token to pass in the next request when retrieving subsequent pages. |
| `has_more` | Boolean flag indicating whether additional result pages exist. |
| `total` | Total number of node packs available across the registry. |

### Notes

- Pagination can be controlled either by passing a 1-based `page` integer or by providing the `continuation` token from the prior response.
- The `limit` parameter accepts integers between 1 and 50, defaulting to 20.
- To look up specific packages by keyword instead of browsing sequentially, use [comfy/search-nodes](search-nodes.md), or retrieve full metadata for a known package ID with [comfy/get-node](get-node.md).
- Data comes from ComfyUI Registry & Documentation and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/comfy/list-nodes.json`](../../../catalog/models/comfy/list-nodes.json) · Store page: https://www.sandbase.ai/model/comfy/list-nodes
