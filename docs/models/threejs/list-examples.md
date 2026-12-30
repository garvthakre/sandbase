# Three.js Docs & Examples List Examples API: pricing, parameters and code examples

`threejs/list-examples` · data API · Three.js Docs & Examples · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/three-js-docs-examples.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=threejs%2Flist-examples#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Finding live Three.js example scenes and demo HTML URLs for a specific feature or technique.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=threejs%2Flist-examples#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=threejs%2Flist-examples#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "threejs/list-examples"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('threejs/list-examples', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("threejs/list-examples", {});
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
	result, err := c.Run(ctx, "threejs/list-examples", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/threejs/list-examples` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum examples to return (default 25).  |
| `query` | string |  | Optional keyword filter on example ID or category (e.g. camera, shadow, instancing).  |
| `category` | string |  | Optional category substring filter (e.g. webgl, webgpu, webxr, physics, css3d).  |

## Details

This API returns a list of interactive Three.js example scenes with URLs to their standalone demos and catalog browser pages. It accepts optional filter parameters for category, keyword query, and result count limit.

### Use cases

- Locating WebGPU or WebGL demo scenes for specific features like shadows, post-processing, or instancing.
- Retrieving direct URLs to standalone HTML demo files to inspect sample implementation code.
- Building a searchable directory of official Three.js examples inside a developer dashboard.
- Filtering for WebXR, physics, or CSS3D examples to use as reference implementations during project setup.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/threejs/list-examples" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional category substring filter (e.g. webgl, webgpu, webxr, physics, css3d). |
| `limit` | number | No | Maximum examples to return (default 25). |
| `query` | string | No | Optional keyword filter on example ID or category (e.g. camera, shadow, instancing). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "items": [
    {
      "category": "css2d",
      "demo_url": "https://threejs.org/examples/css2d_label.html",
      "id": "css2d_label",
      "url": "https://threejs.org/examples/#css2d_label"
    }
  ],
  "source_url": "https://threejs.org/examples/files.json",
  "total": 618
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of example items returned in the current response. |
| `total` | The total number of examples matching the query criteria across the entire catalog. |
| `source_url` | The URL of the source JSON index file providing the example catalog data. |
| `items[]` | The list of example objects returned for the query. |
| `items[].id` | The unique identifier string of the example. |
| `items[].category` | The category classification of the example, such as 'css2d', 'css3d', 'webgl', or 'webgpu'. |
| `items[].demo_url` | The direct URL to the standalone HTML file that runs the demo scene. |
| `items[].url` | The URL to the example viewed within the Three.js example catalog frame. |

### Notes

- The `limit` parameter defaults to 25 if not provided in the request.
- The `category` and `query` parameters perform substring matching against example identifiers and categories.
- To look up documentation for Three.js classes and methods used in these examples, use [threejs/search-docs](search-docs.md).
- Data comes from Three.js Docs & Examples and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/threejs/list-examples.json`](../../../catalog/models/threejs/list-examples.json) · Store page: https://www.sandbase.ai/model/threejs/list-examples
