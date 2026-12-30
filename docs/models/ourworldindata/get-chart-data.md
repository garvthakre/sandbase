# Our World in Data Get Chart Data API: pricing, parameters and code examples

`ourworldindata/get-chart-data` · data API · Our World in Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/our-world-in-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ourworldindata%2Fget-chart-data#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving actual numeric indicator values over time for one or more countries from an OWID Grapher chart.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ourworldindata%2Fget-chart-data#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ourworldindata%2Fget-chart-data#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ourworldindata/get-chart-data", "slug": "annual-co2-emissions-per-country"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ourworldindata/get-chart-data', {'slug': 'annual-co2-emissions-per-country'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ourworldindata/get-chart-data", {
  "slug": "annual-co2-emissions-per-country"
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
	result, err := c.Run(ctx, "ourworldindata/get-chart-data", sandbase.Params{
		"slug": "annual-co2-emissions-per-country",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ourworldindata/get-chart-data` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | OWID Grapher chart slug.  |
| `limit` | number |  | Maximum rows to return (default 100).  |
| `end_year` | number |  | Optional inclusive maximum year filter.  |
| `countries` | array |  | Optional list of ISO-3 country codes or OWID entity names (e.g. ['USA', 'CHN']).  |
| `start_year` | number |  | Optional inclusive minimum year filter.  |

## Details

This API returns time-series indicator data points from an Our World in Data Grapher chart. It requires a chart slug and can optionally be filtered by country codes, a start year, an end year, and a row limit.

### Use cases

- Plotting longitudinal trends for specific countries in custom dashboard charts.
- Exporting historical annual metrics like CO2 emissions for econometric modeling.
- Comparing indicator values between two specific countries over a bounded time period.
- Fetching baseline and target year values for country-level sustainability benchmarking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ourworldindata/get-chart-data" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "annual-co2-emissions-per-country"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `countries` | array<string> | No | Optional list of ISO-3 country codes or OWID entity names (e.g. ['USA', 'CHN']). |
| `end_year` | number | No | Optional inclusive maximum year filter. |
| `limit` | number | No | Maximum rows to return (default 100). |
| `slug` | string | Yes | OWID Grapher chart slug. |
| `start_year` | number | No | Optional inclusive minimum year filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "columns": [
    "emissions_total"
  ],
  "count": 100,
  "rows": [
    {
      "code": "AFG",
      "entity": "Afghanistan",
      "values": {
        "emissions_total": 14656
      },
      "year": 1949
    }
  ],
  "slug": "annual-co2-emissions-per-country",
  "source_url": "https://ourworldindata.org/grapher/annual-co2-emissions-per-country.csv?v=1&useColumnShortNames=true&csvType=full",
  "total_matched": 30219
}
```

### Response fields

| Field | Meaning |
|---|---|
| `columns[]` | Name of the indicator metric column present in the dataset. |
| `count` | Number of data rows included in the current API response. |
| `total_matched` | Total number of available rows that match the query filters across all pages. |
| `slug` | Unique identifier of the requested Our World in Data chart. |
| `source_url` | Direct URL to the underlying raw CSV dataset on Our World in Data. |
| `rows[].entity` | Name of the country, territory, or reporting entity. |
| `rows[].code` | Three-letter ISO country code associated with the entity, if applicable. |
| `rows[].year` | Calendar year of the recorded measurement. |
| `rows[].values` | Key-value map containing the indicator column names and their numeric measurements. |

### Notes

- The default response limit is 100 rows; use the limit parameter to fetch larger batches up to the number shown in total_matched.
- Filter entities using three-letter ISO-3 country codes (e.g., 'USA', 'CHN') or exact entity names in the countries parameter.
- The start_year and end_year filter parameters are inclusive integer bounds.
- You can find available chart slugs using [ourworldindata/search-charts](search-charts.md) or inspect variable definitions via [ourworldindata/get-chart-metadata](get-chart-metadata.md).
- Data comes from Our World in Data and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ourworldindata/get-chart-data.json`](../../../catalog/models/ourworldindata/get-chart-data.json) · Store page: https://www.sandbase.ai/model/ourworldindata/get-chart-data
