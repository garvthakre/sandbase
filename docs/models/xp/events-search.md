# XP Events Search API: pricing, parameters and code examples

`xp/events-search` · data API · XP · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/xp.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=xp%2Fevents-search#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Find upcoming events in XP's catalog (concerts, sports, theater, comedy) by words in the title, performer or venue id, city, state, country, league, event type or start time.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=xp%2Fevents-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=xp%2Fevents-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "xp/events-search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('xp/events-search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("xp/events-search", {});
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
	result, err := c.Run(ctx, "xp/events-search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/xp/events-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | Exact city name.  |
| `sort` | string |  | Order by start time; prefix - for descending.  |
| `limit` | number |  | Most results per page, 1 to 100. XP's default is 50.  |
| `title` | string |  | Words in the event title. "exact phrase", -word to exclude, OR for alternatives.  |
| `cursor` | string |  | next_cursor from the previous page. XP keeps a cursor for 5 minutes.  |
| `league` | string |  | League of at least one performer, such as NBA or NFL.  |
| `venue_ids` | array |  | Events at these venues, vnu_ ids from venues/search. At most 100.  |
| `event_type` | string |  | Event type, such as concert, theater, sport or comedy.  |
| `state_code` | string |  | Two-letter US state or Canadian province code, such as NY.  |
| `country_code` | string |  | Two-letter ISO country code, such as US.  |
| `performer_ids` | array |  | Events with any of these performers, prf_ ids from performers/search. At most 100.  |
| `start_datetime_to` | string |  | Starting at or before this time, UTC, ISO 8601 with Z.  |
| `start_datetime_from` | string |  | Starting at or after this time, UTC, ISO 8601 with Z.  |
| `start_datetime_local_to` | string |  | Starting at or before this venue wall-clock time, YYYY-MM-DDTHH:MM:SS.  |
| `start_datetime_local_from` | string |  | Starting at or after this venue wall-clock time, YYYY-MM-DDTHH:MM:SS.  |

## Details

This API returns upcoming events such as concerts, sports matches, theater productions, and comedy shows from the XP catalog. It accepts query filters including keyword titles, performer and venue identifiers, location codes, leagues, event categories, and datetime ranges. By default, it returns future events ordered chronologically.

### Use cases

- Look up all scheduled concerts or theater shows within a specific city or state.
- Retrieve upcoming matches for a specific sports league or performer identifier.
- Display event details and venue location information for a specific date window.
- Find event IDs to query corresponding seating and pricing matrices.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/xp/events-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `title` | string | No | Words in the event title. "exact phrase", -word to exclude, OR for alternatives. |
| `performer_ids` | array<string> | No | Events with any of these performers, prf_ ids from performers/search. At most 100. |
| `venue_ids` | array<string> | No | Events at these venues, vnu_ ids from venues/search. At most 100. |
| `city` | string | No | Exact city name. |
| `state_code` | string | No | Two-letter US state or Canadian province code, such as NY. |
| `country_code` | string | No | Two-letter ISO country code, such as US. |
| `league` | string | No | League of at least one performer, such as NBA or NFL. |
| `event_type` | string | No | Event type, such as concert, theater, sport or comedy. |
| `start_datetime_local_from` | string | No | Starting at or after this venue wall-clock time, YYYY-MM-DDTHH:MM:SS. |
| `start_datetime_local_to` | string | No | Starting at or before this venue wall-clock time, YYYY-MM-DDTHH:MM:SS. |
| `start_datetime_from` | string | No | Starting at or after this time, UTC, ISO 8601 with Z. |
| `start_datetime_to` | string | No | Starting at or before this time, UTC, ISO 8601 with Z. |
| `sort` | string | No | Order by start time; prefix - for descending. |
| `limit` | number | No | Most results per page, 1 to 100. XP's default is 50. |
| `cursor` | string | No | next_cursor from the previous page. XP keeps a cursor for 5 minutes. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": {
    "note": "XP's event catalog. Tickets are bought only from XP; Firecrawl is not a party to the purchase.",
    "source": "XP",
    "source_url": "https://xp.tickets"
  },
  "events": [
    {
      "event_type": "theater",
      "id": "evt_y8fgr2sg34wbszk7",
      "image": "https://cdn.xp.tickets/xp/performer-images/2363-6c5b7657-f725-4b22-b9dc-b4f4f551bccb.39",
      "performers": [
        {
          "id": "prf_g8s8tf9qbnh472g6",
          "league": null,
          "name": "Disney On Ice",
          "role": "headliner"
        }
      ],
      "start_datetime": "2026-12-28T17:00:00Z",
      "start_datetime_local": "2026-12-28T12:00:00",
      "timezone": "America/New_York",
      "title": "Disney on Ice - Find Your Hero",
      "venue": {
        "city": "Boston",
        "country_code": "US",
        "id": "vnu_zr9qwrr32tnsg79k",
        "name": "Agganis Arena",
        "state_code": "MA",
        "timezone": "America/New_York"
      }
    }
  ],
  "has_more": true,
  "next_cursor": "IRKW41SJGup7ImZwIjoiNDQxMzZmYTM1NWIzNjc4YSIsImlkIjoyODc5OTE2LCJzb3J0Ijoic3RhcnRfZGF0ZXRpbWUiLCJzb3J0X3ZhbHVlIjoiMjAyNi0xMi0yOFQxODowMDowMFoiLCJ0cyI6MTc5ODQ3N..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `events[].id` | Unique event identifier starting with the evt_ prefix. |
| `events[].title` | Full name or title of the event. |
| `events[].event_type` | Category of the event, such as concert, theater, or sport. |
| `events[].start_datetime` | Event start time in UTC, formatted as an ISO 8601 timestamp with Z. |
| `events[].start_datetime_local` | Event start time in the venue's local wall-clock time in YYYY-MM-DDTHH:MM:SS format. |
| `events[].performers[].id` | Unique performer identifier starting with the prf_ prefix. |
| `events[].venue.id` | Unique venue identifier starting with the vnu_ prefix. |
| `attribution.source_url` | Web address for the source catalog attribution. |
| `has_more` | Boolean flag indicating if additional pages of events are available. |
| `next_cursor` | Opaque pagination token used in the cursor parameter for the next page request. |

### Notes

- Pagination uses `next_cursor` passed into the `cursor` parameter; cursor tokens expire after 5 minutes.
- Page size is controlled with `limit`, accepting values from 1 to 100 (default is 50).
- Filter by specific entities using IDs obtained from [xp/performers-search](performers-search.md) and [xp/venues-search](venues-search.md), with a maximum of 100 IDs per array.
- Responses include an `attribution` object that must be retained alongside the data.
- Data comes from XP and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/xp/events-search.json`](../../../catalog/models/xp/events-search.json) · Store page: https://www.sandbase.ai/model/xp/events-search
