# OpenGameArt.org List Collections API: pricing, parameters and code examples

`opengameart/list-collections` · data API · OpenGameArt.org · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/opengameart-org.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=opengameart%2Flist-collections#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To discover curated packs of related assets; follow with get_collection.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=opengameart%2Flist-collections#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=opengameart%2Flist-collections#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "opengameart/list-collections"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('opengameart/list-collections', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("opengameart/list-collections", {});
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
	result, err := c.Run(ctx, "opengameart/list-collections", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/opengameart/list-collections` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `sort` | string |  | Sort.  |
| `order` | string |  | Order.  |

## Details

This API returns paginated listings of public art collections from OpenGameArt.org, including collection titles, URL slugs, item totals, favorites counts, and collector profile information. It accepts optional parameters to paginate results and sort by criteria such as favorites, item count, or update time.

### Use cases

- Discover community-curated packs of themed assets such as fantasy audio tracks or RPG tilesets.
- Rank popular collections by favorite counts to identify the highest-rated asset compilations.
- Obtain collection slugs needed to query individual collection item manifests.
- Browse collections by asset volume to locate large bundles of related game art.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/opengameart/list-collections" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `order` | string | No | Order. |
| `page` | number | No | Page. |
| `sort` | string | No | Sort. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "collector": {
        "display_name": "Nehmulos",
        "url": "https://opengameart.org/users/nehmulos",
        "username": "nehmulos"
      },
      "favorites_count": 573,
      "item_count": 14,
      "slug": "epic-fantasy-music",
      "title": "Epic fantasy music",
      "updated_relative": "12 years 9 months ago",
      "url": "https://opengameart.org/content/epic-fantasy-music"
    }
  ],
  "next_page": 1,
  "observed_at_ms": 1798475619334,
  "page": 0,
  "source_url": "https://opengameart.org/collections?order=count&sort=desc"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].title` | Title of the curated art collection. |
| `items[].slug` | URL-safe identifier for the collection, used to look up its contents. |
| `items[].favorites_count` | Total number of users who have favorited the collection. |
| `items[].item_count` | Total number of art assets contained in the collection. |
| `items[].updated_relative` | Relative time elapsed since the collection was last modified. |
| `items[].collector.username` | Username of the user who created and maintains the collection. |
| `items[].collector.display_name` | Display name of the user who maintains the collection. |
| `items[].url` | Direct URL to the collection page on OpenGameArt.org. |
| `next_page` | Zero-indexed integer for the next page of results. |
| `observed_at_ms` | Unix timestamp in milliseconds when the collection list was retrieved. |

### Notes

- Pagination is zero-indexed via the `page` parameter and yields up to 50 collections per page.
- Sorting is configured using `order` (such as `favorites` or `count`) and `sort` (`asc` or `desc`).
- Pass an entry's `slug` into [opengameart/get-collection](get-collection.md) to view all individual assets stored inside that collection.
- Data comes from OpenGameArt.org and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/opengameart/list-collections.json`](../../../catalog/models/opengameart/list-collections.json) · Store page: https://www.sandbase.ai/model/opengameart/list-collections
