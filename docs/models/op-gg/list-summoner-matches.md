# OP.GG List Summoner Matches API: pricing, parameters and code examples

`op-gg/list-summoner-matches` · data API · OP.GG · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/op-gg.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=op-gg%2Flist-summoner-matches#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Recent performance of one player; take `id` and `created_at` of a game into get_match_detail for all ten players.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=op-gg%2Flist-summoner-matches#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=op-gg%2Flist-summoner-matches#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "op-gg/list-summoner-matches", "region": "na", "riot_id": "Doublelift#NA01"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('op-gg/list-summoner-matches', {'region': 'na', 'riot_id': 'Doublelift#NA01'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("op-gg/list-summoner-matches", {
  "region": "na",
  "riot_id": "Doublelift#NA01"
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
	result, err := c.Run(ctx, "op-gg/list-summoner-matches", sandbase.Params{
		"region": "na",
		"riot_id": "Doublelift#NA01",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/op-gg/list-summoner-matches` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Number of newest games, 5 to 20 (the range the source accepts).  |
| `region` | string | yes | Game region as op.gg writes it (lower-case path form), case-insensitive: na, euw, eune, kr, jp, br, las, lan, ru, tr, oce, sea, tw, vn, me. Pattern: ^[A-Za-z]{2,4}$.  |
| `riot_id` | string | yes | Riot ID as `gameName#tagLine`, e.g. `Ablazeolive#NA1`. Case-insensitive.  |

## Details

This API retrieves between 5 and 20 of the most recent League of Legends matches for a specified summoner. Each match record includes game metadata and the target player's individual performance, such as champion played, items, KDA, damage, and OP score ranking. Requests require a region code, Riot ID, and an optional result limit.

### Use cases

- Displaying a player's recent match history and win-loss streak on a profile dashboard.
- Tracking a summoner's recently played champions, lane positions, and item build paths.
- Evaluating recent performance trends using OP score ratings and match KDA statistics.
- Extracting match IDs and creation timestamps to query detailed ten-player game breakdowns.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/op-gg/list-summoner-matches" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"limit": 5, "region": "na", "riot_id": "Doublelift#NA01"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Number of newest games, 5 to 20 (the range the source accepts). |
| `region` | string | Yes | Game region as op.gg writes it (lower-case path form), case-insensitive: na, euw, eune, kr, jp, br, las, lan, ru, tr, oce, sea, tw, vn, me. Pattern: ^[A-Za-z]{2,4}$. |
| `riot_id` | string | Yes | Riot ID as `gameName#tagLine`, e.g. `Ablazeolive#NA1`. Case-insensitive. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "limit": 5,
  "matches": [
    {
      "average_tier": {
        "division": 1,
        "tier": "GRANDMASTER"
      },
      "created_at": "2026-12-28T12:58:41+09:00",
      "game_length_second": 1382,
      "game_map": "SUMMONERS_RIFT",
      "game_type": "SOLORANKED",
      "id": "GxPAupm-wDmu6FoKW7CHJB0Skodj1gMIC289j_0NhrM=",
      "player": {
        "champion_id": 221,
        "champion_name": "Zeri",
        "is_target": null,
        "item_names": [
          "Doran's Bow"
        ],
        "items": [
          1086
        ],
        "position": "ADC",
        "spells": [
          4
        ],
        "stats": {
          "assist": 7,
          "champion_level": 14,
          "death": 3,
          "gold_earned": 12655,
          "kill": 6,
          "largest_killing_spree": 3,
          "largest_multi_kill": 1,
          "minion_kill": 232,
          "neutral_minion_kill": 12,
          "op_score": 7.35,
          "op_score_rank": 2,
          "result": "WIN",
          "total_damage_dealt_to_champions": 11723,
          "total_damage_taken": 13502,
          "vision_wards_bought_in_game": 1,
          "ward_place": 8
        },
        "summoner": {
          "game_name": "Doublelift",
          "puuid": "u8t2CfocyGKreqYaW9xHwk1qE3L82aCYrOeacNyNhg_mBC4LEhHKhy0-JygUI8gTKZzz6KlgNOM44g",
          "tag_line": "NA01"
        },
        "team_key": "BLUE"
      },
      "url": "https://op.gg/lol/summoners/na/Doublelift-NA01"
    }
  ],
  "observed_at_ms": 1798478493399,
  "region": "na",
  "riot_id": "Doublelift#NA01",
  "source": {
    "server": "https://mcp-api.op.gg/mcp",
    "tool": "lol_list_summoner_matches"
  },
  "url": "https://op.gg/lol/summoners/na/Doublelift-NA01"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matches[].id` | Unique match identifier string used to query full game details. |
| `matches[].created_at` | Game creation timestamp formatted as an ISO 8601 string with time zone offset. |
| `matches[].game_length_second` | Total duration of the game in seconds. |
| `matches[].average_tier.tier` | Average competitive matchmaking tier of the lobby, such as GRANDMASTER. |
| `matches[].player.champion_name` | Name of the champion selected by the summoner for the match. |
| `matches[].player.position` | Assigned lane or role for the player, such as ADC or MID. |
| `matches[].player.stats.result` | Outcome of the match for the target player, indicating WIN or LOSE. |
| `matches[].player.stats.op_score` | Proprietary performance rating calculated for the player on a 0 to 10 scale. |
| `matches[].player.stats.op_score_rank` | Performance ranking of the player relative to all ten participants in the game, from 1 to 10. |
| `matches[].player.items[]` | Array of numeric item IDs present in the player's inventory at the end of the match. |

### Notes

- The `limit` parameter only accepts integers between 5 and 20; pagination into older historical matches is not supported.
- The `riot_id` must follow the `gameName#tagLine` format and is case-insensitive, returning a `not_found` error if the player does not exist.
- To look up valid player identifiers across regions, use [op-gg/search-summoners](search-summoners.md), or check high-level player stats via [op-gg/get-summoner-profile](get-summoner-profile.md).
- Data comes from OP.GG and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/op-gg/list-summoner-matches.json`](../../../catalog/models/op-gg/list-summoner-matches.json) · Store page: https://www.sandbase.ai/model/op-gg/list-summoner-matches
