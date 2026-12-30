# US Energy Information Administration Data API: pricing, parameters and code examples

`eia/data` · data API · US Energy Information Administration · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-energy-information-administration.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=eia%2Fdata#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

One page of observations from an EIA route (`<route>/data`) at a frequency, filtered by facet codes and a period range, sorted, with offset pagination up to 5000 rows per page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=eia%2Fdata#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=eia%2Fdata#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "eia/data", "frequency": "daily", "route": "petroleum/pri/spt"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('eia/data', {'frequency': 'daily', 'route': 'petroleum/pri/spt'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("eia/data", {
  "frequency": "daily",
  "route": "petroleum/pri/spt"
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
	result, err := c.Run(ctx, "eia/data", sandbase.Params{
		"frequency": "daily",
		"route": "petroleum/pri/spt",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/eia/data` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `end` | string |  | Inclusive last period in the frequency's format.  |
| `sort` | array |  | Sort keys applied by the API. Defaults to newest period first.  |
| `route` | string | yes | Route path with data, such as `petroleum/pri/spt` (do not append `/data`). Pattern: ^/?[a-z0-9_-]+(/[a-z0-9_-]+)*/?$.  |
| `start` | string |  | Inclusive first period in the frequency's format.  |
| `cursor` | string |  | `next_cursor` from the previous page (a row offset). Omit for the first page. Pattern: ^[0-9]{1,12}$.  |
| `facets` | object |  | Facet filters: facet id to list of codes, e.g. {"series": ["RWTC"]} or {"stateid": ["CA"], "sectorid": ["RES"]}.  |
| `frequency` | string | yes | Frequency id from the route metadata: annual, quarterly, monthly, weekly, daily, hourly or local-hourly. Pattern: ^[a-z-]+$.  |
| `page_size` | number |  | Rows per page; the API caps a page at 5000 rows.  |
| `data_columns` | array |  | Data columns to return, from the route's `data_columns`. Defaults to ["value"].  |
| `api_key_param` | string |  | Registered EIA API key. Omitted, the public data-browser key is discovered live (see `routes`). Pattern: ^[A-Za-z0-9_]+$.  |

## Details

This API retrieves observation records from US Energy Information Administration (EIA) data routes at a specified reporting frequency. It requires a valid route path and frequency, and supports filtering by facet codes and date ranges. Results include observation periods, facet metadata, raw data values, and unit definitions.

### Use cases

- Track daily Cushing WTI spot prices over a defined multi-year date range.
- Monitor regional wholesale diesel fuel price movements by filtering on specific area facets.
- Ingest historical daily and monthly energy commodity time series into an internal analytics database.
- Extract recent spot price benchmarks for power and petroleum contracts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/eia/data" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"frequency": "daily", "route": "petroleum/pri/spt"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `api_key_param` | string | No | Registered EIA API key. Omitted, the public data-browser key is discovered live (see `routes`). Pattern: ^[A-Za-z0-9_]+$. |
| `cursor` | string | No | `next_cursor` from the previous page (a row offset). Omit for the first page. Pattern: ^[0-9]{1,12}$. |
| `data_columns` | array<string> | No | Data columns to return, from the route's `data_columns`. Defaults to ["value"]. |
| `end` | string | No | Inclusive last period in the frequency's format. |
| `facets` | object | No | Facet filters: facet id to list of codes, e.g. {"series": ["RWTC"]} or {"stateid": ["CA"], "sectorid": ["RES"]}. |
| `frequency` | string | Yes | Frequency id from the route metadata: annual, quarterly, monthly, weekly, daily, hourly or local-hourly. Pattern: ^[a-z-]+$. |
| `page_size` | number | No | Rows per page; the API caps a page at 5000 rows. |
| `route` | string | Yes | Route path with data, such as `petroleum/pri/spt` (do not append `/data`). Pattern: ^/?[a-z0-9_-]+(/[a-z0-9_-]+)*/?$. |
| `sort` | array<object> | No | Sort keys applied by the API. Defaults to newest period first. |
| `start` | string | No | Inclusive first period in the frequency's format. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_version": "2.1.14",
  "complete": true,
  "count": 20,
  "data_columns": [
    {
      "aggregation_method": null,
      "alias": "value",
      "id": "value",
      "units": null
    }
  ],
  "date_format": "YYYY-MM-DD",
  "frequency": "daily",
  "next_cursor": "20",
  "observed_at_ms": 1798476121408,
  "offset": 0,
  "page_size": 20,
  "records": [
    {
      "attributes": {},
      "facets": {
        "duoarea": {
          "code": "Y05LA",
          "name": "LOS ANGELES"
        },
        "process": {
          "code": "PF4",
          "name": "Spot Price FOB"
        },
        "product": {
          "code": "EPD2DC",
          "name": "Carb Diesel"
        },
        "series": {
          "code": "EER_EPD2DC_PF4_Y05LA_DPG",
          "name": "Los Angeles, CA Ultra-Low Sulfur CARB Diesel Spot Price (Dollars per Gallon)"
        }
      },
      "frequency": "daily",
      "id": "2026-12-22|Y05LA|EPD2DC|PF4|EER_EPD2DC_PF4_Y05LA_DPG",
      "period": "2026-12-22",
      "route": "petroleum/pri/spt",
      "series_id": "EER_EPD2DC_PF4_Y05LA_DPG",
      "source_url": "https://api.eia.gov/v2/petroleum/pri/spt/data/?frequency=daily&data%5B0%5D=value&sort%5B0%5D%5Bcolumn%5D=period&sort%5B0%5D%5Bdirection%5D=desc&offset=0&leng...",
      "units": {
        "value": "$/GAL"
      },
      "values": {
        "value": "4.013"
      }
    }
  ],
  "retrieved_at": "2026-12-28T16:42:01Z",
  "route": "petroleum/pri/spt",
  "route_period_range": {
    "end": "2026-12-18",
    "start": "1986-01-03"
  },
  "schema_version": "1.0.0",
  "source_updated_at": null,
  "source_url": "https://api.eia.gov/v2/petroleum/pri/spt/data/?frequency=daily&data%5B0%5D=value&sort%5B0%5D%5Bcolumn%5D=period&sort%5B0%5D%5Bdirection%5D=desc&offset=0&leng...",
  "total": 92852,
  "warnings": [
    "incomplete return: The API can only return 5000 rows in JSON format.  Please consider constraining your request with facet, start, or end, or using offset to..."
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of observations matching the query parameters across all pages. |
| `next_cursor` | Offset value to pass as the cursor parameter for fetching the next page of records. |
| `date_format` | String describing the date format used in the period fields, such as YYYY-MM-DD. |
| `records[].period` | Observation timestamp or date formatted according to the query frequency. |
| `records[].series_id` | Unique series identifier assigned to the observation time series by the EIA. |
| `records[].facets` | Dictionary of facet dimensions describing the observation, with code and name for each. |
| `records[].values.value` | Reported data point value stored as a string. |
| `records[].units.value` | Measurement unit for the observation value, such as $/GAL or $/BBL. |
| `warnings[]` | Informational messages from the data provider, such as notifications about row truncation. |

### Notes

- Available routes, frequencies, and facet keys can be discovered using [eia/routes](routes.md), while valid facet codes can be queried with [eia/facet-values](facet-values.md).
- Pagination is controlled via the `cursor` offset parameter and is capped at a maximum `page_size` of 5000 rows.
- Date parameters `start` and `end` must match the expected format for the chosen frequency (e.g., YYYY-MM-DD for daily or YYYY for annual).
- Data comes from US Energy Information Administration and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/eia/data.json`](../../../catalog/models/eia/data.json) · Store page: https://www.sandbase.ai/model/eia/data
