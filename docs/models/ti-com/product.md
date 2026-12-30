# Texas Instruments Product API: pricing, parameters and code examples

`ti-com/product` · data API · Texas Instruments · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/texas-instruments.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ti-com%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Specs, lifecycle status, datasheet link, document list or pricing of a TI device when you know its part number or have a ti.com/product URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ti-com%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ti-com%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ti-com/product", "part_number": "LM358"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ti-com/product', {'part_number': 'LM358'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ti-com/product", {
  "part_number": "LM358"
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
	result, err := c.Run(ctx, "ti-com/product", sandbase.Params{
		"part_number": "LM358",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ti-com/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted ti.com URL instead of part_number.  |
| `part_number` | string |  | TI part number, e.g. TPS2595 (case-insensitive).  |

## Details

This API retrieves product overview details for a Texas Instruments device, including lifecycle status, parametric specifications, package dimensions, technical document links, and orderable part numbers with tier pricing. Requests accept either a generic TI part number or a direct ti.com product folder URL.

### Use cases

- Check component lifecycle status, such as ACTIVE or OBSOLETE, before finalizing a circuit design.
- Retrieve current datasheet links, revision codes, and application notes for part tracking.
- Import electrical parameters and package dimensions into an internal component catalog.
- Look up all orderable variants and their volume price tiers to estimate bill-of-materials costs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ti-com/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"part_number": "LM358"}'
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
  "currency": "USD",
  "datasheet": {
    "date": "2024-10-18",
    "html_url": "https://www.ti.com/document-viewer/LM358/datasheet",
    "literature_number": "SLOS068AB",
    "title": "Industry-Standard Dual Operational Amplifiers datasheet (Rev. AB)",
    "url": "https://www.ti.com/lit/gpn/LM358"
  },
  "description": "The LM358B and LM2904B devices are the next-generation versions of the industry-standard operational amplifiers (op amps) LM358 and LM2904, which include two...",
  "documents": [
    {
      "date": "2024-10-18",
      "featured": true,
      "html_url": "https://www.ti.com/document-viewer/LM358/datasheet",
      "literature_number": "SLOS068AB",
      "title": "Industry-Standard Dual Operational Amplifiers datasheet (Rev. AB)",
      "type": "Data sheet",
      "url": "https://www.ti.com/lit/gpn/LM358"
    }
  ],
  "family_path": [
    "Amplifiers"
  ],
  "features": [
    "Wide supply range of 3V to 36V (B, BA versions)"
  ],
  "observed_at_ms": 1798477417382,
  "orderable_parts": [
    {
      "base_price_1ku": 0.16,
      "carrier": "TUBE",
      "lead_finish": "NiPdAu",
      "msl_rating": "N/A for Pkg Type",
      "operating_temperature_max_c": 70,
      "operating_temperature_min_c": 0,
      "package": "PDIP (P)",
      "package_quantity": 50,
      "part_number": "LM358APE4",
      "pins": 8,
      "price_breaks": [
        {
          "max_quantity": 99,
          "min_quantity": 1,
          "unit_price": 0.459
        }
      ],
      "reach": true,
      "rohs": true,
      "status": "ACTIVE",
      "url": "https://www.ti.com/product/LM358/part-details/LM358APE4"
    }
  ],
  "orderable_parts_count": 14,
  "packages": [
    {
      "package": "SOIC (D)",
      "pins": 8,
      "size": "29.4 mm² (4.9 mm × 6 mm)"
    }
  ],
  "parameters": [
    {
      "name": "Number of channels",
      "value": "2"
    }
  ],
  "part_number": "LM358",
  "status": "ACTIVE",
  "title": "Dual, 30-V, 700-kHz operational amplifier",
  "url": "https://www.ti.com/product/LM358"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `status` | Overall lifecycle status of the generic device family, such as ACTIVE, NRND, or OBSOLETE. |
| `datasheet.url` | Direct URL to download the primary PDF datasheet. |
| `documents[].type` | Category of the technical document, such as Data sheet, Application note, or E-book. |
| `parameters[].name` | Name of the electrical or thermal parametric specification, often including units. |
| `parameters[].value` | Parametric value corresponding to the specification name. |
| `orderable_parts[].part_number` | Specific manufacturer part number (MPN) available for order. |
| `orderable_parts[].base_price_1ku` | Published unit price in USD for a quantity of 1,000 units. |
| `orderable_parts[].price_breaks[].unit_price` | Unit price in USD applied between min_quantity and max_quantity. |

### Notes

- Provide either part_number (case-insensitive generic part name like LM358) or a full ti.com product folder url.
- Orderable part details reflect generic folder-level listings; for focused single-MPN attributes, see [ti-com/part-details](part-details.md).
- If you only have general keywords or partial terms, query [ti-com/search](search.md) first to locate the generic part number.
- Data comes from Texas Instruments and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ti-com/product.json`](../../../catalog/models/ti-com/product.json) · Store page: https://www.sandbase.ai/model/ti-com/product
