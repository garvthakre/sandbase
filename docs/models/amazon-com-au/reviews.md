# Amazon Australia Reviews API: pricing, parameters and code examples

`amazon-com-au/reviews` · data API · Amazon Australia · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-australia.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-com-au%2Freviews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Retrieve customer review text, rating, date, verified-buy status and source links for an Amazon.com.au ASIN.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-au%2Freviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-au%2Freviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-com-au/reviews", "asin": "B09B8TGJST"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-com-au/reviews', {'asin': 'B09B8TGJST'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-com-au/reviews", {
  "asin": "B09B8TGJST"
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
	result, err := c.Run(ctx, "amazon-com-au/reviews", sandbase.Params{
		"asin": "B09B8TGJST",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-com-au/reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | HTTPS amazon.com.au /dp/ASIN or /gp/product/ASIN URL. Supply this or asin. Pattern: ^https://(?:www\.)?amazon\.com\.au/(?:[^?#]*/)?(?:dp\|gp/product)/[A-Za-z0-9]{10}(?:[/?#]\|$).  |
| `asin` | string |  | Amazon.com.au ASIN (10 letters or digits; ISBN-10 for books). Pattern: ^[A-Za-z0-9]{10}$.  |

## Details

The Amazon Australia Reviews API retrieves customer reviews and aggregate rating data visible on an Amazon.com.au product listing. It accepts either a 10-character Amazon Standard Identification Number (ASIN) or a direct product page URL. The response includes overall star ratings, review counts, a percentage star histogram, and a sample of top reviews with text and metadata.

### Use cases

- Monitor verified buyer sentiment and common feedback on Australian product listings.
- Track average product ratings and star breakdown distributions over time.
- Extract customer-reported product issues for specific variations such as color or size.
- Audit helpful vote counts on top reviews to identify influential customer feedback.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-com-au/reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asin": "B09B8TGJST"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asin` | string | No | Amazon.com.au ASIN (10 letters or digits; ISBN-10 for books). Pattern: ^[A-Za-z0-9]{10}$. |
| `url` | string | No | HTTPS amazon.com.au /dp/ASIN or /gp/product/ASIN URL. Supply this or asin. Pattern: ^https://(?:www\.)?amazon\.com\.au/(?:[^?#]*/)?(?:dp/gp/product)/[A-Za-z0-9]{10}(?:[/?#]/$). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asin": "B09B8TGJST",
  "asin_redirected": false,
  "count": 8,
  "count_text": "1,560 reviews",
  "country": "AU",
  "coverage": "product_page_sample",
  "histogram": [
    {
      "percent": 77,
      "stars": 5
    }
  ],
  "observed_at_ms": 1798477189212,
  "rating": 4.6,
  "rating_count": 1560,
  "rating_text": "4.6 out of 5 stars",
  "requested_asin": "B09B8TGJST",
  "reviews": [
    {
      "author": "Miss Dysfunktion",
      "country": "Australia",
      "date": "2026-07-10",
      "date_text": "Reviewed in Australia on 10 July 2026",
      "helpful_votes": 5,
      "id": "R3LYIP65LR2HI9",
      "rating": 5,
      "section": "australia",
      "text": "This is my third Echo device, which probably tells you everything you need to know about whether I'd recommend them.\nEach one I've owned has been an upgrade ...",
      "title": "Apparently I'm collecting Echo devices now",
      "url": "https://www.amazon.com.au/gp/customer-reviews/R3LYIP65LR2HI9",
      "variation": [
        "Colour Name: Charcoal"
      ],
      "verified_purchase": true
    }
  ],
  "title": "Echo Dot (5th Gen) | Bluetooth smart speaker with big vibrant sound and Wi-Fi | Deep Sea Blue, with Alexa+ Early Access",
  "url": "https://www.amazon.com.au/dp/B09B8TGJST"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `asin` | The 10-character Amazon Standard Identification Number for the reviewed item. |
| `rating` | The average overall product rating, expressed as a decimal number out of 5. |
| `rating_count` | The total number of customer ratings recorded for the product. |
| `histogram[].stars` | The specific star tier for the distribution entry, ranging from 1 to 5. |
| `histogram[].percent` | The percentage of total ratings assigned to the corresponding star level. |
| `reviews[].id` | The unique identifier string assigned to the individual customer review. |
| `reviews[].date` | The publication date of the review formatted as YYYY-MM-DD. |
| `reviews[].helpful_votes` | The number of other customers who marked the review as helpful. |
| `reviews[].verified_purchase` | A boolean indicating whether the reviewer purchased the item via Amazon. |
| `reviews[].variation[]` | A list of product attributes detailing the specific item variant purchased by the reviewer. |

### Notes

- Requests require either a 10-character alphanumeric 'asin' or a valid Amazon.com.au product 'url'.
- Returned review lists represent a sample of top reviews visible to unauthenticated users; paginated and filtered review histories are not supported.
- For core product pricing, availability, and seller details, use the [amazon-com-au/product](product.md) API.
- Data comes from Amazon Australia and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-com-au/reviews.json`](../../../catalog/models/amazon-com-au/reviews.json) · Store page: https://www.sandbase.ai/model/amazon-com-au/reviews
