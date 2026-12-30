# PeerSpot Reviews API: pricing, parameters and code examples

`peerspot/reviews` · data API · PeerSpot · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/peerspot.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=peerspot%2Freviews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

One page (10 reviews) of full-text PeerSpot reviews for a product: star rating, title, date, reviewer role and labels, company size, industry, pros, cons, every interview section (use case, valuable features, room for…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=peerspot%2Freviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=peerspot%2Freviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "peerspot/reviews", "slug": "slack-business-enterprise"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('peerspot/reviews', {'slug': 'slack-business-enterprise'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("peerspot/reviews", {
  "slug": "slack-business-enterprise"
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
	result, err := c.Run(ctx, "peerspot/reviews", sandbase.Params{
		"slug": "slack-business-enterprise",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/peerspot/reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | https://www.peerspot.com/products/<slug>-reviews URL. Supply this or slug.  |
| `page` | number |  | 1-based page of 10 reviews, newest first.  |
| `slug` | string |  | PeerSpot product slug, the part between /products/ and -reviews in the product URL, e.g. slack-business-enterprise. Obtain it from search. Pattern: ^[a-z0-9-]{1,200}$.  |

## Details

This API returns paginated full-text reviews for a software product listed on PeerSpot, ordered with the newest first. Each page includes reviewer professional details, overall ratings, pros and cons, and categorized interview questions. You must supply either the PeerSpot product slug or the full product reviews URL.

### Use cases

- Analyze detailed customer pros, cons, and improvement suggestions for competitive research.
- Track user sentiment and star ratings over time for enterprise software solutions.
- Extract structured use-case interview responses to evaluate product fit against business requirements.
- Monitor verified buyer feedback categorized by company size, industry, and job role.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/peerspot/reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "slack-business-enterprise"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page of 10 reviews, newest first. |
| `slug` | string | No | PeerSpot product slug, the part between /products/ and -reviews in the product URL, e.g. slack-business-enterprise. Obtain it from search. Pattern: ^[a-z0-9-]{1,200}$. |
| `url` | string | No | https://www.peerspot.com/products/<slug>-reviews URL. Supply this or slug. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "has_next": true,
  "next_page": 2,
  "observed_at_ms": 1798478257079,
  "page": 1,
  "product": {
    "average_rating": 4.2,
    "id": "29323",
    "name": "Slack Business - Enterprise",
    "review_count": 12,
    "slug": "slack-business-enterprise",
    "url": "https://www.peerspot.com/products/slack-business-enterprise-reviews",
    "vendor": null
  },
  "reviews": [
    {
      "author": "Akhil Viswam",
      "author_job_title": "Senior Consultant at a consultancy with 10,001+ employees",
      "author_profile_url": "https://www.peerspot.com/users/akhil-viswam",
      "company_size": "I",
      "cons": [
        "One suggestion I would make for improving Slack Business - Enterprise is the support of multimedia such as images and videos that we can easily share through..."
      ],
      "date_label": "Jan 11, 2026",
      "id": "10448384",
      "industry": "consultancy",
      "job_level": "senior_manager",
      "pricing_text": null,
      "pros": [
        "Slack Business - Enterprise has impacted our organization positively; it is performing very positively compared to other chat applications and is very helpfu..."
      ],
      "published_at_ms": 1768166591000,
      "rating": 4,
      "rating_scale": 5,
      "reviewer_labels": [
        "Real User"
      ],
      "sections": [
        {
          "heading": "What is our primary use case?",
          "key": "use_case",
          "text": "Our main use case for Slack Business - Enterprise is internal communication within the team, especially test communications, which primarily happens through ..."
        }
      ],
      "text": "Our main use case for Slack Business - Enterprise is internal communication within the team, especially test communications, which primarily happens through ...",
      "title": "Threaded collaboration has transformed how our team tracks tickets and monitors automation updates",
      "url": "https://www.peerspot.com/product_reviews/slack-business-enterprise-review-10448384-by-akhil-viswam",
      "word_count": 713
    }
  ],
  "source": "peerspot.com",
  "source_url": "https://www.peerspot.com/products/slack-business-enterprise-reviews?page=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product.average_rating` | Overall average score for the product on a 5-point scale. |
| `product.review_count` | Total count of reviews published for the product. |
| `reviews[].author_job_title` | Self-reported job title, employer type, and company employee count for the reviewer. |
| `reviews[].published_at_ms` | Review publication timestamp expressed in milliseconds since the Unix epoch. |
| `reviews[].rating` | Numerical rating given by the reviewer out of the value in rating_scale. |
| `reviews[].sections[]` | Structured interview segments containing a heading, categorized key, and full question response. |
| `reviews[].company_size` | Single-letter code representing the size tier of the reviewer's organization. |
| `has_next` | Boolean flag indicating whether another page of reviews is available. |
| `next_page` | Integer page number to supply in subsequent requests to retrieve the next batch. |

### Notes

- Provide either `slug` or `url` to identify the product; you can look up slugs using [peerspot/search](search.md).
- Pagination uses 1-based indexing via the `page` parameter, returning 10 reviews per page.
- Inspect `has_next` and pass `next_page` to fetch subsequent pages until all reviews are gathered.
- You can retrieve higher-level product overview data through [peerspot/product](product.md).
- Data comes from PeerSpot and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/peerspot/reviews.json`](../../../catalog/models/peerspot/reviews.json) · Store page: https://www.sandbase.ai/model/peerspot/reviews
