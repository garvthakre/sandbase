# ForeverDB Item API: pricing, parameters and code examples

`foreverdb/item` · data API · ForeverDB · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/foreverdb.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=foreverdb%2Fitem#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up an item from a `bis` pick or alternative, or any game item id (ids are shared with Wowhead).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=foreverdb%2Fitem#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=foreverdb%2Fitem#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "foreverdb/item", "id": 7915}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('foreverdb/item', {'id': 7915})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("foreverdb/item", {
  "id": 7915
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
	result, err := c.Run(ctx, "foreverdb/item", sandbase.Params{
		"id": 7915,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/foreverdb/item` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number | yes | Item id.  |

## Details

The ForeverDB Item API returns full item attributes, numeric stats, equipment requirements, and acquisition methods for a single World of Warcraft: Forever item. It requires a single numeric item ID, which shares the standard ID space used by Wowhead. The returned payload includes gear classifications, 3D render URLs, and crafting or drop details.

### Use cases

- Looking up detailed stat profiles for item IDs retrieved from [foreverdb/bis](bis.md).
- Rendering equipment tooltips displaying armor, stat allocations, and level requirements in an armory or gear planner.
- Checking whether an item is unique to the Forever client or marked as speculation.
- Identifying drop sources, crafting professions, or vendors required to obtain a specific item.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/foreverdb/item" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 7915}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | Yes | Item id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "armor": 173,
  "binds": "Binds when equipped",
  "category": "Armor",
  "damage": null,
  "data_build": "1.60.1.71619",
  "data_date": "2026-12-28",
  "dps": null,
  "effects": [],
  "id": 7915,
  "image_url": "https://foreverdb.net/img/models/16084.webp",
  "item_level": 35,
  "name": "Barbaric Iron Helm",
  "new_in_forever": false,
  "observed_at_ms": 1798477300476,
  "properties": [
    "Item level 35"
  ],
  "quality": "Uncommon",
  "required_level": 30,
  "sell_price": "33s 37c",
  "slot": "Head",
  "sources": [
    "Crafted with Blacksmithing (Forever client)"
  ],
  "sources_note": null,
  "speculation": null,
  "stats": [
    {
      "stat": "Agility",
      "value": 9
    }
  ],
  "subtype": "Mail",
  "summary": "Barbaric Iron Helm is an Uncommon Mail Head armor piece (item level 35, requires level 30) in the WoW Forever client. Where it comes from: Crafted with Black...",
  "url": "https://foreverdb.net/item/7915"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numeric identifier for the item. |
| `name` | Display name of the item. |
| `quality` | Item rarity tier, such as Uncommon, Rare, or Epic. |
| `item_level` | Internal power level of the item. |
| `required_level` | Minimum character level required to use or equip the item. |
| `armor` | Total physical armor value provided by the item, or null if not applicable. |
| `stats[].stat` | Name of the attribute modified by equipping the item, such as Strength or Agility. |
| `stats[].value` | Numeric magnitude of the stat modification. |
| `sources[]` | List of acquisition methods, including drop locations, vendors, quests, or crafting requirements. |
| `image_url` | Direct URL pointing to the item model render image. |

### Notes

- The request requires a single numeric `id` corresponding to game item database IDs.
- Requests for item IDs not present in the Forever database return a `not_found` response.
- Use item IDs from [foreverdb/bis](bis.md) to query this endpoint for comprehensive item information.
- Data comes from ForeverDB and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/foreverdb/item.json`](../../../catalog/models/foreverdb/item.json) · Store page: https://www.sandbase.ai/model/foreverdb/item
