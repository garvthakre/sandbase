# RockAuto parts catalog Search Part Number API: pricing, parameters and code examples

`rockauto/search-part-number` · data API · RockAuto parts catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rockauto-parts-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rockauto%2Fsearch-part-number#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you have a manufacturer part number (OEM or aftermarket) and want RockAuto's listings, prices and the partkey for get_part_detail.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rockauto%2Fsearch-part-number#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rockauto%2Fsearch-part-number#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rockauto/search-part-number", "part_number": "D1293"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rockauto/search-part-number', {'part_number': 'D1293'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rockauto/search-part-number", {
  "part_number": "D1293"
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
	result, err := c.Run(ctx, "rockauto/search-part-number", sandbase.Params{
		"part_number": "D1293",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rockauto/search-part-number` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `parttype` | string |  | Part type id, e.g. `1684`. Pattern: ^[0-9]{1,10}$.  |
| `part_name` | string |  | Part-name keyword filter, e.g. `ceramic`.  |
| `part_group` | string |  | Part group (category) label, e.g. `Brake & Wheel Hub`.  |
| `part_number` | string | yes | Part number to search, e.g. `D1293`.  |
| `manufacturer` | string |  | Exact manufacturer name from the site's list, e.g. `BECK/ARNLEY`.  |

## Details

This API searches the RockAuto parts catalog by OEM or aftermarket part number and returns all matching listings. It accepts a target part number along with optional filters for manufacturer, part group, part type ID, and part-name keywords. Results include catalog identifiers, manufacturer information, category classifications, product images, and pricing.

### Use cases

- Find aftermarket cross-references and replacement options using an OEM part number.
- Retrieve current part pricing, core charge requirements, and closeout status.
- Obtain the partkey identifier required to query comprehensive part specifications.
- Filter multi-brand part number searches by a specific manufacturer or part group.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rockauto/search-part-number" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"part_number": "D1293"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `manufacturer` | string | No | Exact manufacturer name from the site's list, e.g. `BECK/ARNLEY`. |
| `part_group` | string | No | Part group (category) label, e.g. `Brake & Wheel Hub`. |
| `part_name` | string | No | Part-name keyword filter, e.g. `ceramic`. |
| `part_number` | string | Yes | Part number to search, e.g. `D1293`. |
| `parttype` | string | No | Part type id, e.g. `1684`. Pattern: ^[0-9]{1,10}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 3,
  "observed_at_ms": 1798474283714,
  "parts": [
    {
      "attributes": [],
      "availability": null,
      "carcode": null,
      "category": "Brake Pad",
      "closeout": true,
      "core_charge": {
        "amount": 0,
        "currency": "USD",
        "display": "$0.00"
      },
      "detail_url": "https://www.rockauto.com/en/moreinfo.php?pk=18591581&cc=0&pt=1684",
      "fitment_note": null,
      "image_url": "https://www.rockauto.com/info/796/796_D1293_1.jpg",
      "manufacturer": "BB BRAKES",
      "markets": [],
      "notes": [
        "Category: Brake Pad [ Wholesaler Closeout -- 30 Day Warranty ]"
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
      "sort_group": null,
      "thumbnail_url": "https://www.rockauto.com/info/796/796_D1293_1__ra_m.jpg",
      "total": {
        "amount": 10.39,
        "currency": "USD",
        "display": "$10.39"
      },
      "warehouse": "77478"
    }
  ],
  "query": {
    "manufacturer": null,
    "part_group": null,
    "part_name": null,
    "part_number": "D1293",
    "parttype": null
  },
  "source_url": "https://www.rockauto.com/en/partsearch/?partnum=D1293"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of matching part listings returned by the query. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the search results were recorded. |
| `parts[].part_number` | Manufacturer part number for the matched item. |
| `parts[].partkey` | Unique numeric string identifier for the part listing used in item detail lookups. |
| `parts[].manufacturer` | Brand or manufacturer name of the part. |
| `parts[].category` | Catalog category name assigned to the item, such as Brake Pad. |
| `parts[].closeout` | Boolean flag indicating if the part is sold as a wholesaler closeout. |
| `parts[].price.amount` | Part unit price as a numeric decimal value. |
| `parts[].core_charge.amount` | Refundable core charge deposit as a numeric decimal value. |
| `parts[].image_url` | Direct URL to the full-size product image. |

### Notes

- The `part_number` field supports `*` wildcard searches following catalog matching rules.
- The `parttype` filter must be a numeric string between 1 and 10 digits.
- Use the returned `parts[].partkey` with [rockauto/get-part-detail](get-part-detail.md) to retrieve full product specifications and vehicle fitment data.
- Data comes from RockAuto parts catalog and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rockauto/search-part-number.json`](../../../catalog/models/rockauto/search-part-number.json) · Store page: https://www.sandbase.ai/model/rockauto/search-part-number
