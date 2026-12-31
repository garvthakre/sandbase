# ComfyUI Registry & Documentation Node Pack Details API: pricing, parameters and code examples

`comfy/get-node` · data API · ComfyUI Registry & Documentation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/comfyui-registry-documentation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=comfy%2Fget-node#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Inspecting a specific ComfyUI Registry node pack by node_id or registry.comfy.org URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=comfy%2Fget-node#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=comfy%2Fget-node#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "comfy/get-node", "node_id": "comfyui-manager"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('comfy/get-node', {'node_id': 'comfyui-manager'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("comfy/get-node", {
  "node_id": "comfyui-manager"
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
	result, err := c.Run(ctx, "comfy/get-node", sandbase.Params{
		"node_id": "comfyui-manager",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/comfy/get-node` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | ComfyUI Registry node URL (for example, 'https://registry.comfy.org/nodes/comfyui-manager').  |
| `node_id` | string |  | Registry node identifier (for example, 'comfyui-manager').  |

## Details

This API returns metadata, release versions, publisher information, and Python dependencies for a ComfyUI custom node pack. It requires either a registry node ID or a full registry.comfy.org URL to look up the node.

### Use cases

- Checking Python dependencies required by a custom node pack prior to installation.
- Verifying the latest published version and deprecation status of a ComfyUI extension.
- Tracking community adoption via total download counts and GitHub star metrics.
- Retrieving the official source repository and publisher details for security audits.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/comfy/get-node" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"node_id": "comfyui-manager"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `node_id` | string | No | Registry node identifier (for example, 'comfyui-manager'). |
| `url` | string | No | ComfyUI Registry node URL (for example, 'https://registry.comfy.org/nodes/comfyui-manager'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "created_at": "2024-05-22T16:15:14.222041Z",
  "dependencies": [
    "GitPython"
  ],
  "description": "ComfyUI-Manager provides features to install and manage custom nodes for ComfyUI, as well as various functionalities to assist with ComfyUI.",
  "downloads": 15172,
  "github_stars": 17179,
  "id": "comfyui-manager",
  "latest_version": "3.0.1",
  "latest_version_created_at": "2024-11-16T08:05:09.428686Z",
  "latest_version_deprecated": false,
  "license": "{\"file\": \"LICENSE.txt\"}",
  "name": "ComfyUI-Manager",
  "publisher_id": "drltdata",
  "publisher_name": "Dr.Lt.Data",
  "registry_url": "https://registry.comfy.org/nodes/comfyui-manager",
  "repository": "https://github.com/ltdrdata/ComfyUI-Manager",
  "tags": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique registry identifier for the node pack. |
| `name` | Display name of the custom node pack. |
| `dependencies[]` | Python dependency package name, which may include version constraints. |
| `latest_version` | Version string of the most recent release. |
| `latest_version_deprecated` | Boolean flag indicating whether the latest version has been marked deprecated. |
| `downloads` | Total number of downloads recorded on the registry. |
| `github_stars` | Total number of GitHub stars for the linked repository. |
| `publisher_name` | Display name of the publisher account. |
| `repository` | Web URL pointing to the source code repository. |
| `created_at` | ISO 8601 timestamp representing when the node pack entry was created. |

### Notes

- You can identify the node pack by providing either the `node_id` or the full `url` parameter.
- The `dependencies` array returns package names and specific version pins needed by the node's Python environment.
- To find node IDs by keyword or browse all available packages, use [comfy/search-nodes](search-nodes.md) or [comfy/list-nodes](list-nodes.md).
- Data comes from ComfyUI Registry & Documentation and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/comfy/get-node.json`](../../../catalog/models/comfy/get-node.json) · Store page: https://www.sandbase.ai/model/comfy/get-node
