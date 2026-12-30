# Kaspi.kz marketplace Search Products API: pricing, parameters and code examples

`kaspi-kz/search-products` · data API · Kaspi.kz marketplace · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kaspi-kz-marketplace.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kaspi-kz%2Fsearch-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find Kaspi products (SKUs) by name, model or category in a given city before fetching `product` or `offers`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kaspi-kz%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kaspi-kz%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kaspi-kz/search-products", "city_id": "750000000", "query": "grundfos"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kaspi-kz/search-products', {'city_id': '750000000', 'query': 'grundfos'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kaspi-kz/search-products", {
  "city_id": "750000000",
  "query": "grundfos"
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
	result, err := c.Run(ctx, "kaspi-kz/search-products", sandbase.Params{
		"city_id": "750000000",
		"query": "grundfos",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kaspi-kz/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 0-based page; the page size is decided by the site (`limit` in the output).  |
| `sort` | string |  | Sort order; defaults to relevance.  |
| `query` | string |  | Free-text search (Russian or Latin), e.g. "циркуляционный насос" or "grundfos". At least one of query, category_code or merchant_id is required.  |
| `city_id` | string |  | Kaspi city id, e.g. 750000000 (Almaty), 710000000 (Astana), 511010000 (Shymkent). Resolve names with `cities`. Defaults to Almaty. Pattern: ^[0-9]{6,12}$.  |
| `merchant_id` | string |  | Kaspi merchant id: numeric (12258010) or alphanumeric (Krepyzh). Pattern: ^[A-Za-z0-9_.-]{1,64}$.  |
| `category_code` | string |  | Kaspi category code as it appears in /shop/c/<code>/ and in `categories`, e.g. "Water pumps" (case-insensitive).  |

## Details

This API searches the Kaspi.kz product catalogue for a specified city using text keywords, a category code, or a merchant ID. It returns matching product cards with local pricing, installment amounts, ratings, and SKUs, as well as brand facets and category hierarchies. Requests require at least one filter: query, category_code, or merchant_id.

### Use cases

- Look up Kaspi SKU identifiers by product title or model name to prepare calls for detailed specifications or seller offers.
- Track city-specific best prices and available installment options for competitor or brand monitoring.
- List products sold by a specific merchant by passing their merchant ID.
- Examine available brands and category breakdowns for a given search query.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kaspi-kz/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"city_id": "750000000", "query": "grundfos"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_code` | string | No | Kaspi category code as it appears in /shop/c/<code>/ and in `categories`, e.g. "Water pumps" (case-insensitive). |
| `city_id` | string | No | Kaspi city id, e.g. 750000000 (Almaty), 710000000 (Astana), 511010000 (Shymkent). Resolve names with `cities`. Defaults to Almaty. Pattern: ^[0-9]{6,12}$. |
| `merchant_id` | string | No | Kaspi merchant id: numeric (12258010) or alphanumeric (Krepyzh). Pattern: ^[A-Za-z0-9_.-]{1,64}$. |
| `page` | number | No | 0-based page; the page size is decided by the site (`limit` in the output). |
| `query` | string | No | Free-text search (Russian or Latin), e.g. "циркуляционный насос" or "grundfos". At least one of query, category_code or merchant_id is required. |
| `sort` | string | No | Sort order; defaults to relevance. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brands": [
    {
      "count": 186,
      "name": "Grundfos"
    }
  ],
  "categories": [
    {
      "active": true,
      "code": "Construction and repair",
      "count": 186,
      "level": 1,
      "title": "Строительство, ремонт",
      "url": "https://kaspi.kz/shop/c/construction%20and%20repair/"
    }
  ],
  "category_code": null,
  "category_id": "00754",
  "city_id": "750000000",
  "count": 12,
  "country": "KZ",
  "currency": "KZT",
  "limit": 12,
  "merchant_id": null,
  "next_page": 1,
  "observed_at_ms": 1798477247124,
  "page": 0,
  "products": [
    {
      "best_merchant_id": "30200996",
      "bonus_amount": 3811,
      "brand": "Grundfos",
      "category_codes": [
        "Fittings for boiler rooms and heating points"
      ],
      "category_id": "06453",
      "category_path": [
        "Строительство, ремонт"
      ],
      "created_at": "2026-09-13T09:57:05.384Z",
      "delivery_duration": "TILL_5_DAYS",
      "has_variants": false,
      "image_url": "https://resources.cdn-kaspi.kz/img/m/p/p96/p1c/180467136.jpg?format=preview-large",
      "loan_months": 24,
      "monthly_installment": 5294,
      "price": 127054,
      "price_formatted": "127 054 ₸",
      "price_minus_bonus": 123243,
      "rating": 0,
      "reviews_count": null,
      "sale_price": 127054,
      "sku": "177526055",
      "stock": 1,
      "title": "Grundfos группа безопасности 96023822 1 шт. 00-00059991",
      "url": "https://kaspi.kz/shop/p/grundfos-gruppa-bezopasnosti-96023822-1-sht-00-00059991-177526055/?c=750000000"
    }
  ],
  "query": "grundfos",
  "sort": "relevance",
  "sort_options": [
    {
      "label": "Популярные",
      "selected": true,
      "value": "relevance"
    }
  ],
  "title": "Строительство, ремонт",
  "total": 186,
  "url": "https://kaspi.kz/shop/search/?text=grundfos&c=750000000"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `products[].sku` | Kaspi SKU identifier used to look up detailed item data. |
| `products[].price` | Lowest available product price in the selected city, in Kazakhstani Tenge (KZT). |
| `products[].best_merchant_id` | Identifier of the merchant providing the featured or lowest offer for the city. |
| `products[].monthly_installment` | Monthly loan installment payment in KZT based on the standard term length. |
| `products[].delivery_duration` | Estimated delivery timeframe for the city, such as 'TOMORROW' or 'TILL_5_DAYS'. |
| `categories[].code` | Category identifier code usable in subsequent category-filtered requests. |
| `brands[].count` | Total number of matching products associated with this brand in the result set. |
| `next_page` | Zero-based index for requesting the next page of results, or null when on the final page. |
| `total` | Total count of items matching the query across all pages. |

### Notes

- At least one of `query`, `category_code`, or `merchant_id` is required per request.
- Pagination uses 0-based page numbering via `page`; the number of items returned per page is fixed by the service in `limit`.
- City identifiers default to Almaty (`750000000`) and can be resolved using [kaspi-kz/cities](cities.md).
- Extracted `sku` values can be passed directly to [kaspi-kz/product](product.md) for full item details or to [kaspi-kz/offers](offers.md) for seller-level listings.
- Data comes from Kaspi.kz marketplace and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kaspi-kz/search-products.json`](../../../catalog/models/kaspi-kz/search-products.json) · Store page: https://www.sandbase.ai/model/kaspi-kz/search-products
