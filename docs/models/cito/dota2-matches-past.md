# Cito Dota2 Matches Past API: pricing, parameters and code examples

`cito/dota2-matches-past` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fdota2-matches-past#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List recent professional Dota 2 series, newest first, with the series score and winner; series still being played show as live.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fdota2-matches-past#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fdota2-matches-past#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/dota2-matches-past"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/dota2-matches-past', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/dota2-matches-past", {});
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
	result, err := c.Run(ctx, "cito/dota2-matches-past", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/dota2-matches-past` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return, 1 to 100.  |

## Details

This API returns a paginated list of completed and in-progress professional Dota 2 match series, sorted from newest to oldest. It provides overall series outcomes, tournament information, participating teams, and individual game breakdowns. The request takes an optional parameter to set the number of rows returned.

### Use cases

- Displaying recent match results and series scores on an esports scoreboard.
- Tracking the real-time status and ongoing game scores of live Dota 2 series.
- Extracting historical series IDs to query detailed match or player stats.
- Archiving individual game metadata such as match duration, side selection, and kill counts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/dota2-matches-past" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Rows to return, 1 to 100. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "hasNext": true,
  "limit": 25,
  "matches": [
    {
      "bestOf": 1,
      "games": [
        {
          "direScore": 52,
          "direTeamId": "team-magiskush",
          "dotaMatchId": "9175681033",
          "draft_completed_at": null,
          "duration": 2887,
          "gameNumber": 1,
          "id": "dota-game-9175681033",
          "map_started_at": "2026-12-28T15:24:07.000Z",
          "matchId": "dota-9cfe6cbc08",
          "radiantScore": 35,
          "radiantTeamId": "team-infinity",
          "radiantWin": false,
          "result": 0,
          "winnerSide": "dire",
          "winnerTeamId": "team-magiskush"
        }
      ],
      "groupName": null,
      "id": "dota-9cfe6cbc08",
      "matchNumber": null,
      "matchResult": 1,
      "roundName": "League Play",
      "stageName": "Main Event",
      "startsAt": "2026-12-28T15:24:28.952Z",
      "status": "completed",
      "team1": {
        "countryCode": null,
        "countryName": null,
        "id": "team-infinity",
        "name": "Team Infinity",
        "slug": "team-infinity",
        "tag": null,
        "worldRanking": null
      },
      "team1Id": "team-infinity",
      "team1Name": "Team Infinity",
      "team1Score": 0,
      "team2": {
        "countryCode": null,
        "countryName": null,
        "id": "team-magiskush",
        "name": "Team MagiskUSH",
        "slug": "team-magiskush",
        "tag": null,
        "worldRanking": null
      },
      "team2Id": "team-magiskush",
      "team2Name": "Team MagiskUSH",
      "team2Score": 1,
      "tournament": {
        "currency": null,
        "endsAt": null,
        "id": "od-19924",
        "name": "PARI Mixer Cup",
        "prizePool": null,
        "slug": "pari-mixer-cup",
        "startsAt": "2026-11-18T03:00:00.000Z",
        "status": "live"
      },
      "tournamentId": "od-19924",
      "tournamentName": "PARI Mixer Cup",
      "tournamentSlug": "pari-mixer-cup",
      "winnerTeamId": "team-magiskush"
    }
  ],
  "offset": 0,
  "page": 1,
  "total": 8010,
  "totalPages": 321
}
```

### Response fields

| Field | Meaning |
|---|---|
| `hasNext` | Boolean indicator showing whether additional pages of results are available. |
| `matches[].id` | Unique string identifier for the Dota 2 series. |
| `matches[].status` | Current progression state of the series, such as completed or live. |
| `matches[].team1Score` | Total number of games won by the first team in the series. |
| `matches[].winnerTeamId` | Unique identifier of the team that won the series. |
| `matches[].games[].dotaMatchId` | Official in-game match ID assigned by Valve for that specific map. |
| `matches[].games[].duration` | Length of the specific game in seconds. |
| `matches[].games[].winnerSide` | Faction that won the game, designated as radiant or dire. |
| `matches[].tournament.name` | The official name of the tournament hosting the match series. |
| `total` | The total number of match records matching the query in the database. |

### Notes

- The limit parameter accepts an integer from 1 to 100 to control the number of matches returned per page.
- Pagination metadata includes offset, page, total, and totalPages to support navigating through past results.
- To look up upcoming fixtures instead of past results, use [cito/dota2-matches-upcoming](dota2-matches-upcoming.md).
- You can retrieve detailed performance data for an individual series using [cito/dota2-match](dota2-match.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/dota2-matches-past.json`](../../../catalog/models/cito/dota2-matches-past.json) · Store page: https://www.sandbase.ai/model/cito/dota2-matches-past
