# Cito Dota2 Match API: pricing, parameters and code examples

`cito/dota2-match` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fdota2-match#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get one Dota 2 series: teams, score, tournament and each game.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fdota2-match#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fdota2-match#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/dota2-match", "match_id": "664286"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/dota2-match', {'match_id': '664286'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/dota2-match", {
  "match_id": "664286"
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
	result, err := c.Run(ctx, "cito/dota2-match", sandbase.Params{
		"match_id": "664286",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/dota2-match` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `match_id` | string | yes | Dota 2 match id, such as 664286, from dota2/matches-upcoming, dota2/matches-past or dota2/search.  |

## Details

Returns comprehensive details for a single Dota 2 competitive series identified by its match ID. The response includes tournament stage metadata, team profiles, and per-game breakdowns covering ban/pick draft phases, side results, and granular player statistics.

### Use cases

- Displaying game-by-game draft histories and map outcomes on an esports match recap page.
- Evaluating individual player performance metrics such as GPM, XPM, and hero damage across a series.
- Comparing team draft strategies by tracking ban and pick sequences across consecutive maps.
- Tracking series progression and final scores within tournament bracket dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/dota2-match" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"match_id": "664286"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `match_id` | string | Yes | Dota 2 match id, such as 664286, from dota2/matches-upcoming, dota2/matches-past or dota2/search. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bestOf": 3,
  "games": [
    {
      "direScore": 11,
      "direTeamId": "52570",
      "dotaMatchId": "9125817212",
      "draft": [
        {
          "action": "ban",
          "gameId": "dota-game-664286-g1",
          "heroId": 78,
          "heroName": "Brewmaster",
          "id": "efff50ff-09bf-4d6b-9e57-9356e332f18c",
          "order": 0,
          "phase": 1,
          "teamId": "56702"
        }
      ],
      "draft_completed_at": null,
      "duration": 2025,
      "gameNumber": 1,
      "id": "dota-game-664286-g1",
      "map_started_at": "2026-12-07T10:55:01.000Z",
      "matchId": "664286",
      "playerStats": [
        {
          "accountId": "183719386",
          "assists": 8,
          "benchmarkPercentiles": {
            "gpm": 50.87719298245614,
            "heroDamage": 16.55701754385965,
            "heroHealing": 86.62280701754386,
            "kda": null,
            "lastHits": 94.51754385964912,
            "towerDamage": 28.17982456140351,
            "xpm": 32.23684210526316
          },
          "damagePerMinute": "380.18",
          "deaths": 3,
          "denies": 8,
          "gameId": "dota-game-664286-g1",
          "gpm": 470,
          "healing": 277,
          "heroDamage": 12831,
          "heroId": 129,
          "heroName": "Mars",
          "id": "7854b3fc-2031-44f5-9d54-7f2c00554ba1",
          "isRadiant": true,
          "kda": "3.67",
          "killParticipation": 0.55,
          "kills": 3,
          "lastHits": 258,
          "lastHitsAt10": 53,
          "matchId": "664286",
          "netWorth": 15236,
          "playerId": "dota-player-183719386",
          "playerName": "Ame",
          "reportedKills": null,
          "role": null,
          "teamId": "56702",
          "teamName": "Team Yandex",
          "towerDamage": 262,
          "wardsKilled": 0,
          "wardsPlaced": 0,
          "xpm": 661
        }
      ],
      "radiantScore": 21,
      "radiantTeamId": "56702",
      "radiantWin": true,
      "result": 0,
      "winnerSide": "radiant",
      "winnerTeamId": "56702"
    }
  ],
  "groupName": "Round 6",
  "id": "664286",
  "matchNumber": 2,
  "matchResult": 0,
  "roundName": "Round 6",
  "stageName": "Main Event",
  "startsAt": "2026-12-07T11:00:00.000Z",
  "status": "completed",
  "team1": {
    "countryCode": "XB",
    "countryName": "CIS",
    "id": "56702",
    "name": "Team Yandex",
    "slug": "team-yandex",
    "tag": "TY",
    "worldRanking": 1
  },
  "team1Id": "56702",
  "team1Name": "Team Yandex",
  "team1Score": 2,
  "team2": {
    "countryCode": "XB",
    "countryName": "CIS",
    "id": "52570",
    "name": "1W Team",
    "slug": "1w-team",
    "tag": "1Win",
    "worldRanking": 6
  },
  "team2Id": "52570",
  "team2Name": "1W Team",
  "team2Score": 0,
  "tournament": {
    "currency": "USD",
    "endsAt": "2026-12-13T21:59:22.000Z",
    "id": "63202",
    "name": "DreamLeague Season 30",
    "prizePool": "750000",
    "slug": "dreamleague-season-30",
    "startsAt": "2026-10-09T14:00:00.000Z",
    "status": "completed"
  },
  "tournamentId": "63202",
  "tournamentName": "DreamLeague Season 30",
  "tournamentSlug": "dreamleague-season-30",
  "winnerTeamId": "56702"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique identifier for the Dota 2 series. |
| `bestOf` | Maximum number of games scheduled for the series, such as 3 for a best-of-three. |
| `status` | Current state of the match series, such as 'completed'. |
| `games[].duration` | Elapsed match time for the specific game, measured in seconds. |
| `games[].winnerSide` | Winning faction of the game, either 'radiant' or 'dire'. |
| `games[].draft[].action` | Draft action type performed during the pick/ban phase, such as 'ban'. |
| `games[].playerStats[].heroName` | Name of the hero played by the player in that game. |
| `games[].playerStats[].kda` | Calculated kill-death-assist ratio for the player formatted as a string. |
| `games[].playerStats[].benchmarkPercentiles.gpm` | Player's gold per minute performance expressed as a percentile benchmark against typical play. |
| `team1.worldRanking` | Global competitive ranking position of the first team. |

### Notes

- Requires a valid `match_id` string, which can be retrieved from endpoints like [cito/dota2-matches-past](dota2-matches-past.md) or [cito/dota2-matches-upcoming](dota2-matches-upcoming.md).
- Timestamps such as `startsAt` and `games[].map_started_at` are provided in ISO 8601 UTC format.
- Draft phases and individual player stats arrays are nested inside each game object within the `games` list.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/dota2-match.json`](../../../catalog/models/cito/dota2-match.json) · Store page: https://www.sandbase.ai/model/cito/dota2-match
