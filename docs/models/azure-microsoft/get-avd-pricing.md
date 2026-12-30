# Azure retail pricing Get Avd Pricing API: pricing, parameters and code examples

`azure-microsoft/get-avd-pricing` · data API · Azure retail pricing · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/azure-retail-pricing.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=azure-microsoft%2Fget-avd-pricing#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Azure Virtual Desktop per-user licence and service-fee prices in a region.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=azure-microsoft%2Fget-avd-pricing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=azure-microsoft%2Fget-avd-pricing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "azure-microsoft/get-avd-pricing", "region": "europe-west"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('azure-microsoft/get-avd-pricing', {'region': 'europe-west'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("azure-microsoft/get-avd-pricing", {
  "region": "europe-west"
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
	result, err := c.Run(ctx, "azure-microsoft/get-avd-pricing", sandbase.Params{
		"region": "europe-west",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/azure-microsoft/get-avd-pricing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `region` | string | yes | Region slug from list_regions, e.g. `europe-west`. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |

## Details

This API returns Azure Virtual Desktop licensing and service fees for a specified region. It provides per-user access pricing for external users as well as Azure Local infrastructure service fees. The request requires a single region identifier slug.

### Use cases

- Calculate monthly licensing costs for external users accessing published virtual applications.
- Estimate total Azure Virtual Desktop deployment fees when hosting sessions on Azure Local infrastructure.
- Forecast end-user subscription overhead alongside underlying virtual machine compute expenses.
- Compare per-user access pricing across different geographic deployment regions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/azure-microsoft/get-avd-pricing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"region": "europe-west"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `region` | string | Yes | Region slug from list_regions, e.g. `europe-west`. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "USD",
  "items": [
    {
      "available": true,
      "description": "Access and stream compatible apps and desktops for a monthly price for external users only.",
      "group": "Per user access pricing for external users",
      "option": "Desktops + apps",
      "price": 10,
      "unit": "per user/month"
    }
  ],
  "observed_at_ms": 1798475703201,
  "region": "europe-west",
  "source_url": "https://azure.microsoft.com/en-us/pricing/details/virtual-desktop/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `currency` | Three-letter ISO currency code for the pricing values, such as USD. |
| `items[].available` | Boolean flag indicating whether the pricing option is currently available in the region. |
| `items[].description` | A brief explanation of the service fee or licensing model. |
| `items[].group` | The classification category for the fee, such as external per-user access or Azure Local service fees. |
| `items[].option` | The specific tier or packaging variant, such as 'Apps' or 'Desktops + apps', or null if not applicable. |
| `items[].price` | The numeric rate charged per billing unit. |
| `items[].unit` | The measurement unit for the rate, such as 'per user/month' or '/physical core/month'. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the pricing data was retrieved. |
| `region` | The region slug corresponding to the queried location. |
| `source_url` | The public web address from which the pricing details were retrieved. |

### Notes

- The `region` parameter accepts kebab-case region slugs matching the pattern `^[a-z0-9]+(-[a-z0-9]+)*$`, which can be retrieved via [azure-microsoft/list-regions](list-regions.md).
- Prices cover only per-user access and platform service fees; underlying session host compute costs are not included and must be queried separately using [azure-microsoft/list-vm-prices](list-vm-prices.md).
- The `items[].option` field may return null when a billing group does not differentiate between multiple product configurations.
- Data comes from Azure retail pricing and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/azure-microsoft/get-avd-pricing.json`](../../../catalog/models/azure-microsoft/get-avd-pricing.json) · Store page: https://www.sandbase.ai/model/azure-microsoft/get-avd-pricing
