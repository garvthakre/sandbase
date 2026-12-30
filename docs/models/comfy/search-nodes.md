# ComfyUI Registry & Documentation Search Nodes API: pricing, parameters and code examples

`comfy/search-nodes` · data API · ComfyUI Registry & Documentation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/comfyui-registry-documentation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=comfy%2Fsearch-nodes#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding ComfyUI custom nodes, extensions, and workflow packages by name, author, or functionality.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=comfy%2Fsearch-nodes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=comfy%2Fsearch-nodes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "comfy/search-nodes", "query": "controlnet"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('comfy/search-nodes', {'query': 'controlnet'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("comfy/search-nodes", {
  "query": "controlnet"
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
	result, err := c.Run(ctx, "comfy/search-nodes", sandbase.Params{
		"query": "controlnet",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/comfy/search-nodes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based results page (default 1).  |
| `limit` | number |  | Maximum nodes to return per page (default 20, max 50).  |
| `query` | string | yes | Keyword to search ComfyUI custom nodes (for example, 'controlnet' or 'manager').  |
| `continuation` | string |  | Opaque cursor from a previous search_nodes response.  |

## Details

This API searches the ComfyUI Registry for custom node packages and extensions matching a text query. It accepts a search keyword alongside optional pagination parameters such as page number, result limits, and cursor tokens. It returns a paginated list of matching node packages with metadata including download counts, GitHub repository URLs, and publisher details.

### Use cases

- Finding custom node packages that implement specific techniques such as ControlNet, upscaling, or animation.
- Looking up repository links and registry URLs for ComfyUI extensions by keyword.
- Checking popularity and maintenance metrics like download counts and GitHub star counts for specific node packages.
- Discovering new node extensions created by a specific author or publisher.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/comfy/search-nodes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "controlnet"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque cursor from a previous search_nodes response. |
| `limit` | number | No | Maximum nodes to return per page (default 20, max 50). |
| `page` | number | No | 1-based results page (default 1). |
| `query` | string | Yes | Keyword to search ComfyUI custom nodes (for example, 'controlnet' or 'manager'). |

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
      "created_at": "2024-05-23T05:13:51.674739Z",
      "description": "A Fast, Accurate, and Detailed Line Detection Preprocessor.\nAnyline is a ControlNet line preprocessor that accurately extracts object edges, image details, a...",
      "downloads": 49057,
      "github_stars": 499,
      "id": "comfyui-anyline",
      "latest_version": "1.0.0",
      "name": "ComfyUI-Anyline",
      "publisher_id": "themisto-ai",
      "publisher_name": "TheMisto.ai",
      "registry_url": "https://registry.comfy.org/nodes/comfyui-anyline",
      "repository": "https://github.com/TheMistoAI/ComfyUI-Anyline",
      "tags": []
    }
  ],
  "page": 1,
  "query": "controlnet",
  "total": 75,
  "total_pages": 4
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation` | An opaque cursor token string used to fetch the subsequent page of search results. |
| `count` | The number of custom node package records returned in the current response page. |
| `has_more` | A boolean indicating whether additional result pages are available for the query. |
| `items[].id` | The unique registry identifier string for the custom node package. |
| `items[].name` | The display name of the custom node package. |
| `items[].description` | A text summary describing the functionality and features provided by the node pack. |
| `items[].downloads` | The total number of times the node package has been downloaded from the registry. |
| `items[].github_stars` | The star count of the source repository hosted on GitHub. |
| `items[].latest_version` | The semantic version string of the most recent release, or null if no version has been published. |
| `items[].repository` | The full HTTPS URL pointing to the source code repository on GitHub. |

### Notes

- Results can be paginated using either the 1-based `page` integer parameter or the opaque `continuation` token string returned by previous responses.
- The `limit` parameter defines the number of items per page, defaulting to 20 with a maximum allowed value of 50.
- To inspect full package details for a discovered node ID, use [comfy/get-node](get-node.md), or use [comfy/list-nodes](list-nodes.md) to browse packages without a search term.
- Data comes from ComfyUI Registry & Documentation and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/comfy/search-nodes.json`](../../../catalog/models/comfy/search-nodes.json) · Store page: https://www.sandbase.ai/model/comfy/search-nodes
