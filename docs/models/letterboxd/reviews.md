# Letterboxd Reviews API: pricing, parameters and code examples

`letterboxd/reviews` · data API · Letterboxd · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/letterboxd.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=letterboxd%2Freviews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

What members think of a film, beyond the average: pass `film` (slug, Letterboxd URL or boxd.it link), `tmdb_id` or `imdb_id`, pick a `sort` and page through with `page`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=letterboxd%2Freviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=letterboxd%2Freviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "letterboxd/reviews", "film": "parasite-2019"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('letterboxd/reviews', {'film': 'parasite-2019'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("letterboxd/reviews", {
  "film": "parasite-2019"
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
	result, err := c.Run(ctx, "letterboxd/reviews", sandbase.Params{
		"film": "parasite-2019",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/letterboxd/reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `film` | string |  | Film slug, Letterboxd film URL or boxd.it link.  |
| `page` | number |  | 1-based page of twelve reviews.  |
| `sort` | string |  | popular = review activity (the film page's Popular reviews); newest/earliest = when reviewed; highest_rated/lowest_rated = by the review's star rating.  |
| `imdb_id` | string |  | IMDb title id; resolved through letterboxd.com/imdb/<id>/. Pattern: ^tt[0-9]+$.  |
| `tmdb_id` | string |  | TMDB movie id; resolved through letterboxd.com/tmdb/<id>/. Pattern: ^[0-9]+$.  |
| `full_text` | boolean |  | Expand previews the page truncates (one extra small request per truncated review). false returns the preview with `truncated: true`.  |

## Details

This API retrieves member reviews for a specific film from Letterboxd, returning up to 12 reviews per page. Requests require identifying the film by its slug, URL, short link, TMDb ID, or IMDb ID. It returns review text, star ratings, reviewer metadata, engagement counts, and pagination details.

### Use cases

- Read the top community reviews for a film sorted by popularity or rating.
- Track incoming audience reviews and sentiment for a new release over time.
- Identify reviews that contain spoilers or track rewatch frequency for a title.
- Extract reviewer profiles and engagement metrics like likes and comment counts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/letterboxd/reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"film": "parasite-2019"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `film` | string | No | Film slug, Letterboxd film URL or boxd.it link. |
| `full_text` | boolean | No | Expand previews the page truncates (one extra small request per truncated review). false returns the preview with `truncated: true`. |
| `imdb_id` | string | No | IMDb title id; resolved through letterboxd.com/imdb/<id>/. Pattern: ^tt[0-9]+$. |
| `page` | number | No | 1-based page of twelve reviews. |
| `sort` | string | No | popular = review activity (the film page's Popular reviews); newest/earliest = when reviewed; highest_rated/lowest_rated = by the review's star rating. |
| `tmdb_id` | string | No | TMDB movie id; resolved through letterboxd.com/tmdb/<id>/. Pattern: ^[0-9]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "lid": "hTha",
  "next_page": 2,
  "observed_at_ms": 1798478119792,
  "page": 1,
  "reviews": [
    {
      "comment_count": 253,
      "language": "en",
      "lid": "MV5qJ",
      "like_count": 45878,
      "liked": true,
      "rating": 5,
      "review_id": "72286970",
      "reviewer": {
        "display_name": "Philbert Dy",
        "handle": "philbertdy",
        "url": "https://letterboxd.com/philbertdy/"
      },
      "rewatch": false,
      "short_url": "https://boxd.it/MV5qJ",
      "spoilers": true,
      "text": "Update: Now in video form\n\nThere is a house on a hill, and there are people in it. And they're nice, but not really. There is a garden, and there they get a ...",
      "truncated": false,
      "url": "https://letterboxd.com/philbertdy/film/parasite-2019/",
      "watched_date": "2019-08-14"
    }
  ],
  "slug": "parasite-2019",
  "sort": "popular",
  "url": "https://letterboxd.com/film/parasite-2019/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `next_page` | The page number for the next set of reviews, or null if there are no further pages. |
| `page` | The 1-based page number of the current response. |
| `reviews[].review_id` | The unique numerical identifier for the Letterboxd review as a string. |
| `reviews[].rating` | The star rating assigned by the reviewer on a scale up to 5, or null if no rating was given. |
| `reviews[].like_count` | The total number of likes the review has received. |
| `reviews[].comment_count` | The total number of comments posted under the review. |
| `reviews[].spoilers` | A boolean indicating whether the review contains spoiler warnings. |
| `reviews[].reviewer.handle` | The Letterboxd username handle of the reviewer. |
| `reviews[].text` | The written content of the review, which may be truncated unless full_text is requested. |
| `reviews[].watched_date` | The date the reviewer watched the film in ISO YYYY-MM-DD format, or null if unspecified. |

### Notes

- Identify the film using `film` (slug or URL), `imdb_id` (e.g., 'tt6751668'), or `tmdb_id` (numeric string).
- Pagination returns 12 reviews per page; pass the next integer to `page` using the `next_page` value to continue.
- Set `full_text` to true to expand long reviews that Letterboxd truncates by default on the web interface.
- To retrieve the conversation thread under a specific review, use [letterboxd/review-comments](review-comments.md).
- Data comes from Letterboxd and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/letterboxd/reviews.json`](../../../catalog/models/letterboxd/reviews.json) · Store page: https://www.sandbase.ai/model/letterboxd/reviews
