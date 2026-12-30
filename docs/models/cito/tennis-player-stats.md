# Cito Tennis Player Stats API: pricing, parameters and code examples

`cito/tennis-player-stats` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Ftennis-player-stats#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get one tennis player's career and season serve, return and pressure statistics.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ftennis-player-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ftennis-player-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/tennis-player-stats", "player_id": "atp_206173"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/tennis-player-stats', {'player_id': 'atp_206173'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/tennis-player-stats", {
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
	result, err := c.Run(ctx, "cito/tennis-player-stats", sandbase.Params{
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

Same call via the path form: `POST /v1/api/cito/tennis-player-stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `player_id` | string | yes | Player id, such as atp_206173, from tennis/player-search.  |

## Details

This API retrieves career and season performance statistics for an individual tennis player. It requires a `player_id` string, which can be found using the search endpoint. The returned data covers surface breakdowns, Grand Slam performance, serving and return metrics, clutch situation records, and set-by-set stats.

### Use cases

- Evaluating a player's win rate and title counts across different tournament tiers such as Grand Slams and Masters 1000 events.
- Comparing performance metrics across court surfaces including clay, grass, and hard courts.
- Analyzing serving and returning efficiency through statistics like aces per match, first-serve percentage, and break point conversion rates.
- Assessing situational performance under pressure, including tiebreak records and win rates after losing the first set.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/tennis-player-stats" \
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
  "by_level": {
    "atp_500_250": {
      "lost": 39,
      "matches": 158,
      "titles": 14,
      "win_pct": 75.3,
      "won": 119
    },
    "challenger": {
      "lost": 15,
      "matches": 45,
      "titles": 3,
      "win_pct": 66.7,
      "won": 30
    },
    "exhibition": {
      "lost": 0,
      "matches": 0,
      "titles": 0,
      "win_pct": 0,
      "won": 0
    },
    "grand_slam": {
      "lost": 23,
      "matches": 126,
      "titles": 5,
      "win_pct": 81.7,
      "won": 103
    },
    "itf": {
      "lost": 25,
      "matches": 70,
      "titles": 2,
      "win_pct": 64.3,
      "won": 45
    },
    "junior": {
      "lost": 0,
      "matches": 0,
      "titles": 0,
      "win_pct": 0,
      "won": 0
    },
    "masters_1000": {
      "lost": 33,
      "matches": 159,
      "titles": 10,
      "win_pct": 79.2,
      "won": 126
    },
    "olympics_davis_cup": {
      "lost": 1,
      "matches": 13,
      "titles": 0,
      "win_pct": 92.3,
      "won": 12
    },
    "other": {
      "lost": 0,
      "matches": 0,
      "titles": 0,
      "win_pct": 0,
      "won": 0
    },
    "team_events": {
      "lost": 0,
      "matches": 3,
      "titles": 0,
      "win_pct": 100,
      "won": 3
    },
    "tour_finals": {
      "lost": 2,
      "matches": 17,
      "titles": 2,
      "win_pct": 88.2,
      "won": 15
    }
  },
  "canonical_id": "atp_206173",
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
  "clutch_and_situational": {
    "after_losing_first_set_matches": 146,
    "after_losing_first_set_win_pct": 40.4,
    "after_winning_first_set_matches": 419,
    "after_winning_first_set_win_pct": 90.9,
    "deciding_set_matches": 157,
    "deciding_set_win_pct": 62.4,
    "deciding_set_wins": 98,
    "tiebreak_win_pct": 64.7,
    "tiebreaks_played": 218,
    "tiebreaks_won": 141,
    "vs_top_10_matches": 106,
    "vs_top_10_win_pct": 65.1,
    "vs_top_10_wins": 69
  },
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
  "grand_slam_breakdown": {
    "australian_open": {
      "finals": 2,
      "losses": 5,
      "titles": 2,
      "win_loss": "27-5",
      "win_pct": 84.4,
      "wins": 27
    },
    "roland_garros": {
      "finals": 1,
      "losses": 7,
      "titles": 0,
      "win_loss": "23-7",
      "win_pct": 76.7,
      "wins": 23
    },
    "us_open": {
      "finals": 2,
      "losses": 6,
      "titles": 1,
      "win_loss": "23-6",
      "win_pct": 79.3,
      "wins": 23
    },
    "wimbledon": {
      "finals": 2,
      "losses": 4,
      "titles": 2,
      "win_loss": "27-4",
      "win_pct": 87.1,
      "wins": 27
    }
  },
  "id": "atp_206173",
  "name": "Jannik Sinner",
  "per_set_stats": {
    "set_1": {
      "aces": 35,
      "break_point_opportunities": 26,
      "break_points_converted": 9,
      "break_points_converted_pct": 34.6,
      "break_points_faced": 4,
      "break_points_saved": 3,
      "break_points_saved_pct": 75,
      "double_faults": 2,
      "first_serve_pct": 68.9,
      "first_serve_points_won_pct": 84.4,
      "games_won": 54,
      "second_serve_points_won_pct": 62.5,
      "service_points_played": 251,
      "service_points_won": 196,
      "service_points_won_pct": 78.1,
      "set_win_pct": 74,
      "sets_lost": 151,
      "sets_played": 580,
      "sets_with_stats": 9,
      "sets_won": 429
    },
    "set_2": {
      "aces": 35,
      "break_point_opportunities": 21,
      "break_points_converted": 9,
      "break_points_converted_pct": 42.9,
      "break_points_faced": 10,
      "break_points_saved": 8,
      "break_points_saved_pct": 80,
      "double_faults": 6,
      "first_serve_pct": 61.5,
      "first_serve_points_won_pct": 85.5,
      "games_won": 58,
      "second_serve_points_won_pct": 52.1,
      "service_points_played": 299,
      "service_points_won": 219,
      "service_points_won_pct": 73.2,
      "set_win_pct": 71.7,
      "sets_lost": 163,
      "sets_played": 577,
      "sets_with_stats": 9,
      "sets_won": 412
    },
    "set_3_plus": {
      "aces": 43,
      "break_point_opportunities": 51,
      "break_points_converted": 17,
      "break_points_converted_pct": 33.3,
      "break_points_faced": 22,
      "break_points_saved": 11,
      "break_points_saved_pct": 50,
      "double_faults": 7,
      "first_serve_pct": 64.4,
      "first_serve_points_won_pct": 84.8,
      "games_won": 73,
      "second_serve_points_won_pct": 55.1,
      "service_points_played": 386,
      "service_points_won": 261,
      "service_points_won_pct": 67.6,
      "set_win_pct": 68.9,
      "sets_lost": 104,
      "sets_played": 335,
      "sets_with_stats": 14,
      "sets_won": 230
    }
  },
  "player_id": "atp_206173",
  "player_name": "Jannik Sinner",
  "return_stats": {
    "break_point_opportunities": 4164,
    "break_points_converted": 1766,
    "break_points_converted_pct": 42.4,
    "first_return_points": 25509,
    "first_return_points_won": 8319,
    "first_return_points_won_pct": 32.6,
    "return_games_played": 6120,
    "return_games_won": 1756,
    "return_games_won_pct": 28.7,
    "second_return_points": 15489,
    "second_return_points_won": 8382,
    "second_return_points_won_pct": 54.1
  },
  "serving_stats": {
    "aces": 3157,
    "aces_per_match": 6.21,
    "break_points_faced": 2607,
    "break_points_saved": 1727,
    "break_points_saved_pct": 66.2,
    "double_faults": 1028,
    "first_serve_in_pct": 60.3,
    "first_serve_pct": 60.3,
    "first_serve_points": 23268,
    "first_serve_points_won": 17591,
    "first_serve_points_won_pct": 75.6,
    "first_serves_in": 23268,
    "matches_with_stats": 508,
    "second_serve_points": 15316,
    "second_serve_points_won": 8446,
    "second_serve_points_won_pct": 55.1,
    "serve_points": 38584,
    "service_games_matches": 506,
    "service_games_played": 6197,
    "service_games_won_pct": 85.9
  },
  "singles_surface_breakdown": {
    "carpet": {
      "lost": 0,
      "matches": 0,
      "titles": 0,
      "win_pct": 0,
      "won": 0
    },
    "clay": {
      "lost": 48,
      "matches": 164,
      "titles": 5,
      "win_pct": 70.7,
      "won": 116
    },
    "grass": {
      "lost": 12,
      "matches": 50,
      "titles": 3,
      "win_pct": 76,
      "won": 38
    },
    "hard": {
      "lost": 78,
      "matches": 377,
      "titles": 28,
      "win_pct": 79.3,
      "won": 299
    },
    "indoor": {
      "lost": 27,
      "matches": 140,
      "titles": 14,
      "win_pct": 80.7,
      "won": 113
    }
  },
  "surface_breakdown": {
    "carpet": {
      "lost": 0,
      "matches": 0,
      "titles": 0,
      "win_pct": 0,
      "won": 0
    },
    "clay": {
      "lost": 48,
      "matches": 164,
      "titles": 5,
      "win_pct": 70.7,
      "won": 116
    },
    "grass": {
      "lost": 12,
      "matches": 50,
      "titles": 3,
      "win_pct": 76,
      "won": 38
    },
    "hard": {
      "lost": 78,
      "matches": 377,
      "titles": 28,
      "win_pct": 79.3,
      "won": 299
    },
    "indoor": {
      "lost": 27,
      "matches": 140,
      "titles": 14,
      "win_pct": 80.7,
      "won": 113
    }
  },
  "surface_splits": {
    "carpet": {
      "matches_lost": 0,
      "matches_played": 0,
      "matches_won": 0,
      "titles_count": 0,
      "win_percentage": 0
    },
    "clay": {
      "matches_lost": 48,
      "matches_played": 164,
      "matches_won": 116,
      "titles_count": 5,
      "win_percentage": 70.7
    },
    "grass": {
      "matches_lost": 12,
      "matches_played": 50,
      "matches_won": 38,
      "titles_count": 3,
      "win_percentage": 76
    },
    "hard": {
      "matches_lost": 78,
      "matches_played": 377,
      "matches_won": 299,
      "titles_count": 28,
      "win_percentage": 79.3
    },
    "indoor": {
      "matches_lost": 27,
      "matches_played": 140,
      "matches_won": 113,
      "titles_count": 14,
      "win_percentage": 80.7
    },
    "overall": {
      "matches_lost": 138,
      "matches_played": 591,
      "matches_won": 453,
      "titles_count": 36,
      "tour_titles_count": 30,
      "win_percentage": 76.6
    },
    "tour": {
      "matches_lost": 96,
      "matches_played": 455,
      "matches_won": 359,
      "titles_count": 30,
      "win_percentage": 78.9
    }
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `career_summary.singles.matches_won` | Total number of professional singles matches won across the player's career. |
| `career_summary.prize_money_usd` | Total career prize money earned, denominated in US Dollars. |
| `clutch_and_situational.vs_top_10_win_pct` | Win percentage against opponents ranked in the ATP/WTA top 10 at the time of the match. |
| `combined_surface_breakdown.hard.win_pct` | Win percentage for all career matches played on hard courts. |
| `grand_slam_breakdown.wimbledon.titles` | Total number of tournament titles won at Wimbledon. |
| `serving_stats.first_serve_points_won_pct` | Percentage of points won when the player's first serve lands in play. |
| `return_stats.break_points_converted_pct` | Percentage of break point opportunities successfully won on the opponent's serve. |
| `per_set_stats.set_1.set_win_pct` | Percentage of opening sets won across all tracked matches. |

### Notes

- The `player_id` parameter uses tour-specific ID prefixes, such as `atp_206173`, which can be retrieved from [cito/tennis-player-search](tennis-player-search.md).
- Surface categories with no recorded matches, such as indoor or carpet, may return `null` or entries with zeroed counts.
- More detailed recent match history can be paired with this endpoint using cito/tennis-player-matches.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/tennis-player-stats.json`](../../../catalog/models/cito/tennis-player-stats.json) · Store page: https://www.sandbase.ai/model/cito/tennis-player-stats
