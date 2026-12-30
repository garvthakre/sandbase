# Environment and Climate Change City Weather API: pricing, parameters and code examples

`api-weather-gc-ca/city-weather` · data API · Environment and Climate Change · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/environment-and-climate-change.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=api-weather-gc-ca%2Fcity-weather#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Weather now and the forecast for a Canadian city or a coordinate in Canada.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=api-weather-gc-ca%2Fcity-weather#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=api-weather-gc-ca%2Fcity-weather#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "api-weather-gc-ca/city-weather", "city_id": "on-143"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('api-weather-gc-ca/city-weather', {'city_id': 'on-143'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("api-weather-gc-ca/city-weather", {
  "city_id": "on-143"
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
	result, err := c.Run(ctx, "api-weather-gc-ca/city-weather", sandbase.Params{
		"city_id": "on-143",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/api-weather-gc-ca/city-weather` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lat` | number |  | Latitude in decimal degrees (Canada spans about 41 to 84). Give with lon.  |
| `lon` | number |  | Longitude in decimal degrees, west negative (Canada spans about -142 to -52). Give with lat.  |
| `lang` | string |  | Language of names and texts: en (English) or fr (French). Numbers are the same in both.  |
| `query` | string |  | City or place name, English or French, accents optional (Toronto, Montreal, Quebec, St. John's).  |
| `city_id` | string |  | ECCC city page id, province code plus number: on-143 Toronto, qc-147 Montreal, bc-74 Vancouver, ab-52 Calgary, ns-19 Halifax. Find ids with find_cities. Pattern: ^[A-Za-z]{2}-[0-9A-Za-z]+$.  |
| `include_hourly` | boolean |  | Include the hourly forecast (24 hours).  |

## Details

This API returns current weather conditions, a 6-to-7-day public forecast, 24-hour hourly forecasts, active weather warnings, regional normals, and sunrise/sunset times for Environment and Climate Change Canada (ECCC) city locations. Queries can target a specific location using an ECCC city ID, a latitude/longitude pair, or a place name search string. Output is available in either English or French.

### Use cases

- Displaying live weather observations and weekly forecasts for Canadian cities on websites or mobile apps.
- Looking up hourly precipitation probabilities and wind gusts for Canadian coordinates to support outdoor activity planning.
- Monitoring active local weather warnings alongside baseline regional temperature normals.
- Calculating daylight windows for field operations using local sunrise and sunset timestamps.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/api-weather-gc-ca/city-weather" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"city_id": "on-143"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city_id` | string | No | ECCC city page id, province code plus number: on-143 Toronto, qc-147 Montreal, bc-74 Vancouver, ab-52 Calgary, ns-19 Halifax. Find ids with find_cities. Pattern: ^[A-Za-z]{2}-[0-9A-Za-z]+$. |
| `include_hourly` | boolean | No | Include the hourly forecast (24 hours). |
| `lang` | string | No | Language of names and texts: en (English) or fr (French). Numbers are the same in both. |
| `lat` | number | No | Latitude in decimal degrees (Canada spans about 41 to 84). Give with lon. |
| `lon` | number | No | Longitude in decimal degrees, west negative (Canada spans about -142 to -52). Give with lat. |
| `query` | string | No | City or place name, English or French, accents optional (Toronto, Montreal, Quebec, St. John's). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Data Source: Environment and Climate Change Canada",
  "city": {
    "id": "on-143",
    "latitude": 43.65,
    "longitude": -79.38,
    "name": "Toronto",
    "province": "ON",
    "region": "City of Toronto",
    "url": "https://weather.gc.ca/en/location/index.html?coords=43.65,-79.38"
  },
  "current": {
    "condition": "Mostly Cloudy",
    "dewpoint_c": -2.2,
    "humidex": null,
    "icon_code": 3,
    "observed_at": "2026-12-28T17:00:00Z",
    "pressure_change_kpa": 0.03,
    "pressure_kpa": 102.3,
    "pressure_tendency": "falling",
    "relative_humidity_pct": 69,
    "station": {
      "code": "yyz",
      "latitude": 43.68,
      "longitude": -79.63,
      "name": "Toronto Pearson Int'l Airport"
    },
    "temperature_c": 3,
    "visibility_km": null,
    "wind_bearing_deg": 359,
    "wind_chill": null,
    "wind_direction": "N",
    "wind_gust_kmh": null,
    "wind_speed_kmh": 26
  },
  "distance_km": null,
  "forecast_issued_at": "2026-12-28T16:00:00Z",
  "forecasts": [
    {
      "cloud_precip": "Mainly sunny.",
      "frost_summary": null,
      "humidex_summary": null,
      "icon_code": 1,
      "period": "Today",
      "period_label": "Monday",
      "precipitation_accumulation": null,
      "precipitation_summary": null,
      "relative_humidity_pct": 50,
      "short_summary": "Mainly sunny",
      "snow_level_summary": null,
      "summary": "Mainly sunny. Wind north 30 km/h gusting to 50. High 6. UV index 1 or low.",
      "temperature_c": 6,
      "temperature_class": "high",
      "temperature_summary": "High 6.",
      "uv_category": "low",
      "uv_index": 1,
      "visibility_summary": null,
      "wind_chill_summary": null,
      "wind_summary": "Wind north 30 km/h gusting to 50."
    }
  ],
  "hourly": [
    {
      "condition": "Sunny",
      "humidex": null,
      "icon_code": 0,
      "precip_category": "Nil",
      "precip_probability_pct": 0,
      "temperature_c": 5,
      "time": "2026-12-28T18:00:00Z",
      "uv_index": 1,
      "wind_chill": null,
      "wind_direction": "N",
      "wind_gust_kmh": 40,
      "wind_speed_kmh": 20
    }
  ],
  "hourly_issued_at": "2026-12-28T16:00:00Z",
  "lang": "en",
  "last_updated": "2026-12-28T17:01:37Z",
  "licence_url": "https://eccc-msc.github.io/open-data/licence/readme_en/",
  "matched_by": "city_id",
  "observed_at_ms": 1798478659242,
  "regional_normals": {
    "high_c": -1,
    "low_c": -8,
    "summary": "Low minus 8. High minus 1."
  },
  "source_url": "https://api.weather.gc.ca/collections/citypageweather-realtime/items/on-143?f=json",
  "sunrise": "2026-12-28T12:50:00Z",
  "sunset": "2026-12-28T21:48:00Z",
  "warnings": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `city.id` | The ECCC city identifier, formatted as a two-letter province code followed by a dash and an alphanumeric code. |
| `current.observed_at` | ISO 8601 UTC timestamp indicating when the current weather conditions were recorded. |
| `current.temperature_c` | Current air temperature measured in degrees Celsius. |
| `current.wind_speed_kmh` | Current sustained wind speed measured in kilometers per hour. |
| `forecasts[].summary` | Text summary of expected weather conditions, temperatures, winds, and UV index for the forecast period. |
| `forecasts[].temperature_c` | Forecast high or low temperature for the specified period in degrees Celsius. |
| `hourly[].precip_probability_pct` | Probability of precipitation for that forecast hour expressed as an integer percentage from 0 to 100. |
| `regional_normals.high_c` | Historical average high temperature for the region in degrees Celsius. |
| `sunrise` | ISO 8601 UTC timestamp of sunrise for the forecast location. |
| `warnings` | Array containing active weather alerts and advisories for the city location. |

### Notes

- City IDs must follow the format ^[A-Za-z]{2}-[0-9A-Za-z]+$; you can search for valid identifiers using [api-weather-gc-ca/find-cities](find-cities.md).
- When querying by coordinates, both `lat` (roughly 41 to 84) and `lon` (west negative, roughly -142 to -52) must be supplied together.
- An invalid or unrecognized `city_id` returns a not_found error.
- For broader regional alert monitoring beyond city pages, use [api-weather-gc-ca/weather-alerts](weather-alerts.md).
- Data comes from Environment and Climate Change and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/api-weather-gc-ca/city-weather.json`](../../../catalog/models/api-weather-gc-ca/city-weather.json) · Store page: https://www.sandbase.ai/model/api-weather-gc-ca/city-weather
