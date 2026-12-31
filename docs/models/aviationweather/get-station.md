# NOAA Aviation Weather Center Station Details API: pricing, parameters and code examples

`aviationweather/get-station` · data API · NOAA Aviation Weather Center · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/noaa-aviation-weather-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aviationweather%2Fget-station#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Resolving an airport or weather reporting station's ICAO/IATA/FAA/WMO codes, name, coordinates, elevation, state, country, and supported report types.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aviationweather%2Fget-station#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aviationweather%2Fget-station#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aviationweather/get-station", "ids": "KJFK"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aviationweather/get-station', {'ids': 'KJFK'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aviationweather/get-station", {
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
	result, err := c.Run(ctx, "aviationweather/get-station", sandbase.Params{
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

Same call via the path form: `POST /v1/api/aviationweather/get-station` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ids` | string | yes | Comma-separated ICAO station identifiers (e.g. KJFK or KJFK,KLAX).  |

## Details

This API returns geographic, administrative, and capability metadata for aviation weather reporting stations. It takes one or more comma-separated ICAO station identifiers as input and returns station names, coordinates, elevation, code cross-references, and supported report formats.

### Use cases

- Cross-referencing ICAO station identifiers with corresponding IATA, FAA, and WMO codes.
- Looking up station coordinates and elevation in meters to position weather sensors on maps.
- Checking whether an airport supports METAR or TAF observations before requesting reports.
- Resolving station identifiers into official airport names and administrative regions for flight logs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aviationweather/get-station" \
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
      "country": "US",
      "elevation_m": 3,
      "faa_id": "JFK",
      "iata_id": "JFK",
      "icao_id": "KJFK",
      "lat": 40.63916,
      "lon": -73.76394,
      "name": "New York/JF Kennedy Intl",
      "site_types": [
        "METAR"
      ],
      "state": "NY",
      "wmo_id": "74486"
    }
  ],
  "source_url": "https://aviationweather.gov/api/data/stationinfo?ids=KJFK&format=json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of matching station records returned in the response. |
| `items[].icao_id` | The four-character ICAO identifier for the station. |
| `items[].iata_id` | The three-letter IATA airport code, if assigned. |
| `items[].name` | The official station or airport name. |
| `items[].lat` | The latitude of the station in decimal degrees. |
| `items[].lon` | The longitude of the station in decimal degrees. |
| `items[].elevation_m` | Station elevation above sea level, measured in meters. |
| `items[].site_types[]` | The categories of aviation weather reports generated by this station, such as METAR or TAF. |

### Notes

- The `ids` parameter accepts single ICAO identifiers (such as `KJFK`) or multiple identifiers separated by commas (such as `KJFK,KLAX`).
- Results do not use pagination; all matched stations are returned directly in the `items` list.
- Stations indicating support in `site_types` can be queried for observations using [aviationweather/get-metar](get-metar.md) or forecasts using [aviationweather/get-taf](get-taf.md).
- Data comes from NOAA Aviation Weather Center and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aviationweather/get-station.json`](../../../catalog/models/aviationweather/get-station.json) · Store page: https://www.sandbase.ai/model/aviationweather/get-station
