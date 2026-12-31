# Prisjakt Sweden Category Products API: pricing, parameters and code examples

`prisjakt-nu/list-category` · data API · Prisjakt Sweden · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/prisjakt-sweden.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=prisjakt-nu%2Flist-category#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browsing a category's products ranked by popularity or price instead of searching by keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=prisjakt-nu%2Flist-category#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=prisjakt-nu%2Flist-category#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "prisjakt-nu/list-category", "slug": "mobiltelefoner"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('prisjakt-nu/list-category', {'slug': 'mobiltelefoner'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("prisjakt-nu/list-category", {
  "slug": "mobiltelefoner"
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
	result, err := c.Run(ctx, "prisjakt-nu/list-category", sandbase.Params{
		"slug": "mobiltelefoner",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/prisjakt-nu/list-category` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A prisjakt.nu collection URL such as https://www.prisjakt.nu/c/tv  |
| `page` | number |  | 1-based page of 44 products.  |
| `slug` | string |  | Collection slug, the part after /c/ in the site URL (e.g. `tv`, `mobiltelefoner`). Pattern: ^[a-z0-9-]{1,120}$.  |
| `sort` | string |  | Sort.  |

## Details

This API retrieves a single page of 44 products from a Prisjakt Sweden collection along with available sorting options and read-only filter facets. It accepts either a category slug or a full collection URL, with optional parameters to control pagination and sorting order.

### Use cases

- List the most popular items within a specific category without running keyword queries.
- Monitor top-ranked products and their lowest current prices across Swedish retailers.
- Inspect read-only category facets such as brand counts and price ranges to understand collection structure.
- Paginate through an entire category catalog to collect product identifiers for deeper lookups.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/prisjakt-nu/list-category" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "mobiltelefoner"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page of 44 products. |
| `slug` | string | No | Collection slug, the part after /c/ in the site URL (e.g. `tv`, `mobiltelefoner`). Pattern: ^[a-z0-9-]{1,120}$. |
| `sort` | string | No | Sort. |
| `url` | string | No | A prisjakt.nu collection URL such as https://www.prisjakt.nu/c/tv |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "available_sorts": [
    "popularity"
  ],
  "category_path": [
    {
      "id": "298",
      "name": "Mobil & GPS",
      "slug": null,
      "url": "https://www.prisjakt.nu/kategori.php?k=298"
    }
  ],
  "collection_id": "4f086393-0926-452e-b024-87b78219cb1c",
  "count": 44,
  "country": "SE",
  "currency": "SEK",
  "current_sort": "popularity",
  "filters": [
    {
      "id": "lowest-price",
      "items": null,
      "multiple": null,
      "property": "lowestPrice",
      "range": {
        "max": 58195,
        "min": 99,
        "unit": "kr"
      },
      "title": "Pris",
      "type": "RangeSection"
    }
  ],
  "has_more": true,
  "name": "Mobiltelefoner",
  "next_page": 2,
  "observed_at_ms": 1798477233870,
  "offset": 0,
  "page": 1,
  "page_size": 44,
  "page_url": "https://www.prisjakt.nu/c/mobiltelefoner",
  "pages": 22,
  "products": [
    {
      "aggregated_rating": null,
      "brand": "Apple",
      "cheapest_offer": {
        "price": 11376,
        "store_name": "HomeIT"
      },
      "deal_percentage": null,
      "image": "https://media.pji.nu/ad9b06e6-abee-4a34-9678-ab1c1ddef5b1.webp?aspect_ratio=1:1&height=280&width=280",
      "lowest_price": 11376,
      "lowest_price_incl_shipping": 11376,
      "name": "Apple iPhone 17 256GB",
      "offer_count": 37,
      "product_id": 14969878,
      "stock_status": "in_stock",
      "url": "https://www.prisjakt.nu/produkt.php?p=14969878",
      "user_rating": {
        "count": 12,
        "score": 4.576923
      }
    }
  ],
  "slug": "mobiltelefoner",
  "sort": "popularity",
  "sort_direction": "asc",
  "store_count": 120,
  "total": 949,
  "url": "https://www.prisjakt.nu/c/mobiltelefoner"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `products[].product_id` | Unique integer identifier for the product on Prisjakt. |
| `products[].lowest_price` | Lowest observed price for the product, denominated in the response currency (SEK). |
| `products[].cheapest_offer.store_name` | Name of the retailer offering the lowest price for the product. |
| `products[].deal_percentage` | Discount percentage if the item is flagged as a deal, or null if no discount applies. |
| `products[].user_rating.score` | Average user rating score out of 5 based on customer reviews. |
| `filters[].items[].count` | Number of matching products available for a specific filter option, such as a brand. |
| `available_sorts[]` | Supported sorting values for the category, such as popularity, name, or price. |
| `total` | Total number of products found within the requested category. |

### Notes

- Target categories using either the collection `slug` (e.g., `mobiltelefoner`) or a full `url` (e.g., `https://www.prisjakt.nu/c/tv`).
- Pagination is 1-based, returning up to 44 items per page; check `has_more` and `next_page` to continue traversing.
- Filter sections in `filters[]` are read-only facets describing the category and cannot be passed back to filter the request.
- To retrieve detailed specs, full retailer listings, or historic trends for a specific item from `products[].product_id`, use [prisjakt-nu/get-product](get-product.md) or [prisjakt-nu/get-price-history](get-price-history.md).
- Data comes from Prisjakt Sweden and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/prisjakt-nu/list-category.json`](../../../catalog/models/prisjakt-nu/list-category.json) · Store page: https://www.sandbase.ai/model/prisjakt-nu/list-category
