# MakerWorld Category Directory API: pricing, parameters and code examples

`makerworld/list-category` · data API · MakerWorld · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/makerworld.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=makerworld%2Flist-category#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For discovery without a keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=makerworld%2Flist-category#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=makerworld%2Flist-category#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "makerworld/list-category", "nav_key": "category_400"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('makerworld/list-category', {'nav_key': 'category_400'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("makerworld/list-category", {
  "nav_key": "category_400"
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
	result, err := c.Run(ctx, "makerworld/list-category", sandbase.Params{
		"nav_key": "category_400",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/makerworld/list-category` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `seed` | number |  | Paging seed; 0 for the first page, then next_seed.  |
| `limit` | number |  | Limit.  |
| `nav_key` | string | yes | Trending, LaserCut or category_{id} (see when_to_use). Pattern: ^[A-Za-z0-9_]{1,40}$.  |

## Details

This API retrieves design cards from MakerWorld home categories or discovery feeds using the platform's native ranking. It requires a feed or category key (`nav_key`) such as `Trending` or `category_400`, with optional pagination controls.

### Use cases

- Populate home feed displays with trending or category-specific 3D printable designs.
- Track engagement metrics like downloads, prints, and likes for top-ranking models in specific niches.
- Discover popular creators and their recent models within defined categories like Household or Toys & Games.
- Build category-browsing interfaces without requiring user keyword searches.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/makerworld/list-category" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"nav_key": "category_400"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `nav_key` | string | Yes | Trending, LaserCut or category_{id} (see when_to_use). Pattern: ^[A-Za-z0-9_]{1,40}$. |
| `seed` | number | No | Paging seed; 0 for the first page, then next_seed. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "has_more": true,
  "limit": 20,
  "nav_key": "category_400",
  "next_seed": 20,
  "observed_at_ms": 1798333156246,
  "results": [
    {
      "boost_count": 166,
      "collection_count": 15678,
      "comment_count": 98,
      "contest": null,
      "cover": "https://makerworld.bblmw.com/makerworld/model/US6cfc90cce13f85/design/031b2616d85e9256.png",
      "created_at": "2026-12-11T17:38:04Z",
      "creator": {
        "avatar": "https://public-cdn.bblmw.com/avatar/66849936/2025-03-11_ba99d8d6d23938.png",
        "certificated": true,
        "handle": "Mad_Power",
        "name": "Mad power",
        "uid": 66849936,
        "url": "https://makerworld.com/en/@Mad_Power"
      },
      "design_type": 0,
      "download_count": 14684,
      "id": 3796027,
      "is_exclusive": true,
      "is_printable": true,
      "is_staff_picked": false,
      "license": "Standard Digital File License",
      "like_count": 5140,
      "nsfw": false,
      "print_count": 9362,
      "slug": "bubblegum-ps5-controller-stand",
      "tags": [
        "controller"
      ],
      "title": "Bubblegum PS5 Controller Stand",
      "url": "https://makerworld.com/en/models/3796027-bubblegum-ps5-controller-stand"
    }
  ],
  "seed": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `has_more` | Boolean indicating whether additional pages of design cards are available. |
| `next_seed` | Numeric offset seed to pass into the next request's `seed` parameter for pagination. |
| `results[].id` | Unique integer identifier for the model design. |
| `results[].title` | Display title of the design. |
| `results[].cover` | URL pointing to the primary preview image of the design card. |
| `results[].creator.handle` | Username handle of the model's creator. |
| `results[].download_count` | Total count of times the design files have been downloaded. |
| `results[].print_count` | Total count of recorded prints for the design. |
| `results[].tags` | Array of keyword strings assigned to the model. |
| `results[].is_exclusive` | Boolean flag indicating if the model is exclusively hosted on MakerWorld. |

### Notes

- Set `nav_key` to `Trending`, `LaserCut`, or a category identifier such as `category_100` (Art) through `category_2000` (Generative 3D Model).
- Paginate by setting `seed` to 0 on the initial call and passing the returned `next_seed` value into subsequent requests until `has_more` is false.
- To retrieve full specifications, descriptions, and file details for a listed design, pass `results[].id` to [makerworld/get-model](get-model.md).
- If keyword-based filtering is needed rather than curated feed browsing, use [makerworld/search-models](search-models.md).
- Data comes from MakerWorld and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/makerworld/list-category.json`](../../../catalog/models/makerworld/list-category.json) · Store page: https://www.sandbase.ai/model/makerworld/list-category
