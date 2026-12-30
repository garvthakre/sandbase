# DigiKey US Product API: pricing, parameters and code examples

`digikey/product` · data API · DigiKey US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/digikey-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=digikey%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a manufacturer part number, a DigiKey part number or a DigiKey product URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=digikey%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=digikey%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "digikey/product", "part_number": "ESP32-DEVKITC-32E"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('digikey/product', {'part_number': 'ESP32-DEVKITC-32E'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("digikey/product", {
  "part_number": "ESP32-DEVKITC-32E"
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
	result, err := c.Run(ctx, "digikey/product", sandbase.Params{
		"part_number": "ESP32-DEVKITC-32E",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/digikey/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | www.digikey.com product page, e.g. https://www.digikey.com/en/products/detail/raspberry-pi/SC0915/13624793  |
| `part_number` | string |  | Full manufacturer or DigiKey part number, ignoring case, e.g. ESP32-DEVKITC-32E or 296-9554-5-ND. Not a product name. Pass this or url.  |

## Details

This API returns stock availability, lead times, and quantity-based pricing for a single electronic component listed on DigiKey US. It accepts either an exact manufacturer part number, a DigiKey part number, or a direct DigiKey product URL as input. Ambiguous part numbers that match multiple manufacturers or incomplete identifiers are rejected.

### Use cases

- Retrieving tier-based volume pricing across different packaging types for BOM cost estimation.
- Checking live warehouse inventory and standard manufacturer lead times before ordering components.
- Fetching technical documentation links and detailed descriptions for a known part number.
- Monitoring backorder status and incoming inventory shipments for supply chain planning.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/digikey/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"part_number": "ESP32-DEVKITC-32E"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `part_number` | string | No | Full manufacturer or DigiKey part number, ignoring case, e.g. ESP32-DEVKITC-32E or 296-9554-5-ND. Not a product name. Pass this or url. |
| `url` | string | No | www.digikey.com product page, e.g. https://www.digikey.com/en/products/detail/raspberry-pi/SC0915/13624793 |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": [
    "Development Boards, Kits, Programmers"
  ],
  "currency": "USD",
  "datasheet_url": "https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/7183/1965_ESP32-DevKitC_GSG_Ver1.4_2017.pdf",
  "description": "ESP32-WROOM-32E 4MB FLASH",
  "detailed_description": "The ESP32-DEVKITC-32E transceiver evaluation board from Espressif Systems is a powerful development tool for wireless communication technologies. It supports...",
  "digikey_part_numbers": [
    "1965-ESP32-DEVKITC-32E-ND"
  ],
  "manufacturer": "Espressif Systems",
  "manufacturer_part_number": "ESP32-DEVKITC-32E",
  "marketplace_only": false,
  "notes": [
    "Tariff Status: Tariff may apply if shipping to the United States. Tariff costs are calculated and will be displayed in the shopping cart."
  ],
  "observed_at_ms": 1798477295240,
  "part_status": "Active",
  "pricing": [
    {
      "digikey_part_number": "1965-ESP32-DEVKITC-32E-ND",
      "max_order_quantity": null,
      "min_order_quantity": 1,
      "packaging": "Bulk",
      "price_breaks": [
        {
          "extended_price": 10,
          "quantity": 1,
          "unit_price": 10
        }
      ]
    }
  ],
  "product_id": "12091810",
  "stock": {
    "backorder_allowed": true,
    "incoming": [],
    "manufacturer_lead_time": "8 Weeks",
    "quantity": 631,
    "status": "In-Stock: 631"
  },
  "url": "https://www.digikey.com/en/products/detail/espressif-systems/ESP32-DEVKITC-32E/12091810"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `manufacturer_part_number` | The exact part number assigned to the component by the manufacturer. |
| `digikey_part_numbers[]` | A list of unique distributor SKU codes assigned to the product by DigiKey. |
| `datasheet_url` | Direct URL to the official product datasheet PDF hosted on DigiKey servers. |
| `stock.quantity` | The number of units immediately available in stock for dispatch. |
| `stock.manufacturer_lead_time` | Estimated factory lead time for new production runs when inventory is exhausted, formatted as a duration string. |
| `pricing[].packaging` | The packaging format for the given price tier, such as Bulk, Cut Tape, or Tape & Reel. |
| `pricing[].price_breaks[].quantity` | The minimum unit purchase threshold required to qualify for the corresponding unit price. |
| `pricing[].price_breaks[].unit_price` | The cost per single component at this quantity tier in USD. |
| `observed_at_ms` | Unix timestamp in milliseconds when the stock and pricing data was recorded. |

### Notes

- Requests require either a full `part_number` or a DigiKey product `url`; do not provide descriptive product names.
- If you only have general keywords or a product name, find the exact part number using [digikey/search](search.md) first.
- Incomplete part numbers or part numbers shared by multiple manufacturers are rejected with candidate matches rather than returning a single product record.
- Data comes from DigiKey US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/digikey/product.json`](../../../catalog/models/digikey/product.json) · Store page: https://www.sandbase.ai/model/digikey/product
