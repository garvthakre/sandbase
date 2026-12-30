# Wowhead Forum Topic API: pricing, parameters and code examples

`wowhead/forum-topic` · data API · Wowhead · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wowhead.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wowhead%2Fforum-topic#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read a thread found through forum_topics, a pasted topic URL or a last_post link.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Fforum-topic#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Fforum-topic#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wowhead/forum-topic", "id": 2}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wowhead/forum-topic', {'id': 2})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wowhead/forum-topic", {
  "id": 2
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
	result, err := c.Run(ctx, "wowhead/forum-topic", sandbase.Params{
		"id": 2,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wowhead/forum-topic` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number |  | Topic id, e.g. 210824.  |
| `url` | string |  | Alternatively, a topic URL (`/forums/topic/{slug}-{id}`, `/forums/topic/{id}`, legacy `/forums&topic={id}`); its `?page=` is honored.  |
| `page` | number |  | 1-based page; overrides the URL's page. A page past `total_pages` is `not_found`.  |

## Details

Returns a single page of posts from a public Wowhead forum thread, including the subject, board details, post count, and pagination info. It requires either a numeric topic ID or a Wowhead topic URL, with an optional 1-based page number to navigate multi-page threads.

### Use cases

- Load and render full discussion threads discovered via [wowhead/forum-topics](forum-topics.md).
- Parse user-submitted forum URLs to extract discussion metadata and replies.
- Monitor specific thread IDs for community feedback and moderator interventions.
- Archive historical forum posts along with edit timestamps and original author attribution.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wowhead/forum-topic" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 2}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | No | Topic id, e.g. 210824. |
| `page` | number | No | 1-based page; overrides the URL's page. A page past `total_pages` is `not_found`. |
| `url` | string | No | Alternatively, a topic URL (`/forums/topic/{slug}-{id}`, `/forums/topic/{id}`, legacy `/forums&topic={id}`); its `?page=` is honored. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "board_id": 99,
  "board_name": "WoW General",
  "count": 1,
  "id": 2,
  "next_page": null,
  "observed_at_ms": 1798442635029,
  "page": 1,
  "posts": [
    {
      "author": "Ashelia",
      "body_markup": "Welcome to the Wowhead forums—we're happy to have you here! =)\n\nAs a longstanding community, these forums serve as a lively place for our members to particip...",
      "edited_at": null,
      "edited_by": null,
      "id": 2,
      "is_original_poster": true,
      "moderator_response": {
        "author": "",
        "body_markup": ""
      },
      "posted_at": "2007-09-23T22:30:39-05:00",
      "url": "https://www.wowhead.com/forums/topic/welcome-to-the-wowhead-forums-rules-and-guidelines-2#p2"
    }
  ],
  "reply_count": 0,
  "subject": "Welcome to the Wowhead Forums! (Rules and Guidelines)",
  "topic_url": "https://www.wowhead.com/forums/topic/welcome-to-the-wowhead-forums-rules-and-guidelines-2",
  "total_pages": 1,
  "url": "https://www.wowhead.com/forums/topic/welcome-to-the-wowhead-forums-rules-and-guidelines-2"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `board_name` | The name of the forum category or board where the topic is located. |
| `subject` | The title or subject line of the forum thread. |
| `page` | The current 1-based page number of posts being viewed. |
| `total_pages` | The total number of pages available in the thread. |
| `posts[].author` | The username of the account that authored the post. |
| `posts[].body_markup` | The raw text content and formatting markup of the post. |
| `posts[].posted_at` | The ISO 8601 timestamp with timezone offset indicating when the post was published. |
| `posts[].is_original_poster` | Boolean flag indicating whether the post author created the topic thread. |
| `posts[].moderator_response.body_markup` | The text content of any moderator note or action attached to the post, or empty if none. |

### Notes

- Provide either `id` as an integer or `url` as a Wowhead topic URL; URLs can use standard slugs (`/forums/topic/{slug}-{id}`) or legacy formats (`/forums&topic={id}`).
- Pagination uses 1-based indexing with up to 20 posts per page; requesting a `page` value greater than `total_pages` results in a `not_found` error.
- Thread listings can be discovered using [wowhead/forum-topics](forum-topics.md) before querying individual topic details.
- Data comes from Wowhead and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wowhead/forum-topic.json`](../../../catalog/models/wowhead/forum-topic.json) · Store page: https://www.sandbase.ai/model/wowhead/forum-topic
