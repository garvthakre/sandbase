# Deutsche Bundesbank Statistics & Time Series API: pricing, parameters and code examples

`bundesbank-de/get-series` · data API · Deutsche Bundesbank Statistics & · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/deutsche-bundesbank-statistics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bundesbank-de%2Fget-series#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving historical or latest observations for any Bundesbank statistical time series (exchange rates, German Bund yields, interest rates, inflation, balance of payments).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bundesbank-de%2Fget-series#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bundesbank-de%2Fget-series#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bundesbank-de/get-series", "flow": "BBEX3", "key": "D.USD.EUR.BB.AC.000"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bundesbank-de/get-series', {'flow': 'BBEX3', 'key': 'D.USD.EUR.BB.AC.000'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bundesbank-de/get-series", {
  "flow": "BBEX3",
  "key": "D.USD.EUR.BB.AC.000"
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
	result, err := c.Run(ctx, "bundesbank-de/get-series", sandbase.Params{
		"flow": "BBEX3",
		"key": "D.USD.EUR.BB.AC.000",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bundesbank-de/get-series` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `key` | string | yes | SDMX series key within the dataflow (e.g. 'D.USD.EUR.BB.AC.000' or 'D.REN.EUR.A630.000000WT1010.A').  |
| `flow` | string | yes | SDMX dataflow identifier (e.g. 'BBEX3', 'BBSSY', 'BBSIS').  |
| `last_n` | number |  | Return only the most recent N observations (default 20 when neither start_period nor end_period is set).  |
| `end_period` | string |  | Optional ISO end period filter (e.g. '2026-12-31').  |
| `start_period` | string |  | Optional ISO start period filter (e.g. '2026-01-01' or '2025-01').  |

## Details

This API retrieves official Deutsche Bundesbank SDMX-JSON statistical time series data, including central bank interest rates, exchange rates, and bond yields. It requires an SDMX dataflow identifier and a specific series key. You can filter the returned observations by date range or restrict the output to the most recent values.

### Use cases

- Tracking historical and current German Federal bond (Bund) yield curves for fixed-income modeling.
- Fetching daily euro foreign exchange reference rates for automated currency conversions and accounting audits.
- Monitoring German economic indicators and inflation metrics for macroeconomic research.
- Integrating official European and German benchmark interest rates into financial risk systems.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bundesbank-de/get-series" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"flow": "BBEX3", "key": "D.USD.EUR.BB.AC.000"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `end_period` | string | No | Optional ISO end period filter (e.g. '2026-12-31'). |
| `flow` | string | Yes | SDMX dataflow identifier (e.g. 'BBEX3', 'BBSSY', 'BBSIS'). |
| `key` | string | Yes | SDMX series key within the dataflow (e.g. 'D.USD.EUR.BB.AC.000' or 'D.REN.EUR.A630.000000WT1010.A'). |
| `last_n` | number | No | Return only the most recent N observations (default 20 when neither start_period nor end_period is set). |
| `start_period` | string | No | Optional ISO start period filter (e.g. '2026-01-01' or '2025-01'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "decimals": "4",
  "flow": "BBEX3",
  "key": "D.USD.EUR.BB.AC.000",
  "observation_count": 20,
  "observations": [
    {
      "period": "2026-12-09",
      "value": 1.088
    }
  ],
  "prepared_at": "2026-12-28T14:59:58.000Z",
  "series_id": "BBEX3.D.USD.EUR.BB.AC.000",
  "unit": "USD",
  "url": "https://api.statistiken.bundesbank.de/rest/data/BBEX3/D.USD.EUR.BB.AC.000?format=sdmx_json&lastNObservations=20"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `flow` | The SDMX dataflow identifier supplied in the request, such as 'BBEX3'. |
| `key` | The SDMX series key defining the specific dimensions of the time series. |
| `series_id` | The full unique identifier combining the dataflow and series key. |
| `observation_count` | The total number of observation records returned in the response array. |
| `observations[]` | Array containing chronological time series observations. |
| `observations[].period` | Date or period for the observation in ISO format (e.g., 'YYYY-MM-DD'). |
| `observations[].value` | Numeric value recorded for the corresponding observation period. |
| `unit` | Unit of measurement or currency for the series values (e.g., 'USD'). |
| `prepared_at` | ISO 8601 timestamp indicating when the dataset payload was generated by the Bundesbank system. |

### Notes

- When neither 'start_period' nor 'end_period' is provided, the API defaults to returning the 20 most recent observations.
- Period filters must follow ISO date conventions, such as 'YYYY-MM-DD' for daily series or 'YYYY-MM' for monthly series.
- To find available dataflow identifiers to use in the 'flow' parameter, consult [bundesbank-de/list-dataflows](list-dataflows.md).
- Data comes from Deutsche Bundesbank Statistics & and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bundesbank-de/get-series.json`](../../../catalog/models/bundesbank-de/get-series.json) · Store page: https://www.sandbase.ai/model/bundesbank-de/get-series
