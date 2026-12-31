# Steel City Collectibles Product Details API: pricing, parameters and code examples

`steelcitycollectibles/get-product` · data API · Steel City Collectibles · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/steel-city-collectibles.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=steelcitycollectibles%2Fget-product#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_products, list_category or list_group_breaks with a result's `slug`, or when the user pastes a www.steelcitycollectibles.com/i/...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=steelcitycollectibles%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=steelcitycollectibles%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "steelcitycollectibles/get-product", "slug": "2026-leaf-spectacular-baseball-hobby-box"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('steelcitycollectibles/get-product', {'slug': '2026-leaf-spectacular-baseball-hobby-box'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("steelcitycollectibles/get-product", {
  "slug": "2026-leaf-spectacular-baseball-hobby-box"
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
	result, err := c.Run(ctx, "steelcitycollectibles/get-product", sandbase.Params{
		"slug": "2026-leaf-spectacular-baseball-hobby-box",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/steelcitycollectibles/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A www.steelcitycollectibles.com/i/{slug} product URL. Mutually exclusive with `slug`.  |
| `slug` | string |  | Product slug: the path segment after /i/ (products[].slug from a listing). Pattern: ^[a-z0-9][a-z0-9._-]*$.  |

## Details

Returns complete product details for an item listed on Steel City Collectibles, including pricing, inventory counts, release dates, configurations, and product image URLs. It requires either a product slug identifier or the full product page URL as input.

### Use cases

- Retrieve pricing, release dates, and configuration details for a specific trading card box.
- Verify online and retail store inventory availability for an item found via search.
- Display detailed product galleries and marketing images on an e-commerce storefront.
- Extract structured metadata such as sport, card type, brand, and year for catalog mapping.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/steelcitycollectibles/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "2026-leaf-spectacular-baseball-hobby-box"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | Product slug: the path segment after /i/ (products[].slug from a listing). Pattern: ^[a-z0-9][a-z0-9._-]*$. |
| `url` | string | No | A www.steelcitycollectibles.com/i/{slug} product URL. Mutually exclusive with `slug`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attributes": [
    {
      "key": "discountBlackList",
      "value": "1"
    }
  ],
  "availability": "preorder",
  "availability_note": null,
  "availability_status": "Preorder",
  "available": 2,
  "available_at_retail": 0,
  "available_to_ship": 2,
  "brands": [
    {
      "id": 3606,
      "name": "Leaf Spectacular Baseball"
    }
  ],
  "breadcrumb": [
    {
      "name": "Baseball Cards",
      "url": "https://www.steelcitycollectibles.com/c/baseball-cards"
    }
  ],
  "break_date": null,
  "break_eligible": false,
  "breaker": null,
  "card_images": [
    "https://www.steelcitycollectibles.com/storage/img/uploads/cards/large/6abad2f44605f2-38807671.png"
  ],
  "card_type": "hobby",
  "categories": [
    {
      "id": 1,
      "name": "Baseball Cards",
      "slug": "baseball-cards"
    }
  ],
  "checklist": null,
  "configuration": "box",
  "configuration_html": "<p><strong>Configuration</strong>:</p>\n<ul>\n<li>7 cards per box.</li>\n</ul>\n<p>Look for 6 premium cards and 1 Base card per box on average.</p>\n<p><strong>Ca...",
  "country_of_origin": "US",
  "description_html": "<p>After a grand slam debut in 2025, Leaf Spectacular Baseball is back for 2026 and taking the product to another level!</p>\n<p>Look for an impressive lineup...",
  "domestic_only": false,
  "id": 444681,
  "images": [
    "https://www.steelcitycollectibles.com/storage/img/uploads/products/large/26L-Spectacular-BB-SS-page-00013935527.jpg"
  ],
  "in_stock": true,
  "is_group_break": false,
  "list_price": null,
  "live_break_only": false,
  "observed_at_ms": 1798477544952,
  "on_sale": false,
  "partial": false,
  "presale": true,
  "price": 779.95,
  "regular_price": 779.95,
  "release_date": "2027-01-06",
  "reward_redemption_only": false,
  "sale_price": null,
  "sku": "525815",
  "slug": "2026-leaf-spectacular-baseball-hobby-box",
  "sport": "baseball",
  "title": "2026 Leaf Spectacular Baseball Hobby Box"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique integer identifier for the product. |
| `price` | Current listing price of the item in USD. |
| `available_to_ship` | Number of units currently available in stock to ship. |
| `available_at_retail` | Number of units currently available for in-store purchase. |
| `availability_status` | Text description of the item's current sales state, such as Preorder or In Stock. |
| `release_date` | Scheduled product release date formatted as YYYY-MM-DD, or null if unannounced. |
| `images[]` | URLs pointing to full-size product packaging and promotional images. |
| `card_images[]` | URLs pointing to card gallery preview images. |
| `weight.value` | Numeric package weight corresponding to weight.unit. |
| `partial` | Boolean flag indicating whether the item is an out-of-stock page lacking a full product record. |

### Notes

- Provide either `slug` or `url`; the two request parameters are mutually exclusive.
- Out-of-stock product pages return `partial: true` with limited metadata instead of full product entity records.
- Slugs can be obtained by searching items via [steelcitycollectibles/search-products](search-products.md) or browsing categories using [steelcitycollectibles/list-category](list-category.md).
- Data comes from Steel City Collectibles and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/steelcitycollectibles/get-product.json`](../../../catalog/models/steelcitycollectibles/get-product.json) · Store page: https://www.sandbase.ai/model/steelcitycollectibles/get-product
