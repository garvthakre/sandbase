# SpotHero parking Search Events API: pricing, parameters and code examples

`spothero/search-events` · data API · SpotHero parking · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/spothero-parking.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=spothero%2Fsearch-events#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Turn a team, artist or event title into destination coordinates and an event parking window for search_parking.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=spothero%2Fsearch-events#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=spothero%2Fsearch-events#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "spothero/search-events", "query": "ORD"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('spothero/search-events', {'query': 'ORD'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("spothero/search-events", {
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
	result, err := c.Run(ctx, "spothero/search-events", sandbase.Params{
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

Same call via the path form: `POST /v1/api/spothero/search-events` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Default 10.  |
| `query` | string | yes | Query.  |

## Details

This API searches for upcoming events that have parking inventory on SpotHero by matching terms against event titles and performer names. It requires a text query string and accepts an optional result limit. Each result includes the event identifier, schedule, venue coordinates, and recommended parking window.

### Use cases

- Find destination coordinates and parking reservation windows for an upcoming concert tour date.
- Convert a sports team name into scheduled games with available parking.
- Populate search autocomplete suggestions for live entertainment and sporting events.
- Extract event start times and venue locations to feed into parking availability searches.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/spothero/search-events" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "ORD"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Default 10. |
| `query` | string | Yes | Query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "events": [
    {
      "city": "Denver",
      "destination_id": "73628",
      "destination_title": "Colorado Symphony",
      "ends": "2027-01-08T22:00:00-07:00",
      "event_id": "1363748",
      "latitude": 39.7453479,
      "longitude": -104.9980736,
      "parking_window": {
        "ends": "2027-01-08T23:00:00-07:00",
        "starts": "2027-01-08T18:00:00-07:00"
      },
      "search_url": "https://spothero.com/search?kind=event&id=1363748",
      "seo_url": "colorado-symphony-orchestra-presents-harry-potter-and-order-of-the-phoenix-in-concert-01-08-2027",
      "starts": "2027-01-08T19:00:00-07:00",
      "time_zone": "America/Denver",
      "title": "Colorado Symphony Orchestra presents Harry Potter and Order of the Phoenix in Concert"
    }
  ],
  "observed_at_ms": 1798473142487,
  "query": "ORD",
  "result_count": 10,
  "source_url": "https://api.spothero.com/v2/events/search?search_query=ORD&limit=10"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `events[]` | List of upcoming events matching the search query. |
| `events[].event_id` | Unique string identifier for the event. |
| `events[].title` | Title of the event or performance. |
| `events[].destination_id` | Unique identifier of the venue or destination associated with the event. |
| `events[].destination_title` | Name of the venue or destination hosting the event. |
| `events[].starts` | Event start time formatted as an ISO 8601 string with local timezone offset. |
| `events[].parking_window.starts` | Start of the recommended parking reservation window formatted as an ISO 8601 string with offset. |
| `events[].parking_window.ends` | End of the recommended parking reservation window formatted as an ISO 8601 string with offset. |
| `events[].latitude` | Geographic latitude of the event destination in decimal degrees. |
| `events[].longitude` | Geographic longitude of the event destination in decimal degrees. |

### Notes

- Queries match against event titles and performers, not venue names; to find events by venue, resolve the venue with [spothero/search-destinations](search-destinations.md) and query [spothero/destination-events](destination-events.md).
- The coordinates and parking window times can be passed directly to [spothero/search-parking](search-parking.md) to retrieve parking rates.
- When no events match the search query, the API returns an empty `events` array.
- The `limit` parameter sets the maximum number of results returned and defaults to 10.
- Data comes from SpotHero parking and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/spothero/search-events.json`](../../../catalog/models/spothero/search-events.json) · Store page: https://www.sandbase.ai/model/spothero/search-events
