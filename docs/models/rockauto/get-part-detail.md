# RockAuto parts catalog Get Part Detail API: pricing, parameters and code examples

`rockauto/get-part-detail` · data API · RockAuto parts catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rockauto-parts-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rockauto%2Fget-part-detail#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After list_parts or search_part_number returned a partkey.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rockauto%2Fget-part-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rockauto%2Fget-part-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rockauto/get-part-detail", "partkey": "495123"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rockauto/get-part-detail', {'partkey': '495123'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rockauto/get-part-detail", {
  "partkey": "495123"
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
	result, err := c.Run(ctx, "rockauto/get-part-detail", sandbase.Params{
		"partkey": "495123",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rockauto/get-part-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `carcode` | string |  | Vehicle context (`cc`); omit or `0` for no vehicle. Pattern: ^[0-9]{1,10}$.  |
| `partkey` | string | yes | Listing id (`pk`), e.g. `18591581`. Pattern: ^[0-9]{1,12}$.  |
| `parttype` | string |  | Part type context (`pt`); optional. Pattern: ^[0-9]{1,10}$.  |

## Details

This endpoint returns detailed catalog information for a specific part listing using its partkey identifier. It provides part specifications, pricing, manufacturer information, product images, warranty terms, and a buyer's guide listing compatible vehicle applications. Providing the optional carcode and parttype parameters ensures price and context match a specific vehicle listing.

### Use cases

- Display comprehensive product specifications and OEM cross-reference numbers on an automotive product page.
- Show full vehicle compatibility lists (make, model, and year ranges) for a selected replacement part.
- Retrieve high-resolution product image URLs and warranty terms for catalog enrichment.
- Check current unit pricing, core charges, and closeout status for a specific part listing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rockauto/get-part-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"partkey": "495123"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `carcode` | string | No | Vehicle context (`cc`); omit or `0` for no vehicle. Pattern: ^[0-9]{1,10}$. |
| `partkey` | string | Yes | Listing id (`pk`), e.g. `18591581`. Pattern: ^[0-9]{1,12}$. |
| `parttype` | string | No | Part type context (`pt`); optional. Pattern: ^[0-9]{1,10}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "applications": [
    {
      "make": "ACURA",
      "model": "ILX",
      "years": "2014"
    }
  ],
  "availability": null,
  "carcode": null,
  "closeout": false,
  "core_charge": {
    "amount": 0,
    "currency": "USD",
    "display": "$0.00"
  },
  "description": "Beck/Arnley parts meet foreign nameplate OE specifications for form, fit and function. Their product specialists work with a network of global sourcing partn...",
  "helpful_tools": [],
  "image_urls": [
    "https://www.rockauto.com/info/31/BA1030504-1.jpg"
  ],
  "installation_tips": [],
  "manufacturer": "BECK/ARNLEY",
  "notes": [],
  "observed_at_ms": 1798474283655,
  "oem_numbers": [
    "28044AA000"
  ],
  "pack_size": 1,
  "part_number": "1030504",
  "partkey": "495123",
  "parttype": "1616",
  "price": {
    "amount": 3.69,
    "currency": "USD",
    "display": "$3.69"
  },
  "sections": [
    {
      "label": "Alternate/OEM Part Number(s)",
      "text": "{Alternate Inventory Numbers: 103-0504}"
    }
  ],
  "source_url": "https://www.rockauto.com/en/moreinfo.php?pk=495123",
  "specifications": [
    {
      "name": "Axle Nut Socket Size",
      "value": "M22 mm"
    }
  ],
  "title": "More Information for BECK/ARNLEY 1030504",
  "total": {
    "amount": 3.69,
    "currency": "USD",
    "display": "$3.69"
  },
  "warranty": "12 Months / 12,000 Miles"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `partkey` | The unique numeric listing identifier for the part. |
| `manufacturer` | The brand or company name that manufactured the part. |
| `part_number` | The manufacturer-assigned part number string. |
| `price.amount` | The base listing price expressed as a floating-point numeric value in the specified currency. |
| `core_charge.amount` | The refundable core deposit fee required for the part as a numeric amount. |
| `applications[].make` | The vehicle manufacturer name compatible with this part. |
| `applications[].years` | The model year or range of years (e.g., '1986-2001') for which the part fits the vehicle. |
| `oem_numbers[]` | An alternate original equipment manufacturer (OEM) part number string. |
| `image_urls[]` | A direct URL string linking to a product photo. |
| `specifications[].name` | The attribute name for a physical or technical specification of the part. |

### Notes

- Use the partkey returned from [rockauto/list-parts](list-parts.md) or [rockauto/search-part-number](search-part-number.md) as the primary identifier.
- Include carcode and parttype if available to ensure the returned pricing and application context match your specific vehicle lookup.
- All input parameters (partkey, carcode, and parttype) must be numeric strings matching their specified digit-length regex patterns.
- Data comes from RockAuto parts catalog and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rockauto/get-part-detail.json`](../../../catalog/models/rockauto/get-part-detail.json) · Store page: https://www.sandbase.ai/model/rockauto/get-part-detail
