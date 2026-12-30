# SeatGeek Search Performers API: pricing, parameters and code examples

`seatgeek/search-performers` · data API · SeatGeek · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/seatgeek.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=seatgeek%2Fsearch-performers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a team, artist or show name to a SeatGeek performer id/slug before listing its events.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=seatgeek%2Fsearch-performers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=seatgeek%2Fsearch-performers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "seatgeek/search-performers", "query": "new york yankees"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('seatgeek/search-performers', {'query': 'new york yankees'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("seatgeek/search-performers", {
  "query": "new york yankees"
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
	result, err := c.Run(ctx, "seatgeek/search-performers", sandbase.Params{
		"query": "new york yankees",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/seatgeek/search-performers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; use next_page from the previous call.  |
| `query` | string | yes | Free-text performer name.  |
| `per_page` | number |  | Results per page; the API caps at 100.  |

## Details

This API searches SeatGeek performers—including sports teams, musical artists, and theatrical productions—by free-text query. It returns matching performer records with their IDs, URL slugs, taxonomy classifications, and upcoming event counts. Requests require a search query and accept optional pagination parameters.

### Use cases

- Resolve a user-entered team or artist name to a SeatGeek performer ID and slug.
- Check whether a specific performer currently has scheduled upcoming events.
- Fetch official SeatGeek ticket URLs, images, and short names for display cards.
- Identify a sports team's home venue ID to query venue-specific event listings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/seatgeek/search-performers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "new york yankees"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page; use next_page from the previous call. |
| `per_page` | number | No | Results per page; the API caps at 100. |
| `query` | string | Yes | Free-text performer name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_page": null,
  "observed_at_ms": 1798437932996,
  "page": 1,
  "per_page": 20,
  "performers": [
    {
      "divisions": [
        {
          "display_name": "American League",
          "display_type": "League",
          "short_name": "AL East",
          "slug": "american-league-east",
          "taxonomy_id": 1010100
        }
      ],
      "has_upcoming_events": true,
      "home_venue_id": 8,
      "id": 8,
      "image": "https://seatgeekimages.com/performers-landscape/new-york-yankees-c669dc/8/huge.jpg",
      "name": "New York Yankees",
      "num_upcoming_events": 195,
      "short_name": "Yankees",
      "slug": "new-york-yankees",
      "taxonomies": [
        {
          "id": 1000000,
          "name": "sports",
          "parent_id": null
        }
      ],
      "type": "mlb",
      "url": "https://seatgeek.com/new-york-yankees-tickets"
    }
  ],
  "query": "new york yankees",
  "returned": 1,
  "source_url": "https://api.seatgeek.com/2/performers?client_id=MTY2MnwxMzgzMzIwMTU4&q=new+york+yankees&per_page=20&page=1",
  "total": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `performers[].id` | Unique integer identifier for the performer. |
| `performers[].slug` | URL-friendly string identifier used to query performer and event endpoints. |
| `performers[].name` | Full display name of the artist, team, or show. |
| `performers[].has_upcoming_events` | Boolean indicating whether the performer has any events currently listed. |
| `performers[].num_upcoming_events` | Total count of active upcoming events scheduled for this performer. |
| `performers[].home_venue_id` | Integer identifier for the performer's home venue, or null if not applicable. |
| `performers[].taxonomies[].name` | Name of the hierarchical genre or category classifying the performer. |
| `total` | Total count of performers matching the search query across all pages. |
| `next_page` | 1-based index of the next page of results, or null if no additional pages exist. |

### Notes

- Pagination is 1-based using page and per_page parameters, with per_page capped at 100 results.
- If no matching performers are found, performers returns an empty array, total is 0, and next_page is null.
- Pass the returned performers[].id or performers[].slug into [seatgeek/search-events](search-events.md) or [seatgeek/performer](performer.md) to inspect schedules and detailed bios.
- Data comes from SeatGeek and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/seatgeek/search-performers.json`](../../../catalog/models/seatgeek/search-performers.json) · Store page: https://www.sandbase.ai/model/seatgeek/search-performers
