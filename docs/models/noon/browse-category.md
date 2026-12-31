# noon Category Listings API: pricing, parameters and code examples

`noon/browse-category` · data API · noon · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/noon.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=noon%2Fbrowse-category#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Enumerate products of a known noon category or brand, follow breadcrumbs from a product, or list a category's facet values.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=noon%2Fbrowse-category#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=noon%2Fbrowse-category#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "noon/browse-category", "category_path": "home-and-kitchen/home-appliances-31235/small-appliances"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('noon/browse-category', {'category_path': 'home-and-kitchen/home-appliances-31235/small-appliances'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("noon/browse-category", {
  "category_path": "home-and-kitchen/home-appliances-31235/small-appliances"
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
	result, err := c.Run(ctx, "noon/browse-category", sandbase.Params{
		"category_path": "home-and-kitchen/home-appliances-31235/small-appliances",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/noon/browse-category` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based result page; 50 hits per page, at most 50 pages.  |
| `limit` | number |  | Return at most this many hits from the page (the site renders about 50 per page, occasionally a few more with promoted hits); omitted returns every rendered hit. Pagination is unaffected.  |
| `locale` | string |  | Storefront and language ({country}-{lang}). uae-en and uae-ar are verified; Saudi and Egypt storefronts are best-effort from the runner's US exits.  |
| `filters` | object |  | Facet filters rendered as `f[<facet>][]=<value>`: facet code to value codes from a previous response's `facets`.  |
| `sort_by` | string |  | Sort key as the site names it; omitted means the site default (popularity).  |
| `sort_dir` | string |  | Sort direction; the site default is desc.  |
| `max_price` | number |  | Upper price bound in the storefront currency.  |
| `min_price` | number |  | Lower price bound in the storefront currency.  |
| `category_path` | string | yes | Category codes joined by `/` (from `breadcrumbs[].code` or a category URL path), or a brand code such as `philips`. No leading slash, no locale. Pattern: ^[a-z0-9~][a-z0-9_.-]*(/[a-z0-9][a-z0-9_.-]*)*$.  |

## Details

Returns product listings, breadcrumbs, and filter facets for a specified category or brand page on noon. It requires a category path or brand code and supports optional parameters for filtering, sorting, price limits, and pagination. Use this endpoint to navigate department trees or enumerate products by brand rather than searching by text.

### Use cases

- Enumerate all products belonging to a specific noon category or subcategory.
- Retrieve products listed under a single brand using its brand code.
- Inspect available facet filters such as fulfillment type, delivery window, and child categories.
- Traverse category trees by extracting hierarchical codes from category breadcrumbs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/noon/browse-category" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category_path": "home-and-kitchen/home-appliances-31235/small-appliances"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_path` | string | Yes | Category codes joined by `/` (from `breadcrumbs[].code` or a category URL path), or a brand code such as `philips`. No leading slash, no locale. Pattern: ^[a-z0-9~][a-z0-9_.-]*(/[a-z0-9][a-z0-9_.-]*)*$. |
| `filters` | object | No | Facet filters rendered as `f[<facet>][]=<value>`: facet code to value codes from a previous response's `facets`. |
| `limit` | number | No | Return at most this many hits from the page (the site renders about 50 per page, occasionally a few more with promoted hits); omitted returns every rendered hit. Pagination is unaffected. |
| `locale` | string | No | Storefront and language ({country}-{lang}). uae-en and uae-ar are verified; Saudi and Egypt storefronts are best-effort from the runner's US exits. |
| `max_price` | number | No | Upper price bound in the storefront currency. |
| `min_price` | number | No | Lower price bound in the storefront currency. |
| `page` | number | No | 1-based result page; 50 hits per page, at most 50 pages. |
| `sort_by` | string | No | Sort key as the site names it; omitted means the site default (popularity). |
| `sort_dir` | string | No | Sort direction; the site default is desc. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "breadcrumbs": [
    {
      "code": "",
      "name": "Home"
    }
  ],
  "category_path": "home-and-kitchen/home-appliances-31235/small-appliances",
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
  "observed_at_ms": 1798477199060,
  "page": 1,
  "page_size": 50,
  "price_range": {
    "max": 25196,
    "min": 3
  },
  "products": [
    {
      "best_seller_rank": "#5",
      "brand": "BELEAAD",
      "brand_code": "beleaad",
      "currency": "AED",
      "current_price": 129,
      "discount_percent": 48,
      "estimated_delivery": "Get it Tomorrow",
      "flags": [
        "fbn"
      ],
      "image_url": "https://f.nooncdn.com/p/pzsku/ZB8FFB8329069D1FD6264Z/45/1764315605/b0da0ef7-14c3-4d42-b5f4-9626028ab750.jpg",
      "is_buyable": true,
      "name": "Centrifugal Juicer | 500W | 450ML | 2-Speed Juice Extractor | Fast Juice | Easy to Clean | Suitable for Vegetables, Fruits, Citrus, Celery, and More | Cold P...",
      "offer_code": "c4ede6fd063e678b",
      "price": 250,
      "rating": null,
      "sale_price": 129,
      "sku": "ZB8FFB8329069D1FD6264Z",
      "sku_config": "ZB8FFB8329069D1FD6264Z",
      "specifications": {},
      "store_name": "ELEADSOUQ",
      "url": "https://www.noon.com/uae-en/centrifugal-juicer-500w-450ml-2-speed-juice-extractor-fast-juice-easy-to-clean-suitable-for-vegetables-fruits-citrus-celery-and-m..."
    }
  ],
  "query": null,
  "returned": 77,
  "sort": {
    "by": "popularity",
    "dir": "desc"
  },
  "source_url": "https://www.noon.com/uae-en/home-and-kitchen/home-appliances-31235/small-appliances/",
  "title": "Small Appliances in UAE",
  "total_hits": 787176,
  "total_pages": 50
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category_path` | The slash-separated category path identifying the requested category hierarchy. |
| `breadcrumbs[].code` | Relative category code path used to navigate up the category hierarchy. |
| `facets[].code` | Machine identifier for a filter dimension, usable in subsequent filtered requests. |
| `facets[].values[].code` | Specific filter option code that can be passed into the filters parameter. |
| `price_range.max` | Highest product price available in the category, denominated in the storefront currency. |
| `products[].sku` | Unique product SKU identifier used on noon. |
| `products[].current_price` | Active selling price of the item in the storefront currency. |
| `products[].rating.value` | Average user rating score out of 5, or null when unrated. |
| `total_hits` | Total count of products matching the category and filter criteria. |
| `total_pages` | Maximum page number available for pagination, capped at 50. |

### Notes

- The `category_path` parameter accepts slash-joined breadcrumb codes or single brand codes (such as `philips`) without leading slashes or locale prefixes.
- Pagination proceeds via the 1-based `page` parameter up to a maximum of 50 pages, with each page returning approximately 50 products.
- Storefront region and language are set via `locale` (e.g., `uae-en` or `saudi-en`); there is no standalone country parameter.
- For text-based keyword queries rather than category navigation, use [noon/search-products](search-products.md), or look up specific item details using [noon/get-product](get-product.md).
- Data comes from noon and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/noon/browse-category.json`](../../../catalog/models/noon/browse-category.json) · Store page: https://www.sandbase.ai/model/noon/browse-category
