# Supermicro eStore Price Configuration API: pricing, parameters and code examples

`store-supermicro/price-configuration` · data API · Supermicro eStore · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/supermicro-estore.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=store-supermicro%2Fprice-configuration#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

"How much is SYS-112H-TN with a Xeon 6515P, 8x 64GB and two 3.84TB NVMe drives?" Take SKUs from configurator_options.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=store-supermicro%2Fprice-configuration#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=store-supermicro%2Fprice-configuration#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "store-supermicro/price-configuration", "sku": "SYS-112H-TN"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('store-supermicro/price-configuration', {'sku': 'SYS-112H-TN'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("store-supermicro/price-configuration", {
  "sku": "SYS-112H-TN"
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
	result, err := c.Run(ctx, "store-supermicro/price-configuration", sandbase.Params{
		"sku": "SYS-112H-TN",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/store-supermicro/price-configuration` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cpu` | object |  | CPU and how many sockets to fill.  |
| `sku` | string | yes | Supermicro part or system SKU, as the store shows it (e.g. SYS-112H-TN, AS -1115CS-TNR; AS- is read as AS -).  |
| `aiom` | array |  | AIOM cards, each {sku, slot?, quantity?}; an empty list removes the default AIOM.  |
| `drives` | array |  | Drives; replaces the default drives of each controller named here.  |
| `memory` | object |  | DIMM and how many.  |
| `quantity` | number |  | Systems ordered.  |
| `software` | array |  | Software licences; replaces the defaults.  |
| `warranty` | object |  | Warranty.  |
| `config_num` | number |  | Configuration from product.configurations; defaults to the first configurable one.  |
| `add_on_cards` | array |  | PCIe network and GPU cards, each {sku, slot?, quantity?}; replaces the default cards.  |
| `power_supply` | object |  | Power supply model.  |

## Details

This API calculates official Supermicro eStore pricing and component breakdowns for custom system configurations. It requires a system base SKU and accepts overrides for components like CPUs, memory, drives, add-on cards, and warranties to replace default selections. The response returns unit and total prices in USD, price differences from the base model, power draw estimates, and a validated bill of materials.

### Use cases

- Calculate the exact price difference when upgrading CPUs and expanding RAM on a base server model.
- Retrieve a validated bill of materials including auto-selected accessory parts for custom hardware orders.
- Check estimated operational power draw in watts for a customized server specification.
- Estimate total purchase costs for bulk hardware deployments across custom quantities.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/store-supermicro/price-configuration" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"sku": "SYS-112H-TN"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `add_on_cards` | array<object> | No | PCIe network and GPU cards, each {sku, slot?, quantity?}; replaces the default cards. |
| `aiom` | array<object> | No | AIOM cards, each {sku, slot?, quantity?}; an empty list removes the default AIOM. |
| `config_num` | number | No | Configuration from product.configurations; defaults to the first configurable one. |
| `cpu` | object | No | CPU and how many sockets to fill. |
| `drives` | array<object> | No | Drives; replaces the default drives of each controller named here. |
| `memory` | object | No | DIMM and how many. |
| `power_supply` | object | No | Power supply model. |
| `quantity` | number | No | Systems ordered. |
| `sku` | string | Yes | Supermicro part or system SKU, as the store shows it (e.g. SYS-112H-TN, AS -1115CS-TNR; AS- is read as AS -). |
| `software` | array<object> | No | Software licences; replaces the defaults. |
| `warranty` | object | No | Warranty. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "available": true,
  "build": [
    {
      "group": "cpu",
      "name": "Intel® Xeon® 6505P Processor 12-Core 2.20GHz 48MB Cache (150W)",
      "quantity": 1,
      "sku": "P4X-GNR6505P-SRVU7-LCC"
    }
  ],
  "changes": [],
  "config_num": 1,
  "currency": "USD",
  "default_unit_price": 9386.98,
  "difference_from_default": 0,
  "items": [
    {
      "name": "Intel® Xeon® 6505P Processor 12-Core 2.20GHz 48MB Cache (150W)",
      "quantity": 1,
      "required_accessory": false,
      "sku": "P4X-GNR6505P-SRVU7-LCC",
      "type": "CPU"
    }
  ],
  "observed_at_ms": 1798477571980,
  "quantity": 1,
  "region": "US",
  "saleable": true,
  "sku": "SYS-112H-TN",
  "total_power_watts": 458.4,
  "total_price": 9386.98,
  "unit_price": 9386.98
}
```

### Response fields

| Field | Meaning |
|---|---|
| `unit_price` | The per-system price for the calculated configuration in USD. |
| `total_price` | The total cost for the specified quantity of configured systems in USD. |
| `difference_from_default` | The cost variance in USD between the configured system and the default baseline build. |
| `total_power_watts` | Estimated total power consumption of the configured build in watts. |
| `build[].group` | The component category of the selected part, such as cpu, memory, or drives. |
| `items[].required_accessory` | Boolean indicating whether the line item is an automatically required accessory rather than a primary selectable part. |
| `saleable` | Boolean indicating whether the final configuration is currently available for purchase. |
| `observed_at_ms` | Unix timestamp in milliseconds when the configuration pricing and availability were recorded. |

### Notes

- Component SKUs must match valid parts available for that system, which can be looked up using [store-supermicro/configurator-options](configurator-options.md).
- Omitted component groups retain their default configuration selections, while provided groups replace the defaults entirely (except for drives, which only replace matching controllers).
- Base system configurations correspond to numbers found via [store-supermicro/product](product.md), defaulting to the first configurable option when config_num is omitted.
- System SKUs must match Supermicro store naming conventions, such as using 'AS -' instead of 'AS-' for AMD systems.
- Data comes from Supermicro eStore and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/store-supermicro/price-configuration.json`](../../../catalog/models/store-supermicro/price-configuration.json) · Store page: https://www.sandbase.ai/model/store-supermicro/price-configuration
