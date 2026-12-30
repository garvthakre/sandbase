# Spreaker List Category Shows API: pricing, parameters and code examples

`spreaker/list-category-shows` · data API · Spreaker · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/spreaker.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=spreaker%2Flist-category-shows#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse podcasts by topic; category permalinks and ids come back on get_show and list_user_shows results.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=spreaker%2Flist-category-shows#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=spreaker%2Flist-category-shows#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "spreaker/list-category-shows", "category": "news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('spreaker/list-category-shows', {'category': 'news'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("spreaker/list-category-shows", {
  "category": "news"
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
	result, err := c.Run(ctx, "spreaker/list-category-shows", sandbase.Params{
		"category": "news",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/spreaker/list-category-shows` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A www.spreaker.com/category/{permalink}[/{sub_permalink}] URL (the last path segment is used).  |
| `limit` | number |  | Page size, 1-100 (Spreaker caps pages at 100). Default 20.  |
| `cursor` | string |  | Opaque continuation from a previous page's next_cursor (cursor-based on this endpoint). Pattern: ^last_id:[0-9]{1,12}$.  |
| `category` | string |  | Category permalink (e.g. news, news-business-news, fiction-science-fiction) or numeric category_id (e.g. 147). Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |

## Details

This API returns a paginated list of podcast shows featured within a specified Spreaker category, along with their metadata and profile details. Requests require a category identifier, specified either as a category permalink, a numeric category ID, or a full Spreaker category URL.

### Use cases

- Discover new podcast shows categorized under specific topics like news or business.
- Build topic-specific podcast directories or recommendations for listener applications.
- Track recent episode releases across specific Spreaker category feeds.
- Resolve category permalinks or IDs obtained from [spreaker/get-show](get-show.md) into full show listings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/spreaker/list-category-shows" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "news"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Category permalink (e.g. news, news-business-news, fiction-science-fiction) or numeric category_id (e.g. 147). Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |
| `cursor` | string | No | Opaque continuation from a previous page's next_cursor (cursor-based on this endpoint). Pattern: ^last_id:[0-9]{1,12}$. |
| `limit` | number | No | Page size, 1-100 (Spreaker caps pages at 100). Default 20. |
| `url` | string | No | A www.spreaker.com/category/{permalink}[/{sub_permalink}] URL (the last path segment is used). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "items": [
    {
      "ai_generated": false,
      "author_id": 10614200,
      "author_name": "John Batchelor Show.",
      "category_2_id": 172,
      "category_3_id": 93,
      "category_id": 146,
      "copyright": "Copyright Radio America",
      "description": "The John Batchelor Show is a hard news-analysis radio program on current events, world history, global politics and natural sciences. Based in New York City ...",
      "description_html": "The John Batchelor Show is a hard news-analysis radio program on current events, world history, global politics and natural sciences. Based in New York City ...",
      "episodes_sorting": "newest",
      "explicit": false,
      "image_original_url": "https://d3wo5wojvuv7l.cloudfront.net/images.spreaker.com/original/0a369ec2774a48e8c66eb8eee0b9a3a0.jpg",
      "image_url": "https://d3wo5wojvuv7l.cloudfront.net/t_square_limited_160/images.spreaker.com/original/0a369ec2774a48e8c66eb8eee0b9a3a0.jpg",
      "language": "en",
      "last_episode_at": "2026-12-28T03:10:49Z",
      "owner_name": "Radio America",
      "permalink": null,
      "show_id": 7297166,
      "site_url": "https://www.spreaker.com/podcast/the-john-batchelor-show--7297166",
      "slug": "the-john-batchelor-show",
      "title": "The John Batchelor Show"
    }
  ],
  "next_cursor": "last_id:6930050",
  "observed_at_ms": 1798478144706
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of show objects returned in the current response page. |
| `items[].show_id` | The unique numeric identifier for the podcast show. |
| `items[].title` | The display title of the podcast show. |
| `items[].author_name` | The name of the author or creator attributed to the show. |
| `items[].category_id` | The primary numeric category identifier assigned to the show. |
| `items[].last_episode_at` | The ISO 8601 timestamp indicating when the show's most recent episode was published. |
| `items[].site_url` | The public web URL for the podcast show on Spreaker. |
| `items[].image_url` | The URL of the thumbnail-sized square cover image for the show. |
| `next_cursor` | An opaque pagination cursor string to pass into the cursor parameter for fetching the next page. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the category listing was retrieved. |

### Notes

- Categories can be supplied via the `category` parameter as a slug (e.g., `news`) or numeric ID (e.g., `147`), or parsed from a full Spreaker URL using the `url` parameter.
- Pagination is cursor-based; pass the string from `next_cursor` (formatted as `last_id:<number>`) into the `cursor` query parameter to retrieve subsequent pages.
- Results are capped at a maximum of 100 items per request, defaulting to 20 if the `limit` parameter is omitted.
- To retrieve individual show details and episode catalogs, query [spreaker/get-show](get-show.md) or [spreaker/list-show-episodes](list-show-episodes.md) using the returned `show_id`.
- Data comes from Spreaker and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/spreaker/list-category-shows.json`](../../../catalog/models/spreaker/list-category-shows.json) · Store page: https://www.sandbase.ai/model/spreaker/list-category-shows
