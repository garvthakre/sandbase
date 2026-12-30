# World Table Tennis Events API: pricing, parameters and code examples

`worldtabletennis/events` · data API · World Table Tennis · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/world-table-tennis.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=worldtabletennis%2Fevents#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search the WTT/ITTF tournament calendar (2022 to date, including scheduled events).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=worldtabletennis%2Fevents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=worldtabletennis%2Fevents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "worldtabletennis/events", "query": "Europe Smash", "year": 2026}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('worldtabletennis/events', {'query': 'Europe Smash', 'year': 2026})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("worldtabletennis/events", {
  "query": "Europe Smash",
  "year": 2026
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
	result, err := c.Run(ctx, "worldtabletennis/events", sandbase.Params{
		"query": "Europe Smash",
		"year": 2026,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/worldtabletennis/events` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Season year of the event start date.  |
| `limit` | number |  | Limit.  |
| `query` | string |  | Case-insensitive substring matched against event name, city and country name.  |
| `country` | string |  | Host association code as WTT prints it, e.g. CHN, SWE, USA. Pattern: ^[A-Za-z]{3}$.  |

## Details

This API searches the World Table Tennis (WTT) and ITTF tournament calendar from 2022 to the present, including future scheduled events. It returns tournament details such as event identifiers, competition tiers, dates, host venues, and sub-event divisions. Requests accept optional filters including season year, country code, and text search against event names and locations.

### Use cases

- Find tournament identifiers required to query detailed event outcomes and match statistics.
- Build a calendar of upcoming table tennis tournaments filtered by season year.
- List past and upcoming WTT events hosted in a specific country using its three-letter association code.
- Check which sub-events and divisions (such as Men's Singles or Mixed Doubles) are scheduled for a tournament.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/worldtabletennis/events" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Europe Smash", "year": 2026}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Host association code as WTT prints it, e.g. CHN, SWE, USA. Pattern: ^[A-Za-z]{3}$. |
| `limit` | number | No | Limit. |
| `query` | string | No | Case-insensitive substring matched against event name, city and country name. |
| `year` | number | No | Season year of the event start date. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "events": [
    {
      "city": "Malmö",
      "country_code": "SWE",
      "country_name": "Sweden",
      "end_date": "2026-08-16",
      "event_id": 3246,
      "event_url": "https://www.worldtabletennis.com/eventInfo?eventId=3246",
      "is_closed_entry": true,
      "name": "Europe Smash - Sweden 2026",
      "start_date": "2026-08-08",
      "status": "Published",
      "sub_events": [
        {
          "code": "MS",
          "entry_type": "Closed",
          "gender": "M",
          "name": "Men's Singles"
        }
      ],
      "tier": "WTT Series",
      "venue": "Malmö Arena"
    }
  ],
  "filters": {
    "country": null,
    "query": "Europe Smash",
    "year": 2026
  },
  "observed_at_ms": 1798478516611,
  "source_url": "https://wtt-web-frontdoor-cthahjeqhbh6aqe3.a01.azurefd.net/websitestaticapifiles/general/wtt_upcoming_only_events_list.json",
  "total_matching": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `events[].event_id` | Unique numeric identifier for the tournament. |
| `events[].name` | Full name of the tournament. |
| `events[].start_date` | Start date of the tournament in YYYY-MM-DD format. |
| `events[].end_date` | End date of the tournament in YYYY-MM-DD format. |
| `events[].country_code` | Three-letter association code of the host nation, such as SWE or CHN. |
| `events[].tier` | Competition tier or circuit category, such as WTT Series. |
| `events[].venue` | Name of the venue or arena hosting the event. |
| `events[].sub_events[].code` | Short code identifying the sub-event category, such as MS for Men's Singles or MD for Men's Doubles. |
| `total_matching` | Total number of events matching the provided filters. |

### Notes

- The country parameter requires a three-letter association code matching the pattern ^[A-Za-z]{3}$.
- Events are returned in reverse chronological order, with the latest events first.
- Tournament IDs from events[].event_id can be passed directly to [worldtabletennis/event-results](event-results.md) and [worldtabletennis/match](match.md).
- Data comes from World Table Tennis and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/worldtabletennis/events.json`](../../../catalog/models/worldtabletennis/events.json) · Store page: https://www.sandbase.ai/model/worldtabletennis/events
