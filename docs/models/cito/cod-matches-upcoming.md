# Cito Cod Matches Upcoming API: pricing, parameters and code examples

`cito/cod-matches-upcoming` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fcod-matches-upcoming#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List scheduled Call of Duty League and CoD esports matches, soonest first.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcod-matches-upcoming#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcod-matches-upcoming#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/cod-matches-upcoming", "limit": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/cod-matches-upcoming', {'limit': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/cod-matches-upcoming", {
  "limit": 10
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
	result, err := c.Run(ctx, "cito/cod-matches-upcoming", sandbase.Params{
		"limit": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/cod-matches-upcoming` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return, 1 to 100.  |
| `offset` | number |  | Rows to skip, for the next page.  |

## Details

This API returns scheduled Call of Duty esports fixtures, including Call of Duty League matches, ordered chronologically with the soonest matches first. Each match entry contains tournament metadata, team identifiers, series format details, and scheduled start times. Requests accept optional pagination parameters to control page size and offset.

### Use cases

- Displaying an upcoming match calendar or countdown widget on a Call of Duty esports portal.
- Triggering calendar reminders or push notifications before a specific team's scheduled match.
- Pre-populating upcoming matchups into fantasy leagues or prediction games.
- Fetching fixture IDs to query individual match overviews with cito/cod-match.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/cod-matches-upcoming" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"limit": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Rows to return, 1 to 100. |
| `offset` | number | No | Rows to skip, for the next page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "hasMore": true,
  "limit": 10,
  "matches": [
    {
      "bestOf": 5,
      "id": "c4d48c55-cb96-45ec-9a20-24fbc5d603d4",
      "matchDate": "2027-01-08T15:00:00.000Z",
      "matchId": "cod-match-358272",
      "round": "Round 1",
      "scheduledTime": "2027-01-08T15:00:00.000Z",
      "score": {
        "formatted": "0-0",
        "team1": 0,
        "team2": 0
      },
      "startsAt": "2027-01-08T15:00:00.000Z",
      "status": "scheduled",
      "team1": {
        "name": "Carolina Royal Ravens",
        "score": 0,
        "shortName": "CAR",
        "slug": "carolina-royal-ravens"
      },
      "team2": {
        "name": "TBD",
        "score": 0,
        "shortName": "TBD",
        "slug": null
      },
      "teams": {
        "team1": {
          "name": "Carolina Royal Ravens",
          "score": 0,
          "shortName": "CAR",
          "slug": "carolina-royal-ravens"
        },
        "team2": {
          "name": "TBD",
          "score": 0,
          "shortName": "TBD",
          "slug": null
        }
      },
      "tournament": {
        "game": "mw4",
        "name": "CDL Minor 1 Tournament",
        "season": "2027",
        "stage": "playoffs",
        "stageName": "Round 1",
        "streamUrl": null,
        "tier": "Tournament",
        "tournamentId": "cod-1246"
      },
      "vodUrl": null,
      "winnerSlug": null
    }
  ],
  "offset": 0,
  "page": 1,
  "total": 329,
  "totalPages": 33
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matches[].id` | Unique UUID string assigned to the match record. |
| `matches[].matchId` | Alphanumeric slug identifier for the match, such as cod-match-358272. |
| `matches[].scheduledTime` | Scheduled match start timestamp in ISO 8601 UTC format. |
| `matches[].bestOf` | Maximum number of games scheduled in the series, such as 5 for a best-of-five. |
| `matches[].status` | Current state of the match, such as scheduled. |
| `matches[].team1.name` | Display name of the first team, or TBD if the participant is not yet determined. |
| `matches[].tournament.name` | Name of the tournament or event stage, such as CDL Minor 1 Tournament. |
| `total` | Total number of upcoming matches available across all pages. |
| `hasMore` | Boolean indicating whether more matches exist beyond the current page. |

### Notes

- Pagination is handled via limit (accepts 1 to 100 rows) and offset (number of rows to skip).
- Teams that are not yet confirmed from previous rounds will display TBD for name and shortName, with slug set to null.
- All match time fields (matchDate, scheduledTime, and startsAt) use ISO 8601 UTC strings.
- To look up completed games and final scores, use [cito/cod-matches-past](cod-matches-past.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/cod-matches-upcoming.json`](../../../catalog/models/cito/cod-matches-upcoming.json) · Store page: https://www.sandbase.ai/model/cito/cod-matches-upcoming
