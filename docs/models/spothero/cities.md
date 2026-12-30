# SpotHero parking Cities API: pricing, parameters and code examples

`spothero/cities` · data API · SpotHero parking · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/spothero-parking.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=spothero%2Fcities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Check whether SpotHero covers a city and get a starting coordinate for search_parking or search_monthly_parking.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=spothero%2Fcities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=spothero%2Fcities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "spothero/cities"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('spothero/cities', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("spothero/cities", {});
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
	result, err := c.Run(ctx, "spothero/cities", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/spothero/cities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `query` | string |  | Query.  |
| `latitude` | number |  | Latitude.  |
| `longitude` | number |  | Longitude.  |

## Details

Returns the list of approximately 150 cities across the United States and Canada supported by SpotHero, along with their coordinates, identifiers, and parking page URLs. Requests accept optional filtering parameters such as a text query, or latitude and longitude to sort results by geographic proximity. If no parameters are passed, the API returns the complete list of supported cities.

### Use cases

- Verify whether SpotHero supports parking reservations in a specific metropolitan area.
- Obtain center-point geographic coordinates for a city to initialize parking searches.
- Find the nearest supported parking market based on a user's current GPS coordinates.
- Populate city selector menus or search autocompletes in travel applications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/spothero/cities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `latitude` | number | No | Latitude. |
| `limit` | number | No | Limit. |
| `longitude` | number | No | Longitude. |
| `query` | string | No | Query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cities": [
    {
      "city_id": 1,
      "country": "US",
      "latitude": 41.8839288418,
      "longitude": -87.6309569143,
      "name": "Chicago",
      "slug": "chicago",
      "url": "https://spothero.com/city/chicago-parking"
    }
  ],
  "city_count": 148,
  "near": null,
  "observed_at_ms": 1798473138303,
  "query": null,
  "source_url": "https://spothero.com/api/v1/cities/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `cities[].city_id` | Unique integer identifier for the city. |
| `cities[].country` | Two-letter country code where the city is located (e.g., US). |
| `cities[].latitude` | Geographic latitude of the city center in decimal degrees. |
| `cities[].longitude` | Geographic longitude of the city center in decimal degrees. |
| `cities[].name` | Common name of the city. |
| `cities[].slug` | URL-safe slug used to identify the city in web paths. |
| `cities[].url` | Full URL to the SpotHero parking landing page for the city. |
| `city_count` | Total number of cities included in the response. |

### Notes

- Providing both `latitude` and `longitude` orders the results by distance from those coordinates and defaults to a `limit` of 5.
- The `query` parameter performs a substring search against city names.
- City coordinates from this response can be passed directly into [spothero/search-parking](search-parking.md) or [spothero/search-monthly-parking](search-monthly-parking.md).
- Data comes from SpotHero parking and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/spothero/cities.json`](../../../catalog/models/spothero/cities.json) · Store page: https://www.sandbase.ai/model/spothero/cities
