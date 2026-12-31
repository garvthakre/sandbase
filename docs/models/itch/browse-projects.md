# itch.io Project Catalog API: pricing, parameters and code examples

`itch/browse-projects` · data API · itch.io · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/itch-io.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=itch%2Fbrowse-projects#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find projects by category filters (for example free game assets tagged furniture).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=itch%2Fbrowse-projects#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=itch%2Fbrowse-projects#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "itch/browse-projects", "classification": "games"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('itch/browse-projects', {'classification': 'games'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("itch/browse-projects", {
  "classification": "games"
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
	result, err := c.Run(ctx, "itch/browse-projects", sandbase.Params{
		"classification": "games",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/itch/browse-projects` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `free` | boolean |  | Only free projects (the /free segment). Counts as one filter segment.  |
| `page` | number |  | Page number, 36 projects per page. Pass the next_page from a previous response.  |
| `sort` | string |  | Optional sort/collection segment. Counts as one filter segment.  |
| `tags` | array |  | Tag slugs (see list_tags), at most two. Each counts as one filter segment.  |
| `genre` | string |  | Genre slug without the genre- prefix, e.g. rpg, platformer, action. Counts as one filter segment. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |
| `classification` | string | yes | Browse section: games or game-assets.  |

## Details

Returns paginated lists of itch.io projects based on taxonomy filters such as classification, genre, tags, pricing, and sort order. It requires selecting a classification ('games' or 'game-assets') and accepts optional filtering criteria including up to two tags and a page number. Each response yields up to 36 project summaries containing pricing, platform support, creator metadata, and media links.

### Use cases

- Discover newly published free games within a specific genre like RPG or platformer.
- Retrieve game assets tagged with specific categories such as furniture or 2D sprites.
- Monitor active discounts and sales across popular simulation or action games.
- Build a category-based discovery feed by stepping through successive project pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/itch/browse-projects" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"classification": "games"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `classification` | string | Yes | Browse section: games or game-assets. |
| `free` | boolean | No | Only free projects (the /free segment). Counts as one filter segment. |
| `genre` | string | No | Genre slug without the genre- prefix, e.g. rpg, platformer, action. Counts as one filter segment. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |
| `page` | number | No | Page number, 36 projects per page. Pass the next_page from a previous response. |
| `sort` | string | No | Optional sort/collection segment. Counts as one filter segment. |
| `tags` | array<string> | No | Tag slugs (see list_tags), at most two. Each counts as one filter segment. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "classification": "games",
  "next_page": 2,
  "num_items": 36,
  "observed_at_ms": 1798474127946,
  "page": 1,
  "path": "/games",
  "projects": [
    {
      "creator": {
        "name": "Remina",
        "url": "https://hereisremina.itch.io",
        "user_id": "11728634"
      },
      "game_id": "3213391",
      "genre": "Visual Novel",
      "has_gif": true,
      "platforms": [],
      "price_note": null,
      "price_text": null,
      "rating": null,
      "sale_tag": null,
      "sale_url": null,
      "short_text": "A winter getaway takes a dangerous turn",
      "thumbnail": "https://img.itch.zone/aW1nLzM0ODUwNjcxLmdpZg==/315x250%23c/0wCCwB.gif",
      "title": "Chilling Devotion (Day 1-2 Update!)",
      "url": "https://hereisremina.itch.io/chilling-devotion"
    }
  ],
  "source_url": "https://itch.io/games?format=json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `classification` | The browse category queried, such as 'games' or 'game-assets'. |
| `next_page` | The integer page number to pass in subsequent requests to retrieve the next set of results, or null if no further pages exist. |
| `num_items` | The number of project records returned in the current response page. |
| `projects[].game_id` | The unique numerical identifier for the project on itch.io as a string. |
| `projects[].title` | The display name of the project. |
| `projects[].creator.name` | The username or display name of the project's developer or publisher. |
| `projects[].platforms[]` | Supported operating systems or delivery methods, such as 'Play in browser' or 'Download for Windows'. |
| `projects[].price_text` | The formatted minimum price string including currency symbol, or null if the item is free. |
| `projects[].sale_tag` | The current discount percentage label (e.g., '-75%'), or null if the project is not on sale. |
| `projects[].thumbnail` | The full HTTPS image URL for the project's cover thumbnail or animated GIF. |

### Notes

- Results are paginated at 36 items per page; supply the value from `next_page` to the `page` request parameter to fetch the next set.
- The `tags` array accepts a maximum of two tag slugs, which can be looked up using [itch/list-tags](list-tags.md).
- For keyword-based queries rather than structured category browsing, use [itch/search-projects](search-projects.md), or use [itch/get-project](get-project.md) to view detailed metadata for an individual `game_id`.
- Data comes from itch.io and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/itch/browse-projects.json`](../../../catalog/models/itch/browse-projects.json) · Store page: https://www.sandbase.ai/model/itch/browse-projects
