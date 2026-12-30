# Cito Tennis Match Stats API: pricing, parameters and code examples

`cito/tennis-match-stats` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Ftennis-match-stats#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get serve and return statistics for both players of one tennis match, for the match and each set.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ftennis-match-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ftennis-match-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/tennis-match-stats", "match_id": "m_2026_4907409"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/tennis-match-stats', {'match_id': 'm_2026_4907409'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/tennis-match-stats", {
  "match_id": "m_2026_4907409"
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
	result, err := c.Run(ctx, "cito/tennis-match-stats", sandbase.Params{
		"match_id": "m_2026_4907409",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/tennis-match-stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `match_id` | string | yes | Match id, such as m_2026_4907409, from tennis/matches-upcoming, tennis/matches-past or tennis/player-matches.  |

## Details

This API returns detailed serve, return, and point statistics for a specific tennis match. It requires a match identifier string to fetch the data. The response provides overall match metrics, perspective breakdowns for winners and losers, and set-by-set statistics.

### Use cases

- Evaluate player serve metrics including first-serve percentage, win percentage, and double faults for a match.
- Inspect break point conversion and defense rates across individual sets.
- Populate post-match box scores and statistical overviews in sports dashboards.
- Analyze game and point streaks to measure momentum changes between opponents.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/tennis-match-stats" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"match_id": "m_2026_4907409"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `match_id` | string | Yes | Match id, such as m_2026_4907409, from tennis/matches-upcoming, tennis/matches-past or tennis/player-matches. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "canonical_id": "m_2026_4907409",
  "canonical_tournament_id": "m_atp_2026_live-challenger-la-paz",
  "id": "m_2026_4907409",
  "loser_id": "atp_p_IF1BWsFN",
  "loser_sets_won": 0,
  "match_id": "m_2026_4907409",
  "outcome": "COMPLETED",
  "player1": {
    "aces": 0,
    "break_point_opportunities": 12,
    "break_points_converted": 5,
    "break_points_faced": 2,
    "break_points_saved": 1,
    "break_points_saved_pct": 50,
    "canonical_id": "atp_210598",
    "double_faults": 2,
    "first_return_points_won": 16,
    "first_serve_pct": 70.5,
    "first_serve_points_won": 24,
    "first_serve_win_pct": 77.4,
    "first_serve_won_pct": 77.4,
    "first_serves_in": 31,
    "first_serves_won": 24,
    "id": "atp_210598",
    "max_games_in_a_row": 8,
    "max_points_in_a_row": 7,
    "player_id": "atp_210598",
    "points_won_last_10": 5,
    "return_points_played": 60,
    "return_points_won": 33,
    "second_return_points_won": 17,
    "second_serve_points_won": 6,
    "second_serve_win_pct": 46.2,
    "second_serve_won_pct": 46.2,
    "second_serves_won": 6,
    "serve_points": 44,
    "service_games_played": 8,
    "service_points_played": 44,
    "service_points_won": 30,
    "total_points_won": 63
  },
  "player1_id": "atp_210598",
  "player1_sets": 2,
  "player2": {
    "aces": 0,
    "break_point_opportunities": 2,
    "break_points_converted": 1,
    "break_points_faced": 12,
    "break_points_saved": 7,
    "break_points_saved_pct": 58.3,
    "canonical_id": "atp_p_IF1BWsFN",
    "double_faults": 12,
    "first_return_points_won": 7,
    "first_serve_pct": 60,
    "first_serve_points_won": 20,
    "first_serve_win_pct": 55.6,
    "first_serve_won_pct": 55.6,
    "first_serves_in": 36,
    "first_serves_won": 20,
    "id": "atp_p_IF1BWsFN",
    "max_games_in_a_row": 1,
    "max_points_in_a_row": 4,
    "player_id": "atp_p_IF1BWsFN",
    "points_won_last_10": 5,
    "return_points_played": 44,
    "return_points_won": 14,
    "second_return_points_won": 7,
    "second_serve_points_won": 7,
    "second_serve_win_pct": 29.2,
    "second_serve_won_pct": 29.2,
    "second_serves_won": 7,
    "serve_points": 60,
    "service_games_played": 8,
    "service_points_played": 60,
    "service_points_won": 27,
    "total_points_won": 41
  },
  "player2_id": "atp_p_IF1BWsFN",
  "player2_sets": 0,
  "point_stats": {
    "loser": {
      "break_point_opportunities": 2,
      "break_points_converted": 1,
      "break_points_faced": 12,
      "break_points_saved": 7,
      "games_won": 4,
      "max_games_in_row": 1,
      "max_points_in_row": 4,
      "points_won": 41,
      "points_won_last_10": 5,
      "return_points_won": 14,
      "service_games": 8,
      "service_games_won": 3,
      "service_points_played": 60,
      "service_points_won": 27
    },
    "player1": {
      "break_point_opportunities": 12,
      "break_points_converted": 5,
      "break_points_faced": 2,
      "break_points_saved": 1,
      "games_won": 12,
      "max_games_in_row": 8,
      "max_points_in_row": 7,
      "points_won": 63,
      "points_won_last_10": 5,
      "return_points_won": 33,
      "service_games": 8,
      "service_games_won": 7,
      "service_points_played": 44,
      "service_points_won": 30
    },
    "player2": {
      "break_point_opportunities": 2,
      "break_points_converted": 1,
      "break_points_faced": 12,
      "break_points_saved": 7,
      "games_won": 4,
      "max_games_in_row": 1,
      "max_points_in_row": 4,
      "points_won": 41,
      "points_won_last_10": 5,
      "return_points_won": 14,
      "service_games": 8,
      "service_games_won": 3,
      "service_points_played": 60,
      "service_points_won": 27
    },
    "winner": {
      "break_point_opportunities": 12,
      "break_points_converted": 5,
      "break_points_faced": 2,
      "break_points_saved": 1,
      "games_won": 12,
      "max_games_in_row": 8,
      "max_points_in_row": 7,
      "points_won": 63,
      "points_won_last_10": 5,
      "return_points_won": 33,
      "service_games": 8,
      "service_games_won": 7,
      "service_points_played": 44,
      "service_points_won": 30
    }
  },
  "retirement_reason_code": null,
  "round": "Q",
  "score": "6-2 6-2",
  "score_display": "6-2 6-2",
  "score_orientation": {
    "player1_sets": 2,
    "player2_sets": 0,
    "score_player1": "6-2 6-2",
    "score_winner": "6-2 6-2",
    "winner_side": "player1"
  },
  "score_player1": "6-2 6-2",
  "score_winner": "6-2 6-2",
  "set_stats": [
    {
      "loser": {
        "aces": 0,
        "break_point_opportunities": 2,
        "break_points_converted": 1,
        "break_points_faced": 5,
        "break_points_saved": 2,
        "double_faults": 6,
        "first_serve_pct": 61,
        "first_serve_win_pct": 47,
        "first_serve_won_pct": 47,
        "games_won": 2,
        "second_serve_win_pct": 18,
        "second_serve_won_pct": 18,
        "serve_points": 28,
        "service_points_played": 28,
        "service_points_won": 10,
        "total_points_won": 18
      },
      "player1": {
        "aces": 0,
        "break_point_opportunities": 5,
        "break_points_converted": 3,
        "break_points_faced": 2,
        "break_points_saved": 1,
        "double_faults": 2,
        "first_serve_pct": 73,
        "first_serve_win_pct": 81,
        "first_serve_won_pct": 81,
        "games_won": 6,
        "second_serve_win_pct": 17,
        "second_serve_won_pct": 17,
        "serve_points": 22,
        "service_points_played": 22,
        "service_points_won": 14,
        "total_points_won": 32
      },
      "player2": {
        "aces": 0,
        "break_point_opportunities": 2,
        "break_points_converted": 1,
        "break_points_faced": 5,
        "break_points_saved": 2,
        "double_faults": 6,
        "first_serve_pct": 61,
        "first_serve_win_pct": 47,
        "first_serve_won_pct": 47,
        "games_won": 2,
        "second_serve_win_pct": 18,
        "second_serve_won_pct": 18,
        "serve_points": 28,
        "service_points_played": 28,
        "service_points_won": 10,
        "total_points_won": 18
      },
      "set_number": 1,
      "winner": {
        "aces": 0,
        "break_point_opportunities": 5,
        "break_points_converted": 3,
        "break_points_faced": 2,
        "break_points_saved": 1,
        "double_faults": 2,
        "first_serve_pct": 73,
        "first_serve_win_pct": 81,
        "first_serve_won_pct": 81,
        "games_won": 6,
        "second_serve_win_pct": 17,
        "second_serve_won_pct": 17,
        "serve_points": 22,
        "service_points_played": 22,
        "service_points_won": 14,
        "total_points_won": 32
      }
    }
  ],
  "sets": [
    {
      "is_completed": true,
      "is_super_tiebreak": false,
      "loser_games": 2,
      "player1_games": 6,
      "player2_games": 2,
      "set_number": 1,
      "tiebreak": null,
      "tiebreak_points": null,
      "winner_games": 6
    }
  ],
  "stats": {
    "loser": {
      "aces": 0,
      "break_point_opportunities": 2,
      "break_points_converted": 1,
      "break_points_faced": 12,
      "break_points_saved": 7,
      "break_points_saved_pct": 58.3,
      "double_faults": 12,
      "first_return_points_won": 7,
      "first_serve_pct": 60,
      "first_serve_points_won": 20,
      "first_serve_win_pct": 55.6,
      "first_serve_won_pct": 55.6,
      "first_serves_in": 36,
      "first_serves_won": 20,
      "max_games_in_a_row": 1,
      "max_points_in_a_row": 4,
      "points_won_last_10": 5,
      "return_points_played": 44,
      "return_points_won": 14,
      "second_return_points_won": 7,
      "second_serve_points_won": 7,
      "second_serve_win_pct": 29.2,
      "second_serve_won_pct": 29.2,
      "second_serves_won": 7,
      "serve_points": 60,
      "service_games_played": 8,
      "service_points_played": 60,
      "service_points_won": 27,
      "total_points_won": 41
    },
    "player1": {
      "aces": 0,
      "break_point_opportunities": 12,
      "break_points_converted": 5,
      "break_points_faced": 2,
      "break_points_saved": 1,
      "break_points_saved_pct": 50,
      "canonical_id": "atp_210598",
      "double_faults": 2,
      "first_return_points_won": 16,
      "first_serve_pct": 70.5,
      "first_serve_points_won": 24,
      "first_serve_win_pct": 77.4,
      "first_serve_won_pct": 77.4,
      "first_serves_in": 31,
      "first_serves_won": 24,
      "id": "atp_210598",
      "max_games_in_a_row": 8,
      "max_points_in_a_row": 7,
      "player_id": "atp_210598",
      "points_won_last_10": 5,
      "return_points_played": 60,
      "return_points_won": 33,
      "second_return_points_won": 17,
      "second_serve_points_won": 6,
      "second_serve_win_pct": 46.2,
      "second_serve_won_pct": 46.2,
      "second_serves_won": 6,
      "serve_points": 44,
      "service_games_played": 8,
      "service_points_played": 44,
      "service_points_won": 30,
      "total_points_won": 63
    },
    "player2": {
      "aces": 0,
      "break_point_opportunities": 2,
      "break_points_converted": 1,
      "break_points_faced": 12,
      "break_points_saved": 7,
      "break_points_saved_pct": 58.3,
      "canonical_id": "atp_p_IF1BWsFN",
      "double_faults": 12,
      "first_return_points_won": 7,
      "first_serve_pct": 60,
      "first_serve_points_won": 20,
      "first_serve_win_pct": 55.6,
      "first_serve_won_pct": 55.6,
      "first_serves_in": 36,
      "first_serves_won": 20,
      "id": "atp_p_IF1BWsFN",
      "max_games_in_a_row": 1,
      "max_points_in_a_row": 4,
      "player_id": "atp_p_IF1BWsFN",
      "points_won_last_10": 5,
      "return_points_played": 44,
      "return_points_won": 14,
      "second_return_points_won": 7,
      "second_serve_points_won": 7,
      "second_serve_win_pct": 29.2,
      "second_serve_won_pct": 29.2,
      "second_serves_won": 7,
      "serve_points": 60,
      "service_games_played": 8,
      "service_points_played": 60,
      "service_points_won": 27,
      "total_points_won": 41
    },
    "scope": "individual",
    "winner": {
      "aces": 0,
      "break_point_opportunities": 12,
      "break_points_converted": 5,
      "break_points_faced": 2,
      "break_points_saved": 1,
      "break_points_saved_pct": 50,
      "double_faults": 2,
      "first_return_points_won": 16,
      "first_serve_pct": 70.5,
      "first_serve_points_won": 24,
      "first_serve_win_pct": 77.4,
      "first_serve_won_pct": 77.4,
      "first_serves_in": 31,
      "first_serves_won": 24,
      "max_games_in_a_row": 8,
      "max_points_in_a_row": 7,
      "points_won_last_10": 5,
      "return_points_played": 60,
      "return_points_won": 33,
      "second_return_points_won": 17,
      "second_serve_points_won": 6,
      "second_serve_win_pct": 46.2,
      "second_serve_won_pct": 46.2,
      "second_serves_won": 6,
      "serve_points": 44,
      "service_games_played": 8,
      "service_points_played": 44,
      "service_points_won": 30,
      "total_points_won": 63
    }
  },
  "stats_available": true,
  "stats_coverage": {
    "expected_later": false,
    "missing": [],
    "missing_by_side": {
      "loser": [],
      "winner": []
    },
    "note": null,
    "reason": null,
    "serve_stats": "full"
  },
  "stats_points_counted": 104,
  "stats_unavailable_code": null,
  "stats_unavailable_reason": null,
  "status": "COMPLETED",
  "tournament_display_name": "La Paz CH",
  "tournament_id": "m_atp_2026_live-challenger-la-paz",
  "tournament_short_name": "La Paz",
  "winner_id": "atp_210598",
  "winner_sets_won": 2,
  "winner_side": "player1",
  "winner_side_name": "player1",
  "winner_side_number": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `match_id` | Unique string identifier for the tennis match. |
| `outcome` | Final outcome status of the match, such as COMPLETED. |
| `score` | Overall match score string formatted across sets, such as 6-2 6-2. |
| `player1.first_serve_pct` | Percentage of first serves landed in by player 1. |
| `player1.break_points_converted` | Total count of break point opportunities won by player 1. |
| `point_stats.winner.games_won` | Total number of service and return games won by the winning player. |
| `set_stats[].set_number` | Sequence number of the set corresponding to the statistics object. |
| `set_stats[].player1.total_points_won` | Total points scored by player 1 in the specified set. |
| `sets[].is_completed` | Boolean indicating whether the designated set has finished. |

### Notes

- Match identifiers can be obtained from endpoints such as [cito/tennis-matches-past](tennis-matches-past.md) and cito/tennis-player-matches.
- Performance statistics are mapped both by player assignment (player1, player2) and by match outcome role (winner, loser).
- Tiebreak details appear under `sets[].tiebreak` and evaluate to null if the set did not reach a tiebreak.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/tennis-match-stats.json`](../../../catalog/models/cito/tennis-match-stats.json) · Store page: https://www.sandbase.ai/model/cito/tennis-match-stats
