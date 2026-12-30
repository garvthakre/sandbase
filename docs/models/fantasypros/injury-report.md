# FantasyPros NFL rankings and projections Injury Report API: pricing, parameters and code examples

`fantasypros/injury-report` · data API · FantasyPros NFL rankings and projections · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fantasypros-nfl-rankings-and-projections.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fantasypros%2Finjury-report#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who is hurt before setting a lineup, or one team's or position's injury designations for a week.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fantasypros%2Finjury-report#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fantasypros%2Finjury-report#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fantasypros/injury-report"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fantasypros/injury-report', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fantasypros/injury-report", {});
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
	result, err := c.Run(ctx, "fantasypros/injury-report", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fantasypros/injury-report` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `team` | string |  | Keep only this team's players (abbreviation such as DET, KC, SF). Pattern: ^[A-Za-z]{2,3}$.  |
| `week` | number |  | NFL week. Omit for the site's current report.  |
| `limit` | number |  | Page size. Default 100.  |
| `offset` | number |  | Skip this many matching entries (the previous page's next_offset).  |
| `season` | number |  | Season year; used with week. Omit for the current season.  |
| `status` | string |  | Keep only this status, matched case-insensitively against the site's label (Questionable, Doubtful, Out, IR, PUP, Suspended, ...) or its short code (Q, D, O, IR).  |
| `position` | string |  | Keep only this position.  |

## Details

This API returns the current or historical NFL injury report, detailing player statuses, specific injuries, practice participation logs, and estimated probabilities of playing. All query parameters are optional, defaulting to the latest active week across all teams and positions. Users can narrow results by team, position, status, season, or week, and paginate through entries using offset limits.

### Use cases

- Check game-day availability and injury designations before finalizing fantasy football starting lineups.
- Filter injury statuses by position to evaluate waiver wire opportunities for backup running backs or wide receivers.
- Track weekly practice participation trends (such as DNP or limited sessions) for questionable players.
- Retrieve past season and week injury reports to conduct historical player availability analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fantasypros/injury-report" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Page size. Default 100. |
| `offset` | number | No | Skip this many matching entries (the previous page's next_offset). |
| `position` | string | No | Keep only this position. |
| `season` | number | No | Season year; used with week. Omit for the current season. |
| `status` | string | No | Keep only this status, matched case-insensitively against the site's label (Questionable, Doubtful, Out, IR, PUP, Suspended, ...) or its short code (Q, D, O, IR). |
| `team` | string | No | Keep only this team's players (abbreviation such as DET, KC, SF). Pattern: ^[A-Za-z]{2,3}$. |
| `week` | number | No | NFL week. Omit for the site's current report. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "covid_count": 0,
  "filters": {
    "position": null,
    "status": null,
    "team": null
  },
  "injuries": [
    {
      "comment": null,
      "filename": "bijan-robinson.php",
      "injury_type": "Knee",
      "injury_update_date": "2026-12-26 16:41:41",
      "ir_weeks": [],
      "name": "Bijan Robinson",
      "player_id": 23133,
      "player_url": "https://www.fantasypros.com/nfl/players/bijan-robinson.php",
      "position": "RB",
      "practice": [
        "DNP"
      ],
      "practice_report_injury_type": "knee",
      "probability_of_playing": 0,
      "rank": 9,
      "status": "OUT",
      "status_short": "O",
      "team": "ATL",
      "yahoo_id": "40055"
    }
  ],
  "matched_count": 500,
  "next_offset": 100,
  "observed_at_ms": 1798475793103,
  "offset": 0,
  "season": null,
  "source_url": "https://partners.fantasypros.com/api/v1/player-injuries.php?sport=NFL",
  "sport": "NFL",
  "total_count": 500,
  "week": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `injuries[].name` | Full name of the injured player. |
| `injuries[].team` | Two- or three-letter abbreviation of the player's NFL team (e.g., ATL, SEA). |
| `injuries[].position` | Player's primary position abbreviation, such as RB or WR. |
| `injuries[].status` | Official injury designation, such as OUT, Questionable, Doubtful, or IR. |
| `injuries[].injury_type` | Specific body part or condition causing the designation, such as Knee or Concussion. |
| `injuries[].practice[]` | Three-entry list indicating participation status across practice days, such as DNP or Limit. |
| `injuries[].probability_of_playing` | Estimated likelihood of the player dressing and playing, represented as a numeric probability from 0 to 100. |
| `injuries[].injury_update_date` | Timestamp of the most recent injury report change in YYYY-MM-DD HH:MM:SS format. |
| `next_offset` | Offset value to supply in the subsequent request to fetch the next page of results, or null when exhausted. |

### Notes

- Pagination is managed via `limit` (default 100, maximum 200) and `offset`, with `next_offset` providing the marker for subsequent queries.
- Omit both `season` and `week` to return the most recently published injury report for the current week.
- Filter by player status using either complete labels (such as 'Questionable' or 'Out') or single-letter codes ('Q', 'O').
- To review how injuries impact forecasted performance, combine these statuses with projected points using [fantasypros/projections](projections.md).
- Data comes from FantasyPros NFL rankings and projections and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fantasypros/injury-report.json`](../../../catalog/models/fantasypros/injury-report.json) · Store page: https://www.sandbase.ai/model/fantasypros/injury-report
