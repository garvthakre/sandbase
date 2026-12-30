# OP.GG Get Summoner Profile API: pricing, parameters and code examples

`op-gg/get-summoner-profile` · data API · OP.GG · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/op-gg.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=op-gg%2Fget-summoner-profile#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Identity and rank questions about one player; take `puuid` and `riot_id` from here.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=op-gg%2Fget-summoner-profile#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=op-gg%2Fget-summoner-profile#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "op-gg/get-summoner-profile", "region": "na", "riot_id": "Doublelift#NA01"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('op-gg/get-summoner-profile', {'region': 'na', 'riot_id': 'Doublelift#NA01'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("op-gg/get-summoner-profile", {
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
	result, err := c.Run(ctx, "op-gg/get-summoner-profile", sandbase.Params{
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

Same call via the path form: `POST /v1/api/op-gg/get-summoner-profile` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An op.gg profile URL such as `https://op.gg/lol/summoners/na/Ablazeolive-NA1`; alternative to `region` + `riot_id`.  |
| `region` | string |  | Game region as op.gg writes it (lower-case path form), case-insensitive: na, euw, eune, kr, jp, br, las, lan, ru, tr, oce, sea, tw, vn, me. Pattern: ^[A-Za-z]{2,4}$.  |
| `riot_id` | string |  | Riot ID as `gameName#tagLine`, e.g. `Ablazeolive#NA1`. Case-insensitive.  |

## Details

This API returns a player's OP.GG profile data, including their PUUID, summoner level, regional ladder rank, queue-specific ratings, peak tiers from previous seasons, and top played champions. Requests accept either a combination of `region` and `riot_id` (in `gameName#tagLine` format) or a direct OP.GG profile `url`.

### Use cases

- Retrieve a player's PUUID and canonical Riot ID to use with match history endpoints.
- Display a summoner's current solo queue and flex queue ranks, division, LP, and win-loss records.
- Showcase a player's most-played champions for the current season alongside aggregated kills, deaths, assists, and win rates.
- Track a player's historical rank milestones across completed competitive seasons.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/op-gg/get-summoner-profile" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"region": "na", "riot_id": "Doublelift#NA01"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `region` | string | No | Game region as op.gg writes it (lower-case path form), case-insensitive: na, euw, eune, kr, jp, br, las, lan, ru, tr, oce, sea, tw, vn, me. Pattern: ^[A-Za-z]{2,4}$. |
| `riot_id` | string | No | Riot ID as `gameName#tagLine`, e.g. `Ablazeolive#NA1`. Case-insensitive. |
| `url` | string | No | An op.gg profile URL such as `https://op.gg/lol/summoners/na/Ablazeolive-NA1`; alternative to `region` + `riot_id`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "game_name": "Doublelift",
  "ladder_rank": {
    "rank": 173,
    "total": 1744997
  },
  "league_stats": [
    {
      "division": 1,
      "game_type": "SOLORANKED",
      "is_hot_streak": false,
      "is_inactive": false,
      "lose": 619,
      "lp": 2219,
      "tier": "CHALLENGER",
      "updated_at": null,
      "win": 713
    }
  ],
  "level": 799,
  "most_champions": {
    "champions": [
      {
        "assist": 1828,
        "death": 1145,
        "id": 222,
        "kill": 1878,
        "lose": 109,
        "name": "Jinx",
        "op_score": 1644,
        "play": 260,
        "win": 151
      }
    ],
    "game_type": "RANKED",
    "lose": 619,
    "play": 1334,
    "season_id": 33,
    "win": 715
  },
  "observed_at_ms": 1798478484681,
  "previous_seasons": [
    {
      "division": 1,
      "lp": 939,
      "season_id": 31,
      "tier": "GRANDMASTER"
    }
  ],
  "profile_image_url": "https://opgg-static.akamaized.net/meta/images/profile_icons/profileIcon5177.jpg",
  "puuid": "u8t2CfocyGKreqYaW9xHwk1qE3L82aCYrOeacNyNhg_mBC4LEhHKhy0-JygUI8gTKZzz6KlgNOM44g",
  "region": "na",
  "renewable_at": "2026-12-29T02:02:56+09:00",
  "riot_id": "Doublelift#NA01",
  "source": {
    "server": "https://mcp-api.op.gg/mcp",
    "tool": "lol_get_summoner_profile"
  },
  "tag_line": "NA01",
  "updated_at": "2026-12-29T02:00:56+09:00",
  "url": "https://op.gg/lol/summoners/na/Doublelift-NA01"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `puuid` | Unique persistent player identifier string assigned by Riot Games. |
| `level` | Current summoner account level represented as an integer. |
| `ladder_rank.rank` | Current numerical position of the player on their regional solo queue ladder. |
| `league_stats[].game_type` | Queue identifier for the entry, such as SOLORANKED, FLEXRANKED, or ARENA. |
| `league_stats[].tier` | Ranked tier achieved in that queue (e.g., CHALLENGER), or null if unranked. |
| `league_stats[].lp` | Current League Points accumulated in the specified queue. |
| `most_champions.champions[].name` | Display name of a champion among the summoner's most-played picks in the active season. |
| `most_champions.champions[].play` | Total count of ranked games played on this champion during the active season. |
| `previous_seasons[].season_id` | Numeric identifier representing a previous competitive season. |
| `profile_image_url` | Full URL to the image asset for the player's active summoner icon. |

### Notes

- Lookups accept either a lowercase `region` combined with a `riot_id` (`gameName#tagLine`), or a full OP.GG profile `url`.
- If the requested player does not exist or cannot be located, the lookup returns `not_found`.
- Queues where the summoner has not placed return `null` for `tier`, `division`, `lp`, `win`, and `lose` inside `league_stats`.
- To retrieve individual match logs for a profile, supply the returned `puuid` to [op-gg/list-summoner-matches](list-summoner-matches.md).
- Data comes from OP.GG and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/op-gg/get-summoner-profile.json`](../../../catalog/models/op-gg/get-summoner-profile.json) · Store page: https://www.sandbase.ai/model/op-gg/get-summoner-profile
