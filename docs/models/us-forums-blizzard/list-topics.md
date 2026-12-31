# Blizzard US Forums Discussion Topics API: pricing, parameters and code examples

`us-forums-blizzard/list-topics` · data API · Blizzard US Forums · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/blizzard-us-forums.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=us-forums-blizzard%2Flist-topics#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List forum topics from Blizzard US discussion boards with excerpts, view counters, and links by filtering on site, category ID, locale, and sort order.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=us-forums-blizzard%2Flist-topics#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=us-forums-blizzard%2Flist-topics#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "us-forums-blizzard/list-topics"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('us-forums-blizzard/list-topics', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("us-forums-blizzard/list-topics", {});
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
	result, err := c.Run(ctx, "us-forums-blizzard/list-topics", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/us-forums-blizzard/list-topics` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 0-based page; pass the previous result's `next_page`. Continue with next_page and next_offset as a pair.  |
| `site` | string |  | Forum site prefix on us.forums.blizzard.com. Known prefixes (robots.txt, 2026-09-22): wow, blizzard, blizzcon, d2r, d3, d4, diablo-immortal, hearthstone, heroes, overwatch, sc2, starcraft, warcraft3, warcraftrumble…  |
| `order` | string |  | `latest` (default, by last activity) or `top` (by the period's score).  |
| `locale` | string |  | Locale path prefix: en, es or pt. Default `en`. Locales are separate forums, not translations.  |
| `offset` | number |  | Offset within the upstream page, default 0. Pass the prior next_offset together with next_page.  |
| `period` | string |  | For `top`: all, yearly, quarterly, monthly, weekly (default) or daily.  |
| `category_id` | number |  | Category id from list_categories; omit for the whole site.  |
| `max_results` | number |  | Maximum rows returned from this page window. Continue with both next_page and next_offset.  |

## Details

This endpoint returns a paginated list of forum topics from Blizzard US discussion boards, including metadata, counters, excerpts, and direct links. It accepts parameters to filter by site, locale, category, sort order, and scoring period.

### Use cases

- Monitor newly created or recently active topics across a specific game forum.
- Track the highest-ranked weekly discussions within a single category.
- Fetch topic IDs and slugs to retrieve full message threads.
- Analyze community sentiment by sampling post excerpts and view counts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/us-forums-blizzard/list-topics" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_id` | number | No | Category id from list_categories; omit for the whole site. |
| `locale` | string | No | Locale path prefix: en, es or pt. Default `en`. Locales are separate forums, not translations. |
| `max_results` | number | No | Maximum rows returned from this page window. Continue with both next_page and next_offset. |
| `offset` | number | No | Offset within the upstream page, default 0. Pass the prior next_offset together with next_page. |
| `order` | string | No | `latest` (default, by last activity) or `top` (by the period's score). |
| `page` | number | No | 0-based page; pass the previous result's `next_page`. Continue with next_page and next_offset as a pair. |
| `period` | string | No | For `top`: all, yearly, quarterly, monthly, weekly (default) or daily. |
| `site` | string | No | Forum site prefix on us.forums.blizzard.com. Known prefixes (robots.txt, 2026-09-22): wow, blizzard, blizzcon, d2r, d3, d4, diablo-immortal, hearthstone, heroes, overwatch, sc2, starcraft, warcraft3, warcraftrumble (en); d3, hearthstone, heroes, overwatch, sc2, warcraftrumble, wow (es); blizzard, d3, hearthstone, heroes, overwatch, sc2, warcraftrumble, wow (pt). Each locale/site pair is a separate Discourse forum with its own category, topic, post and user ids. Default `wow`. Pattern: ^[a-z0-9-]{1,32}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category_id": null,
  "count": 30,
  "listing": "latest",
  "locale": "en",
  "next_offset": 0,
  "next_page": 1,
  "observed_at_ms": 1798441761944,
  "page": 0,
  "per_page": 30,
  "period": null,
  "site": "wow",
  "topics": [
    {
      "archived": false,
      "author_username": "Aszolus-1461229",
      "bumped_at": "2026-12-28T07:09:10.142Z",
      "category_id": 347,
      "closed": false,
      "created_at": "2026-11-22T21:05:46.127Z",
      "excerpt": "The torch in duskwood is awesome! Unfortunately, it doesn’t work in combat and needs to be clicked every time. If the game is going to add so much darkness, ...",
      "has_accepted_answer": false,
      "highest_post_number": 6,
      "id": 2426017,
      "image_url": null,
      "last_posted_at": "2026-12-28T07:09:10.142Z",
      "last_poster_username": "Silamon-676903",
      "like_count": 2,
      "pinned": false,
      "posts_count": 6,
      "reply_count": 0,
      "slug": "characters-need-to-emit-light",
      "tags": [],
      "title": "Characters need to emit light",
      "url": "https://us.forums.blizzard.com/en/wow/t/characters-need-to-emit-light/2426017",
      "views": 115,
      "visible": true
    }
  ],
  "truncated": false,
  "url": "https://us.forums.blizzard.com/en/wow/latest.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of topics returned in the current response window. |
| `next_page` | The zero-based page index to pass in the subsequent request to retrieve more topics. |
| `next_offset` | The offset index within the upstream page to pass alongside next_page to avoid skipping items. |
| `topics[].id` | The unique numerical identifier of the forum topic. |
| `topics[].title` | The display title of the forum discussion. |
| `topics[].excerpt` | A short plain-text snippet of the topic's opening post. |
| `topics[].posts_count` | The total number of posts published within the topic thread. |
| `topics[].views` | The total number of times the topic has been viewed. |
| `topics[].bumped_at` | The ISO 8601 timestamp of the most recent activity or reply in the topic. |
| `topics[].url` | The canonical web URL of the topic on the Blizzard forum site. |

### Notes

- To paginate through continuous listings without skipping records, pass both `next_page` and `next_offset` together in subsequent requests.
- Each site and locale combination operates as an isolated forum instance with distinct category and topic IDs; discover valid IDs using [us-forums-blizzard/list-categories](list-categories.md).
- To fetch the full post stream of an individual thread returned in this list, call [us-forums-blizzard/get-topic](get-topic.md) using `topics[].id`.
- Data comes from Blizzard US Forums and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/us-forums-blizzard/list-topics.json`](../../../catalog/models/us-forums-blizzard/list-topics.json) · Store page: https://www.sandbase.ai/model/us-forums-blizzard/list-topics
