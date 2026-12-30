# ADREC Abu Dhabi real estate market data Sales Statistics API: pricing, parameters and code examples

`adrec-gov-ae/sales-statistics` · data API · ADREC Abu Dhabi real estate market data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/adrec-abu-dhabi-real-estate-market-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=adrec-gov-ae%2Fsales-statistics#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Market-level trends over time.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=adrec-gov-ae%2Fsales-statistics#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=adrec-gov-ae%2Fsales-statistics#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "adrec-gov-ae/sales-statistics", "series": "transactions_by_type"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('adrec-gov-ae/sales-statistics', {'series': 'transactions_by_type'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("adrec-gov-ae/sales-statistics", {
  "series": "transactions_by_type"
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
	result, err := c.Run(ctx, "adrec-gov-ae/sales-statistics", sandbase.Params{
		"series": "transactions_by_type",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/adrec-gov-ae/sales-statistics` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows per result.  |
| `offset` | number |  | Skip this many rows (client-side slicing of the API's full series).  |
| `series` | string | yes | residential_unit_sales: resi-sale-transactions-by-period; sales_by_asset_class: total-sales-by-asset-class; transactions_by_type: total-transactions-by-type; residential_financing: resi-financing-by-period.  |
| `district` | string |  | 'all' or one district (see list_lookup).  |
| `language` | string |  | Language of every string value the API returns (district, property type, ...); numbers are unchanged.  |
| `statistic` | string |  | Value in AED or number of transactions (not for residential_financing).  |
| `to_period` | string |  | Keep rows whose end_of_period is on or before this date (client-side). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `asset_class` | string |  | 'all' or one asset class (sales_by_asset_class, transactions_by_type) (see list_lookup).  |
| `from_period` | string |  | Keep rows whose end_of_period is on or after this date (client-side). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `municipality` | string |  | 'all' or one municipality (see list_lookup).  |
| `project_name` | string |  | 'all' or one project name (residential_unit_sales, sales_by_asset_class, residential_financing) (see list_lookup).  |
| `property_type` | string |  | 'all' or one property type (not for transactions_by_type) (see list_lookup).  |
| `property_layout` | string |  | 'all' or one layout (residential_unit_sales only) (see list_lookup).  |
| `time_aggregation` | string |  | Time aggregation.  |
| `transaction_type` | string |  | transactions_by_type only.  |
| `sale_application_type` | string |  | residential_financing only.  |

## Details

This API returns aggregated historical real estate sales statistics for Abu Dhabi across residential unit sales, asset classes, transaction types, and financing structures. It outputs time-series metrics aggregated monthly, quarterly, or yearly either as transaction counts or total values in AED. Requests require selecting a target data series and time aggregation, with optional filters for location, project, layout, and property type.

### Use cases

- Tracking total annual residential sales value and volume across different property types like apartments and villas.
- Comparing mortgage-financed purchases against cash sales to analyze buyer financing trends over time.
- Evaluating historical sales momentum within specific districts or real estate development projects.
- Monitoring shifts in transaction activity across commercial, residential, and industrial asset classes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/adrec-gov-ae/sales-statistics" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asset_class": "residential", "series": "transactions_by_type", "statistic": "AED", "time_aggregation": "yearly", "transaction_type": "sales"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asset_class` | string | No | 'all' or one asset class (sales_by_asset_class, transactions_by_type) (see list_lookup). |
| `district` | string | No | 'all' or one district (see list_lookup). |
| `from_period` | string | No | Keep rows whose end_of_period is on or after this date (client-side). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `language` | string | No | Language of every string value the API returns (district, property type, ...); numbers are unchanged. |
| `limit` | number | No | Rows per result. |
| `municipality` | string | No | 'all' or one municipality (see list_lookup). |
| `offset` | number | No | Skip this many rows (client-side slicing of the API's full series). |
| `project_name` | string | No | 'all' or one project name (residential_unit_sales, sales_by_asset_class, residential_financing) (see list_lookup). |
| `property_layout` | string | No | 'all' or one layout (residential_unit_sales only) (see list_lookup). |
| `property_type` | string | No | 'all' or one property type (not for transactions_by_type) (see list_lookup). |
| `sale_application_type` | string | No | residential_financing only. |
| `series` | string | Yes | residential_unit_sales: resi-sale-transactions-by-period; sales_by_asset_class: total-sales-by-asset-class; transactions_by_type: total-transactions-by-type; residential_financing: resi-financing-by-period. |
| `statistic` | string | No | Value in AED or number of transactions (not for residential_financing). |
| `time_aggregation` | string | No | Time aggregation. |
| `to_period` | string | No | Keep rows whose end_of_period is on or before this date (client-side). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `transaction_type` | string | No | transactions_by_type only. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 77,
  "currency": "AED",
  "dashboard_url": "https://adrec.gov.ae/en/property_and_index/adrec-dashboard",
  "filters": {
    "asset_class": "residential",
    "district": "all",
    "from_period": null,
    "municipality": "all",
    "project_name": "all",
    "property_layout": "all",
    "property_type": "all",
    "sale_application_type": "all",
    "statistic": "AED",
    "time_aggregation": "yearly",
    "to_period": null,
    "transaction_type": "sales"
  },
  "language": "en",
  "next_offset": null,
  "observed_at_ms": 1798442972591,
  "offset": 0,
  "rows": [
    {
      "asset_class": "residential",
      "asset_sort": 1,
      "cash_sales": null,
      "community": null,
      "district": null,
      "end_of_period": "2019-12-31",
      "financed_sales": null,
      "financed_share": null,
      "municipality": null,
      "period_description": "2019",
      "project_name": null,
      "property_layout": null,
      "property_type": "apartment",
      "sale_application_type": null,
      "statistic_description": "value (AED)",
      "statistic_time_aggregation": "yearly",
      "statistic_value": 5696325753.07,
      "total_sales": null,
      "txn_sort": 1,
      "txn_type": "sales"
    }
  ],
  "series": "transactions_by_type",
  "source_url": "https://marketintel-api.quanta.ae/adrec/total-transactions-by-type?txnType=sales&assetClass=residential&statisticTimeAggregation=yearly&statisticDescription=...",
  "total_rows": 77
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of rows returned in the current response. |
| `total_rows` | Total number of aggregated period rows matching the query criteria. |
| `currency` | Monetary currency applied to financial statistics, such as AED. |
| `rows[].end_of_period` | Calendar end date of the aggregation window formatted as YYYY-MM-DD. |
| `rows[].period_description` | Label for the time period, such as the calendar year or quarter. |
| `rows[].property_type` | Classification of the property, such as apartment, duplex, or residential plot. |
| `rows[].statistic_value` | Numeric output for the period, indicating either total monetary amount or transaction count. |
| `rows[].statistic_description` | Description of the measurement unit for the statistic value, such as value (AED). |
| `rows[].txn_type` | Type of real estate transaction recorded, such as sales or mortgages. |

### Notes

- Valid filter values for parameters such as municipality, district, project_name, and property_type must be retrieved from [adrec-gov-ae/list-lookup](list-lookup.md).
- Use from_period and to_period with YYYY-MM-DD date strings to restrict the date range returned by the full time series.
- Pagination is controlled using the offset and limit parameters when total_rows exceeds the default response size.
- Columns specific to other series configurations (such as cash_sales, financed_sales, or community) will return null when querying total transactions by type.
- Data comes from ADREC Abu Dhabi real estate market data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/adrec-gov-ae/sales-statistics.json`](../../../catalog/models/adrec-gov-ae/sales-statistics.json) · Store page: https://www.sandbase.ai/model/adrec-gov-ae/sales-statistics
