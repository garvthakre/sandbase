# Wowhead Comment Replies API: pricing, parameters and code examples

`wowhead/comment-replies` · data API · Wowhead · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wowhead.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wowhead%2Fcomment-replies#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Retrieve the complete public reply array for a comment from comments_list, including replies omitted from the page preview.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Fcomment-replies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Fcomment-replies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wowhead/comment-replies", "comment_id": 3071632, "url": "https://www.wowhead.com/forever/item=19019"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wowhead/comment-replies', {'comment_id': 3071632, 'url': 'https://www.wowhead.com/forever/item=19019'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wowhead/comment-replies", {
  "comment_id": 3071632,
  "url": "https://www.wowhead.com/forever/item=19019"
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
	result, err := c.Run(ctx, "wowhead/comment-replies", sandbase.Params{
		"comment_id": 3071632,
		"url": "https://www.wowhead.com/forever/item=19019",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wowhead/comment-replies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Url.  |
| `comment_id` | number | yes | Comment id.  |

## Details

This API retrieves the complete array of public replies posted to a specific Wowhead comment, including those omitted from truncated page views. It requires the parent comment ID and the original Wowhead entity URL to maintain the correct game version context. Each returned entry provides the reply content, author name, timestamp, and permalink.

### Use cases

- Expanding nested discussion threads discovered when fetching primary comments via the comment list endpoint.
- Archiving player advice and historical gameplay context attached to legacy item and quest comments.
- Tracking community answers to player questions on specific database entries across different game expansions.
- Extracting discussion thread text for sentiment analysis and community knowledge base compilation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wowhead/comment-replies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"comment_id": 3071632, "url": "https://www.wowhead.com/forever/item=19019"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `comment_id` | number | Yes | Comment id. |
| `url` | string | Yes | Url. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "comment_id": 3071632,
  "count": 10,
  "observed_at_ms": 1798442631235,
  "replies": [
    {
      "author": "Allakhazam",
      "body_markup": "Why is this useless for a Rogue?",
      "comment_id": 3071632,
      "data_tree": 1,
      "id": 1281712,
      "posted_at": "2005-07-07T03:26:29-05:00",
      "url": "https://www.wowhead.com/forever/item=19019#comments:id=3071632:reply=1281712"
    }
  ],
  "url": "https://www.wowhead.com/forever/item=19019"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `comment_id` | The numeric identifier of the parent comment. |
| `count` | The total number of replies returned for the parent comment. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the replies were retrieved. |
| `url` | The source page URL specifying the game branch and database entry. |
| `replies[].id` | The unique numeric identifier of the reply. |
| `replies[].author` | The username of the user who posted the reply. |
| `replies[].body_markup` | The text body of the reply, including internal formatting markup. |
| `replies[].posted_at` | The publication date and time formatted as an ISO 8601 string with a UTC offset. |
| `replies[].url` | The direct permalink URL anchoring directly to the reply on Wowhead. |

### Notes

- Parent comment identifiers and base URLs can be sourced directly using [wowhead/comments-list](comments-list.md).
- The `url` field must include the exact branch path (such as `/forever/` or standard modern prefixes) to match the database version of the target comment.
- Replies are delivered in a single flat array without pagination.
- Data comes from Wowhead and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wowhead/comment-replies.json`](../../../catalog/models/wowhead/comment-replies.json) · Store page: https://www.sandbase.ai/model/wowhead/comment-replies
