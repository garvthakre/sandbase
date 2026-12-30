# Cito Cod Match Player Stats API: pricing, parameters and code examples

`cito/cod-match-player-stats` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fcod-match-player-stats#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get every player's totals in one Call of Duty match: kills, deaths, K/D and damage.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcod-match-player-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcod-match-player-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/cod-match-player-stats", "match_id": "13480"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/cod-match-player-stats', {'match_id': '13480'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/cod-match-player-stats", {
  "match_id": "13480"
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
	result, err := c.Run(ctx, "cito/cod-match-player-stats", sandbase.Params{
		"match_id": "13480",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/cod-match-player-stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `match_id` | string | yes | Call of Duty match id, such as 13480, from cod/matches-upcoming, cod/matches-past or cod/tournament-matches.  |

## Details

This API returns cumulative player performance statistics for all participants across an entire Call of Duty match. It requires a match identifier (`match_id`) to fetch the series totals. The response provides overall totals such as kills, deaths, K/D ratio, damage, and game-mode-specific objective stats.

### Use cases

- Display overall series box scores and K/D ratios on esports match recap pages.
- Compare total damage output and non-traded kills between opposing teams across a series.
- Evaluate player objective metrics such as Hardpoint hill time and Search & Destroy plants across all played maps.
- Identify top performers for post-match awards based on overall ratings and highest kill streaks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/cod-match-player-stats" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"match_id": "13480"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `match_id` | string | Yes | Call of Duty match id, such as 13480, from cod/matches-upcoming, cod/matches-past or cod/tournament-matches. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 8,
  "excludedMaps": [],
  "match": {
    "id": "99ac3f4b-5f3f-46cb-8b43-2dbaa38e98a1",
    "matchDate": "2026-12-06T22:00:00.000Z",
    "matchId": "13480",
    "round": "Group Play C Lower Qualifier Round",
    "status": "completed",
    "tournament": {
      "name": "CDL Kickoff Pro-AM Tournament",
      "season": "2027",
      "stage": "group_play",
      "stageName": "Group Play C Lower Qualifier Round",
      "streamUrl": null,
      "tournamentId": "cod-1245"
    }
  },
  "playerCoverage": [
    {
      "mapNumber": 1,
      "status": "complete"
    }
  ],
  "players": [
    {
      "assists": 33,
      "captures": 0,
      "clutches": {
        "oneVsFour": 0,
        "oneVsOne": 0,
        "oneVsThree": 0,
        "oneVsTwo": 0
      },
      "contestedHillTime": 0,
      "control": {
        "attackRounds": 0,
        "defenseRounds": 0,
        "zoneCaptures": 0
      },
      "damage": 11525,
      "dataUploaded": 60,
      "deaths": 76,
      "defuses": 0,
      "dunks": 1,
      "firstBloodCoverage": {
        "status": "complete",
        "totalMaps": 2,
        "verifiedMaps": 2
      },
      "firstBloods": 4,
      "firstDeaths": 4,
      "highestStreak": 8,
      "hijackPoints": 60,
      "hillTime": 170,
      "interceptions": 0,
      "kd": 1.28,
      "kdRatio": 1.28,
      "kills": 97,
      "mapsPlayed": 5,
      "nonTradedKills": 69,
      "plants": 3,
      "playerId": "00fd2e23-8a96-4910-ad55-19340f433405",
      "playerName": "KiSMET",
      "ratings": {
        "overall": 1.045
      },
      "remotePlants": 0,
      "sndRounds": 21,
      "teamSlug": "riyadh-falcons"
    }
  ],
  "score": {
    "formatted": "2-3",
    "team1": 2,
    "team2": 3
  },
  "teams": {
    "team1": {
      "name": "Riyadh Falcons",
      "slug": "riyadh-falcons"
    },
    "team2": {
      "name": "Vancouver Surge",
      "slug": "vancouver-surge"
    }
  },
  "winnerSlug": "vancouver-surge"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `match.matchId` | The unique numerical identifier of the match as a string. |
| `match.status` | Current state of the match, such as 'completed'. |
| `score.formatted` | Overall map score of the series formatted as team1-team2 (for example, '2-3'). |
| `players[].playerName` | The in-game name or alias of the competitor. |
| `players[].teamSlug` | URL-friendly slug representing the player's team. |
| `players[].kills` | Total number of kills recorded by the player across all maps in the match. |
| `players[].deaths` | Total number of deaths recorded by the player across all maps in the match. |
| `players[].kd` | The player's overall kill-to-death ratio for the match. |
| `players[].damage` | Total damage dealt by the player across all maps. |
| `players[].hillTime` | Total time in seconds the player spent holding the Hardpoint objective. |

### Notes

- Valid `match_id` values can be retrieved from [cito/cod-matches-past](cod-matches-past.md) or [cito/cod-tournament-matches](cod-tournament-matches.md).
- This endpoint aggregates player stats across the entire series; use [cito/cod-match](cod-match.md) to inspect stats broken down by individual map.
- The `playerCoverage` array details verification status on a per-map basis for the series.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/cod-match-player-stats.json`](../../../catalog/models/cito/cod-match-player-stats.json) · Store page: https://www.sandbase.ai/model/cito/cod-match-player-stats
