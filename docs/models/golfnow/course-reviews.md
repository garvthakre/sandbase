# GolfNow US Course Reviews API: pricing, parameters and code examples

`golfnow/course-reviews` · data API · GolfNow US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/golfnow-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=golfnow%2Fcourse-reviews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read what golfers wrote about a course.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=golfnow%2Fcourse-reviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=golfnow%2Fcourse-reviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "golfnow/course-reviews", "facility_id": 877}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('golfnow/course-reviews', {'facility_id': 877})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("golfnow/course-reviews", {
  "facility_id": 877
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
	result, err := c.Run(ctx, "golfnow/course-reviews", sandbase.Params{
		"facility_id": 877,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/golfnow/course-reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 0-based page (default 0).  |
| `page_size` | number |  | Reviews per page, 1-50 (default 10).  |
| `facility_id` | number | yes | Facility id.  |

## Details

The GolfNow US Course Reviews API returns user-submitted reviews and aggregate ratings for a specific golf facility. It requires a numeric facility ID and supports optional pagination parameters for browsing reviews. The endpoint specifically returns reviews posted directly on GolfNow rather than aggregated external sources like GolfPass.

### Use cases

- Displaying recent golfer feedback and star ratings on course directory pages.
- Auditing course condition reports by reading reviewer commentary and play dates.
- Tracking customer satisfaction metrics over time for specific golf facilities.
- Extracting raw rating scores and recommendation counts for facility benchmarking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/golfnow/course-reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"facility_id": 877}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `facility_id` | number | Yes | Facility id. |
| `page` | number | No | 0-based page (default 0). |
| `page_size` | number | No | Reviews per page, 1-50 (default 10). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "average_rating": 4.34432643935159,
  "count": 10,
  "country": "US",
  "facility_id": 877,
  "next_page": 1,
  "observed_at_ms": 1798478240883,
  "page": 0,
  "page_size": 10,
  "product_review_id": 1028365,
  "reviews": [
    {
      "author": "u314162367004",
      "date_of_play": "2026-12-27",
      "rating": 5,
      "reviewed_at": "2026-12-28T01:13:03",
      "text": null,
      "title": null
    }
  ],
  "source": "golfnow.com",
  "total_recommended": 1692,
  "total_reviews": 12
}
```

### Response fields

| Field | Meaning |
|---|---|
| `facility_id` | The unique numeric identifier of the golf facility. |
| `average_rating` | The average star rating for the facility across its reviews, represented as a floating-point number. |
| `total_recommended` | The total number of reviewers who recommended this course. |
| `total_reviews` | The total count of GolfNow reviews available for this facility. |
| `next_page` | The index of the subsequent page of reviews, or null if on the final page. |
| `reviews[].author` | The username or generated handle of the reviewer. |
| `reviews[].rating` | The integer star rating given by the reviewer. |
| `reviews[].date_of_play` | The date when the reviewer played the course, formatted as YYYY-MM-DD. |
| `reviews[].reviewed_at` | The ISO 8601 timestamp indicating when the review was submitted. |
| `reviews[].text` | The written content of the review, which may be null if only a rating was submitted. |

### Notes

- Pagination is 0-based via the `page` parameter, and `page_size` accepts values between 1 and 50 (defaults to 10).
- Review `text` and `title` fields can be null when golfers submit a rating without written feedback.
- To find a valid `facility_id` for this endpoint, use [golfnow/search-courses](search-courses.md) or [golfnow/course-detail](course-detail.md).
- Data comes from GolfNow US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/golfnow/course-reviews.json`](../../../catalog/models/golfnow/course-reviews.json) · Store page: https://www.sandbase.ai/model/golfnow/course-reviews
