# Forever Codex Talents API: pricing, parameters and code examples

`forever-codex/talents` · data API · Forever Codex · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/forever-codex.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=forever-codex%2Ftalents#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Answer which talents a WoW Forever character can take or should consider at its level (one point per level from 10; row N needs 5*(N-1) points in its tree) and what is new or changed for a class.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=forever-codex%2Ftalents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=forever-codex%2Ftalents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "forever-codex/talents", "class": "druid"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('forever-codex/talents', {'class': 'druid'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("forever-codex/talents", {
  "class": "druid"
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
	result, err := c.Run(ctx, "forever-codex/talents", sandbase.Params{
		"class": "druid",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/forever-codex/talents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `class` | string | yes | Class slug.  |

## Details

Every talent of one World of Warcraft: Forever class, tree by tree: name (English and Spanish), spell id, row, ranks, passive or ability, requirements, the text with every rank's values, and what changed since Classic Era (new in Forever, from Season of Discovery, changed with the old version, or unchanged), plus the Classic Era talents that were removed.

### When to use

Answer which talents a WoW Forever character can take or should consider at its level (one point per level from 10; row N needs 5*(N-1) points in its tree) and what is new or changed for a class. Pair with `spec` for the stats the spec values.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/forever-codex/talents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"class": "druid"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `class` | string | Yes | Class slug. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "class": "warrior",
  "data_build": "1.60.1.70245",
  "name": "Warrior",
  "observed_at_ms": 1791590000000,
  "removed": [
    {
      "name": "Sword Specialization",
      "ranks": 5,
      "row": 5,
      "tree": "Arms"
    }
  ],
  "total_points": 51,
  "trees": [
    {
      "name": "Arms",
      "talents": [
        {
          "change": "reworded",
          "classic_era": "In Classic Era · Arms, row 1, 3 ranks Reduces the cost of your Heroic Strike ability by 1 rage point. Rank 3 (max): Reduces the cost of your Heroic Strike ab...",
          "description": "Reduces the cost of your Heroic Strike ability by 1/2/3 Rage.",
          "kind": "passive",
          "name": "Improved Heroic Strike",
          "name_es": "Golpe heroico mejorado",
          "ranks": 3,
          "requirements": [],
          "row": 1,
          "spell_id": 12282,
          "status": "changed",
          "status_label": "Changed since Classic Era"
        }
      ]
    }
  ],
  "url": "https://forever-codex.com/classes/warrior/"
}
```

### Notes

- Data comes from Forever Codex and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/forever-codex/talents.json`](../../../catalog/models/forever-codex/talents.json) · Store page: https://www.sandbase.ai/model/forever-codex/talents
