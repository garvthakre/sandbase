# Blizzard US Forums Discussion Thread API: pricing, parameters and code examples

`us-forums-blizzard/get-topic` · data API · Blizzard US Forums · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/blizzard-us-forums.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=us-forums-blizzard%2Fget-topic#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read a discussion found through list_topics or search_posts; page through long threads with `page` (and a smaller `page_size` when only the first replies matter).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=us-forums-blizzard%2Fget-topic#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=us-forums-blizzard%2Fget-topic#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "us-forums-blizzard/get-topic", "topic_id": 2426017}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('us-forums-blizzard/get-topic', {'topic_id': 2426017})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("us-forums-blizzard/get-topic", {
  "topic_id": 2426017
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
	result, err := c.Run(ctx, "us-forums-blizzard/get-topic", sandbase.Params{
		"topic_id": 2426017,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/us-forums-blizzard/get-topic` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted https://us.forums.blizzard.com/{locale}/{site}/t/{slug}/{topic_id} URL; alternative to topic_id (and to site/locale).  |
| `page` | number |  | 1-based page of posts (default 1).  |
| `site` | string |  | Forum site prefix on us.forums.blizzard.com. Known prefixes (robots.txt, 2026-09-22): wow, blizzard, blizzcon, d2r, d3, d4, diablo-immortal, hearthstone, heroes, overwatch, sc2, starcraft, warcraft3, warcraftrumble…  |
| `locale` | string |  | Locale path prefix: en, es or pt. Default `en`. Locales are separate forums, not translations.  |
| `topic_id` | number |  | Topic id, site-scoped.  |
| `page_size` | number |  | Posts per page, 1-20 (default 20, the site's chunk size).  |

## Details

This API retrieves a single Blizzard forum topic along with a paginated list of its posts. It requires either a numeric `topic_id` with forum context parameters (`site` and `locale`) or a direct forum thread `url`. Responses include thread metadata, engagement metrics, and individual post contents in both rendered HTML and plain text.

### Use cases

- Read the full conversation thread discovered using [us-forums-blizzard/list-topics](list-topics.md).
- Extract the initial post and community replies using a pasted Blizzard forum URL.
- Page through long discussion threads to aggregate community feedback on game updates.
- Monitor engagement statistics such as reply counts, like counts, and view counts for a specific thread.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/us-forums-blizzard/get-topic" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"topic_id": 2426017}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Locale path prefix: en, es or pt. Default `en`. Locales are separate forums, not translations. |
| `page` | number | No | 1-based page of posts (default 1). |
| `page_size` | number | No | Posts per page, 1-20 (default 20, the site's chunk size). |
| `site` | string | No | Forum site prefix on us.forums.blizzard.com. Known prefixes (robots.txt, 2026-09-22): wow, blizzard, blizzcon, d2r, d3, d4, diablo-immortal, hearthstone, heroes, overwatch, sc2, starcraft, warcraft3, warcraftrumble (en); d3, hearthstone, heroes, overwatch, sc2, warcraftrumble, wow (es); blizzard, d3, hearthstone, heroes, overwatch, sc2, warcraftrumble, wow (pt). Each locale/site pair is a separate Discourse forum with its own category, topic, post and user ids. Default `wow`. Pattern: ^[a-z0-9-]{1,32}$. |
| `topic_id` | number | No | Topic id, site-scoped. |
| `url` | string | No | A pasted https://us.forums.blizzard.com/{locale}/{site}/t/{slug}/{topic_id} URL; alternative to topic_id (and to site/locale). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "archived": false,
  "category_id": 347,
  "closed": false,
  "created_at": "2026-11-22T21:05:46.127Z",
  "id": 2426017,
  "last_posted_at": "2026-12-28T07:14:20.099Z",
  "like_count": 2,
  "locale": "en",
  "next_page": null,
  "observed_at_ms": 1798442936259,
  "page": 1,
  "page_size": 20,
  "participant_count": 6,
  "pinned": false,
  "post_count": 7,
  "posts": [
    {
      "admin": false,
      "character": "Aszalia-doomhowl",
      "cooked_html": "<p>The torch in duskwood is awesome! Unfortunately, it doesn’t work in combat and needs to be clicked every time. If the game is going to add so much darknes...",
      "created_at": "2026-11-22T21:05:46.257Z",
      "display_name": "Aszolus",
      "hidden": false,
      "id": 31022656,
      "like_count": 1,
      "moderator": false,
      "post_number": 1,
      "reads": 40,
      "reply_count": 0,
      "reply_to_post_number": null,
      "score": 73,
      "staff": false,
      "text": "The torch in duskwood is awesome! Unfortunately, it doesn’t work in combat and needs to be clicked every time. If the game is going to add so much darkness, ...",
      "updated_at": "2026-11-22T21:06:49.530Z",
      "url": "https://us.forums.blizzard.com/en/wow/t/characters-need-to-emit-light/2426017/1",
      "username": "Aszolus-1461229",
      "version": 1
    }
  ],
  "posts_count": 7,
  "reply_count": 1,
  "site": "wow",
  "slug": "characters-need-to-emit-light",
  "tags": [],
  "title": "Characters need to emit light",
  "total_pages": 1,
  "url": "https://us.forums.blizzard.com/en/wow/t/characters-need-to-emit-light/2426017",
  "views": 128,
  "visible": true,
  "word_count": 382
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The numeric identifier for the topic, scoped to the specific locale and site. |
| `title` | The title string of the forum topic. |
| `views` | The total number of times the topic has been viewed. |
| `posts_count` | The total number of posts contained in the entire topic. |
| `next_page` | The next page number for fetching subsequent replies, or null if on the last page. |
| `posts[].id` | The unique numeric identifier of the post. |
| `posts[].post_number` | The 1-based sequential position of the post within the topic. |
| `posts[].character` | The author's in-game character name and server slug, if linked. |
| `posts[].cooked_html` | The rendered HTML content of the post body. |
| `posts[].text` | The unformatted plain text content of the post body. |

### Notes

- You can specify a thread using either `topic_id` (alongside optional `site` and `locale`) or directly with a full forum `url`.
- Each `locale` and `site` combination represents an independent forum instance with isolated topic and post IDs.
- Posts are paginated using the `page` (1-based) and `page_size` (1 to 20) parameters, with `next_page` indicating further available pages.
- To look up individual post details or find topic IDs across boards, use [us-forums-blizzard/get-post](get-post.md) or [us-forums-blizzard/search-posts](search-posts.md).
- Data comes from Blizzard US Forums and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/us-forums-blizzard/get-topic.json`](../../../catalog/models/us-forums-blizzard/get-topic.json) · Store page: https://www.sandbase.ai/model/us-forums-blizzard/get-topic
