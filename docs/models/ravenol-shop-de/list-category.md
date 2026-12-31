# Ravenol Shop Category Products API: pricing, parameters and code examples

`ravenol-shop-de/list-category` · data API · Ravenol Shop · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ravenol-shop.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ravenol-shop-de%2Flist-category#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List products, packaging options, and breadcrumb structures from ravenol-shop.de category pages using a category URL with optional pagination.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ravenol-shop-de%2Flist-category#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ravenol-shop-de%2Flist-category#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ravenol-shop-de/list-category", "url": "https://www.ravenol-shop.de/pkw/motoroel/sae-5w-30/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ravenol-shop-de/list-category', {'url': 'https://www.ravenol-shop.de/pkw/motoroel/sae-5w-30/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ravenol-shop-de/list-category", {
  "url": "https://www.ravenol-shop.de/pkw/motoroel/sae-5w-30/"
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
	result, err := c.Run(ctx, "ravenol-shop-de/list-category", sandbase.Params{
		"url": "https://www.ravenol-shop.de/pkw/motoroel/sae-5w-30/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ravenol-shop-de/list-category` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Category URL on ravenol-shop.de, e.g. https://www.ravenol-shop.de/pkw/motoroel/sae-5w-30/ (trailing slash optional).  |
| `page` | number |  | 1-based listing page. Default 1.  |
| `per_page` | number |  | Products per page: one of the shop's page sizes 15, 30, 45, 60. Default 15.  |

## Details

This API retrieves product listings from a specific category page on ravenol-shop.de. It takes a full category URL along with optional pagination parameters to return product cards, category metadata, and breadcrumb navigation. Each product entry contains identifiers, pricing starting points, packaging sizes, and product URLs.

### Use cases

- List all engine oils or fluids available within a specific viscosity or specification category.
- Monitor starting gross prices and base prices per liter across catalog categories.
- Map category hierarchy and breadcrumb structures for automotive fluid navigation menus.
- Discover product URLs within a category to queue for detailed variant lookups.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ravenol-shop-de/list-category" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.ravenol-shop.de/pkw/motoroel/sae-5w-30/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based listing page. Default 1. |
| `per_page` | number | No | Products per page: one of the shop's page sizes 15, 30, 45, 60. Default 15. |
| `url` | string | Yes | Category URL on ravenol-shop.de, e.g. https://www.ravenol-shop.de/pkw/motoroel/sae-5w-30/ (trailing slash optional). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "breadcrumb": [
    "PKW"
  ],
  "category_id": 79,
  "category_name": "SAE 5W-30",
  "count": 15,
  "next_page": 2,
  "observed_at_ms": 1798477397880,
  "page": 1,
  "per_page": 15,
  "products": [
    {
      "article_id": 49,
      "badges": [
        "USVO®-Technologie"
      ],
      "base_price": 19.9,
      "base_unit": "1 Liter",
      "currency": "EUR",
      "description": "Wahres Multitalent. Vollsynthetisches MidSAPS 5W30 Motorenöl für Benzin- und Dieselmotoren. Spezifikation ACEA C3, Freigaben von VW, MB, BMW, Porsche, Fiat etc.",
      "image_url": "https://www.ravenol-shop.de/media/image/aa/0e/3b/1111122-005-Motoroel-VMP-5w30-vollsynthetisch-Mid-SAPS_600x600.jpg",
      "ordernumber": "1111122-005",
      "pack_sizes": [
        "1 Liter"
      ],
      "price_from": 99.49,
      "title": "RAVENOL VMP SAE 5W-30",
      "unit_content": "5 Liter",
      "unit_text": "5 Liter (19,90 € * / 1 Liter)",
      "url": "https://www.ravenol-shop.de/motoroel/5w-30/ravenol-vmp-5w30-vw-bmw"
    }
  ],
  "total_pages": 2,
  "url": "https://www.ravenol-shop.de/pkw/motoroel/sae-5w-30/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category_id` | The internal numerical identifier for the requested category. |
| `breadcrumb[]` | Hierarchical category path elements leading to the current page. |
| `total_pages` | The total number of listing pages available for the given category and page size. |
| `products[].article_id` | The internal numeric identifier for the product article. |
| `products[].ordernumber` | The catalog order number or SKU for the default product variant. |
| `products[].price_from` | The lowest gross retail price available for the product in the specified currency. |
| `products[].base_price` | The calculated reference price per standardized unit, such as per 1 liter. |
| `products[].pack_sizes[]` | Available container size options for the product, such as '1 Liter' or '5 Liter'. |
| `products[].url` | The absolute URL pointing to the individual product's detail page. |

### Notes

- The `url` parameter accepts standard ravenol-shop.de category URLs, with or without a trailing slash.
- The `per_page` parameter only accepts the shop's fixed page sizes: 15, 30, 45, or 60.
- Product cards show minimum gross prices; use [ravenol-shop-de/get-product](get-product.md) with the product URL to retrieve complete pricing across all specific pack sizes.
- Data comes from Ravenol Shop and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ravenol-shop-de/list-category.json`](../../../catalog/models/ravenol-shop-de/list-category.json) · Store page: https://www.sandbase.ai/model/ravenol-shop-de/list-category
