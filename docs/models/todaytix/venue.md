# TodayTix Venue API: pricing, parameters and code examples

`todaytix/venue` · data API · TodayTix · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/todaytix.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=todaytix%2Fvenue#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Where a show plays: pass venue.slug from a show card, or a todaytix.com venue URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=todaytix%2Fvenue#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=todaytix%2Fvenue#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "todaytix/venue", "venue_slug": "stephen-sondheim-theatre"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('todaytix/venue', {'venue_slug': 'stephen-sondheim-theatre'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("todaytix/venue", {
  "venue_slug": "stephen-sondheim-theatre"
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
	result, err := c.Run(ctx, "todaytix/venue", sandbase.Params{
		"venue_slug": "stephen-sondheim-theatre",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/todaytix/venue` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A todaytix.com venue page URL, https://www.todaytix.com/{region}/venues/{slug}, instead of venue_slug.  |
| `venue_slug` | string |  | Venue slug, e.g. `stephen-sondheim-theatre` (venue.slug from search_shows/show, or the last segment of /{region}/venues/{slug}). Exactly one of venue_slug or url. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |
| `location_id` | number |  | TodayTix city id the venue is listed under (defaults to 1, New York; London venues need 2, etc.). Used for the region prefix of `url` and the site's `location` parameter.  |

## Details

The TodayTix Venue API returns venue details including physical address, geographic coordinates, seating capacity, accessibility accommodations, transit directions, and seating chart images. It requires either a venue slug or a full TodayTix venue page URL, with an optional location ID to specify the target metropolitan market.

### Use cases

- Displaying venue address, map coordinates, and neighborhood information on an event page.
- Checking wheelchair accessibility and assistive listening options for attendees prior to ticket selection.
- Rendering seating chart diagrams to help users understand theater layout and section divisions.
- Providing nearby subway and public transit recommendations for event directions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/todaytix/venue" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"venue_slug": "stephen-sondheim-theatre"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `location_id` | number | No | TodayTix city id the venue is listed under (defaults to 1, New York; London venues need 2, etc.). Used for the region prefix of `url` and the site's `location` parameter. |
| `url` | string | No | A todaytix.com venue page URL, https://www.todaytix.com/{region}/venues/{slug}, instead of venue_slug. |
| `venue_slug` | string | No | Venue slug, e.g. `stephen-sondheim-theatre` (venue.slug from search_shows/show, or the last segment of /{region}/venues/{slug}). Exactly one of venue_slug or url. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "accessibility": "Wheelchair and transfer seating on Orchestra and Mezzanine levels via elevator, accessible restrooms, assisted listening devices, audio described/captioned p...",
  "address": {
    "city": "New York",
    "country": "USA",
    "country_code": "US",
    "postal_code": "10036",
    "state": "NY",
    "street1": "124 West 43rd Street (between Broadway and 6th Avenue)",
    "street2": null
  },
  "area": "Broadway",
  "capacity": 1055,
  "description": "The Stephen Sondheim Theatre is a treasured gem within the heart of New York City. Located in the bustling Times Square district, it stands proudly, retainin...",
  "entry_id": "46aG38M4JcTJTW5VNmTkew",
  "id": "8390",
  "image_urls": [
    "https://images.ctfassets.net/6pezt69ih962/7KS6LAFNM66YajjCJ5bBhR/3f7987c931ae12861cd824ef0b816d02/Stephen-Sondheim-theatre.jpg"
  ],
  "latitude": 40.75584,
  "location": {
    "id": 1,
    "name": "New York"
  },
  "longitude": -73.9848,
  "name": "Stephen Sondheim Theatre",
  "nearest_public_transport": "42nd Street - Bryant Park",
  "observed_at_ms": 1798476559689,
  "seat_plan_urls": [
    "https://images.ctfassets.net/6pezt69ih962/6B85YbofGR5cZHckQNelcE/1930cc82a09e91af1ce49a3fcf9f7f50/Image_17-06-2024_at_17.32.jpeg"
  ],
  "short_description": "The Stephen Sondheim Theatre is a cherished historical venue in Times Square, known for its Broadway classics and art nouveau architecture.",
  "slug": "stephen-sondheim-theatre",
  "source_url": "https://content-service.todaytix.com/api/v3/venues/stephen-sondheim-theatre?includeAllFields=true&location=1",
  "transit_links": "B, D, F & M trains",
  "type": "Theatre",
  "url": "https://www.todaytix.com/nyc/venues/stephen-sondheim-theatre"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The official display name of the venue. |
| `capacity` | Total seating capacity of the venue as an integer. |
| `address.street1` | Primary street address of the venue, including any cross-street notes. |
| `latitude` | Geographic latitude of the venue in decimal degrees. |
| `longitude` | Geographic longitude of the venue in decimal degrees. |
| `accessibility` | Text description of wheelchair access, elevator availability, restrooms, and assistive listening devices. |
| `nearest_public_transport` | Name of the closest public transit station or stop. |
| `transit_links` | Specific train, subway, or bus routes serving the nearest transit stop. |
| `seat_plan_urls[]` | Direct URLs to seating chart diagrams for the venue. |
| `location.id` | TodayTix city identifier corresponding to the venue's market. |

### Notes

- Requests require exactly one of `venue_slug` or `url`; venue slugs can be obtained from [todaytix/search-shows](search-shows.md) or [todaytix/show](show.md).
- The `location_id` parameter defaults to 1 (New York); specify alternative city IDs from [todaytix/locations](locations.md) (such as 2 for London) when querying venues outside New York.
- When using `venue_slug`, the value must match the kebab-case pattern `^[a-z0-9]+(-[a-z0-9]+)*$`.
- Data comes from TodayTix and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/todaytix/venue.json`](../../../catalog/models/todaytix/venue.json) · Store page: https://www.sandbase.ai/model/todaytix/venue
