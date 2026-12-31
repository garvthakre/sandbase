# Hacker News Item Details API: pricing, parameters and code examples

`news-ycombinator/get-item` · data API · Hacker News · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hacker-news.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=news-ycombinator%2Fget-item#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Details or freshest score/flags of one known item; follow `kids` or `parent` for thread navigation.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=news-ycombinator%2Fget-item#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=news-ycombinator%2Fget-item#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "news-ycombinator/get-item", "id": 51087429}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('news-ycombinator/get-item', {'id': 51087429})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("news-ycombinator/get-item", {
  "id": 51087429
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
	result, err := c.Run(ctx, "news-ycombinator/get-item", sandbase.Params{
		"id": 51087429,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/news-ycombinator/get-item` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number |  | HN item id (news.ycombinator.com/item?id=<id>)  |
| `url` | string |  | Alternative to `id`: an item page URL such as https://news.ycombinator.com/item?id=49938521  |

## Details

Returns details and status flags for a single Hacker News item, including stories, comments, jobs, polls, and poll options. Requests accept either a numeric item ID or a standard Hacker News item URL. The response provides author information, score, direct child item IDs, submission timestamps, and moderation flags.

### Use cases

- Checking the latest score, comment count, and title of a specific story.
- Reading the text and author of an individual comment or job posting.
- Fetching direct reply IDs from the kids array to manually traverse a discussion thread.
- Checking whether a submission or comment has been marked as dead or deleted.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/news-ycombinator/get-item" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 51087429}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | No | HN item id (news.ycombinator.com/item?id=<id>) |
| `url` | string | No | Alternative to `id`: an item page URL such as https://news.ycombinator.com/item?id=49938521 |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://hacker-news.firebaseio.com/v0/item/51087429.json",
  "by": "hellcow",
  "dead": false,
  "deleted": false,
  "descendants": 51,
  "hn_url": "https://news.ycombinator.com/item?id=51087429",
  "id": 51087429,
  "kids": [
    51090208
  ],
  "observed_at_ms": 1798476370915,
  "parent": null,
  "parts": [],
  "poll": null,
  "score": 288,
  "text": null,
  "time": 1798465303,
  "time_iso": "2026-12-28T13:41:43Z",
  "title": "OpenSSH 10.7 Released",
  "type": "story",
  "url": "https://www.openssh.org/releasenotes.html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numeric identifier of the Hacker News item. |
| `type` | The item classification, such as story, comment, job, poll, or pollopt. |
| `by` | The username of the account that posted the item. |
| `score` | The current net upvote score of the item. |
| `descendants` | The total count of all nested comments beneath the item. |
| `kids[]` | A numeric identifier for a direct child comment or reply. |
| `time_iso` | The publication timestamp formatted as an ISO 8601 UTC string. |
| `dead` | Boolean flag showing whether the item was killed by moderators or user flags. |
| `deleted` | Boolean flag showing whether the item was removed by its author or an administrator. |

### Notes

- Provide either id as an integer or url as a string matching a news.ycombinator.com item link.
- If the specified item ID does not exist, the endpoint returns a not found response.
- To retrieve an entire conversation tree in a single query rather than walking kids recursively, use [news-ycombinator/get-comments](get-comments.md).
- To view information on the author listed in the by field, call [news-ycombinator/get-user](get-user.md).
- Data comes from Hacker News and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/news-ycombinator/get-item.json`](../../../catalog/models/news-ycombinator/get-item.json) · Store page: https://www.sandbase.ai/model/news-ycombinator/get-item
