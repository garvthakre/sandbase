# WHO Global Health Observatory Data API: pricing, parameters and code examples

`who-int/data` · data API · WHO Global Health Observatory · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/who-global-health-observatory.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=who-int%2Fdata#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Fetch one page of observations for a GHO indicator, filtered by spatial type (COUNTRY, REGION, WORLDBANKINCOMEGROUP, GLOBAL), ISO3/region codes, year range and Dim1/Dim2/Dim3 codes (sex, age group, ...).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=who-int%2Fdata#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=who-int%2Fdata#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "who-int/data", "indicator_code": "WHOSIS_000001"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('who-int/data', {'indicator_code': 'WHOSIS_000001'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("who-int/data", {
  "indicator_code": "WHOSIS_000001"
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
	result, err := c.Run(ctx, "who-int/data", sandbase.Params{
		"indicator_code": "WHOSIS_000001",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/who-int/data` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dim1` | array |  | Dim1 value codes, e.g. SEX_FMLE or AGEGROUP_YEARS0-4.  |
| `dim2` | array |  | Dim2.  |
| `dim3` | array |  | Dim3.  |
| `cursor` | string |  | next_cursor from the previous page of the same filters and page_size.  |
| `time_to` | number |  | Inclusive last year.  |
| `year_to` | number |  | Alias of time_to. When both are set they must be the same year.  |
| `page_size` | number |  | Rows per page; the GHO server caps $top at 1000.  |
| `time_from` | number |  | Inclusive first year.  |
| `year_from` | number |  | Alias of time_from. When both are set they must be the same year.  |
| `spatial_dims` | array |  | ISO3 country codes (BRA), WHO region codes (AFR), income-group codes (WB_HI) or GLOBAL.  |
| `spatial_type` | string |  | Alias of spatial_dim_type. When both are set they must be the same value.  |
| `indicator_code` | string | yes | GHO indicator code, e.g. WHOSIS_000001 (life expectancy at birth) or MDG_0000000001 (infant mortality rate). Pattern: ^[A-Za-z0-9_.+-]{1,64}$.  |
| `spatial_dim_type` | string |  | Restrict to one spatial level: COUNTRY, REGION, WORLDBANKINCOMEGROUP or GLOBAL (any case). Omit for all levels; spatial_dim_type on each record says which.  |

## Details

This API returns paginated observation records for a specified World Health Organization (WHO) Global Health Observatory indicator. Requests require an indicator code and can optionally be filtered by spatial level, location codes, year ranges, and categorical dimension codes such as sex or age group.

### Use cases

- Retrieve historical life expectancy observations for specific countries across a range of years.
- Compare health indicators across global aggregates, WHO regions, or World Bank income groups.
- Extract sex-disaggregated or age-disaggregated health metrics for epidemiological analysis.
- Ingest indicator values along with low and high uncertainty bounds for analytical reporting.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/who-int/data" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"indicator_code": "WHOSIS_000001"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from the previous page of the same filters and page_size. |
| `dim1` | array<string> | No | Dim1 value codes, e.g. SEX_FMLE or AGEGROUP_YEARS0-4. |
| `dim2` | array<string> | No | Dim2. |
| `dim3` | array<string> | No | Dim3. |
| `indicator_code` | string | Yes | GHO indicator code, e.g. WHOSIS_000001 (life expectancy at birth) or MDG_0000000001 (infant mortality rate). Pattern: ^[A-Za-z0-9_.+-]{1,64}$. |
| `page_size` | number | No | Rows per page; the GHO server caps $top at 1000. |
| `spatial_dim_type` | string | No | Restrict to one spatial level: COUNTRY, REGION, WORLDBANKINCOMEGROUP or GLOBAL (any case). Omit for all levels; spatial_dim_type on each record says which. |
| `spatial_dims` | array<string> | No | ISO3 country codes (BRA), WHO region codes (AFR), income-group codes (WB_HI) or GLOBAL. |
| `spatial_type` | string | No | Alias of spatial_dim_type. When both are set they must be the same value. |
| `time_from` | number | No | Inclusive first year. |
| `time_to` | number | No | Inclusive last year. |
| `year_from` | number | No | Alias of time_from. When both are set they must be the same year. |
| `year_to` | number | No | Alias of time_to. When both are set they must be the same year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "complete": true,
  "indicator": {
    "indicator_code": "WHOSIS_000001",
    "name": "Life expectancy at birth (years)",
    "unit_from_name": "years"
  },
  "license": {
    "attribution": "Source: World Health Organization, Global Health Observatory (https://www.who.int/data/gho). Licence: CC BY-NC-SA 3.0 IGO.",
    "name": "CC BY-NC-SA 3.0 IGO",
    "restrictions": [
      "non-commercial"
    ],
    "terms_url": "https://www.who.int/about/policies/publishing/data-policy/terms-and-conditions",
    "url": "https://creativecommons.org/licenses/by-nc-sa/3.0/igo/"
  },
  "next_cursor": "g1:100:0ad07277d3ec8be9",
  "odata_filter": "INDICATOR_CODE eq 'WHOSIS_000001'",
  "page": {
    "max_skip": 5000000,
    "size": 100,
    "skip": 0
  },
  "records": [
    {
      "comments": null,
      "data_source": null,
      "date_modified": "2026-10-01T16:04:56Z",
      "date_modified_source": "2026-10-01T18:04:56.913+02:00",
      "dims": {
        "dim1": {
          "code": "SEX_FMLE",
          "type": "SEX"
        },
        "dim2": null,
        "dim3": null
      },
      "display_value": "84.6 [84.4-84.8]",
      "high": "84.8",
      "id": -2133503153,
      "indicator_code": "WHOSIS_000001",
      "indicator_name": "Life expectancy at birth (years)",
      "low": "84.4",
      "numeric_value": "84.6",
      "observed_at_ms": 1798474978076,
      "parent_location": "Western Pacific",
      "parent_location_code": "WPR",
      "source_url": "https://xmart-api-public.who.int/GHO/FACT?$filter=Sys_PK%20eq%20-2133503153",
      "spatial_dim": "AUS",
      "spatial_dim_type": "COUNTRY",
      "time_dim": 2019,
      "time_dim_type": "YEAR",
      "time_dimension_begin": null,
      "time_dimension_end": null,
      "time_dimension_value": "2019",
      "unit_from_name": "years"
    }
  ],
  "retrieved_at": "2026-12-28T16:22:58Z",
  "schema_version": "1.0.0",
  "source_updated_at": "2026-10-01T16:04:56Z",
  "source_url": "https://xmart-api-public.who.int/GHO/FACT?$filter=INDICATOR_CODE%20eq%20'WHOSIS_000001'&$orderby=Sys_PK&$top=100&$skip=0&$count=true",
  "total_count": 14112,
  "upstream_requests": 4,
  "warnings": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `indicator.indicator_code` | The unique GHO indicator identifier string, such as WHOSIS_000001. |
| `next_cursor` | Pagination token to provide in the cursor parameter of the next request to fetch the next page. |
| `records[].id` | Unique integer identifier for the specific observation record. |
| `records[].spatial_dim` | Location code for the observation, such as a three-letter ISO country code or regional identifier. |
| `records[].spatial_dim_type` | Spatial level of the record, such as COUNTRY, REGION, WORLDBANKINCOMEGROUP, or GLOBAL. |
| `records[].time_dim` | Measurement year as an integer. |
| `records[].numeric_value` | Primary metric value for the observation represented as a decimal string. |
| `records[].low` | Lower bound of the estimate interval as a decimal string, or null if unavailable. |
| `records[].high` | Upper bound of the estimate interval as a decimal string, or null if unavailable. |
| `records[].dims.dim1.code` | Category code for the first dimension breakdown, such as SEX_FMLE or SEX_BTSX. |

### Notes

- To find valid indicator codes, consult [who-int/indicators](indicators.md); for dimension values, use [who-int/dimensions](dimensions.md).
- Pagination is managed via the cursor parameter using the next_cursor string from the previous page response; page_size is capped at 1000 rows.
- The API accepts spatial_type as an alias for spatial_dim_type, and year_from/year_to as aliases for time_from/time_to (aliases must match their counterparts if both are supplied).
- Queries with invalid or non-existent indicator codes return a not_found error.
- Data comes from WHO Global Health Observatory and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/who-int/data.json`](../../../catalog/models/who-int/data.json) · Store page: https://www.sandbase.ai/model/who-int/data
