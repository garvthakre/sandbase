# BLS labor statistics Bls Series API: pricing, parameters and code examples

`bls/bls-series` · data API · BLS labor statistics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bls-labor-statistics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bls%2Fbls-series#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Retrieving the numbers once the series ids are known (from bls_top_picks, bls_series_search or the id conventions).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bls%2Fbls-series#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bls%2Fbls-series#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bls/bls-series", "series_ids": ["LNS14000000", "CUUR0000SA0"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bls/bls-series', {'series_ids': ['LNS14000000', 'CUUR0000SA0']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bls/bls-series", {
  "series_ids": [
    "LNS14000000",
    "CUUR0000SA0"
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
	result, err := c.Run(ctx, "bls/bls-series", sandbase.Params{
		"series_ids": []any{"LNS14000000", "CUUR0000SA0"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bls/bls-series` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `latest` | boolean |  | Only the newest observation of each series. Not combined with a year window.  |
| `end_year` | number |  | Last year; requires start_year.  |
| `series_ids` | array | yes | BLS series ids as shown on data.bls.gov/timeseries/<id>.  |
| `start_year` | number |  | First year; requires end_year, at most 10 years apart.  |
| `annual_average` | boolean |  | Also return annual averages (period M13) for surveys that post them.  |

## Details

This API retrieves time-series observations for 1 to 25 specified Bureau of Labor Statistics (BLS) series IDs. It accepts an array of series identifiers along with an optional date range spanning up to 10 years, or a flag to return only the most recent data point. Values are provided as parsed numbers alongside the original string representations.

### Use cases

- Fetch the most recent national unemployment rate and CPI-U index values for a macroeconomic dashboard.
- Retrieve historical monthly payroll counts over a five-year period to analyze employment trends.
- Track quarterly changes in regional county-level labor force figures.
- Extract annual average inflation figures across multiple consumer expenditure categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bls/bls-series" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"latest": true, "series_ids": ["LNS14000000", "CUUR0000SA0"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `annual_average` | boolean | No | Also return annual averages (period M13) for surveys that post them. |
| `end_year` | number | No | Last year; requires start_year. |
| `latest` | boolean | No | Only the newest observation of each series. Not combined with a year window. |
| `series_ids` | array<string> | Yes | BLS series ids as shown on data.bls.gov/timeseries/<id>. |
| `start_year` | number | No | First year; requires end_year, at most 10 years apart. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 2,
  "messages": [],
  "observed_at_ms": 1798477730123,
  "request": {
    "annual_average": false,
    "end_year": null,
    "latest": true,
    "series_ids": [
      "LNS14000000"
    ],
    "start_year": null,
    "url": "https://api.bls.gov/publicAPI/v2/timeseries/data/"
  },
  "series": [
    {
      "count": 1,
      "exists": true,
      "first_date": "2026-11-01",
      "last_date": "2026-11-01",
      "latest": {
        "date": "2026-11-01",
        "footnotes": [],
        "latest": true,
        "period": "M11",
        "period_name": "November",
        "raw_value": "4.0",
        "value": 4,
        "year": 2026
      },
      "observations": [
        {
          "date": "2026-11-01",
          "footnotes": [],
          "latest": true,
          "period": "M11",
          "period_name": "November",
          "raw_value": "4.0",
          "value": 4,
          "year": 2026
        }
      ],
      "series_id": "LNS14000000",
      "source_url": "https://data.bls.gov/timeseries/LNS14000000"
    }
  ],
  "source_url": "https://api.bls.gov/publicAPI/v2/timeseries/data/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of series returned in the response. |
| `series[].series_id` | The BLS series identifier matching the request, such as LNS14000000 or CUUR0000SA0. |
| `series[].exists` | Boolean indicating whether the series ID was recognized and found by the BLS database. |
| `series[].latest.date` | The calendar date corresponding to the latest available observation, formatted as YYYY-MM-DD. |
| `series[].latest.period` | The BLS survey period code, such as M11 for November or M13 for annual averages. |
| `series[].latest.value` | The observed numerical metric parsed as a floating-point number or integer. |
| `series[].latest.raw_value` | The original numeric value as formatted by BLS, preserved as a string. |
| `series[].observations[]` | An array of observation objects matching the requested time frame, ordered chronologically. |

### Notes

- You can pass between 1 and 25 identifiers in `series_ids`; you can discover valid IDs via [bls/bls-series-search](bls-series-search.md) or [bls/bls-top-picks](bls-top-picks.md).
- If specified, `start_year` and `end_year` must both be provided and can span at most 10 years; omitting both defaults to the last 3 years.
- Setting `latest` to `true` returns only the newest data point and cannot be combined with `start_year` and `end_year`.
- If none of the requested series IDs exist, the API returns a `not_found` error; unrecognized individual IDs return with `exists` set to `false`.
- Data comes from BLS labor statistics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bls/bls-series.json`](../../../catalog/models/bls/bls-series.json) · Store page: https://www.sandbase.ai/model/bls/bls-series
