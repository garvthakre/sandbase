# Letterboxd Review Comments API: pricing, parameters and code examples

`letterboxd/review-comments` · data API · Letterboxd · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/letterboxd.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=letterboxd%2Freview-comments#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pass `review_id` (the viewing id returned by reviews) or the review page `url` (https://letterboxd.com/<member>/film/<slug>/).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=letterboxd%2Freview-comments#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=letterboxd%2Freview-comments#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "letterboxd/review-comments", "review_id": "412989206"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('letterboxd/review-comments', {'review_id': '412989206'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("letterboxd/review-comments", {
  "review_id": "412989206"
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
	result, err := c.Run(ctx, "letterboxd/review-comments", sandbase.Params{
		"review_id": "412989206",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/letterboxd/review-comments` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Review page URL, https://letterboxd.com/<member>/film/<slug>/ (optionally /<n>/ for a rewatch entry).  |
| `limit` | number |  | Limit.  |
| `start` | number |  | 0-based offset into the thread, oldest first; pass `next_start` to continue.  |
| `review_id` | string |  | Numeric review (viewing) id from reviews[].review_id. Pattern: ^[0-9]+$.  |

## Details

This API retrieves the public comment thread for an individual Letterboxd review, including comment text, timestamps, author details, and moderation status. It accepts either a numeric review ID or the full review page URL, with optional pagination offsets.

### Use cases

- Monitor audience feedback and ongoing discussions beneath specific film reviews.
- Archive comment threads and user engagement for high-profile community reviews.
- Track moderation activity and deleted remarks across popular film critiques.
- Analyze user interactions and conversation tone among active film reviewers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/letterboxd/review-comments" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"review_id": "412989206"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `review_id` | string | No | Numeric review (viewing) id from reviews[].review_id. Pattern: ^[0-9]+$. |
| `start` | number | No | 0-based offset into the thread, oldest first; pass `next_start` to continue. |
| `url` | string | No | Review page URL, https://letterboxd.com/<member>/film/<slug>/ (optionally /<n>/ for a rewatch entry). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "comment_count": 31,
  "comments": [
    {
      "author": {
        "display_name": "AngierCorleone",
        "handle": "angiercorleone",
        "url": "https://letterboxd.com/angiercorleone/"
      },
      "comment_id": "19350007",
      "created_at": "2023-07-12T12:04:22.635Z",
      "created_at_ms": 1689163462635,
      "removed": false,
      "text": "Ah I see what you did there, very good. :)",
      "url": "https://letterboxd.com/justinwuah/film/oppenheimer-2023/#comment-19350007"
    }
  ],
  "next_start": null,
  "observed_at_ms": 1798478119881,
  "review_id": "412989206",
  "review_url": "https://letterboxd.com/justinwuah/film/oppenheimer-2023/",
  "start": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `comment_count` | Total number of comments published under the review. |
| `comments[].comment_id` | Unique numeric identifier for the comment, represented as a string. |
| `comments[].author.handle` | Letterboxd username of the comment author, or null if the comment was removed. |
| `comments[].author.display_name` | Public display name of the comment author, or null if the comment was removed. |
| `comments[].created_at` | Publication timestamp formatted as an ISO 8601 UTC string. |
| `comments[].removed` | Boolean flag indicating whether the comment was deleted by a moderator or blocked by the review author. |
| `comments[].text` | Body text of the comment, or the platform removal notice if removed is true. |
| `comments[].url` | Direct permalink URL to the specific comment on Letterboxd. |
| `next_start` | Offset value to supply to the start parameter for the next page of comments, or null if on the final page. |
| `review_url` | Canonical web URL of the review associated with this comment thread. |

### Notes

- You must supply either `review_id` (the viewing ID returned by [letterboxd/reviews](reviews.md)) or the canonical review `url`.
- Pagination uses 0-based indexing ordered oldest-first; pass `next_start` into `start` with a `limit` up to 100 to retrieve subsequent pages.
- When `removed` is true, the `author` object is null and `text` contains the placeholder removal notice generated by Letterboxd.
- Letterboxd comments do not support likes or upvotes, so no reaction counts are included in the response.
- Data comes from Letterboxd and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/letterboxd/review-comments.json`](../../../catalog/models/letterboxd/review-comments.json) · Store page: https://www.sandbase.ai/model/letterboxd/review-comments
