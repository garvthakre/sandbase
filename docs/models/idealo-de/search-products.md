# idealo Germany Search Products API: pricing, parameters and code examples

`idealo-de/search-products` · data API · idealo Germany · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/idealo-germany.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=idealo-de%2Fsearch-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here with a query (optionally a category_id from categories or suggest).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=idealo-de%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=idealo-de%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "idealo-de/search-products", "query": "dior sauvage"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('idealo-de/search-products', {'query': 'dior sauvage'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("idealo-de/search-products", {
  "query": "dior sauvage"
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
	result, err := c.Run(ctx, "idealo-de/search-products", sandbase.Params{
		"query": "dior sauvage",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/idealo-de/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted idealo.de search or category URL instead of query/category_id.  |
| `page` | number |  | 0-based result page. Pages above 0 need the searchResult module and one extra request.  |
| `sort` | string |  | Sort order. Anything but RELEVANCE_DESC goes through the searchResult module (one extra request).  |
| `limit` | number |  | Return at most this many tiles of the page.  |
| `query` | string |  | Search text, e.g. "dior sauvage". Optional when category_id is given (then the category listing is returned).  |
| `price_to` | number |  | Upper price bound in EUR (searchResult module).  |
| `filter_ids` | array |  | Category filter ids to pre-apply (from promoted_filters or filter_groups), e.g. ["10219210"]. Requires category_id.  |
| `price_from` | number |  | Lower price bound in EUR (searchResult module).  |
| `category_id` | string |  | idealo category id to search within, e.g. 16252 (Unisex Eau de Parfum). From categories, suggest or a previous search's category_id. Pattern: ^[0-9]{1,10}$.  |
| `include_filter_groups` | boolean |  | Also return the full filter groups (manufacturer, attributes) with hit counts. Large.  |

## Details

This API searches product listings on idealo.de by free-text query, category ID, or page URL. It returns matching product and offer tiles containing the lowest available price, merchant details, shipping costs, and category metadata. Depending on the query, results resolve to a specific category listing or a general cross-category search.

### Use cases

- Find product IDs to fetch detailed pricing using [idealo-de/product-offers](product-offers.md).
- Monitor the lowest available market price and merchant for specific brand queries.
- Discover relevant category IDs and related search terms for a given product keyword.
- Browse products within a specific category with optional price filters and sorting.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/idealo-de/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "dior sauvage"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_id` | string | No | idealo category id to search within, e.g. 16252 (Unisex Eau de Parfum). From categories, suggest or a previous search's category_id. Pattern: ^[0-9]{1,10}$. |
| `filter_ids` | array<string> | No | Category filter ids to pre-apply (from promoted_filters or filter_groups), e.g. ["10219210"]. Requires category_id. |
| `include_filter_groups` | boolean | No | Also return the full filter groups (manufacturer, attributes) with hit counts. Large. |
| `limit` | number | No | Return at most this many tiles of the page. |
| `page` | number | No | 0-based result page. Pages above 0 need the searchResult module and one extra request. |
| `price_from` | number | No | Lower price bound in EUR (searchResult module). |
| `price_to` | number | No | Upper price bound in EUR (searchResult module). |
| `query` | string | No | Search text, e.g. "dior sauvage". Optional when category_id is given (then the category listing is returned). |
| `sort` | string | No | Sort order. Anything but RELEVANCE_DESC goes through the searchResult module (one extra request). |
| `url` | string | No | A pasted idealo.de search or category URL instead of query/category_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category_id": "8694",
  "category_title": "Herrendüfte",
  "country": "DE",
  "currency": "EUR",
  "items": [
    {
      "base_price_formatted": null,
      "category_id": "8694",
      "characteristics": [
        "Eau de Parfum für Männer (EdP)"
      ],
      "delivery_information": null,
      "delivery_status": null,
      "id": "6029546",
      "image_url": "https://cdn.idealo.com/folder/Product/6029/5/6029546/s1_produktbild_mittelgross/dior-sauvage-eau-de-parfum.jpg",
      "last_updated": null,
      "main_product_id": null,
      "offer_count": 45,
      "offer_key": "763667187d6217ebe6701601c13ad09a",
      "price_amount": 53.29,
      "price_formatted": "53,29 €",
      "rating_percent": 90,
      "review_count": 100,
      "shipping_costs": "0,00 €",
      "shipping_free": false,
      "shop_id": "25962",
      "shop_name": "parfumdreams.de",
      "shop_url": null,
      "subheading": null,
      "test_rating": null,
      "title": "Dior Sauvage Eau de Parfum",
      "type": "PRODUCT",
      "url": "https://www.idealo.de/preisvergleich/OffersOfProduct/6029546_-sauvage-eau-de-parfum-dior.html",
      "used_only": false
    }
  ],
  "observed_at_ms": 1798477169797,
  "offer_count": 6,
  "page": 0,
  "page_size": 36,
  "page_type": "category",
  "price_ranges": [
    {
      "from": null,
      "hits": 12,
      "to": 68
    }
  ],
  "product_count": 42,
  "promoted_filters": [],
  "query": "dior sauvage",
  "related_queries": [
    {
      "title": "dior sauvage elixir",
      "url": "https://www.idealo.de/preisvergleich/ProductCategory/8694.html?q=dior%20sauvage%20elixir"
    }
  ],
  "result_count": 48,
  "selected_filters": [],
  "sort": "RELEVANCE_DESC",
  "source_url": "https://www.idealo.de/preisvergleich/ProductCategory/8694.html?q=dior%20sauvage&qd=dior%20sauvage",
  "total_pages": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category_id` | The unique identifier of the idealo category matched by the search. |
| `items[].id` | The unique product or offer identifier used to query item-level details. |
| `items[].title` | The full product display title. |
| `items[].price_amount` | The lowest available price as a numeric float in EUR. |
| `items[].shop_name` | The name of the merchant currently offering the lowest price. |
| `items[].shipping_costs` | Formatted shipping fees charged by the cheapest merchant, such as '0,00 €'. |
| `items[].offer_count` | The total number of store offers aggregated under this product listing. |
| `page` | The 0-based index of the current results page. |
| `total_pages` | The total number of available pagination pages for the query. |
| `result_count` | The total count of matching products and standalone offers found. |

### Notes

- Pagination is 0-based via the `page` parameter; pages above 0 and custom `sort` values invoke secondary module requests.
- You must provide at least `query`, `category_id`, or `url`; when `category_id` is specified alone, the full category product catalog is returned.
- You can pass the `items[].id` value of any PRODUCT tile directly into [idealo-de/product](product.md) or [idealo-de/product-offers](product-offers.md).
- Data comes from idealo Germany and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/idealo-de/search-products.json`](../../../catalog/models/idealo-de/search-products.json) · Store page: https://www.sandbase.ai/model/idealo-de/search-products
