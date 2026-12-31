# Higgsfield Blog Post Index API: pricing, parameters and code examples

`higgsfield/list-blog-posts` · data API · Higgsfield · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/higgsfield.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=higgsfield%2Flist-blog-posts#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List Higgsfield blog post metadata including titles, URLs, and dates. Filter articles by category or search terms with offset-based pagination.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=higgsfield%2Flist-blog-posts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=higgsfield%2Flist-blog-posts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "higgsfield/list-blog-posts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('higgsfield/list-blog-posts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("higgsfield/list-blog-posts", {});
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
	result, err := c.Run(ctx, "higgsfield/list-blog-posts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/higgsfield/list-blog-posts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Case-insensitive text that must appear in the title, category or slug.  |
| `limit` | number |  | Posts to return (default 20).  |
| `offset` | number |  | Matching posts to skip (default 0).  |
| `category` | string |  | Category name or slug, case-insensitive, e.g. 'Guides' or 'inside-higgsfield'.  |

## Details

This API lists blog posts from Higgsfield in reverse chronological order, including metadata like title, URL, publication date, and category. It accepts optional parameters to filter posts by category or keyword search across titles and slugs, and supports offset-based pagination.

### Use cases

- Find specific tutorials and workflow guides before retrieving their full contents.
- Monitor model releases and product comparisons published on the Higgsfield blog.
- Populate an internal resource feed with the latest articles categorized by topic.
- Search for article slugs to fetch detailed post data using the blog post API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/higgsfield/list-blog-posts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Category name or slug, case-insensitive, e.g. 'Guides' or 'inside-higgsfield'. |
| `limit` | number | No | Posts to return (default 20). |
| `offset` | number | No | Matching posts to skip (default 0). |
| `q` | string | No | Case-insensitive text that must appear in the title, category or slug. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "count": 118,
      "name": "Comparisons"
    }
  ],
  "category": null,
  "count": 20,
  "next_offset": 20,
  "observed_at_ms": 1798475024442,
  "offset": 0,
  "posts": [
    {
      "category": "Comparisons",
      "published_at": "2026-12-27T19:00:00Z",
      "slug": "higgsfield-vs-runway-2026",
      "title": "Higgsfield vs Runway: Plans, Models, and How to Switch",
      "url": "https://higgsfield.ai/blog/higgsfield-vs-runway-2026"
    }
  ],
  "q": null,
  "total": 407
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[].name` | The label of a blog category, such as 'Guides' or 'Comparisons'. |
| `categories[].count` | Total number of published posts associated with this category. |
| `count` | Number of posts returned in the current response page. |
| `next_offset` | The offset integer to supply in the next request to fetch the subsequent page of posts. |
| `observed_at_ms` | Timestamp when the feed was retrieved, represented in milliseconds since the Unix epoch. |
| `total` | Total number of posts matching the query and category filters. |
| `posts[].slug` | The URL slug identifier for the article, used when querying specific post endpoints. |
| `posts[].title` | The headline of the blog post. |
| `posts[].published_at` | The publication timestamp formatted as an ISO 8601 UTC string. |
| `posts[].url` | The direct web address to view the post on the Higgsfield website. |

### Notes

- Pagination uses `limit` (default 20) and `offset` (default 0); supply `next_offset` in subsequent requests to retrieve more items.
- The `q` parameter performs a case-insensitive search across post titles, categories, and slugs.
- The `category` parameter accepts either the display name (e.g., 'Guides') or its slug equivalent (e.g., 'inside-higgsfield').
- Use the `slug` value from `posts[]` to retrieve full article content with [higgsfield/get-blog-post](get-blog-post.md).
- Data comes from Higgsfield and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/higgsfield/list-blog-posts.json`](../../../catalog/models/higgsfield/list-blog-posts.json) · Store page: https://www.sandbase.ai/model/higgsfield/list-blog-posts
