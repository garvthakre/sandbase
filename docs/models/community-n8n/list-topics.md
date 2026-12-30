# n8n community forum List Topics API: pricing, parameters and code examples

`community-n8n/list-topics` · data API · n8n community forum · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/n8n-community-forum.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=community-n8n%2Flist-topics#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Recent job threads: category `jobs` with order `created` and title_contains `[hiring]`; any category's newest or most active threads; paging with `page` from `next_page`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=community-n8n%2Flist-topics#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=community-n8n%2Flist-topics#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "community-n8n/list-topics"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('community-n8n/list-topics', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("community-n8n/list-topics", {});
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
	result, err := c.Run(ctx, "community-n8n/list-topics", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/community-n8n/list-topics` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tag` | string |  | Tag slug (e.g. `workflow-building`). Mutually exclusive with `category`. Pattern: ^[a-z0-9_-]{1,100}$.  |
| `page` | number |  | 0-based page as the forum counts it; 30 topics per page.  |
| `order` | string |  | Discourse list order. `default` is the forum's bump order (most recently active first); `created` is newest thread first.  |
| `category` | string |  | Category slug or numeric id (see list_categories). Omit together with `tag` for the site-wide latest list. Pattern: ^[a-z0-9_-]{1,100}$.  |
| `ascending` | boolean |  | Reverse the chosen `order`; needs an explicit `order`.  |
| `title_contains` | string |  | Case-insensitive substring the topic title must contain, e.g. `[hiring]`. Filters the fetched page only.  |

## Details

This API lists topics from the n8n community forum site-wide, by category, or by tag. It returns topics sorted by recent activity or creation date in 30-item pages, along with pagination metadata. All request parameters are optional, allowing callers to filter by category or tag, adjust sort order, page through results, and filter topic titles by substring.

### Use cases

- Monitor newly posted hiring opportunities by querying the jobs category sorted by creation time with a title filter.
- Track the most recently active community discussions site-wide or within a specific category.
- Retrieve discussion threads associated with a specific tag such as workflow-building.
- Page through complete forum archives using the returned page index to sync topic metadata into an external database.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/community-n8n/list-topics" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ascending` | boolean | No | Reverse the chosen `order`; needs an explicit `order`. |
| `category` | string | No | Category slug or numeric id (see list_categories). Omit together with `tag` for the site-wide latest list. Pattern: ^[a-z0-9_-]{1,100}$. |
| `order` | string | No | Discourse list order. `default` is the forum's bump order (most recently active first); `created` is newest thread first. |
| `page` | number | No | 0-based page as the forum counts it; 30 topics per page. |
| `tag` | string | No | Tag slug (e.g. `workflow-building`). Mutually exclusive with `category`. Pattern: ^[a-z0-9_-]{1,100}$. |
| `title_contains` | string | No | Case-insensitive substring the topic title must contain, e.g. `[hiring]`. Filters the fetched page only. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_page": 1,
  "observed_at_ms": 1798438017852,
  "page": 0,
  "page_topic_count": 30,
  "per_page": 30,
  "source_url": "https://community.n8n.io/latest.json?page=0",
  "topics": [
    {
      "archived": false,
      "author_username": null,
      "bumped_at": "2019-09-08T20:50:43.243Z",
      "category_id": 1,
      "closed": true,
      "created_at": "2019-09-07T20:42:57.795Z",
      "has_accepted_answer": false,
      "id": 7,
      "last_posted_at": "2019-09-07T20:42:57.949Z",
      "last_poster_username": "system",
      "like_count": 151,
      "pinned": true,
      "posts_count": 1,
      "reply_count": 0,
      "slug": "welcome-to-the-n8n-community",
      "tags": [],
      "title": "Welcome to the n8n Community!",
      "url": "https://community.n8n.io/t/welcome-to-the-n8n-community/7",
      "views": 22992,
      "visible": true
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `next_page` | The 0-based index of the next page of topics, or null if no further pages are available. |
| `page` | The current 0-based page number returned by the forum. |
| `page_topic_count` | The count of topics included in the current response page. |
| `per_page` | The maximum number of topics fetched per page (30). |
| `topics[].id` | The unique integer identifier of the topic thread. |
| `topics[].category_id` | The integer ID of the category containing the topic. |
| `topics[].title` | The plain-text title string of the topic. |
| `topics[].bumped_at` | ISO 8601 timestamp of the most recent activity or reply in the topic. |
| `topics[].posts_count` | The total number of posts inside the topic, including the initial post and all replies. |
| `topics[].views` | The total number of times the topic has been viewed. |

### Notes

- `category` and `tag` are mutually exclusive; omit both to retrieve the site-wide latest topic list.
- Pagination uses 0-based indexing with 30 items per page; pass the value from `next_page` into `page` to retrieve the subsequent batch.
- The `title_contains` filter is case-insensitive and applies only to the 30 topics on the fetched page rather than filtering globally across the entire forum.
- To find valid identifiers for filtering, use [community-n8n/list-categories](list-categories.md) or [community-n8n/list-tags](list-tags.md).
- Data comes from n8n community forum and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/community-n8n/list-topics.json`](../../../catalog/models/community-n8n/list-topics.json) · Store page: https://www.sandbase.ai/model/community-n8n/list-topics
