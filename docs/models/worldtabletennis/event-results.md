# World Table Tennis Event Results API: pricing, parameters and code examples

`worldtabletennis/event-results` · data API · World Table Tennis · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/world-table-tennis.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=worldtabletennis%2Fevent-results#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Official match results for one WTT/ITTF event, identified by its numeric event id (from `events`).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=worldtabletennis%2Fevent-results#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=worldtabletennis%2Fevent-results#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "worldtabletennis/event-results", "event_id": 3246}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('worldtabletennis/event-results', {'event_id': 3246})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("worldtabletennis/event-results", {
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
	result, err := c.Run(ctx, "worldtabletennis/event-results", sandbase.Params{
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

Same call via the path form: `POST /v1/api/worldtabletennis/event-results` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `take` | number |  | Maximum matches returned, latest first.  |
| `round` | string |  | FNL, SFNL, QFNL, 8FNL, R32, R64, R128, RND1, RND2, RND3 or GP (any group; GP01.. for one group).  |
| `event_id` | number | yes | WTT event id, e.g. 3246 for Europe Smash Sweden 2026.  |
| `sub_event` | string |  | Men/Women Singles, Men/Women/Mixed Doubles, Men/Women/Mixed Team.  |
| `include_scores` | boolean |  | Embed the shaped match card under `match`; false returns the index only.  |

## Details

This API returns official match results for a specific World Table Tennis (WTT) or ITTF tournament. It requires a numeric event ID and can optionally filter matches by round or sub-event category. By default, responses include detailed match scorecards containing competitor details, game-by-game scores, and winners.

### Use cases

- Displaying final results and bracket outcomes for concluded tournament rounds.
- Retrieving game-by-game scoring timelines for individual matches within an event.
- Tracking completed official match outcomes as they finalize during in-progress tournaments.
- Filtering tournament match archives to extract specific sub-events such as Men's Singles or Mixed Doubles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/worldtabletennis/event-results" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"event_id": 3246}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `event_id` | number | Yes | WTT event id, e.g. 3246 for Europe Smash Sweden 2026. |
| `include_scores` | boolean | No | Embed the shaped match card under `match`; false returns the index only. |
| `round` | string | No | FNL, SFNL, QFNL, 8FNL, R32, R64, R128, RND1, RND2, RND3 or GP (any group; GP01.. for one group). |
| `sub_event` | string | No | Men/Women Singles, Men/Women/Mixed Doubles, Men/Women/Mixed Team. |
| `take` | number | No | Maximum matches returned, latest first. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "event_id": 3246,
  "event_url": "https://www.worldtabletennis.com/eventInfo?eventId=3246",
  "filters": {
    "round": null,
    "sub_event": null
  },
  "matches": [
    {
      "age_group": null,
      "document_code": "TTEMSINGLES-----------FNL-000100----------",
      "event_id": 3246,
      "match": {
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
        "game_scores": [
          "11-5"
        ],
        "is_team_tie": false,
        "match_number": 100,
        "overall_score": "4-1",
        "round": "Final",
        "round_code": "FNL",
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
      },
      "match_number": 100,
      "result_status": "OFFICIAL",
      "round": "Final",
      "round_code": "FNL",
      "start_local": "2026-08-16T19:00:00",
      "sub_event": "MS",
      "sub_event_name": "Men Singles"
    }
  ],
  "observed_at_ms": 1798478514239,
  "source_url": "https://wtt-web-frontdoor-cthahjeqhbh6aqe3.a01.azurefd.net/websitearchivedresults/3246/officialresult/officialresult.json",
  "total_matching": 307,
  "total_official": 307
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of match records returned in the current response payload. |
| `total_matching` | The total number of matches in the event that match the applied query filters. |
| `matches[].document_code` | Unique official document identifier for the match record. |
| `matches[].sub_event` | Short code identifying the category or discipline, such as MS for Men's Singles or WS for Women's Singles. |
| `matches[].round_code` | Code for the tournament stage, such as FNL for Final or SFNL for Semifinal. |
| `matches[].match.duration` | Elapsed match time represented in HH:MM:SS format. |
| `matches[].match.competitors[].players[].ittf_id` | Numeric player identifier assigned by the ITTF as a string. |
| `matches[].match.game_scores[]` | String representations of individual game outcomes formatted as home-away point totals. |
| `matches[].match.winner.id` | Identifier of the winning player or pair. |

### Notes

- Event identifiers can be retrieved using [worldtabletennis/events](events.md).
- Set `include_scores` to `false` to return an index of matches without the nested `match` details.
- The `take` parameter controls the maximum number of records returned, ordered latest first.
- Requests for invalid event IDs or events that do not yet have official results return an upstream not-found error.
- Data comes from World Table Tennis and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/worldtabletennis/event-results.json`](../../../catalog/models/worldtabletennis/event-results.json) · Store page: https://www.sandbase.ai/model/worldtabletennis/event-results
