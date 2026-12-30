# Cito Tennis Matches Upcoming API: pricing, parameters and code examples

`cito/tennis-matches-upcoming` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Ftennis-matches-upcoming#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List scheduled ATP, WTA, Challenger and ITF matches, soonest first, with tournament, round, surface and players.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ftennis-matches-upcoming#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ftennis-matches-upcoming#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/tennis-matches-upcoming", "page": 1, "page_size": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/tennis-matches-upcoming', {'page': 1, 'page_size': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/tennis-matches-upcoming", {
  "page": 1,
  "page_size": 10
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
	result, err := c.Run(ctx, "cito/tennis-matches-upcoming", sandbase.Params{
		"page": 1,
		"page_size": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/tennis-matches-upcoming` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number, from 1.  |
| `page_size` | number |  | Rows per page, 1 to 100.  |

## Details

Returns scheduled upcoming tennis fixtures across ATP, WTA, Challenger, and ITF circuits ordered soonest first. Each entry provides tournament details, scheduled start times, surface type, player identifiers, and pre-match Elo ratings and win probabilities. Requests accept standard pagination parameters to control the page index and page size.

### Use cases

- Populate an upcoming match calendar or schedule widget for professional tennis tournaments.
- Ingest pre-match win probabilities and surface-specific Elo ratings for predictive sports modeling.
- Track upcoming tournament rounds and court assignments for specific professional players.
- Queue upcoming match identifiers to fetch past results using [cito/tennis-matches-past](tennis-matches-past.md) once completed.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/tennis-matches-upcoming" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"page": 1, "page_size": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page number, from 1. |
| `page_size` | number | No | Rows per page, 1 to 100. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_next": false,
  "matches": [
    {
      "canonical_id": "m_2026_4932920",
      "canonical_tournament_id": "m_atp_2026_live-six-kings-slam-8385-3",
      "circuit": "tour",
      "court": "Center Stage",
      "elo": {
        "elo_as_of": "2026-12-27",
        "elo_diff": -18.6,
        "elo_kind": "current_fallback",
        "player1_elo": 2540.1,
        "player1_win_prob": 0.4733,
        "player2_elo": 2558.7,
        "player2_win_prob": 0.5267,
        "rated_through": "2026-12-27",
        "rated_through_by_player": {
          "atp_100644": "2026-12-27",
          "atp_104925": "2026-11-04"
        },
        "surface": "Hard"
      },
      "elo_as_of": "2026-12-27",
      "elo_kind": "current_fallback",
      "elo_requested": true,
      "elo_unavailable_reason": null,
      "elo_win_prob": 0.4733,
      "id": "m_2026_4932920",
      "is_doubles": false,
      "is_simulated": false,
      "live_match_id": "m_4932920",
      "loser": null,
      "match_id": "m_2026_4932920",
      "match_type": "singles",
      "name": "Six Kings Slam",
      "outcome": null,
      "player1": {
        "canonical_id": "atp_100644",
        "elo": {
          "clay": 2462.1,
          "effective": 2540.1,
          "elo_as_of": "2026-12-27",
          "elo_kind": "current_fallback",
          "elo_unavailable_reason": null,
          "grass": 2003.6,
          "hard": 2478.8,
          "indoor": 2141.4,
          "matches_rated": 961,
          "overall": 2601.5,
          "rated_through": "2026-12-27",
          "rated_through_by_player": {
            "atp_100644": "2026-12-27"
          }
        },
        "id": "atp_100644",
        "ioc": "GER",
        "name": "Alexander Zverev"
      },
      "player1_rated_through": "2026-12-27",
      "player1_sets": null,
      "player2": {
        "canonical_id": "atp_104925",
        "elo": {
          "clay": 2488.7,
          "effective": 2558.7,
          "elo_as_of": "2026-11-04",
          "elo_kind": "current_fallback",
          "elo_unavailable_reason": null,
          "grass": 2277.9,
          "hard": 2511.7,
          "indoor": 2292.5,
          "matches_rated": 1519,
          "overall": 2605.7,
          "rated_through": "2026-11-04",
          "rated_through_by_player": {
            "atp_104925": "2026-11-04"
          }
        },
        "id": "atp_104925",
        "ioc": "SRB",
        "name": "Novak Djokovic"
      },
      "player2_rated_through": "2026-11-04",
      "player2_sets": null,
      "rated_through": "2026-12-27",
      "rated_through_by_player": {
        "atp_100644": "2026-12-27",
        "atp_104925": "2026-11-04"
      },
      "round": "SF",
      "round_name": "Semi-Finals",
      "scheduled_at": "2026-12-28T18:00:00+00:00",
      "score_orientation": {
        "player1_sets": null,
        "player2_sets": null,
        "score_player1": null,
        "score_winner": null,
        "winner_side": null
      },
      "score_player1": null,
      "score_winner": null,
      "sets": [],
      "starts_at": "2026-12-28T18:00:00+00:00",
      "status": "SCHEDULED",
      "surface": "Hard",
      "tour": "ATP",
      "tournament_display_name": "Six Kings Slam",
      "tournament_id": "m_atp_2026_live-six-kings-slam-8385-3"
    }
  ],
  "page": 1,
  "page_size": 10,
  "total": 3,
  "total_pages": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matches[].match_id` | Unique identifier for the scheduled tennis match. |
| `matches[].scheduled_at` | Scheduled match start timestamp in ISO 8601 UTC format. |
| `matches[].tournament_name` | Full name of the tournament hosting the match. |
| `matches[].surface` | Court surface type for the match, such as Hard or Clay. |
| `matches[].round_name` | Descriptive name of the tournament round, such as Semi-Finals. |
| `matches[].player1.name` | Full name of the first player or team representative. |
| `matches[].elo.player1_win_prob` | Calculated pre-match win probability for player 1 represented as a decimal between 0 and 1. |
| `matches[].elo.player1_elo` | Effective Elo rating value for player 1 going into the match. |
| `has_next` | Boolean flag indicating whether additional pages of upcoming fixtures exist. |
| `total` | Total number of upcoming matches available across all pages. |

### Notes

- Pagination is configured using `page` (starting at 1) and `page_size` (1 to 100 rows).
- Elo metrics and win probabilities will be null if player identities are unconfirmed, indicated by an `elo_unavailable_reason` such as 'player_identity_unavailable'.
- Completed fixtures can be queried using [cito/tennis-matches-past](tennis-matches-past.md), or detailed individual records via [cito/tennis-match](tennis-match.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/tennis-matches-upcoming.json`](../../../catalog/models/cito/tennis-matches-upcoming.json) · Store page: https://www.sandbase.ai/model/cito/tennis-matches-upcoming
