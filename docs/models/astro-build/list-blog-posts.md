# Astro Web Framework Directory & Blog List Blog Posts API: pricing, parameters and code examples

`astro-build/list-blog-posts` · data API · Astro Web Framework Directory & Blog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/astro-web-framework-directory-blog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=astro-build%2Flist-blog-posts#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Tracking Astro framework releases, changelogs, and official announcements.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=astro-build%2Flist-blog-posts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=astro-build%2Flist-blog-posts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "astro-build/list-blog-posts", "limit": 5}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('astro-build/list-blog-posts', {'limit': 5})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("astro-build/list-blog-posts", {
  "limit": 5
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
	result, err := c.Run(ctx, "astro-build/list-blog-posts", sandbase.Params{
		"limit": 5,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/astro-build/list-blog-posts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of posts to return (default 20).  |
| `query` | string |  | Optional case-insensitive filter matching post title or description.  |

## Details

This API returns official blog posts, monthly digests, and release announcements published on the Astro web framework site. It takes an optional case-insensitive text query to filter by title or description and an optional limit parameter to specify the number of results.

### Use cases

- Track new major and minor Astro framework version releases and changelogs.
- Display official Astro news and monthly roundup articles inside a developer dashboard.
- Search for specific feature announcements or tooling updates using keyword matching.
- Feed release notices into automated developer alert systems or communication channels.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/astro-build/list-blog-posts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"limit": 5}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of posts to return (default 20). |
| `query` | string | No | Optional case-insensitive filter matching post title or description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "description": "Astro 7.5 makes build output portable and adds a new @astrojs/image-napi image service, a configurable server islands route prefix, and experimental collecti...",
      "published_at": "Thu, 10 Dec 2026 00:00:00 GMT",
      "title": "Astro 7.5",
      "url": "https://astro.build/blog/astro-750/"
    }
  ],
  "returned": 5,
  "total_count": 193,
  "url": "https://astro.build/rss.xml"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | Array of blog posts and release announcements matching the request criteria. |
| `items[].description` | Brief summary or excerpt of the blog post. |
| `items[].published_at` | Publication date and time formatted as an RFC 2822 GMT timestamp. |
| `items[].title` | Headline or title of the blog post. |
| `items[].url` | Direct URL to the article on the official Astro website. |
| `returned` | Number of post items included in the current response. |
| `total_count` | Total number of blog posts available in the source feed. |
| `url` | Source URL of the RSS feed used to generate the results. |

### Notes

- The limit parameter controls the maximum items returned and defaults to 20 if omitted.
- The query parameter matches terms against both the title and description fields without case sensitivity.
- To find community tools and plugins announced in updates, use [astro-build/search-integrations](search-integrations.md).
- Data comes from Astro Web Framework Directory & Blog and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/astro-build/list-blog-posts.json`](../../../catalog/models/astro-build/list-blog-posts.json) · Store page: https://www.sandbase.ai/model/astro-build/list-blog-posts
