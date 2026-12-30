# O*NET OnLine Get Employment Trends API: pricing, parameters and code examples

`onetonline/get-employment-trends` · data API · O*NET OnLine · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/o-net-online.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=onetonline%2Fget-employment-trends#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Job outlook and demand questions: 'how many software developers work in Texas and how fast is it growing?'

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=onetonline%2Fget-employment-trends#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=onetonline%2Fget-employment-trends#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "onetonline/get-employment-trends", "code": "15-1252.00"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('onetonline/get-employment-trends', {'code': '15-1252.00'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("onetonline/get-employment-trends", {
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
	result, err := c.Run(ctx, "onetonline/get-employment-trends", sandbase.Params{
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

Same call via the path form: `POST /v1/api/onetonline/get-employment-trends` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code` | string | yes | O*NET-SOC code such as 15-1252.00 (or SOC 15-1252).  |
| `state` | string |  | US state or territory postal code; omitted gives the national figures only.  |

## Details

This API retrieves current and projected employment metrics for a specified occupation code at both the national and state levels. It returns base employment counts, projected employment figures, estimated annual job openings, and expected percentage growth over a long-term projection window. Requests require an O*NET-SOC code and optionally accept a US state postal code.

### Use cases

- Evaluate future workforce demand and hiring growth rates for specific occupations within a target state.
- Display projected annual job openings alongside national benchmarks in career planning dashboards.
- Analyze long-term regional labor market trends to plan vocational training and educational programs.
- Compare state-level job expansion rates against the overall United States occupational outlook.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/onetonline/get-employment-trends" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "15-1252.00", "state": "CA"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | Yes | O*NET-SOC code such as 15-1252.00 (or SOC 15-1252). |
| `state` | string | No | US state or territory postal code; omitted gives the national figures only. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "areas": [
    {
      "area": "California",
      "available": true,
      "employment": 290800,
      "employment_year": "2024",
      "growth_outlook": null,
      "projected_annual_openings": 20730,
      "projected_employment": 344400,
      "projected_employment_year": "2034",
      "projected_growth_percent": 18,
      "projection_period": "2024-2034"
    }
  ],
  "attribution": "This includes information from O*NET OnLine by the U.S. Department of Labor, Employment and Training Administration (USDOL/ETA). Used under the CC BY 4.0 lic...",
  "code": "15-1252.00",
  "license_url": "https://www.onetonline.org/help/license",
  "observed_at_ms": 1798442823254,
  "source_url": "https://www.onetonline.org/link/localtrends/15-1252.00?st=CA",
  "sources": [
    "California source: Projections Central 2024-2034 long-term projections external site. United States source: Bureau of Labor Statistics 2025-2035 employment p..."
  ],
  "state": "CA"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `areas[].area` | The geographic region for the projection, such as a state name or United States. |
| `areas[].employment` | The estimated number of people employed in the occupation at the start year of the projection period. |
| `areas[].employment_year` | The base year string corresponding to the initial employment estimate. |
| `areas[].projected_employment` | The projected total number of people employed in the occupation at the end of the projection period. |
| `areas[].projected_employment_year` | The target year string for the projected employment figure. |
| `areas[].projected_growth_percent` | The projected percentage change in employment over the multi-year projection window. |
| `areas[].projected_annual_openings` | The estimated average number of job openings expected each year due to growth and net replacement. |
| `areas[].growth_outlook` | A qualitative description of expected growth compared to the average across all occupations, or null if unrated. |
| `areas[].projection_period` | The start and end years spanning the forecast window, formatted as YYYY-YYYY. |
| `sources[]` | The source reporting bodies and datasets used to compile the state and national figures. |

### Notes

- The `code` parameter accepts formatted O*NET-SOC codes (such as '15-1252.00') or standard SOC codes (such as '15-1252').
- If the `state` parameter is omitted, the endpoint returns only the United States national projection entry in the `areas` array.
- Pair this endpoint with [onetonline/get-local-wages](get-local-wages.md) to compare occupational outlook data with regional salary distributions.
- Data comes from O*NET OnLine and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/onetonline/get-employment-trends.json`](../../../catalog/models/onetonline/get-employment-trends.json) · Store page: https://www.sandbase.ai/model/onetonline/get-employment-trends
