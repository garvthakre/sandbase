# StartWho NFL fantasy projections Injury Report API: pricing, parameters and code examples

`startwho/injury-report` · data API · StartWho NFL fantasy projections · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/startwho-nfl-fantasy-projections.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=startwho%2Finjury-report#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who is hurt before setting a lineup.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=startwho%2Finjury-report#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=startwho%2Finjury-report#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "startwho/injury-report", "position": "QB"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('startwho/injury-report', {'position': 'QB'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("startwho/injury-report", {
  "position": "QB"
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
	result, err := c.Run(ctx, "startwho/injury-report", sandbase.Params{
		"position": "QB",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/startwho/injury-report` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `team` | string |  | Keep only this team (abbreviation).  |
| `position` | string |  | Keep only this position; the site lists QB, RB, WR and TE only.  |

## Details

This API returns the current NFL injury list including player names, teams, positions, injury designations, status codes, and platform fantasy rankings. Requests can optionally filter results by offensive position or NFL team abbreviation.

### Use cases

- Verify player availability status before locking in weekly fantasy football lineups.
- Identify injured starters to locate backup replacement options on waiver wires.
- Filter by team abbreviation to evaluate roster health and depth charts.
- Monitor real-time status updates and game designations for offensive skill positions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/startwho/injury-report" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"position": "QB"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `position` | string | No | Keep only this position; the site lists QB, RB, WR and TE only. |
| `team` | string | No | Keep only this team (abbreviation). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 37,
  "filters": {
    "position": "QB",
    "team": null
  },
  "injuries": [
    {
      "injury_type": "Knee",
      "name": "Geno Smith",
      "position": "QB",
      "rank": 210,
      "status_short": "O",
      "team": "NYJ",
      "updated_at_ms": 1798476646816
    }
  ],
  "observed_at_ms": 1798478270960,
  "source_url": "https://startwho.com/api/injuries",
  "total_count": 216,
  "updated_at_ms": 1798477941594
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of injury entries returned in the filtered response. |
| `total_count` | The total number of active injury records tracked across all teams and positions. |
| `injuries[].name` | The full name of the injured player. |
| `injuries[].position` | The offensive position of the player, limited to QB, RB, WR, or TE. |
| `injuries[].team` | The standard abbreviation of the player's NFL team. |
| `injuries[].injury_type` | The affected body part or non-injury reason for absence, such as 'Knee' or 'Coach's Decision'. |
| `injuries[].status_short` | The abbreviated official injury designation code, such as 'O' for Out. |
| `injuries[].rank` | The player's site-assigned fantasy ranking as an integer. |
| `injuries[].updated_at_ms` | The Unix timestamp in milliseconds indicating when the player's injury status was last changed. |

### Notes

- The position parameter only accepts four specific values: QB, RB, WR, and TE.
- Team filters must be provided as standard uppercase NFL abbreviations, such as 'NYJ' or 'CHI'.
- Pair injury statuses with forecasted point totals using [startwho/projections](projections.md).
- Data comes from StartWho NFL fantasy projections and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/startwho/injury-report.json`](../../../catalog/models/startwho/injury-report.json) · Store page: https://www.sandbase.ai/model/startwho/injury-report
