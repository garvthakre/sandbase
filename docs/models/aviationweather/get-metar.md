# NOAA Aviation Weather Center METAR Observations API: pricing, parameters and code examples

`aviationweather/get-metar` · data API · NOAA Aviation Weather Center · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/noaa-aviation-weather-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aviationweather%2Fget-metar#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking current airport weather conditions (temperature, dewpoint, wind, visibility, altimeter, flight category, clouds, raw METAR) for one or more ICAO stations such as KJFK or KLAX.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aviationweather%2Fget-metar#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aviationweather%2Fget-metar#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aviationweather/get-metar", "ids": "KJFK"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aviationweather/get-metar', {'ids': 'KJFK'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aviationweather/get-metar", {
  "ids": "KJFK"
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
	result, err := c.Run(ctx, "aviationweather/get-metar", sandbase.Params{
		"ids": "KJFK",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aviationweather/get-metar` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ids` | string | yes | Comma-separated ICAO station identifiers (e.g. KJFK or KJFK,KLAX,KORD).  |
| `hours` | number |  | Optional lookback window in hours (e.g. 2 or 6). Defaults to latest observation.  |

## Details

This API retrieves the latest METAR and SPECI aviation surface weather observations, including wind, visibility, cloud layers, temperature, and flight category. It requires one or more comma-separated ICAO airport identifiers. An optional lookback parameter allows retrieving historical observations over a specified number of hours.

### Use cases

- Displaying current airport surface weather conditions on flight planning dashboards.
- Evaluating flight category conditions such as VFR or IFR before aircraft departure.
- Retrieving a sequence of hourly observations to track recent weather trends at an airport.
- Archiving standardized raw METAR strings alongside structured meteorological metrics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aviationweather/get-metar" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ids": "KJFK"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `hours` | number | No | Optional lookback window in hours (e.g. 2 or 6). Defaults to latest observation. |
| `ids` | string | Yes | Comma-separated ICAO station identifiers (e.g. KJFK or KJFK,KLAX,KORD). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "items": [
    {
      "altimeter_hpa": 1002.1,
      "cloud_cover": "OVC",
      "clouds": [
        {
          "base_ft": 800,
          "cover": "BKN"
        }
      ],
      "dewpoint_c": 6.1,
      "elevation_m": 3,
      "flight_category": "IFR",
      "icao_id": "KJFK",
      "lat": 40.6392,
      "lon": -73.7639,
      "metar_type": "SPECI",
      "obs_time": 1798473960,
      "raw_metar": "SPECI KJFK 281606Z 03030G43KT 4SM -RA BR BKN008 BKN013 OVC031 07/06 A2959 RMK AO2 PK WND 04043/1605 PRESFR P0003 T00720061",
      "report_time": "2026-12-28T16:06:00.000Z",
      "station_name": "New York/JF Kennedy Intl, NY, US",
      "temp_c": 7.2,
      "visibility": "4",
      "wind_dir": "30",
      "wind_gust_kt": 43,
      "wind_speed_kt": 30
    }
  ],
  "source_url": "https://aviationweather.gov/api/data/metar?ids=KJFK&format=json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of observation records returned in the response. |
| `items[].icao_id` | The four-letter ICAO station identifier for the reporting airport. |
| `items[].raw_metar` | The full unparsed text of the raw METAR or SPECI report. |
| `items[].flight_category` | The prevailing flight category based on ceiling and visibility (e.g., IFR, MVFR, VFR). |
| `items[].temp_c` | Current air temperature in degrees Celsius. |
| `items[].dewpoint_c` | Dewpoint temperature in degrees Celsius. |
| `items[].wind_speed_kt` | Sustained wind speed measured in knots. |
| `items[].wind_gust_kt` | Peak wind gust speed measured in knots, if gusts are present. |
| `items[].clouds[].base_ft` | The cloud layer base altitude measured in feet above ground level. |
| `items[].report_time` | The observation timestamp formatted as an ISO 8601 UTC string. |

### Notes

- Provide multiple airport codes in `ids` as a comma-separated list without spaces (e.g., 'KJFK,KLAX').
- Use the `hours` parameter to return past observations across a custom lookback window instead of only the latest report.
- To retrieve aerodrome forecasts for the same airports, use [aviationweather/get-taf](get-taf.md).
- For static runway and facility information associated with an ICAO code, refer to [aviationweather/get-station](get-station.md).
- Data comes from NOAA Aviation Weather Center and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aviationweather/get-metar.json`](../../../catalog/models/aviationweather/get-metar.json) · Store page: https://www.sandbase.ai/model/aviationweather/get-metar
