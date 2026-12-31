# Hacker News Front Page Feeds API: pricing, parameters and code examples

`news-ycombinator/list-feed` · data API · Hacker News · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hacker-news.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=news-ycombinator%2Flist-feed#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

What is on Hacker News right now.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=news-ycombinator%2Flist-feed#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=news-ycombinator%2Flist-feed#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "news-ycombinator/list-feed", "feed": "top"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('news-ycombinator/list-feed', {'feed': 'top'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("news-ycombinator/list-feed", {
  "feed": "top"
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
	result, err := c.Run(ctx, "news-ycombinator/list-feed", sandbase.Params{
		"feed": "top",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/news-ycombinator/list-feed` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `feed` | string | yes | Which feed: top (front page order), new, best, ask, show, job  |
| `limit` | number |  | Stories per page (1-50, default 20); each story costs one upstream item request  |
| `cursor` | string |  | `next_cursor` from a previous page (an offset into the feed id list). Omit for the first page. Pattern: ^[0-9]{1,4}$.  |

## Details

This API returns stories from a specified Hacker News feed in their current site ranking order, populated with titles, scores, author names, comment counts, and submission timestamps. It requires selecting a target feed—such as top, new, best, ask, show, or job—and accepts optional parameters for page size and cursor-based pagination.

### Use cases

- Displaying the current Hacker News front page on an external developer dashboard or news aggregator.
- Monitoring newly submitted posts by polling the new feed for fresh URLs or topics.
- Tracking community discussions and project launches via the ask and show feeds.
- Extracting recent tech job listings directly from the job feed.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/news-ycombinator/list-feed" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"feed": "top"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` from a previous page (an offset into the feed id list). Omit for the first page. Pattern: ^[0-9]{1,4}$. |
| `feed` | string | Yes | Which feed: top (front page order), new, best, ask, show, job |
| `limit` | number | No | Stories per page (1-50, default 20); each story costs one upstream item request |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "feed": "top",
  "next_cursor": "20",
  "observed_at_ms": 1798472887886,
  "offset": 0,
  "source_url": "https://hacker-news.firebaseio.com/v0/topstories.json",
  "stories": [
    {
      "api_url": "https://hacker-news.firebaseio.com/v0/item/51087429.json",
      "by": "hellcow",
      "dead": false,
      "deleted": false,
      "descendants": 34,
      "hn_url": "https://news.ycombinator.com/item?id=51087429",
      "id": 51087429,
      "kids": [
        51087508
      ],
      "parent": null,
      "parts": [],
      "poll": null,
      "rank": 1,
      "score": 206,
      "text": null,
      "time": 1798465303,
      "time_iso": "2026-12-28T13:41:43Z",
      "title": "OpenSSH 10.7 Released",
      "type": "story",
      "url": "https://www.openssh.org/releasenotes.html"
    }
  ],
  "total_ids": 500
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of stories returned in the current response. |
| `next_cursor` | The string cursor representing the offset to pass in the next request to retrieve the following page. |
| `total_ids` | The total number of story IDs currently tracked in the specified feed. |
| `stories[].id` | The unique numeric identifier for the Hacker News item. |
| `stories[].rank` | The 1-based position of the story in the feed at the time of observation. |
| `stories[].score` | The net upvote score of the story. |
| `stories[].descendants` | The total count of comments posted under the story. |
| `stories[].time_iso` | The creation time of the post formatted as an ISO 8601 UTC string. |
| `stories[].url` | The external target link of the submission, or null for text-only submissions. |

### Notes

- The feed parameter accepts top, new, best, ask, show, or job.
- Page size is controlled by limit (integer between 1 and 50, defaulting to 20), and pagination is achieved by passing the returned next_cursor value as the cursor parameter on subsequent requests.
- To retrieve conversation trees and comments for a specific post, use [news-ycombinator/get-comments](get-comments.md).
- For text searches, author lookups, or historical date ranges rather than live feed rankings, use [news-ycombinator/search](search.md).
- Data comes from Hacker News and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/news-ycombinator/list-feed.json`](../../../catalog/models/news-ycombinator/list-feed.json) · Store page: https://www.sandbase.ai/model/news-ycombinator/list-feed
