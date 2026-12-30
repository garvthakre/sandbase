# LEGO.com Reviews API: pricing, parameters and code examples

`lego/reviews` · data API · LEGO.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lego-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lego%2Freviews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read what buyers say about a set found through search or product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lego%2Freviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lego%2Freviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lego/reviews", "product_code": "75375"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lego/reviews', {'product_code': '75375'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lego/reviews", {
  "product_code": "75375"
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
	result, err := c.Run(ctx, "lego/reviews", sandbase.Params{
		"product_code": "75375",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lego/reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Gateway ProductReviewSortOptions value. MOST_RELEVANT is the one the site itself uses; the others are passed through and rejected by the gateway if it does not know them.  |
| `limit` | number |  | Limit.  |
| `locale` | string |  | Storefront locale sent as the x-locale header (language-REGION, e.g. en-US, en-GB, de-DE, fr-CA). Selects currency, price, availability and the regional SKU. Verified live: en-US and en-GB. Pattern:…  |
| `offset` | number |  | Offset.  |
| `has_photos` | boolean |  | Only reviews with customer photos. The site returns no statistics in that mode.  |
| `product_code` | string | yes | Pattern: ^[0-9]{3,10}$.  |
| `rating_filter` | array |  | Keep only reviews with these star ratings.  |

## Details

This API retrieves customer reviews and aggregate rating statistics for a specific LEGO set number within a selected regional storefront locale. It accepts a product code along with optional pagination parameters, star rating filters, media filters, and sorting preferences. Responses include review metadata, sub-ratings for build and play experience, customer photos, and overall rating distributions.

### Use cases

- Display verified customer feedback and photos on product detail pages.
- Analyze buyer sentiment regarding build difficulty and perceived value for money.
- Filter and showcase user reviews that contain customer-submitted build photographs.
- Track aggregate product ratings and recommendation percentages across different sets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lego/reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_code": "75375"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `has_photos` | boolean | No | Only reviews with customer photos. The site returns no statistics in that mode. |
| `limit` | number | No | Limit. |
| `locale` | string | No | Storefront locale sent as the x-locale header (language-REGION, e.g. en-US, en-GB, de-DE, fr-CA). Selects currency, price, availability and the regional SKU. Verified live: en-US and en-GB. Pattern: ^[a-zA-Z]{2}-[a-zA-Z]{2}$. |
| `offset` | number | No | Offset. |
| `product_code` | string | Yes | Pattern: ^[0-9]{3,10}$. |
| `rating_filter` | array<number> | No | Keep only reviews with these star ratings. |
| `sort` | string | No | Gateway ProductReviewSortOptions value. MOST_RELEVANT is the one the site itself uses; the others are passed through and rejected by the gateway if it does not know them. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "limit": 10,
  "locale": "en-US",
  "next_offset": 10,
  "observed_at_ms": 1798474346094,
  "offset": 0,
  "product_code": "75375",
  "reviews": [
    {
      "build_experience": 5,
      "build_time": {
        "days": "0",
        "hours": "0",
        "minutes": "0"
      },
      "content": "This is the best mini scale ship build out of all 3 released in my opinion! Very fun to build and looks awesome! This is a great grab for anyone who likes th...",
      "date": "2024-03-07T18:35:16.000+00:00",
      "date_of_experience": null,
      "helpful_no": 10,
      "helpful_yes": 203,
      "id": "1157724614",
      "incentivized": false,
      "level_of_difficulty": null,
      "photos": [
        {
          "full": "https://photos-eu.bazaarvoice.com/photo/2/cGhvdG86bGVnby1nbG9iYWw/9574bf6d-c81b-5607-926e-bdc2e94f395c",
          "thumbnail": "https://photos-eu.bazaarvoice.com/photo/2/cGhvdG86bGVnby1nbG9iYWw/720a5767-ba42-5e8e-a33b-cc2693979a1f"
        }
      ],
      "play_experience": 5,
      "rating": 5,
      "responses": [],
      "reviewer": {
        "age_range": null,
        "building_experience": null,
        "name": "Holy_Cannoli_Batman"
      },
      "title": "Here’s where the fun begins",
      "value_for_money": 5,
      "verified": false,
      "would_recommend": true
    }
  ],
  "sort": "MOST_RELEVANT",
  "statistics": {
    "count": 170,
    "overall_difficulty": null,
    "overall_play_experience": 4.125523012552302,
    "overall_rating": 4.674418604651163,
    "rating_distribution": [
      {
        "count": 279,
        "rating": 5
      }
    ],
    "value_for_money": 4.2809917355371905,
    "would_recommend_percent": 64
  },
  "total": 170
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_code` | The set number identifier queried, matching the requested product code. |
| `total` | Total count of reviews available for the product under the current query criteria. |
| `next_offset` | Offset index to provide in the subsequent request to fetch the next page of reviews. |
| `reviews[].id` | Unique string identifier for the customer review. |
| `reviews[].rating` | Overall star rating given by the reviewer on a scale from 1 to 5. |
| `reviews[].photos[].full` | Direct URL to the full-size version of a reviewer-uploaded image. |
| `reviews[].helpful_yes` | Number of users who marked the review as helpful. |
| `statistics.overall_rating` | Average star rating across all reviews for this product. |
| `statistics.would_recommend_percent` | Percentage of reviewers who indicated they would recommend this set. |
| `statistics.rating_distribution[].count` | Number of reviews submitted for the associated star rating level. |

### Notes

- Use product codes obtained from [lego/search](search.md) or [lego/product](product.md) as the `product_code` parameter.
- The `locale` parameter must match the language-region pattern (e.g., `en-US`, `en-GB`), and controls region-specific review availability.
- When `has_photos` is set to `true`, the response includes only reviews with attached images, but the `statistics` object will be omitted.
- Pagination is controlled using `limit` and `offset`, with `next_offset` provided in the response for traversing pages.
- Data comes from LEGO.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lego/reviews.json`](../../../catalog/models/lego/reviews.json) · Store page: https://www.sandbase.ai/model/lego/reviews
