# PoE2DB Entity Details API: pricing, parameters and code examples

`poe2db-tw/get-entity` · data API · PoE2DB · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/poe2db.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=poe2db-tw%2Fget-entity#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use when you have a PoE2DB slug (from search_database) or a poe2db.tw/us/...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=poe2db-tw%2Fget-entity#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=poe2db-tw%2Fget-entity#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "poe2db-tw/get-entity", "slug": "Fireball"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('poe2db-tw/get-entity', {'slug': 'Fireball'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("poe2db-tw/get-entity", {
  "slug": "Fireball"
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
	result, err := c.Run(ctx, "poe2db-tw/get-entity", sandbase.Params{
		"slug": "Fireball",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/poe2db-tw/get-entity` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | PoE2DB entity slug (e.g. 'Fireball', 'Headhunter') or full poe2db.tw/us/... URL.  |

## Details

Returns detailed statistics, descriptions, modifiers, and page sections for a specific Path of Exile 2 database entry. It requires either an entity slug or a full poe2db.tw page URL as input.

### Use cases

- Displaying skill gem base stats, damage scaling, and tags in a build planner.
- Rendering tooltip popups for unique weapons and armor in inventory managers.
- Retrieving passive skill properties and modifier values for theorycrafting tools.
- Extracting page section outlines to discover related support gems and drop sources.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/poe2db-tw/get-entity" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "Fireball"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | Yes | PoE2DB entity slug (e.g. 'Fireball', 'Headhunter') or full poe2db.tw/us/... URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "description": "Launch a large ball of Fire which explodes on impact. The explosion Consumes a Fire Infusion if possible to launch a ring of smaller firebolts.",
  "flavour_text": null,
  "modifiers": [
    "Deals (16—266) to (24—399) Fire Damage"
  ],
  "name": "Fireball",
  "properties": [
    "Projectile, AoE, Fire, Repeatable"
  ],
  "sections": [
    "Recommended Support Gems /5"
  ],
  "slug": "Fireball",
  "type_line": "Spell",
  "url": "https://poe2db.tw/us/Fireball"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The official display name of the entity. |
| `slug` | The unique identifier string used in the database path. |
| `type_line` | The base category or item classification of the entity, such as Spell. |
| `description` | The functional explanation of the skill, item, or mechanic. |
| `flavour_text` | Lore text associated with the entity, or null if none is present. |
| `properties[]` | Key-value and tag strings listing requirements, tiers, and skill attributes. |
| `modifiers[]` | Stat lines and numerical modifier ranges applied by the entity. |
| `sections[]` | Section headings on the database page, including sub-item counts formatted as '/count'. |
| `url` | The direct web address for the entity on poe2db.tw. |

### Notes

- Accepts either a raw slug (such as 'Fireball' or 'Headhunter') or a full URL matching 'https://poe2db.tw/us/...'.
- Valid entity slugs can be located by querying [poe2db-tw/search-database](search-database.md).
- Entities lacking specific text attributes, such as skill gems without lore, return null for flavour_text.
- Data comes from PoE2DB and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/poe2db-tw/get-entity.json`](../../../catalog/models/poe2db-tw/get-entity.json) · Store page: https://www.sandbase.ai/model/poe2db-tw/get-entity
