# Reddit Comment Details API: pricing, parameters and code examples

`reddit/comment` · data API · Reddit · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/reddit.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=reddit%2Fcomment#inspect)

**Price:** variable (reference: $0.00282) · **Modes:** sync

Get detailed data for a specific Reddit comment using its permalink URL. Returns comment text, author username, score, timestamp, and parent post context.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.00282**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=reddit%2Fcomment#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=reddit%2Fcomment#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "reddit/comment", "url": "https://www.reddit.com/r/pics/comments/1xwxo1e/comment/19sogasefdc5g/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('reddit/comment', {'url': 'https://www.reddit.com/r/pics/comments/1xwxo1e/comment/19sogasefdc5g/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("reddit/comment", {
  "url": "https://www.reddit.com/r/pics/comments/1xwxo1e/comment/19sogasefdc5g/"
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
	result, err := c.Run(ctx, "reddit/comment", sandbase.Params{
		"url": "https://www.reddit.com/r/pics/comments/1xwxo1e/comment/19sogasefdc5g/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/reddit/comment` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Reddit comment permalink, e.g. "https://www.reddit.com/r/pics/comments/1xwxo1e/comment/19sogasefdc5g/".  |

## Details

This endpoint retrieves metadata and content for an individual Reddit comment based on its full permalink URL. The response includes the comment body, author, upvote score, and creation timestamp. It also provides the ID and title of the associated submission.

### Use cases

- Extract specific user responses for sentiment analysis and NLP training datasets.
- Verify the current upvote score and context of referenced Reddit comments.
- Archive noteworthy discussion points alongside their original post titles.
- Monitor community feedback on specific linked comments across various subreddits.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/reddit/comment" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.reddit.com/r/pics/comments/1xwxo1e/comment/19sogasefdc5g/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Reddit comment permalink, e.g. "https://www.reddit.com/r/pics/comments/1xwxo1e/comment/19sogasefdc5g/". |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "author": "ennuiui",
    "body": "“Oh, big stretch!”",
    "createdUtc": 1794756078,
    "id": "19sogasefdc5g",
    "parentId": null,
    "postId": "1xwxo1e",
    "postTitle": "[OC] Dog drawing by me",
    "score": 2684,
    "subreddit": "pics",
    "url": "https://www.reddit.com/r/pics/comments/1xwxo1e/comment/19sogasefdc5g/"
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data.author` | Username of the Reddit user who posted the comment. |
| `data.body` | Full text content of the comment. |
| `data.createdUtc` | Unix timestamp in seconds indicating when the comment was posted. |
| `data.id` | Unique alphanumeric identifier for the comment. |
| `data.parentId` | Identifier of the parent comment, or null if the comment is a direct reply to the post. |
| `data.postId` | Unique identifier of the post containing the comment. |
| `data.postTitle` | Title of the submission on which the comment was posted. |
| `data.score` | Net score representing total upvotes minus downvotes. |
| `data.subreddit` | Name of the subreddit where the comment was posted. |
| `found` | Boolean flag indicating whether the comment was located. |

### Notes

- The url parameter must be a complete Reddit comment permalink including the subreddit, post ID, and comment ID.
- If the target comment cannot be located, the found field returns false.
- The parentId field returns null for top-level comments directly responding to the main post.

### Pricing

Billed at the data source's reported cost for the call, at most $0.00282 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/reddit/comment.json`](../../../catalog/models/reddit/comment.json) · Store page: https://www.sandbase.ai/model/reddit/comment
