# NFL.com Injury Report API: pricing, parameters and code examples

`nfl/injury-report` · data API · NFL.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nfl-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nfl%2Finjury-report#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull weekly NFL player practice participation details and game status designations by season, week, season type, and team abbreviation.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nfl%2Finjury-report#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nfl%2Finjury-report#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nfl/injury-report"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nfl/injury-report', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nfl/injury-report", {});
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
	result, err := c.Run(ctx, "nfl/injury-report", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nfl/injury-report` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `team` | string |  | Club UUID (e.g. 10400200-f401-4e53-5175-0974e4f16cf7) or NFL abbreviation (ATL, AZ, KC, LAR, LV, WAS...). Pattern: ^[A-Za-z0-9-]+$.  |
| `week` | number |  | Week number. Defaults to the current league week (required when `season` is not the current season).  |
| `season` | number |  | Season year (e.g. 2026). Defaults to the current league calendar season.  |
| `season_type` | string |  | Season type: PRE, REG or POST (case-insensitive). Defaults to the current calendar phase, REG for other seasons. Pattern: ^([Pp][Rr][Ee]\|[Rr][Ee][Gg]\|[Pp][Oo][Ss][Tt])$.  |

## Details

The NFL.com Injury Report API returns official practice participation details and game-status injury designations for NFL players on a weekly basis. Users can query reports league-wide or target a specific club using team identifiers, season years, and week numbers. When parameters are omitted, it defaults to the current league calendar week and season phase.

### Use cases

- Tracking weekly practice participation changes (full, limited, or did not participate) for fantasy football lineups.
- Checking official final game designations such as Questionable, Doubtful, or Out ahead of kickoff.
- Filtering injury reports for a single franchise using club abbreviations like ATL or KC.
- Auditing historical weekly injury reports across prior regular and postseason weeks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nfl/injury-report" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `season` | number | No | Season year (e.g. 2026). Defaults to the current league calendar season. |
| `season_type` | string | No | Season type: PRE, REG or POST (case-insensitive). Defaults to the current calendar phase, REG for other seasons. Pattern: ^([Pp][Rr][Ee]/[Rr][Ee][Gg]/[Pp][Oo][Ss][Tt])$. |
| `team` | string | No | Club UUID (e.g. 10400200-f401-4e53-5175-0974e4f16cf7) or NFL abbreviation (ATL, AZ, KC, LAR, LV, WAS...). Pattern: ^[A-Za-z0-9-]+$. |
| `week` | number | No | Week number. Defaults to the current league week (required when `season` is not the current season). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 343,
  "country": "US",
  "language": "en",
  "observed_at_ms": 1798475789190,
  "report_date": "2026-12-26",
  "reports": [
    {
      "injuries": [
        "Hamstring"
      ],
      "injury_status": "OUT",
      "player": {
        "display_name": "Billy Bowman Jr.",
        "first_name": "Billy",
        "gsis_id": "00-0040156",
        "headshot_url": "https://static.www.nfl.com/image/upload/t_q-best/league/mbkdinv8urtidys4hfwe",
        "id": "3200424f-5766-9654-778d-1d85c852b173",
        "last_name": "Bowman",
        "position": "CB"
      },
      "practice_days": [
        {
          "date": "2026-12-23",
          "status": "FULL"
        }
      ],
      "practice_injuries": [
        "Hamstring"
      ],
      "practice_status": "DIDNOT",
      "report_date": "2026-12-25",
      "season": 2026,
      "season_type": "REG",
      "team": {
        "abbreviation": "ATL",
        "full_name": "Atlanta Falcons",
        "id": "10400200-f401-4e53-5175-0974e4f16cf7",
        "logo_url": "https://static.www.nfl.com/t_q-best/league/api/clubs/logos/ATL",
        "web_url": "https://www.nfl.com/teams/atlanta-falcons/"
      },
      "week": 16
    }
  ],
  "season": 2026,
  "season_type": "REG",
  "source_url": "https://www.nfl.com/injuries/league/2026/reg16",
  "team": null,
  "week": 16,
  "weeks_available": [
    1
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of individual player injury report records returned for the specified week. |
| `reports[].injury_status` | Official game-status designation for the upcoming matchup, such as OUT, DOUBTFUL, or QUESTIONABLE (null if no final status is assigned). |
| `reports[].injuries[]` | Specific body part or injury classification listed for the player's game status. |
| `reports[].practice_status` | Most recent practice participation designation, such as FULL, LIMITED, or DIDNOT. |
| `reports[].practice_days[].date` | Date of the logged practice session in ISO 8601 YYYY-MM-DD format. |
| `reports[].practice_days[].status` | Participation level recorded on that specific practice date (e.g., FULL, LIMITED, or DIDNOT). |
| `reports[].player.gsis_id` | The NFL GSIS player identifier formatted as a hyphenated code (e.g., 00-0040156). |
| `reports[].team.abbreviation` | Standard uppercase NFL team abbreviation, such as ATL. |
| `weeks_available[]` | List of integer week numbers that currently have available injury reports for the selected season and phase. |

### Notes

- The `week` parameter is required when requesting data for any season other than the current league calendar season.
- The `team` parameter accepts either an official NFL club abbreviation (e.g., ATL, KC, LAR) or a club UUID.
- For active team personnel and depth charts matching these reports, cross-reference with [nfl/team-roster](team-roster.md) or discover team identifiers via [nfl/teams](teams.md).
- Data comes from NFL.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nfl/injury-report.json`](../../../catalog/models/nfl/injury-report.json) · Store page: https://www.sandbase.ai/model/nfl/injury-report
