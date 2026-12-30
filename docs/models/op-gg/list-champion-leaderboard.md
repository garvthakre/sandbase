# OP.GG List Champion Leaderboard API: pricing, parameters and code examples

`op-gg/list-champion-leaderboard` · data API · OP.GG · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/op-gg.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=op-gg%2Flist-champion-leaderboard#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find high-elo players of a champion to study; take `riot_id` into get_summoner_profile or list_summoner_matches.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=op-gg%2Flist-champion-leaderboard#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=op-gg%2Flist-champion-leaderboard#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "op-gg/list-champion-leaderboard", "champion": "Twisted Fate", "region": "na"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('op-gg/list-champion-leaderboard', {'champion': 'Twisted Fate', 'region': 'na'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("op-gg/list-champion-leaderboard", {
  "champion": "Twisted Fate",
  "region": "na"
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
	result, err := c.Run(ctx, "op-gg/list-champion-leaderboard", sandbase.Params{
		"champion": "Twisted Fate",
		"region": "na",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/op-gg/list-champion-leaderboard` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `region` | string | yes | Game region as op.gg writes it (lower-case path form), case-insensitive: na, euw, eune, kr, jp, br, las, lan, ru, tr, oce, sea, tw, vn, me. Pattern: ^[A-Za-z]{2,4}$.  |
| `champion` | string | yes | Champion name as displayed (`Twisted Fate`, `Kai'Sa`) or in the MCP server's UPPER_SNAKE_CASE (`TWISTED_FATE`, `KAISA`). Spaces become `_`, apostrophes are dropped, case is ignored.  |

## Details

Returns a ranked list of top Master+ League of Legends players for a specified champion within a given region. It requires the champion name and regional server code. Output includes player identifiers, account levels, competitive queue ranks, and cumulative season performance statistics on that champion.

### Use cases

- Identify top-ranked one-trick and specialist players for a specific champion to study high-elo gameplay.
- Extract player Riot IDs or PUUIDs to feed into [op-gg/get-summoner-profile](get-summoner-profile.md) for detailed player history.
- Benchmark season-wide champion statistics such as win rates, KDA ratios, and OP scores against regional leaders.
- Pull high-elo summoner accounts to retrieve recent match replays using [op-gg/list-summoner-matches](list-summoner-matches.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/op-gg/list-champion-leaderboard" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"champion": "Twisted Fate", "region": "na"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `champion` | string | Yes | Champion name as displayed (`Twisted Fate`, `Kai'Sa`) or in the MCP server's UPPER_SNAKE_CASE (`TWISTED_FATE`, `KAISA`). Spaces become `_`, apostrophes are dropped, case is ignored. |
| `region` | string | Yes | Game region as op.gg writes it (lower-case path form), case-insensitive: na, euw, eune, kr, jp, br, las, lan, ru, tr, oce, sea, tw, vn, me. Pattern: ^[A-Za-z]{2,4}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "champion": "TWISTED_FATE",
  "champion_id": 4,
  "count": 10,
  "observed_at_ms": 1798476012074,
  "players": [
    {
      "champion_stats": {
        "assist": 10113,
        "champion_id": 4,
        "death": 4170,
        "kill": 5506,
        "lose": 512,
        "op_score": 6129,
        "play": 1053,
        "win": 541
      },
      "game_name": "Espir",
      "league_stats": [
        {
          "division": 1,
          "game_type": "SOLORANKED",
          "lose": 586,
          "lp": 956,
          "tier": "MASTER",
          "win": 586
        }
      ],
      "level": 835,
      "puuid": "xSdaJLf1BY5OtIs0OQWZor8IfAZQQxwFK47q-lqfo7xL-OPr0pgo-vJT5kdD1dkyj10UGJjMBEEapg",
      "rank": 1,
      "riot_id": "Espir#Aloha",
      "tag_line": "Aloha",
      "url": "https://op.gg/lol/summoners/na/Espir-Aloha"
    }
  ],
  "region": "na",
  "source": {
    "server": "https://mcp-api.op.gg/mcp",
    "tool": "lol_list_champion_leaderboard"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `champion` | Normalized champion identifier formatted in upper snake case. |
| `champion_id` | Internal numeric identifier for the champion. |
| `count` | Total number of player records returned in the leaderboard response. |
| `observed_at_ms` | Unix timestamp in milliseconds when the leaderboard data was captured. |
| `players[].rank` | Player's 1-based leaderboard position for this champion in the selected region. |
| `players[].riot_id` | Player's public Riot ID combining game name and tag line separated by a hash. |
| `players[].puuid` | Riot Games universally unique player account identifier. |
| `players[].champion_stats.play` | Total number of season games played by the summoner on this specific champion. |
| `players[].champion_stats.op_score` | Aggregated proprietary OP.GG performance score for the player on this champion. |
| `players[].league_stats[].lp` | Current League Points held by the player in the specified ranked queue. |

### Notes

- The `champion` parameter accepts standard display names (e.g., `Twisted Fate`, `Kai'Sa`) or upper snake case (`TWISTED_FATE`); spaces convert to underscores and apostrophes are dropped automatically.
- The `region` parameter expects a lowercase short code matching `^[A-Za-z]{2,4}$` (e.g., `na`, `euw`, `kr`).
- Requesting an invalid or unrecognized champion name returns a `not_found` error status.
- Retrieve full player histories and current match logs by passing `players[].riot_id` into [op-gg/get-summoner-profile](get-summoner-profile.md) or [op-gg/list-summoner-matches](list-summoner-matches.md).
- Data comes from OP.GG and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/op-gg/list-champion-leaderboard.json`](../../../catalog/models/op-gg/list-champion-leaderboard.json) · Store page: https://www.sandbase.ai/model/op-gg/list-champion-leaderboard
