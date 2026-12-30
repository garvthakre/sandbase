# Wowhead Tooltip API: pricing, parameters and code examples

`wowhead/tooltip` · data API · Wowhead · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wowhead.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wowhead%2Ftooltip#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up a game entity's name and tooltip by id (ids come from `search_suggest`).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Ftooltip#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Ftooltip#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wowhead/tooltip", "id": 19019, "type": "item"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wowhead/tooltip', {'id': 19019, 'type': 'item'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wowhead/tooltip", {
  "id": 19019,
  "type": "item"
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
	result, err := c.Run(ctx, "wowhead/tooltip", sandbase.Params{
		"id": 19019,
		"type": "item",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wowhead/tooltip` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number | yes | Entity id.  |
| `type` | string | yes | Entity type slug: item, spell, npc, quest, achievement, object, zone, faction, currency, ... Pattern: ^[a-z-]+$.  |
| `locale` | number |  | Locale id: 0 en (default), 2 fr, 3 de, 4 cn, 5 tw, 6 es, 7 mx, 8 ru, 9 pt, 10 it, 11 ko.  |
| `data_env` | number |  | Data environment id: 1 live (default), 2 PTR, 4 Classic, 5 TBC, 6 Wrath, 7 Cata, 8 Mists Classic, 11 Diablo 4, 16 Forever.  |

## Details

The Wowhead Tooltip API returns database metadata and rendered tooltip HTML for a specified game entity, such as an item, spell, quest, or NPC. It requires an entity type and numerical ID, with optional parameters to select the data environment and language locale. The response includes the entity name, quality tier, icon asset name, and full HTML markup matching the in-game tooltip display.

### Use cases

- Displaying in-game item or spell stats inside custom community tools and build planners.
- Embedding rich Wowhead-style hover tooltips on fan sites or guild roster pages.
- Fetching item quality levels and icon filenames for external inventory trackers.
- Translating item names and tooltip text into different supported language locales.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wowhead/tooltip" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 19019, "type": "item"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `data_env` | number | No | Data environment id: 1 live (default), 2 PTR, 4 Classic, 5 TBC, 6 Wrath, 7 Cata, 8 Mists Classic, 11 Diablo 4, 16 Forever. |
| `id` | number | Yes | Entity id. |
| `locale` | number | No | Locale id: 0 en (default), 2 fr, 3 de, 4 cn, 5 tw, 6 es, 7 mx, 8 ru, 9 pt, 10 it, 11 ko. |
| `type` | string | Yes | Entity type slug: item, spell, npc, quest, achievement, object, zone, faction, currency, ... Pattern: ^[a-z-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data_env": 1,
  "icon": "inv_sword_39",
  "id": 19019,
  "locale": 0,
  "name": "Thunderfury, Blessed Blade of the Windseeker",
  "observed_at_ms": 1798442643228,
  "page_url": "https://www.wowhead.com/item=19019",
  "quality": 5,
  "spells": [],
  "tooltip_html": "<table><tr><td><!--nstart--><b class=\"q5\">Thunderfury, Blessed Blade of the Windseeker</b><!--nend--><!--ndstart--><!--ndend--><span class=\"q\"><br>Item Level...",
  "type": "item",
  "url": "https://nether.wowhead.com/tooltip/item/19019?dataEnv=1&locale=0"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numerical identifier for the requested entity. |
| `type` | Entity type slug matching the request, such as item, spell, or npc. |
| `name` | Display name of the entity in the requested locale. |
| `quality` | Numerical quality or rarity tier of the item or entity (for example, 5 for Legendary). |
| `icon` | Identifier slug for the entity's icon graphic asset. |
| `tooltip_html` | Raw HTML string representing the rendered in-game tooltip. |
| `page_url` | Full web URL to the entity's primary page on Wowhead. |
| `spells` | Array containing associated spell references or effects, empty if none are attached. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the tooltip data was captured. |
| `data_env` | Numerical ID representing the game version environment, such as 1 for Live or 4 for Classic. |

### Notes

- Entity IDs that are not recognized by the database return a not_found error response.
- The type parameter accepts lowercase hyphenated strings matching entity categories like item, spell, npc, quest, or achievement.
- Game environments default to 1 (Live) and locales default to 0 (English) unless explicitly specified in the request.
- To display related coverage or strategies for items and quests, consult [wowhead/guides-search](guides-search.md).
- Data comes from Wowhead and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wowhead/tooltip.json`](../../../catalog/models/wowhead/tooltip.json) · Store page: https://www.sandbase.ai/model/wowhead/tooltip
