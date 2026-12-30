# note.com List Creator Notes API: pricing, parameters and code examples

`note/list-creator-notes` · data API · note.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/note-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=note%2Flist-creator-notes#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Browse or paginate a creator's published note.com articles.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=note%2Flist-creator-notes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=note%2Flist-creator-notes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "note/list-creator-notes", "urlname": "info"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('note/list-creator-notes', {'urlname': 'info'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("note/list-creator-notes", {
  "urlname": "info"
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
	result, err := c.Run(ctx, "note/list-creator-notes", sandbase.Params{
		"urlname": "info",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/note/list-creator-notes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `urlname` | string | yes | Creator urlname (e.g. info) or https://note.com/{urlname} profile URL.  |
| `continuation` | string |  | Continuation.  |

## Details

This API lists published articles created by a specific note.com user. It requires the creator's username or full profile URL and supports page-based navigation. Each result includes article metadata such as titles, URLs, like counts, and publication timestamps.

### Use cases

- Archive and catalog all published articles from a specific corporate or personal note.com account.
- Track engagement trends like likes and comment counts across an author's article catalog.
- Collect article keys and URLs to retrieve full article content via [note/get-note](get-note.md).
- Monitor competitor or partner profiles for newly published posts over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/note/list-creator-notes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"urlname": "info"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Continuation. |
| `page` | number | No | Page. |
| `urlname` | string | Yes | Creator urlname (e.g. info) or https://note.com/{urlname} profile URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 6,
  "is_last_page": false,
  "items": [
    {
      "can_read": true,
      "comment_count": 1646,
      "eyecatch_url": "https://assets.st-note.com/production/uploads/images/93752846/rectangle_large_type_2_1508681082d65de42f22683852027aaf.png?fit=bounds&quality=85&width=1280",
      "hashtags": [
        "#note"
      ],
      "id": 90665,
      "is_limited": false,
      "key": "nea1b96233fbf",
      "like_count": 52445,
      "note_type": "TextNote",
      "price": 0,
      "publish_at": "2014-04-18T11:00:41+09:00",
      "title": "noteの特徴、使い方、機能紹介",
      "url": "https://note.com/info/n/nea1b96233fbf"
    }
  ],
  "page": 1,
  "source_url": "https://note.com/api/v2/creators/info/contents?kind=note&page=1",
  "total_count": 601,
  "urlname": "info"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of article items returned in the current page. |
| `is_last_page` | Boolean indicating whether this is the final page of available results. |
| `total_count` | The total number of published articles associated with the creator. |
| `page` | The current page number returned in the response. |
| `items[].id` | The unique numerical identifier for the article. |
| `items[].title` | The headline of the article. |
| `items[].url` | The direct web URL to the published article on note.com. |
| `items[].publish_at` | The article publication timestamp in ISO 8601 format with timezone offset. |
| `items[].like_count` | The total count of likes the article has received. |
| `items[].hashtags[]` | A hashtag tag attached to the article, formatted with a leading hash symbol. |

### Notes

- The `urlname` parameter accepts either the raw handle (such as `info`) or a full profile URL (such as `https://note.com/info`).
- Paginate through results by incrementing the `page` number parameter until `is_last_page` returns `true`.
- To retrieve comprehensive profile details for the user instead of their articles, use [note/get-creator](get-creator.md).
- Data comes from note.com and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/note/list-creator-notes.json`](../../../catalog/models/note/list-creator-notes.json) · Store page: https://www.sandbase.ai/model/note/list-creator-notes
