# Fresha Professionals Search Professionals API: pricing, parameters and code examples

`fresha/professionals-search-professionals` · data API · Fresha · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fresha.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fresha%2Fprofessionals-search-professionals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find a stylist, therapist or barber near a place; then pass the slug to professional_detail.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fresha%2Fprofessionals-search-professionals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fresha%2Fprofessionals-search-professionals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fresha/professionals-search-professionals", "latitude": 10, "longitude": 10, "query": "haircut"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fresha/professionals-search-professionals', {'latitude': 10, 'longitude': 10, 'query': 'haircut'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fresha/professionals-search-professionals", {
  "latitude": 10,
  "longitude": 10,
  "query": "haircut"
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
	result, err := c.Run(ctx, "fresha/professionals-search-professionals", sandbase.Params{
		"latitude": 10,
		"longitude": 10,
		"query": "haircut",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fresha/professionals-search-professionals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Free text: a treatment or a professional's name.  |
| `cursor` | string |  | next_cursor from the previous page.  |
| `latitude` | number | yes | Search centre latitude (WGS84).  |
| `longitude` | number | yes | Search centre longitude (WGS84).  |
| `page_size` | number |  | Professionals per page, 1-20 (default 20).  |

## Details

This endpoint searches for beauty and wellness professionals near a specified geographic coordinate based on a free-text treatment or name query. It requires WGS84 latitude and longitude values alongside a search term. Results return a paginated list of matching professionals, their associated venues, ratings, and relevant service pricing.

### Use cases

- Find local hair stylists or barbers offering haircuts within a defined coordinate radius.
- Search for a specific therapist or esthetician by name near a customer's location.
- Compare advertised starting prices for specific cosmetic or wellness treatments across local professionals.
- Discover professional profile slugs to retrieve complete profiles via the detail endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fresha/professionals-search-professionals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"latitude": 10, "longitude": 10, "query": "haircut"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from the previous page. |
| `latitude` | number | Yes | Search centre latitude (WGS84). |
| `longitude` | number | Yes | Search centre longitude (WGS84). |
| `page_size` | number | No | Professionals per page, 1-20 (default 20). |
| `query` | string | Yes | Free text: a treatment or a professional's name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 0,
  "default_currency": "NGN",
  "latitude": 10,
  "longitude": 10,
  "next_cursor": null,
  "observed_at_ms": 1798475756818,
  "price_note": "retail_price_formatted is the venue's advertised price (often a 'from' starting price); taxes and fees are not stated by the site.",
  "professionals": [],
  "query": "haircut",
  "search_radius_km": 100,
  "source": "www.fresha.com",
  "taxonomy_match": {
    "id": "tag:haircut"
  },
  "total_count": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of professional records returned in the current response page. |
| `default_currency` | Three-letter currency code applied to service prices in the search area. |
| `next_cursor` | Opaque pagination cursor string used to fetch the next page of results, or null when at the end. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the search results were generated. |
| `price_note` | Explanation of how advertised prices are structured, noting that amounts are starting prices excluding unstated taxes and fees. |
| `search_radius_km` | The geographic search radius applied around the provided coordinates, measured in kilometers. |
| `taxonomy_match.id` | Category tag identifier mapped to the query string by the search taxonomy. |
| `total_count` | Total number of matching professionals found across all available pages. |

### Notes

- Coordinates must be supplied as decimal numbers in WGS84 format, and page size is constrained between 1 and 20 (defaulting to 20).
- Paginate through results by passing the string from `next_cursor` into the `cursor` body parameter of the following request.
- Obtained professional identifiers can be passed to [fresha/professionals-professional-detail](professionals-professional-detail.md) to retrieve full bios, schedules, and complete service menus.
- Data comes from Fresha and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fresha/professionals-search-professionals.json`](../../../catalog/models/fresha/professionals-search-professionals.json) · Store page: https://www.sandbase.ai/model/fresha/professionals-search-professionals
