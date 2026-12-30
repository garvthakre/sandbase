# Wowhead Forum Topics API: pricing, parameters and code examples

`wowhead/forum-topics` · data API · Wowhead · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wowhead.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wowhead%2Fforum-topics#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse or collect community discussion on a board, then read threads with forum_topic.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Fforum-topics#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Fforum-topics#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wowhead/forum-topics", "board": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wowhead/forum-topics', {'board': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wowhead/forum-topics", {
  "board": 10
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
	result, err := c.Run(ctx, "wowhead/forum-topics", sandbase.Params{
		"board": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wowhead/forum-topics` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page. A page past `total_pages` is `not_found`.  |
| `board` | number | yes | Public board id: 0 WoW General, 19 Lore & Roleplaying, 17 Guild Recruitment, 16 WoW Help, 12 UI & Macros, 1 Wowhead Feedback, 14 Dungeons & Raids, 15 PvP, 13 Professions, 30 Transmogrification, 31 Battle Pets, 2…  |

## Details

This API retrieves a paginated list of topics from a public Wowhead forum board. It returns board totals alongside individual thread titles, authors, reply counts, lock/sticky statuses, and timestamps for initial creation and the latest post. Requests require a numeric board ID and accept an optional 1-based page number.

### Use cases

- Monitor active community discussions within specific class, roleplaying, or general boards.
- Collect thread identifiers to fetch full discussion contents using the forum topic endpoint.
- Track pinned announcements and board rules located at the top of forum categories.
- Audit historical forum activity and total topic volume across World of Warcraft expansions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wowhead/forum-topics" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"board": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `board` | number | Yes | Public board id: 0 WoW General, 19 Lore & Roleplaying, 17 Guild Recruitment, 16 WoW Help, 12 UI & Macros, 1 Wowhead Feedback, 14 Dungeons & Raids, 15 PvP, 13 Professions, 30 Transmogrification, 31 Battle Pets, 2 Off-Topic, 25 Forum Games; classes: 18 Death Knight, 29 Demon Hunter, 3 Druid, 38 Evoker, 4 Hunter, 6 Mage, 28 Monk, 7 Paladin, 8 Priest, 5 Rogue, 9 Shaman, 10 Warlock, 11 Warrior; Classic: 34 Classic General, 35 Classic Guild Recruitment, 36 Burning Crusade Classic, 37 Wrath Classic, 39 Cataclysm Classic, 40 Mists Classic. An unknown or non-public board is `not_found`; board 33 is the news listing (use news_list). |
| `page` | number | No | 1-based page. A page past `total_pages` is `not_found`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "board_id": 10,
  "board_name": "Warlock",
  "count": 50,
  "next_page": 2,
  "observed_at_ms": 1798437850154,
  "page": 1,
  "topic_count": 8431,
  "topics": [
    {
      "author": "Ashelia",
      "created_at": "2007-09-23T22:30:39-05:00",
      "id": 2,
      "last_post": {
        "author": "Ashelia",
        "id": 2,
        "page": 1,
        "posted_at": "2007-09-23T22:30:39-05:00",
        "url": "https://www.wowhead.com/forums/topic/2#p2"
      },
      "locked": true,
      "reply_count": 0,
      "sticky": true,
      "subject": "Welcome to the Wowhead Forums! (Rules and Guidelines)",
      "url": "https://www.wowhead.com/forums/topic/2"
    }
  ],
  "total_pages": 169,
  "url": "https://www.wowhead.com/forums/board/10"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `board_name` | The name of the forum board. |
| `topic_count` | Total number of topics existing on this forum board. |
| `total_pages` | Total number of 50-topic pages available for the board. |
| `topics[].id` | Unique numeric identifier for the forum topic. |
| `topics[].subject` | Title or subject line of the forum thread. |
| `topics[].reply_count` | Total number of replies posted in the topic thread, excluding the opening post. |
| `topics[].sticky` | Boolean indicating whether the thread is pinned to the top of the board. |
| `topics[].locked` | Boolean indicating whether the topic is closed to new replies. |
| `topics[].last_post.posted_at` | ISO 8601 timestamp with timezone offset indicating when the most recent post was made. |

### Notes

- Each page contains up to 50 topics, and page 1 displays pinned sticky threads first.
- Requesting a page number greater than total_pages or an invalid board ID returns a not_found error.
- Board 33 represents the news listing; query [wowhead/news-list](news-list.md) instead for news content.
- Pass topics[].id values into [wowhead/forum-topic](forum-topic.md) to retrieve post text and full discussion threads.
- Data comes from Wowhead and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wowhead/forum-topics.json`](../../../catalog/models/wowhead/forum-topics.json) · Store page: https://www.sandbase.ai/model/wowhead/forum-topics
