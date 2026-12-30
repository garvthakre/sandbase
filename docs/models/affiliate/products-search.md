# Affiliate.com Products Search API: pricing, parameters and code examples

`affiliate/products-search` · data API · Affiliate.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/affiliate-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=affiliate%2Fproducts-search#inspect)

**Price:** variable (reference: $0.05) · **Modes:** sync

Search affiliate product listings by keyword, identifier, price, brand, merchant or network.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.05)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=affiliate%2Fproducts-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=affiliate%2Fproducts-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "affiliate/products-search", "keyword": "running shoes", "per_page": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('affiliate/products-search', {'keyword': 'running shoes', 'per_page': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("affiliate/products-search", {
  "keyword": "running shoes",
  "per_page": 10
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
	result, err := c.Run(ctx, "affiliate/products-search", sandbase.Params{
		"keyword": "running shoes",
		"per_page": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/affiliate/products-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number, starting at 1.  |
| `after` | string |  | Deep-pagination cursor from the previous response's meta.after, for results past 10,000 on plans that allow it.  |
| `query` | object |  | Rule builder `{ rules_operator: any\|all, rules: [{ conditions_operator, conditions: [{ field, operator, value }] }] }`. Exclusive with keyword and search.  |
| `facets` | array |  | Aggregations to include: network, merchant, final_price, or dotted sub-fields such as network.name.  |
| `fields` | array |  | Product fields to return, for example `id`, `name`, `final_price`, `urls`.  |
| `search` | array |  | Filter objects `{ field, value, operator }`, ANDed together. Fields include any, name, brand, category, barcode, sku, asin, merchant.id, network.id, final_price, currency, availability, on_sale, merchant.countries.…  |
| `keyword` | string |  | Plain-text search such as `JBL speaker`; sent as the string form of `search`.  |
| `sort_by` | string |  | Sort field: relevance, id, barcode, ean, gtin, upc, isbn, asin, name, currency, regular_price, final_price, sale_discount, stock_quantity, commissionable_status, brand, category, color, gender, size, author,…  |
| `per_page` | number |  | Products per page, 1 to 50. Defaults to 10 here.  |
| `sort_order` | string |  | Sort direction.  |
| `exact_total` | boolean |  | Count meta.total past 10,000 precisely, at some extra latency.  |
| `balanced_mix` | object |  | `{ field, max_per_value, interleave?, weights? }` to keep one merchant or brand from dominating. Not combinable with duplicate_fields_to_exclude.  |
| `duplicate_fields_to_exclude` | string |  | Deduplicate by name, image_url, direct_url, barcode or merchant.id. Comma syntax applies each independently and accepts `[N]` caps (`name,merchant.id[10]`); `a\|\|b` drops a row when either has appeared.  |

## Details

The Affiliate.com Products Search API queries affiliate product listings across multiple networks and merchants using text keywords, structured filters, or nested rule objects. It returns matching product records with prices, availability, identifiers, and merchant details, along with pagination metadata and optional aggregation facets. Search requests accept a plain-text keyword string, an array of comparison filters, or a complex query object.

### Use cases

- Search for products matching specific text keywords like "running shoes" to display price and merchant options.
- Filter products by identifier such as SKU, ASIN, or barcode to monitor price variations across affiliate networks.
- Query items on sale within specific merchant categories to build automated discount and deal feeds.
- Retrieve products restricted to specific affiliate network IDs or merchant IDs to populate partner-specific storefronts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/affiliate/products-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "running shoes", "per_page": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | No | Plain-text search such as `JBL speaker`; sent as the string form of `search`. |
| `search` | array<object> | No | Filter objects `{ field, value, operator }`, ANDed together. Fields include any, name, brand, category, barcode, sku, asin, merchant.id, network.id, final_price, currency, availability, on_sale, merchant.countries. Operators: =, !=, LIKE, NOT LIKE, >, <, >=, <=, NOT NULL. `//` in value ORs values. |
| `query` | object | No | Rule builder `{ rules_operator: any/all, rules: [{ conditions_operator, conditions: [{ field, operator, value }] }] }`. Exclusive with keyword and search. |
| `per_page` | number | No | Products per page, 1 to 50. Defaults to 10 here. |
| `page` | number | No | Page number, starting at 1. |
| `after` | string | No | Deep-pagination cursor from the previous response's meta.after, for results past 10,000 on plans that allow it. |
| `exact_total` | boolean | No | Count meta.total past 10,000 precisely, at some extra latency. |
| `fields` | array<string> | No | Product fields to return, for example `id`, `name`, `final_price`, `urls`. |
| `sort_order` | string | No | Sort direction. |
| `duplicate_fields_to_exclude` | string | No | Deduplicate by name, image_url, direct_url, barcode or merchant.id. Comma syntax applies each independently and accepts `[N]` caps (`name,merchant.id[10]`); `a//b` drops a row when either has appeared. |
| `facets` | array<string> | No | Aggregations to include: network, merchant, final_price, or dotted sub-fields such as network.name. |
| `sort_by` | string | No | Sort field: relevance, id, barcode, ean, gtin, upc, isbn, asin, name, currency, regular_price, final_price, sale_discount, stock_quantity, commissionable_status, brand, category, color, gender, size, author, network.id, network.name, merchant.id, merchant.name, added_at, updated_at. |
| `balanced_mix` | object | No | `{ field, max_per_value, interleave?, weights? }` to keep one merchant or brand from dominating. Not combinable with duplicate_fields_to_exclude. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": [
    {
      "added_at": "2026-12-27 07:29:56",
      "artist": null,
      "author": null,
      "availability": "InStock",
      "barcode": null,
      "brand": null,
      "category": "Sports & Outdoors > Camping & Hiking > Hiking and Camping > Hiking Footwear",
      "color": "Neon Yuzu/Sunlight-10.5(5a3a9b)",
      "commission_url": null,
      "commissionable_status": "assumed_commissionable",
      "condition": null,
      "country": null,
      "currency": "USD",
      "description": "Thank you very much for your browsing, I hope our products will not let you down",
      "direct_url": "https://www.dhgate.com/product/designer-shoes-women-s-running-shoes-comfortable/1118791502.html",
      "final_price": 45.72,
      "gender": null,
      "genre": null,
      "id": "1395187405412484059",
      "identifiers": {
        "asin": null,
        "barcode": null,
        "ean": null,
        "gtin": null,
        "isbn": null,
        "mpn": null,
        "sku": "1545620071995482208",
        "upc": null
      },
      "image_url": "http://www.dhresource.com/600x600/f3/albu/bw/j/05/1de49c74-7833-4fac-b033-390efdae528f.jpg",
      "manufacturer": null,
      "material": null,
      "merchant": {
        "canonical_id": "mer_01kkjrqqj8jm7wa08d9ktrrj2w",
        "canonical_name": "DHGate",
        "id": 139518,
        "links": {
          "canonical": "https://api.affiliate.com/v1/merchants/mer_01kkjrqqj8jm7wa08d9ktrrj2w?extended=1",
          "view": "https://api.affiliate.com/v1/merchants/nmer_01khfn6wf9jtccwrby7jfs8j5s?extended=1"
        },
        "logo_url": "https://img.affiliate.com/logos/canonical_merchants/01kkjrqqj8jm7wa08d9ktrrj2w/logo.png",
        "name": "DHGate",
        "object_id": "nmer_01khfn6wf9jtccwrby7jfs8j5s",
        "origin_id": "12108",
        "origin_name": "DHgate",
        "slug": "nmer_7jfs8j5s"
      },
      "model": null,
      "mpn": null,
      "name": "Designer Shoes Women's Running Shoes Comfortable Running Shoes Athletic Shoes Sneakers Running Shoes Couples' Shoes",
      "network": {
        "canonical_id": "net_01kkgbymywvbf5qjdcdwchxdhm",
        "icon_url": "https://img.affiliate.com/logos/groups/10020/64x64.png",
        "id": 335,
        "links": {
          "canonical": "https://api.affiliate.com/v1/networks/net_01kkgbymywvbf5qjdcdwchxdhm?extended=1",
          "view": "https://api.affiliate.com/v1/networks/rnet_01kkgbyq82ve56ywbmhm7pn95t?extended=1"
        },
        "logo_url": "https://img.affiliate.com/logos/groups/10020/64x64.png",
        "name": "Impact",
        "object_id": "rnet_01kkgbyq82ve56ywbmhm7pn95t",
        "region": "US",
        "slug": "rnet_hm7pn95t"
      },
      "on_sale": false,
      "regular_price": 45.72,
      "sale_discount": 0,
      "seller_party": "unknown",
      "size": "US11=EU42=Women's",
      "sku": "1545620071995482208",
      "stock_quantity": null,
      "tags": null,
      "updated_at": "2026-12-27 07:29:56",
      "urls": {
        "affiliate": null,
        "direct": "https://www.dhgate.com/product/designer-shoes-women-s-running-shoes-comfortable/1118791502.html",
        "outclick": null,
        "shopnomix": null
      }
    }
  ],
  "links": {
    "first": "https://api.affiliate.com/v1/products?page=1",
    "next": "https://api.affiliate.com/v1/products?page=2",
    "prev": null,
    "self": "https://api.affiliate.com/v1/products"
  },
  "meta": {
    "after": null,
    "current_page": 1,
    "fields": [
      "id"
    ],
    "from": 1,
    "last_page": 1000,
    "per_page": 10,
    "sort_by": "relevance",
    "sort_order": "desc",
    "to": 10,
    "total": 10000
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data[].id` | Unique product identifier assigned by the platform as a string of digits. |
| `data[].name` | Full product title as listed by the source merchant. |
| `data[].final_price` | Current selling price of the item as a float in the currency specified by `data[].currency`. |
| `data[].regular_price` | Original undiscounted price of the item as a float. |
| `data[].direct_url` | Direct URL linking to the original product listing on the merchant's website. |
| `data[].commission_url` | Affiliate tracking URL containing template placeholders when configured, or null if no template exists. |
| `data[].merchant.name` | Display name of the merchant selling the product. |
| `data[].network.name` | Name of the affiliate network providing the product feed, such as Impact or CJ. |
| `data[].identifiers.sku` | Stock keeping unit identifier provided by the merchant, or null if not supplied. |
| `meta.current_page` | Current page number returned in the paginated response. |

### Notes

- You can search using either `keyword`, an array of `search` filter conditions, or a structured `query` rule builder; these input modes are mutually exclusive.
- Page size is configured via `per_page` (between 1 and 50), and pagination past 10,000 items requires using the cursor returned in `meta.after`.
- Affiliate tracking links in `commission_url` and `urls.affiliate` return `null` unless the querying account has an active link template configured for that network.
- To resolve or inspect affiliate merchant and network IDs returned in product objects, use [affiliate/merchants-get](merchants-get.md) or [affiliate/networks-get](networks-get.md).
- Data comes from Affiliate.com and is returned as the source publishes it.

### Pricing

$0.05 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/affiliate/products-search.json`](../../../catalog/models/affiliate/products-search.json) · Store page: https://www.sandbase.ai/model/affiliate/products-search
