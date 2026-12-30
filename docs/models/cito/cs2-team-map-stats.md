# Cito Cs2 Team Map Stats API: pricing, parameters and code examples

`cito/cs2-team-map-stats` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fcs2-team-map-stats#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get one Counter-Strike 2 team's record on each map: played, won, win rate, pick rate, rounds and CT and T win rates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcs2-team-map-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcs2-team-map-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/cs2-team-map-stats", "team": "cs2-team-9565"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/cs2-team-map-stats', {'team': 'cs2-team-9565'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/cs2-team-map-stats", {
  "team": "cs2-team-9565"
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
	result, err := c.Run(ctx, "cito/cs2-team-map-stats", sandbase.Params{
		"team": "cs2-team-9565",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/cs2-team-map-stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `team` | string | yes | Team id or slug, such as cs2-team-9565 or vitality.  |

## Details

The Cito Cs2 Team Map Stats API returns competitive performance statistics broken down by map for a specified Counter-Strike 2 team. It requires a team identifier or slug as an input parameter and outputs win rates, pick rates, side-specific round win percentages, and overall map totals.

### Use cases

- Evaluating team map veto tendencies and pick rates ahead of an upcoming matchup.
- Comparing team side balance by analyzing Terrorist (T) versus Counter-Terrorist (CT) round win rates per map.
- Assessing a team's overall round differential and win rate across the active duty map pool.
- Checking recency of play by inspecting the last date a team competed on a specific map.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/cs2-team-map-stats" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"team": "cs2-team-9565"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `team` | string | Yes | Team id or slug, such as cs2-team-9565 or vitality. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "activeDutyPool": [
    "Ancient"
  ],
  "mapWinPercent": 71.1,
  "maps": [
    {
      "ctWinPercent": 64.4,
      "inPool": true,
      "latestPlayedAt": "2026-12-02T09:30:00.000Z",
      "losses": 35,
      "mapName": "Mirage",
      "pickPercent": 19.5,
      "played": 115,
      "roundDifferential": 310,
      "roundsAgainst": 1161,
      "roundsFor": 1471,
      "tWinPercent": 47.2,
      "winPercent": 69.6,
      "wins": 80
    }
  ],
  "teamId": "cs2-team-9565",
  "teamName": "Vitality",
  "totalMapWins": 420,
  "totalMaps": 591,
  "windowDays": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `teamName` | Official name of the Counter-Strike 2 team. |
| `activeDutyPool[]` | Name of a map currently in the active competitive tournament pool. |
| `mapWinPercent` | The team's cumulative map win percentage across all played maps, represented as a number from 0 to 100. |
| `totalMaps` | Total count of maps played by the team across the tracked period. |
| `maps[].mapName` | Name of the Counter-Strike 2 map (for example, Mirage or Inferno). |
| `maps[].played` | Number of times the team has played this map. |
| `maps[].winPercent` | Win rate on this specific map as a percentage. |
| `maps[].ctWinPercent` | Percentage of rounds won while playing on the Counter-Terrorist side on this map. |
| `maps[].tWinPercent` | Percentage of rounds won while playing on the Terrorist side on this map. |
| `maps[].latestPlayedAt` | ISO 8601 timestamp of the most recent match played on this map. |

### Notes

- The `team` parameter accepts either an explicit ID (such as `cs2-team-9565`) or a slug (such as `vitality`).
- To resolve team names to valid IDs or slugs, use [cito/cs2-search](cs2-search.md).
- The `windowDays` field indicates the number of days included in the statistical window, which returns `null` when all-time data is represented.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/cs2-team-map-stats.json`](../../../catalog/models/cito/cs2-team-map-stats.json) · Store page: https://www.sandbase.ai/model/cito/cs2-team-map-stats
