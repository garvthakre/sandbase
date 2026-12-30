# Azure retail pricing Get Vm Sku API: pricing, parameters and code examples

`azure-microsoft/get-vm-sku` · data API · Azure retail pricing · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/azure-retail-pricing.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=azure-microsoft%2Fget-vm-sku#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Compare one VM size across regions, or get the full attribute and price set for an offer_id returned by list_vm_prices.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=azure-microsoft%2Fget-vm-sku#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=azure-microsoft%2Fget-vm-sku#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "azure-microsoft/get-vm-sku", "offer_id": "linux-d2sv5-standard", "regions": ["europe-west", "us-east"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('azure-microsoft/get-vm-sku', {'offer_id': 'linux-d2sv5-standard', 'regions': ['europe-west', 'us-east']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("azure-microsoft/get-vm-sku", {
  "offer_id": "linux-d2sv5-standard",
  "regions": [
    "europe-west",
    "us-east"
  ]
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
	result, err := c.Run(ctx, "azure-microsoft/get-vm-sku", sandbase.Params{
		"offer_id": "linux-d2sv5-standard",
		"regions": []any{"europe-west", "us-east"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/azure-microsoft/get-vm-sku` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `regions` | array | yes | Region slugs from list_regions.  |
| `offer_id` | string | yes | Offer id from list_vm_prices. Pattern: ^(linux\|windows)-[a-z0-9-]+-(standard\|basic\|lowpriority)$.  |

## Details

This endpoint returns hardware specifications, series details, and multi-region hourly pricing for a single Azure virtual machine offer. It requires a valid VM offer identifier and an array of region slugs.

### Use cases

- Compare hourly pay-as-you-go and spot rates for a specific VM SKU across up to five regions.
- Retrieve core compute specs such as CPU core count and memory in gigabytes for a target VM size.
- Evaluate discount structures between reserved instance commitments, savings plans, and standard on-demand pricing.
- Verify regional availability for specific instance families before deployment.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/azure-microsoft/get-vm-sku" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"offer_id": "linux-d2sv5-standard", "regions": ["europe-west", "us-east"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `offer_id` | string | Yes | Offer id from list_vm_prices. Pattern: ^(linux/windows)-[a-z0-9-]+-(standard/basic/lowpriority)$. |
| `regions` | array<string> | Yes | Region slugs from list_regions. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "generalpurpose",
  "cores": 2,
  "currency": "USD",
  "has_spot": true,
  "instance_name": "D2s v5",
  "is_constrained_core": false,
  "is_preview": false,
  "observed_at_ms": 1798478198100,
  "offer_id": "linux-d2sv5-standard",
  "os": "linux",
  "prices_by_region": [
    {
      "available": true,
      "prices": {
        "five_year_reserved": null,
        "hybrid_benefit": null,
        "one_year_reserved": 0.0710045662,
        "one_year_savings_plan": 0.0874,
        "pay_as_you_go": 0.115,
        "spot": 0.021252,
        "three_year_reserved": 0.04543379,
        "three_year_savings_plan": 0.06325
      },
      "region": "europe-west"
    }
  ],
  "ram_gb": 8,
  "series": "dsv5",
  "series_description": "The Dsv5 series virtual machines are based on the 3rd Generation Intel® Xeon® Platinum 8370C (Ice Lake) processor in a hyper-threaded configuration. This cus...",
  "series_name": "D2s – D96s v5 (without temporary storage)",
  "size_slug": "d2sv5",
  "source_url": "https://azure.microsoft.com/en-us/pricing/details/virtual-machines/linux/",
  "tier": "standard",
  "unit": "per hour"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `offer_id` | Unique identifier for the VM offer formatted by operating system, size slug, and service tier. |
| `cores` | Number of virtual CPU cores allocated to the VM instance. |
| `ram_gb` | Total random-access memory assigned to the VM instance, in gigabytes. |
| `series_description` | Text describing the underlying processor family, architecture, and storage configuration of the VM series. |
| `prices_by_region[].region` | Geographic region slug corresponding to the pricing breakdown. |
| `prices_by_region[].available` | Boolean flag indicating if the instance size is available in the specified region. |
| `prices_by_region[].prices.pay_as_you_go` | Hourly rate in USD for standard on-demand execution. |
| `prices_by_region[].prices.spot` | Hourly rate in USD when using evictable spot capacity. |
| `prices_by_region[].prices.one_year_reserved` | Effective hourly rate in USD under a one-year reserved instance commitment, or null if unavailable. |

### Notes

- The `offer_id` parameter requires the format `^(linux|windows)-[a-z0-9-]+-(standard|basic|lowpriority)$` and can be retrieved using [azure-microsoft/list-vm-prices](list-vm-prices.md).
- Region identifiers in the `regions` array must match valid slugs from [azure-microsoft/list-regions](list-regions.md).
- A single request accepts up to five region slugs in the `regions` array.
- Pricing options that are not offered for the SKU within a specific region return `null`.
- Data comes from Azure retail pricing and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/azure-microsoft/get-vm-sku.json`](../../../catalog/models/azure-microsoft/get-vm-sku.json) · Store page: https://www.sandbase.ai/model/azure-microsoft/get-vm-sku
