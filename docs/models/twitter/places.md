# Twitter Place Search API: pricing, parameters and code examples

`twitter/places` · data API · Twitter · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twitter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twitter%2Fplaces#inspect)

**Price:** variable (reference: $0.0021) · **Modes:** sync

Search Twitter places by name to retrieve matching cities, regions, and landmarks along with their location identifiers and geographic coordinates.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.0021**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Fplaces#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Fplaces#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twitter/places", "query": "Paris"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twitter/places', {'query': 'Paris'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twitter/places", {
  "query": "Paris"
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
	result, err := c.Run(ctx, "twitter/places", sandbase.Params{
		"query": "Paris",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twitter/places` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Place name to search for, e.g. a city, region or landmark.  |

## Details

This API retrieves location metadata from Twitter based on a text query. It returns matching places with their unique place identifiers, full names, location types, country codes, and coordinates. Requests require a single search string representing a city, region, or landmark.

### Use cases

- Resolve place identifiers required for location-filtered tweet searches.
- Retrieve latitude and longitude coordinates for cities and landmarks tagged on Twitter.
- Disambiguate locations sharing identical names across different countries or administrative zones.
- Convert user-entered location text into standardized Twitter place records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twitter/places" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Paris"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Place name to search for, e.g. a city, region or landmark. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "places": [
      {
        "country": "France",
        "countryCode": "FR",
        "fullName": "Paris, France",
        "id": "09f6a7707f18e0b1",
        "latitude": 48.8587725,
        "longitude": 2.3200448684016433,
        "name": "Paris",
        "placeType": "city"
      }
    ]
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `found` | Indicates whether any places matched the search query. |
| `data.places[]` | List of place records matching the search query. |
| `data.places[].id` | Unique identifier for the location on Twitter. |
| `data.places[].name` | Short name of the location. |
| `data.places[].fullName` | Full formatted name of the location, including parent administrative units. |
| `data.places[].placeType` | Category of the place, such as city or admin. |
| `data.places[].country` | Name of the country containing the place. |
| `data.places[].countryCode` | Two-letter country code for the place. |
| `data.places[].latitude` | Latitude coordinate of the place center. |
| `data.places[].longitude` | Longitude coordinate of the place center. |

### Notes

- Requires a single text string in the query parameter.
- The found boolean flag reflects whether any matching locations were returned.
- Responses can return multiple granularity levels for the same name, such as city and administrative area.

### Pricing

Billed at the data source's reported cost for the call, at most $0.0021 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twitter/places.json`](../../../catalog/models/twitter/places.json) · Store page: https://www.sandbase.ai/model/twitter/places
