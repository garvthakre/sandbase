# Ravenol Shop Search Products API: pricing, parameters and code examples

`ravenol-shop-de/search-products` · data API · Ravenol Shop · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ravenol-shop.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ravenol-shop-de%2Fsearch-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find a RAVENOL product by name, oil type, viscosity (`5W-30`) or specification and get its detail URL / article_id for get_product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ravenol-shop-de%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ravenol-shop-de%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ravenol-shop-de/search-products", "query": "5W-30"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ravenol-shop-de/search-products', {'query': '5W-30'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ravenol-shop-de/search-products", {
  "query": "5W-30"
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
	result, err := c.Run(ctx, "ravenol-shop-de/search-products", sandbase.Params{
		"query": "5W-30",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ravenol-shop-de/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page. Default 1.  |
| `query` | string | yes | Search text (German product names, viscosities like `5W-30`, specifications, ordernumbers of default variants). Not blank.  |
| `per_page` | number |  | Hits per page (Doofinder `rpp`), 1-100. Default 20.  |

## Details

This API performs full-text product searches across the Ravenol catalog, returning titles, gross EUR prices, availability, manufacturer part numbers, and approval specifications. It requires a non-empty search query and accepts optional pagination parameters.

### Use cases

- Find engine oils that match specific viscosity grades like 5W-30 or 0W-20.
- Look up Ravenol lubricants certified under manufacturer specifications such as BMW Longlife-04 or VW 504 00.
- Retrieve base product identifiers and detail page URLs to feed into downstream product lookup workflows.
- Search for specific base order numbers to check current stock status and baseline retail pricing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ravenol-shop-de/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "5W-30"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page. Default 1. |
| `per_page` | number | No | Hits per page (Doofinder `rpp`), 1-100. Default 20. |
| `query` | string | Yes | Search text (German product names, viscosities like `5W-30`, specifications, ordernumbers of default variants). Not blank. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "next_page": 2,
  "observed_at_ms": 1798474273401,
  "page": 1,
  "per_page": 20,
  "products": [
    {
      "approvals": "Spezifikationen: ACEA C3 API SN Freigaben: MB 229.51 (MB-Freigabe 229.51) VW 504 00 VW 507 00 BMW Longlife-04 Porsche C30 Praxisbewährt und erprobt in Aggreg...",
      "article_id": 579,
      "availability": "in stock",
      "best_price": 66.95,
      "brand": "RAVENOL",
      "categories": [
        "PKW > Motoröl > Alle"
      ],
      "currency": "EUR",
      "description": "RAVENOL SMP SAE 5W-30 ist ein Mid SAPS  Motorenöl mit CleanSynto® Technologie für PKW Benzin- und Dieselmotoren mit und ohne Turboaufladung und Direkteinspri...",
      "gtin": "4014835857049",
      "image_url": "https://www.ravenol-shop.de/media/image/a4/01/83/1111126-005-Motoroel-SMP-5w30-synthetisch-Mid-SAPS_600x600.jpg",
      "mpn": "1111126-005-01-999",
      "ordernumber": "1111126-005",
      "price": 66.95,
      "title": "RAVENOL SMP SAE 5W-30",
      "url": "https://www.ravenol-shop.de/motoroel/5w-30/ravenol-smp-5w30-vw-bmw"
    }
  ],
  "query": "5W-30",
  "total": 48
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | The total number of products matching the search query across all pages. |
| `next_page` | The 1-based index of the subsequent results page, or null if on the last page. |
| `products[].article_id` | The numeric Shopware identifier for the article. |
| `products[].title` | The full product name and grade description. |
| `products[].price` | The gross retail price formatted as a floating-point number in the specified currency. |
| `products[].currency` | The three-letter ISO currency code for the product pricing, such as EUR. |
| `products[].availability` | The stock status string, such as 'in stock'. |
| `products[].ordernumber` | The base product SKU representing the default packaging variant. |
| `products[].approvals` | A raw text string listing manufacturer approvals, specifications (e.g., ACEA, API), and OEM recommendations. |
| `products[].categories[]` | Breadcrumb path string defining the store hierarchy for the product. |

### Notes

- Results represent only the default package variant for each product; use [ravenol-shop-de/get-product](get-product.md) with the `article_id` to access all available pack sizes and variant SKUs.
- Search queries must be non-empty strings and work best with German product names, viscosity codes (like `5W-30`), or OEM specifications.
- Pagination is controlled using 1-based `page` and `per_page` (1 to 100), with the total available hits reflected in the `total` field.
- Data comes from Ravenol Shop and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ravenol-shop-de/search-products.json`](../../../catalog/models/ravenol-shop-de/search-products.json) · Store page: https://www.sandbase.ai/model/ravenol-shop-de/search-products
