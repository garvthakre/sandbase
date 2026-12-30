# Azure retail pricing Search Retail Prices API: pricing, parameters and code examples

`azure-microsoft/search-retail-prices` · data API · Azure retail pricing · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/azure-retail-pricing.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=azure-microsoft%2Fsearch-retail-prices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Official meter-level prices, meter ids, reservation and savings plan rates, or non-USD list prices (currency_code).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=azure-microsoft%2Fsearch-retail-prices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=azure-microsoft%2Fsearch-retail-prices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "azure-microsoft/search-retail-prices", "arm_region_name": "westeurope", "arm_sku_name": "Standard_D2s_v5"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('azure-microsoft/search-retail-prices', {'arm_region_name': 'westeurope', 'arm_sku_name': 'Standard_D2s_v5'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("azure-microsoft/search-retail-prices", {
  "arm_region_name": "westeurope",
  "arm_sku_name": "Standard_D2s_v5"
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
	result, err := c.Run(ctx, "azure-microsoft/search-retail-prices", sandbase.Params{
		"arm_region_name": "westeurope",
		"arm_sku_name": "Standard_D2s_v5",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/azure-microsoft/search-retail-prices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | `next_cursor` from the previous page. Pattern: ^[0-9]{1,9}$.  |
| `sku_name` | string |  | `skuName eq`.  |
| `meter_name` | string |  | `meterName eq`.  |
| `price_type` | string |  | `priceType eq`.  |
| `arm_sku_name` | string |  | `armSkuName eq`, e.g. `Standard_D2s_v5`.  |
| `product_name` | string |  | `productName eq`, e.g. `Virtual Machines Dsv5 Series`.  |
| `service_name` | string |  | `serviceName eq`, e.g. `Virtual Machines`, `Storage`.  |
| `currency_code` | string |  | Billing currency for the returned prices (default USD). Pattern: ^[A-Z]{3}$.  |
| `service_family` | string |  | `serviceFamily eq`, e.g. `Compute`.  |
| `arm_region_name` | string |  | `armRegionName eq`, e.g. `westeurope` (see list_regions.arm_region_name). Pattern: ^[a-z0-9]+$.  |

## Details

This API queries official Azure retail price meters filtered by properties such as region, SKU, service, and product name. It returns consumption, reservation, and savings plan rates along with meter identifiers and effective dates. Narrow filters like ARM SKU and region names are recommended to avoid broad result sets.

### Use cases

- Look up hourly consumption rates and reservation terms for a specific virtual machine SKU in an Azure region.
- Retrieve meter IDs and associated product details to map cloud billing records against official retail meters.
- Check multi-year savings plan rates for target compute resources.
- Fetch Azure retail price lists in non-USD currencies using three-letter currency codes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/azure-microsoft/search-retail-prices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"arm_region_name": "westeurope", "arm_sku_name": "Standard_D2s_v5"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `arm_region_name` | string | No | `armRegionName eq`, e.g. `westeurope` (see list_regions.arm_region_name). Pattern: ^[a-z0-9]+$. |
| `arm_sku_name` | string | No | `armSkuName eq`, e.g. `Standard_D2s_v5`. |
| `currency_code` | string | No | Billing currency for the returned prices (default USD). Pattern: ^[A-Z]{3}$. |
| `cursor` | string | No | `next_cursor` from the previous page. Pattern: ^[0-9]{1,9}$. |
| `meter_name` | string | No | `meterName eq`. |
| `price_type` | string | No | `priceType eq`. |
| `product_name` | string | No | `productName eq`, e.g. `Virtual Machines Dsv5 Series`. |
| `service_family` | string | No | `serviceFamily eq`, e.g. `Compute`. |
| `service_name` | string | No | `serviceName eq`, e.g. `Virtual Machines`, `Storage`. |
| `sku_name` | string | No | `skuName eq`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "billing_currency": "USD",
  "count": 11,
  "items": [
    {
      "arm_region_name": "westeurope",
      "arm_sku_name": "Standard_D2s_v5",
      "currency_code": "USD",
      "effective_start_date": "2021-11-01T00:00:00Z",
      "is_primary_meter_region": true,
      "location": "EU West",
      "meter_id": "0561adcb-1c48-542e-9e0c-10dea22fc392",
      "meter_name": "D2s v5",
      "price_type": "Consumption",
      "product_id": "DZH318Z08M9W",
      "product_name": "Virtual Machines Dsv5 Series",
      "reservation_term": null,
      "retail_price": 0.115,
      "savings_plan": [
        {
          "retail_price": 0.06325,
          "term": "3 Years",
          "unit_price": 0.06325
        }
      ],
      "service_family": "Compute",
      "service_id": "DZH313Z7MMC8",
      "service_name": "Virtual Machines",
      "sku_id": "DZH318Z08M9W/0092",
      "sku_name": "Standard_D2s_v5",
      "tier_minimum_units": 0,
      "unit_of_measure": "1 Hour",
      "unit_price": 0.115
    }
  ],
  "next_cursor": null,
  "observed_at_ms": 1798478196618,
  "source_url": "https://prices.azure.com/api/retail/prices?api-version=2023-01-01-preview&%24filter=armRegionName+eq+%27westeurope%27+and+armSkuName+eq+%27Standard_D2s_v5%27"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `billing_currency` | Three-letter ISO currency code applied to all price values in the response, such as USD. |
| `count` | Total number of meter records returned on the current page. |
| `items[].meter_id` | Unique UUID assigned to the billing meter. |
| `items[].price_type` | Billing model for the meter, such as Consumption or Reservation. |
| `items[].retail_price` | Standard retail price per billing unit in the specified billing currency. |
| `items[].unit_of_measure` | Billing increment for the meter, such as 1 Hour. |
| `items[].reservation_term` | Duration commitment required for reservation rates, such as 1 Year or 3 Years (null for consumption pricing). |
| `items[].savings_plan[]` | List of available savings plan terms and their associated discounted unit and retail prices. |
| `items[].effective_start_date` | ISO 8601 UTC timestamp indicating when the specified pricing tier takes effect. |
| `next_cursor` | Offset token to pass as cursor to retrieve the next page of up to 1,000 results, or null when at the final page. |

### Notes

- Region names must match Azure Resource Manager identifiers (e.g., `westeurope`), which can be verified using [azure-microsoft/list-regions](list-regions.md).
- Pagination proceeds in batches of up to 1,000 meters; provide the returned `next_cursor` value in the `cursor` query parameter to fetch subsequent pages.
- An empty `items` array with a `count` of 0 is returned when no meters match, including cases where an invalid or unrecognized region or SKU is provided.
- Data comes from Azure retail pricing and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/azure-microsoft/search-retail-prices.json`](../../../catalog/models/azure-microsoft/search-retail-prices.json) · Store page: https://www.sandbase.ai/model/azure-microsoft/search-retail-prices
