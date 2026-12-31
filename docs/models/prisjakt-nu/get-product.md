# Prisjakt Sweden Product Details API: pricing, parameters and code examples

`prisjakt-nu/get-product` · data API · Prisjakt Sweden · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/prisjakt-sweden.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=prisjakt-nu%2Fget-product#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Comparing retailer offers and prices, or reading the specification table, for a product found with search_products or suggest.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=prisjakt-nu%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=prisjakt-nu%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "prisjakt-nu/get-product", "product_id": 14520667}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('prisjakt-nu/get-product', {'product_id': 14520667})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("prisjakt-nu/get-product", {
  "product_id": 14520667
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
	result, err := c.Run(ctx, "prisjakt-nu/get-product", sandbase.Params{
		"product_id": 14520667,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/prisjakt-nu/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A prisjakt.nu product URL such as https://www.prisjakt.nu/produkt.php?p=14520667  |
| `product_id` | number |  | Prisjakt product id (the `p` parameter of produkt.php).  |

## Details

Returns detailed product information from Prisjakt Sweden, including brand, category hierarchy, technical specifications, and user ratings. It provides current retailer offers with pricing, shipping details, and merchant ratings. Requests require either a numeric Prisjakt product ID or a standard Prisjakt product page URL.

### Use cases

- Compare real-time retailer pricing and shipping fees across Swedish stores for a specific item.
- Retrieve complete technical specification tables and core hardware features for a catalog entry.
- Monitor stock availability and merchant ratings for a target product across listed vendors.
- Extract category breadcrumbs and manufacturer IDs to map products into an internal taxonomy.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/prisjakt-nu/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": 14520667}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_id` | number | No | Prisjakt product id (the `p` parameter of produkt.php). |
| `url` | string | No | A prisjakt.nu product URL such as https://www.prisjakt.nu/produkt.php?p=14520667 |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "aggregated_rating": {
    "count": 2,
    "score": 3.5
  },
  "brand": {
    "id": 13,
    "name": "LG",
    "url": "https://www.prisjakt.nu/tillverkare.php?t=13"
  },
  "category": {
    "id": "107",
    "name": "TV",
    "path": [
      {
        "id": "479",
        "name": "Ljud & Bild",
        "url": "https://www.prisjakt.nu/kategori.php?k=479"
      }
    ],
    "url": "https://www.prisjakt.nu/c/tv"
  },
  "core_properties": [
    {
      "id": "89",
      "name": "Skärmstorlek",
      "type": "decimal",
      "value": "65 tum"
    }
  ],
  "country": "SE",
  "currency": "SEK",
  "deal_percentage": null,
  "description_html": null,
  "image": "https://media.pji.nu/7b65107d-90f7-461c-a921-fb68bab3b9ba.webp?height=800&width=800",
  "image_count": 8,
  "lowest_price": 29990,
  "lowest_price_alternative": 13990,
  "name": "LG C5 65\" 4K Ultra HD OLED evo AI Smart TV (2025) - OLED65C54LA",
  "observed_at_ms": 1798477230229,
  "offer_count": 6,
  "offers": [
    {
      "availability_condition": "NotAvailableForOrder",
      "availability_date": null,
      "clickout_url": "https://www.prisjakt.nu/go-to-shop/41226/offer/OLED65C54LA.AEU.EESW.SE.C?client_id=1331",
      "condition": "new",
      "member_price": null,
      "name": "LG 65-tums OLED evo AI C5 4K Smart TV 2025 - OLED65C54LA | LG SE",
      "original_price": null,
      "price": 13990,
      "price_end_date": null,
      "price_incl_shipping": 13990,
      "shipping_cheapest": {
        "carrier": "Dachser",
        "cost": 0,
        "delivery_days_max": null,
        "delivery_days_min": null
      },
      "shipping_fastest": {
        "carrier": "Dachser",
        "cost": 0,
        "delivery_days_max": null,
        "delivery_days_min": null
      },
      "shop_offer_id": "OLED65C54LA.AEU.EESW.SE.C",
      "stock_status": "unknown",
      "stock_text": null,
      "store": {
        "country_code": "se",
        "currency": "SEK",
        "featured": true,
        "id": 41226,
        "name": "LG",
        "rating": {
          "count": 0,
          "score": 0
        },
        "url": "https://www.prisjakt.nu/butiksinfo.php?f=41226"
      }
    }
  ],
  "popularity": {
    "in_category": 29,
    "total": 448
  },
  "product_id": 14520667,
  "properties": [
    {
      "id": "Allmänt",
      "name": "Allmänt",
      "properties": [
        {
          "id": "8827",
          "name": "CI+",
          "parent_id": null,
          "type": "boolean",
          "unit": null,
          "value": "CI+"
        }
      ]
    }
  ],
  "release_date": null,
  "statistics": {
    "highest_price": 29990,
    "lowest_price": 29990,
    "main_offer_count": 1
  },
  "stock_status": "in_stock",
  "store_count": 5,
  "url": "https://www.prisjakt.nu/produkt.php?p=14520667",
  "user_rating": {
    "count": 2,
    "count_total": 2,
    "score": 3.5
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_id` | The unique numerical identifier for the product on Prisjakt. |
| `lowest_price` | The lowest available price currently offered for the product in SEK. |
| `core_properties[]` | High-level summary specifications displayed prominently on the product page, including name, data type, and formatted value. |
| `properties[].properties[]` | Detailed technical specification attributes organized within categorized sections. |
| `offers[].price` | The base listing price from a specific retailer in SEK, excluding additional shipping costs. |
| `offers[].price_incl_shipping` | The total calculated purchase price in SEK including the cheapest shipping method, or null if uncalculated. |
| `offers[].store.name` | The display name of the merchant listing the offer. |
| `offers[].shipping_cheapest.cost` | The cost in SEK for the lowest-priced shipping option available from the retailer. |
| `popularity.in_category` | The product's current popularity ranking position within its assigned category. |

### Notes

- Accepts either `product_id` (integer) or `url` (full prisjakt.nu product URL) in the request body.
- Prisjakt does not publish EAN or GTIN identifiers, so matching must rely on product IDs, URLs, or model names.
- Prices and monetary values are denominated in Swedish Krona (SEK).
- To find the initial product ID, use [prisjakt-nu/search-products](search-products.md) or [prisjakt-nu/suggest](suggest.md).
- Data comes from Prisjakt Sweden and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/prisjakt-nu/get-product.json`](../../../catalog/models/prisjakt-nu/get-product.json) · Store page: https://www.sandbase.ai/model/prisjakt-nu/get-product
