# Data USA Public Statistics API: pricing, parameters and code examples

`datausa/query-data` · data API · Data USA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/data-usa.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=datausa%2Fquery-data#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Fetching structured time-series or cross-sectional Census, ACS, BLS, or NCES statistics from Data USA.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=datausa%2Fquery-data#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=datausa%2Fquery-data#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "datausa/query-data", "cube": "acs_yg_total_population_5", "drilldowns": ["Year", "Nation"], "measures": ["Population"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('datausa/query-data', {'cube': 'acs_yg_total_population_5', 'drilldowns': ['Year', 'Nation'], 'measures': ['Population']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("datausa/query-data", {
  "cube": "acs_yg_total_population_5",
  "drilldowns": [
    "Year",
    "Nation"
  ],
  "measures": [
    "Population"
  ]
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
	result, err := c.Run(ctx, "datausa/query-data", sandbase.Params{
		"cube": "acs_yg_total_population_5",
		"drilldowns": []any{"Year", "Nation"},
		"measures": []any{"Population"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/datausa/query-data` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cube` | string | yes | Tesseract cube name (e.g. acs_yg_total_population_5).  |
| `limit` | number |  | Maximum records to return (default 50, max 500).  |
| `include` | array |  | Optional Tesseract include filters such as State:04000US06.  |
| `measures` | array | yes | Measure names to return (e.g. ["Population"]).  |
| `drilldowns` | array | yes | Dimension levels to group by (e.g. ["Year", "Nation"]).  |

## Details

This API retrieves US socioeconomic statistical data from a specified Data USA Tesseract cube. It requires a target cube name along with arrays defining the dimension drilldowns and numeric measures to extract. You can also specify optional entity filters and a record limit.

### Use cases

- Pull historical national population totals to track year-over-year demographic growth.
- Aggregate Census Bureau and ACS survey metrics across geographic dimension levels.
- Retrieve annual time-series indicators to populate statistical charts and dashboards.
- Filter and extract regional labor or education statistics by specific member IDs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/datausa/query-data" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"cube": "acs_yg_total_population_5", "drilldowns": ["Year", "Nation"], "measures": ["Population"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cube` | string | Yes | Tesseract cube name (e.g. acs_yg_total_population_5). |
| `drilldowns` | array<string> | Yes | Dimension levels to group by (e.g. ["Year", "Nation"]). |
| `include` | array<string> | No | Optional Tesseract include filters such as State:04000US06. |
| `limit` | number | No | Maximum records to return (default 50, max 500). |
| `measures` | array<string> | Yes | Measure names to return (e.g. ["Population"]). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "columns": [
    "Nation ID"
  ],
  "cube": "acs_yg_total_population_5",
  "dataset_name": "ACS 5-year Estimate",
  "record_count": 12,
  "records": [
    {
      "Nation": "United States",
      "Nation ID": "01000US",
      "Population": 311536594,
      "Year": 2013
    }
  ],
  "source_description": "The American Community Survey (ACS) is conducted by the US Census and sent to a portion of the population every year.",
  "source_name": "Census Bureau",
  "source_url": "https://api.datausa.io/tesseract/data.jsonrecords?cube=acs_yg_total_population_5&drilldowns=Year%2CNation&measures=Population",
  "table_id": "B01003",
  "total": 12
}
```

### Response fields

| Field | Meaning |
|---|---|
| `cube` | The identifier of the queried Tesseract cube, such as acs_yg_total_population_5. |
| `dataset_name` | The descriptive title of the underlying statistical dataset, such as ACS 5-year Estimate. |
| `columns[]` | The list of dimension attribute names included in the response records. |
| `record_count` | The number of data rows returned in the records array. |
| `total` | The total number of records matching the query parameters. |
| `records[].Nation` | The country name corresponding to the geographic level of the observation. |
| `records[].Nation ID` | The census geographic identifier code for the nation, such as 01000US. |
| `records[].Year` | The observation year as a four-digit integer. |
| `records[].Population` | The estimated population count for the designated area and year. |
| `source_name` | The government agency or organization that published the underlying survey data. |

### Notes

- Results default to 50 records per request and can be adjusted with the limit parameter up to a maximum of 500.
- Use the include parameter with format strings like Dimension:ID (e.g. State:04000US06) to filter down to specific member entities.
- To discover available cubes, drilldowns, and measures prior to querying, consult [datausa/list-cubes](list-cubes.md).
- To find valid entity ID codes for the include filter, use [datausa/list-members](list-members.md).
- Data comes from Data USA and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/datausa/query-data.json`](../../../catalog/models/datausa/query-data.json) · Store page: https://www.sandbase.ai/model/datausa/query-data
