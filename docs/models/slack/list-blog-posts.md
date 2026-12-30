# Slack Developer Documentation List Blog Posts API: pricing, parameters and code examples

`slack/list-blog-posts` · data API · Slack Developer Documentation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/slack-developer-documentation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=slack%2Flist-blog-posts#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To browse or search tutorials, engineering articles, and announcements on slack.dev.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=slack%2Flist-blog-posts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=slack%2Flist-blog-posts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "slack/list-blog-posts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('slack/list-blog-posts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("slack/list-blog-posts", {});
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
	result, err := c.Run(ctx, "slack/list-blog-posts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/slack/list-blog-posts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `search` | string |  | Optional keyword search query.  |
| `per_page` | number |  | Per page.  |

## Details

This API retrieves blog posts and tutorials published on the official Slack Developer Blog (slack.dev). It accepts optional pagination parameters and a keyword search query to filter articles.

### Use cases

- Searching for developer guides and tutorials related to Slack app frameworks like Bolt.
- Aggregating recent Slack engineering articles into an internal developer portal or newsletter.
- Tracking new feature announcements and best-practice guides published by Slack.
- Integrating technical blog updates alongside documentation search in a workspace dashboard.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/slack/list-blog-posts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page. |
| `per_page` | number | No | Per page. |
| `search` | string | No | Optional keyword search query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "items": [
    {
      "excerpt": "A simple Slackbot skill takes minutes to create. Then a teammate asks for an exception, someone else wants an extra check, and the instructions grow into one...",
      "id": 990222,
      "modified_at": "2026-12-18T00:46:10",
      "published_at": "2026-12-18T00:12:18",
      "slug": "build-a-modular-slackbot-skill-from-scratch",
      "title": "Build a Modular Slackbot Skill from Scratch",
      "url": "https://slack.dev/build-a-modular-slackbot-skill-from-scratch/"
    }
  ],
  "page": 1,
  "per_page": 10
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of blog post records returned in the current response. |
| `page` | The current page number returned. |
| `per_page` | The maximum number of blog post items requested per page. |
| `items[]` | A list of blog post summaries matching the request. |
| `items[].id` | The unique numeric identifier for the blog post. |
| `items[].title` | The headline or title of the blog post. |
| `items[].slug` | The URL slug identifier for the article. |
| `items[].url` | The full web URL pointing to the article on slack.dev. |
| `items[].published_at` | The original publication timestamp in ISO 8601 format (YYYY-MM-DDTHH:MM:SS). |
| `items[].excerpt` | A short plain-text preview snippet of the article content. |

### Notes

- Pagination is controlled using the numeric `page` and `per_page` query parameters.
- Provide a string in the `search` parameter to filter results by title and body keywords.
- To search API reference documentation instead of blog articles, use [slack/search-docs](search-docs.md).
- Data comes from Slack Developer Documentation and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/slack/list-blog-posts.json`](../../../catalog/models/slack/list-blog-posts.json) · Store page: https://www.sandbase.ai/model/slack/list-blog-posts
