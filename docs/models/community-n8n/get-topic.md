# n8n community forum Get Topic API: pricing, parameters and code examples

`community-n8n/get-topic` · data API · n8n community forum · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/n8n-community-forum.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=community-n8n%2Fget-topic#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read a job thread found by list_topics or search: the full posting text and the replies.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=community-n8n%2Fget-topic#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=community-n8n%2Fget-topic#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "community-n8n/get-topic", "topic_id": 7}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('community-n8n/get-topic', {'topic_id': 7})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("community-n8n/get-topic", {
  "topic_id": 7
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
	result, err := c.Run(ctx, "community-n8n/get-topic", sandbase.Params{
		"topic_id": 7,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/community-n8n/get-topic` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Topic URL, https://community.n8n.io/t/{slug}/{id}[/{post}]. Mutually exclusive with `topic_id`.  |
| `page` | number |  | 1-based chunk of posts (20 per chunk).  |
| `topic_id` | number |  | Discourse topic id.  |
| `include_html` | boolean |  | Also return each post's cooked HTML as `html`.  |

## Details

This API retrieves a single discussion topic from the n8n community forum along with its metadata and a paginated batch of posts. It accepts either a numeric topic ID or a full topic URL, with options to paginate through replies and toggle HTML content rendering.

### Use cases

- Read the full problem description and accepted solution for a solved support thread.
- Ingest job board posts and candidate responses discovered via search queries.
- Track engagement metrics like views, likes, and reply counts for community feature requests.
- Back up thread conversations into external support ticketing systems or knowledge bases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/community-n8n/get-topic" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"topic_id": 7}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_html` | boolean | No | Also return each post's cooked HTML as `html`. |
| `page` | number | No | 1-based chunk of posts (20 per chunk). |
| `topic_id` | number | No | Discourse topic id. |
| `url` | string | No | Topic URL, https://community.n8n.io/t/{slug}/{id}[/{post}]. Mutually exclusive with `topic_id`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "archived": false,
  "author": {
    "id": -1,
    "name": "system",
    "username": "system"
  },
  "category_id": 1,
  "chunk_size": 20,
  "closed": true,
  "created_at": "2019-09-07T20:42:57.795Z",
  "has_accepted_answer": false,
  "id": 7,
  "last_posted_at": "2019-09-07T20:42:57.949Z",
  "like_count": 151,
  "next_page": null,
  "observed_at_ms": 1798442696767,
  "page": 1,
  "participant_count": 1,
  "pinned": true,
  "post_ids": [
    10
  ],
  "posts": [
    {
      "accepted_answer": false,
      "created_at": "2019-09-07T20:42:57.949Z",
      "id": 10,
      "like_count": 151,
      "name": "system",
      "post_number": 1,
      "post_type": 1,
      "reads": 4462,
      "reply_count": 0,
      "reply_to_post_number": null,
      "score": 12802.6,
      "text": "Welcome to the community! Here we talk about everything related to n8n.\n\nIn case you are new to n8n here some links to get you started:\n\n- Discord Channel\n- ...",
      "topic_id": 7,
      "updated_at": "2022-12-29T01:48:50.139Z",
      "url": "https://community.n8n.io/t/welcome-to-the-n8n-community/7/1",
      "user_id": -1,
      "username": "system"
    }
  ],
  "posts_count": 1,
  "reply_count": 0,
  "slug": "welcome-to-the-n8n-community",
  "tags": [],
  "title": "Welcome to the n8n Community!",
  "url": "https://community.n8n.io/t/welcome-to-the-n8n-community/7",
  "views": 22992,
  "visible": true,
  "word_count": 118
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique integer identifier for the forum topic. |
| `title` | Headline title of the forum thread. |
| `author.username` | Discourse username of the user who started the topic. |
| `category_id` | Numeric ID of the forum category the topic belongs to. |
| `views` | Total count of times this topic has been viewed. |
| `next_page` | Page number for the next batch of posts, or null if on the final page. |
| `posts[].id` | Unique integer identifier for an individual post within the topic. |
| `posts[].post_number` | Sequential position of the post inside the thread, starting at 1 for the original post. |
| `posts[].text` | Plain text content of the post. |
| `posts[].accepted_answer` | Boolean flag indicating whether the post was marked as the accepted solution. |

### Notes

- The parameters `topic_id` and `url` are mutually exclusive; provide one or the other to identify the thread.
- Posts are returned in chunks of 20; use the integer value from `next_page` as the `page` parameter to load subsequent replies.
- Set `include_html` to true if you need the rendered HTML markup for each post rather than plain text.
- To discover thread IDs to inspect with this endpoint, use [community-n8n/list-topics](list-topics.md) or [community-n8n/search](search.md).
- Data comes from n8n community forum and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/community-n8n/get-topic.json`](../../../catalog/models/community-n8n/get-topic.json) · Store page: https://www.sandbase.ai/model/community-n8n/get-topic
