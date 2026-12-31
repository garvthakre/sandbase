# Micro Center US Product Reviews API: pricing, parameters and code examples

`microcenter/get-reviews` · data API · Micro Center US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/micro-center-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=microcenter%2Fget-reviews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_products or get_product, when the review text, ratings or recommendation counts for a product id are needed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=microcenter%2Fget-reviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=microcenter%2Fget-reviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "microcenter/get-reviews", "product_id": "692369"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('microcenter/get-reviews', {'product_id': '692369'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("microcenter/get-reviews", {
  "product_id": "692369"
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
	result, err := c.Run(ctx, "microcenter/get-reviews", sandbase.Params{
		"product_id": "692369",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/microcenter/get-reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Bazaarvoice sort; default SubmissionTime:desc.  |
| `limit` | number |  | Reviews per page; default 10.  |
| `offset` | number |  | 0-based offset; default 0.  |
| `product_id` | string | yes | Micro Center product id (the program zero-pads it to Bazaarvoice's 7-digit form). Pattern: ^[0-9]{1,8}$.  |

## Details

This API retrieves customer reviews, rating statistics, and recommendation counts for a specific Micro Center product. It requires a numeric product identifier and accepts optional parameters for page offset, limit, and sort order. It returns both aggregated metrics and a list of individual review records.

### Use cases

- Display customer review summaries and feedback on product comparison pages.
- Track shifts in average product ratings and verified purchaser satisfaction over time.
- Extract common user-reported hardware issues or defect complaints from written review text.
- Calculate the proportion of verified buyers who recommend a given product.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/microcenter/get-reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": "692369"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Reviews per page; default 10. |
| `offset` | number | No | 0-based offset; default 0. |
| `product_id` | string | Yes | Micro Center product id (the program zero-pads it to Bazaarvoice's 7-digit form). Pattern: ^[0-9]{1,8}$. |
| `sort` | string | No | Bazaarvoice sort; default SubmissionTime:desc. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "average_rating": 4.819672131147541,
  "bv_product_id": "0692369",
  "limit": 10,
  "next_offset": 10,
  "observed_at_ms": 1798474045934,
  "offset": 0,
  "product_id": "692369",
  "product_name": "Zotac NVIDIA GeForce RTX 5070 SOLID Triple Fan 12GB GDDR7 PCIe 5.0 Graphics Card",
  "product_url": "https://www.microcenter.com/product/692369/NVIDIA_GeForce_RTX_5070_SOLID_Triple_Fan_12GB_GDDR7_PCIe_50_Graphics_Card",
  "recommended_count": 23,
  "review_count": 61,
  "reviews": [
    {
      "helpful_votes": 0,
      "id": "281702961",
      "nickname": null,
      "not_helpful_votes": 0,
      "rating": 5,
      "ratings_only": true,
      "recommended": null,
      "submitted_at": "2026-11-11T23:32:54.000+00:00",
      "text": null,
      "title": null,
      "verified_purchaser": true
    }
  ],
  "total": 61
}
```

### Response fields

| Field | Meaning |
|---|---|
| `average_rating` | The overall mean rating score across all reviews, on a 1 to 5 scale. |
| `review_count` | The total number of customer reviews and ratings submitted for the product. |
| `recommended_count` | The number of reviewers who marked that they recommend the product. |
| `next_offset` | The offset value to provide in the next request to fetch the following page of reviews. |
| `reviews[].id` | Unique identifier for the specific review record. |
| `reviews[].rating` | The numerical score given by the reviewer, on a scale from 1 to 5. |
| `reviews[].ratings_only` | Boolean indicating whether the submission is a standalone star rating without a title or text. |
| `reviews[].verified_purchaser` | Boolean indicating whether the reviewer's purchase of the product was confirmed. |
| `reviews[].submitted_at` | ISO 8601 timestamp with timezone offset showing when the review was submitted. |

### Notes

- The product_id must be a numeric string between 1 and 8 digits, which can be retrieved from [microcenter/get-product](get-product.md) or [microcenter/search-products](search-products.md).
- Pagination is managed with offset and limit; use next_offset from the response to advance through review pages.
- Reviews that have ratings_only set to true will contain null values for title, text, and nickname.
- Results are ordered newest first by default using SubmissionTime:desc.
- Data comes from Micro Center US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/microcenter/get-reviews.json`](../../../catalog/models/microcenter/get-reviews.json) · Store page: https://www.sandbase.ai/model/microcenter/get-reviews
