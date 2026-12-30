# Amazon Netherlands Review Summary API: pricing, parameters and code examples

`amazon-nl/review-summary` · data API · Amazon Netherlands · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-netherlands.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-nl%2Freview-summary#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get the review summary the public Amazon.nl product page shows: average rating, rating count, the 5-to-1 star histogram and the top reviews on the page, both the Dutch ones and the "Toprecensies uit andere landen"…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-nl%2Freview-summary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-nl%2Freview-summary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-nl/review-summary", "asin": "B09B8X9RGM"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-nl/review-summary', {'asin': 'B09B8X9RGM'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-nl/review-summary", {
  "asin": "B09B8X9RGM"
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
	result, err := c.Run(ctx, "amazon-nl/review-summary", sandbase.Params{
		"asin": "B09B8X9RGM",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-nl/review-summary` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | HTTPS amazon.nl /dp/ASIN or /gp/product/ASIN URL. Supply this or asin. Pattern: ^https://(?:www\.)?amazon\.nl/(?:[^?#]*/)?(?:dp\|gp/product)/[A-Za-z0-9]{10}(?:[/?#]\|$).  |
| `asin` | string |  | Amazon.nl ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$.  |

## Details

The Amazon Netherlands Review Summary API extracts customer rating metrics and featured reviews from public Amazon.nl product pages. It returns the aggregate rating, total rating count, star rating histogram, and top displayed reviews with reviewer metadata. Requests require either a 10-character ASIN or a direct Amazon.nl product URL.

### Use cases

- Monitor average ratings and review count changes for products on Amazon.nl.
- Inspect top customer feedback and verified purchase reviews to identify common product defects.
- Evaluate star rating percentage distributions across competitor listings.
- Analyze sentiment differences between local Dutch reviewers and international buyers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-nl/review-summary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asin": "B09B8X9RGM"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asin` | string | No | Amazon.nl ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$. |
| `url` | string | No | HTTPS amazon.nl /dp/ASIN or /gp/product/ASIN URL. Supply this or asin. Pattern: ^https://(?:www\.)?amazon\.nl/(?:[^?#]*/)?(?:dp/gp/product)/[A-Za-z0-9]{10}(?:[/?#]/$). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asin": "B09B8X9RGM",
  "asin_redirected": false,
  "count": 13,
  "count_text": "(198.440)",
  "country": "NL",
  "coverage": "histogram_only",
  "histogram": [
    {
      "percent": 75,
      "stars": 5
    }
  ],
  "observed_at_ms": 1798477254378,
  "rating": 4.5,
  "rating_count": 198440,
  "rating_text": "4,5 van 5 sterren",
  "requested_asin": "B09B8X9RGM",
  "title": "Amazon Echo Dot (model 2022) – Imposant geluid – Smartspeaker met wifi, bluetooth en Alexa – spreekt Nederlands – Antraciet, met Alexa+ Early Access",
  "top_reviews": [
    {
      "author": "Fran",
      "country": "Nederland",
      "date": "2025-12-12",
      "date_text": "Beoordeeld in Nederland op 12 december 2025",
      "helpful_votes": 19,
      "id": "R1GTM8H8CU4BLH",
      "rating": 5,
      "text": "Aaw, ik wilde twee Echo Dots (5e generatie) cadeau geven aan mijn zoons. Omdat ik zelf totaal geen ervaring had met slimme speakers en niet wist of het wel é...",
      "title": "Blij verrast – nu al fan van de Echo Dot (5e generatie)!",
      "url": "https://www.amazon.nl/gp/customer-reviews/R1GTM8H8CU4BLH",
      "variation": [
        "Kleur: Wit"
      ],
      "verified_purchase": true
    }
  ],
  "url": "https://www.amazon.nl/dp/B09B8X9RGM"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `rating` | Average product rating expressed as a decimal out of 5. |
| `rating_count` | Total count of customer ratings submitted for the product. |
| `histogram[].stars` | The star tier for the histogram bucket, from 1 to 5. |
| `histogram[].percent` | Percentage of total ratings falling into the specified star tier. |
| `coverage` | Indicates the level of data extracted, such as 'histogram_only' when top reviews are omitted. |
| `top_reviews[].rating` | Star rating assigned by the individual reviewer from 1 to 5. |
| `top_reviews[].text` | Main text body of the customer review. |
| `top_reviews[].verified_purchase` | Boolean flag indicating whether the reviewer was verified as having purchased the item on Amazon. |
| `top_reviews[].country` | Country where the review was submitted, such as 'Nederland'. |

### Notes

- Supply either a 10-character alphanumeric `asin` or a full Amazon.nl `url` containing `/dp/` or `/gp/product/`.
- Paginated review lists require account authentication and are not retrieved; the response includes only the top reviews visible on the main listing page.
- When Amazon displays a lightweight product page, review histogram metrics are parsed from the rating popover and `top_reviews` will be empty.
- For core product details and specifications outside of review metrics, use [amazon-nl/product](product.md).
- Data comes from Amazon Netherlands and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-nl/review-summary.json`](../../../catalog/models/amazon-nl/review-summary.json) · Store page: https://www.sandbase.ai/model/amazon-nl/review-summary
