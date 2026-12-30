# Can I use Search Features API: pricing, parameters and code examples

`caniuse/search-features` · data API · Can I use · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/can-i-use.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=caniuse%2Fsearch-features#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find Can I use feature IDs matching a CSS, HTML, or JavaScript feature query before calling get_feature.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=caniuse%2Fsearch-features#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=caniuse%2Fsearch-features#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "caniuse/search-features", "query": "grid"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('caniuse/search-features', {'query': 'grid'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("caniuse/search-features", {
  "query": "grid"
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
	result, err := c.Run(ctx, "caniuse/search-features", sandbase.Params{
		"query": "grid",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/caniuse/search-features` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum feature IDs to return (1 to 200, default 50).  |
| `query` | string | yes | Free-text feature search query (e.g. grid, popover, webgpu).  |
| `status` | string |  | Optional W3C/spec status filter (e.g. rec, pr, cr, wd, ls, other).  |
| `baseline` | string |  | Optional Baseline filter (high, low, false).  |
| `category` | string |  | Optional category filter (e.g. CSS, HTML5, JS, JS API, SVG, Other).  |

## Details

The Can I use Search Features API searches the Can I use database for web platform feature identifiers matching a text query. It accepts a free-text search string alongside optional filters for specification status, web technology category, Baseline support level, and result limits. The endpoint returns an array of matching feature identifier strings along with the total match count.

### Use cases

- Look up valid Can I use feature IDs for CSS properties like grid or flexbox before calling detail endpoints.
- Filter web platform features by specification status such as Recommendation (rec) or Working Draft (wd).
- Search for JavaScript APIs that meet Baseline high or low browser interoperability thresholds.
- Populate developer search inputs with matching HTML, CSS, or SVG feature identifier suggestions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/caniuse/search-features" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "grid"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `baseline` | string | No | Optional Baseline filter (high, low, false). |
| `category` | string | No | Optional category filter (e.g. CSS, HTML5, JS, JS API, SVG, Other). |
| `limit` | number | No | Maximum feature IDs to return (1 to 200, default 50). |
| `query` | string | Yes | Free-text feature search query (e.g. grid, popover, webgpu). |
| `status` | string | No | Optional W3C/spec status filter (e.g. rec, pr, cr, wd, ls, other). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "feature_ids": [
    "css-grid"
  ],
  "query": "grid",
  "total_matches": 50
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feature_ids` | Array of strings containing Can I use feature identifiers matching the search query. |
| `feature_ids[]` | Individual feature identifier string, such as 'css-grid', used to look up detailed browser support data. |
| `query` | The search keyword string evaluated for this request. |
| `total_matches` | Total integer count of features matching the query and active filters across the database. |

### Notes

- The `limit` parameter accepts an integer between 1 and 200 and defaults to 50 returned feature IDs.
- Optional query filters include `category` (e.g. CSS, HTML5, JS, JS API, SVG, Other), `status` (e.g. rec, pr, cr, wd, ls, other), and `baseline` (high, low, false).
- Pass returned identifiers from `feature_ids` into [caniuse/get-feature](get-feature.md) to inspect browser support tables and version compatibility.
- Data comes from Can I use and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/caniuse/search-features.json`](../../../catalog/models/caniuse/search-features.json) · Store page: https://www.sandbase.ai/model/caniuse/search-features
