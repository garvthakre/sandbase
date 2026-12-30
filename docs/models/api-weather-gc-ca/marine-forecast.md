# Environment and Climate Change Marine Forecast API: pricing, parameters and code examples

`api-weather-gc-ca/marine-forecast` · data API · Environment and Climate Change · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/environment-and-climate-change.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=api-weather-gc-ca%2Fmarine-forecast#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Boating or shipping weather on Canadian coastal waters and the Great Lakes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=api-weather-gc-ca%2Fmarine-forecast#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=api-weather-gc-ca%2Fmarine-forecast#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "api-weather-gc-ca/marine-forecast", "area_id": "m0000028"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('api-weather-gc-ca/marine-forecast', {'area_id': 'm0000028'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("api-weather-gc-ca/marine-forecast", {
  "area_id": "m0000028"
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
	result, err := c.Run(ctx, "api-weather-gc-ca/marine-forecast", sandbase.Params{
		"area_id": "m0000028",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/api-weather-gc-ca/marine-forecast` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lat` | number |  | Latitude in decimal degrees (Canada spans about 41 to 84). Give with lon.  |
| `lon` | number |  | Longitude in decimal degrees, west negative (Canada spans about -142 to -52). Give with lat.  |
| `lang` | string |  | Language of names and texts: en (English) or fr (French). Numbers are the same in both.  |
| `area_id` | string |  | Marine area id, e.g. m0000028 Strait of Georgia, m0000144 Lake Ontario, m0000053 Halifax Harbour; or use lat/lon. Pattern: ^[mM][0-9]{7}$.  |

## Details

This API retrieves official Environment and Climate Change Canada marine forecasts, extended outlooks, wave conditions, and active marine warnings for a designated water area. Queries require either an explicit marine area identifier or a pair of geographic coordinates (latitude and longitude) situated over Canadian coastal waters or the Great Lakes. Responses can be formatted in either English or French.

### Use cases

- Checking wind and visibility forecasts along shipping corridors in Canadian coastal waters.
- Monitoring active gale and storm warnings for recreational boating in the Great Lakes.
- Displaying multi-day marine wind outlooks in route-planning software for commercial vessels.
- Integrating nearshore marine weather alerts into port operations dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/api-weather-gc-ca/marine-forecast" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"area_id": "m0000028"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `area_id` | string | No | Marine area id, e.g. m0000028 Strait of Georgia, m0000144 Lake Ontario, m0000053 Halifax Harbour; or use lat/lon. Pattern: ^[mM][0-9]{7}$. |
| `lang` | string | No | Language of names and texts: en (English) or fr (French). Numbers are the same in both. |
| `lat` | number | No | Latitude in decimal degrees (Canada spans about 41 to 84). Give with lon. |
| `lon` | number | No | Longitude in decimal degrees, west negative (Canada spans about -142 to -52). Give with lat. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "area": {
    "country": "CA",
    "id": "m0000028",
    "name": "Strait of Georgia",
    "region": "Pacific Coast",
    "sub_region": "Georgia Basin"
  },
  "attribution": "Data Source: Environment and Climate Change Canada",
  "extended_forecast": {
    "issued_at": "2026-12-28T11:00:00Z",
    "issued_at_local": "2026-12-28T04:00:00-07:00",
    "locations": [
      {
        "name": null,
        "periods": [
          {
            "name": "Wednesday",
            "text": "Wind southeast 10 to 20 knots increasing to  southeast 20 to 30 in the afternoon."
          }
        ]
      }
    ]
  },
  "lang": "en",
  "last_updated": "2026-12-28T17:18:55Z",
  "licence_url": "https://eccc-msc.github.io/open-data/licence/readme_en/",
  "observed_at_ms": 1798478664342,
  "other_area_ids": [],
  "regular_forecast": {
    "issued_at": "2026-12-28T11:00:00Z",
    "issued_at_local": "2026-12-28T04:00:00-07:00",
    "locations": [
      {
        "air_temperature": null,
        "freezing_spray": null,
        "name": "Strait of Georgia - north of Nanaimo",
        "period_of_coverage": "Today Tonight and Tuesday.",
        "status": null,
        "weather_visibility": "Showers.",
        "wind": "Wind southeast 30 to 40 knots diminishing to southeast 20 near noon and to southeast 15 this evening. Wind increasing to southeast 20 to 30 Tuesday morning t..."
      }
    ]
  },
  "source_url": "https://api.weather.gc.ca/collections/marineweather-realtime/items/m0000028?f=json",
  "warnings": [
    {
      "category": "marine",
      "location": "Strait of Georgia - north of Nanaimo",
      "name": "Gale warning",
      "status": "IN EFFECT",
      "type": "warning"
    }
  ],
  "wave_forecast": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `area.id` | The unique eight-character marine area identifier, starting with 'm' followed by seven digits. |
| `area.name` | The standard name of the marine forecast zone, such as 'Strait of Georgia'. |
| `regular_forecast.issued_at` | The UTC timestamp indicating when the current regular marine forecast was published, formatted in ISO 8601. |
| `regular_forecast.locations[].name` | The name of the specific sub-area or marine sector covered by the regular forecast. |
| `regular_forecast.locations[].wind` | Descriptive text outlining forecasted wind direction, speed ranges in knots, and expected changes over time. |
| `regular_forecast.locations[].weather_visibility` | Descriptive text indicating expected precipitation, atmospheric phenomena, and visibility conditions. |
| `extended_forecast.locations[].periods[].text` | Descriptive weather and wind forecast text for a specific extended forecast day. |
| `warnings[].name` | The type or title of the marine weather alert in effect, such as a 'Gale warning'. |
| `warnings[].status` | The current operational state of the marine alert, such as 'IN EFFECT'. |
| `wave_forecast` | Wave height and sea state forecast details, or null if wave forecasts are not issued for the area. |

### Notes

- Provide either a valid `area_id` matching `^[mM][0-9]{7}$` or both `lat` and `lon` coordinates located over water; invalid identifiers result in a not-found error.
- Set `lang` to either `en` or `fr` to control the language of forecast texts and area names.
- Certain marine metrics like `air_temperature`, `freezing_spray`, or `wave_forecast` may be null when conditions are absent or not regularly issued for that region.
- For general land-based forecasts and municipal alerts, refer to [api-weather-gc-ca/city-weather](city-weather.md) or [api-weather-gc-ca/weather-alerts](weather-alerts.md).
- Data comes from Environment and Climate Change and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/api-weather-gc-ca/marine-forecast.json`](../../../catalog/models/api-weather-gc-ca/marine-forecast.json) · Store page: https://www.sandbase.ai/model/api-weather-gc-ca/marine-forecast
