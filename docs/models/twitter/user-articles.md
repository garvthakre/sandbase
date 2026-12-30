# Twitter User Articles API: pricing, parameters and code examples

`twitter/user-articles` · data API · Twitter · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twitter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twitter%2Fuser-articles#inspect)

**Price:** variable (reference: $0.0012) · **Modes:** sync

List long-form articles posted by a specific Twitter user along with engagement metrics and preview text using their account handle.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.0012**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Fuser-articles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Fuser-articles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twitter/user-articles", "handle": "satyanadella"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twitter/user-articles', {'handle': 'satyanadella'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twitter/user-articles", {
  "handle": "satyanadella"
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
	result, err := c.Run(ctx, "twitter/user-articles", sandbase.Params{
		"handle": "satyanadella",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twitter/user-articles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | Opaque pagination cursor from a previous response's nextCursor. Omit for the first page.  |
| `handle` | string | yes | Twitter/X handle without the leading @.  |

## Details

This endpoint retrieves long-form articles shared by a Twitter account, sorted from newest to oldest. Each entry includes the article title, preview snippet, associated tweet details, and engagement counts. It requires a Twitter handle and supports optional cursor-based pagination.

### Use cases

- Track long-form content releases and reading material from industry leaders.
- Monitor bookmark, like, and repost metrics on extended essays shared on the platform.
- Archive article titles and preview text for competitor content research.
- Build an external index of thought leadership pieces shared by specific accounts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twitter/user-articles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"handle": "satyanadella"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `handle` | string | Yes | Twitter/X handle without the leading @. |
| `cursor` | string | No | Opaque pagination cursor from a previous response's nextCursor. Omit for the first page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "nextCursor": "cur_iZMCKP30Vgf6Xw6a-Ltj-w",
    "tweets": [
      {
        "articleId": "2137185624939544576",
        "authorHandle": "satyanadella",
        "authorId": "20571756",
        "authorImage": "https://pbs.twimg.com/profile_images/1221837516816306177/_Ld4un5A_200x200.jpg",
        "authorName": "Satya Nadella",
        "bookmarks": 28913,
        "conversationId": null,
        "createdUtc": 1798385954,
        "id": "2137211713187713495",
        "isPinned": null,
        "isReply": false,
        "lang": null,
        "likes": 15106,
        "media": [],
        "previewText": "I've been reading Ada Palmer's Inventing the Renaissance: The Myth of a Golden Age. It has me reflecting on how the age of AI will be remembered and, more im...",
        "quotes": 1215,
        "replies": 759,
        "retweets": 2262,
        "source": null,
        "text": "https://x.com/i/article/2137185624939544576",
        "title": "A Golden Age for the Living",
        "url": "https://x.com/satyanadella/status/2137211713187713495",
        "views": 5436091
      }
    ]
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data.nextCursor` | Pagination token to supply in subsequent requests for the next page of results. |
| `data.tweets[].articleId` | Unique numeric identifier for the long-form article. |
| `data.tweets[].title` | Headline or title of the long-form article. |
| `data.tweets[].previewText` | Beginning text excerpt of the article content. |
| `data.tweets[].id` | Unique identifier of the tweet announcing the article. |
| `data.tweets[].createdUtc` | Timestamp indicating when the post appeared, in seconds since Unix epoch. |
| `data.tweets[].likes` | Total count of likes received by the tweet. |
| `data.tweets[].bookmarks` | Total count of bookmarks recorded for the tweet. |
| `data.tweets[].views` | Number of impressions received by the tweet. |
| `found` | Boolean status indicating whether the requested user account was located. |

### Notes

- Supply the handle without a leading @ symbol.
- Pass the nextCursor string into the cursor parameter to retrieve older articles.
- Omit the cursor parameter on the first request to retrieve the newest results.

### Pricing

Billed at the data source's reported cost for the call, at most $0.0012 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twitter/user-articles.json`](../../../catalog/models/twitter/user-articles.json) · Store page: https://www.sandbase.ai/model/twitter/user-articles
