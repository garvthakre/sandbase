# USNO astronomical data Solar Eclipse Local API: pricing, parameters and code examples

`aa-usno-navy-mil/solar-eclipse-local` · data API · USNO astronomical data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usno-astronomical-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aa-usno-navy-mil%2Fsolar-eclipse-local#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Will I see the eclipse from my city, how much of the Sun was covered in Dallas on 2024-04-08, when did totality start.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aa-usno-navy-mil%2Fsolar-eclipse-local#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aa-usno-navy-mil%2Fsolar-eclipse-local#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aa-usno-navy-mil/solar-eclipse-local", "date": "2024-04-08", "latitude": 32.78, "longitude": -96.8}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aa-usno-navy-mil/solar-eclipse-local', {'date': '2024-04-08', 'latitude': 32.78, 'longitude': -96.8})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aa-usno-navy-mil/solar-eclipse-local", {
  "date": "2024-04-08",
  "latitude": 32.78,
  "longitude": -96.8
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
	result, err := c.Run(ctx, "aa-usno-navy-mil/solar-eclipse-local", sandbase.Params{
		"date": "2024-04-08",
		"latitude": 32.78,
		"longitude": -96.8,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aa-usno-navy-mil/solar-eclipse-local` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string | yes | Date of the eclipse, YYYY-MM-DD (1996 to 2026); the UT date or the local date one day either side both work.  |
| `height_m` | number |  | Height above the ellipsoid in meters, -90 to 10999. Defaults to 0.  |
| `latitude` | number | yes | Decimal degrees, north positive.  |
| `longitude` | number | yes | Decimal degrees, east positive.  |

## Details

This API calculates the local circumstances of a solar eclipse for a specified geographic position. It returns visibility status, local eclipse type, coverage percentage, phase durations, and exact contact times along with solar altitude and azimuth. Requests require a date between 1996 and 2026, decimal latitude and longitude coordinates, and an optional elevation in meters.

### Use cases

- Determine whether a solar eclipse is visible as total, annular, or partial from a specific city.
- Calculate the exact start time and duration of totality to plan photography or observation sessions.
- Check the percentage of solar disk obscuration and maximum eclipse timing for educational demonstrations.
- Find the Sun's altitude and azimuth during each eclipse contact to evaluate local terrain obstructions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aa-usno-navy-mil/solar-eclipse-local" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"date": "2024-04-08", "latitude": 32.78, "longitude": -96.8}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | Yes | Date of the eclipse, YYYY-MM-DD (1996 to 2026); the UT date or the local date one day either side both work. |
| `height_m` | number | No | Height above the ellipsoid in meters, -90 to 10999. Defaults to 0. |
| `latitude` | number | Yes | Decimal degrees, north positive. |
| `longitude` | number | Yes | Decimal degrees, east positive. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "annularity_seconds": null,
  "delta_t_seconds": 72.8,
  "duration_seconds": 9560.8,
  "eclipse_date": "2024-04-08",
  "event": "Solar Eclipse of 2024 April 08",
  "height_m": 0,
  "latitude": 32.78,
  "local_type": "total",
  "longitude": -96.8,
  "magnitude": 1.015,
  "obscuration_percent": 100,
  "observed_at_ms": 1798476767832,
  "phases": [
    {
      "altitude_deg": 60.6,
      "azimuth_deg": 145.3,
      "date": "2024-04-08",
      "phenomenon": "Eclipse Begins",
      "position_angle_deg": 226.2,
      "time_ut": "17:23:14.7",
      "vertex_angle_deg": 255.4
    }
  ],
  "requested_date": "2024-04-08",
  "source_url": "https://aa.usno.navy.mil/api/eclipses/solar/date?date=2024-04-08&coords=32.78,-96.8&height=0",
  "totality_seconds": 231.9,
  "visible": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `visible` | Boolean flag indicating whether any part of the eclipse is visible from the specified location. |
| `local_type` | The local character of the eclipse at the given coordinates, such as "total", "annular", or "partial". |
| `magnitude` | Fraction of the Sun's diameter covered by the Moon at maximum eclipse. |
| `obscuration_percent` | Percentage of the Sun's visible surface area covered by the Moon at maximum eclipse. |
| `totality_seconds` | Duration of the total phase in seconds, or null if totality does not occur at the location. |
| `phases[].phenomenon` | Name of the eclipse event contact stage, such as "Eclipse Begins" or "Totality Begins". |
| `phases[].time_ut` | Universal Time (UT) of the contact phenomenon in HH:MM:SS.S format. |
| `phases[].altitude_deg` | Elevation angle of the Sun above the horizon in degrees at the contact time. |
| `phases[].azimuth_deg` | Horizontal direction of the Sun in degrees measured eastward from true north at the contact time. |

### Notes

- Date queries are strictly limited to the years 1996 through 2026; use [aa-usno-navy-mil/solar-eclipses-in-year](solar-eclipses-in-year.md) to identify target eclipse dates.
- Coordinates must use decimal degrees with positive values for north latitude and east longitude.
- When an eclipse does not reach the specified location, "visible" returns false and duration values return as null.
- Data comes from USNO astronomical data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aa-usno-navy-mil/solar-eclipse-local.json`](../../../catalog/models/aa-usno-navy-mil/solar-eclipse-local.json) · Store page: https://www.sandbase.ai/model/aa-usno-navy-mil/solar-eclipse-local
