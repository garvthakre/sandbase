# ESPN Player Season Stats API: pricing, parameters and code examples

`espn/player-season-stats` · data API · ESPN · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/espn.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=espn%2Fplayer-season-stats#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull soccer player season metrics across offensive, defensive, and goalkeeping categories by athlete ID, league slug, and season year.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=espn%2Fplayer-season-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=espn%2Fplayer-season-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "espn/player-season-stats", "athlete_id": "142200", "league": "ger.1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('espn/player-season-stats', {'athlete_id': '142200', 'league': 'ger.1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("espn/player-season-stats", {
  "athlete_id": "142200",
  "league": "ger.1"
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
	result, err := c.Run(ctx, "espn/player-season-stats", sandbase.Params{
		"athlete_id": "142200",
		"league": "ger.1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/espn/player-season-stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sport` | string |  | Only `soccer` (football): ESPN's statistics feed this reads differs for other sports. Optional.  |
| `league` | string | yes | ESPN football (soccer) league slug: eng.1 Premier League, ger.1 Bundesliga, ger.2 2. Bundesliga, ger.dfb_pokal DFB-Pokal, aut.1 Austrian Bundesliga, esp.1 LALIGA, ita.1 Serie A, fra.1 Ligue 1, ned.1 Eredivisie, por.1,…  |
| `season` | number |  | Season start year (2025 = 2025-26). Default: ESPN's current season.  |
| `athlete_id` | string | yes | ESPN athlete id (from leaders / roster / search / event key plays). Pattern: ^[0-9]+$.  |

## Details

Returns a football (soccer) player's detailed season statistics for a specific competition, organized into defensive, general, offensive, and goalkeeping categories. It requires an athlete ID and league slug, with an optional season year and sport parameter. You also get basic biographical context including player name, position, and club team ID.

### Use cases

- Displaying comprehensive player performance profiles across an entire domestic or continental campaign.
- Evaluating specific metrics such as blocked shots, tackles, and appearances for scouting and match analysis.
- Comparing outfield or goalkeeper statistics between different seasons for a given player.
- Enriching player profile cards alongside biographical data retrieved from other endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/espn/player-season-stats" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"athlete_id": "142200", "league": "ger.1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `athlete_id` | string | Yes | ESPN athlete id (from leaders / roster / search / event key plays). Pattern: ^[0-9]+$. |
| `league` | string | Yes | ESPN football (soccer) league slug: eng.1 Premier League, ger.1 Bundesliga, ger.2 2. Bundesliga, ger.dfb_pokal DFB-Pokal, aut.1 Austrian Bundesliga, esp.1 LALIGA, ita.1 Serie A, fra.1 Ligue 1, ned.1 Eredivisie, por.1, usa.1 MLS, mex.1, uefa.champions, uefa.europa, uefa.europa.conf (from `leagues` with sport soccer). Pattern: ^[a-z0-9][a-z0-9._-]*$. |
| `season` | number | No | Season start year (2025 = 2025-26). Default: ESPN's current season. |
| `sport` | string | No | Only `soccer` (football): ESPN's statistics feed this reads differs for other sports. Optional. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "athlete": {
    "athlete_id": "142200",
    "display_name": "Harry Kane",
    "position": "F",
    "team_id": "132"
  },
  "categories": [
    {
      "display_name": "Defensive",
      "name": "defensive",
      "stats": [
        {
          "abbreviation": "SHBLK",
          "display_name": "Shots Blocked",
          "display_value": "15",
          "name": "blockedShots",
          "value": 15
        }
      ]
    }
  ],
  "league": "ger.1",
  "note": "ESPN sends wins, draws, losses, winPct, avgRatingFromCorrespondent, avgRatingFromDataFeed, avgRatingFromEditor, avgRatingFromUser as 0 for a player with 10 a...",
  "observed_at_ms": 1797262455083,
  "season": {
    "year": 2026
  },
  "split": "Total",
  "sport": "soccer"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `athlete.athlete_id` | Unique numerical identifier for the player formatted as a string. |
| `athlete.display_name` | Full name of the athlete. |
| `athlete.position` | Field position abbreviation for the player, such as F for forward. |
| `athlete.team_id` | Unique identifier of the club the athlete represented during the given season. |
| `categories[].name` | Internal machine-readable name of the statistical group, such as defensive, general, or goalKeeping. |
| `categories[].stats[].name` | Internal metric name, such as appearances, blockedShots, or cleanSheet. |
| `categories[].stats[].value` | Numeric count or measurement for the metric, or null if the underlying feed lacks valid data. |
| `categories[].stats[].display_value` | Formatted string representation of the statistical value, or null. |
| `season.year` | Four-digit starting year representing the competition season. |
| `note` | Informational note explaining adjusted values, such as converting unrecorded ratings or match outcomes to null. |

### Notes

- Player IDs can be discovered using [espn/leaders](leaders.md) or [espn/roster](roster.md).
- Omitting the `season` parameter defaults to the current active season for the chosen league.
- Non-soccer sport values return an `invalid_input` error, while requesting a player, league, or season combination with no recorded stats returns `not_found`.
- Ratings and win/draw/loss counts that are sent as zero for active players are converted to `null` with a descriptive message in the `note` field.
- Data comes from ESPN and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/espn/player-season-stats.json`](../../../catalog/models/espn/player-season-stats.json) · Store page: https://www.sandbase.ai/model/espn/player-season-stats
