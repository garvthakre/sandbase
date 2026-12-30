# Cito Cod Standings API: pricing, parameters and code examples

`cito/cod-standings` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fcod-standings#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get the current Call of Duty League standings: rank, CDL points, and match and map records per team.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcod-standings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcod-standings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/cod-standings"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/cod-standings', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/cod-standings", {});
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
	result, err := c.Run(ctx, "cito/cod-standings", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/cod-standings` with the body above minus `model`.

## Details

The Cito Cod Standings API returns the current Call of Duty League leaderboard with one entry per team. Each entry includes the team's rank, total CDL points, map records, match records, and strength of schedule metrics. The request requires no parameters and accepts an empty JSON object.

### Use cases

- Displaying live Call of Duty League standings on an esports dashboard.
- Evaluating playoff qualification scenarios based on accumulated CDL points.
- Comparing map and series win percentages across competitive teams.
- Assessing tournament performance using map and match strength of schedule metrics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/cod-standings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "standings": [
    {
      "cdlPoints": 30,
      "city": "Las Vegas",
      "mapRecord": {
        "losses": 5,
        "played": 24,
        "winPct": 0.792,
        "wins": 19
      },
      "matchRecord": {
        "losses": 0,
        "played": 6,
        "winPct": 1,
        "wins": 6
      },
      "orgSlug": "faze-vegas",
      "rank": 1,
      "strengthOfSchedule": {
        "map": 0.5038167938931297,
        "match": 0.5294117647058824
      },
      "teamName": "FaZe Vegas"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `standings[]` | List of team standings ordered by league rank. |
| `standings[].rank` | Current leaderboard rank of the team as an integer starting at 1. |
| `standings[].teamName` | Official display name of the Call of Duty team. |
| `standings[].orgSlug` | Hyphenated identifier string for the team's organization. |
| `standings[].cdlPoints` | Total Call of Duty League points earned by the team. |
| `standings[].city` | Home city associated with the franchise. |
| `standings[].matchRecord.wins` | Number of match series won. |
| `standings[].matchRecord.winPct` | Proportion of match series won, formatted as a decimal between 0 and 1. |
| `standings[].mapRecord.played` | Total individual game maps played across all match series. |
| `standings[].strengthOfSchedule.match` | Relative difficulty rating of opponents faced in matches, formatted as a decimal fraction. |

### Notes

- Requests require an empty JSON object body (`{}`); there are no supported filters or query parameters.
- Standings are sorted in ascending order by rank.
- For detailed historical team records, see [cito/cod-team-record](cod-team-record.md).
- For map-specific breakdown stats by team, see [cito/cod-team-map-stats](cod-team-map-stats.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/cod-standings.json`](../../../catalog/models/cito/cod-standings.json) · Store page: https://www.sandbase.ai/model/cito/cod-standings
