# Amazon Canada Offer API: pricing, parameters and code examples

`amazon-ca/offer` · data API · Amazon Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-ca%2Foffer#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Current Canadian price, seller and availability of a known ASIN.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-ca%2Foffer#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-ca%2Foffer#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-ca/offer", "asin": "B00NTCH52W"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-ca/offer', {'asin': 'B00NTCH52W'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-ca/offer", {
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
	result, err := c.Run(ctx, "amazon-ca/offer", sandbase.Params{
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

Same call via the path form: `POST /v1/api/amazon-ca/offer` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | HTTPS amazon.ca product URL containing /dp/{asin} or /gp/product/{asin}. Supply this or `asin`. amazon.com URLs are rejected: that storefront is covered by the amazon-com program.  |
| `asin` | string |  | Amazon Standard Identification Number, 10 letters or digits (case-insensitive). Supply this or `url`. Pattern: ^[A-Za-z0-9]{10}$.  |
| `language` | string |  | Storefront language: `en` (en-CA, default) or `fr` (fr-CA, served under the /-/fr/ path prefix). Prices stay in CAD; text fields follow the language.  |

## Details

The Amazon Canada Offer API retrieves current buy-box offer details for products listed on amazon.ca. It returns pricing in CAD, stock availability, seller information, and delivery estimates for a target item. Requests require either a 10-character ASIN or a valid amazon.ca product URL.

### Use cases

- Monitor real-time Canadian dollar pricing and promotional deals for specific Amazon Canada items.
- Verify whether an item is in stock and sold or fulfilled directly by Amazon.ca.
- Track delivery speed estimates and shipping costs for Canadian fulfillment locations.
- Check whether competing merchant offers exist alongside the featured buy-box seller.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-ca/offer" \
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
  "condition": null,
  "country": "CA",
  "coupon_text": null,
  "deal_badge": "Limited-time deal",
  "delivery_date_text": "Saturday, January 2",
  "delivery_location": "Balzac T4B 2T3",
  "delivery_price_text": "FREE",
  "delivery_text": "FREE delivery Saturday, January 2 on your first order",
  "fulfilled_by_amazon": true,
  "has_other_offers": false,
  "in_stock": true,
  "language": "en",
  "list_price": {
    "amount": null,
    "currency": null,
    "display": null
  },
  "observed_at_ms": 1798477161624,
  "offer_state": "featured_offer",
  "other_offers_text": null,
  "price": {
    "amount": 8.5,
    "currency": "CAD",
    "display": "$8.50"
  },
  "redirected": false,
  "savings_percent": null,
  "savings_text": null,
  "secondary_delivery_text": "Or fastest delivery Saturday, January 2",
  "seller": "Amazon.ca",
  "seller_id": null,
  "served_asin": "B00NTCH52W",
  "ships_from": "Amazon.ca",
  "sold_by_amazon": true,
  "title": "Amazon Basics 20-Pack AA Alkaline High-Performance Batteries, 1.5 Volt, 10-Year Shelf Life",
  "unit_price_text": null,
  "url": "https://www.amazon.ca/dp/B00NTCH52W"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `asin` | The 10-character Amazon Standard Identification Number queried for the offer. |
| `price.amount` | The numeric purchase price of the featured offer in CAD. |
| `price.currency` | The three-letter ISO currency code for the price, which is CAD. |
| `in_stock` | A boolean indicating whether the item is currently available to purchase. |
| `availability_text` | The human-readable stock status string displayed on the storefront, such as 'In Stock'. |
| `deal_badge` | The promotional badge label attached to the offer, or null if no promotion applies. |
| `seller` | The display name of the merchant providing the featured buy-box offer. |
| `fulfilled_by_amazon` | A boolean flag indicating whether the order is packed and shipped by Amazon logistics. |
| `delivery_text` | The standard shipping promise and estimated delivery date string shown to buyers. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the offer details were recorded. |

### Notes

- You must provide either 'asin' (a 10-character alphanumeric string) or 'url' (an amazon.ca product link containing /dp/ or /gp/product/); amazon.com URLs are rejected.
- Set 'language' to 'en' (default) or 'fr' to localize text fields while keeping prices in CAD.
- To retrieve broader catalog metadata like full descriptions, categories, and specifications beyond the current buy-box offer, use the [amazon-ca/product](product.md) API.
- Data comes from Amazon Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-ca/offer.json`](../../../catalog/models/amazon-ca/offer.json) · Store page: https://www.sandbase.ai/model/amazon-ca/offer
