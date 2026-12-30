# Yr Nearby Stations API: pricing, parameters and code examples

`yr-no/nearby-stations` · data API · Yr · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/yr.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=yr-no%2Fnearby-stations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before reading observations for a place: see which station Yr will use, how far away it is, and pick a station id (5-*) to pin observations to.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=yr-no%2Fnearby-stations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=yr-no%2Fnearby-stations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "yr-no/nearby-stations", "location_id": "1-73738"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('yr-no/nearby-stations', {'location_id': '1-73738'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("yr-no/nearby-stations", {
  "location_id": "1-73738"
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
	result, err := c.Run(ctx, "yr-no/nearby-stations", sandbase.Params{
		"location_id": "1-73738",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/yr-no/nearby-stations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A yr.no page URL containing the location id, e.g. https://www.yr.no/en/forecast/daily-table/1-73738/Norway/Oslo/Oslo/Blindern.  |
| `location_id` | string |  | Yr location id `<source>-<number>` (e.g. 1-73738 Blindern, 1-92416 Bergen, 2-2950159 Berlin). Station ids `5-<MET station number>` (e.g. 5-18700) pin observations to that station. Pattern: ^[0-9]+-[0-9]+$.  |

## Details

The Yr Nearby Stations API returns the weather observation stations associated with a specific Yr location ID or page URL. It provides station metadata including distance, elevation, coordinates, station IDs, and the specific weather elements each station measures. It requires either a Yr `location_id` or a Yr web page `url`.

### Use cases

- Identify which weather station Yr defaults to for a specific forecast location.
- Find the nearest station's `station_location_id` to pin observation requests to a specific physical site.
- Evaluate station proximity and elevation relative to a forecast area.
- Check which weather parameters, such as wind or snow depth, are tracked by stations near a given location.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/yr-no/nearby-stations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"location_id": "1-73738"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `location_id` | string | No | Yr location id `<source>-<number>` (e.g. 1-73738 Blindern, 1-92416 Bergen, 2-2950159 Berlin). Station ids `5-<MET station number>` (e.g. 5-18700) pin observations to that station. Pattern: ^[0-9]+-[0-9]+$. |
| `url` | string | No | A yr.no page URL containing the location id, e.g. https://www.yr.no/en/forecast/daily-table/1-73738/Norway/Oslo/Oslo/Blindern. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 3,
  "location_id": "1-73738",
  "observed_at_ms": 1798478645308,
  "source_url": "https://www.yr.no/api/v0/locations/1-73738/observations",
  "stations": [
    {
      "distance_m": 269,
      "elevation": 94,
      "holder": "Meterologisk Institutt",
      "name": "Oslo (Blindern)",
      "observation_elements": [
        "AirTemperature"
      ],
      "observations_url": "https://www.yr.no/api/v0/locations/5-18700/observations/year",
      "position": {
        "lat": 59.9423,
        "lon": 10.72
      },
      "station_id": "SN18700",
      "station_location_id": "5-18700",
      "supported": {
        "humidity": true,
        "mean_cloud_cover": true,
        "precipitation_normal": false,
        "precipitation_total": true,
        "snow_depth": true,
        "temperature_mean": true,
        "temperature_min_max": true,
        "temperature_normal": false,
        "wind_max": true,
        "wind_mean": true
      },
      "url": "https://www.yr.no/en/statistics/graph/5-18700/Norge/Oslo/Oslo/Oslo%20(Blindern)",
      "valid_from": "1931-01-01T01:00:00+01:00",
      "valid_to": null
    }
  ],
  "total_results": 3
}
```

### Response fields

| Field | Meaning |
|---|---|
| `location_id` | The Yr location identifier queried in the request, formatted as `<source>-<number>`. |
| `stations[].name` | The common display name of the observation station. |
| `stations[].station_id` | The official MET station identifier code (for example, SN18700). |
| `stations[].station_location_id` | The Yr location identifier for the station, prefixed with '5-', used to fetch station-specific observations. |
| `stations[].distance_m` | Distance from the queried location to the observation station in meters. |
| `stations[].elevation` | The station elevation above sea level in meters. |
| `stations[].position.lat` | The geographic latitude of the station in decimal degrees. |
| `stations[].position.lon` | The geographic longitude of the station in decimal degrees. |
| `stations[].supported` | A mapping of weather element categories (such as humidity, wind, and temperature) to booleans indicating station measurement capabilities. |
| `stations[].valid_from` | An ISO 8601 timestamp indicating when the station began reporting data. |

### Notes

- You must provide either a `location_id` matching the pattern `^[0-9]+-[0-9]+$` or a full `url` containing the location ID.
- The `stations` array will be empty for locations outside MET station coverage, such as cities outside the Nordic region.
- Use the returned `station_location_id` values (formatted as `5-<station-number>`) as the input for [yr-no/observations](observations.md) to retrieve historical or current data from a specific sensor.
- Data comes from Yr and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/yr-no/nearby-stations.json`](../../../catalog/models/yr-no/nearby-stations.json) · Store page: https://www.sandbase.ai/model/yr-no/nearby-stations
