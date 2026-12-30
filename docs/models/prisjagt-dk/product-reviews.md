# Prisjagt Denmark Product Reviews API: pricing, parameters and code examples

`prisjagt-dk/product-reviews` · data API · Prisjagt Denmark · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/prisjagt-denmark.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=prisjagt-dk%2Fproduct-reviews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

What buyers say about a known product id.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=prisjagt-dk%2Fproduct-reviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=prisjagt-dk%2Fproduct-reviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "prisjagt-dk/product-reviews", "product_id": 13151257}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('prisjagt-dk/product-reviews', {'product_id': 13151257})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("prisjagt-dk/product-reviews", {
  "product_id": 13151257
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
	result, err := c.Run(ctx, "prisjagt-dk/product-reviews", sandbase.Params{
		"product_id": 13151257,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/prisjagt-dk/product-reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A prisjagt.dk/product.php?p=<id> URL instead of product_id.  |
| `cursor` | string |  | next_cursor from the previous page.  |
| `page_size` | number |  | Reviews per page.  |
| `product_id` | number |  | Prisjagt product id (the `p` in /product.php?p=). From search_products, suggest, list_category or get_products.  |

## Details

This API retrieves user reviews and rating summaries for a specific product listed on Prisjagt Denmark. It accepts either a numeric product ID or a product URL, along with optional pagination parameters. Returned data includes pooled Nordic reviews with their original text, Danish translations, ratings, submission timestamps, and rating distributions.

### Use cases

- Display user ratings and localized review excerpts on consumer product pages.
- Track customer satisfaction and product feedback trends across Nordic markets.
- Analyze review rating distributions to filter out low-rated products from catalogs.
- Aggregate helpful user feedback to identify common product defects or strengths.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/prisjagt-dk/product-reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": 13151257}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from the previous page. |
| `page_size` | number | No | Reviews per page. |
| `product_id` | number | No | Prisjagt product id (the `p` in /product.php?p=). From search_products, suggest, list_category or get_products. |
| `url` | string | No | A prisjagt.dk/product.php?p=<id> URL instead of product_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 3,
  "currency": "DKK",
  "market": "DK",
  "next_cursor": null,
  "observed_at_ms": 1798477767702,
  "product_id": 13151257,
  "reviews": [
    {
      "created_at": "2025-01-02T14:49:52.000Z",
      "helpful_count": 1,
      "id": 620436,
      "language": null,
      "market": "SE",
      "rating": 5,
      "text": "Fantastisk! Köpte denna som min första airfryer och har använt den så många gånger redan. De inbyggda programmen och funktionerna är guld värda.",
      "translations": [
        {
          "language": "da",
          "text": "Fantastisk! Købte denne som min første airfryer og har brugt den så mange gange allerede. De indbyggede programmer og funktioner er guld værd."
        }
      ],
      "updated_at": "2025-01-02T14:49:52.000Z"
    }
  ],
  "summary": {
    "average_rating": 4.375,
    "distribution": [
      {
        "count": 0,
        "percentage": 0,
        "rating": 1
      }
    ],
    "review_count": 3
  },
  "url": "https://prisjagt.dk/product.php?p=13151257"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_id` | The unique numeric identifier of the product on Prisjagt. |
| `next_cursor` | A pagination token for fetching the next page of reviews, or null if no further pages exist. |
| `summary.average_rating` | The overall average rating for the product across all recorded reviews. |
| `summary.distribution[].percentage` | The percentage of total reviews that gave the specified rating score. |
| `reviews[].market` | The two-letter country code of the Nordic market where the review originated, such as SE or DK. |
| `reviews[].rating` | The integer star rating awarded by the reviewer, typically on a scale of 1 to 5. |
| `reviews[].text` | The original review text written by the user in their local language. |
| `reviews[].translations[].text` | The Danish translation of the review text provided by the platform. |
| `reviews[].helpful_count` | The total number of users who flagged the review as helpful. |

### Notes

- Identify the target item using either a numeric `product_id` or a full Prisjagt product `url`.
- You can find valid product IDs using [prisjagt-dk/search-products](search-products.md) or [prisjagt-dk/get-product](get-product.md).
- Reviews are pooled across Sweden, Norway, Denmark, and Finland; non-Danish entries include automatic Danish translations under `translations`.
- Paginate through review lists by passing the `next_cursor` value into the `cursor` request parameter.
- Data comes from Prisjagt Denmark and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/prisjagt-dk/product-reviews.json`](../../../catalog/models/prisjagt-dk/product-reviews.json) · Store page: https://www.sandbase.ai/model/prisjagt-dk/product-reviews
