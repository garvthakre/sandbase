# Cito Cs2 Player Stats API: pricing, parameters and code examples

`cito/cs2-player-stats` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fcs2-player-stats#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get one Counter-Strike 2 player's career totals and a stat line for each map played, newest first, with the map name, so recent form on one map (Dust2, Mirage) can be compared.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcs2-player-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcs2-player-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/cs2-player-stats", "player": "zywoo"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/cs2-player-stats', {'player': 'zywoo'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/cs2-player-stats", {
  "player": "zywoo"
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
	result, err := c.Run(ctx, "cito/cs2-player-stats", sandbase.Params{
		"player": "zywoo",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/cs2-player-stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number, from 1.  |
| `limit` | number |  | Rows per page, 1 to 100. Default 25.  |
| `player` | string | yes | Player id or slug, such as cs2-player-11893 or zywoo.  |

## Details

The Cito CS2 Player Stats API returns career aggregate metrics, situational clutch breakdown data, and a paginated list of map-by-map match logs for a Counter-Strike 2 player. It requires a player slug or ID and supports optional page and limit query parameters.

### Use cases

- Analyze a player's recent form and rating on specific competitive maps such as Inferno or Nuke.
- Evaluate clutch reliability across individual scenarios from 1v1 to 1v5.
- Assess entry-fragging ability by comparing career opening kills to opening deaths.
- Display chronological match history tables with ADR, KAST, and headshot percentages on player profile pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/cs2-player-stats" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"player": "zywoo"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `player` | string | Yes | Player id or slug, such as cs2-player-11893 or zywoo. |
| `limit` | number | No | Rows per page, 1 to 100. Default 25. |
| `page` | number | No | Page number, from 1. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "clutches": {
    "attempts": 324,
    "byType": {
      "1v1": {
        "attempts": 42,
        "winPercent": 73.8,
        "wins": 31
      },
      "1v2": {
        "attempts": 76,
        "winPercent": 28.9,
        "wins": 22
      },
      "1v3": {
        "attempts": 82,
        "winPercent": 12.2,
        "wins": 10
      },
      "1v4": {
        "attempts": 72,
        "winPercent": 2.8,
        "wins": 2
      },
      "1v5": {
        "attempts": 52,
        "winPercent": 1.9,
        "wins": 1
      }
    },
    "dataAvailable": true,
    "source": "cito",
    "winPercent": 20.4,
    "wins": 66
  },
  "flashAssists": {
    "flashAssists": 156,
    "source": "cito"
  },
  "hasNext": true,
  "limit": 100,
  "maps": [
    {
      "adr": 68.2,
      "assists": 2,
      "deaths": 14,
      "firstDeaths": 1,
      "firstKills": 0,
      "headshotPercent": 0.6471,
      "headshots": 11,
      "kast": 0.8,
      "kills": 17,
      "mapId": "cs2-match-2400791-map-2",
      "mapName": "Inferno",
      "mapNumber": 2,
      "matchId": "cs2-match-2400791",
      "playerId": "cs2-player-11893",
      "playerName": "ZywOo",
      "plusMinus": 3,
      "rating": 1.04,
      "startsAt": "2026-12-11T09:00:00.000Z",
      "teamId": "cs2-team-9565",
      "teamName": "Vitality"
    }
  ],
  "page": 1,
  "playerId": "cs2-player-11893",
  "total": 679,
  "totalPages": 7,
  "totals": {
    "assists": 3252,
    "assistsCoverage": 0.941,
    "assistsRecorded": 3252,
    "deaths": 8842,
    "headshotPercent": 0.4281,
    "headshotPercentMapAverage": 0.4319,
    "headshots": 5475,
    "headshotsCoverage": 1,
    "headshotsRecorded": 5475,
    "kills": 12788,
    "matches": 292,
    "openingDeaths": 1178,
    "openingDeathsRecorded": 1178,
    "openingDuelCoverage": 0.971,
    "openingKills": 2024,
    "openingKillsRecorded": 2024
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `clutches.byType.1v1.winPercent` | Percentage of 1v1 clutch situations won by the player. |
| `totals.kills` | Total career kills recorded across all tracked matches. |
| `totals.openingKills` | Total number of opening duel kills secured across recorded matches. |
| `maps[].mapName` | Name of the map played, such as Inferno or Nuke. |
| `maps[].adr` | Average damage per round dealt by the player during the map. |
| `maps[].kast` | Percentage of rounds where the player had a kill, assist, survived, or was traded, represented as a decimal from 0 to 1. |
| `maps[].rating` | Calculated performance rating for the player on that map. |
| `maps[].startsAt` | ISO 8601 UTC timestamp indicating when the map started. |

### Notes

- Pass a player slug like 'zywoo' or an ID like 'cs2-player-11893'; you can look up player identifiers using [cito/cs2-search](cs2-search.md).
- Map listings are paginated using the 'page' parameter (starting at 1) and 'limit' (1 to 100, default 25).
- For granular per-match player performance and round outcomes, see [cito/cs2-match-player-stats](cs2-match-player-stats.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/cs2-player-stats.json`](../../../catalog/models/cito/cs2-player-stats.json) · Store page: https://www.sandbase.ai/model/cito/cs2-player-stats
