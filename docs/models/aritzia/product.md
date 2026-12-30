# Aritzia US Product API: pricing, parameters and code examples

`aritzia/product` · data API · Aritzia US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/aritzia-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aritzia%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get Aritzia product specifications, fit details, media assets, colorways, and variant availability by submitting a product URL or master product ID.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aritzia%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aritzia%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aritzia/product", "master_id": "131184"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aritzia/product', {'master_id': '131184'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aritzia/product", {
  "master_id": "131184"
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
	result, err := c.Run(ctx, "aritzia/product", sandbase.Params{
		"master_id": "131184",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aritzia/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | aritzia.com product URL (/us/en/product/{slug}/{master_id}.html, optionally ?color=).  |
| `color` | string |  | Color id to select (colors[].id, or ?color= in a URL), e.g. 34249 or 1274_1. Default: the product's default color. Pattern: ^[0-9][0-9A-Za-z_]{0,15}$.  |
| `country` | string |  | Country.  |
| `language` | string |  | Language.  |
| `master_id` | string |  | Numeric master product id, e.g. 131184. Pattern: ^[0-9]{4,9}$.  |

## Details

This API retrieves complete product details for an item listed on Aritzia's US store, including metadata, descriptions, fit details, colorways, media assets, and per-variant orderability. Requests require either a numeric master product ID or a standard aritzia.com product URL. You can optionally provide a color ID to filter image sets and variants to a specific colorway.

### Use cases

- Monitor real-time inventory and orderability for specific size and color variants.
- Track price drops across current and list price ranges for specific items.
- Import product catalog data including descriptions, fit, fabric, and sizing tables.
- Collect high-resolution product media including photography, swatch assets, and video clips.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aritzia/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"master_id": "131184"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `color` | string | No | Color id to select (colors[].id, or ?color= in a URL), e.g. 34249 or 1274_1. Default: the product's default color. Pattern: ^[0-9][0-9A-Za-z_]{0,15}$. |
| `country` | string | No | Country. |
| `language` | string | No | Language. |
| `master_id` | string | No | Numeric master product id, e.g. 131184. Pattern: ^[0-9]{4,9}$. |
| `url` | string | No | aritzia.com product URL (/us/en/product/{slug}/{master_id}.html, optionally ?color=). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "availability": "InStock",
  "brand": "Aritzia",
  "color_count": 29,
  "colors": [
    {
      "id": "1274",
      "images": [
        "https://assets.aritzia.com/image/upload/q_auto,f_auto,dpr_auto,w_1920/f26_a08_131184_1274_on_a"
      ],
      "model": {
        "height": "5'9.5\"/176cm",
        "size": "4"
      },
      "name": "BLACK",
      "on_sale": true,
      "swatch_url": "https://assets.aritzia.com/image/upload/q_auto,f_auto,dpr_auto,w_1920/f26_a08_131184_1274_sw",
      "video_url": "https://assets.aritzia.com/video/upload/s26_a08_131184_10230_on_v.mp4"
    }
  ],
  "country": "US",
  "currency": "USD",
  "default_color_id": "1274",
  "description_html": "<p>This is a lined maxi halter dress with a slim fit and bias cut. It's cut from Refine Shine&trade; &mdash; drapey Japanese double-faced satin with a silky-...",
  "details_html": null,
  "display_name": "Refine Shine™ Audience Maxi Halter Dress",
  "fabric": "Refine Shine™",
  "features_html": null,
  "fit": "Fit: Slim — Streamlined to fit close to the body",
  "is_back_in": false,
  "is_new": false,
  "language": "en",
  "length": "Maxi",
  "master_id": "131184",
  "name": "REFINE SHINE™ AUDIENCE MAXI HALTER DRESS",
  "neckline": "Cowlneck",
  "observed_at_ms": 1798477520253,
  "orderable": true,
  "orderable_variant_count": 139,
  "price": {
    "current_max": 158,
    "current_min": 62.99,
    "list_max": 158,
    "list_min": 158,
    "on_sale": true
  },
  "primary_category": "dresses",
  "rating": {
    "average": 4.5,
    "review_count": 48
  },
  "related_html": [],
  "selected_color_id": null,
  "size_fit_notes": [],
  "sizes": [
    {
      "id": "70",
      "name": "00"
    }
  ],
  "sleeve": "Sleeveless",
  "sold_out": false,
  "style": "Dress",
  "url": "https://www.aritzia.com/us/en/product/refine-shine%E2%84%A2-audience-maxi-halter-dress/131184.html?color=1274",
  "variant_count": 246,
  "variants": [
    {
      "color_id": "1274",
      "inventory_message": "Ships Feb 5, 2027",
      "list_price": 158,
      "on_sale": true,
      "orderable": true,
      "price": 126.4,
      "product_id": "131184009",
      "size": "00",
      "size_id": "70",
      "special_order": true
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `master_id` | The numeric identifier representing the parent product. |
| `price.current_min` | The lowest active price available across all variants in USD. |
| `price.list_max` | The highest standard list price before discounts across all variants in USD. |
| `colors[].images[]` | List of high-resolution image URLs showing the product in this specific color. |
| `colors[].model.height` | The height of the model wearing this colorway, formatted in feet/inches and centimeters. |
| `rating.average` | The customer review score on a 5-point scale. |
| `variants[].product_id` | The specific item identifier for a unique color and size combination. |
| `variants[].orderable` | Boolean indicator showing if the individual variant is currently available for purchase. |
| `variants[].inventory_message` | The human-readable stock status or estimated shipping message for the variant. |

### Notes

- Identify products using either `master_id` (a 4-to-9 digit string) or a full aritzia.com URL matching `/us/en/product/{slug}/{master_id}.html`.
- Pass a `color` parameter to restrict returned variant data and media to a specific color ID.
- To discover `master_id` values from text queries or browse categories, use [aritzia/search](search.md).
- Data comes from Aritzia US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aritzia/product.json`](../../../catalog/models/aritzia/product.json) · Store page: https://www.sandbase.ai/model/aritzia/product
