# LEGO.com Product API: pricing, parameters and code examples

`lego/product` · data API · LEGO.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lego-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lego%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Detail for a product found through search, suggest or list_category, or a pasted lego.com product URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lego%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lego%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lego/product", "slug": "millennium-falcon-75375"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lego/product', {'slug': 'millennium-falcon-75375'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lego/product", {
  "slug": "millennium-falcon-75375"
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
	result, err := c.Run(ctx, "lego/product", sandbase.Params{
		"slug": "millennium-falcon-75375",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lego/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A lego.com product URL (/<locale>/product/<slug>); its locale segment sets locale unless locale is given.  |
| `slug` | string |  | Product slug, e.g. millennium-falcon-75192. Pattern: ^[a-z0-9][a-z0-9-]*$.  |
| `locale` | string |  | Storefront locale sent as the x-locale header (language-REGION, e.g. en-US, en-GB, de-DE, fr-CA). Selects currency, price, availability and the regional SKU. Verified live: en-US and en-GB. Pattern:…  |
| `product_code` | string |  | LEGO set number, e.g. 75192; resolved to a slug through search (one extra request). Pattern: ^[0-9]{3,10}$.  |

## Details

Returns detailed product information for a single LEGO set, including pricing, stock availability, piece count, age ratings, and images for a specific regional storefront. It requires either a product slug, a numerical set code, or a LEGO.com product URL, with an optional locale parameter to determine currency and inventory.

### Use cases

- Displaying complete set specifications such as piece count, dimensions, and age ratings on a product detail page.
- Checking localized retail pricing and current online stock availability for a specific country.
- Extracting variant SKU identifiers to query local inventory via [lego/find-stores](find-stores.md).
- Resolving a product URL or set number to retrieve the set code needed for [lego/reviews](reviews.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lego/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "millennium-falcon-75375"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Storefront locale sent as the x-locale header (language-REGION, e.g. en-US, en-GB, de-DE, fr-CA). Selects currency, price, availability and the regional SKU. Verified live: en-US and en-GB. Pattern: ^[a-zA-Z]{2}-[a-zA-Z]{2}$. |
| `product_code` | string | No | LEGO set number, e.g. 75192; resolved to a slug through search (one extra request). Pattern: ^[0-9]{3,10}$. |
| `slug` | string | No | Product slug, e.g. millennium-falcon-75192. Pattern: ^[a-z0-9][a-z0-9-]*$. |
| `url` | string | No | A lego.com product URL (/<locale>/product/<slug>); its locale segment sets locale unless locale is given. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand_category": {
    "key": "starwars",
    "name": "Star Wars™",
    "url": "/en-us/themes/star-wars"
  },
  "categories": [
    {
      "key": "starwars",
      "name": "Star Wars™",
      "url": "/en-us/themes/star-wars"
    }
  ],
  "color_variants": [],
  "features_html": "<p>The classic Star Wars™ saga continues in your living room with this collectible LEGO® Star Wars Millennium Falcon build-and-display starship model (75375)...",
  "id": "70dbbc24-80ae-4e1f-8fc3-8ed242775534",
  "image": "https://www.lego.com/cdn/cs/set/assets/bltea91c53f2609bfa5/75375.png",
  "images": [
    "https://www.lego.com/cdn/cs/set/assets/bltea91c53f2609bfa5/75375.png"
  ],
  "kind": "SingleVariantProduct",
  "locale": "en-US",
  "meta_description": "Collectible LEGO® Star Wars™ vehicle set for adults",
  "meta_title": "Millennium Falcon™ 75375 | Star Wars™ | Buy online at the Official LEGO® Shop US",
  "name": "Millennium Falcon™",
  "next_stock_drop_date": null,
  "observed_at_ms": 1798477371264,
  "product_code": "75375",
  "slug": "millennium-falcon-75375",
  "url": "https://www.lego.com/en-us/product/millennium-falcon-75375",
  "variants": [
    {
      "age_range": "18+",
      "availability_status": "E_AVAILABLE",
      "availability_text": "Available now",
      "can_add_to_bag": true,
      "dimensions": {
        "depth": null,
        "height": null,
        "width": null
      },
      "flags": [],
      "headline": "Collectible LEGO® Star Wars™ vehicle set for adults",
      "id": "6470424",
      "insiders_points": {
        "multiplier": 1,
        "total": 552,
        "unit": 552
      },
      "is_new": false,
      "list_price": {
        "cents": 8499,
        "currency": null,
        "formatted": "$84.99"
      },
      "max_order_quantity": 5,
      "minifigure_count": null,
      "on_sale": false,
      "piece_count": 921,
      "previous_full_price_date": null,
      "price": {
        "cents": 8499,
        "currency": "USD",
        "formatted": "$84.99"
      },
      "rating": 4.6,
      "sale_percentage": 0,
      "sku": "6470424",
      "vip_early_access": null
    }
  ],
  "video_count": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_code` | The official numerical LEGO set number as a string. |
| `variants[].sku` | Unique inventory identifier for the regional variant. |
| `variants[].price.cents` | Current purchase price expressed in minor currency units (e.g., cents). |
| `variants[].price.currency` | Three-letter ISO currency code associated with the localized price. |
| `variants[].availability_status` | Inventory status code indicating item availability (e.g., E_AVAILABLE). |
| `variants[].piece_count` | Total count of LEGO bricks and elements included in the set. |
| `variants[].insiders_points.total` | Number of LEGO Insiders loyalty points awarded on purchase. |
| `images[]` | Direct URLs to official product photography and promotional images. |
| `features_html` | HTML-formatted marketing and descriptive feature copy for the set. |

### Notes

- Requests can identify sets using `slug`, `product_code`, or `url`; using `product_code` requires an extra search resolution lookup internally.
- When providing `url`, the regional locale is extracted from the URL path unless explicitly overridden by the `locale` parameter.
- The `variants[].sku` value can be passed to [lego/find-stores](find-stores.md) to verify local store availability, while `product_code` can be used with [lego/reviews](reviews.md).
- Data comes from LEGO.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lego/product.json`](../../../catalog/models/lego/product.json) · Store page: https://www.sandbase.ai/model/lego/product
