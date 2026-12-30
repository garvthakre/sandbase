# ElevenLabs List Blog Posts API: pricing, parameters and code examples

`elevenlabs/list-blog-posts` · data API · ElevenLabs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/elevenlabs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=elevenlabs%2Flist-blog-posts#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see recent ElevenLabs announcements, launches and guides, then read one with get_blog_post.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=elevenlabs%2Flist-blog-posts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=elevenlabs%2Flist-blog-posts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "elevenlabs/list-blog-posts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('elevenlabs/list-blog-posts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("elevenlabs/list-blog-posts", {});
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
	result, err := c.Run(ctx, "elevenlabs/list-blog-posts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/elevenlabs/list-blog-posts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Text matched against title and description.  |
| `limit` | number |  | Posts per call (default 20).  |
| `offset` | number |  | Offset.  |
| `category` | string |  | Category name, case-insensitive, e.g. `Product›.  |

## Details

This API retrieves recent ElevenLabs blog posts, providing article titles, summaries, publication dates, categories, authors, and URLs. It accepts optional filters for text search and category, alongside pagination controls for offset and limit.

### Use cases

- Track new ElevenLabs product launches, company news, and research releases.
- Locate article slugs to fetch full post content with the get_blog_post endpoint.
- Filter developer tutorials and audio guides under the Resources category.
- Search historical blog summaries for specific keywords or tool mentions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/elevenlabs/list-blog-posts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Category name, case-insensitive, e.g. `Product›. |
| `limit` | number | No | Posts per call (default 20). |
| `offset` | number | No | Offset. |
| `q` | string | No | Text matched against title and description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "count": 20,
  "limit": 20,
  "next_offset": 20,
  "observed_at_ms": 1798475158897,
  "offset": 0,
  "posts": [
    {
      "authors": [
        "Jack Limebear"
      ],
      "category": "Resources",
      "description": "File limits, async jobs, webhooks and batching: how to transcribe long audio files and video clips with a speech to text API. Options for very large files.",
      "published": "2026-12-23",
      "slug": "transcribe-long-audio-video-files",
      "title": "How to transcribe long audio and video files with an API",
      "url": "https://elevenlabs.io/blog/transcribe-long-audio-video-files"
    }
  ],
  "q": null,
  "source_url": "https://elevenlabs.io/blog/rss.xml",
  "total": 50
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | The total count of blog posts matching the query. |
| `next_offset` | The offset value to supply in the next request to fetch the subsequent page of results. |
| `posts[].title` | The headline of the blog post. |
| `posts[].slug` | The URL slug identifier for the article. |
| `posts[].url` | The complete web address of the published article on elevenlabs.io. |
| `posts[].published` | The post publication date formatted as an ISO 8601 calendar date (YYYY-MM-DD). |
| `posts[].category` | The content category, such as Resources, Product, Company, Research, or Customer Stories. |
| `posts[].authors[]` | A list of contributor names who wrote the post. |
| `posts[].description` | A brief text summary or excerpt of the blog post. |

### Notes

- Results can be paginated using `limit` (default 20) and `offset`, tracking progress with `next_offset` and `total`.
- The `category` parameter is case-insensitive and matches values such as `Product`, `Resources`, `Company`, `Customer Stories`, and `Research`.
- Pass an individual post's `slug` into [elevenlabs/get-blog-post](get-blog-post.md) to retrieve its full text and metadata.
- Data comes from ElevenLabs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/elevenlabs/list-blog-posts.json`](../../../catalog/models/elevenlabs/list-blog-posts.json) · Store page: https://www.sandbase.ai/model/elevenlabs/list-blog-posts
