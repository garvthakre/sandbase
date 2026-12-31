# Product Hunt User Reviews API: pricing, parameters and code examples

`product-hunt/reviews` · data API · Product Hunt · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/product-hunt.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=product-hunt%2Freviews#inspect)

**Price:** $0.002084–$0.006252 per run in these examples (actual price may fall outside this range) · **Modes:** sync

Retrieve star ratings, user feedback, pros, and cons for products on Product Hunt using a product URL.

## Pricing

- Depends on parameters (`params.limit`).

| parameters | USD |
|---|---|
| limit=1 | 0.002084 |
| limit=20 | 0.002084 |
| limit=50 | 0.006252 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.002084 * Math.ceil(Math.min(50.0, Math.max(1.0, (params.limit ?? 20) * 1.0)) / 20.0))`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=product-hunt%2Freviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=product-hunt%2Freviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "product-hunt/reviews", "url": "https://www.producthunt.com/products/claude"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('product-hunt/reviews', {'url': 'https://www.producthunt.com/products/claude'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("product-hunt/reviews", {
  "url": "https://www.producthunt.com/products/claude"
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
	result, err := c.Run(ctx, "product-hunt/reviews", sandbase.Params{
		"url": "https://www.producthunt.com/products/claude",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/product-hunt/reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Specifies the full Product Hunt target URL in /posts/SLUG or /products/SLUG format. The profile action reads overall product details, comments fetch discussion threads on launches, and reviews retrieve star-rating…  |
| `limit` | integer |  | Rows to return, 1 to 50 (default 20). Billed per block of 20 rows. default `20`; range 1–50 |
| `page_token` | string |  | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page counts as one call, however many rows it holds. A…  |

## Details

This endpoint returns reviews and ratings submitted for products on Product Hunt. It requires a target URL using either the `/products/SLUG` or `/posts/SLUG` path format. The response includes overall scores, ease-of-use and value ratings, and author details.

### Use cases

- Analyze user sentiment and recurring criticisms across competing software tools.
- Extract structured pros and cons lists to track feedback on specific product features.
- Monitor ease-of-use and value ratings to evaluate customer satisfaction trends over time.
- Aggregate authentic user ratings and testimonials for market research dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/product-hunt/reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.producthunt.com/products/claude"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Specifies the full Product Hunt target URL in /posts/SLUG or /products/SLUG format. The profile action reads overall product details, comments fetch discussion threads on launches, and reviews retrieve star-rating entries. Launch discussion threads and product reviews represent distinct dataset entities. |
| `page_token` | string | No | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page counts as one call, however many rows it holds. A token is valid for 24 hours; the last page has no next_page_token. |
| `limit` | integer | No | Rows to return, 1 to 50 (default 20). Billed per block of 20 rows. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "reviews",
  "count": 10,
  "next_page_token": null,
  "pagination": {
    "has_more": false,
    "page": 1,
    "stop_reason": "end_of_list"
  },
  "platform": "producthunt",
  "results": [
    {
      "author_headline": "Co.Actor - your AI twin for LinkedIn",
      "author_name": "Ilya Makarov",
      "author_username": "ilya_makarov2",
      "ease_of_use_rating": 4,
      "id": "537952",
      "negative": "The biggest missing piece for me is image generation and image workflow transparency.\n\nI still use ChatGPT or Banana for many visual tasks because the image ...",
      "platform": "producthunt",
      "positive": "Claude Code genuinely changed the way I work. I started coding again after 15 years, and even though I originally began with Cursor, Claude Code became my ma...",
      "posted_at": "2026-06-03T01:51:41-07:00",
      "product_name": "Claude by Anthropic",
      "product_url": "https://www.producthunt.com/products/claude",
      "pros": [
        "fast performance"
      ],
      "rating": 5,
      "rating_scale": 5,
      "review_type": "personal",
      "text": "Claude Code genuinely changed the way I work. I started coding again after 15 years, and even though I originally began with Cursor, Claude Code became my ma...",
      "value_rating": 5,
      "vote_count": 2
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].id` | Unique identifier for the review entry. |
| `results[].author_name` | Display name of the user who submitted the review. |
| `results[].rating` | Overall star rating assigned by the reviewer on the platform scale. |
| `results[].ease_of_use_rating` | Sub-score indicating how easy the product is to use. |
| `results[].value_rating` | Sub-score indicating the perceived value of the product. |
| `results[].pros[]` | Specific advantages or positive highlights tagged by the reviewer. |
| `results[].cons[]` | Specific disadvantages or drawbacks tagged by the reviewer. |
| `results[].positive` | Text explanation detailing what the reviewer liked about the product. |
| `results[].negative` | Text explanation detailing missing features or areas for improvement. |
| `results[].posted_at` | Timestamp when the review was submitted, formatted as an ISO 8601 string. |

### Notes

- Provide the full URL formatted as `https://www.producthunt.com/products/SLUG` or `https://www.producthunt.com/posts/SLUG`.
- Set the `limit` parameter between 1 and 50 rows per request, with a default of 20.
- Pass `next_page_token` into the `page_token` parameter to retrieve the subsequent page of results.
- Page tokens remain valid for 24 hours, and `next_page_token` is null on the final page.

### Pricing

$0.002084 per block of 20 rows: the default 20 rows cost $0.002084, up to 50 rows per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/product-hunt/reviews.json`](../../../catalog/models/product-hunt/reviews.json) · Store page: https://www.sandbase.ai/model/product-hunt/reviews
