# NOAA Aviation Weather Center TAF Forecasts API: pricing, parameters and code examples

`aviationweather/get-taf` · data API · NOAA Aviation Weather Center · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/noaa-aviation-weather-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aviationweather%2Fget-taf#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving airport terminal weather forecasts (valid period, forecast segments, wind, visibility, clouds, and raw TAF text) for ICAO stations.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aviationweather%2Fget-taf#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aviationweather%2Fget-taf#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aviationweather/get-taf", "ids": "KJFK"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aviationweather/get-taf', {'ids': 'KJFK'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aviationweather/get-taf", {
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
	result, err := c.Run(ctx, "aviationweather/get-taf", sandbase.Params{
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

Same call via the path form: `POST /v1/api/aviationweather/get-taf` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ids` | string | yes | Comma-separated ICAO station identifiers (e.g. KJFK or KJFK,KLAX).  |

## Details

This API retrieves Terminal Aerodrome Forecasts (TAF) for one or more airport stations. It accepts a comma-separated list of ICAO airport identifiers and returns both parsed forecast segments and the original raw TAF message. Parsed data includes forecast validity windows, expected wind conditions, visibility, cloud layers, and weather hazard strings.

### Use cases

- Check destination and alternate airport weather conditions prior to flight dispatch.
- Display chronological terminal weather trends on airport informational dashboards.
- Trigger alert notifications when forecast visibility or cloud ceilings drop below flight minimums.
- Store structured terminal forecasts for post-flight analysis and operational audits.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aviationweather/get-taf" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ids": "KJFK"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ids` | string | Yes | Comma-separated ICAO station identifiers (e.g. KJFK or KJFK,KLAX). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "items": [
    {
      "elevation_m": 3,
      "forecasts": [
        {
          "change_indicator": null,
          "clouds": [
            {
              "base_ft": 700,
              "cover": "OVC"
            }
          ],
          "time_from": 1798470000,
          "time_to": 1798495200,
          "visibility": "2",
          "wind_dir": "30",
          "wind_gust_kt": 46,
          "wind_speed_kt": 29,
          "wx_string": "RA BR"
        }
      ],
      "icao_id": "KJFK",
      "issue_time": "2026-12-28T14:32:00.000Z",
      "lat": 40.63916,
      "lon": -73.76394,
      "raw_taf": "TAF KJFK 281432Z 2815/2918 03029G46KT 2SM RA BR OVC007 WS020/02055KT TEMPO 2815/2819 02030G50KT 1SM RA BR FM282200 01022G40KT 3SM -RA BR OVC007 FM290100 3401...",
      "station_name": "New York/JF Kennedy Intl",
      "valid_from": 1798470000,
      "valid_to": 1798567200
    }
  ],
  "source_url": "https://aviationweather.gov/api/data/taf?ids=KJFK&format=json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].icao_id` | Four-letter ICAO station identifier for the airport. |
| `items[].issue_time` | Timestamp when the forecast was issued, formatted as an ISO 8601 UTC string. |
| `items[].valid_from` | Start of the full forecast validity period as a Unix epoch timestamp in seconds. |
| `items[].raw_taf` | Raw, encoded text of the Terminal Aerodrome Forecast as transmitted. |
| `items[].forecasts[].change_indicator` | Forecast change group type, such as 'FM' (from) or 'TEMPO' (temporary), or null for the base forecast. |
| `items[].forecasts[].wind_speed_kt` | Forecast sustained wind speed in knots. |
| `items[].forecasts[].wind_gust_kt` | Forecast wind gust speed in knots, or null if no gusts are forecast. |
| `items[].forecasts[].visibility` | Forecast prevailing horizontal visibility in statute miles. |
| `items[].forecasts[].wx_string` | Standard METAR/TAF weather phenomena codes for expected precipitation or obscurations (e.g., 'RA BR'). |
| `items[].forecasts[].clouds[].base_ft` | Forecast cloud base height in feet above ground level. |

### Notes

- Station identifiers must be supplied via the 'ids' parameter as four-character ICAO codes, separated by commas for multi-station queries.
- Timestamps within forecast periods ('time_from', 'time_to', 'valid_from', 'valid_to') are provided as integer Unix epoch seconds.
- For current observed weather at the same airports instead of forecast data, use [aviationweather/get-metar](get-metar.md).
- Data comes from NOAA Aviation Weather Center and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aviationweather/get-taf.json`](../../../catalog/models/aviationweather/get-taf.json) · Store page: https://www.sandbase.ai/model/aviationweather/get-taf
