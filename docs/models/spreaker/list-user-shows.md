# Spreaker List User Shows API: pricing, parameters and code examples

`spreaker/list-user-shows` · data API · Spreaker · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/spreaker.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=spreaker%2Flist-user-shows#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Enumerate a network's or author's podcasts after get_user.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=spreaker%2Flist-user-shows#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=spreaker%2Flist-user-shows#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "spreaker/list-user-shows", "user_id": 17859931}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('spreaker/list-user-shows', {'user_id': 17859931})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("spreaker/list-user-shows", {
  "user_id": 17859931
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
	result, err := c.Run(ctx, "spreaker/list-user-shows", sandbase.Params{
		"user_id": 17859931,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/spreaker/list-user-shows` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A www.spreaker.com/user/{slug}--{user_id} URL (the id after the final `--` is used).  |
| `limit` | number |  | Page size, 1-100 (Spreaker caps pages at 100). Default 20.  |
| `cursor` | string |  | Opaque continuation from a previous page's next_cursor (offset-based on this endpoint). Pattern: ^offset:[0-9]{1,9}$.  |
| `user_id` | number |  | Spreaker user id.  |

## Details

This endpoint returns a paginated list of podcast shows published by a specific Spreaker user account, including descriptive metadata, language settings, and categorization. Requests require either a numerical `user_id` or a Spreaker user profile `url` containing the user ID.

### Use cases

- Enumerate all podcast shows owned by an author discovered through [spreaker/get-user](get-user.md).
- Collect show identifiers to query episode listings with [spreaker/list-show-episodes](list-show-episodes.md).
- Audit a creator's catalog for explicit content flags and AI-generated metadata disclosures.
- Track show update activity across a creator's network using recent episode publication timestamps.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/spreaker/list-user-shows" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"user_id": 17859931}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Opaque continuation from a previous page's next_cursor (offset-based on this endpoint). Pattern: ^offset:[0-9]{1,9}$. |
| `limit` | number | No | Page size, 1-100 (Spreaker caps pages at 100). Default 20. |
| `url` | string | No | A www.spreaker.com/user/{slug}--{user_id} URL (the id after the final `--` is used). |
| `user_id` | number | No | Spreaker user id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "items": [
    {
      "ai_generated": false,
      "author_id": 17859931,
      "author_name": "The Podcast Network",
      "category": {
        "category_id": 118,
        "level": 2,
        "name": "Science Fiction",
        "permalink": "fiction-science-fiction"
      },
      "category_2": {
        "category_id": 115,
        "level": 1,
        "name": "Fiction",
        "permalink": "fiction"
      },
      "category_2_id": 115,
      "category_3": {
        "category_id": 92,
        "level": 1,
        "name": "Arts",
        "permalink": "arts"
      },
      "category_3_id": 92,
      "category_id": 118,
      "copyright": null,
      "description": "Listen ad-free to the full library: solgood.org/listen\n\nEmbark on a journey through the cosmos and the human imagination with \"20 Short Science Fiction Stori...",
      "description_html": "Listen ad-free to the full library: solgood.org/listen<br /><br />Embark on a journey through the cosmos and the human imagination with \"20 Short Science Fic...",
      "episodes_sorting": "newest",
      "explicit": false,
      "image_original_url": "https://d3wo5wojvuv7l.cloudfront.net/images.spreaker.com/original/dce011cdbbe57b3f7c7c96f3b4ff4ec9.jpg",
      "image_url": "https://d3wo5wojvuv7l.cloudfront.net/t_square_limited_160/images.spreaker.com/original/dce011cdbbe57b3f7c7c96f3b4ff4ec9.jpg",
      "language": "en",
      "last_episode_at": "2026-12-28T10:00:36Z",
      "owner_name": "The Podcast Network",
      "permalink": null,
      "show_id": 6501753,
      "site_url": "https://www.spreaker.com/podcast/20-short-science-fiction-stories--6501753",
      "slug": "20-short-science-fiction-stories",
      "title": "20 Short Science Fiction Stories"
    }
  ],
  "next_cursor": "offset:20",
  "observed_at_ms": 1798478146276
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of podcast show items returned in the current page. |
| `items[].show_id` | The unique numeric identifier for the Spreaker podcast show. |
| `items[].title` | The title of the podcast show. |
| `items[].ai_generated` | Boolean indicator showing whether the podcast content or metadata is marked as AI-generated. |
| `items[].explicit` | Boolean flag indicating if the show contains explicit content. |
| `items[].last_episode_at` | An ISO 8601 UTC timestamp of the most recent episode published under the show. |
| `items[].category.name` | The display name of the show's primary category. |
| `items[].image_original_url` | The absolute URL pointing to the original uncompressed cover artwork image. |
| `next_cursor` | The continuation token formatted as `offset:{number}` used to request the next page of results. |
| `observed_at_ms` | Unix millisecond timestamp indicating when the response payload was generated. |

### Notes

- Pagination uses offset tokens in the `cursor` parameter matching the regex `^offset:[0-9]{1,9}$`.
- The `limit` parameter supports page sizes from 1 to 100, defaulting to 20.
- When passing a `url`, the endpoint extracts the user identifier following the final `--` delimiter.
- Data comes from Spreaker and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/spreaker/list-user-shows.json`](../../../catalog/models/spreaker/list-user-shows.json) · Store page: https://www.sandbase.ai/model/spreaker/list-user-shows
