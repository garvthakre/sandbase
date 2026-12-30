# Cito UFC Fighter Stats API: pricing, parameters and code examples

`cito/ufc-fighter-stats` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fufc-fighter-stats#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get one UFC fighter's striking, grappling, accuracy, defense, win-method, target and position statistics.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fufc-fighter-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fufc-fighter-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/ufc-fighter-stats", "fighter": "jon-jones"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/ufc-fighter-stats', {'fighter': 'jon-jones'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/ufc-fighter-stats", {
  "fighter": "jon-jones"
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
	result, err := c.Run(ctx, "cito/ufc-fighter-stats", sandbase.Params{
		"fighter": "jon-jones",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/ufc-fighter-stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `fighter` | string | yes | Fighter slug, such as jon-jones or islam-makhachev, from ufc/search.  |

## Details

The Cito UFC Fighter Stats API returns comprehensive career performance statistics for an individual UFC athlete. It requires a single fighter slug string as input. Returned metrics cover striking and grappling volumes, accuracies, defenses, fight times, and method-of-victory distributions.

### Use cases

- Build pre-fight statistical comparison cards between two matched UFC fighters.
- Analyze strike target distributions to understand whether a fighter prioritizes head, body, or leg attacks.
- Evaluate defensive wrestling capabilities by assessing takedown defense percentage and average control times.
- Calculate win and loss patterns across career finishes such as knockouts, submissions, and decisions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/ufc-fighter-stats" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"fighter": "jon-jones"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `fighter` | string | Yes | Fighter slug, such as jon-jones or islam-makhachev, from ufc/search. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "averageFightTimeSeconds": 892,
  "avgControlTimeSeconds": 211,
  "controlTime": "3:31",
  "dataAgeHours": 197.69,
  "dataFreshness": "2026-12-20T10:57:44.194Z",
  "fighterSlug": "jon-jones",
  "finishRate": 0.6429,
  "freshnessStatus": "cached",
  "knockdownAvg": 0.25,
  "lossesByMethod": {
    "complete": true,
    "decision": 0,
    "dq": 1,
    "koTko": 0,
    "other": 0,
    "submission": 0,
    "total": 1,
    "unknown": 0
  },
  "sigStrikeDefense": 0.64,
  "sigStrikesAbsorbedPerMin": 2.24,
  "sigStrikesByPosition": {
    "clinch": {
      "count": 250,
      "label": "Clinch",
      "percent": 0.16
    },
    "ground": {
      "count": 302,
      "label": "Ground",
      "percent": 0.19
    },
    "standing": {
      "count": 1012,
      "label": "Standing",
      "percent": 0.65
    }
  },
  "sigStrikesByTarget": {
    "body": {
      "count": 375,
      "label": "Body",
      "percent": 0.24
    },
    "head": {
      "count": 759,
      "label": "Head",
      "percent": 0.49
    },
    "leg": {
      "count": 430,
      "label": "Leg",
      "percent": 0.27
    }
  },
  "sigStrikesLandedPerMin": 4.38,
  "significantStrikesAttempted": 2655,
  "significantStrikesLanded": 1564,
  "strikingAccuracy": 0.59,
  "submissionAvgPer15Min": 0.46,
  "takedownAccuracy": 0.4592,
  "takedownAvgPer15Min": 1.89,
  "takedownDefense": 0.95,
  "takedownsAttempted": 98,
  "takedownsLanded": 45,
  "totalControlTimeSeconds": 5072,
  "warning": null,
  "winsByMethod": {
    "dec": {
      "count": 10,
      "label": "DEC",
      "percent": 0.36
    },
    "ko-tko": {
      "count": 11,
      "label": "KO/TKO",
      "percent": 0.39
    },
    "sub": {
      "count": 7,
      "label": "SUB",
      "percent": 0.25
    }
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `fighterSlug` | The unique identifier slug of the UFC fighter. |
| `averageFightTimeSeconds` | The fighter's average bout duration measured in seconds. |
| `strikingAccuracy` | The ratio of significant strikes landed to significant strikes attempted, expressed as a decimal. |
| `sigStrikesLandedPerMin` | Average number of significant strikes landed per minute of fight time. |
| `sigStrikesByPosition.standing.percent` | Percentage of total significant strikes delivered from a standing position, as a decimal. |
| `sigStrikesByTarget.head.count` | Total career count of significant strikes landed to the opponent's head. |
| `takedownDefense` | Percentage of opponent takedown attempts successfully defended, expressed as a decimal. |
| `totalControlTimeSeconds` | Total cumulative ground and clinch control time recorded across the fighter's career, in seconds. |
| `winsByMethod.ko-tko.count` | Total number of career wins achieved by knockout or technical knockout. |
| `lossesByMethod.dq` | Total number of career losses caused by disqualification. |

### Notes

- The required `fighter` parameter expects a normalized slug format (e.g., `jon-jones`), which can be discovered using [cito/ufc-search](ufc-search.md).
- Percentages for metrics such as accuracy, defense, strike breakdowns, and finish rates are represented as decimals from 0 to 1.
- To view individual fight outcomes and bout histories instead of aggregate career stats, use [cito/ufc-fighter-fights](ufc-fighter-fights.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/ufc-fighter-stats.json`](../../../catalog/models/cito/ufc-fighter-stats.json) · Store page: https://www.sandbase.ai/model/cito/ufc-fighter-stats
