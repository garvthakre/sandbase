# Kaggle Discussion API: pricing, parameters and code examples

`kaggle/discussion` · data API · Kaggle · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kaggle.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kaggle%2Fdiscussion#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The text of a discussion, or comments on a notebook or report-up.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kaggle%2Fdiscussion#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kaggle%2Fdiscussion#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kaggle/discussion", "topic_id": 773131}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kaggle/discussion', {'topic_id': 773131})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kaggle/discussion", {
  "topic_id": 773131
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
	result, err := c.Run(ctx, "kaggle/discussion", sandbase.Params{
		"topic_id": 773131,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kaggle/discussion` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Address of the discussion, e.g. https://www.kaggle.com/competitions/titanic/discussion/429948.  |
| `page` | number |  | Page, from 1.  |
| `topic_id` | number |  | Number at the end of a discussion's address, e.g. 429948; also given by discussions, notebook and writeup. Give this or url.  |

## Details

This API returns the full content of a single Kaggle discussion thread, including the opening post, thread metadata, and user comments with reply hierarchies. It requires either a numeric topic identifier or the full discussion URL, along with an optional page number for paginating through comments.

### Use cases

- Extracting community discussions, questions, and staff responses from a competition forum.
- Reading comments posted on specific notebooks or competition write-ups using their topic identifier.
- Tracking upvote counts and user sentiment across popular Kaggle discussion threads.
- Archiving technical explanations and code snippets shared in forum replies.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kaggle/discussion" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"topic_id": 773131}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page, from 1. |
| `topic_id` | number | No | Number at the end of a discussion's address, e.g. 429948; also given by discussions, notebook and writeup. Give this or url. |
| `url` | string | No | Address of the discussion, e.g. https://www.kaggle.com/competitions/titanic/discussion/429948. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "author": {
    "name": "José A. Guerrero",
    "tier": "grandmaster",
    "username": "blindape"
  },
  "comments": [
    {
      "author": {
        "name": "Ryan Holbrook",
        "tier": "staff",
        "username": "ryanholbrook"
      },
      "comment_id": 3578060,
      "deleted": false,
      "posted_at": "2026-12-28T15:29:17.577Z",
      "reply_to": null,
      "text": "Hi everyone,\n\nThanks for flagging. I can confirm that the high scoring submissions are not exploiting a data leak.",
      "votes": 9
    }
  ],
  "count": 36,
  "first_post": {
    "author": {
      "name": "José A. Guerrero",
      "tier": "grandmaster",
      "username": "blindape"
    },
    "comment_id": 3577154,
    "posted_at": "2026-12-27T10:34:23.110Z",
    "text": "Thanks to the organizers for an interesting competition. I haven't competed in a while, but the evolution of this leaderboard reminds me of earlier competiti..."
  },
  "next_page": null,
  "observed_at_ms": 1798478162977,
  "page": 1,
  "place": "novartis-breastcancer",
  "posted_at": "2026-12-27T10:34:23.110103600Z",
  "title": "Yet another data leak competition?",
  "topic_id": 773131,
  "total": 36,
  "url": "https://www.kaggle.com/competitions/novartis-breastcancer/discussion/773131",
  "votes": 59
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The title of the discussion thread. |
| `topic_id` | The unique numeric identifier for the discussion topic. |
| `first_post.text` | The full text content of the original opening post. |
| `first_post.author.username` | The Kaggle username of the original poster. |
| `comments[].comment_id` | The unique numeric identifier of the comment. |
| `comments[].reply_to` | The comment_id that this comment directly responds to, or null for top-level comments. |
| `comments[].text` | The markdown or text content of the comment. |
| `comments[].votes` | The number of upvotes the comment has received. |
| `total` | The total number of comments across the entire discussion thread. |
| `next_page` | The next page index to query, or null if there are no further comments. |

### Notes

- Requests must provide either `topic_id` or `url` to identify the thread.
- Comments are returned in batches of up to 50 items per page; increment the `page` parameter when `next_page` is not null.
- Topic identifiers can be discovered via [kaggle/discussions](discussions.md), or retrieved from notebooks and reports using [kaggle/notebook](notebook.md) and [kaggle/writeup](writeup.md).
- Data comes from Kaggle and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kaggle/discussion.json`](../../../catalog/models/kaggle/discussion.json) · Store page: https://www.sandbase.ai/model/kaggle/discussion
