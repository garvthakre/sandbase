# Cito Ufc Rankings API: pricing, parameters and code examples

`cito/ufc-rankings` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fufc-rankings#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Get the current UFC rankings in every division, champion included.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fufc-rankings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fufc-rankings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/ufc-rankings"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/ufc-rankings', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/ufc-rankings", {});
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
	result, err := c.Run(ctx, "cito/ufc-rankings", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/ufc-rankings` with the body above minus `model`.

## Details

The Cito Ufc Rankings API provides the latest official UFC rankings across all weight divisions, including current champions and ranked contenders. It requires no input parameters and returns division names, current rank numbers, rank movements, and detailed fighter records.

### Use cases

- Displaying up-to-date UFC divisional leaderboards and champions on a sports dashboard.
- Tracking rank movement and position changes for fighters over time.
- Enriching upcoming bout previews with current divisional ranks for competing fighters.
- Verifying championship status and official win-loss records across divisions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/ufc-rankings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "rankings": [
    {
      "championStatus": "champion",
      "country": "Russia",
      "division": "Bantamweight",
      "fighter": {
        "championStatus": "champion",
        "country": "Russia",
        "dataAgeHours": 32.94,
        "dataFreshness": "2026-12-27T07:33:07.206Z",
        "division": "Bantamweight",
        "flag": "🇷🇺",
        "freshnessStatus": "cached",
        "isActive": true,
        "name": "Petr Yan",
        "nickname": "No Mercy",
        "record": {
          "draws": 0,
          "losses": 5,
          "noContest": null,
          "text": "21-5-0 (W-L-D)",
          "wins": 21
        },
        "recordText": "21-5-0 (W-L-D)",
        "slug": "petr-yan",
        "warning": null
      },
      "fighterName": "Petr Yan",
      "fighterSlug": "petr-yan",
      "flag": "🇷🇺",
      "id": "221aa39f-ce46-49d3-9db7-ca1d5cb9d93f",
      "isChampion": true,
      "movement": {
        "amount": 0,
        "direction": "same",
        "label": "No change"
      },
      "normalizedDivision": "bantamweight",
      "previousRank": null,
      "rank": null,
      "rankChange": null,
      "rankChangeText": null,
      "rankText": "C",
      "system": "meta"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `rankings[].division` | Name of the UFC weight class, such as Bantamweight. |
| `rankings[].isChampion` | Boolean flag indicating whether the fighter currently holds the championship title in this division. |
| `rankings[].rank` | Numerical position of the contender in the division, returning null for champions. |
| `rankings[].rankText` | Text representation of the rank, displaying 'C' for champions or the numeric string rank for contenders. |
| `rankings[].fighterName` | Full name of the ranked fighter. |
| `rankings[].fighterSlug` | URL-friendly string identifier for the fighter. |
| `rankings[].movement.direction` | Direction of rank change since the previous update, such as 'same', 'up', or 'down'. |
| `rankings[].fighter.record.text` | Formatted summary of the fighter's career fight record (wins-losses-draws and no-contests). |
| `rankings[].fighter.isActive` | Boolean status indicating whether the fighter is currently active. |

### Notes

- The endpoint takes an empty JSON object `{}` as its request body and does not support filtering parameters or pagination.
- Champions have a null value for `rank`, a `championStatus` of 'champion', and `rankText` set to 'C'.
- To look up detailed profiles or match histories for fighters returned in the rankings, use the [cito/ufc-fighter](ufc-fighter.md) and [cito/ufc-fighter-fights](ufc-fighter-fights.md) APIs.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/ufc-rankings.json`](../../../catalog/models/cito/ufc-rankings.json) · Store page: https://www.sandbase.ai/model/cito/ufc-rankings
