# Environment and Climate Change Monthly Weather History API: pricing, parameters and code examples

`api-weather-gc-ca/climate-monthly` · data API · Environment and Climate Change · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/environment-and-climate-change.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=api-weather-gc-ca%2Fclimate-monthly#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get monthly climate summaries, normals, temperature extremes, and precipitation totals by ECCC station ID, filtered by start and end month.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=api-weather-gc-ca%2Fclimate-monthly#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=api-weather-gc-ca%2Fclimate-monthly#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "api-weather-gc-ca/climate-monthly", "climate_id": "6158355"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('api-weather-gc-ca/climate-monthly', {'climate_id': '6158355'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("api-weather-gc-ca/climate-monthly", {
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
	result, err := c.Run(ctx, "api-weather-gc-ca/climate-monthly", sandbase.Params{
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

Same call via the path form: `POST /v1/api/api-weather-gc-ca/climate-monthly` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `end` | string |  | Last month, YYYY-MM. Pattern: ^[0-9]{4}-[0-9]{2}$.  |
| `lang` | string |  | Language of names and texts: en (English) or fr (French). Numbers are the same in both.  |
| `start` | string |  | First month, YYYY-MM. Pattern: ^[0-9]{4}-[0-9]{2}$.  |
| `climate_id` | string | yes | ECCC Climate ID of a climate station (7 characters, e.g. 6158355 TORONTO CITY, 6158350 TORONTO, 1108447 VANCOUVER INTL A). Find ids with climate_stations. Pattern: ^[0-9A-Za-z]+$.  |

## Details

This API retrieves monthly climate summaries and climate normals for a specific Environment and Climate Change Canada (ECCC) station. It requires an ECCC climate station ID and can optionally be filtered by a starting and ending month. Results include temperature extremes and means, precipitation and snowfall totals, degree days, and station metadata.

### Use cases

- Analyzing historical monthly precipitation trends for a specific Canadian weather station.
- Comparing recorded mean monthly temperatures against historical climate normals.
- Calculating seasonal heating and cooling degree days for regional energy demand forecasting.
- Checking month-by-month extreme maximum and minimum temperatures over several decades.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/api-weather-gc-ca/climate-monthly" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"climate_id": "6158355"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `climate_id` | string | Yes | ECCC Climate ID of a climate station (7 characters, e.g. 6158355 TORONTO CITY, 6158350 TORONTO, 1108447 VANCOUVER INTL A). Find ids with climate_stations. Pattern: ^[0-9A-Za-z]+$. |
| `end` | string | No | Last month, YYYY-MM. Pattern: ^[0-9]{4}-[0-9]{2}$. |
| `lang` | string | No | Language of names and texts: en (English) or fr (French). Numbers are the same in both. |
| `start` | string | No | First month, YYYY-MM. Pattern: ^[0-9]{4}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Data Source: Environment and Climate Change Canada",
  "count": 294,
  "end": null,
  "lang": "en",
  "licence_url": "https://eccc-msc.github.io/open-data/licence/readme_en/",
  "months": [
    {
      "bright_sunshine_hours": null,
      "cooling_degree_days": 78.7,
      "days_with_precip_ge_1mm": 9,
      "days_with_valid_mean_temp": 27,
      "days_with_valid_precip": 27,
      "extreme_max_temp_c": 33.5,
      "extreme_min_temp_c": 9.1,
      "heating_degree_days": 17.5,
      "mean_temp_c": 20.266666666666666,
      "month": "2002-06",
      "normal_mean_temp_c": null,
      "normal_precip_mm": null,
      "normal_snowfall_cm": null,
      "normal_sunshine_hours": null,
      "snow_on_ground_last_day_cm": null,
      "total_precip_mm": 48,
      "total_snowfall_cm": null
    }
  ],
  "observed_at_ms": 1798476124073,
  "source_url": "https://api.weather.gc.ca/collections/climate-monthly/items?f=json&CLIMATE_IDENTIFIER=6158355&skipGeometry=true&sortby=LOCAL_DATE&limit=2000",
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
| `count` | Total number of monthly record objects returned in the response. |
| `station.climate_id` | Official 7-character ECCC identifier for the reporting climate station. |
| `station.name` | Official geographic or administrative name of the climate station. |
| `months[].month` | Target observation month formatted as YYYY-MM. |
| `months[].mean_temp_c` | Average monthly temperature measured in degrees Celsius. |
| `months[].extreme_max_temp_c` | Highest recorded temperature during the month in degrees Celsius. |
| `months[].extreme_min_temp_c` | Lowest recorded temperature during the month in degrees Celsius. |
| `months[].total_precip_mm` | Total liquid precipitation accumulated over the month in millimeters. |
| `months[].cooling_degree_days` | Total cooling degree days accumulated during the month. |
| `months[].heating_degree_days` | Total heating degree days accumulated during the month. |

### Notes

- Find station identifiers using [api-weather-gc-ca/climate-stations](climate-stations.md).
- Dates for 'start' and 'end' must use the YYYY-MM format; omitting both returns the station's entire recorded history.
- Providing an unrecognized 'climate_id' returns a 'not_found' response.
- Stations without baseline averages will return null for fields like 'normal_mean_temp_c' and 'normal_precip_mm', which can be supplemented using [api-weather-gc-ca/climate-normals](climate-normals.md).
- Data comes from Environment and Climate Change and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/api-weather-gc-ca/climate-monthly.json`](../../../catalog/models/api-weather-gc-ca/climate-monthly.json) · Store page: https://www.sandbase.ai/model/api-weather-gc-ca/climate-monthly
