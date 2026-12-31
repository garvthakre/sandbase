# note.com Article Search API: pricing, parameters and code examples

`note/search-notes` · data API · note.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/note-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=note%2Fsearch-notes#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Find Japanese creator articles, essays, or technical posts on note.com matching a keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=note%2Fsearch-notes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=note%2Fsearch-notes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "note/search-notes", "query": "AI"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('note/search-notes', {'query': 'AI'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("note/search-notes", {
  "query": "AI"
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
	result, err := c.Run(ctx, "note/search-notes", sandbase.Params{
		"query": "AI",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/note/search-notes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `size` | number |  | Size.  |
| `query` | string | yes | Search keyword or phrase.  |
| `start` | number |  | Start.  |
| `continuation` | string |  | Continuation.  |

## Details

This API searches published articles on note.com based on a keyword query. It returns a paginated list of matching notes including article titles, author profiles, engagement metrics, publication dates, and paywall details.

### Use cases

- Track public discussions and commentary on specific technology trends or brands across Japanese creators.
- Identify influential creators and high-engagement posts around a topic to plan content collaborations.
- Aggregate relevant industry articles for market research or curated reading feeds.
- Find article keys to subsequently fetch full post contents using the note/get-note endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/note/search-notes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "AI"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Continuation. |
| `query` | string | Yes | Search keyword or phrase. |
| `size` | number | No | Size. |
| `start` | number | No | Start. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "items": [
    {
      "author_nickname": "エミン ユルマズ",
      "author_urlname": "eminyurumazu",
      "can_read": false,
      "comment_count": 8,
      "excerpt": null,
      "eyecatch_url": "https://assets.st-note.com/production/uploads/images/353241044/rectangle_large_type_2_b1a2d6dc437cc99859ea40877a66aebd.jpeg?fit=bounds&quality=85&width=1280",
      "id": 198963209,
      "is_limited": true,
      "key": "n1123858f5de9",
      "like_count": 172,
      "note_type": "TextNote",
      "price": 0,
      "publish_at": "2026-12-21T16:51:45.000+09:00",
      "title": "エミンマーケットウィークリー #99｜AIバブル2.0はあるのか？ 会社四季報から見えてきた日本株の異変とAI投資の資金調達問題",
      "url": "https://note.com/eminyurumazu/n/n1123858f5de9"
    }
  ],
  "query": "AI",
  "size": 10,
  "source_url": "https://note.com/api/v3/searches?context=note&q=AI&size=10&start=0",
  "start": 0,
  "total_count": 10000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of articles matching the search criteria across note.com. |
| `count` | Number of article items returned in the current response page. |
| `items[].id` | Unique integer identifier for the note. |
| `items[].key` | Unique string key for the note, used in the article URL and for retrieval in [note/get-note](get-note.md). |
| `items[].title` | Headline title of the published article. |
| `items[].author_nickname` | Display name of the creator who authored the post. |
| `items[].author_urlname` | Username handle for the author, matching their profile slug for [note/get-creator](get-creator.md). |
| `items[].publish_at` | Publication timestamp in ISO 8601 format with timezone offset. |
| `items[].like_count` | Number of likes received by the article. |
| `items[].price` | Price to unlock paid content in Japanese Yen (0 indicates free access). |

### Notes

- Pagination is controlled using the `start` offset and `size` parameters, or an optional `continuation` token.
- The `items[].can_read` and `items[].is_limited` fields specify whether the full content is gated behind a paywall or membership.
- Use the returned `items[].author_urlname` with [note/list-creator-notes](list-creator-notes.md) to view all posts published by a specific author.
- Data comes from note.com and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/note/search-notes.json`](../../../catalog/models/note/search-notes.json) · Store page: https://www.sandbase.ai/model/note/search-notes
