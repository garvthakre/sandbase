# Cito Valorant Player Matches API: pricing, parameters and code examples

`cito/valorant-player-matches` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fvalorant-player-matches#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List one Valorant pro player's recent matches, newest first.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fvalorant-player-matches#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fvalorant-player-matches#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/valorant-player-matches", "player": "tenz"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/valorant-player-matches', {'player': 'tenz'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/valorant-player-matches", {
  "player": "tenz"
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
	result, err := c.Run(ctx, "cito/valorant-player-matches", sandbase.Params{
		"player": "tenz",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/valorant-player-matches` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return, 1 to 100.  |
| `offset` | number |  | Rows to skip, for the next page.  |
| `player` | string | yes | Player id or handle slug, such as tenz, from valorant/players.  |

## Details

This API returns a list of recent competitive matches played by a specific Valorant professional player, sorted newest first. Requests require a player identifier or handle slug, with optional parameters for pagination limit and offset. Response payloads include series results, veto logs, and map-by-map player performance statistics.

### Use cases

- Displaying recent match logs and agent picks on a Valorant player profile page.
- Tracking a player's average combat score (ACS) and damage output (ADR) across recent tournaments.
- Comparing a player's individual performance across attacking and defending sides on specific maps.
- Monitoring match outcomes and map veto sequences for teams featuring a specific player.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/valorant-player-matches" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"player": "tenz"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `player` | string | Yes | Player id or handle slug, such as tenz, from valorant/players. |
| `limit` | number | No | Rows to return, 1 to 100. |
| `offset` | number | No | Rows to skip, for the next page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_more": true,
  "limit": 50,
  "matches": [
    {
      "best_of": "Bo3",
      "event_id": "val-event-3121",
      "event_name": "Red Bull Home Ground 2026",
      "id": "val-match-799368",
      "match_date": "2026-12-12T00:00:00.000Z",
      "patch": "Patch 13.10",
      "player_performance": {
        "agents": [
          "omen"
        ],
        "assists": 40,
        "avg_acs": 274.3,
        "avg_adr": 170.7,
        "avg_rating": 1.45,
        "deaths": 51,
        "fd": 10,
        "fk": 6,
        "kd_diff": 25,
        "kills": 76,
        "maps": [
          {
            "acs": 190,
            "adr": 119,
            "agent": "omen",
            "assists": 20,
            "deaths": 26,
            "fd": 6,
            "fk": 3,
            "hs_pct": "25%",
            "kast": "61%",
            "kills": 23,
            "map": "Haven",
            "performance": {
              "clutches": {
                "oneVFive": 0,
                "oneVFour": 0,
                "oneVOne": 1,
                "oneVThree": 0,
                "oneVTwo": 0,
                "one_v_five": 0,
                "one_v_four": 0,
                "one_v_one": 1,
                "one_v_three": 0,
                "one_v_two": 0
              },
              "defuses": 0,
              "econRating": 35,
              "econ_rating": 35,
              "multiKills": {
                "fiveK": 0,
                "fourK": 0,
                "threeK": 1,
                "twoK": 8
              },
              "multi_kills": {
                "fiveK": 0,
                "five_k": 0,
                "fourK": 0,
                "four_k": 0,
                "threeK": 1,
                "three_k": 1,
                "twoK": 8,
                "two_k": 8
              },
              "plants": 4
            },
            "rating": 0.94,
            "sides": {
              "attack": {
                "acs": 172,
                "adr": 108,
                "assists": 13,
                "deaths": 11,
                "fd": 4,
                "fk": 1,
                "fkFdDiff": -3,
                "fk_fd_diff": -3,
                "hsPct": "25%",
                "hs_pct": "25%",
                "kast": "61%",
                "kdDiff": 0,
                "kd_diff": 0,
                "kills": 11,
                "rating": 1.04
              },
              "defense": {
                "acs": 209,
                "adr": 130,
                "assists": 7,
                "deaths": 15,
                "fd": 2,
                "fk": 2,
                "fkFdDiff": 0,
                "fk_fd_diff": 0,
                "hsPct": "26%",
                "hs_pct": "26%",
                "kast": "61%",
                "kdDiff": -3,
                "kd_diff": -3,
                "kills": 12,
                "rating": 0.83
              }
            }
          }
        ],
        "maps_played": 3
      },
      "score": {
        "team1": 2,
        "team2": 1
      },
      "slug": "t1-vs-yfp-red-bull-home-ground-2026-d2",
      "stage_name": "Main Event–Day 2",
      "starts_at": "2026-12-12T00:20:00.000Z",
      "status": "Completed",
      "streams": [
        {
          "name": "Red Bull",
          "platform": "twitch",
          "type": "stream",
          "url": "https://www.twitch.tv/redbull"
        }
      ],
      "teams": {
        "team1_id": "val-team-14",
        "team1_name": "T1",
        "team1_slug": "t1",
        "team1_tag": "T1",
        "team2_id": "val-team-5038",
        "team2_name": "YFP",
        "team2_slug": "yfp",
        "team2_tag": "YFP"
      },
      "veto": [
        {
          "action": "ban",
          "map": "Lotus",
          "step": 1,
          "team": "T1"
        }
      ],
      "veto_text": "T1 ban Lotus; YFP ban Bind; T1 pick Haven; YFP pick Abyss; T1 ban Sunset; YFP ban Summit; Corrode remains",
      "winner_side": "team1"
    }
  ],
  "offset": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `has_more` | Boolean flag indicating whether more match records can be fetched using pagination. |
| `matches[].id` | Unique identifier for the match record. |
| `matches[].match_date` | ISO 8601 timestamp representing the date the match took place. |
| `matches[].player_performance.avg_acs` | Player's average combat score across all maps in the series. |
| `matches[].player_performance.avg_adr` | Player's average damage per round across all maps in the series. |
| `matches[].player_performance.maps[].map` | Name of the map played during the series, such as Haven or Abyss. |
| `matches[].player_performance.maps[].agent` | Character agent selected by the player for that specific map. |
| `matches[].teams.team1_name` | Display name of the first competing team in the match. |
| `matches[].veto_text` | Summary string detailing the sequential map picks and bans made by both teams. |

### Notes

- The player parameter accepts an ID or handle slug, which can be retrieved using [cito/valorant-players](valorant-players.md).
- Pagination is controlled using limit (accepting 1 to 100 rows) and offset parameters alongside the has_more indicator.
- Detailed series-wide scoreboard data for all participating players can be retrieved by matching the match id against [cito/valorant-match](valorant-match.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/valorant-player-matches.json`](../../../catalog/models/cito/valorant-player-matches.json) · Store page: https://www.sandbase.ai/model/cito/valorant-player-matches
