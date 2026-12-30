# Twitter Community Media Posts API: pricing, parameters and code examples

`twitter/community-media` · data API · Twitter · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twitter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twitter%2Fcommunity-media#inspect)

**Price:** variable (reference: $0.0007) · **Modes:** sync

Get posts from the Media tab of a public X community using its URL.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.0007**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Fcommunity-media#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Fcommunity-media#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twitter/community-media", "url": "https://x.com/i/communities/1926186499399139650"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twitter/community-media', {'url': 'https://x.com/i/communities/1926186499399139650'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twitter/community-media", {
  "url": "https://x.com/i/communities/1926186499399139650"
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
	result, err := c.Run(ctx, "twitter/community-media", sandbase.Params{
		"url": "https://x.com/i/communities/1926186499399139650",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twitter/community-media` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Community URL (e.g. https://x.com/i/communities/1926186499399139650).  |
| `cursor` | string |  | Opaque pagination cursor from a previous response's nextCursor. Omit for the first page.  |

## Details

This API retrieves media posts, including images, videos, GIFs, and link preview cards, from a public Twitter community. It requires the community URL and supports cursor-based pagination for browsing additional pages.

### Use cases

- Archive image and video assets shared within a target community.
- Monitor engagement metrics such as views, likes, and replies on community visual posts.
- Extract shared media links and dimensions for community research.
- Track community contributors and their multimedia contributions over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twitter/community-media" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://x.com/i/communities/1926186499399139650"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Community URL (e.g. https://x.com/i/communities/1926186499399139650). |
| `cursor` | string | No | Opaque pagination cursor from a previous response's nextCursor. Omit for the first page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "nextCursor": "cur_S0Ee-Fc0T4vOqrU8lKMD2A",
    "tweets": [
      {
        "authorHandle": "KuldipKorat",
        "authorId": "1914609630778679298",
        "authorName": "Kuldip Korat",
        "bookmarks": 0,
        "createdUtc": 1796830672,
        "id": "2130688387166433692",
        "lang": "en",
        "likes": 0,
        "media": [
          {
            "height": 1350,
            "type": "photo",
            "url": "https://pbs.twimg.com/media/HZG5ysKasAAq6cC.jpg",
            "width": 1080
          }
        ],
        "quotes": 0,
        "replies": 1,
        "retweets": 0,
        "text": "Nowadays everyone wants…. https://t.co/Xs7Kj33yBM",
        "url": "https://x.com/KuldipKorat/status/2130688387166433692",
        "views": 87
      }
    ]
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `found` | Indicates whether the community was located. |
| `data.nextCursor` | Pagination token to provide in subsequent requests to access the next page of posts. |
| `data.tweets[].id` | Unique identifier of the post. |
| `data.tweets[].authorHandle` | Screen name or handle of the user who posted the tweet. |
| `data.tweets[].text` | Full text content of the post. |
| `data.tweets[].createdUtc` | Post timestamp in seconds since the Unix epoch. |
| `data.tweets[].media[].type` | Media format type, such as photo or video. |
| `data.tweets[].media[].url` | Direct URL to the image or video thumbnail asset. |
| `data.tweets[].views` | Total view count for the post. |

### Notes

- Provide the full community URL, such as https://x.com/i/communities/1926186499399139650.
- Pass the value of data.nextCursor into the cursor parameter to fetch the next set of posts.
- Posts containing only a link preview card return an empty media array.

### Pricing

Billed at the data source's reported cost for the call, at most $0.0007 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twitter/community-media.json`](../../../catalog/models/twitter/community-media.json) · Store page: https://www.sandbase.ai/model/twitter/community-media
