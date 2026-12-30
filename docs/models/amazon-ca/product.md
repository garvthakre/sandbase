# Amazon Canada Product API: pricing, parameters and code examples

`amazon-ca/product` · data API · Amazon Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-ca%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Full catalogue record for one ASIN.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-ca%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-ca%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-ca/product", "asin": "B00NTCH52W"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-ca/product', {'asin': 'B00NTCH52W'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-ca/product", {
  "asin": "B00NTCH52W"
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
	result, err := c.Run(ctx, "amazon-ca/product", sandbase.Params{
		"asin": "B00NTCH52W",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-ca/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | HTTPS amazon.ca product URL containing /dp/{asin} or /gp/product/{asin}. Supply this or `asin`. amazon.com URLs are rejected: that storefront is covered by the amazon-com program.  |
| `asin` | string |  | Amazon Standard Identification Number, 10 letters or digits (case-insensitive). Supply this or `url`. Pattern: ^[A-Za-z0-9]{10}$.  |
| `language` | string |  | Storefront language: `en` (en-CA, default) or `fr` (fr-CA, served under the /-/fr/ path prefix). Prices stay in CAD; text fields follow the language.  |

## Details

The Amazon Canada Product API returns complete catalogue details for a single product listing on amazon.ca, including title, buy-box price, fulfillment status, customer ratings, feature bullets, and full variation dimensions. Requests require either a 10-character ASIN or a valid amazon.ca product URL, with an optional language parameter for English or French.

### Use cases

- Syncing full product catalog attributes such as specifications, images, and feature bullet points into an internal database.
- Monitoring buy-box pricing, seller identity, and stock availability for specific ASINs across the Canadian marketplace.
- Mapping sibling variations and ASIN relationships across attributes like size, pack count, or color.
- Auditing listing quality by tracking customer review scores, total rating counts, and badge statuses.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-ca/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asin": "B00NTCH52W"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asin` | string | No | Amazon Standard Identification Number, 10 letters or digits (case-insensitive). Supply this or `url`. Pattern: ^[A-Za-z0-9]{10}$. |
| `language` | string | No | Storefront language: `en` (en-CA, default) or `fr` (fr-CA, served under the /-/fr/ path prefix). Prices stay in CAD; text fields follow the language. |
| `url` | string | No | HTTPS amazon.ca product URL containing /dp/{asin} or /gp/product/{asin}. Supply this or `asin`. amazon.com URLs are rejected: that storefront is covered by the amazon-com program. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asin": "B00NTCH52W",
  "availability_text": "In Stock",
  "bestseller_rank_text": null,
  "brand": "Amazon Basics",
  "byline": "Visit the Amazon Basics Store",
  "condition": null,
  "country": "CA",
  "coupon_text": null,
  "deal_badge": "Limited-time deal",
  "delivery_date_text": "Saturday, January 2",
  "delivery_location": "Balzac T4B 2T3",
  "delivery_price_text": "FREE",
  "delivery_text": "FREE delivery Saturday, January 2 on your first order",
  "features": [
    "IN THE BOX: 20-pack of 1.5 volt AA alkaline batteries for reliable performance across a wide range of devices"
  ],
  "fulfilled_by_amazon": true,
  "has_other_offers": false,
  "in_stock": true,
  "language": "en",
  "list_price": {
    "amount": null,
    "currency": null,
    "display": null
  },
  "observed_at_ms": 1798477161387,
  "offer_state": "featured_offer",
  "other_offers_text": null,
  "photos": [
    {
      "thumbnail_url": "https://m.media-amazon.com/images/I/51lTeiXf-GL._AC_US40_.jpg",
      "url": "https://m.media-amazon.com/images/I/81x9-Q9qLfL._AC_SL1500_.jpg"
    }
  ],
  "price": {
    "amount": 8.5,
    "currency": "CAD",
    "display": "$8.50"
  },
  "rating": 4.6,
  "rating_count": 292086,
  "rating_count_text": "(292,086)",
  "rating_text": "4.6 out of 5 stars",
  "redirected": false,
  "savings_percent": null,
  "savings_text": null,
  "secondary_delivery_text": "Or fastest delivery Saturday, January 2",
  "seller": "Amazon.ca",
  "seller_id": null,
  "served_asin": "B00NTCH52W",
  "ships_from": "Amazon.ca",
  "sold_by_amazon": true,
  "specifications": [
    {
      "name": "Number of Batteries",
      "value": "20 AA batteries required. (included)"
    }
  ],
  "title": "Amazon Basics 20-Pack AA Alkaline High-Performance Batteries, 1.5 Volt, 10-Year Shelf Life",
  "unit_price_text": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `asin` | The 10-character Amazon Standard Identification Number of the requested product. |
| `price.amount` | The current buy-box price amount as a numeric float in Canadian Dollars (CAD). |
| `in_stock` | Boolean indicating whether the product is currently available for purchase. |
| `rating` | Average customer review score on a scale from 1.0 to 5.0. |
| `features[]` | List of feature bullet points displayed on the product detail page. |
| `photos[].url` | Direct HTTPS URL to the full-size product image asset. |
| `specifications[].name` | The label or attribute name in the product technical details table. |
| `variations.variants[].asin` | The ASIN of a sibling product variation. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the product page data was retrieved. |

### Notes

- You must provide either `asin` (a 10-character alphanumeric string) or a canonical `url` containing `/dp/{asin}` or `/gp/product/{asin}` on amazon.ca; amazon.com URLs are rejected.
- Set `language` to `en` (default) or `fr` to retrieve localized textual content while keeping currency values in CAD.
- If you only require the current buy-box price, seller, and inventory status without full catalog metadata, use [amazon-ca/offer](offer.md).
- Data comes from Amazon Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-ca/product.json`](../../../catalog/models/amazon-ca/product.json) · Store page: https://www.sandbase.ai/model/amazon-ca/product
