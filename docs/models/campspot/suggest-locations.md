# Campspot Suggest Locations API: pricing, parameters and code examples

`campspot/suggest-locations` · data API · Campspot · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/campspot.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=campspot%2Fsuggest-locations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Turn free text ('Austin', 'Yellowstone', a park name) into coordinates or a park_id before search_parks or get_park.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=campspot%2Fsuggest-locations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=campspot%2Fsuggest-locations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "campspot/suggest-locations", "query": "yellowstone"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('campspot/suggest-locations', {'query': 'yellowstone'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("campspot/suggest-locations", {
  "query": "yellowstone"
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
	result, err := c.Run(ctx, "campspot/suggest-locations", sandbase.Params{
		"query": "yellowstone",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/campspot/suggest-locations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Place or park name fragment, as typed into the site's search box.  |
| `resolve_coordinates` | boolean |  | When true, each place suggestion is resolved to latitude/longitude with one extra request per place (at most 10). Park suggestions always carry coordinates.  |

## Details

The Campspot Suggest Locations API returns autocomplete suggestions for geographical places and campground parks based on a search string. It requires a text query fragment and an optional boolean flag to resolve latitude and longitude for place results.

### Use cases

- Power an autocomplete search bar for camping destinations and specific park names.
- Resolve user-entered place names into coordinates for downstream map rendering.
- Look up park IDs to fetch detailed campsite profiles with the [campspot/get-park](get-park.md) API.
- Standardize freeform text input into recognized location metadata prior to running campground searches.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/campspot/suggest-locations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "yellowstone"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Place or park name fragment, as typed into the site's search box. |
| `resolve_coordinates` | boolean | No | When true, each place suggestion is resolved to latitude/longitude with one extra request per place (at most 10). Park suggestions always carry coordinates. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 6,
  "observed_at_ms": 1798473194158,
  "query": "yellowstone",
  "suggestions": [
    {
      "aggregator_slug": null,
      "kind": "place",
      "latitude": null,
      "location_metadata_id": "dXJuOm1ieHBsYzpGZHFJN0E",
      "longitude": null,
      "name": "Yellowstone National Park, Wyoming",
      "park_id": null,
      "park_location": null,
      "park_url": null
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of suggestion results returned in the response. |
| `observed_at_ms` | Timestamp indicating when the suggestion data was generated, represented in epoch milliseconds. |
| `query` | The exact search string submitted in the request. |
| `suggestions[].kind` | Classification of the suggestion, indicating whether the entry is a 'place' or a specific campground park. |
| `suggestions[].name` | Display name of the place or park, typically including region or state information. |
| `suggestions[].location_metadata_id` | Opaque identifier string representing the place, present on 'place' results and used to resolve coordinates. |
| `suggestions[].latitude` | Geographic latitude in decimal degrees, populated automatically for parks or when resolve_coordinates is enabled. |
| `suggestions[].longitude` | Geographic longitude in decimal degrees, populated automatically for parks or when resolve_coordinates is enabled. |
| `suggestions[].park_id` | Unique integer or string identifier for the campground, populated only when kind represents a park. |

### Notes

- Setting resolve_coordinates to true triggers individual geocoding lookups for place entries, resolving up to a maximum of 10 places per request.
- Park suggestions always include latitude and longitude coordinates directly, regardless of the resolve_coordinates parameter value.
- Instead of pre-resolving coordinates via this endpoint, the raw search text can also be passed directly to the location parameter in [campspot/search-parks](search-parks.md).
- Data comes from Campspot and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/campspot/suggest-locations.json`](../../../catalog/models/campspot/suggest-locations.json) · Store page: https://www.sandbase.ai/model/campspot/suggest-locations
