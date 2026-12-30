# Muse List Blog Posts API: pricing, parameters and code examples

`muse/list-blog-posts` · data API · Muse · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/muse.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=muse%2Flist-blog-posts#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading Muse engineering, safety, security, and Personal Agent Protocol (Poppy) announcements.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=muse%2Flist-blog-posts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=muse%2Flist-blog-posts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "muse/list-blog-posts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('muse/list-blog-posts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("muse/list-blog-posts", {});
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
	result, err := c.Run(ctx, "muse/list-blog-posts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/muse/list-blog-posts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of blog posts to return (default 20, max 50).  |
| `query` | string |  | Optional keyword filter on post title, slug, or excerpt.  |

## Details

Returns a list of published blog posts from muse.ai/blog, including their titles, slugs, direct URLs, and text excerpts. Requests accept an optional keyword search query and a limit parameter to control the number of returned articles.

### Use cases

- Monitor product releases and Personal Agent Protocol (Poppy) announcements from Muse.
- Track updates on Muse engineering, security practices, and platform safety.
- Search for articles covering integrations such as the Muse Interests Connector.
- Index Muse blog post links and excerpts into an internal news feed or knowledge base.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/muse/list-blog-posts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of blog posts to return (default 20, max 50). |
| `query` | string | No | Optional keyword filter on post title, slug, or excerpt. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "blog_url": "https://muse.ai/blog",
  "items": [
    {
      "excerpt": "When you connect with someone, your Muse can work with their Muse to handle the back-and-forth logistics that used to fall to you. Tarek Sheasha Dec 21, 2026",
      "slug": "how-we-built-muse-network",
      "title": "How We Built Muse Network",
      "url": "https://muse.ai/blog/how-we-built-muse-network"
    }
  ],
  "total_matches": 6
}
```

### Response fields

| Field | Meaning |
|---|---|
| `blog_url` | The root URL of the Muse blog as an absolute HTTP URL string. |
| `items` | An array of blog post objects matching the request criteria. |
| `items[].excerpt` | A short summary of the article, often including author and publication date text. |
| `items[].slug` | The URL slug identifier for the article. |
| `items[].title` | The headline of the published blog post. |
| `items[].url` | The direct, absolute URL to the full blog post. |
| `total_matches` | The total number of blog posts matching the query or filter criteria. |

### Notes

- The `limit` parameter defaults to 20 and accepts an integer up to 50.
- The `query` parameter performs a substring search across post titles, slugs, and excerpt text.
- To retrieve full content from specific URLs or other sections of the site, use [muse/get-page](get-page.md) or inspect available paths with [muse/list-pages](list-pages.md).
- Data comes from Muse and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/muse/list-blog-posts.json`](../../../catalog/models/muse/list-blog-posts.json) · Store page: https://www.sandbase.ai/model/muse/list-blog-posts
