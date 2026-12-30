# Costco Canada Search Products API: pricing, parameters and code examples

`costco-ca/search-products` · data API · Costco Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/costco-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=costco-ca%2Fsearch-products#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Finding or comparing products and prices at Costco in Canada, reading a whole category, or listing everything on offer (on_offer alone).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=costco-ca%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=costco-ca%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "costco-ca/search-products", "query": "laptop"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('costco-ca/search-products', {'query': 'laptop'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("costco-ca/search-products", {
  "query": "laptop"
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
	result, err := c.Run(ctx, "costco-ca/search-products", sandbase.Params{
		"query": "laptop",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/costco-ca/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | From 1; follow next_page.  |
| `sort` | string |  | Default best_match.  |
| `query` | string |  | Words or an item number, e.g. camera bundle. Put brands, prices and categories in their own fields.  |
| `brands` | array |  | Brands as Costco spells them, e.g. Kirkland Signature. Results match any.  |
| `category` | string |  | Category slug: the page name in costco.ca/televisions.html is televisions. Look slugs up with list_categories.  |
| `language` | string |  | Language of names, texts and offers.  |
| `on_offer` | boolean |  | true keeps only products with a current discount.  |
| `max_price` | number |  | CAD, inclusive.  |
| `min_price` | number |  | CAD, inclusive.  |
| `page_size` | number |  | Default 24.  |
| `postal_code` | string |  | Full Canadian postal code, e.g. H3A 0G4. Sets the province's prices and fees and where Costco delivers from. Default M4V 2H7 (Toronto), as on costco.ca.  |
| `warehouse_id` | string |  | Costco warehouse number, e.g. 1316. find_warehouses lists them. Adds warehouse_stock.  |
| `in_stock_online` | boolean |  | true drops products that are out of stock online.  |
| `in_stock_at_warehouse` | boolean |  | true keeps only products sold and in stock at warehouse_id.  |

## Details

This API searches the Costco Canada online catalog and returns matching products with prices in CAD, ratings, stock indicators, and offer details. Requests accept search terms, category slugs, brand filters, price boundaries, warehouse IDs, and Canadian postal codes to localize pricing. It supports language selection in English or French and provides pagination through all catalog results.

### Use cases

- Monitor active promotions and discounted products across specific departments on Costco Canada.
- Compare localized pricing and delivery availability for items across different Canadian postal codes.
- Filter and list products sold by brand, category slug, or price range within the Canadian catalog.
- Identify products that are currently in stock at a designated local warehouse.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/costco-ca/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "laptop"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `brands` | array<string> | No | Brands as Costco spells them, e.g. Kirkland Signature. Results match any. |
| `category` | string | No | Category slug: the page name in costco.ca/televisions.html is televisions. Look slugs up with list_categories. |
| `in_stock_at_warehouse` | boolean | No | true keeps only products sold and in stock at warehouse_id. |
| `in_stock_online` | boolean | No | true drops products that are out of stock online. |
| `language` | string | No | Language of names, texts and offers. |
| `max_price` | number | No | CAD, inclusive. |
| `min_price` | number | No | CAD, inclusive. |
| `on_offer` | boolean | No | true keeps only products with a current discount. |
| `page` | number | No | From 1; follow next_page. |
| `page_size` | number | No | Default 24. |
| `postal_code` | string | No | Full Canadian postal code, e.g. H3A 0G4. Sets the province's prices and fees and where Costco delivers from. Default M4V 2H7 (Toronto), as on costco.ca. |
| `query` | string | No | Words or an item number, e.g. camera bundle. Put brands, prices and categories in their own fields. |
| `sort` | string | No | Default best_match. |
| `warehouse_id` | string | No | Costco warehouse number, e.g. 1316. find_warehouses lists them. Adds warehouse_stock. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brands_without_matches": [],
  "category": null,
  "category_name": null,
  "count": 24,
  "currency": "CAD",
  "language": "en",
  "next_page": 2,
  "observed_at_ms": 1798477514572,
  "page": 1,
  "page_size": 24,
  "postal_code": "M4V 2H7",
  "province": "ON",
  "query": "laptop",
  "results": [
    {
      "brand": "Acer",
      "categories": [
        "Computers"
      ],
      "delivery": "in_stock",
      "discount": null,
      "eco_fee_at_checkout": 0,
      "eco_fee_included": 0,
      "image_url": "https://gdx-assets.costco.com/adobe/assets/urn:aaid:aem:da843ea6-94d6-41bc-9da9-58e3da8da325/as/rx4646w67gns7bxc5tbswgn__1855050-894__1.avif?width=350&height...",
      "item_numbers": [
        "1855050"
      ],
      "labels": [],
      "members_only_price": false,
      "model_numbers": [
        "AL15-21P-R5FK"
      ],
      "offer_terms": null,
      "offers": [],
      "price": 799.99,
      "price_to": null,
      "product_id": "4000444931",
      "rating": 3.84,
      "rating_count": 37,
      "regular_price": null,
      "title": "Acer Aspire Lite 15.6-in Laptop, AMD Ryzen 5 40, 16GB RAM, 512GB SSD.",
      "url": "https://www.costco.ca/p/-/acer-aspire-lite-156-in-laptop-amd-ryzen-5-40-16gb-ram-512gb-ssd/4000444931",
      "warehouse_stock": null
    }
  ],
  "source_url": "https://www.costco.ca/s?keyword=laptop",
  "top_brands": [
    {
      "name": "Apple",
      "product_count": 28
    }
  ],
  "total_count": 148,
  "warehouse_id": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of products matching the query and filter parameters across all pages. |
| `next_page` | Page number to use in the subsequent request to fetch the next batch of results, or null if on the last page. |
| `results[].product_id` | Costco internal identifier string for the product listing. |
| `results[].item_numbers[]` | Array of numeric string item codes associated with the product listing. |
| `results[].price` | Current selling price of the item in Canadian Dollars (CAD). |
| `results[].offer_terms` | Text describing promotional conditions or validity dates for the current discount, if applicable. |
| `results[].delivery` | Online fulfillment availability status, such as in_stock. |
| `results[].rating` | Average customer review score on a 5-point scale. |
| `top_brands[].name` | Name of a prominent brand returned within the current search result set. |

### Notes

- Pagination uses page numbers starting at 1, with a default page_size of 24 items; inspect next_page to retrieve subsequent pages.
- Valid category values must be slugs obtained via [costco-ca/list-categories](list-categories.md).
- Providing a postal_code (defaulting to M4V 2H7) determines provincial environmental handling fees and delivery availability.
- To retrieve specific warehouse inventory levels, pass a warehouse_id discovered via [costco-ca/find-warehouses](find-warehouses.md) or use [costco-ca/check-stock](check-stock.md).
- Data comes from Costco Canada and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/costco-ca/search-products.json`](../../../catalog/models/costco-ca/search-products.json) · Store page: https://www.sandbase.ai/model/costco-ca/search-products
