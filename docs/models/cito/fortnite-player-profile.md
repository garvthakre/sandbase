# Cito Fortnite Player Profile API: pricing, parameters and code examples

`cito/fortnite-player-profile` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Ffortnite-player-profile#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get one Fortnite competitive player's profile: org, region, earnings and tournament record.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ffortnite-player-profile#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ffortnite-player-profile#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/fortnite-player-profile", "player": "bugha"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/fortnite-player-profile', {'player': 'bugha'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/fortnite-player-profile", {
  "player": "bugha"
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
	result, err := c.Run(ctx, "cito/fortnite-player-profile", sandbase.Params{
		"player": "bugha",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/fortnite-player-profile` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `player` | string | yes | Player slug or id, such as bugha, from fortnite/search.  |

## Details

Returns profile information, tournament earnings, battle pass history, and game mode performance statistics for a single Fortnite player. The request requires a player slug or ID string passed in the player parameter.

### Use cases

- Displaying competitive tournament earnings and placement totals on esports player profiles.
- Comparing win rates, kill-to-death ratios, and matches played across specific game modes like solo, duo, and ranked.
- Auditing past battle pass level progression across different Fortnite seasons.
- Looking up verified player details such as real names, home countries, and organization affiliations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/fortnite-player-profile" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"player": "bugha"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `player` | string | Yes | Player slug or id, such as bugha, from fortnite/search. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "accountId": "33f85e8ed7124d15ae29cfaf53340239",
  "availability": {
    "bests": true,
    "matches": true,
    "overview": true,
    "seasons": true
  },
  "country": "United States",
  "coverageStartedAt": "2026-05-27T17:21:12.419Z",
  "currentOrg": null,
  "displayName": "Bugha",
  "earnings": {
    "bestPlacement": 1,
    "firstPlaceCount": 43,
    "highestEarning": 3000000,
    "top10Count": 286,
    "total": 4234570.45,
    "tournamentCount": 436
  },
  "freshness_status": "stale",
  "lastSnapshotAt": "2026-05-29T01:06:12.810Z",
  "last_updated": "2026-05-29T01:06:12.810Z",
  "message": null,
  "missing_fields": [],
  "playerId": "c995e543-d2ad-46a8-8694-c48d03ab28af",
  "realName": "Kyle Giersdorf",
  "stats": {
    "battlePassLevels": [
      {
        "battlePassLevel": 4727,
        "seasonKey": "s40",
        "seasonNumber": 40
      }
    ],
    "modes": {
      "duo": {
        "deaths": 1531,
        "kd": 2.11,
        "kills": 3225,
        "matches": 1617,
        "minutesPlayed": 11910,
        "playersOutlived": 84645,
        "score": 307005,
        "top10": 0,
        "top12": 495,
        "top25": 0,
        "top3": 0,
        "top5": 241,
        "top6": 0,
        "winRate": 5.32,
        "wins": 86
      },
      "ltm": null,
      "og": {
        "deaths": 2011,
        "kd": 1.9,
        "kills": 3821,
        "matches": 2116,
        "minutesPlayed": 14760,
        "playersOutlived": 92890,
        "score": 386232,
        "top10": 9,
        "top12": 369,
        "top25": 24,
        "top3": 93,
        "top5": 161,
        "top6": 171,
        "winRate": 4.96,
        "wins": 105
      },
      "overall": {
        "deaths": 5885,
        "kd": 1.97,
        "kills": 11586,
        "matches": 6211,
        "minutesPlayed": 45125,
        "playersOutlived": 306840,
        "score": 1158211,
        "top10": 152,
        "top12": 960,
        "top25": 301,
        "top3": 304,
        "top5": 448,
        "top6": 492,
        "winRate": 5.25,
        "wins": 326
      },
      "rankedDuo": {
        "deaths": 383,
        "kd": 1.23,
        "kills": 473,
        "matches": 390,
        "minutesPlayed": 2831,
        "playersOutlived": 19564,
        "score": 63573,
        "top10": 0,
        "top12": 95,
        "top25": 0,
        "top3": 0,
        "top5": 45,
        "top6": 0,
        "winRate": 1.79,
        "wins": 7
      },
      "rankedSolo": {
        "deaths": 85,
        "kd": 1.46,
        "kills": 124,
        "matches": 87,
        "minutesPlayed": 580,
        "playersOutlived": 4391,
        "score": 14574,
        "top10": 12,
        "top12": 0,
        "top25": 28,
        "top3": 0,
        "top5": 0,
        "top6": 0,
        "winRate": 2.3,
        "wins": 2
      },
      "rankedSquad": null,
      "rankedTrio": {
        "deaths": 270,
        "kd": 1.16,
        "kills": 313,
        "matches": 275,
        "minutesPlayed": 2000,
        "playersOutlived": 13351,
        "score": 42773,
        "top10": 0,
        "top12": 0,
        "top25": 0,
        "top3": 24,
        "top5": 0,
        "top6": 44,
        "winRate": 1.82,
        "wins": 5
      },
      "rankedZeroBuildDuo": null,
      "rankedZeroBuildSolo": null,
      "rankedZeroBuildSquad": null,
      "rankedZeroBuildTrio": null,
      "reload": {
        "deaths": 5,
        "kd": 0,
        "kills": 0,
        "matches": 9,
        "minutesPlayed": 127,
        "playersOutlived": 0,
        "score": 1783,
        "top10": 0,
        "top12": 0,
        "top25": 0,
        "top3": 9,
        "top5": 0,
        "top6": 9,
        "winRate": 44.44,
        "wins": 4
      },
      "solo": {
        "deaths": 800,
        "kd": 1.72,
        "kills": 1378,
        "matches": 822,
        "minutesPlayed": 5275,
        "playersOutlived": 42741,
        "score": 141192,
        "top10": 131,
        "top12": 0,
        "top25": 249,
        "top3": 0,
        "top5": 0,
        "top6": 0,
        "winRate": 2.68,
        "wins": 22
      },
      "squad": {
        "deaths": 621,
        "kd": 2.76,
        "kills": 1711,
        "matches": 698,
        "minutesPlayed": 5802,
        "playersOutlived": 38678,
        "score": 155405,
        "top10": 0,
        "top12": 0,
        "top25": 0,
        "top3": 134,
        "top5": 0,
        "top6": 205,
        "winRate": 11.03,
        "wins": 77
      },
      "trio": {
        "deaths": 178,
        "kd": 3.01,
        "kills": 536,
        "matches": 195,
        "minutesPlayed": 1812,
        "playersOutlived": 10422,
        "score": 44793,
        "top10": 0,
        "top12": 0,
        "top25": 0,
        "top3": 44,
        "top5": 0,
        "top6": 63,
        "winRate": 8.72,
        "wins": 17
      },
      "zeroBuildDuo": {
        "deaths": 0,
        "kd": 4,
        "kills": 4,
        "matches": 1,
        "minutesPlayed": 19,
        "playersOutlived": 96,
        "score": 685,
        "top10": 0,
        "top12": 1,
        "top25": 0,
        "top3": 0,
        "top5": 1,
        "top6": 0,
        "winRate": 100,
        "wins": 1
      },
      "zeroBuildSolo": null,
      "zeroBuildSquad": null,
      "zeroBuildTrio": {
        "deaths": 1,
        "kd": 1,
        "kills": 1,
        "matches": 1,
        "minutesPlayed": 9,
        "playersOutlived": 62,
        "score": 196,
        "top10": 0,
        "top12": 0,
        "top25": 0,
        "top3": 0,
        "top5": 0,
        "top6": 0,
        "winRate": 0,
        "wins": 0
      }
    },
    "overall": {
      "deaths": 5885,
      "kd": 1.97,
      "kills": 11586,
      "matches": 6211,
      "minutesPlayed": 45125,
      "playersOutlived": 306840,
      "score": 1158211,
      "top10": 152,
      "top12": 960,
      "top25": 301,
      "top3": 304,
      "top5": 448,
      "top6": 492,
      "winRate": 5.25,
      "wins": 326
    }
  },
  "tracked": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `displayName` | The public in-game handle or display name of the player. |
| `realName` | The full real-world name of the player, or null if unrecorded. |
| `earnings.total` | Cumulative prize money earned across competitive tournaments in USD. |
| `earnings.firstPlaceCount` | Total count of competitive tournaments where the player finished in first place. |
| `stats.battlePassLevels[].battlePassLevel` | Numerical level attained on the battle pass during the specified season. |
| `stats.modes.overall.kd` | Calculated kill-to-death ratio across all tracked gameplay modes. |
| `stats.modes.overall.winRate` | Percentage of total matches won across all gameplay modes. |
| `freshness_status` | State of the snapshot data freshness, such as 'stale'. |

### Notes

- Player slugs or IDs can be discovered using [cito/fortnite-search](fortnite-search.md).
- Specific mode statistics return null if the player has no recorded match history in that mode.
- All date and time values, such as last_updated and coverageStartedAt, are formatted as ISO 8601 UTC strings.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/fortnite-player-profile.json`](../../../catalog/models/cito/fortnite-player-profile.json) · Store page: https://www.sandbase.ai/model/cito/fortnite-player-profile
