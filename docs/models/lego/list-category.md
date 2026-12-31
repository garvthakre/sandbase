# LEGO.com Category Products API: pricing, parameters and code examples

`lego/list-category` · data API · LEGO.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lego-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lego%2Flist-category#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse a theme or category without a keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lego%2Flist-category#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lego%2Flist-category#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lego/list-category", "slug": "/themes/star-wars"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lego/list-category', {'slug': '/themes/star-wars'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lego/list-category", {
  "slug": "/themes/star-wars"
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
	result, err := c.Run(ctx, "lego/list-category", sandbase.Params{
		"slug": "/themes/star-wars",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lego/list-category` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A lego.com theme or category URL; the locale segment sets locale unless locale is given.  |
| `page` | number |  | Page.  |
| `slug` | string |  | Listing path without locale, e.g. /themes/star-wars or /categories/adults-welcome. Pattern: ^/[a-z0-9][a-z0-9/_-]*$.  |
| `sort` | string |  | Sort id as the site lists it in sort_options (KEY_DIRECTION).  |
| `locale` | string |  | Storefront locale sent as the x-locale header (language-REGION, e.g. en-US, en-GB, de-DE, fr-CA). Selects currency, price, availability and the regional SKU. Verified live: en-US and en-GB. Pattern:…  |
| `filters` | array |  | Filters.  |

## Details

This API retrieves product listings from LEGO.com category or theme pages for a specific locale, without requiring a keyword query. It returns a paginated array of products along with breadcrumbs, sort options, page metadata, and localized pricing.

### Use cases

- Display all sets available under a specific theme such as Star Wars or City.
- Track stock availability, list prices, and active sale percentages across an entire product category.
- Construct category navigation menus using the returned title, breadcrumbs, and available sort options.
- Paginate through theme catalogs to collect product codes and slugs for detailed lookup via [lego/product](product.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lego/list-category" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "/themes/star-wars"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `filters` | array<object> | No | Filters. |
| `locale` | string | No | Storefront locale sent as the x-locale header (language-REGION, e.g. en-US, en-GB, de-DE, fr-CA). Selects currency, price, availability and the regional SKU. Verified live: en-US and en-GB. Pattern: ^[a-zA-Z]{2}-[a-zA-Z]{2}$. |
| `page` | number | No | Page. |
| `slug` | string | No | Listing path without locale, e.g. /themes/star-wars or /categories/adults-welcome. Pattern: ^/[a-z0-9][a-z0-9/_-]*$. |
| `sort` | string | No | Sort id as the site lists it in sort_options (KEY_DIRECTION). |
| `url` | string | No | A lego.com theme or category URL; the locale segment sets locale unless locale is given. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "breadcrumbs": [
    {
      "label": "Home",
      "url": "/"
    }
  ],
  "count": 22,
  "displayed_products": 22,
  "listing_id": "b2a8ecb5297a49094fd268714c3f1619c7cd7f6b5837996fafe0627e4286b9fb",
  "locale": "en-US",
  "meta_description": "Bring the galaxy far, far away closer with LEGO® Star Wars™ sets and LEGO Star Wars minifigures, inspired by the movies and TV shows",
  "next_page": 2,
  "observed_at_ms": 1798477362922,
  "page": 1,
  "products": [
    {
      "id": "75447",
      "image": "https://www.lego.com/cdn/cs/set/assets/blt34b27553596c6ef5/75447_Prod.png",
      "kind": "SingleVariantProduct",
      "name": "The Razor Crest™",
      "product_code": "75447",
      "slug": "the-razor-crest-75447",
      "theme": "Star Wars™",
      "url": "https://www.lego.com/en-us/product/the-razor-crest-75447",
      "variants": [
        {
          "age_range": "10+",
          "availability_status": "E_AVAILABLE",
          "availability_text": "Available now",
          "can_add_to_bag": true,
          "flags": [],
          "id": "6588632",
          "is_new": false,
          "list_price": {
            "cents": 14999,
            "currency": null,
            "formatted": "$149.99"
          },
          "on_sale": true,
          "piece_count": 930,
          "price": {
            "cents": 11999,
            "currency": "USD",
            "formatted": "$119.99"
          },
          "rating": 4,
          "sale_percentage": 20,
          "sku": "6588632"
        }
      ]
    }
  ],
  "slug": "/themes/star-wars",
  "sort_options": [
    {
      "direction": "DESC",
      "key": "FEATURED",
      "label": "Recommended"
    }
  ],
  "theme": "star-wars",
  "title": "LEGO® Star Wars™ Toys & Sets",
  "total_pages": 5,
  "total_products": 118,
  "url": "https://www.lego.com/en-us/themes/star-wars"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `products[].product_code` | The numeric set identifier used by LEGO. |
| `products[].variants[].price.cents` | The current selling price expressed as an integer in cents. |
| `products[].variants[].availability_status` | The stock availability code, such as E_AVAILABLE. |
| `products[].variants[].piece_count` | The total number of LEGO elements included in the set. |
| `products[].variants[].sale_percentage` | The percentage discount currently applied to the item, set to 0 if not discounted. |
| `sort_options[].key` | The identifier for a sorting metric, such as FEATURED, PRICE, or AVAILABILITY_DATE. |
| `total_products` | The total number of products across all pages in this listing. |
| `next_page` | The integer index of the subsequent page, or null if on the final page. |

### Notes

- Requests require either a `slug` (e.g., `/themes/star-wars`) or a full LEGO.com `url`; passing a full URL extracts the locale segment automatically unless overridden by `locale`.
- The `sort` parameter accepts values formatted as `KEY_DIRECTION` (e.g., `RELEVANCE_DESC` or `PRICE_ASC`) matching entries in `sort_options`.
- To view deeper item attributes like building instructions or multi-image galleries, use the product codes with [lego/product](product.md).
- Data comes from LEGO.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lego/list-category.json`](../../../catalog/models/lego/list-category.json) · Store page: https://www.sandbase.ai/model/lego/list-category
