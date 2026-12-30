# National Weather Service API Stations API: pricing, parameters and code examples

`api-weather/stations` · data API · National Weather Service API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-weather-service-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=api-weather%2Fstations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Which observation stations are near this field or in this state, and their ids for observations and observations_latest; or resolve known station ids to names and coordinates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=api-weather%2Fstations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=api-weather%2Fstations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "api-weather/stations", "state": "TN"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('api-weather/stations', {'state': 'TN'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("api-weather/stations", {
  "state": "TN"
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
	result, err := c.Run(ctx, "api-weather/stations", sandbase.Params{
		"state": "TN",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/api-weather/stations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ids` | array |  | Station identifiers to look up.  |
| `limit` | number |  | Stations per page (state mode) or at most this many nearest stations (geometry mode).  |
| `state` | string |  | Two-letter US state or territory code (TN, AK, PR) or NWS marine area code; upper-cased before the request. Pattern: ^[A-Za-z]{2}$.  |
| `geometry` | object |  | GeoJSON (RFC 7946, WGS84, [lon, lat]) Point, Polygon or MultiPolygon, or a Feature wrapping one. Rings must be closed; altitude is ignored. A FeatureCollection is refused (return one place per call), as is a geometry…  |
| `continuation` | string |  | State mode: opaque cursor from the previous page's meta.page.next_cursor.  |

## Details

This API returns National Weather Service observation stations filtered by geographic geometry, US state or territory code, or specific station IDs. Each station entry includes coordinates, elevation, time zone, network provider, and assigned NWS forecast, county, and fire-weather zone codes. It serves as the primary way to identify stations prior to querying weather observations.

### Use cases

- Locate the closest observation stations to a specific point or field geometry.
- List all NWS observation stations operating within a specific state or territory.
- Look up metadata and coordinates for a list of known station identifiers.
- Identify valid station IDs for fetching current conditions or historical weather records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/api-weather/stations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"state": "TN"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | State mode: opaque cursor from the previous page's meta.page.next_cursor. |
| `geometry` | object | No | GeoJSON (RFC 7946, WGS84, [lon, lat]) Point, Polygon or MultiPolygon, or a Feature wrapping one. Rings must be closed; altitude is ignored. A FeatureCollection is refused (return one place per call), as is a geometry crossing the antimeridian. Invalid input is `invalid_input` with a JSON pointer and a stable code (ring_not_closed, latitude, longitude, too_large, too_many_vertices, outside_coverage). |
| `ids` | array<string> | No | Station identifiers to look up. |
| `limit` | number | No | Stations per page (state mode) or at most this many nearest stations (geometry mode). |
| `state` | string | No | Two-letter US state or territory code (TN, AK, PR) or NWS marine area code; upper-cased before the request. Pattern: ^[A-Za-z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "fetched": 100,
  "grid": null,
  "location": null,
  "missing": [],
  "mode": "state",
  "observed_at_ms": 1798478618982,
  "sources": [
    {
      "name": "NWS stations by state",
      "observed_at": "2026-12-28T17:23:38Z",
      "url": "https://api.weather.gov/stations?state=TN&limit=100"
    }
  ],
  "spatial_precision": "station",
  "stations": [
    {
      "bearing_deg": null,
      "county_zone": "TNC037",
      "distance_m": null,
      "elevation_m": 167.9448,
      "fire_weather_zone": "TNZ027",
      "forecast_zone": "TNZ027",
      "id": "0679W",
      "lat": 36.14384,
      "lon": -86.80895,
      "name": "Vanderbilt University",
      "nws_distance_m": null,
      "provider": "MesoWest",
      "sub_provider": null,
      "time_zone": "America/Chicago",
      "url": "https://api.weather.gov/stations/0679W"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of stations included in the current response page. |
| `mode` | The execution query mode, such as 'state', 'geometry', or 'ids'. |
| `stations[].id` | The unique identifier code of the weather observation station. |
| `stations[].name` | The official or common name of the weather station. |
| `stations[].lat` | The latitude coordinate of the station in decimal degrees (WGS84). |
| `stations[].lon` | The longitude coordinate of the station in decimal degrees (WGS84). |
| `stations[].elevation_m` | The elevation of the station above sea level, measured in meters. |
| `stations[].time_zone` | The IANA time zone identifier for the station location, such as 'America/Chicago'. |
| `stations[].county_zone` | The NWS county or public forecast zone identifier assigned to the station. |
| `stations[].provider` | The primary weather station network or organization providing data for the station. |

### Notes

- Supports three distinct query modes: supplying a GeoJSON `geometry` (Point, Polygon, or MultiPolygon), a two-letter US state or territory code via `state`, or an array of station identifiers in `ids`.
- State mode uses cursor-based pagination controlled by `limit` and the `continuation` token.
- Retrieved station IDs can be passed directly to [api-weather/observations-latest](observations-latest.md) and [api-weather/observations](observations.md) to retrieve current and historical sensor readings.
- Data comes from National Weather Service API and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/api-weather/stations.json`](../../../catalog/models/api-weather/stations.json) · Store page: https://www.sandbase.ai/model/api-weather/stations
