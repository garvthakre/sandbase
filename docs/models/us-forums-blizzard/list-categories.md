# Blizzard US Forums Category Directory API: pricing, parameters and code examples

`us-forums-blizzard/list-categories` · data API · Blizzard US Forums · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/blizzard-us-forums.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=us-forums-blizzard%2Flist-categories#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discovery: find the category ids to pass to list_topics (for example the WoW: Forever categories on en/wow) or to read a site's structure.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=us-forums-blizzard%2Flist-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=us-forums-blizzard%2Flist-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "us-forums-blizzard/list-categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('us-forums-blizzard/list-categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("us-forums-blizzard/list-categories", {});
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
	result, err := c.Run(ctx, "us-forums-blizzard/list-categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/us-forums-blizzard/list-categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `site` | string |  | Forum site prefix on us.forums.blizzard.com. Known prefixes (robots.txt, 2026-09-22): wow, blizzard, blizzcon, d2r, d3, d4, diablo-immortal, hearthstone, heroes, overwatch, sc2, starcraft, warcraft3, warcraftrumble…  |
| `query` | string |  | Case-insensitive substring of the category name.  |
| `locale` | string |  | Locale path prefix: en, es or pt. Default `en`. Locales are separate forums, not translations.  |
| `parent_id` | number |  | Keep only the direct children of this category id; not_found when the id does not exist on the site.  |

## Details

This API retrieves a flattened list of categories and subcategories for a specified Blizzard forum site and locale. It allows filtering by parent category ID or by text search against the category name. The resulting category identifiers can be used to query forum topics directly.

### Use cases

- Discover category IDs needed to fetch topic listings from specific forum sections.
- Map the full hierarchical category structure of a Blizzard game forum.
- Search for targeted sub-forums matching specific keywords like game modes or regions.
- Monitor category activity levels using monthly and weekly topic creation metrics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/us-forums-blizzard/list-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Locale path prefix: en, es or pt. Default `en`. Locales are separate forums, not translations. |
| `parent_id` | number | No | Keep only the direct children of this category id; not_found when the id does not exist on the site. |
| `query` | string | No | Case-insensitive substring of the category name. |
| `site` | string | No | Forum site prefix on us.forums.blizzard.com. Known prefixes (robots.txt, 2026-09-22): wow, blizzard, blizzcon, d2r, d3, d4, diablo-immortal, hearthstone, heroes, overwatch, sc2, starcraft, warcraft3, warcraftrumble (en); d3, hearthstone, heroes, overwatch, sc2, warcraftrumble, wow (es); blizzard, d3, hearthstone, heroes, overwatch, sc2, warcraftrumble, wow (pt). Each locale/site pair is a separate Discourse forum with its own category, topic, post and user ids. Default `wow`. Pattern: ^[a-z0-9-]{1,32}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "description": "Discuss World of Warcraft",
      "id": 170,
      "name": "Community",
      "parent_category_id": null,
      "path": "community",
      "post_count": 0,
      "read_restricted": false,
      "slug": "community",
      "subcategory_ids": [
        171
      ],
      "topic_count": 0,
      "topics_month": 1657,
      "topics_week": 259,
      "url": "https://us.forums.blizzard.com/en/wow/c/community/170"
    }
  ],
  "count": 213,
  "locale": "en",
  "observed_at_ms": 1798441760387,
  "parent_id": null,
  "query": null,
  "site": "wow"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[].id` | Unique integer identifier for the forum category. |
| `categories[].name` | Display name of the category or subcategory. |
| `categories[].slug` | URL-friendly slug representing the category name. |
| `categories[].path` | Full relative URL hierarchy path including parent slugs. |
| `categories[].parent_category_id` | Integer ID of the parent category, or null if it is a top-level category. |
| `categories[].subcategory_ids` | Array of integer IDs representing the immediate child subcategories. |
| `categories[].topic_count` | Total cumulative count of topics created in this category. |
| `categories[].post_count` | Total cumulative count of posts authored across topics in this category. |
| `categories[].topics_month` | Number of new topics created within the category over the last 30 days. |
| `count` | Total number of categories returned in the response array. |

### Notes

- Each combination of `site` and `locale` represents an independent forum instance with distinct category and topic IDs.
- Filtering by `parent_id` returns only direct child categories and responds with `not_found` if the ID does not exist on the target site.
- Obtained category IDs can be passed directly to [us-forums-blizzard/list-topics](list-topics.md) to retrieve forum threads.
- Data comes from Blizzard US Forums and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/us-forums-blizzard/list-categories.json`](../../../catalog/models/us-forums-blizzard/list-categories.json) · Store page: https://www.sandbase.ai/model/us-forums-blizzard/list-categories
