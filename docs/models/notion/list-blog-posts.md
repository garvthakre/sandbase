# Notion Docs, Help Center, List Blog Posts API: pricing, parameters and code examples

`notion/list-blog-posts` · data API · Notion Docs, Help Center, · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/notion-docs-help-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=notion%2Flist-blog-posts#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find Notion announcements, leadership posts (for example new executives on topic `notion-hq` or `q: cto`), engineering posts or customer stories, before reading one with get_blog_post.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=notion%2Flist-blog-posts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=notion%2Flist-blog-posts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "notion/list-blog-posts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('notion/list-blog-posts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("notion/list-blog-posts", {});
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
	result, err := c.Run(ctx, "notion/list-blog-posts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/notion/list-blog-posts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Words that must all appear in the post slug, e.g. `cto` or `series c`.  |
| `page` | number |  | 1-based page. Defaults to 1.  |
| `topic` | string |  | Topic slug: `notion-hq`, `for-teams`, `tech`, `inspiration`, `podcast` or `first-block` (see `topics` in the output).  |

## Details

This API lists Notion blog posts in reverse chronological order from the blog index or filtered by topic. It operates in standard mode returning post metadata such as titles, subtitles, and authors, or in search mode using keywords to match post slugs across the sitemap. Inputs include pagination page numbers, keyword query terms, and specific topic slugs.

### Use cases

- Find company leadership announcements and executive hires under the notion-hq topic.
- Monitor technical and engineering write-ups by filtering for the tech topic.
- Search historical posts for specific terms like cto or funding rounds via slug matching.
- Discover recent post slugs and URLs to fetch full articles using the [notion/get-blog-post](get-blog-post.md) API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/notion/list-blog-posts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page. Defaults to 1. |
| `q` | string | No | Words that must all appear in the post slug, e.g. `cto` or `series c`. |
| `topic` | string | No | Topic slug: `notion-hq`, `for-teams`, `tech`, `inspiration`, `podcast` or `first-block` (see `topics` in the output). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "next_page": 2,
  "observed_at_ms": 1798475118775,
  "posts": [
    {
      "authors": [
        {
          "company": null,
          "job_title": "Head of Enterprise Product and GTM Data Science",
          "name": "Jessica Zhang"
        }
      ],
      "last_modified": null,
      "slug": "research-on-the-shape-of-ai-at-work",
      "subtitle": "The people leading AI adoption aren’t always the ones setting AI strategy. Our research shows how Coordinators and Builders bring context into the flow of work.",
      "title": "Research on the shape of AI at work",
      "topic": {
        "slug": "for-teams",
        "title": "For Teams"
      },
      "url": "https://www.notion.com/blog/research-on-the-shape-of-ai-at-work"
    }
  ],
  "query": {
    "page": 1,
    "q": null,
    "topic": null
  },
  "source_url": "https://www.notion.com/blog",
  "topic": null,
  "topics": [
    {
      "slug": "for-teams",
      "title": "For Teams"
    }
  ],
  "total_count": 588
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of blog posts returned in the current response page. |
| `next_page` | The 1-based index number of the following page, or null if on the last page. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the data was retrieved. |
| `total_count` | Total number of blog posts matching the request across all pages. |
| `posts[].title` | Headline title of the blog post, which is null when querying via slug search. |
| `posts[].slug` | URL slug identifier for the post. |
| `posts[].subtitle` | Short summary or secondary heading displayed beneath the post title. |
| `posts[].authors[].name` | Full name of an author credited on the post. |
| `posts[].topic.slug` | URL slug representing the post category, such as for-teams or notion-hq. |
| `topics[].slug` | Slug of an available blog category that can be passed to the topic request parameter. |

### Notes

- Standard topic or index browsing returns 10 posts per page, while setting the `q` parameter returns up to 50 matching slug entries per page without titles or subtitles.
- Pagination is controlled using the 1-based `page` parameter.
- Passing an invalid or non-existent `topic` parameter returns a `not_found` error.
- To retrieve the full article body for any discovered slug, use [notion/get-blog-post](get-blog-post.md).
- Data comes from Notion Docs, Help Center, and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/notion/list-blog-posts.json`](../../../catalog/models/notion/list-blog-posts.json) · Store page: https://www.sandbase.ai/model/notion/list-blog-posts
