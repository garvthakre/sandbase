# Railway List Blog Posts API: pricing, parameters and code examples

`railway/list-blog-posts` · data API · Railway · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/railway.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=railway%2Flist-blog-posts#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find Railway engineering reports, incident reports, product announcements and deployment guides.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=railway%2Flist-blog-posts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=railway%2Flist-blog-posts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "railway/list-blog-posts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('railway/list-blog-posts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("railway/list-blog-posts", {});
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
	result, err := c.Run(ctx, "railway/list-blog-posts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/railway/list-blog-posts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Text to match in the title, slug or description, e.g. `incident report`.  |
| `limit` | number |  | Maximum records, 1-300. Defaults to 50.  |
| `offset` | number |  | Records to skip; pass the previous call's continuation. Defaults to 0.  |
| `category` | string |  | Category name from `categories`, e.g. `Engineering`, case-insensitive.  |

## Details

Returns an indexed list of blog posts published on the Railway blog, including metadata, direct URLs, and Markdown URLs. Requests accept optional parameters to search text, filter by category, and paginate results using numeric limits and offsets.

### Use cases

- Search for specific Railway incident reports and engineering post-mortems.
- Retrieve product launch announcements and architectural deep-dives by topic.
- Collect direct Markdown URLs to ingest Railway guides into local documentation or LLM pipelines.
- Filter customer stories and company updates for competitive or industry research.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/railway/list-blog-posts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Category name from `categories`, e.g. `Engineering`, case-insensitive. |
| `limit` | number | No | Maximum records, 1-300. Defaults to 50. |
| `offset` | number | No | Records to skip; pass the previous call's continuation. Defaults to 0. |
| `q` | string | No | Text to match in the title, slug or description, e.g. `incident report`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    "Company"
  ],
  "count": 50,
  "observed_at_ms": 1798475315205,
  "offset": 0,
  "posts": [
    {
      "category": "Company",
      "description": "Give your agents their own cloud to build, test, ship, and continuously improve your product.",
      "markdown_url": "https://blog.railway.com/p/railway-express-release.md",
      "slug": "railway-express-release",
      "title": "Railway Express: Give the Agents the Whole Cloud",
      "url": "https://blog.railway.com/p/railway-express-release"
    }
  ],
  "source_url": "https://blog.railway.com/llms.txt",
  "total": 174
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[]` | Name of an available blog category that can be used to filter posts. |
| `count` | Number of blog posts returned in the current response page. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the post index was retrieved. |
| `offset` | Number of records skipped before the current page of results. |
| `posts[].category` | Category name associated with the blog post. |
| `posts[].description` | Short summary or excerpt of the blog post's content. |
| `posts[].markdown_url` | Direct URL pointing to the raw Markdown version of the blog post. |
| `posts[].slug` | URL slug identifying the blog post. |
| `posts[].title` | Headline title of the blog post. |
| `total` | Total number of blog posts matching the request filters. |

### Notes

- Pagination is handled with `limit` (default 50, maximum 300) and `offset` (default 0).
- The `q` parameter performs case-insensitive text matching against post titles, slugs, and descriptions.
- This endpoint does not return publication dates or author names; retrieve full post details with [railway/get-blog-post](get-blog-post.md).
- Data comes from Railway and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/railway/list-blog-posts.json`](../../../catalog/models/railway/list-blog-posts.json) · Store page: https://www.sandbase.ai/model/railway/list-blog-posts
