# Twitter User Highlights API: pricing, parameters and code examples

`twitter/highlights` · data API · Twitter · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twitter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twitter%2Fhighlights#inspect)

**Price:** variable (reference: $0.0012) · **Modes:** sync

Get posts featured in the Highlights tab of an X (Twitter) profile by handle. Includes full text, engagement metrics, media, and timestamps.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.0012**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Fhighlights#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Fhighlights#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twitter/highlights", "handle": "X"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twitter/highlights', {'handle': 'X'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twitter/highlights", {
  "handle": "X"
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
	result, err := c.Run(ctx, "twitter/highlights", sandbase.Params{
		"handle": "X",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twitter/highlights` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | Opaque pagination cursor from a previous response's nextCursor. Omit for the first page.  |
| `handle` | string | yes | Twitter/X handle without the leading @.  |

## Details

This endpoint returns posts curated in an account's profile Highlights tab, sorted with the newest entries first. It requires a profile handle and accepts an optional cursor parameter for pagination. Each record contains post metrics such as view counts, likes, reposts, bookmarks, and author metadata.

### Use cases

- Monitor top self-selected posts highlighted by brands and public figures.
- Analyze interaction counts and view totals across featured posts from competitors.
- Extract direct links and media attached to an organization's pinned showcase posts.
- Archive historical highlight selections for specific accounts over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twitter/highlights" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"handle": "X"}'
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
    "nextCursor": "cur_Q8VVFpyfkeQ6Yhw4Zv8wAA",
    "tweets": [
      {
        "authorHandle": "X",
        "authorId": "783214",
        "authorImage": "https://pbs.twimg.com/profile_images/1955359038532653056/OSHY3ewP.jpg",
        "authorName": "X",
        "bookmarks": 458,
        "conversationId": "1953209386975019037",
        "createdUtc": 1754516381,
        "id": "1953209386975019037",
        "isPinned": false,
        "isReply": false,
        "lang": "en",
        "likes": 3198,
        "media": [],
        "quotes": 53,
        "replies": 623,
        "retweets": 712,
        "source": null,
        "text": "better ads make X better for everyone\n\nlive now: @elonmusk & the X team talking about the future of advertising on our platform. tap in 👇\nhttps://x.com/i/spa...",
        "url": "https://x.com/X/status/1953209386975019037",
        "views": 4845692
      }
    ]
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `found` | Indicates whether the account was located. |
| `data.nextCursor` | Pagination token to pass into the cursor parameter for fetching the next page. |
| `data.tweets[].id` | Unique string identifier of the post. |
| `data.tweets[].text` | Full text body of the post. |
| `data.tweets[].createdUtc` | Post timestamp expressed in seconds since the Unix epoch. |
| `data.tweets[].views` | Total count of impressions recorded for the post. |
| `data.tweets[].likes` | Number of likes the post has accumulated. |
| `data.tweets[].retweets` | Number of times the post has been reposted. |
| `data.tweets[].bookmarks` | Number of users who added the post to their bookmarks. |

### Notes

- Provide the handle parameter without the leading @ symbol.
- Use the nextCursor string from a previous response in the cursor parameter to retrieve subsequent pages.
- Profile highlights are available only on select accounts, so accounts without highlighted items return an empty list.

### Pricing

Billed at the data source's reported cost for the call, at most $0.0012 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twitter/highlights.json`](../../../catalog/models/twitter/highlights.json) · Store page: https://www.sandbase.ai/model/twitter/highlights
