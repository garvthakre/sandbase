# BIS Data Portal bulk statistics Records Get API: pricing, parameters and code examples

`data-bis/records-get` · data API · BIS Data Portal bulk statistics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bis-data-portal-bulk-statistics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-bis%2Frecords-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up one series such as Q.US.R.628 in WS_SPP, or one observation by its record id bis:<dataflow>:<series key>:<TIME_PERIOD>.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-bis%2Frecords-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-bis%2Frecords-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-bis/records-get", "dataflow": "WS_SPP", "series_key": "Q.US.R.628"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-bis/records-get', {'dataflow': 'WS_SPP', 'series_key': 'Q.US.R.628'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-bis/records-get", {
  "dataflow": "WS_SPP",
  "series_key": "Q.US.R.628"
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
	result, err := c.Run(ctx, "data-bis/records-get", sandbase.Params{
		"dataflow": "WS_SPP",
		"series_key": "Q.US.R.628",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-bis/records-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dataflow` | string | yes | Pattern: ^[A-Za-z0-9_]{2,40}(,[0-9.]+)?$\|^BIS,[A-Za-z0-9_]{2,40},[0-9.]+$.  |
| `series_key` | string | yes | Full series key, dot-joined dimension codes in DSD order, e.g. Q.US.R.628 (WS_SPP) or Q.CH.0.O.0.2.6.0 (WS_CPP). No wildcards. Pattern: ^[A-Za-z0-9_]+(\.[A-Za-z0-9_]+)+$.  |
| `time_period` | string |  | Optional period, e.g. 2026-Q2 or 2024-03; returns only that observation. Pattern: ^[0-9]{4}(-[A-Z0-9-]{1,8})?$.  |

## Details

This API retrieves observation records and metadata for a specific statistical series identified by its dataflow and series key. It returns full historical observations, dimension labels, attribute definitions, and coverage periods. Requests require a dataflow ID and a dot-delimited series key, with an optional time period filter to isolate a single data point.

### Use cases

- Retrieve the complete historical time series for US real residential property prices using a known series key.
- Inspect dimension and attribute metadata to translate codes into human-readable labels such as country or frequency.
- Query a single observation for a specific period like a quarter or month using the time_period parameter.
- Check the latest release date, period coverage, and total observation count for a time series.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-bis/records-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataflow": "WS_SPP", "series_key": "Q.US.R.628"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataflow` | string | Yes | Pattern: ^[A-Za-z0-9_]{2,40}(,[0-9.]+)?$/^BIS,[A-Za-z0-9_]{2,40},[0-9.]+$. |
| `series_key` | string | Yes | Full series key, dot-joined dimension codes in DSD order, e.g. Q.US.R.628 (WS_SPP) or Q.CH.0.O.0.2.6.0 (WS_CPP). No wildcards. Pattern: ^[A-Za-z0-9_]+(\.[A-Za-z0-9_]+)+$. |
| `time_period` | string | No | Optional period, e.g. 2026-Q2 or 2024-03; returns only that observation. Pattern: ^[0-9]{4}(-[A-Z0-9-]{1,8})?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attributes": [
    {
      "code": "0",
      "id": "UNIT_MULT",
      "label": "Units"
    }
  ],
  "dataflow": "WS_SPP",
  "dimensions": [
    {
      "code": "Q",
      "id": "FREQ",
      "label": "Quarterly"
    }
  ],
  "end_date": "2026-Q3",
  "frequency": "Q",
  "last_updated": "2026-12-23",
  "observation_count": 227,
  "observations": [
    {
      "obs_conf": "F",
      "obs_pre_break": null,
      "obs_status": "A",
      "obs_value": 60.5788,
      "source_record_id": "bis:WS_SPP:Q.US.R.628:1970-Q1",
      "time_period": "1970-Q1"
    }
  ],
  "observed_at_ms": 1798474772032,
  "portal_dataflow_id": "BIS,WS_SPP,1.0",
  "publication_id": "sdmx:2026-12-23",
  "retrieved_at": "2026-12-28T16:19:31Z",
  "series_key": "Q.US.R.628",
  "source_record_id": "bis:WS_SPP:Q.US.R.628",
  "source_url": "https://stats.bis.org/api/v2/data/dataflow/BIS/WS_SPP/1.0/Q.US.R.628",
  "start_date": "1970-Q1",
  "title": "United States - Selected residential property prices, Real, Index, 2010 = 100",
  "topic_id": "RPP",
  "unit": "Index, 2010 = 100"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | Full descriptive title of the series, including the reference area, metric type, and base year. |
| `unit` | Unit of measurement applied to the observation values, such as an index base year or currency. |
| `frequency` | Reporting frequency code for the series, such as Q for quarterly. |
| `start_date` | Earliest observation period available in the series, formatted as an SDMX time period. |
| `end_date` | Most recent observation period available in the series, formatted as an SDMX time period. |
| `observation_count` | Total number of observation entries returned in the observations array. |
| `dimensions[].label` | Human-readable label for a dimension entry, such as United States or Quarterly. |
| `observations[].time_period` | Time period code for the specific observation, such as 1970-Q1. |
| `observations[].obs_value` | Numeric measurement recorded for the observation period. |
| `observations[].obs_status` | Observation status code indicating data characteristics, such as normal value or estimate. |

### Notes

- The series_key parameter must contain dot-joined dimension codes in exact DSD order without wildcards, such as Q.US.R.628.
- Providing time_period restricts the result to that single period; an error is returned if the series contains no data for that period.
- To discover available series keys and dataflows, use [data-bis/records-list](records-list.md) or [data-bis/dataflows-list](dataflows-list.md).
- Data comes from BIS Data Portal bulk statistics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-bis/records-get.json`](../../../catalog/models/data-bis/records-get.json) · Store page: https://www.sandbase.ai/model/data-bis/records-get
