# Wowhead News Feed API: pricing, parameters and code examples

`wowhead/news-feed` · data API · Wowhead · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wowhead.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wowhead%2Fnews-feed#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The quickest way to get recent Wowhead news for a game branch with exact timestamps and source links (for example WoW Forever news).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Fnews-feed#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Fnews-feed#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wowhead/news-feed"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wowhead/news-feed', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wowhead/news-feed", {});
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
	result, err := c.Run(ctx, "wowhead/news-feed", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wowhead/news-feed` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `feed` | string |  | RSS feed slug from https://www.wowhead.com/news/rss/{feed}. Observed working: `all`, `all-wow`, `forever`. Defaults to `all`. An unknown slug is `not_found`. Pattern: ^[a-z0-9-]+$.  |
| `limit` | number |  | Keep only the newest N items of the feed (the RSS endpoint has no size parameter and always carries the latest 40). Omit for the whole feed.  |

## Details

The Wowhead News Feed API retrieves recent news articles published across Wowhead's RSS feeds. It accepts an optional feed slug to target specific game versions alongside an optional item limit. The response includes structured metadata, timestamps, summaries, and full HTML article bodies.

### Use cases

- Displaying recent World of Warcraft updates and patch announcements in a community dashboard.
- Triggering automated notifications or webhook alerts when new game coverage is published.
- Fetching the latest news articles for specific game branches like WoW Classic or PTR cycles.
- Rendering article summaries and cover images within a gaming companion mobile application.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wowhead/news-feed" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `feed` | string | No | RSS feed slug from https://www.wowhead.com/news/rss/{feed}. Observed working: `all`, `all-wow`, `forever`. Defaults to `all`. An unknown slug is `not_found`. Pattern: ^[a-z0-9-]+$. |
| `limit` | number | No | Keep only the newest N items of the feed (the RSS endpoint has no size parameter and always carries the latest 40). Omit for the whole feed. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 40,
  "feed": "all",
  "feed_count": 40,
  "items": [
    {
      "category": "PTR",
      "content_html": "Players who complete Astalor's questline in Patch 12.2 will receive a new glyph that changes the color of Blood Elf's Arcane Torrent to red!<p>In Patch 12.2,...",
      "guid": "https://www.wowhead.com/news=384314",
      "id": 384314,
      "image_url": "https://wow.zamimg.com/uploads/blog/images/56552-prey-questline-rewards-blood-elf-racial-customization-in-patch-12-2.jpg",
      "published_at": "2026-12-25T09:00:00-06:00",
      "published_at_raw": "Fri, 25 Dec 2026 09:00:00 -0600",
      "summary_html": "Players who complete Astalor's questline in Patch 12.2 will receive a new glyph that changes the color of Blood Elf's Arcane Torrent to red!<br><br><em><b><a...",
      "title": "Prey Questline Rewards Blood Elf Racial Customization in Patch 12.2",
      "url": "https://www.wowhead.com/news=384314/prey-questline-rewards-blood-elf-racial-customization-in-patch-12-2"
    }
  ],
  "language": "en-US",
  "last_build_date": "2026-12-28T00:04:00-06:00",
  "observed_at_ms": 1798437856669,
  "title": "Wowhead News",
  "url": "https://www.wowhead.com/news/rss/all"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of news items returned in the current response. |
| `feed` | The feed identifier slug used for the request, such as 'all' or 'forever'. |
| `feed_count` | The total number of available items present in the underlying feed, typically 40. |
| `items[].id` | The unique numeric identifier of the Wowhead news article. |
| `items[].title` | The headline of the news article. |
| `items[].category` | The primary editorial category assigned to the article, such as 'PTR'. |
| `items[].url` | The canonical web URL pointing to the full article on Wowhead. |
| `items[].image_url` | The direct URL to the hero or thumbnail image associated with the post. |
| `items[].published_at` | The article publication timestamp formatted as an ISO 8601 string with timezone offset. |
| `items[].content_html` | The full HTML body of the article as published in the news feed. |

### Notes

- The underlying RSS feed always retains the latest 40 items; use the 'limit' parameter to return fewer items.
- Supported feed slugs follow the regex '^[a-z0-9-]+$' (such as 'all', 'all-wow', or 'forever'); invalid slugs return a 'not_found' error.
- This endpoint does not support offset pagination; use [wowhead/news-list](news-list.md) to paginate further back or filter by category type.
- Data comes from Wowhead and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wowhead/news-feed.json`](../../../catalog/models/wowhead/news-feed.json) · Store page: https://www.sandbase.ai/model/wowhead/news-feed
