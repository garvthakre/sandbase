# Cito Cod Team Record API: pricing, parameters and code examples

`cito/cod-team-record` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fcod-team-record#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get one Call of Duty team's match and map record.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcod-team-record#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcod-team-record#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/cod-team-record", "team": "optic-texas"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/cod-team-record', {'team': 'optic-texas'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/cod-team-record", {
  "team": "optic-texas"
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
	result, err := c.Run(ctx, "cito/cod-team-record", sandbase.Params{
		"team": "optic-texas",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/cod-team-record` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `team` | string | yes | Team slug, such as optic-texas, from cod/standings.  |

## Details

This API returns the overall performance and stage-by-stage record for a specific Call of Duty team. It provides match wins, map wins, current win/loss streaks, and recent match sequences. Requests require a valid team slug as an input parameter.

### Use cases

- Displaying a Call of Duty team's current season win-loss record on an esports profile page.
- Comparing team map win rates across different competitive tournament stages.
- Tracking team momentum using recent match sequences and active streak counters.
- Populating team performance metrics alongside rankings in a competitive dashboard.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/cod-team-record" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"team": "optic-texas"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `team` | string | Yes | Team slug, such as optic-texas, from cod/standings. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "byStage": [
    {
      "losses": 2,
      "mapLosses": 9,
      "mapRecord": "15-9",
      "mapWins": 15,
      "record": "4-2",
      "stage": "CDL Kickoff Pro-AM Tournament",
      "wins": 4
    }
  ],
  "mapRecord": {
    "formatted": "28-18",
    "losses": 18,
    "winPercentage": 60.9,
    "wins": 28
  },
  "matchesPlayed": 12,
  "organization": {
    "name": "OpTic Texas",
    "shortName": "TX",
    "slug": "optic-texas"
  },
  "recentForm": "LWLWWWLWLW",
  "record": {
    "formatted": "8-4",
    "losses": 4,
    "winPercentage": 66.7,
    "wins": 8
  },
  "season": "2027",
  "streak": {
    "count": 1,
    "formatted": "1L",
    "type": "L"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `byStage[].stage` | Name of the competitive tournament stage or event. |
| `byStage[].record` | Match win-loss record formatted as wins-losses for a specific stage. |
| `byStage[].mapRecord` | Map win-loss record formatted as wins-losses for a specific stage. |
| `matchesPlayed` | Total count of competitive matches played across the season. |
| `organization.slug` | Standardized identifier and slug for the organization. |
| `recentForm` | Sequence of recent match outcomes represented by characters 'W' for win and 'L' for loss. |
| `record.winPercentage` | Overall season match win percentage expressed as a floating-point number. |
| `mapRecord.winPercentage` | Overall season map win percentage expressed as a floating-point number. |
| `streak.formatted` | Formatted string representing the team's active streak, such as '1L'. |
| `season` | The competition season year as a string. |

### Notes

- Team slugs can be discovered using [cito/cod-standings](cod-standings.md).
- The request accepts a single team slug string in the JSON payload, such as 'optic-texas'.
- For map-specific tactical breakdowns by game mode, see [cito/cod-team-map-stats](cod-team-map-stats.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/cod-team-record.json`](../../../catalog/models/cito/cod-team-record.json) · Store page: https://www.sandbase.ai/model/cito/cod-team-record
