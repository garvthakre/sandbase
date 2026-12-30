# International Labour Organization Get Indicator Data API: pricing, parameters and code examples

`ilo/get-indicator-data` · data API · International Labour Organization · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/international-labour-organization.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ilo%2Fget-indicator-data#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Pull time-series labour market statistics and demographic breakdowns by indicator ID, with filters for ISO3 country codes and date ranges.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ilo%2Fget-indicator-data#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ilo%2Fget-indicator-data#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ilo/get-indicator-data", "indicator_id": "UNE_DEAP_SEX_AGE_RT_A"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ilo/get-indicator-data', {'indicator_id': 'UNE_DEAP_SEX_AGE_RT_A'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ilo/get-indicator-data", {
  "indicator_id": "UNE_DEAP_SEX_AGE_RT_A"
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
	result, err := c.Run(ctx, "ilo/get-indicator-data", sandbase.Params{
		"indicator_id": "UNE_DEAP_SEX_AGE_RT_A",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ilo/get-indicator-data` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum observations to return (default 50).  |
| `timeto` | number |  | Optional end year filter (e.g. 2025).  |
| `ref_area` | string |  | Optional ISO3 country/area code filter (e.g. USA, JPN, BRA).  |
| `timefrom` | number |  | Optional start year filter (e.g. 2023).  |
| `indicator_id` | string | yes | ILOSTAT dataset ID with frequency suffix (e.g. UNE_DEAP_SEX_AGE_RT_A for annual unemployment rate).  |

## Details

This API retrieves official ILOSTAT labour market statistics observations for a specified indicator ID. It accepts an indicator dataset code alongside optional filters for ISO3 country codes, date ranges, and result limits. Responses return structured time-series observations detailing metric values, demographic breakdowns, and reporting status.

### Use cases

- Retrieving multi-year national unemployment rate trends for economic research.
- Comparing youth and adult employment metrics within a specific country.
- Extracting historical labor statistics to populate regional economic dashboards.
- Auditing reported workforce indicator changes across standardized annual reporting intervals.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ilo/get-indicator-data" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"indicator_id": "UNE_DEAP_SEX_AGE_RT_A", "ref_area": "USA", "timefrom": 2024, "timeto": 2025}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `indicator_id` | string | Yes | ILOSTAT dataset ID with frequency suffix (e.g. UNE_DEAP_SEX_AGE_RT_A for annual unemployment rate). |
| `limit` | number | No | Maximum observations to return (default 50). |
| `ref_area` | string | No | Optional ISO3 country/area code filter (e.g. USA, JPN, BRA). |
| `timefrom` | number | No | Optional start year filter (e.g. 2023). |
| `timeto` | number | No | Optional end year filter (e.g. 2025). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "indicator_id": "UNE_DEAP_SEX_AGE_RT_A",
  "observations": [
    {
      "classif1": "AGE_YTHADULT_YGE15",
      "classif2": null,
      "indicator": "UNE_DEAP_SEX_AGE_RT",
      "obs_status": "B",
      "obs_value": 4.282,
      "ref_area": "USA",
      "sex": "SEX_T",
      "source": "BA:453",
      "time": "2025"
    }
  ],
  "source_url": "https://rplumber.ilo.org/data/indicator/?id=UNE_DEAP_SEX_AGE_RT_A&ref_area=USA&timefrom=2024&timeto=2025&format=.json",
  "total_returned": 50
}
```

### Response fields

| Field | Meaning |
|---|---|
| `indicator_id` | The requested ILOSTAT dataset identifier including the frequency suffix. |
| `source_url` | The full source URL used to fetch the indicator data. |
| `total_returned` | The total count of observation records returned in the response. |
| `observations[].indicator` | The base indicator code associated with the individual observation. |
| `observations[].ref_area` | The 3-letter ISO3 country or territory code for the observation. |
| `observations[].time` | The reference year or period for the reported observation. |
| `observations[].obs_value` | The numerical value of the indicator observation, such as a rate or count. |
| `observations[].obs_status` | The single-letter data quality or reporting status flag for the value. |
| `observations[].classif1` | Primary demographic or group classification, such as an age range identifier. |
| `observations[].sex` | The sex breakdown code for the observation, such as SEX_T for totals. |

### Notes

- The indicator_id parameter requires the frequency suffix appended (for example, _A for annual observations).
- You can look up valid indicator identifiers with [ilo/search-indicators](search-indicators.md) and country codes with [ilo/list-areas](list-areas.md).
- Responses default to a maximum of 50 observations unless a custom limit parameter is specified.
- Data comes from International Labour Organization and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ilo/get-indicator-data.json`](../../../catalog/models/ilo/get-indicator-data.json) · Store page: https://www.sandbase.ai/model/ilo/get-indicator-data
