# Apple Store Mac Configuration Price API: pricing, parameters and code examples

`apple/mac-configuration-price` · data API · Apple Store · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/apple-store.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=apple%2Fmac-configuration-price#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get total prices, upgrade deltas, and retail part numbers for custom Mac builds by storefront code, collection ID, and optional hardware specs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=apple%2Fmac-configuration-price#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=apple%2Fmac-configuration-price#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "apple/mac-configuration-price", "collection": "MAC_MINI_2026_COLLECTION", "storefront": "tw"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('apple/mac-configuration-price', {'collection': 'MAC_MINI_2026_COLLECTION', 'storefront': 'tw'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("apple/mac-configuration-price", {
  "collection": "MAC_MINI_2026_COLLECTION",
  "storefront": "tw"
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
	result, err := c.Run(ctx, "apple/mac-configuration-price", sandbase.Params{
		"collection": "MAC_MINI_2026_COLLECTION",
		"storefront": "tw",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/apple/mac-configuration-price` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `chip` | string |  | Optional processor-dimensionChip value on multi-chip families (mac-mini, mac-studio, macbook-pro), e.g. m6 or m5pro. Omit on single-chip families (macbook-air, imac, macbook-neo). Pattern: ^[a-z0-9_]{1,32}$.  |
| `memory` | string |  | memory-dimensionMemory value, e.g. 16gb, 32gb, 64gb. Pattern: ^[a-z0-9_]{1,32}$.  |
| `cpu_gpu` | string |  | Processor core-count dimension value: maps to processor-cpuCoreCount-gpuCoreCount when chip is omitted and the value is a <cpu>-<gpu> core pair (e.g. 10-10, 12-12, 6-5), or…  |
| `storage` | string |  | storage-dimensionCapacity value, e.g. 512gb, 1tb, 8tb. Pattern: ^[a-z0-9_]{1,32}$.  |
| `ethernet` | string |  | ethernet_adapter-ethernetBandwidth value, e.g. 2_5gb_per_second or 10gb_per_second. Pattern: ^[a-z0-9_]{1,32}$.  |
| `collection` | string | yes | CTO collection id from mac_configurations, e.g. MAC_MINI_2026_COLLECTION. Pattern: ^[A-Z0-9_]{3,80}$.  |
| `selections` | object |  | Additional sv.<dimension>=<value> selections for dimensions this schema does not name (software_final-preInstalledSoftware, chassis-dimensionScreensize, chassis-dimensionColor, display-dimensionFinish,…  |
| `storefront` | string | yes | Apple storefront path segment ('tw', 'us', ...); see mac_configurations. Pattern: ^[a-z]{2}$.  |

## Details

Returns the total price, matching retail part number, component option parts, and upgrade price deltas for a specific Mac configuration on an Apple storefront. It requires a storefront code and a CTO collection identifier, alongside optional hardware dimensions such as chip, core counts, memory, and storage. Omitted dimensions automatically take Apple's default selections for that collection.

### Use cases

- Calculate the total cost of a custom build-to-order Mac configuration in a specific country.
- Lookup the standard retail part number for configurations that Apple stocks as pre-built units.
- Retrieve pricing deltas for upgrading individual components like memory or storage from a chosen baseline.
- Map component selections to internal Apple option part numbers for supply and inventory tracking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/apple/mac-configuration-price" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"chip": "m6", "collection": "MAC_MINI_2026_COLLECTION", "storefront": "tw"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `chip` | string | No | Optional processor-dimensionChip value on multi-chip families (mac-mini, mac-studio, macbook-pro), e.g. m6 or m5pro. Omit on single-chip families (macbook-air, imac, macbook-neo). Pattern: ^[a-z0-9_]{1,32}$. |
| `collection` | string | Yes | CTO collection id from mac_configurations, e.g. MAC_MINI_2026_COLLECTION. Pattern: ^[A-Z0-9_]{3,80}$. |
| `cpu_gpu` | string | No | Processor core-count dimension value: maps to processor-cpuCoreCount-gpuCoreCount when chip is omitted and the value is a <cpu>-<gpu> core pair (e.g. 10-10, 12-12, 6-5), or processor-dimensionChip-cpuCoreCount-gpuCoreCount otherwise (e.g. m6-12-12, m5pro-18-20). Pattern: ^[a-z0-9_-]{1,48}$. |
| `ethernet` | string | No | ethernet_adapter-ethernetBandwidth value, e.g. 2_5gb_per_second or 10gb_per_second. Pattern: ^[a-z0-9_]{1,32}$. |
| `memory` | string | No | memory-dimensionMemory value, e.g. 16gb, 32gb, 64gb. Pattern: ^[a-z0-9_]{1,32}$. |
| `selections` | object | No | Additional sv.<dimension>=<value> selections for dimensions this schema does not name (software_final-preInstalledSoftware, chassis-dimensionScreensize, chassis-dimensionColor, display-dimensionFinish, power_adapter-wattage). Keys and values should match the dimension names and values reported by mac_configurations; unrecognized or cross-family selections fail with not_found. |
| `storage` | string | No | storage-dimensionCapacity value, e.g. 512gb, 1tb, 8tb. Pattern: ^[a-z0-9_]{1,32}$. |
| `storefront` | string | Yes | Apple storefront path segment ('tw', 'us', ...); see mac_configurations. Pattern: ^[a-z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "collection": "MAC_MINI_2026_COLLECTION",
  "container_part_number": "RO_MACMINI_M6_GOO_BET_BES_2026",
  "currency": "TWD",
  "observed_at_ms": 1798477209944,
  "option_parts": {
    "countrykit": "TA065-CLXF",
    "ethernet_adapter": "065-CLWG",
    "memory": "065-CLVY",
    "processor": "065-CLVT",
    "software_final": "065-CLXM",
    "software_logic": "065-CLXP",
    "storage": "065-CLW4",
    "thunderbolt": "065-CLWJ"
  },
  "options": [
    {
      "choices": [
        {
          "blocked": false,
          "default": false,
          "price_delta": 3500,
          "price_delta_display": "+ NT$3,500",
          "selected": false,
          "value": "10gb_per_second"
        }
      ],
      "dimension": "ethernet_adapter-ethernetBandwidth",
      "upgrade_options": []
    }
  ],
  "price": {
    "amount": 29900,
    "display": "NT$29,900"
  },
  "selected": [
    {
      "dimension": "ethernet_adapter-ethernetBandwidth",
      "part_number": "065-CLWG",
      "value": "2_5gb_per_second"
    }
  ],
  "standard_part_number": "MHQK4TA/A",
  "storefront": "tw",
  "type": "PRECONFIGURED_BTR",
  "url": "https://www.apple.com/tw/shop/api/cto/update-config?collection=MAC_MINI_2026_COLLECTION&fae=true&sv.processor-dimensionChip=m6"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `collection` | The CTO collection identifier associated with the product family and model year. |
| `currency` | Three-letter ISO currency code used for all pricing amounts. |
| `price.amount` | Total price for the selected configuration as an integer in the storefront currency. |
| `price.display` | Formatted price string including currency symbols and regional thousands separators. |
| `standard_part_number` | The retail SKU for the machine when the configuration matches an off-the-shelf standard model. |
| `option_parts` | Dictionary mapping configuration categories to specific Apple option part numbers. |
| `options[].dimension` | Identifier for the configurable dimension, such as memory or processor chip. |
| `options[].choices[].price_delta` | Price difference relative to the current selection in local currency units, or null if unpriced. |
| `selected[].part_number` | Specific option part number applied for the active value in each dimension. |

### Notes

- Valid values for collection IDs and configuration dimensions can be queried via [apple/mac-configurations](mac-configurations.md).
- Specify the chip parameter for multi-chip families like Mac mini or MacBook Pro, but omit it for single-chip families like MacBook Air and iMac in favor of cpu_gpu.
- Unspecified dimensions automatically resolve to Apple's default pre-configured choices for that product collection.
- Data comes from Apple Store and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/apple/mac-configuration-price.json`](../../../catalog/models/apple/mac-configuration-price.json) · Store page: https://www.sandbase.ai/model/apple/mac-configuration-price
