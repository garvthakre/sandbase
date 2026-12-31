# Azure Retail Prices Meter Details API: pricing, parameters and code examples

`prices-azure/get-meter` · data API · Azure Retail Prices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/azure-retail-prices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=prices-azure%2Fget-meter#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you have a `meter_id` (from search_prices, get_sku_prices, an Azure invoice or a cost export) and want its list price and the SKUs it covers.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=prices-azure%2Fget-meter#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=prices-azure%2Fget-meter#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "prices-azure/get-meter", "meter_id": "ae331802-83a5-4b9e-b287-85675f794e3d"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('prices-azure/get-meter', {'meter_id': 'ae331802-83a5-4b9e-b287-85675f794e3d'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("prices-azure/get-meter", {
  "meter_id": "ae331802-83a5-4b9e-b287-85675f794e3d"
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
	result, err := c.Run(ctx, "prices-azure/get-meter", sandbase.Params{
		"meter_id": "ae331802-83a5-4b9e-b287-85675f794e3d",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/prices-azure/get-meter` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `meter_id` | string | yes | Billing meter GUID. Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$.  |
| `currency_code` | string |  | Billing currency, ISO 4217. Default USD. Pattern: ^[A-Z]{3}$.  |
| `arm_region_name` | string |  | Optional ARM region slug (`eastus`) the meter belongs to. Meters are regional, and naming the region makes the lookup an indexed query (~0.2 s) instead of a catalog scan (~4 s). Pattern: ^[a-z0-9]{2,40}$.  |
| `include_savings_plan` | boolean |  | Request api-version 2023-01-01-preview to get `savings_plan` on eligible rows.  |

## Details

Returns all active Azure retail price records associated with a specific billing meter GUID. It requires a `meter_id` and accepts an optional region name, currency code, and savings plan toggle. Because multiple SKUs can share a single underlying billing meter, the endpoint returns an array of matching price entries.

### Use cases

- Look up list rates and covered SKUs using a meter GUID extracted from an Azure invoice or cost export file.
- Verify whether multiple related virtual machine sizes share the same billing meter and hourly consumption price.
- Find the current retail unit price and unit of measure for a specific meter ID discovered via [prices-azure/search-prices](search-prices.md).
- Identify which SKU and product IDs correspond to an unidentified meter ID when mapping historical usage records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/prices-azure/get-meter" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"meter_id": "ae331802-83a5-4b9e-b287-85675f794e3d"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `arm_region_name` | string | No | Optional ARM region slug (`eastus`) the meter belongs to. Meters are regional, and naming the region makes the lookup an indexed query (~0.2 s) instead of a catalog scan (~4 s). Pattern: ^[a-z0-9]{2,40}$. |
| `currency_code` | string | No | Billing currency, ISO 4217. Default USD. Pattern: ^[A-Z]{3}$. |
| `include_savings_plan` | boolean | No | Request api-version 2023-01-01-preview to get `savings_plan` on eligible rows. |
| `meter_id` | string | Yes | Billing meter GUID. Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "billing_currency": "USD",
  "count": 2,
  "items": [
    {
      "arm_region_name": "eastus",
      "arm_sku_name": "Standard_D2_v3",
      "currency_code": "USD",
      "effective_end_date": null,
      "effective_start_date": "2017-12-15T00:00:00Z",
      "is_primary_meter_region": true,
      "location": "US East",
      "meter_id": "ae331802-83a5-4b9e-b287-85675f794e3d",
      "meter_name": "D2 v3/D2s v3",
      "price_type": "Consumption",
      "product_id": "DZH318Z0BQ4K",
      "product_name": "Virtual Machines Dv3 Series",
      "reservation_term": null,
      "retail_price": 0.096,
      "savings_plan": null,
      "service_family": "Compute",
      "service_id": "DZH313Z7MMC8",
      "service_name": "Virtual Machines",
      "sku_id": "DZH318Z0BQ4K/00WV",
      "sku_name": "D2 v3",
      "tier_minimum_units": 0,
      "unit_of_measure": "1 Hour",
      "unit_price": 0.096
    }
  ],
  "meter_id": "ae331802-83a5-4b9e-b287-85675f794e3d",
  "meter_name": "D2 v3/D2s v3",
  "observed_at_ms": 1798474348059,
  "source_url": "https://prices.azure.com/api/retail/prices?$filter=meterId%20eq%20%27ae331802-83a5-4b9e-b287-85675f794e3d%27"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `meter_id` | The standard GUID string that uniquely identifies the billing meter. |
| `billing_currency` | Three-letter ISO 4217 currency code used for all monetary amounts in the response. |
| `count` | The total number of price items returned for this meter. |
| `items[].arm_sku_name` | The ARM resource identifier string for the SKU billed against this meter, such as `Standard_D2_v3`. |
| `items[].retail_price` | The standard undiscounted retail price charged per unit of measure, expressed as a decimal number. |
| `items[].unit_of_measure` | The unit baseline used for billing intervals, such as `1 Hour`. |
| `items[].effective_start_date` | An ISO 8601 timestamp indicating when this pricing tier became active. |
| `items[].is_primary_meter_region` | Boolean flag showing whether the item represents the primary regional entry for the meter. |
| `items[].product_id` | The internal Azure product catalog identifier string associated with the SKU. |

### Notes

- Providing `arm_region_name` targets an indexed regional query, reducing lookup time compared to scanning the global catalog.
- If the provided `meter_id` GUID does not exist in the Azure retail catalog, the API returns a `not_found` error.
- Set `include_savings_plan` to `true` if you need the `savings_plan` object populated on eligible reservation rows.
- To find meter identifiers from SKU names or service types instead of looking them up directly, use [prices-azure/search-prices](search-prices.md) or [prices-azure/get-sku-prices](get-sku-prices.md).
- Data comes from Azure Retail Prices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/prices-azure/get-meter.json`](../../../catalog/models/prices-azure/get-meter.json) · Store page: https://www.sandbase.ai/model/prices-azure/get-meter
