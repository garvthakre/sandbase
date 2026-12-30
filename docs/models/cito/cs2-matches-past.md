# Cito Cs2 Matches Past API: pricing, parameters and code examples

`cito/cs2-matches-past` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fcs2-matches-past#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List finished professional Counter-Strike 2 matches, newest first: series score, winner, each map's name and round score, and the veto.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcs2-matches-past#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcs2-matches-past#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/cs2-matches-past"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/cs2-matches-past', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/cs2-matches-past", {});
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
	result, err := c.Run(ctx, "cito/cs2-matches-past", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/cs2-matches-past` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `days` | number |  | How many days back, 1 to 90. Default 7.  |
| `page` | number |  | Page number, from 1.  |
| `limit` | number |  | Rows per page, 1 to 100. Default 25.  |
| `bestOf` | string |  | Keep one series length: 1, 3, 5 or 3,5.  |

## Details

Returns a paginated list of completed professional Counter-Strike 2 matches sorted newest first. Each record includes event details, series scores, map-by-map round counts, and winning team identifiers. Requests can be filtered by series length, lookback window in days, and standard pagination parameters.

### Use cases

- Displaying recent match results and round scores on an esports scoreboard.
- Analyzing map pick outcomes and round margins for professional CS2 teams.
- Auditing final match standings across tournaments with different prize tiers.
- Updating an esports historical database with newly completed match IDs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/cs2-matches-past" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bestOf` | string | No | Keep one series length: 1, 3, 5 or 3,5. |
| `days` | number | No | How many days back, 1 to 90. Default 7. |
| `limit` | number | No | Rows per page, 1 to 100. Default 25. |
| `page` | number | No | Page number, from 1. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "hasNext": true,
  "limit": 25,
  "matches": [
    {
      "bestOf": 3,
      "endsAt": "2026-12-28T07:10:45.553Z",
      "event": {
        "currency": "USD",
        "prizePool": 15000,
        "tier": "C"
      },
      "eventId": "cs2-event-9539",
      "eventName": "MaceMedia VOID Masters 2026",
      "eventSlug": "macemedia-void-masters-2026",
      "id": "cs2-match-2401270",
      "isForfeit": false,
      "maps": [
        {
          "durationRounds": 16,
          "id": "cs2-match-2401270-map-1",
          "mapName": "Nuke",
          "mapNumber": 1,
          "pickTeamId": null,
          "roundsPlayed": 16,
          "status": "completed",
          "team1Halves": null,
          "team1Score": 13,
          "team2Halves": null,
          "team2Score": 3,
          "winnerTeamId": "cs2-team-8840"
        }
      ],
      "stageName": "Opening round",
      "startsAt": "2026-12-28T05:00:00.000Z",
      "status": "completed",
      "streams": [],
      "team1Id": "cs2-team-8840",
      "team1Name": "Lynn Vision",
      "team1Score": 2,
      "team2Id": "cs2-team-14011",
      "team2Name": "WXM",
      "team2Score": 0,
      "veto": [],
      "winnerTeamId": "cs2-team-8840"
    }
  ],
  "page": 1,
  "total": 38,
  "totalPages": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matches[].id` | Unique string identifier for the match. |
| `matches[].startsAt` | Match start time in UTC ISO 8601 format. |
| `matches[].event.tier` | Competitive tier classification of the event, such as "B" or "C". |
| `matches[].event.prizePool` | Total prize money allocated for the tournament in the currency specified by event.currency. |
| `matches[].team1Score` | Number of maps won by the first team in the series. |
| `matches[].winnerTeamId` | Unique string identifier of the team that won the match. |
| `matches[].maps[].mapName` | In-game map played, such as "Nuke", "Inferno", or "Ancient". |
| `matches[].maps[].roundsPlayed` | Total count of rounds completed on the map. |
| `matches[].maps[].team1Score` | Rounds won by team 1 on the individual map. |
| `total` | Total number of completed matches matching the query criteria. |

### Notes

- The `days` parameter accepts an integer from 1 to 90 and defaults to 7 days.
- Results support pagination through `page` and `limit` (1 to 100, default 25), with `hasNext` indicating if additional pages remain.
- To view upcoming fixtures instead of historical results, use [cito/cs2-matches-upcoming](cs2-matches-upcoming.md).
- To fetch individual player scorecards for any finished match, query [cito/cs2-match-player-stats](cs2-match-player-stats.md) with the `id`.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/cs2-matches-past.json`](../../../catalog/models/cito/cs2-matches-past.json) · Store page: https://www.sandbase.ai/model/cito/cs2-matches-past
