# Amazon UK Review Summary API: pricing, parameters and code examples

`amazon-co-uk/review-summary` · data API · Amazon UK · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-co-uk%2Freview-summary#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get the review summary the public Amazon.co.uk product page shows: average rating, rating count, the 5-to-1 star histogram and the top reviews on the page (text, stars, date, verified buy).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-co-uk%2Freview-summary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-co-uk%2Freview-summary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-co-uk/review-summary", "asin": "B09B96TG33"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-co-uk/review-summary', {'asin': 'B09B96TG33'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-co-uk/review-summary", {
  "asin": "B09B96TG33"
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
	result, err := c.Run(ctx, "amazon-co-uk/review-summary", sandbase.Params{
		"asin": "B09B96TG33",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-co-uk/review-summary` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | HTTPS amazon.co.uk product URL (/dp/{asin} or /gp/product/{asin}). Pattern: ^https://(?:www\.)?amazon\.co\.uk/(?:[^?#]*/)?(?:dp\|gp/product)/[A-Za-z0-9]{10}(?:[/?#]\|$).  |
| `asin` | string |  | Amazon.co.uk ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$.  |

## Details

The Amazon UK Review Summary API returns public review statistics and featured reviews from Amazon.co.uk product listings. It provides the overall star rating, total rating count, star rating breakdown histogram, and the top customer reviews displayed on the main product page. Requests require either a 10-character Amazon.co.uk ASIN or a valid product URL.

### Use cases

- Track shifts in overall customer rating and rating counts for monitored products.
- Analyze the 1-to-5 star rating distribution to assess product sentiment stability.
- Extract top featured reviews to monitor common customer complaints or praise.
- Verify whether the most prominent reviews on a listing are verified purchases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-co-uk/review-summary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asin": "B09B96TG33"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asin` | string | No | Amazon.co.uk ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$. |
| `url` | string | No | HTTPS amazon.co.uk product URL (/dp/{asin} or /gp/product/{asin}). Pattern: ^https://(?:www\.)?amazon\.co\.uk/(?:[^?#]*/)?(?:dp/gp/product)/[A-Za-z0-9]{10}(?:[/?#]/$). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asin": "B09B96TG33",
  "asin_redirected": false,
  "count": 13,
  "count_text": "(56,115)",
  "country": "GB",
  "coverage": "histogram_only",
  "histogram": [
    {
      "percent": 81,
      "stars": 5
    }
  ],
  "observed_at_ms": 1798477145213,
  "rating": 4.7,
  "rating_count": 56115,
  "rating_text": "4.7 out of 5 stars",
  "requested_asin": "B09B96TG33",
  "title": "Amazon Echo Dot (5th Gen), Charcoal",
  "top_reviews": [
    {
      "author": "Graham",
      "country": "United Kingdom",
      "date": "2026-12-24",
      "date_text": "Reviewed in the United Kingdom on 24 December 2026",
      "helpful_votes": 1,
      "id": "R3HFGSO7OX96W3",
      "rating": 5,
      "text": "I already had one echo dot, and purchased these because the offer at the time was so good. Same as the others, easy to set up, great sound and versatility, a...",
      "title": "Great sound.",
      "url": "https://www.amazon.co.uk/gp/customer-reviews/R3HFGSO7OX96W3",
      "variation": [
        "Colour Name: Deep Sea Blue"
      ],
      "verified_purchase": true
    }
  ],
  "url": "https://www.amazon.co.uk/dp/B09B96TG33"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `asin` | The 10-character Amazon Standard Identification Number (ASIN) resolved from the request. |
| `rating` | The average product rating as a float out of 5 stars. |
| `rating_count` | The total number of customer ratings recorded for the product. |
| `coverage` | Indicates the level of review data retrieved from the page, such as histogram_only when full review lists are omitted. |
| `histogram[].stars` | The star rating level represented in the histogram bucket, from 1 to 5. |
| `histogram[].percent` | The integer percentage of total reviews corresponding to this star rating level. |
| `top_reviews[].id` | The unique identifier for the customer review on Amazon.co.uk. |
| `top_reviews[].date` | The publication date of the review formatted as YYYY-MM-DD. |
| `top_reviews[].verified_purchase` | A boolean indicating whether the reviewer purchased the product on Amazon. |
| `top_reviews[].helpful_votes` | The integer count of users who marked the review as helpful. |

### Notes

- Input requires either a 10-character alphanumeric ASIN (or ISBN-10) or a canonical Amazon.co.uk product URL containing /dp/ or /gp/product/.
- This API only captures reviews displayed on the main product listing; paginated review archives are not accessed because they require sign-in.
- When Amazon displays a simplified product page, `coverage` is set to 'histogram_only' and the `top_reviews` array will be empty.
- For complete catalog attributes, pricing, and availability details, use [amazon-co-uk/product](product.md).
- Data comes from Amazon UK and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-co-uk/review-summary.json`](../../../catalog/models/amazon-co-uk/review-summary.json) · Store page: https://www.sandbase.ai/model/amazon-co-uk/review-summary
