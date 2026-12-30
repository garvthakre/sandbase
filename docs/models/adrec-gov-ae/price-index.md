# ADREC Abu Dhabi real estate market data Price Index API: pricing, parameters and code examples

`adrec-gov-ae/price-index` · data API · ADREC Abu Dhabi real estate market data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/adrec-abu-dhabi-real-estate-market-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=adrec-gov-ae%2Fprice-index#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Price-level trends for an area rather than individual transactions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=adrec-gov-ae%2Fprice-index#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=adrec-gov-ae%2Fprice-index#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "adrec-gov-ae/price-index", "index": "sale"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('adrec-gov-ae/price-index', {'index': 'sale'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("adrec-gov-ae/price-index", {
  "index": "sale"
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
	result, err := c.Run(ctx, "adrec-gov-ae/price-index", sandbase.Params{
		"index": "sale",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/adrec-gov-ae/price-index` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `index` | string | yes | sale: resi-sale-price-index-by-area; rent: resi-rent-price-index-by-area; office_rent/retail_rent/industrial_rent: *-rent-prices-by-period.  |
| `limit` | number |  | Rows per result.  |
| `offset` | number |  | Skip this many rows (client-side slicing of the API's full series).  |
| `district` | string |  | 'all' or an exact `district` value of the index series. For sale/rent the API's district dimension is zonal ('(all zones)', 'investment zones', 'non-investment zones'); a real district name returns zero rows plus a…  |
| `language` | string |  | Language of every string value the API returns (district, property type, ...); numbers are unchanged.  |
| `to_period` | string |  | Keep rows whose end_of_period is on or before this date (client-side). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `from_period` | string |  | Keep rows whose end_of_period is on or after this date (client-side). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `municipality` | string |  | 'all' or one municipality (see list_lookup).  |
| `property_type` | string |  | 'all' or one property type (industrial_rent only) (see list_lookup).  |

## Details

This API returns monthly price index series for Abu Dhabi real estate, covering residential sales and residential, office, retail, and industrial rentals relative to a January 2020 baseline of 100. Requests require selecting an index type such as 'sale' or 'rent', with optional filters for municipality, zone, property type, and date range.

### Use cases

- Tracking multi-year residential sale price growth across Abu Dhabi municipalities.
- Benchmarking commercial rent changes for retail, office, and industrial properties against historical baselines.
- Measuring year-over-year market momentum across designated investment zones versus non-investment zones.
- Incorporating regional macro property index trends into automated valuation and underwriting workflows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/adrec-gov-ae/price-index" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"index": "sale"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `district` | string | No | 'all' or an exact `district` value of the index series. For sale/rent the API's district dimension is zonal ('(all zones)', 'investment zones', 'non-investment zones'); a real district name returns zero rows plus a warning; unknown names are not_found. |
| `from_period` | string | No | Keep rows whose end_of_period is on or after this date (client-side). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `index` | string | Yes | sale: resi-sale-price-index-by-area; rent: resi-rent-price-index-by-area; office_rent/retail_rent/industrial_rent: *-rent-prices-by-period. |
| `language` | string | No | Language of every string value the API returns (district, property type, ...); numbers are unchanged. |
| `limit` | number | No | Rows per result. |
| `municipality` | string | No | 'all' or one municipality (see list_lookup). |
| `offset` | number | No | Skip this many rows (client-side slicing of the API's full series). |
| `property_type` | string | No | 'all' or one property type (industrial_rent only) (see list_lookup). |
| `to_period` | string | No | Keep rows whose end_of_period is on or before this date (client-side). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "base": "100 = 2020-01",
  "count": 200,
  "dashboard_url": "https://adrec.gov.ae/en/property_and_index/adrec-dashboard",
  "filters": {
    "district": "all",
    "from_period": null,
    "municipality": "all",
    "property_type": "all",
    "to_period": null
  },
  "index": "sale",
  "language": "en",
  "next_offset": 200,
  "observed_at_ms": 1798441892858,
  "offset": 0,
  "rows": [
    {
      "app_type": "(all sales)",
      "district": "(all zones)",
      "end_of_period": "2020-01-31",
      "index_value": 100,
      "index_yoy_change": null,
      "municipality": "Abu Dhabi City",
      "property_type": "(all property types)"
    }
  ],
  "source_url": "https://marketintel-api.quanta.ae/adrec/resi-sale-price-index-by-area?municipality=all&district=all&language=en",
  "total_rows": 581
}
```

### Response fields

| Field | Meaning |
|---|---|
| `base` | Baseline period and starting index level for the series, fixed at 100 in January 2020. |
| `total_rows` | Total count of records matching the requested filters across all pages. |
| `next_offset` | Row index to pass as the offset parameter in the subsequent request to retrieve the next page of results. |
| `rows[].end_of_period` | Closing date of the index observation period formatted as YYYY-MM-DD. |
| `rows[].index_value` | Numeric index level for the period, calculated relative to the base value of 100. |
| `rows[].index_yoy_change` | Percentage change in the index relative to the same period in the previous year, or null if historical comparison data is unavailable. |
| `rows[].municipality` | Municipality name for the series, such as 'Abu Dhabi City' or 'all'. |
| `rows[].district` | Zone classification for the index, such as '(all zones)', 'investment zones', or 'non-investment zones'. |
| `rows[].property_type` | Property classification included in the metric, or '(all property types)'. |

### Notes

- For residential sale and rent indices, the district parameter accepts zonal designations such as '(all zones)', 'investment zones', and 'non-investment zones' rather than specific neighborhood names.
- Results are paged using offset and limit; when more rows are available, next_offset contains the starting offset for the following page.
- Date filters from_period and to_period accept calendar dates formatted as YYYY-MM-DD to filter against rows[].end_of_period.
- Valid filter values for municipality, district, and property_type can be retrieved using [adrec-gov-ae/list-lookup](list-lookup.md).
- Data comes from ADREC Abu Dhabi real estate market data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/adrec-gov-ae/price-index.json`](../../../catalog/models/adrec-gov-ae/price-index.json) · Store page: https://www.sandbase.ai/model/adrec-gov-ae/price-index
