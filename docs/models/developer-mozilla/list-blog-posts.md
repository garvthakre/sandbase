# MDN Web Docs List Blog Posts API: pricing, parameters and code examples

`developer-mozilla/list-blog-posts` · data API · MDN Web Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mdn-web-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=developer-mozilla%2Flist-blog-posts#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse or paginate MDN's official blog; pass a `slug` to get_blog_post.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=developer-mozilla%2Flist-blog-posts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=developer-mozilla%2Flist-blog-posts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "developer-mozilla/list-blog-posts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('developer-mozilla/list-blog-posts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("developer-mozilla/list-blog-posts", {});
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
	result, err := c.Run(ctx, "developer-mozilla/list-blog-posts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/developer-mozilla/list-blog-posts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Posts per page.  |
| `offset` | number |  | Posts to skip (use `next_offset` from the previous page).  |

## Details

This endpoint returns a paginated list of blog posts from MDN Web Docs in reverse chronological order. Each entry includes metadata such as the article slug, title, summary, publication date, author details, reading duration, and featured image. It accepts optional limit and offset parameters to control page size and position.

### Use cases

- Build a paginated feed of MDN blog updates for a developer portal.
- Collect post slugs to retrieve full article content via developer-mozilla/get-blog-post.
- Track MDN platform announcements and frontend architectural updates.
- Aggregate web development articles filtered by specific keyword tags.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/developer-mozilla/list-blog-posts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Posts per page. |
| `offset` | number | No | Posts to skip (use `next_offset` from the previous page). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "next_offset": 20,
  "observed_at_ms": 1798441312227,
  "offset": 0,
  "posts": [
    {
      "author": {
        "avatar_url": "https://developer.mozilla.org/en-US/blog/author/mdn-team/avatar.svg",
        "link": null,
        "name": "The MDN Team"
      },
      "date": "2026-06-15T00:00:00.000Z",
      "description": "MDN's MCP server brings MDN's documentation and browser compatibility data directly into your editor or IDE, giving your LLM or coding agent access to accura...",
      "image": {
        "alt": "A headline Introducing MDN MCP server above a terminal window titled Light-dark CSS function for images, showing a prompt asking how to use the light-dark() ...",
        "creator": null,
        "source": null,
        "url": "https://developer.mozilla.org/en-US/blog/introducing-mdn-mcp-server/featured.png"
      },
      "keywords": [
        "mdn"
      ],
      "read_time_minutes": 4,
      "slug": "introducing-mdn-mcp-server",
      "sponsored": false,
      "title": "Introducing the MDN MCP server",
      "url": "https://developer.mozilla.org/en-US/blog/introducing-mdn-mcp-server/"
    }
  ],
  "source_url": "https://developer.mozilla.org/en-US/blog/index.json",
  "total": 71
}
```

### Response fields

| Field | Meaning |
|---|---|
| `posts[].slug` | Unique URL identifier string for the blog post. |
| `posts[].title` | Headline title of the article. |
| `posts[].date` | Publication date formatted as an ISO 8601 UTC timestamp. |
| `posts[].read_time_minutes` | Estimated reading duration represented as an integer number of minutes. |
| `posts[].author.name` | Name of the contributing author or team. |
| `posts[].image.url` | Full HTTPS URL pointing to the featured banner image. |
| `posts[].keywords[]` | Topic keyword or category tag assigned to the post. |
| `next_offset` | Offset value to pass in the next request to fetch the following page of posts. |
| `total` | Total count of blog posts available across the entire archive. |

### Notes

- Paginate through results by passing the returned `next_offset` value into the `offset` parameter on subsequent requests.
- To retrieve the complete HTML content and extended details of an article, supply `posts[].slug` to [developer-mozilla/get-blog-post](get-blog-post.md).
- Posts are sorted in descending order by publication date, placing the newest posts first.
- Data comes from MDN Web Docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/developer-mozilla/list-blog-posts.json`](../../../catalog/models/developer-mozilla/list-blog-posts.json) · Store page: https://www.sandbase.ai/model/developer-mozilla/list-blog-posts
