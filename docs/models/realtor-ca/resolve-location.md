# REALTOR.ca Resolve Location API: pricing, parameters and code examples

`realtor-ca/resolve-location` · data API · REALTOR.ca · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/realtor-ca.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=realtor-ca%2Fresolve-location#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before search_listings when you need the GeoId or the viewport of a city, neighbourhood or region, or to disambiguate a place name.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=realtor-ca%2Fresolve-location#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=realtor-ca%2Fresolve-location#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "realtor-ca/resolve-location", "query": "Toronto, ON"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('realtor-ca/resolve-location', {'query': 'Toronto, ON'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("realtor-ca/resolve-location", {
  "query": "Toronto, ON"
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
	result, err := c.Run(ctx, "realtor-ca/resolve-location", sandbase.Params{
		"query": "Toronto, ON",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/realtor-ca/resolve-location` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Place name as typed on the site.  |

## Details

This API resolves a place name into matching geographic regions defined by REALTOR.ca. It requires a text query string and returns matching locations with their display names, geographic identifiers, coordinates, and map viewports.

### Use cases

- Retrieve the GeoId needed to filter property searches in realtor-ca/search-listings.
- Obtain bounding box coordinates to position a map viewport over a specific neighbourhood or city.
- Disambiguate typed location strings into official REALTOR.ca place names.
- Verify whether a given Canadian municipality or neighbourhood is recognized in the platform's location hierarchy.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/realtor-ca/resolve-location" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Toronto, ON"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Place name as typed on the site. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "areas": [
    {
      "geo_id": "g30_dpz89rm7",
      "lat": 43.6548253,
      "lng": -79.388447,
      "name": "Toronto, ON, Canada",
      "viewport": {
        "lat_max": 43.8554579,
        "lat_min": 43.5842129,
        "lng_max": -79.1161001,
        "lng_min": -79.6392109
      }
    }
  ],
  "count": 1,
  "observed_at_ms": 1798436862346,
  "query": "Toronto, ON"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `areas[]` | List of geographic matches found for the input query. |
| `areas[].geo_id` | Unique geographic identifier string used as a location filter parameter in listing searches. |
| `areas[].lat` | Latitude of the area's central point in decimal degrees. |
| `areas[].lng` | Longitude of the area's central point in decimal degrees. |
| `areas[].name` | Full display name of the matched location, including city, province, and country. |
| `areas[].viewport` | Object containing the bounding coordinate box for mapping the area. |
| `areas[].viewport.lat_max` | Northernmost latitude boundary of the viewport in decimal degrees. |
| `areas[].viewport.lng_min` | Westernmost longitude boundary of the viewport in decimal degrees. |
| `count` | Total number of matching area records returned in the response. |
| `observed_at_ms` | Unix timestamp in milliseconds when the query was processed. |

### Notes

- Pass the retrieved `geo_id` directly into [realtor-ca/search-listings](search-listings.md) to scope searches by location.
- Input strings should match city, region, or neighbourhood names as typed by users (for example, 'Toronto, ON').
- If a queried place name is not recognized, the API returns an empty `areas` array with a `count` of 0.
- Data comes from REALTOR.ca and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/realtor-ca/resolve-location.json`](../../../catalog/models/realtor-ca/resolve-location.json) · Store page: https://www.sandbase.ai/model/realtor-ca/resolve-location
