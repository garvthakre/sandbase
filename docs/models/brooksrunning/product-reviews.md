# Brooks Running Product Reviews API: pricing, parameters and code examples

`brooksrunning/product-reviews` · data API · Brooks Running · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/brooks-running.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=brooksrunning%2Fproduct-reviews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Customer opinions and fit feedback for a pid.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=brooksrunning%2Fproduct-reviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=brooksrunning%2Fproduct-reviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "brooksrunning/product-reviews", "pid": "110497"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('brooksrunning/product-reviews', {'pid': '110497'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("brooksrunning/product-reviews", {
  "pid": "110497"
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
	result, err := c.Run(ctx, "brooksrunning/product-reviews", sandbase.Params{
		"pid": "110497",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/brooksrunning/product-reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `pid` | string | yes | Master product id (style number), six digits; TurnTo aggregates reviews of every color/size variant under it. Pattern: ^[0-9]{6}$.  |
| `sort` | string |  | LOCAL is the PDP's default ordering; RECENT is newest first.  |
| `limit` | number |  | Limit.  |
| `offset` | number |  | Offset.  |

## Details

This API returns paginated customer reviews for a Brooks Running product, covering all sibling color and size variants under a style. Each review includes user ratings, feedback text, fit metrics, helpfulness votes, and reviewer sizing details. Requests require a six-digit master product identifier.

### Use cases

- Display customer reviews, ratings, and usage contexts on product comparison pages.
- Evaluate shoe sizing feedback to detect products that run small or narrow.
- Track the frequency of incentivized reviews across different product styles.
- Extract customer sentiment regarding shoe durability and comfort over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/brooksrunning/product-reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"pid": "110497"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |
| `pid` | string | Yes | Master product id (style number), six digits; TurnTo aggregates reviews of every color/size variant under it. Pattern: ^[0-9]{6}$. |
| `sort` | string | No | LOCAL is the PDP's default ordering; RECENT is newest first. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "limit": 10,
  "locale": "en_US",
  "next_offset": 10,
  "observed_at_ms": 1798474498794,
  "offset": 0,
  "pid": "110497",
  "product_title": "Ghost Amp",
  "reviews": [
    {
      "created_at": "Dec 25, 2026",
      "created_at_ms": 1798201572000,
      "dimensions": [
        {
          "label": "Length",
          "labels": [
            "Runs small"
          ],
          "value": 2
        }
      ],
      "down_votes": 0,
      "id": "221379",
      "incentivized": true,
      "incentivized_type": "SWEEPSTAKES",
      "locale": "en_US",
      "media_count": 0,
      "purchase_date": "Dec 4, 2026",
      "rating": 5,
      "recommended": false,
      "reviewer_attributes": [
        {
          "label": "Size ordered",
          "value": "9"
        }
      ],
      "text": "Some shoes hurt my feet after a few miles. I’ve found the ghosts to work best for me. Tried the ghost amps and they feel about the same but a little more spr...",
      "title": "Comfortable but not too soft",
      "up_votes": 0,
      "variant_sku": "1104971D130.090",
      "variant_url": "https://www.brooksrunning.com/en_us/mens/shoes/road-running-shoes/ghost-amp/1104971D130.090.html"
    }
  ],
  "sort": "LOCAL",
  "total": 168
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total count of reviews available for this product style. |
| `next_offset` | Offset integer to supply in the next query to retrieve the subsequent page of reviews. |
| `reviews[].id` | Unique string identifier for the individual customer review. |
| `reviews[].rating` | Numeric rating assigned by the reviewer, typically on a scale from 1 to 5. |
| `reviews[].text` | Written review content provided by the customer. |
| `reviews[].dimensions[].label` | Name of the structured evaluation metric, such as Length, Width, or Used For. |
| `reviews[].dimensions[].value` | Numeric index indicating where the review falls on the metric scale, or null for non-scalar dimensions. |
| `reviews[].incentivized` | Boolean indicating whether the review was submitted in connection with an incentive or sweepstakes. |
| `reviews[].reviewer_attributes[].value` | Customer attribute value, such as the ordered shoe size or typical shoe size. |
| `reviews[].variant_sku` | Specific SKU code for the colorway or size variant purchased by the reviewer. |

### Notes

- The pid parameter must be a six-digit string corresponding to the master product style number.
- Pagination uses limit and offset, advancing by passing next_offset into subsequent requests.
- Sorting accepts LOCAL for default store ranking or RECENT for chronological ordering.
- To fetch aggregate rating histograms and score averages instead of full review texts, use [brooksrunning/review-summary](review-summary.md).
- Data comes from Brooks Running and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/brooksrunning/product-reviews.json`](../../../catalog/models/brooksrunning/product-reviews.json) · Store page: https://www.sandbase.ai/model/brooksrunning/product-reviews
