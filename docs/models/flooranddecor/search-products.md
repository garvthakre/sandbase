# Floor & Decor Search Products API: pricing, parameters and code examples

`flooranddecor/search-products` · data API · Floor & Decor · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/floor-decor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=flooranddecor%2Fsearch-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find product ids (and category slugs) for get_product and product_questions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=flooranddecor%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=flooranddecor%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "flooranddecor/search-products"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('flooranddecor/search-products', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("flooranddecor/search-products", {});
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
	result, err := c.Run(ctx, "flooranddecor/search-products", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/flooranddecor/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Zero-based page.  |
| `size` | string |  | Exact size facet value as the site writes it, e.g. `12 x 24`.  |
| `sort` | string |  | Storefront sort order.  |
| `brand` | string |  | Exact brand facet value, e.g. `Castille`.  |
| `color` | string |  | Exact color facet value, e.g. `White`.  |
| `query` | string |  | Keyword query; empty or omitted to browse by filters.  |
| `finish` | string |  | Exact finish facet value, e.g. `Matte`.  |
| `category` | string |  | Category slug (cgid) such as `porcelain-tile` or `oak-wood`; filters on the product's primary category. Pattern: ^[a-z0-9][a-z0-9-]{0,80}$.  |
| `store_id` | string |  | Restrict to products available at this store and report its unit price as `store_price`. Pattern: ^[0-9]{1,4}$.  |
| `hits_per_page` | number |  | Hits per page.  |

## Details

This API searches and browses Floor & Decor product records, returning product details, pricing in USD, and filter facet counts. It accepts an optional text search query along with filters for category slugs, brands, colors, finishes, product sizes, store IDs, and sort order.

### Use cases

- Find product IDs and category slugs to look up full item details with [flooranddecor/get-product](get-product.md).
- Browse product listings filtered by specific categories such as tile or hardwood flooring.
- Check localized product availability and local unit prices using a specific store ID.
- Extract brand, finish, and color facet values and counts across product categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/flooranddecor/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `brand` | string | No | Exact brand facet value, e.g. `Castille`. |
| `category` | string | No | Category slug (cgid) such as `porcelain-tile` or `oak-wood`; filters on the product's primary category. Pattern: ^[a-z0-9][a-z0-9-]{0,80}$. |
| `color` | string | No | Exact color facet value, e.g. `White`. |
| `finish` | string | No | Exact finish facet value, e.g. `Matte`. |
| `hits_per_page` | number | No | Hits per page. |
| `page` | number | No | Zero-based page. |
| `query` | string | No | Keyword query; empty or omitted to browse by filters. |
| `size` | string | No | Exact size facet value as the site writes it, e.g. `12 x 24`. |
| `sort` | string | No | Storefront sort order. |
| `store_id` | string | No | Restrict to products available at this store and report its unit price as `store_price`. Pattern: ^[0-9]{1,4}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "USD",
  "facets": [
    {
      "name": "brand",
      "values": [
        {
          "count": 1,
          "value": "API"
        }
      ]
    }
  ],
  "filters": {
    "brand": null,
    "category": null,
    "color": null,
    "finish": null,
    "size": null,
    "store_id": null
  },
  "hits_per_page": 24,
  "next_page": 1,
  "observed_at_ms": 1798474268567,
  "page": 0,
  "products": [
    {
      "brand": "Mapei",
      "color": "White",
      "finish": null,
      "id": "100888411",
      "image_url": "https://i8.amplience.net/i/flooranddecor/100888411_mapei-keraflex-sg-white-mortar_1?fmt.jpeg.interlaced=true&fmt=auto&h=440&qlt=85&w=440",
      "in_stock": true,
      "manufacturer_sku": "1196220USA",
      "master": false,
      "name": "Mapei Keraflex SG White Mortar",
      "package_price": 13.25,
      "primary_category_id": "tile-mortars-and-thinsets-installation-materials",
      "product_type": "Mortar & Adhesives",
      "sale_price": null,
      "sample": null,
      "sample_sku": null,
      "size": "44lb",
      "store_price": null,
      "store_price_max": null,
      "unit": "/ piece",
      "unit_price": 13.25,
      "upc": "093994119643",
      "url": "https://www.flooranddecor.com/tile-mortars-and-thinsets-installation-materials/mapei-keraflex-sg-mortar%C2%A0-M1170.html"
    }
  ],
  "query": "",
  "sort": "most_popular",
  "source_url": "https://www.flooranddecor.com/search?q=",
  "total_hits": 18622,
  "total_pages": 42
}
```

### Response fields

| Field | Meaning |
|---|---|
| `products[].id` | Unique numeric identifier for the product item. |
| `products[].name` | Display title of the product. |
| `products[].primary_category_id` | Category slug string identifying the product's primary category. |
| `products[].unit_price` | Standard price per unit in USD. |
| `products[].store_price` | Store-specific price in USD when a store_id filter is provided; null otherwise. |
| `products[].in_stock` | Boolean indicating whether the product is currently in stock. |
| `facets[].name` | Name of the facet category, such as brand, color, or finish. |
| `facets[].values[].count` | Number of matching catalog items that share this facet value. |
| `total_hits` | Total count of matching products returned for the active query and filters. |

### Notes

- Pagination is zero-based via the `page` parameter, and `next_page` indicates the next integer page offset.
- To browse a category without text matching, omit the `query` field and pass a `category` slug.
- Store IDs can be located using [flooranddecor/find-stores](find-stores.md) and must match a 1 to 4 digit numeric pattern to populate `store_price`.
- Data comes from Floor & Decor and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/flooranddecor/search-products.json`](../../../catalog/models/flooranddecor/search-products.json) · Store page: https://www.sandbase.ai/model/flooranddecor/search-products
