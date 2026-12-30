# O*NET OnLine Get Local Wages API: pricing, parameters and code examples

`onetonline/get-local-wages` · data API · O*NET OnLine · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/o-net-online.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=onetonline%2Fget-local-wages#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

'How much does a software developer make in California / near 94105?': state, metro and national salary ranges for an O*NET-SOC code.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=onetonline%2Fget-local-wages#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=onetonline%2Fget-local-wages#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "onetonline/get-local-wages", "code": "15-1252.00"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('onetonline/get-local-wages', {'code': '15-1252.00'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("onetonline/get-local-wages", {
  "code": "15-1252.00"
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
	result, err := c.Run(ctx, "onetonline/get-local-wages", sandbase.Params{
		"code": "15-1252.00",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/onetonline/get-local-wages` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | Five-digit US ZIP code; adds the ZIP's area and its state.  |
| `code` | string | yes | O*NET-SOC code such as 15-1252.00 (or SOC 15-1252).  |
| `state` | string |  | US state or territory postal code (CA, NY, PR). At most one of state and zip; neither gives the national row only.  |

## Details

This API returns annual and hourly wage distributions—including 10th, 25th, median, 75th, and 90th percentiles—for an occupation across national, state, and metropolitan areas. It requires an O*NET-SOC code and optionally accepts a US state code or a five-digit ZIP code to localize the results.

### Use cases

- Benchmarking salary ranges for job postings based on regional market rates.
- Comparing cost-of-labor and wage variations across different metropolitan areas within a state.
- Displaying expected hourly and annual pay bands on career exploration portals.
- Evaluating entry-level (10th percentile) to senior (90th percentile) compensation tiers for workforce compensation planning.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/onetonline/get-local-wages" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "15-1252.00", "state": "CA"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | Yes | O*NET-SOC code such as 15-1252.00 (or SOC 15-1252). |
| `state` | string | No | US state or territory postal code (CA, NY, PR). At most one of state and zip; neither gives the national row only. |
| `zip` | string | No | Five-digit US ZIP code; adds the ZIP's area and its state. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "This includes information from O*NET OnLine by the U.S. Department of Labor, Employment and Training Administration (USDOL/ETA). Used under the CC BY 4.0 lic...",
  "code": "15-1252.00",
  "count": 29,
  "license_url": "https://www.onetonline.org/help/license",
  "locations": [
    {
      "annual": {
        "median": 135980,
        "p10": 82460,
        "p25": 105210,
        "p75": 171980,
        "p90": 214670
      },
      "hourly": {
        "median": 65.38,
        "p10": 39.64,
        "p25": 50.58,
        "p75": 82.68,
        "p90": 103.21
      },
      "location": "United States"
    }
  ],
  "observed_at_ms": 1798442824835,
  "source_url": "https://www.onetonline.org/link/localwagestable/15-1252.00/LocalWages_15-1252.00.csv?fmt=csv&st=CA",
  "state": "CA",
  "wage_source": "Bureau of Labor Statistics Occupational Employment and Wage Statistics, as published by O*NET OnLine",
  "zip": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | The O*NET-SOC occupation code matching the query, such as 15-1252.00. |
| `count` | The total number of geographic location entries returned in the locations array. |
| `locations[].location` | The name of the geographic area, representing the nation, a state, or a metropolitan/nonmetropolitan area. |
| `locations[].annual.median` | The median annual wage in US dollars for the occupation in the specified location. |
| `locations[].annual.p10` | The 10th percentile annual wage in US dollars. |
| `locations[].annual.p90` | The 90th percentile annual wage in US dollars. |
| `locations[].hourly.median` | The median hourly wage in US dollars for the occupation in the specified location. |
| `locations[].hourly.p10` | The 10th percentile hourly wage in US dollars. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the wage data was retrieved. |
| `source_url` | The direct URL to the source data table export provided by O*NET OnLine. |

### Notes

- Provide at most one geographic filter: passing neither state nor zip returns only the national summary row, while passing a state returns the nation, the state, and all its metro areas.
- Occupations must be identified by O*NET-SOC code; codes can be discovered using [onetonline/search-occupations](search-occupations.md) or [onetonline/list-occupations](list-occupations.md).
- Hourly and annual wage figures are reported across fixed percentiles: p10, p25, median, p75, and p90.
- Data comes from O*NET OnLine and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/onetonline/get-local-wages.json`](../../../catalog/models/onetonline/get-local-wages.json) · Store page: https://www.sandbase.ai/model/onetonline/get-local-wages
