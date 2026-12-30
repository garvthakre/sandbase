# ambientCG CC0 materials, HDRIs List Categories API: pricing, parameters and code examples

`ambientcg/list-categories` · data API · ambientCG CC0 materials, HDRIs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ambientcg-cc0-materials-hdris.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ambientcg%2Flist-categories#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browsing what ambientCG has, or finding the category id to filter search_assets by.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ambientcg%2Flist-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ambientcg%2Flist-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ambientcg/list-categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ambientcg/list-categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ambientcg/list-categories", {});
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
	result, err := c.Run(ctx, "ambientcg/list-categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ambientcg/list-categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `type` | string |  | Only categories of this asset type.  |

## Details

This API returns the full catalog of asset categories available on ambientCG, along with their display titles, asset types, and total asset counts. It accepts an optional asset type filter to limit results to specific categories such as materials or HDRIs. The returned category IDs can be used to filter asset discovery queries.

### Use cases

- Populating category selection dropdowns in 3D modeling tools or asset browsers.
- Retrieving valid category IDs to filter queries in asset search endpoints.
- Displaying available asset counts grouped by category and material type.
- Auditing the taxonomy of available ambientCG materials and environment maps.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ambientcg/list-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `type` | string | No | Only categories of this asset type. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "asset_count": 164,
      "id": "Tiles",
      "title": "Tiles",
      "type": "material"
    }
  ],
  "count": 224,
  "observed_at_ms": 1798475628028,
  "source_url": "https://ambientcg.com/api/v3/categories"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories` | List of category objects matching the query. |
| `categories[].asset_count` | Total number of assets cataloged under this category. |
| `categories[].id` | Unique string identifier for the category, used as a search filter value. |
| `categories[].title` | Human-readable display title for the category. |
| `categories[].type` | Asset type classification for the category, such as material or hdri. |
| `count` | Total number of category entries returned in the categories array. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the category data was recorded. |
| `source_url` | Origin URL used to retrieve the category definitions. |

### Notes

- Provide the optional `type` parameter (such as `material` or `hdri`) to restrict results to a specific asset type.
- Category values from `categories[].id` can be passed directly as category filters into [ambientcg/search-assets](search-assets.md).
- Results are returned in a single unpaginated list.
- Data comes from ambientCG CC0 materials, HDRIs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ambientcg/list-categories.json`](../../../catalog/models/ambientcg/list-categories.json) · Store page: https://www.sandbase.ai/model/ambientcg/list-categories
