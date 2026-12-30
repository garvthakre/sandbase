# Azure Retail Prices Search Prices API: pricing, parameters and code examples

`prices-azure/search-prices` · data API · Azure Retail Prices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/azure-retail-prices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=prices-azure%2Fsearch-prices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here for any 'what does X cost on Azure in region Y' question: Synapse dedicated SQL pool DWUs, virtual machine sizes, managed disks, storage tiers.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=prices-azure%2Fsearch-prices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=prices-azure%2Fsearch-prices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "prices-azure/search-prices", "arm_region_name": "eastus", "arm_sku_name": "Standard_D2s_v3"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('prices-azure/search-prices', {'arm_region_name': 'eastus', 'arm_sku_name': 'Standard_D2s_v3'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("prices-azure/search-prices", {
  "arm_region_name": "eastus",
  "arm_sku_name": "Standard_D2s_v3"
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
	result, err := c.Run(ctx, "prices-azure/search-prices", sandbase.Params{
		"arm_region_name": "eastus",
		"arm_sku_name": "Standard_D2s_v3",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/prices-azure/search-prices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `meter_id` | string |  | Billing meter GUID (`meterId eq`). Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$.  |
| `sku_name` | string |  | Exact `skuName`, e.g. `D2s v3`, `P30 LRS`, `DW500c`.  |
| `price_type` | string |  | `priceType eq`: Consumption (salary-as-you-go, spot, low priority), DevTestConsumption or Reservation. Omit for all types. Narrow a Reservation listing with a product or SKU filter.  |
| `arm_sku_name` | string |  | Exact `armSkuName`, e.g. `Standard_D2s_v3`, `Premium_SSD_Managed_Disks_P30`. Pattern: ^[A-Za-z0-9_.-]{1,120}$.  |
| `continuation` | string |  | `continuation` from the previous page (the API's `$skip` offset). return the same filters again. Pattern: ^[0-9]{1,9}$.  |
| `product_name` | string |  | Exact `productName`, e.g. `Premium SSD Managed Disks`, `Azure Synapse Analytics Dedicated SQL Pool`. Mutually exclusive with `product_name_contains`.  |
| `service_name` | string |  | Exact `serviceName`, e.g. `Virtual Machines`, `Storage`, `Azure Synapse Analytics`.  |
| `currency_code` | string |  | Billing currency (`currencyCode`), ISO 4217. Default USD; EUR verified. Pattern: ^[A-Z]{3}$.  |
| `service_family` | string |  | Exact `serviceFamily`, e.g. `Compute`, `Storage`, `Analytics`.  |
| `arm_region_name` | string |  | ARM region slug (`armRegionName eq`), e.g. `eastus`, `westeurope`. Unknown regions return an empty result, not an error. Pattern: ^[a-z0-9]{2,40}$.  |
| `include_savings_plan` | boolean |  | Request api-version 2023-01-01-preview, which adds `savings_plan` (1 Year / 3 Years) to eligible Consumption rows.  |
| `product_name_contains` | string |  | Substring of `productName` (OData `contains(productName, ...)`). Mutually exclusive with `product_name`.  |
| `primary_meter_region_only` | boolean |  | return `meterRegion='primary'`: only rows where the region is the meter's primary region.  |

## Details

This API searches Azure retail pricing records filtered by region, service, product, SKU, and meter identifiers. Queries require at least one selective parameter such as a service, family, product, SKU, or meter ID. Results return tiered billing rates, unit definitions, and currency information for matching resources.

### Use cases

- Look up hourly on-demand and spot rates for specific Azure virtual machine sizes across different regions.
- Retrieve storage tier and provisioned capacity rates for managed disks using exact SKU names.
- Compare standard Consumption, DevTest, and Reservation rates for dedicated SQL pool units.
- Collect unique meter IDs and ARM SKU names to query dedicated detail endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/prices-azure/search-prices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"arm_region_name": "eastus", "arm_sku_name": "Standard_D2s_v3"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `arm_region_name` | string | No | ARM region slug (`armRegionName eq`), e.g. `eastus`, `westeurope`. Unknown regions return an empty result, not an error. Pattern: ^[a-z0-9]{2,40}$. |
| `arm_sku_name` | string | No | Exact `armSkuName`, e.g. `Standard_D2s_v3`, `Premium_SSD_Managed_Disks_P30`. Pattern: ^[A-Za-z0-9_.-]{1,120}$. |
| `continuation` | string | No | `continuation` from the previous page (the API's `$skip` offset). return the same filters again. Pattern: ^[0-9]{1,9}$. |
| `currency_code` | string | No | Billing currency (`currencyCode`), ISO 4217. Default USD; EUR verified. Pattern: ^[A-Z]{3}$. |
| `include_savings_plan` | boolean | No | Request api-version 2023-01-01-preview, which adds `savings_plan` (1 Year / 3 Years) to eligible Consumption rows. |
| `meter_id` | string | No | Billing meter GUID (`meterId eq`). Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$. |
| `price_type` | string | No | `priceType eq`: Consumption (salary-as-you-go, spot, low priority), DevTestConsumption or Reservation. Omit for all types. Narrow a Reservation listing with a product or SKU filter. |
| `primary_meter_region_only` | boolean | No | return `meterRegion='primary'`: only rows where the region is the meter's primary region. |
| `product_name` | string | No | Exact `productName`, e.g. `Premium SSD Managed Disks`, `Azure Synapse Analytics Dedicated SQL Pool`. Mutually exclusive with `product_name_contains`. |
| `product_name_contains` | string | No | Substring of `productName` (OData `contains(productName, ...)`). Mutually exclusive with `product_name`. |
| `service_family` | string | No | Exact `serviceFamily`, e.g. `Compute`, `Storage`, `Analytics`. |
| `service_name` | string | No | Exact `serviceName`, e.g. `Virtual Machines`, `Storage`, `Azure Synapse Analytics`. |
| `sku_name` | string | No | Exact `skuName`, e.g. `D2s v3`, `P30 LRS`, `DW500c`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "billing_currency": "USD",
  "continuation": null,
  "count": 9,
  "customer_entity_id": "Default",
  "customer_entity_type": "Retail",
  "items": [
    {
      "arm_region_name": "eastus",
      "arm_sku_name": "Standard_D2s_v3",
      "currency_code": "USD",
      "effective_end_date": null,
      "effective_start_date": "2018-06-01T00:00:00Z",
      "is_primary_meter_region": false,
      "location": "US East",
      "meter_id": "2c872941-5870-447f-a296-b394ebf018c6",
      "meter_name": "D2s v3 Low Priority",
      "price_type": "Consumption",
      "product_id": "DZH318Z0BPWD",
      "product_name": "Virtual Machines DSv3 Series Windows",
      "reservation_term": null,
      "retail_price": 0.075,
      "savings_plan": null,
      "service_family": "Compute",
      "service_id": "DZH313Z7MMC8",
      "service_name": "Virtual Machines",
      "sku_id": "DZH318Z0BPWD/00FP",
      "sku_name": "D2s v3 Low Priority",
      "tier_minimum_units": 0,
      "unit_of_measure": "1 Hour",
      "unit_price": 0.075
    }
  ],
  "next_page_link": null,
  "observed_at_ms": 1798477436766,
  "query": {
    "api_version": null,
    "currency_code": "USD",
    "filter": "armRegionName eq 'eastus' and armSkuName eq 'Standard_D2s_v3'",
    "meter_region": null,
    "skip": 0
  },
  "source_url": "https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27eastus%27%20and%20armSkuName%20eq%20%27Standard_D2s_v3%27"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `billing_currency` | Three-letter ISO 4217 currency code used for all monetary amounts in the response. |
| `continuation` | Numeric offset token used to fetch the next page of results, or null when on the final page. |
| `count` | Number of price items returned in the current response page, up to a maximum of 1000. |
| `items[].arm_region_name` | Target Azure Resource Manager region slug, such as eastus or westeurope. |
| `items[].meter_id` | Unique UUID assigned to the billing meter. |
| `items[].price_type` | Pricing model tier, such as Consumption, DevTestConsumption, or Reservation. |
| `items[].unit_price` | Rate charged per billing increment, expressed as a decimal number in the specified billing currency. |
| `items[].unit_of_measure` | Billing measurement increment for the rate, such as 1 Hour. |
| `items[].effective_start_date` | ISO 8601 UTC timestamp indicating when the specific pricing record took effect. |

### Notes

- At least one selective filter (`service_name`, `service_family`, `product_name`, `product_name_contains`, `sku_name`, `arm_sku_name`, or `meter_id`) must be provided with each query.
- Pagination is handled via the `continuation` parameter, returning up to 1000 items per page; pass the returned offset integer with the same query filters to fetch subsequent rows.
- Requests are limited to 10 calls per 60 seconds per client IP, returning an HTTP 429 status code if exceeded.
- Extract an `arm_sku_name` from the items array to query [prices-azure/get-sku-prices](get-sku-prices.md), or take a `meter_id` to look up meter specifics with [prices-azure/get-meter](get-meter.md).
- Data comes from Azure Retail Prices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/prices-azure/search-prices.json`](../../../catalog/models/prices-azure/search-prices.json) · Store page: https://www.sandbase.ai/model/prices-azure/search-prices
