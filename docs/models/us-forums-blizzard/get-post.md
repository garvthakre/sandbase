# Blizzard US Forums Post Details API: pricing, parameters and code examples

`us-forums-blizzard/get-post` · data API · Blizzard US Forums · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/blizzard-us-forums.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=us-forums-blizzard%2Fget-post#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Fetch a single post found through search_posts, latest_posts or a user's activity.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=us-forums-blizzard%2Fget-post#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=us-forums-blizzard%2Fget-post#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "us-forums-blizzard/get-post", "post_id": 31473183}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('us-forums-blizzard/get-post', {'post_id': 31473183})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("us-forums-blizzard/get-post", {
  "post_id": 31473183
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
	result, err := c.Run(ctx, "us-forums-blizzard/get-post", sandbase.Params{
		"post_id": 31473183,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/us-forums-blizzard/get-post` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `site` | string |  | Forum site prefix on us.forums.blizzard.com. Known prefixes (robots.txt, 2026-09-22): wow, blizzard, blizzcon, d2r, d3, d4, diablo-immortal, hearthstone, heroes, overwatch, sc2, starcraft, warcraft3, warcraftrumble…  |
| `locale` | string |  | Locale path prefix: en, es or pt. Default `en`. Locales are separate forums, not translations.  |
| `post_id` | number | yes | Post id, site-scoped.  |

## Details

This API retrieves a single forum post from the Blizzard US forums by its numeric ID. It returns the post content in raw Markdown, cooked HTML, and plain text formats, along with author profile information, engagement statistics, and parent topic metadata. Requests require a post ID and can optionally specify a target game site and language locale.

### Use cases

- Retrieve the full message body of a post discovered through the search API.
- Display author metadata such as character names, display names, and staff badges alongside message text.
- Inspect post engagement metrics including read counts, likes, reply counts, and algorithmic scores.
- Resolve a post ID back to its parent topic ID, topic slug, and direct forum URL.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/us-forums-blizzard/get-post" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"post_id": 31473183}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Locale path prefix: en, es or pt. Default `en`. Locales are separate forums, not translations. |
| `post_id` | number | Yes | Post id, site-scoped. |
| `site` | string | No | Forum site prefix on us.forums.blizzard.com. Known prefixes (robots.txt, 2026-09-22): wow, blizzard, blizzcon, d2r, d3, d4, diablo-immortal, hearthstone, heroes, overwatch, sc2, starcraft, warcraft3, warcraftrumble (en); d3, hearthstone, heroes, overwatch, sc2, warcraftrumble, wow (es); blizzard, d3, hearthstone, heroes, overwatch, sc2, warcraftrumble, wow (pt). Each locale/site pair is a separate Discourse forum with its own category, topic, post and user ids. Default `wow`. Pattern: ^[a-z0-9-]{1,32}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "admin": false,
  "character": "Silamon Taiyun",
  "cooked_html": "<p>Enchant glows should provide light. Fiery weapon should be bright light.</p>\n<p>I literally cannot see where the ramp is in AV towers so I don’t bother tr...",
  "created_at": "2026-12-28T07:09:10.142Z",
  "display_name": "Silamon",
  "hidden": false,
  "id": 31473183,
  "like_count": 0,
  "locale": "en",
  "moderator": false,
  "observed_at_ms": 1798442931338,
  "post_number": 6,
  "raw": "Enchant glows should provide light. Fiery weapon should be bright light.\n\nI literally cannot see where the ramp is in AV towers so I don't bother trying to a...",
  "reads": 7,
  "reply_count": 0,
  "reply_to_post_number": null,
  "score": 1.2,
  "site": "wow",
  "staff": false,
  "text": "Enchant glows should provide light. Fiery weapon should be bright light.\n\nI literally cannot see where the ramp is in AV towers so I don’t bother trying to a...",
  "topic_id": 2426017,
  "topic_slug": "characters-need-to-emit-light",
  "updated_at": "2026-12-28T07:09:54.491Z",
  "url": "https://us.forums.blizzard.com/en/wow/t/characters-need-to-emit-light/2426017/6",
  "username": "Silamon-676903",
  "version": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numeric identifier for the post within the specified site and locale. |
| `topic_id` | Numeric identifier of the thread or topic that contains this post. |
| `post_number` | Sequential position number of the post within its parent topic, starting at 1 for the original post. |
| `raw` | Unrendered Markdown source text as submitted by the author. |
| `cooked_html` | Rendered HTML string of the post body. |
| `text` | Normalized plain text version of the post content with markup removed. |
| `username` | Unique account identifier handle of the post author. |
| `character` | In-game character alias and realm associated with the forum profile. |
| `like_count` | Total number of likes received by the post. |
| `url` | Direct canonical web URL to the post on us.forums.blizzard.com. |

### Notes

- Post IDs are scoped to specific `site` and `locale` pairs; each pair operates as an independent forum with its own ID sequence.
- If not specified, `site` defaults to `wow` and `locale` defaults to `en`.
- To view surrounding context or full conversation threads, use [us-forums-blizzard/get-topic](get-topic.md) with the returned `topic_id`.
- Discover new post IDs to query using [us-forums-blizzard/search-posts](search-posts.md) or [us-forums-blizzard/latest-posts](latest-posts.md).
- Data comes from Blizzard US Forums and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/us-forums-blizzard/get-post.json`](../../../catalog/models/us-forums-blizzard/get-post.json) · Store page: https://www.sandbase.ai/model/us-forums-blizzard/get-post
