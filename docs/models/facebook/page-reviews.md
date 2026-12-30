# Facebook Page Reviews API: pricing, parameters and code examples

`facebook/page-reviews` · data API · Facebook · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/facebook.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=facebook%2Fpage-reviews#inspect)

**Price:** variable (reference: $0.06108) · **Modes:** sync

List public reviews and recommendations for a Facebook page using its URL.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.06108**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=facebook%2Fpage-reviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=facebook%2Fpage-reviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "facebook/page-reviews", "url": "https://www.facebook.com/portosbakery"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('facebook/page-reviews', {'url': 'https://www.facebook.com/portosbakery'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("facebook/page-reviews", {
  "url": "https://www.facebook.com/portosbakery"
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
	result, err := c.Run(ctx, "facebook/page-reviews", sandbase.Params{
		"url": "https://www.facebook.com/portosbakery",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/facebook/page-reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Facebook page URL, with or without /reviews (e.g. https://www.facebook.com/portosbakery). A profile.php?id= page link also works.  |
| `limit` | integer |  | Maximum number of reviews to return, newest first (1-100, default 100). You are billed per review returned, so a lower limit costs less. range 1–100 |
| `since` | string |  | Only return reviews newer than this date, YYYY-MM-DD or a relative window like '3 months' (e.g. 2026-01-01).  |

## Details

This endpoint returns public reviews and recommendations for a specified Facebook page, ordered from newest to oldest. Results include reviewer profile details, recommendation status, review text, engagement metrics, and timestamps. Requests require a Facebook page URL and support optional filters for maximum count and time windows.

### Use cases

- Monitor customer sentiment and feedback across local business pages.
- Aggregate brand recommendations into internal reputation dashboards.
- Identify negative reviews to flag urgent customer service issues.
- Analyze competitor page feedback to evaluate product strengths and weaknesses.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/facebook/page-reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.facebook.com/portosbakery", "limit": 3}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Facebook page URL, with or without /reviews (e.g. https://www.facebook.com/portosbakery). A profile.php?id= page link also works. |
| `limit` | integer | No | Maximum number of reviews to return, newest first (1-100, default 100). You are billed per review returned, so a lower limit costs less. |
| `since` | string | No | Only return reviews newer than this date, YYYY-MM-DD or a relative window like '3 months' (e.g. 2026-01-01). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "reviews": [
      {
        "author": "Will Roldan",
        "authorId": "pfbid02JL5hqUnbxapPvZ84nDpHLbPLQRofX7wxiTrKmavQmgACmknBaFyL3ENmAsijks5dl",
        "authorUrl": "https://www.facebook.com/people/Will-Roldan/pfbid02JL5hqUnbxapPvZ84nDpHLbPLQRofX7wxiTrKmavQmgACmknBaFyL3ENmAsijks5dl/",
        "avatarUrl": "https://scontent-lax3-2.xx.fbcdn.net/v/t39.30808-1/481255415_122100183188802890_2344528488143619122_n.jpg?stp=dst-jpg_tt6&cstp=mx206x206&ctp=s100x100&_nc_cat...",
        "comments": 0,
        "createdUtc": 1785735028,
        "id": "122174835062802890",
        "likes": 0,
        "recommended": true,
        "text": "Every thing there is amazing it reminds me of my childhood.",
        "url": "https://www.facebook.com/permalink.php?story_fbid=pfbid0hQtXfyLpSCkS2AtczNRXQpgmuVf6xxzziwpqcMHAibtUKJVvjiX6GsYXjzWra8a7l&id=61574086715495"
      }
    ]
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `found` | Indicates whether the requested Facebook page was found. |
| `data.reviews[]` | List of review records associated with the page. |
| `data.reviews[].author` | Full name of the user who left the review. |
| `data.reviews[].authorUrl` | URL to the reviewer's Facebook profile. |
| `data.reviews[].recommended` | Boolean value showing whether the reviewer recommends the page. |
| `data.reviews[].text` | Written content of the review. |
| `data.reviews[].createdUtc` | Unix timestamp in seconds representing when the review was posted. |
| `data.reviews[].likes` | Number of reactions on the review. |
| `data.reviews[].comments` | Number of comments on the review. |
| `data.reviews[].images[]` | Image URLs attached to the review, if present. |

### Notes

- The url parameter accepts standard vanity URLs, URLs ending in /reviews, and profile.php?id= page links.
- The limit parameter controls the maximum number of returned reviews, accepting values from 1 to 100 with a default of 100.
- The since parameter accepts dates in YYYY-MM-DD format or relative spans such as '3 months' to restrict results to newer entries.

### Pricing

Billed at the data source's reported cost for the call, at most $0.06108 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/facebook/page-reviews.json`](../../../catalog/models/facebook/page-reviews.json) · Store page: https://www.sandbase.ai/model/facebook/page-reviews
