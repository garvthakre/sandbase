# Three.js Docs & Examples Manual Guides API: pricing, parameters and code examples

`threejs/list-manual` · data API · Three.js Docs & Examples · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/three-js-docs-examples.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=threejs%2Flist-manual#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Discovering official Three.js conceptual guides and tutorials.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=threejs%2Flist-manual#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=threejs%2Flist-manual#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "threejs/list-manual"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('threejs/list-manual', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("threejs/list-manual", {});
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
	result, err := c.Run(ctx, "threejs/list-manual", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/threejs/list-manual` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum guides to return (default 25).  |
| `query` | string |  | Optional keyword filter on guide title, slug, or section.  |
| `section` | string |  | Optional section substring filter (e.g. Getting Started, WebGPU, Optimization).  |

## Details

This API returns a list of official Three.js manual guides, including page titles, category sections, slugs, and documentation URLs. It accepts optional filters to narrow results by keyword query or section name, as well as a result limit. All query parameters are optional.

### Use cases

- Indexing Three.js manual guides and tutorials into an internal developer portal.
- Finding official conceptual guides related to specific topics like WebGPU, WebXR, or optimization.
- Generating dynamic in-editor documentation menus linking directly to Three.js fundamentals.
- Displaying curated reading lists for onboarding developers to 3D rendering concepts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/threejs/list-manual" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum guides to return (default 25). |
| `query` | string | No | Optional keyword filter on guide title, slug, or section. |
| `section` | string | No | Optional section substring filter (e.g. Getting Started, WebGPU, Optimization). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "items": [
    {
      "section": "Basics",
      "slug": "fundamentals",
      "title": "Fundamentals",
      "url": "https://threejs.org/manual/#en/fundamentals"
    }
  ],
  "source_url": "https://threejs.org/manual/list.json",
  "total": 64
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of manual guide records returned in the current response. |
| `items[]` | An array of manual guide objects matching the request criteria. |
| `items[].section` | The category or topic group that the guide belongs to, such as Basics. |
| `items[].slug` | The URL slug identifier for the guide page. |
| `items[].title` | The human-readable title of the manual guide. |
| `items[].url` | The full HTTPS URL pointing to the official Three.js manual page. |
| `source_url` | The URL pointing to the source manual listing index. |
| `total` | The total count of guides available matching the provided filter criteria. |

### Notes

- The default limit is 25 items, which can be adjusted using the `limit` parameter.
- The `query` parameter matches against guide titles, slugs, and sections, whereas `section` performs a substring match only on the section name.
- To search the API class references instead of manual guides, use [threejs/search-docs](search-docs.md).
- To view code examples rather than conceptual guides, use [threejs/list-examples](list-examples.md).
- Data comes from Three.js Docs & Examples and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/threejs/list-manual.json`](../../../catalog/models/threejs/list-manual.json) · Store page: https://www.sandbase.ai/model/threejs/list-manual
