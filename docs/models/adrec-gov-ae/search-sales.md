# ADREC Abu Dhabi real estate market data Search Sales API: pricing, parameters and code examples

`adrec-gov-ae/search-sales` · data API · ADREC Abu Dhabi real estate market data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/adrec-abu-dhabi-real-estate-market-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=adrec-gov-ae%2Fsearch-sales#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Transaction-level sales evidence for an area, project or property segment.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=adrec-gov-ae%2Fsearch-sales#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=adrec-gov-ae%2Fsearch-sales#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "adrec-gov-ae/search-sales"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('adrec-gov-ae/search-sales', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("adrec-gov-ae/search-sales", {});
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
	result, err := c.Run(ctx, "adrec-gov-ae/search-sales", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/adrec-gov-ae/search-sales` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 0-based page number; `next_page` of the previous result.  |
| `size` | number |  | Size.  |
| `sort_by` | string |  | Server-side sort column; default is the API's own order (newest first).  |
| `to_date` | string |  | Latest sale application date (inclusive), YYYY-MM-DD; defaults to today. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `district` | array |  | District names (districts lookup).  |
| `language` | string |  | Language of every string value the API returns (district, property type, ...); numbers are unchanged.  |
| `community` | array |  | Community names (communities lookup).  |
| `from_date` | string |  | Earliest sale application date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `sort_order` | string |  | Sort order.  |
| `asset_class` | array |  | residential, commercial, other.  |
| `municipality` | string |  | 'all' or a municipalities lookup value. Only honoured when no list filter is set (same API limitation as sale_application_type); use `district` to narrow a filtered search.  |
| `project_name` | array |  | Project names (project-names lookup).  |
| `property_type` | array |  | Property types (property-types lookup with chart_type RECENT_SALES).  |
| `sale_sequence` | array |  | primary and/or secondary.  |
| `property_layout` | array |  | Layouts (property-layouts lookup), e.g. '2 beds'.  |
| `sale_application_type` | string |  | Only honoured when no list filter (district, community, ...) is set: the API's filtered route ignores it, so the program rejects the combination.  |

## Details

This API returns individual registered property sales records from Abu Dhabi Real Estate Centre (ADREC), including transaction dates, locations, property layouts, areas, total prices, and rates per square meter. Requests can be filtered by date range, asset class, location hierarchy (municipality, district, community, project), property type, layout, and sale sequence.

### Use cases

- Pulling comparable transaction evidence to value residential and commercial properties in specific districts.
- Comparing primary off-plan sales versus secondary market transaction velocity across development projects.
- Analyzing historical price-per-square-meter variations across different property layouts and asset classes.
- Populating internal real estate databases with audited municipal transaction records for Abu Dhabi.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/adrec-gov-ae/search-sales" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asset_class` | array<string> | No | residential, commercial, other. |
| `community` | array<string> | No | Community names (communities lookup). |
| `district` | array<string> | No | District names (districts lookup). |
| `from_date` | string | No | Earliest sale application date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `language` | string | No | Language of every string value the API returns (district, property type, ...); numbers are unchanged. |
| `municipality` | string | No | 'all' or a municipalities lookup value. Only honoured when no list filter is set (same API limitation as sale_application_type); use `district` to narrow a filtered search. |
| `page` | number | No | 0-based page number; `next_page` of the previous result. |
| `project_name` | array<string> | No | Project names (project-names lookup). |
| `property_layout` | array<string> | No | Layouts (property-layouts lookup), e.g. '2 beds'. |
| `property_type` | array<string> | No | Property types (property-types lookup with chart_type RECENT_SALES). |
| `sale_application_type` | string | No | Only honoured when no list filter (district, community, ...) is set: the API's filtered route ignores it, so the program rejects the combination. |
| `sale_sequence` | array<string> | No | primary and/or secondary. |
| `size` | number | No | Size. |
| `sort_by` | string | No | Server-side sort column; default is the API's own order (newest first). |
| `sort_order` | string | No | Sort order. |
| `to_date` | string | No | Latest sale application date (inclusive), YYYY-MM-DD; defaults to today. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "currency": "AED",
  "dashboard_url": "https://adrec.gov.ae/en/property_and_index/adrec-dashboard",
  "language": "en",
  "next_page": 1,
  "observed_at_ms": 1798441899380,
  "page": 0,
  "query": {
    "asset_class": [],
    "community": [],
    "district": [],
    "from_date": "2019-01-01",
    "municipality": "all",
    "project_name": [],
    "property_layout": [],
    "property_type": [],
    "sale_application_type": "all",
    "sale_sequence": [],
    "sort": null,
    "to_date": "2026-12-28"
  },
  "sales": [
    {
      "asset_class": "residential",
      "community": "SE45_01",
      "district": "Khalifa City",
      "land_plot_ground_area_sqm": 4971.35,
      "project_name": "Ville 12",
      "property_layout": "3 beds",
      "property_sale_price_aed": 1320000,
      "property_sold_area_sqm": 189.84,
      "property_sold_share": 1,
      "property_type": "apartment",
      "rate_aed_per_sqm": 6953.22376738306,
      "sale_application_datetime": "2026-12-27",
      "sale_application_type": "off-plan",
      "sale_sequence": "primary"
    }
  ],
  "size": 50,
  "source_url": "https://marketintel-api.quanta.ae/adrec/recent-sales?fromDate=2019-01-01&toDate=2026-12-28&saleApplicationType=all&municipality=all&page=0&size=50&language=en",
  "total_elements": 131177,
  "total_pages": 2624
}
```

### Response fields

| Field | Meaning |
|---|---|
| `sales[].sale_application_datetime` | Date the sale application was submitted, in YYYY-MM-DD format. |
| `sales[].district` | Name of the district where the sold property is located. |
| `sales[].project_name` | Development or building project name associated with the property. |
| `sales[].property_type` | Category of the real estate unit, such as apartment. |
| `sales[].property_layout` | Unit configuration or bedroom count, such as 1 bed or 3 beds. |
| `sales[].property_sold_area_sqm` | Sold unit area measured in square meters. |
| `sales[].property_sale_price_aed` | Total transaction price recorded in UAE Dirhams (AED). |
| `sales[].rate_aed_per_sqm` | Calculated transaction rate per square meter in AED. |
| `sales[].sale_sequence` | Market transaction phase, indicating whether the deal is primary or secondary. |
| `total_elements` | Total number of sales records matching the supplied query parameters across all pages. |

### Notes

- Results are paginated using 0-based indexing with `page` and `size` (up to 500 records per page), advancing via the `next_page` value.
- The `from_date` and `to_date` parameters require strings matching the `YYYY-MM-DD` pattern.
- `municipality` and `sale_application_type` filters are only applied when array list filters like `district` or `community` are empty.
- Filter strings for parameters such as `district`, `community`, and `property_layout` can be retrieved from [adrec-gov-ae/list-lookup](list-lookup.md).
- Data comes from ADREC Abu Dhabi real estate market data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/adrec-gov-ae/search-sales.json`](../../../catalog/models/adrec-gov-ae/search-sales.json) · Store page: https://www.sandbase.ai/model/adrec-gov-ae/search-sales
