# Photon OpenStreetMap Geocoder Geocode API: pricing, parameters and code examples

`photon-komoot/geocode` · data API · Photon OpenStreetMap Geocoder · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/photon-openstreetmap-geocoder.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=photon-komoot%2Fgeocode#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Convert a free-text place or address query into latitude/longitude coordinates and structured OSM metadata.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=photon-komoot%2Fgeocode#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=photon-komoot%2Fgeocode#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "photon-komoot/geocode", "query": "San Francisco"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('photon-komoot/geocode', {'query': 'San Francisco'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("photon-komoot/geocode", {
  "query": "San Francisco"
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
	result, err := c.Run(ctx, "photon-komoot/geocode", sandbase.Params{
		"query": "San Francisco",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/photon-komoot/geocode` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lat` | number |  | Optional latitude bias.  |
| `lon` | number |  | Optional longitude bias.  |
| `lang` | string |  | Preferred result language.  |
| `limit` | number |  | Maximum number of results (default 5).  |
| `query` | string | yes | Place name, landmark, or address to geocode.  |

## Details

This API converts a free-text search string—such as an address, city, or landmark—into geographic coordinates and structured OpenStreetMap place metadata. It returns a list of matched locations containing latitude, longitude, address hierarchy, and OpenStreetMap identifiers. Requests require a query string and accept optional coordinate biases, language preferences, and result limits.

### Use cases

- Resolving user-submitted address text into latitude and longitude coordinates for map placement.
- Extracting standardized administrative details such as city, state, and country from unstructured place names.
- Autocompleting location search inputs with geographic suggestions.
- Looking up OpenStreetMap entity identifiers (`osm_id` and `osm_type`) from place names.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/photon-komoot/geocode" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "San Francisco"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lang` | string | No | Preferred result language. |
| `lat` | number | No | Optional latitude bias. |
| `limit` | number | No | Maximum number of results (default 5). |
| `lon` | number | No | Optional longitude bias. |
| `query` | string | Yes | Place name, landmark, or address to geocode. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Data © OpenStreetMap contributors, ODbL 1.0. https://www.openstreetmap.org/copyright",
  "places": [
    {
      "city": null,
      "country": "United States",
      "countrycode": "US",
      "county": null,
      "housenumber": null,
      "latitude": 37.7879363,
      "longitude": -122.4075201,
      "name": "San Francisco",
      "osm_id": 111968,
      "osm_key": "place",
      "osm_type": "R",
      "osm_value": "city",
      "place_type": "city",
      "postcode": null,
      "state": "California",
      "street": null
    }
  ],
  "query": "San Francisco",
  "source_url": "https://photon.komoot.io/api/?q=San+Francisco&limit=5",
  "total": 5
}
```

### Response fields

| Field | Meaning |
|---|---|
| `attribution` | The Open Database License (ODbL) copyright and attribution notice for OpenStreetMap data. |
| `places[]` | A list of geographic entities matching the search query. |
| `places[].name` | The primary name or title of the matched place. |
| `places[].latitude` | The geographic latitude of the location in decimal degrees. |
| `places[].longitude` | The geographic longitude of the location in decimal degrees. |
| `places[].osm_id` | The unique numerical identifier for the element within OpenStreetMap. |
| `places[].place_type` | The normalized category classification of the location, such as 'city' or 'other'. |
| `places[].countrycode` | The two-letter ISO country code associated with the place. |
| `total` | The total number of place results returned in the response. |

### Notes

- Results can be prioritized around a specific location by providing optional `lat` and `lon` bias parameters.
- The maximum number of results defaults to 5 and can be adjusted using the `limit` parameter.
- Hierarchical address fields such as `street`, `housenumber`, `postcode`, and `county` return `null` when unavailable for a given place type.
- To look up addresses or place names from known coordinates instead, use [photon-komoot/reverse-geocode](reverse-geocode.md).
- Data comes from Photon OpenStreetMap Geocoder and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/photon-komoot/geocode.json`](../../../catalog/models/photon-komoot/geocode.json) · Store page: https://www.sandbase.ai/model/photon-komoot/geocode
