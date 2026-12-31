# Three.js Docs & Examples Reference Search API: pricing, parameters and code examples

`threejs/search-docs` · data API · Three.js Docs & Examples · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/three-js-docs-examples.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=threejs%2Fsearch-docs#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Finding Three.js classes, properties, or methods before fetching a full API reference page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=threejs%2Fsearch-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=threejs%2Fsearch-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "threejs/search-docs", "query": "WebGLRenderer"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('threejs/search-docs', {'query': 'WebGLRenderer'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("threejs/search-docs", {
  "query": "WebGLRenderer"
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
	result, err := c.Run(ctx, "threejs/search-docs", sandbase.Params{
		"query": "WebGLRenderer",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/threejs/search-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kind` | string |  | Optional symbol kind filter (e.g. class, member, function, typedef).  |
| `limit` | number |  | Maximum results to return (default 20).  |
| `query` | string | yes | Substring to match against symbol titles (e.g. WebGLRenderer, PerspectiveCamera, OrbitControls).  |
| `category` | string |  | Optional Three.js docs category filter.  |

## Details

This API queries the Three.js documentation index and returns matching symbols, their structural kinds, parent page identifiers, and direct URLs. It accepts a search query string along with optional filters for category, symbol kind, and result limits.

### Use cases

- Locating documentation URLs for specific Three.js classes, methods, or properties.
- Resolving a symbol name to its parent documentation page before retrieving full reference details.
- Restricting API searches to specific symbol types such as classes, functions, or typedefs.
- Filtering search results to specific documentation sections such as Core or Addons.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/threejs/search-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "WebGLRenderer"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional Three.js docs category filter. |
| `kind` | string | No | Optional symbol kind filter (e.g. class, member, function, typedef). |
| `limit` | number | No | Maximum results to return (default 20). |
| `query` | string | Yes | Substring to match against symbol titles (e.g. WebGLRenderer, PerspectiveCamera, OrbitControls). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "items": [
    {
      "category": "Core",
      "kind": "class",
      "page": "WebGLRenderer",
      "title": "WebGLRenderer",
      "url": "https://threejs.org/docs/pages/WebGLRenderer.html"
    }
  ],
  "query": "WebGLRenderer",
  "source_url": "https://threejs.org/docs/search.json",
  "total": 71
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of search result items returned in the current response. |
| `items` | List of matching symbol entries found in the documentation index. |
| `items[].category` | Documentation section the symbol belongs to, such as Core or Addons. |
| `items[].kind` | Type classification of the symbol, such as class, member, function, or typedef. |
| `items[].page` | Identifier of the documentation page that documents this symbol. |
| `items[].title` | Full display name of the symbol, with member properties delineated by a hash symbol. |
| `items[].url` | Direct HTTPS URL to the symbol or anchor on the official Three.js documentation site. |
| `total` | Total count of matching symbols found across the index for the given criteria. |

### Notes

- The default response size is 20 results, which can be adjusted with the `limit` parameter.
- Search results can be constrained by `kind` (e.g., class, member, function, typedef) or by documentation `category` (e.g., Core).
- Pass the returned `items[].page` value into [threejs/get-doc-page](get-doc-page.md) to fetch the full documentation content for that entry.
- Data comes from Three.js Docs & Examples and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/threejs/search-docs.json`](../../../catalog/models/threejs/search-docs.json) · Store page: https://www.sandbase.ai/model/threejs/search-docs
