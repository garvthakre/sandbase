# Dell Tech Specs API: pricing, parameters and code examples

`dell/tech-specs` · data API · Dell · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dell.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dell%2Ftech-specs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get technical specifications for Dell products by offer ID and locale. Retrieve categorized line items for processors, displays, ports, and dimensions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dell%2Ftech-specs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dell%2Ftech-specs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dell/tech-specs", "offer_id": "pb16250_fixed_20"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dell/tech-specs', {'offer_id': 'pb16250_fixed_20'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dell/tech-specs", {
  "offer_id": "pb16250_fixed_20"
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
	result, err := c.Run(ctx, "dell/tech-specs", sandbase.Params{
		"offer_id": "pb16250_fixed_20",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dell/tech-specs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `locale` | string |  | Storefront the offer id belongs to. Pattern: ^[a-z]{2}-[a-z]{2}$.  |
| `offer_id` | string | yes | Shop offer id, e.g. pb16250_fixed_20 (lowercased before the request). Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]{1,79}$.  |

## Details

The Dell Tech Specs API returns the manufacturer-published technical specifications for a specific Dell shop offer ID. It provides detailed line items categorized by spec groups such as processor, operating system, display, ports, and dimensions. Requests require an offer ID and accept an optional storefront locale.

### Use cases

- Retrieve exact hardware configurations like CPU, RAM, and storage for a specific Dell SKU.
- Verify peripheral interfaces and port capabilities such as Thunderbolt or USB-C Power Delivery before purchasing.
- Confirm localized hardware details such as keyboard layout and pre-installed operating system versions.
- Display accurate technical specification sheets on IT asset management portals and internal catalogs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dell/tech-specs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"offer_id": "pb16250_fixed_20"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Storefront the offer id belongs to. Pattern: ^[a-z]{2}-[a-z]{2}$. |
| `offer_id` | string | Yes | Shop offer id, e.g. pb16250_fixed_20 (lowercased before the request). Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]{1,79}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 21,
  "locale": "en-us",
  "observed_at_ms": 1798474362298,
  "offer_id": "pb16250_fixed_20",
  "specs": [
    {
      "group": "Processor",
      "note": null,
      "values": [
        "Intel® Core™ Ultra 5 236V vPro® (8 Cores, up to 4.7 GHz, 40 TOPS NPU)"
      ]
    }
  ],
  "url": "https://www.dell.com/shopapi/unifiedpd/techspecs/en-us/pb16250_fixed_20"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of specification groups returned in the specs array. |
| `locale` | The storefront locale identifier used for the query, matching the pattern of language-country. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the specifications were retrieved from the store. |
| `offer_id` | The unique Dell shop offer identifier corresponding to the requested product configuration. |
| `specs` | The list of technical specification categories and their associated details. |
| `specs[].group` | The title of the specification category, such as Processor, Displays, or Operating System. |
| `specs[].note` | Additional footnote or qualification regarding the specification group, or null if none exists. |
| `specs[].values[]` | A string describing a specific technical feature or hardware attribute within the group. |
| `url` | The source Dell URL providing the raw technical specifications data. |

### Notes

- Offer IDs can be discovered using [dell/search-products](search-products.md) or extracted from Dell product page URLs containing the /spd/{platform}/{offer_id} path.
- The offer_id parameter is case-insensitive and automatically converted to lowercase before execution.
- Locales must follow the standard lowercase two-letter language and country code pattern (e.g., 'en-us').
- Invalid or unrecognized offer IDs result in a not_found error response.
- Data comes from Dell and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dell/tech-specs.json`](../../../catalog/models/dell/tech-specs.json) · Store page: https://www.sandbase.ai/model/dell/tech-specs
