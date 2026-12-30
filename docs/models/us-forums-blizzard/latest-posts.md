# Blizzard US Forums Latest Posts API: pricing, parameters and code examples

`us-forums-blizzard/latest-posts` · data API · Blizzard US Forums · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/blizzard-us-forums.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=us-forums-blizzard%2Flatest-posts#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A firehose of what is being said right now on a forum (news-style monitoring); filter by category_id or topic on the caller's side.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=us-forums-blizzard%2Flatest-posts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=us-forums-blizzard%2Flatest-posts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "us-forums-blizzard/latest-posts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('us-forums-blizzard/latest-posts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("us-forums-blizzard/latest-posts", {});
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
	result, err := c.Run(ctx, "us-forums-blizzard/latest-posts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/us-forums-blizzard/latest-posts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `site` | string |  | Forum site prefix on us.forums.blizzard.com. Known prefixes (robots.txt, 2026-09-22): wow, blizzard, blizzcon, d2r, d3, d4, diablo-immortal, hearthstone, heroes, overwatch, sc2, starcraft, warcraft3, warcraftrumble…  |
| `before` | number |  | Only posts with an id below this one (the previous result's `next_before`).  |
| `locale` | string |  | Locale path prefix: en, es or pt. Default `en`. Locales are separate forums, not translations.  |
| `max_results` | number |  | Trim to at most this many posts, 1-50 (default 50).  |

## Details

This API retrieves a live stream of the newest posts published across a designated Blizzard US forum site, ordered newest first. It returns both raw and rendered post content, author details, topic metadata, and direct forum URLs. The caller can customize the targeted forum site, language locale, result count, and pagination boundary.

### Use cases

- Monitor real-time community sentiment and player reactions immediately following a game patch.
- Ingest new forum posts into an external data pipeline for moderation or spam tracking.
- Track live developer or staff responses across active forum categories.
- Build a real-time newsfeed or desktop notification ticker for specific game communities.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/us-forums-blizzard/latest-posts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `before` | number | No | Only posts with an id below this one (the previous result's `next_before`). |
| `locale` | string | No | Locale path prefix: en, es or pt. Default `en`. Locales are separate forums, not translations. |
| `max_results` | number | No | Trim to at most this many posts, 1-50 (default 50). |
| `site` | string | No | Forum site prefix on us.forums.blizzard.com. Known prefixes (robots.txt, 2026-09-22): wow, blizzard, blizzcon, d2r, d3, d4, diablo-immortal, hearthstone, heroes, overwatch, sc2, starcraft, warcraft3, warcraftrumble (en); d3, hearthstone, heroes, overwatch, sc2, warcraftrumble, wow (es); blizzard, d3, hearthstone, heroes, overwatch, sc2, warcraftrumble, wow (pt). Each locale/site pair is a separate Discourse forum with its own category, topic, post and user ids. Default `wow`. Pattern: ^[a-z0-9-]{1,32}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "locale": "en",
  "next_before": 31473134,
  "observed_at_ms": 1798441755431,
  "posts": [
    {
      "admin": false,
      "category_id": 347,
      "character": "Silamon Taiyun",
      "cooked_html": "<p>Enchant glows should provide light. Fiery weapon should be bright light.</p>",
      "created_at": "2026-12-28T07:09:10.142Z",
      "display_name": "Silamon",
      "hidden": false,
      "id": 31473183,
      "like_count": 0,
      "moderator": false,
      "post_number": 6,
      "raw": "Enchant glows should provide light. Fiery weapon should be bright light.",
      "reads": 3,
      "reply_count": 0,
      "reply_to_post_number": null,
      "score": 0,
      "staff": false,
      "text": "Enchant glows should provide light. Fiery weapon should be bright light.",
      "topic_id": 2426017,
      "topic_slug": "characters-need-to-emit-light",
      "topic_title": "Characters need to emit light",
      "updated_at": "2026-12-28T07:09:10.142Z",
      "url": "https://us.forums.blizzard.com/en/wow/t/characters-need-to-emit-light/2426017/6",
      "username": "Silamon-676903",
      "version": 1
    }
  ],
  "site": "wow"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of posts returned in the current response. |
| `next_before` | The post ID value to provide in the `before` parameter of the next request to page backward in time. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the forum data was sampled. |
| `posts[].id` | The unique numerical identifier of the forum post. |
| `posts[].category_id` | The numerical identifier of the forum category containing the post's topic. |
| `posts[].cooked_html` | The post's content rendered into formatted HTML. |
| `posts[].raw` | The raw markdown or plain text content as submitted by the author. |
| `posts[].topic_id` | The numerical identifier of the parent topic. |
| `posts[].staff` | A boolean indicating whether the author is an official Blizzard staff member. |
| `posts[].url` | The direct web address to view the post on the Blizzard forum. |

### Notes

- Each combination of `site` and `locale` represents an independent forum with its own distinct post, topic, category, and user IDs.
- Paginate backward through older posts by passing the returned `next_before` value into the `before` request parameter.
- Use [us-forums-blizzard/list-categories](list-categories.md) to resolve `category_id` values, or [us-forums-blizzard/get-topic](get-topic.md) to inspect full discussion threads.
- Data comes from Blizzard US Forums and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/us-forums-blizzard/latest-posts.json`](../../../catalog/models/us-forums-blizzard/latest-posts.json) · Store page: https://www.sandbase.ai/model/us-forums-blizzard/latest-posts
