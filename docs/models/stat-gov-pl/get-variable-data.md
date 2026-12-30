# Statistics Poland Get Variable Data API: pricing, parameters and code examples

`stat-gov-pl/get-variable-data` · data API · Statistics Poland · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/statistics-poland.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=stat-gov-pl%2Fget-variable-data#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Pull Polish territorial statistical time series and yearly observation values by variable ID, with filters for administrative level, year, and language.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=stat-gov-pl%2Fget-variable-data#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=stat-gov-pl%2Fget-variable-data#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "stat-gov-pl/get-variable-data", "variable_id": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('stat-gov-pl/get-variable-data', {'variable_id': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("stat-gov-pl/get-variable-data", {
  "variable_id": 10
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
	result, err := c.Run(ctx, "stat-gov-pl/get-variable-data", sandbase.Params{
		"variable_id": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/stat-gov-pl/get-variable-data` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lang` | string |  | Response language: 'en' (default) or 'pl'.  |
| `page` | number |  | Zero-based page index (default 0).  |
| `year` | number |  | Optional single year filter (e.g. 2023).  |
| `limit` | number |  | Page size (default 20).  |
| `unit_level` | number |  | Territorial unit level: 0 = Poland total (default), 2 = voivodeships, 5 = powiats, 6 = gminas.  |
| `variable_id` | number | yes | BDL variable ID (e.g. 72305 for total population).  |

## Details

This API returns statistical time series data across Polish territorial units for a specified Bank Danych Lokalnych (BDL) variable identifier. Requests require a numeric `variable_id` and can be filtered by territorial administrative level, specific year, and language. Results contain unit names, identification codes, and yearly observation values.

### Use cases

- Retrieving multi-year historical trends for a specific national indicator in Poland.
- Comparing demographic or economic variables across voivodeships or powiats for a selected year.
- Fetching localized statistical metrics at the gmina level for regional research.
- Populating analytics dashboards with official Polish territorial reporting data.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/stat-gov-pl/get-variable-data" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"variable_id": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lang` | string | No | Response language: 'en' (default) or 'pl'. |
| `limit` | number | No | Page size (default 20). |
| `page` | number | No | Zero-based page index (default 0). |
| `unit_level` | number | No | Territorial unit level: 0 = Poland total (default), 2 = voivodeships, 5 = powiats, 6 = gminas. |
| `variable_id` | number | Yes | BDL variable ID (e.g. 72305 for total population). |
| `year` | number | No | Optional single year filter (e.g. 2023). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "lang": "en",
  "measure_unit_id": 26,
  "total_records": 1,
  "units": [
    {
      "id": "000000000000",
      "name": "POLAND",
      "values": [
        {
          "attr_id": 1,
          "val": 1271,
          "year": "1995"
        }
      ]
    }
  ],
  "variable_id": 10
}
```

### Response fields

| Field | Meaning |
|---|---|
| `lang` | Response language code ('en' or 'pl'). |
| `measure_unit_id` | Identifier for the unit of measurement applied to the variable's values. |
| `total_records` | Total count of territorial units matching the query parameters. |
| `variable_id` | The requested BDL variable identifier. |
| `units[].id` | Official 12-character administrative unit code, such as '000000000000' for the national total. |
| `units[].name` | Name of the territorial administrative unit. |
| `units[].values[].year` | Four-digit observation year formatted as a string. |
| `units[].values[].val` | Recorded numeric observation value for the specified year. |
| `units[].values[].attr_id` | Attribute identifier indicating data characteristics or observation status. |

### Notes

- Territorial aggregation is controlled with `unit_level`: 0 represents national totals, 2 represents voivodeships (regions), 5 represents powiats (counties), and 6 represents gminas (municipalities).
- Pagination uses a zero-based `page` index and a `limit` parameter with a default page size of 20 records.
- To find applicable variable identifiers, use [stat-gov-pl/search-variables](search-variables.md).
- Data comes from Statistics Poland and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/stat-gov-pl/get-variable-data.json`](../../../catalog/models/stat-gov-pl/get-variable-data.json) · Store page: https://www.sandbase.ai/model/stat-gov-pl/get-variable-data
