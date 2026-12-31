# Best Buy Canada Product Details API: pricing, parameters and code examples

`bestbuy-ca/get-product` · data API · Best Buy Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/best-buy-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bestbuy-ca%2Fget-product#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Checking one Best Buy Canada product: its current price, sale end, seller, condition or specifications.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bestbuy-ca%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bestbuy-ca%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bestbuy-ca/get-product", "sku": "15632604"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bestbuy-ca/get-product', {'sku': '15632604'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bestbuy-ca/get-product", {
  "sku": "15632604"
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
	result, err := c.Run(ctx, "bestbuy-ca/get-product", sandbase.Params{
		"sku": "15632604",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bestbuy-ca/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sku` | string |  | Web code at the end of the product address, e.g. 19791103.  |
| `url` | string |  | A bestbuy.ca product page, e.g. https://www.bestbuy.ca/en-ca/product/19791103. Give sku or url.  |
| `language` | string |  | Language of names and texts. Default en.  |

## Details

This API retrieves detailed product data for a single item on Best Buy Canada, including pricing, online inventory quantities, seller offers, specifications, and media. Requests require either a numeric product SKU or a full bestbuy.ca product URL. Responses can be localized in English or French.

### Use cases

- Tracking price fluctuations, sale start and end dates, and discounts on specific SKUs.
- Monitoring online warehouse stock quantities for catalog management.
- Collecting product attributes, model numbers, and box contents to enrich e-commerce listings.
- Comparing third-party marketplace merchant offers against direct Best Buy listings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bestbuy-ca/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"sku": "15632604"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Language of names and texts. Default en. |
| `sku` | string | No | Web code at the end of the product address, e.g. 19791103. |
| `url` | string | No | A bestbuy.ca product page, e.g. https://www.bestbuy.ca/en-ca/product/19791103. Give sku or url. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand": "BEST BUY ESSENTIALS",
  "bundle_items": [],
  "carrier_offers": [],
  "carrier_plan": false,
  "category": "HDMI Cables",
  "category_id": "23216",
  "currency": "CAD",
  "description": "HDMI 2.0 cable facilitates smooth, seamless audio and video signal transfers between your TV and other electronics\nA type technology supports transfer speeds...",
  "discount": null,
  "eco_fees": [
    {
      "amount": 0.6,
      "province": "ON"
    }
  ],
  "image_urls": [
    "https://multimedia.bbycastatic.ca/multimedia/products/500x500/156/15632/15632604.jpg"
  ],
  "language": "en",
  "model_number": "BE-SF1162-C",
  "name": "Best Buy Essentials 1.83m (6 ft.) HDMI Cable - Only at Best Buy",
  "observed_at_ms": 1798477309563,
  "offers": [
    {
      "clearance": false,
      "discount": null,
      "featured": true,
      "price": 9.99,
      "regular_price": null,
      "sale_ends_at": null,
      "sale_starts_at": null,
      "seller": {
        "marketplace": false,
        "name": "Best Buy",
        "seller_id": null
      },
      "warranty_labour_days": null,
      "warranty_parts_days": 365
    }
  ],
  "online": {
    "can_order": true,
    "not_shipped_to": [],
    "order_limit": null,
    "preorder_release_at": null,
    "quantity": 3334,
    "status": "in_stock"
  },
  "price": 9.99,
  "price_unit": null,
  "protection_plans": [],
  "rating": 4.83,
  "rating_count": 1291,
  "regular_price": null,
  "requires_age_verification": false,
  "sale_ends_at": null,
  "sale_starts_at": null,
  "seller": {
    "marketplace": false,
    "name": "Best Buy",
    "seller_id": null
  },
  "short_description": "Complete your home theatre configuration with the help of this Best Buy Essentials HDMI 2.0 cable. It connects your TV to gaming consoles, receivers, and oth...",
  "sku": "15632604",
  "specifications": [
    {
      "group": null,
      "name": "Product Condition",
      "value": "Brand New"
    }
  ],
  "upc": "600603286742",
  "url": "https://www.bestbuy.ca/en-ca/product/best-buy-essentials-1-83m-6-ft-hdmi-cable-only-at-best-buy/15632604",
  "whats_in_the_box": [
    "HDMI Cable"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `price` | Current selling price in CAD. |
| `regular_price` | Original list price in CAD prior to any active discounts, or null if the item is not on sale. |
| `online.quantity` | Number of units currently available to purchase online. |
| `online.status` | Online fulfillment availability status, such as in_stock. |
| `offers[].seller.name` | Name of the merchant fulfilling the offer, such as Best Buy or a marketplace seller. |
| `eco_fees[].amount` | Mandatory environmental handling fee in CAD for the associated province. |
| `specifications[].name` | Label for the technical attribute or feature. |
| `specifications[].value` | Value for the corresponding technical attribute or feature. |
| `observed_at_ms` | Unix timestamp in milliseconds when the product details were recorded. |

### Notes

- You must pass either sku or url in the request body to identify the item.
- Language defaults to en, but can be set to fr for French descriptions and specification labels.
- Phones tied to mobile carrier plans return contract terms in carrier_offers rather than a standard price.
- To look up local store availability or delivery options by postal code, use [bestbuy-ca/check-stock](check-stock.md).
- Data comes from Best Buy Canada and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bestbuy-ca/get-product.json`](../../../catalog/models/bestbuy-ca/get-product.json) · Store page: https://www.sandbase.ai/model/bestbuy-ca/get-product
