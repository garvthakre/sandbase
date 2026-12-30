# Hipcamp Autocomplete API: pricing, parameters and code examples

`hipcamp/autocomplete` · data API · Hipcamp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hipcamp.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hipcamp%2Fautocomplete#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Turn a place name into coordinates for search_lands, or find a land or public campground by name.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hipcamp%2Fautocomplete#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hipcamp%2Fautocomplete#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hipcamp/autocomplete", "term": "Yosemite"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hipcamp/autocomplete', {'term': 'Yosemite'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hipcamp/autocomplete", {
  "term": "Yosemite"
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
	result, err := c.Run(ctx, "hipcamp/autocomplete", sandbase.Params{
		"term": "Yosemite",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hipcamp/autocomplete` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `term` | string | yes | Term.  |
| `limit` | number |  | Limit.  |
| `types` | array |  | Listing types to include besides places. Default: all four, as the site sends.  |

## Details

This API returns geographic place suggestions and camping listing matches for a search query. It requires a text search term and optionally accepts a result limit and an array of listing types to filter categories. Each result includes display labels, entity identifiers, coordinates, and direct site URLs.

### Use cases

- Resolve user-entered destination names into latitude and longitude coordinates for location-based camping searches.
- Power real-time search autocomplete dropdowns for cities, national parks, and regions.
- Obtain public campground IDs to look up reservation dates through the public campground availability endpoint.
- Search for specific private camping properties by name to retrieve their masked identifiers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hipcamp/autocomplete" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"term": "Yosemite"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `term` | string | Yes | Term. |
| `types` | array<string> | No | Listing types to include besides places. Default: all four, as the site sends. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 13,
  "observed_at_ms": 1798473166277,
  "results": [
    {
      "id": "region_2",
      "label": "Yosemite, California, United States",
      "latitude": 37.8651011,
      "longitude": -119.5405181,
      "masked_id": null,
      "slug": "yosemite",
      "subtitle": "Region in CA",
      "type": "geo_region",
      "url": "https://www.hipcamp.com/d/united-states/california/yosemite/camping/all"
    }
  ],
  "term": "Yosemite"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of matched results returned in the response. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the search results were generated. |
| `term` | The search term submitted in the request. |
| `results[].id` | Unique identifier for the location or listing, prefixed by entity type. |
| `results[].label` | Full display name of the entity, typically including administrative area and country. |
| `results[].latitude` | Geographic latitude of the location in decimal degrees. |
| `results[].longitude` | Geographic longitude of the location in decimal degrees. |
| `results[].masked_id` | Alphanumeric identifier for private lands, or null for geographic places and public entities. |
| `results[].type` | Category of the result, such as geo_region, geo_city, geo_public_area, park_private, or campground_public. |
| `results[].url` | Direct URL to the destination or listing page on Hipcamp. |

### Notes

- Pass the returned coordinates into [hipcamp/search-lands](search-lands.md) to find bookable campsites around a selected place.
- For public campgrounds (`campground_public`), extract the numeric ID from `results[].id` to query [hipcamp/public-campground-availability](public-campground-availability.md).
- The optional `types` parameter accepts an array of strings to restrict non-place listings, such as filtering only for `campground_public`.
- Data comes from Hipcamp and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hipcamp/autocomplete.json`](../../../catalog/models/hipcamp/autocomplete.json) · Store page: https://www.sandbase.ai/model/hipcamp/autocomplete
