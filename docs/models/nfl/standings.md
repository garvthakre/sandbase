# NFL.com Standings API: pricing, parameters and code examples

`nfl/standings` · data API · NFL.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nfl-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nfl%2Fstandings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The user asks who leads a division, a club's record, or playoff clinches for a given week.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nfl%2Fstandings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nfl%2Fstandings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nfl/standings"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nfl/standings', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nfl/standings", {});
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
	result, err := c.Run(ctx, "nfl/standings", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nfl/standings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `week` | number |  | Week number. Defaults to the current league week (required when `season` is not the current season).  |
| `season` | number |  | Season year (e.g. 2026). Defaults to the current league calendar season.  |
| `division` | string |  | Restrict to one division, e.g. 'NFC South' or 'AFC East' (case-insensitive). Pattern: ^([Aa][Ff][Cc]\|[Nn][Ff][Cc]) ([Ee][Aa][Ss][Tt]\|[Nn][Oo][Rr][Tt][Hh]\|[Ss][Oo][Uu][Tt][Hh]\|[Ww][Ee][Ss][Tt])$.  |
| `conference` | string |  | Restrict to one conference: AFC or NFC. Pattern: ^([Aa][Ff][Cc]\|[Nn][Ff][Cc])$.  |
| `season_type` | string |  | Season type: PRE, REG or POST (case-insensitive). Defaults to the current calendar phase, REG for other seasons. Pattern: ^([Pp][Rr][Ee]\|[Rr][Ee][Gg]\|[Pp][Oo][Ss][Tt])$.  |

## Details

This API returns NFL standings for all 32 teams as of a specific week, including overall, conference, division, home, and road records. Requests accept optional filters for conference, division, season year, season type, and week number. When omitted, queries default to the current active season, phase, and week.

### Use cases

- Check division and conference rankings to see which teams lead their groups.
- Track playoff clinch scenarios including division titles, first-round byes, and mathematical eliminations.
- Evaluate team win-loss splits across home, road, close games, and recent 5-game stretches.
- Look up historical weekly records and scoring differentials for any past NFL regular season.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nfl/standings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `conference` | string | No | Restrict to one conference: AFC or NFC. Pattern: ^([Aa][Ff][Cc]/[Nn][Ff][Cc])$. |
| `division` | string | No | Restrict to one division, e.g. 'NFC South' or 'AFC East' (case-insensitive). Pattern: ^([Aa][Ff][Cc]/[Nn][Ff][Cc]) ([Ee][Aa][Ss][Tt]/[Nn][Oo][Rr][Tt][Hh]/[Ss][Oo][Uu][Tt][Hh]/[Ww][Ee][Ss][Tt])$. |
| `season` | number | No | Season year (e.g. 2026). Defaults to the current league calendar season. |
| `season_type` | string | No | Season type: PRE, REG or POST (case-insensitive). Defaults to the current calendar phase, REG for other seasons. Pattern: ^([Pp][Rr][Ee]/[Rr][Ee][Gg]/[Pp][Oo][Ss][Tt])$. |
| `week` | number | No | Week number. Defaults to the current league week (required when `season` is not the current season). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "conference": null,
  "count": 32,
  "country": "US",
  "division": null,
  "language": "en",
  "observed_at_ms": 1798475786980,
  "season": 2026,
  "season_type": "REG",
  "source_url": "https://www.nfl.com/standings/",
  "standings": [
    {
      "clinched": {
        "bye": false,
        "division": false,
        "eliminated": true,
        "home_field": false,
        "playoff": false,
        "wild_card": false
      },
      "close_games": {
        "losses": 1,
        "points_against": null,
        "points_for": null,
        "rank": null,
        "ties": 0,
        "win_pct": null,
        "wins": 3
      },
      "conference": {
        "losses": 8,
        "points_against": 351,
        "points_for": 214,
        "rank": 15,
        "ties": 0,
        "win_pct": 0.273,
        "wins": 3
      },
      "division": {
        "losses": 4,
        "points_against": 134,
        "points_for": 64,
        "rank": 4,
        "ties": 0,
        "win_pct": 0.2,
        "wins": 1
      },
      "home": {
        "losses": 6,
        "points_against": 240,
        "points_for": 120,
        "rank": null,
        "ties": 0,
        "win_pct": 0.143,
        "wins": 1
      },
      "last_5": {
        "losses": 4,
        "points_against": 175,
        "points_for": 93,
        "rank": null,
        "ties": 0,
        "win_pct": 0.2,
        "wins": 1
      },
      "overall": {
        "games": 15,
        "losses": 11,
        "points_against": 464,
        "points_for": 277,
        "rank": null,
        "streak": {
          "length": 2,
          "type": "L"
        },
        "ties": 0,
        "win_pct": 0.267,
        "wins": 4
      },
      "road": {
        "losses": 5,
        "points_against": 224,
        "points_for": 157,
        "rank": null,
        "ties": 0,
        "win_pct": 0.375,
        "wins": 3
      },
      "team": {
        "abbreviation": "AZ",
        "full_name": "Arizona Cardinals",
        "id": "10403800-517c-7b8c-65a3-c61b95d86123",
        "logo_url": "https://static.www.nfl.com/t_q-best/league/api/clubs/logos/AZ",
        "web_url": "https://www.nfl.com/teams/arizona-cardinals/"
      }
    }
  ],
  "week": 16
}
```

### Response fields

| Field | Meaning |
|---|---|
| `season` | Season year corresponding to the standings data. |
| `season_type` | NFL calendar phase, such as PRE, REG, or POST. |
| `week` | Regular season or playoff week number for the snapshot. |
| `count` | Total number of team standing records returned in the response array. |
| `standings[].team` | Full name, official abbreviation, unique ID, and logo URL for the franchise. |
| `standings[].overall` | Total games, wins, losses, ties, points scored, points conceded, win percentage, and current streak for the team. |
| `standings[].conference` | Record and point totals against teams in the same conference, including conference rank and win percentage. |
| `standings[].division` | Record and point totals against intra-division opponents, including divisional rank. |
| `standings[].clinched` | Boolean flags indicating playoff qualification, bye, wild card status, home-field advantage, or elimination. |
| `standings[].close_games` | Performance record in one-score games, including wins, losses, and ties. |

### Notes

- The `week` parameter is required when requesting a historical `season` other than the current calendar year.
- `division` must follow the exact format of conference followed by direction (e.g., 'NFC South' or 'AFC East'), and `conference` must be 'AFC' or 'NFC'.
- To review game matchups and dates associated with these standings, use [nfl/schedule](schedule.md), or cross-reference club metadata with [nfl/teams](teams.md).
- Data comes from NFL.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nfl/standings.json`](../../../catalog/models/nfl/standings.json) · Store page: https://www.sandbase.ai/model/nfl/standings
