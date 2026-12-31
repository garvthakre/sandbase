# Costco Canada Product Details API: pricing, parameters and code examples

`costco-ca/get-product` · data API · Costco Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/costco-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=costco-ca%2Fget-product#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Checking one Costco Canada product: its current price, offer end date, specifications or variants.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=costco-ca%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=costco-ca%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "costco-ca/get-product", "product_id": "4000323958"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('costco-ca/get-product', {'product_id': '4000323958'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("costco-ca/get-product", {
  "product_id": "4000323958"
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
	result, err := c.Run(ctx, "costco-ca/get-product", sandbase.Params{
		"product_id": "4000323958",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/costco-ca/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A costco.ca product page, e.g. https://www.costco.ca/p/-/lenovo-ideapad/4201048227. Give one of url, product_id or item_number.  |
| `language` | string |  | Language of names, texts and offers.  |
| `product_id` | string |  | Number at the end of the product page address, e.g. 4201048227.  |
| `item_number` | string |  | Number printed as Item on the page, e.g. 8303009.  |
| `postal_code` | string |  | Full Canadian postal code, e.g. H3A 0G4. Sets the province's prices and fees and where Costco delivers from. Default M4V 2H7 (Toronto), as on costco.ca.  |

## Details

This API retrieves product details from costco.ca, including current CAD pricing, regional fees, item descriptions, customer ratings, and specifications. It requires at least one product identifier—a costco.ca product URL, a product ID, or an item number—and can optionally filter by Canadian postal code and language.

### Use cases

- Monitor current CAD prices, regular prices, and active promotional discounts for specific products.
- Map all SKU variants of an item, including separate item numbers, sizes, and colors.
- Extract structured technical specifications and bulleted features to populate an e-commerce catalog.
- Audit province-specific eco fees and regional shipping notes across Canadian postal codes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/costco-ca/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": "4000323958"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `item_number` | string | No | Number printed as Item on the page, e.g. 8303009. |
| `language` | string | No | Language of names, texts and offers. |
| `postal_code` | string | No | Full Canadian postal code, e.g. H3A 0G4. Sets the province's prices and fees and where Costco delivers from. Default M4V 2H7 (Toronto), as on costco.ca. |
| `product_id` | string | No | Number at the end of the product page address, e.g. 4201048227. |
| `url` | string | No | A costco.ca product page, e.g. https://www.costco.ca/p/-/lenovo-ideapad/4201048227. Give one of url, product_id or item_number. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand": "Kirkland Signature",
  "buyable_online": true,
  "currency": "CAD",
  "delivery_note": "Shipping & Handling Included\nItem may be available in your local warehouse, prices may vary.",
  "description": "Features:\nLay flat collar\n100% combed cotton\nTagless\nReinforced seams\nColours: black or white\nMade in India\nFabric Content:\n100% Cotton\nLightweight cotton\nAp...",
  "features": [
    "Lay flat collar"
  ],
  "image_url": "https://gdx-assets.costco.com/adobe/assets/urn:aaid:aem:71ac1973-3722-4915-af13-7bc6de98d357/as/6snk9xxfqjzqt2ncx7z5mvm__4000323958-894_white_1.avif",
  "item_count": 10,
  "items": [
    {
      "buyable_online": true,
      "discount": null,
      "eco_fee_at_checkout": 0,
      "eco_fee_included": 0,
      "image_url": "https://gdx-assets.costco.com/adobe/assets/urn:aaid:aem:7c5beab5-86c1-4fd8-b25e-8e575e0d7ba2/as/sfg58zrmq6gm4cmwfrqznwjf__4000323958-894-frca_white_1.avif",
      "item_number": "7771710",
      "model_number": null,
      "offers": [],
      "options": [
        {
          "name": "Colour",
          "value": "White"
        }
      ],
      "price": 33.99,
      "regular_price": null
    }
  ],
  "labels": [],
  "language": "en",
  "matched_item_number": null,
  "members_only_price": false,
  "observed_at_ms": 1798477505794,
  "offer_terms": null,
  "offer_text": null,
  "postal_code": "M4V 2H7",
  "price": 33.99,
  "price_to": null,
  "product_id": "4000323958",
  "province": "ON",
  "rating": 2.29,
  "rating_count": 1889,
  "sold_in_warehouses": true,
  "specifications": [
    {
      "name": "Additional Sizes",
      "value": "Big & Tall"
    }
  ],
  "title": "Kirkland Signature Men's Lightweight Crew – Breathable & Cool, 6-pack",
  "url": "https://www.costco.ca/p/-/4000323958"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `price` | Current selling price of the product in CAD for the specified postal code. |
| `postal_code` | Full Canadian postal code applied to resolve local pricing, warehouse origin, and provincial fees. |
| `rating` | Average user review score on a 5-point scale. |
| `items[].item_number` | Unique numeric identifier for a specific product variant. |
| `items[].price` | Selling price of the specific variant in CAD. |
| `items[].options[].name` | Variant dimension label, such as Colour or Men's Size. |
| `items[].options[].value` | Specific option setting for the variant, such as White or Medium. |
| `specifications[].name` | Label for an item specification attribute. |
| `specifications[].value` | Value corresponding to the item specification attribute. |
| `observed_at_ms` | Timestamp of data collection in milliseconds since the Unix epoch. |

### Notes

- You must supply at least one of url, product_id, or item_number in the request.
- When postal_code is omitted, pricing defaults to Toronto (M4V 2H7).
- To check actual warehouse or online inventory for returned item numbers, query [costco-ca/check-stock](check-stock.md).
- Data comes from Costco Canada and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/costco-ca/get-product.json`](../../../catalog/models/costco-ca/get-product.json) · Store page: https://www.sandbase.ai/model/costco-ca/get-product
