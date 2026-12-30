# Amazon Japan Review Summary API: pricing, parameters and code examples

`amazon-co-jp/review-summary` · data API · Amazon Japan · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-japan.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-co-jp%2Freview-summary#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get the review summary the public Amazon.co.jp product page shows: average rating, rating count, the 5-to-1 star histogram and the top reviews on the page (text, stars, date, verified buy).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-co-jp%2Freview-summary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-co-jp%2Freview-summary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-co-jp/review-summary", "asin": "B0C93G2M83"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-co-jp/review-summary', {'asin': 'B0C93G2M83'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-co-jp/review-summary", {
  "asin": "B0C93G2M83"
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
	result, err := c.Run(ctx, "amazon-co-jp/review-summary", sandbase.Params{
		"asin": "B0C93G2M83",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-co-jp/review-summary` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | HTTPS amazon.co.jp product URL (/dp/{asin} or /gp/product/{asin}). Pattern: ^https://(?:www\.)?amazon\.co\.jp/(?:[^?#]*/)?(?:dp\|gp/product)/[A-Za-z0-9]{10}(?:[/?#]\|$).  |
| `asin` | string |  | Amazon.co.jp ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$.  |

## Details

This API retrieves the public review summary and featured top customer reviews displayed on an Amazon.co.jp product page. It accepts either a 10-character Amazon.co.jp ASIN (or ISBN-10) or a canonical product page URL as input. Returned data includes average star ratings, review counts, the star percentage breakdown, and top review details.

### Use cases

- Monitor customer sentiment and rating distributions for specific ASINs on Amazon Japan.
- Display verified purchaser feedback and star ratings on external e-commerce comparison sites.
- Track changes in a product's review volume and aggregate score over time.
- Extract sample review text and helpful vote counts for product feedback analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-co-jp/review-summary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asin": "B0C93G2M83"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asin` | string | No | Amazon.co.jp ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$. |
| `url` | string | No | HTTPS amazon.co.jp product URL (/dp/{asin} or /gp/product/{asin}). Pattern: ^https://(?:www\.)?amazon\.co\.jp/(?:[^?#]*/)?(?:dp/gp/product)/[A-Za-z0-9]{10}(?:[/?#]/$). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asin": "B0C93G2M83",
  "asin_redirected": false,
  "count": 13,
  "count_text": "(2,223)",
  "country": "JP",
  "coverage": "histogram_only",
  "histogram": [
    {
      "percent": 65,
      "stars": 5
    }
  ],
  "observed_at_ms": 1798477240620,
  "rating": 4.4,
  "rating_count": 2223,
  "rating_text": "5つ星のうち4.4",
  "requested_asin": "B0C93G2M83",
  "title": "Amazonベーシック USB4ケーブル USB-C - USB-C 240W 40Gbps 1m Thunderbolt 3/4対応 8Kビデオ 急速充電ケーブル USB-IF認証取得",
  "top_reviews": [
    {
      "author": "雪国カメラマン",
      "country": "日本",
      "date": "2026-11-25",
      "date_text": "2026年11月25日に日本でレビュー済み",
      "helpful_votes": 1,
      "id": "RYQIXMQ79J6BP",
      "rating": 5,
      "text": "伝送速度が速いのにも関わらず安価である。ケーブル本体も柔らかく、信頼して使用可能。",
      "title": "コスパ優良",
      "url": "https://www.amazon.co.jp/gp/customer-reviews/RYQIXMQ79J6BP",
      "variation": [],
      "verified_purchase": true
    }
  ],
  "url": "https://www.amazon.co.jp/dp/B0C93G2M83"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `asin` | The resolved 10-character Amazon Standard Identification Number for the product. |
| `rating` | The average overall product rating expressed as a decimal out of 5 stars. |
| `rating_count` | The total number of customer ratings recorded for the product. |
| `coverage` | The scope of review data parsed from the page layout, such as 'histogram_only'. |
| `histogram[].stars` | The specific star rating tier, ranging from 1 to 5. |
| `histogram[].percent` | The percentage of total ratings attributed to this star level, as an integer. |
| `top_reviews[].id` | The unique Amazon customer review identifier string. |
| `top_reviews[].rating` | The star rating given by the reviewer, as an integer from 1 to 5. |
| `top_reviews[].verified_purchase` | Boolean indicating whether the reviewer is confirmed to have bought the item on Amazon. |
| `top_reviews[].helpful_votes` | The number of users who marked the review as helpful. |

### Notes

- Requires either a 10-character ASIN/ISBN-10 via 'asin' or a full HTTPS Amazon.co.jp product URL via 'url'.
- When Amazon serves a simplified product page, histogram ratings are extracted from the popover element and 'top_reviews' will be an empty array.
- Paginated review pages requiring user login are not accessed; only reviews visible on the main product landing page are returned.
- To retrieve non-review product details such as descriptions and core attributes, use the [amazon-co-jp/product](product.md) API.
- Data comes from Amazon Japan and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-co-jp/review-summary.json`](../../../catalog/models/amazon-co-jp/review-summary.json) · Store page: https://www.sandbase.ai/model/amazon-co-jp/review-summary
