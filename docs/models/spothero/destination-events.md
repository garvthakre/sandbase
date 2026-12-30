# SpotHero parking Destination Events API: pricing, parameters and code examples

`spothero/destination-events` · data API · SpotHero parking · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/spothero-parking.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=spothero%2Fdestination-events#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find event dates and SpotHero's event parking windows at a venue before pricing with search_parking.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=spothero%2Fdestination-events#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=spothero%2Fdestination-events#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "spothero/destination-events", "destination_id": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('spothero/destination-events', {'destination_id': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("spothero/destination-events", {
  "destination_id": 10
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
	result, err := c.Run(ctx, "spothero/destination-events", sandbase.Params{
		"destination_id": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/spothero/destination-events` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `starts` | string |  | Only events starting at or after this UTC date/time (default now). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}(:[0-9]{2})?)?$.  |
| `page_size` | number |  | Page size.  |
| `destination_id` | number | yes | SpotHero destination id (e.g. 2 United Center, 583 O'Hare); from `destination_id` fields of events, airports or a pasted `/search?kind=destination&id=` URL.  |

## Details

This API returns upcoming events and associated parking details for a specific venue or location. It requires a numerical SpotHero destination ID and accepts optional parameters for pagination and a starting UTC timestamp.

### Use cases

- Identify upcoming venue event dates and parking windows before checking rates with spothero/search-parking.
- Display an event schedule alongside parking availability for a specific theater or arena.
- Retrieve direct parking search URLs for specific upcoming performances or games.
- Verify venue time zones and resolve destination titles using a destination ID.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/spothero/destination-events" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"destination_id": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `destination_id` | number | Yes | SpotHero destination id (e.g. 2 United Center, 583 O'Hare); from `destination_id` fields of events, airports or a pasted `/search?kind=destination&id=` URL. |
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |
| `starts` | string | No | Only events starting at or after this UTC date/time (default now). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}(:[0-9]{2})?)?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "destination_id": 10,
  "destination_title": "Second City",
  "event_count": 0,
  "events": [],
  "next_page": null,
  "observed_at_ms": 1798473138902,
  "page": 1,
  "page_size": 25,
  "source_url": "https://spothero.com/api/v1/events/?destination_id=10&page_size=25&starts=2026-12-28T15%3A52%3A18%2B00%3A00&include=search_url",
  "starts": "2026-12-28T15:52:18",
  "time_zone": "America/Chicago",
  "total_count": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `destination_id` | Numerical identifier for the destination venue. |
| `destination_title` | Display name of the destination venue. |
| `event_count` | Number of events returned in the current page. |
| `events` | List of scheduled event objects associated with the destination. |
| `next_page` | Page number for the subsequent set of results, or null if on the last page. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the response data was captured. |
| `page` | Current page number of the paginated results. |
| `page_size` | Number of results requested per page. |
| `starts` | UTC datetime string used as the lower bound for event start times. |
| `time_zone` | IANA time zone string for the destination venue location. |

### Notes

- Filter events starting on or after a specific time using the `starts` parameter in `YYYY-MM-DD` or `YYYY-MM-DDTHH:MM:SS` format (defaults to current UTC time).
- Pagination returns 25 items by default and supports a `page_size` up to 150; `next_page` is null when no additional events remain.
- If a valid destination currently has no scheduled events, `events` returns an empty array with `total_count` set to 0.
- Destination IDs can be located using [spothero/search-destinations](search-destinations.md) or [spothero/destination](destination.md).
- Data comes from SpotHero parking and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/spothero/destination-events.json`](../../../catalog/models/spothero/destination-events.json) · Store page: https://www.sandbase.ai/model/spothero/destination-events
