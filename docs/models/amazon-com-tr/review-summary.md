# Amazon Turkey Review Summary API: pricing, parameters and code examples

`amazon-com-tr/review-summary` · data API · Amazon Turkey · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-turkey.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-com-tr%2Freview-summary#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Rating and histogram only; there is no public review text on this storefront.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-tr%2Freview-summary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-tr%2Freview-summary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-com-tr/review-summary", "asin": "B0CK193FMN"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-com-tr/review-summary', {'asin': 'B0CK193FMN'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-com-tr/review-summary", {
  "asin": "B0CK193FMN"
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
	result, err := c.Run(ctx, "amazon-com-tr/review-summary", sandbase.Params{
		"asin": "B0CK193FMN",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-com-tr/review-summary` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An amazon.com.tr product URL (/dp/{asin}, /gp/product/{asin}, /gp/aw/d/{asin}); alternative to asin.  |
| `asin` | string |  | 10-character ASIN, e.g. B0CS6DXTJ2. Pattern: ^[A-Za-z0-9]{10}$.  |

## Details

The Amazon Turkey Review Summary API returns aggregate customer rating metrics for a product on Amazon.com.tr, including average rating, total rating count, and star distribution percentages. Requests require either a 10-character ASIN or a valid Amazon Turkey product URL. Individual review comments and user-submitted text are not returned.

### Use cases

- Tracking star ratings and review volume changes over time for products on Amazon.com.tr.
- Benchmarking competitor rating counts and star distributions across specific product categories.
- Displaying aggregate rating scores and review histograms in third-party product comparison tools.
- Alerting sellers when a product's average rating drops or lower-star percentages increase.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-com-tr/review-summary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asin": "B0CK193FMN"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asin` | string | No | 10-character ASIN, e.g. B0CS6DXTJ2. Pattern: ^[A-Za-z0-9]{10}$. |
| `url` | string | No | An amazon.com.tr product URL (/dp/{asin}, /gp/product/{asin}, /gp/aw/d/{asin}); alternative to asin. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asin": "B0CK193FMN",
  "country": "TR",
  "histogram": [
    {
      "percent": 67,
      "stars": 5
    }
  ],
  "observed_at_ms": 1798477265029,
  "rating": 4.1,
  "rating_count": 4228,
  "rating_count_text": "(4.228)",
  "rating_text": "5 yıldız üzerinden 4,1",
  "title": "URUCHI Ekran Koruyucu iPhone 17e / 16e / 14/13 Pro / 13 İle Uyumlu PREMIUM Hizalama Aparatlı ve Takılırken Camın Altında Toz Bırakmayan Darbelere Karşı Ekstr...",
  "url": "https://www.amazon.com.tr/dp/B0CK193FMN"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `asin` | The 10-character Amazon Standard Identification Number identifying the product. |
| `country` | Two-letter country code representing the marketplace storefront, such as "TR". |
| `histogram[].stars` | The star tier for the rating breakdown, from 1 to 5. |
| `histogram[].percent` | The integer percentage of total ratings allocated to this star level. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the review data was retrieved. |
| `rating` | The average customer rating calculated on a 5-point scale. |
| `rating_count` | The total number of customer ratings recorded for the product. |
| `rating_text` | The raw localized rating text displayed on Amazon.com.tr, such as "5 yıldız üzerinden 4,1". |
| `url` | The canonical Amazon Turkey product URL for the item. |

### Notes

- You must provide either a 10-character `asin` matching `^[A-Za-z0-9]{10}$` or an Amazon Turkey product `url` containing `/dp/`, `/gp/product/`, or `/gp/aw/d/`.
- Individual review text, reviewer usernames, and review dates are not available as Amazon Turkey places written reviews behind an authentication wall.
- For product details like price, stock availability, and descriptions, use the [amazon-com-tr/product](product.md) API.
- Data comes from Amazon Turkey and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-com-tr/review-summary.json`](../../../catalog/models/amazon-com-tr/review-summary.json) · Store page: https://www.sandbase.ai/model/amazon-com-tr/review-summary
