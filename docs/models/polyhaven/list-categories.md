# Poly Haven Asset Categories API: pricing, parameters and code examples

`polyhaven/list-categories` · data API · Poly Haven · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/poly-haven.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=polyhaven%2Flist-categories#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pick a valid category for search_assets, or see how the library is organised.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=polyhaven%2Flist-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=polyhaven%2Flist-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "polyhaven/list-categories", "type": "hdris"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('polyhaven/list-categories', {'type': 'hdris'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("polyhaven/list-categories", {
  "type": "hdris"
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
	result, err := c.Run(ctx, "polyhaven/list-categories", sandbase.Params{
		"type": "hdris",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/polyhaven/list-categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `type` | string | yes | Asset type.  |
| `levels` | number |  | Levels below the top (or below parent) to include; default 2.  |
| `parent` | string |  | Slug path of a category to list the subcategories of, e.g. wood or furniture.  |

## Details

This API returns the taxonomy tree and legacy category list for a specified Poly Haven asset type, such as HDRIs, textures, or models. It provides category names, descriptions, hierarchy depths, parent relationships, and subcategory counts. Requests require an asset type and can optionally be filtered by parent category slug or hierarchy depth.

### Use cases

- Discover valid category slugs to use when filtering assets in the search API.
- Build multi-level navigation menus for 3D models, HDRIs, or textures.
- Retrieve descriptions and hierarchy metadata for specific subcategories under a given parent.
- Display legacy flat categories alongside their total asset counts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/polyhaven/list-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"type": "hdris"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `levels` | number | No | Levels below the top (or below parent) to include; default 2. |
| `parent` | string | No | Slug path of a category to list the subcategories of, e.g. wood or furniture. |
| `type` | string | Yes | Asset type. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "child_count": 3,
      "depth": 1,
      "description": "Derelict, abandoned or ruined sites of any origin.",
      "name": "Abandoned & Ruins",
      "parent": null,
      "path": "Abandoned & Ruins",
      "slug_path": "abandoned-ruins"
    }
  ],
  "count": 53,
  "legacy_categories": [
    {
      "count": 909,
      "name": "natural light"
    }
  ],
  "levels": 2,
  "observed_at_ms": 1798475631137,
  "parent": null,
  "source_urls": [
    "https://api.polyhaven.com/taxonomy"
  ],
  "total_assets": 1088,
  "type": "hdris"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[].name` | Human-readable display name of the category node. |
| `categories[].slug_path` | URL-friendly path of the category used as an identifier in searches and parent queries. |
| `categories[].depth` | Depth level of the category in the hierarchy tree, starting at 1 for top-level nodes. |
| `categories[].parent` | Slug path of the immediate parent category, or null if the category is at the root level. |
| `categories[].child_count` | Number of direct subcategories beneath this category node. |
| `count` | Total number of category nodes returned in the current response. |
| `legacy_categories[].name` | Name of an older flat tag or category. |
| `legacy_categories[].count` | Total number of assets associated with the legacy category. |
| `total_assets` | Total number of assets available in the library for the requested asset type. |
| `type` | The asset type queried, such as "hdris", "textures", or "models". |

### Notes

- By default, the response returns taxonomy nodes up to 2 levels deep unless overridden by the 'levels' parameter.
- Set the 'parent' parameter to a category slug path like 'abandoned-ruins' to list only subcategories within that branch.
- Slugs extracted from 'categories[].slug_path' can be passed as category filters into [polyhaven/search-assets](search-assets.md).
- Data comes from Poly Haven and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/polyhaven/list-categories.json`](../../../catalog/models/polyhaven/list-categories.json) · Store page: https://www.sandbase.ai/model/polyhaven/list-categories
