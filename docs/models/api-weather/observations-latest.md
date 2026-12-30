# National Weather Service API Observations Latest API: pricing, parameters and code examples

`api-weather/observations-latest` · data API · National Weather Service API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-weather-service-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=api-weather%2Fobservations-latest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

What is the weather right now (observed temperature, wind, humidity, conditions) at this field, parcel or point, or at a known station such as KBNA.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=api-weather%2Fobservations-latest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=api-weather%2Fobservations-latest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "api-weather/observations-latest", "station_id": "KBNA"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('api-weather/observations-latest', {'station_id': 'KBNA'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("api-weather/observations-latest", {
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
	result, err := c.Run(ctx, "api-weather/observations-latest", sandbase.Params{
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

Same call via the path form: `POST /v1/api/api-weather/observations-latest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `geometry` | object |  | GeoJSON (RFC 7946, WGS84, [lon, lat]) Point, Polygon or MultiPolygon, or a Feature wrapping one. Rings must be closed; altitude is ignored. A FeatureCollection is refused (return one place per call), as is a geometry…  |
| `station_id` | string |  | NWS station identifier as the API states it (ICAO such as KBNA or PANC, MesoWest ids such as 0679W). Case-insensitive on input; upper-cased before the request. Pattern: ^[A-Za-z0-9]{3,12}$.  |
| `max_stations` | number |  | Geometry mode: how many of the nearest stations to try before giving up (each try is one request).  |
| `require_valid` | boolean |  | Geometry mode: skip a station whose latest observation has no temperature, dewpoint, wind, pressure or humidity (many NonFedAWOS stations answer with every value null) and move to the next one. With false the first…  |

## Details

This API returns the latest observed weather conditions, such as temperature, humidity, wind, and barometric pressure, from the nearest reporting National Weather Service station. It accepts either an explicit station identifier or a GeoJSON geometry representing a point or polygon. When a geometry is provided, the API evaluates nearby stations in order of proximity until it finds one with valid reporting data.

### Use cases

- Check current ambient temperature and wind speed for an agricultural field using geographic coordinates.
- Retrieve real-time airport surface conditions and visibility using a known ICAO station identifier like KBNA.
- Monitor active weather changes, such as barometric pressure and cloud cover, at a specific facility or parcel.
- Verify recent precipitation and relative humidity prior to dispatching outdoor maintenance teams.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/api-weather/observations-latest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"station_id": "KBNA"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `geometry` | object | No | GeoJSON (RFC 7946, WGS84, [lon, lat]) Point, Polygon or MultiPolygon, or a Feature wrapping one. Rings must be closed; altitude is ignored. A FeatureCollection is refused (return one place per call), as is a geometry crossing the antimeridian. Invalid input is `invalid_input` with a JSON pointer and a stable code (ring_not_closed, latitude, longitude, too_large, too_many_vertices, outside_coverage). |
| `max_stations` | number | No | Geometry mode: how many of the nearest stations to try before giving up (each try is one request). |
| `require_valid` | boolean | No | Geometry mode: skip a station whose latest observation has no temperature, dewpoint, wind, pressure or humidity (many NonFedAWOS stations answer with every value null) and move to the next one. With false the first station that answers 200 is returned even when has_data is false. |
| `station_id` | string | No | NWS station identifier as the API states it (ICAO such as KBNA or PANC, MesoWest ids such as 0679W). Case-insensitive on input; upper-cased before the request. Pattern: ^[A-Za-z0-9]{3,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "grid": null,
  "location": null,
  "missing": [],
  "observation": {
    "barometric_pressure_pa": 102410,
    "cloud_layers": [
      {
        "amount": "OVC",
        "base_m": 580
      }
    ],
    "dewpoint_c": 0.6,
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
      "precipitation_last_6h_mm": "Z",
      "precipitation_last_hour_mm": "Z",
      "relative_humidity_pct": "V",
      "sea_level_pressure_pa": "V",
      "temperature_c": "V",
      "visibility_m": "C",
      "wind_chill_c": "V",
      "wind_direction_deg": "V",
      "wind_gust_kmh": "Z",
      "wind_speed_kmh": "V"
    },
    "raw_message": "KBNA 281553Z 04007KT 10SM OVC019 05/01 A3024 RMK AO2 SLP243 T00500006",
    "relative_humidity_pct": 73.206846724276,
    "sea_level_pressure_pa": 102430,
    "station_id": "KBNA",
    "station_name": "Nashville, Nashville International Airport",
    "temperature_c": 5,
    "text_description": "Cloudy",
    "timestamp": "2026-12-28T15:53:00+00:00",
    "url": "https://api.weather.gov/stations/KBNA/observations/2026-12-28T15:53:00+00:00",
    "visibility_m": 16090,
    "wind_chill_c": 2.099406875286667,
    "wind_direction_deg": 40,
    "wind_gust_kmh": null,
    "wind_speed_kmh": 12.96
  },
  "observed_at_ms": 1798478611551,
  "sources": [
    {
      "name": "NWS station",
      "observed_at": "2026-12-28T17:23:31Z",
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
  "stations_tried": [
    {
      "id": "KBNA",
      "outcome": "ok"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observation.temperature_c` | Current air temperature expressed in degrees Celsius. |
| `observation.relative_humidity_pct` | Relative humidity measured as a percentage from 0 to 100. |
| `observation.wind_speed_kmh` | Sustained wind speed measured in kilometers per hour. |
| `observation.barometric_pressure_pa` | Observed barometric air pressure measured in pascals. |
| `observation.visibility_m` | Horizontal surface visibility measured in meters. |
| `observation.cloud_layers[].amount` | Reported cloud coverage code for the layer, such as OVC for overcast. |
| `observation.raw_message` | Unparsed raw METAR or sensor text string generated by the reporting station. |
| `station.id` | Identifier code of the weather station that provided the observation. |
| `stations_tried[].outcome` | Status string detailing whether a candidate station successfully returned data or was bypassed. |

### Notes

- Supply either a `station_id` (such as an ICAO code) or a GeoJSON `geometry` (Point, Polygon, or MultiPolygon) using WGS84 coordinates; FeatureCollections and antimeridian-crossing shapes are not permitted.
- When querying by geometry, set `require_valid` to true to bypass stations that return HTTP 200 responses where all weather metrics are null, and use `max_stations` to limit how many nearby stations to test.
- Metrics unsupported or unrecorded by the reporting sensor are set to `null`.
- To search for available station identifiers beforehand, use [api-weather/stations](stations.md), or retrieve multi-day historical data using [api-weather/observations](observations.md).
- Data comes from National Weather Service API and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/api-weather/observations-latest.json`](../../../catalog/models/api-weather/observations-latest.json) · Store page: https://www.sandbase.ai/model/api-weather/observations-latest
