# Twitter Hidden Replies API: pricing, parameters and code examples

`twitter/hidden-replies` · data API · Twitter · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twitter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twitter%2Fhidden-replies#inspect)

**Price:** variable (reference: $0.0007) · **Modes:** sync

List replies that the author hid on any public X post by providing the target post URL.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.0007**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Fhidden-replies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Fhidden-replies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twitter/hidden-replies", "url": "https://x.com/Starbucks/status/1887644358511321371"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twitter/hidden-replies', {'url': 'https://x.com/Starbucks/status/1887644358511321371'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twitter/hidden-replies", {
  "url": "https://x.com/Starbucks/status/1887644358511321371"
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
	result, err := c.Run(ctx, "twitter/hidden-replies", sandbase.Params{
		"url": "https://x.com/Starbucks/status/1887644358511321371",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twitter/hidden-replies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full URL of the X (Twitter) post whose hidden replies to list (e.g. https://x.com/Starbucks/status/1887644358511321371).  |
| `cursor` | string |  | Opaque pagination cursor from a previous response's nextCursor. Omit for the first page; pass it to fetch the next page of hidden replies.  |

## Details

This endpoint returns records of replies hidden by the author of a public X (Twitter) post. Each record includes the reply text, author details, post timestamp, and engagement counts. Requests require the full URL of the post and support cursor-based pagination.

### Use cases

- Analyze brand moderation behavior by reviewing critical feedback hidden on corporate announcements.
- Audit public discourse on high-profile posts to identify filtered perspectives.
- Track community sentiment and common complaints suppressed on official accounts.
- Archive hidden discussions for social media research and content analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twitter/hidden-replies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://x.com/Starbucks/status/1887644358511321371"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Full URL of the X (Twitter) post whose hidden replies to list (e.g. https://x.com/Starbucks/status/1887644358511321371). |
| `cursor` | string | No | Opaque pagination cursor from a previous response's nextCursor. Omit for the first page; pass it to fetch the next page of hidden replies. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "items": [
      {
        "authorHandle": "doeissa",
        "authorName": "dorissa",
        "createdUtc": 1738905357,
        "id": "1887732005770559504",
        "likeCount": 0,
        "quoteCount": 0,
        "replyCount": 0,
        "repostCount": 0,
        "text": "@Starbucks Pinned tweet was a big mistake, you union busting fucks",
        "url": "https://x.com/doeissa/status/1887732005770559504",
        "viewCount": 55
      }
    ],
    "nextCursor": null
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `found` | Indicates whether the target post was located. |
| `data.items[]` | List of reply records that were hidden by the post author. |
| `data.items[].id` | Unique numeric identifier of the hidden reply post. |
| `data.items[].authorHandle` | Username handle of the account that posted the reply. |
| `data.items[].authorName` | Display name of the account that posted the reply. |
| `data.items[].text` | Full text content of the hidden reply. |
| `data.items[].createdUtc` | Unix timestamp in seconds when the reply was posted. |
| `data.items[].likeCount` | Total number of likes on the hidden reply. |
| `data.items[].url` | Direct URL to the hidden reply on X. |
| `data.nextCursor` | Opaque pagination token for retrieving the next page of results, or null if no more pages exist. |

### Notes

- Requires the full post URL including the status ID in the url parameter.
- Pass the nextCursor value into the cursor parameter to fetch subsequent pages.
- Returns an empty items list when the target post has no hidden replies.

### Pricing

Billed at the data source's reported cost for the call, at most $0.0007 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twitter/hidden-replies.json`](../../../catalog/models/twitter/hidden-replies.json) · Store page: https://www.sandbase.ai/model/twitter/hidden-replies
