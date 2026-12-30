# Wowhead News Article API: pricing, parameters and code examples

`wowhead/news-article` · data API · Wowhead · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wowhead.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wowhead%2Fnews-article#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read a news post found through `news_feed`, `news_list` or `search_suggest` (type 162) in full.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Fnews-article#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Fnews-article#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wowhead/news-article", "id": 384314}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wowhead/news-article', {'id': 384314})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wowhead/news-article", {
  "id": 384314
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
	result, err := c.Run(ctx, "wowhead/news-article", sandbase.Params{
		"id": 384314,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wowhead/news-article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number |  | News post id, e.g. 383029.  |
| `url` | string |  | Alternatively, a wowhead.com news URL (`/news=383029`, `/news=383029/slug` or `/{branch}/news/{slug}-383029`).  |

## Details

This API retrieves a single Wowhead news article using either its numeric post ID or relative page URL. It returns metadata such as author, timestamps, category section, and header image alongside the full article content in Wowhead markup and reader comments.

### Use cases

- Displaying the full body text and header image of an article discovered via a news feed.
- Monitoring comment discussions and community feedback on specific game patch announcements.
- Archiving published Wowhead news content and update timestamps in a local database.
- Rendering community news articles inside a World of Warcraft guild dashboard or chat bot.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wowhead/news-article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 384314}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | No | News post id, e.g. 383029. |
| `url` | string | No | Alternatively, a wowhead.com news URL (`/news=383029`, `/news=383029/slug` or `/{branch}/news/{slug}-383029`). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "author": "Squishei",
  "body_markup": "[db=live]Players who complete Astalor's questline in Patch 12.2 will receive a new glyph that changes the color of Blood Elf's Arcane Torrent to red!\r\n\r\nIn P...",
  "comment_count": 20,
  "comments": [
    {
      "body_markup": "We know. We saw your post a week ago.\n\nhttps://www.wowhead.com/news/new-red-eye-customization-available-for-blood-elves-in-patch-12-2-384229",
      "id": 6510643,
      "posted_at": "2026-12-25T09:02:19-06:00",
      "user": "NoShortageofThem"
    }
  ],
  "description": "Players who complete Astalor's questline in Patch 12.2 will receive a new glyph that changes the color of Blood Elf's Arcane Torrent to red!",
  "id": 384314,
  "image_url": "https://wow.zamimg.com/uploads/blog/images/56552-prey-questline-rewards-blood-elf-racial-customization-in-patch-12-2.jpg",
  "keywords": "News Type: PTR, General Information",
  "modified_at": "2026-12-24T22:19:33-06:00",
  "observed_at_ms": 1798442638782,
  "published_at": "2026-12-25T09:00:00-06:00",
  "section": "Retail",
  "title": "Prey Questline Rewards Blood Elf Racial Customization in Patch 12.2",
  "url": "https://www.wowhead.com/news/prey-questline-rewards-blood-elf-racial-customization-in-patch-12-2-384314"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numeric identifier of the news post. |
| `title` | The headline of the article. |
| `author` | The username of the Wowhead staff member who wrote the post. |
| `body_markup` | The complete article body formatted in Wowhead markup text. |
| `published_at` | The initial publication timestamp represented as an ISO 8601 string with UTC offset. |
| `modified_at` | The last modification timestamp represented as an ISO 8601 string with UTC offset. |
| `image_url` | The direct URL to the featured header image for the article. |
| `comment_count` | The total number of user comments left on the article. |
| `comments[].body_markup` | The text content of an individual reader comment. |
| `comments[].posted_at` | The time the comment was created, formatted as an ISO 8601 timestamp with UTC offset. |

### Notes

- Articles can be looked up either by their numeric `id` or by URL string formats like `/news=383029` or path slugs like `/news=383029/slug`.
- Article headlines and IDs for this endpoint can be discovered using [wowhead/news-list](news-list.md) or [wowhead/news-feed](news-feed.md).
- Article text and reader comments are returned as raw Wowhead markup (`[db=...]`) rather than rendered HTML.
- Data comes from Wowhead and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wowhead/news-article.json`](../../../catalog/models/wowhead/news-article.json) · Store page: https://www.sandbase.ai/model/wowhead/news-article
