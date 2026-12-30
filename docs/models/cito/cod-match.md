# Cito Cod Match API: pricing, parameters and code examples

`cito/cod-match` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fcod-match#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get one Call of Duty match: teams, score, tournament and each map with its mode and score.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcod-match#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcod-match#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/cod-match", "match_id": "13480"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/cod-match', {'match_id': '13480'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/cod-match", {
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
	result, err := c.Run(ctx, "cito/cod-match", sandbase.Params{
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

Same call via the path form: `POST /v1/api/cito/cod-match` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `match_id` | string | yes | Call of Duty match id, such as 13480, from cod/matches-upcoming, cod/matches-past or cod/tournament-matches.  |

## Details

This API returns comprehensive match details for a single Call of Duty series, including overall results, map scores, game modes, and player-level statistics. It requires a match ID supplied as a string in the request body.

### Use cases

- Display map-by-map scorelines and game modes for a competitive Call of Duty match.
- Evaluate individual player performance such as kills, deaths, damage, and objective metrics across maps.
- Track round-by-round win conditions or hill score progression for advanced post-game analysis.
- Populate match recap pages or tournament bracket detail views.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/cod-match" \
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
  "id": "99ac3f4b-5f3f-46cb-8b43-2dbaa38e98a1",
  "mapDetail": {
    "available": "some",
    "maps": 5,
    "mapsWithDetail": 3,
    "note": "breakdown holds hill-by-hill and round-by-round detail and is null for a map without it. Map scores and player lines are unaffected. Hijack maps have no brea..."
  },
  "mapScores": null,
  "maps": [
    {
      "breakdown": {
        "hardpoint": {
          "highLeadPostHill": {
            "riyadh-falcons": 29,
            "vancouver-surge": 80
          },
          "progression": [
            {
              "hill": 1,
              "riyadh-falcons": 38,
              "vancouver-surge": 9
            }
          ]
        },
        "playerCoverage": "complete",
        "teamGameStats": [
          {
            "control": {
              "rounds": [],
              "totalAttackingRounds": null,
              "totalTicks": null
            },
            "hardpoint": {
              "hillScores": [
                "..."
              ]
            },
            "searchAndDestroy": {
              "rounds": []
            },
            "teamSlug": "riyadh-falcons"
          }
        ]
      },
      "duration": 609,
      "gameMode": "Hardpoint",
      "mapName": "Sentry",
      "mapNumber": 1,
      "pickedBy": "vancouver-surge",
      "played": true,
      "playerCoverage": "complete",
      "playerStats": [
        {
          "assists": 11,
          "countsTowardStats": true,
          "damage": 3655,
          "dataUploaded": null,
          "deaths": 23,
          "defuses": null,
          "dunks": null,
          "firstBloods": null,
          "firstDeaths": null,
          "highestStreak": 9,
          "hijackPoints": null,
          "hillTime": 90,
          "interceptions": null,
          "kd": 1.43,
          "kills": 33,
          "nonTradedKills": 23,
          "plants": null,
          "playerId": "5e898cc0-3860-4876-b295-5c5356a1f86f",
          "playerName": "Sib",
          "playerRating": 1.3054,
          "remotePlants": null,
          "statStatus": "recorded",
          "teamSlug": "riyadh-falcons"
        }
      ],
      "team1Score": 218,
      "team2Score": 250,
      "winner": "vancouver-surge"
    }
  ],
  "matchDate": "2026-12-06T22:00:00.000Z",
  "matchId": "13480",
  "playerStats": [
    {
      "assists": 33,
      "damage": 11525,
      "deaths": 76,
      "kd": 1.28,
      "kdRatio": 1.28,
      "kills": 97,
      "orgSlug": "riyadh-falcons",
      "playerName": "KiSMET",
      "playerRating": 1.05,
      "teamSlug": "riyadh-falcons"
    }
  ],
  "round": "Group Play C Lower Qualifier Round",
  "scheduledTime": "2026-12-06T22:00:00.000Z",
  "startsAt": "2026-12-06T22:00:00.000Z",
  "status": "completed",
  "team1": {
    "name": "Riyadh Falcons",
    "slug": "riyadh-falcons"
  },
  "team1Score": 2,
  "team2": {
    "name": "Vancouver Surge",
    "slug": "vancouver-surge"
  },
  "team2Score": 3,
  "tournament": {
    "game": "mw4",
    "name": "CDL Kickoff Pro-AM Tournament",
    "stage": "group_play",
    "stageName": "Group Play C Lower Qualifier Round",
    "startDate": "2026-12-04T00:00:00.000Z",
    "streamUrl": null,
    "tournamentId": "cod-1245"
  },
  "vodUrl": null,
  "winnerSlug": "vancouver-surge"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique identifier for the match record. |
| `mapDetail.mapsWithDetail` | Number of maps in the series that include granular round-by-round or hill-by-hill breakdown data. |
| `maps[].mapName` | Name of the map played in the series. |
| `maps[].gameMode` | Game mode contested on the map, such as Hardpoint, Search and Destroy, or Hijack. |
| `maps[].duration` | Duration of the map in seconds, or null if not recorded. |
| `maps[].team1Score` | Final score earned by the first team on the map. |
| `maps[].winner` | Slug identifier of the team that won the map. |
| `maps[].playerStats[].playerName` | In-game name of the player. |
| `maps[].playerStats[].damage` | Total damage dealt by the player on the map. |
| `maps[].playerStats[].kd` | Kill-to-death ratio recorded for the player on the map. |

### Notes

- The required `match_id` can be found using endpoints such as [cito/cod-matches-past](cod-matches-past.md) or [cito/cod-tournament-matches](cod-tournament-matches.md).
- The `breakdown` object contains hill-by-hill and round-by-round progression for supported modes, but is null for modes like Hijack.
- Mode-specific player statistics (such as `hillTime` for Hardpoint or `plants` and `defuses` for Search and Destroy) return `null` when not applicable to the played mode.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/cod-match.json`](../../../catalog/models/cito/cod-match.json) · Store page: https://www.sandbase.ai/model/cito/cod-match
