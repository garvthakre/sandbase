# Amazon Italy Review Summary API: pricing, parameters and code examples

`amazon-it/review-summary` · data API · Amazon Italy · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-italy.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-it%2Freview-summary#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get the review summary the public Amazon.it product page shows: average rating, rating count, the 5-to-1 star histogram and the top reviews on the page (text, stars, date, verified buy).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-it%2Freview-summary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-it%2Freview-summary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-it/review-summary", "asin": "B089ZV1BLH"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-it/review-summary', {'asin': 'B089ZV1BLH'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-it/review-summary", {
  "asin": "B089ZV1BLH"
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
	result, err := c.Run(ctx, "amazon-it/review-summary", sandbase.Params{
		"asin": "B089ZV1BLH",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-it/review-summary` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | HTTPS amazon.it /dp/ASIN or /gp/product/ASIN URL. Supply this or asin. Pattern: ^https://(?:www\.)?amazon\.it/(?:[^?#]*/)?(?:dp\|gp/product)/[A-Za-z0-9]{10}(?:[/?#]\|$).  |
| `asin` | string |  | Amazon.it ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$.  |

## Details

The Amazon Italy Review Summary API extracts customer review metadata directly from public Amazon.it product pages. It returns the overall star rating, total review count, star rating breakdown, and featured top reviews for a given product. Requests require either a 10-character Amazon.it ASIN or a valid product page URL.

### Use cases

- Track customer satisfaction scores and rating counts for products listed on Amazon.it.
- Monitor distribution changes across 1-star to 5-star ratings over time.
- Extract customer sentiment and recurring issues from featured top reviews.
- Audit verified purchase status on highlighted product reviews.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-it/review-summary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asin": "B089ZV1BLH"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asin` | string | No | Amazon.it ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$. |
| `url` | string | No | HTTPS amazon.it /dp/ASIN or /gp/product/ASIN URL. Supply this or asin. Pattern: ^https://(?:www\.)?amazon\.it/(?:[^?#]*/)?(?:dp/gp/product)/[A-Za-z0-9]{10}(?:[/?#]/$). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asin": "B089ZV1BLH",
  "asin_redirected": false,
  "count": 2,
  "count_text": "(30)",
  "country": "IT",
  "coverage": "product_page_sample",
  "histogram": [
    {
      "percent": 67,
      "stars": 5
    }
  ],
  "observed_at_ms": 1798477161412,
  "rating": 4.2,
  "rating_count": 30,
  "rating_text": "4,2 su 5 stelle",
  "requested_asin": "B089ZV1BLH",
  "title": "OSOYOO Cavo piatto flessibile 15 pin 1 mm Pitch FFC FPC 6 pollici 12\" 19,6 pollici di lunghezza per OSOYOO Raspberry pi DSI",
  "top_reviews": [
    {
      "author": "N.Schneck",
      "country": "Stati Uniti",
      "date": "2024-10-29",
      "date_text": "Recensito negli Stati Uniti il 29 ottobre 2024",
      "helpful_votes": null,
      "id": "RGTWM7VNQT759",
      "rating": 1,
      "text": "Bought this cable set to extend my connection between my official Raspberry Pi 4b and my BigTreeTech Pi TFT70 v2.1 touch screen. These don't work at all. I t...",
      "title": "Heats Up & Doesn't Work on RPi 4b",
      "url": "https://www.amazon.it/gp/customer-reviews/RGTWM7VNQT759",
      "variation": [],
      "verified_purchase": true
    }
  ],
  "url": "https://www.amazon.it/dp/B089ZV1BLH"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `asin` | The 10-character Amazon Standard Identification Number (ASIN) resolved for the product. |
| `rating` | Average customer rating out of 5 as a floating-point number. |
| `rating_count` | Total count of ratings submitted for this product. |
| `histogram[].stars` | Star level for the histogram entry, ranging from 1 to 5. |
| `histogram[].percent` | Integer percentage of total ratings corresponding to this star tier. |
| `top_reviews[].id` | Unique alphanumeric identifier for the customer review. |
| `top_reviews[].rating` | Star rating given by the reviewer as an integer from 1 to 5. |
| `top_reviews[].date` | Publication date of the review formatted as YYYY-MM-DD. |
| `top_reviews[].verified_purchase` | Boolean flag indicating if the review is confirmed as an Amazon verified purchase. |
| `observed_at_ms` | Unix timestamp in milliseconds when the page data was retrieved. |

### Notes

- Provide either `asin` (10-character alphanumeric string or ISBN-10) or `url` (valid amazon.it `/dp/` or `/gp/product/` address).
- Only reviews displayed on the main product page are returned; full paginated review histories (/product-reviews) are not collected.
- To retrieve core product details such as descriptions, brand, or dimensions, use the [amazon-it/product](product.md) API.
- Data comes from Amazon Italy and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-it/review-summary.json`](../../../catalog/models/amazon-it/review-summary.json) · Store page: https://www.sandbase.ai/model/amazon-it/review-summary
