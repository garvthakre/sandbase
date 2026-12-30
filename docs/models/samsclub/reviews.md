# Sam's Club Reviews API: pricing, parameters and code examples

`samsclub/reviews` · data API · Sam's Club · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sam-s-club.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=samsclub%2Freviews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read what members say about an item; page through with `page`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=samsclub%2Freviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=samsclub%2Freviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "samsclub/reviews", "us_item_id": "7874202847"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('samsclub/reviews', {'us_item_id': '7874202847'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("samsclub/reviews", {
  "us_item_id": "7874202847"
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
	result, err := c.Run(ctx, "samsclub/reviews", sandbase.Params{
		"us_item_id": "7874202847",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/samsclub/reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A `/ip/<slug>/<usItemId>` or `/reviews/product/<usItemId>` URL.  |
| `page` | number |  | Page.  |
| `sort` | string |  | Sort.  |
| `us_item_id` | string |  | Pattern: ^[0-9]+$.  |

## Details

This API returns paginated customer reviews and rating summary metrics for a specific Sam's Club item. Each response contains individual review details, an overall average rating, recommendation rate, and a 1-to-5 star histogram. Requests require either a numeric `us_item_id` or a product `url`, with optional parameters for sorting and pagination.

### Use cases

- Analyze member sentiment and common complaints for specific warehouse items.
- Display authentic customer reviews and star rating histograms on product comparison pages.
- Track product recommendation percentages and review volume changes over time.
- Monitor user-reported quality issues or packaging defects across inventory items.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/samsclub/reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"us_item_id": "7874202847"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page. |
| `sort` | string | No | Sort. |
| `url` | string | No | A `/ip/<slug>/<usItemId>` or `/reviews/product/<usItemId>` URL. |
| `us_item_id` | string | No | Pattern: ^[0-9]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_page": 2,
  "observed_at_ms": 1798477338422,
  "page": 1,
  "product_name": "Member's Mark Purified Water 16.9 fl. oz., 40 pk.",
  "product_url": "https://www.samsclub.com/ip/Member-s-Mark-Purified-Water-16-9-fl-oz-40-pk/7874202847",
  "reviews": [
    {
      "external_source": "bazaarvoice",
      "features": [],
      "negative_feedback": 0,
      "nickname": "Rubedawg",
      "photos": [],
      "positive_feedback": 9,
      "rating": 5,
      "recommended": true,
      "review_id": "421409335",
      "seller_responses": [],
      "submitted": "4/2/2026",
      "syndication_source": null,
      "text": "This is the first time that I've ever purchased bottled water. I have a whole house water softener and filter and the filtered water out of the fridge has be...",
      "title": "It's bottled water",
      "verified_purchase": false
    }
  ],
  "sort": "relevancy",
  "source_url": "https://www.samsclub.com/reviews/product/7874202847?sort=relevancy&page=1",
  "summary": {
    "average_rating": 4.818976545842218,
    "rating_histogram": {
      "1": 806,
      "2": 371,
      "3": 1457,
      "4": 4635,
      "5": 58391
    },
    "recommended_percentage": 94,
    "reviews_with_text_count": 9009,
    "total_review_count": 65660
  },
  "us_item_id": "7874202847"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `reviews[].review_id` | Unique string identifier for the customer review. |
| `reviews[].rating` | Numeric rating assigned by the reviewer on a scale from 1 to 5. |
| `reviews[].title` | Headline or title text of the review. |
| `reviews[].text` | Full text body of the customer review. |
| `reviews[].recommended` | Boolean flag indicating whether the reviewer recommends the product. |
| `reviews[].submitted` | Submission date of the review in M/D/YYYY format. |
| `reviews[].positive_feedback` | Count of users who marked the review as helpful. |
| `summary.average_rating` | Mean rating score across all reviews for the item, on a scale up to 5. |
| `summary.rating_histogram` | Key-value map of star ratings (1 through 5) to their respective total review counts. |
| `next_page` | Integer indicating the next page index to query, or null if no further reviews exist. |

### Notes

- Identify products by supplying either the numeric `us_item_id` or a product path via `url`.
- Each page delivers up to 10 reviews; paginate through the list by passing the integer from `next_page` into the `page` request parameter.
- Reviews can be reordered using the `sort` parameter (for example, `relevancy`).
- To look up item identifiers or general catalog metadata prior to fetching reviews, use [samsclub/search](search.md) or samsclub/product.
- Data comes from Sam's Club and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/samsclub/reviews.json`](../../../catalog/models/samsclub/reviews.json) · Store page: https://www.sandbase.ai/model/samsclub/reviews
