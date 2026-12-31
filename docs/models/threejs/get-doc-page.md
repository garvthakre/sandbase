# Three.js Docs & Examples Class Reference API: pricing, parameters and code examples

`threejs/get-doc-page` · data API · Three.js Docs & Examples · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/three-js-docs-examples.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=threejs%2Fget-doc-page#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading the exact constructor signature, properties, and methods of a Three.js class.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=threejs%2Fget-doc-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=threejs%2Fget-doc-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "threejs/get-doc-page", "page": "WebGLRenderer"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('threejs/get-doc-page', {'page': 'WebGLRenderer'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("threejs/get-doc-page", {
  "page": "WebGLRenderer"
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
	result, err := c.Run(ctx, "threejs/get-doc-page", sandbase.Params{
		"page": "WebGLRenderer",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/threejs/get-doc-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | string | yes | Three.js class or page name (e.g. WebGLRenderer, BoxGeometry, OrbitControls).  |

## Details

This API retrieves parsed documentation for a specific Three.js class or topic page. It requires a single `page` identifier string and returns structured details including constructor signatures, member properties, method declarations, and source links.

### Use cases

- Look up exact constructor signatures and option object types for Three.js classes.
- Retrieve the full list of methods and argument signatures to build editor autocomplete or code assist tools.
- Inspect class properties and their data types to verify available configuration options.
- Fetch direct links to class implementations on the official Three.js GitHub repository.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/threejs/get-doc-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"page": "WebGLRenderer"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | string | Yes | Three.js class or page name (e.g. WebGLRenderer, BoxGeometry, OrbitControls). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "constructor": "new WebGLRenderer( parameters : WebGLRenderer~Options )",
  "description": "This renderer uses WebGL 2 to display scenes. WebGL 1 is not supported since r163.",
  "github_source_url": "https://github.com/mrdoob/three.js/blob/master/src/renderers/WebGLRenderer.js",
  "methods": [
    ".clear( color : boolean, depth : boolean, stencil : boolean )"
  ],
  "methods_count": 45,
  "page": "WebGLRenderer",
  "properties": [
    ".autoClear : boolean"
  ],
  "properties_count": 29,
  "source_url": "https://threejs.org/docs/pages/WebGLRenderer.html",
  "title": "WebGLRenderer"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `constructor` | The constructor declaration string, including parameter names and types. |
| `description` | A summary describing the purpose and usage constraints of the class. |
| `github_source_url` | Direct URL to the underlying JavaScript implementation file on GitHub. |
| `methods[]` | List of method signature strings including argument names and expected types. |
| `methods_count` | Total integer count of documented methods for the class. |
| `properties[]` | List of class member property declarations showing property names and data types. |
| `properties_count` | Total integer count of documented properties for the class. |
| `source_url` | Direct URL to the original HTML reference page on threejs.org. |
| `title` | The name of the documented class or interface. |

### Notes

- Provide the exact class or interface name in the `page` parameter, such as `WebGLRenderer`, `BoxGeometry`, or `OrbitControls`.
- If you do not know the exact class name, use [threejs/search-docs](search-docs.md) to find matching documentation pages.
- Method and property strings retain the documentation's native type annotations separated by colons.
- Data comes from Three.js Docs & Examples and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/threejs/get-doc-page.json`](../../../catalog/models/threejs/get-doc-page.json) · Store page: https://www.sandbase.ai/model/threejs/get-doc-page
