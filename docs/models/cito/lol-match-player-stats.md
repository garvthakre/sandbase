# Cito Lol Match Player Stats API: pricing, parameters and code examples

`cito/lol-match-player-stats` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Flol-match-player-stats#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get every player's line in each game of one League of Legends match: champion, kills, deaths, assists, CS, gold and damage.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Flol-match-player-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Flol-match-player-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/lol-match-player-stats", "match_id": "lol-off-nova2026-bo3-134818"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/lol-match-player-stats', {'match_id': 'lol-off-nova2026-bo3-134818'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/lol-match-player-stats", {
  "match_id": "lol-off-nova2026-bo3-134818"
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
	result, err := c.Run(ctx, "cito/lol-match-player-stats", sandbase.Params{
		"match_id": "lol-off-nova2026-bo3-134818",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/lol-match-player-stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `match_id` | string | yes | League of Legends match id, such as lol-off-nova2026-bo3-134818, from lol/matches-upcoming, lol/matches-past or lol/search.  |

## Details

The Cito Lol Match Player Stats API retrieves detailed per-game player statistics for a specified League of Legends match. It requires a valid match identifier to return individual performance metrics across all games played. The returned data covers champion picks, combat numbers, creep score rates, gold generation, and runic loadouts.

### Use cases

- Displaying post-game scoreboards showing champion selections, KDA, and item builds for esports broadcasts.
- Evaluating individual carry performances by comparing gold shares and damage percentages within each game.
- Tracking summoner spell choices and keystone selections across professional League of Legends tournaments.
- Auditing neutral objective control and team-wide gold totals alongside player performance.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/lol-match-player-stats" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"match_id": "lol-off-nova2026-bo3-134818"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `match_id` | string | Yes | League of Legends match id, such as lol-off-nova2026-bo3-134818, from lol/matches-upcoming, lol/matches-past or lol/search. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
[
  {
    "duration": 1829,
    "gameId": "lol-off-nova2026-bo3-134818_g1",
    "gameNumber": 1,
    "players": [
      {
        "advancedMetricCoverage": {
          "hasCampsStolen": false,
          "hasLaningAt15": false,
          "hasSoloKills": false
        },
        "advancedMetrics": {
          "campsStolen": null,
          "csd15": null,
          "gd15": null,
          "soloKills": null,
          "xpd15": null
        },
        "assists": 4,
        "campsStolen": null,
        "champion": "Gnar",
        "championId": 150,
        "championName": "Gnar",
        "cs": 219,
        "csDiffAt15": null,
        "csPerMin": 7.18,
        "csPerMinute": 7.18,
        "csd15": null,
        "damage": 21730,
        "damageDealt": 21730,
        "damagePerMin": 712.85,
        "damageShare": 0.2932,
        "damageTaken": null,
        "deaths": 5,
        "derivedStatsStatus": {
          "durationSeconds": 1829,
          "explanations": {}
        },
        "final": true,
        "finalStatsAvailable": true,
        "firstBlood": false,
        "gd15": null,
        "gold": 10249,
        "goldDiffAt15": null,
        "goldPerMin": 336.22,
        "goldPerMinute": 336.22,
        "goldShare": 0.1908,
        "id": "25e08e57-5cc5-4fa5-acba-0d79693725b3",
        "items": null,
        "jungleProximity": null,
        "kda": 0.8,
        "keystone": {
          "id": 8021,
          "name": "Fleet Footwork"
        },
        "keystoneId": 8021,
        "keystoneName": "Fleet Footwork",
        "killParticipation": 0.3636,
        "kills": 0,
        "loadoutStatus": {
          "runes": "single_source",
          "runesSource": "cito",
          "spells": "single_source",
          "spellsSource": "cito"
        },
        "lolPlayerId": null,
        "monsterKillsEnemyJungle": null
      }
    ],
    "statsSettled": true,
    "statsStatus": "final",
    "teams": {
      "blue": {
        "bans": [
          "Bard"
        ],
        "barons": 0,
        "dragons": 0,
        "gold": 53730,
        "heralds": 0,
        "inhibitors": 0,
        "kills": 11,
        "name": "SK Gaming Avarosa",
        "picks": [
          "Nocturne"
        ],
        "shortName": null,
        "slug": "sk-gaming-avarosa",
        "towers": 2
      },
      "red": {
        "bans": [
          "Lulu"
        ],
        "barons": 2,
        "dragons": 4,
        "gold": 65513,
        "heralds": 1,
        "inhibitors": 2,
        "kills": 24,
        "name": "Vitality Rising Bees",
        "picks": [
          "Orianna"
        ],
        "shortName": "VRB",
        "slug": "vitality-rising-bees",
        "towers": 10
      }
    },
    "winnerSlug": "vitality-rising-bees",
    "winningSide": "red"
  }
]
```

### Response fields

| Field | Meaning |
|---|---|
| `[].gameId` | Unique string identifier for a specific game within the match series. |
| `[].duration` | Length of the game expressed in total seconds. |
| `[].winnerSlug` | Slug identifier of the team that won the specific game. |
| `[].players[].playerName` | The in-game name or handle of the participant. |
| `[].players[].championName` | The name of the champion played by the participant. |
| `[].players[].csPerMinute` | Creep score secured per minute of game duration as a floating-point number. |
| `[].players[].damageShare` | Proportion of total team champion damage dealt by the player, represented as a decimal fraction between 0 and 1. |
| `[].players[].keystone.name` | Name of the primary keystone rune selected by the player. |
| `[].players[].visionScore` | The cumulative vision score earned by the player during the game. |
| `[].teams.blue.kills` | Total champion kills scored by the blue side team in the game. |

### Notes

- The input match_id can be obtained from endpoints such as [cito/lol-matches-past](lol-matches-past.md) or [cito/lol-search](lol-search.md).
- Responses are formatted as an array where each object corresponds to a single game in the series (e.g., game 1, game 2).
- Early-game laning differential fields such as csd15, gd15, and xpd15 may return null if advanced metrics are unavailable for the match.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/lol-match-player-stats.json`](../../../catalog/models/cito/lol-match-player-stats.json) · Store page: https://www.sandbase.ai/model/cito/lol-match-player-stats
