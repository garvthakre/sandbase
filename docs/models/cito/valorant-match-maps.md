# Cito Valorant Match Maps API: pricing, parameters and code examples

`cito/valorant-match-maps` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fvalorant-match-maps#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get each map of one Valorant match: score, halves, duration, agent picks and every player's box score.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fvalorant-match-maps#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fvalorant-match-maps#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/valorant-match-maps", "match_id": "val-match-794135"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/valorant-match-maps', {'match_id': 'val-match-794135'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/valorant-match-maps", {
  "match_id": "val-match-794135"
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
	result, err := c.Run(ctx, "cito/valorant-match-maps", sandbase.Params{
		"match_id": "val-match-794135",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/valorant-match-maps` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `match_id` | string | yes | Valorant match id or slug, such as val-match-794135, from valorant/matches-upcoming or valorant/matches-past.  |

## Details

The Cito Valorant Match Maps API returns map-by-map breakdowns for a specified Valorant match. It requires a match identifier or slug and provides round scores, half splits, duration, agent compositions, and player box scores for every game played in the series.

### Use cases

- Display detailed post-match scoreboards showing player ACS, K/D, and ADR per map.
- Analyze team round economy including buy success rates and pistol round conversion.
- Evaluate agent compositions and pick rates across individual maps in competitive series.
- Compare player offensive and defensive half-performance ratings and combat scores.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/valorant-match-maps" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"match_id": "val-match-794135"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `match_id` | string | Yes | Valorant match id or slug, such as val-match-794135, from valorant/matches-upcoming or valorant/matches-past. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data_available": true,
  "entity_type": "valorant_match_games",
  "games": [
    {
      "duration": "35:26",
      "economy": {
        "team1": {
          "eco": null,
          "fullBuy": "8/10",
          "full_buy": "8/10",
          "pistolBonus": "1/1",
          "pistolConv": "1/2",
          "pistolWon": "2/2",
          "pistol_bonus": "1/1",
          "pistol_conv": "1/2",
          "pistol_won": "2/2",
          "semiBuy": null,
          "semi_buy": null,
          "teamTag": "GS",
          "team_tag": "GS"
        },
        "team2": {
          "eco": "0/3",
          "fullBuy": "1/6",
          "full_buy": "1/6",
          "pistolBonus": null,
          "pistolConv": null,
          "pistolWon": "0/2",
          "pistol_bonus": null,
          "pistol_conv": null,
          "pistol_won": "0/2",
          "semiBuy": "1/1",
          "semi_buy": "1/1",
          "teamTag": "EF",
          "team_tag": "EF"
        }
      },
      "gameId": "298493",
      "game_id": "298493",
      "map": "Haven",
      "pick": "team1",
      "players": [
        {
          "acs": 334,
          "adr": 194,
          "agent": "neon",
          "assists": 4,
          "deaths": 8,
          "fd": 2,
          "fk": 4,
          "fkFdDiff": 2,
          "fk_fd_diff": 2,
          "handle": "Zeask",
          "hsPct": "24%",
          "hs_pct": "24%",
          "kast": "88%",
          "kdDiff": 12,
          "kd_diff": 12,
          "kills": 20,
          "nick": "Zeask",
          "performance": {
            "clutches": {
              "oneVFive": 0,
              "oneVFour": 0,
              "oneVOne": 0,
              "oneVThree": 0,
              "oneVTwo": 0,
              "one_v_five": 0,
              "one_v_four": 0,
              "one_v_one": 0,
              "one_v_three": 0,
              "one_v_two": 0
            },
            "defuses": 0,
            "econRating": 75,
            "econ_rating": 75,
            "multiKills": {
              "fiveK": 0,
              "fourK": 0,
              "threeK": 2,
              "twoK": 5
            },
            "multi_kills": {
              "fiveK": 0,
              "five_k": 0,
              "fourK": 0,
              "four_k": 0,
              "threeK": 2,
              "three_k": 2,
              "twoK": 5,
              "two_k": 5
            },
            "plants": 0
          },
          "playerId": "val-player-13557",
          "player_id": "val-player-13557",
          "rating": 1.69,
          "sides": {
            "attack": {
              "acs": 352,
              "adr": 247,
              "assists": 2,
              "deaths": 3,
              "fd": 1,
              "fk": 0,
              "fkFdDiff": -1,
              "fk_fd_diff": -1,
              "hsPct": "33%",
              "hs_pct": "33%",
              "kast": "75%",
              "kdDiff": 1,
              "kd_diff": 1,
              "kills": 4,
              "rating": 1.64
            },
            "defense": {
              "acs": 329,
              "adr": 177,
              "assists": 2,
              "deaths": 5,
              "fd": 1,
              "fk": 4,
              "fkFdDiff": 3,
              "fk_fd_diff": 3,
              "hsPct": "21%",
              "hs_pct": "21%",
              "kast": "92%",
              "kdDiff": 11,
              "kd_diff": 11,
              "kills": 16,
              "rating": 1.71
            }
          },
          "slug": "zeask",
          "teamId": "val-team-4572",
          "teamSide": "team1",
          "teamTag": "GS",
          "team_id": "val-team-4572",
          "team_side": "team1",
          "team_tag": "GS"
        }
      ],
      "team1Agents": [
        "neon"
      ],
      "team1Halves": {
        "ct": 10,
        "t": 3
      },
      "team1Score": 13,
      "team1_agents": [
        "neon"
      ],
      "team1_halves": {
        "ct": 10,
        "t": 3
      },
      "team1_score": 13,
      "team2Agents": [
        "waylay"
      ],
      "team2Halves": {
        "ct": 1,
        "t": 2
      },
      "team2Score": 3,
      "team2_agents": [
        "waylay"
      ],
      "team2_halves": {
        "ct": 1,
        "t": 2
      },
      "team2_score": 3
    }
  ],
  "match_id": "val-match-794135"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `games[].map` | The name of the Valorant map played in this game, such as Haven or Corrode. |
| `games[].duration` | Total duration of the map formatted as minutes and seconds (MM:SS). |
| `games[].team1_score` | The final round score achieved by Team 1 on this map. |
| `games[].team1_halves.ct` | Number of rounds won by Team 1 while playing on the defender side. |
| `games[].economy.team1.pistol_won` | Pistol rounds won compared to pistol rounds played for Team 1, formatted as a fraction string. |
| `games[].players[].agent` | The character or agent selected by the player for this specific map. |
| `games[].players[].acs` | Average Combat Score achieved by the player across the map. |
| `games[].players[].sides.attack.rating` | Performance rating calculated for the player during the attacking half. |
| `games[].players[].performance.clutches.one_v_two` | Number of 1v2 clutch rounds successfully won by the player. |

### Notes

- Accepts a single `match_id` string, which can be retrieved from endpoints like [cito/valorant-matches-past](valorant-matches-past.md) or [cito/valorant-matches-upcoming](valorant-matches-upcoming.md).
- Many response metrics are provided in both camelCase and snake_case duplicate fields (such as `team1Score` and `team1_score`).
- Economy and performance metrics may return `null` if the team or player had no qualifying rounds for that category.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/valorant-match-maps.json`](../../../catalog/models/cito/valorant-match-maps.json) · Store page: https://www.sandbase.ai/model/cito/valorant-match-maps
