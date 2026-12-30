# Steam Community Workshop and discussions List Discussions API: pricing, parameters and code examples

`steamcommunity/list-discussions` · data API · Steam Community Workshop and discussions · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/steam-community-workshop-and-discussions.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=steamcommunity%2Flist-discussions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Needs the game's Steam app_id (store-steampowered-com search_games resolves a name) and the subforum number from /app/<app_id>/discussions/<forum>/ (0, the default, is General Discussions).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=steamcommunity%2Flist-discussions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=steamcommunity%2Flist-discussions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "steamcommunity/list-discussions", "app_id": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('steamcommunity/list-discussions', {'app_id': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("steamcommunity/list-discussions", {
  "app_id": 10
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
	result, err := c.Run(ctx, "steamcommunity/list-discussions", sandbase.Params{
		"app_id": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/steamcommunity/list-discussions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of 15 topics. Default 1.  |
| `forum` | number |  | Subforum number from the forum URL /app/<app_id>/discussions/<forum>/. 0 (default) is General Discussions; other numbers are the game's other subforums.  |
| `app_id` | number | yes | Steam app id of the game, e.g. 294100 for RimWorld, 730 for Counter-Strike 2.  |

## Details

This API retrieves a page of discussion topics from a specific Steam game's community forum, ordered from most recently active to least. It requires the game's Steam application ID (`app_id`) and accepts an optional subforum identifier (`forum`) and page number.

### Use cases

- Monitor community bug reports and support requests for a specific Steam title.
- Track recent player sentiment and active conversations following a game update.
- Detect pinned announcements and locked threads in a game's General Discussions board.
- Collect thread URLs to fetch full message histories with [steamcommunity/get-discussion](get-discussion.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/steamcommunity/list-discussions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"app_id": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `app_id` | number | Yes | Steam app id of the game, e.g. 294100 for RimWorld, 730 for Counter-Strike 2. |
| `forum` | number | No | Subforum number from the forum URL /app/<app_id>/discussions/<forum>/. 0 (default) is General Discussions; other numbers are the game's other subforums. |
| `page` | number | No | 1-based page of 15 topics. Default 1. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "app_id": 10,
  "forum": 0,
  "forum_name": "General Discussions",
  "next_page": 2,
  "observed_at_ms": 1798475505911,
  "page": 1,
  "page_size": 15,
  "topics": [
    {
      "last_post_at": "2026-12-28T16:25:23Z",
      "last_post_time": 1798475123,
      "locked": false,
      "pinned": false,
      "reply_count": 12,
      "title": "dead game",
      "topic_id": "415058161127970260",
      "url": "https://steamcommunity.com/app/10/discussions/0/415058161127970260/"
    }
  ],
  "total_count": 255,
  "total_pages": 17,
  "url": "https://steamcommunity.com/app/10/discussions/0/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `app_id` | The Steam numerical application ID for the game. |
| `forum_name` | The display name of the subforum, such as "General Discussions". |
| `next_page` | The 1-based index of the subsequent page, or null if on the last page. |
| `total_count` | The total number of recently active discussion topics tracked by Steam for this forum. |
| `topics[].topic_id` | The unique numerical string identifying the thread within Steam Community. |
| `topics[].title` | The subject line or title of the discussion thread. |
| `topics[].reply_count` | The number of responses posted to the thread excluding the original post. |
| `topics[].last_post_at` | An ISO 8601 UTC timestamp indicating when the most recent reply was added. |
| `topics[].locked` | Boolean flag indicating whether moderators have disabled further replies. |
| `topics[].pinned` | Boolean flag indicating whether the topic is stuck to the top of the forum. |

### Notes

- The `forum` parameter defaults to `0` for General Discussions; other subforum IDs can be found in the Steam community URL path.
- Each page contains up to 15 topics; use the `next_page` property to increment the `page` parameter.
- Author names and user profiles are not included in this listing; pass `topics[].url` to [steamcommunity/get-discussion](get-discussion.md) to read author details and individual posts.
- Steam only indexes a limited set of recently active topics per forum, which is reflected in `total_count`.
- Data comes from Steam Community Workshop and discussions and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/steamcommunity/list-discussions.json`](../../../catalog/models/steamcommunity/list-discussions.json) · Store page: https://www.sandbase.ai/model/steamcommunity/list-discussions
