# World Table Tennis Match API: pricing, parameters and code examples

`worldtabletennis/match` · data API · World Table Tennis · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/world-table-tennis.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=worldtabletennis%2Fmatch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

One match card by event id and WTT document code (as listed by `event_results`): competitors with ITTF ids and associations, best-of, per-game points, overall score, status, venue, table, local/UTC start and duration.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=worldtabletennis%2Fmatch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=worldtabletennis%2Fmatch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "worldtabletennis/match", "document_code": "TTEMSINGLES-----------FNL-000100----------", "event_id": 3246}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('worldtabletennis/match', {'document_code': 'TTEMSINGLES-----------FNL-000100----------', 'event_id': 3246})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("worldtabletennis/match", {
  "document_code": "TTEMSINGLES-----------FNL-000100----------",
  "event_id": 3246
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
	result, err := c.Run(ctx, "worldtabletennis/match", sandbase.Params{
		"document_code": "TTEMSINGLES-----------FNL-000100----------",
		"event_id": 3246,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/worldtabletennis/match` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `event_id` | number | yes | Event id.  |
| `document_code` | string | yes | e.g. TTEMSINGLES-----------FNL-000100---------- Pattern: ^TT[A-Za-z0-9-]+$.  |

## Details

The World Table Tennis Match API returns detailed match card data for an individual table tennis contest. It requires a numeric event ID and a WTT document code, providing competitor profiles, game-by-game scores, schedule times, and venue details.

### Use cases

- Displaying game-by-game point breakdowns on a sports match summary page.
- Tracking individual competitor performance and match durations for statistical analysis.
- Verifying official match winners and final scores after event completion.
- Populating tournament bracket nodes with precise start times, table assignments, and venue locations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/worldtabletennis/match" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"document_code": "TTEMSINGLES-----------FNL-000100----------", "event_id": 3246}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `document_code` | string | Yes | e.g. TTEMSINGLES-----------FNL-000100---------- Pattern: ^TT[A-Za-z0-9-]+$. |
| `event_id` | number | Yes | Event id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "age_group": null,
  "best_of": 7,
  "competitors": [
    {
      "association": "FRA",
      "game_points": [
        11
      ],
      "games_won": 4,
      "id": "135977",
      "irm": null,
      "name": "LEBRUN Felix",
      "players": [
        {
          "association": "FRA",
          "ittf_id": "135977",
          "name": "LEBRUN Felix"
        }
      ],
      "side": "home"
    }
  ],
  "description": "Men's Singles - Final - Match 1",
  "document_code": "TTEMSINGLES-----------FNL-000100----------",
  "duration": "00:32:45",
  "event_id": 3246,
  "event_url": "https://www.worldtabletennis.com/eventInfo?eventId=3246",
  "game_scores": [
    "11-5"
  ],
  "is_team_tie": false,
  "match_number": 100,
  "observed_at_ms": 1798478512371,
  "overall_score": "4-1",
  "round": "Final",
  "round_code": "FNL",
  "source_url": "https://wtt-web-frontdoor-cthahjeqhbh6aqe3.a01.azurefd.net/matchdata/3246/TTEMSINGLES-----------FNL-000100----------.json",
  "start_local": "08/16/2026 19:00:00",
  "start_utc": "08/16/2026 17:00:00",
  "status": "OFFICIAL",
  "sub_event": "Men's Singles",
  "table": "Table 1",
  "team_matches": [],
  "venue": "Malmö Arena",
  "winner": {
    "association": "FRA",
    "id": "135977",
    "name": "LEBRUN Felix"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `document_code` | The unique document identifier string assigned to the match. |
| `best_of` | The maximum number of games scheduled to determine the match winner. |
| `status` | The official progress or completion status of the match, such as OFFICIAL. |
| `overall_score` | Final match result represented as games won by each competitor (e.g., '4-1'). |
| `game_scores[]` | Points scored by each player in an individual game formatted as home-away (e.g., '11-5'). |
| `competitors[].players[].ittf_id` | International Table Tennis Federation (ITTF) registration ID for the athlete. |
| `duration` | Total elapsed match time formatted as HH:MM:SS. |
| `winner.name` | Full name of the winning competitor. |

### Notes

- Valid `document_code` values for an event can be retrieved using [worldtabletennis/event-results](event-results.md).
- The `document_code` must match the pattern `^TT[A-Za-z0-9-]+$`.
- Supplying an unrecognized or mismatched `document_code` returns an upstream not-found error.
- Data comes from World Table Tennis and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/worldtabletennis/match.json`](../../../catalog/models/worldtabletennis/match.json) · Store page: https://www.sandbase.ai/model/worldtabletennis/match
