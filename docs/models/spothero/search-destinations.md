# SpotHero parking Search Destinations API: pricing, parameters and code examples

`spothero/search-destinations` · data API · SpotHero parking · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/spothero-parking.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=spothero%2Fsearch-destinations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Turn a venue name into a SpotHero destination_id and coordinates, then follow it into destination_events (that venue's event parking windows), destination (price ranges) or search_parking (`destination_id`).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=spothero%2Fsearch-destinations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=spothero%2Fsearch-destinations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "spothero/search-destinations", "query": "ORD"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('spothero/search-destinations', {'query': 'ORD'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("spothero/search-destinations", {
  "query": "ORD"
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
	result, err := c.Run(ctx, "spothero/search-destinations", sandbase.Params{
		"query": "ORD",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/spothero/search-destinations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Destinations returned, best match first (default 10).  |
| `query` | string | yes | Venue name or part of it, e.g. 'SoFi Stadium', 'Madison Square Garden', 'Wrigley'.  |

## Details

This endpoint searches SpotHero's directory of named destinations, such as stadiums, arenas, theaters, campuses, and hospitals, by venue name. It accepts a search query string and an optional result limit, returning venue profiles with their destination identifiers, addresses, coordinates, and event capabilities. When no venues match the provided text, the endpoint returns an empty destinations list.

### Use cases

- Resolve a venue name into a destination_id to query parking details via [spothero/destination](destination.md).
- Retrieve geographic coordinates and location details for named venues to center parking map views.
- Verify whether a venue supports event parking or monthly reservations before making availability queries.
- Obtain destination identifiers to pull upcoming parking schedules using [spothero/destination-events](destination-events.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/spothero/search-destinations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "ORD"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Destinations returned, best match first (default 10). |
| `query` | string | Yes | Venue name or part of it, e.g. 'SoFi Stadium', 'Madison Square Garden', 'Wrigley'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "destination_count": 0,
  "destinations": [],
  "observed_at_ms": 1798473140598,
  "query": "ORD",
  "source_url": "https://spothero.com/api/v1/destinations/?title=ORD&page_size=10&include=can_have_events%2Chas_upcoming_events%2Cspothero_city_slug",
  "total_count": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `destination_count` | The number of destination objects returned in the current response. |
| `destinations` | List of matching destination objects, ordered by relevance to the query. |
| `observed_at_ms` | Timestamp in milliseconds since Unix epoch indicating when the search was processed. |
| `query` | The search string submitted in the request. |
| `source_url` | The upstream query URL including query parameters used to fetch the destination records. |
| `total_count` | The total number of destination matches found across the directory. |

### Notes

- Search matches venue names rather than performer or event titles; use [spothero/search-events](search-events.md) when searching by team or artist.
- Results default to a maximum of 10 items unless configured differently using the limit parameter.
- When a query yields no matches, total_count and destination_count return 0 with destinations as an empty list.
- Data comes from SpotHero parking and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/spothero/search-destinations.json`](../../../catalog/models/spothero/search-destinations.json) · Store page: https://www.sandbase.ai/model/spothero/search-destinations
