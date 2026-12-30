# National Weather Service API Observations API: pricing, parameters and code examples

`api-weather/observations` · data API · National Weather Service API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-weather-service-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=api-weather%2Fobservations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Readings from the last hours or days at a station (temperature, wind, rain, pressure every few minutes to hourly).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=api-weather%2Fobservations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=api-weather%2Fobservations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "api-weather/observations", "station_id": "KBNA"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('api-weather/observations', {'station_id': 'KBNA'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("api-weather/observations", {
  "station_id": "KBNA"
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
	result, err := c.Run(ctx, "api-weather/observations", sandbase.Params{
		"station_id": "KBNA",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/api-weather/observations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `end` | string |  | Latest observation time, ISO 8601 with offset. Must not be before start. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}(Z\|[+-][0-9]{2}:[0-9]{2})$.  |
| `limit` | number |  | Observations per page.  |
| `start` | string |  | Earliest observation time, ISO 8601 with offset (e.g. 2026-11-03T12:00:00Z). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}(Z\|[+-][0-9]{2}:[0-9]{2})$.  |
| `station_id` | string | yes | NWS station identifier as the API states it (ICAO such as KBNA or PANC, MesoWest ids such as 0679W). Case-insensitive on input; upper-cased before the request. Pattern: ^[A-Za-z0-9]{3,12}$.  |
| `continuation` | string |  | Opaque cursor from the previous page's meta.page.next_cursor.  |

## Details

This API returns recent weather observations from a single National Weather Service station, ordered newest first, along with station location and zone metadata. It requires a station identifier such as an ICAO or MesoWest code. It also accepts optional start and end timestamps and a page limit up to 500 records.

### Use cases

- Plotting temperature, dewpoint, and barometric pressure trends across the last several days for a specific airfield.
- Verifying wind speeds, visibility, and precipitation totals logged during a past localized storm event.
- Auditing cloud base heights and ceiling conditions for flight dispatch and aviation safety records.
- Analyzing relative humidity and temperature drops leading into overnight freezing conditions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/api-weather/observations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"limit": 5, "station_id": "KBNA"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque cursor from the previous page's meta.page.next_cursor. |
| `end` | string | No | Latest observation time, ISO 8601 with offset. Must not be before start. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}(Z/[+-][0-9]{2}:[0-9]{2})$. |
| `limit` | number | No | Observations per page. |
| `start` | string | No | Earliest observation time, ISO 8601 with offset (e.g. 2026-11-03T12:00:00Z). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}(Z/[+-][0-9]{2}:[0-9]{2})$. |
| `station_id` | string | Yes | NWS station identifier as the API states it (ICAO such as KBNA or PANC, MesoWest ids such as 0679W). Case-insensitive on input; upper-cased before the request. Pattern: ^[A-Za-z0-9]{3,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "fetched": 5,
  "missing": [],
  "observations": [
    {
      "barometric_pressure_pa": 102370.52,
      "cloud_layers": [
        {
          "amount": "OVC",
          "base_m": 670.56
        }
      ],
      "dewpoint_c": 1,
      "has_data": true,
      "heat_index_c": null,
      "max_temperature_last_24h_c": null,
      "min_temperature_last_24h_c": null,
      "precipitation_last_3h_mm": null,
      "precipitation_last_6h_mm": null,
      "precipitation_last_hour_mm": null,
      "present_weather": [],
      "quality_control": {
        "barometric_pressure_pa": "V",
        "dewpoint_c": "V",
        "heat_index_c": "V",
        "precipitation_last_3h_mm": "Z",
        "relative_humidity_pct": "V",
        "sea_level_pressure_pa": "Z",
        "temperature_c": "V",
        "visibility_m": "C",
        "wind_chill_c": "V",
        "wind_direction_deg": "V",
        "wind_gust_kmh": "Z",
        "wind_speed_kmh": "V"
      },
      "raw_message": null,
      "relative_humidity_pct": 70.299266961976,
      "sea_level_pressure_pa": null,
      "station_id": "KBNA",
      "station_name": "Nashville, Nashville International Airport",
      "temperature_c": 6,
      "text_description": "Cloudy",
      "timestamp": "2026-12-28T17:05:00+00:00",
      "url": "https://api.weather.gov/stations/KBNA/observations/2026-12-28T17:05:00+00:00",
      "visibility_m": 16093.44,
      "wind_chill_c": 3.6446719529672222,
      "wind_direction_deg": 50,
      "wind_gust_kmh": null,
      "wind_speed_kmh": 11.124
    }
  ],
  "observed_at_ms": 1798478612815,
  "sources": [
    {
      "name": "NWS station",
      "observed_at": "2026-12-28T17:23:32Z",
      "url": "https://api.weather.gov/stations/KBNA"
    }
  ],
  "spatial_precision": "station",
  "station": {
    "bearing_deg": null,
    "county_zone": "TNC037",
    "distance_m": null,
    "elevation_m": 181.9656,
    "fire_weather_zone": "TNZ027",
    "forecast_zone": "TNZ027",
    "id": "KBNA",
    "lat": 36.11889,
    "lon": -86.68917,
    "name": "Nashville, Nashville International Airport",
    "nws_distance_m": null,
    "provider": "ASOS",
    "sub_provider": null,
    "time_zone": "America/Chicago",
    "url": "https://api.weather.gov/stations/KBNA"
  },
  "window": {
    "end": null,
    "start": null
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observations[].timestamp` | Observation time formatted as an ISO 8601 timestamp with time zone offset. |
| `observations[].temperature_c` | Ambient air temperature measured in degrees Celsius. |
| `observations[].dewpoint_c` | Dewpoint temperature measured in degrees Celsius. |
| `observations[].barometric_pressure_pa` | Actual atmospheric pressure measured at the station in pascals. |
| `observations[].wind_speed_kmh` | Sustained wind speed measured in kilometers per hour. |
| `observations[].relative_humidity_pct` | Relative humidity expressed as a percentage from 0 to 100. |
| `observations[].cloud_layers[].amount` | Reported cloud coverage abbreviation, such as OVC for overcast or FEW for few clouds. |
| `station.elevation_m` | Elevation of the weather station above sea level in meters. |
| `missing` | Array of requested time ranges that fall outside the available observation history. |

### Notes

- The API stores approximately seven days of data; time windows requested prior to this retention window are reported in the `missing` array rather than returning synthetic values.
- Time boundary parameters `start` and `end` require ISO 8601 format with explicit time zone offsets (for example, `2026-11-03T12:00:00Z`).
- Pagination is handled using the opaque `continuation` cursor from previous page metadata.
- Valid station identifiers can be located using [api-weather/stations](stations.md), and current conditions alone can be queried via [api-weather/observations-latest](observations-latest.md).
- Data comes from National Weather Service API and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/api-weather/observations.json`](../../../catalog/models/api-weather/observations.json) · Store page: https://www.sandbase.ai/model/api-weather/observations
