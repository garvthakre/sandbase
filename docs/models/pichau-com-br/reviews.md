# Pichau Reviews API: pricing, parameters and code examples

`pichau-com-br/reviews` · data API · Pichau · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pichau.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pichau-com-br%2Freviews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search/category/product, with the product's numeric id, to read what buyers say.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pichau-com-br%2Freviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pichau-com-br%2Freviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pichau-com-br/reviews", "product_id": 62393}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pichau-com-br/reviews', {'product_id': 62393})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pichau-com-br/reviews", {
  "product_id": 62393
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
	result, err := c.Run(ctx, "pichau-com-br/reviews", sandbase.Params{
		"product_id": 62393,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pichau-com-br/reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of reviews.  |
| `sort` | string |  | DESC (newest first, default) or ASC.  |
| `rating` | number |  | Only reviews with this many stars (1-5); 0 or omitted = all.  |
| `product_id` | number | yes | Magento product id (items[].id / product.id), e.g. 62393.  |
| `with_media` | boolean |  | Only reviews with photos/videos.  |

## Details

The Pichau Reviews API returns customer ratings and written reviews for a specified product, including review titles, text, author names, timestamps, and media attachments. It also provides an aggregated summary with review counts, star breakdowns, and an overall percentage rating. The endpoint requires a numeric product ID and supports optional filters for star ratings, sorting order, media presence, and pagination.

### Use cases

- Displaying customer feedback and verified purchase badges on product detail pages.
- Auditing customer satisfaction metrics and star distributions across hardware SKUs.
- Filtering for low-rated reviews to detect recurring product defects or quality issues.
- Extracting user-submitted images and videos to verify product appearance and packaging.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pichau-com-br/reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": 62393}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page of reviews. |
| `product_id` | number | Yes | Magento product id (items[].id / product.id), e.g. 62393. |
| `rating` | number | No | Only reviews with this many stars (1-5); 0 or omitted = all. |
| `sort` | string | No | DESC (newest first, default) or ASC. |
| `with_media` | boolean | No | Only reviews with photos/videos. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_page": null,
  "observed_at_ms": 1798477360328,
  "page": 1,
  "product_id": 62393,
  "reviews": [
    {
      "detail": "Produto de muita qualidade, recomendo !",
      "media": [],
      "nickname": "Israel Oliveira",
      "rating": 5,
      "review_at": "2026-05-07 18:40:57",
      "title": "Rtx 5070",
      "verified_purchase": false
    }
  ],
  "summary": {
    "breakdown": {
      "1": 0,
      "2": 0,
      "3": 0,
      "4": 0,
      "5": 1
    },
    "count": 1,
    "rating_percent": 100
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_id` | The numeric Magento product identifier that reviews were retrieved for. |
| `page` | The current 1-based page number of the review results. |
| `next_page` | The next 1-based page number, or null if there are no additional review pages. |
| `reviews[].detail` | The full body text of the customer's written review. |
| `reviews[].rating` | The rating assigned by the reviewer, given as an integer from 1 to 5. |
| `reviews[].review_at` | The date and time when the review was submitted, formatted as YYYY-MM-DD HH:MM:SS. |
| `reviews[].verified_purchase` | A boolean indicating whether the author bought the item through the store. |
| `summary.count` | The total number of customer reviews submitted for the product. |
| `summary.rating_percent` | The overall average rating converted into a percentage from 0 to 100. |
| `summary.breakdown.5` | The total count of 5-star reviews recorded for this product. |

### Notes

- Obtain the numeric `product_id` using [pichau-com-br/product](product.md) or [pichau-com-br/search](search.md).
- If a product has no reviews, `summary.count` returns `0` and `reviews` is an empty array.
- Passing an invalid or nonexistent `product_id` results in a not found response.
- Use `rating` to filter by a specific star count (1–5) and `sort` with `ASC` or `DESC` to change review ordering.
- Data comes from Pichau and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pichau-com-br/reviews.json`](../../../catalog/models/pichau-com-br/reviews.json) · Store page: https://www.sandbase.ai/model/pichau-com-br/reviews
