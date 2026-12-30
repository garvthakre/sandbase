# Cito Tennis Match API: pricing, parameters and code examples

`cito/tennis-match` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Ftennis-match#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get one tennis match: players, score by set, round, surface, tournament and outcome.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ftennis-match#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ftennis-match#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/tennis-match", "match_id": "m_2026_4907409"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/tennis-match', {'match_id': 'm_2026_4907409'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/tennis-match", {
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
	result, err := c.Run(ctx, "cito/tennis-match", sandbase.Params{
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

Same call via the path form: `POST /v1/api/cito/tennis-match` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `match_id` | string | yes | Match id, such as m_2026_4907409, from tennis/matches-upcoming, tennis/matches-past or tennis/player-matches.  |

## Details

The Cito Tennis Match API returns detailed information for an individual tennis match, including participating players, tournament metadata, round details, and final outcome. It also supplies comprehensive scoring, set-by-set game breakdowns, and in-depth serve and break point performance statistics. The endpoint requires a single match identifier to retrieve the data.

### Use cases

- Displaying set-by-set scores and game progressions on a match summary page.
- Analyzing player serve and return performance metrics across individual sets.
- Updating sports bracket software with official match winners and completion status.
- Auditing break point conversions and double fault totals for statistical modeling.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/tennis-match" \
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
  "best_of": 3,
  "canonical_id": "m_2026_4907409",
  "canonical_tournament_id": "m_atp_2026_live-challenger-la-paz",
  "circuit": null,
  "court": "Cancha Central",
  "coverage": null,
  "date_is_tournament_start": false,
  "duration_minutes": 71,
  "elo": null,
  "elo_as_of": null,
  "elo_kind": null,
  "elo_unavailable_reason": "not_requested",
  "id": "m_2026_4907409",
  "interruption_reason": null,
  "is_break_point": false,
  "is_doubles": false,
  "is_match_point": false,
  "is_set_point": false,
  "is_simulated": false,
  "live_match_id": null,
  "loser": {
    "age": 17.8,
    "canonical_id": "atp_p_IF1BWsFN",
    "current_game_score": null,
    "entry": null,
    "id": "atp_p_IF1BWsFN",
    "ioc": "BRA",
    "ioc_at_match": "BRA",
    "is_winner": false,
    "name": "Lorenzo Sverzut Corsini",
    "partner_id": null,
    "rank": 1759,
    "rank_date": null,
    "rank_source": "cito",
    "seed": null
  },
  "loser_id": "atp_p_IF1BWsFN",
  "loser_partner": null,
  "loser_partner_id": null,
  "loser_sets_won": 0,
  "match_date": "2026-12-06",
  "match_type": "singles",
  "name": "La Paz CH",
  "outcome": "COMPLETED",
  "player1": {
    "age": 25.2,
    "canonical_id": "atp_210598",
    "current_game_score": null,
    "entry": null,
    "id": "atp_210598",
    "ioc": "ARG",
    "ioc_at_match": "ARG",
    "is_winner": true,
    "name": "Nicolas Hollender",
    "partner_id": null,
    "rank": 1569,
    "rank_date": null,
    "rank_source": "cito",
    "seed": null
  },
  "player1_sets": 2,
  "player2": {
    "age": 17.8,
    "canonical_id": "atp_p_IF1BWsFN",
    "current_game_score": null,
    "entry": null,
    "id": "atp_p_IF1BWsFN",
    "ioc": "BRA",
    "ioc_at_match": "BRA",
    "is_winner": false,
    "name": "Lorenzo Sverzut Corsini",
    "partner_id": null,
    "rank": 1759,
    "rank_date": null,
    "rank_source": "cito",
    "seed": null
  },
  "player2_sets": 0,
  "point_score": null,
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
  "qualifying_round": null,
  "rated_through": null,
  "rated_through_by_player": null,
  "result_available": true,
  "result_unavailable_reason": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique string identifier for the tennis match. |
| `canonical_tournament_id` | Unique string identifier for the tournament hosting the match. |
| `court` | Name of the court where the match took place, such as Cancha Central. |
| `duration_minutes` | Total duration of the match measured in minutes. |
| `outcome` | Match completion status, such as COMPLETED. |
| `player1.name` | Full name of the first competitor. |
| `player1.is_winner` | Boolean flag indicating whether player 1 won the match. |
| `score` | Overall match score formatted as space-separated set results, such as 6-2 6-2. |
| `sets[].set_number` | Sequential index of the set within the match. |
| `set_stats[].winner.first_serve_pct` | Percentage of first serves landed in by the winning player during that set. |

### Notes

- Valid `match_id` strings can be retrieved from endpoints like [cito/tennis-matches-upcoming](tennis-matches-upcoming.md) and [cito/tennis-matches-past](tennis-matches-past.md).
- Dates and timestamps such as `scheduled_at` and `starts_at` are provided in ISO 8601 format with UTC timezone offsets.
- Fields representing contextual stats or unverified outcomes may return `null` if the data was not recorded or requested.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/tennis-match.json`](../../../catalog/models/cito/tennis-match.json) · Store page: https://www.sandbase.ai/model/cito/tennis-match
