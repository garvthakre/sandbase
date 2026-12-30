# Wowhead News List API: pricing, parameters and code examples

`wowhead/news-list` · data API · Wowhead · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wowhead.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wowhead%2Fnews-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse or page through Wowhead news beyond the RSS window, or filter by news type.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Fnews-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Fnews-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wowhead/news-list"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wowhead/news-list', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wowhead/news-list", {});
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
	result, err := c.Run(ctx, "wowhead/news-list", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wowhead/news-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number. A page past `total_pages` is `not_found`.  |
| `type` | number |  | News type id filter (24 = Forever, 1 = Live, 2 = PTR, 3 = Beta, 8 = Classic, 23 = Seasonal, 10 = TBC, 17 = Wrath, 21 = Cata, 22 = Mists, 20 = WoW, 6 = Diablo, 16 = Diablo IV, ...).  |
| `branch` | string |  | Game branch path prefix. Omit for the retail (live) site.  |

## Details

This API retrieves a paginated list of 20 Wowhead news posts per page. It optionally accepts a game branch name, a news type identifier, and a page number to filter and browse historical articles beyond the standard RSS window. Responses include article titles, authors, canonical URLs, publication dates, category tags, and total page counts.

### Use cases

- Retrieve historical Wowhead news articles that have aged out of the standard RSS feed window.
- Filter news posts by game branch such as PTR or Classic to monitor branch-specific updates.
- Fetch recent articles categorized by topic type, such as PTR, Diablo IV, or Seasonal content.
- Extract article IDs to fetch full post content through the news-article endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wowhead/news-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `branch` | string | No | Game branch path prefix. Omit for the retail (live) site. |
| `page` | number | No | 1-based page number. A page past `total_pages` is `not_found`. |
| `type` | number | No | News type id filter (24 = Forever, 1 = Live, 2 = PTR, 3 = Beta, 8 = Classic, 23 = Seasonal, 10 = TBC, 17 = Wrath, 21 = Cata, 22 = Mists, 20 = WoW, 6 = Diablo, 16 = Diablo IV, ...). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "branch": null,
  "count": 20,
  "data_env": 1,
  "next_page": 2,
  "observed_at_ms": 1798437866602,
  "page": 1,
  "pinned_posts": [
    {
      "author": "Squishei",
      "id": 384252,
      "pinned": true,
      "posted_local": "2026/12/15 at 5:05 PM",
      "posted_relative": "12 days ago",
      "preview": "Blizzard has posted hotfixes for today, which includes granting extra potions on extra life in Talebound and preventing players from using the Talebound Stor...",
      "retired": false,
      "tags": [
        {
          "id": 16,
          "name": "Blue Post"
        }
      ],
      "thumbnail_url": "https://wow.zamimg.com/uploads/blog/images/56499-extra-potions-on-extra-life-in-talebound-patch-12-2-hotfixes-for-december-15.jpg",
      "title": "Extra Potions on Extra Life in Talebound - Patch 12.1.7 Hotfixes for December 15",
      "type_id": 1,
      "type_name": "Live",
      "url": "https://www.wowhead.com/news/extra-potions-on-extra-life-in-talebound-patch-12-2-hotfixes-for-december-15-384252"
    }
  ],
  "posts": [
    {
      "author": "Squishei",
      "id": 384314,
      "pinned": false,
      "posted_local": "2026/12/25 at 9:00 AM",
      "posted_relative": "2 days ago",
      "preview": "Players who complete Astalor's questline in Patch 12.2 will receive a new glyph that changes the color of Blood Elf's Arcane Torrent to red!",
      "retired": false,
      "tags": [
        {
          "id": 324,
          "name": "General Information"
        }
      ],
      "thumbnail_url": "https://wow.zamimg.com/uploads/blog/images/56552-prey-questline-rewards-blood-elf-racial-customization-in-patch-12-2.jpg",
      "title": "Prey Questline Rewards Blood Elf Racial Customization in Patch 12.2",
      "type_id": 2,
      "type_name": "PTR",
      "url": "https://www.wowhead.com/news/prey-questline-rewards-blood-elf-racial-customization-in-patch-12-2-384314"
    }
  ],
  "total_pages": 1598,
  "type": null,
  "url": "https://www.wowhead.com/news"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `page` | The current 1-based page number returned in the response. |
| `total_pages` | Total number of available pages matching the query parameters. |
| `next_page` | The 1-based index of the subsequent page, or null if on the final page. |
| `pinned_posts[].id` | Unique integer identifier of a pinned news article. |
| `posts[].id` | Unique integer identifier of a news article, used to look up full content via [wowhead/news-article](news-article.md). |
| `posts[].title` | Headline title of the news article. |
| `posts[].posted_local` | Publication timestamp formatted as YYYY/MM/DD at H:MM AM/PM. |
| `posts[].tags[].name` | Display label for a category or topic tag assigned to the article. |
| `posts[].type_name` | Descriptive category name corresponding to the article's type ID, such as Live or PTR. |
| `posts[].url` | Full canonical URL of the news article on Wowhead. |

### Notes

- Pages are 1-based, and requesting a `page` number greater than `total_pages` returns a `not_found` error.
- Omit `branch` to view news for the retail live game, or specify prefixes like `ptr` or `classic` to scope results.
- Pass the returned `posts[].id` into [wowhead/news-article](news-article.md) to retrieve the complete text and media of an article.
- Data comes from Wowhead and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wowhead/news-list.json`](../../../catalog/models/wowhead/news-list.json) · Store page: https://www.sandbase.ai/model/wowhead/news-list
