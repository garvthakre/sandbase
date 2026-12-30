# U.S. Drought Monitor Drought Map Dates API: pricing, parameters and code examples

`droughtmonitor-unl-edu/drought-map-dates` · data API · U.S. Drought Monitor · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/u-s-drought-monitor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=droughtmonitor-unl-edu%2Fdrought-map-dates#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Which map week is current, which weekly dates exist for history queries, national drought totals.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=droughtmonitor-unl-edu%2Fdrought-map-dates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=droughtmonitor-unl-edu%2Fdrought-map-dates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "droughtmonitor-unl-edu/drought-map-dates"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('droughtmonitor-unl-edu/drought-map-dates', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("droughtmonitor-unl-edu/drought-map-dates", {});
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
	result, err := c.Run(ctx, "droughtmonitor-unl-edu/drought-map-dates", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/droughtmonitor-unl-edu/drought-map-dates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | How many map dates to list, newest first.  |

## Details

This API returns the U.S. Drought Monitor calendar metadata, release schedules, and national summary statistics by drought severity category. It also provides a reverse-chronological list of all available weekly map dates dating back to January 4, 2000. An optional limit parameter specifies how many historical map dates to return.

### Use cases

- Identify the most recent drought map date and its corresponding public release date.
- Retrieve valid weekly historical dates to construct queries for past drought data.
- Track nationwide land area and percentage coverage across all drought classifications.
- Determine the active validity date window for the current drought assessment.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/droughtmonitor-unl-edu/drought-map-dates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | How many map dates to list, newest first. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "current_map_date": "2026-12-22",
  "layer_map_date": "2026-12-22",
  "map_dates": [
    "2026-12-22"
  ],
  "national": [
    {
      "catagorical_perct": 17.06,
      "code": "D0",
      "cumulative_perct": 44.21,
      "dm": 0,
      "dm_area": 614102.5309275138,
      "label": "Abnormally Dry"
    }
  ],
  "newest_map_date": "2026-12-22",
  "observed_at_ms": 1798476198606,
  "oldest_map_date": "2000-01-04",
  "release_date": "2026-12-24",
  "sources": [
    {
      "name": "DateThisWeek (droughtmonitor.unl.edu page method)",
      "observed_at": "2026-12-28T16:43:18Z",
      "url": "https://droughtmonitor.unl.edu/Maps/Animations.aspx/DateThisWeek"
    }
  ],
  "total_map_dates": 1408,
  "valid_end": "2026-12-28",
  "valid_start": "2026-12-22"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `current_map_date` | The Tuesday assessment date for the currently active drought map, formatted as YYYY-MM-DD. |
| `release_date` | The Thursday date when the current map data was officially published, formatted as YYYY-MM-DD. |
| `valid_start` | The beginning date of the current map's validity period, formatted as YYYY-MM-DD. |
| `valid_end` | The ending date of the current map's validity period, formatted as YYYY-MM-DD. |
| `map_dates[]` | A list of weekly map dates in YYYY-MM-DD format, ordered from newest to oldest. |
| `total_map_dates` | The total number of weekly map dates recorded since the start of the dataset. |
| `national[].code` | The drought severity classification code, ranging from D0 (Abnormally Dry) to D4 (Exceptional Drought). |
| `national[].catagorical_perct` | The isolated percentage of national land area falling strictly within this drought category. |
| `national[].cumulative_perct` | The cumulative percentage of national land area at or above this drought severity level. |
| `national[].dm_area` | The total national land area categorized at this drought level, expressed in square units. |

### Notes

- The optional `limit` parameter controls how many items are returned in the `map_dates` array, returning the most recent dates first.
- All calendar dates in the response follow the ISO 8601 YYYY-MM-DD format.
- Weekly map updates correspond to data observed on Tuesdays and released publicly on Thursdays.
- Data comes from U.S. Drought Monitor and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/droughtmonitor-unl-edu/drought-map-dates.json`](../../../catalog/models/droughtmonitor-unl-edu/drought-map-dates.json) · Store page: https://www.sandbase.ai/model/droughtmonitor-unl-edu/drought-map-dates
