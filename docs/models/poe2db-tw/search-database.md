# PoE2DB Database Search API: pricing, parameters and code examples

`poe2db-tw/search-database` · data API · PoE2DB · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/poe2db.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=poe2db-tw%2Fsearch-database#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Start here to find a Path of Exile 2 gem, unique item, passive, or wiki page slug for get_entity.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=poe2db-tw%2Fsearch-database#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=poe2db-tw%2Fsearch-database#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "poe2db-tw/search-database"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('poe2db-tw/search-database', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("poe2db-tw/search-database", {});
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
	result, err := c.Run(ctx, "poe2db-tw/search-database", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/poe2db-tw/search-database` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of results to return.  |
| `query` | string |  | Optional case-insensitive search term (e.g. 'Fireball', 'Headhunter', 'Chaos Orb').  |
| `offset` | number |  | Zero-based pagination offset.  |
| `category` | string |  | Optional category filter matching the database desc field (e.g. 'Skill Gems', 'Support Gems', 'Unique', 'Passive', 'Wiki', 'Monster').  |

## Details

This API searches the Path of Exile 2 database index for entities including skill gems, unique items, passives, monsters, and wiki pages. It accepts an optional case-insensitive search query, a category filter, and offset-based pagination arguments. It returns a paginated list of matching items with their names, categories, web URLs, and entity slugs.

### Use cases

- Finding an entity slug by item or skill name to fetch full details with poe2db-tw/get-entity.
- Filtering database entries to browse specific categories such as Support Gems, Passives, or Uniques.
- Powering autocomplete search bars in Path of Exile 2 build planners and item lookup tools.
- Paginating through all available wiki entries and patch notes indexed in the database.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/poe2db-tw/search-database" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional category filter matching the database desc field (e.g. 'Skill Gems', 'Support Gems', 'Unique', 'Passive', 'Wiki', 'Monster'). |
| `limit` | number | No | Maximum number of results to return. |
| `offset` | number | No | Zero-based pagination offset. |
| `query` | string | No | Optional case-insensitive search term (e.g. 'Fireball', 'Headhunter', 'Chaos Orb'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_next": true,
  "items": [
    {
      "category": "Passive",
      "label": "Death Offering",
      "slug": "_Death_Offering",
      "url": "https://poe2db.tw/us/_Death_Offering"
    }
  ],
  "limit": 20,
  "offset": 0,
  "total": 8518
}
```

### Response fields

| Field | Meaning |
|---|---|
| `has_next` | True if additional results exist beyond the current page offset and limit. |
| `items[]` | List of database entities matching the search parameters. |
| `items[].category` | Entity category classification, such as Passive, Unique, or Wiki. |
| `items[].label` | Display name or title of the item, skill, or wiki page. |
| `items[].slug` | Unique URL-safe identifier for the entity used in item-specific lookups. |
| `items[].url` | Full HTTPS URL to the entity page on the PoE2DB website. |
| `limit` | Maximum number of results returned in the response. |
| `offset` | Zero-based index of the first result returned in the current page. |
| `total` | Total number of entities matching the search criteria across all pages. |

### Notes

- Pass the returned `slug` value to [poe2db-tw/get-entity](get-entity.md) to retrieve complete stats, requirements, and metadata for a specific entity.
- Pagination is handled with zero-based `offset` and `limit`, with `has_next` confirming if further pages remain.
- All request parameters are optional; sending an empty JSON object returns the full database index from offset zero.
- The `query` filter performs case-insensitive matching against entity names.
- Data comes from PoE2DB and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/poe2db-tw/search-database.json`](../../../catalog/models/poe2db-tw/search-database.json) · Store page: https://www.sandbase.ai/model/poe2db-tw/search-database
