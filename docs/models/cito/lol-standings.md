# Cito Lol Standings API: pricing, parameters and code examples

`cito/lol-standings` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Flol-standings#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get the current standings table of one League of Legends league: rank, wins and losses per team.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Flol-standings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Flol-standings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/lol-standings", "league": "lol-lck"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/lol-standings', {'league': 'lol-lck'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/lol-standings", {
  "league": "lol-lck"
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
	result, err := c.Run(ctx, "cito/lol-standings", sandbase.Params{
		"league": "lol-lck",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/lol-standings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `league` | string | yes | League id or slug, such as lol-lck, lcs or lec.  |

## Details

This API returns the current split standings table for a specified League of Legends tournament. It requires a league identifier or slug, such as 'lol-lck', 'lcs', or 'lec'. The response includes team rankings, overall series and individual game records, win rates, and group assignments.

### Use cases

- Display an updated League of Legends split leaderboard on an esports news portal.
- Track team win rates and map differential statistics for post-match editorial recaps.
- Calculate playoff qualification cutoffs based on current points and group placements.
- Feed current league rankings into match prediction models alongside historical stats.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/lol-standings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"league": "lol-lck"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `league` | string | Yes | League id or slug, such as lol-lck, lcs or lec. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "leagueId": "lol-lck",
  "leagueName": "LCK",
  "rankings": [
    {
      "gameDiff": 4,
      "gameLosses": 8,
      "gameWinRate": 0.6,
      "gameWins": 12,
      "group": "Legend Group",
      "losses": 2,
      "mapDiff": 4,
      "orgSlug": "dk",
      "points": 6,
      "rank": 1,
      "teamName": "Dplus KIA",
      "winRate": 0.75,
      "wins": 6
    }
  ],
  "reproducibleFromMatches": true,
  "stage": "Groups",
  "tournamentId": "lol-lck_split_3_2026"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `leagueId` | Unique slug or identifier of the league queried, such as 'lol-lck'. |
| `tournamentId` | Specific identifier for the current split or tournament stage. |
| `stage` | Current competition stage for these standings, such as 'Groups'. |
| `rankings[].rank` | Current position of the team in the standings table. |
| `rankings[].teamName` | Display name of the competing organization. |
| `rankings[].group` | Sub-group or division name within the stage, such as 'Legend Group'. |
| `rankings[].wins` | Total series wins accumulated by the team during the split. |
| `rankings[].losses` | Total series losses accumulated by the team during the split. |
| `rankings[].winRate` | Series win percentage expressed as a decimal value from 0 to 1. |
| `rankings[].gameDiff` | Net difference between individual games won and lost across all series. |

### Notes

- Requires the 'league' parameter passed as a string identifier or slug (e.g., 'lol-lck', 'lcs', or 'lec').
- If you need to find league slugs or team identifiers, use [cito/lol-search](lol-search.md).
- To inspect specific series that contribute to these standings, query [cito/lol-tournament-matches](lol-tournament-matches.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/lol-standings.json`](../../../catalog/models/cito/lol-standings.json) · Store page: https://www.sandbase.ai/model/cito/lol-standings
