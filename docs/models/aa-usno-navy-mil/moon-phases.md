# USNO astronomical data Moon Phases API: pricing, parameters and code examples

`aa-usno-navy-mil/moon-phases` · data API · USNO astronomical data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usno-astronomical-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aa-usno-navy-mil%2Fmoon-phases#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When is the next full moon or new moon, list the full moons of 2027, how many days until the first quarter.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aa-usno-navy-mil%2Fmoon-phases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aa-usno-navy-mil%2Fmoon-phases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aa-usno-navy-mil/moon-phases", "year": 2027}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aa-usno-navy-mil/moon-phases', {'year': 2027})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aa-usno-navy-mil/moon-phases", {
  "year": 2027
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
	result, err := c.Run(ctx, "aa-usno-navy-mil/moon-phases", sandbase.Params{
		"year": 2027,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aa-usno-navy-mil/moon-phases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Every primary phase of this year (1700 to 2100). Pass this or start_date.  |
| `count` | number |  | How many phases from start_date, 1 to 99 (default 4, about one lunar month).  |
| `start_date` | string |  | List phases on or after this date, YYYY-MM-DD. Pass this or year.  |

## Details

This API returns the dates and Universal Times for primary Moon phases (New Moon, First Quarter, Full Moon, and Last Quarter) spanning years 1700 through 2100. Requests require either a single calendar year or a starting date paired with an optional count of consecutive phases.

### Use cases

- Find the exact date and UTC time for the next upcoming full moon or new moon.
- Generate a complete calendar of lunar phases for a specific calendar year.
- Calculate countdown timers to the nearest first quarter moon for stargazing planning.
- Retrieve an ordered series of lunar phases over several consecutive months starting from a given day.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aa-usno-navy-mil/moon-phases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"year": 2027}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `count` | number | No | How many phases from start_date, 1 to 99 (default 4, about one lunar month). |
| `start_date` | string | No | List phases on or after this date, YYYY-MM-DD. Pass this or year. |
| `year` | number | No | Every primary phase of this year (1700 to 2100). Pass this or start_date. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798476767756,
  "phases": [
    {
      "date": "2027-01-07",
      "datetime_utc": "2027-01-07T20:24Z",
      "phase": "New Moon",
      "time_ut": "20:24"
    }
  ],
  "query": {
    "count": null,
    "start_date": null,
    "year": 2027
  },
  "source_url": "https://aa.usno.navy.mil/api/moon/phases/year?year=2027",
  "total": 49
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix timestamp in milliseconds when the query was processed. |
| `phases[].date` | Date of the lunar phase in YYYY-MM-DD format. |
| `phases[].datetime_utc` | Combined ISO 8601 date and time in UTC format (YYYY-MM-DDTHH:MMZ). |
| `phases[].phase` | Name of the primary lunar phase (such as New Moon, First Quarter, or Full Moon). |
| `phases[].time_ut` | Time of the phase occurrence in Universal Time (HH:MM). |
| `query.year` | The four-digit calendar year supplied in the request, or null if a start date was used. |
| `source_url` | The direct upstream URL used to retrieve the lunar phase calculation. |
| `total` | Total count of lunar phase events returned in the phases array. |

### Notes

- You must specify either 'year' (supported between 1700 and 2100) or 'start_date' (in YYYY-MM-DD format), but not both.
- When querying by 'start_date', 'count' accepts an integer from 1 to 99 and defaults to 4.
- Reported times are in Universal Time (UT/UTC); you must add or subtract your local timezone offset to get local civil time.
- For daily solar and lunar transit times, refer to [aa-usno-navy-mil/sun-moon-day](sun-moon-day.md).
- Data comes from USNO astronomical data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aa-usno-navy-mil/moon-phases.json`](../../../catalog/models/aa-usno-navy-mil/moon-phases.json) · Store page: https://www.sandbase.ai/model/aa-usno-navy-mil/moon-phases
