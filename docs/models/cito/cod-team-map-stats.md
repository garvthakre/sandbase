# Cito Cod Team Map Stats API: pricing, parameters and code examples

`cito/cod-team-map-stats` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fcod-team-map-stats#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get one Call of Duty team's pick, ban and win rates by map and mode.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcod-team-map-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcod-team-map-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/cod-team-map-stats", "team": "optic-texas"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/cod-team-map-stats', {'team': 'optic-texas'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/cod-team-map-stats", {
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
	result, err := c.Run(ctx, "cito/cod-team-map-stats", sandbase.Params{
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

Same call via the path form: `POST /v1/api/cito/cod-team-map-stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `team` | string | yes | Team slug, such as optic-texas, from cod/standings.  |

## Details

This API returns performance statistics for a Call of Duty team broken down by map and game mode. It requires a team slug as an input parameter. The response provides overall match counts, ranked best and worst maps, and detailed breakdowns of picks, bans, scores, and win rates.

### Use cases

- Evaluate a team's veto strategy by checking pick and ban frequencies for each map and mode.
- Compare a team's win rates across game modes such as Hardpoint, Search and Destroy, and Hijack.
- Populate pre-match broadcast graphics highlighting a squad's best and worst maps.
- Analyze average points scored and conceded to assess team dominance on specific map rotations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/cod-team-map-stats" \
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
  "bestMaps": [
    {
      "losses": 1,
      "map": "Coal",
      "mapsPlayed": 6,
      "record": "5-1",
      "winRate": 83.3,
      "wins": 5
    }
  ],
  "byMap": [
    {
      "byMode": [
        {
          "avgPointsAgainst": 187.3,
          "avgPointsFor": 166.5,
          "losses": 3,
          "mapsPlayed": 4,
          "mode": "Hijack",
          "record": "1-3",
          "timesBanned": 3,
          "timesPicked": 1,
          "winRate": 25,
          "wins": 1
        }
      ],
      "map": "Munition",
      "overall": {
        "losses": 5,
        "mapsPlayed": 9,
        "record": "4-5",
        "winRate": 44.4,
        "wins": 4
      }
    }
  ],
  "byMode": [
    {
      "losses": 8,
      "mapsPlayed": 20,
      "mode": "Hardpoint",
      "record": "12-8",
      "winRate": 60,
      "wins": 12
    }
  ],
  "filter": {
    "description": "2027 season",
    "type": "season",
    "value": "2027"
  },
  "organization": {
    "name": "OpTic Texas",
    "shortName": "TX",
    "slug": "optic-texas"
  },
  "totalMapsPlayed": 46,
  "totalMatches": 12,
  "worstMaps": [
    {
      "losses": 3,
      "map": "Reactor U92",
      "mapsPlayed": 5,
      "record": "2-3",
      "winRate": 40,
      "wins": 2
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `organization.slug` | Slug identifier for the team. |
| `totalMatches` | Total number of series or matches played in the recorded filter period. |
| `totalMapsPlayed` | Total number of individual game maps played across all matches. |
| `bestMaps[].map` | Name of the map where the team has one of their highest win rates. |
| `bestMaps[].winRate` | Win percentage on the specified map, formatted as a float out of 100. |
| `byMap[].map` | Name of the map evaluated in the detailed breakdown. |
| `byMap[].byMode[].mode` | Game mode played on the map, such as Hardpoint or Search and Destroy. |
| `byMap[].byMode[].timesPicked` | Number of times this map and mode combination was selected during map vetoes. |
| `byMap[].byMode[].timesBanned` | Number of times this map and mode combination was banned during map vetoes. |
| `byMap[].byMode[].avgPointsFor` | Average score achieved by the team per game for this map and mode. |

### Notes

- The `team` parameter requires a team slug, which can be retrieved from [cito/cod-standings](cod-standings.md).
- Data returned reflects the competitive season identified in the `filter` response object.
- For overall match outcomes and series records outside of map-specific stats, use [cito/cod-team-record](cod-team-record.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/cod-team-map-stats.json`](../../../catalog/models/cito/cod-team-map-stats.json) · Store page: https://www.sandbase.ai/model/cito/cod-team-map-stats
