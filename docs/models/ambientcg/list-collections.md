# ambientCG CC0 materials, HDRIs List Collections API: pricing, parameters and code examples

`ambientcg/list-collections` · data API · ambientCG CC0 materials, HDRIs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ambientcg-cc0-materials-hdris.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ambientcg%2Flist-collections#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding themed sets of matching assets for one scene.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ambientcg%2Flist-collections#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ambientcg%2Flist-collections#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ambientcg/list-collections"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ambientcg/list-collections', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ambientcg/list-collections", {});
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
	result, err := c.Run(ctx, "ambientcg/list-collections", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ambientcg/list-collections` with the body above minus `model`.

## Details

This endpoint returns a list of curated asset collections available on ambientCG, along with their asset counts and identifiers. It requires no input parameters in the request body.

### Use cases

- Populate a dropdown or browsing menu of themed asset collections in a 3D modeling tool.
- Retrieve collection identifiers to pass into the asset search endpoint for scene-specific textures.
- Display the number of available assets per collection in a content management UI.
- Select a specific theme, such as an industrial facility or glowing skies, to download a cohesive set of materials.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ambientcg/list-collections" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "collections": [
    {
      "asset_count": 5,
      "id": "bcon25",
      "title": "Blender Conference 2025"
    }
  ],
  "count": 15,
  "observed_at_ms": 1798475627971,
  "source_url": "https://ambientcg.com/api/v3/collections"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `collections` | List of available curated asset collections. |
| `collections[].asset_count` | The total number of assets contained within the collection as an integer. |
| `collections[].id` | The unique slug identifier for the collection, used for filtering in search queries. |
| `collections[].title` | The human-readable display name of the collection. |
| `count` | The total number of collections returned in the response as an integer. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the collection data was captured. |
| `source_url` | The upstream ambientCG API URL used to retrieve the collection data. |

### Notes

- The endpoint takes no query or body parameters and returns all collections in a single response.
- Use the values from `collections[].id` to filter assets using the [ambientcg/search-assets](search-assets.md) endpoint.
- To browse assets by broad technical groupings instead of curated themes, use [ambientcg/list-categories](list-categories.md).
- Data comes from ambientCG CC0 materials, HDRIs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ambientcg/list-collections.json`](../../../catalog/models/ambientcg/list-collections.json) · Store page: https://www.sandbase.ai/model/ambientcg/list-collections
