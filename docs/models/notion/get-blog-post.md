# Notion Docs, Help Center, Get Blog Post API: pricing, parameters and code examples

`notion/get-blog-post` · data API · Notion Docs, Help Center, · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/notion-docs-help-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=notion%2Fget-blog-post#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read a Notion announcement or leadership post with proof of who wrote it and when (for example the post introducing Notion's CTO), or any engineering or product post.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=notion%2Fget-blog-post#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=notion%2Fget-blog-post#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "notion/get-blog-post", "slug": "research-on-the-shape-of-ai-at-work"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('notion/get-blog-post', {'slug': 'research-on-the-shape-of-ai-at-work'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("notion/get-blog-post", {
  "slug": "research-on-the-shape-of-ai-at-work"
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
	result, err := c.Run(ctx, "notion/get-blog-post", sandbase.Params{
		"slug": "research-on-the-shape-of-ai-at-work",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/notion/get-blog-post` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A www.notion.com/blog/ URL, as an alternative to `slug`.  |
| `slug` | string |  | Post slug, e.g. `meet-max-schoening-notion-cto`.  |
| `section` | string |  | Heading text or anchor (case-insensitive); returns only that heading and its subsections. A URL anchor selects it too.  |
| `max_chars` | number |  | Cut `content` to this many characters; `chars` still reports the full length.  |

## Details

This API retrieves a single Notion blog post converted to Markdown from the rendered web page. Requests require either the post's slug or its full URL on notion.com/blog. Each response includes the post title, description, content, author details, publication timestamps, and an outline of headings.

### Use cases

- Extract engineering and product announcements into Markdown for internal technical reading.
- Verify authorship and publication dates for company leadership announcements.
- Retrieve specific subsections of long research posts by targeting heading anchors.
- Sync new Notion blog entries into an external content archive or knowledge base.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/notion/get-blog-post" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "research-on-the-shape-of-ai-at-work"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Cut `content` to this many characters; `chars` still reports the full length. |
| `section` | string | No | Heading text or anchor (case-insensitive); returns only that heading and its subsections. A URL anchor selects it too. |
| `slug` | string | No | Post slug, e.g. `meet-max-schoening-notion-cto`. |
| `url` | string | No | A www.notion.com/blog/ URL, as an alternative to `slug`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "authors": [
    {
      "job_title": "Head of Enterprise Product and GTM Data Science",
      "name": "Jessica Zhang"
    }
  ],
  "chars": 6138,
  "content": "In our recent research on [The Shape of Context at Work](https://www.notion.com/blog/research-on-the-shape-of-context-at-work), we found that teams using Not...",
  "description": "The people leading AI adoption aren’t always the ones setting AI strategy. Our research shows how Coordinators and Builders bring context into the flow of work.",
  "modified_at": "2026-12-09T12:00-05:00",
  "observed_at_ms": 1798477945135,
  "outline": [
    {
      "anchor": "coordinators-turn-work-into-shared-context",
      "level": 2,
      "text": "Coordinators turn work into shared context"
    }
  ],
  "published_at": "2026-12-09T12:00-05:00",
  "section": null,
  "slug": "research-on-the-shape-of-ai-at-work",
  "title": "Research on the shape of AI at work",
  "truncated": false,
  "url": "https://www.notion.com/blog/research-on-the-shape-of-ai-at-work"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The headline of the blog post as a plain text string. |
| `description` | The summary or metadata description of the post. |
| `content` | The body of the blog post converted into Markdown format. |
| `chars` | Total character count of the full post content, even if truncated by max_chars. |
| `authors[].name` | Full name of the author credited on the post. |
| `authors[].job_title` | The author's organizational role, when listed on the page. |
| `published_at` | ISO 8601 timestamp with timezone offset indicating when the post was first published. |
| `modified_at` | ISO 8601 timestamp with timezone offset indicating when the post was last modified. |
| `outline[].text` | Display text for a heading section within the article. |
| `outline[].anchor` | URL slug fragment identifier corresponding to the heading. |

### Notes

- You can target either `slug` or `url`; passing both is not necessary.
- Use `section` with a heading name or anchor slug to extract only a specific part of the article.
- Set `max_chars` to cap the length of the `content` field; the `chars` field still reflects the original length.
- To discover available slugs and post URLs, use [notion/list-blog-posts](list-blog-posts.md).
- Data comes from Notion Docs, Help Center, and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/notion/get-blog-post.json`](../../../catalog/models/notion/get-blog-post.json) · Store page: https://www.sandbase.ai/model/notion/get-blog-post
