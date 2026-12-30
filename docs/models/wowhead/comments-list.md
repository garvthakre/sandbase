# Wowhead Comments List API: pricing, parameters and code examples

`wowhead/comments-list` · data API · Wowhead · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wowhead.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wowhead%2Fcomments-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read public comments from a Wowhead guide, news article or database page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Fcomments-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Fcomments-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wowhead/comments-list", "url": "https://www.wowhead.com/guide/reputation/achievements/the-exalted-an-overview-of-all-reputations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wowhead/comments-list', {'url': 'https://www.wowhead.com/guide/reputation/achievements/the-exalted-an-overview-of-all-reputations'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wowhead/comments-list", {
  "url": "https://www.wowhead.com/guide/reputation/achievements/the-exalted-an-overview-of-all-reputations"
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
	result, err := c.Run(ctx, "wowhead/comments-list", sandbase.Params{
		"url": "https://www.wowhead.com/guide/reputation/achievements/the-exalted-an-overview-of-all-reputations",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wowhead/comments-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Url.  |
| `limit` | number |  | Limit.  |
| `offset` | number |  | Zero-based offset; pass next_offset from the prior response.  |

## Details

This API retrieves public comments and embedded replies from any Wowhead guide, news article, or database page. It requires the target Wowhead URL and supports offset pagination using limit and offset parameters. Results are sorted by comment ID and retain game-version data tree identifiers.

### Use cases

- Extract community feedback and gameplay tips from Wowhead guides.
- Monitor user discussions on newly published Wowhead news articles.
- Gather user-submitted corrections and strategies for database item or quest pages.
- Archive historical player discourse across different World of Warcraft game expansions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wowhead/comments-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.wowhead.com/guide/reputation/achievements/the-exalted-an-overview-of-all-reputations"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `offset` | number | No | Zero-based offset; pass next_offset from the prior response. |
| `url` | string | Yes | Url. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "comments": [
    {
      "author": "hatman555",
      "body_markup": "As the title suggests, this guide makes for a good overview. Used as check list and a basic start for all the reps in the game people can get a 1,000 foot vi...",
      "data_tree": 1,
      "id": 1481225,
      "posted_at": "2011-07-27T23:04:35-05:00",
      "replies": [
        {
          "author": "659423",
          "body_markup": "i don't mean to be a jerk but shouldn't it be 8/10 overall. The overall is an average of all the areas that are being judged and if you do the avg of 7 and 9...",
          "comment_id": 1481225,
          "data_tree": 1,
          "id": 712827,
          "posted_at": "2013-12-06T15:04:08-06:00",
          "url": "https://www.wowhead.com/guide/reputation/achievements/the-exalted-an-overview-of-all-reputations#comments:id=1481225:reply=712827"
        }
      ],
      "replies_complete": true,
      "reply_count": 4,
      "url": "https://www.wowhead.com/guide/reputation/achievements/the-exalted-an-overview-of-all-reputations#comments:id=1481225"
    }
  ],
  "count": 20,
  "coverage": "Comments embedded in the public page. Fetch comment_replies when replies_complete is false; null means the source does not declare a reply total.",
  "next_offset": 20,
  "observed_at_ms": 1798442632260,
  "offset": 0,
  "total": 63,
  "url": "https://www.wowhead.com/guide/reputation/achievements/the-exalted-an-overview-of-all-reputations"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `comments[].id` | Unique integer identifier for the comment. |
| `comments[].author` | Username of the account that authored the comment. |
| `comments[].body_markup` | Raw text content of the comment, including markup formatting. |
| `comments[].posted_at` | Publication timestamp formatted as an ISO 8601 string with a UTC offset. |
| `comments[].data_tree` | Integer identifier representing the game version or expansion context for the comment. |
| `comments[].replies_complete` | Boolean indicating whether all replies are included in the embedded replies array. |
| `comments[].reply_count` | Total number of replies associated with this comment, or null if the page does not declare a total. |
| `comments[].replies[].id` | Unique integer identifier for the specific reply. |
| `next_offset` | Integer offset value to pass into the next request to fetch the subsequent page of comments. |
| `total` | Total number of top-level comments available on the page. |

### Notes

- Pagination uses zero-based offset and limit parameters; pass next_offset into offset for sequential pages.
- When comments[].replies_complete is false, fetch the remaining nested replies using [wowhead/comment-replies](comment-replies.md) with the URL and comment ID.
- Coverage is restricted to public comments directly embedded in the rendered HTML of the target Wowhead page.
- Data comes from Wowhead and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wowhead/comments-list.json`](../../../catalog/models/wowhead/comments-list.json) · Store page: https://www.sandbase.ai/model/wowhead/comments-list
