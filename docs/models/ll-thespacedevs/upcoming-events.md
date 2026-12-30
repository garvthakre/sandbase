# Launch Library 2 Upcoming Events API: pricing, parameters and code examples

`ll-thespacedevs/upcoming-events` · data API · Launch Library 2 · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/launch-library-2.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ll-thespacedevs%2Fupcoming-events#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The next docking, spacewalk, static fire or flyby, or what is scheduled at the ISS.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ll-thespacedevs%2Fupcoming-events#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ll-thespacedevs%2Fupcoming-events#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ll-thespacedevs/upcoming-events"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ll-thespacedevs/upcoming-events', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ll-thespacedevs/upcoming-events", {});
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
	result, err := c.Run(ctx, "ll-thespacedevs/upcoming-events", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ll-thespacedevs/upcoming-events` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `type` | array |  | Only events of these types.  |
| `limit` | number |  | Events per page.  |
| `search` | string |  | Free text matched against event names and descriptions, such as Starliner or Crew-12.  |
| `continuation` | string |  | Cursor from a previous call's continuation.  |

## Details

This endpoint returns a chronological list of upcoming spaceflight events, including dockings, spacewalks, static fires, rollouts, and rehearsals. Requests accept optional filters for event types, a free-text search string, page limits, and pagination tokens.

### Use cases

- Track upcoming spacewalks and maintenance activities scheduled on the International Space Station.
- Monitor pre-launch milestones such as rocket rollouts and wet dress rehearsals for specific missions.
- Find active or scheduled live webcasts for spaceflight-related events.
- Display a countdown feed for planned spacecraft dockings and berthings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ll-thespacedevs/upcoming-events" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Cursor from a previous call's continuation. |
| `limit` | number | No | Events per page. |
| `search` | string | No | Free text matched against event names and descriptions, such as Starliner or Crew-12. |
| `type` | array<string> | No | Only events of these types. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "events": [
    {
      "agencies": [
        "National Aeronautics and Space Administration"
      ],
      "api_url": "https://ll.thespacedevs.com/2.3.0/events/1587/",
      "astronauts": [],
      "date": "2026-12-28T11:00:00Z",
      "date_precision": "Minute",
      "description": "NASA will roll out their third fully stacked Space Launch System (SLS) rocket (without the payload section) to LC-39B of the Kennedy Space Center for a Wet D...",
      "duration": null,
      "expeditions": [],
      "id": 1587,
      "image_url": "https://thespacedevs-prod.nyc3.digitaloceanspaces.com/media/images/artemis-1_sls_r_image_20220522090551.jpeg",
      "info_urls": [
        {
          "source": "nasa.gov",
          "title": "Sets Artemis III Short Stack Rollout, Tanking Test Coverage",
          "url": "https://www.nasa.gov/news-release/nasa-sets-artemis-iii-short-stack-rollout-tanking-test-coverage/"
        }
      ],
      "last_updated": "2026-12-28T11:00:11Z",
      "latest_update": {
        "comment": "Official Webcast by NASA has started",
        "created_by": "LL2",
        "created_on": "2026-12-28T11:00:00Z",
        "info_url": "https://www.youtube.com/watch?v=PhI1EBqEcmc"
      },
      "launches": [
        {
          "id": "8034d81b-af96-460c-a7b7-5c8e7f1a1d86",
          "name": "SLS Block 1 | Artemis III",
          "net": "2027-06-30T00:00:00Z",
          "status": "TBD"
        }
      ],
      "location": "Kennedy Space Center, FL, USA",
      "name": "Artemis III SLS Wet Dress Rehearsal Rollout",
      "programs": [
        "Artemis"
      ],
      "seconds_to_date": -17362,
      "slug": "artemis-iii-sls-wet-dress-rehearsal-rollout",
      "spacestations": [],
      "type": "Rollout",
      "webcast_live": true,
      "webcasts": [
        {
          "end_time": null,
          "live": true,
          "publisher": "NASA",
          "source": "youtube.com",
          "start_time": "2026-12-28T10:58:19Z",
          "title": "NASA's Artemis III Short Stack Live Views from Kennedy Space Center",
          "url": "https://www.youtube.com/watch?v=PhI1EBqEcmc"
        }
      ]
    }
  ],
  "observed_at_ms": 1798472961814,
  "offset": 0,
  "query": {
    "search": null,
    "type": []
  },
  "source_url": "https://ll.thespacedevs.com/2.3.0/events/upcoming/?mode=detailed&limit=10&offset=0",
  "total": 26
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of event objects returned in the current response page. |
| `total` | The total number of upcoming events matching the query criteria. |
| `events[].id` | The unique integer identifier for the scheduled event. |
| `events[].date` | The scheduled date and time of the event formatted as an ISO 8601 UTC timestamp. |
| `events[].seconds_to_date` | The number of seconds remaining until the event occurs, which is negative if the scheduled time has already passed. |
| `events[].type` | The classification of the event, such as Rollout, EVA, or Wet Dress Rehearsal. |
| `events[].launches[].id` | The UUID of a related launch, which can be looked up using [ll-thespacedevs/get-launch](get-launch.md). |
| `events[].webcast_live` | A boolean indicating whether a live webcast feed is currently broadcasting for the event. |
| `events[].spacestations[].name` | The name of the space station associated with the event, such as the International Space Station. |

### Notes

- To track rocket launches rather than non-launch milestones, use [ll-thespacedevs/upcoming-launches](upcoming-launches.md).
- Pagination is handled via the `limit` parameter and cursor strings passed into the `continuation` parameter.
- The anonymous API tier enforces a shared rate limit of 15 calls per hour per IP address across related endpoints, returning an error with wait details when exceeded.
- Data comes from Launch Library 2 and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ll-thespacedevs/upcoming-events.json`](../../../catalog/models/ll-thespacedevs/upcoming-events.json) · Store page: https://www.sandbase.ai/model/ll-thespacedevs/upcoming-events
