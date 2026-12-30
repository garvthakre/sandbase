# Thorlabs Product API: pricing, parameters and code examples

`thorlabs/product` · data API · Thorlabs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/thorlabs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=thorlabs%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get Thorlabs product specifications, regional warehouse inventory, CAD files, and compliance data using a part number or product page URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=thorlabs%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=thorlabs%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "thorlabs/product", "part_number": "GN05/M"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('thorlabs/product', {'part_number': 'GN05/M'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("thorlabs/product", {
  "part_number": "GN05/M"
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
	result, err := c.Run(ctx, "thorlabs/product", sandbase.Params{
		"part_number": "GN05/M",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/thorlabs/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted product page URL, e.g. https://www.thorlabs.com/item/gn05_m. Use instead of part_number.  |
| `currency` | string |  | Currency.  |
| `part_number` | string |  | Thorlabs part number, e.g. KM100 or GN05/M (GN05_M is accepted too). Pattern: ^[A-Za-z0-9][A-Za-z0-9/_.+-]{0,60}$.  |

## Details

This API retrieves full catalog details for a single Thorlabs product, including inventory levels across regional warehouses, currency-specific pricing, technical assets, and compliance metadata. Requests require either a Thorlabs part number (such as KM100 or GN05/M) or a direct product page URL, with an optional currency code. If a requested part is discontinued, the endpoint resolves and returns the direct replacement item identified in the response.

### Use cases

- Check real-time stock levels and backorder quantities across regional Thorlabs fulfillment centers.
- Download CAD drawings, SolidWorks models, and technical documentation for engineering design workflows.
- Verify compliance classifications such as RoHS status, REACH SVHC declarations, ECCN, and UNSPSC codes.
- Find the imperial or metric equivalent of an existing Thorlabs mechanical component using the alternative part number.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/thorlabs/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"part_number": "GN05/M"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `currency` | string | No | Currency. |
| `part_number` | string | No | Thorlabs part number, e.g. KM100 or GN05/M (GN05_M is accepted too). Pattern: ^[A-Za-z0-9][A-Za-z0-9/_.+-]{0,60}$. |
| `url` | string | No | A pasted product page URL, e.g. https://www.thorlabs.com/item/gn05_m. Use instead of part_number. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "alt_part_number": "GN05",
  "assets": [
    {
      "group": "CAD PDF",
      "name": "GN05_M-E0W.pdf",
      "url": "https://media.thorlabs.com/globalassets/items/g/gn/gn0/gn05_m/gn05_m-e0w.pdf?v=0116114529"
    }
  ],
  "availability": {
    "in_stock": true,
    "inventories": [
      {
        "backorder_quantity": 23,
        "fulfillment_center_id": "548320d8-7675-4ecf-b8e2-ba370da5bbf0",
        "in_stock_quantity": 7,
        "reserved_quantity": 0,
        "warehouse": "IND - INR"
      }
    ],
    "is_active": true,
    "is_available": true,
    "is_buyable": true
  },
  "breadcrumb": [
    {
      "name": "Goniometric Stages",
      "url": "https://www.thorlabs.com/goniometric-stages"
    }
  ],
  "compliance": [
    {
      "category": "eCl@ss",
      "value": "32039090"
    }
  ],
  "discontinued_date": null,
  "eccn": "EAR99",
  "eclass": "32039090",
  "family": {
    "name": "Goniometric Stages",
    "url": "https://www.thorlabs.com/goniometric-stages"
  },
  "has_variations": false,
  "images": [
    "https://thin01mstroc282prod.dxcloud.episerver.net/globalassets/items/g/gn/gn0/gn05_m/6659.webp?v=1115105938&v=2025-11-15-22-59-38"
  ],
  "is_configurable": false,
  "item_status": "Active",
  "lead_time": "Today",
  "lead_times": {
    "BRL": "None",
    "CNY": "Today",
    "EUR": "Today",
    "GBP": "Today",
    "INR": "Today",
    "JPY": "7-10 Days",
    "SEK": "Today",
    "USD": "Today"
  },
  "max_quantity": 0,
  "measure_unit": "Each",
  "min_quantity": 1,
  "name": "Small Goniometer with 12.7 mm Distance to Point of Rotation, ±15º, Metric",
  "observed_at_ms": 1798477453946,
  "origin_country": "USA",
  "part_number": "GN05/M",
  "price": {
    "amount": 179.2,
    "currency": "USD",
    "discount_percent": 0,
    "formatted": "$179.20",
    "list_amount": 179.2,
    "tier_prices": [
      {
        "amount": 179.2,
        "quantity": 1
      }
    ]
  },
  "product_id": "c8a04519-babc-46a6-a529-52881a872a5a",
  "released_date": "2002-09-19T00:00:00Z",
  "requested_part_number": "GN05/M",
  "resolved_from": null,
  "seo": {
    "keywords": "gonimeters,gonimeter,rotation,stackable,manual,goniometer stage,manual stage,rotation stage,goniometer stage,goniometer,small platform goniometer,large platf...",
    "meta_description": null,
    "title": "Small Goniometer with 12.7 mm Distance to Point of Rotation, ±15º, Metric"
  },
  "slug": "GN05_M",
  "status_description": null,
  "threading_type": "Metric",
  "unspsc": "41111600",
  "url": "https://www.thorlabs.com/item/gn05_m",
  "variations": [],
  "warranty": "Lifetime Warranty.",
  "weight": {
    "unit": "pounds",
    "value": 0.0668
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `part_number` | The official Thorlabs catalog part number for the returned item. |
| `alt_part_number` | The identifier for the complementary imperial or metric twin component, if applicable. |
| `resolved_from` | The original discontinued part number requested, populated only when the endpoint automatically redirects to a replacement part. |
| `availability.inventories[].warehouse` | The regional fulfillment center code and corresponding local currency designation. |
| `availability.inventories[].in_stock_quantity` | The current unit count immediately available to ship from the specific fulfillment center. |
| `price.amount` | The numerical unit price in the requested or default currency. |
| `assets[].url` | A direct download link to media files such as CAD PDFs, DXF vector files, and SolidWorks models. |
| `compliance[].value` | The regulatory status or standard classification code, such as 'Compliant' for RoHS or 'SVHC Free' for REACH. |
| `lead_times` | Estimated shipping windows mapped across supported currencies like USD, EUR, GBP, and JPY. |
| `weight.value` | The physical shipping weight of the item measured in the unit specified by weight.unit (typically pounds). |

### Notes

- You must pass either `part_number` (which accepts slashes or underscores, such as GN05/M or GN05_M) or a full Thorlabs product `url`, but not both.
- Discontinued part numbers automatically resolve to the manufacturer's suggested replacement, noting the queried identifier in the `resolved_from` field.
- To discover part numbers by keyword or browse entire product groups, use thorlabs/search or [thorlabs/family](family.md).
- Data comes from Thorlabs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/thorlabs/product.json`](../../../catalog/models/thorlabs/product.json) · Store page: https://www.sandbase.ai/model/thorlabs/product
