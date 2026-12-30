# Cito Valorant Events API: pricing, parameters and code examples

`cito/valorant-events` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fvalorant-events#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List Valorant events and tournaments with their ids, dates and prize pool, for valorant/event-matches.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fvalorant-events#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fvalorant-events#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/valorant-events"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/valorant-events', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/valorant-events", {});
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
	result, err := c.Run(ctx, "cito/valorant-events", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/valorant-events` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return, 1 to 100.  |
| `offset` | number |  | Rows to skip, for the next page.  |
| `status` | string |  | Keep events in this state.  |

## Details

This API returns a list of professional Valorant tournaments and competitive events along with their schedules, locations, and prize pools. It accepts optional filter parameters for event status alongside offset and limit controls. You can use the returned event IDs to query detailed match lists for individual tournaments.

### Use cases

- Retrieve event IDs to query tournament brackets in cito/valorant-event-matches.
- Display ongoing and upcoming Valorant tournament schedules in an esports tracker.
- Catalog prize pool distribution and host country locations across competitive events.
- Track active tournament series names and event status updates over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/valorant-events" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `status` | string | No | Keep events in this state. |
| `limit` | number | No | Rows to return, 1 to 100. |
| `offset` | number | No | Rows to skip, for the next page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "events": [
    {
      "dates": "Sep 12—Feb 24",
      "description": null,
      "event_id": "val-event-3128",
      "location": "DZ",
      "name": "Kaizen Valorant Championship Season 1: Division 1",
      "prize_pool": "$2,820",
      "region": null,
      "series_name": null,
      "slug": "kaizen-valorant-championship-season-1-division-1",
      "status": "ongoing",
      "synced_at": "2026-12-28T16:38:00.047Z"
    }
  ],
  "has_more": true,
  "limit": 100,
  "offset": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `events[].event_id` | Unique string identifier for the tournament (e.g., "val-event-3128"). |
| `events[].name` | Full name of the tournament or competitive event. |
| `events[].status` | Current competition state, such as "ongoing" or "upcoming". |
| `events[].dates` | Text representation of the tournament's active date range. |
| `events[].prize_pool` | Total prize money for the event formatted as a currency string, or null if unlisted. |
| `events[].location` | Two-letter country or regional code representing the host venue location. |
| `events[].series_name` | Name of the broader competitive series the event belongs to, or null if none. |
| `events[].synced_at` | ISO 8601 timestamp marking when the record was last synchronized. |
| `has_more` | Boolean indicating whether more event records are available on subsequent pages. |

### Notes

- Pagination is handled via `limit` (accepts values from 1 to 100) and `offset` count parameters.
- Filter records by passing a lifecycle state string to the `status` parameter (such as `ongoing`).
- Pass `events[].event_id` into [cito/valorant-event-matches](valorant-event-matches.md) to retrieve match fixtures for that specific event.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/valorant-events.json`](../../../catalog/models/cito/valorant-events.json) · Store page: https://www.sandbase.ai/model/cito/valorant-events
