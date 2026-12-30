# SeatGeek Suggest API: pricing, parameters and code examples

`seatgeek/suggest` · data API · SeatGeek · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/seatgeek.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=seatgeek%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Quickly resolve a partial name to SeatGeek ids across events, performers and venues in one call.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=seatgeek%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=seatgeek%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "seatgeek/suggest", "query": "new york yankees"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('seatgeek/suggest', {'query': 'new york yankees'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("seatgeek/suggest", {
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
	result, err := c.Run(ctx, "seatgeek/suggest", sandbase.Params{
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

Same call via the path form: `POST /v1/api/seatgeek/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum suggestions per type.  |
| `query` | string | yes | Partial or full name.  |

## Details

This API returns autocomplete suggestions across events, performers, and venues based on a partial search query. It provides separate categorized lists along with an aggregated list of top results. The endpoint requires a `query` string and accepts an optional `limit` parameter per entity type.

### Use cases

- Powering a real-time typeahead dropdown in search bars for live sports, concerts, and theater.
- Resolving partial artist, team, or venue names to their unique SeatGeek IDs in a single request.
- Linking users directly to SeatGeek ticket pages using pre-generated URLs.
- Disambiguating whether a user query refers to a specific performer, an upcoming matchup, or a venue.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/seatgeek/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "new york yankees"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum suggestions per type. |
| `query` | string | Yes | Partial or full name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "events": [
    {
      "datetime_local": "2027-03-25T13:35:00",
      "datetime_utc": "2027-03-25T17:35:00",
      "id": 18383561,
      "title": "Toronto Blue Jays at New York Yankees",
      "type": "mlb",
      "url": "https://seatgeek.com/new-york-yankees-tickets/3-25-2027-bronx-new-york-yankee-stadium/mlb/18383561",
      "venue_location": "Bronx, NY",
      "venue_name": "Yankee Stadium"
    }
  ],
  "observed_at_ms": 1798437945321,
  "performers": [
    {
      "id": 8,
      "name": "New York Yankees",
      "type": "mlb",
      "url": "https://seatgeek.com/new-york-yankees-tickets"
    }
  ],
  "query": "new york yankees",
  "source_url": "https://api.seatgeek.com/2/autosuggest?client_id=MTY2MnwxMzgzMzIwMTU4&q=new+york+yankees&limit=5&types=event&types=performer&types=venue",
  "top_results": [
    {
      "id": 8,
      "name": "New York Yankees",
      "type": "performer",
      "url": "https://seatgeek.com/new-york-yankees-tickets"
    }
  ],
  "venues": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `top_results[].id` | Unique SeatGeek identifier for the suggested entity. |
| `top_results[].type` | Type of suggestion entity, such as 'performer', 'event', or 'venue'. |
| `events[].id` | Unique numeric identifier for the event. |
| `events[].datetime_local` | Event start date and time in the local venue's timezone (ISO 8601 string). |
| `events[].datetime_utc` | Event start date and time in UTC (ISO 8601 string). |
| `events[].venue_name` | Name of the venue hosting the event. |
| `performers[].id` | Unique numeric identifier for the performer or team. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the response was observed. |

### Notes

- The API is rate-limited upstream to 25 requests per 10 seconds.
- The `limit` parameter sets the maximum number of suggestions returned per entity type, not the total across all categories.
- Categories with no matches return an empty list, such as `venues: []` when no venue matches the query.
- Returned IDs can be passed into [seatgeek/event](event.md), [seatgeek/performer](performer.md), or [seatgeek/venue](venue.md) to fetch full entity details.
- Data comes from SeatGeek and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/seatgeek/suggest.json`](../../../catalog/models/seatgeek/suggest.json) · Store page: https://www.sandbase.ai/model/seatgeek/suggest
