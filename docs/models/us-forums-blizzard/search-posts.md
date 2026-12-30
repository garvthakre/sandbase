# Blizzard US Forums Search Posts API: pricing, parameters and code examples

`us-forums-blizzard/search-posts` · data API · Blizzard US Forums · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/blizzard-us-forums.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=us-forums-blizzard%2Fsearch-posts#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Blizzard US forums by query keywords with filters for site, category, and date range. Get matching posts, author details, and topic metadata.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=us-forums-blizzard%2Fsearch-posts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=us-forums-blizzard%2Fsearch-posts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "us-forums-blizzard/search-posts", "query": "#slug"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('us-forums-blizzard/search-posts', {'query': '#slug'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("us-forums-blizzard/search-posts", {
  "query": "#slug"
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
	result, err := c.Run(ctx, "us-forums-blizzard/search-posts", sandbase.Params{
		"query": "#slug",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/us-forums-blizzard/search-posts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based results page. Continue with next_page and next_offset as a pair.  |
| `site` | string |  | Forum site prefix on us.forums.blizzard.com. Known prefixes (robots.txt, 2026-09-22): wow, blizzard, blizzcon, d2r, d3, d4, diablo-immortal, hearthstone, heroes, overwatch, sc2, starcraft, warcraft3, warcraftrumble…  |
| `after` | string |  | Only posts on or after this YYYY-MM-DD date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `order` | string |  | latest (newest post first), likes (most liked post first; the site answers this order as recent posts then older posts, each sorted by likes, and the page is re-sorted so like_count is descending within the page),…  |
| `query` | string | yes | Free text; the site's own operators (`#slug`, `@user`, `in:title`, `after:`, `group:name`) are also accepted verbatim. `group:blizzard-tracker` keeps only posts by Blizzard staff (the public Blizzard Tracker group,…  |
| `before` | string |  | Only posts before this YYYY-MM-DD date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `locale` | string |  | Locale path prefix: en, es or pt. Default `en`. Locales are separate forums, not translations.  |
| `offset` | number |  | Offset within the upstream page, default 0. Pass the prior next_offset together with next_page.  |
| `category` | string |  | Category slug to restrict to (`housing`, or `parent:child` for a subcategory).  |
| `max_results` | number |  | Maximum rows returned from this page window. Continue with both next_page and next_offset.  |

## Details

This API performs full-text searches across Blizzard US forum sites and returns matching posts with topic metadata, author details, post snippets, and URLs. It accepts search queries alongside optional filters for forum site, locale, category slug, date ranges, and result ordering.

### Use cases

- Find player feedback on specific gameplay topics sorted by latest post.
- Track official Blizzard staff statements on an issue using the `group:blizzard-tracker` search filter.
- Monitor discussions within a specific category, such as `#housing`, published after a given date.
- Retrieve matching post and topic IDs to fetch entire threads using [us-forums-blizzard/get-topic](get-topic.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/us-forums-blizzard/search-posts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "#slug"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `after` | string | No | Only posts on or after this YYYY-MM-DD date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `before` | string | No | Only posts before this YYYY-MM-DD date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `category` | string | No | Category slug to restrict to (`housing`, or `parent:child` for a subcategory). |
| `locale` | string | No | Locale path prefix: en, es or pt. Default `en`. Locales are separate forums, not translations. |
| `max_results` | number | No | Maximum rows returned from this page window. Continue with both next_page and next_offset. |
| `offset` | number | No | Offset within the upstream page, default 0. Pass the prior next_offset together with next_page. |
| `order` | string | No | latest (newest post first), likes (most liked post first; the site answers this order as recent posts then older posts, each sorted by likes, and the page is re-sorted so like_count is descending within the page), views, or latest_topic; default is the site's relevance order. |
| `page` | number | No | 1-based results page. Continue with next_page and next_offset as a pair. |
| `query` | string | Yes | Free text; the site's own operators (`#slug`, `@user`, `in:title`, `after:`, `group:name`) are also accepted verbatim. `group:blizzard-tracker` keeps only posts by Blizzard staff (the public Blizzard Tracker group, present on every site of the host; the group directory itself is not anonymous, so this is the name to use). |
| `site` | string | No | Forum site prefix on us.forums.blizzard.com. Known prefixes (robots.txt, 2026-09-22): wow, blizzard, blizzcon, d2r, d3, d4, diablo-immortal, hearthstone, heroes, overwatch, sc2, starcraft, warcraft3, warcraftrumble (en); d3, hearthstone, heroes, overwatch, sc2, warcraftrumble, wow (es); blizzard, d3, hearthstone, heroes, overwatch, sc2, warcraftrumble, wow (pt). Each locale/site pair is a separate Discourse forum with its own category, topic, post and user ids. Default `wow`. Pattern: ^[a-z0-9-]{1,32}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "locale": "en",
  "next_offset": 0,
  "next_page": 2,
  "observed_at_ms": 1798441766399,
  "page": 1,
  "posts": [
    {
      "blurb": "Tharna: Make sure to throw in a damage nerf in your suggestion too since Arms is currently 6th of 20 specs in raid so your post doesn't come off as jus...",
      "category_id": 347,
      "character": "Arcturus-archimonde",
      "created_at": "2026-12-27T04:42:34.243Z",
      "display_name": "Xidane",
      "like_count": 1,
      "post_id": 31464216,
      "post_number": 4,
      "topic_id": 2461779,
      "topic_slug": "rage-generation-problem-fix",
      "topic_title": "Rage Generation Problem Fix",
      "url": "https://us.forums.blizzard.com/en/wow/t/rage-generation-problem-fix/2461779/4",
      "username": "Xidane-443514"
    }
  ],
  "site": "wow",
  "term": "#slug",
  "truncated": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of post matches returned in the current response page. |
| `next_page` | Page number to use in subsequent requests to fetch the next set of results. |
| `next_offset` | Internal offset within the upstream results page to pass alongside `next_page` when paginating. |
| `posts[].post_id` | Unique integer identifier for the forum post. |
| `posts[].topic_id` | Unique integer identifier for the topic containing the post. |
| `posts[].blurb` | Plain-text excerpt snippet of the post content matching the search query. |
| `posts[].created_at` | ISO 8601 UTC timestamp indicating when the post was created. |
| `posts[].like_count` | Integer count of likes received by the post. |
| `posts[].url` | Full web URL directly linking to the specific post on the Blizzard forums. |
| `term` | The search term and query operators used to generate the results. |

### Notes

- When paginating through result sets, supply both `next_page` and `next_offset` together to avoid skipping results.
- Date filters for `after` and `before` must follow the `YYYY-MM-DD` format.
- Search query syntax supports Discourse operators such as `#category`, `@user`, and `group:blizzard-tracker` for finding staff posts.
- Use [us-forums-blizzard/get-topic](get-topic.md) or [us-forums-blizzard/get-post](get-post.md) with the returned `topic_id` or `post_id` to inspect full thread content and staff flags.
- Data comes from Blizzard US Forums and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/us-forums-blizzard/search-posts.json`](../../../catalog/models/us-forums-blizzard/search-posts.json) · Store page: https://www.sandbase.ai/model/us-forums-blizzard/search-posts
