# Zockify Stat Weights API: pricing, parameters and code examples

`zockify/stat-weights` · data API · Zockify · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/zockify.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=zockify%2Fstat-weights#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Answer which stats matter most for a WoW Forever class or role (stat priority), or pick a `preset` id for `gear_items`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=zockify%2Fstat-weights#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=zockify%2Fstat-weights#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "zockify/stat-weights"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('zockify/stat-weights', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("zockify/stat-weights", {});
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
	result, err := c.Run(ctx, "zockify/stat-weights", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/zockify/stat-weights` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `class` | string |  | Only presets for this class. Omit for every preset.  |

## Details

This API returns editorial stat weight presets and hit cap thresholds for World of Warcraft Forever class roles from Zockify's gear planner. It accepts an optional class parameter to filter results or returns all available presets when omitted. These values represent baseline recommendations rather than live simulation results.

### Use cases

- Display baseline stat priorities for a specific class specialization such as Fury Warrior.
- Retrieve preset identifiers needed when querying gear recommendations via [zockify/gear-items](gear-items.md).
- Calculate remaining hit rating needed to reach the cap by comparing base caps with talent assumptions.
- Populate class gear planning interfaces with preconfigured stat evaluation weights.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/zockify/stat-weights" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `class` | string | No | Only presets for this class. Omit for every preset. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "class": null,
  "data_build": "1.60.1.71619",
  "data_generated": "2026-12-25T09:20:08Z",
  "observed_at_ms": 1798474544469,
  "presets": [
    {
      "class": "warrior",
      "hit": {
        "cap_pct": 8,
        "dual_wield_cap_pct": 27,
        "from_talents_pct": 0,
        "note": "No general hit talent assumed; Furious Precision only affects off-hand attacks."
      },
      "id": "war-fury",
      "name": "Fury Warrior",
      "weights": [
        {
          "stat": "dps.mainhand",
          "weight": 12.59
        }
      ]
    }
  ],
  "url": "https://www.zockify.com/forever/gear/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data_build` | Game client version string associated with the stat weight data. |
| `presets[].id` | Unique string identifier for the role preset, used in related gear endpoints. |
| `presets[].name` | Human-readable label for the specialization and role. |
| `presets[].class` | Lowercase name of the character class. |
| `presets[].hit.cap_pct` | Standard hit percentage required to reach the combat hit cap. |
| `presets[].hit.dual_wield_cap_pct` | Hit percentage required for dual-wield auto-attacks, or null if not applicable. |
| `presets[].hit.from_talents_pct` | Percentage of hit rating assumed to be provided by default talent choices. |
| `presets[].weights[].stat` | Name or identifier of the evaluated attribute, such as Expertise or dps.mainhand. |
| `presets[].weights[].weight` | Numerical score factor assigned to one unit of the specified stat. |

### Notes

- Pass a lowercase class name such as 'druid' to the 'class' parameter to restrict the results, or send an empty JSON body to fetch all classes.
- Preset IDs retrieved from 'presets[].id' can be passed directly to [zockify/gear-items](gear-items.md) to evaluate equipment rankings.
- Dual-wield hit caps ('hit.dual_wield_cap_pct') evaluate to null for specializations that do not dual wield.
- Data comes from Zockify and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/zockify/stat-weights.json`](../../../catalog/models/zockify/stat-weights.json) · Store page: https://www.sandbase.ai/model/zockify/stat-weights
