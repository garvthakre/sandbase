# Prisjakt Sweden Get Product Reviews API: pricing, parameters and code examples

`prisjakt-nu/get-product-reviews` · data API · Prisjakt Sweden · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/prisjakt-sweden.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=prisjakt-nu%2Fget-product-reviews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Reading what Swedish buyers say about a product; combine with get_product for prices.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=prisjakt-nu%2Fget-product-reviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=prisjakt-nu%2Fget-product-reviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "prisjakt-nu/get-product-reviews", "product_id": 12105524}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('prisjakt-nu/get-product-reviews', {'product_id': 12105524})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("prisjakt-nu/get-product-reviews", {
  "product_id": 12105524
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
	result, err := c.Run(ctx, "prisjakt-nu/get-product-reviews", sandbase.Params{
		"product_id": 12105524,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/prisjakt-nu/get-product-reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | `next_cursor` from the previous page; omit for the first page.  |
| `page_size` | number |  | Page size.  |
| `product_id` | number | yes | Product id.  |

## Details

This API retrieves user reviews and rating summaries for a specific product on Prisjakt Sweden. It requires a numeric Prisjakt product ID, with optional parameters to control page size and cursor-based pagination. It returns individual review entries including numerical ratings and text, alongside aggregate score metrics.

### Use cases

- Analyze Swedish consumer sentiment and feedback for a specific consumer product.
- Display verified user reviews and star ratings on localized product detail pages.
- Track product quality perception by monitoring the distribution of 1 to 5 star ratings.
- Combine customer satisfaction ratings with pricing data retrieved via the product lookup API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/prisjakt-nu/get-product-reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": 12105524}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` from the previous page; omit for the first page. |
| `page_size` | number | No | Page size. |
| `product_id` | number | Yes | Product id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 2,
  "country": "SE",
  "cursor": null,
  "has_more": false,
  "next_cursor": null,
  "observed_at_ms": 1798477230752,
  "page_size": 20,
  "product_id": 12105524,
  "reviews": [
    {
      "author_name": "Filip27",
      "created_at": "2025-06-22T17:04:03.000Z",
      "id": "621884",
      "language": null,
      "market": "SE",
      "rating": 2,
      "text": "Jag skulle avråda från att köpa iPhone 15 eftersom att den inte kommer få tillgång till Apple Intelligence (Apples egen AI), endast iPhone 15 Pro och iPhone ...",
      "updated_at": "2025-06-22T17:04:03.000Z"
    }
  ],
  "summary": {
    "average_rating": 3.5,
    "distribution": [
      {
        "count": 0,
        "percentage": 0,
        "rating": 1
      }
    ],
    "review_count": 2
  },
  "url": "https://www.prisjakt.nu/produkt.php?p=12105524"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_id` | The unique numeric identifier of the product on Prisjakt. |
| `count` | The number of review items returned in the current response page. |
| `has_more` | Boolean flag indicating whether additional pages of reviews are available. |
| `next_cursor` | The pagination token to provide as the cursor parameter for fetching the next page, or null if no further pages exist. |
| `reviews[].author_name` | The display name of the reviewer, or null if submitted anonymously. |
| `reviews[].rating` | The review score given by the user on an integer scale from 1 to 5. |
| `reviews[].text` | The full text comment submitted by the reviewer. |
| `reviews[].created_at` | ISO 8601 timestamp indicating when the review was originally published. |
| `summary.average_rating` | The average review score across all submitted user ratings for this product. |
| `summary.distribution[].percentage` | The percentage of total reviews that correspond to a specific integer rating. |

### Notes

- To retrieve subsequent pages of reviews, pass the value from `next_cursor` into the `cursor` request parameter.
- Combine this endpoint with [prisjakt-nu/get-product](get-product.md) to fetch current product prices alongside consumer reviews.
- The `author_name` and `language` fields inside the `reviews` array can be null.
- Data comes from Prisjakt Sweden and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/prisjakt-nu/get-product-reviews.json`](../../../catalog/models/prisjakt-nu/get-product-reviews.json) · Store page: https://www.sandbase.ai/model/prisjakt-nu/get-product-reviews
