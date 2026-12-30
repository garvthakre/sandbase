# n8n community forum Search API: pricing, parameters and code examples

`community-n8n/search` · data API · n8n community forum · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/n8n-community-forum.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=community-n8n%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Keyword search such as `[HIRING]` limited to the jobs category, or any query a forum visitor would type into the search box.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=community-n8n%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=community-n8n%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "community-n8n/search", "query": "welcome to the n8n community in:title"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('community-n8n/search', {'query': 'welcome to the n8n community in:title'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("community-n8n/search", {
  "query": "welcome to the n8n community in:title"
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
	result, err := c.Run(ctx, "community-n8n/search", sandbase.Params{
		"query": "welcome to the n8n community in:title",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/community-n8n/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based results page.  |
| `order` | string |  | Sort order (adds `order:<value>`); relevance when omitted.  |
| `query` | string | yes | Search text; Discourse operators are passed through.  |
| `category` | string |  | Category slug to restrict to (adds `#slug`). Pattern: ^[a-z0-9_-]{1,100}$.  |

## Details

This API executes full-text searches across topics and posts in the n8n community forum. It accepts a search query string alongside optional filtering parameters for category, sort order, and page number. Results return matching post excerpts and full topic metadata up to 50 items per page.

### Use cases

- Search for job openings or hiring notices restricted to a specific forum category.
- Locate error messages or troubleshooting threads by searching within topic titles using Discourse operators.
- Find recent contributions or answers posted by a specific user across the forum.
- Track discussions containing specific keywords filtered by publication date.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/community-n8n/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "welcome to the n8n community in:title"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Category slug to restrict to (adds `#slug`). Pattern: ^[a-z0-9_-]{1,100}$. |
| `order` | string | No | Sort order (adds `order:<value>`); relevance when omitted. |
| `page` | number | No | 1-based results page. |
| `query` | string | Yes | Search text; Discourse operators are passed through. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_more": false,
  "next_page": null,
  "observed_at_ms": 1798438018771,
  "page": 1,
  "post_count": 3,
  "posts": [
    {
      "blurb": "How to ask for help Hey there! Welcome to the n8n community! :tada: This is where n8n users share their projects, help each other and post suggestions for ne...",
      "created_at": "2024-04-16T12:28:03.222Z",
      "id": 140721,
      "like_count": 88,
      "name": "",
      "post_number": 1,
      "topic_id": 44381,
      "url": "https://community.n8n.io/t/readme-welcome-to-the-n8n-community/44381/1",
      "username": "bartv"
    }
  ],
  "query": "welcome to the n8n community in:title",
  "topic_count": 3,
  "topics": [
    {
      "archived": false,
      "bumped_at": "2026-12-14T14:54:08.827Z",
      "category_id": 11,
      "closed": false,
      "created_at": "2024-04-16T12:28:03.164Z",
      "has_accepted_answer": false,
      "id": 44381,
      "last_posted_at": "2026-12-14T14:54:08.827Z",
      "pinned": false,
      "posts_count": 23,
      "reply_count": 15,
      "slug": "readme-welcome-to-the-n8n-community",
      "tags": [],
      "title": "README - Welcome to the n8n community",
      "url": "https://community.n8n.io/t/readme-welcome-to-the-n8n-community/44381",
      "visible": true
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `query` | The search term and Discourse operators applied to the search request. |
| `page` | The 1-based page index of the current results set. |
| `has_more` | Boolean flag indicating whether additional pages of search results exist. |
| `posts[].blurb` | A short text snippet of the post showing matched content with truncated characters. |
| `posts[].like_count` | The total number of likes received by the post. |
| `posts[].topic_id` | The unique integer ID of the parent topic containing the post. |
| `topics[].title` | The headline title of the matching topic. |
| `topics[].category_id` | The integer identifier of the category that the topic belongs to. |
| `topics[].posts_count` | The total number of posts published within the topic. |
| `topics[].has_accepted_answer` | Boolean indicating whether the topic has a verified accepted solution. |

### Notes

- The query parameter supports standard Discourse search operators such as in:title, #category, tags:, after:YYYY-MM-DD, @user, and order:latest.
- Results are paginated with up to 50 items per page, controlled using the 1-based page parameter.
- You can retrieve complete thread details for any topic ID found in the results using [community-n8n/get-topic](get-topic.md).
- To discover valid category slugs or category IDs for filtering, use [community-n8n/list-categories](list-categories.md).
- Data comes from n8n community forum and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/community-n8n/search.json`](../../../catalog/models/community-n8n/search.json) · Store page: https://www.sandbase.ai/model/community-n8n/search
