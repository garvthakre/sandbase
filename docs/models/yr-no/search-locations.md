# Yr Search Locations API: pricing, parameters and code examples

`yr-no/search-locations` · data API · Yr · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/yr.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=yr-no%2Fsearch-locations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Turn a place name or a lat/lon into a Yr location id before calling any other function.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=yr-no%2Fsearch-locations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=yr-no%2Fsearch-locations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "yr-no/search-locations", "query": "Bergen"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('yr-no/search-locations', {'query': 'Bergen'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("yr-no/search-locations", {
  "query": "Bergen"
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
	result, err := c.Run(ctx, "yr-no/search-locations", sandbase.Params{
		"query": "Bergen",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/yr-no/search-locations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lat` | number |  | Lat.  |
| `lon` | number |  | Lon.  |
| `query` | string |  | Place name (any language).  |
| `language` | string |  | Text language for names and descriptions: en (English), nb (Bokmål), nn (Nynorsk), sme (Northern Sami).  |

## Details

This API searches for geographic locations in the Yr database using a text query or latitude and longitude coordinates. It returns up to 20 matching locations with their unique Yr IDs, coordinates, elevation, category, and administrative hierarchy. An optional language parameter allows you to localize place names and category labels.

### Use cases

- Resolve place names into Yr location IDs prior to requesting weather data from forecast endpoints.
- Reverse-geocode geographic coordinates to find the nearest named location and time zone.
- Disambiguate duplicate place names by inspecting administrative regions and country codes.
- Verify whether a coastal or marine forecast is available for a specific destination.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/yr-no/search-locations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Bergen"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Text language for names and descriptions: en (English), nb (Bokmål), nn (Nynorsk), sme (Northern Sami). |
| `lat` | number | No | Lat. |
| `lon` | number | No | Lon. |
| `query` | string | No | Place name (any language). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "language": "en",
  "lat": null,
  "locations": [
    {
      "category": {
        "id": "CB09",
        "name": "City – large town"
      },
      "coastal_point": {
        "lat": 60.39862,
        "lon": 5.29708
      },
      "country": {
        "id": "NO",
        "name": "Norway"
      },
      "elevation": 6,
      "has_ocean_forecast": true,
      "id": "1-92416",
      "is_in_ocean": false,
      "name": "Bergen",
      "position": {
        "lat": 60.39323,
        "lon": 5.3245
      },
      "region": {
        "id": "NO/46",
        "name": "Vestland"
      },
      "subregion": {
        "id": "NO/46/4601",
        "name": "Bergen"
      },
      "time_zone": "Europe/Oslo",
      "url": "https://www.yr.no/en/forecast/daily-table/1-92416/Norway/Vestland/Bergen/Bergen",
      "url_path": "Norway/Vestland/Bergen/Bergen"
    }
  ],
  "lon": null,
  "observed_at_ms": 1798478646955,
  "query": "Bergen",
  "source_url": "https://www.yr.no/api/v0/locations/search?language=en&q=Bergen",
  "total_results": 20
}
```

### Response fields

| Field | Meaning |
|---|---|
| `locations[].id` | Unique alphanumeric identifier for the location, used as a key in subsequent Yr API requests. |
| `locations[].name` | Name of the location in the requested language. |
| `locations[].category.name` | Classification of the location type, such as a town, administrative center, or weather station. |
| `locations[].position.lat` | Latitude coordinate of the location in decimal degrees. |
| `locations[].position.lon` | Longitude coordinate of the location in decimal degrees. |
| `locations[].elevation` | Elevation above sea level in meters. |
| `locations[].country.name` | Name of the country containing the location. |
| `locations[].time_zone` | IANA time zone identifier, such as Europe/Oslo. |
| `locations[].has_ocean_forecast` | Boolean flag indicating if marine forecast data is available for this location. |

### Notes

- Search accepts either a text string in `query` or a coordinate pair via `lat` and `lon` for reverse geocoding.
- Supported `language` codes are `en` (English), `nb` (Bokmål), `nn` (Nynorsk), and `sme` (Northern Sami).
- Results are capped at a maximum of 20 items and there is no pagination parameter; narrow the query string if the target location is not returned.
- Use the returned `locations[].id` value to query detailed forecasts in [yr-no/forecast](forecast.md) or metadata in [yr-no/location](location.md).
- Data comes from Yr and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/yr-no/search-locations.json`](../../../catalog/models/yr-no/search-locations.json) · Store page: https://www.sandbase.ai/model/yr-no/search-locations
