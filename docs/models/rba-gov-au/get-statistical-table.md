# Reserve Bank of Australia Get Statistical Table API: pricing, parameters and code examples

`rba-gov-au/get-statistical-table` · data API · Reserve Bank of Australia · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/reserve-bank-of-australia.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rba-gov-au%2Fget-statistical-table#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading structured RBA macroeconomic time-series data such as the Australian cash rate target, money market yields, or AUD exchange rates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rba-gov-au%2Fget-statistical-table#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rba-gov-au%2Fget-statistical-table#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rba-gov-au/get-statistical-table", "table": "f1.1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rba-gov-au/get-statistical-table', {'table': 'f1.1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rba-gov-au/get-statistical-table", {
  "table": "f1.1"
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
	result, err := c.Run(ctx, "rba-gov-au/get-statistical-table", sandbase.Params{
		"table": "f1.1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rba-gov-au/get-statistical-table` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Number of most recent observations to return, newest first (default 12).  |
| `table` | string | yes | RBA statistical table code (e.g. 'f1.1', 'f11', 'a2', 'g1', 'h1'). Pattern: ^[a-zA-Z0-9.-]{1,20}$.  |
| `series_ids` | array |  | Optional list of RBA Series IDs to include (e.g. ['FIRMMCRT', 'FIRMMCRI']).  |

## Details

This API retrieves and parses macroeconomic statistical tables published by the Reserve Bank of Australia (RBA). It requires an RBA table code, such as 'f1.1' or 'g1', and accepts optional filters for specific series IDs and observation record limits. The response includes table-level metadata, series definitions, and the most recent time-series data points ordered newest first.

### Use cases

- Tracking changes in the Australian cash rate target and money market interbank yields.
- Pulling historical and current Australian dollar foreign exchange rates for financial modeling.
- Monitoring national economic indicators like inflation and GDP growth rates directly from central bank publications.
- Ingesting standardized Australian monetary data into internal dashboards and quantitative trading pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rba-gov-au/get-statistical-table" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"table": "f1.1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Number of most recent observations to return, newest first (default 12). |
| `series_ids` | array<string> | No | Optional list of RBA Series IDs to include (e.g. ['FIRMMCRT', 'FIRMMCRI']). |
| `table` | string | Yes | RBA statistical table code (e.g. 'f1.1', 'f11', 'a2', 'g1', 'h1'). Pattern: ^[a-zA-Z0-9.-]{1,20}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "csv_url": "https://www.rba.gov.au/statistics/tables/csv/f1.1-data.csv",
  "observations": [
    {
      "date": "30/11/2026",
      "values": {
        "FIRMMBAB180": "5.25",
        "FIRMMBAB30": "4.80",
        "FIRMMBAB90": "4.93",
        "FIRMMCRI": "4.83",
        "FIRMMCRIHM": "4.83",
        "FIRMMCRILM": "4.83",
        "FIRMMCRINM": "230",
        "FIRMMCRIVM": "28890",
        "FIRMMCRT": "4.83",
        "FIRMMOIS1": null,
        "FIRMMOIS3": null,
        "FIRMMOIS6": null,
        "FIRMMTN1": null,
        "FIRMMTN3": null,
        "FIRMMTN6": null
      }
    }
  ],
  "series": [
    {
      "frequency": "Monthly",
      "publication_date": "01-Dec-2026",
      "series_id": "FIRMMCRT",
      "title": "Cash Rate Target",
      "units": "Per cent"
    }
  ],
  "table_id": "f1.1",
  "table_title": "F1.1 INTEREST RATES AND YIELDS – MONEY MARKET"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `table_id` | The unique RBA statistical table code requested, such as 'f1.1'. |
| `table_title` | The full official title and category description of the RBA statistical table. |
| `csv_url` | The direct public URL to the official RBA CSV data file corresponding to the table. |
| `series[].series_id` | The unique identifier code for a specific data series within the table (e.g., 'FIRMMCRT'). |
| `series[].title` | The descriptive name of the individual data series. |
| `series[].frequency` | The reporting interval of the series, such as 'Monthly' or 'Daily'. |
| `series[].units` | The unit of measurement for the series values, such as 'Per cent'. |
| `observations[].date` | The observation date represented as a string formatted as DD/MM/YYYY. |
| `observations[].values` | A key-value map associating series IDs to their recorded values as strings or null if unrecorded. |

### Notes

- The `table` parameter must match the alphanumeric code pattern `^[a-zA-Z0-9.-]{1,20}$` (e.g., 'f1.1', 'f11', 'g1').
- The `limit` parameter controls how many observation dates are returned (defaults to 12, ordered newest first).
- Series values are returned as string-formatted numbers or `null` when data is missing for a given period.
- To discover or monitor updates to RBA releases and documents, consider using [rba-gov-au/list-feed](list-feed.md).
- Data comes from Reserve Bank of Australia and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rba-gov-au/get-statistical-table.json`](../../../catalog/models/rba-gov-au/get-statistical-table.json) · Store page: https://www.sandbase.ai/model/rba-gov-au/get-statistical-table
