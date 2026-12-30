# Texas Instruments Part Details API: pricing, parameters and code examples

`ti-com/part-details` · data API · Texas Instruments · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/texas-instruments.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ti-com%2Fpart-details#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Price, stock availability, packaging or compliance data for one specific orderable part number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ti-com%2Fpart-details#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ti-com%2Fpart-details#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ti-com/part-details", "part_number": "SN74HC595N"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ti-com/part-details', {'part_number': 'SN74HC595N'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ti-com/part-details", {
  "part_number": "SN74HC595N"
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
	result, err := c.Run(ctx, "ti-com/part-details", sandbase.Params{
		"part_number": "SN74HC595N",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ti-com/part-details` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted ti.com URL instead of part_number.  |
| `part_number` | string |  | TI part number, e.g. TPS2595 (case-insensitive).  |

## Details

This API retrieves metadata, pricing, and availability for a single Texas Instruments orderable part number. It accepts either an orderable part number or a direct ti.com part-details URL as input. The response includes lifecycle status, quantity price tiers in USD, package specs, compliance flags, and datasheet links.

### Use cases

- Checking whether a specific orderable part is in stock or out of stock.
- Fetching USD tiered volume pricing and minimum order quantities for bill-of-materials costing.
- Verifying RoHS, REACH, lead finish, and MSL compliance for environmental audits.
- Retrieving physical packaging parameters including carrier type, pin count, and package quantity.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ti-com/part-details" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"part_number": "SN74HC595N"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `part_number` | string | No | TI part number, e.g. TPS2595 (case-insensitive). |
| `url` | string | No | A pasted ti.com URL instead of part_number. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "availability": "in_stock",
  "carrier": "TUBE",
  "currency": "USD",
  "datasheet": {
    "title": "SNx4HC595 8-Bit Shift Registers With 3-State Output Registers datasheet (Rev. J)",
    "url": "https://www.ti.com/lit/gpn/SN74HC595"
  },
  "description": "The SNx4HC595 devices contain an 8-bit, serial-in, parallel-out shift register that feeds an 8-bit D-type storage register. The storage register has parallel...",
  "eccn": "EAR99",
  "features": [
    "8-bit serial-in, parallel-out shift"
  ],
  "lead_finish": "NiPdAu",
  "msl_rating": "N/A for Pkg Type",
  "observed_at_ms": 1798477416407,
  "operating_temperature": "-40 to 85",
  "package": "PDIP (N)",
  "package_quantity": 25,
  "part_number": "SN74HC595N",
  "pins": 16,
  "price": 0.88,
  "price_breaks": [
    {
      "max_quantity": 99,
      "min_quantity": 1,
      "unit_price": 2.174
    }
  ],
  "product_part_number": "SN74HC595",
  "product_url": "https://www.ti.com/product/SN74HC595",
  "rating": "Catalog",
  "reach": true,
  "rohs": true,
  "same_as": [
    "SN74HC595N.A"
  ],
  "status": "ACTIVE",
  "summary": "8-bit shift registers with 3-state output registers | N | 16 | -40 to 85",
  "url": "https://www.ti.com/product/SN74HC595/part-details/SN74HC595N"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `availability` | Stock availability status posted on ti.com, such as 'in_stock' or 'out_of_stock'. |
| `status` | Part lifecycle status, such as 'ACTIVE'. |
| `price` | Base unit price in USD as a floating-point number. |
| `price_breaks[].min_quantity` | Minimum unit quantity required to qualify for the tiered price break. |
| `price_breaks[].unit_price` | Unit price in USD applied when purchasing within the tier quantity range. |
| `package` | Package type and designation code, such as 'PDIP (N)'. |
| `package_quantity` | Number of units per package or carrier. |
| `eccn` | US Export Control Classification Number, such as 'EAR99'. |
| `rohs` | Boolean indicator of RoHS regulatory compliance. |
| `datasheet.url` | Direct URL to the official Texas Instruments datasheet PDF or product page. |

### Notes

- The API accepts either `part_number` (case-insensitive) or a full ti.com `url`, but exact numeric inventory counts are not returned.
- To find an orderable part number from general component keywords, use [ti-com/search](search.md).
- For product-family level information instead of an individual orderable SKU, use [ti-com/product](product.md).
- Data comes from Texas Instruments and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ti-com/part-details.json`](../../../catalog/models/ti-com/part-details.json) · Store page: https://www.sandbase.ai/model/ti-com/part-details
