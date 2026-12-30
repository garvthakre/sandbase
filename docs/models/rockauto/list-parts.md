# RockAuto parts catalog List Parts API: pricing, parameters and code examples

`rockauto/list-parts` · data API · RockAuto parts catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rockauto-parts-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rockauto%2Flist-parts#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After list_catalog_children gives a carcode and a parttype id (or suggest_vehicle plus a known part type id such as 1684 Brake Pad).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rockauto%2Flist-parts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rockauto%2Flist-parts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rockauto/list-parts", "carcode": "3308939", "parttype": "1684"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rockauto/list-parts', {'carcode': '3308939', 'parttype': '1684'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rockauto/list-parts", {
  "carcode": "3308939",
  "parttype": "1684"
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
	result, err := c.Run(ctx, "rockauto/list-parts", sandbase.Params{
		"carcode": "3308939",
		"parttype": "1684",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rockauto/list-parts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `carcode` | string | yes | Vehicle id, e.g. `3308939` (2015 Toyota Camry 2.5L L4). Pattern: ^[0-9]{1,10}$.  |
| `parttype` | string | yes | Part type id, e.g. `1684` (Brake Pad). Pattern: ^[0-9]{1,10}$.  |

## Details

This API retrieves the complete catalog listing of replacement parts for a specific vehicle and part category. It requires a numeric vehicle identifier (`carcode`) and a numeric part type identifier (`parttype`). The endpoint returns all matching products in a single response without pagination.

### Use cases

- Display all available replacement parts for a selected vehicle component in an e-commerce catalog.
- Compare pricing, core charges, and product tiers across different manufacturers for a specific repair job.
- Filter available inventory by vehicle position and component material specifications.
- Check regional market availability and closeout status for specific automotive aftermarket parts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rockauto/list-parts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"carcode": "3308939", "parttype": "1684"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `carcode` | string | Yes | Vehicle id, e.g. `3308939` (2015 Toyota Camry 2.5L L4). Pattern: ^[0-9]{1,10}$. |
| `parttype` | string | Yes | Part type id, e.g. `1684` (Brake Pad). Pattern: ^[0-9]{1,10}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "carcode": "3308939",
  "count": 79,
  "engine": "2.5L L4",
  "observed_at_ms": 1798474283852,
  "part_type_name": "Brake Pad",
  "parts": [
    {
      "attributes": [
        {
          "name": "Position",
          "value": "Front"
        }
      ],
      "availability": null,
      "carcode": "3308939",
      "category": null,
      "closeout": true,
      "core_charge": {
        "amount": 0,
        "currency": "USD",
        "display": "$0.00"
      },
      "detail_url": "https://www.rockauto.com/en/moreinfo.php?pk=18591581&cc=3308939&pt=1684",
      "fitment_note": "Front; Organic",
      "image_url": "https://www.rockauto.com/info/796/796_D1293_1.jpg",
      "manufacturer": "BB BRAKES",
      "markets": [
        "US"
      ],
      "notes": [
        "Front; Organic [ Wholesaler Closeout -- 30 Day Warranty ]"
      ],
      "option_description": null,
      "pack_size": 1,
      "part_number": "D1293",
      "partkey": "18591581",
      "parttype": "1684",
      "price": {
        "amount": 10.39,
        "currency": "USD",
        "display": "$10.39"
      },
      "sort_group": "Economy",
      "thumbnail_url": "https://www.rockauto.com/info/796/796_D1293_1__ra_m.jpg",
      "total": {
        "amount": 10.39,
        "currency": "USD",
        "display": "$10.39"
      },
      "warehouse": "77478"
    }
  ],
  "parttype": "1684"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of parts returned in the listing for this vehicle and part type combination. |
| `parts[].partkey` | Unique numeric identifier for the specific catalog listing entry. |
| `parts[].manufacturer` | Brand name of the part manufacturer. |
| `parts[].part_number` | Manufacturer part number for the listed item. |
| `parts[].sort_group` | Quality or pricing tier assigned to the part, such as 'Economy'. |
| `parts[].price.amount` | Base purchase price of the part as a numeric value in USD. |
| `parts[].core_charge.amount` | Required deposit amount for returning the replaced part, formatted as a numeric value in USD. |
| `parts[].attributes[].name` | Name of a specific part attribute, such as 'Position' or 'BrakePadMaterial'. |
| `parts[].markets[]` | Two-letter country codes where the part is designated for sale, such as 'US' or 'CA'. |
| `parts[].detail_url` | External web link containing extended technical information for the part. |

### Notes

- Both `carcode` and `parttype` must be numeric strings matching the pattern `^[0-9]{1,10}$`.
- You can retrieve vehicle codes using [rockauto/suggest-vehicle](suggest-vehicle.md) and discover part type IDs via [rockauto/list-catalog-children](list-catalog-children.md).
- The endpoint does not use pagination; all matching parts are returned together in the `parts` array.
- Data comes from RockAuto parts catalog and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rockauto/list-parts.json`](../../../catalog/models/rockauto/list-parts.json) · Store page: https://www.sandbase.ai/model/rockauto/list-parts
