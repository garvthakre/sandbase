# Hacker News Discussion Comments API: pricing, parameters and code examples

`news-ycombinator/get-comments` · data API · Hacker News · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hacker-news.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=news-ycombinator%2Fget-comments#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read a discussion.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=news-ycombinator%2Fget-comments#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=news-ycombinator%2Fget-comments#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "news-ycombinator/get-comments", "id": 49938521}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('news-ycombinator/get-comments', {'id': 49938521})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("news-ycombinator/get-comments", {
  "id": 49938521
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
	result, err := c.Run(ctx, "news-ycombinator/get-comments", sandbase.Params{
		"id": 49938521,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/news-ycombinator/get-comments` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number |  | HN item id (news.ycombinator.com/item?id=<id>)  |
| `url` | string |  | Alternative to `id`: an item page URL such as https://news.ycombinator.com/item?id=49938521  |
| `limit` | number |  | Comments per page (1-200, default 100)  |
| `cursor` | string |  | `next_cursor` from a previous page. Omit for the first page. Pattern: ^[0-9]{1,6}$.  |
| `max_depth` | number |  | Deepest reply level to include (1 = direct replies only). Default: unlimited.  |

## Details

This API retrieves the comment tree for a given Hacker News story or comment, flattened in depth-first display order. Requests require either an item `id` or an item page `url`. You can filter the discussion depth using `max_depth` and paginate through large threads using cursor-based pagination.

### Use cases

- Render full discussion threads beneath a post in their original nested reading order.
- Extract only top-level responses to a submission by setting the maximum depth to 1.
- Perform sentiment analysis or topic modeling across all comments in a story.
- Archive comment hierarchies and author reply chains for offline data analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/news-ycombinator/get-comments" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 49938521}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` from a previous page. Omit for the first page. Pattern: ^[0-9]{1,6}$. |
| `id` | number | No | HN item id (news.ycombinator.com/item?id=<id>) |
| `limit` | number | No | Comments per page (1-200, default 100) |
| `max_depth` | number | No | Deepest reply level to include (1 = direct replies only). Default: unlimited. |
| `url` | string | No | Alternative to `id`: an item page URL such as https://news.ycombinator.com/item?id=49938521 |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "comments": [
    {
      "author": "ErenayDev",
      "children_count": 0,
      "created_at": "2026-10-02T20:56:36.000Z",
      "created_at_i": 1790974596,
      "depth": 1,
      "hn_url": "https://news.ycombinator.com/item?id=49938522",
      "id": 49938522,
      "parent_id": 49938521,
      "points": null,
      "story_id": 49938521,
      "text": "<a href=\"https:&#x2F;&#x2F;ziglang.org&#x2F;news&#x2F;0.17.0-released&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;ziglang.org&#x2F;news&#x2F;0.17.0-released&#x2F..."
    }
  ],
  "count": 100,
  "next_cursor": "100",
  "observed_at_ms": 1798476390082,
  "offset": 0,
  "root": {
    "author": "ErenayDev",
    "created_at": "2026-10-02T20:56:36.000Z",
    "created_at_i": 1790974596,
    "hn_url": "https://news.ycombinator.com/item?id=49938521",
    "id": 49938521,
    "parent_id": null,
    "points": 279,
    "story_id": 49938521,
    "text": null,
    "title": "Zig v0.17.0",
    "type": "story",
    "url": "https://ziglang.org/download/0.17.0/release-notes.html"
  },
  "source_url": "https://hn.algolia.com/api/v1/items/49938521",
  "total_comments": 207
}
```

### Response fields

| Field | Meaning |
|---|---|
| `root.id` | The numeric ID of the parent story or comment root item. |
| `root.title` | The title of the root submission, or null if the root is a comment. |
| `comments[].id` | The unique numeric ID of the comment. |
| `comments[].parent_id` | The numeric ID of the direct parent item or story this comment replies to. |
| `comments[].author` | The Hacker News username of the comment author. |
| `comments[].depth` | The nesting level of the reply, where 1 indicates a direct reply to the root item. |
| `comments[].text` | The HTML content of the comment. |
| `comments[].children_count` | The total number of replies nested beneath this comment. |
| `next_cursor` | The pagination token to supply in the `cursor` parameter to load the next page of comments. |
| `total_comments` | The total count of comments in the entire discussion thread. |

### Notes

- Identify the thread using either a numeric `id` or a full Hacker News item `url`.
- Pagination is controlled using `limit` (1 to 200, default 100) and the `cursor` string received from `next_cursor`.
- Set `max_depth` to constrain responses to shallower reply levels (for example, `1` for direct replies only).
- To retrieve live moderation statuses such as dead or deleted flags on a single comment, use [news-ycombinator/get-item](get-item.md).
- Data comes from Hacker News and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/news-ycombinator/get-comments.json`](../../../catalog/models/news-ycombinator/get-comments.json) · Store page: https://www.sandbase.ai/model/news-ycombinator/get-comments
