# SeatGeek Performer API: pricing, parameters and code examples

`seatgeek/performer` · data API · SeatGeek · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/seatgeek.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=seatgeek%2Fperformer#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Detail for a performer id or slug from search_performers, search_events or suggest.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=seatgeek%2Fperformer#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=seatgeek%2Fperformer#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "seatgeek/performer", "performer_id": 8}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('seatgeek/performer', {'performer_id': 8})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("seatgeek/performer", {
  "performer_id": 8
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
	result, err := c.Run(ctx, "seatgeek/performer", sandbase.Params{
		"performer_id": 8,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/seatgeek/performer` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string |  | Performer URL slug, e.g. new-york-yankees. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |
| `performer_id` | number |  | Numeric SeatGeek performer id. Exactly one of performer_id or slug.  |

## Details

This API retrieves metadata for a single SeatGeek performer using either a numeric identifier or a URL slug. It returns profile details such as name, league and division affiliations, taxonomies, upcoming event counts, and related venue identifiers. You must provide exactly one parameter: either performer_id or slug.

### Use cases

- Display profile headers, logos, and ticket purchase links for a sports team or music artist.
- Check whether a performer has scheduled upcoming shows before rendering ticket widgets.
- Resolve a performer's home venue ID to fetch stadium details with [seatgeek/venue](venue.md).
- Inspect performer taxonomies to categorize artists into genres or sports into leagues.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/seatgeek/performer" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"performer_id": 8}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `performer_id` | number | No | Numeric SeatGeek performer id. Exactly one of performer_id or slug. |
| `slug` | string | No | Performer URL slug, e.g. new-york-yankees. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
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
  "observed_at_ms": 1798442659395,
  "short_name": "Yankees",
  "slug": "new-york-yankees",
  "source_url": "https://api.seatgeek.com/2/performers/8?client_id=MTY2MnwxMzgzMzIwMTU4",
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
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numeric identifier for the SeatGeek performer. |
| `name` | Full display name of the performer. |
| `slug` | URL-friendly string identifier for the performer. |
| `has_upcoming_events` | Boolean flag indicating whether the performer currently has active upcoming events listed. |
| `num_upcoming_events` | Total count of scheduled upcoming events for this performer. |
| `home_venue_id` | Numeric identifier for the performer's primary home venue, or null if not applicable. |
| `image` | HTTPS URL pointing to the primary landscape photo or logo for the performer. |
| `divisions[].display_name` | Human-readable label for the league, conference, or division grouping. |
| `taxonomies[].name` | Category or subcategory label describing the performer type, such as 'sports' or 'baseball'. |
| `url` | Canonical SeatGeek web page URL for browsing tickets for this performer. |

### Notes

- Requests require exactly one identifier: pass either 'performer_id' as an integer or 'slug' as a hyphen-delimited lowercase string.
- If the provided performer ID or slug does not exist, the endpoint returns a not_found error.
- You can discover valid IDs and slugs using [seatgeek/search-performers](search-performers.md) or [seatgeek/suggest](suggest.md).
- Data comes from SeatGeek and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/seatgeek/performer.json`](../../../catalog/models/seatgeek/performer.json) · Store page: https://www.sandbase.ai/model/seatgeek/performer
