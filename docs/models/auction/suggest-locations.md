# Auction.com Suggest Locations API: pricing, parameters and code examples

`auction/suggest-locations` · data API · Auction.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/auction-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=auction%2Fsuggest-locations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolving a user's place name to the state/city/county/ZIP values search_listings expects, or finding the listing behind a street address.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=auction%2Fsuggest-locations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=auction%2Fsuggest-locations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "auction/suggest-locations", "query": "Atlanta"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('auction/suggest-locations', {'query': 'Atlanta'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("auction/suggest-locations", {
  "query": "Atlanta"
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
	result, err := c.Run(ctx, "auction/suggest-locations", sandbase.Params{
		"query": "Atlanta",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/auction/suggest-locations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Query.  |

## Details

This API returns geographic location suggestions and address matches based on a partial search text. It requires a single `query` string parameter containing a place name, ZIP code, or street address. Responses provide structured geographic details, coordinates, geographic URNs, and listing IDs when a match resolves to a specific property.

### Use cases

- Powering search bar autocomplete for cities, counties, states, and ZIP codes.
- Normalizing user search terms into structured geographic boundaries for [auction/search-listings](search-listings.md).
- Looking up the listing ID and URL for a specific street address.
- Retrieving latitude and longitude coordinates to center a map view around a searched location.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/auction/suggest-locations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Atlanta"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 38,
  "country": "US",
  "observed_at_ms": 1798474165434,
  "query": "Atlanta",
  "suggestions": [
    {
      "city": "Atlanta",
      "coordinates": {
        "lat": 33.7489954,
        "lon": -84.3879824
      },
      "county": "Dekalb",
      "listing_id": null,
      "state": "GA",
      "type": "city",
      "url": null,
      "urn": "adc:geoid:4005706",
      "value": "Atlanta, GA",
      "zip": null
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of suggestions returned for the search query. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the query was evaluated. |
| `suggestions[].value` | Formatted display text for the location suggestion. |
| `suggestions[].type` | Geographic level of the match, such as city, county, ZIP, or address. |
| `suggestions[].urn` | Auction.com internal geographic Uniform Resource Name identifier. |
| `suggestions[].coordinates.lat` | Latitude of the geographic center point in decimal degrees. |
| `suggestions[].coordinates.lon` | Longitude of the geographic center point in decimal degrees. |
| `suggestions[].county` | County name for the suggested location. |
| `suggestions[].listing_id` | Unique property listing identifier if the suggestion is a street address, otherwise null. |

### Notes

- The `query` parameter accepts partial text, full place names, 5-digit ZIP codes, or complete street addresses.
- When a suggestion is a specific address hit, `listing_id` can be passed to [auction/get-listing](get-listing.md).
- Non-address location hits return `null` for both `listing_id` and `url`.
- Data comes from Auction.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/auction/suggest-locations.json`](../../../catalog/models/auction/suggest-locations.json) · Store page: https://www.sandbase.ai/model/auction/suggest-locations
