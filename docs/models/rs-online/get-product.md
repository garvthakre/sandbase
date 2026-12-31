# RS Components products Item Details API: pricing, parameters and code examples

`rs-online/get-product` · data API · RS Components products · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rs-components-products.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rs-online%2Fget-product#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get specifications, datasheets, pricing tiers, and inventory schedules for an RS Components item using a stock number or product URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rs-online%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rs-online%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rs-online/get-product", "stock_number": "715-4081"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rs-online/get-product', {'stock_number': '715-4081'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rs-online/get-product", {
  "stock_number": "715-4081"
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
	result, err := c.Run(ctx, "rs-online/get-product", sandbase.Params{
		"stock_number": "715-4081",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rs-online/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted https://<country>.rs-online.com/web/p/<family>/<stock number> URL; the storefront comes from the host.  |
| `country` | string |  | RS storefront country (ISO code; UK is accepted for GB). Default GB. Prices, currency, stock and language follow the storefront.  |
| `stock_number` | string |  | RS stock number, e.g. 715-4081 or 7154081 (pack variants end in P).  |

## Details

This endpoint returns detailed product information for a single RS Components item, including manufacturer part numbers, category hierarchies, technical specifications, and downloadable datasheets. It also provides volume-based pricing tiers and real-time inventory schedules. Requests require either an RS stock number or a direct product URL, with an optional storefront country code.

### Use cases

- Checking real-time stock levels and scheduled warehouse delivery dates for procurement planning.
- Downloading technical datasheets and schematics for hardware design review.
- Analyzing volume-based unit pricing breaks and applicable tax rates for budget forecasting.
- Syncing manufacturer part numbers, pack sizes, and component attributes with an internal parts catalog.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rs-online/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"stock_number": "715-4081"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | RS storefront country (ISO code; UK is accepted for GB). Default GB. Prices, currency, stock and language follow the storefront. |
| `stock_number` | string | No | RS stock number, e.g. 715-4081 or 7154081 (pack variants end in P). |
| `url` | string | No | A pasted https://<country>.rs-online.com/web/p/<family>/<stock number> URL; the storefront comes from the host. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "article_type": "STANDARD_PACK",
  "brand": "Arduino",
  "category_path": [
    "Electronic Components, Power & Connectors"
  ],
  "country": "GB",
  "currency": "GBP",
  "documents": [
    {
      "title": "Arduino Uno Data Sheet",
      "type": "data_sheet",
      "url": "https://docs.rs-online.com/ab83/0900766b80e8ba21.pdf"
    }
  ],
  "id": "7154081",
  "image_url": "https://media.rs-online.com/t_medium/F7154081-01.jpg",
  "minimum_order_quantity": 1,
  "mpn": "A000066",
  "observed_at_ms": 1798477397933,
  "order_multiple": 1,
  "pack_size": 1,
  "price_breaks": [
    {
      "display_unit_price": "£20.73",
      "min_quantity": 1,
      "pack_price": 20.73,
      "unit_price": 20.73
    }
  ],
  "price_mode": "ARTICLE",
  "specifications": [
    {
      "name": "Product Type",
      "value": "Arduino"
    }
  ],
  "stock": {
    "available_quantity": 5904,
    "back_order_allowed": true,
    "first_delivery_at": "2026-12-30T08:00:00.000Z",
    "schedule": [
      {
        "date": "30 December 2026",
        "quantity": 5904
      }
    ],
    "status": "In Stock",
    "status_code": "IN_STOCK"
  },
  "stock_number": "715-4081",
  "tax_rate_percent": 20,
  "title": "Arduino UNO Rev 3",
  "unit": "Each",
  "url": "https://uk.rs-online.com/web/p/arduino/7154081"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `mpn` | Manufacturer Part Number assigned by the component brand. |
| `category_path[]` | Ordered list of hierarchical categories representing the taxonomy path of the product. |
| `price_breaks[].min_quantity` | Minimum unit threshold required to unlock the associated volume price. |
| `price_breaks[].unit_price` | Price per individual unit excluding tax for the given quantity tier. |
| `stock.available_quantity` | Total quantity of units currently in stock and available for immediate dispatch. |
| `stock.first_delivery_at` | Earliest estimated delivery timestamp represented in ISO 8601 format. |
| `stock.schedule[].quantity` | Number of units scheduled to arrive or be dispatched on the specified delivery date. |
| `documents[].url` | Direct URL to download the technical documentation file, typically a PDF. |
| `specifications[].name` | Name of the technical attribute or parameter. |
| `tax_rate_percent` | Applicable sales tax or VAT percentage for the chosen storefront country. |

### Notes

- You can query by either `stock_number` (with or without hyphens) or by passing a complete product `url`.
- The `country` parameter determines currency, pricing, localized stock levels, and language, defaulting to `GB`.
- To look up stock numbers and URLs from keyword or category queries, use [rs-online/search-products](search-products.md).
- Data comes from RS Components products and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rs-online/get-product.json`](../../../catalog/models/rs-online/get-product.json) · Store page: https://www.sandbase.ai/model/rs-online/get-product
