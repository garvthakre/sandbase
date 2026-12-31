# Prisjagt Denmark Category Products API: pricing, parameters and code examples

`prisjagt-dk/list-category` · data API · Prisjagt Denmark · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/prisjagt-denmark.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=prisjagt-dk%2Flist-category#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse a whole category rather than search by text.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=prisjagt-dk%2Flist-category#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=prisjagt-dk%2Flist-category#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "prisjagt-dk/list-category", "slug": "airfryers-og-frituregryder"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('prisjagt-dk/list-category', {'slug': 'airfryers-og-frituregryder'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("prisjagt-dk/list-category", {
  "slug": "airfryers-og-frituregryder"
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
	result, err := c.Run(ctx, "prisjagt-dk/list-category", sandbase.Params{
		"slug": "airfryers-og-frituregryder",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/prisjagt-dk/list-category` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A prisjagt.dk/c/<slug> URL instead of slug.  |
| `slug` | string |  | Collection slug, e.g. `airfryers-og-frituregryder`. Pattern: ^[a-z0-9-]{1,120}$.  |
| `sort` | string |  | Sort order; the site's default is popularity.  |
| `offset` | number |  | Zero-based offset; the site pages in steps of 44. return next_offset from the previous page.  |
| `brand_id` | number |  | Restrict to one brand id (Philips = 12).  |

## Details

This API returns a paginated list of up to 44 products from a Prisjagt Denmark category collection, including lowest available DKK prices, shipping-inclusive totals, store counts, and review ratings. Requests require either a collection slug or a full category URL. You can optionally filter results by brand ID, sort order, and offset.

### Use cases

- Scraping an entire retail category's catalog systematically without relying on search keywords.
- Tracking market pricing and store coverage for a specific brand within a single category.
- Discovering newly listed or popular consumer products within Danish e-commerce segments.
- Auditing minimum product prices and shipping additions across category-level merchant offerings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/prisjagt-dk/list-category" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "airfryers-og-frituregryder"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `brand_id` | number | No | Restrict to one brand id (Philips = 12). |
| `offset` | number | No | Zero-based offset; the site pages in steps of 44. return next_offset from the previous page. |
| `slug` | string | No | Collection slug, e.g. `airfryers-og-frituregryder`. Pattern: ^[a-z0-9-]{1,120}$. |
| `sort` | string | No | Sort order; the site's default is popularity. |
| `url` | string | No | A prisjagt.dk/c/<slug> URL instead of slug. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "available_sorts": [
    "popularity"
  ],
  "brand_id": null,
  "category_path": [
    {
      "id": "502",
      "name": "Hjem & Husholdning",
      "slug": null,
      "url": "https://prisjagt.dk/category.php?k=502"
    }
  ],
  "collection": {
    "id": "4d4f5b54-49a3-4642-8c0f-cdc3fe1c2ddd",
    "name": "Airfryers og Frituregryder",
    "slug": "airfryers-og-frituregryder",
    "url": "https://prisjagt.dk/c/airfryers-og-frituregryder"
  },
  "count": 44,
  "currency": "DKK",
  "current_page": 1,
  "current_url": "https://prisjagt.dk/c/airfryers-og-frituregryder",
  "limit": 44,
  "market": "DK",
  "next_offset": 44,
  "next_url": "https://prisjagt.dk/c/airfryers-og-frituregryder?offset=44",
  "observed_at_ms": 1798477766975,
  "offset": 0,
  "pages": 21,
  "products": [
    {
      "aggregated_rating": null,
      "brand": "Philips",
      "cheapest_offer": {
        "external_uri": null,
        "price": null,
        "price_incl_shipping": null,
        "store_name": "Happii"
      },
      "deal_percentage": null,
      "id": 13151257,
      "lowest_price": 1018,
      "lowest_price_incl_shipping": 1025,
      "name": "Philips Series 3000 NA352/00 Dual Basket",
      "offer_count": 16,
      "stock_status": "in_stock",
      "url": "https://prisjagt.dk/product.php?p=13151257",
      "user_reviews": {
        "count": 3,
        "score": 4.375
      }
    }
  ],
  "products_count": 882,
  "sort": "popularity",
  "store_count": 82,
  "title": "Airfryers og Frituregryder - Find de bedste tilbud på Prisjagt"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `collection.name` | The localized display name of the category collection. |
| `products_count` | Total number of items cataloged in this category collection. |
| `next_offset` | The zero-based offset value to pass into the next request to fetch the following page. |
| `available_sorts[]` | Supported sort options for ordering products in this category (e.g., popularity, name, price). |
| `products[].id` | Unique numeric Prisjagt identifier for the product. |
| `products[].name` | Full product title. |
| `products[].lowest_price` | Lowest base price for the product in DKK across all indexed stores. |
| `products[].lowest_price_incl_shipping` | Lowest product price including standard shipping fees in DKK. |
| `products[].offer_count` | Total number of store listings currently offering this product. |
| `products[].cheapest_offer.store_name` | Name of the merchant currently listing the lowest price for the item. |

### Notes

- Pagination advances in increments of 44 items; use the returned `next_offset` value to fetch subsequent pages.
- Provide either `slug` (such as `airfryers-og-frituregryder`) or `url`; category slugs can also be retrieved via [prisjagt-dk/get-product](get-product.md).
- Results can be narrowed to a single manufacturer by passing an integer `brand_id`, or reordered using the values listed in `available_sorts`.
- Data comes from Prisjagt Denmark and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/prisjagt-dk/list-category.json`](../../../catalog/models/prisjagt-dk/list-category.json) · Store page: https://www.sandbase.ai/model/prisjagt-dk/list-category
