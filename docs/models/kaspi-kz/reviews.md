# Kaspi.kz marketplace Reviews API: pricing, parameters and code examples

`kaspi-kz/reviews` · data API · Kaspi.kz marketplace · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kaspi-kz-marketplace.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kaspi-kz%2Freviews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read what buyers say about a Kaspi product and how its ratings are distributed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kaspi-kz%2Freviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kaspi-kz%2Freviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kaspi-kz/reviews", "sku": "100084905"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kaspi-kz/reviews', {'sku': '100084905'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kaspi-kz/reviews", {
  "sku": "100084905"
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
	result, err := c.Run(ctx, "kaspi-kz/reviews", sandbase.Params{
		"sku": "100084905",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kaspi-kz/reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sku` | string | yes | Kaspi product id (SKU): the trailing number of a /shop/p/<slug>-<sku>/ URL, e.g. 100084905. Pattern: ^[0-9]{1,16}$.  |
| `page` | number |  | 0-based page; defaults to 0.  |
| `sort` | string |  | Defaults to POPULARITY.  |
| `limit` | number |  | Reviews per page; defaults to 10.  |
| `filter` | string |  | Defaults to COMMENT.  |
| `with_summary` | boolean |  | Include the rating summary and group counts (default true).  |

## Details

This API retrieves buyer reviews and rating statistics for a single product on Kaspi.kz using its numeric SKU. It returns individual review entries with star ratings, text comments, pros, cons, and helpful votes, alongside overall rating distributions and group totals. Requests can be filtered by review type, sorted by date or popularity, and paginated.

### Use cases

- Analyze customer sentiment and common product defects highlighted in negative reviews.
- Monitor product quality trends and recent buyer feedback over time by sorting by date.
- Display customer review text, pros, cons, and user ratings on an external product page.
- Evaluate overall customer satisfaction using average rating values and star-tier distributions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kaspi-kz/reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"sku": "100084905"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `filter` | string | No | Defaults to COMMENT. |
| `limit` | number | No | Reviews per page; defaults to 10. |
| `page` | number | No | 0-based page; defaults to 0. |
| `sku` | string | Yes | Kaspi product id (SKU): the trailing number of a /shop/p/<slug>-<sku>/ URL, e.g. 100084905. Pattern: ^[0-9]{1,16}$. |
| `sort` | string | No | Defaults to POPULARITY. |
| `with_summary` | boolean | No | Include the rating summary and group counts (default true). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "country": "KZ",
  "filter": "COMMENT",
  "group_counts": [
    {
      "id": "ALL",
      "total": 236
    }
  ],
  "images_count": 127,
  "limit": 10,
  "next_page": 1,
  "observed_at_ms": 1798473999979,
  "page": 0,
  "reviews": [
    {
      "author": "Ирина",
      "cons": "Нет провода, очень неудобно.",
      "date": "14.09.2021",
      "helpful_votes": 7,
      "id": "9446738101240",
      "merchant_id": null,
      "merchant_name": null,
      "product_sku": "100084905",
      "product_title": "Циркуляционный насос Ц-32/6 СТАНДАРТ мощ: 40/60/90 Вт, напор - 3/5/6 м, до 50 л/мин, 2\" (1.25\") Вихрь 68/7/9",
      "product_url": "https://kaspi.kz/shop/p/tsirkuljatsionnyi-nasos-ts-32-6-standart-mosch-40-60-90-vt-napor---3-5-6-m-do-50-l-min-2-1-25-vihr-68-7-9-100084905/",
      "pros": null,
      "rating": 3,
      "text": "Доставили быстро."
    }
  ],
  "sku": "100084905",
  "sort": "POPULARITY",
  "summary": {
    "average_rating": 4.9,
    "distribution": [
      {
        "count": 222,
        "rating": 5
      }
    ]
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `group_counts[].id` | Identifier for the review filter category, such as ALL, COMMENT, or PICTURE. |
| `group_counts[].total` | Total count of reviews available under the specified filter group. |
| `reviews[].id` | Unique numeric string identifier for the customer review. |
| `reviews[].author` | Display name of the customer who posted the review. |
| `reviews[].date` | Publication date of the review formatted as DD.MM.YYYY. |
| `reviews[].rating` | Rating score given by the reviewer, expressed as an integer from 1 to 5. |
| `reviews[].helpful_votes` | Number of users who marked the review as helpful. |
| `reviews[].cons` | Specific disadvantages or complaints mentioned by the reviewer, or null if omitted. |
| `summary.average_rating` | Average customer rating for the product across all reviews, displayed as a decimal number. |
| `summary.distribution[].count` | Number of reviews that assigned the associated star rating level. |

### Notes

- The `sku` parameter requires the 1 to 16 digit product ID found at the end of a Kaspi product URL, which can be discovered via [kaspi-kz/search-products](search-products.md).
- Pagination is 0-based via the `page` parameter, returns up to 10 reviews per request via `limit`, and provides the index for `next_page` in the response.
- The `filter` parameter accepts COMMENT (default), ALL, POSITIVE, NEGATIVE, or PICTURE, and results can be ordered by POPULARITY (default) or DATE via the `sort` parameter.
- Setting `with_summary` to false excludes the `summary` and `group_counts` objects from the response to reduce payload size.
- Data comes from Kaspi.kz marketplace and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kaspi-kz/reviews.json`](../../../catalog/models/kaspi-kz/reviews.json) · Store page: https://www.sandbase.ai/model/kaspi-kz/reviews
