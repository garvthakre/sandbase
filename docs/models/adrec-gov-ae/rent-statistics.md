# ADREC Abu Dhabi real estate market data Rent Statistics API: pricing, parameters and code examples

`adrec-gov-ae/rent-statistics` · data API · ADREC Abu Dhabi real estate market data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/adrec-abu-dhabi-real-estate-market-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=adrec-gov-ae%2Frent-statistics#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Rental market trends and rent-vs-sale comparisons for an area or segment.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=adrec-gov-ae%2Frent-statistics#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=adrec-gov-ae%2Frent-statistics#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "adrec-gov-ae/rent-statistics", "series": "rented_units"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('adrec-gov-ae/rent-statistics', {'series': 'rented_units'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("adrec-gov-ae/rent-statistics", {
  "series": "rented_units"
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
	result, err := c.Run(ctx, "adrec-gov-ae/rent-statistics", sandbase.Params{
		"series": "rented_units",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/adrec-gov-ae/rent-statistics` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows per result.  |
| `offset` | number |  | Skip this many rows (client-side slicing of the API's full series).  |
| `series` | string | yes | rented_units: resi-rented-units-by-period; rented_value: resi-rented-value-by-period; average_rent: resi-rent-prices-by-period; rent_vs_sale_prices: resi-rent-sale-prices-by-area.  |
| `district` | string |  | 'all' or one district (see list_lookup).  |
| `language` | string |  | Language of every string value the API returns (district, property type, ...); numbers are unchanged.  |
| `to_period` | string |  | Keep rows whose end_of_period is on or before this date (client-side). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `from_period` | string |  | Keep rows whose end_of_period is on or after this date (client-side). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `municipality` | string |  | 'all' or one municipality (see list_lookup).  |
| `property_type` | string |  | 'all' or one residential property type (see list_lookup).  |
| `property_layout` | string |  | 'all' or one layout (see list_lookup).  |

## Details

This API returns residential and commercial leasing statistics for Abu Dhabi, including active contract counts, total rental values, occupied units, and average rent figures. Requests require specifying a statistical series and can be filtered by municipality, district, property type, property layout, and reporting period dates.

### Use cases

- Tracking shifts in active residential lease volumes across different Abu Dhabi districts over time.
- Analyzing aggregate rental contract values in AED segmented by property type and unit size.
- Evaluating occupancy levels across specific master communities and commercial projects.
- Comparing average rental rates against sales benchmarks across distinct neighborhood segments.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/adrec-gov-ae/rent-statistics" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"series": "rented_units"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `district` | string | No | 'all' or one district (see list_lookup). |
| `from_period` | string | No | Keep rows whose end_of_period is on or after this date (client-side). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `language` | string | No | Language of every string value the API returns (district, property type, ...); numbers are unchanged. |
| `limit` | number | No | Rows per result. |
| `municipality` | string | No | 'all' or one municipality (see list_lookup). |
| `offset` | number | No | Skip this many rows (client-side slicing of the API's full series). |
| `property_layout` | string | No | 'all' or one layout (see list_lookup). |
| `property_type` | string | No | 'all' or one residential property type (see list_lookup). |
| `series` | string | Yes | rented_units: resi-rented-units-by-period; rented_value: resi-rented-value-by-period; average_rent: resi-rent-prices-by-period; rent_vs_sale_prices: resi-rent-sale-prices-by-area. |
| `to_period` | string | No | Keep rows whose end_of_period is on or before this date (client-side). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 200,
  "currency": "AED",
  "dashboard_url": "https://adrec.gov.ae/en/property_and_index/adrec-dashboard",
  "filters": {
    "district": "all",
    "from_period": null,
    "municipality": "all",
    "property_layout": "all",
    "property_type": "all",
    "to_period": null
  },
  "language": "en",
  "next_offset": 200,
  "observed_at_ms": 1798441893519,
  "offset": 0,
  "rows": [
    {
      "active_contracts": 2,
      "active_value_aed": 687500,
      "average_annual_rent_aed": null,
      "average_sale_price_aed": null,
      "community": "ICAD I",
      "district": "Abu Dhabi Industrial City",
      "end_of_period": "2023-12-31",
      "municipality": "Abu Dhabi City",
      "occupied_units": 2,
      "period_description": "2023",
      "project_name": "Abu Dhabi Business Hub",
      "property_layout": "large (500 to 1000 sqm)",
      "property_type": "office",
      "rent_type": null,
      "rented_units": null,
      "rented_value_aed": null,
      "rolling_average": null,
      "statistic_description": null,
      "statistic_value": null
    }
  ],
  "series": "rented_units",
  "source_url": "https://marketintel-api.quanta.ae/adrec/resi-rented-units-by-period?municipality=all&district=all&propertyType=all&propertyLayout=all&language=en",
  "total_rows": 26161
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_rows` | Total count of records available across the entire dataset matching the query filters. |
| `next_offset` | The offset number to pass in the subsequent query to retrieve the next page of records. |
| `rows[].active_contracts` | Count of registered lease contracts active during the specified reporting period. |
| `rows[].active_value_aed` | Total value of all active lease contracts within the segment, expressed in AED. |
| `rows[].occupied_units` | Number of occupied real estate units recorded in the segment during the period. |
| `rows[].end_of_period` | The closing date for the reporting timeframe formatted as YYYY-MM-DD. |
| `rows[].district` | Name of the district where the analyzed properties are located. |
| `rows[].property_layout` | Size tier or architectural layout category assigned to the property group. |
| `rows[].community` | Sub-locality or community name within the designated district. |

### Notes

- Valid filter inputs for municipality, district, property type, and property layout must match string values returned by [adrec-gov-ae/list-lookup](list-lookup.md).
- Date filters `from_period` and `to_period` evaluate against `end_of_period` and must use the `YYYY-MM-DD` format.
- Pagination is controlled using `limit` and `offset`, returning up to the specified limit while indicating progress via `total_rows` and `next_offset`.
- Fields such as `average_annual_rent_aed` and `average_sale_price_aed` will return `null` when querying series that only aggregate contract or unit counts.
- Data comes from ADREC Abu Dhabi real estate market data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/adrec-gov-ae/rent-statistics.json`](../../../catalog/models/adrec-gov-ae/rent-statistics.json) · Store page: https://www.sandbase.ai/model/adrec-gov-ae/rent-statistics
