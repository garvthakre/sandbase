# USNO astronomical data Sun Moon Day API: pricing, parameters and code examples

`aa-usno-navy-mil/sun-moon-day` · data API · USNO astronomical data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usno-astronomical-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aa-usno-navy-mil%2Fsun-moon-day#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Questions like what time is sunset in Paris on a date, when does civil twilight end, golden-hour planning, how long is the day, when does the Moon rise tonight, how full is the Moon.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aa-usno-navy-mil%2Fsun-moon-day#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aa-usno-navy-mil%2Fsun-moon-day#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aa-usno-navy-mil/sun-moon-day", "date": "2027-01-07", "latitude": 10, "longitude": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aa-usno-navy-mil/sun-moon-day', {'date': '2027-01-07', 'latitude': 10, 'longitude': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aa-usno-navy-mil/sun-moon-day", {
  "date": "2027-01-07",
  "latitude": 10,
  "longitude": 10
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
	result, err := c.Run(ctx, "aa-usno-navy-mil/sun-moon-day", sandbase.Params{
		"date": "2027-01-07",
		"latitude": 10,
		"longitude": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aa-usno-navy-mil/sun-moon-day` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dst` | boolean |  | Apply US daylight saving time rules (1967 onward) on top of tz_offset_hours. Defaults to false. USNO only knows the US rules, so for other countries pass the offset in force on the date instead.  |
| `date` | string | yes | Local calendar date, YYYY-MM-DD (1700 to 2100).  |
| `latitude` | number | yes | Decimal degrees, north positive.  |
| `longitude` | number | yes | Decimal degrees, east positive.  |
| `tz_offset_hours` | number |  | Hours east of Greenwich (UT offset), -12 to 14: -5 for US Eastern Standard Time, 1 for Central European Time, 5.5 for India. Defaults to 0 (UT). Times are on this fixed offset unless dst applies.  |

## Details

This API returns daily astronomical events for the Sun and Moon, including sunrise, sunset, civil twilight, day length, moonrise, moonset, and lunar phase details for a specific location. It requires a calendar date between 1700 and 2100 along with geographic coordinates. Event times are provided in local time based on the supplied UTC offset and daylight saving configuration.

### Use cases

- Determine local sunrise, sunset, and civil twilight boundaries for outdoor scheduling and photography.
- Look up moonrise, moonset, and lunar illumination percentage for stargazing or maritime planning.
- Calculate total daily sunlight in minutes at a target latitude and longitude for solar power analysis.
- Identify whether the Sun or Moon remains continuously above or below the horizon in polar latitudes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aa-usno-navy-mil/sun-moon-day" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"date": "2027-01-07", "latitude": 10, "longitude": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | Yes | Local calendar date, YYYY-MM-DD (1700 to 2100). |
| `dst` | boolean | No | Apply US daylight saving time rules (1967 onward) on top of tz_offset_hours. Defaults to false. USNO only knows the US rules, so for other countries pass the offset in force on the date instead. |
| `latitude` | number | Yes | Decimal degrees, north positive. |
| `longitude` | number | Yes | Decimal degrees, east positive. |
| `tz_offset_hours` | number | No | Hours east of Greenwich (UT offset), -12 to 14: -5 for US Eastern Standard Time, 1 for Central European Time, 5.5 for India. Defaults to 0 (UT). Times are on this fixed offset unless dst applies. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "date": "2027-01-07",
  "day_of_week": "Thursday",
  "dst_in_effect": false,
  "dst_requested": false,
  "events": [
    {
      "body": "sun",
      "clock": null,
      "phenomenon": "Begin Civil Twilight",
      "time": "05:16"
    }
  ],
  "latitude": 10,
  "longitude": 10,
  "moon": {
    "continuously": null,
    "lower_transit": null,
    "rise": "05:18",
    "set": "17:02",
    "upper_transit": "11:10"
  },
  "moon_phase": {
    "closest_primary_phase": {
      "date": "2027-01-07",
      "phase": "New Moon",
      "time": "20:24"
    },
    "current": "New Moon",
    "fraction_illuminated_percent": 0
  },
  "observed_at_ms": 1798473499928,
  "source_url": "https://aa.usno.navy.mil/api/rstt/oneday?date=2027-01-07&coords=10,10&tz=0&dst=false",
  "sun": {
    "begin_civil_twilight": "05:16",
    "continuously": null,
    "day_length_minutes": 694,
    "end_civil_twilight": "17:36",
    "lower_transit": null,
    "rise": "05:39",
    "set": "17:13",
    "twilight_continuously": null,
    "upper_transit": "11:26"
  },
  "tz_offset_hours": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `events[].phenomenon` | Name of the astronomical phenomenon, such as 'Begin Civil Twilight', 'Rise', or 'Upper Transit'. |
| `events[].time` | Local time of the event in 24-hour HH:MM format. |
| `sun.begin_civil_twilight` | Local time when morning civil twilight begins in HH:MM format. |
| `sun.rise` | Local time of sunrise in HH:MM format. |
| `sun.set` | Local time of sunset in HH:MM format. |
| `sun.day_length_minutes` | Total duration of daylight for the specified date, measured in minutes. |
| `moon.rise` | Local time of moonrise in HH:MM format, or null if no moonrise occurs on this date. |
| `moon.set` | Local time of moonset in HH:MM format, or null if no moonset occurs on this date. |
| `moon_phase.current` | Name of the current lunar phase on the given date, such as 'New Moon'. |
| `moon_phase.fraction_illuminated_percent` | Percentage of the Moon's visible disk illuminated by sunlight, expressed as an integer from 0 to 100. |

### Notes

- Dates must be formatted as YYYY-MM-DD within the supported range of 1700 to 2100.
- The `dst` parameter applies US daylight saving time rules only; for locations outside the US, provide the exact local offset directly in `tz_offset_hours`.
- In polar regions experiencing midnight sun or polar night, rise and set times evaluate to null and conditions are noted in the `continuously` fields.
- For annual lunar cycle schedules, query [aa-usno-navy-mil/moon-phases](moon-phases.md).
- Data comes from USNO astronomical data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aa-usno-navy-mil/sun-moon-day.json`](../../../catalog/models/aa-usno-navy-mil/sun-moon-day.json) · Store page: https://www.sandbase.ai/model/aa-usno-navy-mil/sun-moon-day
