# noon Search Products API: pricing, parameters and code examples

`noon/search-products` · data API · noon · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/noon.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=noon%2Fsearch-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find noon products by keyword, compare prices across sellers' offers in a category, or discover facet codes for filtering.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=noon%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=noon%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "noon/search-products", "query": "air fryer"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('noon/search-products', {'query': 'air fryer'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("noon/search-products", {
  "query": "air fryer"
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
	result, err := c.Run(ctx, "noon/search-products", sandbase.Params{
		"query": "air fryer",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/noon/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based result page; the site serves 50 hits per page and at most 50 pages.  |
| `limit` | number |  | Return at most this many hits from the page (the site renders about 50 per page, occasionally a few more with promoted hits); omitted returns every rendered hit. Pagination is unaffected.  |
| `query` | string | yes | Search keywords, e.g. `air fryer`.  |
| `locale` | string |  | Storefront and language ({country}-{lang}). uae-en and uae-ar are verified; the Saudi and Egypt storefronts answered 403/429 to the runner's US exits during development and are best-effort.  |
| `filters` | object |  | Facet filters rendered as `f[<facet>][]=<value>`: facet code (from `facets[].code`) to one or more value codes (from `facets[].values[].code`), e.g. {"brand": ["philips"], "material": ["stainless_steel"]}.  |
| `sort_by` | string |  | Sort key as the site names it; omitted means the site default (popularity).  |
| `sort_dir` | string |  | Sort direction; the site default is desc.  |
| `max_price` | number |  | Upper price bound in the storefront currency (rendered as f[price][max]).  |
| `min_price` | number |  | Lower price bound in the storefront currency (rendered as f[price][min]).  |

## Details

This API executes keyword searches on the noon storefront and returns matching product listings along with available search facets. Each result includes identifiers such as SKU and offer code, pricing, seller store names, ratings, specifications, and direct product URLs. Requests require a search query and can optionally specify a regional storefront locale, sorting rules, and facet-based filters.

### Use cases

- Monitor competitive pricing and discounts across multiple sellers for specific product keywords.
- Retrieve SKU and offer codes to fetch comprehensive item data using the [noon/get-product](get-product.md) endpoint.
- Discover available filter codes and values to narrow down category-level product searches.
- Track brand positioning and best-seller ranks within keyword search results.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/noon/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "air fryer"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `filters` | object | No | Facet filters rendered as `f[<facet>][]=<value>`: facet code (from `facets[].code`) to one or more value codes (from `facets[].values[].code`), e.g. {"brand": ["philips"], "material": ["stainless_steel"]}. |
| `limit` | number | No | Return at most this many hits from the page (the site renders about 50 per page, occasionally a few more with promoted hits); omitted returns every rendered hit. Pagination is unaffected. |
| `locale` | string | No | Storefront and language ({country}-{lang}). uae-en and uae-ar are verified; the Saudi and Egypt storefronts answered 403/429 to the runner's US exits during development and are best-effort. |
| `max_price` | number | No | Upper price bound in the storefront currency (rendered as f[price][max]). |
| `min_price` | number | No | Lower price bound in the storefront currency (rendered as f[price][min]). |
| `page` | number | No | 1-based result page; the site serves 50 hits per page and at most 50 pages. |
| `query` | string | Yes | Search keywords, e.g. `air fryer`. |
| `sort_by` | string | No | Sort key as the site names it; omitted means the site default (popularity). |
| `sort_dir` | string | No | Sort direction; the site default is desc. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "breadcrumbs": [],
  "category_path": null,
  "country_code": "AE",
  "currency": "AED",
  "facets": [
    {
      "code": "fulfillment",
      "name": "Fulfilled by",
      "type": "fulfillment",
      "values": [
        {
          "code": "rocket",
          "name": "Supermall"
        }
      ]
    }
  ],
  "locale": "uae-en",
  "next_page": 2,
  "observed_at_ms": 1798473944120,
  "page": 1,
  "page_size": 50,
  "price_range": {
    "max": 4704,
    "min": 14
  },
  "products": [
    {
      "best_seller_rank": "#16",
      "brand": "Olsenmark",
      "brand_code": "olsenmark",
      "currency": "AED",
      "current_price": 91.8,
      "discount_percent": 12,
      "estimated_delivery": "Get it by 30 Dec",
      "flags": [
        "fbn"
      ],
      "image_url": "https://f.nooncdn.com/p/pzsku/Z2C6F91226AD27B2AB9F2Z/45/_/1779345556/73ccaf20-d553-42a3-a2fd-369ae98bd703.jpg",
      "is_buyable": true,
      "name": "Single Basket Air Fryer with Timer Control and Auto Shut-Off 2.5 L 1200 W OMAF2448R Black",
      "offer_code": "b87a3dca2beabcdd",
      "price": 104,
      "rating": {
        "count": 197,
        "value": 4.3
      },
      "sale_price": 91.8,
      "sku": "N49921031A",
      "sku_config": "N49921031A",
      "specifications": {
        "Appliance Type": "Manual",
        "Capacity": "2.5 L",
        "Color": "Black",
        "Wattage": "1200 W"
      },
      "store_name": "Olsenmark Middle East LLC",
      "url": "https://www.noon.com/uae-en/single-basket-air-fryer-with-timer-control-and-auto-shut-off-2-5-l-1200-w-omaf2448r-black/N49921031A/p/?o=b87a3dca2beabcdd"
    }
  ],
  "query": "air fryer",
  "returned": 79,
  "sort": {
    "by": "popularity",
    "dir": "desc"
  },
  "source_url": "https://www.noon.com/uae-en/search/?q=air+fryer",
  "title": "air fryer",
  "total_hits": 3315,
  "total_pages": 10
}
```

### Response fields

| Field | Meaning |
|---|---|
| `products[].sku` | Unique product SKU identifier assigned by noon. |
| `products[].offer_code` | Unique identifier for the specific seller's offer associated with the listing. |
| `products[].price` | Original list price of the product in the storefront currency. |
| `products[].sale_price` | Discounted selling price when an active promotion applies, otherwise null. |
| `products[].rating` | Average user rating value and the total review count. |
| `products[].best_seller_rank` | Category rank string indicating popularity, such as "#16". |
| `products[].specifications` | Key-value map of technical and physical attributes, such as capacity, color, and wattage. |
| `facets[]` | Filter categories and their selectable values available for refining the current search query. |
| `total_hits` | Total count of matching products found across all pages for the query. |

### Notes

- The storefront and language are controlled via `locale` using `{country}-{lang}` formatting (defaults to `uae-en`); there is no standalone country parameter.
- Results are paginated up to a maximum of 50 pages using the 1-based `page` parameter, serving approximately 50 hits per page.
- Filter selections are passed via `filters` as a mapping of facet codes (`facets[].code`) to arrays of value codes (`facets[].values[].code`).
- To retrieve full details and complete seller options for an individual item, pass `products[].sku` to [noon/get-product](get-product.md).
- Data comes from noon and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/noon/search-products.json`](../../../catalog/models/noon/search-products.json) · Store page: https://www.sandbase.ai/model/noon/search-products
