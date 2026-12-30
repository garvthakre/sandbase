# Amazon Spain Review Summary API: pricing, parameters and code examples

`amazon-es/review-summary` · data API · Amazon Spain · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-spain.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-es%2Freview-summary#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get the review summary the public Amazon.es product page shows: average rating, rating count, the 5-to-1 star histogram and the top reviews on the page (text, stars, date, verified buy).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-es%2Freview-summary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-es%2Freview-summary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-es/review-summary", "asin": "B0CFXQP9MP"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-es/review-summary', {'asin': 'B0CFXQP9MP'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-es/review-summary", {
  "asin": "B0CFXQP9MP"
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
	result, err := c.Run(ctx, "amazon-es/review-summary", sandbase.Params{
		"asin": "B0CFXQP9MP",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-es/review-summary` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | HTTPS amazon.es /dp/ASIN or /gp/product/ASIN URL. Supply this or asin. Pattern: ^https://(?:www\.)?amazon\.es/(?:[^?#]*/)?(?:dp\|gp/product)/[A-Za-z0-9]{10}(?:[/?#]\|$).  |
| `asin` | string |  | Amazon.es ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$.  |

## Details

This API retrieves the public customer review summary from an Amazon Spain (amazon.es) product page using a 10-character ASIN or a product URL. It returns aggregated rating metrics, the 5-to-1 star percentage histogram, and the top featured reviews displayed on the main product listing. When Amazon serves a lightweight version of the product page, it populates the histogram from the rating popover while leaving the top reviews list empty.

### Use cases

- Track shifts in overall customer sentiment and star ratings for products on Amazon Spain.
- Monitor verified buyer feedback and common complaints from top-ranked customer reviews.
- Audit rating distribution histograms across product variations to evaluate customer satisfaction consistency.
- Display current product star ratings and review counts inside external catalog software.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-es/review-summary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asin": "B0CFXQP9MP"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asin` | string | No | Amazon.es ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$. |
| `url` | string | No | HTTPS amazon.es /dp/ASIN or /gp/product/ASIN URL. Supply this or asin. Pattern: ^https://(?:www\.)?amazon\.es/(?:[^?#]*/)?(?:dp/gp/product)/[A-Za-z0-9]{10}(?:[/?#]/$). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asin": "B0CFXQP9MP",
  "asin_redirected": false,
  "count": 8,
  "count_text": "(438)",
  "country": "ES",
  "coverage": "histogram_only",
  "histogram": [
    {
      "percent": 76,
      "stars": 5
    }
  ],
  "observed_at_ms": 1798477152970,
  "rating": 4.4,
  "rating_count": 438,
  "rating_text": "4,4 de 5 estrellas",
  "requested_asin": "B0CFXQP9MP",
  "title": "FOREO Bear 2 - Dispositivo facial avanzado de microcorriente para levantamiento y tonificación, herramienta antienvejecimiento, firme y contorneado, no invas...",
  "top_reviews": [
    {
      "author": "Alejandro",
      "country": "España",
      "date": "2026-11-07",
      "date_text": "Reseñado en España el 7 de noviembre de 2026",
      "helpful_votes": 2,
      "id": "R3FI89VESZT76B",
      "rating": 5,
      "text": "Llevo poquito tiempo usándolo pero puedo decir que creo que me enamora el foreo bear 2! Es cómodo, fácil de usar y se ven resultados.",
      "title": "Maravilla de aparato",
      "url": "https://www.amazon.es/gp/customer-reviews/R3FI89VESZT76B",
      "variation": [
        "Color: Plateado, Negro"
      ],
      "verified_purchase": true
    }
  ],
  "url": "https://www.amazon.es/dp/B0CFXQP9MP"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `asin` | The resolved 10-character Amazon Standard Identification Number (ASIN) for the product. |
| `rating` | The average customer rating score out of 5 stars as a decimal number. |
| `rating_count` | The total number of customer ratings recorded for the product. |
| `histogram[].stars` | The review star tier for the breakdown entry, from 1 to 5. |
| `histogram[].percent` | The percentage share of total ratings represented by this star tier. |
| `coverage` | The scope of extracted review data, such as indicating whether only histogram details were accessible. |
| `top_reviews[].id` | The unique review identifier on Amazon, such as 'R3FI89VESZT76B'. |
| `top_reviews[].date` | The publication date of the review formatted as YYYY-MM-DD. |
| `top_reviews[].helpful_votes` | The number of users who marked the review as helpful. |
| `top_reviews[].verified_purchase` | Boolean flag indicating if the review was posted by a verified purchaser. |

### Notes

- Requests accept either a 10-character 'asin' parameter or a direct Amazon.es product page 'url'.
- Only featured reviews visible on the main product listing are returned; paginated review lists require authentication and are not extracted.
- When Amazon serves a lightweight product page, 'top_reviews' will be an empty array and 'coverage' reflects histogram-only extraction.
- To look up catalog details and buy box attributes alongside reviews, use the [amazon-es/product](product.md) API.
- Data comes from Amazon Spain and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-es/review-summary.json`](../../../catalog/models/amazon-es/review-summary.json) · Store page: https://www.sandbase.ai/model/amazon-es/review-summary
