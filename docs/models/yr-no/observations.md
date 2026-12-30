# Yr Observations API: pricing, parameters and code examples

`yr-no/observations` · data API · Yr · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/yr.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=yr-no%2Fobservations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Actual measured precipitation, temperature, wind, humidity and snow depth.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=yr-no%2Fobservations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=yr-no%2Fobservations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "yr-no/observations", "location_id": "5-18700", "period": "last-24-hours"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('yr-no/observations', {'location_id': '5-18700', 'period': 'last-24-hours'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("yr-no/observations", {
  "location_id": "5-18700",
  "period": "last-24-hours"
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
	result, err := c.Run(ctx, "yr-no/observations", sandbase.Params{
		"location_id": "5-18700",
		"period": "last-24-hours",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/yr-no/observations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A yr.no page URL containing the location id, e.g. https://www.yr.no/en/forecast/daily-table/1-73738/Norway/Oslo/Oslo/Blindern.  |
| `date` | string |  | One day, hourly rows (yyyy-MM-dd). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `year` | number |  | Calendar year, daily rows with monthly summaries.  |
| `period` | string |  | Rolling window: last-24-hours (hourly rows), last-30-days or last-13-months (daily rows, monthly summaries for the 13-month window).  |
| `location_id` | string |  | Yr location id `<source>-<number>` (e.g. 1-73738 Blindern, 1-92416 Bergen, 2-2950159 Berlin). Station ids `5-<MET station number>` (e.g. 5-18700) pin observations to that station. Pattern: ^[0-9]+-[0-9]+$.  |

## Details

Returns historical weather observations from official MET weather stations used by Yr. It outputs hourly or daily records of actual measurements—such as temperature, precipitation, wind, and snow depth—alongside station details and aggregate summaries. Requests require a location identifier or URL, plus exactly one time selector among period, year, or date.

### Use cases

- Verify recent hourly rainfall and gust speeds at a site over the last 24 hours.
- Evaluate historical daily temperatures and snow depths across a full calendar year.
- Pin an exact MET weather station by ID to ensure consistent observational data points across requests.
- Compare actual observed weather metrics against forecasted expectations for operational reporting.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/yr-no/observations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"location_id": "5-18700", "period": "last-24-hours"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | One day, hourly rows (yyyy-MM-dd). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `location_id` | string | No | Yr location id `<source>-<number>` (e.g. 1-73738 Blindern, 1-92416 Bergen, 2-2950159 Berlin). Station ids `5-<MET station number>` (e.g. 5-18700) pin observations to that station. Pattern: ^[0-9]+-[0-9]+$. |
| `period` | string | No | Rolling window: last-24-hours (hourly rows), last-30-days or last-13-months (daily rows, monthly summaries for the 13-month window). |
| `url` | string | No | A yr.no page URL containing the location id, e.g. https://www.yr.no/en/forecast/daily-table/1-73738/Norway/Oslo/Oslo/Blindern. |
| `year` | number | No | Calendar year, daily rows with monthly summaries. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "days": [],
  "historical_name": "last25Hours",
  "historical_type": "Day",
  "hours": [
    {
      "humidity": 98,
      "precipitation": 0,
      "snow_depth": null,
      "temperature": 1.3,
      "temperature_max": 1.5,
      "temperature_min": 1,
      "time": "2026-12-27T18:00:00+01:00",
      "wind_direction": 228,
      "wind_max_gust": 3.2,
      "wind_mean_speed": 1.3
    }
  ],
  "location_id": "5-18700",
  "months": [],
  "no_data": false,
  "observed_at_ms": 1798478648137,
  "requested": {
    "date": null,
    "period": "last-24-hours",
    "year": null
  },
  "source_url": "https://www.yr.no/api/v0/locations/5-18700/observations/day",
  "station": {
    "distance_m": 0,
    "elevation": 94,
    "holder": "Meterologisk Institutt",
    "name": "Oslo (Blindern)",
    "position": {
      "lat": 59.9423,
      "lon": 10.72
    },
    "station_id": "SN18700",
    "station_location_id": "5-18700",
    "supported": {
      "humidity": true,
      "mean_cloud_cover": true,
      "precipitation_normal": true,
      "precipitation_total": true,
      "snow_depth": true,
      "temperature_mean": true,
      "temperature_min_max": true,
      "temperature_normal": true,
      "wind_max": true,
      "wind_mean": true
    },
    "url": "https://www.yr.no/en/statistics/graph/5-18700/Norge/Oslo/Oslo/Oslo%20(Blindern)",
    "valid_from": "1931-01-01T01:00:00+01:00",
    "valid_to": null
  },
  "summary": {
    "precipitation": {
      "total": {
        "value": 0
      }
    },
    "snow": {},
    "temperature": {
      "max": {
        "times": [
          "2026-12-28T02:00:00+01:00"
        ],
        "value": 2.7
      },
      "min": {
        "times": [
          "2026-12-28T17:00:00+01:00"
        ],
        "value": 0.2
      }
    },
    "wind": {
      "maxGust": {
        "times": [
          "2026-12-27T23:00:00+01:00"
        ],
        "value": 5.4
      },
      "maxWind": {
        "times": [
          "2026-12-28T09:00:00+01:00"
        ],
        "value": 2.9
      }
    }
  },
  "units": {
    "precipitation": "mm",
    "snow": "cm",
    "temperature": "C",
    "wind": "m/s"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `hours[].time` | ISO 8601 timestamp with timezone offset for the hourly observation record. |
| `hours[].temperature` | Observed air temperature at the timestamp, in degrees Celsius. |
| `hours[].precipitation` | Measured precipitation accumulated over the hour, in millimeters. |
| `hours[].wind_mean_speed` | Average wind speed recorded during the hour, in meters per second. |
| `hours[].wind_direction` | Wind direction measured in degrees clockwise from true north. |
| `station.station_location_id` | Identifier for the recording station formatted as 5-<station_number>. |
| `station.distance_m` | Distance in meters from the requested location to the weather station providing the observations. |
| `summary.temperature.max.value` | Highest temperature recorded during the queried period, in degrees Celsius. |
| `summary.precipitation.total.value` | Total measured precipitation across the queried observation window, in millimeters. |
| `units` | Key-value map defining the measurement units used across the observation data. |

### Notes

- You must specify exactly one time frame parameter: `period` ('last-24-hours', 'last-30-days', or 'last-13-months'), `date` (YYYY-MM-DD), or `year` (YYYY).
- Pass a station ID formatted as `5-<number>` to target an exact station; querying with a standard place ID lets Yr select the closest station, which may vary between calls.
- Use [yr-no/nearby-stations](nearby-stations.md) to locate valid station IDs and their distances before querying observations.
- When hourly windows are selected, the `days` and `months` arrays return empty, and `hours` contains the data records.
- Data comes from Yr and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/yr-no/observations.json`](../../../catalog/models/yr-no/observations.json) · Store page: https://www.sandbase.ai/model/yr-no/observations
