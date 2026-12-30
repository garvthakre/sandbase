# Thorlabs Family API: pricing, parameters and code examples

`thorlabs/family` · data API · Thorlabs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/thorlabs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=thorlabs%2Ffamily#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After categories returns a child of kind 'family', or for any pasted thorlabs.com family page URL such as https://www.thorlabs.com/goniometric-stages.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=thorlabs%2Ffamily#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=thorlabs%2Ffamily#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "thorlabs/family", "slug": "goniometric-stages"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('thorlabs/family', {'slug': 'goniometric-stages'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("thorlabs/family", {
  "slug": "goniometric-stages"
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
	result, err := c.Run(ctx, "thorlabs/family", sandbase.Params{
		"slug": "goniometric-stages",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/thorlabs/family` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted thorlabs.com family page URL. Use instead of slug.  |
| `slug` | string |  | Family page slug, e.g. goniometric-stages. Pattern: ^/?[A-Za-z0-9][A-Za-z0-9._-]{0,200}$.  |
| `currency` | string |  | Price currency; the catalogue prices every part in these seven currencies.  |

## Details

This API retrieves metadata, navigational hierarchy, and hydrated part data for a Thorlabs product family page. It returns breadcrumbs, page tabs, subgroup groupings, and complete product variants including per-warehouse stock, lead times, and prices in the selected currency. Requests require either a family page slug or a full family page URL.

### Use cases

- Populating a catalog category page with all variant models, specifications, and availability across regional warehouses.
- Resolving family nodes into concrete part numbers after browsing categories via thorlabs/categories.
- Tracking localized inventory and estimated dispatch lead times for entire product lines.
- Extracting measurement system classifications (imperial or metric) across related hardware variants.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/thorlabs/family" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "goniometric-stages"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `currency` | string | No | Price currency; the catalogue prices every part in these seven currencies. |
| `slug` | string | No | Family page slug, e.g. goniometric-stages. Pattern: ^/?[A-Za-z0-9][A-Za-z0-9._-]{0,200}$. |
| `url` | string | No | A pasted thorlabs.com family page URL. Use instead of slug. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "breadcrumb": [
    {
      "name": "All Products",
      "url": "https://www.thorlabs.com/main-visual-navigation"
    }
  ],
  "bullets_html": "<ul class=\"Bulletstext MotioncontrolPurpleBullet\">\n<li>Pure Rotational Motion About a Fixed Point Above the Stage</li>\n<li>1° Graduation Marking on Side</li>...",
  "content_id": 286333,
  "currency": "USD",
  "family_page_id": 860,
  "meta_description": "A goniometer or goniometric stage is a device used to rotate an object precisely, within a small angular range, about a fixed point in space.",
  "name": "Goniometric Stages",
  "observed_at_ms": 1798477451432,
  "parent_url": "https://www.thorlabs.com/manual-stages",
  "part_count": 12,
  "products": [
    {
      "discontinued_date": null,
      "family_page_url": null,
      "image_url": "https://thin01mstroc282prod.dxcloud.episerver.net/globalassets/items/g/gn/gn0/gn05/6584.webp?v=1115105922&v=2025-11-15-22-59-22",
      "in_stock": true,
      "inventories": [
        {
          "backorder_quantity": 3,
          "in_stock_quantity": 0,
          "warehouse": "BRA - BRL"
        }
      ],
      "item_status": "Active",
      "lead_time": "In Stock Overseas",
      "name": "Small Goniometer with 1/2\" Distance to Point of Rotation, &#0177;15°",
      "part_number": "GN05",
      "price": {
        "amount": 179.2,
        "currency": "USD",
        "discount_percent": 0,
        "formatted": "¤179.20",
        "list_amount": 179.2,
        "tier_prices": [
          {
            "amount": 179.2,
            "quantity": 1
          }
        ]
      },
      "product_id": "071510d5-8c8e-43e0-877b-5898821757d3",
      "released_date": "2002-09-19T00:00:00Z",
      "slug": "GN05",
      "url": "https://www.thorlabs.com/item/gn05"
    }
  ],
  "related": [
    {
      "link_type": "Family Page",
      "name": "Motorized Goniometers",
      "url": "https://www.thorlabs.com/1--and-2-axis-motorized-goniometer-stages"
    }
  ],
  "slug": "goniometric-stages",
  "subgroups": [
    {
      "is_kit": false,
      "name": "Goniometers: Small Platform",
      "parts": [
        {
          "description": "Small Goniometer with 1/2\" Distance to Point of Rotation, &#0177;15°",
          "part_number": "GN05",
          "slug": "gn05",
          "system": "imperial",
          "url": "https://www.thorlabs.com/item/gn05"
        }
      ],
      "subgroup_id": 2459
    }
  ],
  "tabs": [
    {
      "name": "Overview",
      "tab_id": "4A3ADB96-ADF4-4CAB-AFD9-1AD11750F351"
    }
  ],
  "url": "https://www.thorlabs.com/goniometric-stages"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `part_count` | Total count of distinct part numbers listed across all subgroups on the family page. |
| `products[].part_number` | Alphanumeric catalog part number identifying the individual product. |
| `products[].lead_time` | Human-readable dispatch timeframe or availability state, such as 'Today' or 'In Stock Overseas'. |
| `products[].price.amount` | Numeric unit price for the part in the returned currency. |
| `products[].inventories[].warehouse` | Warehouse code and local currency designation for a regional storage facility. |
| `products[].inventories[].in_stock_quantity` | Physical count of units available for immediate fulfillment at the warehouse location. |
| `subgroups[].parts[].system` | Standard measurement system designation for the part, such as 'imperial' or 'metric'. |
| `tabs[].name` | Title of a content tab available on the family page, such as 'Overview' or 'Specs'. |

### Notes

- Provide either `slug` or `url`; when `url` is provided, the family identifier is parsed directly from the web address.
- The `currency` parameter expects standard three-letter currency codes supported by the catalogue (such as 'USD').
- Use [thorlabs/categories](categories.md) to discover family slugs, or use [thorlabs/product](product.md) to inspect individual parts in deeper detail.
- Data comes from Thorlabs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/thorlabs/family.json`](../../../catalog/models/thorlabs/family.json) · Store page: https://www.sandbase.ai/model/thorlabs/family
