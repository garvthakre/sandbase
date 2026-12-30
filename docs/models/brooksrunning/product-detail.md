# Brooks Running Product Detail API: pricing, parameters and code examples

`brooksrunning/product-detail` · data API · Brooks Running · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/brooks-running.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=brooksrunning%2Fproduct-detail#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

One known pid (from search_products, browse_category, list_products or a brooksrunning.com PDP URL).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=brooksrunning%2Fproduct-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=brooksrunning%2Fproduct-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "brooksrunning/product-detail", "pid": "110493"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('brooksrunning/product-detail', {'pid': '110493'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("brooksrunning/product-detail", {
  "pid": "110493"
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
	result, err := c.Run(ctx, "brooksrunning/product-detail", sandbase.Params{
		"pid": "110493",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/brooksrunning/product-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `pid` | string |  | Brooks master product id (style number), six digits, e.g. 110493. It is the pid in the PDP URL /{slug}/{pid}.html. Pattern: ^[0-9]{6}$.  |
| `url` | string |  | A brooksrunning.com product page URL (/{locale}/.../{slug}/{pid}.html, optionally with dwvar_{pid}_color); alternative to pid. The locale prefix picks the market.  |
| `size` | string |  | Size value as the site lists it, e.g. 9.0 or 10.5 for shoes, S/M/L for apparel. Pattern: ^[A-Za-z0-9.]{1,6}$.  |
| `color` | string |  | Three-digit color code, e.g. 036 (dwvar_{pid}_color). Pattern: ^[0-9]{3}$.  |
| `width` | string |  | Width code, e.g. 1B, 1D, 2E, 4E (footwear only). Pattern: ^[0-9][A-Z]$.  |
| `market` | string |  | us: Sites-BrooksRunning-Site/en_US (USD, default); gb: Sites-BrooksRunningUK-Site/en_GB (GBP). Derived from the url when one is given.  |

## Details

This API retrieves detailed product information for a single item from the US or UK Brooks Running storefront using its style number or product URL. It returns pricing, descriptions, specifications, rating metrics, image links, and available variations such as colors, sizes, and widths. Supplying specific variation parameters enables checking exact stock status and order readiness for an individual SKU.

### Use cases

- Verify stock availability and order readiness for a specific shoe size and width.
- Display product specifications, features, and marketing copy on external product catalog pages.
- Monitor product pricing changes across the US and UK storefronts.
- Extract image galleries and colorway swatch URLs for visual comparison tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/brooksrunning/product-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"pid": "110493"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `color` | string | No | Three-digit color code, e.g. 036 (dwvar_{pid}_color). Pattern: ^[0-9]{3}$. |
| `market` | string | No | us: Sites-BrooksRunning-Site/en_US (USD, default); gb: Sites-BrooksRunningUK-Site/en_GB (GBP). Derived from the url when one is given. |
| `pid` | string | No | Brooks master product id (style number), six digits, e.g. 110493. It is the pid in the PDP URL /{slug}/{pid}.html. Pattern: ^[0-9]{6}$. |
| `size` | string | No | Size value as the site lists it, e.g. 9.0 or 10.5 for shoes, S/M/L for apparel. Pattern: ^[A-Za-z0-9.]{1,6}$. |
| `url` | string | No | A brooksrunning.com product page URL (/{locale}/.../{slug}/{pid}.html, optionally with dwvar_{pid}_color); alternative to pid. The locale prefix picks the market. |
| `width` | string | No | Width code, e.g. 1B, 1D, 2E, 4E (footwear only). Pattern: ^[0-9][A-Z]$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "availability": {
    "in_stock_date": null,
    "limited_stock": null,
    "messages": [],
    "stock_record": null
  },
  "available": true,
  "backorder": null,
  "badge": "New Color",
  "best_for": [
    "Road running"
  ],
  "colors": [
    {
      "code": "006",
      "label": "006 - FoggyDew/BlueNights/StormGrey",
      "name": "FoggyDew/BlueNights/StormGrey",
      "selectable": true,
      "selected": true,
      "swatch_url": "https://www.brooksrunning.com/dw/image/v2/BGPF_PRD/on/demandware.static/-/Sites-brooks-master-catalog/default/dwe909b507/original/110493/110493-006-l-ghost-1..."
    }
  ],
  "coming_soon": false,
  "description": "The Ghost 18 is perfect for beginner or experienced runners who want a reliable, comfortable shoe for daily use. Get in the zone faster on long runs, recover...",
  "features": [
    "Soft, balanced cushioning"
  ],
  "gender": "male",
  "images": [
    "https://www.brooksrunning.com/dw/image/v2/BGPF_PRD/on/demandware.static/-/Sites-brooks-master-catalog/default/dwe909b507/original/110493/110493-006-l-ghost-1..."
  ],
  "limited_edition_colors": [
    "322"
  ],
  "locale": "en_US",
  "low_stock_message": "",
  "market": "us",
  "max_order_quantity": 10,
  "member_exclusive": false,
  "min_order_quantity": 1,
  "name": "Ghost 18",
  "observed_at_ms": 1798477557874,
  "pid": "110493",
  "preorder": null,
  "price": {
    "currency": "USD",
    "discount_message": null,
    "formatted": "$150.00",
    "list": null,
    "sales": 150,
    "valid_until": "2027-01-04"
  },
  "product_type": "master",
  "purchase_limit_quantity": 10,
  "ready_to_order": false,
  "review_count": 556,
  "selection": {
    "color": "006",
    "color_name": "FoggyDew/BlueNights/StormGrey",
    "size": null,
    "width": "1D"
  },
  "selection_valid": true,
  "size_attribute": "size_Shoe",
  "sizes": [
    {
      "label": "7.0",
      "selectable": false,
      "selected": false,
      "value": "7.0"
    }
  ],
  "sold_out": false,
  "specs": [
    {
      "id": "spec_FeelUnderFootTitle",
      "name": "Cushion",
      "values": [
        "Balanced"
      ]
    }
  ],
  "star_rating": 4.5,
  "stock_level_text": null,
  "style": "Ghost",
  "sustainability": [
    {
      "label": "Recycled materials in the upper",
      "value": "55 %"
    }
  ],
  "url": "https://www.brooksrunning.com/en_us/mens/shoes/road-running-shoes/ghost-18/110493.html?dwvar_110493_color=006&dwvar_110493_width=1D&quantity=1",
  "variant_id": null,
  "widths": [
    {
      "label": "Narrow (1B)",
      "selectable": false,
      "selected": false,
      "value": "1B"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `pid` | The six-digit master product identifier or style number. |
| `ready_to_order` | Indicates whether the currently selected combination of color, size, and width is in stock and available for immediate purchase. |
| `price.sales` | Current selling price as a numeric value in the local currency. |
| `price.currency` | Three-letter ISO currency code for the market, such as USD or GBP. |
| `colors[].code` | Three-digit color code for the product variation. |
| `sizes[].value` | Size designation string, such as a shoe size number or apparel letter size. |
| `widths[].value` | Footwear width code, such as 1B for narrow, 1D for medium, or 2E for wide. |
| `specs[].values` | List of string details or technical explanations corresponding to a specific product specification. |
| `star_rating` | Average user review rating on a scale from 1.0 to 5.0. |
| `images[]` | Direct URLs to high-resolution product photography for the selected colorway. |

### Notes

- Products can be identified using a 6-digit style number via `pid` obtained from [brooksrunning/search-products](search-products.md) or by passing a complete brooksrunning.com PDP `url`.
- Set `market` to `us` for US dollars or `gb` for British pounds; if a `url` is provided, the market is extracted from the locale path.
- Checking inventory for a specific variant requires passing `color` (3-digit code), `size`, and `width` (for footwear) alongside the product identifier.
- Data comes from Brooks Running and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/brooksrunning/product-detail.json`](../../../catalog/models/brooksrunning/product-detail.json) · Store page: https://www.sandbase.ai/model/brooksrunning/product-detail
