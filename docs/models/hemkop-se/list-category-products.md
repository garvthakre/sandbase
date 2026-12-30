# Hemköp List Category Products API: pricing, parameters and code examples

`hemkop-se/list-category-products` · data API · Hemköp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hemk-p.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hemkop-se%2Flist-category-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse an assortment (all milk, all coffee) instead of searching by keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hemkop-se%2Flist-category-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hemkop-se%2Flist-category-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hemkop-se/list-category-products", "category_path": "mejeri-ost-och-agg/mjolk/mellanmjolk"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hemkop-se/list-category-products', {'category_path': 'mejeri-ost-och-agg/mjolk/mellanmjolk'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hemkop-se/list-category-products", {
  "category_path": "mejeri-ost-och-agg/mjolk/mellanmjolk"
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
	result, err := c.Run(ctx, "hemkop-se/list-category-products", sandbase.Params{
		"category_path": "mejeri-ost-och-agg/mjolk/mellanmjolk",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hemkop-se/list-category-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Zero-based page index; default 0. Use next_page from the previous call.  |
| `size` | number |  | Results per page; default 30.  |
| `sort` | string |  | Sort order as offered by the site for category listings; default is the site's own ordering.  |
| `category_path` | string | yes | Category path such as mejeri-ost-och-agg/mjolk. Pattern: ^[a-z0-9-]+(/[a-z0-9-]+)*$.  |

## Details

This API retrieves products listed under a specific Hemköp category path, including pricing in SEK, promotional details, and item availability for Hemköp's national online store. It also provides category hierarchy information, returning parent categories and sub-categories alongside available sorting options. Requests require a valid category path string and accept optional pagination and sorting parameters.

### Use cases

- Load complete category aisles like milk or coffee for a digital storefront without keyword search.
- Monitor regular and promotional grocery prices across specific Hemköp product lines.
- Build category breadcrumbs and navigation menus using the returned super-category hierarchy.
- Track product stock status and unit comparison prices across designated assortment segments.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hemkop-se/list-category-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category_path": "mejeri-ost-och-agg/mjolk/mellanmjolk"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_path` | string | Yes | Category path such as mejeri-ost-och-agg/mjolk. Pattern: ^[a-z0-9-]+(/[a-z0-9-]+)*$. |
| `page` | number | No | Zero-based page index; default 0. Use next_page from the previous call. |
| `size` | number | No | Results per page; default 30. |
| `sort` | string | No | Sort order as offered by the site for category listings; default is the site's own ordering. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": {
    "code": "N060105",
    "name": "Mellanmjölk",
    "parent_name": "Mjölk",
    "path": "mejeri-ost-och-agg/mjolk/mellanmjolk",
    "url": "https://www.hemkop.se/sortiment/mejeri-ost-och-agg/mjolk/mellanmjolk"
  },
  "count": 10,
  "country": "SE",
  "currency": "SEK",
  "language": "sv",
  "next_page": null,
  "observed_at_ms": 1798474474074,
  "page": 0,
  "page_size": 30,
  "products": [
    {
      "basket_type": "ST",
      "category_path": "mejeri-ost-och-agg/mjolk/mellanmjolk",
      "code": "101233933_ST",
      "compare_price": "11,63 kr",
      "compare_price_unit": "l",
      "deposit_price": null,
      "display_volume": "1,5l",
      "image_url": "https://assets.axfood.se/image/upload/f_auto,t_200/07340083443893_C1L1_s06",
      "labels": [
        "swedish_flag"
      ],
      "lowest_historical_price": null,
      "manufacturer": "Garant",
      "name": "Mellanmjölk Längre Hållbarhet 1,5%",
      "online": true,
      "out_of_stock": false,
      "price": "17,45 kr",
      "price_unit": "kr/st",
      "price_value": 17.45,
      "promotions": [],
      "savings_amount": null,
      "url": "https://www.hemkop.se/produkt/mellanmjolk-langre-hallbarhet-1-5procent-101233933_ST"
    }
  ],
  "sort": "topRated",
  "sorts": [
    {
      "code": "topRated",
      "name": "Populärast"
    }
  ],
  "sub_categories": [],
  "super_categories": [
    {
      "code": "N00",
      "name": "Alla varor",
      "path": "alla-varor/c"
    }
  ],
  "total_pages": 1,
  "total_results": 10
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category.path` | The relative category slug path identifying the queried category level. |
| `products[].code` | The unique product identifier string, typically suffixed by the unit type. |
| `products[].price_value` | The item's current selling price as a numeric value in SEK. |
| `products[].compare_price` | The formatted comparative unit price string, such as price per liter or kilogram. |
| `products[].out_of_stock` | A boolean indicating whether the item is currently out of stock online. |
| `products[].labels[]` | Standardized tags describing product certifications or origins, such as 'krav' or 'from_sweden'. |
| `super_categories[].path` | The path slug for an ancestor category in the store's navigational hierarchy. |
| `sorts[].code` | The sort identifier string accepted by the 'sort' parameter in API requests. |
| `next_page` | The zero-based index for the next page of results, or null when on the last page. |

### Notes

- Category paths follow the format `^[a-z0-9-]+(/[a-z0-9-]+)*$` and can be discovered using [hemkop-se/get-category-tree](get-category-tree.md).
- Pagination is zero-based via the `page` parameter; use the value of `next_page` to retrieve subsequent sets of results.
- Sort ordering options vary by category and should be matched against the codes returned in the `sorts` array.
- Data comes from Hemköp and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hemkop-se/list-category-products.json`](../../../catalog/models/hemkop-se/list-category-products.json) · Store page: https://www.sandbase.ai/model/hemkop-se/list-category-products
