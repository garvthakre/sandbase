# Statistics Canada Vector Data API: pricing, parameters and code examples

`statcan/vector-data` · data API · Statistics Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/statistics-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=statcan%2Fvector-data#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull time series observations and metadata for up to 50 Statistics Canada vectors using vector IDs, date ranges, or recent period counts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=statcan%2Fvector-data#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=statcan%2Fvector-data#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "statcan/vector-data", "vectors": ["v41690973"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('statcan/vector-data', {'vectors': ['v41690973']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("statcan/vector-data", {
  "vectors": [
    "v41690973"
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
	result, err := c.Run(ctx, "statcan/vector-data", sandbase.Params{
		"vectors": []any{"v41690973"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/statcan/vector-data` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `vectors` | array | yes | Vector ids, e.g. v41690973.  |
| `latest_n` | number |  | The latest N reference periods of each series (default 12 when no range is given).  |
| `end_period` | string |  | Range end, YYYY, YYYY-MM or YYYY-MM-DD; defaults to the latest period.  |
| `start_period` | string |  | Range start, YYYY, YYYY-MM or YYYY-MM-DD (reference period). Use instead of latest_n.  |

## Details

This API retrieves time series observations and metadata from Statistics Canada using specific vector identifiers. It accepts up to 50 vector IDs per request and returns metadata such as series titles, units, and frequencies alongside a specified number of recent periods or a custom date range.

### Use cases

- Retrieve the latest monthly Consumer Price Index (CPI) figures using known vector v41690973.
- Track historical values for a set of known economic indicators across a specific date range.
- Monitor revisions and preliminary flags for specific macroeconomic series as updates are released.
- Extract structured time series points for charting components when vector IDs are already known.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/statcan/vector-data" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"latest_n": 3, "vectors": ["v41690973"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `end_period` | string | No | Range end, YYYY, YYYY-MM or YYYY-MM-DD; defaults to the latest period. |
| `latest_n` | number | No | The latest N reference periods of each series (default 12 when no range is given). |
| `start_period` | string | No | Range start, YYYY, YYYY-MM or YYYY-MM-DD (reference period). Use instead of latest_n. |
| `vectors` | array<string> | Yes | Vector ids, e.g. v41690973. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Source: Statistics Canada. Reproduced and distributed on an \"as is\" basis under the Statistics Canada Open Licence.",
  "end_period": null,
  "latest_n": 3,
  "legend": {
    "confidential": "suppressed to meet the confidentiality requirements of the Statistics Act (x)",
    "status": {
      "..": "not available for a specific reference period",
      "...": "not applicable",
      "0s": "value rounded to 0 where there is a meaningful distinction between true zero and the rounded value",
      "<LOD": "less than the limit of detection",
      "A": "data quality: excellent",
      "B": "data quality: very good",
      "C": "data quality: good",
      "D": "data quality: acceptable",
      "E": "use with caution",
      "F": "too unreliable to be published"
    },
    "symbol": {
      "p": "preliminary",
      "r": "revised"
    }
  },
  "missing": [],
  "observed_at_ms": 1797263103107,
  "series": [
    {
      "coordinate": "2.2.0.0.0.0.0.0.0.0",
      "decimals": 1,
      "frequency": "Monthly",
      "point_count": 3,
      "points": [
        {
          "confidential": false,
          "ref_period": "2026-09-01",
          "ref_period_end": null,
          "release_time": "2026-10-19T08:30",
          "status": null,
          "symbol": null,
          "value": 170
        }
      ],
      "product_id": 18100004,
      "scalar_factor": "units",
      "table_id": "18-10-0004-01",
      "terminated": false,
      "title_en": "Canada;All-items",
      "title_fr": "Canada;Ensemble",
      "unit": "2002=100",
      "vector": "v41690973",
      "vector_id": 41690973
    }
  ],
  "series_count": 1,
  "source_url": "https://www150.statcan.gc.ca/t1/wds/rest/getDataFromVectorsAndLatestNPeriods",
  "start_period": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `missing` | List of vector identifiers requested in the call that could not be found. |
| `series[].table_id` | Identifier of the parent Statistics Canada data table formatted as digits separated by hyphens (e.g., '18-10-0004-01'). |
| `series[].title_en` | Descriptive title of the time series in English. |
| `series[].unit` | Measurement unit or base reference period for the series values (e.g., '2002=100'). |
| `series[].frequency` | Reporting cadence for the series observations, such as 'Monthly'. |
| `series[].points[].ref_period` | Observation date for the specific data point formatted as YYYY-MM-DD. |
| `series[].points[].value` | Numeric measurement for the observation period. |
| `series[].points[].release_time` | ISO 8601 timestamp indicating when Statistics Canada published this specific observation. |
| `series[].points[].symbol` | Revision or preliminary indicator flag, such as 'p' for preliminary or 'r' for revised. |

### Notes

- Accepts up to 50 vector IDs per call, provided as strings either with or without the leading 'v' prefix.
- Specify either 'latest_n' (defaults to 12) to get recent points, or provide 'start_period' and optional 'end_period' using YYYY, YYYY-MM, or YYYY-MM-DD strings.
- If you need to discover vector IDs associated with a specific data set first, query [statcan/table-data](table-data.md) or [statcan/table-metadata](table-metadata.md).
- Data comes from Statistics Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/statcan/vector-data.json`](../../../catalog/models/statcan/vector-data.json) · Store page: https://www.sandbase.ai/model/statcan/vector-data
