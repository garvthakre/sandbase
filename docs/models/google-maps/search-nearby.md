# Google Maps Nearby Places Search API: pricing, parameters and code examples

`google-maps/search-nearby` · data API · Google Maps · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/google-maps.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=google-maps%2Fsearch-nearby#inspect)

**Price:** variable (reference: $0.0013) · **Modes:** sync

Search for places around an exact latitude and longitude on Google Maps. Returns up to 20 matching locations with contact details, ratings, categories, and geographic coordinates.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.0013**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=google-maps%2Fsearch-nearby#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=google-maps%2Fsearch-nearby#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "google-maps/search-nearby", "query": "coffee shop", "coordinates": {"latitude": 30.2672, "longitude": -97.7431}}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('google-maps/search-nearby', {'query': 'coffee shop', 'coordinates': {'latitude': 30.2672, 'longitude': -97.7431}})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("google-maps/search-nearby", {
  "query": "coffee shop",
  "coordinates": {
    "latitude": 30.2672,
    "longitude": -97.7431
  }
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
	result, err := c.Run(ctx, "google-maps/search-nearby", sandbase.Params{
		"query": "coffee shop",
		"coordinates": map[string]any{
			"latitude": 30.2672,
			"longitude": -97.7431,
		},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/google-maps/search-nearby` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zoom` | number |  | Google Maps viewport zoom. Lower covers a wider area, higher focuses more tightly around the coordinates. default `13.1`; range 3–21 |
| `limit` | integer |  | Accepted but does not change the page: every call returns one full Google Maps viewport of about 20 places, never trimmed, so nextCursor continues exactly where this response ended. Price is flat per request. default `20`; range 1–20 |
| `query` | string | yes | What you would type in the Google Maps search bar (e.g. coffee shop).  |
| `cursor` | string |  | Opaque cursor from a previous response's nextCursor. Pass it back to get the next page of places.  |
| `language` | string |  | Two-letter language code for the results (e.g. en). default `"en"` |
| `coordinates` | object | yes | The exact map centre to search around. Use maps.search instead if you only have a place name.  |

## Details

Search for businesses and points of interest near specific geographic coordinates on Google Maps. Each request requires a text query along with latitude and longitude values to position the map viewport. The response returns matching locations with contact details, ratings, and a cursor for subsequent result pages.

### Use cases

- Locate coffee shops or restaurants within walking distance of user coordinates.
- Collect business listings, phone numbers, and websites around a specific property address.
- Compare average ratings and review counts for competitors across a target neighborhood.
- Display nearby amenities for real estate listings based on geographic coordinates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/google-maps/search-nearby" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"limit": 20, "query": "coffee shop", "coordinates": {"latitude": 30.2672, "longitude": -97.7431}}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | What you would type in the Google Maps search bar (e.g. coffee shop). |
| `coordinates` | object | Yes | The exact map centre to search around. Use maps.search instead if you only have a place name. |
| `zoom` | number | No | Google Maps viewport zoom. Lower covers a wider area, higher focuses more tightly around the coordinates. |
| `limit` | integer | No | Accepted but does not change the page: every call returns one full Google Maps viewport of about 20 places, never trimmed, so nextCursor continues exactly where this response ended. Price is flat per request. |
| `cursor` | string | No | Opaque cursor from a previous response's nextCursor. Pass it back to get the next page of places. |
| `language` | string | No | Two-letter language code for the results (e.g. en). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "items": [
      {
        "address": "1004 W 11th St, Austin, TX 78703",
        "categories": [
          "Coffee shop"
        ],
        "category": "Coffee shop",
        "cid": "7425627521026943532",
        "image": "https://lh3.googleusercontent.com/grass-cs/AL4_8WhqY9f0okPZMgaY4LygcDUqDTBU115ZDC7CCtL85ckqijfrSbFFNu6j3NYzrJysn27xfiNJ15b9coO8oloxaV_6SsExsDcTJXwdCzkOsxfjMH...",
        "latitude": 30.276197399999997,
        "longitude": -97.75219489999999,
        "name": "The Watershed",
        "phone": "(512) 348-8803",
        "placeId": "ChIJr_uzodS1RIYRLOosQeMgDWc",
        "rank": 1,
        "rating": 4.9,
        "reviewCount": 57,
        "url": "https://www.google.com/maps/place/?q=place_id:ChIJr_uzodS1RIYRLOosQeMgDWc",
        "website": "https://www.thewatershedatx.com/"
      }
    ],
    "nextCursor": "cur_pLx--iL55-yDEoxYQakuBQ"
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data.items[].name` | The business or location name. |
| `data.items[].address` | The formatted street address of the place. |
| `data.items[].category` | The primary business category assigned on Google Maps. |
| `data.items[].categories[]` | Category tags assigned to the location. |
| `data.items[].placeId` | The unique Google Maps identifier for the location. |
| `data.items[].rating` | The average user review score on a five-point scale. |
| `data.items[].reviewCount` | The total number of user reviews submitted for the location. |
| `data.items[].latitude` | The geographic latitude coordinate of the place. |
| `data.items[].longitude` | The geographic longitude coordinate of the place. |
| `data.nextCursor` | An opaque token passed back into the cursor parameter to fetch the next page of places. |

### Notes

- Provide latitude and longitude values in the coordinates object to set the center point of the search.
- Each call returns a viewport of up to 20 places regardless of the limit parameter setting.
- Pass the returned nextCursor string into the cursor parameter to retrieve the next page of results.
- Set the zoom parameter between 3 and 21 to broaden or tighten the geographic search area.

### Pricing

Billed at the data source's reported cost for the call, at most $0.0013 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/google-maps/search-nearby.json`](../../../catalog/models/google-maps/search-nearby.json) · Store page: https://www.sandbase.ai/model/google-maps/search-nearby
