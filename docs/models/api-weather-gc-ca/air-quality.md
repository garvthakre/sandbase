# Environment and Climate Change Air Quality API: pricing, parameters and code examples

`api-weather-gc-ca/air-quality` · data API · Environment and Climate Change · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/environment-and-climate-change.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=api-weather-gc-ca%2Fair-quality#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Is the air quality safe today in a Canadian city, wildfire smoke, AQHI forecast.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=api-weather-gc-ca%2Fair-quality#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=api-weather-gc-ca%2Fair-quality#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "api-weather-gc-ca/air-quality", "location_id": "FEUZB"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('api-weather-gc-ca/air-quality', {'location_id': 'FEUZB'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("api-weather-gc-ca/air-quality", {
  "location_id": "FEUZB"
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
	result, err := c.Run(ctx, "api-weather-gc-ca/air-quality", sandbase.Params{
		"location_id": "FEUZB",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/api-weather-gc-ca/air-quality` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lat` | number |  | Latitude in decimal degrees (Canada spans about 41 to 84). Give with lon.  |
| `lon` | number |  | Longitude in decimal degrees, west negative (Canada spans about -142 to -52). Give with lat.  |
| `lang` | string |  | Language of names and texts: en (English) or fr (French). Numbers are the same in both.  |
| `location_id` | string |  | AQHI location code, e.g. FEUZB Toronto, FTPFT Montreal, EAZBA Vancouver; or use lat/lon. Pattern: ^[A-Za-z0-9]+$.  |

## Details

This API provides official Environment and Climate Change Canada Air Quality Health Index (AQHI) readings for a single Canadian monitoring site. It returns the latest hourly observation, current health risk classification, special advisories, and the newest published multi-hour and multi-period forecast. Queries require either an alphanumeric AQHI location identifier or geographic coordinates (latitude and longitude) to select the nearest station.

### Use cases

- Check current outdoor air quality and health risk levels before scheduling athletic activities in Canadian municipalities.
- Track incoming wildfire smoke impacts through projected hourly and multi-day AQHI forecast values.
- Trigger public health notifications or air filtration systems when AQHI readings exceed low-risk thresholds.
- Display localized air quality ratings and warning notes alongside local forecasts using geographic coordinates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/api-weather-gc-ca/air-quality" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"location_id": "FEUZB"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lang` | string | No | Language of names and texts: en (English) or fr (French). Numbers are the same in both. |
| `lat` | number | No | Latitude in decimal degrees (Canada spans about 41 to 84). Give with lon. |
| `location_id` | string | No | AQHI location code, e.g. FEUZB Toronto, FTPFT Montreal, EAZBA Vancouver; or use lat/lon. Pattern: ^[A-Za-z0-9]+$. |
| `lon` | number | No | Longitude in decimal degrees, west negative (Canada spans about -142 to -52). Give with lat. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Data Source: Environment and Climate Change Canada",
  "forecast": {
    "hourly": [
      {
        "aqhi": 3,
        "forecast_at": "2026-12-28T11:00:00Z",
        "forecast_at_text": "6:00 AM EST Monday 28 December 2026",
        "risk": "low"
      }
    ],
    "periods": [
      {
        "aqhi": 3,
        "aqhi_in_smoke": null,
        "name": "Today",
        "risk": "low"
      }
    ],
    "published_at": "2026-12-28T11:00:00Z"
  },
  "forecast_url": "https://api.weather.gc.ca/collections/aqhi-forecasts-realtime/items?f=json&location_id=FEUZB&sortby=-publication_datetime&limit=100&skipGeometry=true",
  "lang": "en",
  "licence_url": "https://eccc-msc.github.io/open-data/licence/readme_en/",
  "location": {
    "distance_km": null,
    "latitude": 43.7416666666667,
    "location_id": "FEUZB",
    "longitude": -79.3733333333333,
    "name": "Toronto",
    "zone": "ont",
    "zone_name": "Ontario"
  },
  "observation": {
    "aqhi": 1.72,
    "aqhi_rounded": 2,
    "observed_at": "2026-12-28T16:00:00Z",
    "observed_at_text": "11:00 AM EST Monday 28 December 2026",
    "risk": "low",
    "special_notes": null
  },
  "observed_at_ms": 1798478659099,
  "source_url": "https://api.weather.gc.ca/collections/aqhi-observations-realtime/items?f=json&location_id=FEUZB&latest=true&skipGeometry=true"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `location.location_id` | The alphanumeric station code identifying the reporting AQHI monitoring location. |
| `location.name` | The common name of the monitoring city or community. |
| `observation.aqhi` | The precise unrounded Air Quality Health Index reading recorded during the latest observation. |
| `observation.risk` | The categorized health risk level associated with the current AQHI reading, such as low, moderate, or high. |
| `observation.observed_at` | The UTC timestamp in ISO 8601 format when the latest air quality measurement was taken. |
| `forecast.hourly[].forecast_at` | The UTC timestamp in ISO 8601 format marking the specific hour targeted by the forecast entry. |
| `forecast.hourly[].aqhi` | The predicted Air Quality Health Index integer value for that forecast hour. |
| `forecast.periods[].name` | The descriptive label for the broader forecast window, such as Today, Tonight, or Tomorrow. |
| `forecast.periods[].aqhi_in_smoke` | The expected AQHI level under heavy wildfire smoke conditions, or null if smoke is not a distinct factor. |

### Notes

- Specify either `location_id` directly or provide both `lat` and `lon` together to query the nearest available AQHI station.
- Textual descriptions and names can be toggled between English (`en`) and French (`fr`) using the `lang` parameter without altering numeric data.
- An invalid or unknown `location_id` will return a not found response.
- For general meteorological conditions or municipal weather warnings, use [api-weather-gc-ca/city-weather](city-weather.md) or [api-weather-gc-ca/weather-alerts](weather-alerts.md).
- Data comes from Environment and Climate Change and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/api-weather-gc-ca/air-quality.json`](../../../catalog/models/api-weather-gc-ca/air-quality.json) · Store page: https://www.sandbase.ai/model/api-weather-gc-ca/air-quality
