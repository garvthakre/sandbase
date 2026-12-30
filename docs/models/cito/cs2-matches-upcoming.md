# Cito Cs2 Matches Upcoming API: pricing, parameters and code examples

`cito/cs2-matches-upcoming` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fcs2-matches-upcoming#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List scheduled professional Counter-Strike 2 matches, soonest first: tournament, stage, teams, start time, series length and broadcast links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcs2-matches-upcoming#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcs2-matches-upcoming#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/cs2-matches-upcoming"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/cs2-matches-upcoming', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/cs2-matches-upcoming", {});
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
	result, err := c.Run(ctx, "cito/cs2-matches-upcoming", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/cs2-matches-upcoming` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number, from 1.  |
| `limit` | number |  | Rows per page, 1 to 100. Default 25.  |
| `bestOf` | string |  | Keep one series length: 1, 3, 5 or 3,5.  |

## Details

This API returns a paginated list of scheduled Counter-Strike 2 matches ordered chronologically by start time. It accepts optional parameters for series format along with standard page and limit values. Each entry provides match IDs, tournament details, stage classifications, and participating teams.

### Use cases

- Display an upcoming professional Counter-Strike 2 schedule on an esports portal.
- Filter upcoming matches by series length to monitor best-of-three or best-of-five fixtures.
- Track future tournament stages and match dates for specific participating teams.
- Feed upcoming match schedules into fantasy leagues and prediction applications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/cs2-matches-upcoming" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bestOf` | string | No | Keep one series length: 1, 3, 5 or 3,5. |
| `limit` | number | No | Rows per page, 1 to 100. Default 25. |
| `page` | number | No | Page number, from 1. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "hasNext": false,
  "limit": 50,
  "matches": [
    {
      "bestOf": 3,
      "endsAt": null,
      "event": {
        "currency": "USD",
        "location": "Beijing, China",
        "prizePool": 15000,
        "tier": "C"
      },
      "eventId": "cs2-event-9539",
      "eventName": "MaceMedia VOID Masters 2026",
      "eventSlug": "macemedia-void-masters-2026",
      "id": "cs2-match-2401271",
      "isForfeit": false,
      "maps": [],
      "stageName": "Upper final",
      "startsAt": "2026-12-29T03:00:00.000Z",
      "status": "upcoming",
      "streams": [],
      "team1Id": "cs2-team-13724",
      "team1Name": "5star",
      "team1Score": null,
      "team2Id": "cs2-team-8840",
      "team2Name": "Lynn Vision",
      "team2Score": null,
      "veto": [],
      "winnerTeamId": null
    }
  ],
  "page": 1,
  "total": 4,
  "totalPages": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matches[].id` | Unique string identifier for the match. |
| `matches[].startsAt` | Scheduled match start date and time in ISO 8601 UTC format. |
| `matches[].bestOf` | Maximum number of maps played in the series, typically 1, 3, or 5. |
| `matches[].eventName` | Full name of the tournament or event. |
| `matches[].event.tier` | Competitive classification tier of the event, such as "C". |
| `matches[].stageName` | Tournament bracket round or phase, such as "Upper final". |
| `matches[].team1Name` | Display name of the first team, or null if the slot has not yet been determined. |
| `matches[].status` | State of the fixture, returned as "upcoming". |
| `total` | Total count of upcoming matches matching the query criteria. |
| `hasNext` | Boolean flag indicating whether more pages are available. |

### Notes

- The `bestOf` parameter filters by series length and accepts single values or comma-separated values like "1", "3", or "3,5".
- Bracket matches where predecessors have not concluded return `null` for team IDs and names.
- Pagination is configured via `page` (starting at 1) and `limit` (between 1 and 100, defaulting to 25).
- To view completed game results and scores, use [cito/cs2-matches-past](cs2-matches-past.md), or look up specific fixture data with [cito/cs2-match](cs2-match.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/cs2-matches-upcoming.json`](../../../catalog/models/cito/cs2-matches-upcoming.json) · Store page: https://www.sandbase.ai/model/cito/cs2-matches-upcoming
