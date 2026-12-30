# Yr Forecast API: pricing, parameters and code examples

`yr-no/forecast` · data API · Yr · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/yr.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=yr-no%2Fforecast#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Forecast weather for any Yr location worldwide.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=yr-no%2Fforecast#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=yr-no%2Fforecast#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "yr-no/forecast", "location_id": "1-73738", "resolution": "daily"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('yr-no/forecast', {'location_id': '1-73738', 'resolution': 'daily'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("yr-no/forecast", {
  "location_id": "1-73738",
  "resolution": "daily"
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
	result, err := c.Run(ctx, "yr-no/forecast", sandbase.Params{
		"location_id": "1-73738",
		"resolution": "daily",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/yr-no/forecast` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A yr.no page URL containing the location id, e.g. https://www.yr.no/en/forecast/daily-table/1-73738/Norway/Oslo/Oslo/Blindern.  |
| `resolution` | string |  | Resolution.  |
| `location_id` | string |  | Yr location id `<source>-<number>` (e.g. 1-73738 Blindern, 1-92416 Bergen, 2-2950159 Berlin). Station ids `5-<MET station number>` (e.g. 5-18700) pin observations to that station. Pattern: ^[0-9]+-[0-9]+$.  |

## Details

The Yr Forecast API returns weather forecast data across various temporal resolutions for worldwide locations. It requires either a Yr location ID or a valid yr.no location URL, along with a specified resolution.

### Use cases

- Displaying a 9-day high-level weather outlook on a travel planning dashboard.
- Scheduling outdoor work over the next 48 hours using high-resolution hourly forecast data.
- Tracking expected precipitation amounts and probabilities for local agricultural planning.
- Monitoring forecast wind gust speeds to assess wind-related risks for event infrastructure.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/yr-no/forecast" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"location_id": "1-73738", "resolution": "daily"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `location_id` | string | No | Yr location id `<source>-<number>` (e.g. 1-73738 Blindern, 1-92416 Bergen, 2-2950159 Berlin). Station ids `5-<MET station number>` (e.g. 5-18700) pin observations to that station. Pattern: ^[0-9]+-[0-9]+$. |
| `resolution` | string | No | Resolution. |
| `url` | string | No | A yr.no page URL containing the location id, e.g. https://www.yr.no/en/forecast/daily-table/1-73738/Norway/Oslo/Oslo/Blindern. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "created": "2026-12-28T17:28:51+01:00",
  "intervals": [
    {
      "cloud_cover": null,
      "dew_point": null,
      "end": "2026-12-28T23:00:00+01:00",
      "feels_like": null,
      "humidity": null,
      "precipitation": 0,
      "precipitation_max": null,
      "precipitation_min": null,
      "precipitation_probability": 0,
      "pressure": null,
      "start": "2026-12-28T18:00:00+01:00",
      "symbol_code": "partlycloudy_night",
      "symbol_code_12h": null,
      "symbol_code_6h": null,
      "symbol_confidence": "Certain",
      "symbols_12h": [
        "partlycloudy_night"
      ],
      "symbols_6h": [
        "partlycloudy_night"
      ],
      "temperature": 0.6,
      "temperature_max": 1.5,
      "temperature_min": 0.6,
      "uv_index": null,
      "wind_direction": null,
      "wind_gust": 2.5,
      "wind_max": 1.5,
      "wind_min": 0.4,
      "wind_speed": null
    }
  ],
  "location_id": "1-73738",
  "observed_at_ms": 1798478640803,
  "resolution": "daily",
  "source_url": "https://www.yr.no/api/v0/locations/1-73738/forecast",
  "update": "2026-12-28T18:28:51+01:00"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `location_id` | The unique Yr location identifier matching the request, formatted as source-number. |
| `resolution` | The time interval resolution applied to the forecast, such as daily, hourly, or six_hourly. |
| `update` | ISO 8601 timestamp with timezone offset indicating when the forecast model was last updated. |
| `count` | The total number of forecast interval objects returned in the response. |
| `intervals[].start` | ISO 8601 timestamp with timezone offset marking the start of the forecast period. |
| `intervals[].end` | ISO 8601 timestamp with timezone offset marking the end of the forecast period. |
| `intervals[].symbol_code` | The weather condition symbol identifier representing the dominant forecast condition for the interval. |
| `intervals[].temperature` | Forecast air temperature in degrees Celsius for the interval. |
| `intervals[].precipitation` | Expected total precipitation amount in millimeters for the interval. |
| `intervals[].precipitation_probability` | Probability of precipitation occurring during the interval, expressed as an integer percentage from 0 to 100. |

### Notes

- Location identifiers must follow the `^[0-9]+-[0-9]+$` pattern, which can be discovered using [yr-no/search-locations](search-locations.md).
- You can provide either a `location_id` directly or extract it from a full yr.no webpage URL via the `url` parameter.
- Certain metrics like `humidity`, `pressure`, or `cloud_cover` may return `null` depending on the selected resolution and forecast horizon.
- For real-time observed weather at nearby stations rather than forecast models, use [yr-no/observations](observations.md).
- Data comes from Yr and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/yr-no/forecast.json`](../../../catalog/models/yr-no/forecast.json) · Store page: https://www.sandbase.ai/model/yr-no/forecast
