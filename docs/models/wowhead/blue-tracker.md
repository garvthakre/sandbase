# Wowhead Blue Tracker API: pricing, parameters and code examples

`wowhead/blue-tracker` · data API · Wowhead · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wowhead.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wowhead%2Fblue-tracker#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Official Blizzard community communication (hotfixes, dev notes, forum replies).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Fblue-tracker#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Fblue-tracker#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wowhead/blue-tracker"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wowhead/blue-tracker', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wowhead/blue-tracker", {});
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
	result, err := c.Run(ctx, "wowhead/blue-tracker", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wowhead/blue-tracker` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (50 entries per page).  |
| `limit` | number |  | Return at most N entries. Pass both next_page and next_offset for the remaining entries before advancing upstream.  |
| `offset` | number |  | Offset within the upstream page. Pass both next_page and next_offset to continue without gaps.  |

## Details

This API returns the latest Blizzard employee posts and news articles across the US and EU World of Warcraft forums, ordered newest first with 50 items per page. Each entry includes metadata such as topic IDs, regions, forum names, authors, post excerpts, and reply counts. It accepts optional pagination parameters including limit, offset, and page number.

### Use cases

- Monitor official Blizzard hotfix updates, patch notes, and PTR announcements as they are posted.
- Track customer service and community manager communications across specific regional forums.
- Ingest official Blizzard announcements to display in a community Discord bot or news feed.
- Identify active developer discussion threads and fetch full thread content using the blue tracker topic API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wowhead/blue-tracker" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Return at most N entries. Pass both next_page and next_offset for the remaining entries before advancing upstream. |
| `offset` | number | No | Offset within the upstream page. Pass both next_page and next_offset to continue without gaps. |
| `page` | number | No | 1-based page number (50 entries per page). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "entries": [
    {
      "author": "Linxy",
      "blue_posts": 7,
      "excerpt": "Hello testers! The Eclipse PTR has been updated. Check out the latest updates below. MIDNIGHT SEASON 3 Season 3 dungeon testing this week. Details and change...",
      "forum": "Midnight: Eclipse PTR",
      "game": "wow",
      "id": 647938,
      "job_title": "Community Manager",
      "kind": "topic",
      "last_blue_at": "2026-12-22T14:06:07-06:00",
      "posted_local": "2026-12-22 14:06:07",
      "posts": 7,
      "region": "eu",
      "title": "Midnight: Eclipse PTR Development Notes",
      "url": "https://www.wowhead.com/blue-tracker/topic/eu/midnight-eclipse-ptr-development-notes-647938"
    }
  ],
  "next_offset": 0,
  "next_page": 2,
  "observed_at_ms": 1798437836562,
  "page": 1,
  "page_count": 50,
  "total_topics": 34504,
  "url": "https://www.wowhead.com/blue-tracker"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of entries returned in the current response. |
| `entries[].id` | The unique identifier for the forum topic or article. |
| `entries[].region` | The regional forum hosting the post, such as 'us' or 'eu'. |
| `entries[].title` | The headline or thread title of the post. |
| `entries[].author` | The username of the Blizzard employee who posted or created the thread. |
| `entries[].blue_posts` | The total number of official Blizzard employee replies within the topic. |
| `entries[].last_blue_at` | The ISO 8601 timestamp with timezone offset indicating when the most recent Blizzard employee post occurred. |
| `entries[].excerpt` | A truncated text snippet summarizing the content of the post. |
| `next_page` | The 1-based page index to query in the subsequent request. |
| `total_topics` | The total count of indexed topics available across all pages. |

### Notes

- Pages are 1-based and contain 50 items by default; use both `next_page` and `next_offset` together to continue pagination without missing entries when applying a `limit`.
- To read the complete conversation for a returned thread, pass the `entries[].id` and `entries[].region` into [wowhead/blue-tracker-topic](blue-tracker-topic.md).
- Topic entries indicate their content classification through the `entries[].kind` attribute (for example, 'topic').
- Data comes from Wowhead and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wowhead/blue-tracker.json`](../../../catalog/models/wowhead/blue-tracker.json) · Store page: https://www.sandbase.ai/model/wowhead/blue-tracker
