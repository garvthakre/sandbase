# BLS labor statistics Bls Unemployment Rate API: pricing, parameters and code examples

`bls/bls-unemployment-rate` · data API · BLS labor statistics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bls-labor-statistics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bls%2Fbls-unemployment-rate#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A direct answer to 'what is the unemployment rate in X'; the resolved series id is returned for follow-up calls.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bls%2Fbls-unemployment-rate#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bls%2Fbls-unemployment-rate#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bls/bls-unemployment-rate"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bls/bls-unemployment-rate', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bls/bls-unemployment-rate", {});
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
	result, err := c.Run(ctx, "bls/bls-unemployment-rate", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bls/bls-unemployment-rate` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `end_year` | number |  | End year.  |
| `start_year` | number |  | Start year.  |
| `state_fips` | string |  | 2-digit state FIPS (06 California, 48 Texas, 36 New York). Omit for the national rate. Pattern: ^[0-9]{2}$.  |
| `county_fips` | string |  | 3-digit county FIPS within the state; requires state_fips. Pattern: ^[0-9]{3}$.  |
| `seasonally_adjusted` | boolean |  | Default true for nation and state; must be false or omitted for counties.  |

## Details

This API returns historical and current unemployment rate percentages for the United States, individual states, or specific counties. Requests accept an optional two-digit state FIPS code, a three-digit county FIPS code, an optional year range of up to 10 years, and seasonal adjustment toggles. Omitting all parameters defaults to the latest national seasonally adjusted rate.

### Use cases

- Display the latest national unemployment rate on an economic indicator dashboard.
- Track historical unemployment rate trends for a specific state using its two-digit FIPS code.
- Assess local labor conditions by querying non-seasonally adjusted county-level unemployment data.
- Obtain the resolved BLS series ID for follow-up time series queries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bls/bls-unemployment-rate" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `county_fips` | string | No | 3-digit county FIPS within the state; requires state_fips. Pattern: ^[0-9]{3}$. |
| `end_year` | number | No | End year. |
| `seasonally_adjusted` | boolean | No | Default true for nation and state; must be false or omitted for counties. |
| `start_year` | number | No | Start year. |
| `state_fips` | string | No | 2-digit state FIPS (06 California, 48 Texas, 36 New York). Omit for the national rate. Pattern: ^[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "area_code": "US",
  "area_type": "nation",
  "count": 35,
  "exists": true,
  "first_date": "2024-01-01",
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
  "messages": [],
  "observations": [
    {
      "date": "2024-01-01",
      "footnotes": [],
      "latest": false,
      "period": "M01",
      "period_name": "January",
      "raw_value": "3.7",
      "value": 3.7,
      "year": 2024
    }
  ],
  "observed_at_ms": 1798474742364,
  "seasonally_adjusted": true,
  "series_id": "LNS14000000",
  "source_url": "https://data.bls.gov/timeseries/LNS14000000",
  "units": "percent"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `area_type` | The geographic resolution of the dataset, such as "nation", state, or county. |
| `series_id` | The resolved BLS time series code corresponding to the requested area and adjustment method. |
| `units` | The unit of measurement for observations, reported as "percent". |
| `seasonally_adjusted` | Boolean indicating whether the returned data series has been seasonally adjusted. |
| `latest.value` | The most recent reported unemployment rate as a numeric percentage. |
| `latest.date` | The calendar date associated with the latest observation in YYYY-MM-DD format. |
| `observations[].date` | The start date of the monthly reporting period in YYYY-MM-DD format. |
| `observations[].value` | The unemployment rate recorded for the period as a numeric percentage. |
| `observations[].period_name` | The full month name corresponding to the observation period. |

### Notes

- Querying county data requires providing both a 2-digit `state_fips` and a 3-digit `county_fips` code.
- Counties only support unadjusted figures; `seasonally_adjusted` must be false or omitted when requesting county data.
- Date windows default to the latest 3 years if omitted, and custom ranges via `start_year` and `end_year` cannot exceed 10 years.
- Use the returned `series_id` with [bls/bls-series-detail](bls-series-detail.md) to retrieve catalog information for the underlying series.
- Data comes from BLS labor statistics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bls/bls-unemployment-rate.json`](../../../catalog/models/bls/bls-unemployment-rate.json) · Store page: https://www.sandbase.ai/model/bls/bls-unemployment-rate
