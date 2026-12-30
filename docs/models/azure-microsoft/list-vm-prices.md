# Azure retail pricing List Vm Prices API: pricing, parameters and code examples

`azure-microsoft/list-vm-prices` · data API · Azure retail pricing · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/azure-retail-pricing.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=azure-microsoft%2Flist-vm-prices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get Azure virtual machine retail list prices joined with core counts and RAM by region, operating system, compute series, and workload category.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=azure-microsoft%2Flist-vm-prices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=azure-microsoft%2Flist-vm-prices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "azure-microsoft/list-vm-prices", "region": "europe-west"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('azure-microsoft/list-vm-prices', {'region': 'europe-west'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("azure-microsoft/list-vm-prices", {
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
	result, err := c.Run(ctx, "azure-microsoft/list-vm-prices", sandbase.Params{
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

Same call via the path form: `POST /v1/api/azure-microsoft/list-vm-prices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `os` | string |  | OS family of the price table (Linux = Ubuntu base image, Windows = Windows Server licence included).  |
| `limit` | number |  | Limit.  |
| `cursor` | string |  | `next_cursor` from the previous page. Pattern: ^[0-9]{1,6}$.  |
| `region` | string | yes | Region slug from list_regions, e.g. `europe-west`, `us-east`. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |
| `series` | string |  | Optional series filter (slug as returned in `series`, e.g. `dsv5`, `basv2`). Pattern: ^[a-z0-9-]+$.  |
| `category` | string |  | Optional workload category filter.  |
| `include_low_priority` | boolean |  | Also return legacy low-priority (Batch) offers.  |

## Details

Returns Azure virtual machine retail list prices joined with hardware specifications including core counts and RAM for a specified region and operating system. Requires a valid region slug, with optional parameters to filter by series, workload category, and operating system family.

### Use cases

- Comparing pay-as-you-go against 1-year and 3-year reserved instance rates for a target region.
- Evaluating savings plan and spot pricing options during cloud infrastructure budgeting.
- Filtering available VM instances by compute series and memory capacity to determine deployment costs.
- Calculating reduced licensing costs for Windows workloads using Azure Hybrid Benefit rates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/azure-microsoft/list-vm-prices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"region": "europe-west"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional workload category filter. |
| `cursor` | string | No | `next_cursor` from the previous page. Pattern: ^[0-9]{1,6}$. |
| `include_low_priority` | boolean | No | Also return legacy low-priority (Batch) offers. |
| `limit` | number | No | Limit. |
| `os` | string | No | OS family of the price table (Linux = Ubuntu base image, Windows = Windows Server licence included). |
| `region` | string | Yes | Region slug from list_regions, e.g. `europe-west`, `us-east`. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |
| `series` | string | No | Optional series filter (slug as returned in `series`, e.g. `dsv5`, `basv2`). Pattern: ^[a-z0-9-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "USD",
  "next_cursor": "50",
  "observed_at_ms": 1798475706398,
  "offers": [
    {
      "category": "generalpurpose",
      "cores": 16,
      "has_spot": true,
      "instance_name": "B16als v2",
      "is_constrained_core": false,
      "is_preview": false,
      "offer_id": "linux-b16alsv2-standard",
      "prices": {
        "five_year_reserved": null,
        "hybrid_benefit": null,
        "one_year_reserved": 0.3610730594,
        "one_year_savings_plan": 0.46512,
        "pay_as_you_go": 0.612,
        "spot": 0.5508,
        "three_year_reserved": 0.2325722983,
        "three_year_savings_plan": 0.3366
      },
      "ram_gb": 32,
      "series": "basv2",
      "size_slug": "b16alsv2",
      "tier": "standard"
    }
  ],
  "os": "linux",
  "region": "europe-west",
  "source_url": "https://azure.microsoft.com/en-us/pricing/details/virtual-machines/linux/",
  "total": 1497,
  "unit": "per hour",
  "unpriced_count": 25
}
```

### Response fields

| Field | Meaning |
|---|---|
| `offers[].instance_name` | The standard display name of the virtual machine size. |
| `offers[].cores` | The number of vCPU cores allocated to the instance. |
| `offers[].ram_gb` | The amount of memory allocated to the instance in gigabytes. |
| `offers[].prices.pay_as_you_go` | Hourly rate in USD for on-demand usage without term commitments. |
| `offers[].prices.spot` | Hourly rate in USD for Azure spot capacity, or null if spot is not supported. |
| `offers[].prices.one_year_reserved` | Effective hourly rate in USD under a one-year reserved instance commitment. |
| `offers[].prices.hybrid_benefit` | Hourly rate in USD with Azure Hybrid Benefit applied, primarily for Windows Server instances. |
| `unpriced_count` | Total count of VM sizes in the catalog that are not available or priced in the queried region. |
| `next_cursor` | Numeric offset token to supply in the cursor parameter for fetching the next page. |

### Notes

- Valid region identifiers can be retrieved using [azure-microsoft/list-regions](list-regions.md).
- Results paginate using the limit parameter and the numeric string returned in next_cursor.
- All prices represent hourly USD rates; VM sizes unavailable in the target region are excluded from offers and tallied in unpriced_count.
- Data comes from Azure retail pricing and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/azure-microsoft/list-vm-prices.json`](../../../catalog/models/azure-microsoft/list-vm-prices.json) · Store page: https://www.sandbase.ai/model/azure-microsoft/list-vm-prices
