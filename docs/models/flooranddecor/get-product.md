# Floor & Decor Product Details API: pricing, parameters and code examples

`flooranddecor/get-product` · data API · Floor & Decor · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/floor-decor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=flooranddecor%2Fget-product#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_products or suggest returned a product id, or when the id is known from a product URL (the trailing -{id}.html).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=flooranddecor%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=flooranddecor%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "flooranddecor/get-product", "product_id": "100944073"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('flooranddecor/get-product', {'product_id': '100944073'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("flooranddecor/get-product", {
  "product_id": "100944073"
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
	result, err := c.Run(ctx, "flooranddecor/get-product", sandbase.Params{
		"product_id": "100944073",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/flooranddecor/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `store_id` | string |  | Report this store's unit price and availability flag; optional. Pattern: ^[0-9]{1,4}$.  |
| `product_id` | string | yes | Floor & Decor product id: the numeric SKU at the end of a product URL (e.g. 100944073) or an alphanumeric collection id (e.g. VENATO101). Pattern: ^[A-Za-z0-9_-]{3,40}$.  |

## Details

Returns detailed product information for a single Floor & Decor item, including pricing, stock availability, specifications, category paths, and imagery. It requires a valid product SKU or collection identifier, and can optionally take a store identifier to include local pricing and availability.

### Use cases

- Retrieve complete material specifications and dimensions for a specific flooring product.
- Verify online and per-store inventory levels before directing users to a local branch.
- Extract unit and package prices in USD for material cost estimates.
- Fetch product image URLs and HTML descriptions to populate catalog pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/flooranddecor/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": "100944073"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_id` | string | Yes | Floor & Decor product id: the numeric SKU at the end of a product URL (e.g. 100944073) or an alphanumeric collection id (e.g. VENATO101). Pattern: ^[A-Za-z0-9_-]{3,40}$. |
| `store_id` | string | No | Report this store's unit price and availability flag; optional. Pattern: ^[0-9]{1,4}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "availability": 5640,
  "available_store_count": 52,
  "brand": "Westridge",
  "categories": [
    {
      "id": "wide-width-wood",
      "path": "Wood > Shop By Featured Type > Wide Width Hardwood"
    }
  ],
  "clearance_store_ids": [
    "144"
  ],
  "currency": "USD",
  "department": "WOOD",
  "description_html": "<p>Marley Herringbone White Oak Engineered Hardwood by Westridge offers the perfect blend of beauty and durability for your home. Engineered hardwood is real...",
  "id": "100944073",
  "images": [
    {
      "type": "main",
      "url": "https://i8.amplience.net/i/flooranddecor/100944073_marley-herringbone-white-oak-engineered-hardwood_display?fmt.jpeg.interlaced=true&fmt=auto&h=440&qlt=85&w=440"
    }
  ],
  "in_stock": true,
  "is_new": false,
  "last_modified": "2026-12-28T08:51:09.872Z",
  "manufacturer_name": "UA Wood Floors Inc",
  "manufacturer_sku": "2021-#1003HIP",
  "master": false,
  "name": "Marley Herringbone White Oak Engineered Hardwood",
  "observed_at_ms": 1798474266901,
  "online": true,
  "package_price": 130.36,
  "primary_category_id": "oak-wood",
  "primary_category_path": null,
  "product_subtype": "Engineered Hardwood",
  "product_type": "Engineered Hardwood",
  "sale_price": null,
  "sample": true,
  "sample_sku": "100946284",
  "searchable": true,
  "sku_status": "A",
  "specs": {
    "color": "Blonde",
    "color_family": "Light",
    "core_type": null,
    "coverage": null,
    "edge": "4 Sided Micro Bevel",
    "finish": "Wire-Brushed",
    "grade": "On/ Above/ Below",
    "height": "6.300",
    "indoor_outdoor": "Indoor",
    "installation_surface": "Floor/Wall",
    "length": "30.900",
    "look": null,
    "materials": null,
    "pei_rating": null,
    "quality": "A/B",
    "shape": null,
    "size": "1/2 x 7 1/2in.",
    "size_family": "Wide Plank (6 to 7.99in.)",
    "species": "White Oak",
    "thickness": "1/2in.",
    "uses": "Residential",
    "warranty": "25 Year Residential",
    "water_resistance": "None",
    "wear_layer_thickness": null,
    "width": "7.800"
  },
  "store": null,
  "sub_department": "ENGINEERED PREFINISHED",
  "tags": [
    "wood"
  ],
  "unit": "/sqft",
  "unit_price": 6.99,
  "upc": "888369260729",
  "url": "https://www.flooranddecor.com/oak-wood/marley-herringbone-white-oak-engineered-hardwood-100944073.html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The numeric product SKU or alphanumeric collection identifier. |
| `unit_price` | The price per individual unit in USD. |
| `package_price` | The total price per packaged unit or box in USD. |
| `unit` | The measurement unit associated with the unit price, such as '/sqft'. |
| `in_stock` | Boolean indicating whether the product is currently in stock. |
| `available_store_count` | Total number of physical store locations where the product is currently available. |
| `specs.species` | The wood or material species of the product, such as 'White Oak'. |
| `images[].url` | Direct URL to a product photograph hosted on the image CDN. |
| `categories[].path` | Full navigational breadcrumb path representing the category hierarchy. |
| `store` | Object containing local unit pricing and stock flags for the queried store, or null if no store_id was provided. |

### Notes

- Use product IDs discovered through [flooranddecor/search-products](search-products.md) or extracted from the numeric suffix of Floor & Decor product URLs.
- The `product_id` must match the pattern `^[A-Za-z0-9_-]{3,40}$`.
- Providing an optional `store_id` (1 to 4 digits, such as those returned by [flooranddecor/find-stores](find-stores.md)) populates the `store` field with local inventory and pricing.
- Data comes from Floor & Decor and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/flooranddecor/get-product.json`](../../../catalog/models/flooranddecor/get-product.json) · Store page: https://www.sandbase.ai/model/flooranddecor/get-product
