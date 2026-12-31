# Azure Retail Prices Regional SKU Rates API: pricing, parameters and code examples

`prices-azure/get-sku-prices` · data API · Azure Retail Prices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/azure-retail-prices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=prices-azure%2Fget-sku-prices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you know the ARM SKU (`Standard_D2s_v3`, `Premium_SSD_Managed_Disks_P30`) and the region; take `arm_sku_name` values from search_prices results.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=prices-azure%2Fget-sku-prices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=prices-azure%2Fget-sku-prices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "prices-azure/get-sku-prices", "arm_region_name": "eastus", "arm_sku_name": "Standard_D2_v3"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('prices-azure/get-sku-prices', {'arm_region_name': 'eastus', 'arm_sku_name': 'Standard_D2_v3'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("prices-azure/get-sku-prices", {
  "arm_region_name": "eastus",
  "arm_sku_name": "Standard_D2_v3"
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
	result, err := c.Run(ctx, "prices-azure/get-sku-prices", sandbase.Params{
		"arm_region_name": "eastus",
		"arm_sku_name": "Standard_D2_v3",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/prices-azure/get-sku-prices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `price_type` | string |  | Restrict to one price type; omit for all.  |
| `arm_sku_name` | string | yes | Exact `armSkuName`, e.g. `Standard_D2s_v3`. Pattern: ^[A-Za-z0-9_.-]{1,120}$.  |
| `currency_code` | string |  | Billing currency, ISO 4217. Default USD. Pattern: ^[A-Z]{3}$.  |
| `arm_region_name` | string | yes | ARM region slug, e.g. `eastus`. Pattern: ^[a-z0-9]{2,40}$.  |
| `include_savings_plan` | boolean |  | Request api-version 2023-01-01-preview to get `savings_plan` on eligible rows.  |

## Details

This endpoint returns all retail price records for a specific Azure Resource Manager (ARM) SKU within a given region. It requires an ARM region slug and an exact ARM SKU name, with optional filters for price types, billing currency, and savings plan rates. If the SKU has no active pricing rows in the specified region, the endpoint returns a not found status.

### Use cases

- Compare standard on-demand, low-priority, and Dev/Test rates for a specific virtual machine SKU.
- Calculate hourly compute and storage costs for resource sizing in cloud cost estimation engines.
- Map ARM SKU names to their corresponding billing meter IDs and product catalog IDs.
- Evaluate regional price variations for a single SKU by making parallel calls across region slugs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/prices-azure/get-sku-prices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"arm_region_name": "eastus", "arm_sku_name": "Standard_D2_v3"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `arm_region_name` | string | Yes | ARM region slug, e.g. `eastus`. Pattern: ^[a-z0-9]{2,40}$. |
| `arm_sku_name` | string | Yes | Exact `armSkuName`, e.g. `Standard_D2s_v3`. Pattern: ^[A-Za-z0-9_.-]{1,120}$. |
| `currency_code` | string | No | Billing currency, ISO 4217. Default USD. Pattern: ^[A-Z]{3}$. |
| `include_savings_plan` | boolean | No | Request api-version 2023-01-01-preview to get `savings_plan` on eligible rows. |
| `price_type` | string | No | Restrict to one price type; omit for all. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "arm_region_name": "eastus",
  "arm_sku_name": "Standard_D2_v3",
  "billing_currency": "USD",
  "count": 13,
  "items": [
    {
      "arm_region_name": "eastus",
      "arm_sku_name": "Standard_D2_v3",
      "currency_code": "USD",
      "effective_end_date": null,
      "effective_start_date": "2018-06-01T00:00:00Z",
      "is_primary_meter_region": true,
      "location": "US East",
      "meter_id": "2c872941-5870-447f-a296-b394ebf018c6",
      "meter_name": "D2 v3/D2s v3 Low Priority",
      "price_type": "Consumption",
      "product_id": "DZH318Z0BPVL",
      "product_name": "Virtual Machines Dv3 Series Windows",
      "reservation_term": null,
      "retail_price": 0.075,
      "savings_plan": null,
      "service_family": "Compute",
      "service_id": "DZH313Z7MMC8",
      "service_name": "Virtual Machines",
      "sku_id": "DZH318Z0BPVL/005X",
      "sku_name": "D2 v3 Low Priority",
      "tier_minimum_units": 0,
      "unit_of_measure": "1 Hour",
      "unit_price": 0.075
    }
  ],
  "location": "US East",
  "observed_at_ms": 1798474348273,
  "source_url": "https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27eastus%27%20and%20armSkuName%20eq%20%27Standard_D2_v3%27"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `arm_region_name` | The ARM region identifier slug, such as eastus. |
| `arm_sku_name` | The exact ARM resource SKU identifier queried. |
| `count` | The total number of pricing records returned for this SKU and region combination. |
| `items[].meter_name` | The descriptive name of the billing meter associated with the SKU rate. |
| `items[].price_type` | The pricing tier type, such as Consumption or DevTestConsumption. |
| `items[].retail_price` | The nominal retail rate per unit in the specified billing currency. |
| `items[].unit_of_measure` | The billing consumption interval or unit, such as 1 Hour. |
| `items[].effective_start_date` | The ISO 8601 UTC timestamp indicating when the pricing tier took effect. |
| `items[].product_name` | The commercial product name under which this SKU is grouped. |

### Notes

- You can discover valid input values for `arm_sku_name` by querying [prices-azure/search-prices](search-prices.md).
- To retrieve details for a single meter ID extracted from `items[].meter_id`, use [prices-azure/get-meter](get-meter.md).
- Currency defaults to USD if `currency_code` is omitted; when supplied, it must be a three-letter ISO 4217 code.
- Enable `include_savings_plan` to populate the `savings_plan` object for supported compute resources.
- Data comes from Azure Retail Prices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/prices-azure/get-sku-prices.json`](../../../catalog/models/prices-azure/get-sku-prices.json) · Store page: https://www.sandbase.ai/model/prices-azure/get-sku-prices
