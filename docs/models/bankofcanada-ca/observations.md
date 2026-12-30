# Bank of Canada Observations API: pricing, parameters and code examples

`bankofcanada-ca/observations` · data API · Bank of Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bank-of-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bankofcanada-ca%2Fobservations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Any Bank of Canada statistic not covered by policy_rate, fx_rates or bond_yields, or a Valet observations URL someone pasted; find names with search_series.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bankofcanada-ca%2Fobservations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bankofcanada-ca%2Fobservations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bankofcanada-ca/observations", "recent": 5, "series": ["FXUSDCAD", "V39079"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bankofcanada-ca/observations', {'recent': 5, 'series': ['FXUSDCAD', 'V39079']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bankofcanada-ca/observations", {
  "recent": 5,
  "series": [
    "FXUSDCAD",
    "V39079"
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
	result, err := c.Run(ctx, "bankofcanada-ca/observations", sandbase.Params{
		"recent": 5,
		"series": []any{"FXUSDCAD", "V39079"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bankofcanada-ca/observations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `group` | string |  | One Valet group name. Exclusive with series. Pattern: ^[A-Za-z0-9._-]+$.  |
| `order` | string |  | Row order by period key. Default desc (newest first).  |
| `recent` | number |  | The latest N observations per series instead of a date or range.  |
| `series` | array |  | Valet series names. Exclusive with group.  |
| `end_date` | string |  | Range end, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `start_date` | string |  | Range start, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `recent_weeks` | number |  | Recent weeks.  |
| `recent_years` | number |  | Recent years.  |
| `recent_months` | number |  | Recent months.  |
| `max_observations` | number |  | Cap on returned values (default 2000); more is reported as partial coverage.  |

## Details

This API retrieves historical and recent observation records from the Bank of Canada Valet system for up to 20 individual series or a single series group. Requests require either a list of series identifiers or a group name, paired with optional date boundaries or recency filters. It returns normalized time-series data points alongside descriptive metadata for each requested metric.

### Use cases

- Track daily foreign exchange fluctuations by requesting recent observations for currency pairs such as FXUSDCAD.
- Monitor historical overnight policy rate targets alongside long-term benchmark bond yields across a customized date range.
- Retrieve comprehensive financial metrics for predefined groups like CORRA or chartered bank interest rates.
- Extract raw historical index numbers for Canadian consumer price index (CPI) and commodity price indicators.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bankofcanada-ca/observations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"recent": 5, "series": ["FXUSDCAD", "V39079"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `end_date` | string | No | Range end, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `group` | string | No | One Valet group name. Exclusive with series. Pattern: ^[A-Za-z0-9._-]+$. |
| `max_observations` | number | No | Cap on returned values (default 2000); more is reported as partial coverage. |
| `order` | string | No | Row order by period key. Default desc (newest first). |
| `recent` | number | No | The latest N observations per series instead of a date or range. |
| `recent_months` | number | No | Recent months. |
| `recent_weeks` | number | No | Recent weeks. |
| `recent_years` | number | No | Recent years. |
| `series` | array<string> | No | Valet series names. Exclusive with group. |
| `start_date` | string | No | Range start, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Source: Bank of Canada",
  "dimension": {
    "key": "d",
    "name": "Date"
  },
  "group": null,
  "observation_count": 10,
  "observations": [
    {
      "key": "2026-12-24",
      "number": 1.4339,
      "series": "FXUSDCAD",
      "value": "1.4339"
    }
  ],
  "observed_at_ms": 1798477841795,
  "period_count": 6,
  "series": [
    {
      "date_format": "daily",
      "description": "Daily average exchange rate of the US dollar in Canadian dollars.",
      "frequency": "Business daily",
      "label": "USD/CAD",
      "name": "FXUSDCAD",
      "unit": "Canadian dollars per US dollar"
    }
  ],
  "source_url": "https://www.bankofcanada.ca/valet/observations/FXUSDCAD,V39079/json?recent=5",
  "target": {
    "kind": "series",
    "names": [
      "FXUSDCAD"
    ]
  },
  "terms_url": "https://www.bankofcanada.ca/terms/",
  "truncated": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observations[].key` | The date or period identifier for the observation, formatted as YYYY-MM-DD for daily series. |
| `observations[].series` | The identifier of the series associated with this specific observation data point. |
| `observations[].number` | The observed metric value parsed as a numeric float or integer. |
| `observations[].value` | The original observation metric value represented as a raw text string. |
| `observation_count` | The total count of observation data points returned across all requested series in the response. |
| `period_count` | The number of unique reporting periods or dates covered by the returned observations. |
| `series[].name` | The unique code identifying the series, matching the requested series or group members. |
| `series[].unit` | The unit of measurement used for the series values, such as 'Percent' or 'Canadian dollars per US dollar'. |
| `truncated` | A boolean indicating whether results were cut off because they exceeded the max_observations threshold. |

### Notes

- The request must supply either 'series' (up to 20 names) or 'group', as the two parameters are mutually exclusive.
- Date filtering can be controlled using 'start_date' and 'end_date' in 'YYYY-MM-DD' format, or through relative limits such as 'recent', 'recent_weeks', 'recent_months', or 'recent_years'.
- Responses default to a maximum limit of 2,000 values, which can be modified via 'max_observations' up to the API ceiling.
- To find valid series or group names before calling this endpoint, use [bankofcanada-ca/search-series](search-series.md) or inspect details with [bankofcanada-ca/describe-series](describe-series.md).
- Data comes from Bank of Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bankofcanada-ca/observations.json`](../../../catalog/models/bankofcanada-ca/observations.json) · Store page: https://www.sandbase.ai/model/bankofcanada-ca/observations
