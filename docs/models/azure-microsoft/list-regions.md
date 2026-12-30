# Azure retail pricing List Regions API: pricing, parameters and code examples

`azure-microsoft/list-regions` · data API · Azure retail pricing · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/azure-retail-pricing.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=azure-microsoft%2Flist-regions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

First call: find the `region` slug (for list_vm_prices, get_vm_sku, get_avd_pricing) or the `arm_region_name` (for search_retail_prices) for a place.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=azure-microsoft%2Flist-regions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=azure-microsoft%2Flist-regions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "azure-microsoft/list-regions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('azure-microsoft/list-regions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("azure-microsoft/list-regions", {});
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
	result, err := c.Run(ctx, "azure-microsoft/list-regions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/azure-microsoft/list-regions` with the body above minus `model`.

## Details

This endpoint returns the Azure region catalog organized by geographic market, including region display names, URL slugs, and Azure Resource Manager identifiers. It accepts an empty request body and requires no input parameters.

### Use cases

- Find the region slug needed to query virtual machine rates using azure-microsoft/list-vm-prices.
- Resolve an ARM region name like 'centralus' to filter queries in azure-microsoft/search-retail-prices.
- Populate regional dropdown menus and location pickers in internal cloud provisioning tools.
- Enumerate all active Azure pricing regions to audit multi-region infrastructure costs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/azure-microsoft/list-regions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "geographies": [
    {
      "name": "United States",
      "regions": [
        {
          "arm_region_name": "centralus",
          "name": "Central US",
          "slug": "us-central"
        }
      ],
      "slug": "united-states"
    }
  ],
  "observed_at_ms": 1798475703146,
  "region_count": 62,
  "source_url": "https://azure.microsoft.com/api/v2/pricing/calculator/regions/?culture=en-us"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `geographies[]` | List of geographical groups containing regional data centers. |
| `geographies[].name` | Human-readable name of the geographic area, such as 'United States'. |
| `geographies[].slug` | URL-friendly identifier string for the geography. |
| `geographies[].regions[]` | List of individual Azure regions available within the geography. |
| `geographies[].regions[].name` | Human-readable display name of the region, such as 'Central US'. |
| `geographies[].regions[].slug` | Identifier slug used as the region parameter for pricing and SKU endpoints. |
| `geographies[].regions[].arm_region_name` | Azure Resource Manager (ARM) region identifier, formatted in lowercase without spaces. |
| `region_count` | Total count of active Azure regions returned across all geographies. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the region catalog was observed. |
| `source_url` | Source URL from the Azure pricing calculator API used to retrieve the catalog. |

### Notes

- This endpoint takes an empty JSON object `{}` as the request payload.
- The complete catalog is returned in a single response with no pagination.
- Use the `slug` value when querying [azure-microsoft/list-vm-prices](list-vm-prices.md) or [azure-microsoft/get-vm-sku](get-vm-sku.md).
- Use the `arm_region_name` value when querying location filters in [azure-microsoft/search-retail-prices](search-retail-prices.md).
- Data comes from Azure retail pricing and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/azure-microsoft/list-regions.json`](../../../catalog/models/azure-microsoft/list-regions.json) · Store page: https://www.sandbase.ai/model/azure-microsoft/list-regions
