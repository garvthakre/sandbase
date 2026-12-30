# Fantasy Football Calculator NFL Rankings API: pricing, parameters and code examples

`fantasyfootballcalculator/rankings` · data API · Fantasy Football Calculator NFL · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fantasy-football-calculator-nfl.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fantasyfootballcalculator%2Frankings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

This week's start/sit order and projected points for a position in standard, PPR, half-PPR or 2-QB scoring, or long-term dynasty and rookie rankings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fantasyfootballcalculator%2Frankings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fantasyfootballcalculator%2Frankings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fantasyfootballcalculator/rankings", "position": "ALL"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fantasyfootballcalculator/rankings', {'position': 'ALL'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fantasyfootballcalculator/rankings", {
  "position": "ALL"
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
	result, err := c.Run(ctx, "fantasyfootballcalculator/rankings", sandbase.Params{
		"position": "ALL",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fantasyfootballcalculator/rankings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Return only the top N. Omit for everything the page lists: the whole table for dynasty, rookie and positions with under 50 players, the site's top 50 for other season-long pages (reported as partial coverage).  |
| `format` | string |  | standard (non-PPR), ppr, half-ppr or 2qb weekly rankings with projections; dynasty or rookie (dynasty rookie) rankings. 2qb projections use standard scoring. Default ppr.  |
| `position` | string | yes | ALL (overall), QB, RB, WR, TE, K, DST (team defense) or FLX (RB/WR/TE). Rookie rankings have no K or DST. Season-long pages stop at the site's top 50, so ALL and FLX cover fewer players than the per-position pages…  |

## Details

This API returns weekly NFL player fantasy rankings, projected fantasy points, and long-term dynasty or rookie ranks from Fantasy Football Calculator. Requests accept a scoring format (such as PPR or standard), an offensive or defensive position, and an optional result limit.

### Use cases

- Set weekly start and sit lineups by checking position-specific projected fantasy points.
- Evaluate flex spot options across running backs, wide receivers, and tight ends in PPR or half-PPR formats.
- Prepare for upcoming dynasty drafts using long-term dynasty and rookie prospect rankings.
- Identify backup options and bye-week replacements by filtering rankings down to specific positions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fantasyfootballcalculator/rankings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"position": "ALL"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `format` | string | No | standard (non-PPR), ppr, half-ppr or 2qb weekly rankings with projections; dynasty or rookie (dynasty rookie) rankings. 2qb projections use standard scoring. Default ppr. |
| `limit` | number | No | Return only the top N. Omit for everything the page lists: the whole table for dynasty, rookie and positions with under 50 players, the site's top 50 for other season-long pages (reported as partial coverage). |
| `position` | string | Yes | ALL (overall), QB, RB, WR, TE, K, DST (team defense) or FLX (RB/WR/TE). Rookie rankings have no K or DST. Season-long pages stop at the site's top 50, so ALL and FLX cover fewer players than the per-position pages together; call QB, RB, WR, TE, K and DST for depth. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "format": "ppr",
  "last_updated": "2026-12-28",
  "observed_at_ms": 1798475950606,
  "players": [
    {
      "age": null,
      "bye_week": 6,
      "name": "Joe Burrow",
      "player_url": "https://fantasyfootballcalculator.com/players/joe-burrow",
      "position": "QB",
      "projected_points": 29.1,
      "rank": 1,
      "team": "CIN"
    }
  ],
  "position": "ALL",
  "season": 2026,
  "source_url": "https://fantasyfootballcalculator.com/rankings/ppr",
  "total_count": 50,
  "week": 16
}
```

### Response fields

| Field | Meaning |
|---|---|
| `format` | The scoring system or ranking category evaluated, such as ppr, standard, dynasty, or rookie. |
| `week` | The NFL regular season week number corresponding to the current projections. |
| `season` | The four-digit NFL season year. |
| `last_updated` | The calendar date when the source rankings were generated, in YYYY-MM-DD format. |
| `players[].rank` | The player's ordinal ranking position within the requested format and position filter. |
| `players[].name` | The full name of the NFL player. |
| `players[].team` | The three-letter abbreviation of the player's current NFL team. |
| `players[].projected_points` | The projected fantasy score for the current week, or null on dynasty and rookie lists. |
| `players[].age` | The player's age in years for dynasty and rookie formats, or null for weekly season-long formats. |
| `players[].bye_week` | The regular season week number during which the player's team is on a bye. |

### Notes

- Season-long pages return up to 50 players per request; query specific positions (such as QB or WR) rather than ALL or FLX to retrieve deeper player pools.
- Weekly season-long rankings return projected_points with a null age, while dynasty and rookie rankings populate age and leave projected_points as null.
- For preseason draft benchmarks instead of weekly projections, use the [fantasyfootballcalculator/adp](adp.md) API.
- Data comes from Fantasy Football Calculator NFL and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fantasyfootballcalculator/rankings.json`](../../../catalog/models/fantasyfootballcalculator/rankings.json) · Store page: https://www.sandbase.ai/model/fantasyfootballcalculator/rankings
