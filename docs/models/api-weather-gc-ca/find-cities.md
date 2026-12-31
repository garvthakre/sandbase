# Environment and Climate Change Forecast Locations API: pricing, parameters and code examples

`api-weather-gc-ca/find-cities` · data API · Environment and Climate Change · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/environment-and-climate-change.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=api-weather-gc-ca%2Ffind-cities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before city_weather when the user names a place loosely or you need every forecast location near a point.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=api-weather-gc-ca%2Ffind-cities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=api-weather-gc-ca%2Ffind-cities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "api-weather-gc-ca/find-cities", "query": "Toronto"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('api-weather-gc-ca/find-cities', {'query': 'Toronto'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("api-weather-gc-ca/find-cities", {
  "query": "Toronto"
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
	result, err := c.Run(ctx, "api-weather-gc-ca/find-cities", sandbase.Params{
		"query": "Toronto",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/api-weather-gc-ca/find-cities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lat` | number |  | Latitude in decimal degrees (Canada spans about 41 to 84). Give with lon.  |
| `lon` | number |  | Longitude in decimal degrees, west negative (Canada spans about -142 to -52). Give with lat.  |
| `lang` | string |  | Language of names and texts: en (English) or fr (French). Numbers are the same in both.  |
| `limit` | number |  | Limit.  |
| `query` | string |  | Place name, English or French.  |
| `province` | string |  | Two-letter province or territory code (ON, QC, BC, AB, MB, SK, NS, NB, NL, PE, YT, NT, NU). Pattern: ^[A-Za-z]{2}$.  |
| `radius_km` | number |  | Search radius around lat/lon.  |

## Details

This API searches for Environment and Climate Change Canada (ECCC) forecast locations by name or spatial coordinates. It accepts a free-text name query, a latitude and longitude pair with a radius, or an optional province filter. The response returns matching locations with their station IDs, coordinates, province, and region names.

### Use cases

- Look up location IDs needed to fetch detailed forecasts from the [api-weather-gc-ca/city-weather](city-weather.md) endpoint.
- Resolve user-entered city names or partial place names into standardized Canadian weather locations.
- Find all nearby official weather forecast points within a specific radius of GPS coordinates.
- Retrieve the appropriate location identifiers to monitor regional weather warnings via [api-weather-gc-ca/weather-alerts](weather-alerts.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/api-weather-gc-ca/find-cities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Toronto"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lang` | string | No | Language of names and texts: en (English) or fr (French). Numbers are the same in both. |
| `lat` | number | No | Latitude in decimal degrees (Canada spans about 41 to 84). Give with lon. |
| `limit` | number | No | Limit. |
| `lon` | number | No | Longitude in decimal degrees, west negative (Canada spans about -142 to -52). Give with lat. |
| `province` | string | No | Two-letter province or territory code (ON, QC, BC, AB, MB, SK, NS, NB, NL, PE, YT, NT, NU). Pattern: ^[A-Za-z]{2}$. |
| `query` | string | No | Place name, English or French. |
| `radius_km` | number | No | Search radius around lat/lon. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Data Source: Environment and Climate Change Canada",
  "cities": [
    {
      "distance_km": null,
      "id": "on-143",
      "latitude": 43.65,
      "longitude": -79.38,
      "name": "Toronto",
      "province": "ON",
      "region": "City of Toronto",
      "url": "https://weather.gc.ca/en/location/index.html?coords=43.65,-79.38"
    }
  ],
  "count": 7,
  "lang": "en",
  "licence_url": "https://eccc-msc.github.io/open-data/licence/readme_en/",
  "observed_at_ms": 1798478662170,
  "query": "Toronto",
  "source_url": "https://api.weather.gc.ca/collections/citypageweather-realtime/items?f=json&q=Toronto&limit=50",
  "total": 7
}
```

### Response fields

| Field | Meaning |
|---|---|
| `cities[].id` | Unique location identifier used by ECCC weather and alert APIs, such as on-143. |
| `cities[].name` | Name of the city or forecast location in the requested language. |
| `cities[].province` | Two-letter Canadian province or territory code, such as ON or QC. |
| `cities[].region` | Official forecast region containing the location. |
| `cities[].latitude` | Latitude of the forecast location in decimal degrees. |
| `cities[].longitude` | Longitude of the forecast location in decimal degrees. |
| `cities[].distance_km` | Calculated distance from the requested coordinates in kilometers, or null when searching by name. |
| `cities[].url` | Direct link to the public ECCC weather webpage for the coordinates. |
| `count` | Number of location records returned in the current response array. |
| `total` | Total count of matching locations found for the search criteria. |

### Notes

- Coordinate searches require both lat and lon, with west longitudes represented as negative numbers.
- Searches can be constrained to a single province using a two-letter territory code like ON, QC, or BC.
- Failed text searches return a not_found error, while coordinate searches with no locations in radius_km return an empty cities list.
- Use the returned cities[].id values as inputs to [api-weather-gc-ca/city-weather](city-weather.md) and [api-weather-gc-ca/weather-alerts](weather-alerts.md).
- Data comes from Environment and Climate Change and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/api-weather-gc-ca/find-cities.json`](../../../catalog/models/api-weather-gc-ca/find-cities.json) · Store page: https://www.sandbase.ai/model/api-weather-gc-ca/find-cities
