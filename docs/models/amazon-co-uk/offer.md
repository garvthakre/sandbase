# Amazon UK Offer API: pricing, parameters and code examples

`amazon-co-uk/offer` · data API · Amazon UK · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-co-uk%2Foffer#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get the featured buy-box offer for one Amazon.co.uk ASIN or product URL: GBP price, list price and discount, stock state and text, seller and shipper, delivery promise and the other-offers summary.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-co-uk%2Foffer#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-co-uk%2Foffer#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-co-uk/offer", "asin": "B09B96TG33"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-co-uk/offer', {'asin': 'B09B96TG33'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-co-uk/offer", {
  "asin": "B09B96TG33"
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
	result, err := c.Run(ctx, "amazon-co-uk/offer", sandbase.Params{
		"asin": "B09B96TG33",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-co-uk/offer` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | HTTPS amazon.co.uk product URL (/dp/{asin} or /gp/product/{asin}). Pattern: ^https://(?:www\.)?amazon\.co\.uk/(?:[^?#]*/)?(?:dp\|gp/product)/[A-Za-z0-9]{10}(?:[/?#]\|$).  |
| `asin` | string |  | Amazon.co.uk ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$.  |
| `include_other_offers` | boolean |  | Also fetch the first page (up to 10) of other sellers' offers. One extra request.  |

## Details

The Amazon UK Offer API returns buy-box offer details for a given Amazon.co.uk product listing, including current pricing, list prices, stock status, seller and fulfillment identities, and shipping promises. Requests accept either a 10-character ASIN or a standard Amazon.co.uk product URL. You can optionally include the first page of secondary marketplace offers alongside the primary buy-box data.

### Use cases

- Tracking buy-box price changes and discount percentages for UK retail items over time.
- Monitoring stock availability status and estimated delivery dates across target ASINs.
- Checking whether Amazon or a third-party merchant currently wins the buy box for a product.
- Evaluating secondary seller inventory and lowest-available prices via the other offers summary.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-co-uk/offer" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asin": "B09B96TG33"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asin` | string | No | Amazon.co.uk ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$. |
| `include_other_offers` | boolean | No | Also fetch the first page (up to 10) of other sellers' offers. One extra request. |
| `url` | string | No | HTTPS amazon.co.uk product URL (/dp/{asin} or /gp/product/{asin}). Pattern: ^https://(?:www\.)?amazon\.co\.uk/(?:[^?#]*/)?(?:dp/gp/product)/[A-Za-z0-9]{10}(?:[/?#]/$). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asin": "B09B96TG33",
  "asin_redirected": false,
  "availability_text": "In stock",
  "country": "GB",
  "delivery_date_text": "Friday, 8 January",
  "delivery_price_text": "FREE",
  "delivery_text": "FREE delivery Friday, 8 January on your first order to UK or Ireland",
  "fulfilled_by_amazon": true,
  "in_stock": true,
  "list_price": {
    "amount": 79.99,
    "currency": "GBP",
    "display": "£79.99"
  },
  "observed_at_ms": 1798477135247,
  "offer_state": "featured_offer",
  "other_offers": null,
  "other_offers_text": "New & Used (2) from £26.39 & FREE Delivery on your first eligible order to UK or Ireland.",
  "price": {
    "amount": 29.99,
    "currency": "GBP",
    "display": "£29.99"
  },
  "requested_asin": "B09B96TG33",
  "savings_percent": 63,
  "secondary_delivery_text": null,
  "seller": "Amazon",
  "seller_id": null,
  "ships_from": "Amazon",
  "sold_by_amazon": true,
  "title": "Amazon Echo Dot (5th Gen), Charcoal",
  "url": "https://www.amazon.co.uk/dp/B09B96TG33"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `price.amount` | Current purchase price of the featured buy-box offer as a numeric float in GBP. |
| `list_price.amount` | Manufacturer or reference list price as a numeric float in GBP before discounts. |
| `savings_percent` | Percentage discount between the list price and the current buy-box price, represented as an integer. |
| `in_stock` | Boolean indicating whether the product is currently in stock and available for order. |
| `delivery_text` | Complete delivery promise text, including shipping costs, target dates, and destination terms. |
| `seller` | Display name of the merchant offering the buy-box item. |
| `fulfilled_by_amazon` | Boolean indicating whether the order is fulfilled and shipped by Amazon. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the offer data was captured. |
| `other_offers_text` | Summary text displaying the count of alternate new and used offers and their starting price. |

### Notes

- Queries must provide either an `asin` (a 10-character alphanumeric string or ISBN-10) or a standard `url` matching Amazon.co.uk product path structures.
- Setting `include_other_offers` to true retrieves up to 10 additional seller listings from the all-offers drawer and incurs an additional request.
- For static product metadata like brand, images, and item specifications, use [amazon-co-uk/product](product.md).
- Data comes from Amazon UK and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-co-uk/offer.json`](../../../catalog/models/amazon-co-uk/offer.json) · Store page: https://www.sandbase.ai/model/amazon-co-uk/offer
