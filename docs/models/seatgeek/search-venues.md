# SeatGeek Search Venues API: pricing, parameters and code examples

`seatgeek/search-venues` · data API · SeatGeek · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/seatgeek.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=seatgeek%2Fsearch-venues#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find a venue id by name or list venues in a city before listing events at a venue.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=seatgeek%2Fsearch-venues#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=seatgeek%2Fsearch-venues#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "seatgeek/search-venues", "query": "Yankee Stadium"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('seatgeek/search-venues', {'query': 'Yankee Stadium'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("seatgeek/search-venues", {
  "query": "Yankee Stadium"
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
	result, err := c.Run(ctx, "seatgeek/search-venues", sandbase.Params{
		"query": "Yankee Stadium",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/seatgeek/search-venues` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | City name, e.g. chicago.  |
| `page` | number |  | 1-based page; use next_page from the previous call.  |
| `query` | string |  | Free-text venue name.  |
| `state` | string |  | Two-letter state/province code, e.g. IL; only meaningful with city. Pattern: ^[A-Za-z]{2}$.  |
| `per_page` | number |  | Results per page; the API caps at 100.  |

## Details

The SeatGeek Search Venues API searches for event venues and returns matching records with their IDs, geographic coordinates, physical addresses, capacity, and counts of upcoming events. Queries can be filtered using a free-text name search or filtered geographically by city and a two-letter state code. Results support pagination using page numbers and result counts per page.

### Use cases

- Look up a venue ID by name to query its upcoming events with [seatgeek/search-events](search-events.md).
- List all recognized event venues within a specific city and state.
- Retrieve the seating capacity and exact street address for a known venue.
- Check whether a specific venue currently has scheduled events before retrieving full venue details.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/seatgeek/search-venues" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Yankee Stadium"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | City name, e.g. chicago. |
| `page` | number | No | 1-based page; use next_page from the previous call. |
| `per_page` | number | No | Results per page; the API caps at 100. |
| `query` | string | No | Free-text venue name. |
| `state` | string | No | Two-letter state/province code, e.g. IL; only meaningful with city. Pattern: ^[A-Za-z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "filters": {
    "city": null,
    "query": "Yankee Stadium",
    "state": null
  },
  "next_page": null,
  "observed_at_ms": 1798442668385,
  "page": 1,
  "per_page": 20,
  "returned": 2,
  "source_url": "https://api.seatgeek.com/2/venues?client_id=MTY2MnwxMzgzMzIwMTU4&q=Yankee+Stadium&per_page=20&page=1",
  "total": 2,
  "venues": [
    {
      "address": "1 East 161st Street",
      "capacity": 47309,
      "city": "Bronx",
      "country": "US",
      "display_location": "Bronx, NY",
      "extended_address": "Bronx, NY 10451",
      "has_upcoming_events": true,
      "id": 8,
      "latitude": 40.8296,
      "longitude": -73.9262,
      "name": "Yankee Stadium",
      "num_upcoming_events": 90,
      "postal_code": "10451",
      "slug": "yankee-stadium",
      "state": "NY",
      "timezone": "America/New_York",
      "url": "https://seatgeek.com/venues/yankee-stadium/tickets"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `next_page` | The page number for the next set of results, or null if no further pages exist. |
| `total` | The total number of venues matching the query criteria across all pages. |
| `venues[].id` | The unique integer identifier for the venue, used to query venue details or filter events. |
| `venues[].name` | The official display name of the venue. |
| `venues[].capacity` | The total seating capacity of the venue as an integer, or 0 if unrecorded. |
| `venues[].address` | The street address of the venue. |
| `venues[].display_location` | The city and state of the venue formatted as a single string, such as 'Bronx, NY'. |
| `venues[].timezone` | The IANA time zone identifier where the venue is located, such as 'America/New_York'. |
| `venues[].has_upcoming_events` | A boolean indicating whether the venue currently has one or more events scheduled. |
| `venues[].num_upcoming_events` | The integer count of upcoming scheduled events at the venue. |

### Notes

- Pagination is 1-based; set `per_page` up to a maximum of 100, and pass `next_page` as `page` in subsequent requests.
- The `state` parameter requires a two-letter abbreviation (matching `^[A-Za-z]{2}$`) and is only evaluated when a `city` is also provided.
- Use the returned `venues[].id` with [seatgeek/venue](venue.md) to fetch complete profile details or [seatgeek/search-events](search-events.md) to find tickets at the location.
- Data comes from SeatGeek and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/seatgeek/search-venues.json`](../../../catalog/models/seatgeek/search-venues.json) · Store page: https://www.sandbase.ai/model/seatgeek/search-venues
