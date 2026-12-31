# Environment and Climate Change Weather Stations API: pricing, parameters and code examples

`api-weather-gc-ca/climate-stations` · data API · Environment and Climate Change · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/environment-and-climate-change.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=api-weather-gc-ca%2Fclimate-stations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the Climate ID for climate_daily, climate_monthly or climate_normals, or see which stations have data for a period.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=api-weather-gc-ca%2Fclimate-stations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=api-weather-gc-ca%2Fclimate-stations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "api-weather-gc-ca/climate-stations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('api-weather-gc-ca/climate-stations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("api-weather-gc-ca/climate-stations", {});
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
	result, err := c.Run(ctx, "api-weather-gc-ca/climate-stations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/api-weather-gc-ca/climate-stations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lat` | number |  | Latitude in decimal degrees (Canada spans about 41 to 84). Give with lon.  |
| `lon` | number |  | Longitude in decimal degrees, west negative (Canada spans about -142 to -52). Give with lat.  |
| `lang` | string |  | Language of names and texts: en (English) or fr (French). Numbers are the same in both.  |
| `limit` | number |  | Limit.  |
| `query` | string |  | Part of the station name, e.g. toronto city, vancouver intl.  |
| `offset` | number |  | Offset.  |
| `province` | string |  | Two-letter province or territory code. Pattern: ^[A-Za-z]{2}$.  |
| `radius_km` | number |  | Radius km.  |
| `climate_id` | string |  | ECCC Climate ID of a climate station (7 characters, e.g. 6158355 TORONTO CITY, 6158350 TORONTO, 1108447 VANCOUVER INTL A). Find ids with climate_stations. Pattern: ^[0-9A-Za-z]+$.  |
| `has_hourly` | boolean |  | Has hourly.  |
| `has_normals` | boolean |  | Has normals.  |

## Details

This API searches Environment and Climate Change Canada (ECCC) climate stations and returns their station metadata, geographic coordinates, elevation, and available date ranges for daily, monthly, and hourly historical data. It accepts search filters such as a 7-character Climate ID, partial station name, province code, or geographic coordinates with a radius. You can also filter results to include only stations with 1981–2010 climate normals or hourly records.

### Use cases

- Find the Climate ID needed to query historical data in the [climate-daily](climate-daily.md) and [climate-monthly](climate-monthly.md) endpoints.
- Locate all climate monitoring stations within a specific radius of a given latitude and longitude.
- Filter for weather stations in a specific province that provide 1981–2010 climate normals.
- Verify the first and last observation dates of daily or hourly records available at a specific station.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/api-weather-gc-ca/climate-stations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `climate_id` | string | No | ECCC Climate ID of a climate station (7 characters, e.g. 6158355 TORONTO CITY, 6158350 TORONTO, 1108447 VANCOUVER INTL A). Find ids with climate_stations. Pattern: ^[0-9A-Za-z]+$. |
| `has_hourly` | boolean | No | Has hourly. |
| `has_normals` | boolean | No | Has normals. |
| `lang` | string | No | Language of names and texts: en (English) or fr (French). Numbers are the same in both. |
| `lat` | number | No | Latitude in decimal degrees (Canada spans about 41 to 84). Give with lon. |
| `limit` | number | No | Limit. |
| `lon` | number | No | Longitude in decimal degrees, west negative (Canada spans about -142 to -52). Give with lat. |
| `offset` | number | No | Offset. |
| `province` | string | No | Two-letter province or territory code. Pattern: ^[A-Za-z]{2}$. |
| `query` | string | No | Part of the station name, e.g. toronto city, vancouver intl. |
| `radius_km` | number | No | Radius km. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Data Source: Environment and Climate Change Canada",
  "count": 25,
  "lang": "en",
  "licence_url": "https://eccc-msc.github.io/open-data/licence/readme_en/",
  "next_offset": 25,
  "observed_at_ms": 1798476126619,
  "offset": 0,
  "source_url": "https://api.weather.gc.ca/collections/climate-stations/items?f=json&sortby=STATION_NAME&limit=25&offset=0",
  "stations": [
    {
      "climate_id": "3050PPF",
      "daily_first_date": "1998-02-01",
      "daily_last_date": "2007-11-30",
      "distance_km": null,
      "elevation_m": 2080,
      "first_date": "1998-02-01",
      "has_hourly": false,
      "has_monthly_summary": true,
      "has_normals": false,
      "hourly_first_date": null,
      "hourly_last_date": null,
      "last_date": "2007-11-30",
      "latitude": 51.7,
      "longitude": -116.46666666666668,
      "monthly_first_date": "1998-04-01",
      "monthly_last_date": "2007-11-01",
      "name": "(AE) BOW SUMMIT",
      "operator": null,
      "province": "AB",
      "province_name": "ALBERTA",
      "station_id": 10700,
      "tc_id": null,
      "timezone": "MST",
      "wmo_id": null
    }
  ],
  "total": 8424
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | The total number of stations matching the search criteria across all pages. |
| `stations[].climate_id` | The 7-character alphanumeric identifier assigned to the station by ECCC. |
| `stations[].station_id` | The internal numeric identifier for the station. |
| `stations[].name` | The official station name in uppercase letters. |
| `stations[].province` | The two-letter postal abbreviation for the Canadian province or territory. |
| `stations[].latitude` | The latitude of the station in decimal degrees. |
| `stations[].longitude` | The longitude of the station in decimal degrees, with western longitudes represented as negative values. |
| `stations[].elevation_m` | The station elevation above sea level measured in meters. |
| `stations[].daily_first_date` | The earliest date of available daily climate observations in YYYY-MM-DD format, or null if unavailable. |
| `stations[].has_normals` | A boolean indicating whether 1981–2010 climate normals data is available for this station. |

### Notes

- When searching by location, both `lat` and `lon` must be supplied together in decimal degrees, optionally accompanied by `radius_km` to sort results by proximity.
- Pagination is controlled using the `limit` and `offset` request parameters, with `next_offset` provided in the response when more records exist.
- Querying an unknown `climate_id` returns a not found response, while a search query with no matches returns an empty `stations` list.
- Use the returned `climate_id` to fetch detailed weather records using the [climate-normals](climate-normals.md) or [climate-daily](climate-daily.md) APIs.
- Data comes from Environment and Climate Change and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/api-weather-gc-ca/climate-stations.json`](../../../catalog/models/api-weather-gc-ca/climate-stations.json) · Store page: https://www.sandbase.ai/model/api-weather-gc-ca/climate-stations
