# Environment and Climate Change Daily Weather History API: pricing, parameters and code examples

`api-weather-gc-ca/climate-daily` · data API · Environment and Climate Change · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/environment-and-climate-change.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=api-weather-gc-ca%2Fclimate-daily#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Past weather for a date or period at a Canadian station: how cold was it on a day, rainfall last month.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=api-weather-gc-ca%2Fclimate-daily#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=api-weather-gc-ca%2Fclimate-daily#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "api-weather-gc-ca/climate-daily", "climate_id": "6158355"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('api-weather-gc-ca/climate-daily', {'climate_id': '6158355'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("api-weather-gc-ca/climate-daily", {
  "climate_id": "6158355"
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
	result, err := c.Run(ctx, "api-weather-gc-ca/climate-daily", sandbase.Params{
		"climate_id": "6158355",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/api-weather-gc-ca/climate-daily` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `end` | string |  | Last day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `lang` | string |  | Language of names and texts: en (English) or fr (French). Numbers are the same in both.  |
| `start` | string |  | First day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `climate_id` | string | yes | ECCC Climate ID of a climate station (7 characters, e.g. 6158355 TORONTO CITY, 6158350 TORONTO, 1108447 VANCOUVER INTL A). Find ids with climate_stations. Pattern: ^[0-9A-Za-z]+$.  |

## Details

Returns historical daily climate observations for a specific Environment and Climate Change Canada (ECCC) weather station. It provides daily temperature extremes, precipitation, snowfall, degree days, and wind gusts alongside data quality flags. The endpoint requires an ECCC climate station identifier and optionally accepts date bounds.

### Use cases

- Verify daily minimum and maximum temperatures at a specific location for heating or cooling degree-day calculations.
- Assess daily precipitation and snow accumulation totals during a past storm event.
- Retrieve historical daily baseline weather for agricultural or environmental impact studies.
- Analyze wind gust speeds and directions for property damage investigations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/api-weather-gc-ca/climate-daily" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"climate_id": "6158355"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `climate_id` | string | Yes | ECCC Climate ID of a climate station (7 characters, e.g. 6158355 TORONTO CITY, 6158350 TORONTO, 1108447 VANCOUVER INTL A). Find ids with climate_stations. Pattern: ^[0-9A-Za-z]+$. |
| `end` | string | No | Last day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `lang` | string | No | Language of names and texts: en (English) or fr (French). Numbers are the same in both. |
| `start` | string | No | First day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Data Source: Environment and Climate Change Canada",
  "count": 31,
  "days": [
    {
      "cooling_degree_days": 0,
      "date": "2026-11-28",
      "flags": {
        "max_gust_direction_10s_deg": "M",
        "max_gust_speed_kmh": "M"
      },
      "heating_degree_days": 11.1,
      "max_gust_direction_10s_deg": null,
      "max_gust_speed_kmh": null,
      "max_rel_humidity_pct": null,
      "max_temp_c": 9.6,
      "mean_temp_c": 6.9,
      "min_rel_humidity_pct": 63,
      "min_temp_c": 4.3,
      "snow_on_ground_cm": null,
      "total_precip_mm": 0.5,
      "total_rain_mm": null,
      "total_snow_cm": null
    }
  ],
  "end": null,
  "lang": "en",
  "licence_url": "https://eccc-msc.github.io/open-data/licence/readme_en/",
  "observed_at_ms": 1798476123231,
  "source_url": "https://api.weather.gc.ca/collections/climate-daily/items?f=json&CLIMATE_IDENTIFIER=6158355&skipGeometry=true&sortby=-LOCAL_DATE&limit=31",
  "start": null,
  "station": {
    "climate_id": "6158355",
    "daily_first_date": "2002-06-04",
    "daily_last_date": "2026-12-26",
    "distance_km": null,
    "elevation_m": 112.5,
    "first_date": "2002-06-04",
    "has_hourly": true,
    "has_monthly_summary": true,
    "has_normals": false,
    "hourly_first_date": "2002-06-04",
    "hourly_last_date": "2026-12-26",
    "last_date": "2026-12-26",
    "latitude": 43.665,
    "longitude": -79.395,
    "monthly_first_date": "2003-07-01",
    "monthly_last_date": "2006-12-01",
    "name": "TORONTO CITY",
    "operator": "Environment and Climate Change Canada - Meteorological Service of Canada",
    "province": "ON",
    "province_name": "ONTARIO",
    "station_id": 31688,
    "tc_id": "XTO",
    "timezone": "EST",
    "wmo_id": "71508"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of daily observation records returned in the response. |
| `days[].date` | The observation date in YYYY-MM-DD format. |
| `days[].mean_temp_c` | Mean daily air temperature in degrees Celsius. |
| `days[].total_precip_mm` | Total accumulated precipitation over the day in millimeters. |
| `days[].heating_degree_days` | Number of heating degree days below the standard 18°C base. |
| `days[].flags` | Dictionary of ECCC quality and status flags corresponding to daily measurement fields. |
| `station.climate_id` | The 7-character ECCC identifier for the reporting station. |
| `station.elevation_m` | Station elevation above sea level in meters. |

### Notes

- Find station identifiers using [climate-stations](climate-stations.md).
- Date parameters `start` and `end` use YYYY-MM-DD format and support windows up to 366 days; providing only one bound retrieves 31 days from that date, and omitting both returns the most recent 31 days.
- Unmatched climate IDs return a not found error, while queries with no recorded observations in the requested date range return an empty list.
- Data comes from Environment and Climate Change and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/api-weather-gc-ca/climate-daily.json`](../../../catalog/models/api-weather-gc-ca/climate-daily.json) · Store page: https://www.sandbase.ai/model/api-weather-gc-ca/climate-daily
