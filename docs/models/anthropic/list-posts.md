# Anthropic Engineering Posts API: pricing, parameters and code examples

`anthropic/list-posts` · data API · Anthropic · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/anthropic.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=anthropic%2Flist-posts#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find Anthropic engineering posts (agent evals, tool search and deferred tool loading, building effective agents, postmortems), recent announcements to monitor, or research posts, before reading one with get_post.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=anthropic%2Flist-posts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=anthropic%2Flist-posts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "anthropic/list-posts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('anthropic/list-posts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("anthropic/list-posts", {});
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
	result, err := c.Run(ctx, "anthropic/list-posts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/anthropic/list-posts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Case-insensitive substring matched against slug and title, e.g. `evals`, `postmortem`, `tool`.  |
| `limit` | number |  | Posts per page (default 25).  |
| `offset` | number |  | Posts to skip; pass `next_offset` to continue.  |
| `category` | string |  | Site section: `engineering` (default), `news` or `research`.  |

## Details

Returns a paginated list of published posts from Anthropic's engineering, news, or research sections, ordered newest first. Each entry includes metadata such as the title, publication date, URL, card summary, and associated topic tags. You can filter the results by site section and search keywords, and paginate using offset and limit parameters.

### Use cases

- Discover new engineering blog posts and technical write-ups to retrieve in full with the Anthropic Get Post endpoint.
- Monitor official company news and product announcements over time.
- Search research publications for specific topics like evaluations or agent architectures using keywords.
- Build an archive or RSS feed of Anthropic's technical releases and postmortems.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/anthropic/list-posts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Site section: `engineering` (default), `news` or `research`. |
| `limit` | number | No | Posts per page (default 25). |
| `offset` | number | No | Posts to skip; pass `next_offset` to continue. |
| `q` | string | No | Case-insensitive substring matched against slug and title, e.g. `evals`, `postmortem`, `tool`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "engineering",
  "count": 25,
  "limit": 25,
  "next_offset": 25,
  "observed_at_ms": 1798438041742,
  "offset": 0,
  "posts": [
    {
      "article_type": "research",
      "news_categories": [],
      "published_on": "2026-11-25",
      "slug": "migrating-api-to-rust",
      "summary": "How we migrated our Messages API from Python to Rust.",
      "teams": [
        "Engineering"
      ],
      "title": "Migrating our Messages API to Rust",
      "topic": "Coding",
      "updated_at": "2026-11-25T16:27:43.869Z",
      "url": "https://www.anthropic.com/research/migrating-api-to-rust"
    }
  ],
  "q": null,
  "source_url": "https://www.anthropic.com/listing/team-engineering/default/1",
  "total": 30
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | The site section queried, such as engineering, news, or research. |
| `count` | The number of posts returned in the current page. |
| `next_offset` | The offset value to pass in subsequent requests to fetch the next page of posts. |
| `total` | The total number of posts matching the category and search criteria. |
| `posts[].title` | The headline of the post as plain text. |
| `posts[].slug` | The URL slug identifier for the post. |
| `posts[].published_on` | The original publication date formatted as YYYY-MM-DD. |
| `posts[].summary` | A brief card summary or teaser description of the post. |
| `posts[].url` | The full canonical web URL to the published article on anthropic.com. |
| `posts[].topic` | The primary tag or subject assigned to the post, or null if untagged. |

### Notes

- Paginate through results by passing the integer from `next_offset` into the `offset` parameter of your next call.
- The `q` parameter performs a case-insensitive substring search across both article titles and slugs.
- Use the post's `slug` or `url` with [anthropic/get-post](get-post.md) to retrieve the complete article content.
- Data comes from Anthropic and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/anthropic/list-posts.json`](../../../catalog/models/anthropic/list-posts.json) · Store page: https://www.sandbase.ai/model/anthropic/list-posts
