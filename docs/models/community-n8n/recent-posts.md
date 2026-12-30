# n8n community forum Recent Posts API: pricing, parameters and code examples

`community-n8n/recent-posts` · data API · n8n community forum · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/n8n-community-forum.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=community-n8n%2Frecent-posts#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A cheap change feed: what was posted in the last minutes/hours anywhere on the forum.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=community-n8n%2Frecent-posts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=community-n8n%2Frecent-posts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "community-n8n/recent-posts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('community-n8n/recent-posts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("community-n8n/recent-posts", {});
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
	result, err := c.Run(ctx, "community-n8n/recent-posts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/community-n8n/recent-posts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | How many of the newest posts to return (1-50).  |
| `include_html` | boolean |  | Also return each post's cooked HTML as `html`.  |

## Details

This API retrieves the most recent posts published across the entire n8n community forum, returning post text, author usernames, and topic details. It accepts optional parameters to limit the number of returned items and to toggle rendered HTML output.

### Use cases

- Polling for newly posted messages to trigger alerts in team chat channels.
- Streaming community interactions into internal moderation or support triage queues.
- Ingesting fresh discussion posts into search indexes or knowledge base synchronizers.
- Tracking brand, workflow, or node mentions in discussions as they happen.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/community-n8n/recent-posts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_html` | boolean | No | Also return each post's cooked HTML as `html`. |
| `limit` | number | No | How many of the newest posts to return (1-50). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "feed_size": 50,
  "observed_at_ms": 1798438019525,
  "posts": [
    {
      "accepted_answer": false,
      "category_id": 6,
      "created_at": "2026-12-28T06:06:25.951Z",
      "id": 633564,
      "like_count": 0,
      "name": "",
      "post_number": 12,
      "post_type": 1,
      "reads": 1,
      "reply_count": 0,
      "reply_to_post_number": 11,
      "score": 0,
      "text": "Good questions, and one correction to how I put it. From the SDK docs, the terms check is done by the client library: it reads the escrow before claiming and...",
      "topic_id": 332983,
      "topic_slug": "inspect-an-x402-http-402-quote-in-n8n-without-signing-a-payment",
      "topic_title": "Inspect an x402 HTTP 402 quote in n8n without signing a payment",
      "updated_at": "2026-12-28T06:06:25.951Z",
      "url": "https://community.n8n.io/t/inspect-an-x402-http-402-quote-in-n8n-without-signing-a-payment/332983/12",
      "user_id": 213481,
      "username": "Escro.ai"
    }
  ],
  "source_url": "https://community.n8n.io/posts.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of posts returned in this response batch. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the post snapshot was taken. |
| `posts[].id` | Unique integer identifier for the forum post. |
| `posts[].topic_id` | Unique integer identifier for the parent topic thread. |
| `posts[].topic_title` | Title of the topic thread in plain text. |
| `posts[].text` | Plain-text content of the post. |
| `posts[].created_at` | Post creation date and time in ISO 8601 UTC format. |
| `posts[].reply_to_post_number` | The sequential post number within the topic that this message replies to, or null if it does not target a specific post. |
| `posts[].url` | Direct URL pointing to the post on community.n8n.io. |

### Notes

- The `limit` parameter supports values from 1 to 50; the endpoint does not support offset-based pagination beyond the latest 50 posts.
- Setting `include_html` to true adds an `html` field containing formatted HTML markup alongside the standard plain-text `text` field.
- To retrieve the entire message thread for a given post, pass `topic_id` to [community-n8n/get-topic](get-topic.md).
- Data comes from n8n community forum and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/community-n8n/recent-posts.json`](../../../catalog/models/community-n8n/recent-posts.json) · Store page: https://www.sandbase.ai/model/community-n8n/recent-posts
