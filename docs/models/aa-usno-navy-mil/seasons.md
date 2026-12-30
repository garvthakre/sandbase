# USNO astronomical data Seasons API: pricing, parameters and code examples

`aa-usno-navy-mil/seasons` · data API · USNO astronomical data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usno-astronomical-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aa-usno-navy-mil%2Fseasons#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When does spring or winter start, what time is the equinox, when is Earth closest to the Sun.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aa-usno-navy-mil%2Fseasons#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aa-usno-navy-mil%2Fseasons#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aa-usno-navy-mil/seasons", "year": 1700}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aa-usno-navy-mil/seasons', {'year': 1700})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aa-usno-navy-mil/seasons", {
  "year": 1700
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
	result, err := c.Run(ctx, "aa-usno-navy-mil/seasons", sandbase.Params{
		"year": 1700,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aa-usno-navy-mil/seasons` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dst` | boolean |  | Apply US daylight saving time rules (1967 onward) on top of tz_offset_hours. Defaults to false. USNO only knows the US rules, so for other countries pass the offset in force on the date instead.  |
| `year` | number | yes | Calendar year, 1700 to 2100.  |
| `tz_offset_hours` | number |  | Hours east of Greenwich (UT offset), -12 to 14: -5 for US Eastern Standard Time, 1 for Central European Time, 5.5 for India. Defaults to 0 (UT). Times are on this fixed offset unless dst applies.  |

## Details

This API returns the dates and times of the equinoxes, solstices, perihelion, and aphelion for a specified calendar year. It requires a target year between 1700 and 2100, with optional parameters to adjust event times for a designated UTC offset and US daylight saving time rules.

### Use cases

- Determining the exact start times of astronomical seasons for calendar and scheduling applications.
- Finding the annual dates and times when Earth reaches perihelion and aphelion.
- Displaying equinox and solstice milestones adjusted to a specific local time zone.
- Triggering seasonal application updates or automated notifications based on astronomical transitions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aa-usno-navy-mil/seasons" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"year": 1700}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dst` | boolean | No | Apply US daylight saving time rules (1967 onward) on top of tz_offset_hours. Defaults to false. USNO only knows the US rules, so for other countries pass the offset in force on the date instead. |
| `tz_offset_hours` | number | No | Hours east of Greenwich (UT offset), -12 to 14: -5 for US Eastern Standard Time, 1 for Central European Time, 5.5 for India. Defaults to 0 (UT). Times are on this fixed offset unless dst applies. |
| `year` | number | Yes | Calendar year, 1700 to 2100. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dst_requested": false,
  "events": [
    {
      "clock": null,
      "date": "1700-03-20",
      "event": "march_equinox",
      "phenomenon": "Equinox",
      "time": "14:26"
    }
  ],
  "observed_at_ms": 1798473498574,
  "source_url": "https://aa.usno.navy.mil/api/seasons?year=1700&tz=0&dst=false",
  "tz_offset_hours": 0,
  "year": 1700
}
```

### Response fields

| Field | Meaning |
|---|---|
| `year` | The four-digit calendar year evaluated for the astronomical events. |
| `tz_offset_hours` | The time zone offset applied to the event times, represented in hours east of UTC. |
| `dst_requested` | Boolean flag indicating whether US daylight saving time rules were applied to the calculation. |
| `events[].event` | Machine-readable name of the astronomical event, such as march_equinox, june_solstice, or aphelion. |
| `events[].phenomenon` | Descriptive category of the astronomical occurrence, such as Equinox, Solstice, Perihelion, or Aphelion. |
| `events[].date` | The local calendar date of the event in YYYY-MM-DD format. |
| `events[].time` | The time of the event in 24-hour HH:MM format adjusted to the specified time zone offset. |
| `events[].clock` | Clock or time standard indicator, returned as null when not explicitly designated. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds recording when the response was generated. |

### Notes

- The year parameter is restricted to integer values between 1700 and 2100.
- The tz_offset_hours parameter accepts numbers from -12 to 14, supporting decimal values for half-hour and quarter-hour offsets.
- The dst parameter applies only United States daylight saving time regulations from 1967 onward; for other jurisdictions, calculate and provide the effective UTC offset directly.
- For daily rise, set, and twilight calculations, refer to [aa-usno-navy-mil/sun-moon-day](sun-moon-day.md).
- Data comes from USNO astronomical data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aa-usno-navy-mil/seasons.json`](../../../catalog/models/aa-usno-navy-mil/seasons.json) · Store page: https://www.sandbase.ai/model/aa-usno-navy-mil/seasons
