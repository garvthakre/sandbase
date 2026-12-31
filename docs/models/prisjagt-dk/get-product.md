# Prisjagt Denmark Product Offers API: pricing, parameters and code examples

`prisjagt-dk/get-product` · data API · Prisjagt Denmark · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/prisjagt-denmark.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=prisjagt-dk%2Fget-product#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The current lowest price and full offer list for one known product id or product URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=prisjagt-dk%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=prisjagt-dk%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "prisjagt-dk/get-product", "product_id": 14127380}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('prisjagt-dk/get-product', {'product_id': 14127380})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("prisjagt-dk/get-product", {
  "product_id": 14127380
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
	result, err := c.Run(ctx, "prisjagt-dk/get-product", sandbase.Params{
		"product_id": 14127380,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/prisjagt-dk/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A prisjagt.dk/product.php?p=<id> URL instead of product_id.  |
| `product_id` | number |  | Prisjagt product id (the `p` in /product.php?p=). From search_products, suggest, list_category or get_products.  |

## Details

The Prisjagt Denmark Get Product API returns real-time product details and active retail offers in Denmark for a specific item. It provides product metadata such as brand, category breadcrumbs, and price statistics alongside a list of merchant offers with stock status and shipping costs. Requests require either a Prisjagt product ID or a full product URL.

### Use cases

- Look up current retailer listings and lowest available prices for a specific product ID.
- Compare shipping costs and prices including delivery across Danish online merchants.
- Check immediate stock status and availability across different stores for an item.
- Retrieve product metadata like official brand information and category paths.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/prisjagt-dk/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": 14127380}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_id` | number | No | Prisjagt product id (the `p` in /product.php?p=). From search_products, suggest, list_category or get_products. |
| `url` | string | No | A prisjagt.dk/product.php?p=<id> URL instead of product_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "aggregated_rating": null,
  "brand": {
    "id": "12",
    "name": "Philips",
    "url": "https://prisjagt.dk/brand.php?t=12"
  },
  "category": {
    "id": "556",
    "name": "Airfryers og Frituregryder",
    "path": [
      {
        "id": "502",
        "name": "Hjem & Husholdning"
      }
    ],
    "url": "https://prisjagt.dk/c/airfryers-og-frituregryder"
  },
  "currency": "DKK",
  "description": null,
  "featured_store_count": 7,
  "id": 14127380,
  "image": "https://media.pji.nu/2334eb06-b20a-4a6c-a744-4cdecafd974e.webp?aspect_ratio=1:1&height=280&width=280",
  "market": "DK",
  "name": "Philips Air Fryer 3000 Series NA332/00 6.2L",
  "observed_at_ms": 1798477765251,
  "offer_total": 10,
  "offers": [
    {
      "condition": "new",
      "delivery_days": null,
      "external_uri": null,
      "member_price": null,
      "name": "Philips Series 3000 NA332 - Varmluftsrister - 6.2 liter - 1.7 kW",
      "offer_id": "21756766",
      "original_price": null,
      "price": 847,
      "price_incl_shipping": null,
      "shipping_cost": null,
      "stock_status": "unknown",
      "stock_text": null,
      "store": {
        "featured": false,
        "id": 36339,
        "name": "CS MEGASTORE",
        "rating": 0,
        "rating_count": 0,
        "url": "https://prisjagt.dk/shop.php?f=36339"
      }
    }
  ],
  "price_summary": {
    "alternative": 1059.19,
    "lowest": 847,
    "lowest_incl_shipping": 998,
    "offer_count": 10
  },
  "release_date": null,
  "statistics": {
    "highest_price": 1399,
    "lowest_price": 847,
    "main_offer_count": 9
  },
  "stock_status": "in_stock",
  "store_count": 10,
  "url": "https://prisjagt.dk/product.php?p=14127380",
  "user_reviews": {
    "count": 0,
    "score": 0
  },
  "variants": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numeric Prisjagt product identifier. |
| `currency` | The standard currency code for all listed prices (DKK). |
| `price_summary.lowest` | The lowest current product price among active offers, excluding shipping, in DKK. |
| `price_summary.lowest_incl_shipping` | The lowest total price among active offers including calculated shipping costs, in DKK. |
| `offers[].offer_id` | The unique identifier string for the specific merchant offer. |
| `offers[].price` | The store's base listing price for the product, in DKK. |
| `offers[].shipping_cost` | The delivery cost charged by the merchant, in DKK, or null if uncalculated. |
| `offers[].stock_status` | Availability status of the item at the retailer, such as 'in_stock' or 'unknown'. |
| `offers[].store.name` | The display name of the retail store listing the offer. |
| `category.path[].name` | The name of a parent category in the product's hierarchical category path. |

### Notes

- To find a valid `product_id`, query [prisjagt-dk/search-products](search-products.md) or [prisjagt-dk/suggest](suggest.md).
- You can query products using either the numeric `product_id` parameter or a complete Prisjagt product URL via `url`.
- Shipping values like `shipping_cost` and `price_incl_shipping` can return as null when a merchant does not provide structured delivery fees.
- For historical price trends rather than active listings, use [prisjagt-dk/price-history](price-history.md).
- Data comes from Prisjagt Denmark and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/prisjagt-dk/get-product.json`](../../../catalog/models/prisjagt-dk/get-product.json) · Store page: https://www.sandbase.ai/model/prisjagt-dk/get-product
