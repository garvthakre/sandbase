# xAI News Announcements API: pricing, parameters and code examples

`x-ai/list-news` · data API · xAI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/xai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=x-ai%2Flist-news#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find xAI announcements (model launches, Grok Bot, compute partnerships, Colossus) and their dates before reading one with get_news_post.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Flist-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Flist-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "x-ai/list-news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('x-ai/list-news', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("x-ai/list-news", {});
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
	result, err := c.Run(ctx, "x-ai/list-news", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/x-ai/list-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Case-insensitive text in the title or summary, e.g. `colossus`.  |
| `limit` | number |  | Posts per page (default 20).  |
| `since` | string |  | Only posts on or after this date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `offset` | number |  | Matched posts to skip.  |

## Details

Returns a reverse-chronological list of articles from the SpaceXSI (formerly x.ai) news index. Each entry includes metadata such as titles, publication dates, categories, slugs, article URLs, and featured image links. The endpoint accepts optional filtering by keyword or date, along with standard pagination offsets.

### Use cases

- Locate specific slugs and publication dates for announcements before querying full article content.
- Monitor new model launches, compute infrastructure updates, and partnership announcements over time.
- Filter the news feed by keyword to find historical posts about specific products like Colossus or Grok.
- Display an archive of company announcements filtered by date on an internal dashboard.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/x-ai/list-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Posts per page (default 20). |
| `offset` | number | No | Matched posts to skip. |
| `q` | string | No | Case-insensitive text in the title or summary, e.g. `colossus`. |
| `since` | string | No | Only posts on or after this date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "matched_posts": 103,
  "next_offset": 20,
  "observed_at_ms": 1798475069372,
  "posts": [
    {
      "category": "Grok Build",
      "date": "2026-12-22",
      "featured": true,
      "image_url": "https://media.x.ai/cdn-cgi/image/fit=scale-down,onerror=redirect,f=auto/v1/custom/grok-marketing-site/og-image-9f39cc03.png",
      "slug": "forrester-wave-agentic-development-platforms-2026",
      "summary": "The Forrester Wave™ evaluates 11 vendors on the strength of their current offering, their strategy, and customer feedback.",
      "title": "SpaceXSI named a Leader in the Forrester Wave™ for Agentic Development Platforms",
      "url": "https://grok.com/news/forrester-wave-agentic-development-platforms-2026"
    }
  ],
  "query": {
    "limit": 20,
    "offset": 0,
    "q": null,
    "since": null
  },
  "source_url": "https://spacexsi.com/news",
  "total_posts": 103
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of news post items returned in the current response page. |
| `matched_posts` | The total number of news posts matching the supplied filter criteria across all pages. |
| `next_offset` | The offset value to pass into the subsequent request to fetch the next page of results. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the index was queried. |
| `posts[].slug` | The URL identifier for the article, used to fetch full content via [x-ai/get-news-post](get-news-post.md). |
| `posts[].title` | The headline of the news article. |
| `posts[].date` | The publication date of the post formatted as YYYY-MM-DD. |
| `posts[].category` | The topic or product category assigned to the news post, such as Grok Build. |
| `posts[].featured` | A boolean indicating whether the post is displayed as a featured card on the news index. |
| `posts[].summary` | A brief text summary of the article, which may be null if no summary is published. |

### Notes

- Paginate through results using `limit` (defaults to 20) and `offset`, tracking your position using `next_offset` and `matched_posts`.
- Filter results using `since` with a strict `YYYY-MM-DD` date pattern, or perform case-insensitive keyword searches across titles and summaries with `q`.
- Use the returned `posts[].slug` values to retrieve full post contents using [x-ai/get-news-post](get-news-post.md).
- Data comes from xAI and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/x-ai/list-news.json`](../../../catalog/models/x-ai/list-news.json) · Store page: https://www.sandbase.ai/model/x-ai/list-news
