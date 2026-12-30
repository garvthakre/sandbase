# Supermicro eStore Configurator Options API: pricing, parameters and code examples

`store-supermicro/configurator-options` · data API · Supermicro eStore · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/supermicro-estore.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=store-supermicro%2Fconfigurator-options#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before price_configuration: which CPUs, DIMMs, drives and NICs fit a system, and what the default build costs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=store-supermicro%2Fconfigurator-options#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=store-supermicro%2Fconfigurator-options#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "store-supermicro/configurator-options", "sku": "SYS-112H-TN"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('store-supermicro/configurator-options', {'sku': 'SYS-112H-TN'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("store-supermicro/configurator-options", {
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
	result, err := c.Run(ctx, "store-supermicro/configurator-options", sandbase.Params{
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

Same call via the path form: `POST /v1/api/store-supermicro/configurator-options` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sku` | string | yes | Supermicro part or system SKU, as the store shows it (e.g. SYS-112H-TN, AS -1115CS-TNR; AS- is read as AS -).  |
| `config_num` | number |  | Configuration (chassis layout) from product.configurations; defaults to the first configurable one.  |

## Details

This API returns the server configurator option groups, default component selections, and base pricing for a single Supermicro system node. It requires a system SKU and accepts an optional configuration layout number. The response details compatible hardware options across categories like CPUs, memory, drives, and slots, along with allowed selection quantities and inventory levels.

### Use cases

- Determine which CPUs, DIMMs, and storage controllers are physically compatible with a specific chassis layout.
- Retrieve the store's default parts list and baseline price for a server SKU.
- Validate component quantities and stock levels prior to building a custom server order.
- Collect required accessory part numbers that must be bundled with a specific configuration.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/store-supermicro/configurator-options" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"sku": "SYS-112H-TN"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `config_num` | number | No | Configuration (chassis layout) from product.configurations; defaults to the first configurable one. |
| `sku` | string | Yes | Supermicro part or system SKU, as the store shows it (e.g. SYS-112H-TN, AS -1115CS-TNR; AS- is read as AS -). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "config_num": 1,
  "configurations": [
    {
      "components": [],
      "config_num": 1,
      "description": [
        "8x 2.5\" NVMe/SATA/SAS (SAS controller require for SATA/SAS option)"
      ],
      "fixed": false,
      "name": null,
      "ship_description": null
    }
  ],
  "currency": "USD",
  "default_build": [
    {
      "group": "cpu",
      "name": "Intel® Xeon® 6505P Processor 12-Core 2.20GHz 48MB Cache (150W)",
      "quantity": 1,
      "sku": "P4X-GNR6505P-SRVU7-LCC"
    }
  ],
  "default_unit_price": 9386.98,
  "groups": [
    {
      "controller": null,
      "group": "cpu",
      "options": [
        {
          "allowed_quantities": [
            1
          ],
          "badge": "New!",
          "category": null,
          "default_quantity": 1,
          "inventory": 986,
          "name": "Intel® Xeon® 6505P Processor 12-Core 2.20GHz 48MB Cache (150W)",
          "saleable": true,
          "sku": "P4X-GNR6505P-SRVU7-LCC",
          "warranty_percentage": null
        }
      ],
      "slot": null
    }
  ],
  "observed_at_ms": 1798477573768,
  "region": "US",
  "required_accessories": [
    {
      "name": "CBL-MCIO-1330M5L - MCIO x8 to MCIO x8 30cm Cable (Required Accessory)",
      "quantity": 2,
      "sku": "CBL-MCIO-1330M5L"
    }
  ],
  "sku": "SYS-112H-TN"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `config_num` | The numeric ID of the active chassis and backplane layout. |
| `configurations[].description` | List of string specifications describing a chassis layout, such as drive bay types and PCIe slot counts. |
| `default_build[].sku` | The part SKU assigned to a component included in the store's baseline build. |
| `default_unit_price` | The total purchase price of the default build in the specified currency. |
| `groups[].group` | The component classification name, such as cpu, memory, or drives. |
| `groups[].options[].allowed_quantities` | An array of integer counts indicating valid quantities that can be selected for this option. |
| `groups[].options[].inventory` | Available warehouse stock count for the specific component option. |
| `required_accessories[].sku` | Part number of a required auxiliary item, such as an air shroud or internal cable. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the configuration data was retrieved. |

### Notes

- Applies only to single-node complete systems; individual parts and components do not have configurator layouts.
- Supermicro SKU formatting requires standard store conventions, including spaces in prefixes such as 'AS -' instead of 'AS-'.
- Individual option prices are omitted; submit chosen components to [store-supermicro/price-configuration](price-configuration.md) to calculate custom totals and option price deltas.
- Available configuration layout numbers for a system can be retrieved using [store-supermicro/product](product.md).
- Data comes from Supermicro eStore and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/store-supermicro/configurator-options.json`](../../../catalog/models/store-supermicro/configurator-options.json) · Store page: https://www.sandbase.ai/model/store-supermicro/configurator-options
