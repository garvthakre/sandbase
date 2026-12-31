# Hacker News Story and Comment Search API: pricing, parameters and code examples

`news-ycombinator/search` · data API · Hacker News · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hacker-news.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=news-ycombinator%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find stories or comments by keyword, author, story or date.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=news-ycombinator%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=news-ycombinator%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "news-ycombinator/search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('news-ycombinator/search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("news-ycombinator/search", {});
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
	result, err := c.Run(ctx, "news-ycombinator/search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/news-ycombinator/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 0-based page (default 0); page * hits_per_page must stay below 1000  |
| `sort` | string |  | relevance (Algolia ranking, default when a query is given) or date (newest first, default otherwise)  |
| `type` | string |  | Restrict to one Algolia tag  |
| `query` | string |  | Full-text query (title, url, author, comment text). Omit to filter only.  |
| `since` | number |  | created_at_i >= this Unix time  |
| `until` | number |  | created_at_i <= this Unix time  |
| `author` | string |  | Only items by this username (case-sensitive) Pattern: ^[A-Za-z0-9_-]{2,15}$.  |
| `story_id` | number |  | Only items belonging to this story (comments of a thread)  |
| `min_points` | number |  | Min points.  |
| `min_comments` | number |  | Min comments.  |
| `hits_per_page` | number |  | Hits per page.  |

## Details

This endpoint searches Hacker News stories, comments, polls, and job postings using full-text keywords and structured filters. It accepts optional parameters such as search queries, author usernames, story IDs, score or comment count minimums, Unix date ranges, and sorting modes. The response contains paginated matching items alongside hit totals and pagination metadata.

### Use cases

- Searching for mentions of a company, product, or URL across comment text and titles.
- Retrieving all comments posted within a specific discussion thread by story ID.
- Tracking historical contributions and submissions published by a specific author username.
- Finding high-engagement stories that exceed minimum upvote and comment thresholds over a given date range.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/news-ycombinator/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `author` | string | No | Only items by this username (case-sensitive) Pattern: ^[A-Za-z0-9_-]{2,15}$. |
| `hits_per_page` | number | No | Hits per page. |
| `min_comments` | number | No | Min comments. |
| `min_points` | number | No | Min points. |
| `page` | number | No | 0-based page (default 0); page * hits_per_page must stay below 1000 |
| `query` | string | No | Full-text query (title, url, author, comment text). Omit to filter only. |
| `since` | number | No | created_at_i >= this Unix time |
| `sort` | string | No | relevance (Algolia ranking, default when a query is given) or date (newest first, default otherwise) |
| `story_id` | number | No | Only items belonging to this story (comments of a thread) |
| `type` | string | No | Restrict to one Algolia tag |
| `until` | number | No | created_at_i <= this Unix time |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "hits": [
    {
      "author": "cucumber3732842",
      "comment_text": "&gt;Here&#x27;s a funny little story. When I got married, I gave my wife a ring with many tiny diamonds. It wasn&#x27;t that expensive, relatively speaking. ...",
      "created_at": "2026-12-28T15:47:36Z",
      "created_at_i": 1798472856,
      "hn_url": "https://news.ycombinator.com/item?id=51089361",
      "id": 51089361,
      "num_comments": null,
      "parent_id": 51086047,
      "points": null,
      "story_id": 51060602,
      "story_title": "China's lab-grown diamond boom, fading demand squeeze global industry",
      "story_url": "https://www.reuters.com/business/retail-consumer/chinas-lab-grown-diamond-boom-fading-demand-squeeze-global-industry-2026-12-26/",
      "tags": [
        "comment"
      ],
      "title": null,
      "type": "comment",
      "updated_at": "2026-12-28T15:47:57Z",
      "url": null
    }
  ],
  "hits_per_page": 20,
  "nb_hits": 47274900,
  "nb_hits_exhaustive": true,
  "nb_pages": 50,
  "next_cursor": "1",
  "numeric_filters": [],
  "observed_at_ms": 1798472889740,
  "page": 0,
  "query": null,
  "sort": "date",
  "source_url": "https://hn.algolia.com/api/v1/search_by_date?page=0&hitsPerPage=20",
  "tags": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `hits[].id` | The unique numeric identifier for the Hacker News item. |
| `hits[].author` | The username of the account that submitted the item. |
| `hits[].type` | The item classification, such as comment, story, or job. |
| `hits[].created_at` | The creation timestamp in ISO 8601 UTC format. |
| `hits[].comment_text` | HTML-encoded text content for comments, or null for link posts and blank submissions. |
| `hits[].story_id` | The numeric identifier of the parent story thread. |
| `hits[].points` | The total upvote score of the item, which is null for comments. |
| `nb_hits` | The total number of items matching the search query and filters. |
| `page` | The 0-based page number of the current response. |

### Notes

- Pagination is 0-based using page and hits_per_page; the product of page and hits_per_page cannot exceed 1,000 items.
- Results sort by relevance when a query parameter is provided, and by newest first (date) when query is omitted.
- Time filters since and until must be provided as integer Unix timestamps in seconds.
- To fetch current top, new, or best stories instead of searching historical archives, use [news-ycombinator/list-feed](list-feed.md).
- Data comes from Hacker News and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/news-ycombinator/search.json`](../../../catalog/models/news-ycombinator/search.json) · Store page: https://www.sandbase.ai/model/news-ycombinator/search
