# SeatGeek Venue API: pricing, parameters and code examples

`seatgeek/venue` · data API · SeatGeek · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/seatgeek.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=seatgeek%2Fvenue#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Detail for a venue id from search_venues, search_events or suggest.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=seatgeek%2Fvenue#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=seatgeek%2Fvenue#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "seatgeek/venue", "venue_id": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('seatgeek/venue', {'venue_id': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("seatgeek/venue", {
  "venue_id": 10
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
	result, err := c.Run(ctx, "seatgeek/venue", sandbase.Params{
		"venue_id": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/seatgeek/venue` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `venue_id` | number | yes | Numeric SeatGeek venue id.  |

## Details

This API retrieves detailed metadata for a single venue on SeatGeek, including its street address, geographical coordinates, capacity, timezone, and event availability. It requires a single numeric venue ID as input.

### Use cases

- Display venue location details, seating capacity, and ticket links on an event page.
- Plot venue locations on an interactive map using geographic coordinates.
- Retrieve the venue's local timezone to display accurate local event start times.
- Verify if a venue has scheduled events before querying event listings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/seatgeek/venue" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"venue_id": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `venue_id` | number | Yes | Numeric SeatGeek venue id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "115 Federal Street",
  "capacity": 38753,
  "city": "Pittsburgh",
  "country": "US",
  "display_location": "Pittsburgh, PA",
  "extended_address": "Pittsburgh, PA 15212",
  "has_upcoming_events": true,
  "id": 10,
  "latitude": 40.4472,
  "longitude": -80.0064,
  "name": "PNC Park",
  "num_upcoming_events": 85,
  "observed_at_ms": 1798437945756,
  "postal_code": "15212",
  "slug": "pnc-park",
  "source_url": "https://api.seatgeek.com/2/venues/10?client_id=MTY2MnwxMzgzMzIwMTU4",
  "state": "PA",
  "timezone": "America/New_York",
  "url": "https://seatgeek.com/venues/pnc-park/tickets"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numeric identifier for the venue. |
| `name` | Official name of the venue. |
| `capacity` | Maximum seating or attendee capacity of the venue. |
| `address` | Street address of the venue. |
| `latitude` | Geographic latitude of the venue in decimal degrees. |
| `longitude` | Geographic longitude of the venue in decimal degrees. |
| `timezone` | IANA timezone string for the venue location, such as 'America/New_York'. |
| `has_upcoming_events` | Boolean indicator showing if any upcoming events are currently scheduled at the venue. |
| `num_upcoming_events` | Total count of scheduled upcoming events listed for the venue. |
| `url` | Web URL to the venue's ticket page on SeatGeek. |

### Notes

- The `venue_id` parameter must be a valid numeric identifier; non-existent IDs return a `not_found` error.
- Venue IDs can be retrieved by searching venue names via [seatgeek/search-venues](search-venues.md) or autocomplete queries via [seatgeek/suggest](suggest.md).
- The `observed_at_ms` field is a Unix timestamp recorded in milliseconds.
- Data comes from SeatGeek and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/seatgeek/venue.json`](../../../catalog/models/seatgeek/venue.json) · Store page: https://www.sandbase.ai/model/seatgeek/venue
