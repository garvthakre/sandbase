# Photon OpenStreetMap Geocoder Reverse Geocode API: pricing, parameters and code examples

`photon-komoot/reverse-geocode` · data API · Photon OpenStreetMap Geocoder · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/photon-openstreetmap-geocoder.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=photon-komoot%2Freverse-geocode#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Resolve a latitude/longitude coordinate pair into nearby street, landmark, city, and country metadata.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=photon-komoot%2Freverse-geocode#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=photon-komoot%2Freverse-geocode#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "photon-komoot/reverse-geocode", "lat": 10, "lon": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('photon-komoot/reverse-geocode', {'lat': 10, 'lon': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("photon-komoot/reverse-geocode", {
  "lat": 10,
  "lon": 10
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
	result, err := c.Run(ctx, "photon-komoot/reverse-geocode", sandbase.Params{
		"lat": 10,
		"lon": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/photon-komoot/reverse-geocode` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lat` | number | yes | Latitude in decimal degrees.  |
| `lon` | number | yes | Longitude in decimal degrees.  |
| `lang` | string |  | Preferred result language.  |
| `limit` | number |  | Maximum number of results (default 5).  |

## Details

This API performs reverse geocoding to resolve geographic coordinates into nearby OpenStreetMap places. It requires a latitude and longitude coordinate pair in decimal degrees and returns location metadata alongside attribution details. Optional parameters allow users to set a maximum result count and request results in a specific language.

### Use cases

- Converting device GPS coordinates into readable street addresses and city names.
- Tagging user-uploaded photos with nearby landmarks or regional identifiers.
- Determining the country or administrative district for delivery drop-off points.
- Displaying the nearest known place name to a clicked point on an interactive map.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/photon-komoot/reverse-geocode" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"lat": 10, "lon": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lang` | string | No | Preferred result language. |
| `lat` | number | Yes | Latitude in decimal degrees. |
| `limit` | number | No | Maximum number of results (default 5). |
| `lon` | number | Yes | Longitude in decimal degrees. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Data © OpenStreetMap contributors, ODbL 1.0. https://www.openstreetmap.org/copyright",
  "latitude": 10,
  "longitude": 10,
  "places": [],
  "source_url": "https://photon.komoot.io/reverse?lat=10&lon=10&limit=5",
  "total": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `attribution` | The OpenStreetMap and ODbL copyright and license notice required for using the data. |
| `latitude` | The queried latitude coordinate expressed in decimal degrees. |
| `longitude` | The queried longitude coordinate expressed in decimal degrees. |
| `places` | A list of nearby geographic features, addresses, and places matching the coordinate query. |
| `source_url` | The underlying request URL used to fetch the geographic features. |
| `total` | The total count of matched places returned in the response array. |

### Notes

- Coordinates must be supplied as decimal degrees using the `lat` and `lon` query parameters.
- The `limit` parameter caps the number of returned places and defaults to 5 if omitted.
- If no features exist near the queried coordinates, `places` returns an empty array and `total` is 0.
- To convert place names or street addresses into coordinates instead, use [photon-komoot/geocode](geocode.md).
- Data comes from Photon OpenStreetMap Geocoder and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/photon-komoot/reverse-geocode.json`](../../../catalog/models/photon-komoot/reverse-geocode.json) · Store page: https://www.sandbase.ai/model/photon-komoot/reverse-geocode
