# Printables Model Catalog API: pricing, parameters and code examples

`printables/list-models` · data API · Printables · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/printables.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=printables%2Flist-models#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for charts and browsing rather than keyword search: category_id from list_categories or a model card, user_id from a maker or model card, or neither for the global list.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=printables%2Flist-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=printables%2Flist-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "printables/list-models"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('printables/list-models', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("printables/list-models", {});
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
	result, err := c.Run(ctx, "printables/list-models", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/printables/list-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Page size (1-50).  |
| `cursor` | string |  | next_cursor from the previous page, with the same filters and ordering.  |
| `user_id` | string |  | Maker's user id (for example 62112). Mutually exclusive with category_id. Pattern: ^[0-9]{1,12}$.  |
| `ordering` | string |  | Site ordering key; a leading minus means descending. Must stay the same across pages of one listing.  |
| `category_id` | string |  | Category id (for example 44 = Home Decor). Mutually exclusive with user_id. Pattern: ^[0-9]{1,12}$.  |

## Details

This API retrieves a paginated feed of 3D models from the Printables catalogue. It allows browsing globally, filtering by a specific category, or filtering by a maker's profile, sorted by metrics such as likes or publication dates. Requests take optional category or user IDs, page size limits, an ordering key, and a cursor for pagination.

### Use cases

- Building top-rated or trending leaderboards for 3D printable designs.
- Displaying all models published by a specific maker within a portfolio view.
- Browsing models filtered by category hierarchies such as home decor or tools.
- Tracking engagement metrics like downloads, likes, and makes across the platform.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/printables/list-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_id` | string | No | Category id (for example 44 = Home Decor). Mutually exclusive with user_id. Pattern: ^[0-9]{1,12}$. |
| `cursor` | string | No | next_cursor from the previous page, with the same filters and ordering. |
| `limit` | number | No | Page size (1-50). |
| `ordering` | string | No | Site ordering key; a leading minus means descending. Must stay the same across pages of one listing. |
| `user_id` | string | No | Maker's user id (for example 62112). Mutually exclusive with category_id. Pattern: ^[0-9]{1,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "count": 20,
  "limit": 20,
  "maker": null,
  "models": [
    {
      "category": {
        "id": "45",
        "name": "Other House Equipment"
      },
      "comment_count": 3633,
      "date_published": "2023-08-12T17:12:11.088131+00:00",
      "download_count": 290053,
      "files_count": 67,
      "first_published": "2022-03-20T11:57:49.611131+00:00",
      "has_model": true,
      "id": "152592",
      "image": {
        "height": 2016,
        "url": "https://media.printables.com/media/prints/152592/images/1442410_b64ad22a-1849-42fe-b6ad-f3227f4bb652/resize_img_5848.jpg",
        "width": 1512
      },
      "likes_count": 63274,
      "maker": {
        "avatar_url": "https://media.printables.com/media/auth/avatars/9a/9a4ad211-6120-4b93-80bb-14e79dea3fcc.jpg",
        "handle": "RostaP",
        "id": "84389",
        "url": "https://www.printables.com/@RostaP",
        "username": "RostaP"
      },
      "makes_count": 2550,
      "name": "Honeycomb storage wall",
      "nsfw": false,
      "premium": false,
      "price": null,
      "rating_avg": 4.9279580153,
      "rating_count": 2096,
      "slug": "honeycomb-storage-wall",
      "summary": "Wall for attaching hooks and holders for your tools. You will create the wall according to your own idea.",
      "url": "https://www.printables.com/model/152592-honeycomb-storage-wall"
    }
  ],
  "next_cursor": "WzIwNjg1LCA1NjQyNjJd",
  "observed_at_ms": 1798474066071,
  "ordering": "-likes_count",
  "scope": "all"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `next_cursor` | An opaque string token used to fetch the subsequent page of results. |
| `ordering` | The active sort key applied to the query, prefixed with a minus sign for descending order. |
| `models[].id` | The unique numerical identifier of the model as a string. |
| `models[].name` | The title or display name of the 3D model. |
| `models[].maker.id` | The unique numerical user ID of the model's creator as a string. |
| `models[].category.name` | The name of the category to which the model belongs. |
| `models[].download_count` | The total number of times files for the model have been downloaded. |
| `models[].rating_avg` | The average review score of the model on a scale up to 5.0. |
| `models[].date_published` | The ISO 8601 UTC timestamp indicating when the model was most recently published or updated. |

### Notes

- The parameters `category_id` and `user_id` are mutually exclusive; provide one or omit both for global browsing.
- Use `next_cursor` from the response as the `cursor` parameter in subsequent requests while keeping the `ordering` and filters identical.
- To search by text queries rather than browse feeds, use [printables/search-models](search-models.md), or discover valid category IDs using [printables/list-categories](list-categories.md).
- Data comes from Printables and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/printables/list-models.json`](../../../catalog/models/printables/list-models.json) · Store page: https://www.sandbase.ai/model/printables/list-models
