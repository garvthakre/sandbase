# Cito Tennis Matches Past API: pricing, parameters and code examples

`cito/tennis-matches-past` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Ftennis-matches-past#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List finished ATP, WTA, Challenger and ITF matches, newest first, with the score by set.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ftennis-matches-past#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Ftennis-matches-past#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/tennis-matches-past", "page": 1, "page_size": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/tennis-matches-past', {'page': 1, 'page_size': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/tennis-matches-past", {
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
	result, err := c.Run(ctx, "cito/tennis-matches-past", sandbase.Params{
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

Same call via the path form: `POST /v1/api/cito/tennis-matches-past` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number, from 1.  |
| `page_size` | number |  | Rows per page, 1 to 100.  |

## Details

This API returns historical records for finished professional tennis matches across ATP, WTA, Challenger, and ITF tours, ordered newest first. Each match record includes player information, tournament metadata, surface type, match winners, and game-by-game set scores with tiebreak details. Requests accept optional pagination parameters to specify the page index and result limit.

### Use cases

- Displaying recent tournament results and set scores on a sports news feed.
- Updating sports analytics databases with completed match outcomes and player rankings.
- Analyzing player performance trends across specific court surfaces like Hard or Clay.
- Auditing tiebreak frequencies and set margins across various tournament tiers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/tennis-matches-past" \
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
  "has_next": true,
  "matches": [
    {
      "canonical_id": "m_2026_4932313",
      "canonical_tournament_id": "m_atp_2026_live-six-kings-slam-8385-3",
      "court": "Center Stage",
      "date_is_tournament_start": false,
      "id": "m_2026_4932313",
      "is_doubles": false,
      "loser": {
        "age": 28,
        "canonical_id": "atp_134770",
        "entry": null,
        "id": "atp_134770",
        "ioc_at_match": "NOR",
        "name": "Casper Ruud",
        "rank": 18,
        "rank_source": "cito",
        "seed": null
      },
      "loser_id": "atp_134770",
      "loser_partner_id": null,
      "match_date": "2026-12-27",
      "match_type": "singles",
      "name": "Six Kings Slam",
      "outcome": "COMPLETED",
      "player1": {
        "age": 29.7,
        "canonical_id": "atp_100644",
        "entry": null,
        "id": "atp_100644",
        "ioc_at_match": "GER",
        "name": "Alexander Zverev",
        "rank": 1,
        "rank_source": "cito",
        "seed": null
      },
      "player1_id": "atp_100644",
      "player1_sets": 2,
      "player2": {
        "age": 28,
        "canonical_id": "atp_134770",
        "entry": null,
        "id": "atp_134770",
        "ioc_at_match": "NOR",
        "name": "Casper Ruud",
        "rank": 18,
        "rank_source": "cito",
        "seed": null
      },
      "player2_id": "atp_134770",
      "player2_sets": 0,
      "qualifying_round": null,
      "round": "QF",
      "round_name": "Quarter-Finals",
      "scheduled_at": "2026-12-27T19:27:19+00:00",
      "score": "7-6(5) 6-3",
      "score_display": "7-6(5) 6-3",
      "score_orientation": {
        "player1_sets": 2,
        "player2_sets": 0,
        "score_player1": "7-6(5) 6-3",
        "score_winner": "7-6(5) 6-3",
        "winner_side": "player1"
      },
      "score_player1": "7-6(5) 6-3",
      "score_winner": "7-6(5) 6-3",
      "sets": [
        {
          "is_completed": true,
          "is_super_tiebreak": false,
          "loser_games": 6,
          "player1_games": 7,
          "player1_points": 7,
          "player2_games": 6,
          "player2_points": 5,
          "set_loser_points": 5,
          "set_number": 1,
          "set_winner_points": 7,
          "tiebreak": {
            "loser_points": 5,
            "player1_points": 7,
            "player2_points": 5,
            "set_loser_points": 5,
            "set_winner_points": 7,
            "winner_points": 7
          },
          "tiebreak_points": {
            "in_progress": false,
            "loser": 5,
            "player1": 7,
            "player1_points": 7,
            "player2": 5,
            "player2_points": 5,
            "set_loser_points": 5,
            "set_winner_points": 7,
            "winner": 7
          },
          "winner_games": 7
        }
      ],
      "start_time_kind": "actual",
      "start_time_known": true,
      "starts_at": "2026-12-27T19:27:19+00:00",
      "status": "COMPLETED",
      "surface": "Hard",
      "tour": "ATP",
      "tournament_display_name": "Six Kings Slam",
      "tournament_id": "m_atp_2026_live-six-kings-slam-8385-3",
      "tournament_name": "Six Kings Slam",
      "tournament_short_name": "Six Kings Slam",
      "winner": {
        "age": 29.7,
        "canonical_id": "atp_100644",
        "entry": null,
        "id": "atp_100644",
        "ioc_at_match": "GER",
        "name": "Alexander Zverev",
        "rank": 1,
        "rank_source": "cito",
        "seed": null
      }
    }
  ],
  "page": 1,
  "page_size": 10,
  "total": 5040,
  "total_pages": 504
}
```

### Response fields

| Field | Meaning |
|---|---|
| `has_next` | Boolean flag indicating whether more pages of completed matches are available. |
| `matches[].id` | Unique identifier string for the match. |
| `matches[].tour` | Governing tennis tour or organization, such as ATP or WTA. |
| `matches[].surface` | Court surface type, such as Hard or Clay. |
| `matches[].winner.name` | Full name of the winning player. |
| `matches[].winner.rank` | Official ranking of the winning player at the time of the match. |
| `matches[].score` | Final score representation showing games won per set and tiebreak scores in parentheses. |
| `matches[].sets[].set_number` | Sequential order number of the set within the match, starting at 1. |
| `matches[].sets[].tiebreak.winner_points` | Number of points won by the tiebreak winner, or null if no tiebreak took place. |

### Notes

- Pagination is configured using `page` (starting at 1) and `page_size` (accepting values between 1 and 100).
- Timestamps such as `starts_at` and `scheduled_at` are provided in ISO 8601 format with UTC offsets.
- For scheduled upcoming fixtures, query [cito/tennis-matches-upcoming](tennis-matches-upcoming.md), or retrieve detailed point and serve metrics using [cito/tennis-match-stats](tennis-match-stats.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/tennis-matches-past.json`](../../../catalog/models/cito/tennis-matches-past.json) · Store page: https://www.sandbase.ai/model/cito/tennis-matches-past
