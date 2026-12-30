# Cito Tennis Player API: pricing, parameters and code examples

`cito/tennis-player` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Ftennis-player#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get one tennis player's profile: country, age, hand and current ranking.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ftennis-player#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ftennis-player#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/tennis-player", "player_id": "atp_206173"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/tennis-player', {'player_id': 'atp_206173'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/tennis-player", {
  "player_id": "atp_206173"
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
	result, err := c.Run(ctx, "cito/tennis-player", sandbase.Params{
		"player_id": "atp_206173",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/tennis-player` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `player_id` | string | yes | Player id, such as atp_206173, from tennis/player-search.  |

## Details

The Cito Tennis Player API returns a comprehensive profile for an individual tennis player, covering biographical details, current and peak rankings, career statistics, Elo ratings, and surface breakdowns. It requires a single player identifier obtained from search endpoints.

### Use cases

- Populating player overview cards with nationality, physical metrics, and dominant playing hand.
- Evaluating a player's historical win rate and title count on specific surfaces like clay or hard court.
- Tracking current and career-high singles and doubles rankings over time.
- Integrating surface-specific Elo ratings into sports analytics and match projection models.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/tennis-player" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"player_id": "atp_206173"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `player_id` | string | Yes | Player id, such as atp_206173, from tennis/player-search. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "age": 25,
  "backhand": "2H",
  "birthplace": "Innichen, Italy",
  "canonical_id": "atp_206173",
  "career_high_date": "2024-06-10",
  "career_high_doubles_date": "2021-09-27",
  "career_high_doubles_rank": 124,
  "career_high_rank": 1,
  "career_summary": {
    "combined": {
      "grand_slam_titles": 5,
      "matches_lost": 144,
      "matches_played": 602,
      "matches_won": 458,
      "titles_count": 36,
      "win_percentage": 76.08
    },
    "doubles": {
      "finals_by_level": {
        "challenger": 0,
        "exhibition": 0,
        "grand_slam": 0,
        "itf": 0,
        "junior": 0,
        "masters_1000": 0,
        "olympics": 0,
        "other": 0,
        "pre_open_era": 0,
        "team_events": 0,
        "tour_250": 1,
        "tour_500": 0,
        "tour_finals": 0,
        "tour_other": 0
      },
      "finals_reached": 1,
      "grand_slam_titles": 0,
      "masters_titles": 0,
      "matches_lost": 32,
      "matches_played": 59,
      "matches_won": 27,
      "titles_by_level": {
        "challenger": 0,
        "exhibition": 0,
        "grand_slam": 0,
        "itf": 0,
        "junior": 0,
        "masters_1000": 0,
        "olympics": 0,
        "other": 0,
        "pre_open_era": 0,
        "team_events": 0,
        "tour_250": 1,
        "tour_500": 0,
        "tour_finals": 0,
        "tour_other": 0
      },
      "titles_count": 1,
      "tour_finals_reached": 1,
      "tour_titles_count": 1,
      "win_percentage": 45.76
    },
    "finals_by_level": {
      "challenger": 4,
      "exhibition": 0,
      "grand_slam": 7,
      "itf": 3,
      "junior": 0,
      "masters_1000": 14,
      "olympics": 0,
      "other": 1,
      "pre_open_era": 0,
      "team_events": 0,
      "tour_250": 6,
      "tour_500": 9,
      "tour_finals": 3,
      "tour_other": 0
    },
    "finals_reached": 47,
    "grand_slam_titles": 5,
    "masters_titles": 10,
    "matches_lost": 138,
    "matches_played": 591,
    "matches_won": 453,
    "prize_money_usd": 70675661,
    "singles": {
      "finals_by_level": {
        "challenger": 4,
        "exhibition": 0,
        "grand_slam": 7,
        "itf": 3,
        "junior": 0,
        "masters_1000": 14,
        "olympics": 0,
        "other": 1,
        "pre_open_era": 0,
        "team_events": 0,
        "tour_250": 6,
        "tour_500": 9,
        "tour_finals": 3,
        "tour_other": 0
      },
      "finals_reached": 47,
      "grand_slam_titles": 5,
      "masters_titles": 10,
      "matches_lost": 138,
      "matches_played": 591,
      "matches_won": 453,
      "titles_by_level": {
        "challenger": 3,
        "exhibition": 0,
        "grand_slam": 5,
        "itf": 2,
        "junior": 0,
        "masters_1000": 10,
        "olympics": 0,
        "other": 1,
        "pre_open_era": 0,
        "team_events": 0,
        "tour_250": 6,
        "tour_500": 7,
        "tour_finals": 2,
        "tour_other": 0
      },
      "titles_count": 36,
      "tour_finals_reached": 39,
      "tour_titles_count": 30,
      "win_percentage": 76.65
    },
    "titles_by_level": {
      "challenger": 3,
      "exhibition": 0,
      "grand_slam": 5,
      "itf": 2,
      "junior": 0,
      "masters_1000": 10,
      "olympics": 0,
      "other": 1,
      "pre_open_era": 0,
      "team_events": 0,
      "tour_250": 6,
      "tour_500": 7,
      "tour_finals": 2,
      "tour_other": 0
    },
    "titles_count": 36,
    "tour_finals_reached": 39,
    "tour_titles_count": 30,
    "win_percentage": 76.65
  },
  "career_titles": 30,
  "coach": "Simone Vagnozzi, Magnus Norman",
  "combined_surface_breakdown": {
    "carpet": {
      "lost": 0,
      "matches": 0,
      "titles": 0,
      "win_pct": 0,
      "won": 0
    },
    "clay": {
      "lost": 50,
      "matches": 167,
      "titles": 5,
      "win_pct": 70.1,
      "won": 117
    },
    "grass": {
      "lost": 13,
      "matches": 51,
      "titles": 3,
      "win_pct": 74.5,
      "won": 38
    },
    "hard": {
      "lost": 81,
      "matches": 383,
      "titles": 28,
      "win_pct": 78.9,
      "won": 302
    },
    "indoor": null
  },
  "country_code": "ITA",
  "country_name": "Italy",
  "current_doubles_rank": null,
  "current_doubles_rank_date": null,
  "current_doubles_rank_points": null,
  "current_rank": 2,
  "current_rank_points": 7950,
  "dob": "2001-08-16",
  "elo": {
    "clay": 2568.9,
    "effective": {
      "clay": 2707.3,
      "grass": 2536.9,
      "hard": 2789.9,
      "indoor": 2621.4,
      "overall": 2845.8
    },
    "grass": 2227.9,
    "hard": 2733.9,
    "indoor": 2397,
    "matches_rated": 580,
    "overall": 2845.8,
    "ytd": 2220.2,
    "ytd_matches": 47,
    "ytd_season": 2026
  },
  "first_name": "Jannik",
  "full_name": "Jannik Sinner",
  "grand_slam_titles": 5,
  "hand": "R",
  "height_cm": 191,
  "id": "atp_206173",
  "ioc": "ITA",
  "is_active": true,
  "iso_alpha2": "IT",
  "iso_alpha3": "ITA",
  "last_match_date": "2026-07-12",
  "last_name": "Sinner",
  "last_rank": 2,
  "last_rank_date": "2026-12-28",
  "last_rank_points": 7950,
  "legal_name": null,
  "name": "Jannik Sinner",
  "nationality": "Italy",
  "nationality_history": [
    {
      "country_name": "Italy",
      "from": null,
      "ioc": "ITA",
      "precision": null,
      "to": null
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `canonical_id` | Unique player identifier string prefixed by the tour organization, such as atp_206173. |
| `hand` | Player's dominant hand indicated by a single character, such as R for right-handed. |
| `current_rank` | Current official singles ranking position as an integer. |
| `career_high_rank` | Highest singles ranking position achieved in the player's career. |
| `prize_money_usd` | Total career prize money earned expressed in US dollars. |
| `career_summary.singles.win_percentage` | Overall percentage of professional singles matches won across all tournament tiers. |
| `surface_splits.clay.win_percentage` | Win percentage for matches played specifically on clay courts. |
| `elo.effective.overall` | Current effective overall Elo rating calculated across all surfaces. |
| `weeks_at_no_1` | Total number of weeks spent holding the world number 1 ranking. |
| `ytd_record.ytd_wl` | Year-to-date match record formatted as wins-losses for the current season. |

### Notes

- Player identifiers can be found using [cito/tennis-player-search](tennis-player-search.md).
- Fields related to doubles rankings or inactive play (such as current_doubles_rank or retired_year) return null when data is unavailable.
- Surface breakdowns distinguish between carpet, clay, grass, hard, and indoor conditions.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/tennis-player.json`](../../../catalog/models/cito/tennis-player.json) · Store page: https://www.sandbase.ai/model/cito/tennis-player
