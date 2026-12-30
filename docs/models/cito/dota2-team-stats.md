# Cito Dota2 Team Stats API: pricing, parameters and code examples

`cito/dota2-team-stats` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fdota2-team-stats#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get one Dota 2 team's aggregate statistics: record, win rate, game length, kills and objectives.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fdota2-team-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fdota2-team-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/dota2-team-stats", "team": "team-spirit"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/dota2-team-stats', {'team': 'team-spirit'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/dota2-team-stats", {
  "team": "team-spirit"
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
	result, err := c.Run(ctx, "cito/dota2-team-stats", sandbase.Params{
		"team": "team-spirit",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/dota2-team-stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `team` | string | yes | Team id or slug, such as team-spirit, from dota2/search.  |

## Details

This API returns aggregated competitive statistics for a single Dota 2 team, including their total match count, win-loss-draw record, and calculated win rate. It requires a single team identifier passed as either a numeric team ID or a URL slug.

### Use cases

- Displaying high-level team performance records on an esports team profile page.
- Comparing win rates and match totals across competing Dota 2 rosters.
- Evaluating historical win-loss records prior to tournament matchups.
- Verifying team IDs and match volume when building competitive esports databases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/dota2-team-stats" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"team": "team-spirit"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `team` | string | Yes | Team id or slug, such as team-spirit, from dota2/search. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "draws": 6,
  "enrichedPlayerStatRows": 1315,
  "losses": 47,
  "matches": 125,
  "teamId": "14009",
  "winRate": 0.576,
  "winRateDenominator": "wins + losses + draws",
  "wins": 72
}
```

### Response fields

| Field | Meaning |
|---|---|
| `teamId` | The unique numeric identifier for the team, returned as a string. |
| `matches` | The total number of matches recorded for the team. |
| `wins` | The total number of matches won by the team. |
| `losses` | The total number of matches lost by the team. |
| `draws` | The total number of matches ending in a tie or draw. |
| `winRate` | The overall win rate as a decimal float between 0 and 1. |
| `winRateDenominator` | The formula used to compute the win rate denominator, specifying which match outcomes are counted. |
| `enrichedPlayerStatRows` | The total count of individual player performance records aggregated into this team summary. |

### Notes

- The `team` parameter accepts either a team slug (such as `team-spirit`) or a team ID string, which can be discovered using [cito/dota2-search](dota2-search.md).
- The `winRate` calculation accounts for draws in its denominator rather than counting only completed wins and losses.
- To view individual match results rather than aggregate totals, use [cito/dota2-matches-past](dota2-matches-past.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/dota2-team-stats.json`](../../../catalog/models/cito/dota2-team-stats.json) · Store page: https://www.sandbase.ai/model/cito/dota2-team-stats
